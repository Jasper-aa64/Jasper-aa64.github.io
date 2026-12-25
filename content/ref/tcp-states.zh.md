---
title: "TCP：三次握手、四次挥手和 TIME_WAIT"
date: 2026-11-02
lastmod: 2026-12-25
slug: "tcp-states"
description: "TCP 共定义了 11 个连接状态，一条连接从建立到关闭会走过其中一部分。握手为什么是 3 次，listen、connect、accept 各对应哪一步，半连接队列和全连接队列满了会怎样，SYN cookie 和握手选项，3 个报文各自丢了谁来重发，TCP Fast Open 省了什么；挥手为什么通常是 4 次，CLOSE_WAIT 为什么绝大多数是漏了 close，TIME_WAIT 为什么等 60 s、太多了怎么办，RST 什么时候出现，以及怎么用 ss 和 tcpdump 看到这些状态。"
summary: "握手让两个方向各对一次序列号，第三个报文让发起方能拒绝迟到的旧 SYN；accept 不参与握手，只取走建好的连接。挥手时 ACK 归内核管，FIN 要等程序 close，所以通常是 4 个报文。CLOSE_WAIT 成堆出现，多半是程序漏了 close；TIME_WAIT 是先关的一方在收尾，Linux 固定等 60 s，太多时首选复用连接。"
toc: true
math: true
group: cpplinux
topic: net
weight: 118
aliases: ["/posts/tcp-states/"]
---

线上排查时，`ss` 里突然堆满 `TIME-WAIT` 或 `CLOSE-WAIT`，日志里冒出 `Connection reset by peer`，本质上都是 TCP 状态机留下的现场。TCP 一共定义了 11 个状态，一条连接从建立到关闭会走过其中一部分，每一次状态跳变只由三样东西推动：**收到报文、定时器到期、或程序调了 socket 函数**。弄清每个状态到底在等谁，排障就知道该查代码还是查网络。

## 1. 建立连接：三次握手

### 1.1 序列号（sequence number）：为什么握手要传序号 {#sequence-numbers}

TCP 传的是无边界字节流，内核靠给**每一个字节编号**来排序、去重和确认。**三次握手的本质，是通信双方各自报出自己的起始编号（ISN）并请对方确认——原本两来两回 4 步，内核顺手把中间两步拼成了一个报文，所以变成 3 次。**

1. **两个方向各用一套独立的起始编号**
   - **各编各的号，互不干扰**：客户端发出的字节从客户端 ISN 往后编，服务端发出的从服务端 ISN 往后编。
   - **起点绝不能从 0 开始，必须让外人难以预测**：如果每次建连都从 0 开始，上一条同端口连接里绕路迟到的旧包、或外部猜中序号伪造的包，就可能落进新连接的接收窗口被当成合法数据收下（生成方法见 1.6 节）。

2. **为什么 4 个动作只要 3 个报文**
   - **“告诉对方我的起点” + “确认收到你的起点”**：双向各需 2 步，共 4 步。服务端收到客户端 SYN 时，回复确认（ACK）和报出自己的起点（SYN）全由内核当场完成，不需要等应用程序介入，因此直接合成一个 `SYN+ACK` 发回，省掉一个报文。
   - **SYN 和 FIN 虽不带数据，但各占 1 个序号**：它们本身也要靠确认号保证可靠到达，所以 `seq = x` 的 SYN 对应的确认号是 `ack = x + 1`。

### 1.2 为什么两次握手不行：防止迟到的旧 SYN 骗出空连接 {#why-three}

**两次握手不够的根因在于：服务端只看一个 SYN，根本分不清它是刚发的新请求，还是几秒前绕路滞留的旧包。**

1. **两次握手会踩什么坑**
   - **网络里可能漂着已经作废的旧 SYN**：客户端第一次发的 SYN 堵在路上超时了，于是重发 SYN 建好了连接、做完业务甚至已经断开；过了一会儿，最早那个迷路的旧 SYN 才漂到服务端。
   - **服务端会白白建出空连接**：如果服务端回完 `SYN+ACK` 就直接进入 `ESTABLISHED` 并分配内存资源，它会一直空等数据，而客户端早就忘了这回事，服务端白白占住一份资源。

2. **第三次握手把最终拍板权交回发起方**
   - **对不上号，立刻回 RST 止损**：客户端收到 `SYN+ACK` 后一看确认号——“我根本没在连你”，直接回一个 `RST`，服务端立刻回收这条半成品连接。
   - **对得上号，才回 ACK 正式建连**：这第三个 `ACK` 既证明客户端真的想建连，也顺带确认了服务端的起始序号，两边至此都确认对方收发正常。

### 1.3 socket 调用对应哪一步：握手在 `accept` 之前就做完了 {#calls-and-states}

```cpp
// 服务端
int lfd = socket(AF_INET, SOCK_STREAM, 0);
int on = 1;
setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &on, sizeof on);  // 重启时能马上 bind，见 2.5

sockaddr_in addr{};
addr.sin_family = AF_INET;
addr.sin_port = htons(8080);
addr.sin_addr.s_addr = htonl(INADDR_ANY);
bind(lfd, reinterpret_cast<sockaddr*>(&addr), sizeof addr);
listen(lfd, 128);                    // 从这里开始，握手由内核替你完成

for (;;) {
    int cfd = accept(lfd, nullptr, nullptr);   // 只是从全连接队列里取走一条建好的
    handle(cfd);
}

// 客户端
int fd = socket(AF_INET, SOCK_STREAM, 0);
connect(fd, reinterpret_cast<sockaddr*>(&srv), sizeof srv);  // 发 SYN，收到 SYN+ACK、回完 ACK 才返回
```

1. **服务端调完 `listen`，握手就全归内核**
   - **内核自动回应 SYN**：回 SYN+ACK、收第三个 ACK 都在收包的软中断里完成，不需要你的线程参与。
   - **`accept` 只取走建好的连接**：它不发报文，只从队列里取一条，配上新的 fd，`lfd` 继续监听。程序一直不调 `accept`，`connect` 也照样成功，直到队列排满（1.4 节）。

2. **客户端的 `connect` 大约花 1 个往返时间（RTT）**
   - **发出 SYN 后一直阻塞**：收到 SYN+ACK、回出 ACK 才返回。

下图是一条连接的完整时间线，两侧是各自的状态和当时的调用：

<svg viewBox="0 0 760 640" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="一条 TCP 连接的时间线：客户端 connect 发 SYN 进入 SYN_SENT，服务端回 SYN+ACK 进入 SYN_RCVD，客户端回 ACK 后两边 ESTABLISHED；客户端先 close 发 FIN 进入 FIN_WAIT_1，服务端回 ACK 进入 CLOSE_WAIT，客户端进入 FIN_WAIT_2；服务端 close 发 FIN 进入 LAST_ACK，客户端回 ACK 进入 TIME_WAIT，等 60 秒后关闭" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="tc0ttl" x="250" y="34" text-anchor="middle">客户端</text>
  <text class="tc0ttl" x="510" y="34" text-anchor="middle">服务端</text>
  <path class="tc0ax" d="M250,46 L250,590"/>
  <path class="tc0ax" d="M510,46 L510,550"/>
  <text class="tc0st" x="522" y="72">LISTEN</text>
  <text class="tc0mut" x="522" y="90">listen() 之后，等别人来连</text>
  <text class="tc0st" x="238" y="106" text-anchor="end">SYN_SENT</text>
  <text class="tc0mut" x="238" y="124" text-anchor="end">connect()：发 SYN，阻塞</text>
  <path class="tc0h" d="M250,112 L508,146" marker-end="url(#tc0mh)"/>
  <text class="tc0lab" transform="translate(380,129) rotate(7.45)" y="-6" text-anchor="middle">SYN  seq = x</text>
  <text class="tc0st" x="522" y="150">SYN_RCVD</text>
  <text class="tc0mut" x="522" y="168">放进半连接队列</text>
  <path class="tc0h" d="M510,156 L252,190" marker-end="url(#tc0mh)"/>
  <text class="tc0lab" transform="translate(380,173) rotate(-7.45)" y="-6" text-anchor="middle">SYN+ACK  seq = y, ack = x+1</text>
  <text class="tc0st" x="238" y="194" text-anchor="end">ESTABLISHED</text>
  <text class="tc0mut" x="238" y="212" text-anchor="end">connect() 返回</text>
  <path class="tc0h" d="M250,200 L508,234" marker-end="url(#tc0mh)"/>
  <text class="tc0lab" transform="translate(380,217) rotate(7.45)" y="-6" text-anchor="middle">ACK  ack = y+1</text>
  <text class="tc0st" x="522" y="238">ESTABLISHED</text>
  <text class="tc0mut" x="522" y="256">移进全连接队列</text>
  <text class="tc0mut" x="522" y="274">accept() 取走它，返回新 fd</text>
  <rect class="tc0band" x="170" y="290" width="420" height="32" rx="6"/>
  <text class="tc0ink" x="380" y="311" text-anchor="middle">两边收发数据</text>
  <text class="tc0st" x="238" y="344" text-anchor="end">FIN_WAIT_1</text>
  <text class="tc0mut" x="238" y="362" text-anchor="end">close()：发 FIN</text>
  <path class="tc0f" d="M250,346 L508,380" marker-end="url(#tc0mf)"/>
  <text class="tc0lab" transform="translate(380,363) rotate(7.45)" y="-6" text-anchor="middle">FIN  seq = u</text>
  <text class="tc0st" x="522" y="384">CLOSE_WAIT</text>
  <text class="tc0mut" x="522" y="402">内核回 ACK；read() 返回 0</text>
  <path class="tc0f" d="M510,390 L252,424" marker-end="url(#tc0mf)"/>
  <text class="tc0lab" transform="translate(380,407) rotate(-7.45)" y="-6" text-anchor="middle">ACK  ack = u+1</text>
  <text class="tc0mut" x="522" y="426">对方若只是半关闭，还能接着发</text>
  <text class="tc0st" x="238" y="428" text-anchor="end">FIN_WAIT_2</text>
  <text class="tc0mut" x="238" y="446" text-anchor="end">只等对方的 FIN</text>
  <text class="tc0st" x="522" y="466">LAST_ACK</text>
  <text class="tc0mut" x="522" y="484">close()：发 FIN</text>
  <path class="tc0f" d="M510,468 L252,502" marker-end="url(#tc0mf)"/>
  <text class="tc0lab" transform="translate(380,485) rotate(-7.45)" y="-6" text-anchor="middle">FIN  seq = v</text>
  <text class="tc0st" x="238" y="506" text-anchor="end">TIME_WAIT</text>
  <text class="tc0mut" x="238" y="524" text-anchor="end">回 ACK，再等 60 s</text>
  <path class="tc0f" d="M250,508 L508,542" marker-end="url(#tc0mf)"/>
  <text class="tc0lab" transform="translate(380,525) rotate(7.45)" y="-6" text-anchor="middle">ACK  ack = v+1</text>
  <text class="tc0st" x="522" y="546">CLOSED</text>
  <path class="tc0tw" d="M250,514 L250,580"/>
  <text class="tc0st" x="238" y="594" text-anchor="end">CLOSED</text>
  <text class="tc0mut" x="20" y="624">蓝线 = 握手，橙线 = 挥手，粗红条 = TIME_WAIT。SYN 和 FIN 各占一个序号，所以确认号是 x+1、u+1。</text>
</svg>

### 1.4 两个队列：半连接队列和全连接队列（backlog） {#backlog}

服务端把握手全权交给内核后，同时可能涌来成千上万个客户端：有的 SYN 已到、还在等第三个 ACK，有的已经走完三次握手正等程序来领走。**内核因此准备了两个排队区，分别放“半成品”和“成品”。**

1. **为什么拆成两个队列，各自放什么**
   - **半连接队列（SYN 队列）放“半成品”**：服务端收到 SYN 并回了 `SYN+ACK`，正等第三个 ACK，此时状态是 `SYN_RCVD`（`ss` 里显示为 `SYN-RECV`）。
   - **全连接队列（accept 队列）放“成品”**：第三个 ACK 到达、握手彻底完成，内核把连接移进这里，等应用程序调 `accept()` 领走。

2. **两个队列有多长**
   - **全连接队列上限为 `min(backlog, net.core.somaxconn)`**：`backlog` 是代码传给 `listen()` 的参数，`somaxconn` 是系统上限（Linux 5.4 起默认 4096，之前为 128）。内核按“超过上限才算满”判断，所以实际能多放 1 条。
   - **半连接队列默认也受这个上限约束**：满了就会触发 SYN cookie（1.5 节）；内核参数 `net.ipv4.tcp_max_syn_backlog` 只有在显式关掉 SYN cookie 后才真正生效。

3. **全连接队列满了会发生什么（最隐蔽的线上坑）**
   - **Linux 默认静默丢包，两边日志都看不出报错**：队列满时，新来的 SYN 和第三个 ACK 都会被丢弃。最诡异的现象是——客户端发完第三个 ACK 自己已经进入 `ESTABLISHED` 准备发请求了，服务端却丢掉了这个 ACK、仍停在 `SYN_RCVD` 并不断重发 `SYN+ACK`；客户端体感只是“连接突然变慢或卡住超时”。如果重发次数耗尽队列依然满，服务端就删掉这条连接，客户端随后发数据才会撞上 `RST`。
   - **想快速失败可设 `net.ipv4.tcp_abort_on_overflow = 1`**：开启后，丢弃第三个 ACK 时服务端会立刻回 `RST` 让客户端收到 `ECONNRESET`（注意它只对第三个 ACK 生效，新来的 SYN 依然静默丢弃）。
   - **怎么确认是不是队列溢出**：看 `nstat` 里的两个计数器——`TcpExtListenOverflows` 只统计全连接队列满导致的丢弃，`TcpExtListenDrops` 还包含内存不足等其他原因（所以后者永远大于等于前者）。

4. **根治办法：查 `accept` 为什么消费慢**
   - **队列满的根因几乎都是程序取连接太慢**：比如主线程阻塞在耗时逻辑上，来不及回 `accept()` 把成品领走。调大 `backlog` 只能扛住瞬间突发，先用 4.1 节的 `ss -lnt` 看 `Recv-Q` 是否长期贴近 `Send-Q`。

### 1.5 SYN 洪泛（SYN flood）与 SYN cookie {#syn-flood}

既然半连接队列容量有限、每个半成品都要占一块内核内存，攻击者就能钻这个空子。**SYN cookie 的本质是“先不记账”：服务端不在内存里建半连接，而是把验证信息算成一个特殊的起始序号发回去，等真客户端回第三个 ACK 时把序号原样带回来再当场验明正身。**

1. **SYN flood 是怎么打瘫服务的**
   - **只发第一个 SYN、故意不回第三个 ACK**：攻击者把源 IP 伪造成一个不存在或不会回 RST 的地址，海量发 SYN。服务端回完 `SYN+ACK` 后收不到下文，默认最多重发 5 次、约 63 s 才释放槽位（队列过半时 Linux 会缩短重发次数）。
   - **半连接队列很快被废条目塞满**：如果没开 SYN cookie，正常用户的 SYN 根本排不进去，服务对外表现为无法建连。

2. **SYN cookie 怎么做到“不记半连接状态”**
   - **默认只在半连接队列满时自动接管**：Linux 默认 `net.ipv4.tcp_syncookies = 1`。触发后内核不再往半连接队列里分配内存，而是把“四元组哈希 + 分钟级时间戳 + MSS 档位”编码进 `SYN+ACK` 的起始序号发出去，发完就忘。
   - **收到第三个 ACK 再当场校验建连**：假源 IP 根本收不到 `SYN+ACK`，不会回第三个 ACK，服务端不留半连接状态；真客户端回的确认号等于“序号 + 1”，内核重算哈希并校验约 2 分钟时间窗，通过了才直接分配内存建连。

3. **无状态的代价：32 位序号装不下全部握手选项**
   - **MSS 被压成 4 个固定档位**：IPv4 下只能向下取 536、1300、1440、1460 四档之一。
   - **窗口扩大与 SACK 依赖时间戳**：没有内存记客户端的选项，只能借时间戳字段带回；如果客户端没开 TCP 时间戳，这两个提速特性就用不了。
   - **第三个 ACK 丢了没人重发**：因为服务端没留状态，不会重发 `SYN+ACK`；客户端先发数据的协议靠数据包顺带补上确认，但服务端先发欢迎语的协议（如 MySQL）就会卡住。

### 1.6 握手报文里带了什么：起始序号和 4 个关键选项 {#handshake-options}

抓以太网上第一个 SYN 包，通常能看到这一行：

```text
Flags [S], seq 1928374650, win 64240, options [mss 1460,sackOK,TS val 3011 ecr 0,nop,wscale 7], length 0
```

握手除了对齐序号，还顺手把整条连接的“基础规格”一次谈定：

1. **3 个报文靠标志位区分**
   - **第一个是 SYN**：`seq` 是客户端的 ISN。
   - **第二个是 SYN+ACK**：`seq` 是服务端的 ISN，`ack` 是客户端的 ISN 加 1。
   - **第三个是 ACK**：`ack` 是服务端的 ISN 加 1；它已经是普通报文，可以携带业务数据。

2. **起始序号（ISN）怎么生成（RFC 6528）**
   - **时钟递增 + 密钥哈希**：RFC 定义的时钟每 4 µs 加 1，Linux 实现更细（每 64 ns 加 1），保证同一个四元组前后两条连接的序号几乎不会撞车；再叠加“四元组 + 本机密钥”的哈希，让外部攻击者猜不到序号。

3. **四个最核心的握手选项（各解决一个痛点）**
   - **`mss 1460`（单包最大载荷）**：告诉对方“我这边一个 TCP 段最多能收 1460 字节”（以太网 MTU 1500 减去 20 B IP 头和 20 B TCP 头）。注意两边是**各自声明上限**，不是协商取同值；开启时间戳时 MSS 仍报 1460，但每个报文实际能装的业务数据会再少 12 B。
   - **`wscale 7`（窗口扩大倍数）**：TCP 首部的窗口字段只有 16 位，最大只能表示 65535 字节，在带宽和往返时间都较大的链路上根本打不满带宽（见 [TCP 与 UDP 3.3 节](/zh/ref/tcp-reliability/#bdp)）；`wscale 7` 表示后续报文里的窗口值都要左移 7 位（乘 128）。
   - **`sackOK`（选择确认）**：声明支持 SACK——以后丢了中间某一段包，接收方能精确报出收到了哪些片段，避免把后面已经收到的也全重发一遍。
   - **`TS val … ecr …`（时间戳）**：既用来精确算往返延迟 RTT，也用来识别绕路回来的旧报文（PAWS，2.5 节端口复用全靠它保安全）。

4. **为什么必须在握手时谈定**
   - **窗口扩大、SACK、时间戳都要两边同时声明才生效**：只要任意一方没带，整条连接都禁用该特性，建连后无法中途开启。

### 1.7 握手的 3 个包，分别丢了谁来重发 {#handshake-loss}

判断握手丢包怎么恢复，只看一条规律：**发出去等回应的那一方，手里握着重传定时器。**

1. **第 1 个包（SYN）丢了：只有客户端知道，指数退避等约 2 分钟**
   - **先分清“端口没人听”和“包被丢了”**：如果目标端口没进程监听，对方内核直接回 `RST`，`connect` 约 1 个 RTT 后就报 `ECONNREFUSED`；如果 SYN 被防火墙静默丢掉，客户端收不到任何回音，只能硬等超时后报 `ETIMEDOUT`。
   - **默认超时很长**：客户端从 1 s 开始翻倍重发，`net.ipv4.tcp_syn_retries` 默认重发 6 次，总计等 **127 s**（Linux 6.5 起会先额外做 4 次间隔 1 s 的线性重试，总计 **131 s**）。想早点放弃，就改用非阻塞 `connect` 自己控超时（见 [socket 编程 4.3 节](/zh/ref/socket-programming/#nonblocking)）。

   $$
   1 + 2 + 4 + 8 + 16 + 32 + 64 = 127\ \text{s}
   $$

2. **第 2 个包（SYN+ACK）丢了：两边各自以为对方没收到，一起重发**
   - **客户端**等不到回复，以为自己的 SYN 丢了，按上面的节奏重发 SYN。
   - **服务端**等不到第三个 ACK，按 `net.ipv4.tcp_synack_retries`（默认 5 次，共 **63 s**）重发 `SYN+ACK`。

3. **第 3 个包（ACK）丢了：两端状态短暂分裂，靠后续数据或服务端重发补齐**
   - **状态分裂**：客户端发完 ACK 就进入了 `ESTABLISHED`，服务端却还停在 `SYN_RCVD`（连接还没进全连接队列，`accept` 拿不到）。
   - **客户端先发数据的协议（如 HTTP）无感自愈**：客户端紧接着发出的第一个数据包本身也带着正确的确认号，服务端收到立刻顺带完成建连。
   - **服务端先说话的协议（如 MySQL、SMTP）只能等重发**：客户端连上后静等欢迎语，必须等服务端超时重发 `SYN+ACK` 再引出新的 ACK；如果连重发也全丢了，服务端删掉半连接，客户端之后再写只会撞上 `RST`。

### 1.8 握手能不能少等 1 个 RTT：TCP Fast Open {#tcp-fast-open}

正常三次握手必须先空跑 1 个 RTT，第 3 个报文才能带业务请求。**TCP Fast Open（TFO，RFC 7413）的核心是用一张“免检 cookie”证明客户端不是伪造的，让第 1 个 SYN 就能直接带数据并立刻交给应用处理。**

1. **为什么普通 SYN 不能直接带数据给程序**
   - 就算语法上允许在普通 SYN 里塞数据，服务端也不能马上交给业务——因为还没完成三次握手，它可能是伪造源 IP 或绕路迟到的旧 SYN，内核只能把数据扣到第 3 个 ACK 到达，依然白等 1 个 RTT。

2. **TFO 靠“首连领 cookie，后续免检”省下 1 个 RTT**
   - **第一次连接**：照常走完三次握手，服务端顺手用本机密钥和客户端 IP 算出一张 cookie，塞在 `SYN+ACK` 里发给客户端存下来。
   - **后续连接**：客户端在第一个 SYN 里同时带上这张 cookie 和业务请求；服务端校验通过即确认非伪造，不等第三个 ACK 就立刻把请求交给应用程序，直接省掉 1 个 RTT。

3. **两个限制决定了它不能无脑开**
   - **请求可能被重复执行**：如果带数据的 SYN 发生重传或网络复制，服务端可能把同一份数据递给程序两次，因此**只适合幂等请求**（重复执行结果不变）。
   - **需要内核、程序和中间网络三方配合**：Linux 通过 `net.ipv4.tcp_fastopen` 位掩码控制（1 开客户端且为默认值，2 开服务端，3 两边全开）；程序侧客户端需用 `sendto(..., MSG_FASTOPEN, ...)` 或 `TCP_FASTOPEN_CONNECT` 选项，服务端在监听 socket 上设 `TCP_FASTOPEN`；且公网部分老旧防火墙会丢弃带数据的 SYN，触发超时回退反而更慢。

## 2. 关闭连接：四次挥手

### 2.1 FIN：为什么握手 3 次，挥手通常要 4 次 {#fin}

**根本差别在于控制权：握手时 ACK 和 SYN 全由内核决定，可以拼成 1 个包；挥手时回 ACK 归内核自己管、发自己的 FIN 却要等应用程序调 `close`，两件事节奏不同步，所以通常拆成 4 次。**

1. **TCP 是两条反向独立的字节流，关闭必须各关各的**
   - **发 FIN 只代表“我不再发了”**：调用 `close` 时，内核会先把发送缓冲里剩下的字节发完，再补一个 FIN。对方读空剩下的数据后，`read()` 返回 0（EOF），知道你这边说完了。
   - **协议上反方向仍然开着**：对方若只是 `shutdown(SHUT_WR)` 半关闭，你还能继续发数据，直到你也调 `close`；若对方已经调用 `close`，本端没有程序再读，你再发数据会立刻收到 RST（见 3.2 节）。双向各一个 FIN、各一个 ACK，就是四次挥手。
   - **什么时候会变成三次挥手**：如果被动方在收到 FIN 后很快调用 `close`（恰好赶在 Linux 延迟确认的几十毫秒窗口内），内核就能把 ACK 和 FIN 合并成一个 `[F.]` 发出（4.2 节抓包就会看到这种情况）。

2. **先关的一方和后关的一方，走的是两条不同的收尾路**
   - **主动先关方最后必须进 `TIME_WAIT`**：`FIN_WAIT_1`（等对方 ACK）→ `FIN_WAIT_2`（等对方 FIN）→ `TIME_WAIT`（等 60 s）→ `CLOSED`。
   - **被动后关方直接关闭，不经过 `TIME_WAIT`**：`CLOSE_WAIT`（等自己程序 `close`）→ `LAST_ACK`（等最后一个 ACK）→ `CLOSED`。

### 2.2 半关闭（half-close）：`shutdown` 和 `close` 到底差在哪 {#half-close}

有时候你想表达“请求发完了，但我还要等你的回复”，就不能直接 `close`——这时要用 `shutdown`。

1. **`shutdown` 关的是连接方向，`close` 关的是句柄 fd**
   - **`shutdown(fd, SHUT_WR)` 只关闭写方向**：内核把缓冲里的数据发完后发 FIN，但 fd 依然可以继续 `recv()` 收对方回包。注意它不释放 fd，收完后仍必须调 `close(fd)`。

   ```cpp
   write_all(fd, req.data(), req.size());  // 循环 send，直到全部交给内核
   shutdown(fd, SHUT_WR);                   // 数据发完后发 FIN；fd 还能读

   std::string reply;
   char buf[4096];
   ssize_t r;
   while ((r = recv(fd, buf, sizeof buf, 0)) > 0)   // 读到 0：对方也发完了
       reply.append(buf, r);
   close(fd);                               // shutdown 不释放 fd，最后还得 close
   ```

2. **多个 fd 指向同一连接时（`fork` / `dup`），两者行为完全不同**
   - **`close` 只把引用计数减 1**：只有最后一个引用关闭时内核才发 FIN。这就是为什么多进程服务器里父进程漏写 `close(cfd)` 时，子进程关完，客户端依然等不到 FIN（共享细节见 [进程、线程和 fork](/zh/ref/process-thread-fork/)）。
   - **`shutdown` 直接作用于底层连接**：不管还有几个 fd 指向它，立刻切掉对应方向，其他进程手里的 fd 也立刻不能再写。

### 2.3 CLOSE_WAIT：对方已经关了，你的程序还没 `close` {#close-wait}

线上排障先分清这两个状态：**`CLOSE_WAIT` 成堆，查自己的代码；`TIME_WAIT` 成堆，多半正常，只是短连接多。**

1. **为什么 `CLOSE_WAIT` 会越积越多、不会自己消失**
   - **内核不知道你的程序还要不要继续写**：收到对方 FIN 后内核自己负责回 ACK 进入 `CLOSE_WAIT`，之后只能等业务代码调 `close`。因此 **`CLOSE_WAIT` 没有自带超时**——除非收到 RST、触发 keepalive 判定失联、或进程退出，否则它会一直挂着。
   - **绝大多数情况是代码漏了 `close`**：常见于 `read` 返回 0（EOF）或某个异常处理分支忘了关闭 fd（线程卡死或连接堆积在队列里未 `accept` 也可能出现）。泄漏到进程 fd 耗尽后，`accept` 会开始报 `EMFILE`，整个服务再也接不进新连接（在 epoll 服务里通常在 `recv == 0` 分支关闭，见 [epoll 3.3 节](/zh/ref/epoll-internals/#lt-et) 的 `drain()`）。

   ```cpp
   ssize_t r = recv(fd, buf, sizeof buf, 0);
   if (r == 0) {
       // 对端发了 FIN。漏了这一行，这条连接就一直停在 CLOSE_WAIT
       close(fd);
   }
   ```

2. **这时主动关闭的那一端（`FIN_WAIT_2`）会等多久**
   - **对方如果是调 `close` 关闭的**：对方已经没人读这条连接了，Linux 等过 `net.ipv4.tcp_fin_timeout`（默认 60 s）就会主动释放它；无论超时前后，你再往这条连接发数据都会收到 RST。
   - **对方如果是调 `shutdown(SHUT_WR)` 半关的**：对方程序还在拿着 fd 等你的回复，这个 60 s 超时不生效，会一直等下去。

### 2.4 TIME_WAIT：为什么先关的一方必须等 60 s {#time-wait}

**TIME_WAIT 不是“连接没关干净”的 bug，而是先关方替已关闭连接站最后一班岗：既要兜底重发可能丢失的最后一个 ACK，又要挡住网络里绕路迟到的旧包。**

1. **等待 2MSL 的两个直接原因**
   - **兜底重发最后一个 ACK**：主动方发完最后一个 ACK 就删掉连接的话，万一这个 ACK 丢在路上，被动方（卡在 `LAST_ACK`）超时重发 FIN 时，主动方内核因为已经忘了这条连接，只能回 `RST`，让被动方误以为连接异常断开。留在 `TIME_WAIT` 里就能再补发一次 ACK。
   - **挡住迟到的旧报文污染新连接**：如果刚关完立刻在同一个四元组（相同源/目的 IP 和端口）上重开一条新连接，上一条连接里在路由器里绕路迟到的旧数据包，可能会恰好落进新连接的接收窗口里把数据搞乱。等够 2MSL，旧连接残留在网络里的包就全自然过期了。

2. **2MSL 与 Linux 的 60 s 固定值**
   - **为什么是 2 倍 MSL**：MSL（Maximum Segment Lifetime）是一个报文在网络里能活的最长时间；最后发出去的 ACK 最多在路上跑 1 个 MSL，对方重发的 FIN 最多再跑 1 个 MSL，一去一回就是 2MSL。
   - **Linux 把它写死成了 60 s**：RFC 9293 定义的 2MSL 是 4 分钟，但 Linux 内核将常量 `TCP_TIMEWAIT_LEN` 硬编码为 60 s，**没有任何 sysctl 参数能改它**（很多人误以为 `tcp_fin_timeout` 改的是 `TIME_WAIT`，其实它只管 `FIN_WAIT_2`）。

3. **谁先关，谁扛 `TIME_WAIT`**
   - **跟客户端还是服务端无关**：比如 HTTP 服务端回完响应就主动断开短连接，`TIME_WAIT` 就会堆在服务端。
   - **单个 `TIME_WAIT` 几乎不占内存**：内核只留一个很小的精简结构，也不占进程 fd。

### 2.5 TIME_WAIT 太多：真正麻烦的是端口用完和重启 `bind` 失败 {#time-wait-overload}

`TIME_WAIT` 本身便宜，但它会**霸占着这个四元组 60 s**，引发两个经典线上问题：

1. **客户端端口耗尽，`connect` 报 `EADDRNOTAVAIL`**
   - 当客户端高频向**同一个目标 IP:端口**建短连接并主动先关时，四元组里能变的只有本地临时端口。
   - Linux 默认临时端口范围是 `32768–60999`（`net.ipv4.ip_local_port_range`），共 28232 个；每个占 60 s，意味着新建速率存在硬上限：

   $$
   \text{每秒新建连接上限} \approx \frac{\text{临时端口个数}}{\text{TIME\_WAIT 时长}} = \frac{28232}{60\ \text{s}} \approx 470\ \text{个/s}
   $$

2. **客户端端口不够时，按这个优先级解决**
   - **首选：把短连接改成长连接复用**（HTTP keep-alive、连接池）——从根源上不再频繁建关。
   - **其次：扩大或转移占用**——调宽本地端口范围、给客户端加源 IP，或者把先关动作移到服务端。
   - **最后再考虑 `net.ipv4.tcp_tw_reuse = 1`**：允许 `connect` 提前复用停留约 1 s 以上的 `TIME_WAIT` 四元组，靠双方开启 TCP 时间戳（PAWS）剔除迟到旧包（注意 Linux 4.19 起默认值为 2，仅对回环地址生效）。
   - **别再搜 `tcp_tw_recycle`**：它在 NAT 环境下会误杀同一公网 IP 下其他用户的正常连接，早在 Linux 4.12 就已被彻底删除。

3. **服务端重启失败，`bind` 报 `EADDRINUSE`**
   - **原因**：老进程退出时先关掉了一批连接，这些连接停在 `TIME_WAIT` 上还占着监听端口，新进程立刻重启 `bind` 就会撞车。
   - **解法**：在 `bind` 前设 **`SO_REUSEADDR`**（1.3 节代码已加上），只要没有别的 socket 正在 `LISTEN` 这个端口（若旧监听尚未退出，旧 socket 也需同样设过它）就能立刻绑定成功。
   - **别把两个参数搞混**：`SO_REUSEADDR` 管**服务端 `bind`**，`tcp_tw_reuse` 管**客户端 `connect`**，各管各的。

## 3. 全部状态和 RST

### 3.1 状态图：11 个状态，两条主路 {#state-diagram}

每条线上写的是“收到什么、发出什么”，程序的调用只有 `listen`、`connect`、`close`（或 `shutdown`）：

<svg viewBox="0 0 760 650" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="TCP 状态图：主动方 CLOSED 经 connect 到 SYN_SENT，收 SYN+ACK 到 ESTABLISHED，close 后经 FIN_WAIT_1、FIN_WAIT_2 到 TIME_WAIT，等 60 秒回到 CLOSED；被动方 CLOSED 经 listen 到 LISTEN，收 SYN 到 SYN_RCVD，收 ACK 到 ESTABLISHED，收 FIN 到 CLOSE_WAIT，close 后到 LAST_ACK，收 ACK 回到 CLOSED；两边同时 close 时经 CLOSING 到 TIME_WAIT" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="tc1ttl" x="20" y="30">TCP 状态图</text>
  <path class="tc1p" d="M318,50 L200,50 L200,113" marker-end="url(#tc1mp)"/>
  <text class="tc1lp" x="208" y="88">listen()</text>
  <path class="tc1a" d="M442,50 L600,50 L600,113" marker-end="url(#tc1ma)"/>
  <text class="tc1la" x="608" y="82">connect()</text>
  <text class="tc1la" x="608" y="98">发 SYN</text>
  <path class="tc1p" d="M200,145 L200,203" marker-end="url(#tc1mp)"/>
  <text class="tc1lp" x="208" y="172">收 SYN</text>
  <text class="tc1lp" x="208" y="188">回 SYN+ACK</text>
  <path class="tc1a" d="M600,145 L600,300 L452,300" marker-end="url(#tc1ma)"/>
  <text class="tc1la" x="608" y="212">收 SYN+ACK</text>
  <text class="tc1la" x="608" y="228">回 ACK</text>
  <path class="tc1p" d="M200,235 L200,300 L308,300" marker-end="url(#tc1mp)"/>
  <text class="tc1lp" x="208" y="268">收 ACK</text>
  <path class="tc1a" d="M340,315 L340,345 L160,345 L160,373" marker-end="url(#tc1ma)"/>
  <text class="tc1la" x="172" y="338">close()：发 FIN</text>
  <path class="tc1p" d="M420,315 L420,345 L600,345 L600,373" marker-end="url(#tc1mp)"/>
  <text class="tc1lp" x="432" y="338">收 FIN，回 ACK</text>
  <path class="tc1a" d="M160,405 L160,463" marker-end="url(#tc1ma)"/>
  <text class="tc1la" x="168" y="438">收 ACK</text>
  <path class="tc1s" d="M222,390 L380,390 L380,463" marker-end="url(#tc1ms)"/>
  <text class="tc1ls" x="388" y="420">两边同时 close：</text>
  <text class="tc1ls" x="388" y="436">收 FIN，回 ACK</text>
  <path class="tc1p" d="M600,405 L600,463" marker-end="url(#tc1mp)"/>
  <text class="tc1lp" x="608" y="438">close()：发 FIN</text>
  <path class="tc1a" d="M160,495 L160,548" marker-end="url(#tc1ma)"/>
  <text class="tc1la" x="152" y="525" text-anchor="end">收 FIN，回 ACK</text>
  <path class="tc1s" d="M380,495 L380,530 L200,530 L200,548" marker-end="url(#tc1ms)"/>
  <text class="tc1ls" x="290" y="524">收 ACK</text>
  <path class="tc1p" d="M600,495 L600,548" marker-end="url(#tc1mp)"/>
  <text class="tc1lp" x="608" y="525">收 ACK</text>
  <path class="tc1a" d="M222,565 L536,565" marker-end="url(#tc1ma)"/>
  <text class="tc1la" x="238" y="558">等 2MSL（Linux 上固定 60 s）</text>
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
  <text class="tc1mut" x="20" y="612">橙色实线 = 主动的一方（先 connect、先 close）；绿色虚线 = 被动的一方（listen、后 close）；</text>
  <text class="tc1mut" x="20" y="630">灰线 = 两边同时 close。红底的两个状态，是最常在 ss 里成堆出现的。</text>
</svg>

1. **主路有两条，另有一条少见的岔路**
   - **橙线和绿线分别是主动方和被动方**：建立和关闭要分开看，主动 `connect` 的一方也可以后 `close`。
   - **灰线是两边同时 `close`**：没等到 ACK 就先收到对方的 FIN，于是进入 CLOSING，之后两边都进 TIME_WAIT。

2. **图上省略了几条边**
   - **FIN_WAIT_1 可以直接进 TIME_WAIT**：对方把 ACK 和 FIN 合成一个报文时，不经过 FIN_WAIT_2。
   - **超时和有效的 RST 会提前结束连接**：比如 SYN_SENT 重发用完后回到 CLOSED。

3. **有些状态可以一直停着**
   - **CLOSE_WAIT 要等本端程序 `close`**：半关后的 FIN_WAIT_2 等对方程序，空闲的 ESTABLISHED 默认也没有期限。

### 3.2 RST（reset）：不走挥手，直接扯断连接 {#rst}

如果说四次挥手是“双方说好再挂断”，**RST 就是直接拔线作废**——内核核对序号合法后当场删除连接，不发 FIN，也没有 `TIME_WAIT`。线上见到 `ECONNREFUSED`、`ECONNRESET` 或 `EPIPE`，背后几乎都是它：

| 常见触发场景 | 谁发 RST | 应用程序看到的现象 |
|---|---|---|
| `connect` 了一个没人监听的端口 | 对方内核 | `connect` 立刻失败，报 `ECONNREFUSED` |
| 本端接收缓冲区里还有未读数据就强行 `close` | 本端内核（用 RST 代替 FIN） | 对方读完已到的数据后，`read` 报 `ECONNRESET` 而不是返回 0 |
| 对方已 `close` 且 FIN 已到，本端还往里写 | 对方内核（收到新数据后） | `read` 返回 0（EOF）；第一次写通常成功（只进了本机缓冲），RST 回来后再写返回 `EPIPE` 并触发 `SIGPIPE` |
| 对方未发 FIN 就丢了连接（如断电重启），本端还往里写 | 对方内核（收到新数据后） | 第一次写通常成功；RST 到达后，下一次读或写报 `ECONNRESET`，再继续写才是 `EPIPE` + `SIGPIPE` |
| 设了 `SO_LINGER {1, 0}` 后 `close` | 本端内核 | 对方报 `ECONNRESET`；本端丢弃未发完数据并跳过 `TIME_WAIT` |

1. **为什么对端关了之后，第一次 `write` 往往还成功，第二次才 `SIGPIPE`？**
   - **因为 `write` 只拷进本机发送缓冲就返回**：此时包还没到对端，自然不报错；等数据发过去撞上已关闭的对端，对方内核回一个 RST，你**再写第二次**内核才会返回 `EPIPE` 并向当前进程发 `SIGPIPE`（默认动作是直接杀掉进程）。
   - **服务端的标配防线**：启动时调 `signal(SIGPIPE, SIG_IGN)`，或每次发送用 `send(..., MSG_NOSIGNAL)`，把断连降级为普通返回错误。
   - **先收到 FIN 后 `read` 的平台差异**：在 Linux 上，只要 FIN 已经先到，`read` 依然返回 0（EOF），哪怕后面又来了 RST 也不改；但部分其他系统会让 `read` 改报 `ECONNRESET`，跨平台代码两种都应处理。

2. **见到 `Connection reset by peer`（`ECONNRESET`）先查两件事**
   - **对方没把数据读完就 `close`**：说明你发过去的数据还没处理完，对方进程就异常关闭或提前断开了。
   - **对方主机或中间设备主动回了 RST**：比如对方主机断电重启过，或者中间设备清掉空闲会话后主动回了 RST（如果只是静默丢包，看到的是超时）。

3. **`SO_LINGER {1, 0}` 只用于主动作废出错的连接**
   - 它只用于**主动作废已经出错的异常连接**，发 RST 立刻清理并丢掉发送缓冲区残余数据；**绝不要拿它来“消除 `TIME_WAIT`”**，那样会直接失去 2.4 节讲的 ACK 兜底和旧包隔离保护。

   ```cpp
   linger lg{1, 0};   // l_onoff = 1，l_linger = 0
   setsockopt(fd, SOL_SOCKET, SO_LINGER, &lg, sizeof lg);
   close(fd);         // 发 RST，发送缓冲区里没发完的数据也一起丢掉
   ```

## 4. 亲眼看到状态与抓包

### 4.1 `ss`：一眼看清连接状态和两个队列 {#ss}

```bash
ss -tan                              # 所有 TCP 连接和它们的状态
ss -tan state time-wait | wc -l      # 数一数 TIME_WAIT（多一行表头）
sudo ss -tanp state close-wait       # 谁的 CLOSE_WAIT：最后一列是进程名和 pid
ss -s                                # 各个状态的总数
ss -lnt                              # 只看监听 socket
nstat -az TcpExtListenOverflows TcpExtListenDrops   # 监听队列的丢弃计数，含义见 1.4
```

`ss -lnt` 看 1.3 节那个服务端，输出是：

```text
State   Recv-Q  Send-Q   Local Address:Port   Peer Address:Port
LISTEN  0       128            0.0.0.0:8080        0.0.0.0:*
```

1. **监听 socket 上，两列是连接数**
   - **`Recv-Q` 是正在等 `accept` 的连接数**：`Send-Q` 是全连接队列的上限，也就是 `min(backlog, somaxconn)`。
   - **`Recv-Q` 长期贴着 `Send-Q`，就是 `accept` 跟不上了**：再看 `TcpExtListenOverflows` 有没有增长，确认是否已经在丢。

2. **普通连接上，两列是字节数**
   - **`Recv-Q` 是程序还没读走的数据**：一直很大，说明本端程序读得慢。
   - **`Send-Q` 是对方还没确认的数据**：已发出和还没发出的都算。一直很大，说明对方读得慢或者网络慢。这两块缓冲区在 [IO 地图](/maps/io-map.zh.html#recv)里是协议栈上面那个“socket 缓冲区”框。

### 4.2 tcpdump：看握手和挥手的报文 {#tcpdump}

在本机监听、连接、断开，同时抓回环网卡上的包：

```bash
sudo tcpdump -i lo -nn 'tcp port 8080'   # 一个终端抓包
nc -l 8080                               # 另一个终端：监听
nc 127.0.0.1 8080                        # 第三个终端：连上去，再按 Ctrl+C 断开
```

输出大致如下，后面的字段省掉了：

```text
127.0.0.1.52344 > 127.0.0.1.8080: Flags [S],  seq 1928374650, ...
127.0.0.1.8080 > 127.0.0.1.52344: Flags [S.], seq 3141592653, ack 1928374651, ...
127.0.0.1.52344 > 127.0.0.1.8080: Flags [.],  ack 1, ...
127.0.0.1.52344 > 127.0.0.1.8080: Flags [F.], seq 1, ack 1, ...
127.0.0.1.8080 > 127.0.0.1.52344: Flags [F.], seq 1, ack 2, ...
127.0.0.1.52344 > 127.0.0.1.8080: Flags [.],  ack 2, ...
```

1. **先认标志位和序号**
   - **`Flags` 里每个字符是一个标志**：`S` 是 SYN，`.` 是 ACK，`F` 是 FIN，`R` 是 RST，`P` 是 PSH（通常带了数据）。
   - **带 SYN 的两行是绝对序号，之后是相对序号**：tcpdump 默认减去各方向的 ISN，所以会看到 `ack 1`、`ack 2`；加 `-S` 可以一直显示绝对值。

2. **再对照握手和挥手**
   - **前 3 行是握手，后 3 行是挥手**：`nc -l` 读到 EOF 就退出，ACK 和 FIN 合成了一个 `[F.]`（2.1 节）。被动方关得慢一点，就会分成两个报文。
   - **先断开的客户端停在 TIME_WAIT**：马上运行 `ss -tan | grep 8080` 就能看到，一分钟后消失。

报文从网卡经协议栈进 socket 缓冲区的那条路，见 [C++ 与 Linux 总图](/zh/ref/cpp-linux/#net)。
