---
title: "中低频交易系统架构：投研侧、交易侧、交易后台"
description: "中低频量化（多因子选股、大单拆单这类按 bar 截面决策）的系统分三块：投研侧用历史数据研究因子和回测，看吞吐；交易侧盘中按策略下单，看稳定；交易后台给交易员配置和监控。每块里数据怎么走、线程怎么分、实盘和回测差在哪、盘中出事怎么办、各块由谁负责。高频另有一页。"
date: 2026-10-20
lastmod: 2026-12-08
slug: "trading-architecture"
chapter: "0"
categories: [Systems]
weight: 15
toc: true
math: true
---

中低频指多因子选股、大单拆单这类策略：按 bar 截面决策，一根 bar 从 3 秒到一天：只用快照，最快也是 3 秒一次；用逐笔的因子边来边累加，也按 3 秒或 1 分钟结算一次。从收到行情到发出报单有毫秒到秒的余量。这类公司的系统分三块，各自看重的东西不一样：

- **投研侧：用历史数据研究因子和策略，看吞吐。** 一次能跑完多少数据，研究员要等多久。
- **交易侧：盘中按策略下单，看稳定和正确。** 不下错单、不漏单；延迟到毫秒级就够。
- **交易后台：交易员配置策略、看持仓和下单记录的那一层。** 它不下单，也不决定买卖。

逐笔触发、微秒级的高频系统另见[高频交易系统架构](/zh/ref/hft-architecture/)，两类系统的对比在那页[最后一节](/zh/ref/hft-architecture/#vs-mid)。

## 1. 全景：三块各做什么，怎么连起来 {#map}

<svg viewBox="0 0 760 420" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="中低频量化系统的三块。投研侧：历史数据存在文件或列存数据库里，因子计算用和实盘同一份 C++ 代码，回测和批量回算按交易日切任务分到多台机器，研究员看结果定因子和策略。交易侧：交易所的行情经券商或数据商的 SDK 推给行情程序，策略引擎算因子、按 bar 截面打分，经风控和订单管理交给券商柜台报到交易所，回报原路回来。交易后台：交易员在前端配置策略、看持仓，后台服务存配置、和策略引擎互发消息，数据存进数据库。行情程序把实盘行情录下来，成为投研的历史数据。框里标了开源框架 WonderTrader 对应的模块：历史数据 WtDataStorage，回测 WtBtCore，行情程序 ParserAdapter，策略引擎 WtSelEngine 和 WtCtaEngine，风控和订单管理 WtExecMgr 和 TraderAdapter，柜台接口 TraderXTP 等。" style="display:block;width:760px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .mf1bg  { fill: #fbfaf7; }
    .mf1pn  { fill: none; stroke: #b9b2a2; stroke-width: 1.2; stroke-dasharray: 6 4; }
    .mf1r   { fill: #eef1f4; stroke: #8aa1b8; stroke-width: 1.4; }
    .mf1t   { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.4; }
    .mf1b   { fill: #f3efe6; stroke: #b8ab8c; stroke-width: 1.4; }
    .mf1hd  { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .mf1ink { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .mf1sm  { fill: #6b6558; font-size: 11.5px; }
    .mf1wt  { fill: #2f62a3; font-size: 11px; font-family: ui-monospace, 'SFMono-Regular', Consolas, monospace; }
    .mf1ln  { stroke: #4a463d; stroke-width: 1.5; fill: none; }
    .mf1rt  { stroke: #c0392b; stroke-width: 1.4; fill: none; stroke-dasharray: 5 3; }
    .mf1x   { stroke: #8c7a52; stroke-width: 1.4; fill: none; stroke-dasharray: 5 4; }
    .mf1ah  { fill: #4a463d; }
    .mf1ar  { fill: #c0392b; }
    .mf1ax  { fill: #8c7a52; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1pn { stroke: #5a5648; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1r { fill: #1d2833; stroke: #5d7a96; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1t { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1b { fill: #2a2721; stroke: #8c7f64; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1hd, :root:is([data-theme="dark"], [data-theme="black"]) .mf1ink { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1sm { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1wt { fill: #8ab8ff; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1ln { stroke: #c3bfcc; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1ah { fill: #c3bfcc; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1rt { stroke: #ff7b72; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1ar { fill: #ff7b72; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1x { stroke: #b8ab8c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mf1ax { fill: #b8ab8c; }
  </style>
  <defs>
    <marker id="mf1mh" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="mf1ah"/></marker>
    <marker id="mf1mr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="mf1ar"/></marker>
    <marker id="mf1mx" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="mf1ax"/></marker>
  </defs>
  <rect class="mf1bg" x="0" y="0" width="760" height="420" rx="10"/>

  <rect class="mf1pn" x="14" y="12" width="234" height="396" rx="10"/>
  <text class="mf1hd" x="131" y="34" text-anchor="middle">投研侧：看吞吐</text>
  <rect class="mf1pn" x="264" y="12" width="236" height="396" rx="10"/>
  <text class="mf1hd" x="382" y="34" text-anchor="middle">交易侧：看稳定</text>
  <rect class="mf1pn" x="516" y="12" width="230" height="396" rx="10"/>
  <text class="mf1hd" x="631" y="34" text-anchor="middle">交易后台</text>

  <rect class="mf1r" x="30" y="52" width="200" height="64" rx="6"/>
  <text class="mf1ink" x="130" y="73" text-anchor="middle">历史数据</text>
  <text class="mf1sm" x="130" y="92" text-anchor="middle">文件或列存数据库</text>
  <text class="mf1wt" x="130" y="109" text-anchor="middle">WtDataStorage</text>
  <rect class="mf1r" x="30" y="144" width="200" height="64" rx="6"/>
  <text class="mf1ink" x="130" y="170" text-anchor="middle">因子计算</text>
  <text class="mf1sm" x="130" y="189" text-anchor="middle">和实盘同一份 C++</text>
  <rect class="mf1r" x="30" y="236" width="200" height="64" rx="6"/>
  <text class="mf1ink" x="130" y="257" text-anchor="middle">回测、批量回算</text>
  <text class="mf1sm" x="130" y="276" text-anchor="middle">按交易日切，分到多台机器</text>
  <text class="mf1wt" x="130" y="293" text-anchor="middle">WtBtCore（单机回测）</text>
  <rect class="mf1r" x="30" y="328" width="200" height="64" rx="6"/>
  <text class="mf1ink" x="130" y="354" text-anchor="middle">研究员</text>
  <text class="mf1sm" x="130" y="373" text-anchor="middle">看结果，定因子和策略</text>
  <path class="mf1ln" d="M130 116 L130 142" marker-end="url(#mf1mh)"/>
  <path class="mf1ln" d="M130 208 L130 234" marker-end="url(#mf1mh)"/>
  <path class="mf1ln" d="M130 300 L130 326" marker-end="url(#mf1mh)"/>

  <rect class="mf1t" x="284" y="52" width="196" height="44" rx="6"/>
  <text class="mf1ink" x="382" y="79" text-anchor="middle">券商或数据商的 SDK</text>
  <rect class="mf1t" x="284" y="108" width="196" height="44" rx="6"/>
  <text class="mf1ink" x="382" y="126" text-anchor="middle">行情程序</text>
  <text class="mf1wt" x="382" y="144" text-anchor="middle">Parser、ParserAdapter</text>
  <rect class="mf1t" x="284" y="164" width="196" height="62" rx="6"/>
  <text class="mf1ink" x="382" y="183" text-anchor="middle">策略引擎</text>
  <text class="mf1sm" x="382" y="201" text-anchor="middle">算因子，按 bar 截面打分</text>
  <text class="mf1wt" x="382" y="218" text-anchor="middle">WtSelEngine、WtCtaEngine</text>
  <rect class="mf1t" x="284" y="238" width="196" height="44" rx="6"/>
  <text class="mf1ink" x="382" y="256" text-anchor="middle">风控、订单管理</text>
  <text class="mf1wt" x="382" y="274" text-anchor="middle">WtExecMgr、TraderAdapter</text>
  <rect class="mf1t" x="284" y="294" width="196" height="44" rx="6"/>
  <text class="mf1ink" x="382" y="312" text-anchor="middle">券商柜台</text>
  <text class="mf1wt" x="382" y="330" text-anchor="middle">接口：TraderXTP 等</text>
  <rect class="mf1t" x="284" y="350" width="196" height="44" rx="6"/>
  <text class="mf1ink" x="382" y="377" text-anchor="middle">交易所</text>
  <path class="mf1ln" d="M284 372 L274 372 L274 74 L282 74" marker-end="url(#mf1mh)"/>
  <path class="mf1ln" d="M382 96 L382 106" marker-end="url(#mf1mh)"/>
  <path class="mf1ln" d="M382 152 L382 162" marker-end="url(#mf1mh)"/>
  <path class="mf1ln" d="M382 226 L382 236" marker-end="url(#mf1mh)"/>
  <path class="mf1ln" d="M382 282 L382 292" marker-end="url(#mf1mh)"/>
  <path class="mf1ln" d="M382 338 L382 348" marker-end="url(#mf1mh)"/>
  <path class="mf1rt" d="M480 372 L492 372 L492 260 L482 260" marker-end="url(#mf1mr)"/>

  <rect class="mf1b" x="532" y="52" width="198" height="50" rx="6"/>
  <text class="mf1ink" x="631" y="73" text-anchor="middle">前端</text>
  <text class="mf1sm" x="631" y="92" text-anchor="middle">交易员配置策略、看持仓</text>
  <rect class="mf1b" x="532" y="170" width="198" height="54" rx="6"/>
  <text class="mf1ink" x="631" y="192" text-anchor="middle">后台服务</text>
  <text class="mf1sm" x="631" y="212" text-anchor="middle">存配置，和策略引擎互发消息</text>
  <rect class="mf1b" x="532" y="296" width="198" height="50" rx="6"/>
  <text class="mf1ink" x="631" y="317" text-anchor="middle">数据库</text>
  <text class="mf1sm" x="631" y="336" text-anchor="middle">配置、交易记录</text>
  <path class="mf1ln" d="M622 102 L622 168" marker-end="url(#mf1mh)"/>
  <path class="mf1ln" d="M640 170 L640 104" marker-end="url(#mf1mh)"/>
  <path class="mf1ln" d="M631 224 L631 294" marker-end="url(#mf1mh)"/>

  <path class="mf1x" d="M284 130 L256 130 L256 84 L232 84" marker-end="url(#mf1mx)"/>
  <path class="mf1x" d="M230 176 L256 176 L256 195 L282 195" marker-end="url(#mf1mx)"/>
  <path class="mf1x" d="M532 190 L482 190" marker-end="url(#mf1mx)"/>
  <path class="mf1x" d="M480 210 L530 210" marker-end="url(#mf1mx)"/>
</svg>

黑线是数据和报单的主路，红色虚线是回报回来，棕色虚线是三块之间的连线。框里最下面一行是开源框架 WonderTrader 对应的模块，对照和差别见 [3.8](#wondertrader)。三块之间只有三条线：

- **行情程序把实盘行情录下来，成为投研的历史数据。** 研究和回测用的就是这份录像。
- **研究定下来的因子写成一份 C++，投研和实盘都调它。** 这样回测里算出的值和实盘一样（[因子生产](/zh/ref/factor-production/#lifecycle)）。
- **交易后台和策略引擎互发消息。** 后台下发启停、参数、股票池；引擎回传持仓、订单状态、预警。

## 2. 投研侧：数据 → 因子 → 回测，看吞吐 {#research}

### 2.1 数据有多大，决定放在哪 {#data-size}

数据粒度越细，越放不进一台机器的内存。按 A 股全市场约 5000 只粗算：

| 数据 | 大约多大 | 放哪、怎么用 |
|---|---|---|
| 日线，10 年 | 一千多万行，几百 MB | 一台机器内存就放得下 |
| 3 秒快照 | 一只股票一天最多约 4800 张，全市场一年几百 GB | 按交易日存成文件，用的时候一天一天读进内存 |
| 逐笔委托和成交 | 全市场一天几亿条，一年一千多亿条，TB 级 | 存在磁盘或分布式存储上，按交易日、按股票切开算 |

- **存的时候多用列存。** 研究常常只用几列（价格、成交量），却要扫全市场很多天；列存只读用到的列。
  - 存成列存格式的文件，按交易日分目录；
  - 或者放进列存数据库：国内量化公司常见 DolphinDB、ClickHouse，海外老牌的是 kdb+。
- **用的时候按交易日读进内存，算完换下一天。** 一年的快照几百 GB 装不下，按天切以后一天几 GB。

### 2.2 因子：研究原型写成增量的生产代码 {#factor}

- **研究员用 Python 写原型，验证因子有效。**
- **开发把它写成 C++ 的逐 tick 增量实现**：来一条行情只更新状态，不重算整个窗口（[因子计算](/zh/ref/factor-computation/)）。
- **和原型逐值对上才能上线**：同一份输入，C++ 和 Python 算出的每个值一致（[因子生产第 4 节](/zh/ref/factor-production/#consistency)）。

### 2.3 回测和批量回算：一台机器不够，就切任务 {#backtest}

- **回测**：按时间回放历史行情，策略照常下单，模拟撮合，最后算收益和风险（[回测平台第 2 节](/zh/ref/backtest-platform/#engine)）。
- **批量回算**：把新因子在几年的历史上全算一遍，给研究员看效果（[因子生产第 3 节](/zh/ref/factor-production/#batch)）。
- **为什么要多台机器，有两个原因：**
  - 数据大：逐笔一年 TB 级，一台机器读一遍就要很久；
  - 实验多：同时试很多组参数、很多个因子，每组都要跑一遍。
- **怎么分：按交易日或按股票切成互不相关的任务。** 调度系统把任务派到多台机器，失败的重跑，最后汇总；同样的输入必须得到同样的结果（[回测平台第 3–7 节](/zh/ref/backtest-platform/#why)）。
- **优化的目标是吞吐：先把一台机器跑满，再加机器**（[回测平台第 8 节](/zh/ref/backtest-platform/#throughput)）。研究员等得越短，一天能试的想法越多，这就是投研效率。

## 3. 交易侧：行情 → 策略 → 下单，看稳定 {#live-path}

### 3.1 一条行情的路：行情 → 报单 {#tick}

1. **行情经券商或数据商的 SDK 推过来**：走 TCP，SDK 的回调线程收到一条（[行情接入 2.3](/zh/interview/market-access/#sdk)）。
2. **行情程序转成自己的结构，按序号查断档**：一份写进广播环给落盘和监控，一份交给算因子的线程（[3.5](#side)）。
3. **因子线程按股票更新盘口和因子**：每条行情调一次 `on_tick`，只更新状态（[2.2](#factor)）。
4. **到了 bar 的时刻，策略做决策**：
   - 多因子选股：所有股票的因子汇总，截面打分、排名，定买什么、卖什么（[3.4](#barrier)）；
   - 拆单（TWAP 这类）：把一笔大单按时间表拆成很多小单，到点发一笔；
   - 集合竞价：在开盘前的竞价时段按条件报单。
5. **事前风控**：资金、持仓、单笔上限、禁止交易的股票，过了才发。
6. **订单管理登记这笔单，交给交易端经券商柜台报到交易所**（[行情接入第 3 节](/zh/interview/market-access/#counter)）。

回测时，第 1–2 步换成回放器：按交易日读历史行情，按时间顺序一条条喂给同一个 `on_tick`，第 3 步往后的代码不变（[因子生产第 2 节](/zh/ref/factor-production/#replay)）。

### 3.2 一笔回报的路：成交 → 持仓 → 策略 {#fill}

1. **交易所撮合以后发出回报**：确认、成交、撤单都算，经柜台回到交易端。
2. **订单管理更新这笔单的状态**：已报、部分成交、全部成交、已撤。状态只往前走，不往回退。
3. **持仓和资金跟着变**：下一次决策用的就是新的持仓；同时把变化推给交易后台，交易员在屏幕上看到。

### 3.3 线程怎么分：按股票分片，片内跑到底 {#shard}

- **一个线程算不过来全市场，就按股票分给几个线程。** 同一只股票的消息必须按顺序处理，所以一只股票永远交给同一个线程，不同股票的线程并行算。
- **按消息量分，不按股票个数分。** 热门股的消息多得多，一般按前几天的消息量排一张“股票 → 线程”的表，开盘前定好。
- **一条行情在分片线程里跑到底。** 更新盘口、更新因子在同一个线程里连着做，不拆成几个线程接力；每多一次跨线程交接，就多一次跨核搬运和一份抖动。

### 3.4 截面汇合，状态只让一个线程写 {#barrier}

- **截面打分要等所有股票，所以有一个汇合点。** 单只股票自己的因子不用等别人，只有打分、排名这一步要等所有分片算完这根 bar。
- **汇总时按股票代码的顺序加。** 浮点加法不满足结合律，按“谁先算完先加谁”，每次结果末几位都不同（[因子生产 4.3](/zh/ref/factor-production/#float)）。
- **持仓、资金、在途单只让决策线程一个人改。** 交易后台和监控要看，就读它发布出来的快照（[#14](/zh/posts/prefetch-warmup-double-buffer/) 的双缓冲）。

### 3.5 旁路：落盘、监控不能拖住计算 {#side}

- **落盘、日志、监控都在旁路上。** 行情程序往广播环里写一条就走，落盘进程、监控进程各自去读（[#5](/zh/posts/spmc-shared-memory-broadcast-ring/)）；计算线程打日志也只往队列里写一条（[#4](/zh/posts/lock-free-queue-logger-micro-batching/)）。
- **落盘单独一个进程。** 因子进程崩了，行情照样录进文件，重启后能追回来（[5.3](#incidents) 第 4 条）。
- **不赶时间的读者隔一会读一批。** 不要死循环盯着最新槽位，省得每条都把生产者要写的那一行抢走一次（[#5 1.6.3](/zh/posts/spmc-shared-memory-broadcast-ring/#163-读者该怎么等热路径盯着旁路攒着读)）。

### 3.6 行情蜂拥：慢在排队 {#burst}

- **开盘、收盘、消息面的时候，消息量是平时的好几倍。** 只要每条要做的活比消息到来的间隔长，就开始积压，因子用的就是旧行情。
- **积压 =（到达速度 − 处理速度）× 持续时间**，不能超过环和队列的容量，广播环超过就会套圈（[#5 2.3.2](/zh/posts/spmc-shared-memory-broadcast-ring/#232-慢读者会被套圈余量--容量--速率差)）。
- **办法**：按股票分给更多线程，或者让每条的活变少。要知道够不够，拿真实行情把开盘那几分钟按原速放一遍，量每条从进来到算完的时间。

### 3.7 多快：毫秒级，重点是对和稳 {#numbers}

| 一段 | 大约多久 |
|---|---|
| 交易所 → 本机（经券商 SDK 或数据商转发） | 几 ms |
| 一条行情更新盘口和因子 | 几百 ns 到几 µs |
| 几千只股票截面排名 | 约百 µs |
| 报单经券商柜台到交易所、拿回回报 | 往返到毫秒 |
| 推送到交易员屏幕 | 几十 ms |

整条链在毫秒级，一次几十纳秒的跨核交接放进去看不出来。这类系统值得花力气的是：开盘蜂拥时不积压、数据错了能发现、出事能止损和恢复（第 5 节）。只有整条链只有几微秒的高频系统才抠纳秒（[高频架构第 2 节](/zh/ref/hft-architecture/#numbers)）。

### 3.8 开源框架 WonderTrader 里各框对应的模块 {#wondertrader}

[WonderTrader](https://github.com/wondertrader/wondertrader) 是国内的 C++ 量化框架，MIT 许可，GitHub 上 6000 多 star。中低频用它的 CTA 引擎和 SEL 引擎，高频那两个引擎见[高频页 1.4](/zh/ref/hft-architecture/#wondertrader)。

| 图里的框 | WonderTrader 的模块 | 做什么 |
| --- | --- | --- |
| 历史数据 | `WtDataStorage` | 行情落盘（`WtDataWriter`），实盘和回测读历史数据（`WtDataReader`、`WtBtDtReader`） |
| 回测 | `WtBtCore` | 回放历史数据，策略代码和实盘同一份；多台机器分任务框架里没有 |
| 行情程序 | `WtDtCore` 进程，或策略进程里直接挂 Parser | `WtDtCore` 单独一个进程，用 Parser 收厂商 SDK 的行情，落盘，再经共享内存或 UDP 转给策略进程 |
| 策略引擎 | `WtSelEngine`、`WtCtaEngine` | SEL 引擎按配好的时间点调度，适合多只股票的截面选股；CTA 引擎按 K 线驱动，适合单个品种的时序策略 |
| 风控、订单管理 | `WtExecMgr` 和执行单元，`TraderAdapter`，`WtSimpRiskMon` | 见下面第 1、2 条 |
| 券商柜台 | 每个柜台一个 Trader（`TraderXTP`、`TraderHuaX`、`TraderOES`、`TraderCTP` 等） | 接柜台的 SDK |
| 交易后台 | 主仓库里没有 | 配套的 Python 包 wtpy 有一个网页监控服务 `WtMonSvr`；引擎经 `EventNotifier` 把成交、日志这类事件发出去 |

和本页的差别：

1. **策略只给目标仓位，报单由执行层出。** CTA、SEL 策略说“这只股票要持有多少”，`WtExecMgr` 把和现有持仓的差交给执行单元，执行单元（`WtExeFact` 里的 TWAP、VWAP、MinImpact 等）再拆成一笔笔报单。所以 3.1 节第 4 步说的拆单，在它那里属于执行层，不算策略。
2. **风控分两层：**
   - 组合层：`WtSimpRiskMon` 盯回撤，调一个仓位缩放系数，引擎提交目标仓位时乘上它。日内回撤超限，仓位按配置的比例降；多日回撤超限，仓位降到 0；
   - 下单前：`TraderAdapter` 查每个合约下单、撤单的次数，超了就禁止再交易这个合约；按 `ActionPolicyMgr` 的规则限当日开仓量；单笔太大就拆成几笔。资金检查没有找到。

## 4. 交易后台：交易员看到和操作的那一层 {#backend}

- **前端是交易员的配置和监控界面**：配置策略和参数、管理资金账户和股票池、看持仓、下单记录和回报。
- **后台服务不下单，也不决定买卖**：它保存配置、管理策略的启停状态，把指令发给策略引擎，再把引擎回传的持仓、订单状态推给前端。
- **常见做法：配置先写内存缓存、立刻返回，再由后台线程异步写进数据库。** 配置和账户放关系型数据库；下单记录、回报这类按时间追加、量大的数据，常放进列存数据库，跨天查询快。
- **和策略引擎之间走消息通道**（例如 Redis 的发布订阅）：后台发启停、参数、股票池；引擎回传持仓、订单状态、预警。
- **每个请求都要校验属主**：请求里的用户、账户必须属于当前登录的人，防止改到别人的策略。

## 5. 实盘：和回测差在哪，上线和出事怎么办 {#live}

### 5.1 实盘和回测差在四件事 {#live-vs-backtest}

回测是在一个可控的世界里跑：数据是事后补齐的，时间可以快进，算错了重跑一遍就行。实盘把这些都拿掉了。

1. **输入不受你控制**
   - **数据会脏**：丢包、乱序、晚到，数据商的字段口径和交易所不一致，某档价格突然是 0。回测读的历史文件是事后修过、补齐的版本。
   - **只看得到一次**：实盘当时收到什么就是什么，没法让交易所重发一遍“刚才那一刻”。所以要在当时就录下来（[因子生产 4.1](/zh/ref/factor-production/#reconcile)第 2 条）。
2. **时间不等你**
   - **不能暂停**：一个环节慢了，后面的消息就排队，因子用的是旧行情（[3.6](#burst)）。回测里慢一点只是跑得久一点。
   - **看的是尾部**：开盘那几分钟消息量是平时的好几倍，中位数好看没用，要看最慢的那些条。
3. **错了有代价**
   - **算错就是下错单**：回测里算错了改了重跑，实盘里算错的那一刻，单子可能已经发出去了。
   - **所以先求对、再求快**：宁可这只股票先不交易，也不拿不可信的数据算；每个改动先证明输出没变，再谈快了多少。
4. **状态一直是连续的**
   - **一个进程从开盘跑到收盘**：滚动窗口、盘口都是一路累积出来的。回测每天从头算，实盘中途崩了，状态就断了。
   - **跨天要预热，重启要能追回来**：预热条数和重启恢复的方式都要定成固定规则（[因子生产 4.1](/zh/ref/factor-production/#reconcile)第 3 条）。

> **接触过实盘，真正学到的是这四条缝在哪**
> - **写代码时就为它们设计**：能复现（录像加同一份代码），能发现（盘中监控、盘后对账），能止损（隔离、告警、停），能恢复（重启后把状态追回来）。
> - **判断优先级的顺序会变**：先保证对，再保证稳，最后才是快。

### 5.2 上线前：先逐值对上，再影子跑，最后小额放量 {#go-live}

1. **第一步，同一份录像逐值相同**
   - **怎么做**：新写的或改过的因子，先拿几天的实盘录像重放，和研究原型逐值比（容差见[因子生产 4.1](/zh/ref/factor-production/#reconcile)第 2 条）。
   - **它证明的是算得对**：同一份输入，新版本和参考结果一致。
2. **第二步，影子模式**
   - **怎么做**：新版本接真实行情、真跑，算出的信号和“假如发了单”的订单只记下来、不发出去，和正在跑的版本并排比几天到几周。
   - **它查的是重放查不出来的东西**：真实流量下每条行情的处理时间、内存涨不涨、开盘蜂拥时会不会积压（[3.6](#burst)）。重放能证明算得对，证明不了跑得动。
3. **第三步，小额放量**
   - **怎么做**：先用很小的仓位真发单，确认成交和回报都正常，再一步步放大。
4. **以后每改一次代码或参数，都重跑第一步**
   - **标准**：同一天的录像，改前改后只有该变的因子变了。

### 5.3 盘中出了事：先止损、不下错单，原因留到盘后用录像复现 {#incidents}

1. **行情断档**
   - **影响**：丢了逐笔，这只股票的盘口和相关因子就不可信。
   - **处理：只停这一只股票**：标成不可信以后，策略对它不再下新单，已经挂着的单撤掉，已有的持仓先不动；补齐以后再恢复（断档怎么发现见 [3.1](#tick) 第 2 步）。
   - **为什么要撤挂单**：挂单的价格是按断档前的行情定的，行情已经变了，挂着就可能按过时的价格成交。
2. **数据异常**
   - **例子**：价格为 0、涨跌停时一边整排为空、数据商的字段口径突然变了。
   - **处理**：因子在入口先检查，异常的这一条不更新状态、记一笔告警，**不让一个坏值污染整个滚动窗口**。
3. **开盘蜂拥、延迟突增**
   - **影响**：每条要做的活比消息间隔长，就开始积压，因子用的是旧行情。
   - **处理**：盘中盯积压深度和每条的处理时间；盘后拿录像按原速放一遍，就能复现（[3.6](#burst)）。
4. **进程崩了要重启**
   - **丢的是内存里的状态**：滚动窗口、EMA、盘口都在内存里，进程一崩就没了，要先把它们追回来才能接着出信号。
   - **中间的行情不丢，前提是录像不在同一个进程里**：行情接入和落盘单独一个进程，通过共享内存的广播环把行情给因子进程（[3.5](#side)）。崩的是因子进程，接入和落盘照常在跑，崩掉的这段时间行情照样录进了文件。
   - **怎么追**：
      - **起点**：有存档就从存档恢复，存档里记着它对应的行情序号，从下一条开始重放；没有存档就从当天第一条重放。
      - **追到现在**：用同一个 `on_tick` 读录像，读到录像的末尾时，接着从广播环里按序号往下读，从文件切到实时行情，中间一条不漏也不重。
      - **追的这段时间不出信号**：状态还停在过去，按它下单就是按旧行情下单。
   - **为什么追得回来**：同样的行情按同样的顺序喂给同一个 `on_tick`，结果逐位相同（[因子生产 4.1](/zh/ref/factor-production/#reconcile)第 3 条阶段一），追出来的状态和没崩时一样。
   - **接入进程自己也崩了，这段行情就真丢了**：只能按断档处理（第 1 条），向交易所或数据商补；补不齐，用到这段逐笔的因子就先标成不可信，等窗口滚过去。

> **盘中只止损，原因盘后查**
> - **盘中只做三件事**：隔离、告警、必要时重启或停。
> - **盘后拿录像喂同一个 `on_tick`**：问题会在同一条行情上重现，再改、再用同一份录像验证。

## 6. 谁负责哪一块 {#teams}

下面是常见的分法，不是标准；小公司里一个人管几块很常见。

| 一块 | 常见的人 | 做什么 |
|---|---|---|
| 投研侧 | 研究员 | 想因子和策略，看回测结果决定用不用 |
| 投研侧 | QD（quant developer） | 把因子写成生产代码，维护回测框架，让回测和回算跑得快 |
| 投研侧 | 投研平台、数据组 | 数据怎么存、怎么取，任务调度和集群 |
| 交易侧 | 交易系统开发 | 行情程序、策略引擎、订单管理、对接券商柜台 |
| 交易后台 | 后台开发 | 后台服务、数据库、前端 |
| 两侧都管 | 风控、运维 | 风控规则和限额；机器、部署、监控 |

- **“量化 infra”这个词两侧都包括。** 投研 infra 管数据和集群，看吞吐；交易 infra 管行情和下单，看延迟和稳定。看 JD 写的是“因子、回测、投研平台”还是“行情、交易系统”，就知道是哪一侧。
- **QD 这个叫法各家不统一。** 多数指投研侧和研究员一起干活的开发，也有公司把量化公司里所有开发都叫 QD。
