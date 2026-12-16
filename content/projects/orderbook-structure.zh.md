---
title: "订单簿：代码结构"
date: 2026-12-14
slug: "orderbook-structure"
description: "深交所逐笔行情到订单簿的项目。M1：一只股票一本 ArrayBook，价格档按下标、位图找下一档；委托放在频道共用的 OrderStore，用槽位号串成链表；测试拿一个 map 版当参照，每一步全量对拍。M2：新委托先待定、等紧跟的成交，不用分辨四种市价单；限价单自己撮合另写成 MatchBuilder，只改两个入口；价格笼子、成交核对各拆成一个类；三层对拍（撮合对逐笔成交、订单簿对 Python 模型、前 10 档对快照）和集合竞价成交价，两只股票全部对上。"
weight: 4
toc: true
---
这个项目从深交所逐笔行情重建订单簿，后面再接上组播收包、序号和补数据。设计在 [#24 订单簿设计](/zh/posts/order-book-design/)里讲过，这篇讲代码现在长什么样：分成哪几块，每个操作经过哪些代码，数据放在哪，为什么这样切。踩过的坑放在[复盘](../orderbook-retrospective/)里。仓库暂时只在本地。

## 1. 总图

<svg viewBox="0 0 760 340" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="订单簿项目的总图。左边是四种调用：新委托调 add，成交调 reduce，撤单调 cancel，自己撮合调 submit，都进中间的 ArrayBook。ArrayBook 一只股票一本，里面是买卖两边的价格档数组、位图和 best。右上是读盘口 best 和 depth，交给策略和对拍。右下是 OrderStore，一个频道一份，放对象池、空闲槽位和委托号到槽位的表，ArrayBook 通过它存取委托。底下一条是测试：同一串操作同时喂给 ArrayBook 和参照版 RefBook，每一步全量比。" style="display:block;width:760px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .obs-bg { fill: #fbfaf7; }
    .obs-c  { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.3; }
    .obs-m  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.8; }
    .obs-o  { fill: #f3efe6; stroke: #b8ab8c; stroke-width: 1.3; }
    .obs-hd { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .obs-t  { fill: #1c1b18; font-size: 12px; }
    .obs-s  { fill: #6b6558; font-size: 11.5px; }
    .obs-l  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .obs-ah { fill: #6b6558; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-c { fill: #23262c; stroke: #3f4650; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-m { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-o { fill: #2a2721; stroke: #6b6250; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-hd, :root:is([data-theme="dark"], [data-theme="black"]) .obs-t { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-s { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-l { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .obs-ah { fill: #a19caf; }
  </style>
  <defs>
    <marker id="obsm" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="obs-ah"/></marker>
  </defs>
  <rect class="obs-bg" width="760" height="340" rx="10"/>
  <text class="obs-hd" x="20" y="30">谁来调</text>
  <rect class="obs-c" x="20" y="42" width="200" height="40" rx="6"/>
  <text class="obs-t" x="32" y="60">新委托 → add</text><text class="obs-s" x="32" y="75">挂到队尾，不撮合</text>
  <rect class="obs-c" x="20" y="92" width="200" height="40" rx="6"/>
  <text class="obs-t" x="32" y="110">成交 → reduce</text><text class="obs-s" x="32" y="125">买卖双方各扣一次</text>
  <rect class="obs-c" x="20" y="142" width="200" height="40" rx="6"/>
  <text class="obs-t" x="32" y="160">撤单 → cancel</text><text class="obs-s" x="32" y="175">只带委托号</text>
  <rect class="obs-c" x="20" y="192" width="200" height="40" rx="6"/>
  <text class="obs-t" x="32" y="210">自己撮合 → submit</text><text class="obs-s" x="32" y="225">检查器、模拟交易所</text>
  <text class="obs-s" x="20" y="252">前三种是重建，M2 从逐笔消息来</text>
  <path class="obs-l" d="M220 62 L298 110" marker-end="url(#obsm)"/>
  <path class="obs-l" d="M220 112 L298 128" marker-end="url(#obsm)"/>
  <path class="obs-l" d="M220 162 L298 146" marker-end="url(#obsm)"/>
  <path class="obs-l" d="M220 212 L298 164" marker-end="url(#obsm)"/>
  <rect class="obs-m" x="300" y="42" width="230" height="190" rx="8"/>
  <text class="obs-hd" x="316" y="66">ArrayBook（一只股票一本）</text>
  <text class="obs-t" x="316" y="92">lo_：跌停价</text>
  <text class="obs-t" x="316" y="116">bid_ / ask_ 各一份：</text>
  <text class="obs-t" x="330" y="138">levels[价格 − 跌停价]</text>
  <text class="obs-s" x="344" y="156">总量、队头槽位、队尾槽位</text>
  <text class="obs-t" x="330" y="180">bits：哪些档非空</text>
  <text class="obs-t" x="330" y="204">best：最优档下标</text>
  <rect class="obs-c" x="580" y="42" width="160" height="58" rx="6"/>
  <text class="obs-t" x="594" y="66">best / depth</text><text class="obs-s" x="594" y="86">策略读盘口、对拍</text>
  <path class="obs-l" d="M530 72 L578 72" marker-end="url(#obsm)"/>
  <rect class="obs-o" x="580" y="122" width="160" height="110" rx="6"/>
  <text class="obs-hd" x="594" y="144">OrderStore</text>
  <text class="obs-s" x="594" y="162">一个频道一份</text>
  <text class="obs-t" x="594" y="184">pool_：委托对象池</text>
  <text class="obs-t" x="594" y="204">free_：空闲槽位</text>
  <text class="obs-t" x="594" y="224">slot_of_：号 → 槽位</text>
  <path class="obs-l" d="M530 177 L578 177" marker-start="url(#obsm)" marker-end="url(#obsm)"/>
  <rect class="obs-c" x="20" y="272" width="720" height="50" rx="6"/>
  <text class="obs-hd" x="34" y="294">测试</text>
  <text class="obs-t" x="80" y="294">同一串操作同时喂给 ArrayBook 和参照版 RefBook（map + list + 哈希表）</text>
  <text class="obs-s" x="80" y="312">每一步比返回值、成交明细、两边全部价位，再核一遍 ArrayBook 的不变量</text>
</svg>

- **两个类**：
  - `ArrayBook`：一只股票一本，管价格档和撮合。
  - `OrderStore`：一个频道一份，管委托对象。
    - 对外只有构造和两个统计函数（`capacity`、`in_use`）。
    - 读写委托的五个函数是 private，只给 `ArrayBook`（friend）用：
      - `find`：按委托号找槽位；
      - `can_alloc`：查这个号能不能新挂一笔；
      - `at`：按槽位取委托；
      - `alloc`：借一个槽位；
      - `release`：还一个槽位。
    - 按号找和按槽位取分成两个函数，是因为摘链时手里只有前后两笔的槽位号，不想再绕回委托号查一次大表。
- **委托不归某本订单簿所有**：深交所的委托号按频道编，频道里所有股票的委托放在同一个 `OrderStore`。
- **调用分两条路**：
  - 重建：交易所已经撮合好了，订单簿只照消息加减，走 `add`、`reduce`、`cancel`。
  - 自己撮合：走 `submit`。它扣对面用的也是 `reduce` 底下那段代码，所以两条路共用同一套增删。

## 2. 每个操作经过哪些代码

都在 `include/book/array_book.h`。下面的 `best` 指每一边的最优档下标：买边是有挂单的最高价，卖边是最低价，这一边没挂单时是 −1。

私有函数只有两个，所有改动都经过它们：

- **`link`：接到队尾**
  - 从 `OrderStore` 拿一个槽位，登记“委托号 → 槽位”。
  - 写好委托，接到这一档的队尾。
  - 这一档原来是空的，就把位图那一位置 1。
  - 新档比 `best` 好（买边价更高、卖边价更低），或者这一边原来没挂单，就把 `best` 改成新档。
- **`take`：扣量，扣到 0 就摘掉**
  - 委托和档的总量一起减。
  - 减到 0 就摘链：前一笔接后一笔，在队头或队尾就改档的 `head`、`tail`。
  - 这一档空了就清掉位图那一位。正好是最优档，就用位图往外找下一个非空档。
  - 槽位还给 `OrderStore`。

四个公开操作都是先检查参数，再调这两个：

| 操作 | 检查什么 | 调什么 |
|---|---|---|
| `add` | 价格在涨跌停内、委托号没越界没重复、数量大于 0 | `link` |
| `reduce` | 找得到这笔、扣量在 1 到剩余量之间 | `take` |
| `cancel` | 找得到这笔 | `take` 扣掉全部剩余 |
| `submit` | 同 `add`，市价单不看价格 | 循环：取对面 `best` 那档的队头，`take` 一次、回调一次成交；吃完还有剩，限价单 `link`，市价单撤掉 |

- **参数不对就返回 `false`，订单簿不动**：重建时出现这种情况，说明数据或代码有错。`reduce` 扣量超过剩余量也拒绝，不截断，让错误暴露出来。
- **对象池满了抛异常**：容量按全天峰值留了余量，满了是配置错，不在热路径上处理。
- **成交用回调交出去**：撮合过程中不分配内存，调用方自己决定存不存。回调里不能改这本订单簿。
- **读盘口**：`best` 读一个下标；`depth` 从 `best` 开始，用位图一步跳到下一个非空档。

## 3. 用逐笔行情建订单簿 {#replay}

M2 做完了。用 AXOrderBook 的两只股票样例数据跑过三层对拍，三层都全部对上，见本节最后。

分两层：`BookBuilder` 实盘和离线都用；读文本文件、回放工具、Python 对拍脚本只在离线验证时用，实盘换成收组播、解二进制。

```text
实盘：组播包 ──解码（还没写）──┐
                                ├──→ OrderMsg / ExecMsg ──→ BookBuilder 或 MatchBuilder ──add / reduce / cancel / submit──→ ArrayBook
离线：数据文件 ──read_file─────┘           │   └── PriceCage：创业板价格笼子，藏着的委托
                                            └──（replay 工具）FillChecker 核对成交，和快照核对前 10 档、核对集合竞价、写摘要给 Python 模型比
```

**实盘也用的**

- **`include/feed/messages.h`**：只有类型，价格单位分，数量单位股。
  - `OrderMsg`：逐笔委托。`OrdType` 分限价、市价、本方最优。
  - `ExecMsg`：逐笔成交，撤单也用它，`ExecType` 分成交和撤单。
  - `SnapMsg`：快照。涨跌停、前收盘价、交易阶段 `Phase`、买卖各 10 档 `SnapLevel`。
  - `Message`：三种消息的 `std::variant`。
- **`include/rebuild/book_builder.h`**：
  - `BookBuilder`：主线，缓存等成交。一只股票一个，里面是一本 `ArrayBook`、最多一笔待定委托 `Pending`、一个 `PriceCage`。
    - `on_order`：三行。`begin_order`（`settle` 上一笔待定、计数、14:57 以后放出藏单）；`hide_outside_cage`（笼子外的藏起来）；`enqueue`（放进待定）。
    - `on_exec`：成交交给 `on_trade`，撤单交给 `on_cancel`。
    - `settle`：上一笔委托的成交发完了。把待定剩余挂上去，再让笼子放能放的藏单。平时由下一条消息触发，离线回放结束时手动调一次。
    - `auction_price`：集合竞价成交价，转给 `ArrayBook::auction_price`。
    - `best`、`depth`、`order`、`order_count`：读盘口，都把待定剩余算进去，藏着的不算。
    - `preview_pending`：刚放进待定的委托只读地撮合一遍，给 `FillChecker` 用。
    - `cage()`：读笼子的计数。`issues`：六种对不上的情况各出现几次。
    - `protected` 的几步（`begin_order`、`hide_outside_cage`、`enqueue`、`count_trade`、`release_hidden`）：留给 `MatchBuilder` 拼它自己的入口。
  - `BuildOptions`：有没有笼子、前收盘价。
  - `BuildIssue`：六种情况的枚举，见下面。
  - 内部的 `ArrayBook` 不对外暴露：待定委托不在它里面，直接读会少一笔。
- **`include/rebuild/match_builder.h`**：`MatchBuilder`，限价单自己撮合，见下面“两种做法”。
- **`include/rebuild/fill_checker.h`**：`FillChecker`，核对成交，只在离线验证时跟着 `BookBuilder` 跑，见下面“三层对拍”。
- **`include/rebuild/price_cage.h`**：`PriceCage`，见下面“价格笼子”。
- **`include/book/array_book.h` 为 M2 加的三个只读函数**：
  - `preview`：按 `submit` 的规则只读地撮合一遍，订单簿不动。从对手方最优档的队头往后数。
  - `auction_price`：按深交所集合竞价规则算成交价，照 #24 第 6 节。
  - `crosses`：一笔委托按这个价挂上去会不会和对手方交叉。

**只在离线验证用的**

- **`include/feed/axsbe_text.h`**：把样例数据文件的一行变成一条 `Message`。
  - `parse_line`：解析一行。不是消息的行返回空，格式不对抛 `ParseError`。
  - `read_file`：读整个文件，返回 `vector<Message>`。出错时信息里带行号。
  - `detail::Fields`：把一行拆成“字段名 → 整数”，按名字取值。
  - `detail::order_of`、`exec_of`、`snap_of`：用字段拼出三种消息。价格、数量在这里换成分和股，除不尽抛 `ParseError`。
- **`tools/replay.cpp`**：回放一只股票一整天的历史数据。
  - `load_day`：读进全部消息，挑出这只股票的逐笔，取涨跌停和前收盘价，数委托条数、找最大委托号，挑出连续竞价的快照并按成交笔数排好。
  - `check<B>`：逐条喂给 `BookBuilder` 或 `MatchBuilder`。`BookBuilder` 时每条也喂给 `FillChecker`。每条之后拿成交笔数正好相等的快照调 `matches_snapshot`；9:25、15:00 那批成交的第一笔来之前算 `auction_price`；给了 `--digest` 就在每笔委托前调 `write_digest`。
  - `bench`：两种构建器轮流各跑 N 遍，不核对，打印每条消息平均耗时的中位数。
  - `main`：按 `--mode wait|match` 选构建器。
- **`tools/axob_digest.py`**：用 AXOrderBook 的 Python 模型跑同一个文件，每笔委托前写一行整本订单簿的摘要，和 `replay --digest` 的输出逐行比。

**新委托先待定，不马上挂**

- **为什么要这样**：
  - 深交所有五种市价申报，逐笔委托的 `OrdType` 只有市价、限价、本方最优三个值（接口规范表 4-14-1）。除了本方最优，下面四种都记成市价，数据里分不出来：
    - 对手方最优：和对手方最优一档成交，剩余按成交价挂。
    - 最优五档即时成交剩余撤销：和对手方前五档成交，剩余撤掉。
    - 即时成交剩余撤销：和对手方所有挂单成交，剩余撤掉。
    - 全额成交或撤销：能全部成交才成交；不能全部成交就一笔都不成交，整笔撤掉。
  - 市价单的价格字段没有意义，剩余量挂在哪个价，要从它的成交里看。
- **交易所撮合完，会紧跟着发这笔委托的成交**。待定期间分四种情况：
  - 成交里有它的委托号：它是主动方，扣对手方那笔，也扣它自己的剩余量。市价单的剩余就按成交价挂（对手方最优只和一档成交）。
  - 撤单里有它的委托号：剩余被交易所撤掉了（即时成交剩余撤销、最优五档、全额成交或撤销），直接清掉。
  - 来了一条和它无关的消息：它的成交已经发完，剩余挂到订单簿上，再处理这条消息。
  - 本方最优单：价格取本方最优价。本方没有挂单时价格留空，交易所会发撤单。
- **集合竞价不用特殊处理**：委托只挂不撮，订单簿是交叉的。9:25 统一成交时，两边都是挂着的委托，按普通成交扣两边。
- **结果**：不管是哪种市价单，成交了多少看后面的成交消息，被撤了多少看撤单消息，没撤的就是挂上了，所以不用知道是哪一种。全额成交或撤销被整笔撤掉时，就是没有成交、只有一条撤单。AXOrderBook 的 Python 模型也是这个思路，它的 README 叫“被动式：等待成交”。

**两种做法：`BookBuilder` 和 `MatchBuilder`，二选一**

- **差别只在连续竞价的限价单**：
  - `BookBuilder`：放进待定，等交易所的成交来扣量。
  - `MatchBuilder`：直接 `submit`，盘口马上是撮合后的样子；交易所紧跟着发的这笔委托的成交只计数、跳过，成交量加起来和自己撮合的量比，不一样记一次 `match_diff`。
  - 市价单分不出是哪一种，不能自己撮合，`MatchBuilder` 里照样待定。撤单、笼子、集合竞价、读盘口两边完全一样。
- **`MatchBuilder` 私有继承 `BookBuilder`，只重写两个入口**：
  - `on_order`：和 `BookBuilder` 的三行一样，只在“放进待定”前多一行：连续竞价的限价单直接撮合。
  - `on_exec`：自己撮合过的委托的成交跳过，其余转给 `BookBuilder::on_exec`。
  - 读盘口这些函数用 `using` 原样公开。
  - 私有继承是为了不能当成 `BookBuilder&` 传出去：基类的 `on_order` 不是虚函数，通过基类引用调到的是等成交，会悄悄换了做法。
- **`FillChecker` 在外面跟着跑，只读不改**：
  - 每条逐笔委托交给 `BookBuilder` 之后调 `on_order`。这时新委托在待定里、还没进订单簿，正好是交易所撮合它之前的样子，用 `preview_pending` 算出它会和谁成交，放进待核队列。
  - 每条逐笔成交调 `on_exec`：带这个委托号的成交和队列里的下一笔比，对手委托号、价格、数量都要一样。对不上记一次 `mismatch`，这笔委托后面的成交不再比。
  - 下一条逐笔委托来时结算上一笔：限价单的队列要正好用完，没用完记 `short_limit`。市价单分不出是哪一种，交易所的成交只要是队列的前几笔就算对，没用完记 `market_short`，不算错：对手方最优、最优五档本来就比“吃到底”成交得少。
  - 只跟 `BookBuilder` 跑：`MatchBuilder` 收到委托时已经撮合完了，没有“撮合之前”的订单簿可以预演。

**创业板价格笼子：`PriceCage`**

- **规则**：创业板连续竞价时，买单价格高于买入基准价的 102%、卖单价格低于卖出基准价的 98%，交易所先把它藏起来。它不进订单簿，快照里也看不到。
  - 买入基准价是卖一，没有卖单取买一，再没有取最近成交价，再没有取前收盘价。卖出基准价是买一，其余一样。
  - 上下沿四舍五入到分；基准价 0.24 元以下时，四舍五入后和基准价一样，改成差一分。这个公式照 AXOrderBook 的 `msg_util.py`，规则原文没核。
  - 数据里没有标记：逐笔委托照常发，不说它被藏了。
- **藏着的委托怎么出来**：
  - 基准价变了、它进到范围里、又能和对手方成交：交易所放它进来撮合，会有成交消息，成交里它是主动方。
  - 进到范围里、但不能成交：直接挂进订单簿，**交易所不发任何消息**。所以盘口每次变了都要按规则看一遍。
  - 被撤：有撤单消息。
  - 14:57 收盘集合竞价开始：全部放进订单簿，集合竞价期间交叉是正常的。
- **`PriceCage` 的函数**：
  - `outside`：一笔限价单的价格在不在笼子外。主板构造时传 `enabled = false`，永远返回 false。
  - `hide`：藏起一笔。
  - `reduce`：从一笔藏着的委托扣量，扣到 0 删掉；返回扣之前的剩余量，不是藏着的返回空。
  - `release`：把进到笼子里、又不交叉的藏单挂进订单簿。挂上一笔会改变另一边的基准价，所以一直找到没有能放的为止；先来的先放。
  - `open`：14:57 全部放进来。
  - `size`、`total`、`released`：现在藏着几笔、一共藏过几笔、几笔没有消息就挂进来了。
- **`BookBuilder` 什么时候调它**：
  - 连续竞价的限价单进来时问 `outside`，在笼子外就 `hide`，不进待定。
  - 成交、撤单指向的委托不在订单簿上时，调 `reduce` 看是不是藏着的。只在订单簿里找不到时才查，平常的成交不多花时间。
  - `settle` 挂上待定委托后、处理完和待定无关的成交或撤单后，盘口可能变了，调 `release`。
  - 收到 14:57 以后的消息，还有藏单就调 `open`。
- **只在连续竞价时段管**：逐笔委托的交易阶段字段在数据里没有填，只能按时间判断：9:30–11:30、13:00–14:57。
- **藏着的委托放在一个数组里线性查找**：同时藏着的很少，300750 全天最多 7 笔。
- **再加一道保险**：连续竞价时一笔剩余挂上去会和对手方交叉，说明它本该在笼子外而规则没判出来，或者丢了成交。记一次 `Crossing`，照样藏起来，免得盘口交叉。主板没有笼子，出现交叉也走这里。

**对不上就计数，不中断**

`BookBuilder` 把对不上的情况分六种分别计数，继续往下处理：

- `AddRejected`：委托挂不上，价格超出涨跌停或委托号已经挂着。
- `UnknownOrder`：成交或撤单指向的委托不在订单簿上，也没藏着。
- `QtyExceeds`：成交量或撤单量超过那笔委托的剩余量，整笔摘掉。
- `CancelPartial`：撤单量小于剩余量，照交易所给的量扣，剩下的留着。
- `NoPrice`：市价单或本方最优单还有剩余，但没有成交价可以推出它挂在哪，也没有撤单。
- `Crossing`：连续竞价时剩余挂上去会和对手方交叉，见上面。

成交核对的结果不算在这里，在 `FillChecker::stats` 里。

**三层对拍**

| 层 | 比什么 | 在哪做 | 抓哪类错 |
|---|---|---|---|
| 1 | 自己撮合算出的成交 vs 交易所的逐笔成交 | `FillChecker` | 价格优先、时间优先写错；订单簿里某一档的排队顺序错 |
| 2 | 整本订单簿 vs AXOrderBook 的 Python 模型 | `replay --digest` + `tools/axob_digest.py` | 前 10 档以外的档错；两份独立实现对规则的理解不一样 |
| 3 | 前 10 档 vs 交易所快照 | `replay` 的 `matches_snapshot` | 最后的盘口错；交易所才知道、数据里没写的规则（比如价格笼子） |

- **第 1 层**：
  - 只核连续竞价新委托的成交。集合竞价那两批成交另外核价和量，见下面。
  - 300750 有 38 笔成交的主动方是从笼子里放出来的藏单，不是新委托，这一层不预测。
- **第 2 层**：
  - 每笔逐笔委托处理前比一次。C++ 这边先 `settle`；Python 模型处理下一笔委托时第一件事也是把缓存单插进订单簿，脚本里先替它做这一步。
  - 摘要：每一档（方向、价格、总量）用 splitmix64 混合后相加，和档的顺序无关。只算看得见的档：Python 模型把藏单也放在档里，只是不算进最优价，脚本按它的笼子边界去掉。一行还带买卖档数和买一卖一价，对不上时好查。
  - Python 模型很慢：它每条消息都把所有档重新加一遍做自检，300750 跑了十几分钟。
- **第 3 层**：
  - 只比连续竞价期间的快照：集合竞价的快照揭示的是虚拟成交价，不是盘口。
  - 比买卖各 10 档的价格和数量，把待定委托的剩余量叠加进去，藏着的委托不算。
  - **快照在文件里的位置和逐笔消息对不齐**：按文件顺序比，000001 只对上 682 / 4740 张。拿快照里的成交笔数和已处理的成交笔数比，大部分快照落后 1–99 笔，也有几百张超前。
  - **所以按成交笔数对齐**：已处理的成交笔数等于快照的成交笔数的那段时间里，订单簿有一刻和快照 10 档都一样，就算对上。
- **集合竞价**：9:25、15:00 那批成交的第一笔来之前，用 `auction_price` 算成交价和成交量，和交易所那批成交的价（必须都一样）、总量比。开盘参考价用前收盘价，收盘用最近成交价。

**样例数据的结果**

| | 000001（主板，2022-04-22） | 300750（创业板，2022-04-26） |
|---|---|---|
| 逐笔 | 委托 12.2 万、成交 8.1 万、撤单 2.5 万 | 委托 18.7 万、成交 10.3 万、撤单 5.3 万 |
| 六种对不上的情况 | 都是 0（两种做法都一样） | 都是 0（两种做法都一样） |
| 第 1 层 | 连续竞价成交 80045 笔全部对上；市价单 373 笔里 4 笔比“吃到底”成交得少 | 101206 笔全部对上（另 38 笔是藏单的）；市价单 845 笔里 30 笔成交得少 |
| 第 2 层 | 122359 笔委托前的订单簿全部一样（两种做法都一样） | 187297 笔委托前的订单簿全部一样，包括藏单的时刻（两种做法都一样） |
| 第 3 层 | 快照 4740 / 4740 | 快照 4740 / 4740；不处理笼子时只对上 13 张 |
| 集合竞价 | 开盘 15.64 元 415300 股，收盘 16.06 元 1554300 股，都对上 | 开盘 386.11 元 147322 股，收盘 377.00 元 431861 股，都对上 |
| 价格笼子 | 没有笼子 | 藏过 418 笔，没有一笔是不发消息放进来的，最后都成交或撤掉了 |

**上交所不一样的地方（没写代码）**

样例数据只有深交所的，上交所只整理了差异，没写代码。下面几条来自第三方的说明和 AXOrderBook 的文档，上交所接口原文没读。

- **逐笔委托发的是撮合后的剩余**：
  - 深交所：委托一进撮合就发，数量是原始数量，成交跟在后面。所以要先待定、等成交。
  - 上交所：先撮合，立即成交的部分先发成交；剩余部分再发一条逐笔委托，数量是剩余量。立即全部成交的委托不发逐笔委托。
  - 所以上交所不需要待定：成交来时，主动方还不在订单簿上，只扣被动方；之后来的委托就是要挂的剩余，直接 `add`。
- **撤单放在逐笔委托里**：`OrdType` 是 'D'；深交所放在逐笔成交里，`ExecType` 是 '4'。
- **逐笔成交带主买、主卖标志**：`TradeBSFlag`，'B' 是主动买、'S' 是主动卖、集合竞价是 'N'。深交所没有这个字段，主动方要从委托号看。
- **委托号**：上交所用原始订单号 `OrderNo`，是不是在频道内连续编号没核。深交所是委托、成交共用的 ApplSeqNum。按委托号直接当下标的表要重新评估。
- **2023 年底上交所推出了委托、成交合并发送的协议**，按一个业务序号排好，解决成交先于委托到达的问题。
- **集合竞价平局取法不同**：上海先比未成交量，再取中间价，见 #24 第 6 节。
- **代码怎么分**：上交所单独写一个构建器，和 `BookBuilder` 共用 `ArrayBook`、`OrderStore`，不往 `BookBuilder` 里加判断交易所的分支。两边差在消息顺序和撤单的表示，正好是构建器管的事；订单簿本身的增删一样。

## 4. 数据放在哪

```text
OrderStore（一个频道一份）              ArrayBook（一只股票一本）
  slot_of_[委托号] → 槽位                 lo_ = 跌停价
  pool_[槽位] = Order（32 字节）           bid_ / ask_ 各一份：
    id, qty, prev, next,                    levels[价格 − 跌停价] = {总量, 队头, 队尾}（16 字节）
    level, is_bid                           bits：每档一位
  free_：空闲槽位，后还的先用               best：最优档下标，空是 −1
```

- **四块数据怎么连、撤一笔时沿哪条路走**：见 [#24 5.1](/zh/posts/order-book-design/#array) 的图和表，代码里的字段和图上一一对应。
- **价格一律按最小价位计**：10.01 元记 1001。交易所的整数价在解码那层换算（见[第 3 节](#replay)），订单簿取下标只做一次减法。
- **类型都在 `include/book/types.h`**：委托号、价格、数量、方向，以及对外交出去的 `Fill`（成交）、`LevelView`（一档的价格和总量）、`OrderView`（一笔委托的方向、价格、剩余量）。

## 5. 为什么这样切

1. **价格档按下标，不用树**
   - A 股有涨跌停，价格范围有界。20 元的股票一共 401 档，买卖两边约 13 KB。
   - 代价：数组按涨跌停区间开满，大部分档是空的。新股上市头 5 天没有涨跌幅限制，开多大还没定。
2. **每档记每一笔，不只记总量**
   - M2 拿撮合当检查器，按排队顺序预测谁和谁成交，只记总量做不到。
   - 撤单只带委托号，必须能按委托号找回这一笔。
   - 代价：撤单要多碰前后两笔，它们可能早就不在缓存里了（#24 5.5）。
3. **委托号直接当下标，不用哈希**
   - 委托号就是深交所的 ApplSeqNum，在频道内从 1 起连续编号。
   - 逐笔委托和逐笔成交共用这一套号，所以委托号之间有空档，数组里成交记录占的格子用不到（接口规范 §3.3、表 4-15 的注）。
   - 代价：数组按全天最大委托号开，约 120 MB，大部分是冷的。
4. **链表用 4 字节槽位号，不用指针**
   - 委托正好 32 字节，一条缓存行放两笔。
   - 还要写 `alignas(32)`：只看字段，这个结构体按 8 字节对齐，`vector` 的起点只保证 16 字节对齐。实测 200 次分配里，99 次起点离缓存行边界差 16 或 48 字节，这时每隔一笔就有一笔跨两条缓存行，读它要碰两行。
5. **对象池，不用 `new`**
   - 不走分配器，刚还回去的槽位还在缓存里。
   - 代价：容量要事先定，满了就抛异常。
6. **重建和撮合分成两组接口**
   - 重建时不自己撮合，交易所说什么就改什么。
   - 自己撮合走 `submit`；只读地撮合走 `preview`，规则一样、订单簿不动。随机对拍里每次 `submit` 之前先 `preview`，两边的成交明细要一样。
   - M2 用 `preview` 核对成交（`FillChecker`），用 `submit` 做模拟撮合（`MatchBuilder`）。
7. **不另写一个慢版本当“优化前”**
   - 直接写数组版。测试里的 map 版只当对拍的参照，不拿来比速度。
   - 以后的优化在数组版上做，按 `perf` 测到的热点改。
8. **两种做法写成两个类，不用开关**
   - 第一版用一个枚举在运行时选模式，`on_order`、`on_trade`、`settle` 里到处是“如果是这种模式”的判断。
   - 第二版改成模板参数 `BookBuilder<Mode>`，模式是带四个钩子的小类。分支没了，但主线里还是插着四个钩子，读主线要想每个钩子在三种模式下各做什么。
   - 现在：只有两种做法、跑的时候二选一，不需要扩展点。主线 `BookBuilder` 里看不到模式；`MatchBuilder` 继承它、只重写两个入口，全部差别集中在一个几十行的类里。核对成交本来就不改订单簿，挪到外面当旁观者。
   - 不写两个完全独立的类：市价单两边都要待定，撤单、笼子、集合竞价、读盘口也一样，复制一份要两处同时维护。
   - 速度和模板版一样：用哪个类在编译时就定了，没有运行时分支。
9. **两种做法的速度**（WSL1 Ubuntu，g++ 15.2 `-O2`，`replay --bench 9` 三轮，每条逐笔消息的平均耗时取中位数）：
   - 000001：`BookBuilder` 52.3、54.2、53.8 ns，`MatchBuilder` 45.6、45.3、47.8 ns，快约 14%。
   - 300750：`BookBuilder` 66.1、65.5、65.7 ns，`MatchBuilder` 67.6、65.4、66.5 ns，没有差别。
   - 主线用 `BookBuilder`：自己撮合不是两只股票都快。callgrind 的分析见[复盘](../orderbook-retrospective/)。
   - 这只是整段回放的平均值，消息已经解析好放在内存里顺序读，不是单条消息的延迟分布。自己撮合真正的好处是限价单一到盘口就对了，不用等成交消息到；这段等待取决于交易所怎么装包，回放测不出来。

## 6. 测试怎么组织

- **同一组单元测试跑两个实现**：用 gtest 的 typed test，`ArrayBook` 和参照版 `RefBook` 都要过。
  - 25 个用例，数字取自 #24 开头那本订单簿。
  - 覆盖 #24 第 8 节第 3 点的清单：一笔吃多档、部分成交后撤、撤队头队中队尾和唯一一笔、撤不存在的、最优档撤空后跳档、竞价期间交叉不成交。
- **参照版写得越笨越好**：`RefBook` 是 #24 第 3 节的 map + list + 哈希表，读盘口时现加总量，一眼能看出对不对。
- **随机对拍每一步全量比**：
  - 8 组，每组 2 万步，随机混着限价、市价、直接挂、撤单、扣量，偶尔给越界的价格和重复的委托号。
  - 每一步比返回值、成交明细、两边全部价位、被碰到的那笔委托，再跑一遍 `ArrayBook::check()`。
  - 档数取 1、2、63、64、65、129、401，专门压位图在 64 位整数边界上的情况。
- **`check()` 核的不变量**：
  - 档的总量等于队列剩余量之和。
  - 档空当且仅当位图那一位是 0。
  - 链表前后一致，每笔委托记的档、方向、委托号对得上。
  - `best` 是位图里最优的那一位。
- **故意改坏，看测试抓不抓得到**：`tests/mutation_check.sh` 把 `array_book.h` 改坏 10 处，每处都被抓到，结果见[复盘](../orderbook-retrospective/)。
- **测试构建打开断言**：去掉 `-DNDEBUG`，加上 `_GLIBCXX_ASSERTIONS`。`submit` 循环里的 `assert` 只在测试里生效。
- **解析和重建用手写的消息测**：
  - 解析 7 个用例：限价、市价、本方最优、成交、撤单、快照、没有涨跌停的快照，以及缺字段、精度除不尽、借入方向这些拒绝情况。注释行照 AXOrderBook 文档的格式写，值是假的。
  - 重建 17 个用例：限价剩余挂上、市价剩余按成交价挂、市价剩余被撤、本方最优、集合竞价交叉后统一成交、撤挂着的和待定的委托，五种对不上的情况各有一个，还有快照对拍算上待定剩余。
  - 价格笼子 9 个：102% 和 98% 的边界、集合竞价不藏、藏着的被撤、进到笼子里但能成交时等成交、成交后剩余挂上、不发消息直接放进来、14:57 全部放进来、主板交叉记 `Crossing`。
  - 集合竞价成交价 3 个：#24 第 6 节的两个例子，加上没有能成交的价。
  - 用模板夹具，同一套写法跑两个构建器：`FillChecker` 4 个（限价全对上、时间优先错了、少一笔、市价单成交得少不算错），`MatchBuilder` 3 个（盘口马上更新、成交量不一样、市价单照样待定）。
  - 随机对拍里每次 `submit` 前先 `preview`，成交明细要一样。
  - 连同 M1 一共 101 个，全过。
- **真实数据用 `replay` 跑**：两只股票的样例数据放在 `data/`，不进仓库，结果见第 3 节最后。

## 7. 还没解决的问题 {#open-issues}

**用样例数据核对过的**：

- **撤单都撤光**：两只股票 `CancelPartial` 都是 0。
- **市价单剩余的撤单都到了**：`NoPrice` 都是 0。
- **快照在文件里的位置**：和逐笔消息对不齐，改成按成交笔数对齐，见第 3 节。
- **创业板价格笼子**：确实会让快照对不上，按规则藏单后全部对上；规则判出来的和“挂上去会交叉”判出来的一致（`Crossing` 是 0）。
- **集合竞价成交价**：开盘、收盘两次都对上，深交所的平局规则在样例里没碰到。

**样例数据核对不了的**：

- **全额成交或撤销没成交时**：逐笔委托里有没有这笔、有没有撤全部数量的撤单。数据里分不出哪笔是这种单。
- **委托号是不是每天从 1 开始**：两个文件开盘时的委托号都是个位数，但每个文件只有一天，证明不了每天重置。
- **藏着的委托不发消息就被放进来**：代码按规则处理了，Python 模型也这样处理；但两只股票里一次都没发生，没有真实数据验证过。
- **笼子上下沿的取整**：照 AXOrderBook 的公式，规则原文没核。

**还没做的**：

- **新股上市头 5 天**：没有涨跌幅限制，价格档数组按什么区间开还没定。`replay` 遇到这种股票直接报错退出。
- **`submit` 的市价单只有一种**：现在按即时成交剩余撤销处理。`MatchBuilder` 里市价单照样等成交；`FillChecker` 按“吃到底”预测，交易所的成交是前几笔就算对。
- **上交所**：只整理了差异，见第 3 节最后。
- **委托属于哪只股票**：`OrderStore` 是频道共用的，按委托号撤单时，订单簿不检查这笔是不是自己的。`replay` 按证券代码过滤消息。
- **对象池容量**：`replay` 先按文件里的委托条数开。样例数据里一只股票全天同时挂着的委托最多 14353 笔（000001），300750 是 7122 笔。`OrderStore` 是一个频道共用的，要等有整个频道的数据再定。
- **委托号到槽位的表太大**：这张表按最大委托号开，样例数据里委托号到了 3365 万–3682 万，每个 4 字节，一个频道要 130 MB 以上。要换成别的结构，还没定。

**留到优化阶段的热点**：

- **`PriceCage::release` 查得太勤**：
  - 只要还藏着委托，每条消息处理完都把所有藏单按规则重查一遍。
  - callgrind 测 300750：它占建订单簿约 25% 的指令、26% 的分支预测失败，等成交和撮合两种做法都一样。
  - 打算改成只在买一、卖一或最近成交价变了时才查，因为上下沿只取决于这三个价。

## 8. 从哪开始读

按依赖顺序读：先读实盘会跑的代码，再读离线验证用的。测试放在最后，可以不读。

**实盘会跑的代码**

1. `include/book/types.h`：后面所有文件都用到的类型。
   - `Side`、`OrderType`：买卖方向，限价还是市价。
   - `LevelView`、`OrderView`：读盘口时返回的一档、一笔委托。
   - `Fill`、`SubmitResult`：自己撮合时的一笔成交和 `submit` 的结果。
2. `include/book/order_store.h`：委托存在哪。
   - `Order`：一笔委托 32 字节，用 `prev`、`next` 和同一档的委托串成链表。
   - `OrderStore`：对象池。`alloc`、`release` 取还槽位，`find` 按委托号找槽位。
3. `include/book/array_book.h`：订单簿本身。
   - 先看 `add`、`reduce`、`cancel`：`BookBuilder` 只调这三个。
   - 再看它们共用的 `link`（挂到档位队尾）和 `take`（扣量，扣完摘掉）。
   - 然后看 `BookSide` 的位图：`find_le`、`find_ge` 怎么跳过空档找下一档。
   - 读盘口的 `best`、`depth`、`order` 很短，顺带看。
   - `submit` 是自己撮合用的，实盘建订单簿不走它，放最后看。
4. `include/feed/messages.h`：`BookBuilder` 吃的三种消息 `OrderMsg`、`ExecMsg`、`SnapMsg`，看字段就行。
5. `include/rebuild/book_builder.h`：用逐笔消息建订单簿。
   - 先看类注释：新委托为什么先待定，四种市价单为什么不用区分。
   - 再看入口 `on_order`（三行）、`on_exec`，以及 `on_exec` 分出去的 `on_trade`、`on_cancel`、`take`。
   - 然后看 `settle`：待定委托的剩余量什么时候挂上去。
   - 最后看 `best`、`depth`：读盘口时怎么把待定委托算进去。
6. `include/rebuild/price_cage.h`：价格笼子。先看类注释的规则，再看 `outside`、`release`；回到 `book_builder.h` 看 `hide_outside_cage`、`release_hidden`、`open_cage_if_closing`。
7. `include/rebuild/match_builder.h`：自己撮合的做法，和 `BookBuilder::on_order` 对照着看，只多了一行；再看 `on_exec` 怎么跳过自己撮合过的成交。
8. `include/book/array_book.h` 里 M2 加的 `preview`、`auction_price`、`crosses`。

**只在离线验证用的**

9. `include/feed/axsbe_text.h`：把样例数据文件读成上面三种消息。入口是 `read_file`，其余是逐行解析，可以略读。
10. `include/rebuild/fill_checker.h`：核对成交，三个函数 `on_order`、`on_exec`、`finish`。
11. `tools/replay.cpp`：先看 `load_day`，再看 `check`：逐条喂给构建器和 `FillChecker`，核对快照和集合竞价。`bench` 是测速。
12. `tools/axob_digest.py`：和 Python 模型比，看 `visible_levels`、`run`。

**测试（可以不读）**

13. `tests/book/book_test.cpp`、`tests/book/random_test.cpp`：`ArrayBook` 的用例，和参照版 `ref_book.h` 随机对拍。
14. `tests/feed/axsbe_text_test.cpp`、`tests/rebuild/book_builder_test.cpp`：解析、`BookBuilder`、`FillChecker`、`MatchBuilder` 的用例。

**注释怎么写**：

- **文件开头**：`/// @file` 加一两句，说这个文件放什么。
- **每个类型、每个函数前**：`///` 开头。第一句说它是什么、做什么，必要时再说谁调用、什么时候用。
- **有参数或会失败的函数**：
  - `@param`：参数的单位和取值；
  - `@return`：返回什么，尤其是失败时返回什么、订单簿动没动；
  - `@throws`：什么情况抛异常。
- **每个数据成员**：行尾 `///<`，写含义、单位和特殊值（比如 −1、`kNil` 表示什么）。
- **函数体里**：普通 `//`，只写代码看不出来的原因，不复述代码。

`///` 是 Doxygen 的写法，在 Cursor 里把鼠标停在名字上就能看到这段说明。

**代码格式**：仓库根目录的 `.clang-format` 定了规则。

- 以 Google 风格为底，缩进改成 4 格，`public:` 这类访问说明符顶格。
- 不按行宽自动折行，保留手写的换行（比如测试里一笔成交占一行的期望值）。
- 不重排注释，免得中文注释被按宽度切碎。

构建用 CMake + C++20 + GoogleTest。Windows 上用 MSYS2 UCRT64 的 g++：

```sh
cmake -S . -B build -G Ninja
cmake --build build
./build/book_test
./build/replay data/AX_sbe_szse_000001.log
```
