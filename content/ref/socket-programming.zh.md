---
title: "socket 编程：服务端和客户端各调哪几个函数"
date: 2026-11-02
lastmod: 2026-12-24
slug: "socket-programming"
description: "一条 TCP 连接，服务端要调 socket、bind、listen、accept，客户端只要 socket 和 connect。这篇讲每个调用在内核里做了什么，sockaddr_in 和网络字节序，SO_REUSEADDR 为什么几乎每个服务端都设，再给一个完整的阻塞回显服务器和客户端；然后讲字节流带来的部分读写，从每连接一个进程、一个线程讲到非阻塞 socket 加 epoll 的 Reactor；最后是 UDP、组播加入与 recvmmsg 批量收包，以及 Unix 域套接字。"
summary: "服务端的 socket 先 bind 地址、再 listen 变成监听 socket，握手由内核完成，accept 只是从队列里取走一条建好的连接，换来一个新 fd；客户端 connect 时内核替它挑本地端口。TCP 不保证一次 read 拿到一条完整消息，所以读写都要循环、消息边界要协议自己定。并发从每连接一个进程或线程，走到一个线程用 epoll 等很多个非阻塞 socket。UDP 组播收包要设 SO_REUSEADDR、加入组播组并关掉 IP_MULTICAST_ALL，再用 recvmmsg 一次收一批。"
toc: true
math: false
group: cpplinux
topic: net
weight: 120
---

两个进程隔着网络说话，各自手里都要有一个通信的端点，这就是 socket。它在 Linux 里是一个 fd，读写用的还是 `read` 和 `write`，差别全在建立连接的那几步：服务端要先占一个地址等别人来，客户端要知道去哪儿找它。下面先讲清两边的调用顺序和每一步在内核里发生了什么，再写一个能跑的回显服务器，看它怎么从一次服务一个客户端变成一个线程服务几千个，最后讲 UDP、组播收包和本机 socket。

## 1. 一条 TCP 连接，两端各调哪几个函数

### 1.1 socket 的本质：内核通信对象与三个正交维度 {#socket-fd}

socket 不是某一种具体协议，而是**内核里一块“带收发缓冲区的通信对象”**；用户态拿到的 `fd` 只是操作它的整数编号。TCP、UDP、组播、非阻塞和 `epoll` 并不是各不相干的几套东西，而是**这同一个内核对象上的三个正交维度**。

<svg viewBox="0 0 760 344" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="socket 统一结构图：用户态进程通过 fd 与内核 socket 对象的接收/发送缓冲区拷贝数据，底层由 TCP/UDP/Unix 引擎与 O_NONBLOCK 标志共同决定行为，下方对照引擎、阻塞模式与等待方式三个正交维度" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="s0ttl" x="108" y="42" text-anchor="middle">用户态进程</text>
  <rect class="s0io" x="34" y="56" width="148" height="30" rx="6"/>
  <text class="s0sm" x="108" y="75" text-anchor="middle">read / recvmmsg</text>
  <rect class="s0io" x="34" y="96" width="148" height="30" rx="6"/>
  <text class="s0sm" x="108" y="115" text-anchor="middle">write / sendto</text>
  <rect class="s0cl" x="34" y="138" width="148" height="44" rx="6"/>
  <text class="s0sm" x="108" y="157" text-anchor="middle">int fd（句柄编号）</text>
  <text class="s0mut" x="108" y="174" text-anchor="middle">setsockopt / epoll</text>
  <rect class="s0sv" x="252" y="18" width="308" height="176" rx="8"/>
  <text class="s0ttl" x="406" y="42" text-anchor="middle">内核 socket 对象（fd 指向它）</text>
  <rect class="s0io" x="268" y="56" width="276" height="30" rx="6"/>
  <text class="s0sm" x="406" y="75" text-anchor="middle">接收缓冲区 (rx buf)　协议栈填、read 取</text>
  <rect class="s0io" x="268" y="96" width="276" height="30" rx="6"/>
  <text class="s0sm" x="406" y="115" text-anchor="middle">发送缓冲区 (tx buf)　write 填、异步发</text>
  <rect class="s0q" x="268" y="138" width="144" height="44" rx="6"/>
  <text class="s0sm" x="340" y="157" text-anchor="middle">底层引擎（怎么传）</text>
  <text class="s0nt" x="340" y="174" text-anchor="middle">TCP / UDP / Unix 域</text>
  <rect class="s0cl" x="422" y="138" width="122" height="44" rx="6"/>
  <text class="s0sm" x="483" y="157" text-anchor="middle">O_NONBLOCK</text>
  <text class="s0mut" x="483" y="174" text-anchor="middle">阻塞 / 非阻塞</text>
  <rect class="s0no" x="614" y="18" width="126" height="176" rx="8"/>
  <text class="s0ttl" x="677" y="42" text-anchor="middle">协议栈 / 网卡</text>
  <rect class="s0cl" x="626" y="58" width="102" height="40" rx="6"/>
  <text class="s0sm" x="677" y="82" text-anchor="middle">TCP / UDP / IP</text>
  <path class="s0ln" d="M677,98 L677,132" marker-end="url(#s0a)"/>
  <rect class="s0sv" x="626" y="136" width="102" height="46" rx="6"/>
  <text class="s0sm" x="677" y="156" text-anchor="middle">网卡 (NIC)</text>
  <text class="s0mut" x="677" y="173" text-anchor="middle">硬件收发队列</text>
  <path class="s0net" d="M252,71 L199,71" marker-end="url(#s0r)"/>
  <text class="s0nt" x="224" y="64" text-anchor="middle">拷贝</text>
  <path class="s0net" d="M196,111 L249,111" marker-end="url(#s0r)"/>
  <text class="s0nt" x="224" y="104" text-anchor="middle">拷贝</text>
  <path class="s0net" d="M614,71 L563,71" marker-end="url(#s0r)"/>
  <text class="s0nt" x="587" y="64" text-anchor="middle">入队</text>
  <path class="s0net" d="M560,111 L611,111" marker-end="url(#s0r)"/>
  <text class="s0nt" x="587" y="104" text-anchor="middle">异步发</text>
  <rect class="s0no" x="20" y="212" width="232" height="114" rx="8"/>
  <text class="s0ink" x="34" y="236" font-weight="700">1. 底层引擎（怎么传）</text>
  <text class="s0mut" x="34" y="262">· TCP：建连、重传、字节流</text>
  <text class="s0mut" x="34" y="286">· UDP：无连接、数据报（含组播）</text>
  <text class="s0mut" x="34" y="310">· Unix 域：本机内存直拷</text>
  <rect class="s0no" x="264" y="212" width="232" height="114" rx="8"/>
  <text class="s0ink" x="278" y="236" font-weight="700">2. 阻塞标志（空/满睡不睡）</text>
  <text class="s0mut" x="278" y="262">· 默认阻塞：无数据或满就休眠</text>
  <text class="s0mut" x="278" y="286">· O_NONBLOCK：立刻返 EAGAIN</text>
  <text class="s0mut" x="278" y="310">· 与协议无关：TCP/UDP 皆可设</text>
  <rect class="s0no" x="508" y="212" width="232" height="114" rx="8"/>
  <text class="s0ink" x="522" y="236" font-weight="700">3. 等待方式（怎么驱动）</text>
  <text class="s0mut" x="522" y="262">· 单连接：阻塞 read 直接等</text>
  <text class="s0mut" x="522" y="286">· 万级连接：非阻塞 + epoll</text>
  <text class="s0mut" x="522" y="310">· 1–2 低延迟 fd：绑核忙轮询</text>
</svg>

1. **`socket(domain, type, protocol)` 在内核里建了什么**
   - **三样核心资源**：一块接收缓冲区（rx buf）、一块发送缓冲区（tx buf）以及一份协议状态与配置，再分配一个 `fd` 指向它；刚建好的 socket 还没有地址和连接，后续 `bind` / `connect` / `setsockopt` 都是在补全这个对象的状态。
   - **因为它是 `fd`，通用文件接口都能直接用**：`read`、`write`、`close`、`epoll` 都照常适用。

2. **围绕同一个 socket 对象的三个正交维度**
   1. **底层引擎（决定数据怎么传）**：由创建参数挑定——`AF_INET` + `SOCK_STREAM` 是 TCP（建连、重传、无边界字节流），`AF_INET` + `SOCK_DGRAM` 是 UDP（无连接、保留数据报边界，组播只是加了 `IP_ADD_MEMBERSHIP` 把组流量引流进同一块 rx buf），`AF_UNIX` 是本机内存直拷。
   2. **阻塞与非阻塞（决定缓冲区空或满时线程睡不睡）**：`O_NONBLOCK` 只是 `fd` 上的一个标志位，**与 TCP 或 UDP 完全无关**——默认阻塞模式在缓冲空/满时挂起线程，非阻塞模式则立刻返回 `EAGAIN`（4.3 节）。因此 TCP 和 UDP 都可以设成非阻塞。
   3. **等待驱动方式（决定怎么知道缓冲区有数据）**：单连接直接阻塞读；几千上万连接全设非阻塞交给 `epoll` 统一盯（4.4 节）；只有 1–2 个对延迟极敏感的 fd（如行情 A/B 组播）则设非阻塞绑核忙轮询。

3. **读写只是在用户态和内核缓冲区之间拷贝**
   - **`write` 只负责拷进本机发送缓冲区**：拷完就返回，什么时候切段、发包、重传全由内核异步完成；**`write` 返回只说明数据进了本机内核，不说明对方已收到**，之后暴露的链路断开要等后续读写才报错。
   - **`read` 只从本机接收缓冲区往外拷**：不会直接操作网卡。所谓 **DPDK（内核旁路）**，就是把中间整个“内核 socket 对象 + 内核协议栈”彻底拿掉，让用户态程序直接读写网卡的硬件队列（完整原理及绕过内核后 TCP/ARP/IGMP 怎么处理，见 [内核旁路与 DPDK](/zh/ref/kernel-bypass-dpdk/)）。

### 1.2 服务端：socket → bind → listen → accept {#server-calls}

1. **`bind`：给 socket 占住一个固定的本地地址**
   - **本地 IP 的三种填法**：填 `INADDR_ANY`（`0.0.0.0`）表示本机所有网卡上的这个端口都收；填 `127.0.0.1` 只收本机进程发来的；填某块具体网卡的 IP，就只收发往该 IP 的流量。
   - **常见失败原因**：端口已被占用报 `EADDRINUSE`；绑定 1024 以下的特权端口缺权限报 `EACCES`；填的 IP 不属于本机任何网卡报 `EADDRNOTAVAIL`。如果把端口填成 0，内核会随机挑一个空闲端口，之后用 `getsockname` 查出来。

2. **`listen`：把普通 socket 变成监听 socket**
   - **把握手交给内核**：调完 `listen` 后，内核就开始自动替它回应客户端发来的 SYN，把三次握手完成的连接排进**已完成连接队列**，等应用层来取。
   - **`backlog` 受内核上限截断**：已完成连接队列的实际长度是 `min(backlog, net.core.somaxconn)`，代码里传得再大也会被静默截断到 `somaxconn`。

3. **`accept`：从已完成队列里领走一条建好的连接**
   - **握手早已完成，`accept` 只是“取货”**：三次握手在调用 `accept` 之前就由内核做完了；`accept` 只是从队列里取走一条就绪连接，并给它分配一个新的**连接 fd** 返回；队列空时阻塞休眠。
   - **什么时候调 `accept`**：应用层不用猜客户端何时到来——阻塞模式下直接循环调 `accept` 休眠等待，新连接一入队内核就唤醒它；高并发非阻塞模式下把监听 fd 挂进 `epoll`，内核报 `EPOLLIN`（代表队列非空）时再循环取空（4.4 节）。
   - **监听 fd 与连接 fd 分工**：新返回的连接 fd 专门用来和这一个客户端 `read` / `write`，原来的监听 fd 留着继续接后续新连接。
   - **为什么一个端口能同时连几十万客户端**：所有连接 fd 的本地端口都和监听端口相同，但内核靠**完整四元组（源 IP、源端口、目的 IP、目的端口）**区分不同连接，因此单端口承载的连接数不受 65535 限制。

每个调用分别对应三次握手和 TCP 状态机的哪一步、两个队列溢出后会怎样，见 [TCP 状态](/zh/ref/tcp-states/)。

### 1.3 客户端：socket → connect，本地地址交给内核挑 {#client-calls}

1. **`connect` 一步完成选地址和三次握手**
   - **本地地址由内核自动分配**：客户端通常不调 `bind`。内核先按路由表选出出口网卡的 IP 作为源 IP，再从临时端口范围（Linux 默认 `32768–60999`）挑一个空闲端口；只要目标地址不同导致四元组不冲突，同一个临时端口可以同时连向多个不同服务端。
   - **阻塞到握手结束**：`connect` 发出 SYN 后一直阻塞，直到收到对方的 SYN+ACK 并发回 ACK 才返回（约 1 个 RTT）。

2. **连接失败时按 `errno` 判断原因**
   - **`ECONNREFUSED`**：对方主机可达，但该端口没有进程在 `listen`，对方内核直接回 RST，`connect` 立刻失败。
   - **`ETIMEDOUT`**：发出去的 SYN 一直石沉大海，内核按指数退避重发数次后放弃（默认约 2 分钟）；业务想缩短等待，要改用非阻塞 `connect` 配自定义超时（4.3 节）。
   - **`EINTR`**：阻塞等握手期间被信号打断，但内核后台仍在继续完成这次握手，**不能直接重调 `connect`**（会报 `EALREADY`）；正确做法是等该 fd 变成可写，再用 `getsockopt(SO_ERROR)` 查最终握手结果。
   - **失败的 socket 不要复用**：一旦 `connect` 失败，直接 `close` 掉重新建一个再连。

3. **建连之后两端完全对等**
   - **收发与关闭无主从之分**：两端都用 `read` / `write` 收发，谁先调 `close` 都可以，主动先关的一方会进入 `TIME_WAIT`。
   - **`close` 不一定发出 FIN**：如果还有其他 fd 指向同一底层 socket（如 `fork` 或 `dup` 共享），`close` 只会把引用计数减 1，最后一个引用关闭时才发 FIN；另外，如果本端接收缓冲区里还有未读完的数据就强行 `close`，内核会直接发 **RST**（而非 FIN），对端随后会看到 `ECONNRESET`。

<svg viewBox="0 0 760 476" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="服务端依次调用 socket、setsockopt、bind、listen 后，由内核完成三次握手并将连接放入已完成连接队列，accept 再从队列取走连接并收发字节流，最后四次挥手关闭" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="s1ttl" x="40" y="30">服务端</text>
  <text class="s1ttl" x="460" y="30">客户端</text>
  <rect class="s1sv" x="40" y="44" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="66">socket()　拿到一个 fd，还没有地址</text>
  <rect class="s1sv" x="40" y="94" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="116">setsockopt(SO_REUSEADDR)</text>
  <rect class="s1sv" x="40" y="144" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="166">bind()　占住 IP 和端口</text>
  <rect class="s1sv" x="40" y="194" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="216">listen()　内核开始替它回握手</text>
  <rect class="s1q" x="100" y="246" width="140" height="24" rx="12"/>
  <text class="s1nt" x="170" y="262" text-anchor="middle">已完成连接队列</text>
  <rect class="s1sv" x="40" y="288" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="310">accept()　从队列取走连接</text>
  <rect class="s1io" x="40" y="354" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="376">read() / write()　用新 fd 收发</text>
  <rect class="s1sv" x="40" y="420" width="260" height="34" rx="6"/>
  <text class="s1ink" x="54" y="442">close()　发 FIN</text>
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
  <text class="s1ink" x="474" y="216">connect()　握手完成才返回</text>
  <rect class="s1io" x="460" y="354" width="260" height="34" rx="6"/>
  <text class="s1ink" x="474" y="376">write() / read()</text>
  <rect class="s1cl" x="460" y="420" width="260" height="34" rx="6"/>
  <text class="s1ink" x="474" y="442">close()　发 FIN</text>
  <path class="s1ln" d="M590,78 L590,192" marker-end="url(#s1a)"/>
  <path class="s1ln" d="M590,228 L590,352" marker-end="url(#s1a)"/>
  <path class="s1ln" d="M590,388 L590,418" marker-end="url(#s1a)"/>
  <path class="s1net" d="M457,206 L303,206" marker-end="url(#s1r)"/>
  <path class="s1net" d="M303,216 L457,216" marker-end="url(#s1r)"/>
  <text class="s1nt" x="380" y="198" text-anchor="middle">三次握手：SYN / SYN+ACK</text>
  <path class="s1net" d="M480,228 L480,258 L243,258" marker-end="url(#s1r)"/>
  <text class="s1nt" x="362" y="251" text-anchor="middle">ACK 到达，连接入队</text>
  <path class="s1net" d="M303,366 L457,366" marker-end="url(#s1r)"/>
  <path class="s1net" d="M457,376 L303,376" marker-end="url(#s1r)"/>
  <text class="s1nt" x="380" y="359" text-anchor="middle">字节流</text>
  <path class="s1net" d="M303,432 L457,432" marker-end="url(#s1r)"/>
  <path class="s1net" d="M457,442 L303,442" marker-end="url(#s1r)"/>
  <text class="s1nt" x="380" y="425" text-anchor="middle">四次挥手</text>
</svg>

## 2. 地址和字节序

### 2.1 sockaddr_in：所有地址都从一个通用指针传进去 {#sockaddr}

`bind`、`connect`、`accept` 要支持 IPv4、IPv6、本机路径好几种地址，而 C 没有重载，于是参数统一写成 `struct sockaddr*` 加一个长度。Linux 上每种地址结构的第一个字段都是地址族，内核先读这个字段，再按对应的结构解释后面的字节。IPv4 用的是 `sockaddr_in`：

```cpp
struct sockaddr_in {
    sa_family_t    sin_family;   // AF_INET
    in_port_t      sin_port;     // 端口，网络字节序
    struct in_addr sin_addr;     // IPv4 地址，网络字节序
    unsigned char  sin_zero[8];  // 填充，凑成和 sockaddr 一样大
};
```

- **传参时把具体结构强转成 `sockaddr*`**：例如把 `sockaddr_in*` 转成 `sockaddr*`，同时传入 `sizeof(sockaddr_in)` 让内核知道实际长度。
- **兼容 IPv4 和 IPv6 用 `sockaddr_storage`**：不知道对端是哪种地址时，用足够大的 `sockaddr_storage` 接收，再根据 `ss_family` 分支处理。
- **域名解析用 `getaddrinfo`**：它会按系统配置查 `/etc/hosts` 和 DNS，返回一条包含多个 `sockaddr`（可能同时有 IPv4 和 IPv6）的候选链表：
  - **遍历链表逐个尝试 `connect`**：直到连上一个为止（只试第一个容易在 IPv6 不通的机器上直接失败），用完必须调 `freeaddrinfo` 释放。
  - **错误码看返回值而非 `errno`**：失败时把返回值传给 `gai_strerror` 打印具体原因。
  - **注意它是阻塞调用**：没有非阻塞模式，不能直接放进 Reactor 事件循环里调用。

### 2.2 网络字节序（network byte order）：多字节整数一律按大端放 {#byte-order}

一个 2 字节的端口号 9000，十六进制是 0x2328。x86 和常见的 ARM 都是小端，低位字节放在低地址，内存里是 `28 23`；TCP/IP 的协议头规定用大端，高位字节在前，线上必须是 `23 28`。所以填协议头之前要转一次，下面是在 x86 上跑的结果：

```text
9000 = 0x2328, in memory: 28 23
after htons, in memory: 23 28
192.168.1.1 network order: 192 168 1 1
```

- **函数名就是方向**：h 是 host（本机），n 是 network，s 是 16 位（端口），l 是 32 位（IPv4 地址）。`htons` 把端口从本机序转成网络序，`ntohs` 反过来，`htonl`、`ntohl` 同理。大端机器上它们什么都不做，照着写总是对的。
- **字符串地址用 `inet_pton`**：点分十进制转成 4 个字节，出来就是网络序，不用再 `htonl`；成功返回 1，格式不对返回 0 而不是 -1，所以要判断 `!= 1`。`inet_ntop` 反过来，打印对方地址时用。
- **要转的只是放进 `sockaddr` 的端口和地址，因为那是内核要拿去填协议头的**：自己 `write` 出去的数据，内核不解释内容，里面的整数用什么字节序由你的协议规定，两端按同一个约定编码就行。

### 2.3 SO_REUSEADDR：重启服务时不被 TIME_WAIT 挡住 {#so-reuseaddr}

1. **为什么服务端几乎都要设 `SO_REUSEADDR`**
   - **重启痛点**：服务端主动关掉的连接会在 `TIME_WAIT` 里停留 60 s 且继续占着原端口；服务进程此时立刻重启，`bind` 同一端口会直接报 `EADDRINUSE`，被迫干等一分钟。
   - **开启后的效果**：在 `bind` 之前设上 `SO_REUSEADDR`，只要该端口上没有正在 `listen` 的 socket，就算残留着 `TIME_WAIT` 或尚未断干净的旧连接，内核也放行新的 `bind`。
   - **新旧两代进程都必须设过**：Linux 判定端口冲突时会同时检查旧 socket 有没有开这个选项（已建连接会从监听 socket 继承它）；如果旧版本没设、新版本才补上，首次重启照样可能撞上 `EADDRINUSE`。

2. **它和 `SO_REUSEPORT` 的区别（TCP vs UDP）**
   - **TCP 下 `SO_REUSEADDR` 不能让两个进程同时监听同一端口**：想让多个进程或线程同时 `bind` + `listen` 同一端口、由内核按四元组把新连接分摊给它们各自 `accept`，必须改用 **`SO_REUSEPORT`**（每个监听 socket 都要在 `bind` 前设上，且同属一个用户）。
   - **`SO_REUSEPORT` 缩容时可能丢连接**：关掉其中某个监听 socket 时，已经分进它队列但还没来得及 `accept` 的连接默认会被内核发 RST 踢掉。
   - **UDP 下 `SO_REUSEADDR` 允许同端口多绑**：多个 UDP socket 都设 `SO_REUSEADDR` 就可以同时绑在同一端口上，组播收包（5.2 节）正是依赖这一点。

TIME_WAIT 为什么要等、客户端端口耗尽怎么办，在 [TCP 状态](/zh/ref/tcp-states/) 的第 2 节。

## 3. 一个完整的回显服务器

### 3.1 服务端：一次服务一个客户端 {#echo-server}

收到什么就原样发回去，客户端断开以后再 `accept` 下一个：

```cpp
// echo_server.cpp：一次服务一个客户端的回显服务器
#include <arpa/inet.h>
#include <netinet/in.h>
#include <sys/socket.h>
#include <unistd.h>
#include <cerrno>
#include <csignal>
#include <cstdio>
#include <cstdlib>

static void die(const char* what) { std::perror(what); std::exit(1); }

// write 可能只写进去一部分，循环到写完为止
static bool write_all(int fd, const char* p, size_t n) {
    while (n > 0) {
        ssize_t k = write(fd, p, n);
        if (k < 0) {
            if (errno == EINTR) continue;           // 被信号打断，重来
            return false;
        }
        p += k;
        n -= static_cast<size_t>(k);
    }
    return true;
}

int main() {
    std::signal(SIGPIPE, SIG_IGN);                 // 往已断开的连接写，只报 EPIPE，不杀进程

    int lfd = socket(AF_INET, SOCK_STREAM, 0);     // ① 一个还没有地址的 TCP socket
    if (lfd < 0) die("socket");
    int on = 1;                                    // 重启时不被旧连接占着端口
    if (setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof on) < 0) die("setsockopt");

    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port = htons(9000);                   // 端口转成网络字节序
    addr.sin_addr.s_addr = htonl(INADDR_ANY);      // 本机所有地址都收
    if (bind(lfd, reinterpret_cast<sockaddr*>(&addr), sizeof addr) < 0) die("bind");  // ②
    if (listen(lfd, SOMAXCONN) < 0) die("listen");                                     // ③

    for (;;) {
        sockaddr_in peer{};
        socklen_t len = sizeof peer;
        int cfd = accept(lfd, reinterpret_cast<sockaddr*>(&peer), &len);  // ④ 取一个建好的连接
        if (cfd < 0) {
            if (errno == EINTR || errno == ECONNABORTED) continue;        // 只影响这一条连接
            die("accept");
        }
        char ip[INET_ADDRSTRLEN];
        inet_ntop(AF_INET, &peer.sin_addr, ip, sizeof ip);
        std::printf("client %s:%d\n", ip, ntohs(peer.sin_port));

        char buf[4096];
        for (;;) {
            ssize_t n = read(cfd, buf, sizeof buf);    // ⑤ 缓冲区里有多少拿多少
            if (n == 0) break;                         // 对方关了写的方向
            if (n < 0) {
                if (errno == EINTR) continue;
                break;                                 // 比如对方发了 RST
            }
            if (!write_all(cfd, buf, static_cast<size_t>(n))) break;
        }
        close(cfd);                                    // ⑥ 发 FIN
    }
}
```

- **`accept` 的 `len` 是传入又传出的参数**：进去时是缓冲区大小，出来时是对方地址的实际长度，所以每次调用前都要重新设。
- **`read` 返回 0**：对方发来了 FIN，不会再有数据。对方可能只是半关闭、还在等回复，所以要先把该回的写完再 `close`；这里每次读完立刻写回，已经满足。
- **`read` 返回 -1，`errno` 是 `ECONNRESET`**：对方直接发了 RST。
- **`accept` 出错不等于服务器坏了**：Linux 会把新连接上已经发生的网络错误（`ENETUNREACH`、`EHOSTUNREACH`、`EPROTO` 等）从 `accept` 报出来，长期运行的服务应该记下来接着收，而不是像示例这样退出。

编译运行以后，用 `nc 127.0.0.1 9000` 连上去敲几行，每行都会原样回来。

### 3.2 客户端 {#echo-client}

```cpp
// echo_client.cpp：发一句，等回显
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
    if (inet_pton(AF_INET, host, &addr.sin_addr) != 1) {    // "127.0.0.1" → 4 个字节，网络字节序
        std::fprintf(stderr, "bad address: %s\n", host);
        return 1;
    }
    if (connect(fd, reinterpret_cast<sockaddr*>(&addr), sizeof addr) < 0) {  // 三次握手在这里完成
        std::perror("connect");
        return 1;
    }

    const char* msg = "hello";
    size_t want = std::strlen(msg);
    for (size_t sent = 0; sent < want; ) {     // 和服务端的 write_all 同理
        ssize_t n = send(fd, msg + sent, want - sent, MSG_NOSIGNAL);
        if (n < 0 && errno == EINTR) continue;
        if (n < 0) { std::perror("send"); return 1; }
        sent += static_cast<size_t>(n);
    }

    char buf[64];
    size_t got = 0;
    while (got < want) {                       // 回显可能分几次到，收够了再停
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

- **收够预期字节数再停**：客户端明确知道自己发了 5 字节，所以必须循环读满 5 字节才退出，而不能只调一次 `read`。
- **发大块数据时“先全写完再读”会死锁**：如果客户端只顾着 `write` 不调 `read`，服务端回显的数据会先塞满客户端的接收缓冲区；接着服务端阻塞在 `write` 上无暇继续 `read`，客户端的发送缓冲区随后也被填满、卡死在 `write` 里，两边互相干等。大流量双向通信必须边写边读（非阻塞 + `epoll`，或拆读写双线程）。

### 3.3 TCP 是字节流：read 和 write 都可能只做一部分 {#partial-io}

1. **读：一次 `read` 返回的只是当下缓冲里攒的字节，不等于一条消息**
   - **发送边界不会被保留**：发送端分两次 `write` 了 `"hello"` 和 `"world"`，接收端可能一次 `read` 拿到 `"helloworld"`，也可能先拿到 `"hel"`、下次再拿到剩下的——能拿多少只取决于当时接收缓冲区里攒了多少字节。
   - **消息边界必须由应用协议自己定**：常见有三种做法——定长消息、分隔符（如按行或 HTTP 头部空行 `\r\n\r\n`）、长度前缀（消息头带长度字段，HTTP 的 `Content-Length` 也是同理）。
   - **接收端必须自带应用层缓冲区**：把每次 `read` 到的字节追加进去，凑齐整条消息就消费，剩下的半截留给下一次拼接。所谓“粘包”本质上是把字节流当成了消息流，详细成因与拆帧代码见 [TCP 与 UDP 第 5 节](/zh/ref/tcp-reliability/#sticky-packets)。

2. **写：`write` 返回的字节数可能小于你传入的长度**
   - **阻塞 socket 也会部分写入**：虽然正常情况下会等全部数据拷进发送缓冲区才返回，但如果写了一半被信号打断，或者设置了 `SO_SNDTIMEO` 发送超时，就会提前返回已拷进去的字节数。
   - **非阻塞 socket 更常发生部分写入**：内核发送缓冲区还剩多少空位就拷多少，一点空位都没了则返回 `EAGAIN`。因此必须像 3.1 的 `write_all`（或非阻塞发送缓冲队列）那样记录已写偏移，从断点继续写。

3. **对端已经关闭连接，本端继续写会触发 `SIGPIPE`**
   - **两步触发过程**：对端关掉连接后，本端第一次 `write` 往往仍会返回成功（因为只是拷进了本机发送缓冲区），随后对端内核回一个 RST；本端**再写第二次**时，`write` 返回 `-1` 且 `errno = EPIPE`，同时内核向当前进程发送 `SIGPIPE` 信号——该信号默认直接杀掉整个进程。
   - **工程规避**：服务端启动时调用 `signal(SIGPIPE, SIG_IGN)` 忽略该信号，或者发送时统一改用 `send(fd, buf, n, MSG_NOSIGNAL)`，把断连降级成普通返回错误来处理。

4. **阻塞调用睡着时来了信号：返回 `EINTR` 需要重试**
   - **什么时候会遇到 `EINTR`**：glibc 的 `signal()` 默认带 `SA_RESTART`，被信号打断的 `read`、`write`、`accept` 会由内核自动重启；但如果用 `sigaction` 注册且没设 `SA_RESTART`，或给 socket 配了收发超时，就会直接以 `EINTR` 返回。
   - **多路复用永不自动重启**：`epoll_wait` 和 `poll` 无论是否设置 `SA_RESTART` 都不会自动重启，业务循环里遇到 `EINTR` 直接继续下一轮即可。

## 4. 同时服务很多个客户端

### 4.1 每个连接一个进程：fork {#fork-per-conn}

3.1 的服务器在服务一个客户端时，别的客户端只能在队列里等。最直接的改法是每 `accept` 到一个连接就 `fork` 一个子进程去服务它，父进程马上回去 `accept`：

```cpp
signal(SIGCHLD, SIG_IGN);                 // 子进程退出时内核直接回收，不留僵尸
for (;;) {
    int cfd = accept(lfd, nullptr, nullptr);
    if (cfd < 0) continue;
    pid_t pid = fork();
    if (pid == 0) {                       // 子进程
        close(lfd);                       // 子进程用不到监听 socket
        serve(cfd);
        close(cfd);
        _exit(0);
    }
    if (pid < 0) perror("fork");          // 进程数到上限：这个连接只能丢掉
    close(cfd);                           // 父进程关掉自己那份，连接的引用只剩子进程一个
}
```

- **父进程必须 `close(cfd)`**：`fork` 以后父子进程各有一份 fd 表，指向同一个连接，内核要等最后一个引用关掉才发 FIN。父进程不关，子进程服务完连接也不会断，客户端一直等不到 FIN，父进程的 fd 还会越积越多。
- **子进程要有人回收**：要么忽略 `SIGCHLD`，要么在它的处理函数里循环 `waitpid(-1, nullptr, WNOHANG)` 直到没有可回收的。要循环，是因为几个子进程同时退出可能只来一次信号。
- **好处是隔离**：一个连接的处理代码崩了，只死一个子进程。
- **代价是贵**：每个连接一个进程，`fork` 要复制页表，进程之间切换要换地址空间，几百个连接还行，上万个就扛不住。

`fork` 和写时复制的细节在 [进程、线程和 fork](/zh/ref/process-thread-fork/)。

### 4.2 每个连接一个线程 {#thread-per-conn}

把 `fork` 换成 `std::thread(serve, cfd).detach()`，每个连接一个线程，由 `serve` 负责最后 `close(cfd)`。

- **比多进程轻量得多**：线程创建便宜、切换不换页表、进程内内存直接共享，而且代码仍是顺着写的阻塞式逻辑，读起来最直观。
- **失去了故障隔离**：任一线程触发段错误就会把整个进程连同所有连接一起带走；另外线程数超限时 `std::thread` 会抛 `std::system_error`，未捕获同样导致进程崩掉。
- **核心瓶颈是“线程数跟连接数线性绑定”**：
  - **内存占用随连接数增长**：每个线程都要占一份用户栈（Linux 默认预留 8 MiB 虚拟空间，按实际触碰分配物理页），加上内核栈和调度结构体。
  - **活跃并发高时上下文切换拖垮性能**：虽然睡在 `read` 上的空闲线程不占 CPU，但只要活跃连接一多，每来一条消息就要唤醒并切换线程，CPU 时间很快耗在调度切换和缓存失效上。
- **固定大小的线程池也解决不了阻塞问题**：只要线程池里的工作线程阻塞在几个慢客户端的 `read` 上，整个池子很快就会被慢连接占满，后面的快请求全部堵死。

这就是 C10K 问题：一万个连接，不该需要一万个线程。**根子在于“等数据”占用了一整个线程，要省线程，就得让等待不再占线程。**

### 4.3 非阻塞 socket：没数据时返回 EAGAIN，而不是睡 {#nonblocking}

默认创建的 socket 都是**阻塞**的：`read` 遇到缓冲区为空时，内核会把当前线程挂起休眠，直到数据到达才唤醒。想让 1 个线程同时服务很多连接，前提就是**绝不能因为某一条连接暂时没数据，就把这唯一的线程睡死**。给 fd 设上 `O_NONBLOCK` 后，内核在条件不满足时不再休眠，而是立刻返回 `-1` 并置 `errno = EAGAIN`（表示“现在没条件，稍后再试”），把执行权马上还给线程。

1. **开启非阻塞后，四个原本会“卡住等”的调用怎么变**
   - **`read`**：接收缓冲区为空时不休眠，立刻返回 `-1` 且 `errno = EAGAIN`（Linux 上与 `EWOULDBLOCK` 同值）；返回 `0` 依然代表对端关闭写端，绝不能混为一谈。
   - **`write`**：内核发送缓冲区满时不休眠，有部分空位就先拷入一部分并返回实际字节数，彻底满则返回 `EAGAIN`（剩余字节留到应用层缓冲下次续写）。
   - **`accept`**：已完成连接队列为空时不休眠，直接返回 `EAGAIN`。
   - **`connect`**：三次握手需要网络往返，非阻塞下发完 SYN 立刻返回 `-1` 且 `errno = EINPROGRESS`（握手转入后台）；随后等 `epoll`/`poll` 通知该 fd 可写，再用 `getsockopt(fd, SOL_SOCKET, SO_ERROR, ...)` 查结果——不能只看可写就当连上，因为握手失败同样会触发可写事件。

2. **怎么打开非阻塞开关（以及一个常见坑）**
   - **设置方式**：对已有 fd 用 `fcntl(fd, F_SETFL, fcntl(fd, F_GETFL) | O_NONBLOCK)`；新建时直接给 `socket()` 传 `SOCK_NONBLOCK`，省一次系统调用。
   - **`accept` 返回的新 fd 不会继承 `O_NONBLOCK`**：Linux 上即便监听 socket 已经是非阻塞的，普通 `accept()` 取出的连接 fd 依然是阻塞的，必须用 `accept4(..., SOCK_NONBLOCK)` 显式设上。

3. **开启非阻塞之后的两种典型用法**
   - **多连接场景（几千上万个 fd）必须配合 `epoll`（见 4.4）**：
     - **光有非阻塞不够**：挨个轮询几千个 fd 绝大部分都会返回 `EAGAIN`，CPU 全耗在空查上，需要 `epoll_wait` 让内核一次性挑出真正就绪的 fd。
     - **光有 `epoll` 也不能配阻塞 fd**：边缘触发（ET）要求循环读到 `EAGAIN` 才停，阻塞 fd 读空会当场睡死；即便水平触发（LT），`epoll_wait` 报的可读也只是通知那一刻的快照——真正调 `accept` 时连接可能刚被其他线程取走，或 UDP 报文在读取校验和时损坏被内核丢弃，阻塞 fd 同样会把整条事件循环卡死。
   - **极少数低延迟 fd 直接绑核忙轮询（不走 `epoll`，见 5.2）**：
     - **典型例子是行情 A/B 双路组播**：同一个频道有 A、B 两条冗余组播流（对应 2 个非阻塞 UDP fd），专用 1 颗绑核 CPU 死循环交替读取——先问 A 路，没包返回 `EAGAIN` 就立刻问 B 路，B 路也没包就立刻回头再问 A 路；哪路先到就在同一条线程上无锁去重并更新订单簿，全程永不休眠。
     - **取舍**：只有一两个 fd 时，直接轮询不仅省去 `epoll_wait` 本身的一次系统调用，更核心的是用 1 颗核 100% 占用，换掉线程休眠再唤醒的几微秒延迟与 L1/L2 缓存变冷开销。

epoll 内部怎么只看就绪 fd、LT/ET 的差异，以及 `epoll_wait` 休眠唤醒的代价分析，都在 [epoll](/zh/ref/epoll-internals/) 里讲过。

### 4.4 Reactor：一个线程等事件，再把事件分给各连接的处理函数 {#reactor}

把上面两样合起来，就是 Reactor 模式：一个事件循环阻塞在 `epoll_wait` 上，这是整个线程唯一会睡的地方；醒来以后，对每个就绪的 fd 调它登记的处理函数；处理函数只做不会阻塞的事，做完立刻回到循环。

```cpp
// reactor.cpp：一个线程，一个 epoll，非阻塞 socket
#include <netinet/in.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <unistd.h>
#include <cerrno>
#include <cstdio>

int make_listener();                      // socket + bind + listen，同上，只是 socket 带 SOCK_NONBLOCK

static void on_readable(int fd) {         // 边缘触发：一直读到 EAGAIN
    char buf[4096];
    for (;;) {
        ssize_t n = read(fd, buf, sizeof buf);
        if (n > 0) { /* 处理这 n 个字节；回写也要处理写不完的情况 */ continue; }
        if (n == 0) { close(fd); return; }                 // 对方关了
        if (errno == EAGAIN || errno == EWOULDBLOCK) return;  // 这会儿读空了
        if (errno == EINTR) continue;
        close(fd); return;
    }
}

int main() {
    int lfd = make_listener();
    int ep = epoll_create1(EPOLL_CLOEXEC);
    epoll_event ev{};
    ev.events = EPOLLIN;                                   // 监听 socket 用水平触发
    ev.data.fd = lfd;
    epoll_ctl(ep, EPOLL_CTL_ADD, lfd, &ev);

    epoll_event evs[64];
    for (;;) {
        int n = epoll_wait(ep, evs, 64, -1);               // 唯一会睡的地方；被信号打断返回 -1，下一圈再等
        for (int i = 0; i < n; ++i) {
            int fd = evs[i].data.fd;
            if (fd == lfd) {                               // 监听 socket 可读 = 有新连接
                for (;;) {
                    int cfd = accept4(lfd, nullptr, nullptr, SOCK_NONBLOCK | SOCK_CLOEXEC);
                    if (cfd < 0) {
                        if (errno == EINTR || errno == ECONNABORTED) continue;
                        break;                             // EAGAIN：这一批取完了；EMFILE 见下文
                    }
                    epoll_event cev{};
                    cev.events = EPOLLIN | EPOLLET;
                    cev.data.fd = cfd;
                    if (epoll_ctl(ep, EPOLL_CTL_ADD, cfd, &cev) < 0) close(cfd);
                }
            } else {
                on_readable(fd);                           // 分派给这个连接的处理函数
            }
        }
    }
}
```

1. **生产级服务器会给每条连接配收发两块应用层缓冲**
   - **输入缓冲区**：暂存每次 `read` 拿到的碎片字节，凑齐一条完整业务消息再交给上层处理（3.3 节）。
   - **输出缓冲区与 `EPOLLOUT` 开关**：当 `write` 返回 `EAGAIN` 或只写出一部分时，把剩余字节存入输出缓冲区，并给该 fd 挂上 `EPOLLOUT`；等内核通知可写后再续写，**写空后必须立刻摘掉 `EPOLLOUT`**——否则水平触发下发送缓冲区几乎一直有空位，`epoll_wait` 会每秒空转几百万次把 CPU 打满。
   - **输出缓冲区必须设上限（背压保护）**：遇到只发请求不读回包的慢客户端或恶意客户端，输出缓冲会无限膨胀直至 OOM；超过阈值后应暂停读该连接，或直接断开。

2. **三个容易踩的工程边界坑**
   - **fd 耗尽（`EMFILE`）引发的 CPU 100% 空转**：进程 fd 达到上限时 `accept4` 失败，新连接继续留在已完成队列里；水平触发的监听 fd 于是每一轮都立刻报可读，主循环死循环空转。常见解法是先临时摘掉监听 fd，或者启动时预留一个空闲占位 fd——遇到 `EMFILE` 时先关掉占位 fd 腾出一个名额，`accept` 出来立刻关闭该新连接，再把占位 fd 重新打开。
   - **高速连接导致其他连接饥饿**：如果某个客户端源源不断发数据，边缘触发的“一直读到 `EAGAIN`”循环会永远出不来，饿死同线程上的其他连接。做法是给单次回调设最大读取字节或包数预算，没读完就先记下来、留到下一轮继续。
   - **同批事件里的 fd 号重用**：在一批 `epoll_wait` 事件中处理到第 1 个 fd 时如果顺手关掉了另一个连接，它的 fd 编号可能立刻被新 `accept` 的连接复用，而同一批数组后面还躺着旧连接的残留事件。生产框架通常会把真正的 `close` 延迟到本批事件遍历结束后统一执行。

3. **单核扩展到多核（One Loop Per Thread）**
   - **主从 Reactor 分工**：主线程的事件循环只负责 `accept`，把新连接按轮询分给多个 IO 子线程各自的 `epoll` 循环；此后每条连接固定归属同一个子线程，读写无需加锁（muduo、Netty 均采用此结构）。
   - **耗时任务剥离到 [线程池](/zh/ref/thread-pool-future/)**：查数据库、读磁盘或重计算绝不能放进事件循环，应丢给后台线程池，算完后通过 `eventfd` 唤醒原 IO 线程把结果写回（写回前需核对连接是否已经断开）。

4. **Reactor 和 Proactor 的本质差别**
   - **Reactor（同步非阻塞就绪通知）**：`epoll` 只告诉你“数据到了、现在可以读”，把数据从内核拷到用户态仍要程序自己调 `read`。
   - **Proactor（异步完成通知）**：程序直接把缓冲区交给内核说“帮我读进这里”，内核完成数据拷贝后再通知结果，Windows 的 IOCP 和 Linux 的 `io_uring` 属于这一类。

**Reactor 的全部约束就一条：事件循环里不能阻塞，阻塞一次，这个循环上的所有连接都跟着等。**

<svg viewBox="0 0 760 300" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="三种并发模型：每连接一个进程，主进程 accept 后 fork 子进程；每连接一个线程，线程数等于连接数；一个线程加 epoll，所有连接登记在 epoll 上，事件循环把就绪事件分派给各连接的回调" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="s2ttl" x="26" y="38">每连接一个进程</text>
  <rect class="s2top" x="56" y="54" width="148" height="34" rx="6"/>
  <text class="s2ink" x="74" y="76">主进程：accept</text>
  <path class="s2ln" d="M130,88 L54,128"/>
  <path class="s2ln" d="M130,88 L130,128"/>
  <path class="s2ln" d="M130,88 L206,128"/>
  <text class="s2mut" x="140" y="112">fork</text>
  <rect class="s2wk" x="24" y="128" width="60" height="34" rx="6"/>
  <text class="s2ink" x="34" y="150">子进程</text>
  <rect class="s2wk" x="100" y="128" width="60" height="34" rx="6"/>
  <text class="s2ink" x="110" y="150">子进程</text>
  <rect class="s2wk" x="176" y="128" width="60" height="34" rx="6"/>
  <text class="s2ink" x="186" y="150">子进程</text>
  <path class="s2ln" d="M54,162 L54,190"/>
  <path class="s2ln" d="M130,162 L130,190"/>
  <path class="s2ln" d="M206,162 L206,190"/>
  <circle class="s2cn" cx="54" cy="200" r="10"/>
  <circle class="s2cn" cx="130" cy="200" r="10"/>
  <circle class="s2cn" cx="206" cy="200" r="10"/>
  <text class="s2mut" x="26" y="238">各管一个连接，崩了只死一个</text>
  <text class="s2mut" x="26" y="258">fork、切换地址空间都贵</text>
  <rect class="s2pn" x="262" y="12" width="236" height="276" rx="8"/>
  <text class="s2ttl" x="276" y="38">每连接一个线程</text>
  <rect class="s2top" x="306" y="54" width="148" height="34" rx="6"/>
  <text class="s2ink" x="324" y="76">主线程：accept</text>
  <path class="s2ln" d="M380,88 L304,128"/>
  <path class="s2ln" d="M380,88 L380,128"/>
  <path class="s2ln" d="M380,88 L456,128"/>
  <rect class="s2wk" x="274" y="128" width="60" height="34" rx="6"/>
  <text class="s2ink" x="290" y="150">线程</text>
  <rect class="s2wk" x="350" y="128" width="60" height="34" rx="6"/>
  <text class="s2ink" x="366" y="150">线程</text>
  <rect class="s2wk" x="426" y="128" width="60" height="34" rx="6"/>
  <text class="s2ink" x="442" y="150">线程</text>
  <path class="s2ln" d="M304,162 L304,190"/>
  <path class="s2ln" d="M380,162 L380,190"/>
  <path class="s2ln" d="M456,162 L456,190"/>
  <circle class="s2cn" cx="304" cy="200" r="10"/>
  <circle class="s2cn" cx="380" cy="200" r="10"/>
  <circle class="s2cn" cx="456" cy="200" r="10"/>
  <text class="s2mut" x="276" y="238">代码顺着写，阻塞也没关系</text>
  <text class="s2mut" x="276" y="258">线程数 = 连接数，大多在睡</text>
  <rect class="s2pn" x="512" y="12" width="236" height="276" rx="8"/>
  <text class="s2ttl" x="526" y="38">一个线程 + epoll</text>
  <rect class="s2ev" x="556" y="54" width="148" height="34" rx="6"/>
  <text class="s2ink" x="580" y="76">epoll_wait</text>
  <path class="s2ln" d="M630,88 L630,128"/>
  <rect class="s2ev" x="540" y="128" width="180" height="34" rx="6"/>
  <text class="s2ink" x="556" y="150">分派给各连接的回调</text>
  <path class="s2ln" d="M554,190 L600,162"/>
  <path class="s2ln" d="M630,190 L630,162"/>
  <path class="s2ln" d="M706,190 L660,162"/>
  <circle class="s2cn" cx="554" cy="200" r="10"/>
  <circle class="s2cn" cx="630" cy="200" r="10"/>
  <circle class="s2cn" cx="706" cy="200" r="10"/>
  <text class="s2mut" x="526" y="238">线程数固定，不随连接数涨</text>
  <text class="s2mut" x="526" y="258">回调里一阻塞，全部连接都停</text>
</svg>

## 5. UDP 和本机 socket

### 5.1 UDP：没有连接，一次 recvfrom 一个报文 {#udp}

`socket(AF_INET, SOCK_DGRAM, 0)` 得到的 UDP socket 没有握手，也就没有 `listen` 和 `accept`。服务端 `bind` 一个端口，然后用 `recvfrom` 收：它除了数据，还把发送方的地址填进传出参数，回信时把这个地址交给 `sendto`。客户端可以不 `bind`，第一次 `sendto` 时内核替它挑一个临时端口。

<svg viewBox="0 0 760 314" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="UDP 服务端和客户端调用流程：省去 listen、accept、connect 与三次握手，直接通过 recvfrom 和 sendto 收发独立数据报，最后各自 close 释放本机 fd" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="s3ttl" x="40" y="30">服务端</text>
  <text class="s3ttl" x="460" y="30">客户端</text>
  <rect class="s3sv" x="40" y="44" width="260" height="34" rx="6"/>
  <text class="s3ink" x="54" y="65">socket(SOCK_DGRAM)　拿到 fd</text>
  <rect class="s3sv" x="40" y="96" width="260" height="34" rx="6"/>
  <text class="s3ink" x="54" y="117">bind()　占住 IP 和端口</text>
  <rect class="s3io" x="40" y="186" width="260" height="34" rx="6"/>
  <text class="s3ink" x="54" y="207">recvfrom() / sendto()　按对端地址收发</text>
  <rect class="s3sv" x="40" y="258" width="260" height="34" rx="6"/>
  <text class="s3ink" x="54" y="279">close()　仅释放本机 fd</text>
  <path class="s3ln" d="M170,78 L170,94" marker-end="url(#s3a)"/>
  <path class="s3ln" d="M170,130 L170,184" marker-end="url(#s3a)"/>
  <path class="s3ln" d="M170,220 L170,256" marker-end="url(#s3a)"/>
  <rect class="s3cl" x="460" y="44" width="260" height="34" rx="6"/>
  <text class="s3ink" x="474" y="65">socket(SOCK_DGRAM)</text>
  <rect class="s3no" x="460" y="96" width="260" height="34" rx="6"/>
  <text class="s3mut" x="590" y="117" text-anchor="middle">可不 bind()，发送时自动选临时端口</text>
  <rect class="s3io" x="460" y="186" width="260" height="34" rx="6"/>
  <text class="s3ink" x="474" y="207">sendto() / recvfrom()　直接发包等回信</text>
  <rect class="s3cl" x="460" y="258" width="260" height="34" rx="6"/>
  <text class="s3ink" x="474" y="279">close()　仅释放本机 fd</text>
  <path class="s3ln" d="M590,78 L590,94" marker-end="url(#s3a)"/>
  <path class="s3ln" d="M590,130 L590,184" marker-end="url(#s3a)"/>
  <path class="s3ln" d="M590,220 L590,256" marker-end="url(#s3a)"/>
  <rect class="s3q" x="205" y="146" width="350" height="24" rx="12"/>
  <text class="s3nt" x="380" y="162" text-anchor="middle">无三次握手 —— 省去 listen() / accept() / connect()</text>
  <path class="s3net" d="M457,198 L303,198" marker-end="url(#s3r)"/>
  <path class="s3net" d="M303,209 L457,209" marker-end="url(#s3r)"/>
  <text class="s3nt" x="380" y="191" text-anchor="middle">独立数据报（保留边界）</text>
  <text class="s3mut" x="380" y="227" text-anchor="middle">不保序、不重传</text>
  <text class="s3mut" x="380" y="279" text-anchor="middle">无四次挥手（各自关闭）</text>
</svg>

```cpp
int main() {                                  // UDP 回显：没有 listen，没有 accept
    int fd = socket(AF_INET, SOCK_DGRAM, 0);
    if (fd < 0) { std::perror("socket"); return 1; }
    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port = htons(9001);
    addr.sin_addr.s_addr = htonl(INADDR_ANY);
    if (bind(fd, reinterpret_cast<sockaddr*>(&addr), sizeof addr) < 0) { std::perror("bind"); return 1; }
    static char buf[65536];                   // IPv4 上 UDP 载荷最大 65507 字节，不会被截断
    for (;;) {
        sockaddr_in peer{};
        socklen_t len = sizeof peer;
        ssize_t n = recvfrom(fd, buf, sizeof buf, 0, reinterpret_cast<sockaddr*>(&peer), &len);  // 一次正好一个报文
        if (n < 0) continue;                  // n == 0 是合法的空报文，不是对方关了
        sendto(fd, buf, static_cast<size_t>(n), 0, reinterpret_cast<sockaddr*>(&peer), len);       // 发回给来的那个地址
    }
}
```

1. **和 TCP 在接口上的三个核心差别**
   - **一个 socket 就能服务所有客户端**：因为不建连接，每个到达的数据报都自带发送方地址，服务端无需 `fork` 或开线程池就能同时处理成千上万个客户端。
   - **天然保留消息边界**：对方 `sendto` 一次，你 `recvfrom` 一次正好拿到那一整个报文，既不会被拆开，也不会和下一条粘在一起。
   - **接收缓冲不够大时会静默截断**：超出的尾部字节直接丢弃，`recvfrom` 默认不会报错；如果改用 `recvmsg`，可以通过检查 `msg_flags` 里的 `MSG_TRUNC` 标志发现截断。

2. **不可靠，发送方必须自己控制单包大小**
   - **没有重传也没有控速**：UDP 可能丢包、重复、乱序，也没有流量控制和拥塞控制。`sendto` 返回成功只代表报文交给了本机协议栈；一旦发得比对方消费快，对端接收缓冲区满就会直接静默丢包。
   - **单包载荷别超 1472 B**：标准以太网（MTU 1500 B）上，扣除无选项 IPv4 首部 20 B 和 UDP 首部 8 B，不分片载荷上限是 1472 B；超限会被 IP 分片，丢一片则整包作废。实盘低延迟 UDP 协议通常把单包压在 1200–1400 B 以内。
   - MTU 分片、DF 标志和接收缓冲溢出的详细排查见 [TCP 与 UDP 1.2 节](/zh/ref/tcp-reliability/#udp)。

3. **UDP 调用 `connect` 干了什么**
   - **不会发任何握手报文**：只是在内核里给这个 socket 记下一个默认对端地址；之后就可以直接用 `send` / `recv`（不用每次传地址），内核也会自动过滤掉其他来源发来的报文。
   - **能把异步 ICMP 错误报给程序**：对端端口没人监听时回来的 ICMP 不可达报文，只有在 `connect` 过的 UDP socket 上才会映射成后续收发的 `ECONNREFUSED` 错误；未 `connect` 的 socket 默认收不到这类错误。

4. **多网卡机器上的回信源 IP 陷阱**
   - **为什么回信会被对端丢掉**：服务端绑 `INADDR_ANY` 时，`sendto` 回包的源 IP 由本机路由表自动选，未必等于客户端当初发往的那个目标 IP；如果客户端调过 `connect`，发现回包源 IP 对不上就会直接丢弃。
   - **工程解法**：要么为每块网卡的 IP 各绑一个 socket，要么开启 `IP_PKTINFO` 拿到收包时的目的地址，回信时原样指定它作为源地址。

DNS 查询、音视频、游戏、QUIC 都跑在 UDP 上，可靠性要么不需要，要么由应用自己按需要做。

### 5.2 UDP 组播与批量收包 {#udp-multicast}

组播（multicast）在传输层依然是普通 UDP，差别只在 IP 层从“一对一”换成“一对多按需订阅”：发送方只向组地址（`224.0.0.0–239.255.255.255`）发一份，沿途交换机按 IGMP 订阅表在分叉处复制，只转给加入该组的机器（交易所行情多半这么发）。接收端本质上只解决三件事：**把流量引来并隔离、防止接收队列溢出、摊薄高速收包的系统调用开销**。

<svg viewBox="0 0 760 356" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="UDP 组播收发流程：发送端只向组播地址发一份，接收端设置 SO_REUSEADDR、IP_MULTICAST_ALL=0、bind 并通过 IP_ADD_MEMBERSHIP 触发 IGMP 加组，交换机按 IGMP 表复制转发给所有已加组接收端" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="s4ttl" x="24" y="28">发送端（如交易所）</text>
  <text class="s4ttl" x="244" y="28">网络设备</text>
  <text class="s4ttl" x="484" y="28">接收端 1（2..N 相同）</text>
  <rect class="s4cl" x="24" y="74" width="176" height="34" rx="6"/>
  <text class="s4ink" x="112" y="95" text-anchor="middle">socket(SOCK_DGRAM)</text>
  <path class="s4ln" d="M112,108 L112,140" marker-end="url(#s4a)"/>
  <rect class="s4io" x="24" y="142" width="176" height="50" rx="6"/>
  <text class="s4sm" x="112" y="163" text-anchor="middle">sendto(239.x.x.x:port)</text>
  <text class="s4mut" x="112" y="182" text-anchor="middle">只发 1 份到组播地址</text>
  <rect class="s4no" x="24" y="262" width="176" height="48" rx="6"/>
  <text class="s4sm" x="112" y="282" text-anchor="middle">未加组的主机</text>
  <text class="s4mut" x="112" y="300" text-anchor="middle">交换机不转发，不耗 CPU</text>
  <path class="s4net" d="M200,167 L241,167" marker-end="url(#s4r)"/>
  <text class="s4nt" x="221" y="159" text-anchor="middle">1 份</text>
  <rect class="s4cl" x="244" y="142" width="164" height="80" rx="8"/>
  <text class="s4ink" x="326" y="167" text-anchor="middle" font-weight="700">交换机 / 路由器</text>
  <text class="s4mut" x="326" y="187" text-anchor="middle">按 IGMP 订阅表复制</text>
  <text class="s4mut" x="326" y="206" text-anchor="middle">只转给已加组主机</text>
  <rect class="s4sv" x="484" y="44" width="252" height="32" rx="6"/>
  <text class="s4sm" x="610" y="64" text-anchor="middle">socket(DGRAM | NONBLOCK)</text>
  <rect class="s4sv" x="484" y="90" width="252" height="32" rx="6"/>
  <text class="s4sm" x="610" y="110" text-anchor="middle">SO_REUSEADDR + MULTICAST_ALL=0</text>
  <rect class="s4sv" x="484" y="136" width="252" height="32" rx="6"/>
  <text class="s4sm" x="610" y="156" text-anchor="middle">bind(INADDR_ANY : port)</text>
  <rect class="s4q" x="484" y="184" width="252" height="34" rx="6"/>
  <text class="s4sm" x="610" y="205" text-anchor="middle">setsockopt(IP_ADD_MEMBERSHIP)</text>
  <rect class="s4io" x="484" y="246" width="252" height="34" rx="6"/>
  <text class="s4ink" x="610" y="267" text-anchor="middle">recvmmsg()　一次收一批</text>
  <rect class="s4no" x="484" y="302" width="252" height="32" rx="6"/>
  <text class="s4mut" x="610" y="322" text-anchor="middle">接收端 2..N　各收一份完整副本</text>
  <path class="s4ln" d="M610,76 L610,88" marker-end="url(#s4a)"/>
  <path class="s4ln" d="M610,122 L610,134" marker-end="url(#s4a)"/>
  <path class="s4ln" d="M610,168 L610,182" marker-end="url(#s4a)"/>
  <path class="s4ln" d="M610,218 L610,244" marker-end="url(#s4a)"/>
  <path class="s4ig" d="M484,201 L411,201" marker-end="url(#s4b)"/>
  <text class="s4igt" x="447" y="193" text-anchor="middle">IGMP 加组</text>
  <path class="s4net" d="M326,222 L326,318 L481,318" marker-end="url(#s4r)"/>
  <path class="s4net" d="M326,263 L481,263" marker-end="url(#s4r)"/>
  <text class="s4nt" x="405" y="255" text-anchor="middle">复制转发（多份）</text>
</svg>

下面用一个具体场景把接收端要过的三道关讲清楚：假设本机有两张网卡（管理口 `192.168.1.10`、行情口 `10.0.1.10`），要同时收 A 路 `239.1.1.1:20001` 和 B 路 `239.1.1.2:20001`（**同端口、不同组播地址**）。

#### 5.2.1 把组播流引对地方：四步配置与顺序

1. **先设 `SO_REUSEADDR`（允许同机多进程共享端口）**
   - 同一台机器常同时跑交易程序和录盘程序，都需要监听 `20001` 端口。
   - 不设它时第二个程序 `bind(20001)` 会报 `EADDRINUSE`；设上之后，组播包到达时内核会给每个匹配的 socket **各发一份完整拷贝**（而普通单播只会交给其中一个）。

2. **再设 `IP_MULTICAST_ALL = 0`（必须在 `bind` 之前，防 A/B 串流）**
   - `socket_A` 和 `socket_B` 都绑 `0.0.0.0:20001`，再各自加入 `239.1.1.1` 和 `239.1.1.2`。
   - `IP_ADD_MEMBERSHIP` 只控制“这台机器收不收这两个组”；包进内核后，Linux 默认 `IP_MULTICAST_ALL = 1` 会把同端口下本机加入的所有组播包全灌给绑了 `0.0.0.0:20001` 的 socket，导致 A 路混进 B 路的包。
   - 设为 `0` 后 socket 才只收自己加入的那个组；抢在 `bind` 前设，是为了避免刚 `bind` 上还没来得及关的瞬间就漏进串流包。

3. **`bind` 端口（绝不能填网卡自己的单播 IP）**
   - 内核收包时会拿**包头里的目的 IP**和 socket 绑定的 IP 比对；组播包的目的 IP 是 `239.1.1.1`，不是网卡的 `10.0.1.10`。
   - 如果填了 `10.0.1.10`，目的地址全不匹配，一包都收不到；必须填 `INADDR_ANY`（通配），或在 Linux 上直接填组播地址 `239.1.1.1`。

4. **`IP_ADD_MEMBERSHIP` 加组（通知交换机开始转发）**
   - 前三步都在本机内核里配置，交换机还不知道这台机器要订阅。
   - 调这一步并明确传入组播地址 `239.1.1.1` 和行情口 `10.0.1.10` 后，内核才会从行情口发 **IGMP 加组报文**给交换机，交换机随之开始转发该组流量（不指定网卡 IP 而填 `0.0.0.0`，内核很可能按默认路由从管理口发错 IGMP；关掉 socket 时内核自动退组）。

#### 5.2.2 防止接收缓冲丢包与收不到包排查

1. **`SO_RCVBUF` 必须用 `getsockopt` 读回核对**
   - Linux 有全局上限 `net.core.rmem_max`（许多机器默认仅 ~200 KiB）；代码申请 `8 MiB` 时内核**不报错，直接静默砍到上限**。
   - 正确顺序是先调大 `rmem_max`，再用 `getsockopt` 读回确认（Linux 返回的是翻倍值，因为内核把记账开销算在里面）。

2. **60 B 的小行情包在缓冲里会占掉几百字节**
   - 内核接收队列不是紧密的字节数组，而是**每个包单独挂一个 `sk_buff` 元数据对象**，加上结构体对齐和各层包头预留，单包轻松占掉 512 B–1 KiB。
   - 因此 8 MiB 缓冲区实际只装得下几千到一两万个小包，突发流量必须多留余量（溢出排查见 [TCP 与 UDP 1.2 节](/zh/ref/tcp-reliability/#udp)）。

3. **加组成功却收不到包，用 `tcpdump` 一刀切开定位**
   - `tcpdump` 抓包点位于“包刚进网卡、还没过内核路由过滤”之前：
   - **`tcpdump` 也没抓到**：包根本没到这张网卡，排查 `imr_interface` 是否填错或交换机有没有开启 IGMP 转发。
   - **`tcpdump` 抓到了，但程序收不到**：包到了本机但被内核丢弃，最常见原因是 **`rp_filter`（反向路径过滤）**——内核核对“给该包源 IP 回包时的路由出口是否就是收包网卡”，对不上就直接静默丢弃（可通过 `nstat -az TcpExtIPReversePathFilter` 核实）。

#### 5.2.3 批量收包 `recvmmsg` 与两个实战坑

1. **`recvmmsg` 省的是进出内核的切换次数**
   - 开盘突发瞬间队列积了 20 个包时，`recvfrom` 要进出内核 20 次，`recvmmsg` 一次系统调用全取走，把切换开销摊薄为 1/20。
   - 如果盘中很清淡、队列平时只有 1 个包，两者没有差别。需要单包丢包计数或硬件时间戳时改用 `recvmsg` 读辅助数据。

2. **为什么不要依赖 `recvmmsg` 的 `timeout` 参数**
   - Linux 内核只在**每收到 1 个包之后**才检查一次是否超时，而不是按总等待时间定时唤醒。
   - 假如申请收 32 个包、设 10 ms 超时，第 1 ms 到了 3 个包后上游突然断流，因为再也没有第 4 个包触发超时检查，调用会**永久卡死**。
   - 正确做法是传 `MSG_DONTWAIT` 加 `timeout = nullptr`：队列里有几个瞬间拿走几个，没包立刻返 `EAGAIN`。

3. **单线程收 A、B 两路不能轮流阻塞读**
   - 若写成先阻塞读 A、再阻塞读 B，一旦 A 路断流线程就卡死在 `recv(A)`，哪怕 B 路正常来包也永远读不到，双路冗余失效。
   - 必须用 `poll` 同时盯两路，或两路都设为非阻塞交替轮询（4.3 节）；要彻底绕开内核协议栈则见 [内核旁路与 DPDK](/zh/ref/kernel-bypass-dpdk/)。

下面把三步拼成最小可用骨架（与 [订单簿项目](/zh/projects/orderbook-structure/) 的 `udp_receiver.h` 思路一致；回调里须尽快消费或拷贝 `span`，下一轮会覆写缓冲区）：

```cpp
// mcast_recv.cpp：加组 + 防串流 + 非阻塞 recvmmsg 批量收包（省略错误退出处理）
int open_mcast(const char* group, std::uint16_t port, const char* iface_ip) {
    int fd = socket(AF_INET, SOCK_DGRAM | SOCK_NONBLOCK, 0);
    int on = 1, off = 0, rcvbuf = 8 << 20;
    setsockopt(fd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof on);          // 允许同端口多进程各收副本
    setsockopt(fd, SOL_SOCKET, SO_RCVBUF, &rcvbuf, sizeof rcvbuf);     // 之后需 getsockopt 核对上限
    setsockopt(fd, IPPROTO_IP, IP_MULTICAST_ALL, &off, sizeof off);    // bind 前防同端口其他组串流

    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port = htons(port);
    addr.sin_addr.s_addr = htonl(INADDR_ANY);                          // 或直接填组播地址
    bind(fd, reinterpret_cast<sockaddr*>(&addr), sizeof addr);

    ip_mreq mreq{};
    inet_pton(AF_INET, group, &mreq.imr_multiaddr);                    // 订阅的组播地址
    inet_pton(AF_INET, iface_ip, &mreq.imr_interface);                 // 指定接收网卡，触发 IGMP
    setsockopt(fd, IPPROTO_IP, IP_ADD_MEMBERSHIP, &mreq, sizeof mreq);
    return fd;
}

template <class OnPacket>
void recv_loop(int fd, OnPacket&& on_packet) {
    constexpr std::size_t kBatch = 32, kMax = 2048;
    static std::array<std::array<std::uint8_t, kMax>, kBatch> bufs;
    std::array<iovec, kBatch> iov{};
    std::array<mmsghdr, kBatch> msgs{};
    for (std::size_t i = 0; i < kBatch; ++i) {                         // 预绑定一次，每轮复用
        iov[i] = {bufs[i].data(), bufs[i].size()};
        msgs[i].msg_hdr.msg_iov = &iov[i];
        msgs[i].msg_hdr.msg_iovlen = 1;
    }
    for (;;) {
        int n = recvmmsg(fd, msgs.data(), kBatch, MSG_DONTWAIT, nullptr);  // 有多少拿多少，不等
        if (n < 0) { if (errno == EAGAIN || errno == EINTR) continue; break; }
        for (int i = 0; i < n; ++i) {
            if (msgs[i].msg_hdr.msg_flags & MSG_TRUNC) continue;       // 截断残包丢弃
            on_packet(std::span<const std::uint8_t>(bufs[i].data(), msgs[i].msg_len));
        }
    }
}
```

### 5.3 Unix 域套接字：同一套函数，地址换成一个文件路径 {#unix-socket}

只在本机两个进程之间通信时，把地址族换成 `AF_UNIX`，地址结构换成 `sockaddr_un`，里面放一个路径，比如 `/tmp/echo.sock`。`bind`、`listen`、`accept`、`connect`、`read`、`write` 全都照旧，上面的回显服务器只要改地址相关的几行。

1. **三种套接字类型**
   - **`SOCK_STREAM`**：面向连接的字节流，和 TCP 一样没有消息边界，需要应用层自己拆帧。
   - **`SOCK_DGRAM`**：保留消息边界，且在 Linux 本机通信中**不丢也不乱序**；对端接收队列满时发送方会阻塞（非阻塞则返回 `EAGAIN`），不像网络 UDP 那样静默丢包。
   - **`SOCK_SEQPACKET`**：同时具备“面向连接”和“保留消息边界”两种特性。

2. **使用文件路径时的三个坑**
   - **残留文件导致重启失败**：进程退出后磁盘上的 socket 文件不会自动消失，下次 `bind` 同一路径会报 `EADDRINUSE`，因此服务端启动前通常先 `unlink`。但要注意 `unlink` 不会检查旧实例是否还活着——若误删正在运行服务的路径，旧进程就再也收不到新连接，防双开必须另配锁文件。
   - **路径长度受限**：`sockaddr_un.sun_path` 只有 108 字节，目录太深会放不下。
   - **可借文件权限控访问**：Linux 上客户端 `connect` 需要对该路径文件有写权限，可以直接用标准文件权限控制哪些本机用户能连。

3. **不想在磁盘上留文件的两种替代**
   - **抽象命名空间（Linux 特有）**：把 `sun_path[0]` 设为 `'\0'`，名字只存在于内核内存里，最后一个引用关闭即自动销毁；注意名字长度由传入的地址长度决定（中间和尾部的 `'\0'` 都算名字字符），通信双方必须传完全相同的长度，且无法用文件权限隔离访问。
   - **`socketpair`**：一次调用直接创建一对已连通的匿名本机 socket，适合父子进程通信，连路径都不需要。

它为什么比本机 TCP 便宜、怎么用它把 fd 传给另一个进程，在 [进程间通信](/zh/ref/ipc/) 的 2.4 节。
