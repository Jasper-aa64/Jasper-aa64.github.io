---
title: "订单簿：代码结构"
date: 2026-12-14
slug: "orderbook-structure"
description: "深交所逐笔行情到订单簿项目的完整代码结构。实盘核心分为四块：include/net/（recvmsg / recvmmsg / DPDK 收包、无锁 SPSC 队列与冷路径 TCP 390094 重传）、include/feed/（单频道序号重组与 A/B 双路组播仲裁）、include/szse/（深交所 Binary 编解码、逐笔建簿与创业板价格笼子）、include/book/（交易所无关的数组版订单簿 ArrayBook 与对象池 OrderStore）。离线脚手架统一放在 tools/。"
weight: 4
parent_track: "track-optimization"
toc: true
---
这个项目实现了一条完整的深交所逐笔行情到订单簿链路：从 UDP 组播收包、Binary 协议解码、频道序号缺口检测与 TCP 390094 重传，一直到逐笔重建与数组版订单簿。代码在 [GitHub（szse-orderbook）](https://github.com/Jasper-aa64/szse-orderbook)，数据结构选型在 [#24 订单簿设计](/zh/posts/order-book-design/)里讲过，各阶段的踩坑与测速分析见[复盘](../orderbook-retrospective/)；这篇讲清楚整套代码现在的分层、核心机制、深交所业务规则与设计取舍。

## 1. 整体架构

代码按“实盘核心”和“离线脚手架”彻底切开：`include/` 下只保留实盘会跑的代码，分成收包（`net/`）、序号重组（`feed/`）、深交所协议与建簿（`szse/`）和通用底层订单簿（`book/`）四层；日志解析、撮合核对、回放与对拍工具全部放在 `tools/`。

<svg viewBox="0 0 800 360" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="订单簿项目整体架构图。左侧为行情输入（实盘为 net/ 组播与 TCP 重传 + szse/binary_codec_sz.h + feed/channel_sequencer.h，离线为 tools/axsbe_text.h），输出 OrderMsgSZ 和 ExecMsgSZ；中间上层为 include/szse/（BookBuilderSZ 或 MatchBuilderSZ 二选一，配合 PriceCageSZ）；中间下层为 include/book/（一只股票一本 ArrayBook，一个频道一份 OrderStore）；右侧上方为下游读盘口（best、depth、order、has_holding），下方为 tools/ 离线验证脚手架（FillChecker、replay 快照对拍、axob_digest.py、RefBook、mcast_pub/sub）。" style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .obs-bg { fill: #fbfaf7; }
    .obs-c  { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.3; }
    .obs-m  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.8; }
    .obs-s  { fill: #e3ecf7; stroke: #5b7fa6; stroke-width: 1.6; }
    .obs-o  { fill: #f3efe6; stroke: #b8ab8c; stroke-width: 1.3; }
    .obs-hd { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .obs-t  { fill: #1c1b18; font-size: 12px; }
    .obs-d  { fill: #6b6558; font-size: 11px; }
    .obs-l  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .obs-ah { fill: #6b6558; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-c { fill: #23262c; stroke: #3f4650; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-m { fill: #2c3a1d; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-s { fill: #1f2b3a; stroke: #769ec9; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-o { fill: #2a2721; stroke: #6b6250; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-hd, :root:is([data-theme="dark"], [data-theme="black"]) .obs-t { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-d { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-l { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-ah { fill: #a19caf; }
  </style>
  <defs>
    <marker id="obsm" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="obs-ah"/></marker>
  </defs>
  <rect class="obs-bg" width="800" height="360" rx="10"/>
  <text class="obs-hd" x="20" y="28">行情输入</text>
  <rect class="obs-c" x="20" y="42" width="152" height="58" rx="6"/>
  <text class="obs-t" x="30" y="65">实盘：A/B 组播 / DPDK</text>
  <text class="obs-d" x="30" y="84">net/ + feed/ + SPSC</text>
  <rect class="obs-c" x="20" y="114" width="152" height="58" rx="6"/>
  <text class="obs-t" x="30" y="137">离线：axsbe_text.h</text>
  <text class="obs-d" x="30" y="156">解析 AXOrderBook 日志</text>
  <path class="obs-l" d="M172 71 L188 71 L188 143 L172 143"/>
  <path class="obs-l" d="M188 107 L258 107" marker-end="url(#obsm)"/>
  <text class="obs-d" x="193" y="99">OrderMsgSZ</text>
  <text class="obs-d" x="195" y="121">ExecMsgSZ</text>
  <text class="obs-hd" x="260" y="28">实盘核心（include/）</text>
  <rect class="obs-s" x="260" y="42" width="310" height="128" rx="8"/>
  <text class="obs-hd" x="274" y="64">include/szse/（深交所业务层）</text>
  <text class="obs-t" x="274" y="88">BookBuilderSZ（主线：holding_order_ 等成交）</text>
  <text class="obs-t" x="274" y="110">MatchBuilderSZ（备选：限价单直接撮合）</text>
  <text class="obs-t" x="274" y="132">PriceCageSZ（创业板 2% 价格笼子）</text>
  <text class="obs-d" x="274" y="154">messages_sz.h：OrderMsgSZ / ExecMsgSZ / SnapMsgSZ</text>
  <path class="obs-l" d="M350 170 L350 204" marker-end="url(#obsm)"/>
  <text class="obs-d" x="360" y="192">add / reduce / cancel / submit</text>
  <rect class="obs-m" x="260" y="206" width="180" height="134" rx="8"/>
  <text class="obs-hd" x="274" y="228">ArrayBook</text>
  <text class="obs-d" x="274" y="246">include/book/ · 每股一本</text>
  <text class="obs-t" x="274" y="270">levels[价格 − 跌停价]</text>
  <text class="obs-t" x="274" y="292">bits（64 位非空位图）</text>
  <text class="obs-t" x="274" y="314">best（最优档下标）</text>
  <rect class="obs-o" x="460" y="206" width="110" height="134" rx="8"/>
  <text class="obs-hd" x="472" y="228">OrderStore</text>
  <text class="obs-d" x="472" y="246">每频道一份</text>
  <text class="obs-t" x="472" y="270">pool_ 池</text>
  <text class="obs-t" x="472" y="292">free_ 栈</text>
  <text class="obs-t" x="472" y="314">slot_of_ 表</text>
  <path class="obs-l" d="M440 273 L458 273" marker-start="url(#obsm)" marker-end="url(#obsm)"/>
  <text class="obs-hd" x="605" y="28">下游与验证</text>
  <rect class="obs-c" x="605" y="42" width="175" height="92" rx="6"/>
  <text class="obs-hd" x="617" y="64">对外读盘口</text>
  <text class="obs-t" x="617" y="86">best / depth / order</text>
  <text class="obs-t" x="617" y="106">has_holding()</text>
  <text class="obs-d" x="617" y="124">直接读已落定 ArrayBook</text>
  <path class="obs-l" d="M570 88 L603 88" marker-end="url(#obsm)"/>
  <rect class="obs-c" x="605" y="154" width="175" height="186" rx="6"/>
  <text class="obs-hd" x="617" y="176">离线验证（tools/ + tests/）</text>
  <text class="obs-t" x="617" y="200">FillChecker：核对撮合成交</text>
  <text class="obs-t" x="617" y="224">replay：快照前 10 档对拍</text>
  <text class="obs-t" x="617" y="248">axob_digest.py：整簿对拍</text>
  <text class="obs-t" x="617" y="272">RefBook：随机全量对拍</text>
  <text class="obs-t" x="617" y="296">bench/：配对测速与检查</text>
  <text class="obs-d" x="617" y="324">实盘不编译、不运行</text>
  <path class="obs-l" d="M570 142 L603 185" marker-end="url(#obsm)"/>
</svg>

| 目录 | 定位 | 文件 | 职责 |
|---|---|---|---|
| `include/book/` | 实盘核心（交易所无关） | `types.h`、`order_store.h`、`array_book.h` | 基础类型、频道级委托池、单股价格档数组与撮合引擎 |
| `include/szse/` | 实盘核心（深交所业务） | `messages_sz.h`、`binary_codec_sz.h`、`book_builder_sz.h`、`match_builder_sz.h`、`price_cage_sz.h` | 深交所消息定义、Binary 300192/300191/390094/390095 编解码、逐笔建簿、创业板价格笼子 |
| `include/feed/` | 实盘核心（序号重组与仲裁） | `channel_sequencer.h` | 单频道序号检查、A/B 双路组播仲裁（双路越过或宽限超时才补发）、有界乱序缓存、心跳尾包检测 |
| `include/net/` | 实盘核心（Linux 收包与重传） | `udp_receiver.h`、`dpdk_receiver.h`、`spsc_queue.h`、`tcp_retransmit.h` | 两套收包层（内核 `recvmsg` / `recvmmsg` + 用户态 DPDK `rte_eth_rx_burst`）、无锁 SPSC 队列、冷路径 TCP 390094 重传线程 |
| `tools/` | 离线脚手架与回放 | `axsbe_text.h`、`fill_checker.h`、`replay.cpp`、`mcast_pub.cpp`、`mcast_sub.cpp`、`pcap_gen.cpp`、`dpdk_sub.cpp`、`m4_bench.cpp`、`axob_digest.py`、`bench/` | 样例文本解析、三层对拍、单/双路组播丢包回放、DPDK `.pcap` 验收、M4 分段测量、配对测速脚本 |
| `tests/` | 测试 | `book/`、`szse/`、`feed/`、`net/`、`tools/`、`mutation_check.sh` | 130 个单元测试、参照版 `RefBook` 随机对拍、10 处变异测试 |

## 2. 底层订单簿：`ArrayBook` 与 `OrderStore`

底层放在 `include/book/`，不耦合任何交易所规则。价格统一用整数“分”（10.01 元记 `1001`），数量统一用整数“股”。

<svg viewBox="0 0 760 264" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="ArrayBook 与 OrderStore 的调用图。左边是四种调用：新委托调 add，成交调 reduce，撤单调 cancel，自己撮合调 submit，都进中间的 ArrayBook。ArrayBook 一只股票一本，里面是买卖两边的价格档数组、位图和 best。右上是读盘口 best 和 depth。右下是 OrderStore，一个频道一份，放对象池、空闲槽位和委托号到槽位的表，ArrayBook 通过它存取委托。" style="display:block;width:760px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <defs>
    <marker id="obsm2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="obs-ah"/></marker>
  </defs>
  <rect class="obs-bg" width="760" height="264" rx="10"/>
  <text class="obs-hd" x="20" y="28">谁来调</text>
  <rect class="obs-c" x="20" y="40" width="200" height="40" rx="6"/>
  <text class="obs-t" x="32" y="58">新委托 → add</text><text class="obs-d" x="32" y="73">挂到队尾，不撮合</text>
  <rect class="obs-c" x="20" y="90" width="200" height="40" rx="6"/>
  <text class="obs-t" x="32" y="108">成交 → reduce</text><text class="obs-d" x="32" y="123">买卖双方各扣一次</text>
  <rect class="obs-c" x="20" y="140" width="200" height="40" rx="6"/>
  <text class="obs-t" x="32" y="158">撤单 → cancel</text><text class="obs-d" x="32" y="173">只带委托号</text>
  <rect class="obs-c" x="20" y="190" width="200" height="40" rx="6"/>
  <text class="obs-t" x="32" y="208">自己撮合 → submit</text><text class="obs-d" x="32" y="223">MatchBuilderSZ、模拟撮合</text>
  <text class="obs-d" x="20" y="248">前三种是重建，由 BookBuilderSZ 调用</text>
  <path class="obs-l" d="M220 60 L298 108" marker-end="url(#obsm2)"/>
  <path class="obs-l" d="M220 110 L298 126" marker-end="url(#obsm2)"/>
  <path class="obs-l" d="M220 160 L298 144" marker-end="url(#obsm2)"/>
  <path class="obs-l" d="M220 210 L298 162" marker-end="url(#obsm2)"/>
  <rect class="obs-m" x="300" y="40" width="230" height="190" rx="8"/>
  <text class="obs-hd" x="316" y="64">ArrayBook（一只股票一本）</text>
  <text class="obs-t" x="316" y="90">lo_：跌停价</text>
  <text class="obs-t" x="316" y="114">bid_ / ask_ 各一份：</text>
  <text class="obs-t" x="330" y="136">levels[价格 − 跌停价]</text>
  <text class="obs-d" x="344" y="154">总量、队头槽位、队尾槽位</text>
  <text class="obs-t" x="330" y="178">bits：哪些档非空</text>
  <text class="obs-t" x="330" y="202">best：最优档下标</text>
  <rect class="obs-c" x="580" y="40" width="160" height="58" rx="6"/>
  <text class="obs-t" x="594" y="64">best / depth</text><text class="obs-d" x="594" y="84">策略读盘口、对拍</text>
  <path class="obs-l" d="M530 70 L578 70" marker-end="url(#obsm2)"/>
  <rect class="obs-o" x="580" y="120" width="160" height="110" rx="6"/>
  <text class="obs-hd" x="594" y="142">OrderStore</text>
  <text class="obs-d" x="594" y="160">一个频道一份</text>
  <text class="obs-t" x="594" y="182">pool_：委托对象池</text>
  <text class="obs-t" x="594" y="202">free_：空闲槽位</text>
  <text class="obs-t" x="594" y="222">slot_of_：号 → 槽位</text>
  <path class="obs-l" d="M530 175 L578 175" marker-start="url(#obsm2)" marker-end="url(#obsm2)"/>
</svg>

1. **内存布局：两块数据各管各的**
   - **`OrderStore` 一个频道一份**：深交所委托号（`ApplSeqNum`）按频道编号，同一频道所有股票共用一个 `OrderStore`，单线程访问不加锁。
     - `pool_`：连续的对象池，每笔 `Order` 正好 32 字节且 `alignas(32)`，一条 64 字节缓存行放两笔、不跨行；同档位用 4 字节槽位号 `prev` / `next` 串成侵入式双向链表。
     - `free_`：空闲槽位栈，后还的先复用，刚释放的槽位大概率还在缓存里。
     - `slot_of_`：以委托号为下标直映槽位号的大数组，未挂单记 `kNil`；配合 `next_fresh_id_` 记录历史最大委托号，递增新委托跳过写前查重读取。
     - 读写委托的 5 个接口（`find`、`can_alloc`、`at`、`alloc`、`release`）全是 `private`，仅授权给友元 `ArrayBook`。
   - **`ArrayBook` 一只股票一本**：记录跌停价 `lo_`，买卖两边各维护一份 `BookSide`。
     - `levels[价格 − 跌停价]`：每档 16 字节（`qty`、`head`、`tail`），一条缓存行放四档。
     - `bits`：每档占 1 位的 64 位整数位图，查下一非空档用 `std::countl_zero` / `std::countr_zero` 直接跳空档。
     - `best`：当前最优档下标，空边记 `-1`。

2. **所有改动收口在 `link` 和 `take` 两个私有函数**
   - **`link`（挂到队尾）**：从 `OrderStore` 取槽位、写 `Order`、接到该档队尾并累加 `lv.qty`；空档变非空时置位图，价格优于 `best` 时更新 `best`。
   - **`take`（扣量，归零摘链）**：同时扣减 `Order::qty` 和 `Level::qty`；扣到 0 则双向摘链并还槽位，档位变空则清位图，若正好是 `best` 就用位图往外找下一非空档。

3. **对外分两组写接口和一组只读接口**

| 类别 | 接口 | 用途与约定 |
|---|---|---|
| 重建写接口 | `add`、`reduce`、`cancel` | 交易所已撮合好，本地只按消息增减；参数不合法返回 `false` 且订单簿不动 |
| 撮合写接口 | `submit` | 按价格优先、时间优先吃对手方最优档队头，每成交一笔零分配回调 `on_fill`，限价单剩余 `link`、市价单剩余撤掉；拒单时订单簿不动 |
| 读盘口 | `best`、`depth`、`order`、`order_count` | `best` 直接下标读；`depth` 用位图跳空档写入调用方栈数组 |
| 辅助只读 | `preview`、`auction_price`、`crosses`、`check` | 只读预演撮合、集合竞价成交价计算、交叉判定、全量不变量自检 |

- **对象池满直接抛 `std::length_error`**：容量按全天峰值留余量，池满属于配置错误，不在热路径做降级分支。

## 3. 逐笔重建：`BookBuilderSZ` 与 `MatchBuilderSZ` {#replay}

深交所逐笔委托在进撮合前按原始数量下发，紧跟着才发它打出来的逐笔成交。如果委托一到就无脑挂簿，连续竞价会出现买一 ≥ 卖一的假倒挂，市价单也没有有效价格可挂。因此 `include/szse/` 在 `ArrayBook` 之上封装了建簿状态机，提供两个二选一的构建器。

1. **主线 `BookBuilderSZ`：按需暂存（`holding_order_`）等成交**
   - **不会立即撮合的委托直接挂簿**：非连续竞价委托（集合竞价允许交叉）、连续竞价不交叉的限价单、本方已有挂单的本方最优单，直接调 `book_.add()` 落簿，不进暂存单。
   - **会立即成交或类型不确定的委托进 `holding_order_`（最多一笔）**：连续竞价会交叉的限价单、所有市价单、本方空盘时的本方最优单，先放进 `holding_order_` 等后续成交或撤单。
   - **暂存单有 4 条退出路径**：
     - 收到它的成交且剩余量扣到 0：当场清空 `holding_order_`，通知价格笼子尝试放单。
     - 交叉限价单吃到不再与对手方交叉：当场把剩余量挂进 `ArrayBook` 并清空 `holding_order_`，不等下一条无关消息。
     - 收到它的撤单（市价单剩余撤销、本方最优空盘撤单、交叉限价单被撤）：扣量或清空 `holding_order_`。
     - 收到下一条委托或无关的成交/撤单：说明暂存单的成交已发完，先调 `settle()` 把剩余量按价格落簿（并检查价格笼子），再处理新消息。
   - **读盘口口径统一，永不吐出连续竞价假倒挂**：`best`、`depth`、`order`、`order_count` 直接读已落定的 `ArrayBook`，不把未完结的 `holding_order_` 混进盘口，避免交叉限价单中途假倒挂，也避免市价单跨档成交中途暴露假挂单。下游算因子或策略可通过 `has_holding()` 判断当前盘口是否处于完整落定态。

2. **备选 `MatchBuilderSZ`：连续竞价限价单本地立即撮合**
   - **只在一处分叉**：收到连续竞价限价单（且不在笼子外）时，直接调 `book_.submit()` 当场撮合完并把剩余挂簿；随后交易所发来的该笔成交只计数、跳过，并将成交总量与本地撮合量核对，不一致计入 `match_diff()`。
   - **其余行为完全复用 `BookBuilderSZ`**：市价单分不出类型，照样进 `holding_order_` 等成交；撤单、价格笼子、集合竞价和读盘口与 `BookBuilderSZ` 完全一致。
   - **实现方式**：`MatchBuilderSZ` 私有继承 `BookBuilderSZ`，仅重写 `on_order`、`on_exec`、`settle`，读接口用 `using` 透出。私有继承防止调用方把它当成 `BookBuilderSZ&` 传出去而绕过非虚函数重写，同时免去复制共性代码。

3. **异常容错：只计数、不中断**
   - `BookBuilderSZ` 对 6 种数据异常分别计数（`BuildIssueSZ`），尽量跟着交易所继续推进：
     - `AddRejected`：价格超出涨跌停或委托号冲突，挂单失败。
     - `UnknownOrder`：成交或撤单指向的委托既不在订单簿、也不在暂存单或笼子中。
     - `QtyExceeds`：成交量或撤单量超过剩余量，直接整笔摘除。
     - `CancelPartial`：撤单量小于剩余量，照交易所给的量扣减并保留剩余。
     - `NoPrice`：市价单或本方最优单落簿时没有成交价可推且未收到撤单。
     - `Crossing`：连续竞价 `settle()` 时剩余量仍与对手方交叉，兜底藏进笼子防止盘口倒挂。

## 4. 深交所业务机制

这一节把 `include/szse/` 处理的深交所特有规则讲透，不用逐行翻 `price_cage_sz.h` 源码也能理清机制和边界。

### 4.1 创业板价格笼子（`PriceCageSZ`）

创业板连续竞价（9:30–11:30、13:00–14:57）对限价申报设了 ±2% 的有效竞价范围。超出范围的委托不会被拒单，而是由交易所**先暂存（“藏起来”）**，不进入订单簿、快照里也看不到；但逐笔委托流里**照常下发且没有任何标记**。如果不按规则在本地同样藏单，创业板 300750 的 4,740 张快照只能对上 13 张。

1. **笼子范围怎么算**
   - **基准价回退链**：
     - 买入基准价依次取：卖一价 → 买一价 → 最近成交价 → 前收盘价。
     - 卖出基准价依次取：买一价 → 卖一价 → 最近成交价 → 前收盘价。
   - **上下沿公式**：
     - 买单上限 = 基准价 × 102%，四舍五入到分；基准价 ≤ 0.24 元时四舍五入等于基准价，强制改为基准价 + 1 分。
     - 卖单下限 = 基准价 × 98%，四舍五入到分；基准价 ≤ 0.25 元时强制改为基准价 − 1 分。
     - （取整公式照 AXOrderBook 的 `msg_util.py` 实现，深交所规则原文未逐字核对。）
   - **触发条件**：仅在创业板连续竞价的限价单上检查；主板构造时 `enabled = false`，永不触发；集合竞价不启用笼子。由于逐笔委托的交易阶段字段在样例数据中未填，目前按时间戳判断连续竞价时段。

2. **藏起来的委托有 4 条出口**
   - **基准价移动后进笼且可成交**：交易所把藏单放进撮合引擎，产生正常成交消息（藏单是主动方）。本地处理成交时先查 `ArrayBook`，找不到再去藏单池扣量，不拖慢正常成交路径。
   - **基准价移动后进笼且不交叉**：交易所直接把它挂进订单簿，**不发任何行情消息**。因此每当盘口可能变化（新单落簿、暂存单结束、无关成交或撤单后），本地必须按先进先出扫描藏单池，把已进笼且不交叉的藏单放进 `ArrayBook`；每放上一笔可能改变另一边的基准价，所以循环放到没有可放为止。
   - **藏在笼子外期间被撤单**：收到撤单消息，从藏单池扣减或删除。
   - **14:57 进入收盘集合竞价**：价格笼子失效，先 `settle()`，再把全部藏单一次性放进订单簿（集合竞价允许交叉）。

3. **兜底保险与真实数据特征**
   - **兜底保险**：连续竞价 `settle()` 时如果一笔剩余量落簿仍会与对手方交叉，说明笼子规则没判出来或丢了成交，记一次 `Crossing` 并照样藏起，确保订单簿不出现倒挂。
   - **样例特征**：300750 全天共藏 418 笔，同时在笼最多只有 7 笔（因此用 `std::vector` 线性查找就够），其中 38 笔作为主动方在进笼后触发成交，其余被撤掉，全天“无消息释放”发生 0 次，`Crossing = 0`。

### 4.2 五种市价单与本方最优

- **数据里分不出四种市价单**：深交所逐笔委托 `OrdType` 只有 `'2'`（限价）、`'1'`（市价）、`'U'`（本方最优）三个值（接口规范表 4-14-1）。下面四种市价申报全记成 `'1'`，且价格字段无意义：
  - **对手方最优**：与对手方最优一档成交，剩余按成交价挂簿。
  - **最优五档即时成交剩余撤销**：最多吃对手方前五档，剩余撤销。
  - **即时成交剩余撤销（IOC）**：吃对手方全部可成交档，剩余撤销。
  - **全额成交或撤销（FOK）**：能全成才成，否则一笔不成、整笔撤销。
- **用 `holding_order_` 统一承接**：市价单到达后全部暂存，有成交就扣对手方并把第一笔成交价记为自己的挂单价，有撤单就清掉剩余，来了无关消息说明剩量已挂在成交价上。四种市价单自动走同一条路径，无需区分类型（FOK 整笔撤时就是 0 笔成交 + 1 条撤单）。
- **本方最优（`'U'`）**：本方有挂单时直接按本方最优价挂簿；本方空盘时暂存等待交易所发撤单。

### 4.3 集合竞价

- **9:15–9:25 与 14:57–15:00**：委托只挂不撮、不进 `holding_order_`、不启用价格笼子，买卖盘口允许交叉。
- **9:25 / 15:00 统一成交**：成交双方早已挂在订单簿上，成交消息到来时走“与暂存单无关”分支，直接扣买卖双方挂单。
- **虚拟成交价算法（`ArrayBook::auction_price`）**：从涨停价往下扫描全部档位，按深交所规则依次比较最大成交量、最小剩余不平衡量绝对值、最接近参考价（开盘用前收盘价，收盘用最近成交价）。

### 4.4 与上交所的差异（暂未实现）

以下差异整理自第三方文档与 AXOrderBook，上交所接口原文未核对：

- **发布顺序不同**：上交所先撮合、先发成交，再只对剩余量发逐笔委托（全成的单不发委托），因此不需要 `holding_order_` 暂存。
- **撤单承载消息不同**：上交所撤单放在逐笔委托（`OrdType = 'D'`），深交所放在逐笔成交（`ExecType = '4'`）。
- **主动方向标志不同**：深交所逐笔成交不带主买/主卖标志，需靠比较买卖双方 `ApplSeqNum` 大小判断主动方；上交所逐笔成交自带 `TradeBSFlag`（`'B'` 主动买、`'S'` 主动卖、`'N'` 集合竞价）。
- **委托号体系不同**：深交所委托与成交共用频道内连续递增的 `ApplSeqNum`，因此 `OrderStore` 可直接按委托号当数组下标；上交所成交和撤单引用原始订单号 `OrderNo`（分布是否紧凑未核对），若稀疏则不能直接开大数组下标表。
- **消息流合流**：上交所早期逐笔委托与成交分两路推送，容易跨流乱序；2023 年底推出委托成交合流协议，将委托、撤单、成交合并进同一条流并按统一业务序号排序。
- **集合竞价平局规则不同**：多个价格成交量与剩余不平衡量打平时，深交所取离参考价（开盘取前收盘价、收盘取最近成交价）最近的价格，上交所取并列价格的中间价（不在最小价位上再四舍五入，见 [#24 第 6 节](/zh/posts/order-book-design/#auction)）。
- **扩展方式**：将来接上交所时另写一个 `include/sse/` 构建器，直接复用 `ArrayBook` 和 `OrderStore`，不往 `BookBuilderSZ` 里堆交易所分支。

## 5. 行情接入轻版与收包层（M3）

这块对应厂商行情 SDK 内部替用户藏掉的那一段（收组播、拆帧解码、频道定序、缺口补数），在 Linux / WSL1 下拆成 6 个实盘头文件并接到 `BookBuilderSZ`。核心结构是**热核单线程跑到底，内核 TCP 重传彻底隔离到冷路径线程**。

<svg viewBox="0 0 800 320" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="M3 行情接入架构图：上方热核单线程依次执行收包后端（BlockingRecvMsg、BusyPollRecvMMsg、DpdkRecvBurst 三选一）、Binary 解码（decode_datagram/decode_one_frame）、ChannelSequencer 序号重组与 A/B 双路仲裁、按序交付 BookBuilderSZ；下方冷路径线程 RetransmitWorker 通过两条无锁 SpscQueue 与热核交互，负责非阻塞 TCP 390094 补发。" style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <defs>
    <marker id="obsm3" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="obs-ah"/></marker>
  </defs>
  <rect class="obs-bg" width="800" height="320" rx="10"/>
  <rect class="obs-s" x="16" y="14" width="768" height="148" rx="8"/>
  <text class="obs-hd" x="28" y="34">热核线程（单核独占，无锁、无 TCP 系统调用）</text>
  <rect class="obs-c" x="28" y="46" width="166" height="102" rx="6"/>
  <text class="obs-hd" x="38" y="65">收包后端（poll 接口）</text>
  <text class="obs-t" x="38" y="85">BlockingRecvMsg</text>
  <text class="obs-t" x="38" y="104">BusyPollRecvMMsg</text>
  <text class="obs-t" x="38" y="123">DpdkRecvBurst</text>
  <text class="obs-d" x="38" y="141">单路 / A+B 双路组播</text>
  <path class="obs-l" d="M194 97 L218 97" marker-end="url(#obsm3)"/>
  <rect class="obs-c" x="220" y="46" width="154" height="102" rx="6"/>
  <text class="obs-hd" x="230" y="65">Binary 解码</text>
  <text class="obs-d" x="230" y="83">binary_codec_sz.h</text>
  <text class="obs-t" x="230" y="103">逐字节大端移位</text>
  <text class="obs-t" x="230" y="122">Checksum + 预检长度</text>
  <text class="obs-d" x="230" y="141">模板回调零虚调用</text>
  <path class="obs-l" d="M374 97 L398 97" marker-end="url(#obsm3)"/>
  <rect class="obs-m" x="400" y="46" width="212" height="102" rx="6"/>
  <text class="obs-hd" x="410" y="65">ChannelSequencer</text>
  <text class="obs-d" x="410" y="83">channel_sequencer.h</text>
  <text class="obs-t" x="410" y="103">next_seq_ 顺次直交</text>
  <text class="obs-t" x="410" y="122">A/B 双路仲裁 + buffer_</text>
  <text class="obs-d" x="410" y="141">gap_windows_ + 心跳尾包</text>
  <path class="obs-l" d="M612 97 L636 97" marker-end="url(#obsm3)"/>
  <rect class="obs-o" x="638" y="46" width="134" height="102" rx="6"/>
  <text class="obs-hd" x="648" y="65">订单簿重建</text>
  <text class="obs-t" x="648" y="88">BookBuilderSZ</text>
  <text class="obs-t" x="648" y="109">PriceCageSZ</text>
  <text class="obs-t" x="648" y="130">ArrayBook</text>
  <path class="obs-l" d="M460 148 L460 212" marker-end="url(#obsm3)"/>
  <text class="obs-d" x="316" y="182">req_q_（SPSC）：{ch, beg, end}</text>
  <text class="obs-d" x="334" y="198">提交时热核 inflight_reqs_++</text>
  <path class="obs-l" d="M552 212 L552 148" marker-end="url(#obsm3)"/>
  <text class="obs-d" x="562" y="182">resp_q_（SPSC）：补发帧 + Done</text>
  <text class="obs-d" x="562" y="198">inflight_reqs_==0 时零触碰</text>
  <rect class="obs-o" x="16" y="214" width="768" height="92" rx="8"/>
  <text class="obs-hd" x="28" y="234">冷路径线程 RetransmitWorker（exclude_cpu 避开热核，跑内核非阻塞 TCP）</text>
  <rect class="obs-c" x="28" y="246" width="246" height="48" rx="6"/>
  <text class="obs-t" x="38" y="266">TcpRetransmitClient（非阻塞）</text>
  <text class="obs-d" x="38" y="284">NonBlockTxBuffer 发 390094 + poll 收</text>
  <path class="obs-l" d="M274 270 L306 270" marker-end="url(#obsm3)"/>
  <rect class="obs-c" x="308" y="246" width="224" height="48" rx="6"/>
  <text class="obs-t" x="318" y="266">流式 decode_one_frame</text>
  <text class="obs-d" x="318" y="284">解补发帧与 390094 结束响应</text>
  <path class="obs-l" d="M532 270 L564 270" marker-end="url(#obsm3)"/>
  <rect class="obs-c" x="566" y="246" width="206" height="48" rx="6"/>
  <text class="obs-t" x="576" y="266">pending_out + 1:1 Done</text>
  <text class="obs-d" x="576" y="284">resp_q_ 满时暂存，断连也回 Done</text>
</svg>

**M3 文件与类职责总览**

| 文件 | 核心类 / 函数 | 负责什么 |
|---|---|---|
| `include/net/udp_receiver.h` | `BlockingRecvMsg`、`BusyPollRecvMMsg`、`poll_dual_blocking` | 内核 UDP 组播收包（阻塞单包 / 非阻塞批量 32 包 / 双路 `::poll` 多路复用） |
| `include/net/dpdk_receiver.h` | `DpdkRecvBurst` | DPDK 用户态 PMD 批量收以太网帧、手剥 Eth/IPv4/UDP 头、零拷贝交付载荷并归还 `mbuf` |
| `include/szse/binary_codec_sz.h` | `encode_*`、`decode_one_frame`、`decode_datagram` | 深交所 Binary 四种帧的大端编解码、流式拆帧、校验和与非股票精度跳过 |
| `include/feed/channel_sequencer.h` | `ChannelSequencer` | 单频道定序、有界乱序缓存、A/B 双路组播仲裁、独立缺口宽限期与心跳尾包检测 |
| `include/net/spsc_queue.h` | `SpscQueue<T, Capacity>` | 热核与冷线程间的无锁有界环形队列（64B 缓存行隔离 + 本地缓存下标） |
| `include/net/tcp_retransmit.h` | `NonBlockTxBuffer`、`TcpRetransmitClient`、`RetransmitWorker`、`TcpRetransmitServer` | 非阻塞 TCP `390094` 客户端/服务端，以及独立冷路径重传工作线程 |
| `tools/mcast_sub.cpp` / `dpdk_sub.cpp` | `run_receiver<Receiver>` / `main` | 将上述 6 个头文件拼成热核主循环，挂载离线静态参数与 `--verify` 对拍 |

### 5.1 收包层：统一 `poll(on_packet)` 背后的三条路线

`udp_receiver.h` 与 `dpdk_receiver.h` 都只暴露同一个模板方法 `poll(on_packet)`，回调签名为 `void(std::span<const std::uint8_t>)`，下游解码、定序与建簿代码完全不感知底层收包方式。

| 收包类 | 底层调用 | 单次批量 | 双路 / 零拷贝关键处理 |
|---|---|---|---|
| `BlockingRecvMsg` | 阻塞 `::recvmsg`（带 `SO_RCVTIMEO`） | 1 包 | 双路模式改走 `poll_dual_blocking`：用 `::poll` 同时监听 A/B 两个 `fd`，仅对就绪的一路交替 `MSG_DONTWAIT` 排空，防止一路断流时卡死在死 socket 超时上拖垮另一路 |
| `BusyPollRecvMMsg` | 非阻塞 `::recvmmsg(..., MSG_DONTWAIT)` | 最多 32 包 | 构造时预先绑好 32 组 `bufs_` / `iov_` / `msgs_`，热循环零拷贝指针组装，摊薄系统调用开销 |
| `DpdkRecvBurst` | 用户态 `rte_eth_rx_burst` | 最多 32 帧 | 预建 8,191 个 `mbuf` 的 `mempool`（单核 cache 256）；热循环手剥 L2 Ethernet(14B) + L3 IPv4(`IHL*4`) + L4 UDP(8B) 并过滤组播 IP/端口，以 `std::span` 交付纯载荷后立即 `rte_pktmbuf_free` 归还池中 |

- **物理机与 WSL1 双运行模式**：`DpdkConfig` 在物理机走 `--pci` + `--hugepages` 接真实网口；在无物理网卡的本机 / WSL1 环境走 `--vdev=net_pcap0,rx_pcap=...` 虚拟 PMD 跑通整条用户态收包与冷核重传链路。
- **与实习厂商 SDK（宏汇 / 国泰）的对照**：厂商 SDK 把收包、拆帧、定序、重传全部包进黑盒回调，用户只能接回调字段；自己写完 M3 后，每一跳的边界、队列和故障点都透明可控。

### 5.2 深交所 Binary 协议编解码与流式拆帧（`binary_codec_sz.h`）

<svg viewBox="0 0 820 470" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="binary_codec_sz.h 数据形态与函数用途全景图。顶部分层边界说明网络层先剥离以太网、IP、UDP、TCP 包头，binary_codec_sz.h 只处理纯深交所应用层字节。左列为编码端：模拟交易所回放端调用 encode_order、encode_exec、encode_heartbeat，实盘接收端冷线程调用 encode_resend 发出 56 字节请求。中列为线上统一大端字节帧格式，以及 UDP 一包多帧入口 decode_datagram 与 TCP 流式入口 decode_one_frame。右列为 decode_one_frame 配合 detail::parse_*_body 完成长度预检、校验和与静态回调分派，输出 OrderMsgSZ、ExecMsgSZ、SkippedTickSZ、ResendMsgSZ 与 HeartbeatMsgSZ，以及错误出口。底部说明单测使用的严格单体包装 decode_order_body 与 decode_exec_body。" style="display:block;width:820px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
<defs>
<marker id="codecm" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto">
<path class="obs-ah" d="M0 0 L10 5 L0 10 z"/>
</marker>
</defs>
<rect class="obs-bg" x="1" y="1" width="818" height="468" rx="10"/>
<rect class="obs-o" x="18" y="14" width="784" height="36" rx="6"/>
<text class="obs-t" x="410" y="29" text-anchor="middle">分层边界：内核 / udp_receiver / dpdk_receiver 先剥离 L2 / IP / UDP / TCP 包头</text>
<text class="obs-d" x="410" y="44" text-anchor="middle">→ binary_codec_sz.h 只处理纯深交所 Binary 应用层字节（不涉及 UDP / TCP 协议）</text>
<text class="obs-hd" x="18" y="73">编码：结构体 → 帧</text>
<text class="obs-hd" x="256" y="73">线上：大端字节流</text>
<text class="obs-hd" x="522" y="73">解码：字节流 → 结构体</text>
<rect class="obs-c" x="18" y="82" width="210" height="176" rx="8"/>
<text class="obs-hd" x="30" y="102">模拟交易所 / 回放端</text>
<text class="obs-d" x="30" y="119">mcast_pub, pcap_gen,</text>
<text class="obs-d" x="30" y="134">TcpRetransmitServer</text>
<text class="obs-t" x="30" y="156">OrderMsgSZ, ExecMsgSZ,</text>
<text class="obs-t" x="30" y="172">HeartbeatMsgSZ</text>
<path class="obs-l" d="M42 179 V199" fill="none" marker-end="url(#codecm)"/>
<text class="obs-t" x="30" y="213">encode_order()</text>
<text class="obs-t" x="30" y="229">encode_exec()</text>
<text class="obs-t" x="30" y="245">encode_heartbeat()</text>
<rect class="obs-s" x="18" y="274" width="210" height="120" rx="8"/>
<text class="obs-hd" x="30" y="294">实盘接收端冷线程</text>
<text class="obs-d" x="30" y="311">TcpRetransmitClient</text>
<text class="obs-t" x="30" y="331">ResendMsgSZ（status=0 请求）</text>
<path class="obs-l" d="M42 337 V354" fill="none" marker-end="url(#codecm)"/>
<text class="obs-t" x="30" y="367">encode_resend()</text>
<text class="obs-d" x="30" y="384">→ 56B TCP 重传请求</text>
<rect class="obs-o" x="256" y="82" width="238" height="154" rx="8"/>
<text class="obs-hd" x="268" y="102">统一帧格式</text>
<rect class="obs-s" x="268" y="112" width="86" height="40"/>
<rect class="obs-m" x="354" y="112" width="68" height="40"/>
<rect class="obs-c" x="422" y="112" width="60" height="40"/>
<text class="obs-t" x="311" y="129" text-anchor="middle">Header 8B</text>
<text class="obs-d" x="311" y="144" text-anchor="middle">MsgType+Len</text>
<text class="obs-t" x="388" y="129" text-anchor="middle">Body</text>
<text class="obs-d" x="388" y="144" text-anchor="middle">12..66B</text>
<text class="obs-t" x="452" y="129" text-anchor="middle">Tail 4B</text>
<text class="obs-d" x="452" y="144" text-anchor="middle">校验和</text>
<text class="obs-d" x="268" y="171">逐字节移位 read_be* / write_be*</text>
<text class="obs-d" x="268" y="186">（无 reinterpret_cast UB）</text>
<text class="obs-t" x="268" y="207">300192: 63B | 300191: 78B</text>
<text class="obs-t" x="268" y="224">390094: 56B | 390095: 24B</text>
<rect class="obs-c" x="256" y="262" width="238" height="132" rx="8"/>
<text class="obs-hd" x="268" y="282">两个解码入口</text>
<text class="obs-t" x="268" y="301">UDP 报文（≤16 帧拼包）</text>
<text class="obs-t" x="268" y="317">→ decode_datagram()</text>
<text class="obs-d" x="268" y="332">循环调用 decode_one_frame()</text>
<path class="obs-l" d="M268 342 H482" fill="none" stroke-dasharray="3 3"/>
<text class="obs-t" x="268" y="361">TCP 字节流（可能半包 / 粘包）</text>
<text class="obs-t" x="268" y="378">→ 直接调 decode_one_frame()</text>
<rect class="obs-m" x="522" y="82" width="280" height="246" rx="8"/>
<text class="obs-hd" x="534" y="102">decode_one_frame()</text>
<text class="obs-d" x="534" y="118">+ detail::parse_*_body()</text>
<text class="obs-d" x="534" y="136">1. 包头与定长预检 → 2. 校验和</text>
<text class="obs-d" x="534" y="151">→ 3. 解析并静态回调分派</text>
<rect class="obs-c" x="532" y="160" width="260" height="37" rx="5"/>
<text class="obs-t" x="542" y="175">300192 Ok → h.on_order(OrderMsgSZ)</text>
<text class="obs-t" x="542" y="190">300191 Ok → h.on_exec(ExecMsgSZ)</text>
<rect class="obs-c" x="532" y="201" width="260" height="37" rx="5"/>
<text class="obs-d" x="542" y="216">300192 / 300191 跳过占位（4 类原因）</text>
<text class="obs-t" x="542" y="231">→ h.on_skipped(SkippedTickSZ)</text>
<rect class="obs-c" x="532" y="242" width="260" height="37" rx="5"/>
<text class="obs-d" x="542" y="257">390094 → decode_resend_body()</text>
<text class="obs-t" x="542" y="272">→ h.on_resend(ResendMsgSZ, st=1/2/4)</text>
<rect class="obs-c" x="532" y="283" width="260" height="37" rx="5"/>
<text class="obs-d" x="542" y="298">390095 → decode_heartbeat_body()</text>
<text class="obs-t" x="542" y="313">→ h.on_heartbeat(HeartbeatMsgSZ)</text>
<rect class="obs-c" x="522" y="348" width="280" height="46" rx="8"/>
<text class="obs-t" x="534" y="367">错误出口：NeedMore | BadChecksum</text>
<text class="obs-t" x="534" y="384">| BadBody（仅帧头长度损坏）</text>
<path class="obs-l" d="M228 165 H254" fill="none" marker-end="url(#codecm)"/>
<path class="obs-l" d="M228 334 H242 V205 H254" fill="none" marker-end="url(#codecm)"/>
<path class="obs-l" d="M375 236 V260" fill="none" marker-end="url(#codecm)"/>
<path class="obs-l" d="M494 328 H508 V114 H520" fill="none" marker-end="url(#codecm)"/>
<path class="obs-l" d="M662 328 V346" fill="none" marker-end="url(#codecm)"/>
<rect class="obs-c" x="18" y="406" width="784" height="48" rx="8" stroke-dasharray="5 4"/>
<text class="obs-t" x="410" y="426" text-anchor="middle">严格单体包装（供单测）：decode_order_body() / decode_exec_body() 内部调 detail::parse_*_body()</text>
<text class="obs-d" x="410" y="443" text-anchor="middle">返回 std::optional：仅 Ok 返回结构体；Skipped / Invalid 一律返回 nullopt</text>
</svg>

1. **统一帧格式与 4 种消息（不涉及 UDP / TCP 协议头）**
   - 网络层包头已由内核或 `dpdk_receiver.h` 提前剥离，本文件只在“纯大端字节流”和“内存 C++ 结构体”之间转换。
   - 每帧固定为 `Header(8B: MsgType 4B + BodyLength 4B) + Body + Tail(4B: Checksum)`，其中 `Checksum` 为包头到包体所有字节无符号累加 `% 256`。
   - 支持 `300192` 逐笔委托（Body 51B / 整帧 63B）、`300191` 逐笔成交或撤单（Body 66B / 整帧 78B）、`390094` 重传请求/响应（Body 44B / 整帧 56B，**双向共用**，`resend_status = 0` 为接收端发给网关的请求，`1/2/4` 为网关发回的结束响应）、`390095` 频道心跳（Body 12B / 整帧 24B）。
   - 回放端按一包最多 16 帧（≤ 1,400B，低于以太网 1,500B MTU 避免 IP 分片）打包发送。
2. **逐字节大端移位读写**
   - 协议整数字段是大端且不按 8 字节对齐（委托帧长 63B 为奇数，`seq` 在偏移 10、`price` 在偏移 33）。全部用 `detail::read_be16/32/64` 与 `write_be*` 按字节移位读写，避开对象生存期、严格别名与未对齐访问 UB，且 `-O2` 下直接折叠成 `mov + bswap`（原理详见 [#13 第 1.4 节](/zh/posts/type-punning-calls-compiler-hints/#wire-struct)）。
3. **`decode_one_frame` 五步拆帧（TCP 字节流与 UDP 报文共用）**
   - **① 包头够长检查**：不足 8B 返回 `NeedMore`。
   - **② 包头长度预检**：`body_len > kMaxBodyLen`（64 KiB）或已知 `MsgType` 的 `body_len` 与定长不符，立刻返回 `BadBody` 且 `consumed = 0`（TCP 客户端见 `consumed == 0` 主动断连，防止坏包头把字节流永久卡死在 `NeedMore`）。
   - **③ 整帧够长与 Checksum 校验**：不足整帧返回 `NeedMore`；校验和不匹配推进 `consumed = frame_len` 并返回 `BadChecksum`。
   - **④ 字段合法性与跳过分流**：校验市场来源 `"102"`、`raw_qty > 0`、`time >= 0`、限价/成交价 `> 0` 与方向枚举；任何校验和合法但无法或不应用于股票订单簿的帧（次分价格、小数股数、未知枚举或字段超界）均返回 `BodyDecodeResult::Skipped`，填充带 `SkipReason` 的 `SkippedTickSZ` 通知上层 `on_skipped` 只推进序号、不进股票订单簿且不中断整包后续帧。
   - **⑤ 模板静态回调分发**：直接调 `h.on_order` / `h.on_exec` / `h.on_resend` / `h.on_heartbeat`，零虚函数、不打包 `std::variant`，允许编译器内联；未知但校验合法的 `MsgType` 直接跳过返回 `Ok`。
   - **`decode_datagram`**：在单个 UDP 负载里循环调 `decode_one_frame`，中途遇错立刻停止并返回已解帧数。

### 5.3 单频道序号重组与 A/B 双路仲裁（`channel_sequencer.h`）

1. **核心状态字段**
   - `next_seq_`：下一条期望按序交付的频道序号（默认从 1 起）。
   - `buffer_`：`std::map<OrderId, BufferedTick>` 有界乱序缓存（上限 `max_buffer_size_ = 65536`），条目类型 `std::variant<std::monostate, OrderMsgSZ, ExecMsgSZ>`（`monostate` 对应跳过占序号的非股票帧）。
   - `requested_upto_`：已经发起过重传请求的最大序号，防重复请求同一缺口。
   - `last_known_seq_` 与 `end_seen_`：结合 `390095` 频道心跳的 `last_seq` 与 `EndOfChannel` 检测尾部丢包并判断整频道收齐（`end_seen_ && next_seq_ > last_known_seq_ && buffer_.empty()`）。
   - `feed_max_seq_[2]` 与 `gap_windows_`：双路模式下分别记录 A/B 两路见过的最大序号，以及每段未请求缺口各自的首次出现时间（按序号单调递增的 `std::deque<GapWindow>`）。
2. **收到序号 `seq` 时的三条路径**
   - **先做频道过滤**：`m.channel != channel_` 直接计数 `wrong_channel` 丢弃，防跨频道串帧污染序号。
   - **`seq < next_seq_`（重复/过期）**：计入 `duplicates` 丢弃，但仍先推进该路 `feed_max_seq_` 并检查双路缺口（因为重复包也证明该路已经越过早先的缺口）。
   - **`seq == next_seq_`（正常顺次）**：零缓冲直接调 `on_deliver`，推进 `next_seq_`，再顺手把 `buffer_` 头部连续齐备的条目全部 `drain` 交付。
   - **`seq > next_seq_`（超前乱序）**：未满上限则存入 `buffer_`；已满则计入 `overflows` 并不对溢出消息逐条发重传风暴，等队头补齐缓存排空后再一次性批量补齐溢出段。
3. **A/B 双路仲裁走查（带数字例子，当前期望 `next_seq_ = 100`）**
   - **场景 A（单路丢包，零 TCP）**：A 路丢了 100、先收到 101（`max_A = 101, max_B = 99`），状态机把 101 暂存入 `buffer_`，在 `gap_windows_` 记下 `{end_seq = 100, since_ns = t0}`，**不发 TCP**；200 µs 后 B 路送来 100，立刻交付 100 并 `drain` 出 101，记 `arbiter_saves++`，全程 0 次 TCP 请求。
   - **场景 B（双路同丢，立刻补发）**：A 路收到 101 后，B 路也跳过了 100 直接送来 101（`max_A = 101, max_B = 101`）。此时 `min(max_A, max_B) = 101 >= 100`，立刻确认双路同丢，跳过 `buffer_` 已有项只向 TCP 请求精确缺失区间 `[100, 100]`，不用傻等宽限期。
   - **场景 C（单路断流 + 前后相接缺口）**：A 路持续推进而 B 路断流时，每段新缺口在 `gap_windows_` 里独立计时；`poll_gap_timeout` 只对已满 `gap_grace_ns_`（类默认 500 µs，`mcast_sub` 默认 5 ms）的前缀缺口发补发，绝不提前打断后面刚出现的新缺口；`retry_pending_gap` 在双路模式下也只重试 `<= requested_upto_` 的区间，不抢跑宽限期。
4. **宽限期取舍与建议的策略层三档反应（策略层告警尚未实现）**
   - **宽限期只权衡“上游频控”与“失明窗口”**：双路模式下，即便宽限期偏短导致误发重传，迟到的 UDP 帧到达后仍会立刻填平缺口并推进订单簿，不需要等 TCP 回包（后到的 TCP 重复帧按 `seq < next_seq_` 直接丢弃）；因此宽限期过短只会造成无效重传冲击上游频控，过长则在真丢包时白白拉长滞后窗口，实盘按 A/B 时差与正常乱序高分位设定。
   - **建议的策略层三档反应（当前仓库边界止于 `BookBuilderSZ`，尚未接入策略侧通知与风控熔断）**：
     - **微秒级日常乱序（仅双路模式：`has_gap() == true` 且未超宽限期）**：只将超前帧压入 `buffer_` 暂缓推簿以保证委托/撤单顺序正确，**不向策略侧发 `STALE` 告警**，避免几微秒的常规乱序引发误撤单。（注：单路模式及当前 `dpdk_sub` 无宽限期，遇首条乱序即触发 `on_gap`。）
     - **确认真缺包（双路模式下 `on_gap` 触发 TCP 重传）**：说明即将进入几百 µs 至数 ms 的滞后窗口（此时用过期盘口下单易吃逆向选择），建议向策略侧推送 `CHANNEL_STALE` 暂停发单或执行保护性撤单；待补齐排空且满足 `!seq.has_gap() && !book.has_holding()` 后再推送 `CHANNEL_LIVE` 恢复交易。
     - **缺口持续超时仍未补齐**：`RetransmitDone.status != 1` 也可能来自单次断连重连且缺口已被 B 路顺手填平，因此**不应单凭一次 `status != 1` 就全撤**，而应在缺口持续超过风控截止时间仍未追平时再触发熔断全撤，或切换备用行情源与快照重建。

### 5.4 冷热线程分离与无锁队列（`spsc_queue.h` / `tcp_retransmit.h`）

<svg viewBox="0 0 800 442" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="RetransmitWorker 单对象双线程按成员分地盘示意：内存里只有 1 个 RetransmitWorker 对象，热核构造时通过 worker_ = std::thread([this]{ run_cold_loop(); }) 把同一个 this 交给冷线程。上方蓝色区为热核独占（submit/drain 与 alignas(64) inflight_reqs_ 等非原子计数）；中间绿色区为两线程唯一共享的无锁交接桥（req_q_、resp_q_ 两条 SPSC 队列与少量原子标志）；下方暖色区为冷核独占（client_ 非阻塞 TCP、run_cold_loop 栈上的 cold_inflight/pending_out，以及持有 self=*this 的 ColdHandler 静态回调）。" style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <defs>
    <marker id="rwm" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="obs-ah"/></marker>
  </defs>
  <rect class="obs-bg" x="1" y="1" width="798" height="440" rx="10"/>
  <rect fill="none" stroke="#8a8f98" stroke-width="1.4" stroke-dasharray="6 4" x="14" y="12" width="772" height="418" rx="10"/>
  <text class="obs-hd" x="28" y="34">同一个 RetransmitWorker 对象（内存里只有 1 份，由热核启动时构造）</text>
  <text class="obs-d" x="28" y="52">构造时执行：worker_ = std::thread([this]() { run_cold_loop(); });  →  把同一个 this 交给后台冷线程</text>

  <!-- 热核独占区 -->
  <rect class="obs-s" x="28" y="64" width="744" height="100" rx="8"/>
  <text class="obs-hd" x="42" y="84">热核线程地盘（只由热核调用和读写，无锁、零系统调用）</text>
  <rect class="obs-c" x="42" y="94" width="332" height="58" rx="6"/>
  <text class="obs-hd" x="54" y="113">对外入口函数</text>
  <text class="obs-t" x="54" y="131">submit(ch, beg, end)  /  has_inflight()  /  drain(...)</text>
  <text class="obs-d" x="54" y="146">热核主循环每圈调用；不碰 socket，也不碰冷核成员</text>
  <rect class="obs-c" x="392" y="94" width="366" height="58" rx="6"/>
  <text class="obs-hd" x="404" y="113">热核私有成员（alignas(64) 独立缓存行，非原子）</text>
  <text class="obs-t" x="404" y="131">inflight_reqs_ · requests_submitted_ · frames_received_</text>
  <text class="obs-d" x="404" y="146">99.99% 无丢包时 inflight_reqs_ == 0，drain() 直接返回</text>

  <!-- 上方空白间隙里的桥接箭头（y=164..202，不碰任何框内文字） -->
  <path class="obs-l" d="M160 164 V200" marker-end="url(#rwm)"/>
  <text class="obs-d" x="170" y="187">submit 写 req_q_（inflight_reqs_++）</text>
  <path class="obs-l" d="M415 202 V166" marker-end="url(#rwm)"/>
  <text class="obs-d" x="425" y="187">drain 读 resp_q_（见 Done 时 --）</text>

  <!-- 跨线程无锁交接桥 -->
  <rect class="obs-m" x="28" y="202" width="744" height="74" rx="8"/>
  <text class="obs-hd" x="42" y="222">跨核交接桥（两线程唯一共同访问的成员，全部无锁）</text>
  <rect class="obs-c" x="42" y="230" width="236" height="36" rx="5"/>
  <text class="obs-t" x="54" y="246">req_q_（SPSC, 1024）</text>
  <text class="obs-d" x="54" y="260">热核写 head_ → 冷核读 tail_</text>
  <rect class="obs-c" x="292" y="230" width="246" height="36" rx="5"/>
  <text class="obs-t" x="304" y="246">resp_q_（SPSC, 16384）</text>
  <text class="obs-d" x="304" y="260">冷核写 head_ → 热核读 tail_</text>
  <rect class="obs-c" x="552" y="230" width="206" height="36" rx="5"/>
  <text class="obs-t" x="564" y="246">原子状态标志</text>
  <text class="obs-d" x="564" y="260">stop_ · connected_ · timeouts_</text>

  <!-- 下方空白间隙里的桥接箭头（y=276..314，不碰任何框内文字） -->
  <path class="obs-l" d="M160 276 V312" marker-end="url(#rwm)"/>
  <text class="obs-d" x="170" y="299">冷核 pop 请求 → client_.request()</text>
  <path class="obs-l" d="M415 314 V278" marker-end="url(#rwm)"/>
  <text class="obs-d" x="425" y="299">ColdHandler 经 self.push_to_hot 塞回补包</text>

  <!-- 冷核独占区 -->
  <rect class="obs-o" x="28" y="314" width="744" height="102" rx="8"/>
  <text class="obs-hd" x="42" y="334">冷核线程地盘（worker_ 跑 this-&gt;run_cold_loop()，exclude_cpu 避开热核）</text>
  <rect class="obs-c" x="42" y="344" width="224" height="60" rx="6"/>
  <text class="obs-hd" x="54" y="362">冷核私有成员：client_</text>
  <text class="obs-t" x="54" y="379">TcpRetransmitClient</text>
  <text class="obs-d" x="54" y="395">非阻塞 fd_ · NonBlockTxBuffer · rx_buf_</text>
  <rect class="obs-c" x="280" y="344" width="224" height="60" rx="6"/>
  <text class="obs-hd" x="292" y="362">run_cold_loop() 栈局部状态</text>
  <text class="obs-t" x="292" y="379">cold_inflight · pending_out</text>
  <text class="obs-d" x="292" y="395">last_progress_at · conn_useful</text>
  <rect class="obs-c" x="518" y="344" width="240" height="60" rx="6"/>
  <text class="obs-hd" x="530" y="362">ColdHandler{ self = *this }</text>
  <text class="obs-t" x="530" y="379">on_order / on_exec / on_resend</text>
  <text class="obs-d" x="530" y="395">decode_one_frame 按类型静态回调</text>
</svg>

1. **`SpscQueue<T, Capacity>` 的内存布局**
   - 容量编译期强制为 2 的幂次（`idx & (Capacity - 1)` 零取模），用单调递增无符号下标 `head - tail == Capacity` 判满，不浪费哨兵槽位。
   - 三条独立 64B 缓存行：生产者独占 `alignas(64) head_` + `cached_tail_`，消费者独占 `alignas(64) tail_` + `cached_head_`，数据区 `alignas(64) buf_`。仅在本地缓存判定满/空时才 `memory_order_acquire` 读对端原子下标，大幅减少跨核缓存行乒乓。
2. **`RetransmitWorker` 单对象双线程分地盘与协作协议**
   - **同一个对象，按成员切出三块地盘**：内存里自始至终只有 **1 个** `RetransmitWorker` 对象。热核启动时构造它，构造函数顺手起了一条后台线程 `worker_ = std::thread([this]() { run_cold_loop(); });`，把同一个 `this` 交给冷线程。两线程绝不互相碰对方的私有成员，只在中间的无锁 `SpscQueue` 与原子状态处交接，从而零锁且无缓存行争抢。
   - **热核侧（`submit` / `has_inflight` / `drain`）**：发现真缺口时 `submit` 往 `req_q_` 写 24B 请求并把热核私有普通变量 `inflight_reqs_++`（`alignas(64)` 独立缓存行，零系统调用）；99.99% 无丢包时段 `inflight_reqs_ == 0`，主循环连 `resp_q_` 的缓存行都不碰；一旦有在途请求，即使后来 B 路先补平了缺口（`has_gap()` 变 `false`），仍靠 `inflight_reqs_ > 0` 把迟到的 TCP 帧全部排空，直到消费到 `RetransmitDone` 才 `inflight_reqs_--`。
   - **冷核侧（`run_cold_loop` 与 `ColdHandler`）**：
     - `decode_one_frame` 一次可能解出 5 种不同结构体（`OrderMsgSZ` / `ExecMsgSZ` / `SkippedTickSZ` / `HeartbeatMsgSZ` / `ResendMsgSZ`），因此不靠单一返回值返回，而是按帧类型静态回调 `ColdHandler` 的 `on_order` / `on_exec` / `on_skipped` / `on_heartbeat` / `on_resend`；`ColdHandler` 内部持有 `RetransmitWorker& self`（即同一个 `*this`），在回调里直接调 `self.push_to_hot(...)` 把补发帧与 `RetransmitDone` 塞回 `resp_q_`（心跳直接忽略）；
     - 启动时若指定 `exclude_cpu`（如 `dpdk_sub` 在 `rte_eal_init` 前传入 `exclude_cpu = 0`），主动清掉热核亲和位，防止真机 Linux 下和 DPDK 抢核；
     - 底层 `TcpRetransmitClient` 全程非阻塞收发（写缓冲用 `NonBlockTxBuffer` 遇 `EAGAIN` 暂存，无 `usleep`），空闲时也持续读走并解码到达的字节（心跳读掉后才能看到排在后面的 EOF），断线立即发现并自动重连；重连默认按退避间隔（100 ms）进行，只有完成过补发且无未答请求的连接断开后才免退避重连一次，防止“接受即关闭”的服务端引发重连风暴；对端发完完整响应后顺手关闭连接时，先解码完已读入 `rx_buf_` 的合法帧再清理连接；
     - 收到补发帧经 `decode_one_frame` 推入 `resp_q_`（`resp_q_` 满时先暂存冷线程本地 `pending_out`，永不阻塞热核）；
     - 无论正常收到 `390094` 响应、发送失败/对端断连、TCP 字节流出现坏校验和主动断开，还是在途请求无进展超时（默认 2,000 ms，只有补发逐笔帧和 `390094` 响应刷新计时，`390095` 心跳不算），都按 **1:1** 补齐 `RetransmitDone`（异常置 `status = 255` 并计数 `failed_responses`），防止 `inflight_reqs_` 泄漏；无在途请求时冷核每轮读一次 socket 后 `sleep_for(200 µs)`，有在途请求时用 `::poll` 等 socket 就绪。
3. **为什么冷核 TCP 不忙轮询，也不用 `eventfd` 唤醒**
   - **重传极少，且慢在网络往返与（单路缺口时的）宽限期**：物理隔离的双路组播在正常交易日触发 TCP 重传极少（频发说明根因在热路径丢包，不该靠重传兜底）。单次重传要过上游查历史和 TCP 往返（单路缺口还需等宽限期；双路同丢则跳过宽限期立刻触发），总耗时仍在几百 µs 到几 ms；拿一整颗物理核 100% 空转去省 `::poll` 约 5 µs 的唤醒时间收益极低，反而白白占掉核数、共享 L3 缓存和睿频预算。
   - **冷核最怕的是“运行期永久卡死”，不是慢几微秒**：一旦真丢包，盘口已经滞后，靠 TCP 赢不回这 1 ms 的竞速，策略只能先停单避险。冷核在运行期（除启动构造时的首次阻塞 `connect` 外）重点保证**链路故障后能自动恢复**——写满走非阻塞缓冲不堵死、服务端断开能及时发现并重连、收到坏校验和或坏帧头立刻断连重连、对方沉默无进展按超时强制结案重试，尽快把停机窗口收短。
   - **用 `sleep_for(200 µs)` 自己醒，换热核提交请求零系统调用**：如果冷核空闲时死睡在 `epoll_wait` 上，热核往 SPSC 队列放完请求后就必须调 `write(eventfd)` 系统调用唤醒它，让热核陷入内核并引发调度抖动。改为冷核每 `200 µs` 自己醒来扫一眼队列（顺便查连接是否已断）后，热核提交请求只需写 24 字节内存就继续收包——用平均 `100 µs` 的冷核自醒延迟（相对毫秒级 TCP 重传几乎无感），保住正常收包与提交热路径不进内核（注：`dpdk_sub` 仅在等待缺口补包的空轮询分支调用 `yield()` 礼让）。

### 5.5 主循环串联与端到端验收（`mcast_sub.cpp` / `dpdk_sub.cpp`）

热核 `while (!seq.finished())` 每轮只做 5 件事：
1. **收包**：阻塞单路调 `rx_a.poll`，阻塞双路调 `poll_dual_blocking(rx_a, ..., rx_b, ...)`，忙轮询/DPDK 调 `rx.poll`；
2. **解码与定序**：回调内 `decode_datagram` → `ChannelSequencer::on_order/on_exec/on_skip/on_heartbeat`，按序消息直接触发 `deliver` 喂给 `BookBuilderSZ`（委托前若 `has_holding()` 先 `settle()`）；
3. **排空冷路径回包**：仅当 `retx.has_inflight()` 时调 `retx.drain(...)`，将 TCP 补回的帧以 `FeedSource::Retransmit` 回注 `ChannelSequencer`；
4. **缺口超时与重试**：若 `seq.has_gap()`，双路调 `poll_gap_timeout`，且每当 `seq.next_seq()` 变动时重置 `last_retry_ns`，同一缺口卡住满 200 ms 才调 `retry_pending_gap`；收到包会顺延空闲超时，队头缺口则另有独立期限（两者都由 `--timeout-sec` 设定，默认 20 s），后续实时包再多也掩盖不了补不回来的缺口；
5. **收尾核对**：收到 `EndOfChannel` 且补齐全部序号后 `book.settle()`，对比离线 M2 整簿摘要与 `4740/4740` 十档快照。

**WSL1 端到端实测验收（全部场景快照 `4740/4740` 与整簿摘要 100% 一致）**

| 测试场景 | 丢包设定 | 仲裁救回条数 | TCP 请求次数 | TCP 补发帧数 | 验收结果 |
|---|---|---|---|---|---|
| `000001` 单路 5%（SPSC 冷重传） | 丢 719 包 | — | 718 | 12,080 | PASS（挂单 12,863） |
| `000001` A/B 双路各 5%（`blocking` / `busypoll`） | 双路同丢 48 包 | 10,144 | 48（−93.3%） | 768（零误发） | PASS |
| `300750` A/B 双路各 10%（`busypoll`） | 双路同丢 209 包 | 28,032 | 203（−89.9%） | 3,333（零误发） | PASS |
| `000001` 单边 5% / A 路 100% 断流（双模式） | A 丢 5% 或全断、B 0% | 全部由 B 路收齐 | 0 | 0 | PASS（B 收 14,300 包） |
| `000001` DPDK `net_pcap` 5% + 冷核 TCP | 丢 719 包 | — | 683 | 11,504 | PASS（收 13,582 帧） |
| `300750` DPDK `net_pcap` 0% | 0 | — | 0 | 0 | PASS（670 burst 收 21,432 帧） |

## 6. 离线验证与脚手架

`tools/` 和 `tests/` 下全是离线验证脚手架，实盘不编译也不运行，知道各自负责哪一层核对即可：

- **`tools/axsbe_text.h`**：把 AXOrderBook 样例文本日志解析成 `OrderMsgSZ` / `ExecMsgSZ` / `SnapMsgSZ`，并将价格统一换算成分、数量换算成股。
- **`tools/fill_checker.h`（`FillChecker`）**：跟在 `BookBuilderSZ` 旁边只读运行。每笔委托先调 `preview_holding()` 预测撮合成交序列，再和交易所紧跟的逐笔成交逐条比对对手委托号、价格和数量。
- **`tools/replay.cpp` + `tools/axob_digest.py`**：整日历史数据回放与三层对拍入口，同时提供 `--bench` 测速模式（配合 `tools/bench/` 下的构建、逐字节校验和配对测速脚本）。
- **`tools/mcast_pub.cpp` + `tools/mcast_sub.cpp` + `tools/pcap_gen.cpp` + `tools/dpdk_sub.cpp` + `tools/m4_bench.cpp`**：M3 组播随机丢包回放、内核 socket 接收端、DPDK `.pcap` 封装与用户态收包验收工具，以及 M4 端到端分段 P50/P99 测量工具。
- **`tests/`**：`ArrayBook` 和笨实现 `RefBook`（`map` + `list` + 哈希表）跑同一套 typed test 与 8 组 × 2 万步随机全量对拍，覆盖 1/2/63/64/65/129/401 档的位图边界；`tests/mutation_check.sh` 故意改坏 10 处全部抓到；连同解析、Binary 编解码（含 2 万次随机变异、坏长度、次分价格/小数股数/未知枚举跳过不卡频道）、频道序号重组与 A/B 仲裁（含跨频道过滤、独立缺口宽限、溢出防风暴与统计校准）、无锁 SPSC 跨线程压测、建簿、笼子、集合竞价一共 130 个单元测试全部通过，且在 WSL1 下通过 ASan+UBSan、TSan 与重传断线重连/静默超时回归验证。

**三层对拍分工**

| 层 | 比对对象 | 脚手架 | 抓哪类错 |
|---|---|---|---|
| 第 1 层 | 本地只读撮合预测 vs 交易所逐笔成交 | `FillChecker` | 价格优先、时间优先写错；档内排队顺序错 |
| 第 2 层 | 整本订单簿摘要 vs AXOrderBook Python 模型 | `replay --digest` + `axob_digest.py` | 10 档以外的错；两份独立实现对规则理解不一致 |
| 第 3 层 | 盘口前 10 档 vs 交易所行情快照 | `replay` 的 `matches_snapshot` | 最终盘口错；数据里没写的交易所隐含规则（如价格笼子） |

- **快照对齐方式**：样例文件中快照相对逐笔消息位置不准（大多落后 1–99 笔成交，也有超前），因此按 `NumTrades` 成交笔数对齐，而非按文件行序对齐。

**两只样例股票的全量验收结果**（两种构建器均通过，连续竞价倒挂数均为 `0`）

| 指标 | 000001 平安银行（主板，2022-04-22） | 300750 宁德时代（创业板，2022-04-26） |
|---|---|---|
| 逐笔总量 | 委托 12.2 万、成交 8.1 万、撤单 2.5 万 | 委托 18.7 万、成交 10.3 万、撤单 5.3 万 |
| 6 种 `BuildIssueSZ` | 全为 0 | 全为 0 |
| 连续竞价倒挂刻数 | 0（`BookBuilderSZ` / `MatchBuilderSZ`） | 0（`BookBuilderSZ` / `MatchBuilderSZ`） |
| 第 1 层成交核对 | 80,045 笔全对上（市价 373 笔中 4 笔提前止步） | 101,206 笔全对上（另 38 笔为藏单成交） |
| 第 2 层整簿摘要 | 122,359 笔委托前全一致 | 187,297 笔委托前全一致 |
| 第 3 层快照 10 档 | 4,740 / 4,740 | 4,740 / 4,740（不处理笼子仅 13 张） |
| 集合竞价 | 开盘 15.64 / 415,300；收盘 16.06 / 1,554,300 全对上 | 开盘 386.11 / 147,322；收盘 377.00 / 431,861 全对上 |
| 价格笼子 | 未启用 | 藏 418 笔，同时最多 7 笔，无消息释放 0 笔 |

## 7. 关键设计取舍与实现巧思

### 7.1 订单簿与逐笔重建层

1. **价格档用直接下标数组，不用有序树**
   - A 股有涨跌停，价格范围有界（20 元股票仅 401 档，买卖合计约 13 KB），访问档位只需一次减法；代价是开满涨跌停区间，且新股无涨跌幅限制时区间未定。
2. **每档记录每一笔委托，不只记档位总量**
   - 撤单只带委托号，且 `FillChecker` / `MatchBuilderSZ` 需要按排队顺序精确撮合，只记总量做不到；代价是撤单摘链需要访问前后两笔委托，可能触发额外缓存缺失。
3. **委托号直映大数组 `slot_of_`，不用哈希表**
   - **定位对标全频道单核引擎（方案 A）**：深交所 `ApplSeqNum` 在频道内连续递增，整条频道按序号顺序写入 `slot_of_` 零哈希、零冲突；代价是成交共用序号产生空洞，按全天最大号开表需占 130 MB 以上内存。
   - **单股回放的稀疏效应与方案 B 取舍**：离线样例只含单只股票但保留了全频道原始序号，实测 `000001` 仅占频道消息量约 0.68%，相邻新委托平均跨 275 个号（约 1.1 KB）、触碰 135 MB 表中 89% 的内存页，因而单股回放缓存缺失显著高于全频道顺序写；若业务改为只订阅少数标的的过滤架构（方案 B），索引应替换为紧凑开放寻址哈希表（三种部署架构对比与 1/16 临界点见[订单簿设计 4.3 节](/zh/posts/order-book-design/#lookup)）。
4. **`next_fresh_id_` 把控制流依赖读转化为 Store Buffer 写（`OrderStore`）**
   - **问题**：新委托挂簿前调 `can_alloc(id)` 读 `slot_of_[id] == kNil`，这是一次控制流依赖读——CPU 必须等 DRAM 返回才能确定不拒单、继续后续指令，卡住乱序执行窗口。
   - **巧思**：同一频道的新委托号单调递增，维护 `next_fresh_id_`（历史见过的最大委托号 + 1）。当 `id >= next_fresh_id_ && id < slot_of_.size()` 时直接跳过读检查；仅对回退号（价格笼子延迟放单、重复号）才读 `slot_of_[id]`。
   - **效果与边界**：随后写 `slot_of_[id] = slot` 在 x86-64 上仍会触发 RFO 拉取缓存行（callgrind 证实 LL 读缺失 1:1 转为 LL 写缺失），但写入进入 Store Buffer 不再阻塞乱序执行，把部分内存等待与后续建簿指令重叠隐藏，单股回放快 5.9–13.3 ns（实盘全频道连续来号时硬件预取会缩小绝对收益，但改动零副作用）。
5. **4 字节槽位号 + `alignas(32)`，不用 8 字节指针**
   - `Order` 压进 32 字节并强制 32 字节对齐，确保一条 64 字节缓存行放两笔、不跨行；不加 `alignas(32)` 时 `vector` 只保证 16 字节对齐，实测近一半情况下每隔一笔就跨两条缓存行。
6. **栈式空闲槽位对象池，不用 `new` / `delete`**
   - 避开分配器开销，刚归还的槽位优先被复用，提高缓存命中率；代价是需预设容量，池满抛异常。
7. **重建接口与撮合接口分离，撤单合并单次查表**
   - 重建走 `add` / `reduce` / `reduce_clamped` / `cancel`，撮合走 `submit` / `preview`，底层共享 `link` / `take`，互不污染契约。
   - **巧思**：深交所撤单需先判断是否为部分撤单（核对是否小于剩余量）再扣减，原本先调 `order(id)` 再调 `reduce(id)` 查两次 `slot_of_`；合并成 `reduce_clamped(id, qty)` 一次查表同时返回扣前剩余量，稳定省约 1 ns/条。
   - 同理，`PriceCageSZ::release` 缓存 `(checked_bid_, checked_ask_, checked_last_, dirty_)`，只在影响笼子上下沿的三个参考价变化或新藏单入池时才扫描藏单池。
8. **`BookBuilderSZ` 与 `MatchBuilderSZ` 用私有继承分两类**
   - 经历过运行时枚举、模板钩子两版重构，最终拆成主线类和几十行的子类：编译期确定行为、无虚函数、主线逻辑干净，又不重复维护市价单、撤单、笼子和集合竞价代码。
9. **`BookBuilderSZ` vs `MatchBuilderSZ` 的实测与选型**
   - **离线回放实测**（WSL1 Ubuntu，g++ 15.2 `-O2`，72 字节逐笔数组，10 轮配对测速，每轮 15 遍取中位数）：
     - 000001：`BookBuilderSZ` `40.38` ns/条，`MatchBuilderSZ` `43.58` ns/条（`+3.20 ± 0.30` ns，慢 7.9%）。
     - 300750：`BookBuilderSZ` `53.24` ns/条，`MatchBuilderSZ` `63.32` ns/条（`+10.08 ± 0.30` ns，慢 18.9%）。
   - **经优化线确认后的最终速度**（叠加 C1 笼子三价缓存、S1 递增委托号免读表、P3 撤单单次查表，20 轮配对确认，绑核 10，详见[复盘 3.7 节](../orderbook-retrospective/#opt-results)）：
     - 000001：`BookBuilderSZ` **`33.0` ns/条**（相对优化前 −17.5%，相对最初 M2 旧基线 51.3 ns −35.7%）。
     - 300750：`BookBuilderSZ` **`38.4` ns/条**（相对优化前 −27.1%，相对最初 M2 旧基线 54.9 ns −30.0%）。
   - **选型边界**：离线内存顺序回放里 `BookBuilderSZ` 在两只股票上都更快；`MatchBuilderSZ` 的价值在于实盘收到交叉限价委托当场就能更新盘口，无需等待后续逐笔成交到达，这段网络等待时间取决于交易所打包与传输节奏，离线回放测不到。项目主线采用 `BookBuilderSZ`，保留 `MatchBuilderSZ` 作对照。
10. **不写慢版本演戏，直接写数组版**
    - 参照版 `RefBook` 只留在测试里兜底正确性，不参与测速对比；后续性能优化直接在数组版上按实测热点推进。

### 7.2 行情接入、A/B 仲裁与冷热分离

1. **热路径坚持单线程，但把冷路径 TCP 重传彻底拆出去**
   - **收包 → 解码 → 定序 → 建簿不拆核**：单核独占热缓存一路跑到底，避开每条消息跨核传递 L3 缓存行的几十到上百 ns；仅当单核吞吐扛不住或需要和重策略计算隔离时才在订单簿之后拆队列。
   - **TCP 390094 重传必须拆到冷核（`RetransmitWorker`）**：
     - 避免一包 16 帧解码中途同步 `::send()` 陷入内核、冲脏热核 L1 缓存，也彻底消除了写缓冲满时阻塞的风险（收发统一用非阻塞 `NonBlockTxBuffer`，无 `usleep`）；
     - 避免无丢包时每轮白做一次 `::recv()` 空系统调用；
     - 让 DPDK 用户态热核在正常收包建簿热路径零系统调用的前提下无缝挂上内核 TCP 补包（仅在等待重传缺口的空轮询分支调用 `yield()` 礼让，避免无谓空烧）。
2. **用热核私有 `inflight_reqs_` 守门，不用 `seq.has_gap()` 也不盲查 `resp_q_`**
   - **平时零碰队列**：热核维护私有普通计数 `inflight_reqs_`，99.99% 无丢包时段为 0，`drain()` 首行分支直接返回（分支预测几乎 100% 命中），连 `resp_q_` 的缓存行都不拉进热核 L1D。
   - **为什么不能用 `seq.has_gap()` 代替**：热核发出 TCP 请求后、回包到达前，若 B 路或晚到 UDP 抢先补平了缺口，`has_gap()` 会立刻变成 `false`，但冷线程随后仍会把迟到的 TCP 补发帧塞进 `resp_q_`；只看 `has_gap()` 会导致迟到帧永久积压堵死队列。
   - **严格 1:1 配对 + 无进展超时与自动重连**：冷线程空闲时也持续读 socket，断线即发现并按退避重连，在途期间以“无进展超时”（默认 2,000 ms，只有补发逐笔帧和 `390094` 响应刷新计时：既不误杀排队恢复，也不让只发心跳却不回应的服务端躲过超时）兜底；无论正常收到 `390094` 响应（`status=1/2/4`）、发送失败/对端断连、TCP 流出现坏校验和主动断开，还是静默服务端超时，都保证补齐恰好一条 `RetransmitDone`（异常 `status=255` 同时暴露 `failed_responses` / `reconnects` / `timeouts` 并在主循环告警与汇总），彻底避免 `inflight_reqs_` 泄漏。
   - **背压永不阻塞热核**：`req_q_` 满时热核直接跳过本次计数，由后续重试兜底；单次补发帧数超出 `resp_q_` 容量时，冷线程把未推完的帧暂存进本地 `std::deque`，等热核消费后继续刷出。
3. **无锁 `SpscQueue` 的三处低延迟细节（`include/net/spsc_queue.h`）**
   - **缓存行隔离 + 本地缓存下标**：`head_` 与 `cached_tail_` 共占一条 64B 缓存行，`tail_` 与 `cached_head_` 共占另一条 64B 缓存行，消除伪共享；仅在本地缓存判定队满/队空时才 `acquire` 读取对端原子下标，大幅降低跨核一致性流量。
   - **单调递增无符号下标 + 2 的幂次容量**：靠 `head - tail == Capacity` 判满，不浪费 1 个哨兵槽位，下标定位用 `idx & (Capacity - 1)` 零取模开销。
   - **纯 `relaxed` / `acquire` / `release`**：不用 `seq_cst`，x86-64 下避免多余的 `mfence` / `lock` 指令。
4. **A/B 双路组播仲裁：快慢双条件触发 + 跳过缓存精确补交集（`ChannelSequencer`）**
   - **避免假缺口重传**：A/B 两路天然存在微秒级交错抖动，单路丢包时另一路马上送达；若一看到 `seq > next_seq_` 就发 TCP，会造成大量无效重传。
   - **快条件（双路同丢立刻补）**：每路独立记录见过的最大序号 `feed_max_seq_[2]`（哪怕收到的是重复包也先推进该路进度）。一旦 `min(max_A, max_B) >= missing_seq`，说明两路都已错过该序号，无需傻等超时，立刻触发 TCP。
   - **慢条件（分缺口独立宽限超时 + 溢出防风暴）**：仅一路越过缺口时把每段新缺口记入按序号单调递增的 `gap_windows_` 队列，各段缺口独立计时互不提前打断；`retry_pending_gap` 在双路模式下仅重试已请求区间（`<= requested_upto_`），杜绝抢跑宽限期；乱序缓存满后不再对溢出消息逐条发请求，待队头补齐缓存排空后再一次性批量补齐溢出段。
   - **频道过滤与异常/非股票记录跳过**：`on_order`、`on_exec`、`on_skip` 及带 `channel` 参数的 `on_heartbeat` 重载均核对 `channel == channel_`（另有两枚省略 `channel` 的心跳重载仅用于单频道单测），过滤跨频道串帧；同频道内校验和合法但无法或不应用于股票订单簿的帧（如 0.001 元基金/债券、小数股数、未知枚举或字段超界）统一通过 `on_skip` 占序号不进订单簿（`SkippedTickSZ` 携带 `SkipReason`，接收端对非次分原因汇总计入 `skipped_invalid` 并限频告警），避免单条记录卡死整个频道。
   - **精确补交集**：`request_missing_in_buffer` 扫描 `buffer_` 跳过已收到的超前序号，哪怕 A、B 两路交错丢包，也只向 TCP 请求双路都缺失的连续子区间，绝不重复要缓存里已有的帧。
5. **Binary 编解码：零 `reinterpret_cast`、模板回调零虚调用、控 MTU 一包多帧（`binary_codec_sz.h`）**
   - 深交所 Binary 字段大端且不按 8 字节对齐，用逐字节大端移位读写避开对象生存期、严格别名与未对齐访问 UB（`-O2` 下自动编成 `bswap`）。
   - `decode_one_frame` 用模板 `Handler` 替代虚基类，零虚表跳转；同一拆帧函数同时覆盖 UDP 一包多帧（≤ 1,400B 避开 1500B 以太网分片）和 TCP 粘包/半包流式解码（字节不足返回 `NeedMore`），并预检 `kMaxBodyLen`（64 KiB）与已知消息定长；帧头损坏或 TCP 流出现坏校验和时主动关闭连接并触发重连，防止永久卡死。
6. **内核 socket 与 DPDK 共用同一 `poll(on_packet)` 接口（`udp_receiver.h` / `dpdk_receiver.h`）**
   - `BlockingRecvMsg`、`BusyPollRecvMMsg`、`DpdkRecvBurst` 统一暴露 `poll(on_packet)` 模板入口，下游解码、定序、建簿代码一行不改；UDP 组播 socket 设置 `IP_MULTICAST_ALL = 0`，防止真 Linux 下 A/B 两路共用端口时内核把两组报文串投到同一 socket；双路阻塞模式通过 `poll_dual_blocking` 用 `::poll` 多路复用两路 socket 并交替非阻塞排空，避免一路断流时卡死在死 socket 上拖垮另一路。
   - **阻塞 vs 忙轮询**：忙轮询牺牲一个物理核换取更低收包 P50/P99，同时保持 CPU 处于热态和高频，M4 实测连带让下游解码和改簿也快约 300 ns；`recvmmsg` 一次系统调用最多批收 32 包，摊薄系统调用切换成本。
   - **DPDK 零拷贝、池化与冷热核隔离**：预分配 `mbuf_count = 8191`（2¹³ − 1 对环形池最优）加 256 大小的单核缓存，零运行时 `malloc`；手剥 L2 Ethernet(14B) + L3 IPv4 + L4 UDP(8B) 包头后直接用 `std::span` 零拷贝交付载荷，消费完立刻 `rte_pktmbuf_free` 归还池中；`dpdk_sub` 在调用 `rte_eal_init(--lcores=0)` 之前创建 `RetransmitWorker` 并显式从冷线程亲和掩码排除核心 0，防止真机 Linux 下冷线程继承 DPDK 热核掩码。

## 8. 已知边界与待办 {#open-issues}

1. **样例数据已验证的边界**
   - 两只股票全天撤单均全部撤光（`CancelPartial = 0`），市价单剩余撤单均正常到达（`NoPrice = 0`），价格笼子未漏判（`Crossing = 0`），开收盘集合竞价价量全对上。
2. **样例数据无法验证的边界**
   - FOK（全额成交或撤销）未成交时，逐笔委托和撤单是否按假设下发（数据无法区分市价单子类型）。
   - 委托号是否每个交易日从 1 重置（每只股票仅有一日数据）。
   - 价格笼子“不发消息直接放单”路径在两只样例中发生 0 次，仅靠单元测试和 Python 模型核对；上下沿取整公式源自 AXOrderBook，未逐字核对交易所原文。
3. **尚未实现的功能**
   - **业务边界待补**：新股上市前 5 日无涨跌停的数组区间方案；多股票共享 `OrderStore` 时按证券代码路由校验；全频道对象池容量标定；上交所独立构建器；`submit` 补齐其余市价单类型；下游策略层的 `CHANNEL_STALE` / `CHANNEL_LIVE` 告警与缺口超时熔断接入；真实物理网卡与大页下的 DPDK 延迟测量。
4. **后续优化空间（已完成 C1 / S1 / P3，详见[复盘第 3 节](../orderbook-retrospective/)）**
   - `OrderStore::slot_of_` 按全天最大委托号开表超过 130 MB，S1 已消除挂单前的读依赖链，但在内存占用和单股稀疏写缺失上仍可评估分块页表或紧凑索引结构。
   - `ArrayBook::link` / `take` 占剩余主要计算时间，暂无单一热点，需结合真机 `perf` 与汇编进一步拆解。

---

**构建与运行**（CMake + C++20 + GoogleTest，Windows 下使用 MSYS2 UCRT64）：

```sh
cmake -S . -B build -G Ninja
cmake --build build
./build/book_test
./build/replay data/AX_sbe_szse_000001.log
```
