---
title: "epoll：红黑树、就绪链表和回调"
date: 2026-11-02
lastmod: 2026-12-25
slug: "epoll-internals"
description: "一个线程要同时等几千个连接，select 和 poll 每次调用都把全部 fd 交给内核挨个查一遍。epoll 把“登记”和“等待”拆开：登记的 fd 放进内核里的一棵红黑树，只有 epoll_ctl 会碰它；登记时在每个 socket 上挂一个回调，数据到了，回调顺着指针把这一项挂上就绪链表；epoll_wait 只看这条链表。再讲水平触发和边缘触发的差别、每一步进不进内核、epoll 为什么算同步 IO，以及想再省还有哪些办法。"
summary: "epoll 在内核里有三样东西：红黑树记着关注哪些 fd，只给 epoll_ctl 用；就绪链表记着哪些 fd 现在有事，回调往里挂，epoll_wait 从里取；等待队列记着谁睡在 epoll_wait 里。事件来的时候不查树，靠的是登记时挂在 socket 上的那个指针。所以连接再多，每一圈事件循环的开销只看真正有事件的那几个；但每一次 epoll_wait、每一次 recv 仍然是一次系统调用。"
toc: true
math: false
group: cpplinux
topic: proc
weight: 117
aliases: ["/posts/epoll-internals/"]
---

一个 Web 或消息服务器常同时连着几千上万个客户端。如果每条连接开一个线程阻塞在 `recv` 上，线程栈和上下文切换很快会拖垮机器（[socket 编程 4.2 节](/zh/ref/socket-programming/#thread-per-conn)）。所以主流做法是**一个线程同时盯很多条连接，谁有数据就处理谁**。核心问题立刻变成：怎么花极小的代价，知道几千个连接里此刻究竟是哪几个有数据？

## 1. 一个线程等很多个连接 {#why-multiplex}

### 1.1 IO 多路复用：用一次系统调用问清全部 fd {#multiplexing}

1. **为什么不能自己循环非阻塞 `recv`**
   - **绝大部分调用都在白跑**：把几千个 socket 设成非阻塞、挨个调 `recv`，空闲连接会返回 `EAGAIN`，但每一次 `recv` 都是一次系统调用；一万条连接里只有十条有数据时，99.9% 的系统调用全在空转。
   - **多路复用的解法**：把“等哪几个 fd 有数据”交给内核一次性判断，只对内核挑出来的活跃连接调用 `recv`。`select`、`poll`、`epoll` 都是这套思路，区别只在**每次问内核要付多少代价**。

### 1.2 select 和 poll：为什么连接一多就慢 {#select-poll}

```cpp
std::vector<pollfd> fds = /* 每个连接一项，events = POLLIN */;
for (;;) {
    poll(fds.data(), fds.size(), -1);   // 整个数组拷进内核，内核逐个检查
    for (auto& p : fds)                 // 回来以后用户态再全扫一遍
        if (p.revents & POLLIN) handle(p.fd);
}
```

1. **每次调用都要重复做四遍 O(n) 的活**
   - **拷贝全部列表**：每次进入 `poll`，都要把包含全部 n 个 fd 的数组从用户态拷进内核。
   - **逐个检查并挂等待项**：内核遍历这 n 个 fd，逐个调用它的 `poll` 方法，并在未找到已就绪 fd 且需要休眠（`timeout != 0`）时往每个 socket 的等待队列上挂等待项（这样之后任一 socket 来数据都能唤醒当前线程）。
   - **醒来后逐个摘除再拷回**：线程被唤醒后，内核再逐个复查并把刚挂上的等待项全部摘掉，最后把结果拷回用户态。
   - **用户态再全扫一遍**：应用代码还得从头到尾遍历数组，才能找出是哪几个 fd 置了 `POLLIN`。
   - **`select` 还有额外上限**：它用位图代替数组，扫描范围跟最大 fd 编号走，且默认受 `FD_SETSIZE = 1024` 限制。

2. **性能根因**
   - **开销跟总连接数 n 绑定，而不是跟活跃事件数 k 绑定**：连着 10,000 个连接、此刻只有 10 个有数据，每次调用照样做 10,000 份登记、摘除和扫描。

### 1.3 epoll：把“登记”和“等待”彻底拆开 {#epoll-api}

既然关注哪些连接很少变化，就没必要每次等待都重新报一遍全名单。epoll 把这件事拆成三个接口：

```cpp
int ep = epoll_create1(EPOLL_CLOEXEC);      // 建一个 epoll 实例（它本身也是 fd）

epoll_event ev{};
ev.events = EPOLLIN | EPOLLET;               // 关心可读，边缘触发（3.3）
ev.data.fd = conn;                           // 事件回来时原样带回，认出是哪条连接
epoll_ctl(ep, EPOLL_CTL_ADD, conn, &ev);     // 建连时登记一次

epoll_event evs[64];
for (;;) {
    int n = epoll_wait(ep, evs, 64, -1);     // 只返回就绪的，一次最多 64 个
    for (int i = 0; i < n; ++i)
        drain(evs[i].data.fd);               // 读到 EAGAIN 为止（3.3）
}
```

<svg viewBox="0 0 760 236" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="select 和 poll 每次调用都要拷贝、检查、摘除全部 n 个 fd；epoll_wait 每次只看就绪链表，处理就绪的 k 个" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="e0ttl" x="24" y="30">select / poll：每调一次</text>
  <rect class="e0n" x="24" y="44" width="128" height="48" rx="6"/>
  <text class="e0ink" x="36" y="64">n 个 fd</text>
  <text class="e0ink" x="36" y="82">拷进内核</text>
  <rect class="e0n" x="172" y="44" width="150" height="48" rx="6"/>
  <text class="e0ink" x="184" y="64">逐个问就绪没有，</text>
  <text class="e0ink" x="184" y="82">挂等待项（n 次）</text>
  <rect class="e0g" x="342" y="44" width="110" height="48" rx="6"/>
  <text class="e0ink" x="354" y="64">没就绪就睡，</text>
  <text class="e0ink" x="354" y="82">等人叫醒</text>
  <rect class="e0n" x="472" y="44" width="134" height="48" rx="6"/>
  <text class="e0ink" x="484" y="64">逐个再查一遍，</text>
  <text class="e0ink" x="484" y="82">摘等待项（n 次）</text>
  <rect class="e0n" x="626" y="44" width="110" height="48" rx="6"/>
  <text class="e0ink" x="638" y="64">拷回去，用户</text>
  <text class="e0ink" x="638" y="82">再扫一遍（n）</text>
  <path class="e0ln" d="M152,68 L170,68" marker-end="url(#e0a)"/>
  <path class="e0ln" d="M322,68 L340,68" marker-end="url(#e0a)"/>
  <path class="e0ln" d="M452,68 L470,68" marker-end="url(#e0a)"/>
  <path class="e0ln" d="M606,68 L624,68" marker-end="url(#e0a)"/>
  <text class="e0ttl" x="24" y="128">epoll_wait：每调一次（登记早在 epoll_ctl 时做完了）</text>
  <rect class="e0k" x="24" y="142" width="128" height="48" rx="6"/>
  <text class="e0ink" x="36" y="162">看一眼</text>
  <text class="e0ink" x="36" y="180">就绪链表</text>
  <rect class="e0g" x="172" y="142" width="150" height="48" rx="6"/>
  <text class="e0ink" x="184" y="162">空的：睡，</text>
  <text class="e0ink" x="184" y="180">等回调叫醒</text>
  <rect class="e0k" x="342" y="142" width="264" height="48" rx="6"/>
  <text class="e0ink" x="354" y="162">不空：只处理链上的 k 个，</text>
  <text class="e0ink" x="354" y="180">拷 k 个事件回去</text>
  <path class="e0ln" d="M152,166 L170,166" marker-end="url(#e0a)"/>
  <path class="e0ln" d="M322,166 L340,166" marker-end="url(#e0a)"/>
  <text class="e0mut" x="24" y="218">n = 关注的连接数，k = 这一次就绪的个数。红框的活跟着 n 涨，绿框的活跟着 k 涨；连接多、活跃的少时，k 远小于 n。</text>
</svg>

- **核心分工**：`epoll_ctl` 只在连接建立和关闭时调用；`epoll_wait` 每圈只从内核取回真正就绪的那 k 个事件，连接数 n 再大也不再重复拷贝和遍历全量 fd。

## 2. 内核里的三样数据结构与分工 {#kernel-structs}

一个 epoll 实例在内核里对应一个 `struct eventpoll`，核心只有三样东西：**红黑树**（存全部关注 fd）、**就绪链表**（存此刻有数据的 fd）、**等待队列**（存睡在 `epoll_wait` 里的线程）；被关注的 socket 上还挂着一个指向对应节点的等待项。

<svg viewBox="0 0 760 430" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="epoll 的内核结构：用户线程通过 epoll_ctl 改红黑树，通过 epoll_wait 取就绪链表；数据到达时软中断唤醒 socket 的等待队列，等待项上的回调顺着指针把 epitem 挂到就绪链表尾，再叫醒睡在 epoll 等待队列里的线程" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="e1ttl" x="28" y="38">用户态</text>
  <rect class="e1box" x="110" y="30" width="220" height="38" rx="6"/>
  <text class="e1ink" x="122" y="54">epoll_ctl(ADD / MOD / DEL)</text>
  <rect class="e1box" x="400" y="30" width="150" height="38" rx="6"/>
  <text class="e1ink" x="412" y="54">epoll_wait(…)</text>
  <path class="e1dash" d="M16,92 L744,92"/>
  <text class="e1mut" x="744" y="88" text-anchor="end">系统调用：同一个线程切到内核态</text>
  <rect class="e1krn" x="16" y="100" width="728" height="314" rx="8"/>
  <text class="e1ttl" x="28" y="122">内核态</text>
  <rect class="e1ep" x="32" y="134" width="448" height="264" rx="8"/>
  <text class="e1ttl" x="44" y="156">eventpoll（一个 epoll 实例）</text>
  <text class="e1mut" x="44" y="180">红黑树：关注的全部 fd（epitem）</text>
  <path class="e1ln" d="M132,212 L92,250 M132,212 L172,250 M92,250 L116,288 M172,250 L148,288"/>
  <circle class="e1nd" cx="132" cy="212" r="15"/><text class="e1ink" x="132" y="217" text-anchor="middle">7</text>
  <circle class="e1nd" cx="92" cy="250" r="15"/><text class="e1ink" x="92" y="255" text-anchor="middle">3</text>
  <circle class="e1nd" cx="172" cy="250" r="15"/><text class="e1ink" x="172" y="255" text-anchor="middle">12</text>
  <circle class="e1nd" cx="116" cy="288" r="15"/><text class="e1ink" x="116" y="293" text-anchor="middle">5</text>
  <circle class="e1nd" cx="148" cy="288" r="15"/><text class="e1ink" x="148" y="293" text-anchor="middle">9</text>
  <text class="e1mut" x="44" y="326">按（file, fd）排序；</text>
  <text class="e1mut" x="44" y="342">只有 epoll_ctl 和关闭文件时碰它</text>
  <text class="e1mut" x="236" y="180">就绪链表 rdllist</text>
  <rect class="e1box" x="236" y="192" width="70" height="30" rx="5"/>
  <text class="e1ink" x="246" y="212">rdllist</text>
  <rect class="e1hot" x="322" y="192" width="52" height="30" rx="5"/>
  <text class="e1ink" x="334" y="212">fd 3</text>
  <rect class="e1hot" x="390" y="192" width="52" height="30" rx="5"/>
  <text class="e1ink" x="402" y="212">fd 7</text>
  <path class="e1ln" d="M306,207 L320,207" marker-end="url(#e1a)"/>
  <path class="e1ln" d="M374,207 L388,207" marker-end="url(#e1a)"/>
  <text class="e1mut" x="236" y="242">链上是现在有事的 epitem，和树里</text>
  <text class="e1mut" x="236" y="258">是同一个对象，多一个链节 rdllink</text>
  <text class="e1mut" x="236" y="292">等待队列 wq：睡在 epoll_wait 里的线程</text>
  <rect class="e1box" x="236" y="304" width="132" height="30" rx="5"/>
  <text class="e1ink" x="248" y="324">线程 A（睡着）</text>
  <text class="e1mut" x="44" y="384">树给 epoll_ctl 用，链表给 epoll_wait 用，wq 记着谁在等。</text>
  <rect class="e1sk" x="504" y="134" width="224" height="170" rx="8"/>
  <text class="e1ttl" x="516" y="156">socket（fd 7）</text>
  <rect class="e1box" x="516" y="168" width="200" height="30" rx="5"/>
  <text class="e1ink" x="528" y="188">接收缓冲区</text>
  <text class="e1mut" x="516" y="220">socket 的等待队列：</text>
  <rect class="e1box" x="516" y="228" width="200" height="62" rx="5"/>
  <text class="e1ink" x="528" y="248">epoll 登记时挂的等待项</text>
  <text class="e1mut" x="528" y="266">回调 = ep_poll_callback</text>
  <text class="e1mut" x="528" y="282">能直接找回 fd 7 的 epitem</text>
  <rect class="e1box" x="504" y="330" width="224" height="68" rx="8"/>
  <text class="e1ink" x="516" y="352">网卡 → 中断 → 软中断</text>
  <text class="e1mut" x="516" y="370">把数据放进接收缓冲区，</text>
  <text class="e1mut" x="516" y="386">唤醒 socket 的等待队列</text>
  <path class="e1ln" d="M220,68 L220,110 L132,110 L132,132" marker-end="url(#e1a)"/>
  <text class="e1mut" x="140" y="128">增删改：按 (file, fd) 查树，O(log n)</text>
  <path class="e1hl" d="M616,330 L616,306" marker-end="url(#e1r)"/>
  <text class="e1num" x="624" y="322">①</text>
  <path class="e1hl" d="M516,258 L492,258 L492,207 L445,207" marker-end="url(#e1r)"/>
  <text class="e1num" x="474" y="256">②</text>
  <path class="e1hl" d="M516,280 L492,280 L492,319 L370,319" marker-end="url(#e1r)"/>
  <text class="e1num" x="474" y="306">③</text>
  <path class="e1hl" d="M416,192 L416,150 L475,150 L475,70" marker-end="url(#e1r)"/>
  <text class="e1num" x="483" y="112">④</text>
</svg>

红色箭头是数据包到达后的完整链路：① 软中断把数据写入 socket 接收缓冲并唤醒其等待队列；② 等待项上的回调顺着指针找到 `epitem`，挂到就绪链表尾；③ 唤醒睡在 `epoll_wait` 的线程；④ 线程醒来从就绪链表取走事件返回用户态。灰色箭头是 `epoll_ctl`，只修改红黑树。

### 2.1 eventpoll：为什么树和链表用两把不同的锁 {#eventpoll}

`epoll_create1` 返回的 fd 指向一个内核匿名文件，文件的私有数据就是 `eventpoll`：

```c
struct eventpoll {                  // 内核核心字段示意
    struct mutex          mtx;      // 串行化 epoll_ctl、事件派发复查与销毁（进程上下文，可睡眠）
    wait_queue_head_t     wq;       // 睡在 epoll_wait 里的线程等待队列
    struct list_head      rdllist;  // 就绪链表
    rwlock_t              lock;     // 保护就绪链表：自旋类锁，软中断里也能拿（5.1+ 为 rwlock_t，部分版本为 spinlock_t）
    struct rb_root_cached rbr;      // 红黑树：全部关注的 fd
    struct epitem        *ovflist;  // epoll_wait 拷贝期间的新就绪项暂存链表（3.2）
};
```

1. **两把锁按执行上下文分开，软中断回调永不等 `mtx`**
   - **`mtx`（互斥锁）保护红黑树与事件派发**：`epoll_ctl` 改树、`epoll_wait` 复查并拷出事件以及关闭清理都会在进程上下文里持有它（因此 `epoll_ctl` 和 `epoll_wait` 之间会互相串行）。
   - **`lock`（自旋类锁）保护就绪链表**：由网卡软中断里的回调操作，软中断**绝对不能睡眠**，只能用不睡眠的自旋类锁（Linux 5.1 起改为 `rwlock_t`，较新版本内核也有改回 `spinlock_t` 的实现）。**拆分之后，软中断回调挂入就绪链表绝不会阻塞在 `mtx` 上。**
2. **epoll 实例本身也是文件**
   - **支持嵌套与自动清理**：它既能被另一个 epoll 监控，也能用 `close` 关闭（关闭时内核自动拆掉整棵树和挂在各 socket 上的等待项）。

### 2.2 epitem 与红黑树：只在 `epoll_ctl` 时才查 {#epitem-rbtree}

每关注一个 fd，内核创建一个 `epitem` 挂进红黑树，按 `(file 指针, fd)` 排序：

```c
struct epitem {                     // 核心字段示意
    struct rb_node      rbn;        // 挂在红黑树上
    struct list_head    rdllink;    // 就绪时挂进 rdllist 的链节（同一对象复用）
    struct epoll_filefd ffd;        // (file, fd) 键，红黑树按此排序
    struct eppoll_entry *pwqlist;   // 挂在目标 socket 等待队列上的等待项（2.3）
    struct eventpoll   *ep;         // 反向指向所属的 eventpoll 实例
    struct epoll_event  event;      // 关心的事件掩码和用户 data
};
```

| 操作 | 红黑树上的动作 |
|---|---|
| `epoll_ctl(ADD)` | 按 `(file, fd)` 查重（已存在报 `EEXIST`），否则插入新节点 |
| `epoll_ctl(MOD)` | 查到节点并修改关心的事件掩码 |
| `epoll_ctl(DEL)` | 查到节点并移除 |
| 底层打开文件彻底关闭 | 内核自动将其从树中删除 |

1. **为什么用红黑树，以及一个容易踩的 `close` 坑**
   - **红黑树只为 `epoll_ctl` 服务**：管理数万条连接时，增删改查需要 O(log n) 定位；**数据包到达时绝不查这棵树**。
   - **被 `dup` / `fork` 共享的 fd 不会随单次 `close` 退出 epoll**：内核只在底层 `struct file` 引用计数归零时才自动清理 `epitem`。若子进程还持有该连接，父进程直接 `close(fd)` 后 epoll 仍会继续报出这个已关闭的 fd 号；**稳妥做法是先 `EPOLL_CTL_DEL`，再 `close`**。

### 2.3 登记时挂载的回调：把 O(n) 轮询变成 O(1) 指针通知 {#wait-callback}

事件到达时不查树，内核怎么知道该把哪个 `epitem` 放进就绪链表？秘密全在 `epoll_ctl(ADD)` 多做的那一步：

```c
// epoll_ctl(ADD) 核心流程示意
epi = 新建 epitem 并插入红黑树;
revents = 调用该文件的 poll 方法(file, &pt);
//   socket 的 poll 会调 poll_wait(file, socket->wq, &pt)，
//   epoll 借此分配一个等待项：回调设为 ep_poll_callback，并与 epi 绑在一起，
//   然后长期挂进该 socket 的等待队列
if (revents 命中关心的事件)             // 登记瞬间缓冲区里就已经有数据
    把 epi 挂上 rdllist，并唤醒 ep->wq;
```

1. **epoll 真正省掉的不是底层机制，而是重复挂摘的次数**
   - **`select` / `poll` 走的是同一套等待队列**：但它们每次调用都要把 n 个等待项全挂一遍、返回前再全摘一遍。
   - **epoll 只在 `ADD` 时挂一次**：等待项长期留在 socket 上直到 `DEL` 或关闭；另外，如果 `ADD` 时缓冲区里本来就有数据，不需要等下一个新包，下一次 `epoll_wait` 立刻就能拿到它。

## 3. 一个包到达以后 {#packet-arrival}

### 3.1 软中断里：回调顺着指针 O(1) 挂上就绪链表 {#softirq-callback}

网卡收到包后经硬中断触发软中断跑协议栈，把数据放进 socket 接收缓冲区，随后依次执行该 socket 等待队列上的回调：

```c
static int ep_poll_callback(wait_queue_entry_t *wait, unsigned mode, int sync, void *key) {
    struct epitem *epi = ep_item_from_wait(wait);   // 等待项 → epitem：直接指针偏移 O(1)
    struct eventpoll *ep = epi->ep;
    if (!(epi->event.events & key_to_poll(key)))    // 非关注事件直接忽略
        return 0;
    if (ep 正在被 epoll_wait 拷贝)                   // 3.2：先挂到临时 ovflist
        挂进 ep->ovflist;
    else if (!ep_is_linked(epi))                    // 避免重复挂入就绪链表
        list_add_tail(&epi->rdllink, &ep->rdllist);
    wake_up(&ep->wq);                               // 唤醒睡在 epoll_wait 的线程
    return 1;
}
```

1. **为什么事件到达时的开销是常数 O(1)**
   - **全程零查树、零遍历**：从 socket → 等待项 → `epitem` → `eventpoll` 全靠内存指针直跳，最后做一次双向链表尾插。
   - **默认跑在处理网卡中断的 CPU 核上**：软中断、回调和唤醒通常在中断核执行（开启 RPS 或 threaded NAPI 时可能转交其他核），被唤醒的应用线程则可能调度在另一颗核上。

### 3.2 `epoll_wait`：只扫就绪链表，不碰红黑树 {#epoll-wait}

```c
// epoll_wait 取事件核心流程示意
if (rdllist 为空) {
    timeout == 0 ? 立刻返回 0 : 挂进 ep->wq 休眠，等回调唤醒或超时;
}
将 rdllist 整条摘下记作 txlist;            // 拷贝期间的新就绪项先暂存 ovflist
for (epi : txlist，最多 maxevents 个) {
    revents = 再调一次该文件的 poll 方法;     // 复查：此刻缓冲区是否真的还有数据
    if (!revents) continue;                // 已被其他线程读空则跳过
    拷贝 epoll_event 到用户态数组;
    if (EPOLLONESHOT)   禁用该项，等下次 MOD 重新激活;
    else if (!EPOLLET)  重新放回 rdllist;    // 水平触发的核心就这一行（3.3）
}
把 ovflist 里的条目合并回 rdllist;
```

1. **三个容易被忽略的设计细节**
   - **先整条摘下再拷贝，避免长时间锁死软中断**：拷贝事件到用户态可能触发缺页而变慢；摘下 `txlist` 后释放链表锁，拷贝期间软中断里新到的事件先挂进 `ovflist`，两者互不卡死。
   - **回报用户前再调一次 `poll` 复查**：从回调挂链到线程醒来之间存在时间差，数据可能已被其他线程读走；复查能避免上报已经读空的假事件。
   - **复杂度只看本次就绪数 k**：无论红黑树里挂了 100 个还是 100,000 个连接，`epoll_wait` 都只处理链上的 k 项。

### 3.3 水平触发（LT）与边缘触发（ET）：差在那一行“放回链表” {#lt-et}

3.2 代码里 `else if (!EPOLLET) 重新放回 rdllist` 就是两种模式的全部源码差别：

- **水平触发（LT，默认）**：报完放回就绪链表，下次 `epoll_wait` 再复查——只要缓冲区里还剩数据就继续报。
- **边缘触发（ET，`EPOLLET`）**：报完不放回，除非后面有新数据到达重新触发 `ep_poll_callback`，否则再也不报。

假设连接一次性来了 4 KiB 数据，而你每次只读 1 KiB：

<svg viewBox="0 0 760 236" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="来了 4 KiB、每次只读 1 KiB 时：水平触发每次 epoll_wait 都报；边缘触发报一次以后，剩下的 3 KiB 一直没人管，直到 2 KiB 新数据到达才再报" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="e2ttl" x="20" y="66">数据到达</text>
  <path class="e2ax" d="M130,62 L730,62"/>
  <path class="e2arr" d="M160,46 L172,62 L148,62 z"/>
  <text class="e2ink" x="160" y="84" text-anchor="middle">4 KiB</text>
  <path class="e2arr" d="M560,46 L572,62 L548,62 z"/>
  <text class="e2ink" x="560" y="84" text-anchor="middle">2 KiB</text>
  <text class="e2ttl" x="20" y="122">水平触发</text>
  <path class="e2ax" d="M130,118 L730,118"/>
  <circle class="e2yes" cx="220" cy="118" r="8"/><circle class="e2yes" cx="330" cy="118" r="8"/><circle class="e2yes" cx="440" cy="118" r="8"/><circle class="e2yes" cx="640" cy="118" r="8"/>
  <text class="e2mut" x="230" y="142">每次都报：缓冲区里还剩 3、2、1 KiB，读完为止</text>
  <text class="e2ttl" x="20" y="178">边缘触发</text>
  <path class="e2ax" d="M130,174 L730,174"/>
  <circle class="e2yes" cx="220" cy="174" r="8"/>
  <path class="e2zz" d="M330,174 L556,174"/>
  <circle class="e2no" cx="330" cy="174" r="8"/>
  <circle class="e2yes" cx="560" cy="174" r="8"/>
  <text class="e2mut" x="342" y="198">不报，线程睡着：剩下的 3 KiB 没人管</text>
  <text class="e2mut" x="568" y="198">新数据到了才再报</text>
  <text class="e2mut" x="20" y="226">实心点 = 这次 epoll_wait 报了这个 fd；空心点和红条 = 没报，线程一直睡到新数据到达。</text>
</svg>

```cpp
void drain(int fd) {                         // ET 下 fd 必须已设 O_NONBLOCK
    char buf[4096];
    for (;;) {
        ssize_t r = recv(fd, buf, sizeof buf, 0);
        if (r > 0) { on_data(fd, buf, r); continue; }
        if (r == 0) { epoll_ctl(ep, EPOLL_CTL_DEL, fd, nullptr); close(fd); return; }  // 对端关闭
        if (errno == EAGAIN || errno == EWOULDBLOCK) return;  // 彻底读空，等下次新数据
        if (errno == EINTR) continue;                         // 被信号打断，重试
        epoll_ctl(ep, EPOLL_CTL_DEL, fd, nullptr); close(fd); return;
    }
}
```

1. **工程取舍怎么选**
   - **ET 必须配非阻塞 fd 并循环读到 `EAGAIN`**：漏读半截就会像上图红条那样永远无人理会，对端若在等回包两边一起死等；若用阻塞 fd，读空最后那次 `recv` 会把整个事件循环睡死。
   - **LT 不容易写错，但可能反复唤醒**：没读完下次还会提醒；代价是对一个有数据但暂时不想消费的 fd（或写缓冲长期有空位却忘了摘掉 `EPOLLOUT`），每次 `epoll_wait` 都会反复报它导致空转。
   - **ET 减少无效回报，但常需多一次探测系统调用**：一般要多调一次返回 `EAGAIN` 的 `recv` 才能确认读空（不过对 TCP 流式 socket，如果一次 `recv` 返回的字节数小于请求缓冲区长度，按 `epoll(7)` 也可直接判定已读空而省掉这次探测）。

## 4. 代价：哪一步进内核、耗时大头在哪、同步还是异步 {#cost}

### 4.1 别把“系统调用”和“线程切换”混为一谈 {#syscall-vs-switch}

很多人以为调一次 `epoll_wait` 或 `recv` 就会触发线程切换，其实两者代价差了一个数量级：

1. **系统调用本身很便宜（百 ns 级），不换线程也不换进程**
   - **同一条线程原地切特权级**：调 `epoll_ctl`、`epoll_wait`、`recv` 时，只是当前线程从用户态切进内核态执行一段代码再切回来。进入内核态后内核地址空间映射到每个进程虚拟地址的高端（见 [进程地图](/zh/ref/cpp-linux/#segments)），红黑树和就绪链表直接可见，**不需要切进程，也不需要切线程**。
   - **典型耗时约 100–300 ns**：具体取决于 CPU 与安全缓解措施。老款受 Meltdown 影响的 Intel CPU 开启 KPTI 后，用户态页表仅保留极小入口段，每次进出内核需先切换页表基址（`CR3`），开 PCID 可避免清空整个 TLB，但仍比不开 KPTI 的 AMD 或已硬件免疫的新款 CPU 更贵。

2. **真正贵的是 `epoll_wait` 睡下去再被唤醒（微秒级 + 缓存变冷）**
   - **触发真正的调度切换**：当就绪链表为空、`epoll_wait` 挂起休眠时，当前线程会被调度器切出 CPU；等软中断回调再把它唤醒并重新调度回核心，仅调度往返就要几微秒。
   - **隐性代价是 L1/L2 缓存变冷**：休眠期间别的进程或内核任务运行在同一颗核上，把你的热缓存行挤出去了；线程醒来开始解包时，前面一大串访存全是 cache miss。
   - **一句话结论**：**进内核本身只是百 ns 的固定税；真正拉高延迟和抖动的是休眠再唤醒。**

### 4.2 算清一圈事件循环的系统调用账 {#loop-budget}

| 这一圈里的动作 | 系统调用次数 | 内核里实际干了什么 |
|---|---|---|
| `epoll_wait` | 每圈 1 次 | 取就绪链表；空了就挂起休眠 |
| 对每个就绪 fd 调 `recv` | 每个就绪 fd 至少 1 次 | 把数据从内核接收缓冲拷到用户 `buf` |
| ET 模式下确认读空 | 通常每个就绪 fd 多 1 次 | 发现缓冲区空返回 `EAGAIN`（流式短读可省略） |
| `epoll_ctl` | 建连、关连各 1 次 | 修改红黑树与等待项（热循环里不调用） |

1. **瓶颈往往不在 `epoll_wait`，而在后面的逐个 `recv`**
   - **`epoll_wait` 可以一次带回一批事件**：把 1 次系统调用摊到 k 个连接上，单连接成本很低。
   - **但搬数据仍要逐个进内核**：每个就绪 fd 至少还要调 1 次 `recv`（ET 下通常再多 1 次探测 `EAGAIN`）。当连接多、消息小而密时，大部分系统调用时间其实花在 `recv` 上，而不是 `epoll_wait` 上。

### 4.3 同步还是异步：先把两把尺子拆开看 {#sync-vs-async}

“阻塞/非阻塞”和“同步/异步”经常被混成一团，其实它们问的是**完全不同的两个问题**：

1. **第一把尺：阻塞 vs 非阻塞——问“没数据时调用卡不卡住”**
   - **针对具体的 IO 调用（如 `recv`）**：默认阻塞 `recv` 在缓冲区为空时挂起线程；设了 `O_NONBLOCK` 的非阻塞 `recv` 立刻返回 `EAGAIN`。
   - **针对 `epoll_wait` 本身**：传 `timeout = -1` 没事件就睡（阻塞），传 `timeout = 0` 立刻返回（非阻塞），传正数则限时等待。

2. **第二把尺：同步 vs 异步——问“把数据从内核拷到用户 `buf` 是谁做的”**
   - **一次读网络包分两步**：步骤 A 等包到达内核接收缓冲，步骤 B 把字节从内核拷进你的用户态 `buf`。
   - **`epoll` 是同步（Reactor，就绪通知）**：`epoll_wait` 只替你做步骤 A，通知你“这几个 fd 现在去读不会卡”；**步骤 B 仍要你的线程自己调 `recv`，原地等着内核拷完进 `buf` 才返回**。
   - **`io_uring` / IOCP 是异步（Proactor，完成通知）**：你提前把 `buf` 交给内核，内核**把步骤 A 和步骤 B 全包了**，等数据已经躺在你的 `buf` 里才通知你直接用：

| 模型 | 没数据时 `recv`/提交会不会卡住 | 数据拷贝到 `buf` 由谁做 | 归类 |
|---|---|---|---|
| 阻塞 `recv` | 会（挂起线程） | 应用线程同步调 `recv` 拷贝 | 同步阻塞 IO |
| 非阻塞 `recv` + `epoll` | `recv` 不卡；等待集中在 `epoll_wait` | 应用线程醒来后同步调 `recv` 拷贝 | **同步 IO 多路复用（Reactor）** |
| `io_uring` / IOCP | 提交请求立刻返回，不卡 | 内核后台完成拷贝再通知完成 | **异步 IO（Proactor）** |

```cpp
// io_uring：把“读进 buf”整件事交给内核，做好再通知
io_uring_prep_recv(sqe, fd, buf, sizeof buf, 0);
io_uring_submit(&ring);            // 提交完立刻返回
io_uring_wait_cqe(&ring, &cqe);    // 拿到完成通知时，数据已经在 buf 里（共 cqe->res 字节）
```

- **结论**：**epoll 是“同步 IO 多路复用”**——它把多条连接的“等待”合并到一次系统调用里，但真正搬运数据依然由用户线程同步调用 `recv` 完成。

## 5. 多线程协作，以及怎么再压低延迟 {#multithread-and-beyond}

### 5.1 多个线程一起等：两个并发坑与解法 {#multithread}

1. **多线程共用同一个 `epoll` 实例：必须配 `EPOLLONESHOT` 或按连接归属单线程**
   - **为什么会两个线程同时读同一条连接**：多个线程睡在同一个 `ep->wq` 上时，单次事件默认只唤醒一个线程（独占等待）；但无论是水平触发（LT 下条目放回 `rdllist`）还是边缘触发（ET 下处理期间又有新包到达再次挂链），都可能立刻唤醒第二个线程，导致两个线程同时对同一条 TCP 流调 `recv` 把字节顺序读乱。
   - **解法**：登记时加上 `EPOLLONESHOT`——报出一次后内核自动禁用该项，等当前线程彻底处理完，再显式用 `epoll_ctl(MOD)` 重新打开（或改为每条连接固定归属单个 IO 线程）。

2. **多个 `epoll` 实例共用同一个监听 socket：惊群与解法**
   - **什么是惊群**：多个线程各自有 `epoll`，都关注同一个监听 `lfd`；来一条新连接时所有线程全部被唤醒，最后只有 1 个线程 `accept` 成功，其余全白跑一趟。
   - **两种标准解法**：登记监听 fd 时加上 `EPOLLEXCLUSIVE`（Linux 4.5 起，保证唤醒至少一个等待者、大幅避免全员唤醒）；或者用 `SO_REUSEPORT` 让每个线程各自建一个监听 socket 绑同一端口，由内核按连接哈希直接分流给各线程（更常见的主从 Reactor 分工见 [socket 编程 4.4 节](/zh/ref/socket-programming/#reactor)）。

### 5.2 想再省：busy poll、io_uring、内核旁路 {#kernel-bypass}

epoll 解决的是“连接很多时怎么便宜地等”，但每次事件仍要过内核协议栈和系统调用，空闲时还会休眠。按绕开内核由浅入深，有三条进一步压低延迟的路：

1. **busy poll（`SO_BUSY_POLL`，或 epoll 自己的 busy poll）**
   - **省掉的是休眠唤醒**：等数据时不立刻睡，先在内核里轮询网卡队列几十微秒，省掉中断与线程唤醒那几 µs，但系统调用和内核协议栈本身还在。

2. **io_uring**
   - **用共享环形队列批量提交**：提交请求和取结果都通过用户态与内核共享的环形队列完成；开启 `SQPOLL` 后由专门内核线程轮询提交队列，稳定运行时可做到零系统调用。

3. **内核旁路（kernel bypass：DPDK、ef_vi、OpenOnload）**
   - **DPDK 只搬原始以太网帧，不含 TCP/IP 协议栈**：网卡被 DPDK 接管后，Linux 内核不再插手，连 **TCP 握手/重传、ARP、IGMP** 都没有了。收行情 UDP 之所以简单，是因为 UDP 无状态，用户态只需手动剥掉 `14 B Ethernet + IPv4（按 IHL 计算）+ 8 B UDP` 三层包头即可拿到业务载荷（ARP/IGMP 则靠机房交换机静态配好，或用户态自拼报文）。
   - **工程上最常见的冷热分工**：专门划一块网卡给 DPDK 跑热路径 UDP 行情，**另一块普通网卡留在 Linux 内核里跑标准 TCP socket**（处理缺口重传、管理与监控），不必在 DPDK 上手撸 TCP；也可借助网卡硬件分流（Flow Bifurcation，如 Mellanox `mlx5`），只把行情五元组分给 DPDK，控制面与 TCP 留在内核。
   - **需要超低延迟 TCP 时用用户态协议栈**：最常见的是网卡厂商自带的 **OpenOnload**（Solarflare）或 **ExaSOCK**（Exablaze），通过 `LD_PRELOAD` 拦截标准 `socket` / `epoll` / `read` / `write` 并在用户态跑完整协议栈，业务代码几乎不用改；或者基于 DPDK 引入开源用户态协议栈（如 **F-Stack**、Seastar、mTCP）。内核旁路的四根支柱、路线横评与项目实战展开见 [内核旁路与 DPDK](/zh/ref/kernel-bypass-dpdk/)。

回头看，epoll 的设计可以压成一句话：**把每次等待都要重做的 O(n) 登记挪到建连那一次，把事件到达时的查找换成一个 O(1) 指针回调。** 红黑树管增删改、就绪链表管取事件、等待队列管休眠唤醒，连接数再多，每一圈也只为真正活跃的那几个连接付钱。
