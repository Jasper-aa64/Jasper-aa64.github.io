---
title: "TCP：三次握手、四次挥手和 TIME_WAIT"
date: 2026-11-02
lastmod: 2026-12-24
slug: "tcp-states"
description: "一条 TCP 连接从建立到关闭要经过 11 个状态。握手为什么是 3 次，listen、connect、accept 各对应哪一步，半连接队列和全连接队列满了会怎样，SYN cookie 和握手选项，3 个报文各自丢了谁来重发，TCP Fast Open 省了什么；挥手为什么通常是 4 次，CLOSE_WAIT 为什么几乎总是漏了 close，TIME_WAIT 为什么等 60 s、太多了怎么办，RST 什么时候出现，以及怎么用 ss 和 tcpdump 看到这些状态。"
summary: "握手让两个方向各对一次序列号，第三个报文让发起方能拒绝迟到的旧 SYN；accept 不参与握手，只取走建好的连接。挥手时 ACK 归内核管，FIN 要等程序 close，所以通常是 4 个报文。CLOSE_WAIT 成堆出现，多半是程序漏了 close；TIME_WAIT 是先关的一方在收尾，Linux 固定等 60 s，太多时首选复用连接。"
toc: true
math: true
group: cpplinux
topic: net
weight: 118
aliases: ["/posts/tcp-states/"]
---

`ss` 里成堆的 `TIME-WAIT` 或 `CLOSE-WAIT`，日志里的 `Connection reset by peer`，都是 TCP 连接状态留下的痕迹。连接的每一步由报文、计时器或程序调用推动；弄清每个状态在等什么，就知道该查哪里。

## 1. 建立连接：三次握手

### 1.1 序列号（sequence number）：两个方向各有一个起点 {#sequence-numbers}

TCP 传的是无边界字节流，靠给每个字节编号来排序、去重和确认。**三次握手的本质，是两个方向各自对齐起始编号，顺手把中间两步合并成了一个报文**。

1. **握手要对齐两个独立的起始编号**
   - **两个方向各编各的号**：客户端发出的字节从客户端的初始序列号（ISN，initial sequence number）往后编，服务端发出的从服务端的 ISN 往后编，互不干扰。
   - **起点不能从 0 开始，必须难以预测**：防止上一条同端口连接滞留在网络里的迟到报文、或外部伪造的报文，恰好落进新连接的接收窗口被误收（生成方式见 1.6 节）。

2. **4 个步骤合并成 3 个报文**
   - **每个起点都要“告知”再“确认”**：两个方向原本需要 4 次交互；因为服务端确认客户端起点、同时报出自己的起点都不需要等程序，内核可以当场放进同一个 SYN+ACK 发出，于是只剩 3 个报文。
   - **SYN 和 FIN 各占 1 个序号**：虽然它们不携带应用数据，但本身也要可靠送达并被确认，所以 `seq = x` 的 SYN 对应确认号 `ack = x + 1`。

### 1.2 为什么不能两次：网络里还漂着旧的 SYN {#why-three}

**两次握手不够，因为服务端自己分不清刚收到的 SYN 是新请求，还是网络里绕路迟到的旧包**。

1. **如果两次就算建好，迟到的旧 SYN 会骗出空连接**
   - **旧 SYN 可能绕路很久才到达**：客户端早先发出的 SYN 超时后重发，新连接早已建好、用完甚至关掉，最早那个滞留的 SYN 此时才漂到服务端。
   - **服务端会白白分配并占住资源**：若回完 SYN+ACK 就直接进入 ESTABLISHED，服务端只能空等数据，而客户端根本不知道存在这条连接。

2. **第三个报文把最终确认权交回发起方**
   - **确认号对不上就回 RST 止损**：客户端收到 SYN+ACK 后，核对它确认的是不是自己正在连的那个 SYN；不是，就回 RST 让服务端扔掉这条半成品连接。
   - **确认号对得上才回 ACK 建连**：第三个报文同时确认了服务端的起始编号，服务端收到后连接才正式建立。

### 1.3 socket 调用对应哪一步：握手在 accept 之前就完成了 {#calls-and-states}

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
  <text class="tc0mut" x="522" y="426">这段时间还能接着发数据</text>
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

1. **两个队列分别存放半成品和成品**
   - **半连接队列（SYN 队列）存放 SYN_RCVD 的连接**：服务端回了 SYN+ACK，还在等第三个报文；`ss` 里显示成 `SYN-RECV`。
   - **全连接队列（accept 队列）存放握手完成的连接**：第三个报文到达后移进来，等 `accept` 取走。

2. **两个队列默认共用一个上限**
   - **全连接队列的上限是 `min(backlog, net.core.somaxconn)`**：`somaxconn` 从 5.4 内核起默认 4096，之前是 128。内核判断的是“超过上限才算满”，所以实际能多排 1 条。
   - **半连接队列默认也用这个上限**：到了上限就改发 SYN cookie（1.5 节）。`net.ipv4.tcp_max_syn_backlog` 只在关掉 SYN cookie 后才起作用。

3. **全连接队列满了，Linux 默认静默丢包**
   - **新来的 SYN 和第三个 ACK 都会被丢掉**：客户端可能已经 ESTABLISHED，服务端却还停在 SYN_RCVD，只能重发 SYN+ACK，等队列有空位。
   - **客户端只看到变慢或超时**：两边日志里都没有错误。重发用完仍没空位，服务端就删掉连接，客户端再发数据会收到 RST。
   - **`net.ipv4.tcp_abort_on_overflow = 1` 会改成回 RST**：只对第三个 ACK 有效，客户端随后得到 `ECONNRESET`；新 SYN 仍然静默丢掉。
   - **两个计数器的范围不同**：`TcpExtListenOverflows` 只算全连接队列满造成的丢弃；`TcpExtListenDrops` 还包括内存不足等原因，不会比前者小。

4. **队列满本质上是 `accept` 消费跟不上**
   - **先查程序为什么取连接慢**：通常是事件循环或处理线程卡住，没及时调 `accept` 把建好的连接取走。
   - **调大 backlog 只能缓冲突发、治不了根因**：用 4.1 节的 `ss -lnt` 观察队列是否长期打满，再配合 `TcpExtListenOverflows` 确认是否已在丢包。

### 1.5 SYN 洪泛（SYN flood）：用假 SYN 塞满半连接队列 {#syn-flood}

**SYN cookie 的本质是服务端不记状态：把半连接信息编进自己挑的起始序号，等真客户端回第三个 ACK 时原样带回来校验**。

1. **攻击者只发 SYN、不回第三个报文，把半连接队列占满**
   - **每个假 SYN 都会占坑约 1 分钟**：服务端默认重发 5 次 SYN+ACK、约 63 s 才放弃；攻击者专挑不会回 RST 的伪造地址，让半连接占满队列，挡住正常用户。
   - **队列满后无防护时只能丢弃新连接**：正常用户的 SYN 进不来，服务对外表现为无法建连。

2. **SYN cookie 靠无状态编码绕开半连接队列**
   - **默认只在队列满时启用**：这是 `net.ipv4.tcp_syncookies = 1` 的默认行为——内核不再在队列里留槽位，而是把四元组哈希、分钟级时间计数和 MSS 档位编进 SYN+ACK 的起始序号发出去。
   - **收到第三个 ACK 再当场校验建连**：真客户端回的确认号等于“序号加 1”，哈希和时间窗口（约 2 分钟内有效）都通过才建连接；伪造源地址收不到回包，服务端零内存损耗。

3. **代价是序号里装不下全部信息**
   - **MSS 只能取 4 档**：IPv4 是 536、1300、1440、1460，向下取。
   - **窗口扩大和 SACK 要靠时间戳带回**：客户端没开时间戳就用不上了。
   - **第三个 ACK 丢了，服务端不会重发**：客户端先说话时，数据报文能补上确认；服务端先说话的协议就会卡住。

### 1.6 握手报文里带了什么：起始序号和选项 {#handshake-options}

用 tcpdump 抓以太网上的第一个 SYN，会看到：

```text
Flags [S], seq 1928374650, win 64240, options [mss 1460,sackOK,TS val 3011 ecr 0,nop,wscale 7], length 0
```

1. **3 个报文靠标志位区分**
   - **第一个是 SYN**：`seq` 是客户端的 ISN。
   - **第二个是 SYN+ACK**：`seq` 是服务端的 ISN，`ack` 是客户端的 ISN 加 1。
   - **第三个是 ACK**：`ack` 是服务端的 ISN 加 1；它已经是普通报文，可以带数据。

2. **ISN 由时钟加哈希得到（RFC 6528）**
   - **时钟让起点一直往前走**：RFC 的时钟每 4 µs 加 1，Linux 每 64 ns 加 1，同一个四元组前后两条连接的序号很少重叠。
   - **哈希让外人猜不到起点**：输入是四元组和本机密钥，伪造的报文很难落进接收窗口。

3. **每个选项解决一个问题**
   - **`mss 1460` 是我这边一个报文能收的上限**：MTU 1500 减去 IP 和 TCP 首部各 20 字节。两边各报各的，不是协商；带时间戳时每个报文再少 12 字节数据。
   - **`wscale 7` 表示我的窗口值要左移 7 位**：窗口字段只有 16 位，不扩大最多 65535 字节，带宽大、往返长时不够用（见 [TCP 与 UDP 3.3](/zh/ref/tcp-reliability/#bdp)）。
   - **`sackOK` 表示我能处理选择确认（SACK）**：对方收到了哪几段会告诉我，我只补缺的部分。
   - **`TS val … ecr …` 是时间戳**：用来测 RTT，也用来识别旧报文（PAWS，2.5 节会用到）。

4. **能力只能在握手时谈定**
   - **窗口扩大、SACK 和时间戳要两边都带才生效**：一方没带，整条连接都不用，建好以后也改不了。

### 1.7 某个报文丢了：谁先发现，谁来重发 {#handshake-loss}

1. **SYN 丢了，只有客户端能发现**
   - **没人监听和没有回应是两回事**：端口没人监听，对方回 RST，`connect` 立刻报 `ECONNREFUSED`；报文被防火墙静默丢弃，只能等到超时，报 `ETIMEDOUT`。
   - **默认要等 2 分钟左右**：超时从 1 s 开始翻倍，`net.ipv4.tcp_syn_retries` 默认重发 6 次，共 127 s（算式如下）；6.5 内核起先多做 4 次间隔 1 s 的重发，共 131 s。想早点放弃，就用非阻塞 `connect` 自己计时。

   $$
   1 + 2 + 4 + 8 + 16 + 32 + 64 = 127\ \text{s}
   $$

2. **SYN+ACK 丢了，两边都会重发**
   - **客户端以为自己的 SYN 丢了**：它重发 SYN，服务端就再回一次 SYN+ACK。
   - **服务端也在等第三个报文**：`net.ipv4.tcp_synack_retries` 默认重发 5 次，共等 63 s。

3. **第三个 ACK 丢了，通常由后面的报文补上**
   - **两端的看法会暂时不一致**：客户端已经 ESTABLISHED，服务端还在 SYN_RCVD，`accept` 拿不到这条连接。
   - **客户端的下一个报文就能补上确认**：数据报文也带正确的确认号。客户端不说话，就由服务端重发的 SYN+ACK 引出新的 ACK。
   - **服务端先说话的协议更容易卡住**：MySQL、SMTP 的客户端连上后先等欢迎信息。重发的 SYN+ACK 也全丢了，服务端就删掉连接，客户端再发东西只会收到 RST。

### 1.8 SYN 能不能带数据：TCP Fast Open {#tcp-fast-open}

1. **普通的 SYN 带数据也省不了时间**
   - **服务端不能马上把数据交给程序**：这个 SYN 可能是迟到的旧报文，数据要压到第三个报文到达，请求还是多等 1 个 RTT。

2. **TCP Fast Open（TFO，RFC 7413）用 cookie 省掉这 1 个 RTT**
   - **第一次连接领取 cookie**：服务端用密钥和客户端 IP 算出 cookie，放在 SYN+ACK 里。它证明源地址不是伪造的。
   - **以后的 SYN 带上 cookie 和请求**：校验通过，服务端立刻把数据交给程序，不等第三个报文。

3. **代价是请求可能执行两次**
   - **cookie 不能防止重复投递**：带数据的 SYN 被复制或重发后，数据可能交给程序两次，所以只适合重复执行也没关系的请求。

4. **在 Linux 上要内核和程序都打开**
   - **`net.ipv4.tcp_fastopen` 是一组开关位**：1 开客户端（默认），2 开服务端，3 两边都开。
   - **程序也要用对应的接口**：客户端用 `sendto(..., MSG_FASTOPEN, ...)` 或 `TCP_FASTOPEN_CONNECT` 选项，服务端在监听 socket 上设 `TCP_FASTOPEN`。
   - **带数据的 SYN 被中间设备丢掉时会退回普通握手**：客户端要先等一次超时，反而更慢。

## 2. 关闭连接：四次挥手

### 2.1 FIN：只表示“我不再发了” {#fin}

**TCP 是两条方向相反的独立字节流，关闭时各关各的；收到 FIN 后 ACK 由内核立刻回，自己的 FIN 要等程序调 `close` 才发，两件事节奏不同步，所以通常是 4 次挥手**。

1. **两个方向分开关闭**
   - **`close` 会先发完数据再发 FIN**：FIN 的意思是“我这个方向发完了”。对方程序读完剩下的数据，`read` 返回 0（EOF）。
   - **另一个方向这时还开着**：对方可以继续发，直到它也调 `close`。两个方向各一个 FIN、各一个 ACK，就是 4 次挥手。

2. **ACK 归内核管，FIN 归程序管，所以通常合不到一起**
   - **FIN 要等程序调 `close`**：中间可能隔几微秒，也可能隔几分钟，内核不会一直扣着 ACK 等它。握手时 SYN 和 ACK 都由内核决定，才能合成一个。
   - **对方关得快，就只有 3 个报文**：Linux 收到 FIN 后可以把 ACK 延迟几十毫秒，程序在这期间 `close`，ACK 就和 FIN 一起发出。

3. **先发 FIN 的一方和后发的一方走不同的状态**
   - **主动关闭方最后停在 TIME_WAIT**：依次是 FIN_WAIT_1（等 ACK）、FIN_WAIT_2（等对方的 FIN）、TIME_WAIT（等 60 s）。
   - **被动关闭方不经过 TIME_WAIT**：依次是 CLOSE_WAIT（等程序 `close`）、LAST_ACK（等最后的 ACK），然后关闭。

### 2.2 半关闭（half-close）：shutdown 只关一个方向 {#half-close}

1. **`shutdown` 关的是连接的方向，`close` 关的是 fd**
   - **`shutdown(fd, SHUT_WR)` 只结束发送**：缓冲区里的数据发完后发 FIN，fd 还能读。典型用法是客户端发完请求后半关，服务端读到 EOF 再处理并写回结果。
   - **`shutdown` 不释放 fd**：最后仍然要 `close`。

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

2. **多个 fd 指向同一个 socket 时，效果也不同**
   - **`close` 只把引用计数减 1**：`fork` 或 `dup` 之后有多个 fd，全部关掉才会发 FIN。
   - **`shutdown` 直接作用在连接上**：它不看引用计数，别的进程手里的 fd 也不能再写了。
   - **父进程漏了 `close(cfd)`，客户端就等不到 FIN**：子进程关掉以后计数还剩 1。`fork` 之后共享哪些东西，见[进程、线程和 fork](/zh/ref/process-thread-fork/)。

### 2.3 CLOSE_WAIT：对方关了，你还没 close {#close-wait}

**CLOSE_WAIT 多，查自己的代码；TIME_WAIT 多，多半是正常现象**。

1. **CLOSE_WAIT 在等你的程序动手**
   - **这个状态没有自己的超时**：内核不知道程序还要不要写。程序不 `close`，它就一直停着，除非收到 RST、keepalive 判定对方失联，或者进程退出。
   - **成堆出现几乎总是漏了 `close`**：`read` 返回 0 或某个出错分支没有关 fd。泄漏到 fd 用完，`accept` 就报 `EMFILE`，新连接都接不进来。epoll 服务端通常在 `recv` 返回 0 的分支里关，见 [epoll](/zh/ref/epoll-internals/) 的 `drain()`。

   ```cpp
   ssize_t r = recv(fd, buf, sizeof buf, 0);
   if (r == 0) {
       // 对端发了 FIN。漏了这一行，这条连接就一直停在 CLOSE_WAIT
       close(fd);
   }
   ```

2. **对方这时停在 FIN_WAIT_2，等你的 FIN**
   - **对方用的是 `close`，只等一段时间**：没有程序再读这条连接，内核过了 `net.ipv4.tcp_fin_timeout`（默认 60 s）就释放它。你之后再发数据，会收到 RST。
   - **对方用的是 `shutdown(SHUT_WR)`，会一直等**：程序还拿着 fd 等着读，这个超时不生效。

### 2.4 TIME_WAIT：先 close 的一方最后要等 60 s {#time-wait}

**TIME_WAIT 的本质是替已关闭的连接收尾：兜底重发可能丢失的最后一个 ACK，并挡住网络里迟到的旧报文**。

1. **等待是为了替关掉的连接收尾**
   - **最后一个 ACK 可能丢**：对方会重发 FIN，留在 TIME_WAIT 才能再回一次 ACK；状态已经删掉，就只能回 RST。
   - **旧报文可能迟到**：同一个四元组（两边的 IP 和端口）马上又建新连接，旧报文可能被当成新数据收下。

2. **时长按 2MSL 设计，Linux 固定为 60 s**
   - **2MSL 是一去一回的最长时间**：MSL（maximum segment lifetime）是报文在网络里的最长寿命。最后的 ACK 最多走 1 个 MSL，对方重发的 FIN 最多再走 1 个。
   - **Linux 不按 RFC 的 MSL 计算**：RFC 9293 的 2MSL 是 4 分钟，Linux 把 `TCP_TIMEWAIT_LEN` 写死成 60 s，没有 sysctl 能改。`tcp_fin_timeout` 管的是 FIN_WAIT_2，不是它。

3. **谁先关，谁承担 TIME_WAIT**
   - **和谁是客户端无关**：服务端先关短连接，TIME_WAIT 就堆在服务端。
   - **单个 TIME_WAIT 很便宜**：内核只留一个精简结构，不占 fd。

### 2.5 TIME_WAIT 太多：端口用完和 bind 失败 {#time-wait-overload}

TIME_WAIT 的麻烦不在内存，在于它占着四元组。

1. **客户端端口用完，`connect` 报 `EADDRNOTAVAIL`**
   - **每条先关的短连接占住端口 60 s**：连同一个服务端 IP 和端口时，只有本地端口能变。
   - **新建速度因此有上限**：临时端口默认是 32768–60999（`net.ipv4.ip_local_port_range`），共 28232 个：

   $$
   \text{每秒新建连接上限} \approx \frac{\text{临时端口个数}}{\text{TIME\_WAIT 时长}} = \frac{28232}{60\ \text{s}} \approx 470\ \text{个/s}
   $$

2. **端口不够时，先减少新建连接**
   - **首选复用连接**：用 HTTP keep-alive 或连接池，让一条连接跑很多个请求。
   - **其次分散或转移占用**：放宽端口范围、增加源 IP，或者让服务端先关。
   - **最后才考虑 `net.ipv4.tcp_tw_reuse = 1`**：它让 `connect` 复用停留约 1 s 以上的 TIME_WAIT 四元组，靠时间戳（PAWS）挡住旧报文，所以两边都要开时间戳。默认值 2（4.19 内核起）只对本机回环生效。
   - **不要再用 `tcp_tw_recycle`**：它会误丢 NAT 后面的连接，4.12 内核已经删掉。

3. **服务端重启失败，`bind` 报 `EADDRINUSE`**
   - **老连接还占着监听端口**：老进程退出时先关了一批连接，它们停在 TIME_WAIT。
   - **在 `bind` 之前设 `SO_REUSEADDR`**：只要没有别的 socket 正在监听这个端口，就能绑上，1.3 节的代码就是这么做的。
   - **它和 `tcp_tw_reuse` 是两件事**：`SO_REUSEADDR` 解决服务端的 `bind`，`tcp_tw_reuse` 解决客户端的 `connect`。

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

### 3.2 RST（reset）：不走挥手，直接作废 {#rst}

RST 表示“这条连接不存在，或者出错了，立刻作废”。内核核对序号有效后直接删掉连接，没有挥手，也没有 TIME_WAIT。

| 情况 | 谁发 RST | 程序看到什么 |
|---|---|---|
| `connect` 一个没人监听的端口 | 对方内核 | `connect` 立刻失败，`ECONNREFUSED` |
| 接收缓冲区里还有没读的数据，就 `close` | 你这边的内核，用 RST 代替 FIN | 对方读完已收到的数据后，`read` 得到 `ECONNRESET`，而不是 0 |
| 对方已经 `close`，FIN 已到，你还往里写 | 对方内核，收到你的数据以后 | `read` 返回 0（EOF）；第一次写通常成功，RST 到达后再写返回 `EPIPE`，并收到 `SIGPIPE` |
| 对方没发 FIN 就丢了连接（如断电重启），你还往里写 | 对方内核，收到你的数据以后 | 第一次写通常成功；RST 到达后，下一次读或写得到 `ECONNRESET`，之后再写才是 `EPIPE` 和 `SIGPIPE` |
| 设了 `SO_LINGER {1, 0}` 再 `close` | 你这边的内核 | 对方得到 `ECONNRESET`；你这边跳过 TIME_WAIT |

1. **对方关掉后，读和写的结果不一样**
   - **先收到 FIN，`read` 就返回 0**：在 Linux 上，之后又来了 RST 也不变，错误由下一次写以 `EPIPE` 报出。别的系统可能让 `read` 改报 `ECONNRESET`，要移植的代码两种都得处理。
   - **服务端要防止被 `SIGPIPE` 杀掉**：启动时调 `signal(SIGPIPE, SIG_IGN)`，或者每次 `send` 带上 `MSG_NOSIGNAL`，就只返回 `EPIPE`。

2. **`Connection reset by peer` 说明没有正常关闭**
   - **常见原因是对方没读完就 `close`**：你发过去的数据没有全部被处理。
   - **也可能是对方已经没有这条连接**：比如主机重启过，或者中间设备清掉了空闲会话。

3. **`SO_LINGER {1, 0}` 只用来主动作废出错的连接**
   - **`close` 会立刻发 RST**：没发完的数据一起丢掉。
   - **不要拿它消除 TIME_WAIT**：这等于放弃 2.4 节的两层保护。

   ```cpp
   linger lg{1, 0};   // l_onoff = 1，l_linger = 0
   setsockopt(fd, SOL_SOCKET, SO_LINGER, &lg, sizeof lg);
   close(fd);         // 发 RST，发送缓冲区里没发完的数据也一起丢掉
   ```

## 4. 亲眼看到

### 4.1 ss：看状态和队列 {#ss}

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
