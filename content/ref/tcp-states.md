---
title: "TCP: The Three-Way Handshake, the Four-Way Close, and TIME_WAIT"
date: 2026-11-02
lastmod: 2026-12-25
slug: "tcp-states"
description: "TCP defines 11 states, and any connection moves through a subset of them from setup to close. Why the handshake takes 3 segments, which step listen, connect, and accept each map to, what happens when the SYN queue or accept queue fills, SYN cookies and handshake options, who retransmits when each of the 3 segments is lost, and what TCP Fast Open saves; why closing usually takes 4 segments, why CLOSE_WAIT almost always means a missing close, why TIME_WAIT lasts 60 s and what to do about too many, when RST appears, and how to see these states with ss and tcpdump."
summary: "The handshake synchronizes one sequence number per direction, and the third segment lets the initiator reject a late, stale SYN; accept takes no part in it and only picks up finished connections. On close, the kernel sends the ACK but the FIN waits for the program to call close, so there are usually 4 segments. A pile of CLOSE_WAIT usually means the program forgot to close; TIME_WAIT is the side that closed first cleaning up, fixed at 60 s on Linux, and the first fix for too many is reusing connections."
toc: true
math: true
group: cpplinux
topic: net
weight: 118
---

Piles of `TIME-WAIT` or `CLOSE-WAIT` in `ss`, or `Connection reset by peer` in a log, are traces of TCP connection states. Each step of a connection is driven by a segment, a timer, or a program call. Once you know what a state is waiting for, you know where to look.

## 1. Opening a Connection: the Three-Way Handshake

### 1.1 Sequence Numbers: One Starting Point per Direction {#sequence-numbers}

TCP numbers every byte and uses the numbers to order, deduplicate, and acknowledge data. **The three-way handshake synchronizes one starting number per direction, with the two middle steps merged into one segment**.

1. **The handshake synchronizes two independent starting points**
   - **Each direction has its own numbering**: bytes from the client count up from the client's initial sequence number (ISN), and bytes from the server count up from the server's ISN.
   - **ISNs must be unpredictable rather than starting at 0**: otherwise delayed segments from an earlier connection on the same 4-tuple, or forged off-path packets, could land inside the new receive window (Section 1.6).

2. **Four steps fit into three segments**
   - **Each starting point must be announced and then acknowledged**: that is 4 steps for two directions. The server can acknowledge the client's number and announce its own in one SYN+ACK, which leaves 3 segments.
   - **SYN and FIN each use one sequence number**: they must be acknowledged even without data, so a SYN with `seq = x` is answered with `ack = x + 1`.

### 1.2 Why Two Segments Are Not Enough: Stale SYNs in the Network {#why-three}

**Two segments fail because the server alone cannot tell a fresh SYN from a delayed duplicate left over in the network.**

1. **With only two segments, a stale SYN would create an empty connection**
   - **An old SYN can arrive very late**: the client times out and resends its SYN, the connection opens, does its work, and may even close before the first SYN reaches the server.
   - **The server would tie up resources for nothing**: it cannot tell a new SYN from an old one, so it would allocate state and wait for data while the client knows nothing about the connection.

2. **The third segment gives the decision back to the initiator**
   - **If the acknowledgment number is wrong, the client sends RST**: it checks whether the SYN+ACK acknowledges the SYN it is using now. If not, the RST tells the server to drop the half-built connection.
   - **If the number is right, the client sends ACK**: this also acknowledges the server's starting point, and the server treats the connection as open only when it arrives.

### 1.3 Which Socket Call Maps to Which Step: the Handshake Finishes Before accept {#calls-and-states}

```cpp
// Server
int lfd = socket(AF_INET, SOCK_STREAM, 0);
int on = 1;
setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof on);  // lets bind succeed right after a restart, see 2.5

sockaddr_in addr{};
addr.sin_family = AF_INET;
addr.sin_port = htons(8080);
addr.sin_addr.s_addr = htonl(INADDR_ANY);
bind(lfd, reinterpret_cast<sockaddr*>(&addr), sizeof addr);
listen(lfd, 128);                    // from here on, the kernel does the handshakes

for (;;) {
    int cfd = accept(lfd, nullptr, nullptr);   // only takes a finished connection off the accept queue
    handle(cfd);
}

// Client
int fd = socket(AF_INET, SOCK_STREAM, 0);
connect(fd, reinterpret_cast<sockaddr*>(&srv), sizeof srv);  // sends SYN; returns after SYN+ACK arrives and ACK is sent
```

1. **After `listen`, the kernel handles the whole handshake**
   - **The kernel answers SYNs by itself**: sending SYN+ACK and processing the third ACK both happen in the receive softirq, without your threads.
   - **`accept` only picks up a finished connection**: it sends nothing. It takes one connection off a queue and gives it a new fd, while `lfd` keeps listening. Even if the program never calls `accept`, `connect` still succeeds until the queue fills (Section 1.4).

2. **On the client, `connect` takes about one round trip (RTT)**
   - **It blocks after sending the SYN**: it returns once the SYN+ACK has arrived and the ACK has been sent.

This is the full timeline of one connection, with each side's state and the call made at that point:

<svg viewBox="0 0 760 640" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Timeline of one TCP connection: the client calls connect, sends SYN, and enters SYN_SENT; the server replies with SYN+ACK and enters SYN_RCVD; after the client sends ACK, both sides are ESTABLISHED. The client closes first, sends FIN, and enters FIN_WAIT_1; the server sends ACK and enters CLOSE_WAIT, and the client enters FIN_WAIT_2; the server calls close, sends FIN, and enters LAST_ACK; the client sends ACK, enters TIME_WAIT, and closes after 60 seconds" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .tc0bg   { fill: #fbfaf7; }
    .tc0ttl  { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .tc0st   { fill: #8a4b2f; font-size: 12.5px; font-weight: 700; }
    .tc0mut  { fill: #6b6558; font-size: 11.5px; }
    .tc0lab  { fill: #1c1b18; font-size: 12px; }
    .tc0ink  { fill: #1c1b18; font-size: 12.5px; }
    .tc0ax   { stroke: #8c8577; stroke-width: 1.2; fill: none; }
    .tc0h    { stroke: #4f7fb0; stroke-width: 1.6; fill: none; }
    .tc0f    { stroke: #c06a45; stroke-width: 1.6; fill: none; }
    .tc0hh   { fill: #4f7fb0; }
    .tc0fh   { fill: #c06a45; }
    .tc0band { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1; }
    .tc0tw   { stroke: #c98a76; stroke-width: 6; stroke-linecap: round; fill: none; opacity: .55; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc0bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc0ttl, :root:is([data-theme="dark"], [data-theme="black"]) .tc0lab, :root:is([data-theme="dark"], [data-theme="black"]) .tc0ink { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc0st { fill: #e0a07e; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc0mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc0ax { stroke: #6f685c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc0h { stroke: #7fa8d6; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc0f { stroke: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc0hh { fill: #7fa8d6; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc0fh { fill: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc0band { fill: #23262c; stroke: #3f4650; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc0tw { stroke: #e08a70; }
  </style>
  <defs>
    <marker id="tc0mh" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="tc0hh"/></marker>
    <marker id="tc0mf" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="tc0fh"/></marker>
  </defs>
  <rect class="tc0bg" x="0" y="0" width="760" height="640" rx="10"/>
  <text class="tc0ttl" x="250" y="34" text-anchor="middle">Client</text>
  <text class="tc0ttl" x="510" y="34" text-anchor="middle">Server</text>
  <path class="tc0ax" d="M250,46 L250,590"/>
  <path class="tc0ax" d="M510,46 L510,550"/>
  <text class="tc0st" x="522" y="72">LISTEN</text>
  <text class="tc0mut" x="522" y="90">after listen(), waiting for clients</text>
  <text class="tc0st" x="238" y="106" text-anchor="end">SYN_SENT</text>
  <text class="tc0mut" x="238" y="124" text-anchor="end">connect(): send SYN, block</text>
  <path class="tc0h" d="M250,112 L508,146" marker-end="url(#tc0mh)"/>
  <text class="tc0lab" transform="translate(380,129) rotate(7.45)" y="-6" text-anchor="middle">SYN  seq = x</text>
  <text class="tc0st" x="522" y="150">SYN_RCVD</text>
  <text class="tc0mut" x="522" y="168">goes into the SYN queue</text>
  <path class="tc0h" d="M510,156 L252,190" marker-end="url(#tc0mh)"/>
  <text class="tc0lab" transform="translate(380,173) rotate(-7.45)" y="-6" text-anchor="middle">SYN+ACK  seq = y, ack = x+1</text>
  <text class="tc0st" x="238" y="194" text-anchor="end">ESTABLISHED</text>
  <text class="tc0mut" x="238" y="212" text-anchor="end">connect() returns</text>
  <path class="tc0h" d="M250,200 L508,234" marker-end="url(#tc0mh)"/>
  <text class="tc0lab" transform="translate(380,217) rotate(7.45)" y="-6" text-anchor="middle">ACK  ack = y+1</text>
  <text class="tc0st" x="522" y="238">ESTABLISHED</text>
  <text class="tc0mut" x="522" y="256">moves to the accept queue</text>
  <text class="tc0mut" x="522" y="274">accept() takes it, returns a new fd</text>
  <rect class="tc0band" x="170" y="290" width="420" height="32" rx="6"/>
  <text class="tc0ink" x="380" y="311" text-anchor="middle">both sides send and receive data</text>
  <text class="tc0st" x="238" y="344" text-anchor="end">FIN_WAIT_1</text>
  <text class="tc0mut" x="238" y="362" text-anchor="end">close(): send FIN</text>
  <path class="tc0f" d="M250,346 L508,380" marker-end="url(#tc0mf)"/>
  <text class="tc0lab" transform="translate(380,363) rotate(7.45)" y="-6" text-anchor="middle">FIN  seq = u</text>
  <text class="tc0st" x="522" y="384">CLOSE_WAIT</text>
  <text class="tc0mut" x="522" y="402">kernel ACKs; read() returns 0</text>
  <path class="tc0f" d="M510,390 L252,424" marker-end="url(#tc0mf)"/>
  <text class="tc0lab" transform="translate(380,407) rotate(-7.45)" y="-6" text-anchor="middle">ACK  ack = u+1</text>
  <text class="tc0mut" x="522" y="426">can still send if peer only half-closed</text>
  <text class="tc0st" x="238" y="428" text-anchor="end">FIN_WAIT_2</text>
  <text class="tc0mut" x="238" y="446" text-anchor="end">only waiting for the peer's FIN</text>
  <text class="tc0st" x="522" y="466">LAST_ACK</text>
  <text class="tc0mut" x="522" y="484">close(): send FIN</text>
  <path class="tc0f" d="M510,468 L252,502" marker-end="url(#tc0mf)"/>
  <text class="tc0lab" transform="translate(380,485) rotate(-7.45)" y="-6" text-anchor="middle">FIN  seq = v</text>
  <text class="tc0st" x="238" y="506" text-anchor="end">TIME_WAIT</text>
  <text class="tc0mut" x="238" y="524" text-anchor="end">send ACK, then wait 60 s</text>
  <path class="tc0f" d="M250,508 L508,542" marker-end="url(#tc0mf)"/>
  <text class="tc0lab" transform="translate(380,525) rotate(7.45)" y="-6" text-anchor="middle">ACK  ack = v+1</text>
  <text class="tc0st" x="522" y="546">CLOSED</text>
  <path class="tc0tw" d="M250,514 L250,580"/>
  <text class="tc0st" x="238" y="594" text-anchor="end">CLOSED</text>
  <text class="tc0mut" x="20" y="624">Blue: handshake. Orange: close. Thick red bar: TIME_WAIT. SYN and FIN each use one sequence number, hence x+1 and u+1.</text>
</svg>

### 1.4 Two Queues: the SYN Queue and the Accept Queue (backlog) {#backlog}

1. **One queue holds half-open connections, the other finished ones**
   - **The SYN queue holds connections in SYN_RCVD**: the server has sent SYN+ACK and is waiting for the third segment. `ss` shows this state as `SYN-RECV`.
   - **The accept queue holds connections whose handshake is done**: they move here when the third segment arrives and wait for `accept`.

2. **By default both queues share one limit**
   - **The accept queue limit is `min(backlog, net.core.somaxconn)`**: `somaxconn` defaults to 4096 since kernel 5.4 and was 128 before. The kernel treats the queue as full only when it is over the limit, so one extra connection fits.
   - **The SYN queue uses the same limit by default**: at the limit, the server switches to SYN cookies (Section 1.5). `net.ipv4.tcp_max_syn_backlog` only takes effect when SYN cookies are off.

3. **When the accept queue is full, Linux silently drops packets by default**
   - **Both new SYNs and third ACKs are dropped**: the client may already be ESTABLISHED while the server is still in SYN_RCVD, resending SYN+ACK until the queue has room.
   - **The client only sees slowness or a timeout**: neither side logs an error. If there is still no room after the last retry, the server deletes the connection, and any later data from the client gets an RST.
   - **`net.ipv4.tcp_abort_on_overflow = 1` sends RST instead**: this applies only to third ACKs, and the client then gets `ECONNRESET`. New SYNs are still dropped silently.
   - **The two counters differ in scope**: `TcpExtListenOverflows` counts only drops caused by a full accept queue. `TcpExtListenDrops` also includes other causes such as running out of memory, so it is never the smaller of the two.

4. **A full queue means `accept` is not keeping up**
   - **First find out why the program is slow to accept**: a larger backlog only absorbs short bursts. Use `ss -lnt` from Section 4.1 to see how full the queue is.

### 1.5 SYN Floods: Filling the SYN Queue with Fake SYNs {#syn-flood}

**SYN cookies work by storing no half-open state: the server encodes verification data into its own ISN and validates it when a real client echoes it back in the third ACK.**

1. **The attacker sends only SYNs and never the third segment**
   - **Each fake SYN holds one queue entry**: the server resends SYN+ACK up to 5 times by default and gives up after up to about 63 s (Linux reduces retries when the queue is over half full). Attackers spoof addresses that will not answer, because a real host would reply with RST and free the entry.
   - **Once the queue is full, real users cannot connect**: without another defense, new SYNs can only be dropped.

2. **SYN cookies encode the state in the sequence number and let the client carry it back**
   - **They start only when the SYN queue is full**: this is what the default `net.ipv4.tcp_syncookies = 1` does. The kernel encodes a hash of the 4-tuple, a minute-level time counter, and an MSS level into the SYN+ACK's starting sequence number, and keeps nothing in the queue.
   - **The third ACK brings back that number plus 1**: the kernel creates the connection only if the hash and the time (valid for about 2 minutes) check out.

3. **The cost is that a sequence number cannot hold everything**
   - **MSS is limited to 4 levels**: 536, 1300, 1440, and 1460 for IPv4, rounded down.
   - **Window scaling and SACK depend on timestamps**: they are lost if the client does not use timestamps.
   - **If the third ACK is lost, the server does not resend**: when the client speaks first, its data segment supplies the acknowledgment. Protocols where the server speaks first get stuck.

### 1.6 What Handshake Segments Carry: Initial Sequence Numbers and Options {#handshake-options}

Capturing the first SYN on Ethernet with tcpdump shows:

```text
Flags [S], seq 1928374650, win 64240, options [mss 1460,sackOK,TS val 3011 ecr 0,nop,wscale 7], length 0
```

1. **Flags tell the 3 segments apart**
   - **The first is SYN**: `seq` is the client's ISN.
   - **The second is SYN+ACK**: `seq` is the server's ISN, and `ack` is the client's ISN plus 1.
   - **The third is ACK**: `ack` is the server's ISN plus 1. It is already an ordinary segment and can carry data.

2. **The ISN is a clock plus a hash (RFC 6528)**
   - **The clock keeps the starting point moving forward**: the RFC's clock ticks every 4 µs and Linux's every 64 ns, so two successive connections on the same 4-tuple rarely overlap.
   - **The hash keeps outsiders from guessing it**: its inputs are the 4-tuple and a local secret, so forged segments are unlikely to land in the receive window.

3. **Each option solves one problem**
   - **`mss 1460` is the most data I can receive in one segment**: an MTU of 1500 minus 20 bytes each for the IP and TCP headers. Each side announces its own value; it is not negotiated. Timestamps take another 12 bytes of data from each segment.
   - **`wscale 7` means my window value is shifted left by 7 bits**: the window field has only 16 bits, so without scaling it stops at 65535 bytes, too small when bandwidth is high and the round trip is long (see [TCP vs UDP 3.3](/ref/tcp-reliability/#bdp)).
   - **`sackOK` means I can handle selective acknowledgment (SACK)**: the peer tells me which ranges it received, and I resend only what is missing.
   - **`TS val … ecr …` is the timestamp**: it measures RTT and identifies old segments (PAWS, used in Section 2.5).

4. **Capabilities can only be agreed during the handshake**
   - **Window scaling, SACK, and timestamps need both sides to offer them**: if one side does not, the whole connection goes without, and this cannot change later.

### 1.7 When a Segment Is Lost: Who Notices and Who Resends {#handshake-loss}

One rule predicts every handshake loss: **the side waiting for a reply holds the retransmission timer.**

1. **If the SYN is lost, only the client can notice**
   - **"Nobody is listening" and "no answer" are different**: if nothing listens on the port, the host replies with RST and `connect` fails at once with `ECONNREFUSED`. If a firewall silently drops the segment, the client can only wait for the timeout and gets `ETIMEDOUT`.
   - **The default wait is about 2 minutes**: the timeout starts at 1 s and doubles. `net.ipv4.tcp_syn_retries` defaults to 6 retries, 127 s in total (worked out below); since kernel 6.5, 4 extra retries 1 s apart come first, 131 s in total. To give up sooner, use a non-blocking `connect` with your own timer (see [Socket Programming, Section 4.3](/ref/socket-programming/#nonblocking)).

   $$
   1 + 2 + 4 + 8 + 16 + 32 + 64 = 127\ \text{s}
   $$

2. **If the SYN+ACK is lost, both sides resend**
   - **The client thinks its SYN was lost**: it resends the SYN, and the server sends SYN+ACK again.
   - **The server is also waiting for the third segment**: `net.ipv4.tcp_synack_retries` defaults to 5 retries, 63 s in total.

3. **If the third ACK is lost, a later segment usually makes up for it**
   - **The two ends disagree for a while**: the client is ESTABLISHED, the server is still in SYN_RCVD, and `accept` cannot return the connection yet.
   - **The client's next segment supplies the acknowledgment**: data segments also carry the right acknowledgment number. If the client stays silent, the server's resent SYN+ACK draws out a new ACK.
   - **Protocols where the server speaks first get stuck more easily**: MySQL and SMTP clients connect and wait for a greeting. If every resent SYN+ACK is lost too, the server deletes the connection, and anything the client sends later only gets an RST.

### 1.8 Can a SYN Carry Data: TCP Fast Open {#tcp-fast-open}

1. **Data in an ordinary SYN saves no time**
   - **The server cannot hand the data to the program right away**: the SYN may be a late duplicate, so the data is held until the third segment arrives, and the request still waits 1 extra RTT.

2. **TCP Fast Open (TFO, RFC 7413) uses a cookie to save that RTT**
   - **The first connection obtains a cookie**: the server computes it from its key and the client's IP and returns it in the SYN+ACK. It proves that the source address is not spoofed.
   - **Later SYNs carry the cookie and the request**: if the cookie checks out, the server passes the data to the program at once, without waiting for the third segment.

3. **The cost is that a request may run twice**
   - **The cookie does not prevent duplicate delivery**: if a SYN with data is duplicated or resent, the program may get the data twice. Use TFO only for requests that are safe to repeat.

4. **On Linux, both the kernel and the program must turn it on**
   - **`net.ipv4.tcp_fastopen` is a set of bit flags**: 1 enables the client (the default), 2 the server, and 3 both.
   - **The program must use the matching interface**: the client uses `sendto(..., MSG_FASTOPEN, ...)` or the `TCP_FASTOPEN_CONNECT` option, and the server sets `TCP_FASTOPEN` on the listening socket.
   - **If a middlebox drops the SYN with data, TFO falls back to a normal handshake**: the client has to sit through a timeout first, so that connection is slower.

## 2. Closing a Connection: the Four-Way Close

### 2.1 FIN: It Only Means "I Am Done Sending" {#fin}

**TCP carries two independent byte streams; on close the kernel sends the ACK on its own without waiting for the application, while the peer's own FIN waits for `close`, so closing usually takes 4 segments instead of 3.**

1. **The two directions close separately**
   - **`close` sends the remaining data, then the FIN**: FIN means "my direction is finished". Once the peer's program has read the remaining data, its `read` returns 0 (EOF).
   - **The reverse direction stays open at the protocol level**: if the peer only half-closed with `shutdown(SHUT_WR)`, you can keep sending until you also call `close`; if the peer already called `close`, no program is left reading and any new data you send triggers an RST right away (Section 3.2). One FIN and one ACK per direction makes the four-way close.

2. **The kernel sends the ACK and the program triggers the FIN, so they usually stay separate**
   - **The FIN waits for the program to call `close`**: that may take microseconds or minutes, and the kernel will not hold the ACK that long. In the handshake, the kernel decides both SYN and ACK, so they can share a segment.
   - **If the peer closes quickly, there are only 3 segments**: Linux may delay the ACK of a FIN by tens of milliseconds. If the program calls `close` in that time, the ACK leaves with the FIN.

3. **The side that sends FIN first goes through different states**
   - **The active closer ends in TIME_WAIT**: FIN_WAIT_1 (waiting for the ACK), FIN_WAIT_2 (waiting for the peer's FIN), then TIME_WAIT (waiting 60 s).
   - **The passive closer skips TIME_WAIT**: CLOSE_WAIT (waiting for the program to call `close`), LAST_ACK (waiting for the last ACK), then closed.

### 2.2 Half-Close: shutdown Closes Only One Direction {#half-close}

1. **`shutdown` closes a direction of the connection, `close` closes an fd**
   - **`shutdown(fd, SHUT_WR)` only ends sending**: the FIN goes out after the buffered data, and the fd can still read. A typical use is a client that half-closes after its request, so the server reads to EOF, processes the request, and writes back the result.
   - **`shutdown` does not release the fd**: you still have to call `close` at the end.

   ```cpp
   write_all(fd, req.data(), req.size());  // loops over send until the kernel has taken everything
   shutdown(fd, SHUT_WR);                   // sends FIN after the data; fd can still read

   std::string reply;
   char buf[4096];
   ssize_t r;
   while ((r = recv(fd, buf, sizeof buf, 0)) > 0)   // 0 means the peer is done sending too
       reply.append(buf, r);
   close(fd);                               // shutdown does not release the fd, so close it
   ```

2. **They also differ when several fds refer to one socket**
   - **`close` only drops the reference count by 1**: after `fork` or `dup` there are several fds, and the FIN is sent only when all of them are closed.
   - **`shutdown` acts on the connection itself**: it ignores the reference count, so fds held by other processes can no longer write either.
   - **If the parent forgets `close(cfd)`, the client never gets a FIN**: the count is still 1 after the child closes. For what `fork` shares, see [Processes, Threads, and fork](/zh/ref/process-thread-fork/) (Chinese).

### 2.3 CLOSE_WAIT: the Peer Has Closed and You Have Not {#close-wait}

**Many CLOSE_WAIT: check your own code. Many TIME_WAIT: usually normal**.

1. **CLOSE_WAIT is waiting for your program to act**
   - **This state has no timeout of its own**: the kernel does not know whether the program still wants to write. Until the program calls `close`, the connection stays there, unless an RST arrives, keepalive decides the peer is gone, or the process exits.
   - **A pile of them almost always means a missing `close`**: some path does not close the fd, either when `read` returns 0 or on an error. When the leak uses up all fds, `accept` fails with `EMFILE` and no new connection gets in. An epoll server usually closes in the branch where `recv` returns 0; see `drain()` in [epoll](/ref/epoll-internals/#lt-et).

   ```cpp
   ssize_t r = recv(fd, buf, sizeof buf, 0);
   if (r == 0) {
       // The peer sent FIN. Without the next line, this connection stays in CLOSE_WAIT
       close(fd);
   }
   ```

2. **Meanwhile the peer sits in FIN_WAIT_2, waiting for your FIN**
   - **If the peer used `close`, it waits only for a while**: no program will read that connection again, so the kernel frees it after `net.ipv4.tcp_fin_timeout` (60 s by default). Any data you send, before or after that timeout, gets an RST.
   - **If the peer used `shutdown(SHUT_WR)`, it waits indefinitely**: its program still holds the fd and may read, so this timeout does not apply.

### 2.4 TIME_WAIT: the Side That Closes First Waits 60 s at the End {#time-wait}

**TIME_WAIT is cleanup by the active closer: it lets the last ACK be resent if lost, and keeps delayed packets from the old connection out of a new one on the same 4-tuple.**

1. **The wait cleans up after the closed connection**
   - **The last ACK may be lost**: the peer then resends its FIN, and only a side still in TIME_WAIT can answer with another ACK. If the state were gone, it could only reply with RST.
   - **Old segments may arrive late**: if the same 4-tuple (both IPs and ports) is reused at once, an old segment could be taken as new data.

2. **The design length is 2MSL, and Linux fixes it at 60 s**
   - **2MSL is the longest time for one trip each way**: MSL (maximum segment lifetime) is the longest a segment can survive in the network. The last ACK takes at most 1 MSL, and the peer's resent FIN at most 1 more.
   - **Linux does not use the RFC's MSL**: 2MSL is 4 minutes in RFC 9293, while Linux hard-codes `TCP_TIMEWAIT_LEN` to 60 s, and no sysctl changes it. `tcp_fin_timeout` controls FIN_WAIT_2, not this.

3. **Whoever closes first gets the TIME_WAIT**
   - **It has nothing to do with being the client**: if the server closes short connections first, TIME_WAIT piles up on the server.
   - **A single TIME_WAIT is cheap**: the kernel keeps only a reduced structure, and it uses no fd.

### 2.5 Too Many TIME_WAIT: Running Out of Ports and bind Failures {#time-wait-overload}

The trouble with TIME_WAIT is not memory but the 4-tuple it holds.

1. **The client runs out of ports and `connect` fails with `EADDRNOTAVAIL`**
   - **Each short connection you close first holds a port for 60 s**: when connecting to one server IP and port, only the local port can vary.
   - **This caps the rate of new connections**: ephemeral ports default to 32768–60999 (`net.ipv4.ip_local_port_range`), 28232 in total:

   $$
   \text{max new connections per second} \approx \frac{\text{ephemeral ports}}{\text{TIME\_WAIT duration}} = \frac{28232}{60\ \text{s}} \approx 470\ \text{per second}
   $$

2. **When ports run short, open fewer connections first**
   - **The best fix is reusing connections**: use HTTP keep-alive or a connection pool so that one connection carries many requests.
   - **Next, spread or move the load**: widen the port range, add source IPs, or let the server close first.
   - **Consider `net.ipv4.tcp_tw_reuse = 1` last**: it lets `connect` reuse a 4-tuple that has been in TIME_WAIT for more than about 1 s, relying on timestamps (PAWS) to block old segments, so both sides need timestamps on. The default value 2 (since kernel 4.19) applies only to loopback.
   - **Do not use `tcp_tw_recycle`**: it wrongly dropped connections from behind NAT, and kernel 4.12 removed it.

3. **A restarted server fails to `bind` with `EADDRINUSE`**
   - **Old connections still hold the listening port**: the old process closed a batch of connections first as it exited, and they are in TIME_WAIT.
   - **Set `SO_REUSEADDR` before `bind`**: `bind` then succeeds as long as no other socket is listening on the port. The code in Section 1.3 does this.
   - **It is not the same thing as `tcp_tw_reuse`**: `SO_REUSEADDR` is for `bind` on the server, and `tcp_tw_reuse` is for `connect` on the client.

## 3. All the States, and RST

### 3.1 State Diagram: 11 States, Two Main Paths {#state-diagram}

Each edge is labeled with what is received and what is sent. The only program calls are `listen`, `connect`, and `close` (or `shutdown`):

<svg viewBox="0 0 760 650" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="TCP state diagram: the active side goes from CLOSED via connect to SYN_SENT, to ESTABLISHED on receiving SYN+ACK, then after close through FIN_WAIT_1 and FIN_WAIT_2 to TIME_WAIT, and back to CLOSED after 60 seconds; the passive side goes from CLOSED via listen to LISTEN, to SYN_RCVD on receiving SYN, to ESTABLISHED on receiving ACK, to CLOSE_WAIT on receiving FIN, to LAST_ACK after close, and back to CLOSED on receiving ACK; if both sides close at once, they go through CLOSING to TIME_WAIT" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .tc1bg  { fill: #fbfaf7; }
    .tc1ttl { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .tc1box { fill: #ffffff; stroke: #8c8577; stroke-width: 1.3; }
    .tc1est { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.3; }
    .tc1hot { fill: #f6ddd6; stroke: #c98a76; stroke-width: 1.3; }
    .tc1nm  { fill: #1c1b18; font-size: 12.5px; font-weight: 700; }
    .tc1a   { stroke: #c06a45; stroke-width: 1.6; fill: none; }
    .tc1p   { stroke: #5f8a32; stroke-width: 1.6; fill: none; stroke-dasharray: 5 4; }
    .tc1s   { stroke: #8c8577; stroke-width: 1.4; fill: none; }
    .tc1ah  { fill: #c06a45; }
    .tc1ph  { fill: #5f8a32; }
    .tc1sh  { fill: #8c8577; }
    .tc1la  { fill: #9a4f2e; font-size: 11.5px; }
    .tc1lp  { fill: #4f6b2a; font-size: 11.5px; }
    .tc1ls  { fill: #6b6558; font-size: 11.5px; }
    .tc1mut { fill: #6b6558; font-size: 11.5px; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1ttl, :root:is([data-theme="dark"], [data-theme="black"]) .tc1nm { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1box { fill: #23262c; stroke: #6f685c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1est { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1hot { fill: #4a2f2c; stroke: #8f5a4c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1a { stroke: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1p { stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1s { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1ah { fill: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1ph { fill: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1sh { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1la { fill: #e0a07e; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1lp { fill: #a9c97a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .tc1ls, :root:is([data-theme="dark"], [data-theme="black"]) .tc1mut { fill: #a19caf; }
  </style>
  <defs>
    <marker id="tc1ma" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="tc1ah"/></marker>
    <marker id="tc1mp" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="tc1ph"/></marker>
    <marker id="tc1ms" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="tc1sh"/></marker>
  </defs>
  <rect class="tc1bg" x="0" y="0" width="760" height="650" rx="10"/>
  <text class="tc1ttl" x="20" y="30">TCP State Diagram</text>
  <path class="tc1p" d="M318,50 L200,50 L200,113" marker-end="url(#tc1mp)"/>
  <text class="tc1lp" x="208" y="88">listen()</text>
  <path class="tc1a" d="M442,50 L600,50 L600,113" marker-end="url(#tc1ma)"/>
  <text class="tc1la" x="608" y="82">connect()</text>
  <text class="tc1la" x="608" y="98">send SYN</text>
  <path class="tc1p" d="M200,145 L200,203" marker-end="url(#tc1mp)"/>
  <text class="tc1lp" x="208" y="172">recv SYN</text>
  <text class="tc1lp" x="208" y="188">send SYN+ACK</text>
  <path class="tc1a" d="M600,145 L600,300 L452,300" marker-end="url(#tc1ma)"/>
  <text class="tc1la" x="608" y="212">recv SYN+ACK</text>
  <text class="tc1la" x="608" y="228">send ACK</text>
  <path class="tc1p" d="M200,235 L200,300 L308,300" marker-end="url(#tc1mp)"/>
  <text class="tc1lp" x="208" y="268">recv ACK</text>
  <path class="tc1a" d="M340,315 L340,345 L160,345 L160,373" marker-end="url(#tc1ma)"/>
  <text class="tc1la" x="172" y="338">close(): send FIN</text>
  <path class="tc1p" d="M420,315 L420,345 L600,345 L600,373" marker-end="url(#tc1mp)"/>
  <text class="tc1lp" x="432" y="338">recv FIN, send ACK</text>
  <path class="tc1a" d="M160,405 L160,463" marker-end="url(#tc1ma)"/>
  <text class="tc1la" x="168" y="438">recv ACK</text>
  <path class="tc1s" d="M222,390 L380,390 L380,463" marker-end="url(#tc1ms)"/>
  <text class="tc1ls" x="388" y="420">simultaneous close:</text>
  <text class="tc1ls" x="388" y="436">recv FIN, send ACK</text>
  <path class="tc1p" d="M600,405 L600,463" marker-end="url(#tc1mp)"/>
  <text class="tc1lp" x="608" y="438">close(): send FIN</text>
  <path class="tc1a" d="M160,495 L160,548" marker-end="url(#tc1ma)"/>
  <text class="tc1la" x="152" y="525" text-anchor="end">recv FIN, send ACK</text>
  <path class="tc1s" d="M380,495 L380,530 L200,530 L200,548" marker-end="url(#tc1ms)"/>
  <text class="tc1ls" x="290" y="524">recv ACK</text>
  <path class="tc1p" d="M600,495 L600,548" marker-end="url(#tc1mp)"/>
  <text class="tc1lp" x="608" y="525">recv ACK</text>
  <path class="tc1a" d="M222,565 L536,565" marker-end="url(#tc1ma)"/>
  <text class="tc1la" x="238" y="558">wait 2MSL (fixed 60 s on Linux)</text>
  <rect class="tc1box" x="318" y="35" width="124" height="30" rx="6"/>
  <text class="tc1nm" x="380" y="55" text-anchor="middle">CLOSED</text>
  <rect class="tc1box" x="138" y="115" width="124" height="30" rx="6"/>
  <text class="tc1nm" x="200" y="135" text-anchor="middle">LISTEN</text>
  <rect class="tc1box" x="538" y="115" width="124" height="30" rx="6"/>
  <text class="tc1nm" x="600" y="135" text-anchor="middle">SYN_SENT</text>
  <rect class="tc1box" x="138" y="205" width="124" height="30" rx="6"/>
  <text class="tc1nm" x="200" y="225" text-anchor="middle">SYN_RCVD</text>
  <rect class="tc1est" x="310" y="285" width="140" height="30" rx="6"/>
  <text class="tc1nm" x="380" y="305" text-anchor="middle">ESTABLISHED</text>
  <rect class="tc1box" x="98" y="375" width="124" height="30" rx="6"/>
  <text class="tc1nm" x="160" y="395" text-anchor="middle">FIN_WAIT_1</text>
  <rect class="tc1hot" x="538" y="375" width="124" height="30" rx="6"/>
  <text class="tc1nm" x="600" y="395" text-anchor="middle">CLOSE_WAIT</text>
  <rect class="tc1box" x="98" y="465" width="124" height="30" rx="6"/>
  <text class="tc1nm" x="160" y="485" text-anchor="middle">FIN_WAIT_2</text>
  <rect class="tc1box" x="318" y="465" width="124" height="30" rx="6"/>
  <text class="tc1nm" x="380" y="485" text-anchor="middle">CLOSING</text>
  <rect class="tc1box" x="538" y="465" width="124" height="30" rx="6"/>
  <text class="tc1nm" x="600" y="485" text-anchor="middle">LAST_ACK</text>
  <rect class="tc1hot" x="98" y="550" width="124" height="30" rx="6"/>
  <text class="tc1nm" x="160" y="570" text-anchor="middle">TIME_WAIT</text>
  <rect class="tc1box" x="538" y="550" width="124" height="30" rx="6"/>
  <text class="tc1nm" x="600" y="570" text-anchor="middle">CLOSED</text>
  <text class="tc1mut" x="20" y="612">Solid orange = active side (calls connect, closes first); dashed green = passive side (listens, closes second);</text>
  <text class="tc1mut" x="20" y="630">gray = both sides close at once. The two red boxes are the states that most often pile up in ss.</text>
</svg>

1. **There are two main paths and one rare branch**
   - **Orange is the active side and green the passive side**: treat opening and closing separately, because the side that calls `connect` can still be the second to call `close`.
   - **Gray is both sides calling `close` at once**: each receives the peer's FIN before the ACK and enters CLOSING, and then both enter TIME_WAIT.

2. **The diagram leaves out a few edges**
   - **FIN_WAIT_1 can go straight to TIME_WAIT**: this happens when the peer combines ACK and FIN in one segment, skipping FIN_WAIT_2.
   - **Timeouts and valid RSTs end a connection early**: for example, SYN_SENT returns to CLOSED when its retries run out.

3. **Some states can last indefinitely**
   - **CLOSE_WAIT waits for the local program to call `close`**: FIN_WAIT_2 after a half-close waits for the peer's program, and an idle ESTABLISHED connection has no time limit by default either.

### 3.2 RST (Reset): No Close Sequence, the Connection Is Void {#rst}

RST means "this connection does not exist or has failed; discard it now". Once the kernel has checked that its sequence number is valid, it deletes the connection directly, with no close sequence and no TIME_WAIT.

| Situation | Who sends RST | What the program sees |
|---|---|---|
| `connect` to a port nobody listens on | The peer's kernel | `connect` fails at once with `ECONNREFUSED` |
| `close` while the receive buffer still has unread data | Your kernel, with RST instead of FIN | After the peer reads the data it already received, its `read` gets `ECONNRESET` instead of 0 |
| The peer has called `close`, its FIN has arrived, and you still write | The peer's kernel, after your data arrives | `read` returns 0 (EOF). The first write usually succeeds; after the RST arrives, the next write returns `EPIPE` and raises `SIGPIPE` |
| The peer lost the connection without sending FIN (such as a power loss and reboot), and you still write | The peer's kernel, after your data arrives | The first write usually succeeds. After the RST arrives, the next read or write gets `ECONNRESET`; only writes after that get `EPIPE` and `SIGPIPE` |
| `close` after setting `SO_LINGER {1, 0}` | Your kernel | The peer gets `ECONNRESET`; your side skips TIME_WAIT |

1. **Why the first `write` after a peer close often succeeds and the second triggers `SIGPIPE`**
   - **`write` returns once bytes enter the local send buffer**: the error is not known until the segment hits the closed peer and an RST returns; the **next** write then fails with `EPIPE` and raises `SIGPIPE` (which kills the process by default).
   - **Once the FIN has arrived, `read` returns 0**: on Linux a later RST does not change this, and the next write reports the error as `EPIPE`. Other systems may switch `read` to `ECONNRESET`, so portable code must handle both.
   - **Servers must not let `SIGPIPE` kill them**: call `signal(SIGPIPE, SIG_IGN)` at startup, or pass `MSG_NOSIGNAL` to every `send`, and you only get `EPIPE`.

2. **`Connection reset by peer` means the connection did not close normally**
   - **A common cause is the peer calling `close` before reading everything**: not all the data you sent was processed.
   - **The peer may also no longer have the connection**: for example, the host rebooted, or a middlebox dropped an idle session.

3. **`SO_LINGER {1, 0}` is only for deliberately aborting a failed connection**
   - **`close` sends RST at once**: unsent data is discarded.
   - **Do not use it to get rid of TIME_WAIT**: that gives up both protections from Section 2.4.

   ```cpp
   linger lg{1, 0};   // l_onoff = 1, l_linger = 0
   setsockopt(fd, SOL_SOCKET, SO_LINGER, &lg, sizeof lg);
   close(fd);         // sends RST and discards unsent data in the send buffer
   ```

## 4. Seeing It for Yourself

### 4.1 ss: States and Queues {#ss}

```bash
ss -tan                              # all TCP connections and their states
ss -tan state time-wait | wc -l      # count TIME_WAIT (includes one header line)
sudo ss -tanp state close-wait       # who owns the CLOSE_WAIT: the last column is process name and pid
ss -s                                # totals per state
ss -lnt                              # listening sockets only
nstat -az TcpExtListenOverflows TcpExtListenDrops   # listen queue drop counters, explained in 1.4
```

For the server in Section 1.3, `ss -lnt` prints:

```text
State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port
LISTEN  0       128            0.0.0.0:8080        0.0.0.0:*
```

1. **On a listening socket, both columns count connections**
   - **`Recv-Q` is the number of connections waiting for `accept`**: `Send-Q` is the accept queue limit, `min(backlog, somaxconn)`.
   - **If `Recv-Q` stays close to `Send-Q`, `accept` is not keeping up**: check whether `TcpExtListenOverflows` is growing to confirm that connections are being dropped.

2. **On an ordinary connection, both columns count bytes**
   - **`Recv-Q` is data the program has not read yet**: if it stays large, the local program is reading slowly.
   - **`Send-Q` is data the peer has not acknowledged**: it includes both sent and unsent data. If it stays large, the peer is reading slowly or the network is slow. These two buffers are the "socket buffer" box above the protocol stack in the [IO map](/maps/io-map.zh.html#recv) (Chinese).

### 4.2 tcpdump: Watching the Handshake and the Close {#tcpdump}

Listen, connect, and disconnect on one machine while capturing on the loopback interface:

```bash
sudo tcpdump -i lo -nn 'tcp port 8080'   # terminal 1: capture
nc -l 8080                               # terminal 2: listen
nc 127.0.0.1 8080                        # terminal 3: connect, then press Ctrl+C to disconnect
```

The output looks roughly like this, with the later fields omitted:

```text
127.0.0.1.52344 > 127.0.0.1.8080: Flags [S],  seq 1928374650, ...
127.0.0.1.8080 > 127.0.0.1.52344: Flags [S.], seq 3141592653, ack 1928374651, ...
127.0.0.1.52344 > 127.0.0.1.8080: Flags [.],  ack 1, ...
127.0.0.1.52344 > 127.0.0.1.8080: Flags [F.], seq 1, ack 1, ...
127.0.0.1.8080 > 127.0.0.1.52344: Flags [F.], seq 1, ack 2, ...
127.0.0.1.52344 > 127.0.0.1.8080: Flags [.],  ack 2, ...
```

1. **Start with the flags and sequence numbers**
   - **Each character in `Flags` is one flag**: `S` is SYN, `.` is ACK, `F` is FIN, `R` is RST, and `P` is PSH (usually carrying data).
   - **The two SYN lines show absolute numbers, later lines relative ones**: tcpdump subtracts each direction's ISN by default, which is why you see `ack 1` and `ack 2`. Add `-S` to always show absolute values.

2. **Then match the lines to the handshake and the close**
   - **The first 3 lines are the handshake, the last 3 the close**: `nc -l` exits as soon as it reads EOF, so its ACK and FIN merge into one `[F.]` (Section 2.1). If the passive side closes a little later, they show up as two segments.
   - **The client that disconnected first is in TIME_WAIT**: run `ss -tan | grep 8080` right away to see it; it is gone a minute later.

For the path a segment takes from the NIC through the protocol stack into the socket buffer, see the [C++ and Linux overview](/zh/ref/cpp-linux/#net) (Chinese).
