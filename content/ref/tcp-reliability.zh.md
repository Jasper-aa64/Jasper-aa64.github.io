---
title: "TCP 与 UDP：可靠传输、字节流与协议取舍"
date: 2026-11-02
lastmod: 2026-12-24
slug: "tcp-reliability"
description: "IP 只提供尽力而为的包投递；传输层的 UDP 保留数据报边界但不保证可靠，TCP 则在 IP 之上通过序号确认、重传、流量控制与拥塞控制构造出可靠有序的字节流。系统梳理 TCP 与 UDP 差异、MTU 分片与组播、确认重传、滑动窗口与拥塞控制、粘包半包拆帧、Nagle 与延迟确认叠加，以及 Keepalive 与应用层心跳分工。"
summary: "对比 TCP 字节流与 UDP 数据报的核心语义与选型取舍；梳理 TCP 的序号累积确认、RTO/快速重传/SACK、rwnd 流量控制与 cwnd 拥塞控制；解释无边界字节流为何出现粘包半包及如何流式拆帧，以及 Nagle 与延迟确认、Keepalive 与心跳的工程处理。"
toc: true
math: true
group: cpplinux
topic: net
weight: 119
---

IP 层只提供尽力而为的包投递，路由队列满会丢包，多路径会乱序，链路重发会产生重复。传输层在 IP 之上给出两种截然不同的抽象：UDP 保留报文边界、不管丢包，TCP 抹平报文边界，在连接失效前按序、无缺口、不重复地交付。连接的建立与断开见 [TCP 状态](/zh/ref/tcp-states/)，系统调用接口见 [socket 编程](/zh/ref/socket-programming/)；本页梳理 TCP 与 UDP 的模型差异、TCP 的可靠与控速机制，以及字节流带来的拆帧、小包延迟与探活问题。

## 1. TCP 与 UDP 的传输模型与取舍

### 1.1 TCP 与 UDP 核心差异：字节流 vs 数据报 {#tcp-vs-udp}

两条协议的分水岭集中在两点：一是是否愿意为了按序完整交付而等待内核重传，二是暴露给应用的是连续字节流还是独立数据报。

| 维度 | TCP | UDP |
|---|---|---|
| 连接管理 | 面向连接，收发前三次握手、结束后四次挥手 | 无连接，直接指定目标地址发送 |
| 交付保证 | 连接失效前按序、无缺口、不重复交付 | 尽力而为，可能丢包、乱序或重复 |
| 消息边界 | 无边界字节流，多次 `send` 可能被合并或拆分 | 保留数据报边界，一次 `sendto` 对应一次 `recvfrom` |
| 速率控制 | 受接收窗口 `rwnd`（流控）与拥塞窗口 `cwnd`（拥控）约束 | 无流量控制与拥塞控制，应用发多快就发多快 |
| 首部开销 | 20–60 B（固定 20 B + 可选字段） | 固定 8 B（源端口、目的端口、长度、校验和） |
| 通信模式 | 仅支持一对一单播 | 支持单播、广播与一对多组播 |

### 1.2 UDP 机制：数据报边界、MTU 分片、缓冲溢出与组播 {#udp}

1. **轻量首部与独立数据报**
   - **首部只有 8 字节**：UDP 只在 IP 上补充了源端口、目的端口、数据报总长度与校验和，不维护连接状态、序号和重传定时器。
   - **保留消息边界**：发送端一次 `sendto` 对应内核发出的一个 UDP 数据报，接收端一次 `recvfrom` 整条取出；若用户接收缓冲区小于报文长度，超出的尾部字节直接丢弃，不会留给下一次读取。

2. **MTU 限制与 IP 分片风险**
   - **单包载荷上限约 1472 B**：标准以太网 MTU 为 1500 B，扣除无选项的 IPv4 首部 20 B 与 UDP 首部 8 B，不触发分片的单包载荷上限是 1472 B（IPv6 为 1452 B，经隧道封装会更小）。
   - **超限会触发分片或丢包**：若未置 DF（Don't Fragment），超限报文会被 IPv4 路由器分片，任意一片丢失整包作废；若置了 DF（或走 IPv6，路由器从不分片），超限报文会被直接丢弃并返回 ICMP 错误。实盘低延迟 UDP 协议通常把单包控制在 1200–1400 B 以内。

3. **本机接收缓冲溢出（最常见丢包来源）**
   - **UDP 没有 Linux 自动调优**：与 TCP 相反，内核不会替 UDP 动态放大接收缓冲；应用消费稍慢，socket 接收队列满就会在本机静默丢包。
   - **调优与排查**：调大 `net.core.rmem_max` 并在程序里显式设置 `SO_RCVBUF`；通过 `/proc/net/snmp`（或 `netstat -su`）里的 `RcvbufErrors` 计数器与 `SO_RXQ_OVFL` 辅助消息确认是否发生本机溢丢。
   - **单线程瓶颈会让双路同时丢包**：如果同一个慢线程既读 A 路又读 B 路，两路组播都会在各自接收队列溢丢，A/B 双路冗余也救不回来。

4. **组播分发与双路冗余**
   - **天然支持一对多组播**：发送端向组播地址发一份数据，交换机和路由器按需复制给所有加入该组的接收端，适合交易所逐笔行情推送。
   - **内核不扣留后续包**：单路 UDP 丢包时内核会立即交付后续数据报，不会像 TCP 那样在协议栈里卡住；是否缓存、等待重传还是跳过，交由应用层定序器决定（如行情系统先用 A/B 双路组播仲裁抵消单路丢包，双路都缺时再走旁路 TCP 按应用层序号补发）。

### 1.3 协议选型：什么时候用 TCP，什么时候用 UDP {#when-udp}

> **选 UDP 还是 TCP 的本质：宁可由应用层自己处理丢包，还是宁可等内核重传**。

- **选择 TCP 的场景**：业务要求数据严格完整且按序到达，能够接受单包丢失引发的队头阻塞（Head-of-Line Blocking，后面已到达的包必须等前面缺口补齐才能交付），例如 RPC、数据库协议、交易下单指令与行情断流后的区间补发。
- **选择 UDP 的场景**：
  - **实时性高于完整性**：音视频通话、直播与实时游戏里，过时的旧帧没有价值，等重传只会拖住后续画面，直接丢弃或用前向纠错（FEC）更合适。
  - **一对多组播与低延迟分发**：交易所行情推送需要同时分发给众多订阅者且不能因个别慢接收端拖慢全局，必须走 UDP 组播。
  - **单次短交互或自定义传输层**：DNS 查询一问一答、单包可装下，用 UDP 省去握手往返；HTTP/3 底层的 QUIC 跑在 UDP 上，把重传、多路复用与拥塞控制搬到用户态，绕开 TCP 连接级队头阻塞和内核协议栈更新慢的限制。

## 2. TCP 可靠传输：序号、确认与重传

### 2.1 序号与累积确认 {#cumulative-ack}

- **按字节编号与回绕**：TCP 给发送字节流里的每个字节分配 32 位序号（满 $2^{32}$ 回绕，配合时间戳选项 PAWS 防止旧连接迟到报文混淆），首部 `seq` 是该段首个字节的编号。
- **累积确认语义**：接收方返回的 `ack = N` 表示编号 `N` 之前的所有字节已按序收齐，下一个期待收到 `N`。**收到 ACK 只代表数据进入了对方内核接收缓冲区，不代表对方应用进程已 `recv` 处理**，因此交易下单仍需要应用层回报确认。
- **乱序缓存、去重与队头阻塞**：缺口之后先到达的分段会被接收方内核暂存在乱序队列里，不能提前交给用户态 `recv`（这就是**队头阻塞**），同时 `ack` 停在缺口位置不动；缺口补齐后 `ack` 一次性跃升到连续末尾，重复到达的旧序号分段直接按编号丢弃。
- **核心结论**：**一套字节编号同时完成三件事——按号重排消除乱序、按号丢弃消除重复、确认号停滞处即丢包位置**。

### 2.2 超时重传与 RTO 计算 {#rto}

1. **为什么 RTO 必须动态跟踪 RTT**
   - **固定超时无法兼顾不同链路**：同机房往返约数十微秒，跨公网或跨洋可达 100–200 ms；超时设短会把轻微抖动误判为丢包、引发无效重传，设长则会让真实丢包长时间停顿。
   - **RFC 6298 更新顺序（先算方差，再更平滑值）**：首个样本直接置 $\text{SRTT} = R,\ \text{RTTVAR} = R/2$；后续每采到新样本 $R$，必须先用**旧的 $\text{SRTT}$** 更新波动幅度 $\text{RTTVAR}$，再更新 $\text{SRTT}$：

$$
\begin{aligned}
\text{RTTVAR} &\leftarrow \tfrac{3}{4}\,\text{RTTVAR} + \tfrac{1}{4}\,\lvert \text{SRTT} - R \rvert \\
\text{SRTT} &\leftarrow \tfrac{7}{8}\,\text{SRTT} + \tfrac{1}{8}\,R \\
\text{RTO} &= \text{SRTT} + 4\,\text{RTTVAR}
\end{aligned}
$$

2. **三个关键工程细节**
   - **Linux 200 ms 下限与调优**：Linux 的 200 ms 下限作用在方差项上，因此实际 RTO 约从 $\text{SRTT} + 200\ \text{ms}$ 起步（`ss -ti` 里常见 201–204 ms），上限 120 s，尚无样本时初值 1 s；内网低延迟场景可通过 `ip route ... rto_min` 调低该下限。
   - **重传二义性（Karn 算法与时间戳）**：无时间戳时，重传段收到的 ACK 无法区分是对首次发送还是重传的确认，Karn 算法禁止用它更新 RTT；Linux 默认开启 TCP 时间戳选项（TSopt），能够精确区分哪一次发送，从而消除了该二义性。
   - **指数退避**：同一段数据连续超时，RTO 每次翻倍（如 1 s → 2 s → 4 s），避免持续向拥塞链路灌入重传流量。

### 2.3 快速重传与现代 Linux 的 RACK-TLP {#fast-retransmit}

- **经典模型：3 个重复 ACK 触发快速重传**：缺口之后的每个乱序段到达时，接收方都会回一个停在缺口处的重复 ACK；发送方连续收到 3 个相同的重复 ACK，不等 200 ms 级 RTO 便立刻重传缺失分段。
- **尾包丢失（Tail Loss）盲区**：快速重传依赖后续分段到来才能生成重复 ACK；如果丢的是最后一段（小包 RPC、交易下单指令非常常见），后面根本没有包可触发重复 ACK，只能干等 RTO。
- **现代 Linux 默认用 RACK-TLP**：配合 SACK，Linux 默认采用基于时间的丢包检测（RACK）以及**尾包探测（TLP）**——约 2 个 RTT 没等到 ACK 就主动发一个探测段（通常重发最后一段），以激发 ACK 或直接补洞，缩短尾包长尾延迟。但**只有 1 个分段在途时**，Linux 会再加约 200 ms（`rto_min`）容忍对端延迟确认，孤立小包获益有限，仍需调低 `rto_min`。

<svg viewBox="0 0 760 440" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="发送方连续发出 seq 1 到 5，seq 2 在路上丢了；接收方收到 1 回 ack 2，之后收到 3、4、5 每次都只能回 ack 2，形成 3 个重复 ACK；发送方收到第 3 个重复 ACK 后立刻重传 seq 2，接收方补齐后一次确认到 ack 6" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .rl1bg  { fill: #fbfaf7; }
    .rl1ax  { stroke: #6b6558; stroke-width: 2; fill: none; }
    .rl1d   { stroke: #2f6f9f; stroke-width: 1.5; fill: none; }
    .rl1a   { stroke: #6f8f3f; stroke-width: 1.5; fill: none; }
    .rl1rt  { stroke: #bc4c00; stroke-width: 2; fill: none; }
    .rl1x   { stroke: #cf222e; stroke-width: 2.2; fill: none; }
    .rl1ink { fill: #1c1b18; font-size: 12.5px; }
    .rl1mut { fill: #6b6558; font-size: 12px; }
    .rl1ttl { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .rl1red { fill: #cf222e; font-size: 12px; }
    .rl1org { fill: #bc4c00; font-size: 12.5px; }
    .rl1hd  { fill: #6b6558; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1bg { fill: #17161b; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1ax { stroke: #a19caf; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1d { stroke: #6cb6e8; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1a { stroke: #8fb257; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1rt { stroke: #f0883e; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1x { stroke: #ff7b72; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1ink, :root:is([data-theme="dark"], [data-theme="black"]) .rl1ttl { fill: #e9e7ef; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1mut { fill: #a19caf; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1red { fill: #ff7b72; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1org { fill: #f0883e; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1hd { fill: #a19caf; }
  </style>
  <defs><marker id="rl1m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="rl1hd"/></marker></defs>
  <rect class="rl1bg" x="0" y="0" width="760" height="440" rx="10"/>
  <text class="rl1ttl" x="150" y="40" text-anchor="middle">发送方</text>
  <text class="rl1ttl" x="610" y="40" text-anchor="middle">接收方</text>
  <path class="rl1ax" d="M150,52 L150,384"/>
  <path class="rl1ax" d="M610,52 L610,384"/>
  <path class="rl1d" d="M150,70 L608,120" marker-end="url(#rl1m)"/>
  <path class="rl1d" d="M150,95 L380,120"/>
  <path class="rl1x" d="M382,114 L394,126 M394,114 L382,126"/>
  <text class="rl1red" x="400" y="113">丢了</text>
  <path class="rl1d" d="M150,120 L608,170" marker-end="url(#rl1m)"/>
  <path class="rl1d" d="M150,145 L608,195" marker-end="url(#rl1m)"/>
  <path class="rl1d" d="M150,170 L608,220" marker-end="url(#rl1m)"/>
  <path class="rl1a" d="M610,120 L152,170" marker-end="url(#rl1m)"/>
  <path class="rl1a" d="M610,170 L152,220" marker-end="url(#rl1m)"/>
  <path class="rl1a" d="M610,195 L152,245" marker-end="url(#rl1m)"/>
  <path class="rl1a" d="M610,220 L152,270" marker-end="url(#rl1m)"/>
  <path class="rl1rt" d="M150,270 L608,320" marker-end="url(#rl1m)"/>
  <path class="rl1a" d="M610,320 L152,370" marker-end="url(#rl1m)"/>
  <text class="rl1ink" x="140" y="74" text-anchor="end">seq 1</text>
  <text class="rl1ink" x="140" y="99" text-anchor="end">seq 2</text>
  <text class="rl1ink" x="140" y="124" text-anchor="end">seq 3</text>
  <text class="rl1ink" x="140" y="149" text-anchor="end">seq 4</text>
  <text class="rl1ink" x="140" y="174" text-anchor="end">seq 5</text>
  <text class="rl1org" x="140" y="274" text-anchor="end">重传 seq 2</text>
  <text class="rl1ink" x="620" y="124">ack 2</text>
  <text class="rl1ink" x="620" y="174">ack 2（重复 1）</text>
  <text class="rl1ink" x="620" y="199">ack 2（重复 2）</text>
  <text class="rl1ink" x="620" y="224">ack 2（重复 3）</text>
  <text class="rl1ink" x="620" y="324">ack 6</text>
  <text class="rl1mut" x="24" y="408">图中编号按段示意：seq 3、4、5 先到，接收方先存着，但确认号只能停在缺口 2，每来一段回一个重复 ack 2。</text>
  <text class="rl1mut" x="24" y="428">发送方收到第 3 个重复 ACK，不等超时就重传 seq 2；缺口补上，接收方一次确认到 6。</text>
</svg>

- **为什么经典阈值是 3 个而不是 1 个**：1–2 个重复 ACK 很可能是轻微乱序所致，晚到分段很快就会到达；连续 3 个重复 ACK 说明后续多个段已越过缺口，丢包概率高得多。**快速重传把有后续流量时的丢包发现时间从百毫秒级 RTO 缩短到约 1 个 RTT**。

### 2.4 SACK（选择确认）：精准补发缺口 {#sack}

- **累积确认的局限**：累积 ACK 只能指明缺口起点（如 `ack = 2`），无法告知**发送方**后续哪些分段已经收妥；没有 SACK 时，NewReno 每 1 个 RTT 往往只能修补 1 个缺口，多段丢失时恢复很慢。
- **SACK 机制**：握手阶段协商 `sackOK` 选项后，接收方在 ACK 选项里附带已收到的左闭右开区间块（如 `[3, 6)` 表示第 3、4、5 段已收齐），发送方只重传真正缺失的分段。Linux 默认开启。

## 3. TCP 流量控制：接收窗口与滑动窗口

### 3.1 接收窗口 rwnd 与滑动窗口 {#rwnd}

- **痛点**：接收方内核先把到达的数据存入 socket 接收缓冲区，等用户进程 `recv` 取走（见 [IO 地图](/maps/io-map.zh.html#recv)）；若应用消费过慢，缓冲区会溢出丢包。
- **接收窗口通告**：接收方在每个 ACK 首部携带 `rwnd`，声明接收缓冲区当前剩余可用字节数；发送方保证“已发出、未确认”的在途字节数不超过 `rwnd`。
- **发送方滑动窗口模型**：发送方字节流分为四段（已确认、已发未确认、窗口内可发、窗口外暂不可发），中间两段构成发送窗口 `min(rwnd, cwnd)`（`cwnd` 见 4.1）。左边界是“最早未确认字节”，右边界等于 `左边界 + min(rwnd, cwnd)`——收到 ACK 时即便窗口大小不变，左右边界也会一起右移，这就是“滑动”。

<svg viewBox="0 0 760 230" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="发送方的字节流分成四段：已发送且已确认、已发送等确认、在窗口里还能发、在窗口外暂时不能发；中间两段合起来是发送窗口，大小为 rwnd 和 cwnd 中较小的那个；收到确认后左右边界一起右移，rwnd 或 cwnd 变大时右边界再向右扩" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .rl0bg  { fill: #fbfaf7; }
    .rl0ok  { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.2; }
    .rl0fly { fill: #f6ddd6; stroke: #c98a76; stroke-width: 1.2; }
    .rl0can { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.2; }
    .rl0no  { fill: #ffffff; stroke: #b9c2cc; stroke-width: 1.2; stroke-dasharray: 4 3; }
    .rl0ink { fill: #1c1b18; font-size: 12.5px; }
    .rl0mut { fill: #6b6558; font-size: 12px; }
    .rl0ttl { fill: #1c1b18; font-size: 13.5px; font-weight: 700; }
    .rl0ln  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0bg { fill: #17161b; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0ok { fill: #23262c; stroke: #3f4650; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0fly { fill: #4a2f2c; stroke: #8f5a4c; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0can { fill: #33421f; stroke: #8fb257; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0no { fill: #17161b; stroke: #3f4650; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0ink, :root:is([data-theme="dark"], [data-theme="black"]) .rl0ttl { fill: #e9e7ef; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0mut { fill: #a19caf; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0ln { stroke: #a19caf; }
  </style>
  <rect class="rl0bg" x="0" y="0" width="760" height="230" rx="10"/>
  <path class="rl0ln" d="M200,64 L200,56 L520,56 L520,64"/>
  <text class="rl0ttl" x="360" y="46" text-anchor="middle">发送窗口 = min(rwnd, cwnd)</text>
  <rect class="rl0ok" x="40" y="74" width="160" height="44"/>
  <rect class="rl0fly" x="200" y="74" width="160" height="44"/>
  <rect class="rl0can" x="360" y="74" width="160" height="44"/>
  <rect class="rl0no" x="520" y="74" width="200" height="44"/>
  <text class="rl0ink" x="120" y="101" text-anchor="middle">字节 1–400</text>
  <text class="rl0ink" x="280" y="101" text-anchor="middle">401–800</text>
  <text class="rl0ink" x="440" y="101" text-anchor="middle">801–1200</text>
  <text class="rl0ink" x="620" y="101" text-anchor="middle">1201 以后</text>
  <text class="rl0mut" x="120" y="140" text-anchor="middle">已发出，已确认</text>
  <text class="rl0mut" x="280" y="140" text-anchor="middle">已发出，等确认</text>
  <text class="rl0mut" x="440" y="140" text-anchor="middle">窗口里，还能发</text>
  <text class="rl0mut" x="620" y="140" text-anchor="middle">窗口外，先不能发</text>
  <text class="rl0mut" x="200" y="164" text-anchor="middle">↑ 左边界：最早没确认的字节</text>
  <text class="rl0mut" x="24" y="196">收到确认，左右边界一起右移；rwnd 或 cwnd 变大，右边界再往右扩。这就是“滑动”（cwnd 见 4.1）。</text>
  <text class="rl0mut" x="24" y="216">“已发出，等确认”这段的数据还得留在发送缓冲区里：万一要重传，得有东西可发。</text>
</svg>

### 3.2 零窗口与坚持定时器（Persist Timer） {#zero-window}

- **零窗口死锁痛点**：接收缓冲满时对端通告 `rwnd = 0`，发送方暂停发送；之后应用腾出缓冲，接收方会发一个不带数据的窗口更新 ACK，但纯 ACK 不占序号也不会重传，若该报文丢失，发送方永久等窗口打开、接收方永久等新数据。
- **坚持定时器破局**：发送方收到 `rwnd = 0` 后启动坚持定时器，周期性发送窗口探测报文，强制对端回复携带最新 `rwnd` 的 ACK。RFC 模型里探测带 1 字节数据；Linux 通常发不带数据、序号取旧值的空报文，同样能逼出 ACK。

### 3.3 带宽时延积（BDP）与窗口扩大选项 {#bdp}

- **窗口决定单连接吞吐上限**：发送方每 1 个 RTT 最多发出一个窗口的数据，吞吐上限为 $\text{窗口} / \text{RTT}$；要跑满链路带宽，窗口至少要达到带宽时延积（BDP）：

$$
\text{BDP} = 1\ \text{Gbit/s} \times 20\ \text{ms} = 125\ \text{MB/s} \times 0.02\ \text{s} = 2.5\ \text{MB}
$$

- **窗口扩大选项（Window Scale）**：TCP 首部窗口字段只有 16 位（最大 64 KiB），远小于高速长延迟链路的 BDP；握手时协商移位因子（见 [TCP 状态 1.6](/zh/ref/tcp-states/#handshake-options)），将窗口字段左移最多 14 位，上限扩展至 1 GiB。
- **Linux 自动调优注意**：内核默认按 `net.ipv4.tcp_rmem` 动态调整接收缓冲区；手动调用 `setsockopt(SO_RCVBUF)` 会关闭该连接的自动调优。确需手动设置时，要在 `connect` / `listen` 之前调用才能影响握手协商的窗口扩大因子；设置值先受 `net.core.rmem_max` 封顶，内核再翻倍记账。

## 4. TCP 拥塞控制：cwnd 与控速算法

### 4.1 拥塞窗口 cwnd 与发送窗口 {#cwnd}

- **流量控制与拥塞控制的分工**：`rwnd` 由接收方通告，保护的是对端 socket 接收缓冲区；`cwnd` 由发送方自行试探维护，保护的是中间网络路由器与链路队列，防止全局过载引发重传雪崩。
- **实际发送窗口取两者较小值**：

$$
\text{发送窗口} = \min(\text{rwnd},\ \text{cwnd})
$$

### 4.2 慢启动与拥塞避免 {#slow-start}

- **慢启动（Slow Start）**：新连接未知链路容量，Linux 上 `cwnd` 从 10 个 MSS 起步（以太网上 1 MSS 约 1460 B，开启时间戳后实际载荷 1448 B）；每确认一个分段 `cwnd` 增加 1 个 MSS，每经过 1 个 RTT 窗口翻倍（指数增长）。
- **拥塞避免（Congestion Avoidance）**：`cwnd` 达到慢启动阈值 `ssthresh` 后转为线性试探，每经过 1 个 RTT 仅增加 1 个 MSS，平稳逼近链路瓶颈。
- **空闲后窗口回缩**：Linux 默认开启 `net.ipv4.tcp_slow_start_after_idle`，连接空闲超过 1 个 RTO 后 `cwnd` 会逐步缩回初始值，下一次突发又要重新爬升；间歇性突发的长连接可将其设为 0。

<svg viewBox="0 0 760 410" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="cwnd 随时间变化：慢启动阶段每个 RTT 翻倍，到 ssthresh 32 后改为每个 RTT 加 1；cwnd 为 38 时收到 3 个重复 ACK，ssthresh 设为 cwnd 的一半即 19，cwnd 也降到 19，继续线性增长；cwnd 为 22 时超时，ssthresh 设为 11，cwnd 回到 1 重新慢启动" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .rl2bg  { fill: #fbfaf7; }
    .rl2ax  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .rl2cw  { stroke: #bc4c00; stroke-width: 2.4; fill: none; stroke-linejoin: round; }
    .rl2th  { stroke: #6b6558; stroke-width: 1.2; fill: none; stroke-dasharray: 5 4; }
    .rl2ink { fill: #1c1b18; font-size: 12.5px; }
    .rl2mut { fill: #6b6558; font-size: 12px; }
    .rl2org { fill: #bc4c00; font-size: 12.5px; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2bg { fill: #17161b; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2ax { stroke: #a19caf; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2cw { stroke: #f0883e; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2th { stroke: #a19caf; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2ink { fill: #e9e7ef; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2mut { fill: #a19caf; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2org { fill: #f0883e; }
  </style>
  <rect class="rl2bg" x="0" y="0" width="760" height="410" rx="10"/>
  <path class="rl2ax" d="M70,24 L70,330 L736,330"/>
  <text class="rl2mut" x="76" y="20">cwnd（MSS）</text>
  <text class="rl2mut" x="736" y="350" text-anchor="end">时间（RTT）</text>
  <text class="rl2mut" x="62" y="259" text-anchor="end">10</text>
  <text class="rl2mut" x="62" y="184" text-anchor="end">20</text>
  <text class="rl2mut" x="62" y="109" text-anchor="end">30</text>
  <text class="rl2mut" x="62" y="34" text-anchor="end">40</text>
  <path class="rl2th" d="M70,90 L400,90"/>
  <path class="rl2th" d="M400,187.5 L520,187.5"/>
  <path class="rl2th" d="M520,247.5 L730,247.5"/>
  <path class="rl2cw" d="M70,322.5 L100,315 L130,300 L160,270 L190,210 L220,90 L250,82.5 L280,75 L310,67.5 L340,60 L370,52.5 L400,45 L430,187.5 L460,180 L490,172.5 L520,165 L550,322.5 L580,315 L610,300 L640,270 L670,247.5 L700,240 L730,232.5"/>
  <text class="rl2mut" x="74" y="84">ssthresh = 32</text>
  <text class="rl2org" x="228" y="150">← 慢启动：每个 RTT 翻倍</text>
  <text class="rl2org" x="250" y="30">拥塞避免：每个 RTT 加 1</text>
  <text class="rl2org" x="436" y="130">3 个重复 ACK：减半</text>
  <text class="rl2mut" x="436" y="204">ssthresh = 19</text>
  <text class="rl2org" x="556" y="230">超时：回到 1 重新慢启动</text>
  <text class="rl2mut" x="736" y="286" text-anchor="end">ssthresh = 11</text>
  <text class="rl2mut" x="24" y="374">图里 cwnd 从 1 开始，好看清翻倍；Linux 实际从 10 个 MSS 开始。减半是 Reno 的做法，Linux 默认的 CUBIC 乘 0.7。</text>
  <text class="rl2mut" x="24" y="394">3 个重复 ACK 说明后续包还能到，减半就行；超时说明没有任何反馈（严重拥塞或尾包丢失），保守退回 1。</text>
</svg>

### 4.3 丢包响应：快速恢复与超时退避 {#fast-recovery}

- **收到 3 个重复 ACK（轻度拥塞）**：后续分段仍在不断到达，说明链路未彻底断流；经典 Reno 设 `ssthresh = cwnd / 2`（严格说是在途数据量的一半），再令 `cwnd = ssthresh`，进入**快速恢复**。快速恢复是独立阶段，持续到丢失数据补齐为止，之后才转入拥塞避免，不回退到起点。
- **发生 RTO 超时（按重度拥塞处理）**：连重复 ACK 都没有返回，可能是链路严重堵死，也可能只是尾包丢失、后面没有分段可触发重复 ACK；发送方无法区分，保守地将 `ssthresh` 设为当前 `cwnd` 的一半，`cwnd` 回退至 1 个 MSS 重新慢启动。
- **收敛性质**：加性增、乘性减（AIMD）使共享同一瓶颈链路、**RTT 相近**的多条 TCP 连接大致趋向公平分配；RTT 差距大时，短 RTT 连接增窗更快、占得更多。

### 4.4 Linux 实际算法：CUBIC 与 BBR {#cubic-bbr}

- **CUBIC（Linux 默认）**：丢包时 `cwnd` 乘 0.7 而非减半，恢复曲线按时间的三次函数增长——先快速回到上次丢包点附近放慢试探，越过后再加速，更适合高带宽高延迟链路。
- **BBR（基于带宽与延迟测量）**：持续估计瓶颈带宽与最小 RTT，按估计带宽匀速发送（pacing），另外把在途字节数限制在 BDP 的若干倍以内，在存在随机丢包的链路（如无线网络）上吞吐明显高于 CUBIC。“基本不理会丢包”说的是 v1，后续版本已把丢包率与 ECN 纳入控速。
- **线上查看**：通过 `sysctl net.ipv4.tcp_congestion_control` 查看全局默认算法，用 `ss -ti` 查看单条连接的实时 `cwnd`、`ssthresh`、`rtt` 与拥塞控制算法。

## 5. 字节流边界：粘包、半包与拆帧

### 5.1 粘包与半包的成因 {#sticky-packets}

> **粘包和半包的本质：TCP 只交付连续字节流，不保留发送方的 `write` 边界**。

1. **为什么 TCP 会出现粘包和半包**
   - **根本原因：线上分段边界与 `send` 边界永久脱钩**：协议栈会按 MSS 和窗口切分、合并小写入、重传时重新切段，还有 TSO/GRO 在网卡与内核之间拆合分段，线上的分段早已对不上当初的 `send`。要保住边界只能额外加显式帧头，TCP 把这件事留给应用层。
   - **发送端切分与合并**：内核按最大段长（MSS）切分发送缓冲，切口与业务消息无关；连续小写入可能被 Nagle 合并，也可能在发送队列里排队时合并。
   - **接收端缓冲累积**：到达的字节全部追加进内核接收缓冲区，用户态 `recv` 时机与传入的缓冲区大小都是任意的。
   - **关掉 Nagle 也不能省掉拆帧**：设置 `TCP_NODELAY` 后，数据仍会在发送队列和接收缓冲区里合并，半包也照样存在。
   - **例子**：发送方分两次 `send` 各写 100 B（消息 A 和消息 B），接收方第一次 `recv` 可能一次性拿到 150 B（消息 A 完整 + 消息 B 前半截，既粘包又半包），第二次 `recv` 才拿到消息 B 剩下的 50 B。

2. **为什么 UDP 没有粘包和半包**
   - **按数据报队列交付**：一次 `recvfrom` 只取一条数据报，绝不会把两次 `sendto` 拼在一起（边界与截断语义见 [1.2](#udp)）。
   - **应用层多帧打包的边界**：如果协议为了摊薄包头在单条 UDP 数据报里塞进多条业务帧（如行情回放每包最多放 16 条帧），数据报内部仍需按帧头长度循环解析，但单条业务帧不会跨 UDP 包被劈成两半。

<svg viewBox="0 0 760 430" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="对比 TCP 字节流拆帧（粘包与半包由长度前缀缓冲重组）与 UDP 数据报队列（每次 recvfrom 返回完整一包）" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
<style>
.rl3-bg{fill:#fbfaf7}
.rl3-panel{fill:#f4f2ec;stroke:#d6d1c4;stroke-width:1}
.rl3-a{fill:#e3ecf6;stroke:#7d98b8;stroke-width:1.2}
.rl3-b{fill:#f3e6cf;stroke:#b99254;stroke-width:1.2}
.rl3-buf{fill:#dcecc6;stroke:#6f8f3f;stroke-width:1.2}
.rl3-part{fill:#f6ddd6;stroke:#c98a76;stroke-width:1.2}
.rl3-ink{fill:#1c1b18}
.rl3-muted{fill:#6b6558}
.rl3-accent{fill:#bc4c00}
.rl3-cut{stroke:#bc4c00;stroke-width:1.6;stroke-dasharray:4 3;fill:none}
.rl3-line{stroke:#6b6558;stroke-width:1.4;fill:none}
.rl3-head{fill:#6b6558}
.rl3-title{font-size:13px;font-weight:700}
.rl3-h{font-size:11px;font-weight:600}
.rl3-t{font-size:11px}
.rl3-tb{font-size:11px;font-weight:600}
.rl3-s{font-size:10px}
.rl3-mid{text-anchor:middle}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-bg{fill:#17161b}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-panel{fill:#1f1e24;stroke:#3a3842}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-a{fill:#23303f;stroke:#5d7898}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-b{fill:#3d3222;stroke:#a4824a}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-buf{fill:#33421f;stroke:#8fb257}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-part{fill:#4a2f2c;stroke:#8f5a4c}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-ink{fill:#e9e7ef}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-muted{fill:#a19caf}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-accent{fill:#f0883e}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-cut{stroke:#f0883e}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-line{stroke:#a19caf}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-head{fill:#a19caf}
</style>
<defs>
<marker id="rl3-arrow" viewBox="0 0 8 8" refX="7.5" refY="4" markerWidth="8" markerHeight="8" markerUnits="userSpaceOnUse" orient="auto"><path class="rl3-head" d="M0 0.5 L8 4 L0 7.5 Z"/></marker>
</defs>
<rect class="rl3-bg" x="0" y="0" width="760" height="430" rx="8"/>
<!-- TCP panel -->
<rect class="rl3-panel" x="14" y="14" width="732" height="254" rx="8"/>
<text class="rl3-title rl3-ink" x="28" y="34">TCP 字节流：粘包与半包 → 长度前缀流式拆帧</text>
<!-- TCP sender -->
<text class="rl3-h rl3-muted rl3-mid" x="103" y="54">发送端：两次 write</text>
<rect class="rl3-a" x="28" y="64" width="150" height="44" rx="6"/>
<text class="rl3-tb rl3-ink rl3-mid" x="103" y="83">send #1：[长|消息 A]</text>
<text class="rl3-s rl3-muted rl3-mid" x="103" y="99">4 + 96 = 100 B</text>
<rect class="rl3-b" x="28" y="122" width="150" height="44" rx="6"/>
<text class="rl3-tb rl3-ink rl3-mid" x="103" y="141">send #2：[长|消息 B]</text>
<text class="rl3-s rl3-muted rl3-mid" x="103" y="157">4 + 96 = 100 B</text>
<path class="rl3-line" d="M178 74 H213" marker-end="url(#rl3-arrow)"/>
<path class="rl3-line" d="M178 144 H197 V90 H213" marker-end="url(#rl3-arrow)"/>
<!-- TCP kernel byte stream -->
<text class="rl3-h rl3-muted rl3-mid" x="301" y="54">内核字节流（无消息边界）</text>
<rect class="rl3-a" x="216" y="64" width="85" height="34"/>
<rect class="rl3-b" x="301" y="64" width="85" height="34"/>
<text class="rl3-t rl3-ink rl3-mid" x="258" y="85">长|消息 A</text>
<text class="rl3-s rl3-ink rl3-mid" x="322" y="85">B 前半</text>
<text class="rl3-s rl3-ink rl3-mid" x="365" y="85">B 后半</text>
<path class="rl3-cut" d="M343.5 60 V103"/>
<text class="rl3-s rl3-accent rl3-mid" x="343" y="114">recv 任意切口</text>
<text class="rl3-s rl3-accent rl3-mid" x="343" y="126">第 150 B 处</text>
<!-- TCP recv calls -->
<rect class="rl3-part" x="216" y="132" width="170" height="40" rx="6"/>
<text class="rl3-tb rl3-ink rl3-mid" x="301" y="149">recv #1 (150 B)</text>
<text class="rl3-s rl3-ink rl3-mid" x="301" y="164">消息 A + 半条 B（粘包+半包）</text>
<rect class="rl3-part" x="216" y="184" width="170" height="40" rx="6"/>
<text class="rl3-tb rl3-ink rl3-mid" x="301" y="201">recv #2 (50 B)</text>
<text class="rl3-s rl3-ink rl3-mid" x="301" y="216">消息 B 剩余 50 B</text>
<path class="rl3-line" d="M258 98 V129" marker-end="url(#rl3-arrow)"/>
<path class="rl3-line" d="M386 81 H401 V147 a5 5 0 0 1 0 10 V195 H389" marker-end="url(#rl3-arrow)"/>
<path class="rl3-line" d="M386 152 H423" marker-end="url(#rl3-arrow)"/>
<path class="rl3-line" d="M386 213 H423" marker-end="url(#rl3-arrow)"/>
<!-- TCP frame decoder -->
<text class="rl3-h rl3-muted rl3-mid" x="579" y="54">应用层拆帧器 FrameDecoder（buf_）</text>
<rect class="rl3-buf" x="426" y="64" width="306" height="102" rx="6"/>
<text class="rl3-tb rl3-ink" x="440" y="84">recv #1 后：按长度吐出消息 A，</text>
<text class="rl3-tb rl3-ink" x="440" y="101">把 50 B 半截留在 buf_</text>
<text class="rl3-s rl3-muted" x="440" y="135">交付：</text>
<rect class="rl3-a" x="472" y="118" width="96" height="27" rx="4"/>
<text class="rl3-s rl3-ink rl3-mid" x="520" y="135">消息 A (96 B)</text>
<text class="rl3-s rl3-muted" x="586" y="135">buf_:</text>
<rect class="rl3-part" x="634" y="118" width="84" height="27" rx="4"/>
<text class="rl3-s rl3-ink rl3-mid" x="676" y="135">B 半包 (50 B)</text>
<rect class="rl3-buf" x="426" y="176" width="306" height="60" rx="6"/>
<text class="rl3-tb rl3-ink" x="440" y="194">recv #2 后：拼入剩余 50 B，凑齐交付消息 B</text>
<text class="rl3-s rl3-muted" x="440" y="219">buf_:</text>
<rect class="rl3-part" x="488" y="203" width="54" height="25" rx="4"/>
<text class="rl3-s rl3-ink rl3-mid" x="515" y="219">B 前半</text>
<text class="rl3-tb rl3-muted rl3-mid" x="552" y="219">+</text>
<rect class="rl3-part" x="562" y="203" width="62" height="25" rx="4"/>
<text class="rl3-s rl3-ink rl3-mid" x="593" y="219">B 后半</text>
<path class="rl3-line" d="M628 215.5 H653" marker-end="url(#rl3-arrow)"/>
<rect class="rl3-b" x="656" y="203" width="62" height="25" rx="4"/>
<text class="rl3-s rl3-ink rl3-mid" x="687" y="219">消息 B</text>
<text class="rl3-t rl3-accent rl3-mid" x="380" y="254">TCP 不保留 send 边界；接收端靠长度前缀 + buf_ 把粘包拆开、半包拼齐。</text>
<!-- UDP panel -->
<rect class="rl3-panel" x="14" y="282" width="732" height="134" rx="8"/>
<text class="rl3-title rl3-ink" x="28" y="301">UDP 数据报队列：天然保留消息边界</text>
<!-- UDP sender -->
<text class="rl3-h rl3-muted rl3-mid" x="113" y="319">发送端：两次 sendto</text>
<rect class="rl3-a" x="28" y="326" width="170" height="25" rx="5"/>
<text class="rl3-t rl3-ink rl3-mid" x="113" y="342.5">sendto #1：报文 A (100 B)</text>
<rect class="rl3-b" x="28" y="361" width="170" height="25" rx="5"/>
<text class="rl3-t rl3-ink rl3-mid" x="113" y="377.5">sendto #2：报文 B (100 B)</text>
<path class="rl3-line" d="M198 338.5 H245" marker-end="url(#rl3-arrow)"/>
<path class="rl3-line" d="M198 373.5 H245" marker-end="url(#rl3-arrow)"/>
<!-- UDP kernel queue -->
<text class="rl3-h rl3-muted rl3-mid" x="352" y="319">内核数据报队列（各自成包）</text>
<rect class="rl3-a" x="248" y="326" width="208" height="25" rx="5"/>
<text class="rl3-tb rl3-ink rl3-mid" x="352" y="342.5">[ 报文 A ]</text>
<rect class="rl3-b" x="248" y="361" width="208" height="25" rx="5"/>
<text class="rl3-tb rl3-ink rl3-mid" x="352" y="377.5">[ 报文 B ]</text>
<path class="rl3-line" d="M456 338.5 H501" marker-end="url(#rl3-arrow)"/>
<path class="rl3-line" d="M456 373.5 H501" marker-end="url(#rl3-arrow)"/>
<!-- UDP receiver -->
<text class="rl3-h rl3-muted rl3-mid" x="618" y="319">接收端：两次 recvfrom</text>
<rect class="rl3-a" x="504" y="326" width="228" height="25" rx="5"/>
<text class="rl3-t rl3-ink rl3-mid" x="618" y="342.5">recvfrom #1 → 完整报文 A (100 B)</text>
<rect class="rl3-b" x="504" y="361" width="228" height="25" rx="5"/>
<text class="rl3-t rl3-ink rl3-mid" x="618" y="377.5">recvfrom #2 → 完整报文 B (100 B)</text>
<text class="rl3-t rl3-accent rl3-mid" x="380" y="404">无粘包与半包；若用户接收缓冲小于报文长度，超出的尾部字节直接丢弃。</text>
</svg>

### 5.2 应用层拆帧：定长、分隔符与长度前缀 {#framing}

1. **三种消息定界方案**
   - **定长消息**：每条消息长度固定，按固定步长切分，但消息体大小不统一时会浪费带宽。
   - **分隔符（文本协议常用）**：用特定字节序列标出结尾，例如 HTTP 请求头用 `\r\n\r\n`；若正文可能包含分隔符则必须转义。Redis RESP 是混合方案：类型行以 `\r\n` 结尾，批量字符串（bulk string）的正文则靠长度前缀定界。
   - **长度前缀（二进制协议主流）**：每条消息头部放置固定字节数的长度字段（网络大端序），指明后续正文长度；接收端用累积缓冲持续拼装，凑齐整帧即交付、半截留待下次 `recv`。

2. **长度前缀流式解码器示例（教学代码）**

```cpp
// 消息格式：4 字节大端长度 + 正文
constexpr uint32_t kMaxFrame = 16u << 20;                  // 单帧正文上限 16 MiB，收发两端共用

std::string encode(const std::string& msg) {
    if (msg.size() > kMaxFrame) throw std::length_error("frame too large");
    uint32_t n = static_cast<uint32_t>(msg.size());
    char h[4] = {char(n >> 24), char(n >> 16), char(n >> 8), char(n)};
    return std::string(h, 4) + msg;
}

class FrameDecoder {
public:
    // recv 收到多少字节就喂多少，返回这次凑齐的完整消息
    // 抛异常说明字节流已不可信：调用方必须关闭连接，不能继续喂
    std::vector<std::string> feed(const char* data, size_t n) {
        buf_.append(data, n);
        std::vector<std::string> out;
        size_t pos = 0;
        while (buf_.size() - pos >= 4) {                   // 长度字段到齐了
            auto p = reinterpret_cast<const unsigned char*>(buf_.data() + pos);
            uint32_t len = uint32_t(p[0]) << 24 | uint32_t(p[1]) << 16 | uint32_t(p[2]) << 8 | p[3];
            if (len > kMaxFrame) throw std::runtime_error("frame too large");
            if (buf_.size() - pos - 4 < len) break;        // 正文没到齐：留着等下一次
            out.emplace_back(buf_, pos + 4, len);
            pos += 4 + len;
        }
        buf_.erase(0, pos);                                // 用掉的删掉，半截消息留在 buf_ 里
        return out;
    }
    size_t buffered() const { return buf_.size(); }        // 还没凑成整帧的字节数
private:
    std::string buf_;
};
```

```cpp
// 返回 true：暂时没数据，等下次可读；返回 false：对端正常关闭；抛异常：关闭连接
bool on_readable(int fd, FrameDecoder& dec) {
    char buf[4096];
    for (;;) {
        ssize_t r = recv(fd, buf, sizeof buf, 0);
        if (r > 0) {
            for (auto& msg : dec.feed(buf, static_cast<size_t>(r))) handle(msg);
        } else if (r == 0) {                               // EOF：还有残留说明最后一帧被截断
            if (dec.buffered() != 0) throw std::runtime_error("truncated frame at EOF");
            return false;
        } else if (errno == EINTR) {
            continue;                                      // 被信号打断，重试
        } else if (errno == EAGAIN || errno == EWOULDBLOCK) {
            return true;                                   // 非阻塞 socket 已读空
        } else {
            throw std::system_error(errno, std::generic_category(), "recv");
        }
    }
}
```

- **大端移位解长度**：按字节移位拼出 `len`，不强转结构体指针，同时规避大小端差异、未对齐访问与严格别名问题。
- **必须先验长度上限 `kMaxFrame`**：长度字段来自外部网络流。这个解码器不按 `len` 预分配，坏长度不会立刻吃掉几 GiB，而是让 `buf_` 随到达数据不断膨胀，或因正文永远到不齐而卡死在半包状态。
- **上限之内的坏长度靠进度超时兜底**：错误长度只要小于 16 MiB 就能通过检查，仍会一直等正文；应给半包设定时限，超时未凑齐就断开重连。
- **抛异常即关闭连接**：遇到超长帧时，同一次 `feed` 里已解出的消息会随异常丢弃，坏字节也仍留在 `buf_`，再喂还会抛；若要保住前面的消息，改用回调逐条交付。
- **热路径不这样写**：示例每次调用都要分配 `vector` 和 `string`；低延迟场景用预分配缓冲区，通过回调交付 `std::span` 视图。
- **长度字段不一定在最前**：深交所 Binary 帧是 `MsgType(4) + BodyLength(4) + Body + Checksum(4)`，要先凑齐 8 字节包头，再按 `8 + BodyLength + 4` 算整帧长度，实现见 [订单簿项目 5.2 节](/zh/projects/orderbook-structure/)的 `decode_one_frame`。
- **流式语义独立于单次 `recv` 大小**：该解码器用 GCC 15.2 实测过将 4 条消息（含空消息与 300 B 消息）按每次 1、2、3、7、64、1000 B 切分喂入，还原结果全部一致。

## 6. 小包发送延迟：Nagle 算法与延迟确认

### 6.1 Nagle 算法：抑制在途小包 {#nagle}

- **痛点**：交互式写入每次只写 1–几字节，每个报文都要配 40 B 的 IP+TCP 首部，带宽利用率极低。
- **规则**：Linux 采用 Minshall 变体，只要连接上还有一个未确认的**小包**在途，后续新的小写入就暂存在发送缓冲区里，直到该确认返回，或者攒满 1 个 MSS 再统一发出；经典 Nagle 更严，只要有**任何**未确认数据就扣住小写入。

### 6.2 延迟确认（Delayed ACK）：合并 ACK {#delayed-ack}

- **痛点**：每收一个分段都立即回纯 ACK 会产生大量只有 40 B 首部的空报文。
- **规则**：接收方收到数据后延迟一小段时间再发 ACK（Linux 下约 40–200 ms，动态调整），等待本端应用恰好要回发响应时顺带捎带确认（piggyback），或等第二个分段到达后合并确认。
- **快速确认模式（quick-ACK）**：新连接初期 Linux 往往立即回 ACK，短测试里常常看不到延迟，连接跑久了才暴露。

### 6.3 两者叠加的 40 ms 卡顿与解法 {#nagle-delayed-ack}

1. **为什么会卡住 40 ms（写-写-读模式）**
   - **第一步**：客户端把一次请求拆成两次小写（先写请求头，再写请求体），请求头发出时路上无在途小包，立刻发出。
   - **第二步**：客户端紧接着写请求体，因为请求头尚未被 ACK，Nagle 把请求体扣在发送缓冲区里等待。
   - **第三步**：服务端只收到不完整的请求，应用层无法回复；内核没有业务回包可捎带 ACK，若此时处于延迟确认状态，ACK 会被押后至少约 40 ms。
   - **第四步**：延迟确认超时后服务端才回纯 ACK，客户端收到后才发请求体，这次请求就可能白白多出 40 ms 以上延迟。

2. **三种工程解法**
   - **关闭 Nagle（请求-响应/低延迟协议标配）**：设置 `TCP_NODELAY`，允许小包立刻发出（开启后程序应避免逐字节频繁 `write`）：

```cpp
int one = 1;
setsockopt(fd, IPPROTO_TCP, TCP_NODELAY, &one, sizeof one);   // 关闭 Nagle，小包立刻发出
```

   - **合并为一次写入**：在用户态把请求头与请求体拼进同一块缓冲，或使用 `writev` 分散聚集写一次提交给内核。
   - **批量发送场景用 `TCP_CORK`**：确实需要发送多段小数据拼成满包时，先置 `TCP_CORK` 暂存，写完后取消再统一刷新；忘记取消时，不满 1 个 MSS 的数据最多扣留 200 ms 也会发出。只想标记单次写入“后面还有”，可给 `send` 传 `MSG_MORE`。

## 7. 连接探活：TCP Keepalive 与应用层心跳

### 7.1 TCP Keepalive：内核层连接探测 {#keepalive}

- **半开连接痛点**：对端主机断电或网线断开时不会发出 FIN 或 RST，空闲连接在本端会一直停留在 `ESTABLISHED`。
- **内核探活机制与默认参数**：开启 `SO_KEEPALIVE` 后，内核在连接空闲达到阈值时发送探测报文，连续多次无回应则判定连接失效，唤醒阻塞中的读写并返回错误，也会触发 epoll 事件。Linux 默认值极保守（空闲 7200 s 起探，每 75 s 一次，共 9 次，合计 7875 s，约 2 小时 11 分），工程上必须按连接调短，下面的设置约 45 s 判定失效：

```cpp
int on = 1, idle = 30, intvl = 5, cnt = 3;
setsockopt(fd, SOL_SOCKET,  SO_KEEPALIVE,  &on,    sizeof on);
setsockopt(fd, IPPROTO_TCP, TCP_KEEPIDLE,  &idle,  sizeof idle);   // 空闲 30 s 开始探测
setsockopt(fd, IPPROTO_TCP, TCP_KEEPINTVL, &intvl, sizeof intvl);  // 每 5 s 探测一次
setsockopt(fd, IPPROTO_TCP, TCP_KEEPCNT,   &cnt,   sizeof cnt);    // 连续 3 次无响应断开
```

- **有未确认数据时看 `TCP_USER_TIMEOUT`**：Keepalive 只管空闲连接；已发数据迟迟未被确认时，失效判定走重传次数上限 `net.ipv4.tcp_retries2`，默认约 15 分钟。用 `TCP_USER_TIMEOUT`（单位毫秒）可直接限定未确认数据的最长等待时间，交易连接通常两者都设。

### 7.2 应用层心跳：业务存活与中间设备保活 {#heartbeat}

- **Keepalive 查不出进程僵死**：Keepalive 探测由对端操作系统内核直接响应；即便对端业务进程已经死锁或卡死在阻塞调用上，内核照样回复 ACK，连接看上去仍然正常。
- **中间设备空闲超时更短**：NAT 网关、防火墙与负载均衡器的会话表通常在几分钟无流量后就会回收空闲连接，远短于默认的 Keepalive 周期。
- **两者分工**：**Keepalive 检查的是传输层连接与对端内核栈是否可达；应用层心跳（周期 ping/pong）检查的是对端业务进程是否仍在正常处理请求，并持续刷新中间网络设备的会话状态**。
