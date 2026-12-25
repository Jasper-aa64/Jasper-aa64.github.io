---
title: "Socket Programming: Which Calls the Server and Client Make"
date: 2026-11-02
lastmod: 2026-12-24
slug: "socket-programming"
description: "For one TCP connection the server calls socket, bind, listen, and accept, while the client needs only socket and connect. Covers what each call does in the kernel, sockaddr_in and network byte order, why nearly every server sets SO_REUSEADDR, and a complete blocking echo server and client; then partial reads and writes, and the path from one process or thread per connection to a Reactor on non-blocking sockets and epoll; and finally UDP, joining multicast groups, batch receive with recvmmsg, and Unix domain sockets."
summary: "The server binds an address and listens; the kernel completes handshakes, and accept only dequeues a finished connection and returns a new fd. On the client, connect lets the kernel pick the local port. TCP does not promise one full message per read, so reads and writes loop and the protocol defines message boundaries. Concurrency moves from one process or thread per connection to one thread waiting on many non-blocking sockets with epoll. UDP multicast receivers set SO_REUSEADDR, join the group, turn off IP_MULTICAST_ALL, and drain batches with recvmmsg."
toc: true
math: false
group: cpplinux
topic: net
weight: 120
---

Two processes talking over a network each need an endpoint, and that endpoint is a socket. On Linux it is an fd, still read and written with `read` and `write`; what differs is how a connection is set up. The server must claim an address and wait, and the client must know where to find it. This page covers the call sequence on both sides and what each step does in the kernel, builds a working echo server, scales it from one client at a time to thousands on one thread, and ends with UDP, multicast receive, and local sockets.

## 1. One TCP Connection: The Calls on Each Side

### 1.1 What a Socket Really Is: A Kernel Object With Three Orthogonal Dimensions {#socket-fd}

A socket is not a specific protocol; it is **a kernel communication object holding a send buffer, a receive buffer, and protocol state**, and the `fd` in user space is just an integer handle to it. TCP, UDP, multicast, non-blocking I/O, and `epoll` are not separate worlds—they are **three orthogonal choices on that same kernel object**.

<svg viewBox="0 0 760 344" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Unified socket architecture: user process copies to and from rx/tx buffers of a kernel socket object via an fd, combining a transport engine (TCP/UDP/Unix) and O_NONBLOCK flag, with three orthogonal dimensions below" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .s0bg  { fill: #fbfaf7; }
    .s0sv  { fill: #e3ecf6; stroke: #7d98b8; stroke-width: 1.3; }
    .s0q   { fill: #f6ddd6; stroke: #b4553e; stroke-width: 1.2; stroke-dasharray: 4 2; }
    .s0cl  { fill: #f3e6cf; stroke: #b99254; stroke-width: 1.3; }
    .s0io  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.3; }
    .s0no  { fill: #f4f2ec; stroke: #a8a296; stroke-width: 1.2; stroke-dasharray: 4 3; }
    .s0ink { fill: #1c1b18; font-size: 12.2px; }
    .s0sm  { fill: #1c1b18; font-size: 11.4px; }
    .s0mut { fill: #6b6558; font-size: 11.5px; }
    .s0ttl { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .s0ln  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .s0net { stroke: #b4553e; stroke-width: 1.5; fill: none; }
    .s0ig  { stroke: #5a7fa6; stroke-width: 1.5; stroke-dasharray: 4 3; fill: none; }
    .s0nt  { fill: #b4553e; font-size: 11.8px; }
    .s0igt { fill: #4a6f96; font-size: 11.5px; }
    .s0hd  { fill: #6b6558; }
    .s0hr  { fill: #b4553e; }
    .s0hb  { fill: #5a7fa6; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0sv { fill: #23303f; stroke: #5d7898; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0q  { fill: #4a2f2c; stroke: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0cl { fill: #3d3222; stroke: #a4824a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0io { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0no { fill: #1f1e24; stroke: #6e6a7a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0ink, :root:is([data-theme="dark"], [data-theme="black"]) .s0sm, :root:is([data-theme="dark"], [data-theme="black"]) .s0ttl { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0ln { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0hd { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0net { stroke: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0nt, :root:is([data-theme="dark"], [data-theme="black"]) .s0hr { fill: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0ig { stroke: #7fa6d1; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s0igt, :root:is([data-theme="dark"], [data-theme="black"]) .s0hb { fill: #7fa6d1; }
  </style>
  <defs>
    <marker id="s0a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="s0hd"/></marker>
    <marker id="s0r" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="s0hr"/></marker>
  </defs>
  <rect class="s0bg" x="0" y="0" width="760" height="344" rx="10"/>
  <rect class="s0no" x="20" y="18" width="176" height="176" rx="8"/>
  <text class="s0ttl" x="108" y="42" text-anchor="middle">User Process</text>
  <rect class="s0io" x="34" y="56" width="148" height="30" rx="6"/>
  <text class="s0sm" x="108" y="75" text-anchor="middle">read / recvmmsg</text>
  <rect class="s0io" x="34" y="96" width="148" height="30" rx="6"/>
  <text class="s0sm" x="108" y="115" text-anchor="middle">write / sendto</text>
  <rect class="s0cl" x="34" y="138" width="148" height="44" rx="6"/>
  <text class="s0sm" x="108" y="157" text-anchor="middle">int fd (handle)</text>
  <text class="s0mut" x="108" y="174" text-anchor="middle">setsockopt / epoll</text>
  <rect class="s0sv" x="252" y="18" width="308" height="176" rx="8"/>
  <text class="s0ttl" x="406" y="42" text-anchor="middle">Kernel socket object (via fd)</text>
  <rect class="s0io" x="268" y="56" width="276" height="30" rx="6"/>
  <text class="s0sm" x="406" y="75" text-anchor="middle">Receive buffer (rx buf) — read pulls</text>
  <rect class="s0io" x="268" y="96" width="276" height="30" rx="6"/>
  <text class="s0sm" x="406" y="115" text-anchor="middle">Send buffer (tx buf) — write pushes</text>
  <rect class="s0q" x="268" y="138" width="144" height="44" rx="6"/>
  <text class="s0sm" x="340" y="157" text-anchor="middle">Transport engine</text>
  <text class="s0nt" x="340" y="174" text-anchor="middle">TCP / UDP / Unix</text>
  <rect class="s0cl" x="422" y="138" width="122" height="44" rx="6"/>
  <text class="s0sm" x="483" y="157" text-anchor="middle">O_NONBLOCK</text>
  <text class="s0mut" x="483" y="174" text-anchor="middle">block / non-block</text>
  <rect class="s0no" x="614" y="18" width="126" height="176" rx="8"/>
  <text class="s0ttl" x="677" y="42" text-anchor="middle">Stack / NIC</text>
  <rect class="s0cl" x="626" y="58" width="102" height="40" rx="6"/>
  <text class="s0sm" x="677" y="82" text-anchor="middle">TCP / UDP / IP</text>
  <path class="s0ln" d="M677,98 L677,132" marker-end="url(#s0a)"/>
  <rect class="s0sv" x="626" y="136" width="102" height="46" rx="6"/>
  <text class="s0sm" x="677" y="156" text-anchor="middle">NIC</text>
  <text class="s0mut" x="677" y="173" text-anchor="middle">HW RX/TX ring</text>
  <path class="s0net" d="M252,71 L199,71" marker-end="url(#s0r)"/>
  <text class="s0nt" x="224" y="64" text-anchor="middle">copy</text>
  <path class="s0net" d="M196,111 L249,111" marker-end="url(#s0r)"/>
  <text class="s0nt" x="224" y="104" text-anchor="middle">copy</text>
  <path class="s0net" d="M614,71 L563,71" marker-end="url(#s0r)"/>
  <text class="s0nt" x="587" y="64" text-anchor="middle">enq</text>
  <path class="s0net" d="M560,111 L611,111" marker-end="url(#s0r)"/>
  <text class="s0nt" x="587" y="104" text-anchor="middle">async</text>
  <rect class="s0no" x="20" y="212" width="232" height="114" rx="8"/>
  <text class="s0ink" x="34" y="236" font-weight="700">1. Engine (how bytes move)</text>
  <text class="s0mut" x="34" y="262">· TCP: conn, retransmit, stream</text>
  <text class="s0mut" x="34" y="286">· UDP: datagrams (incl. mcast)</text>
  <text class="s0mut" x="34" y="310">· Unix: local kernel-to-kernel</text>
  <rect class="s0no" x="264" y="212" width="232" height="114" rx="8"/>
  <text class="s0ink" x="278" y="236" font-weight="700">2. Mode (sleep or EAGAIN)</text>
  <text class="s0mut" x="278" y="262">· Blocking: sleep when empty/full</text>
  <text class="s0mut" x="278" y="286">· O_NONBLOCK: instant EAGAIN</text>
  <text class="s0mut" x="278" y="310">· Orthogonal to TCP / UDP</text>
  <rect class="s0no" x="508" y="212" width="232" height="114" rx="8"/>
  <text class="s0ink" x="522" y="236" font-weight="700">3. Wait strategy (driver)</text>
  <text class="s0mut" x="522" y="262">· Few fds: blocking read</text>
  <text class="s0mut" x="522" y="286">· Many fds: non-block + epoll</text>
  <text class="s0mut" x="522" y="310">· 1–2 hot fds: pinned busy-poll</text>
</svg>

1. **What `socket(domain, type, protocol)` allocates in the kernel**
   - **Core resources**: A receive buffer (`rx buf`), a send buffer (`tx buf`), and protocol state/options, referenced by a new `fd`. A freshly created socket has no address or connection yet; `bind`, `connect`, and `setsockopt` fill those in.
   - **Because it is an `fd`, generic file APIs work directly**: `read`, `write`, `close`, and `epoll` all apply.

2. **Three orthogonal dimensions on the same socket**
   1. **Transport engine (how bytes move)**: Chosen at creation—`AF_INET` + `SOCK_STREAM` is TCP (connections, retransmission, byte stream); `AF_INET` + `SOCK_DGRAM` is UDP (connectionless datagrams; multicast is the same UDP socket plus `IP_ADD_MEMBERSHIP` to route a group into `rx buf`); `AF_UNIX` copies directly between local processes.
   2. **Blocking mode (whether empty/full sleeps)**: `O_NONBLOCK` is just a flag on the `fd`, **completely independent of TCP or UDP**—blocking sleeps when a buffer is empty or full, whereas non-blocking returns `EAGAIN` immediately (section 4.3). Both TCP and UDP can be non-blocking.
   3. **Wait strategy (how reads/writes are driven)**: One connection can block directly on `read`; thousands of connections use non-blocking fds with `epoll` (section 4.4); one or two latency-critical fds (such as A/B multicast market data) use pinned non-blocking busy-polling.

3. **Reads and writes only copy between user memory and kernel buffers**
   - **`write` returns once data enters the local send buffer**: Segmentation, transmission, and retransmission happen asynchronously in the kernel; **a successful `write` means the data reached the local kernel, not the peer**, and later link failures surface on subsequent calls.
   - **`read` only drains the local receive buffer**: User code never touches the NIC directly. **DPDK (kernel bypass)** removes this entire kernel socket and protocol stack so user space reads and writes the NIC hardware rings directly (see [Kernel Bypass and DPDK](/ref/kernel-bypass-dpdk/) for how it works and how TCP/ARP/IGMP are handled without the kernel).

### 1.2 Server: socket → bind → listen → accept {#server-calls}

1. **`bind`: claim a fixed address**
   - **Which IP**: `INADDR_ANY` (0.0.0.0) accepts traffic to this port on every local address; 127.0.0.1 accepts only local traffic; a specific interface address accepts only traffic sent to that address.
   - **Common failures**: `EADDRINUSE` if the port is taken, `EACCES` for ports below 1024 without privilege (by default), `EADDRNOTAVAIL` if the IP is not local. Port 0 lets the kernel pick a free port, which `getsockname` reports.

2. **`listen`: turn it into a listening socket**
   - **The kernel handles handshakes**: From here on it answers incoming handshakes and queues finished connections for the program to collect.
   - **The backlog limits the completed queue**: The effective limit is the smaller of the backlog and `net.core.somaxconn`; larger values are silently capped.

3. **`accept`: take one finished connection off the queue**
   - **The kernel completes the three-way handshake before `accept`; `accept` only collects the result**: The connection's kernel state already exists when the handshake finishes. `accept` attaches a new fd to it and returns, sleeping if the queue is empty.
   - **Two kinds of fd**: The new fd talks to this client; the listening fd stays open for the next one.
   - **When to call `accept`**: The application does not guess when clients arrive. In blocking mode it simply loops on `accept` and sleeps until the kernel wakes it on a queued connection; in non-blocking mode it registers the listening fd with `epoll` and drains `accept4` whenever `EPOLLIN` reports the queue is non-empty (section 4.4).
   - **How connections are told apart**: Every connection fd has the same local port as the listener. The kernel distinguishes them by the full 4-tuple (both IPs and both ports), so one listening port can carry far more than 65535 connections.

[TCP States](/ref/tcp-states/) covers which handshake step and state each call maps to, and what happens when either queue fills.

### 1.3 Client: socket → connect, With the Kernel Picking the Local Address {#client-calls}

1. **What `connect` does**
   - **Picks a local address**: Clients normally skip `bind`. The routing table determines the source IP, and the port comes from the ephemeral range (32768–60999 by default). One ephemeral port can serve several destinations at once as long as the 4-tuples differ.
   - **Performs the handshake**: It sends a SYN and blocks until the SYN+ACK arrives and the ACK is sent, which takes about one round trip.

2. **Check `errno` on failure**
   - **`ECONNREFUSED`**: The host is up but nothing listens on that port; it replied with RST, so the call fails at once.
   - **`ETIMEDOUT`**: No response at all. The kernel gives up after several SYN retransmissions, about two minutes by default. To give up sooner, use a non-blocking `connect` with your own timeout (section 4.3).
   - **`EINTR`**: The handshake continues in the background, so do not simply call `connect` again (it returns `EALREADY`). Wait until the fd is writable, then read the result from `SO_ERROR`.
   - **Do not reuse a failed socket**: `close` it and create a new one.

3. **Once connected, the two sides are symmetric**
   - **Transfer and close**: Both use `read` and `write`, and either may `close` first; the side that closes first ends up in TIME_WAIT.
   - **`close` does not always send FIN**: If another fd refers to the same socket (`dup`, `fork`), `close` only drops a reference. If unread data remains in the receive buffer, `close` sends RST and the peer sees `ECONNRESET`.

<svg viewBox="0 0 760 476" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Server calls socket, setsockopt, bind, and listen; the kernel completes the 3-way handshake and places the connection into the completed queue before accept retrieves it, followed by byte-stream I/O and 4-way close" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .s1bg  { fill: #fbfaf7; }
    .s1sv  { fill: #e3ecf6; stroke: #7d98b8; stroke-width: 1.3; }
    .s1q   { fill: #f6ddd6; stroke: #b4553e; stroke-width: 1.2; stroke-dasharray: 4 2; }
    .s1cl  { fill: #f3e6cf; stroke: #b99254; stroke-width: 1.3; }
    .s1io  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.3; }
    .s1ink { fill: #1c1b18; font-size: 12.5px; }
    .s1mut { fill: #6b6558; font-size: 12px; }
    .s1ttl { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .s1ln  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .s1net { stroke: #b4553e; stroke-width: 1.5; fill: none; }
    .s1nt  { fill: #b4553e; font-size: 12px; }
    .s1hd  { fill: #6b6558; }
    .s1hr  { fill: #b4553e; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s1bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s1sv { fill: #23303f; stroke: #5d7898; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s1q  { fill: #4a2f2c; stroke: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s1cl { fill: #3d3222; stroke: #a4824a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s1io { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s1ink, :root:is([data-theme="dark"], [data-theme="black"]) .s1ttl { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s1mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s1ln { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s1hd { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s1net { stroke: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s1nt, :root:is([data-theme="dark"], [data-theme="black"]) .s1hr { fill: #e08a70; }
  </style>
  <defs>
    <marker id="s1a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="s1hd"/></marker>
    <marker id="s1r" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="s1hr"/></marker>
  </defs>
  <rect class="s1bg" x="0" y="0" width="760" height="476" rx="10"/>
  <text class="s1ttl" x="40" y="30">Server</text>
  <text class="s1ttl" x="460" y="30">Client</text>
  <rect class="s1sv" x="40" y="44" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="66">socket(): an fd, no address yet</text>
  <rect class="s1sv" x="40" y="94" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="116">setsockopt(SO_REUSEADDR)</text>
  <rect class="s1sv" x="40" y="144" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="166">bind(): claim IP and port</text>
  <rect class="s1sv" x="40" y="194" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="216">listen(): kernel answers handshakes</text>
  <rect class="s1q" x="100" y="246" width="140" height="24" rx="12"/>
  <text class="s1nt" x="170" y="262" text-anchor="middle">completed queue</text>
  <rect class="s1sv" x="40" y="288" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="310">accept(): take a ready connection</text>
  <rect class="s1io" x="40" y="354" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="376">read() / write() on the new fd</text>
  <rect class="s1sv" x="40" y="420" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="442">close(): send FIN</text>
  <path class="s1ln" d="M170,78 L170,92" marker-end="url(#s1a)"/>
  <path class="s1ln" d="M170,128 L170,142" marker-end="url(#s1a)"/>
  <path class="s1ln" d="M170,178 L170,192" marker-end="url(#s1a)"/>
  <path class="s1ln" d="M170,228 L170,244" marker-end="url(#s1a)"/>
  <path class="s1ln" d="M170,270 L170,286" marker-end="url(#s1a)"/>
  <path class="s1ln" d="M170,322 L170,352" marker-end="url(#s1a)"/>
  <path class="s1ln" d="M170,388 L170,418" marker-end="url(#s1a)"/>
  <rect class="s1cl" x="460" y="44" width="260" height="34" rx="6"/>
  <text class="s1ink" x="474" y="66">socket()</text>
  <rect class="s1cl" x="460" y="194" width="260" height="34" rx="6"/>
  <text class="s1ink" x="474" y="216">connect(): returns once established</text>
  <rect class="s1io" x="460" y="354" width="260" height="34" rx="6"/>
  <text class="s1ink" x="474" y="376">write() / read()</text>
  <rect class="s1cl" x="460" y="420" width="260" height="34" rx="6"/>
  <text class="s1ink" x="474" y="442">close(): send FIN</text>
  <path class="s1ln" d="M590,78 L590,192" marker-end="url(#s1a)"/>
  <path class="s1ln" d="M590,228 L590,352" marker-end="url(#s1a)"/>
  <path class="s1ln" d="M590,388 L590,418" marker-end="url(#s1a)"/>
  <path class="s1net" d="M457,206 L303,206" marker-end="url(#s1r)"/>
  <path class="s1net" d="M303,216 L457,216" marker-end="url(#s1r)"/>
  <text class="s1nt" x="380" y="198" text-anchor="middle">SYN / SYN+ACK (kernel)</text>
  <path class="s1net" d="M480,228 L480,258 L243,258" marker-end="url(#s1r)"/>
  <text class="s1nt" x="362" y="251" text-anchor="middle">ACK arrives, queued</text>
  <path class="s1net" d="M303,366 L457,366" marker-end="url(#s1r)"/>
  <path class="s1net" d="M457,376 L303,376" marker-end="url(#s1r)"/>
  <text class="s1nt" x="380" y="359" text-anchor="middle">byte stream</text>
  <path class="s1net" d="M303,432 L457,432" marker-end="url(#s1r)"/>
  <path class="s1net" d="M457,442 L303,442" marker-end="url(#s1r)"/>
  <text class="s1nt" x="380" y="425" text-anchor="middle">4-way close</text>
</svg>

## 2. Addresses and Byte Order

### 2.1 sockaddr_in: Every Address Goes Through One Generic Pointer {#sockaddr}

`bind`, `connect`, and `accept` must handle IPv4, IPv6, and local paths, and C has no overloading, so they all take a `struct sockaddr*` plus a length. On Linux the first field of every address struct is the address family; the kernel reads it first, then interprets the remaining bytes accordingly. IPv4 uses `sockaddr_in`:

```cpp
struct sockaddr_in {
    sa_family_t    sin_family;   // AF_INET
    in_port_t      sin_port;     // port, network byte order
    struct in_addr sin_addr;     // IPv4 address, network byte order
    unsigned char  sin_zero[8];  // padding up to the size of sockaddr
};
```

- **Cast at the call**: Convert `sockaddr_in*` to `sockaddr*` and pass the size of the actual struct.
- **Peer may be IPv4 or IPv6**: Receive into a `sockaddr_storage`, which is large enough for any of them, then branch on `ss_family`.
- **Use `getaddrinfo` to resolve names**: It consults `/etc/hosts` and DNS as configured and returns a list of filled-in `sockaddr`s, possibly both IPv4 and IPv6.
  - **Try each entry**: Walk the list and `connect` until one succeeds; trying only the first fails on hosts with broken IPv6. Free the list with `freeaddrinfo`.
  - **Errors are not in `errno`**: Check the return value and print it with `gai_strerror`.
  - **It blocks**: There is no non-blocking mode, so never call it directly in an event loop.

### 2.2 Network Byte Order: Multi-Byte Integers Are Big-Endian {#byte-order}

Port 9000 is 0x2328 as a 2-byte integer. x86 and mainstream ARM systems are little-endian and store the low byte first, so memory holds `28 23`. TCP/IP headers are big-endian, high byte first, so the wire must carry `23 28`. The value therefore has to be converted before it goes into a header. Output on x86:

```text
9000 = 0x2328, in memory: 28 23
after htons, in memory: 23 28
192.168.1.1 network order: 192 168 1 1
```

- **The names give the direction**: h is host, n is network, s is 16 bits (ports), l is 32 bits (IPv4 addresses). `htons` converts a port from host to network order and `ntohs` converts back; `htonl` and `ntohl` work the same way. On big-endian machines they do nothing, so calling them is always correct.
- **Use `inet_pton` for address strings**: It turns dotted decimal into 4 bytes already in network order, so no `htonl` is needed. It returns 1 on success and 0, not -1, for a malformed string, so test for `!= 1`. `inet_ntop` does the reverse for printing a peer address.
- **Only the port and address in `sockaddr` need converting, because the kernel puts them into protocol headers**: The kernel does not interpret the bytes you `write`. The byte order of integers inside them is up to your protocol, as long as both ends agree.

### 2.3 SO_REUSEADDR: Restarting Without Being Blocked by TIME_WAIT {#so-reuseaddr}

1. **The problem it solves**
   - **Symptom**: Connections the server closed first stay in TIME_WAIT for 60 s and still hold the local port. A restarted server fails to `bind` that port with `EADDRINUSE` for up to a minute.
   - **Fix**: Set `SO_REUSEADDR` before `bind`. As long as no socket is listening on the port, `bind` succeeds whether the leftovers are in TIME_WAIT or still-open old connections.
   - **Both the old and new sockets need it**: Linux's conflict check also looks at whether the old socket had the option set (connections inherit it from the listener). If the previous version did not set it, the first restart after adding it can still fail.

2. **It does not let two processes listen on the same port**
   - **A second TCP listener still fails**: To share a port between listeners, use `SO_REUSEPORT`. Every socket, including the first, must set it before `bind`, and all must belong to the same user. The kernel spreads new connections across them by 4-tuple hash, so several processes or threads can each `accept` on their own socket.
   - **Scaling down drops connections**: When one of those listeners closes, connections already in its queue but not yet accepted are reset by default.
   - **UDP behaves differently**: UDP sockets that all set `SO_REUSEADDR` can bind the same port at the same time, which multicast receivers rely on (section 5.2).

Section 2 of [TCP States](/ref/tcp-states/) explains why TIME_WAIT must wait and what to do when a client runs out of ports.

## 3. A Complete Echo Server

### 3.1 Server: One Client at a Time {#echo-server}

It sends back whatever it receives and accepts the next client once the current one disconnects:

```cpp
// echo_server.cpp: an echo server that serves one client at a time
#include <arpa/inet.h>
#include <netinet/in.h>
#include <sys/socket.h>
#include <unistd.h>
#include <cerrno>
#include <csignal>
#include <cstdio>
#include <cstdlib>

static void die(const char* what) { std::perror(what); std::exit(1); }

// write may accept only part of the data, so loop until it is all written
static bool write_all(int fd, const char* p, size_t n) {
    while (n > 0) {
        ssize_t k = write(fd, p, n);
        if (k < 0) {
            if (errno == EINTR) continue;           // interrupted by a signal: retry
            return false;
        }
        p += k;
        n -= static_cast<size_t>(k);
    }
    return true;
}

int main() {
    std::signal(SIGPIPE, SIG_IGN);                 // writing to a dead connection reports EPIPE, doesn't kill us

    int lfd = socket(AF_INET, SOCK_STREAM, 0);     // (1) a TCP socket with no address yet
    if (lfd < 0) die("socket");
    int on = 1;                                    // don't let old connections hold the port on restart
    if (setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof on) < 0) die("setsockopt");

    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port = htons(9000);                   // port in network byte order
    addr.sin_addr.s_addr = htonl(INADDR_ANY);      // accept on every local address
    if (bind(lfd, reinterpret_cast<sockaddr*>(&addr), sizeof addr) < 0) die("bind");  // (2)
    if (listen(lfd, SOMAXCONN) < 0) die("listen");                                     // (3)

    for (;;) {
        sockaddr_in peer{};
        socklen_t len = sizeof peer;
        int cfd = accept(lfd, reinterpret_cast<sockaddr*>(&peer), &len);  // (4) take a finished connection
        if (cfd < 0) {
            if (errno == EINTR || errno == ECONNABORTED) continue;        // affects only this connection
            die("accept");
        }
        char ip[INET_ADDRSTRLEN];
        inet_ntop(AF_INET, &peer.sin_addr, ip, sizeof ip);
        std::printf("client %s:%d\n", ip, ntohs(peer.sin_port));

        char buf[4096];
        for (;;) {
            ssize_t n = read(cfd, buf, sizeof buf);    // (5) take whatever is buffered
            if (n == 0) break;                         // peer closed its sending side
            if (n < 0) {
                if (errno == EINTR) continue;
                break;                                 // e.g. the peer sent RST
            }
            if (!write_all(cfd, buf, static_cast<size_t>(n))) break;
        }
        close(cfd);                                    // (6) send FIN
    }
}
```

- **`accept`'s `len` is a value-result argument**: It holds the buffer size on entry and the actual address length on return, so reset it before every call.
- **`read` returns 0**: The peer sent FIN and no more data will come. It may only have half-closed and still be waiting for a reply, so finish writing before `close`; this server already does, since it writes back after every read.
- **`read` returns -1 with `ECONNRESET`**: The peer sent RST.
- **An `accept` error does not mean the server is broken**: Linux reports network errors already pending on the new connection (`ENETUNREACH`, `EHOSTUNREACH`, `EPROTO`, and so on) through `accept`. A long-running service should log them and keep accepting rather than exit as this example does.

Compile and run it, connect with `nc 127.0.0.1 9000`, and every line you type comes back.

### 3.2 Client {#echo-client}

```cpp
// echo_client.cpp: send one message, wait for the echo
#include <arpa/inet.h>
#include <netinet/in.h>
#include <sys/socket.h>
#include <unistd.h>
#include <cerrno>
#include <cstdio>
#include <cstring>

int main(int argc, char** argv) {
    const char* host = argc > 1 ? argv[1] : "127.0.0.1";
    int fd = socket(AF_INET, SOCK_STREAM, 0);
    if (fd < 0) { std::perror("socket"); return 1; }

    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port = htons(9000);
    if (inet_pton(AF_INET, host, &addr.sin_addr) != 1) {    // "127.0.0.1" → 4 bytes, network byte order
        std::fprintf(stderr, "bad address: %s\n", host);
        return 1;
    }
    if (connect(fd, reinterpret_cast<sockaddr*>(&addr), sizeof addr) < 0) {  // the handshake happens here
        std::perror("connect");
        return 1;
    }

    const char* msg = "hello";
    size_t want = std::strlen(msg);
    for (size_t sent = 0; sent < want; ) {     // same idea as the server's write_all
        ssize_t n = send(fd, msg + sent, want - sent, MSG_NOSIGNAL);
        if (n < 0 && errno == EINTR) continue;
        if (n < 0) { std::perror("send"); return 1; }
        sent += static_cast<size_t>(n);
    }

    char buf[64];
    size_t got = 0;
    while (got < want) {                       // the echo may arrive in pieces: stop only when complete
        ssize_t n = read(fd, buf + got, want - got);
        if (n < 0 && errno == EINTR) continue;
        if (n < 0) { std::perror("read"); return 1; }
        if (n == 0) { std::fprintf(stderr, "server closed early\n"); return 1; }
        got += static_cast<size_t>(n);
    }
    std::printf("echo: %.*s\n", static_cast<int>(got), buf);
    close(fd);
}
```

- **Stop only when everything has arrived**: The client knows it sent 5 bytes, so it reads until it has 5 instead of assuming one read is enough.
- **Writing everything before reading deadlocks on large data**: If the client only writes, the echo fills its receive buffer, the server blocks in `write` and stops reading, and the client then blocks in `write` too. For bulk data, interleave reads and writes with a non-blocking socket or two threads.

### 3.3 TCP Is a Byte Stream: read and write May Both Be Partial {#partial-io}

1. **Reading: one `read` is not one message**
   - **Boundaries are not preserved**: If one end writes `"hello"` and then `"world"`, the other may read `"helloworld"` at once, or `"hel"` first and the rest later. Each read returns whatever has accumulated in the receive buffer.
   - **The application protocol must define message boundaries**: Fixed-length messages; delimiters, such as newlines or the blank line that ends HTTP headers; or a length given ahead of the message, as HTTP's `Content-Length` does for the body.
   - **The receiver needs its own buffer**: Accumulate bytes, process each complete message, and keep the remainder for the next one. [TCP and UDP, section 5](/ref/tcp-reliability/#sticky-packets) covers the causes and a complete frame decoder.

2. **Writing: the return value may be less than requested**
   - **Blocking sockets**: `write` usually returns only after copying everything into the send buffer, but a signal after a partial copy, or an expired `SO_SNDTIMEO`, makes it return the count so far.
   - **Non-blocking sockets**: `write` accepts as much as fits and returns `EAGAIN` when nothing fits. That is why `write_all` in 3.1 loops and resumes where it stopped.

3. **Writing after the peer has closed**
   - **What happens**: The first `write` often succeeds because the data only enters the local buffer, and the peer answers with RST. The next `write` returns `EPIPE` and the kernel sends `SIGPIPE`, which kills the process by default.
   - **Handling**: Call `signal(SIGPIPE, SIG_IGN)` at startup, or use `send(fd, buf, n, MSG_NOSIGNAL)` instead of `write`, and treat it as an ordinary error.

4. **`EINTR`: a signal arrives while the call is asleep**
   - **When you see it**: glibc's `signal()` sets `SA_RESTART`, so `read`, `write`, and `accept` restart automatically. They return `EINTR` if the handler was installed by `sigaction` without that flag, or if the socket has a send or receive timeout.
   - **`epoll_wait` and `poll` never restart automatically**, so always be ready to retry.

## 4. Serving Many Clients at Once

### 4.1 One Process per Connection: fork {#fork-per-conn}

While the server in 3.1 serves one client, the others wait in the queue. The most direct fix is to `fork` a child for each accepted connection while the parent goes straight back to `accept`:

```cpp
signal(SIGCHLD, SIG_IGN);                 // the kernel reaps exited children: no zombies
for (;;) {
    int cfd = accept(lfd, nullptr, nullptr);
    if (cfd < 0) continue;
    pid_t pid = fork();
    if (pid == 0) {                       // child
        close(lfd);                       // the child doesn't need the listening socket
        serve(cfd);
        close(cfd);
        _exit(0);
    }
    if (pid < 0) perror("fork");          // process limit reached: drop this connection
    close(cfd);                           // parent drops its copy, leaving the child's as the only reference
}
```

- **The parent must `close(cfd)`**: After `fork`, parent and child each have an fd table entry for the same connection, and the kernel sends FIN only when the last reference closes. Otherwise the connection stays open after the child finishes, the client never sees FIN, and the parent leaks fds.
- **Children must be reaped**: Either ignore `SIGCHLD`, or loop on `waitpid(-1, nullptr, WNOHANG)` in its handler until nothing is left to reap. The loop matters because several children exiting together may produce only one signal.
- **The benefit is isolation**: A crash while handling one connection kills only that child.
- **The cost is high**: Each connection needs a process, `fork` copies page tables, and switching between processes changes address spaces. Hundreds of connections are fine; tens of thousands are not.

[Processes, Threads, and fork](/zh/ref/process-thread-fork/) (Chinese) covers `fork` and copy-on-write in detail.

### 4.2 One Thread per Connection {#thread-per-conn}

Replace `fork` with `std::thread(serve, cfd).detach()` to get one thread per connection, with `serve` responsible for the final `close(cfd)`.

- **Benefits**: Threads are cheaper to create than processes, switching between them keeps the same page tables, and they share data directly. The code is still blocking and reads top to bottom for each connection.
- **Isolation is gone**: A segfault in one thread takes down the process and every connection. If a thread cannot be created, `std::thread` throws `std::system_error`, which also ends the process if uncaught.
- **Thread count equals connection count**:
  - **Memory**: Each thread has its own stack (Linux reserves 8 MiB of virtual space by default and uses physical memory only for touched pages), plus a kernel stack and scheduler structures.
  - **Switching**: Threads spend most of their time asleep in `read`, where they use no CPU, but each message requires a wakeup and a context switch. With many active connections, time goes into switching and rewarming caches.
- **A fixed-size thread pool does not help**: A thread blocked in `read` on a slow client is occupied, and slow connections soon fill the pool.

This is the C10K problem: ten thousand connections should not need ten thousand threads. **The root cause is that waiting for data occupies a whole thread; to need fewer threads, waiting must stop occupying one.**

### 4.3 Non-Blocking Sockets: EAGAIN Instead of Sleeping {#nonblocking}

Sockets are **blocking** by default: calling `read` on an empty buffer puts the calling thread to sleep until data arrives. To let one thread manage many connections, a single idle connection must never stall that thread. Setting `O_NONBLOCK` tells the kernel not to sleep when an operation cannot proceed; instead, it returns `-1` immediately with `errno = EAGAIN` ("not ready now, try later") and hands control straight back.

1. **How the four blocking calls change**
   - **`read`**: Returns `-1` with `EAGAIN` when the receive buffer is empty (same value as `EWOULDBLOCK` on Linux). A return of `0` still means the peer closed its write side; never confuse the two.
   - **`write`**: Copies as much as fits and returns the actual byte count, or returns `EAGAIN` when the send buffer is full (buffer the remaining bytes in user space and retry later).
   - **`accept`**: Returns `EAGAIN` immediately when the completed-connection queue is empty.
   - **`connect`**: Sends SYN and returns `-1` with `EINPROGRESS` while the handshake runs in the background. Wait for the fd to become writable via `epoll`/`poll`, then inspect the result with `getsockopt(fd, SOL_SOCKET, SO_ERROR, ...)` — writability alone does not mean success, because a failed handshake also triggers writability.

2. **How to enable it (and a common pitfall)**
   - **Enabling**: On an existing fd, use `fcntl(fd, F_SETFL, fcntl(fd, F_GETFL) | O_NONBLOCK)`; on a new socket, pass `SOCK_NONBLOCK` to `socket()` to save a syscall.
   - **Accepted fds do not inherit `O_NONBLOCK`**: On Linux, a non-blocking listener still returns blocking connection fds from plain `accept()`; use `accept4(..., SOCK_NONBLOCK)` to set it explicitly.

3. **Two distinct ways to use non-blocking sockets**
   - **Many connections (thousands of fds) — pair with `epoll` (4.4)**:
     - **Non-blocking alone is wasteful**: Polling thousands of fds in a loop burns CPU on `EAGAIN` misses; use `epoll_wait` so the kernel reports only the ready fds.
     - **`epoll` alone cannot safely use blocking fds**: Edge-triggered mode requires draining until `EAGAIN`, where a blocking fd would sleep forever. Even in level-triggered mode, "readable" is only a snapshot at notification time — another thread sharing the listener may take the connection before your `accept`, or the kernel may drop a UDP datagram on checksum failure at read time, leaving a blocking call stuck and stalling the whole loop.
   - **A handful of ultra-low-latency fds — pinned busy-polling (no `epoll`, see 5.2)**:
     - **Concrete example — A/B dual-feed market data**: A single channel carries two redundant multicast streams (A and B, 2 non-blocking UDP fds). One dedicated pinned core loops tightly between them — poll A, get `EAGAIN`, immediately poll B, get `EAGAIN`, and loop straight back to A; whichever arrives first is deduplicated and applied to the order book inline on the same lock-free thread without ever sleeping.
     - **Trade-off**: With only one or two fds, direct polling skips `epoll_wait` itself and — more importantly — trades 100% of one core to eliminate the multi-microsecond sleep/wakeup latency and L1/L2 cache cooling.

[epoll](/zh/ref/epoll-internals/) (Chinese) covers how epoll inspects only ready fds, how level- and edge-triggered modes differ, and where `epoll_wait` sleep/wakeup costs come from.

### 4.4 Reactor: One Thread Waits for Events and Dispatches Them to Handlers {#reactor}

Combining the two gives the Reactor pattern. An event loop blocks in `epoll_wait`, the only place the thread ever sleeps. When it wakes, it calls the handler registered for each ready fd. Handlers do only non-blocking work and return to the loop at once.

```cpp
// reactor.cpp: one thread, one epoll instance, non-blocking sockets
#include <netinet/in.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <unistd.h>
#include <cerrno>
#include <cstdio>

int make_listener();                      // socket + bind + listen as above, but with SOCK_NONBLOCK

static void on_readable(int fd) {         // edge-triggered: read until EAGAIN
    char buf[4096];
    for (;;) {
        ssize_t n = read(fd, buf, sizeof buf);
        if (n > 0) { /* process n bytes; replies must also handle partial writes */ continue; }
        if (n == 0) { close(fd); return; }                 // peer closed
        if (errno == EAGAIN || errno == EWOULDBLOCK) return;  // drained for now
        if (errno == EINTR) continue;
        close(fd); return;
    }
}

int main() {
    int lfd = make_listener();
    int ep = epoll_create1(EPOLL_CLOEXEC);
    epoll_event ev{};
    ev.events = EPOLLIN;                                   // level-triggered for the listener
    ev.data.fd = lfd;
    epoll_ctl(ep, EPOLL_CTL_ADD, lfd, &ev);

    epoll_event evs[64];
    for (;;) {
        int n = epoll_wait(ep, evs, 64, -1);               // the only place we sleep; -1 on a signal: just loop again
        for (int i = 0; i < n; ++i) {
            int fd = evs[i].data.fd;
            if (fd == lfd) {                               // listener readable = new connections
                for (;;) {
                    int cfd = accept4(lfd, nullptr, nullptr, SOCK_NONBLOCK | SOCK_CLOEXEC);
                    if (cfd < 0) {
                        if (errno == EINTR || errno == ECONNABORTED) continue;
                        break;                             // EAGAIN: batch done; EMFILE: see below
                    }
                    epoll_event cev{};
                    cev.events = EPOLLIN | EPOLLET;
                    cev.data.fd = cfd;
                    if (epoll_ctl(ep, EPOLL_CTL_ADD, cfd, &cev) < 0) close(cfd);
                }
            } else {
                on_readable(fd);                           // dispatch to this connection's handler
            }
        }
    }
}
```

1. **A real server gives each connection two buffers**
   - **Input buffer**: Accumulates bytes until a full message can be processed (section 3.3).
   - **Output buffer**: When `write` returns `EAGAIN`, store the remainder and add `EPOLLOUT` for that fd. Resume when it is writable, and remove `EPOLLOUT` once everything is written. Otherwise, in level-triggered mode, `epoll_wait` keeps reporting it writable because the send buffer almost always has room, and the loop spins.
   - **Cap the output buffer**: If a client sends requests but never reads replies, the backlog grows until memory runs out. Past the cap, stop reading from that connection or disconnect it.

2. **Three easily missed edge cases**
   - **Running out of fds (`EMFILE`) makes the loop spin**: `accept4` fails but the connection stays queued, so the level-triggered listener is reported on every iteration at 100% CPU. Common fixes are to stop watching the listener temporarily, or to keep a spare fd in reserve and use it to accept and immediately close the connection.
   - **One fast connection can starve the rest**: If the peer keeps sending, "read until `EAGAIN`" never ends. Cap the bytes read per turn and remember unfinished connections for the next iteration.
   - **fd numbers get reused**: If a handler closes a different connection, its fd number may go to a new connection while the current batch still holds an event for the old one. A common fix is to defer `close` until the batch is done.

3. **Using multiple cores**
   - **One loop per thread**: The main loop only accepts and hands connections to worker loops in turn. All I/O for a connection then stays on its worker thread, with no locks. muduo and Netty both work this way.
   - **Send slow work to a [thread pool](/zh/ref/thread-pool-future/) (Chinese)**: If a message needs heavy computation or a blocking call (a database query, a disk read), compute elsewhere and pass the result back to the connection's own loop for writing, waking that loop with an `eventfd`. The connection may be gone by then, so the code must be able to detect that.

4. **Reactor vs. Proactor**
   - **Reactor**: epoll only says "you can read now"; you still call `read` to copy the data.
   - **Proactor**: The program submits "read into this buffer" and is notified when the kernel has finished. Windows IOCP and Linux io_uring work this way.

**The Reactor has one constraint: never block in the event loop, because a single blocking call stalls every connection on that loop.**

<svg viewBox="0 0 760 300" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Three concurrency models: one process per connection, where the parent accepts and forks a child; one thread per connection, where thread count equals connection count; and one thread plus epoll, where every connection is registered with epoll and the event loop dispatches ready events to per-connection callbacks" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .s2bg  { fill: #fbfaf7; }
    .s2pn  { fill: #f4f2ec; stroke: #d6d1c4; stroke-width: 1.2; }
    .s2top { fill: #e3ecf6; stroke: #7d98b8; stroke-width: 1.3; }
    .s2wk  { fill: #f3e6cf; stroke: #b99254; stroke-width: 1.3; }
    .s2ev  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.3; }
    .s2cn  { fill: #fbfaf7; stroke: #6b6558; stroke-width: 1.2; }
    .s2ink { fill: #1c1b18; font-size: 12.5px; }
    .s2mut { fill: #6b6558; font-size: 12px; }
    .s2ttl { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .s2ln  { stroke: #6b6558; stroke-width: 1.3; fill: none; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s2bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s2pn { fill: #1f1e24; stroke: #3a3842; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s2top { fill: #23303f; stroke: #5d7898; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s2wk { fill: #3d3222; stroke: #a4824a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s2ev { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s2cn { fill: #17161b; stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s2ink, :root:is([data-theme="dark"], [data-theme="black"]) .s2ttl { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s2mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s2ln { stroke: #a19caf; }
  </style>
  <rect class="s2bg" x="0" y="0" width="760" height="300" rx="10"/>
  <rect class="s2pn" x="12" y="12" width="236" height="276" rx="8"/>
  <text class="s2ttl" x="26" y="38">One process per connection</text>
  <rect class="s2top" x="56" y="54" width="148" height="34" rx="6"/>
  <text class="s2ink" x="130" y="76" text-anchor="middle">parent: accept</text>
  <path class="s2ln" d="M130,88 L54,128"/>
  <path class="s2ln" d="M130,88 L130,128"/>
  <path class="s2ln" d="M130,88 L206,128"/>
  <text class="s2mut" x="136" y="122">fork</text>
  <rect class="s2wk" x="24" y="128" width="60" height="34" rx="6"/>
  <text class="s2ink" x="54" y="150" text-anchor="middle">child</text>
  <rect class="s2wk" x="100" y="128" width="60" height="34" rx="6"/>
  <text class="s2ink" x="130" y="150" text-anchor="middle">child</text>
  <rect class="s2wk" x="176" y="128" width="60" height="34" rx="6"/>
  <text class="s2ink" x="206" y="150" text-anchor="middle">child</text>
  <path class="s2ln" d="M54,162 L54,190"/>
  <path class="s2ln" d="M130,162 L130,190"/>
  <path class="s2ln" d="M206,162 L206,190"/>
  <circle class="s2cn" cx="54" cy="200" r="10"/>
  <circle class="s2cn" cx="130" cy="200" r="10"/>
  <circle class="s2cn" cx="206" cy="200" r="10"/>
  <text class="s2mut" x="26" y="238">A crash kills only one connection</text>
  <text class="s2mut" x="26" y="258">fork and address-space switch: costly</text>
  <rect class="s2pn" x="262" y="12" width="236" height="276" rx="8"/>
  <text class="s2ttl" x="276" y="38">One thread per connection</text>
  <rect class="s2top" x="306" y="54" width="148" height="34" rx="6"/>
  <text class="s2ink" x="380" y="76" text-anchor="middle">main: accept</text>
  <path class="s2ln" d="M380,88 L304,128"/>
  <path class="s2ln" d="M380,88 L380,128"/>
  <path class="s2ln" d="M380,88 L456,128"/>
  <rect class="s2wk" x="274" y="128" width="60" height="34" rx="6"/>
  <text class="s2ink" x="304" y="150" text-anchor="middle">thread</text>
  <rect class="s2wk" x="350" y="128" width="60" height="34" rx="6"/>
  <text class="s2ink" x="380" y="150" text-anchor="middle">thread</text>
  <rect class="s2wk" x="426" y="128" width="60" height="34" rx="6"/>
  <text class="s2ink" x="456" y="150" text-anchor="middle">thread</text>
  <path class="s2ln" d="M304,162 L304,190"/>
  <path class="s2ln" d="M380,162 L380,190"/>
  <path class="s2ln" d="M456,162 L456,190"/>
  <circle class="s2cn" cx="304" cy="200" r="10"/>
  <circle class="s2cn" cx="380" cy="200" r="10"/>
  <circle class="s2cn" cx="456" cy="200" r="10"/>
  <text class="s2mut" x="276" y="238">Linear code; blocking is fine</text>
  <text class="s2mut" x="276" y="258">Threads = connections, most asleep</text>
  <rect class="s2pn" x="512" y="12" width="236" height="276" rx="8"/>
  <text class="s2ttl" x="526" y="38">One thread + epoll</text>
  <rect class="s2ev" x="556" y="54" width="148" height="34" rx="6"/>
  <text class="s2ink" x="630" y="76" text-anchor="middle">epoll_wait</text>
  <path class="s2ln" d="M630,88 L630,128"/>
  <rect class="s2ev" x="540" y="128" width="180" height="34" rx="6"/>
  <text class="s2ink" x="630" y="150" text-anchor="middle">dispatch to callbacks</text>
  <path class="s2ln" d="M554,190 L600,162"/>
  <path class="s2ln" d="M630,190 L630,162"/>
  <path class="s2ln" d="M706,190 L660,162"/>
  <circle class="s2cn" cx="554" cy="200" r="10"/>
  <circle class="s2cn" cx="630" cy="200" r="10"/>
  <circle class="s2cn" cx="706" cy="200" r="10"/>
  <text class="s2mut" x="526" y="238">Thread count is fixed</text>
  <text class="s2mut" x="526" y="258">One blocking callback stalls all</text>
</svg>

## 5. UDP and Local Sockets

### 5.1 UDP: No Connection, One Datagram per recvfrom {#udp}

A UDP socket from `socket(AF_INET, SOCK_DGRAM, 0)` has no handshake, so there is no `listen` or `accept`. The server binds a port and calls `recvfrom`, which returns the data and fills in the sender's address; passing that address to `sendto` sends the reply. A client can skip `bind`, and the kernel picks an ephemeral port on its first `sendto`.

<svg viewBox="0 0 760 314" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="UDP server and client call sequence: no listen, accept, connect, or handshake; exchange independent datagrams directly via recvfrom and sendto, then close locally" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .s3bg  { fill: #fbfaf7; }
    .s3sv  { fill: #e3ecf6; stroke: #7d98b8; stroke-width: 1.3; }
    .s3q   { fill: #f6ddd6; stroke: #b4553e; stroke-width: 1.2; stroke-dasharray: 4 2; }
    .s3cl  { fill: #f3e6cf; stroke: #b99254; stroke-width: 1.3; }
    .s3io  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.3; }
    .s3no  { fill: #f4f2ec; stroke: #a8a296; stroke-width: 1.2; stroke-dasharray: 4 3; }
    .s3ink { fill: #1c1b18; font-size: 12.2px; }
    .s3sm  { fill: #1c1b18; font-size: 11.4px; }
    .s3mut { fill: #6b6558; font-size: 11.5px; }
    .s3ttl { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .s3ln  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .s3net { stroke: #b4553e; stroke-width: 1.5; fill: none; }
    .s3ig  { stroke: #5a7fa6; stroke-width: 1.5; stroke-dasharray: 4 3; fill: none; }
    .s3nt  { fill: #b4553e; font-size: 11.8px; }
    .s3igt { fill: #4a6f96; font-size: 11.5px; }
    .s3hd  { fill: #6b6558; }
    .s3hr  { fill: #b4553e; }
    .s3hb  { fill: #5a7fa6; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3sv { fill: #23303f; stroke: #5d7898; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3q  { fill: #4a2f2c; stroke: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3cl { fill: #3d3222; stroke: #a4824a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3io { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3no { fill: #1f1e24; stroke: #6e6a7a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3ink, :root:is([data-theme="dark"], [data-theme="black"]) .s3sm, :root:is([data-theme="dark"], [data-theme="black"]) .s3ttl { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3ln { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3hd { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3net { stroke: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3nt, :root:is([data-theme="dark"], [data-theme="black"]) .s3hr { fill: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3ig { stroke: #7fa6d1; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s3igt, :root:is([data-theme="dark"], [data-theme="black"]) .s3hb { fill: #7fa6d1; }
  </style>
  <defs>
    <marker id="s3a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="s3hd"/></marker>
    <marker id="s3r" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="s3hr"/></marker>
  </defs>
  <rect class="s3bg" x="0" y="0" width="760" height="314" rx="10"/>
  <text class="s3ttl" x="40" y="30">Server</text>
  <text class="s3ttl" x="460" y="30">Client</text>
  <rect class="s3sv" x="40" y="44" width="260" height="34" rx="6"/>
  <text class="s3ink" x="54" y="65">socket(SOCK_DGRAM) — new fd</text>
  <rect class="s3sv" x="40" y="96" width="260" height="34" rx="6"/>
  <text class="s3ink" x="54" y="117">bind() — claim IP and port</text>
  <rect class="s3io" x="40" y="186" width="260" height="34" rx="6"/>
  <text class="s3ink" x="54" y="207">recvfrom() / sendto() — by peer addr</text>
  <rect class="s3sv" x="40" y="258" width="260" height="34" rx="6"/>
  <text class="s3ink" x="54" y="279">close() — release local fd only</text>
  <path class="s3ln" d="M170,78 L170,94" marker-end="url(#s3a)"/>
  <path class="s3ln" d="M170,130 L170,184" marker-end="url(#s3a)"/>
  <path class="s3ln" d="M170,220 L170,256" marker-end="url(#s3a)"/>
  <rect class="s3cl" x="460" y="44" width="260" height="34" rx="6"/>
  <text class="s3ink" x="474" y="65">socket(SOCK_DGRAM)</text>
  <rect class="s3no" x="460" y="96" width="260" height="34" rx="6"/>
  <text class="s3mut" x="590" y="117" text-anchor="middle">bind() optional; auto ephemeral port</text>
  <rect class="s3io" x="460" y="186" width="260" height="34" rx="6"/>
  <text class="s3ink" x="474" y="207">sendto() / recvfrom() — send &amp; wait</text>
  <rect class="s3cl" x="460" y="258" width="260" height="34" rx="6"/>
  <text class="s3ink" x="474" y="279">close() — release local fd only</text>
  <path class="s3ln" d="M590,78 L590,94" marker-end="url(#s3a)"/>
  <path class="s3ln" d="M590,130 L590,184" marker-end="url(#s3a)"/>
  <path class="s3ln" d="M590,220 L590,256" marker-end="url(#s3a)"/>
  <rect class="s3q" x="205" y="146" width="350" height="24" rx="12"/>
  <text class="s3nt" x="380" y="162" text-anchor="middle">No handshake — no listen() / accept() / connect()</text>
  <path class="s3net" d="M457,198 L303,198" marker-end="url(#s3r)"/>
  <path class="s3net" d="M303,209 L457,209" marker-end="url(#s3r)"/>
  <text class="s3nt" x="380" y="191" text-anchor="middle">Independent datagrams</text>
  <text class="s3mut" x="380" y="227" text-anchor="middle">no ordering or retransmit</text>
  <text class="s3mut" x="380" y="279" text-anchor="middle">No FIN handshake (local only)</text>
</svg>

```cpp
int main() {                                  // UDP echo: no listen, no accept
    int fd = socket(AF_INET, SOCK_DGRAM, 0);
    if (fd < 0) { std::perror("socket"); return 1; }
    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port = htons(9001);
    addr.sin_addr.s_addr = htonl(INADDR_ANY);
    if (bind(fd, reinterpret_cast<sockaddr*>(&addr), sizeof addr) < 0) { std::perror("bind"); return 1; }
    static char buf[65536];                   // max IPv4 UDP payload is 65507 bytes, so nothing is truncated
    for (;;) {
        sockaddr_in peer{};
        socklen_t len = sizeof peer;
        ssize_t n = recvfrom(fd, buf, sizeof buf, 0, reinterpret_cast<sockaddr*>(&peer), &len);  // exactly one datagram
        if (n < 0) continue;                  // n == 0 is a valid empty datagram, not a close
        sendto(fd, buf, static_cast<size_t>(n), 0, reinterpret_cast<sockaddr*>(&peer), len);       // reply to the sender
    }
}
```

1. **How the interface differs from TCP**
   - **One socket, many clients**: Each datagram identifies its sender, so the server handles many clients without `fork` or threads.
   - **UDP preserves message boundaries: one `sendto` is one `recvfrom`**, never split and never merged with the next.
   - **A small buffer truncates**: The excess is discarded, and `recvfrom` reports no error by default. With `recvmsg`, check for `MSG_TRUNC` in `msg_flags`.

2. **It is unreliable, so keep datagrams small**
   - **Loss, duplication, and reordering are all possible**, and there is no flow or congestion control. A successful `sendto` only means the local stack took the datagram; if you send faster than the peer reads, its receive buffer fills and the rest is dropped.
   - **Keep the payload within 1472 B**: That is the most an option-free IPv4 datagram can carry unfragmented over standard Ethernet (1500 B MTU). Anything larger is fragmented at the IP layer, and losing one fragment loses the whole datagram. Low-latency UDP protocols typically cap each datagram at 1200–1400 B.
   - See [TCP and UDP, section 1.2](/ref/tcp-reliability/#udp) for MTU fragmentation, DF, and receive-buffer overflow.

3. **UDP sockets can `connect` too**
   - **Nothing is sent**: The kernel just records a default peer. You can then use `send` and `recv`, and datagrams from other addresses are filtered out.
   - **Errors become visible**: If nothing listens on the peer's port, the returning ICMP error surfaces as `ECONNREFUSED` on a later send or receive. An unconnected socket does not see it by default.

4. **Replies from a multi-homed host may carry the wrong source address**
   - **Cause**: With `INADDR_ANY`, the routing table picks the source IP for `sendto`, which may not be the address the client sent to. A client that called `connect` drops such a reply.
   - **Fix**: Bind one socket per local address, or use `IP_PKTINFO` to read each datagram's destination address and set it as the source of the reply.

DNS queries, audio/video, games, and QUIC all run over UDP: they either do not need reliability or implement what they need in the application.

### 5.2 UDP Multicast and Batch Receive {#udp-multicast}

Multicast is still ordinary UDP at the transport layer; only the IP delivery changes from one-to-one to one-to-many subscription. The sender transmits one copy to a group address (`224.0.0.0–239.255.255.255`), and switches replicate it per IGMP membership only to hosts that joined (the standard way exchanges distribute market data). A receiver essentially solves three things: **subscribe and isolate the group, prevent receive-buffer drops, and amortize syscall cost**.

<svg viewBox="0 0 760 356" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="UDP multicast flow: sender transmits one copy to a group address; receivers set SO_REUSEADDR, IP_MULTICAST_ALL=0, bind, and send an IGMP join via IP_ADD_MEMBERSHIP; switches replicate only to joined hosts" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .s4bg  { fill: #fbfaf7; }
    .s4sv  { fill: #e3ecf6; stroke: #7d98b8; stroke-width: 1.3; }
    .s4q   { fill: #f6ddd6; stroke: #b4553e; stroke-width: 1.2; stroke-dasharray: 4 2; }
    .s4cl  { fill: #f3e6cf; stroke: #b99254; stroke-width: 1.3; }
    .s4io  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.3; }
    .s4no  { fill: #f4f2ec; stroke: #a8a296; stroke-width: 1.2; stroke-dasharray: 4 3; }
    .s4ink { fill: #1c1b18; font-size: 12.2px; }
    .s4sm  { fill: #1c1b18; font-size: 11.4px; }
    .s4mut { fill: #6b6558; font-size: 11.5px; }
    .s4ttl { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .s4ln  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .s4net { stroke: #b4553e; stroke-width: 1.5; fill: none; }
    .s4ig  { stroke: #5a7fa6; stroke-width: 1.5; stroke-dasharray: 4 3; fill: none; }
    .s4nt  { fill: #b4553e; font-size: 11.8px; }
    .s4igt { fill: #4a6f96; font-size: 11.5px; }
    .s4hd  { fill: #6b6558; }
    .s4hr  { fill: #b4553e; }
    .s4hb  { fill: #5a7fa6; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4sv { fill: #23303f; stroke: #5d7898; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4q  { fill: #4a2f2c; stroke: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4cl { fill: #3d3222; stroke: #a4824a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4io { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4no { fill: #1f1e24; stroke: #6e6a7a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4ink, :root:is([data-theme="dark"], [data-theme="black"]) .s4sm, :root:is([data-theme="dark"], [data-theme="black"]) .s4ttl { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4ln { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4hd { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4net { stroke: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4nt, :root:is([data-theme="dark"], [data-theme="black"]) .s4hr { fill: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4ig { stroke: #7fa6d1; }
      :root:is([data-theme="dark"], [data-theme="black"]) .s4igt, :root:is([data-theme="dark"], [data-theme="black"]) .s4hb { fill: #7fa6d1; }
  </style>
  <defs>
    <marker id="s4a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="s4hd"/></marker>
    <marker id="s4r" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="s4hr"/></marker>
    <marker id="s4b" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="s4hb"/></marker>
  </defs>
  <rect class="s4bg" x="0" y="0" width="760" height="356" rx="10"/>
  <text class="s4ttl" x="24" y="28">Sender (e.g. exchange)</text>
  <text class="s4ttl" x="244" y="28">Network</text>
  <text class="s4ttl" x="484" y="28">Receiver 1 (2..N same)</text>
  <rect class="s4cl" x="24" y="74" width="176" height="34" rx="6"/>
  <text class="s4ink" x="112" y="95" text-anchor="middle">socket(SOCK_DGRAM)</text>
  <path class="s4ln" d="M112,108 L112,140" marker-end="url(#s4a)"/>
  <rect class="s4io" x="24" y="142" width="176" height="50" rx="6"/>
  <text class="s4sm" x="112" y="163" text-anchor="middle">sendto(239.x.x.x:port)</text>
  <text class="s4mut" x="112" y="182" text-anchor="middle">1 copy to group addr</text>
  <rect class="s4no" x="24" y="262" width="176" height="48" rx="6"/>
  <text class="s4sm" x="112" y="282" text-anchor="middle">Unjoined hosts</text>
  <text class="s4mut" x="112" y="300" text-anchor="middle">not forwarded, no CPU</text>
  <path class="s4net" d="M200,167 L241,167" marker-end="url(#s4r)"/>
  <text class="s4nt" x="221" y="159" text-anchor="middle">1 copy</text>
  <rect class="s4cl" x="244" y="142" width="164" height="80" rx="8"/>
  <text class="s4ink" x="326" y="167" text-anchor="middle" font-weight="700">Switch / Router</text>
  <text class="s4mut" x="326" y="187" text-anchor="middle">replicate per IGMP</text>
  <text class="s4mut" x="326" y="206" text-anchor="middle">only to joined hosts</text>
  <rect class="s4sv" x="484" y="44" width="252" height="32" rx="6"/>
  <text class="s4sm" x="610" y="64" text-anchor="middle">socket(DGRAM | NONBLOCK)</text>
  <rect class="s4sv" x="484" y="90" width="252" height="32" rx="6"/>
  <text class="s4sm" x="610" y="110" text-anchor="middle">SO_REUSEADDR + MULTICAST_ALL=0</text>
  <rect class="s4sv" x="484" y="136" width="252" height="32" rx="6"/>
  <text class="s4sm" x="610" y="156" text-anchor="middle">bind(INADDR_ANY : port)</text>
  <rect class="s4q" x="484" y="184" width="252" height="34" rx="6"/>
  <text class="s4sm" x="610" y="205" text-anchor="middle">setsockopt(IP_ADD_MEMBERSHIP)</text>
  <rect class="s4io" x="484" y="246" width="252" height="34" rx="6"/>
  <text class="s4ink" x="610" y="267" text-anchor="middle">recvmmsg() — batch recv</text>
  <rect class="s4no" x="484" y="302" width="252" height="32" rx="6"/>
  <text class="s4mut" x="610" y="322" text-anchor="middle">Receivers 2..N — full copy each</text>
  <path class="s4ln" d="M610,76 L610,88" marker-end="url(#s4a)"/>
  <path class="s4ln" d="M610,122 L610,134" marker-end="url(#s4a)"/>
  <path class="s4ln" d="M610,168 L610,182" marker-end="url(#s4a)"/>
  <path class="s4ln" d="M610,218 L610,244" marker-end="url(#s4a)"/>
  <path class="s4ig" d="M484,201 L411,201" marker-end="url(#s4b)"/>
  <text class="s4igt" x="447" y="193" text-anchor="middle">IGMP join</text>
  <path class="s4net" d="M326,222 L326,318 L481,318" marker-end="url(#s4r)"/>
  <path class="s4net" d="M326,263 L481,263" marker-end="url(#s4r)"/>
  <text class="s4nt" x="405" y="255" text-anchor="middle">replicated copies</text>
</svg>

Walk through the three stages with a concrete setup: suppose a host has two NICs (management `192.168.1.10`, market data `10.0.1.10`) and receives Feed A on `239.1.1.1:20001` and Feed B on `239.1.1.2:20001` (**same port, different multicast groups**).

#### 5.2.1 Getting the Multicast Stream to the Right Socket (Four Steps in Order)

1. **Set `SO_REUSEADDR` first (let multiple local processes share the port)**
   - A trading engine and a packet recorder on the same host often both listen on port `20001`.
   - Without it, the second `bind(20001)` fails with `EADDRINUSE`; with it, the kernel delivers **a full copy of every multicast packet to each matching socket** (whereas unicast goes to only one).

2. **Set `IP_MULTICAST_ALL = 0` before `bind` (stop A/B cross-talk)**
   - Both `socket_A` and `socket_B` bind `0.0.0.0:20001`, then join `239.1.1.1` and `239.1.1.2` respectively.
   - `IP_ADD_MEMBERSHIP` only controls which groups the host accepts; inside the kernel, Linux defaults to `IP_MULTICAST_ALL = 1`, delivering every joined group on port `20001` to every `0.0.0.0:20001` socket and mixing Feed B into `socket_A`.
   - Turning it off restricts each socket to the group it joined; setting it before `bind` avoids leaking packets in the gap right after `bind`.

3. **`bind` the port (never bind the NIC's unicast IP)**
   - On arrival, the kernel compares the **packet's destination IP** (`239.1.1.1`) against the socket's bound address—not the NIC's unicast address (`10.0.1.10`).
   - Binding `10.0.1.10` matches nothing and receives zero multicast packets; bind `INADDR_ANY`, or on Linux bind `239.1.1.1` directly.

4. **Join with `IP_ADD_MEMBERSHIP` (tell the switch to forward the group)**
   - The first three steps only configure the local kernel; the switch still does not know you subscribed.
   - Passing group `239.1.1.1` and market-data NIC `10.0.1.10` makes the kernel send an **IGMP join** out of the market-data NIC so the switch starts forwarding the stream (passing `0.0.0.0` lets the default route send IGMP out the management NIC by mistake; closing the socket leaves automatically).

#### 5.2.2 Preventing Receive-Buffer Drops and Debugging Silence

1. **Always verify `SO_RCVBUF` with `getsockopt`**
   - Linux caps `SO_RCVBUF` at `net.core.rmem_max` (often ~200 KiB by default); requesting `8 MiB` raises **no error** and is silently clamped.
   - Raise `rmem_max` first, then read back the effective size with `getsockopt` (Linux returns double to reflect internal bookkeeping).

2. **A 60 B packet costs several hundred bytes in the buffer**
   - The receive queue does not pack payloads tightly; **each packet allocates an `sk_buff` metadata structure** plus alignment and header headroom (easily 512 B–1 KiB per packet).
   - An 8 MiB buffer therefore holds thousands to tens of thousands of small packets, not hundreds of thousands (see [TCP and UDP, section 1.2](/ref/tcp-reliability/#udp) for overflow diagnosis).

3. **Joined successfully but nothing arrives: split the problem with `tcpdump`**
   - `tcpdump` captures right as frames enter the NIC, before kernel routing filters run:
   - **Nothing in `tcpdump`**: Packets never reached the NIC—check `imr_interface` and switch IGMP forwarding.
   - **Visible in `tcpdump`, missing in the app**: The kernel dropped them en route, most commonly due to **`rp_filter` (reverse-path filtering)**—the kernel checks whether a reply to the source IP would leave through the same NIC and silently drops mismatches (verify with `nstat -az TcpExtIPReversePathFilter`).

#### 5.2.3 Batch Receive with `recvmmsg` and Two Practical Pitfalls

1. **What `recvmmsg` actually saves**
   - Every syscall pays a fixed user/kernel switch cost. If 20 packets queue up during an open burst, `recvfrom` enters the kernel 20 times whereas `recvmmsg` drains all 20 in one call.
   - During quiet periods with only one queued packet, both cost the same. Use `recvmsg` ancillary data when you need drop counts or hardware timestamps.

2. **Why `recvmmsg`'s `timeout` parameter can hang forever**
   - Linux checks `timeout` only **after each packet arrives**, not on an independent timer.
   - If you ask for 32 packets with a 10 ms timeout, 3 arrive in the first millisecond, and then the sender goes silent, no 4th packet ever triggers the check and the call **blocks indefinitely**.
   - Always pass `MSG_DONTWAIT` with `timeout = nullptr` to take whatever is ready and return `EAGAIN` immediately when empty.

3. **Never alternate blocking reads across Feed A and Feed B on one thread**
   - Blocking on `recv(A)` then `recv(B)` means a silent Feed A hangs the thread forever even while Feed B delivers every packet, defeating A/B redundancy.
   - Watch both with `poll`, or poll both non-blocking (section 4.3); to bypass the kernel stack completely, see [Kernel Bypass and DPDK](/ref/kernel-bypass-dpdk/).

Putting those three steps into a minimal skeleton (matching `udp_receiver.h` in the [order book project](/zh/projects/orderbook-structure/), Chinese; consume or copy each `span` before the next round overwrites the buffers):

```cpp
// mcast_recv.cpp: join + isolate + non-blocking recvmmsg batch receive (error exits omitted)
int open_mcast(const char* group, std::uint16_t port, const char* iface_ip) {
    int fd = socket(AF_INET, SOCK_DGRAM | SOCK_NONBLOCK, 0);
    int on = 1, off = 0, rcvbuf = 8 << 20;
    setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof on);          // let multiple local sockets share port
    setsockopt(fd, SOL_SOCKET, SO_RCVBUF, &rcvbuf, sizeof rcvbuf);     // verify effective cap via getsockopt
    setsockopt(fd, IPPROTO_IP, IP_MULTICAST_ALL, &off, sizeof off);    // before bind: block same-port leaks

    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port = htons(port);
    addr.sin_addr.s_addr = htonl(INADDR_ANY);                          // or the group address itself
    bind(fd, reinterpret_cast<sockaddr*>(&addr), sizeof addr);

    ip_mreq mreq{};
    inet_pton(AF_INET, group, &mreq.imr_multiaddr);                    // multicast group to join
    inet_pton(AF_INET, iface_ip, &mreq.imr_interface);                 // receiving NIC; triggers IGMP join
    setsockopt(fd, IPPROTO_IP, IP_ADD_MEMBERSHIP, &mreq, sizeof mreq);
    return fd;
}

template <class OnPacket>
void recv_loop(int fd, OnPacket&& on_packet) {
    constexpr std::size_t kBatch = 32, kMax = 2048;
    static std::array<std::array<std::uint8_t, kMax>, kBatch> bufs;
    std::array<iovec, kBatch> iov{};
    std::array<mmsghdr, kBatch> msgs{};
    for (std::size_t i = 0; i < kBatch; ++i) {                         // wire up once, reuse every round
        iov[i] = {bufs[i].data(), bufs[i].size()};
        msgs[i].msg_hdr.msg_iov = &iov[i];
        msgs[i].msg_hdr.msg_iovlen = 1;
    }
    for (;;) {
        int n = recvmmsg(fd, msgs.data(), kBatch, MSG_DONTWAIT, nullptr);  // take whatever is ready, never sleep
        if (n < 0) { if (errno == EAGAIN || errno == EINTR) continue; break; }
        for (int i = 0; i < n; ++i) {
            if (msgs[i].msg_hdr.msg_flags & MSG_TRUNC) continue;       // discard truncated datagrams
            on_packet(std::span<const std::uint8_t>(bufs[i].data(), msgs[i].msg_len));
        }
    }
}
```

### 5.3 Unix Domain Sockets: The Same Calls, With a File Path as the Address {#unix-socket}

For two processes on the same machine, change the address family to `AF_UNIX` and the address struct to `sockaddr_un`, which holds a path such as `/tmp/echo.sock`. `bind`, `listen`, `accept`, `connect`, `read`, and `write` all work as before, so only the address-handling lines of the echo server change.

1. **Three types**
   - **`SOCK_STREAM`**: A byte stream that needs message framing, just like TCP.
   - **`SOCK_DGRAM`**: Preserves message boundaries, and on Linux never drops or reorders. Unlike UDP, when the receiver's queue is full the sender blocks, or gets `EAGAIN` if non-blocking.
   - **`SOCK_SEQPACKET`**: Connection-oriented and preserves message boundaries.

2. **Path pitfalls**
   - **The file stays behind**: It outlives the process, and the next `bind` to the same path fails with `EADDRINUSE`, so servers `unlink` it at startup. `unlink` does not check whether the socket is in use: if another instance is still running, it silently stops receiving new connections. Use a separate lock file to prevent double starts.
   - **Limited length**: `sun_path` is only 108 bytes, so deep paths do not fit.
   - **Permissions**: On Linux, `connect` needs write permission on the file, which can restrict who may connect.

3. **Two ways to avoid the file**
   - **Abstract namespace (Linux only)**: Set the first byte of `sun_path` to `'\0'` and the name exists only in the kernel, disappearing when the last reference closes. The address length you pass determines the name length, and trailing `'\0'` bytes count as part of the name, so both ends must pass the same length. There are no file permissions to restrict access.
   - **`socketpair`**: Returns two sockets that are already connected, with no path at all, for use between parent and child.

Section 2.4 of [Inter-Process Communication](/zh/ref/ipc/) (Chinese) explains why this is cheaper than local TCP and how to pass an fd to another process.
