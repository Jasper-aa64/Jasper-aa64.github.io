---
title: "高频交易系统架构：一条行情到一笔报单"
description: "高频量化（做市、套利这类逐笔触发）的系统：交易侧一条行情从网卡进来，经过行情接收、订单簿、策略、事前风控、订单管理、下单网关变成一笔报单，每段多久，关键路径为什么一个线程跑到底；投研侧的数据和回测难在哪；上线和盘中出事怎么办；各段由谁负责；和中低频逐项对比。"
date: 2026-12-08
slug: "hft-architecture"
chapter: "0"
categories: [Systems]
weight: 14
toc: true
---

这页讲高频：做市、套利这类策略，每条行情都可能触发一笔报单，从收到行情到发出报单要在几微秒内做完。按 bar 截面决策的中低频另见[中低频交易系统架构](/zh/ref/trading-architecture/)，两类的对比在本页[第 7 节](#vs-mid)。

高频公司的系统也分投研侧和交易侧，但重心在交易侧：

- **交易侧是一条热路径，看延迟。** 从收到行情到发出报单，全在一台机器、一个线程里做完，见第 1–3 节。
- **投研侧数据最大、回测最难，看吞吐和模拟得准不准。** 见第 4 节。

## 1. 交易侧：一条行情到一笔报单 {#map}

<svg viewBox="0 0 760 340" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="高频交易系统架构：交易所的组播行情经网卡进热线程，热线程里依次是行情接收、订单簿、策略、事前风控、订单管理、下单网关，报单经网卡发回交易所；回报从交易所回到下单网关，交给订单管理，再更新策略用的持仓；热线程把行情写进广播环，落盘、日志、监控在别的线程或进程里读。每个框下面标了开源框架 WonderTrader 里对应的模块：行情接收是 ParserAdapter，订单簿 WonderTrader 没有，策略是 WtUftEngine，事前风控和订单管理都在 TraderAdapter，下单网关是 TraderXTP 这类柜台接口，旁路是 EventNotifier 和单独的 WtDtCore 进程。" style="display:block;width:760px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .hf1bg  { fill: #fbfaf7; }
    .hf1ex  { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.3; }
    .hf1nic { fill: #f3efe6; stroke: #b8ab8c; stroke-width: 1.3; }
    .hf1hot { fill: none; stroke: #6f8f3f; stroke-width: 1.5; stroke-dasharray: 6 4; }
    .hf1box { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.5; }
    .hf1no  { fill: #fbfaf7; stroke: #6f8f3f; stroke-width: 1.5; stroke-dasharray: 4 3; }
    .hf1sd  { fill: none; stroke: #8c7a52; stroke-width: 1.3; stroke-dasharray: 5 4; }
    .hf1hd  { fill: #1c1b18; font-size: 13.5px; font-weight: 700; }
    .hf1ink { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .hf1sm  { fill: #6b6558; font-size: 11.5px; }
    .hf1wt  { fill: #2f62a3; font-size: 11px; font-family: ui-monospace, 'SFMono-Regular', Consolas, monospace; }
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
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1no { fill: #17161b; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1sd { stroke: #b8ab8c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1hd, :root:is([data-theme="dark"], [data-theme="black"]) .hf1ink { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1sm { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1wt { fill: #8ab8ff; }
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
  <rect class="hf1bg" x="0" y="0" width="760" height="340" rx="10"/>

  <rect class="hf1ex" x="16" y="80" width="86" height="210" rx="6"/>
  <text class="hf1ink" x="59" y="178" text-anchor="middle">交易所</text>
  <text class="hf1sm" x="59" y="198" text-anchor="middle">撮合</text>

  <rect class="hf1nic" x="122" y="62" width="22" height="246" rx="4"/>
  <text class="hf1sm" x="133" y="54" text-anchor="middle">网卡</text>

  <rect class="hf1hot" x="160" y="34" width="444" height="290" rx="10"/>
  <text class="hf1hd" x="174" y="58">热线程：绑一个隔离核，忙等轮询</text>

  <rect class="hf1box" x="176" y="80" width="120" height="70" rx="6"/>
  <text class="hf1ink" x="236" y="102" text-anchor="middle">行情接收</text>
  <text class="hf1sm" x="236" y="121" text-anchor="middle">解码、查缺口</text>
  <text class="hf1wt" x="236" y="140" text-anchor="middle">ParserAdapter</text>
  <rect class="hf1no" x="326" y="80" width="120" height="70" rx="6"/>
  <text class="hf1ink" x="386" y="102" text-anchor="middle">订单簿</text>
  <text class="hf1sm" x="386" y="121" text-anchor="middle">逐笔改盘口</text>
  <text class="hf1wt" x="386" y="140" text-anchor="middle">WonderTrader 无</text>
  <rect class="hf1box" x="476" y="80" width="120" height="70" rx="6"/>
  <text class="hf1ink" x="536" y="102" text-anchor="middle">策略</text>
  <text class="hf1sm" x="536" y="121" text-anchor="middle">算信号</text>
  <text class="hf1wt" x="536" y="140" text-anchor="middle">WtUftEngine</text>

  <rect class="hf1box" x="476" y="230" width="120" height="70" rx="6"/>
  <text class="hf1ink" x="536" y="252" text-anchor="middle">事前风控</text>
  <text class="hf1sm" x="536" y="271" text-anchor="middle">查限额</text>
  <text class="hf1wt" x="536" y="290" text-anchor="middle">TraderAdapter</text>
  <rect class="hf1box" x="326" y="230" width="120" height="70" rx="6"/>
  <text class="hf1ink" x="386" y="252" text-anchor="middle">订单管理</text>
  <text class="hf1sm" x="386" y="271" text-anchor="middle">在途单、状态</text>
  <text class="hf1wt" x="386" y="290" text-anchor="middle">TraderAdapter</text>
  <rect class="hf1box" x="176" y="230" width="120" height="70" rx="6"/>
  <text class="hf1ink" x="236" y="252" text-anchor="middle">下单网关</text>
  <text class="hf1sm" x="236" y="271" text-anchor="middle">编码、发出</text>
  <text class="hf1wt" x="236" y="290" text-anchor="middle">TraderXTP 等</text>

  <path class="hf1ln" d="M102 112 L174 112" marker-end="url(#hf1mh)"/>
  <path class="hf1ln" d="M296 112 L324 112" marker-end="url(#hf1mh)"/>
  <path class="hf1ln" d="M446 112 L474 112" marker-end="url(#hf1mh)"/>
  <path class="hf1ln" d="M556 150 L556 228" marker-end="url(#hf1mh)"/>
  <path class="hf1ln" d="M476 250 L448 250" marker-end="url(#hf1mh)"/>
  <path class="hf1ln" d="M326 250 L298 250" marker-end="url(#hf1mh)"/>
  <path class="hf1ln" d="M176 250 L104 250" marker-end="url(#hf1mh)"/>

  <path class="hf1rt" d="M102 278 L174 278" marker-end="url(#hf1mr)"/>
  <path class="hf1rt" d="M296 278 L324 278" marker-end="url(#hf1mr)"/>
  <path class="hf1rt" d="M420 230 L510 152" marker-end="url(#hf1mr)"/>

  <path class="hf1sl" d="M604 112 L626 112" marker-end="url(#hf1ms)"/>
  <rect class="hf1sd" x="628" y="80" width="118" height="70" rx="6"/>
  <text class="hf1ink" x="687" y="102" text-anchor="middle">广播环</text>
  <text class="hf1sm" x="687" y="121" text-anchor="middle">写一条就走</text>
  <text class="hf1wt" x="687" y="140" text-anchor="middle">EventNotifier</text>
  <path class="hf1sl" d="M687 150 L687 228" marker-end="url(#hf1ms)"/>
  <rect class="hf1sd" x="628" y="230" width="118" height="70" rx="6"/>
  <text class="hf1ink" x="687" y="252" text-anchor="middle">落盘、日志、监控</text>
  <text class="hf1sm" x="687" y="271" text-anchor="middle">别的线程或进程</text>
  <text class="hf1wt" x="687" y="290" text-anchor="middle">WtDtCore 进程</text>
</svg>

绿色虚线框是一个热线程，里面六步按顺序调用，中间不过队列。黑线是行情到报单，红色虚线是回报回来，棕色虚线是旁路。每个框最下面一行是开源框架 WonderTrader 里对应的模块，订单簿它没有，所以画成空框；对照和差别见 [1.4](#wondertrader)。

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

落盘、日志、监控都在旁路上：热线程只往广播环或队列里写一条就走，格式化、写盘、推送在别的线程或进程里做（[#4](/zh/posts/lock-free-queue-logger-micro-batching/)、[#5](/zh/posts/spmc-shared-memory-broadcast-ring/)）。不赶时间的读者隔一会读一批，别死循环盯着最新槽位，省得每条都把热线程要写的那一行抢走一次（[#5 1.6.3](/zh/posts/spmc-shared-memory-broadcast-ring/#163-读者该怎么等热路径盯着旁路攒着读)）。交易员的指令（启停、改参数、一键撤单）方向相反，经队列送进热线程，热线程在两条行情之间顺手读一下。

### 1.4 开源框架 WonderTrader 里各框对应的模块 {#wondertrader}

[WonderTrader](https://github.com/wondertrader/wondertrader) 是国内的 C++ 量化框架，MIT 许可，GitHub 上 6000 多 star。它有两个给高频用的引擎：

- **HFT 引擎（`WtHftEngine`）是通用版，README 自报延迟 1–2 微秒。** 行情交给策略之前，引擎的 `on_tick` 比 UFT 多做三件事：
  - 先调基类引擎 `WtEngine` 的 `on_tick`；
  - 检查引擎是否已就绪；
  - 策略订阅的是后复权价时，把行情拷一份，开、高、低和最新价乘上复权因子再交出去（前复权只给代码加后缀）。
- **UFT 引擎（`WtUftEngine`）是 0.9 版从核心库剥出来的极速版，只服务 C++ 策略，README 自报 200 纳秒以内。** 行情交给数据管理器缓存一份后，同一个指针直接交给策略，上面三件事都没有。

两个延迟数都是作者自己测的，差别取自两个引擎的 `on_tick` 源码。下表按 UFT 那条路对照：

| 图里的框 | WonderTrader 的模块 | 做什么 |
| --- | --- | --- |
| 行情接收 | 每个行情源一个 Parser（`ParserXTP`、`ParserHuaX`、`ParserOES` 等），外面包一层 `ParserAdapter` | Parser 接厂商 SDK 的回调，`ParserAdapter` 按快照、委托队列、逐笔委托、逐笔成交四种分别交给引擎 |
| 订单簿 | 无 | 逐笔直接交给策略，盘口要策略自己建 |
| 策略 | `WtUftEngine` 和策略上下文 `UftStraContext` | 引擎收到行情调策略的回调，策略直接调交易接口下单，中间不过队列 |
| 事前风控 | `TraderAdapter` | 见下面第 3 条 |
| 订单管理 | `TraderAdapter` | 记订单、成交、持仓、资金 |
| 下单网关 | 每个柜台一个 Trader（`TraderXTP`、`TraderHuaX`、`TraderOES`、`TraderYD` 等） | 接柜台的 SDK，把报单交出去，回报回调回来 |
| 广播环 | `EventNotifier` 经 `WtMsgQue` 发事件 | 成交、日志这类事件发给外部订阅，监控界面在配套的 Python 包 wtpy 里 |
| 落盘 | `WtDtCore` 单独一个进程 | 用 Parser 收行情、经 `WtDataStorage` 落盘，再经共享内存（`ShmCaster`）或 UDP（`UDPCaster`）转给策略进程 |

和本页通用架构的差别：

1. **行情和报单都接在厂商 SDK 后面。** 1.1 节第 2、3 步（收包、解码、查缺口）在它那里由厂商的 SDK 做，框架只拿 SDK 回调出来的结构体。
2. **没有订单簿。** 要完整盘口、排队位置，得自己拿逐笔建。
3. **事前风控只有几项**，都在 `TraderAdapter` 里：
   - 每个合约下单、撤单的总次数，和一段时间内的次数，超了就禁止再交易这个合约；
   - 当日开仓量上限，按 `ActionPolicyMgr` 配的规则；
   - 单笔太大就拆成几笔。
   
   自成交是收到成交回报以后才发现的，发现后禁掉这个合约，不是下单前拦。价格偏离、资金这类检查没有找到。UFT 版的 `TraderAdapter` 里，下单、撤单的次数检查被注释掉了。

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

**能这样分，是因为一只股票的状态只跟它自己有关。** 订单簿每只股票一本，盘口不均衡、价差、几个窗口的均值和波动率这类因子也只用这只股票的数据。所以订单簿、因子状态、策略状态都跟着股票走，分给哪个线程都行，线程之间不共享，也不加锁。

不跟着股票走的有四样：

- **序号和丢包检查**：序号在一个通道里连续编号，排序和查缺口只能在通道这一层做。
  - **例子**：通道里 A、B 两只股票共用一串序号，1001、1003、1005 是 A 的，1002、1004 是 B 的。只收 A 的线程看到 1001、1003、1005，分不清 1002 是丢了还是 B 的。
  - **丢了由收这个通道的线程自己处理**：丢的那条是哪只股票不知道，先把整个通道的订单簿标成不可信，补齐或用快照重建以后再恢复，不用通知别的线程。
- **委托表**：深圳的成交和撤单引用的是通道序号，“序号 → 委托”的表按通道建（[订单簿 4.3](/zh/posts/order-book-design/#lookup)）。
- **横截面因子**：全市场排名、行业动量要看很多只股票，放在旁路线程里汇总，算好写进共享内存给热线程读。
- **风控和资金**：总仓位、可用资金是全账户的。一种做法是给每个热线程分一份额度，各自在额度内下单，不够再向中心申请。

**一个通道太忙，可以让几个核各收一份。** 组播能被多个接收者同时收。每个核收完整的通道、自己查序号，只处理分给自己的股票，别的看一眼就丢。核之间不交接，代价是每个核都要把这个通道的每条消息过一遍。

### 3.3 状态只让一个线程写 {#single-writer}

订单簿、在途单、持仓都只由热线程改。监控要看，就读热线程发布出来的快照，不碰正在改的那份；快照怎么发才不会读到一半新一半旧，见 [#14](/zh/posts/prefetch-warmup-double-buffer/) 的双缓冲。

### 3.4 行情蜂拥：积压就是拿旧盘口报价 {#burst}

开盘、收盘、消息面的时候，消息量是平时的好几倍。只要每条要做的活比消息到来的间隔长，就开始积压：策略看到的盘口是几微秒前的，挂着的报价也是按旧盘口定的，容易被别人按过时的价格成交。

**一个线程管一个通道里的很多只股票，平时不吃亏。** 每条逐笔只对应一只股票，热线程平时在空转等包，来一条处理一条。只有关注的几只股票消息挨得很近，前一条没做完下一条就到了，后面的才排队。排在前面的如果是不关注的股票，看一眼就丢，只多几纳秒。

办法是让每条的活变少：

- **股票池外的只查序号**：不建订单簿，不算因子。
- **池内的每条都更新状态，只在需要时跑策略**：环形缓冲、累加和、EMA 这些 O(1) 的更新一条都不能漏，不然窗口会缺一段。读因子、跑策略可以一个包跑一次。
- **慢因子放旁路**：热线程只读结果。

还不够，就再分出一个通道线程，或者让几个核各收一份同一个通道（[3.2](#shard)）。积压深度要盯着，超过阈值就先撤掉挂单、暂停报价，追上以后再恢复。

### 3.5 开盘前预热 {#warmup}

刚开盘那几条行情最贵：代码和数据都不在缓存里，分支预测也还没学会。开盘前用假行情把整条路跑几遍，订单、消息对象在池里预先分配好，页面预先触碰过；盘中行情稀疏时，也定时跑一遍假数据，别让缓存被别的东西挤冷（[#14](/zh/posts/prefetch-warmup-double-buffer/)）。

### 3.6 绑核按 CPU 的核分组排：AMD 和 Intel 不一样 {#ccx}

- **AMD 把核分成一组一组（CCX），每组共用一块 L3。** 一组常见 8 个核、32 MB L3，EPYC 服务器上有十几组；Intel 的一颗 CPU 一般所有核共用一块 L3。
- **组内交接快，跨组慢几倍。** 同组走自己那块 L3，约 15–30 ns；跨组要绕片间互联，约 80–150 ns（[速查 2.6](/zh/ref/cpu-memory/#cross-core)）。
- **一个线程只用得上自己那组的 L3。** 工作集按一组的 32 MB 算，别按整颗 CPU 标的几百 MB 算。
- **所以上了 AMD 的机器，绑核按组排**：`lscpu -e` 里 L3 编号相同的核在一组；热线程和它的旁路读者放进同一组，不同通道的热线程可以分到别的组。
- **内存序上 AMD 和 Intel 一样，都是 x86 的 TSO。** 不一样的是 ARM：它是另一套指令集，弱内存序，acquire/release 要编成 `ldar`/`stlr`，在 x86 上碰巧对的代码换到 ARM 上可能出错（[#2](/zh/posts/memory-ordering-false-sharing-dependency-chains/)）。

## 4. 投研侧：数据最大，回测最难 {#research}

### 4.1 数据：逐笔加原始包，一年 TB 级 {#data}

- **研究用的是逐笔委托和成交，常常还要还原每一刻的订单簿。** A 股全市场一天几亿条逐笔，一年一千多亿条，TB 级。
- **很多公司还把收到的原始行情包原样录下来。** 回测和排查问题时按原速重放，和实盘收到的一模一样。
- **放不进一台机器的内存**：存在磁盘或分布式存储上，按交易日、按股票切开，分到多台机器上算（[回测平台第 3–5 节](/zh/ref/backtest-platform/#why)）。

### 4.2 回测：难在模拟自己的单子能不能成交 {#backtest}

- **历史里别人的单子已经定死了，自己的单子是加进去的。** 回测要判断它排在队列的哪个位置、前面的单子成交或撤掉了多少，才知道它什么时候能成交（[回测平台 2.3](/zh/ref/backtest-platform/#engine)）。
- **延迟也要模拟。** 实盘里从看到行情到报单到达交易所要几微秒到几十微秒，这段时间里盘口可能已经变了；回测不加延迟，结果会好得不真实。
- **所以高频的回测引擎通常按事件一条条走，不能按 bar 向量化。**

## 5. 实盘：上线前怎么验，盘中出事怎么办 {#live}

### 5.1 上线前：录像回放对上，再影子跑，最后小额放量 {#go-live}

1. **录像回放逐条对上**：拿实盘录下的原始行情包重放，订单簿每一步和交易所快照对上，策略每次决策和参考版本对上。
2. **影子模式**：接真实行情真跑，报单只记下来不发出去，看真实流量下的 tick-to-trade 分布和开盘积压。
3. **小额放量**：先用很小的仓位真发单，确认成交、回报、撤单都正常，再一步步放大。

### 5.2 盘中出了事：先撤单停报，原因盘后查 {#incidents}

1. **行情断档**：这只股票的订单簿不可信，撤掉它的挂单、停止对它报价，补齐以后再恢复。
2. **延迟突增、积压超阈值**：先撤单停报，见 [3.4](#burst)。
3. **下单网关断线**：断线期间发出去的单状态不确定。重连以后先向柜台或交易所查单，把在途单对齐，再恢复报单。
4. **风控触发或人工判断出问题**：一键撤掉所有挂单、停止报单（kill switch）。这个开关要在热线程之外也能触发。

盘中只做撤单、停报、告警；原因盘后拿录像重放复现。

## 6. 谁负责哪一段 {#teams}

下面是常见的分法，不是标准。小团队里一个人从行情管到下单网关很常见，大公司分得更细。

| 一段 | 常见归属 |
|---|---|
| 行情接收、订单簿（1.1 第 3–4 步） | 行情组：懂各交易所的协议和规则，交给策略一本建好的订单簿 |
| 策略（1.1 第 5 步） | 策略组：研究员加开发 |
| 订单管理、下单网关、回报（1.1 第 7–8 步、1.2） | 交易接入组（也叫执行组） |
| 事前风控（1.1 第 6 步） | 单独一组，或由交易接入组兼着 |
| 网卡、绑核、时钟同步、延迟监控 | 基础设施组 |
| 把解码甚至发单放进网卡上的 FPGA | FPGA 组，大公司才有 |

### 6.1 行情接入和交易接入：一个难在吞吐，一个难在正确 {#md-vs-order}

两边都在和交易所打交道：解二进制协议、管连接、靠序号保证不丢，有的公司合成一个组。难点却不一样。一条消息的延迟是在队列里等的时间加上处理它的时间，两边差在“等”这一项：行情多快到由市场定，报单多快发由自己定。

- **行情：消息多快到不由自己控制，突发时就会排队。**
  - 订阅的是整个通道，大部分股票和策略无关，但每条至少要解开消息头、检查序号。
  - 消息不能跳过：逐笔重建订单簿时少处理一条，订单簿就错了；序号也要每条都查，才能发现丢包。
  - 单条处理时间一旦超过消息之间的间隔，队列就变长，关心的那只股票的那一条可能排在一串无关消息后面（[3.4](#burst)）。
  - 所以要压每一条的处理时间，而且在最忙的时候也压得住，难在高吞吐下的尾延迟。
- **报单：消息多快发由自己控制，平时几乎不排队。**
  - 只有策略决定交易时才发，数量比行情少几个数量级，交易所对每秒报单数也有限制。
  - 延迟基本就是这一笔本身的处理时间：报文模板提前填好，路径上只改价格和数量。
  - 难在不能出错：每笔单都对应真实的资金，不能丢，也不能重复发；订单状态要一直和交易所对得上，断线后先对账才能继续报单（[5.2](#incidents)）。

## 7. 和中低频对比 {#vs-mid}

| | 高频（本页） | 中低频（[另一页](/zh/ref/trading-architecture/)） |
|---|---|---|
| 什么时候决策 | 每条行情都可能触发 | 每根 bar 截面打一次分，一根 bar 3 秒到一天 |
| 延迟要求 | tick-to-trade 几 µs | 毫秒到秒 |
| 行情从哪来 | 托管机房里收交易所组播 | 券商 SDK 或数据商的 TCP 推送 |
| 交易侧关键路径 | 一个线程从收包跑到发单 | 分片线程算盘口和因子，汇合后排名打分 |
| 多核怎么用 | 按通道分，线程之间不交接 | 按股票分片，截面处汇合 |
| 订单簿 | 核心，每条逐笔都要改 | 因子的输入之一 |
| 典型策略 | 做市、套利 | 多因子选股、TWAP 拆单 |
| 投研数据 | 逐笔加原始包，TB 级 | 日线到快照，按天读进内存；逐笔才上 TB |
| 回测难在哪 | 排队位置、能不能成交、延迟怎么模拟 | 数据量和实验多，要分到多台机器跑；研究、回测、实盘逐值一致 |
| 出事先做什么 | 立刻撤单停报 | 停这只股票，状态追回来再恢复 |
| 硬件 | 内核旁路网卡、FPGA、隔离核忙等 | 普通服务器，看重吞吐 |
| 交易后台 | 有，但不是重点 | 交易员配置策略、看持仓的服务和界面，是一大块工作 |
