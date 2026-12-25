---
title: "epoll: Red-Black Tree, Ready List, and Callbacks"
date: 2026-11-02
lastmod: 2026-12-25
slug: "epoll-internals"
description: "When one thread watches thousands of connections, select and poll hand the entire fd set to the kernel on every call. epoll splits registration from waiting: watched fds live in a kernel red-black tree touched only by epoll_ctl; registration attaches a callback to each socket so arriving data links the item onto a ready list in O(1); epoll_wait reads only that list. Also covers level- vs edge-triggered modes, syscall vs wakeup costs, why epoll is synchronous I/O, and ways to cut latency further."
summary: "An epoll instance holds three things in the kernel: a red-black tree of watched fds for epoll_ctl, a ready list filled by socket callbacks and drained by epoll_wait, and a wait queue of sleeping threads. Arriving packets never search the tree—they follow a pointer attached at registration. Per-loop cost scales with ready events rather than total connections, though each epoll_wait and recv is still a syscall."
toc: true
math: false
group: cpplinux
topic: proc
weight: 117
aliases: ["/posts/epoll-internals/"]
---

A web or messaging server often holds thousands of concurrent clients. Spawning one blocking thread per connection soon hits thread-stack and context-switch limits ([Socket Programming, section 4.2](/ref/socket-programming/#thread-per-conn)), so the standard design uses **one thread watching many connections and serving whichever becomes ready**. The core question becomes: how do you cheaply find out which handful of thousands of connections currently have data?

## 1. One Thread Watching Many Connections {#why-multiplex}

### 1.1 I/O Multiplexing: Ask Once for All fds {#multiplexing}

1. **Why looping over non-blocking `recv` does not scale**
   - **Nearly every syscall is wasted**: Calling non-blocking `recv` on every socket returns `EAGAIN` for idle connections, yet each call still crosses into the kernel; with 10,000 connections and 10 active ones, 99.9% of syscalls do nothing.
   - **What multiplexing solves**: Ask the kernel in one call which fds are ready, then call `recv` only on those. `select`, `poll`, and `epoll` all implement this idea; they differ in **what each query costs**.

### 1.2 `select` and `poll`: Why Cost Grows With Connection Count {#select-poll}

```cpp
std::vector<pollfd> fds = /* one entry per connection, events = POLLIN */;
for (;;) {
    poll(fds.data(), fds.size(), -1);   // copy whole array into kernel; kernel checks every fd
    for (auto& p : fds)                 // user space scans the whole array again
        if (p.revents & POLLIN) handle(p.fd);
}
```

1. **Four O(n) passes repeated on every single call**
   - **Copy the full list in**: Every `poll` call copies the entire n-element array from user space to the kernel.
   - **Check every fd and attach wait entries**: The kernel loops over all n fds, calling each file's `poll` method and attaching wait entries while no ready fd has been found and sleeping may be needed (`timeout != 0`).
   - **Recheck, detach, and copy back**: On wakeup, the kernel scans all n entries again to detach every wait entry and copies results back to user space.
   - **User-space linear scan**: Application code still loops over all n entries to find which ones set `POLLIN`.
   - **Extra `select` limits**: `select` uses a bitmap, scans up to the highest fd number, and caps fds at `FD_SETSIZE = 1024` by default.

2. **Root cause**
   - **Cost scales with total connections n rather than ready events k**: Even when only 10 of 10,000 connections have data, every call repeats 10,000 registrations, detachments, and scans.

### 1.3 `epoll`: Split Registration From Waiting {#epoll-api}

Since the watched set changes slowly, there is no reason to re-register every fd on every wait. `epoll` splits the work into three calls:

```cpp
int ep = epoll_create1(EPOLL_CLOEXEC);      // create an epoll instance (itself an fd)

epoll_event ev{};
ev.events = EPOLLIN | EPOLLET;               // watch readable, edge-triggered (3.3)
ev.data.fd = conn;                           // returned verbatim with each event
epoll_ctl(ep, EPOLL_CTL_ADD, conn, &ev);     // register once on connect

epoll_event evs[64];
for (;;) {
    int n = epoll_wait(ep, evs, 64, -1);     // returns only ready fds, up to 64
    for (int i = 0; i < n; ++i)
        drain(evs[i].data.fd);               // read until EAGAIN (3.3)
}
```

<svg viewBox="0 0 760 236" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="select and poll copy, check, and detach all n fds on every call; epoll_wait only inspects the ready list and handles the k ready fds" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .e0bg  { fill: #fbfaf7; }
    .e0n   { fill: #f6ddd6; stroke: #c98a76; stroke-width: 1.3; }
    .e0k   { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.3; }
    .e0g   { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.3; }
    .e0ink { fill: #1c1b18; font-size: 12.5px; }
    .e0mut { fill: #6b6558; font-size: 12px; }
    .e0ttl { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .e0ln  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .e0hd  { fill: #6b6558; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e0bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e0n { fill: #4a2f2c; stroke: #8f5a4c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e0k { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e0g { fill: #23262c; stroke: #3f4650; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e0ink, :root:is([data-theme="dark"], [data-theme="black"]) .e0ttl { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e0mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e0ln { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e0hd { fill: #a19caf; }
  </style>
  <defs><marker id="e0a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="e0hd"/></marker></defs>
  <rect class="e0bg" x="0" y="0" width="760" height="236" rx="10"/>
  <text class="e0ttl" x="24" y="30">select / poll: on every call</text>
  <rect class="e0n" x="24" y="44" width="128" height="48" rx="6"/>
  <text class="e0ink" x="36" y="64">n fds</text>
  <text class="e0ink" x="36" y="82">copy to kernel</text>
  <rect class="e0n" x="172" y="44" width="150" height="48" rx="6"/>
  <text class="e0ink" x="184" y="64">poll each fd,</text>
  <text class="e0ink" x="184" y="82">attach wait (n)</text>
  <rect class="e0g" x="342" y="44" width="110" height="48" rx="6"/>
  <text class="e0ink" x="354" y="64">sleep if none</text>
  <text class="e0ink" x="354" y="82">are ready</text>
  <rect class="e0n" x="472" y="44" width="134" height="48" rx="6"/>
  <text class="e0ink" x="484" y="64">recheck each,</text>
  <text class="e0ink" x="484" y="82">detach wait (n)</text>
  <rect class="e0n" x="626" y="44" width="110" height="48" rx="6"/>
  <text class="e0ink" x="638" y="64">copy back,</text>
  <text class="e0ink" x="638" y="82">scan all (n)</text>
  <path class="e0ln" d="M152,68 L170,68" marker-end="url(#e0a)"/>
  <path class="e0ln" d="M322,68 L340,68" marker-end="url(#e0a)"/>
  <path class="e0ln" d="M452,68 L470,68" marker-end="url(#e0a)"/>
  <path class="e0ln" d="M606,68 L624,68" marker-end="url(#e0a)"/>
  <text class="e0ttl" x="24" y="128">epoll_wait: on every call (registration already done in epoll_ctl)</text>
  <rect class="e0k" x="24" y="142" width="128" height="48" rx="6"/>
  <text class="e0ink" x="36" y="162">check</text>
  <text class="e0ink" x="36" y="180">ready list</text>
  <rect class="e0g" x="172" y="142" width="150" height="48" rx="6"/>
  <text class="e0ink" x="184" y="162">empty: sleep,</text>
  <text class="e0ink" x="184" y="180">wait for callback</text>
  <rect class="e0k" x="342" y="142" width="264" height="48" rx="6"/>
  <text class="e0ink" x="354" y="162">non-empty: handle only k items,</text>
  <text class="e0ink" x="354" y="180">copy k events back</text>
  <path class="e0ln" d="M152,166 L170,166" marker-end="url(#e0a)"/>
  <path class="e0ln" d="M322,166 L340,166" marker-end="url(#e0a)"/>
  <text class="e0mut" x="24" y="218">n = watched fds, k = ready fds this turn. Red work scales with n; green scales with k (usually k &lt;&lt; n).</text>
</svg>

- **Clean split**: `epoll_ctl` runs only when connections open or close; `epoll_wait` retrieves only the k ready events each turn without recopying or rescanning all n fds.

## 2. Three Structures Inside the Kernel {#kernel-structs}

An epoll instance is a kernel `struct eventpoll` holding three structures: a **red-black tree** (all watched fds), a **ready list** (currently ready fds), and a **wait queue** (threads sleeping in `epoll_wait`). Each watched socket also holds a wait entry pointing back to its node.

<svg viewBox="0 0 760 430" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="epoll kernel structures: epoll_ctl mutates the RB-tree, epoll_wait drains the ready list; on arrival softirq triggers the socket wait callback to link epitem onto rdllist and wake the sleeping thread" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .e1bg  { fill: #fbfaf7; }
    .e1usr { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.2; }
    .e1krn { fill: #f7f4ee; stroke: #d6cfc2; stroke-width: 1.2; }
    .e1box { fill: #ffffff; stroke: #8c8577; stroke-width: 1.3; }
    .e1ep  { fill: #fdf8ec; stroke: #c9a85c; stroke-width: 1.5; }
    .e1sk  { fill: #eaf2fb; stroke: #7aa2cf; stroke-width: 1.5; }
    .e1nd  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.3; }
    .e1hot { fill: #f6ddd6; stroke: #c98a76; stroke-width: 1.3; }
    .e1ink { fill: #1c1b18; font-size: 12.5px; }
    .e1mut { fill: #6b6558; font-size: 11.5px; }
    .e1ttl { fill: #1c1b18; font-size: 13.5px; font-weight: 700; }
    .e1num { fill: #b4532f; font-size: 13px; font-weight: 700; }
    .e1ln  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .e1hl  { stroke: #b4532f; stroke-width: 1.6; fill: none; }
    .e1dash{ stroke: #8c8577; stroke-width: 1.2; fill: none; stroke-dasharray: 5 4; }
    .e1hd  { fill: #6b6558; }
    .e1hdr { fill: #b4532f; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1usr { fill: #23262c; stroke: #3f4650; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1krn { fill: #1e1c1a; stroke: #3e3a33; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1box { fill: #26231f; stroke: #6f685c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1ep { fill: #2b2617; stroke: #9c8240; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1sk { fill: #1c2633; stroke: #4f74a0; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1nd { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1hot { fill: #4a2f2c; stroke: #8f5a4c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1ink, :root:is([data-theme="dark"], [data-theme="black"]) .e1ttl { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1num { fill: #f0a07a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1ln { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1hl { stroke: #f0a07a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1dash { stroke: #6f685c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1hd { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e1hdr { fill: #f0a07a; }
  </style>
  <defs>
    <marker id="e1a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="e1hd"/></marker>
    <marker id="e1r" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="e1hdr"/></marker>
  </defs>
  <rect class="e1bg" x="0" y="0" width="760" height="430" rx="10"/>
  <rect class="e1usr" x="16" y="16" width="728" height="64" rx="8"/>
  <text class="e1ttl" x="28" y="38">User space</text>
  <rect class="e1box" x="110" y="30" width="220" height="38" rx="6"/>
  <text class="e1ink" x="122" y="54">epoll_ctl(ADD / MOD / DEL)</text>
  <rect class="e1box" x="400" y="30" width="150" height="38" rx="6"/>
  <text class="e1ink" x="412" y="54">epoll_wait(…)</text>
  <path class="e1dash" d="M16,92 L744,92"/>
  <text class="e1mut" x="744" y="88" text-anchor="end">Syscall: same thread enters kernel</text>
  <rect class="e1krn" x="16" y="100" width="728" height="314" rx="8"/>
  <text class="e1ttl" x="28" y="122">Kernel space</text>
  <rect class="e1ep" x="32" y="134" width="448" height="264" rx="8"/>
  <text class="e1ttl" x="44" y="156">eventpoll (one epoll instance)</text>
  <text class="e1mut" x="44" y="180">RB-tree: all watched fds (epitem)</text>
  <path class="e1ln" d="M132,212 L92,250 M132,212 L172,250 M92,250 L116,288 M172,250 L148,288"/>
  <circle class="e1nd" cx="132" cy="212" r="15"/><text class="e1ink" x="132" y="217" text-anchor="middle">7</text>
  <circle class="e1nd" cx="92" cy="250" r="15"/><text class="e1ink" x="92" y="255" text-anchor="middle">3</text>
  <circle class="e1nd" cx="172" cy="250" r="15"/><text class="e1ink" x="172" y="255" text-anchor="middle">12</text>
  <circle class="e1nd" cx="116" cy="288" r="15"/><text class="e1ink" x="116" y="293" text-anchor="middle">5</text>
  <circle class="e1nd" cx="148" cy="288" r="15"/><text class="e1ink" x="148" y="293" text-anchor="middle">9</text>
  <text class="e1mut" x="44" y="326">keyed by (file, fd);</text>
  <text class="e1mut" x="44" y="342">touched only by epoll_ctl &amp; close</text>
  <text class="e1mut" x="236" y="180">Ready list rdllist</text>
  <rect class="e1box" x="236" y="192" width="70" height="30" rx="5"/>
  <text class="e1ink" x="246" y="212">rdllist</text>
  <rect class="e1hot" x="322" y="192" width="52" height="30" rx="5"/>
  <text class="e1ink" x="334" y="212">fd 3</text>
  <rect class="e1hot" x="390" y="192" width="52" height="30" rx="5"/>
  <text class="e1ink" x="402" y="212">fd 7</text>
  <path class="e1ln" d="M306,207 L320,207" marker-end="url(#e1a)"/>
  <path class="e1ln" d="M374,207 L388,207" marker-end="url(#e1a)"/>
  <text class="e1mut" x="236" y="242">holds ready epitems (same object</text>
  <text class="e1mut" x="236" y="258">as tree node, via rdllink)</text>
  <text class="e1mut" x="236" y="292">Wait queue wq: threads in epoll_wait</text>
  <rect class="e1box" x="236" y="304" width="132" height="30" rx="5"/>
  <text class="e1ink" x="248" y="324">Thread A (asleep)</text>
  <text class="e1mut" x="44" y="384">Tree serves epoll_ctl, list serves epoll_wait, wq tracks sleepers.</text>
  <rect class="e1sk" x="504" y="134" width="224" height="170" rx="8"/>
  <text class="e1ttl" x="516" y="156">socket (fd 7)</text>
  <rect class="e1box" x="516" y="168" width="200" height="30" rx="5"/>
  <text class="e1ink" x="528" y="188">Receive buffer</text>
  <text class="e1mut" x="516" y="220">socket wait queue:</text>
  <rect class="e1box" x="516" y="228" width="200" height="62" rx="5"/>
  <text class="e1ink" x="528" y="248">wait entry attached on ADD</text>
  <text class="e1mut" x="528" y="266">cb = ep_poll_callback</text>
  <text class="e1mut" x="528" y="282">points straight to fd 7 epitem</text>
  <rect class="e1box" x="504" y="330" width="224" height="68" rx="8"/>
  <text class="e1ink" x="516" y="352">NIC -&gt; IRQ -&gt; softirq</text>
  <text class="e1mut" x="516" y="370">enqueues data into rx buf,</text>
  <text class="e1mut" x="516" y="386">wakes socket wait queue</text>
  <path class="e1ln" d="M220,68 L220,110 L132,110 L132,132" marker-end="url(#e1a)"/>
  <text class="e1mut" x="140" y="128">ADD/MOD/DEL: RB-tree O(log n)</text>
  <path class="e1hl" d="M616,330 L616,306" marker-end="url(#e1r)"/>
  <text class="e1num" x="624" y="322">①</text>
  <path class="e1hl" d="M516,258 L492,258 L492,207 L445,207" marker-end="url(#e1r)"/>
  <text class="e1num" x="474" y="256">②</text>
  <path class="e1hl" d="M516,280 L492,280 L492,319 L370,319" marker-end="url(#e1r)"/>
  <text class="e1num" x="474" y="306">③</text>
  <path class="e1hl" d="M416,192 L416,150 L475,150 L475,70" marker-end="url(#e1r)"/>
  <text class="e1num" x="483" y="112">④</text>
</svg>

Red arrows show packet arrival: (1) softirq places data in the socket receive buffer and wakes its wait queue; (2) the wait callback follows a direct pointer to the `epitem` and links it onto `rdllist`; (3) it wakes a thread sleeping in `epoll_wait`; (4) the thread drains `rdllist` and returns to user space. The gray arrow is `epoll_ctl`, which mutates only the red-black tree.

### 2.1 `eventpoll`: Why Tree and Ready List Use Separate Locks {#eventpoll}

`epoll_create1` returns an fd backed by an anonymous kernel file whose private data is `eventpoll`:

```c
struct eventpoll {                  // simplified kernel struct
    struct mutex          mtx;      // serializes epoll_ctl, event delivery recheck, and teardown (may sleep)
    wait_queue_head_t     wq;       // threads sleeping in epoll_wait
    struct list_head      rdllist;  // ready list
    rwlock_t              lock;     // guards rdllist: non-sleeping lock usable in softirq (rwlock_t in 5.1+, spinlock_t in some versions)
    struct rb_root_cached rbr;      // red-black tree of all watched fds
    struct epitem        *ovflist;  // staging list for arrivals while epoll_wait copies (3.2)
};
```

1. **Two locks separate process context from softirq callbacks**
   - **`mtx` (mutex) serializes `epoll_ctl`, event delivery, and teardown**: Both `epoll_ctl` and `epoll_wait` (while rechecking items and copying events out) acquire `mtx` in process context, so those operations serialize against each other.
   - **`lock` (non-sleeping lock) guards `rdllist`**: Socket callbacks run in softirq context, which **must never sleep** (Linux 5.1+ uses `rwlock_t`, while some newer 6.x trees moved back to `spinlock_t`). **Splitting the locks ensures softirq callbacks never wait on `mtx`.**
2. **An epoll instance is itself a file**
   - **Nestable and self-cleaning**: It can be watched by another epoll instance and closed with `close()`, which tears down the tree and detaches every socket wait entry.

### 2.2 `epitem` and the Red-Black Tree: Used Only by `epoll_ctl` {#epitem-rbtree}

Each watched fd gets an `epitem` inserted into the red-black tree, keyed by `(file pointer, fd)`:

```c
struct epitem {                     // simplified
    struct rb_node      rbn;        // red-black tree node
    struct list_head    rdllink;    // ready-list link (reuses same object)
    struct epoll_filefd ffd;        // (file, fd) key for tree ordering
    struct eppoll_entry *pwqlist;   // wait entry attached to the watched socket (2.3)
    struct eventpoll   *ep;         // owning eventpoll instance
    struct epoll_event  event;      // watched event mask and user data
};
```

| Operation | Action on the red-black tree |
|---|---|
| `epoll_ctl(ADD)` | Search `(file, fd)`; return `EEXIST` if present, else insert |
| `epoll_ctl(MOD)` | Look up node and update watched event mask |
| `epoll_ctl(DEL)` | Look up node and remove it |
| Underlying file fully closed | Kernel automatically removes it from the tree |

1. **Why a red-black tree, and one `close` pitfall**
   - **The tree serves `epoll_ctl` only**: Managing tens of thousands of connections needs O(log n) lookup for add/modify/delete; **packet arrival never searches the tree**.
   - **`dup` / `fork` keeps an fd inside epoll after `close`**: Auto-removal triggers only when the underlying `struct file` refcount hits zero. If a child process still holds the socket, closing the parent's fd leaves it registered and epoll can keep reporting a closed fd number. **Always call `EPOLL_CTL_DEL` before `close`.**

### 2.3 The Registration Callback: Turning O(n) Scans Into O(1) Pointers {#wait-callback}

If packet arrival never searches the tree, how does the kernel find the right `epitem`? `epoll_ctl(ADD)` wires it up once:

```c
// epoll_ctl(ADD) simplified
epi = allocate epitem and insert into RB-tree;
revents = file->f_op->poll(file, &pt);
//   socket's poll calls poll_wait(file, socket->wq, &pt),
//   where epoll attaches a wait entry with callback = ep_poll_callback,
//   paired directly with epi, and leaves it on the socket's wait queue
if (revents matches watched events)     // data was already buffered at ADD time
    link epi onto rdllist and wake ep->wq;
```

1. **Same wait-queue mechanism as `select`/`poll`, done once instead of every loop**
   - **`select` and `poll` attach and detach on every call**: Every loop pays O(n) twice just to register and tear down wait entries.
   - **`epoll` attaches once at `ADD`**: The wait entry stays on the socket until `DEL` or final close. If data is already waiting when `ADD` runs, `epoll_wait` reports it immediately without waiting for another packet.

## 3. After a Packet Arrives {#packet-arrival}

### 3.1 Inside Softirq: Callback Appends to `rdllist` in O(1) {#softirq-callback}

After the NIC interrupt schedules softirq processing and the stack places data into the socket's receive buffer, the kernel invokes every callback on the socket's wait queue:

```c
static int ep_poll_callback(wait_queue_entry_t *wait, unsigned mode, int sync, void *key) {
    struct epitem *epi = ep_item_from_wait(wait);   // wait entry -> epitem: direct pointer, O(1)
    struct eventpoll *ep = epi->ep;
    if (!(epi->event.events & key_to_poll(key)))    // ignore unwatched events
        return 0;
    if (ep is currently being copied by epoll_wait) // 3.2: stage on ovflist
        append to ep->ovflist;
    else if (!ep_is_linked(epi))                    // link once onto rdllist
        list_add_tail(&epi->rdllink, &ep->rdllist);
    wake_up(&ep->wq);                               // wake one thread sleeping in epoll_wait
    return 1;
}
```

1. **Constant-time O(1) arrival path**
   - **No tree lookup, no loops**: socket -> wait entry -> `epitem` -> `eventpoll` are all direct pointers, ending in one doubly-linked list append.
   - **Typically runs on the NIC IRQ core**: Softirq, callback, and wakeup normally execute on the IRQ core (RPS or threaded NAPI can shift this work to another core), while the awakened application thread may run elsewhere.

### 3.2 `epoll_wait`: Drain Only the Ready List {#epoll-wait}

```c
// epoll_wait simplified
if (rdllist is empty) {
    timeout == 0 ? return 0 : sleep on ep->wq until callback or timeout;
}
splice rdllist into local txlist;          // arrivals during copy go to ovflist
for (epi in txlist, up to maxevents) {
    revents = file->f_op->poll(file);      // recheck: still actually ready?
    if (!revents) continue;                // another thread already drained it
    copy epoll_event to user array;
    if (EPOLLONESHOT)   disable item until next MOD;
    else if (!EPOLLET)  re-insert into rdllist;  // entire difference of LT (3.3)
}
merge ovflist back into rdllist;
```

1. **Three subtle design details**
   - **Splicing avoids holding the list lock while copying to user space**: User-space copies can page-fault and stall; moving `rdllist` to `txlist` frees the lock so softirq callbacks can keep appending to `ovflist` concurrently.
   - **Rechecking `poll` prevents stale wakeups**: Time passes between callback and wakeup; if another thread already read the socket, the stale item is skipped.
   - **Work scales purely with ready count k**: Whether the tree holds 100 or 100,000 connections, `epoll_wait` only touches the k ready items.

### 3.3 Level-Triggered (LT) vs. Edge-Triggered (ET): One Re-Insert Line {#lt-et}

That single `else if (!EPOLLET) re-insert into rdllist` line is the entire implementation difference between the two modes:

- **Level-triggered (LT, default)**: Put back on `rdllist` after reporting; the next `epoll_wait` checks again and keeps reporting as long as unread bytes remain.
- **Edge-triggered (ET, `EPOLLET`)**: Not put back; reported again only when new data arrives and fires `ep_poll_callback`.

Suppose 4 KiB arrives at once and you read only 1 KiB per turn:

<svg viewBox="0 0 760 236" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="With 4 KiB arriving and 1 KiB read per turn: LT reports on every epoll_wait; ET reports once, leaving 3 KiB idle until 2 KiB of new data arrives" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .e2bg  { fill: #fbfaf7; }
    .e2ink { fill: #1c1b18; font-size: 12.5px; }
    .e2mut { fill: #6b6558; font-size: 11.5px; }
    .e2ttl { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .e2ax  { stroke: #8c8577; stroke-width: 1.2; fill: none; }
    .e2arr { fill: #7aa2cf; }
    .e2yes { fill: #6f8f3f; }
    .e2no  { fill: #ffffff; stroke: #8c8577; stroke-width: 1.3; }
    .e2zz  { stroke: #c98a76; stroke-width: 6; stroke-linecap: round; fill: none; opacity: .55; }
    .e2tk  { stroke: #c9c2b4; stroke-width: 1; stroke-dasharray: 3 4; fill: none; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e2bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e2ink, :root:is([data-theme="dark"], [data-theme="black"]) .e2ttl { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e2mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e2ax { stroke: #6f685c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e2arr { fill: #6f9bd0; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e2yes { fill: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e2no { fill: #17161b; stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e2zz { stroke: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .e2tk { stroke: #3e3a33; }
  </style>
  <rect class="e2bg" x="0" y="0" width="760" height="236" rx="10"/>
  <path class="e2tk" d="M220,40 L220,200 M330,40 L330,200 M440,40 L440,200 M640,40 L640,200"/>
  <text class="e2mut" x="220" y="34" text-anchor="middle">epoll_wait</text>
  <text class="e2mut" x="330" y="34" text-anchor="middle">epoll_wait</text>
  <text class="e2mut" x="440" y="34" text-anchor="middle">epoll_wait</text>
  <text class="e2mut" x="640" y="34" text-anchor="middle">epoll_wait</text>
  <text class="e2ttl" x="20" y="66">Data arrival</text>
  <path class="e2ax" d="M130,62 L730,62"/>
  <path class="e2arr" d="M160,46 L172,62 L148,62 z"/>
  <text class="e2ink" x="160" y="84" text-anchor="middle">4 KiB</text>
  <path class="e2arr" d="M560,46 L572,62 L548,62 z"/>
  <text class="e2ink" x="560" y="84" text-anchor="middle">2 KiB</text>
  <text class="e2ttl" x="20" y="122">Level (LT)</text>
  <path class="e2ax" d="M130,118 L730,118"/>
  <circle class="e2yes" cx="220" cy="118" r="8"/><circle class="e2yes" cx="330" cy="118" r="8"/><circle class="e2yes" cx="440" cy="118" r="8"/><circle class="e2yes" cx="640" cy="118" r="8"/>
  <text class="e2mut" x="230" y="142">reports every time while 3, 2, 1 KiB remain</text>
  <text class="e2ttl" x="20" y="178">Edge (ET)</text>
  <path class="e2ax" d="M130,174 L730,174"/>
  <circle class="e2yes" cx="220" cy="174" r="8"/>
  <path class="e2zz" d="M330,174 L556,174"/>
  <circle class="e2no" cx="330" cy="174" r="8"/>
  <circle class="e2yes" cx="560" cy="174" r="8"/>
  <text class="e2mut" x="342" y="198">silent: 3 KiB stuck while thread sleeps</text>
  <text class="e2mut" x="568" y="198">reported on new arrival</text>
  <text class="e2mut" x="20" y="226">Filled dot = epoll_wait reported this fd; hollow dot &amp; red bar = silent until new data arrives.</text>
</svg>

```cpp
void drain(int fd) {                         // fd must be O_NONBLOCK for ET
    char buf[4096];
    for (;;) {
        ssize_t r = recv(fd, buf, sizeof buf, 0);
        if (r > 0) { on_data(fd, buf, r); continue; }
        if (r == 0) { epoll_ctl(ep, EPOLL_CTL_DEL, fd, nullptr); close(fd); return; }  // peer closed
        if (errno == EAGAIN || errno == EWOULDBLOCK) return;  // drained; wait for next arrival
        if (errno == EINTR) continue;                         // interrupted by signal, retry
        epoll_ctl(ep, EPOLL_CTL_DEL, fd, nullptr); close(fd); return;
    }
}
```

1. **Practical trade-offs**
   - **ET requires non-blocking fds and draining until `EAGAIN`**: Leaving bytes unread stalls that connection until new traffic arrives (deadlocking request/reply peers); a blocking fd would sleep forever on the final `recv`.
   - **LT is safer to write but can spin on unread data**: Unread bytes are reported again on the next call, but an fd you temporarily do not want to read (or a forgotten `EPOLLOUT`) fires on every loop.
   - **ET cuts redundant notifications, usually at the cost of one extra `EAGAIN` `recv` per ready fd** (for stream sockets, a short read smaller than the buffer size can also signal drained per `epoll(7)`).

## 4. Cost Breakdown: Syscalls, Wakeups, and Sync vs. Async {#cost}

### 4.1 A Syscall Is Not a Thread Switch {#syscall-vs-switch}

Calling `epoll_wait` or `recv` is often confused with a thread context switch, yet their costs differ by an order of magnitude:

1. **A syscall itself is cheap (~100–300 ns) and does not switch threads or processes**
   - **Same thread switches privilege rings in place**: Calling `epoll_ctl`, `epoll_wait`, or `recv` traps the current thread into kernel mode, executes kernel code, and returns. Once in kernel mode, the kernel mapping sits in the upper half of every process address space ([Process Map](/zh/ref/cpp-linux/#segments), Chinese), so the red-black tree and ready list are directly accessible—**no process switch and no thread switch**.
   - **Mitigations affect the exact cost**: On older Meltdown-affected Intel CPUs with KPTI enabled, user-mode page tables keep only a minimal trampoline, so every entry/exit switches the page-table base (`CR3`); PCID avoids a full TLB flush, but KPTI still adds overhead compared with AMD or hardware-mitigated CPUs.

2. **What is truly expensive is sleeping in `epoll_wait` and waking back up (microseconds + cold cache)**
   - **Real scheduler context switch**: When `rdllist` is empty, `epoll_wait` puts the thread to sleep and the scheduler runs something else. Later, a softirq callback wakes the thread and reschedules it onto a core, costing several microseconds.
   - **Cold L1/L2 caches**: Other tasks running while the thread slept evict its hot cache lines, turning the first parsing instructions after wakeup into cache misses.
   - **Bottom line**: **Crossing into the kernel is a few-hundred-nanosecond tax; sleeping and waking up is where the microseconds go.**

### 4.2 Syscall Budget of One Event-Loop Iteration {#loop-budget}

| Step in the loop | Syscalls | What the kernel does |
|---|---|---|
| `epoll_wait` | 1 per turn | Drain `rdllist`; sleep if empty |
| `recv` per ready fd | >= 1 per ready fd | Copy bytes from socket rx buffer into user `buf` |
| ET drain-to-empty check | usually +1 per ready fd | Confirm buffer is empty and return `EAGAIN` (skippable on short stream reads) |
| `epoll_ctl` | 1 on connect, 1 on close | Mutate RB-tree and wait entries (off the hot loop) |

1. **The bottleneck is usually the per-fd `recv` calls, not `epoll_wait`**
   - **`epoll_wait` amortizes across a batch**: One call returns k ready fds, making its per-connection cost tiny.
   - **Data copying still crosses the kernel per fd**: Every ready connection needs at least one `recv` (usually plus one `EAGAIN` probe under ET). With many connections sending small, frequent messages, most syscall time goes to `recv`, not `epoll_wait`.

### 4.3 Synchronous or Asynchronous: Separate the Two Axes {#sync-vs-async}

"Blocking vs. non-blocking" and "synchronous vs. asynchronous" answer **two different questions**:

1. **Axis 1 — Blocking vs. non-blocking: does the call wait when nothing is ready?**
   - **For the I/O call itself (e.g. `recv`)**: Blocking `recv` sleeps when the buffer is empty; non-blocking `recv` (`O_NONBLOCK`) returns `EAGAIN` immediately.
   - **For `epoll_wait` itself**: `timeout = -1` blocks until an event arrives; `timeout = 0` returns immediately (non-blocking); a positive value bounds the wait.

2. **Axis 2 — Synchronous vs. asynchronous: who copies bytes from the kernel into your `buf`?**
   - **Every network read has two phases**: Phase A waits for bytes to reach the kernel receive buffer; Phase B copies them into your user-space `buf`.
   - **`epoll` is synchronous (Reactor — readiness notification)**: `epoll_wait` handles only Phase A and tells you which fds will not block; **your thread still calls `recv` synchronously and waits for Phase B to finish**.
   - **`io_uring` / IOCP is asynchronous (Proactor — completion notification)**: You hand `buf` to the kernel up front; the kernel performs **both Phase A and Phase B** and notifies you once the data is already sitting in `buf`:

| Model | Does `recv`/submit block when empty? | Who copies bytes into `buf`? | Category |
|---|---|---|---|
| Blocking `recv` | Yes (thread sleeps) | App thread synchronously in `recv` | Synchronous blocking I/O |
| Non-blocking `recv` + `epoll` | `recv` does not; waiting sits in `epoll_wait` | App thread synchronously in `recv` | **Synchronous I/O multiplexing (Reactor)** |
| `io_uring` / IOCP | Submission returns immediately | Kernel copies in background, then notifies | **Asynchronous I/O (Proactor)** |

```cpp
// io_uring: submit the whole read and receive a completion notice
io_uring_prep_recv(sqe, fd, buf, sizeof buf, 0);
io_uring_submit(&ring);            // returns immediately after submission
io_uring_wait_cqe(&ring, &cqe);    // data is already copied into buf (cqe->res bytes)
```

- **Conclusion**: **`epoll` is synchronous I/O multiplexing**—it merges waiting across many fds into one syscall, while data movement remains synchronous.

## 5. Multithreading and Going Faster {#multithread-and-beyond}

### 5.1 Multiple Threads Waiting Together: Two Pitfalls {#multithread}

1. **Multiple threads sharing one `epoll` instance: use `EPOLLONESHOT` or per-fd ownership**
   - **How two threads end up reading one socket concurrently**: Waiting on `ep->wq` uses exclusive wakeups, so one event wakes one thread. However, both under LT (item re-inserted on `rdllist`) and under ET (new data arriving while the first thread is still handling the fd), a second thread can wake up and call `recv` on the same TCP stream concurrently—corrupting byte order.
   - **Fix**: Register with `EPOLLONESHOT` so the kernel disables the fd after reporting it once; the worker re-arms it with `epoll_ctl(MOD)` only after finishing (or assign each fd permanently to one I/O thread).

2. **Multiple `epoll` instances watching one listening socket: thundering herd**
   - **Symptom**: Every thread wakes on a single incoming connection, only one `accept` succeeds, and the rest waste CPU.
   - **Two standard fixes**: Add `EPOLLEXCLUSIVE` when registering the listener (Linux 4.5+, guarantees waking at least one waiter rather than all of them), or use `SO_REUSEPORT` so each thread binds its own listening socket and the kernel hashes incoming connections across them (see also the main/sub-Reactor split in [Socket Programming, section 4.4](/ref/socket-programming/#reactor)).

### 5.2 Going Even Lower: Busy Poll, `io_uring`, and Kernel Bypass {#kernel-bypass}

`epoll` makes waiting across thousands of connections cheap, yet each event still traverses the kernel stack, pays syscalls, and may sleep when idle. From shallowest to deepest bypass:

1. **Busy poll (`SO_BUSY_POLL` or epoll busy poll)**
   - **Eliminates sleep/wakeup**: Polls the NIC queue inside the kernel for tens of microseconds before sleeping, cutting interrupt and wakeup latency while keeping syscalls and the kernel stack.

2. **`io_uring`**
   - **Batched submission over shared rings**: User space and kernel communicate through shared submission and completion ring buffers; with `SQPOLL`, a kernel polling thread eliminates steady-state syscalls altogether.

3. **Kernel bypass (DPDK, `ef_vi`, OpenOnload)**
   - **DPDK delivers raw Ethernet frames with no TCP/IP stack**: Once a NIC is bound to DPDK, Linux stops managing it—TCP handshakes, ARP, and IGMP disappear. Hot UDP market-data feeds remain simple (strip 14 B Ethernet + IPv4 + 8 B UDP in user space), while ARP/IGMP rely on static switch config or user-space frames.
   - **Standard hot/cold split**: Dedicate one NIC to DPDK for hot UDP feeds and leave a second normal NIC on Linux for standard TCP sockets (retransmission, control, monitoring), or use hardware flow bifurcation (such as Mellanox `mlx5`) to split feeds from control traffic on one NIC.
   - **Low-latency TCP via user-space stacks**: Vendor bypass libraries like **OpenOnload** or **ExaSOCK** intercept standard `socket`/`epoll` calls via `LD_PRELOAD` with almost no code changes; open-source stacks (**F-Stack**, Seastar, mTCP) run over DPDK. For DPDK's four pillars, route comparison, and order-book implementation, see [Kernel Bypass and DPDK](/ref/kernel-bypass-dpdk/).

In one line, `epoll`'s design is: **move O(n) registration from every wait to connection setup, and replace arrival-time search with an O(1) pointer callback.** The red-black tree serves `epoll_ctl`, the ready list serves `epoll_wait`, and the wait queue tracks sleepers, so every loop pays only for the fds that are actually ready.
