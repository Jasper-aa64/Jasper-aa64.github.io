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

### 1.1 socket 是一个 fd：背后是内核里的两块缓冲区和一份协议状态 {#socket-fd}

1. **`socket(AF_INET, SOCK_STREAM, 0)` 在内核里建了什么**
   - **三样内核资源**：一块发送缓冲区、一块接收缓冲区、一份 TCP 协议状态（序号、窗口、定时器），再分配一个 fd 指向它。刚建好的 socket 还没有地址和连接，后续的 `bind`/`connect` 就是在给它补齐这两项。
   - **三个参数的含义**：第一个是地址族（`AF_INET` 为 IPv4、`AF_INET6` 为 IPv6、`AF_UNIX` 为本机）；第二个决定传输语义（`SOCK_STREAM` 字节流 / `SOCK_DGRAM` 数据报）；第三个填 0 让内核按前两个挑默认协议（字节流即 TCP，数据报即 UDP）。
   - **因为它是 fd，通用文件接口都能直接用**：`read`、`write`、`close`、`epoll` 都照常适用。

2. **读写本质上是在用户态与内核缓冲区之间拷贝**
   - **`write` 只负责拷进本机发送缓冲区**：拷完就返回，什么时候切段、发包、重传全由内核异步完成；只有发送缓冲区满时，阻塞 socket 才会睡到腾出空位。
   - **`read` 从本机接收缓冲区往外拷**：缓冲区空着就睡，有数据就立刻拿走。
   - **关键结论**：**`write` 返回只说明数据进了本机内核，不说明对方已收到**；之后才暴露的链路断开，要等后续读写才会报错。

### 1.2 服务端：socket → bind → listen → accept {#server-calls}

1. **`bind`：占一个固定的地址**
   - **填哪个 IP**：`INADDR_ANY`（0.0.0.0）表示本机所有地址上的这个端口都收；127.0.0.1 只收本机发来的；填某块网卡的地址，就只收发给那个地址的。
   - **常见失败**：端口已被占用报 `EADDRINUSE`；绑 1024 以下的端口默认需要特权，否则报 `EACCES`；IP 不是本机的报 `EADDRNOTAVAIL`。端口填 0 则由内核挑一个空闲的，用 `getsockname` 查出来。

2. **`listen`：变成监听 socket**
   - **握手交给内核**：从此内核替它回应别人的握手，握手完成的连接排进一个队列，等程序来取。
   - **backlog 限制的是已完成队列**：实际上限是 backlog 和 `net.core.somaxconn` 中较小的那个，传得再大也会被静默截到 `somaxconn`。

3. **`accept`：从队列里取一条建好的连接**
   - **三次握手在 `accept` 之前就由内核做完了，`accept` 只是取货**：连接的内核状态在握手完成时已经建好，`accept` 给它配上一个新 fd 并返回；队列空着就睡。
   - **两种 fd 分工**：新 fd 用来和这个客户端通信，监听 fd 留着继续收下一个。
   - **什么时候调 `accept`**：应用层不用猜客户端何时到来——阻塞模式下直接循环调 `accept` 休眠等待，新连接一入队内核就唤醒它；高并发非阻塞模式下把监听 fd 挂进 `epoll`，内核报 `EPOLLIN`（代表队列非空）时再循环取空（4.4 节）。
   - **怎么区分连接**：连接 fd 的本地端口都和监听端口一样，内核用完整的四元组（两端的 IP 和端口）区分是哪条连接，所以一个监听端口能同时承载的连接数远不止 65535。

每个调用对应握手和状态机的哪一步、两个队列满了会怎样，在 [TCP 状态](/zh/ref/tcp-states/) 里讲过，这里不重复。

### 1.3 客户端：socket → connect，本地地址交给内核挑 {#client-calls}

1. **`connect` 做的两件事**
   - **挑本地地址**：客户端一般不 `bind`。IP 由路由表决定（走哪条路由，就用那条路由的源地址），端口从临时端口范围（默认 32768–60999）里挑。只要四元组不重复，同一个临时端口可以同时用来连不同的目标。
   - **握手**：发 SYN，阻塞到收到 SYN+ACK、回出 ACK 才返回，大约花一个往返。

2. **失败时看 `errno`**
   - **`ECONNREFUSED`**：对方主机在，但那个端口没人监听，回了 RST，立刻失败。
   - **`ETIMEDOUT`**：一直没有回应，内核重发几次 SYN 以后放弃，默认大约两分钟。想快点放弃，用非阻塞 `connect` 加自己的超时（4.3 节）。
   - **`EINTR`**：握手还在后台继续，不能直接再调一次 `connect`（会得到 `EALREADY`）。应该等 fd 可写，再用 `SO_ERROR` 查结果。
   - **失败的 socket 不要复用**：`close` 掉重新建一个再连。

3. **连上以后两边对等**
   - **收发和关闭**：两边都用 `read`、`write` 收发，谁先 `close` 都行；先关的一方承担 TIME_WAIT。
   - **`close` 不一定发 FIN**：还有别的 fd 指向同一个 socket 时（`dup`、`fork`），只减引用计数；接收缓冲区里还有没读的数据就 `close`，发的是 RST，对方会看到 `ECONNRESET`。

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

- **调用时强转**：把 `sockaddr_in*` 转成 `sockaddr*`，长度传实际结构的大小。
- **不知道对方是 IPv4 还是 IPv6**：用 `sockaddr_storage` 接，它大到放得下任何一种，再按 `ss_family` 分别处理。
- **从域名得到地址用 `getaddrinfo`**：它按系统配置查 `/etc/hosts` 和 DNS，返回一串填好的 `sockaddr`，IPv4 和 IPv6 都可能有。
  - **逐个试**：沿链表依次 `connect`，成功一个为止，只试第一个会在 IPv6 不通的机器上连不上；用完 `freeaddrinfo`。
  - **错误码不在 `errno` 里**：看返回值，用 `gai_strerror` 打印。
  - **它会阻塞**：没有非阻塞版本，不能在事件循环里直接调。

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

1. **它解决的问题**
   - **现象**：服务端主动关掉的连接会在 TIME_WAIT 里停 60 s，还占着那个本地端口。服务进程一重启，`bind` 同一个端口就报 `EADDRINUSE`，要等一分钟才能起来。
   - **做法**：在 `bind` 之前设上 `SO_REUSEADDR`。只要这个端口上没有正在监听的 socket，剩下的是 TIME_WAIT 还是没断干净的旧连接，都允许绑定。
   - **新旧两边都要设**：Linux 检查冲突时，也看旧 socket 有没有设过这个选项（连接会从监听 socket 继承它）。上一次启动的版本没设，这一次才加上，第一次重启仍然可能失败。

2. **它不允许两个进程同时监听同一个端口**
   - **TCP 上第二个照样失败**：想让几个 socket 一起监听，用 `SO_REUSEPORT`：每个 socket（包括第一个）都要在 `bind` 前设上，而且属于同一个用户。内核把新连接按四元组散到它们中间，常用来让几个进程或线程各自 `accept`。
   - **缩容会丢连接**：其中一个监听 socket 关掉时，已经分到它队列里、还没 `accept` 的连接默认会被 RST。
   - **UDP 上含义不同**：几个 UDP socket 都设 `SO_REUSEADDR`，就能同时绑在同一个端口上，组播收包正是靠它（5.2 节）。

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

- **收够了再停**：客户端知道自己发了 5 个字节，所以读到 5 个才停，而不是读一次就算完。
- **先全部写完再读，数据大了会死锁**：客户端只写不读，回显先填满自己的接收缓冲区，服务端随之卡在 `write` 上、不再读，客户端也就卡在 `write` 上。发大块数据要边写边读，用非阻塞 socket 或两个线程。

### 3.3 TCP 是字节流：read 和 write 都可能只做一部分 {#partial-io}

1. **读：一次 `read` 对应的不是一条消息**
   - **边界不保留**：一端连着 `write` 了 `"hello"` 和 `"world"`，另一端可能一次 `read` 到 `"helloworld"`，也可能先读到 `"hel"`，再读到剩下的。每次拿到多少，取决于当时接收缓冲区里攒了多少。
   - **消息边界由应用协议自己划**：定长消息；分隔符，比如按行，或者 HTTP 头部用一个空行结束；消息前面放长度字段，HTTP 的 `Content-Length` 也是先告诉你正文多长。
   - **接收端要有自己的缓冲区**：把读到的字节攒起来，凑够一条完整消息再处理，剩下的留给下一条。所谓“粘包”就是把字节流当成了消息流，成因和完整的拆帧代码见 [TCP 与 UDP 第 5 节](/zh/ref/tcp-reliability/#sticky-packets)。

2. **写：返回值可能小于要写的长度**
   - **阻塞 socket**：通常等到全部拷进发送缓冲区才返回，但写了一部分后被信号打断，或者设了 `SO_SNDTIMEO` 到时间，就只返回已写的字节数。
   - **非阻塞 socket**：发送缓冲区剩多少空间就写多少，一点都没有时返回 `EAGAIN`。所以 3.1 的 `write_all` 要循环，每次从上次停下的地方接着写。

3. **对方已经关闭，还往里写**
   - **过程**：第一次 `write` 往往还能成功（数据进了本机缓冲区），对方回一个 RST；再写一次，`write` 返回 `EPIPE`，同时内核给进程发 `SIGPIPE`，默认直接杀死进程。
   - **处理**：启动时 `signal(SIGPIPE, SIG_IGN)`，或者用 `send(fd, buf, n, MSG_NOSIGNAL)` 代替 `write`，把它当成普通错误处理。

4. **`EINTR`：睡着的时候来了信号**
   - **什么时候会看到**：glibc 的 `signal()` 默认带 `SA_RESTART`，`read`、`write`、`accept` 会自动重启；用 `sigaction` 注册时没加这个标志，或者 socket 设了收发超时，才会返回 `EINTR`。
   - **`epoll_wait` 和 `poll` 从不自动重启**，所以都要准备好重试。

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

- **好处**：创建比进程便宜，线程之间切换不用换页表，数据能直接共享；代码还是阻塞式的，一个连接从头到尾顺着写，最好读。
- **隔离没有了**：一个线程段错误，整个进程和所有连接一起没。线程建不出来时 `std::thread` 会抛 `std::system_error`，不接住也会让整个进程退出。
- **线程数等于连接数**：
  - **内存**：每个线程有自己的栈（Linux 默认预留 8 MiB 虚拟空间，用多少才占多少物理内存），外加内核栈和调度结构。
  - **切换**：线程绝大多数时间睡在 `read` 上，睡着的不占 CPU，但每来一条消息就要唤醒一个、切换一次，活跃连接一多，时间就花在切换和重新预热缓存上。
- **固定大小的线程池也不行**：线程一旦阻塞在某个慢客户端的 `read` 上就被占住，池子很快被慢连接占满。

这就是 C10K 问题：一万个连接，不该需要一万个线程。**根子在于“等数据”占用了一整个线程，要省线程，就得让等待不再占线程。**

### 4.3 非阻塞 socket：没数据时返回 EAGAIN，而不是睡 {#nonblocking}

1. **怎么设**
   - **已有的 fd**：`fcntl(fd, F_SETFL, fcntl(fd, F_GETFL) | O_NONBLOCK)`；新建时直接给 `socket` 传 `SOCK_NONBLOCK`。
   - **`accept` 出来的 fd 不继承**：Linux 上监听 socket 是非阻塞的，新连接仍然是阻塞的，要用 `accept4(..., SOCK_NONBLOCK)` 单独设。

2. **各个调用变成什么样**
   - **`read`**：没数据时返回 -1，`errno` 是 `EAGAIN`（Linux 上和 `EWOULDBLOCK` 是同一个值）；返回 0 仍然表示对方关了，两者不能混。
   - **`write`**：发送缓冲区满时返回 `EAGAIN`，或者只写进去一部分。
   - **`accept`**：队列空时返回 `EAGAIN`。
   - **`connect`**：通常返回 `EINPROGRESS`，之后等 fd 变成可写，再用 `getsockopt(fd, SOL_SOCKET, SO_ERROR, ...)` 看握手结果。只看可写不够，握手失败时 fd 也会变成可写。

3. **和 epoll 要配着用**
   - **只有非阻塞不够**：挨个去试几千个 fd 太浪费，所以用一次 `epoll_wait` 问内核哪些 fd 现在能读能写，只对这些动手。
   - **只有 epoll 也不够**：单线程的事件循环里，任何一次阻塞都会让所有连接一起停下。边缘触发要求一直读到 `EAGAIN`，阻塞 fd 读空了就睡死在那里。
   - **水平触发同样要非阻塞**：“可读”只是通知那一刻的状态。轮到你 `accept` 时，那条连接可能已经被共用监听 socket 的另一个线程取走；UDP 报文也可能因为校验和不对，在读的时候才被丢掉。

epoll 内部怎么只看就绪的 fd、水平触发和边缘触发差在哪，在 [epoll](/zh/ref/epoll-internals/) 里讲过。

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

1. **真正的服务器给每个连接配两块缓冲区**
   - **输入缓冲区**：攒读到的字节，凑够一条完整消息再处理（3.3 节）。
   - **输出缓冲区**：`write` 返回 `EAGAIN` 时，把剩下的字节存起来，给这个 fd 加上 `EPOLLOUT`；等它可写了接着写，写完再把 `EPOLLOUT` 去掉。不去掉的话，水平触发下发送缓冲区几乎总有空位，`epoll_wait` 会一直报可写，事件循环空转。
   - **输出缓冲区要有上限**：客户端只请求不接收，积压会一直涨到内存耗尽。超过上限就暂停读这个连接，或者直接断开。

2. **三个容易漏的边界**
   - **fd 用完（`EMFILE`）会空转**：`accept4` 失败，连接仍留在队列里，水平触发的监听 fd 每一圈都报可读，CPU 跑满。常见做法是暂时停掉监听 fd 的关注，或者预留一个空闲 fd，用它接下连接后立刻关掉。
   - **一个很快的连接会饿死别人**：对方一直发，“读到 `EAGAIN`”就一直不结束。给每个连接设单次读取的上限，没读完的记下来，下一圈接着读。
   - **fd 号会被重用**：处理这一批事件时关掉了另一个连接，它的 fd 号可能马上分给新连接，而这一批后面还有旧连接的事件。常见做法是把 `close` 推迟到这一批处理完。

3. **用上多核**
   - **每个线程一个事件循环（one loop per thread）**：主线程的循环只管 `accept`，把新连接轮流交给几个子线程的循环，此后这条连接的所有读写都在那个子线程里完成，不用加锁；muduo、Netty 都是这个结构。
   - **慢活交给 [线程池](/zh/ref/thread-pool-future/)**：处理一条消息要算很久、或者要调一个阻塞的接口（查数据库、读磁盘）时，算完再把结果送回连接所在的循环去写，用 `eventfd` 叫醒那个循环。结果回来时连接可能已经断了，要能认出来。

4. **和 Proactor 的区别**
   - **Reactor**：epoll 只告诉你“可以读了”，拷贝还得自己调 `read`。
   - **Proactor**：程序直接提交“读到这块缓冲区里”，内核做完再通知，Windows 的 IOCP 和 Linux 的 io_uring 是这一类。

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

`socket(AF_INET, SOCK_DGRAM, 0)` 得到的 UDP socket 没有握手，也就没有 `listen` 和 `accept`。服务端 `bind` 一个端口，然后用 `recvfrom` 收：它除了数据，还把发送方的地址填进传出参数，回信时把这个地址交给 `sendto`。客户端可以不 `bind`，第一次 `sendto` 时内核替它挑一个临时端口：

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

1. **和 TCP 的接口差别**
   - **一个 socket 对很多客户端**：每个报文自己带着对方是谁，不需要 `fork` 或开线程就能同时应付很多客户端。
   - **UDP 保留消息边界，对方 `sendto` 一次，你 `recvfrom` 一次正好拿到那一整个报文**：不会拆开，也不会和下一个粘在一起。
   - **缓冲区小了会截断**：多出来的部分直接丢掉，`recvfrom` 默认不报错；用 `recvmsg` 时可以查 `msg_flags` 里的 `MSG_TRUNC`。

2. **不可靠，要控制大小**
   - **丢、重、乱都可能**：也没有流量控制和拥塞控制。`sendto` 成功只说明报文交给了本机协议栈；发得比对方收得快，对方接收缓冲区满了就丢。
   - **单包载荷不超过 1472 B**：这是标准以太网（MTU 1500 B）上无选项 IPv4 不分片的上限；超过就会被 IP 层分片，任意一片丢了整个报文作废。实盘低延迟 UDP 协议通常控制在 1200–1400 B 以内。
   - MTU 分片、DF 和接收缓冲溢出的细节见 [TCP 与 UDP 1.2 节](/zh/ref/tcp-reliability/#udp)。

3. **UDP 也可以 `connect`**
   - **不发任何报文**：只是在内核里记下默认的对端，之后能用 `send`、`recv`，内核会过滤掉别的地址发来的报文。
   - **能收到错误**：对方端口没人监听时回来的 ICMP 错误，会在后面的收发调用上以 `ECONNREFUSED` 报给你；没有 `connect` 的 socket 默认看不到。

4. **多网卡机器上回信的源地址可能不对**
   - **原因**：绑 `INADDR_ANY` 时，`sendto` 的源 IP 由路由表选，不一定是客户端当初发往的那个地址，对方如果 `connect` 过就会丢掉这个回信。
   - **处理**：每个本地地址各绑一个 socket，或者用 `IP_PKTINFO` 取到报文的目的地址，回信时指定它。

DNS 查询、音视频、游戏、QUIC 都跑在 UDP 上，可靠性要么不需要，要么由应用自己按需要做。

### 5.2 UDP 组播与批量收包 {#udp-multicast}

组播（multicast）是发送方往一个组地址（224.0.0.0–239.255.255.255）发一份，网络复制给所有加入这个组的机器，交易所行情多半这么发。收包端仍是一个普通的 UDP socket，多出来的是“加入组”和“高速收”两件事。

1. **加入组播组的四步**
   - **`SO_REUSEADDR`**：同一台机器上几个进程或几个 socket 收同一个端口时，每个都要在 `bind` 之前设上，否则第二个 `bind` 报 `EADDRINUSE`。每个匹配的 socket 都会各收到一份组播报文；单播报文则只给其中一个。
   - **`bind` 端口**：IP 填 `INADDR_ANY`，或者在 Linux 上直接填组播地址。不要填网卡自己的单播地址，内核拿报文的目的地址（组播地址）去比，对不上，一个组播包都收不到。
   - **`IP_ADD_MEMBERSHIP`**：`imr_multiaddr` 填组地址，`imr_interface` 填要从哪块网卡收，用该网卡的本机 IP 表示。内核据此发 IGMP 报文，交换机才会把这个组转发过来。填 `INADDR_ANY` 则由路由表挑网卡，多网卡机器上很容易挑错。
   - **退出**：`IP_DROP_MEMBERSHIP`，或者关掉 socket 由内核代劳。一个 socket 默认最多加入 20 个组（`net.ipv4.igmp_max_memberships`），超过报 `ENOBUFS`。

2. **陷阱：同端口的其他组播组会串流进来**
   - **现象**：A、B 两路行情用不同的组播地址、相同的端口号，两个 socket 都绑 `INADDR_ANY` 并各自只加入一路，结果每个 socket 却同时收到两路的包。
   - **原因**：`IP_ADD_MEMBERSHIP` 只告诉网卡和内核“这台机器要收这个组”；包进内核后按什么分发给 socket，Linux 默认是看端口不看组（`IP_MULTICAST_ALL = 1`），于是绑了 `INADDR_ANY` 的 socket 会把同端口下本机所有进程加入过的组全部收下来。
   - **两种隔离解法**（可以同时开启）：

| 做法 | 只收本组的包 | 同一个组从两块网卡进来时能分开 | 挡住发到这个端口的单播包 |
|---|---|---|---|
| 设 `IP_MULTICAST_ALL = 0` | 是 | 是，只认加入时指定的网卡 | 否 |
| `bind` 到组播地址 | 是 | 否 | 是 |

3. **接收缓冲区**
   - **`SO_RCVBUF` 会被静默截断**：超过 `net.core.rmem_max` 时不报错，只按上限设。要先调大 `rmem_max`，再用 `getsockopt` 读回来确认；读到的是翻倍后的值，因为内核把记账开销也算在里面。有 `CAP_NET_ADMIN` 权限可以用 `SO_RCVBUFFORCE` 绕过上限。
   - **实际可存包数小于标称大小**：缓冲区按内核结构 `sk_buff` 加对齐后的真实内存占用来计费，而不只算业务载荷；60 B 的小行情包在内核里可能占掉几百字节，因此要多留余量。溢出排查见 [TCP 与 UDP 1.2 节](/zh/ref/tcp-reliability/#udp)。

4. **没有数据时怎么等**
   - **阻塞加超时**：`SO_RCVTIMEO` 到时间返回 -1，`errno` 是 `EAGAIN`，主循环借这个机会处理重传和退出。它对非阻塞 socket、`poll`、`epoll_wait` 都不起作用。
   - **非阻塞**：`SOCK_NONBLOCK` 对整个 socket 生效，`MSG_DONTWAIT` 只管这一次调用。一个线程收两路时不要轮流阻塞读，一路断流会拖住另一路，要用 `poll`，或者两路都非阻塞轮询。

5. **`recvmsg`：一次一个报文，但能多拿信息**
   - **分散读**：`iovec` 数组可以把包头和正文直接收进两块缓冲区。
   - **辅助数据（cmsg）**：`SO_RXQ_OVFL` 附上这个 socket 累计丢了多少包，它搭在之后收到的报文上，没丢过就没有；`SO_TIMESTAMPING` 附上硬件时间戳，需要网卡支持，并先用 `SIOCSHWTSTAMP` 打开。
   - **每次调用前重设 `msg_controllen`**：内核会把它改成实际写入的长度，不重设，下一次辅助数据就放不下了。`msg_namelen` 同理。

6. **`recvmmsg`：一次系统调用收一批**
   - **省的是什么**：一次最多取 N 个报文，把进出内核的开销摊到整批上。每个报文走协议栈和拷贝的开销还在，队列里平时只有一个包时也没有收益。
   - **`timeout` 参数有个坑，不能用来限时**：内核只在**每收到一个包之后**才检查 `timeout`；如果先收到几个包没凑满 N，后面彻底断流了，它会一直阻塞下去（man page 的 BUGS 节专门点出了这点）。
   - **正确用法**：忙轮询直接传 `MSG_DONTWAIT` 且 `timeout = nullptr`，有多少拿多少立刻返回；需要休眠等待时，先用 `poll` 等可读再调非阻塞 `recvmmsg`，或者传 `MSG_WAITFORONE`（等到第 1 个包就立刻把已就绪的一起带回）配合 `SO_RCVTIMEO` 限制等第 1 个包的时间。

下面把上述步骤拼成一个完整模板，和 [订单簿项目](/zh/projects/orderbook-structure/) 的 `udp_receiver.h` 思路一致（这里把 `IP_MULTICAST_ALL = 0` 提前到 `bind` 之前，避免刚绑定就漏进串流包）：

```cpp
// mcast_recv.cpp：加入一个组播组，非阻塞批量收包（C++20）
#include <arpa/inet.h>
#include <netinet/in.h>
#include <sys/socket.h>
#include <array>
#include <cerrno>
#include <cstdint>
#include <cstdio>
#include <cstdlib>
#include <span>

static void die(const char* what) { std::perror(what); std::exit(1); }

static void set_int(int fd, int level, int name, int value, const char* what) {
    if (setsockopt(fd, level, name, &value, sizeof value) < 0) die(what);
}

int open_mcast(const char* group, std::uint16_t port, const char* iface_ip) {
    int fd = socket(AF_INET, SOCK_DGRAM | SOCK_NONBLOCK, 0);
    if (fd < 0) die("socket");
    set_int(fd, SOL_SOCKET, SO_REUSEADDR, 1, "SO_REUSEADDR");        // 允许多个 socket 绑同一个端口

    constexpr int kRcvBuf = 8 << 20;                                 // 8 MiB
    set_int(fd, SOL_SOCKET, SO_RCVBUF, kRcvBuf, "SO_RCVBUF");
    int actual = 0;
    socklen_t len = sizeof actual;
    getsockopt(fd, SOL_SOCKET, SO_RCVBUF, &actual, &len);            // 读回来的是翻倍后的值
    if (actual / 2 < kRcvBuf) std::fprintf(stderr, "SO_RCVBUF capped at %d, raise net.core.rmem_max\n", actual / 2);

    set_int(fd, IPPROTO_IP, IP_MULTICAST_ALL, 0, "IP_MULTICAST_ALL");  // 赶在 bind 前：一绑上就可能开始进包

    sockaddr_in addr{};
    addr.sin_family = AF_INET;
    addr.sin_port = htons(port);
    addr.sin_addr.s_addr = htonl(INADDR_ANY);                        // 或者直接填组播地址
    if (bind(fd, reinterpret_cast<sockaddr*>(&addr), sizeof addr) < 0) die("bind");

    ip_mreq mreq{};
    if (inet_pton(AF_INET, group, &mreq.imr_multiaddr) != 1 ||       // 加入哪个组
        inet_pton(AF_INET, iface_ip, &mreq.imr_interface) != 1) {    // 从哪块网卡收
        std::fprintf(stderr, "bad group or interface address\n");
        std::exit(1);
    }
    if (setsockopt(fd, IPPROTO_IP, IP_ADD_MEMBERSHIP, &mreq, sizeof mreq) < 0) die("IP_ADD_MEMBERSHIP");
    return fd;
}

template <class OnPacket>
void recv_loop(int fd, OnPacket&& on_packet) {
    constexpr std::size_t kBatch = 32, kMaxDatagram = 2048;
    static std::array<std::array<std::uint8_t, kMaxDatagram>, kBatch> bufs;
    std::array<iovec, kBatch> iov{};
    std::array<mmsghdr, kBatch> msgs{};
    for (std::size_t i = 0; i < kBatch; ++i) {                       // 只绑一次，之后每轮复用
        iov[i] = {bufs[i].data(), bufs[i].size()};
        msgs[i].msg_hdr.msg_iov = &iov[i];
        msgs[i].msg_hdr.msg_iovlen = 1;
    }
    for (;;) {
        int n = recvmmsg(fd, msgs.data(), kBatch, MSG_DONTWAIT, nullptr);  // 有多少拿多少，不等
        if (n < 0) {
            if (errno == EAGAIN || errno == EINTR) continue;         // 没有包：忙轮询，独占一个核
            die("recvmmsg");
        }
        for (std::size_t i = 0; i < static_cast<std::size_t>(n); ++i) {
            if (msgs[i].msg_hdr.msg_flags & MSG_TRUNC) continue;     // 报文比缓冲区大，残缺的不能用
            on_packet(std::span<const std::uint8_t>(bufs[i].data(), msgs[i].msg_len));
        }
    }
}
```

- **回调里要尽快用完或拷走**：`span` 指向的缓冲区下一轮就被覆盖。
- **加入成功却收不到包**：先用 `tcpdump` 看网卡上有没有。网卡上有、程序收不到，多半是反向路径过滤（`rp_filter`）：行情源的地址按路由表该走另一块网卡，内核就把包丢了，`nstat -az TcpExtIPReversePathFilter` 能看到计数。网卡上也没有，查 `imr_interface` 和交换机的 IGMP 配置。
- **`SO_BUSY_POLL` 与用户态忙轮询的区别**：`SO_BUSY_POLL` 是让**内核**在阻塞休眠前先轮询网卡队列几十微秒（省掉硬件中断唤醒延迟，需网卡驱动支持且调大需 `CAP_NET_ADMIN`）；上面代码里的非阻塞 `recvmmsg` 死循环则是在**用户态**反复读 socket 接收队列，收包本身仍走软中断。再往下的 `io_uring` 与内核旁路（DPDK）见 [epoll 5.2 节](/zh/ref/epoll-internals/)。

### 5.3 Unix 域套接字：同一套函数，地址换成一个文件路径 {#unix-socket}

只在本机两个进程之间通信时，把地址族换成 `AF_UNIX`，地址结构换成 `sockaddr_un`，里面放一个路径，比如 `/tmp/echo.sock`。`bind`、`listen`、`accept`、`connect`、`read`、`write` 全都照旧，上面的回显服务器只要改地址相关的几行。

1. **三种类型**
   - **`SOCK_STREAM`**：字节流，和 TCP 一样要自己分消息。
   - **`SOCK_DGRAM`**：保留消息边界，在 Linux 上不丢也不乱序。对方队列满时，发送方会阻塞，非阻塞的返回 `EAGAIN`，这点和 UDP 不同。
   - **`SOCK_SEQPACKET`**：有连接，又保留消息边界。

2. **路径的坑**
   - **文件会留下来**：进程退出后文件还在，下次 `bind` 同一个路径会报 `EADDRINUSE`，所以服务端启动前先 `unlink` 它。`unlink` 不会检查有没有人在用，另一个实例还活着时，它会就此收不到新连接，要防重复启动得另外加锁文件。
   - **长度有限**：`sun_path` 只有 108 字节，路径太深会放不下。
   - **权限**：Linux 上 `connect` 需要对这个文件有写权限，可以靠它限制谁能连。

3. **不用文件的两种办法**
   - **抽象命名空间（Linux 特有）**：`sun_path` 第一个字节放 `'\0'`，名字只活在内核里，最后一个引用关掉就消失。名字的长度由传入的地址长度决定，后面的 `'\0'` 也算名字的一部分，两端必须传同样的长度；它也没有文件权限可以限制谁能连。
   - **`socketpair`**：直接得到一对已经连好的 socket，父子进程之间用，连路径都不用。

它为什么比本机 TCP 便宜、怎么用它把 fd 传给另一个进程，在 [进程间通信](/zh/ref/ipc/) 的 2.4 节。
