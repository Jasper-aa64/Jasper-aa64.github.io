---
title: "高频交易系统架构：一条行情到一笔报单"
description: "高频（做市、套利这类逐笔触发）的交易系统：一条行情从网卡进来，经过行情接收、订单簿、策略、事前风控、订单管理、下单网关变成一笔报单，各段是谁负责、大概多久；关键路径为什么一个线程跑到底；上线和盘中出事怎么办；AMD 和 Intel 差在哪；和中低频系统逐项对比。"
date: 2026-12-08
slug: "hft-architecture"
weight: 14
toc: true
---

这页讲高频的交易系统：做市、套利这类，每条行情都可能触发一笔报单，从收到行情到发出报单要在几微秒内做完。按 bar 截面打分的中低频系统另见[中低频交易系统架构](/zh/ref/trading-architecture/)，两者的对比在本页[第 6 部分](#vs-mid)。

1. [架构地图](#map)：一条行情变成一笔报单，经过哪些步骤，每一步谁负责。
2. [时间](#numbers)：tick-to-trade 拆成几段，每段大概多久。
3. [怎么切](#rules)：为什么关键路径一个线程跑到底，多核怎么用。
4. [实盘](#live)：上线前怎么验，盘中出事怎么办。
5. [AMD 和 Intel](#ccx)：差在核分组，绑核要按组排；内存序一样。
6. [和中低频对比](#vs-mid)：逐项列出两类系统哪里不一样。

## 1. 架构地图：一条行情到一笔报单 {#map}

<svg viewBox="0 0 760 330" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="高频交易系统架构：交易所的组播行情经网卡进热线程，热线程里依次是行情接收、订单簿、策略、事前风控、订单管理、下单网关，报单经网卡发回交易所；回报从交易所回到下单网关，交给订单管理，再更新策略用的持仓；热线程把行情写进广播环，落盘、日志、监控在别的线程或进程里读。" style="display:block;width:760px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .hf1bg  { fill: #fbfaf7; }
    .hf1ex  { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.3; }
    .hf1nic { fill: #f3efe6; stroke: #b8ab8c; stroke-width: 1.3; }
    .hf1hot { fill: none; stroke: #6f8f3f; stroke-width: 1.5; stroke-dasharray: 6 4; }
    .hf1box { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.5; }
    .hf1sd  { fill: none; stroke: #8c7a52; stroke-width: 1.3; stroke-dasharray: 5 4; }
    .hf1hd  { fill: #1c1b18; font-size: 13.5px; font-weight: 700; }
    .hf1ink { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .hf1sm  { fill: #6b6558; font-size: 11.5px; }
    .hf1ln  { stroke: #4a463d; stroke-width: 1.5; fill: none; }
    .hf1rt  { stroke: #c0392b; stroke-width: 1.4; fill: none; stroke-dasharray: 5 3; }
    .hf1sl  { stroke: #8c7a52; stroke-width: 1.3; fill: none; stroke-dasharray: 5 4; }
    .hf1ah  { fill: #4a463d; }
    .hf1ar  { fill: #c0392b; }
    .hf1as  { fill: #8c7a52; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1ex { fill: #23262c; stroke: #3f4650; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1nic { fill: #2a2721; stroke: #6b6250; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1hot { stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1box { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1sd { stroke: #b8ab8c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1hd, :root:is([data-theme="dark"], [data-theme="black"]) .hf1ink { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1sm { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1ln { stroke: #c3bfcc; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1ah { fill: #c3bfcc; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1rt { stroke: #ff7b72; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1ar { fill: #ff7b72; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1sl { stroke: #b8ab8c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1as { fill: #b8ab8c; }
  </style>
  <defs>
    <marker id="hf1mh" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="hf1ah"/></marker>
    <marker id="hf1mr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="hf1ar"/></marker>
    <marker id="hf1ms" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="hf1as"/></marker>
  </defs>
  <rect class="hf1bg" x="0" y="0" width="760" height="330" rx="10"/>

  <rect class="hf1ex" x="16" y="80" width="86" height="196" rx="6"/>
  <text class="hf1ink" x="59" y="172" text-anchor="middle">交易所</text>
  <text class="hf1sm" x="59" y="192" text-anchor="middle">撮合</text>

  <rect class="hf1nic" x="122" y="62" width="22" height="232" rx="4"/>
  <text class="hf1sm" x="133" y="54" text-anchor="middle">网卡</text>

  <rect class="hf1hot" x="160" y="34" width="444" height="280" rx="10"/>
  <text class="hf1hd" x="174" y="58">热线程：绑一个隔离核，忙等轮询</text>

  <rect class="hf1box" x="176" y="80" width="120" height="56" rx="6"/>
  <text class="hf1ink" x="236" y="104" text-anchor="middle">行情接收</text>
  <text class="hf1sm" x="236" y="124" text-anchor="middle">解码、查缺口</text>
  <rect class="hf1box" x="326" y="80" width="120" height="56" rx="6"/>
  <text class="hf1ink" x="386" y="104" text-anchor="middle">订单簿</text>
  <text class="hf1sm" x="386" y="124" text-anchor="middle">逐笔改盘口</text>
  <rect class="hf1box" x="476" y="80" width="120" height="56" rx="6"/>
  <text class="hf1ink" x="536" y="104" text-anchor="middle">策略</text>
  <text class="hf1sm" x="536" y="124" text-anchor="middle">算信号</text>

  <rect class="hf1box" x="476" y="220" width="120" height="56" rx="6"/>
  <text class="hf1ink" x="536" y="244" text-anchor="middle">事前风控</text>
  <text class="hf1sm" x="536" y="264" text-anchor="middle">查限额</text>
  <rect class="hf1box" x="326" y="220" width="120" height="56" rx="6"/>
  <text class="hf1ink" x="386" y="244" text-anchor="middle">订单管理</text>
  <text class="hf1sm" x="386" y="264" text-anchor="middle">在途单、状态</text>
  <rect class="hf1box" x="176" y="220" width="120" height="56" rx="6"/>
  <text class="hf1ink" x="236" y="244" text-anchor="middle">下单网关</text>
  <text class="hf1sm" x="236" y="264" text-anchor="middle">编码、发出</text>

  <path class="hf1ln" d="M102 108 L174 108" marker-end="url(#hf1mh)"/>
  <path class="hf1ln" d="M296 108 L324 108" marker-end="url(#hf1mh)"/>
  <path class="hf1ln" d="M446 108 L474 108" marker-end="url(#hf1mh)"/>
  <path class="hf1ln" d="M556 136 L556 218" marker-end="url(#hf1mh)"/>
  <path class="hf1ln" d="M476 240 L448 240" marker-end="url(#hf1mh)"/>
  <path class="hf1ln" d="M326 240 L298 240" marker-end="url(#hf1mh)"/>
  <path class="hf1ln" d="M176 240 L104 240" marker-end="url(#hf1mh)"/>

  <path class="hf1rt" d="M102 262 L174 262" marker-end="url(#hf1mr)"/>
  <path class="hf1rt" d="M296 262 L324 262" marker-end="url(#hf1mr)"/>
  <path class="hf1rt" d="M420 220 L510 138" marker-end="url(#hf1mr)"/>

  <path class="hf1sl" d="M604 108 L626 108" marker-end="url(#hf1ms)"/>
  <rect class="hf1sd" x="628" y="80" width="118" height="56" rx="6"/>
  <text class="hf1ink" x="687" y="104" text-anchor="middle">广播环</text>
  <text class="hf1sm" x="687" y="124" text-anchor="middle">写一条就走</text>
  <path class="hf1sl" d="M687 136 L687 218" marker-end="url(#hf1ms)"/>
  <rect class="hf1sd" x="628" y="220" width="118" height="56" rx="6"/>
  <text class="hf1ink" x="687" y="244" text-anchor="middle">落盘、日志、监控</text>
  <text class="hf1sm" x="687" y="264" text-anchor="middle">别的线程或进程</text>
</svg>

绿色虚线框是一个热线程，里面六步按顺序调用，中间不过队列。黑线是行情到报单，红色虚线是回报回来，棕色虚线是旁路。

### 1.1 一条行情的路：行情 → 报单 {#tick}

1. **交易所撮合以后，把行情按通道组播出来**：很多交易所发 A、B 两路内容相同的流，防止一路丢包。机器放在交易所的托管机房里，离得越近越快（[行情接入 2.4](/zh/interview/market-access/#colo)）。
2. **网卡收包，程序绕过内核直接读**：用 ef_vi、Onload、DPDK 这类内核旁路，程序忙等轮询网卡的收包队列，不过中断、不过内核协议栈（[行情接入 2.5](/zh/interview/market-access/#recv)）。
3. **行情接收：解码、仲裁、查缺口**：
   - 解码交易所的二进制协议，转成自己的结构；
   - A、B 两路取先到的那份，后到的丢掉；
   - 按通道序号查缺口，缺了去重建通道补，补齐之前这只股票的订单簿标成不可信（[A 股行情 3.2](/zh/ref/a-share-market/#gaps)、[行情接入 2.2](/zh/interview/market-access/#seq)）。
4. **订单簿：逐笔委托、成交、撤单改这只股票的盘口**：每一条都要改，改完盘口立刻可读（[A 股行情第 5 节](/zh/ref/a-share-market/#book)）。
5. **策略：盘口一变就重算信号**：决定挂单、撤单还是吃单。做市看自己的报价是不是该挪，套利看几条腿的价差。
6. **事前风控：发单前逐笔检查**：单笔数量、价格偏离、持仓和资金上限、会不会和自己的挂单成交。全在内存里查表，过了才发。
7. **订单管理：登记这笔单**：分配本地编号，记进在途单，状态是“已发出”。
8. **下单网关：编码成交易所或柜台的协议，从网卡发出去**：国内一般经券商放在机房里的极速柜台，国外常直连交易所（[行情接入 3.4](/zh/interview/market-access/#trade-gateway)）。

第 3 到 8 步在同一个线程里做完，一个函数接一个函数调下去，见 [3.1](#run-to-completion)。

### 1.2 一笔回报的路：成交 → 持仓 → 策略 {#fill}

1. **交易所回报经下单网关进来**：确认、成交、撤单都算。热线程一边轮询行情，一边轮询回报的连接。
2. **订单管理更新这笔单的状态**：已报、部分成交、全部成交、已撤。
3. **持仓和风控额度跟着变**：下一条行情进来时，策略和风控用的就是新的持仓。

### 1.3 旁路：慢了也不能拖住热路径 {#side}

落盘、日志、监控都在旁路上：热线程只往广播环或队列里写一条就走，格式化、写盘、推送在别的线程或进程里做（[#4](/zh/posts/lock-free-queue-logger-micro-batching/)、[#5](/zh/posts/spmc-shared-memory-broadcast-ring/)）。交易员的指令（启停、改参数、一键撤单）方向相反，经队列送进热线程，热线程在两条行情之间顺手读一下。

### 1.4 谁负责哪一段 {#teams}

下面是常见的分法，不是标准。小团队里一个人从行情管到下单网关很常见，大公司分得更细。

| 一段 | 常见归属 |
|---|---|
| 行情接收、订单簿（第 3–4 步） | 行情组：懂各交易所的协议和规则，交给策略一本建好的订单簿 |
| 策略（第 5 步） | 策略组：研究员加开发 |
| 订单管理、下单网关、回报（第 7–8 步、1.2） | 交易接入组（也叫执行组） |
| 事前风控（第 6 步） | 单独一组，或由交易接入组兼着 |
| 网卡、绑核、时钟同步、延迟监控 | 基础设施组 |
| 把解码甚至发单放进网卡上的 FPGA | FPGA 组，大公司才有 |

### 1.5 文章索引：每一步在哪篇讲过 {#posts}

| 一步 | 文章 |
|---|---|
| 托管机房、内核旁路、FPGA、简化的 feed handler 代码 | [行情接入第 2.4–2.6 节](/zh/interview/market-access/#path) |
| A 股逐笔的序号、缺口、订单簿怎么合成 | [A 股行情第 3、5 节](/zh/ref/a-share-market/#seq) |
| 热线程绑隔离核、中断别打到热核 | [#1 CPU 隔离与 NUMA](/zh/posts/cpu-affinity-core-isolation-numa/) |
| 跨核交接为什么要几十纳秒 | [#2 内存序与缓存行](/zh/posts/memory-ordering-false-sharing-dependency-chains/) · [速查 2.6](/zh/ref/cpu-memory/#cross-core) |
| 热路径不现分配内存（订单、消息对象） | [#3 内存池与分配器](/zh/posts/hot-path-memory-allocators/) |
| 旁路的队列、异步日志 | [#4 无锁队列与 Micro-Batching](/zh/posts/lock-free-queue-logger-micro-batching/) |
| 广播环 | [#5 SPMC 广播环](/zh/posts/spmc-shared-memory-broadcast-ring/) |
| 开盘前预热、给监控发快照 | [#14 预取、预热与双缓冲](/zh/posts/prefetch-warmup-double-buffer/) |
| 柜台、交易网关 | [行情接入第 3 节](/zh/interview/market-access/#counter) |

## 2. 时间：tick-to-trade 拆成几段 {#numbers}

**tick-to-trade**：从网卡收到一个行情包，到网卡发出对应的报单包，中间经过的时间。它只算本机这一段，不含交易所和网络。

下面都是常见量级，帮助判断该抠哪一段，不对应哪套系统。

| 一段 | 大约多久 | 说明 |
|---|---|---|
| 交易所 → 本机网卡 | 托管机房：几 µs | 机房外经供应商转发要到毫秒 |
| 网卡 → 程序拿到包 | 内核旁路约 1 µs；走内核协议栈约 5–10 µs | 内核协议栈要过中断、拷贝、系统调用 |
| 解码一条行情 | 约 0.1–1 µs | 看协议格式 |
| 改订单簿 | 几十到几百 ns | 看数据结构和缓存命中 |
| 策略和风控 | 几百 ns 到几 µs | 都在内存里算 |
| 编码、发出报单 | 约 1 µs | 内核旁路发送 |
| **软件 tick-to-trade 合计** | **几 µs** | 放进 FPGA 能做到 1 µs 以内 |
| 跨核交接一次 | 约 20–100 ns | 一条缓存行从一个核搬到另一个核（[速查 2.1](/zh/ref/cpu-memory/#latency)） |
| 报单到交易所、拿回回报 | 往返几十到几百 µs | 网络和撮合，自己能优化的不多 |

这张表说明一件事：整条只有几微秒，跨核交接一次几十纳秒就占了百分之几，再加上抖动，所以关键路径上不交接（[3.1](#run-to-completion)）。

## 3. 怎么切 {#rules}

### 3.1 关键路径一个线程跑到底，队列只放旁路 {#run-to-completion}

收包、解码、改订单簿、算信号、查风控、发单放在同一个线程里，一个函数接一个函数调下去，数据一直留在这个核的缓存里。每过一次线程之间的队列，就是一次跨核搬运，几十纳秒，外加一份抖动；所以队列只用来把落盘、日志、监控这些慢活甩出去。

这个线程绑一个隔离核，忙等轮询，不睡眠：睡下去再被唤醒要几微秒，比整条 tick-to-trade 还长（[#1](/zh/posts/cpu-affinity-core-isolation-numa/)）。再快一档，是把解码甚至发单放进网卡上的 FPGA，软件只设参数（[行情接入 2.4](/zh/interview/market-access/#fpga)）。

### 3.2 多核按通道分，一个通道只归一个线程 {#shard}

一个线程收不过来所有通道，就按通道分给几个热线程，每个线程绑一个核。交易所本来就按通道发，同一只股票只在一个通道里，所以一只股票的消息天然只到一个线程，顺序不会乱，线程之间不用交接。

要一起看的股票（比如套利的几条腿）所在的通道，交给同一个线程收；分在两个线程就要跨核交接，热路径上多出几十纳秒。

### 3.3 状态只让一个线程写 {#single-writer}

订单簿、在途单、持仓都只由热线程改。监控要看，就读热线程发布出来的快照，不碰正在改的那份；快照怎么发才不会读到一半新一半旧，见 [#14](/zh/posts/prefetch-warmup-double-buffer/) 的双缓冲。

### 3.4 行情蜂拥：积压就是拿旧盘口报价 {#burst}

开盘、收盘、消息面的时候，消息量是平时的好几倍。只要每条要做的活比消息到来的间隔长，就开始积压：策略看到的盘口是几微秒前的，挂着的报价也是按旧盘口定的，容易被别人按过时的价格成交。

办法是让每条的活变少，或者再分出一个通道线程。积压深度要盯着，超过阈值就先撤掉挂单、暂停报价，追上以后再恢复。

### 3.5 旁路不许拖住热路径 {#side-rule}

热线程打日志、交给落盘，只往队列或环里写一条就走（[#4](/zh/posts/lock-free-queue-logger-micro-batching/)）；格式化、写盘、推送都在别的线程。不赶时间的读者不要死循环盯着最新槽位，隔一会读一批，省得每条都把生产者要写的那一行抢走一次（[#5 1.6.3](/zh/posts/spmc-shared-memory-broadcast-ring/#163-读者该怎么等热路径盯着旁路攒着读)）。

### 3.6 开盘前预热 {#warmup}

刚开盘那几条行情最贵：代码和数据都不在缓存里，分支预测也还没学会。开盘前用假行情把整条路跑几遍，订单、消息对象在池里预先分配好，页面预先触碰过；盘中行情稀疏时，也定时跑一遍假数据，别让缓存被别的东西挤冷（[#14](/zh/posts/prefetch-warmup-double-buffer/)）。

## 4. 实盘：上线前怎么验，盘中出事怎么办 {#live}

### 4.1 上线前：录像回放对上，再影子跑，最后小额放量 {#go-live}

1. **录像回放逐条对上**：拿实盘录下的原始行情包重放，订单簿每一步和交易所快照对上，策略每次决策和参考版本对上。
2. **影子模式**：接真实行情真跑，报单只记下来不发出去，看真实流量下的 tick-to-trade 分布和开盘积压。
3. **小额放量**：先用很小的仓位真发单，确认成交、回报、撤单都正常，再一步步放大。

### 4.2 盘中出了事：先撤单停报，原因盘后查 {#incidents}

1. **行情断档**：这只股票的订单簿不可信，撤掉它的挂单、停止对它报价，补齐以后再恢复。
2. **延迟突增、积压超阈值**：先撤单停报，见 [3.4](#burst)。
3. **下单网关断线**：断线期间发出去的单状态不确定。重连以后先向柜台或交易所查单，把在途单对齐，再恢复报单。
4. **风控触发或人工判断出问题**：一键撤掉所有挂单、停止报单（kill switch）。这个开关要在热线程之外也能触发。

盘中只做撤单、停报、告警；原因盘后拿录像重放复现。

## 5. AMD 和 Intel：差在核分组，不在内存序 {#ccx}

1. **AMD 把核分成一组一组（CCX），每组共用一块 L3**
   - **Intel 的一颗 CPU，一般所有核共用一块 L3**：随便挑两个核，交接的代价差不多。
   - **AMD 一组常见 8 个核、32 MB L3**：EPYC 服务器上有十几组。
2. **组内交接快，跨组慢几倍**
   - **交接要把一条缓存行从一个核搬到另一个核**：走的是两个核共用的那层缓存（[速查 2.6](/zh/ref/cpu-memory/#cross-core)）。
   - **同组走自己那块 L3，约 15–30 ns；跨组要绕片间互联，约 80–150 ns**。
   - **一个线程只用得上自己那组的 L3**：EPYC 标着几百 MB，工作集能放下的只有那一组的 32 MB。
3. **内存序上，AMD 和 Intel 一样；不一样的是 ARM**
   - **AMD 和 ARM 不是一类东西**：AMD 是一家做 CPU 的公司，和 Intel 一样做 x86 的 CPU，同一个可执行文件两家的机器都能跑；ARM 是另一套指令集，手机、苹果 M 系列、AWS Graviton 用的都是它，x86 的程序要重新编译才能跑。

     | | 是什么 | 指令集 | 内存序 |
     |---|---|---|---|
     | Intel | 做 CPU 的公司 | x86-64 | TSO |
     | AMD | 做 CPU 的公司 | x86-64 | TSO |
     | ARM | 指令集，授权给苹果、高通、亚马逊等公司做芯片 | AArch64 | 弱内存序 |

   - **内存序跟着指令集走，不跟着厂商走**：AMD 和 Intel 都是 x86，内存模型都是 TSO，acquire/release 编出来都是普通的 `mov`，同一份代码不用为 AMD 另写。
   - **ARM 是弱内存序**：acquire/release 要编成 `ldar`/`stlr`；内存序写错的代码，在 x86 上可能碰巧是对的，换到 ARM 上才出错。

> **上了 AMD 的机器，绑核按组排**
> - **先看分组**：`lscpu -e` 里 L3 编号相同的核在一组，或者用 `lstopo` 画出来。
> - **互相交接的线程放进同一组**：热线程和它的旁路读者。
> - **不交接的分到别的组**：不同通道的热线程之间不交接（[3.2](#shard)），可以分开放。
> - **工作集按一组的 L3 算**：别按整颗 CPU 标的总量算。

## 6. 和中低频对比 {#vs-mid}

| | 高频（本页） | 中低频（[另一页](/zh/ref/trading-architecture/)） |
|---|---|---|
| 什么时候决策 | 每条行情都可能触发 | 每根 bar 截面打一次分 |
| 延迟要求 | tick-to-trade 几 µs | 毫秒到秒 |
| 行情从哪来 | 托管机房里收交易所组播 | 券商 SDK 或数据商的 TCP 推送 |
| 关键路径 | 一个线程从收包跑到发单 | 分片线程算盘口和因子，汇合后排名打分 |
| 多核怎么用 | 按通道分，线程之间不交接 | 按股票分片，截面处汇合 |
| 订单簿 | 核心，每条逐笔都要改 | 因子的输入之一 |
| 典型策略 | 做市、套利 | 多因子选股、TWAP 拆单 |
| 回测难在哪 | 排队位置、能不能成交、延迟怎么模拟 | 研究、回测、实盘逐值一致 |
| 出事先做什么 | 立刻撤单停报 | 停这只股票，状态追回来再恢复 |
| 硬件 | 内核旁路网卡、FPGA、隔离核忙等 | 普通服务器，看重吞吐 |
