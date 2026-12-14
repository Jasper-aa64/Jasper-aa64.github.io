---
title: "交易系统笔记 #24：订单簿设计"
date: 2026-12-11
slug: "order-book-design"
description: "先用一张图看订单簿长什么样，在图上走一遍新增、撤单、成交和读盘口。再讲价格优先、时间优先的撮合规则和用标准容器写的基础版，然后讲五处取舍：价格档用树、排序数组还是按价格下标，每档里排队还是只记总量，委托号用哈希表还是序号下标，撤单怎么做到 O(1)，节点从哪来。然后给出数组版的完整代码，讲集合竞价期间订单簿怎么维护、成交价怎么算，最后是算自己排队位置的办法和检查办法。"
summary: "撮合规则、用标准容器写的基础版、五处取舍（价格档、排队还是总量、委托定位、O(1) 撤单、内存），按 A 股涨跌停写的数组版，集合竞价期间怎么维护、成交价怎么算，以及怎么算自己的排队位置。"
chapter: 5
categories: [Systems]
tags: [order-book, matching-engine, data-structures, cpp, hft, low-latency]
toc: true
---

订单簿是一只股票当前所有还没成交的委托，按价格分档，同一档里先来的排前面。下面是某只股票某一刻的订单簿，号码是委托号，越小来得越早：

<svg viewBox="0 0 760 372" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="一本订单簿某一刻的样子。卖方三档：10.03 元 600 股，10.02 元 400 股，10.01 元 800 股，其中 103 号 300 股在前，106 号 500 股在后。买方三档：10.00 元 1000 股，依次是 102 号 200 股、105 号 700 股、108 号 100 股；9.99 元 900 股；9.97 元 300 股。左边是每档总量，右边是每一笔委托的排队顺序。" style="display:block;width:760px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .obk-bg { fill: #fbfaf7; }
    .obk-s { fill: #e3f0e4; stroke: #5d9467; stroke-width: 1.3; }
    .obk-b { fill: #f8e3df; stroke: #bf6a5c; stroke-width: 1.3; }
    .obk-hd { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .obk-t { fill: #1c1b18; font-size: 13px; }
    .obk-m { fill: #6b6558; font-size: 12px; }
    .obk-ts { fill: #35693f; font-size: 14px; font-weight: 700; }
    .obk-tb { fill: #a8402f; font-size: 14px; font-weight: 700; }
    .obk-l { stroke: #b9b3a5; stroke-width: 1.2; fill: none; }
    :root:is([data-theme="dark"], [data-theme="black"]) .obk-bg { fill: #17161b; }
    :root:is([data-theme="dark"], [data-theme="black"]) .obk-s { fill: #1f3325; stroke: #6fae7b; }
    :root:is([data-theme="dark"], [data-theme="black"]) .obk-b { fill: #3b2422; stroke: #d98476; }
    :root:is([data-theme="dark"], [data-theme="black"]) .obk-hd { fill: #e9e7ef; }
    :root:is([data-theme="dark"], [data-theme="black"]) .obk-t { fill: #e9e7ef; }
    :root:is([data-theme="dark"], [data-theme="black"]) .obk-m { fill: #a19caf; }
    :root:is([data-theme="dark"], [data-theme="black"]) .obk-ts { fill: #8fce9b; }
    :root:is([data-theme="dark"], [data-theme="black"]) .obk-tb { fill: #f2a093; }
    :root:is([data-theme="dark"], [data-theme="black"]) .obk-l { stroke: #55505f; }
  </style>
  <rect class="obk-bg" width="760" height="372" rx="10"/>
  <text class="obk-hd" x="24" y="30">行情软件显示的：每档总量</text>
  <text class="obk-hd" x="300" y="30">订单簿里记着的：每一笔委托，左边先到</text>
  <g class="obk-m"><text x="24" y="56">档位</text><text x="88" y="56">价格（元）</text><text x="184" y="56">总量（股）</text><text x="300" y="56">队头</text></g>
  <path class="obk-l" d="M276 18 V354"/>
  <text class="obk-t" x="24" y="93">卖三</text><text class="obk-ts" x="88" y="93">10.03</text><text class="obk-t" x="184" y="93">600</text>
  <rect class="obk-s" x="300" y="68" width="130" height="38" rx="5"/><text class="obk-t" x="365" y="92" text-anchor="middle">101 号 · 600 股</text>
  <text class="obk-t" x="24" y="138">卖二</text><text class="obk-ts" x="88" y="138">10.02</text><text class="obk-t" x="184" y="138">400</text>
  <rect class="obk-s" x="300" y="113" width="130" height="38" rx="5"/><text class="obk-t" x="365" y="137" text-anchor="middle">107 号 · 400 股</text>
  <text class="obk-t" x="24" y="183">卖一</text><text class="obk-ts" x="88" y="183">10.01</text><text class="obk-t" x="184" y="183">800</text>
  <rect class="obk-s" x="300" y="158" width="130" height="38" rx="5"/><text class="obk-t" x="365" y="182" text-anchor="middle">103 号 · 300 股</text>
  <rect class="obk-s" x="442" y="158" width="130" height="38" rx="5"/><text class="obk-t" x="507" y="182" text-anchor="middle">106 号 · 500 股</text>
  <path class="obk-l" stroke-dasharray="5 4" d="M24 212 H736"/>
  <text class="obk-t" x="24" y="248">买一</text><text class="obk-tb" x="88" y="248">10.00</text><text class="obk-t" x="184" y="248">1000</text>
  <rect class="obk-b" x="300" y="223" width="130" height="38" rx="5"/><text class="obk-t" x="365" y="247" text-anchor="middle">102 号 · 200 股</text>
  <rect class="obk-b" x="442" y="223" width="130" height="38" rx="5"/><text class="obk-t" x="507" y="247" text-anchor="middle">105 号 · 700 股</text>
  <rect class="obk-b" x="584" y="223" width="130" height="38" rx="5"/><text class="obk-t" x="649" y="247" text-anchor="middle">108 号 · 100 股</text>
  <text class="obk-t" x="24" y="293">买二</text><text class="obk-tb" x="88" y="293">9.99</text><text class="obk-t" x="184" y="293">900</text>
  <rect class="obk-b" x="300" y="268" width="130" height="38" rx="5"/><text class="obk-t" x="365" y="292" text-anchor="middle">104 号 · 900 股</text>
  <text class="obk-t" x="24" y="338">买三</text><text class="obk-tb" x="88" y="338">9.97</text><text class="obk-t" x="184" y="338">300</text>
  <rect class="obk-b" x="300" y="313" width="130" height="38" rx="5"/><text class="obk-t" x="365" y="337" text-anchor="middle">100 号 · 300 股</text>
</svg>

- **卖方在上，买方在下。** 最低的卖价 10.01 叫卖一，最高的买价 10.00 叫买一，两者差的 0.01 元叫价差。买一低于卖一，所以这些委托暂时都不能成交，只能挂着。
- **一行是一档，一档是一条队。** 10.00 元这一档有三笔委托在排队：102 号先到，排在队头，108 号最晚，排在队尾。有人来卖，先成交的是 102 号。
- **左边的总量是右边加出来的。** 200 + 700 + 100 = 1000。行情软件只给你看 1000 这个数，订单簿还知道它由哪三笔组成、谁先谁后。
- **没人挂的价位就没有这一档。** 9.98 元没有委托，所以买二 9.99 往下直接是买三 9.97。

订单簿在行情链路的热路径上。用逐笔自己建订单簿时，一条行情进来依次经过：

1. **收包、解码**：拿到一条逐笔委托或逐笔成交。
2. **更新订单簿**：新增、扣量或撤单。
3. **算因子**：盘口不均衡、价差、前几档深度，都从订单簿里读。
4. **策略 `on_tick`**：决定下不下单。
5. **报单**。

这五步按通道在一个线程里跑完：一个线程收一个通道，这个通道里所有股票的订单簿都归它，丢包也由它自己处理（[高频架构 3.2](/zh/ref/hft-architecture/#shard)）。

- **每条消息都要先改完订单簿**：后面才能读到对的盘口，所以它的耗时全部算进从收到行情到发出报单的延迟。第 4、5 节在价格档、撤单、内存上抠常数，就是为了这个。
- **只看交易所快照的策略不需要它**：A 股 Level-2 快照约 3 秒推一次，盘口直接从快照读。自己用逐笔建簿，是为了在两次快照之间也看到实时盘口，还能看到每一档里排着哪几笔委托。
- **订单簿可以和策略同线程，也可以单独一个线程**：
  - **同一线程**：解码、建簿、算因子、跑策略依次做完，中间没有队列，最快。
    - **因子按增量算**：一条逐笔只动一两档，每个因子只更新受影响的部分，滚动统计加新减旧，每次 O(1)。同一个量算几个窗口时，按 SoA 排开还能用 SIMD 一起算（[#15 第 5.1 节](/zh/posts/simd-vectorization-intrinsics/#factor-windows)）。
    - **慢因子放别的线程**：分钟级、横截面、模型推理在别处算，结果写进共享内存。热路径读它是普通 load，没更新时命中 L1，更新后只搬一次缓存行。多个值用版本号读，并单独占一条缓存行，避免伪共享。
    - **多核按股票分，不按因子分**：把一条行情的因子拆给几个核，跨核来回比算一个因子还慢。每个核负责一批股票，各跑完整链路。哪些状态能跟着股票分、哪些不能，见[高频架构 3.2](/zh/ref/hft-architecture/#shard)。
  - **单独的建簿线程**：通过共享内存队列把盘口发给多个策略。订单簿只维护一份，代价是策略多等一次跨核传递。
- **不一定每条消息都跑一次策略**：一个网络包里有多条逐笔时，可以先全部更新进订单簿，再调一次 `on_tick`。

这篇讲怎么用代码存这张图，让它每来一条消息都能很快改好。先用标准容器写一个基础版，再看每一块换成什么会更快、代价是什么。

## 1. 订单簿要支持的操作 {#ops}

1. **四种操作，在上面那张图上各走一遍**

   每一行都从图上那一刻开始，互不影响。

   | 操作 | 例子 | 手里有什么 | 要找到什么 | 图上怎么变 |
   |---|---|---|---|---|
   | 新增委托 | 109 号，10.00 元买 300 股 | 价格、方向、数量 | 10.00 这一档的队尾 | 排到 108 号后面，总量 1000 → 1300 |
   | 撤单 | 撤掉 105 号 | 只有委托号 | 105 号在哪一档、排在哪 | 从队伍中间拿走，102 号后面直接是 108 号，总量 1000 → 300 |
   | 成交 | 有人按 10.00 元卖出 200 股 | 卖出的数量 | 买一那一档的队头 | 102 号全部成交、离开，105 号变成队头，总量 1000 → 800 |
   | 读盘口 | 策略要看现在的价格 | 什么都没有 | 买一和卖一 | 不变，读到买一 10.00 有 1000 股，卖一 10.01 有 800 股 |

   - **新增和撤单最多**：大部分委托没成交就撤了，所以这两种操作最该快。
   - **撤单只带委托号**：深圳的撤单消息里价格是 0，价格、方向、剩余量都要自己记着（[A 股行情 3.3](/zh/ref/a-share-market/#lookup)）。

2. **三份数据各管一种找法**
   - **价格 → 档**：给 10.00，找到图上那一行。新增时定位队尾，读盘口时往外走几档。
   - **委托号 → 委托**：给 105，找到图上那个格子。撤单用，重建时处理成交消息也用。
   - **最优价**：直接知道买一是 10.00、卖一是 10.01，不用每次去找。

3. **撮合和重建用同一套结构**
   - **撮合自己决定谁和谁成交**：交易所、回测里的模拟撮合、测试用的模拟交易所都是这样。
   - **重建只照着消息加减**：成交已经由交易所撮合好了，按委托号扣量就行。每类消息怎么改盘口，见 [A 股行情 5.1](/zh/ref/a-share-market/#book-rules)。

## 2. 撮合规则 {#matching}

1. **价格优先、时间优先**
   - **先比价格**：买单出价高的先成交，卖单要价低的先成交。
   - **两种角色**：挂在订单簿里等着的叫挂单方（maker），进来主动去吃它的叫主动方（taker）。
   - **价格相同比先后**：同一个价位上，先到的先成交，所以每一档是一个先进先出的队列。

2. **一笔买单吃掉两档**
   - **还是开头那本订单簿**：卖方 10.01 元有 103 号 300 股、106 号 500 股，10.02 元有 107 号 400 股。
   - **来一笔买单**：109 号，限价 10.02 元，买 1000 股。

   | 次序 | 和谁成交 | 成交价 | 数量 | 109 号还剩 |
   |---|---|---|---|---|
   | 1 | 103 号 | 10.01 | 300 | 700 |
   | 2 | 106 号 | 10.01 | 500 | 200 |
   | 3 | 107 号 | 10.02 | 200 | 0 |

   - **成交价是挂着的那笔的价格**：109 号愿意出 10.02，前 800 股仍按 10.01 成交。
   - **部分成交不丢位置**：107 号剩下的 200 股还在 10.02 的队头。
   - **买单没买够，剩下的就挂上去**：如果 109 号要买 2000 股，吃完 1200 股以后，剩下的 800 股排到买方 10.02 的队尾，成为新的买一。

   - **由此得到一条不变的事实**：撮合完以后，买一一定低于卖一。只要还有价格够得着的两笔，撮合就不会停。这条后面拿来检查代码。

3. **别的委托类型都是在限价单上加一条规则**

   | 类型 | 怎么撮合 | 剩下的怎么办 |
   |---|---|---|
   | 限价 | 吃到限价为止 | 挂在限价上 |
   | 即时成交剩余撤销 | 一直吃 | 撤掉 |
   | 最优五档即时成交剩余撤销 | 最多吃五档 | 撤掉 |
   | 全额成交或撤销 | 先看够不够，不够就一股都不成交 | 没有剩余 |
   | 对手方最优 | 限价取对面的最优价 | 挂在这个价上 |
   | 本方最优 | 限价取自己这边的最优价 | 排到这一档队尾 |

   - **“即时成交剩余撤销”会扫穿盘口**：它没有价格限制，对面薄的时候会一直吃到很差的价格。“最优五档”就是给它加一道限制，最多吃五档。
   - **“全额成交或撤销”要先看再动手**：还是上面的卖盘，限价 10.02 买 1500 股，先把 10.01 的 800 和 10.02 的 400 加起来，只有 1200，不够，所以一股都不成交。不能边吃边看，吃了再退回去，别人已经看到成交了。每档存着总量，这一步只需要把几档加起来。
   - **A 股没有改单**：想改价格或数量，只能撤了重报，排队位置也就没了。所以撤单快不快，对做市这类要不停挪报价的策略很要紧。

4. **集合竞价不是一笔笔撮合**
   - **先收单，到点用一个价格一起成交**：取成交量最大的那个价，时间安排见 [A 股行情第 4 节](/zh/ref/a-share-market/#auction)。
   - **这期间买一可以高于卖一**：订单簿要从 9:15 维护起，竞价期间只挂单，到点照交易所的成交扣，见[第 6 节](#auction)。

## 3. 用标准容器写的基础版：map、list、哈希表 {#basic}

1. **三个标准容器对应三种找法**
   - **`std::map` 存价格档**：买盘从高到低排，卖盘从低到高排，两边的 `begin()` 就是最优价。
   - **`std::list` 存一档的队列**：队尾加、队头取，删中间的节点不影响别的迭代器。
   - **`std::unordered_map` 存委托号到迭代器**：撤单时直接跳到那个节点。

   ```cpp
   struct Trade { uint64_t maker, taker; int32_t px; int64_t qty; };

   class MapBook {
       struct Order { uint64_t id; bool is_bid; int32_t px; int64_t qty; };
       using Queue = std::list<Order>;                          // 一档里的委托，先来的在前
       std::map<int32_t, Queue, std::greater<int32_t>> bids_;   // 价格从高到低，begin() 是买一
       std::map<int32_t, Queue> asks_;                          // 价格从低到高，begin() 是卖一
       std::unordered_map<uint64_t, Queue::iterator> where_;    // 委托号 → 它在队列里的位置

       // 撮合：拿进来的委托 in 去吃对面 side，从最优价一档档往外吃，
       // 直到 in 吃完或价格够不着。crosses(价格) 判断对面这个价能不能成交
       template <class Side, class Crosses>
       void match(Order& in, Side& side, Crosses crosses, std::vector<Trade>& out) {
           while (in.qty > 0 && !side.empty()) {
               auto best = side.begin();
               if (!crosses(best->first)) break;                // 价格够不着，停
               Order& maker = best->second.front();             // 这一档里最早来的
               int64_t q = std::min(in.qty, maker.qty);
               out.push_back({maker.id, in.id, best->first, q});// 按挂着的那笔的价格成交
               in.qty -= q;
               maker.qty -= q;
               if (maker.qty == 0) {                            // 挂着的这笔成交完了
                   where_.erase(maker.id);                      // 先删索引，再出队
                   best->second.pop_front();
                   if (best->second.empty()) side.erase(best);  // 这一档空了，删档
               }
           }
       }

       // 挂单：没成交完的部分排到自己这边、自己价格那一档的队尾
       template <class Side>
       void rest(const Order& o, Side& side) {
           Queue& q = side[o.px];                               // 没有这一档就新建
           q.push_back(o);
           where_[o.id] = std::prev(q.end());                   // 记下位置，撤单时用
       }

       // 从队列里删掉 it 指的那一笔，这一档空了就删档
       template <class Side>
       void erase(Queue::iterator it, Side& side) {
           auto level = side.find(it->px);
           level->second.erase(it);
           if (level->second.empty()) side.erase(level);
       }

   public:
       // 下单：一笔新委托进来，先和对面撮合，没成交完的挂上去。
       // 成交记录追加到 out，每笔一条
       void submit(uint64_t id, bool is_bid, int32_t px, int64_t qty, std::vector<Trade>& out) {
           Order in{id, is_bid, px, qty};
           if (is_bid) {                                        // 买单吃卖盘：卖价不高于限价就能成交
               match(in, asks_, [&](int32_t ask) { return ask <= px; }, out);
               if (in.qty > 0) rest(in, bids_);
           } else {                                             // 卖单吃买盘：买价不低于限价就能成交
               match(in, bids_, [&](int32_t bid) { return bid >= px; }, out);
               if (in.qty > 0) rest(in, asks_);
           }
       }

       // 撤单：按委托号找到那一笔，把它没成交的部分从订单簿里删掉
       bool cancel(uint64_t id) {
           auto it = where_.find(id);
           if (it == where_.end()) return false;                // 已经成交完，或者撤过了
           if (it->second->is_bid) erase(it->second, bids_);
           else                    erase(it->second, asks_);
           where_.erase(it);
           return true;
       }
   };
   ```

2. **撮合的循环只有三步**
   - **看价格够不够得着**：对面最优价超出限价就停。
   - **和队头成交**：取两边数量里小的那个。
   - **清掉成交完的**：委托扣到 0 就出队，这一档空了就删掉。空档不删，`begin()` 就会指着一个没有委托的价位。

3. **存迭代器为什么安全**
   - **`std::list` 的迭代器一直有效**：插入、删除别的节点都不影响它，只有自己被删了才失效。所以可以放心存进 `where_`。
   - **`std::map` 的节点不会搬家**：加档、删档只改指针，`Queue` 一直在原来的位置。
   - **换成 `std::vector` 就不行**：删中间一笔，后面的全部往前挪，存着的迭代器和下标都错了；扩容时整块搬走，全部失效。

4. **四处容易写错的地方**
   - **先删索引，再出队**：`maker` 是队头节点的引用，`pop_front()` 以后它就悬空了。先用 `maker.id` 删 `where_`，再 `pop_front()`。
   - **成交完的委托也要从 `where_` 删掉**：不删的话，后面来一笔撤单会拿到已经失效的迭代器。
   - **撤不到不是错误**：撤单在路上时委托可能刚好成交完，所以 `cancel` 返回 `false`，由调用方回一条“撤单失败”。
   - **价格用整数**：`double` 做 `map` 的键，10.01 可能因为算法不同得到两个很接近但不相等的值，变成两档。价格统一换成“多少个最小价位”。
     - **深交所给的是放大 10000 倍的整数**：《深圳证券交易所 Binary 行情数据接口规范》（Ver1.17）里，逐笔委托的价格和逐笔成交价都是 `Price` 类型，Int64，4 位小数，186400 表示 18.6400 元。快照里的档位价格是 6 位小数。
     - **上交所行情网关是 5 位小数**：《IS120 上海证券交易所行情网关 BINARY 数据接口规范》（0.63 版）里价格是 N13(5)。股票的逐笔不在这份规范里。
     - **小数位按最细的品种定**：同一种消息要装所有品种。股票的最小价位是 0.01 元，基金、可转债是 0.001 元，期权是 0.0001 元。股票用不上多出来的位，深圳的原始值最后两位总是 0。
     - **换算不丢精度**：委托价必须是最小价位的整数倍，原始值除以最小价位一定整除。深圳的股票除以 100，基金除以 10，期权除以 1。每只证券启动时存一个除数，不要写死 100。
     - **换算后可以直接相减**：10.01 存成 1001，跌停 9.00 存成 900，差 101 就是第 5 节的价位下标。

5. **每个操作的代价**

   | 操作 | 复杂度 | 慢在哪 |
   |---|---|---|
   | 新增 | O(log 档数) | 走树，还要分配一个链表节点和一个哈希节点 |
   | 撤单 | O(log 档数) | 哈希查找，再按价格找一次档，然后释放节点 |
   | 成交一笔 | 均摊 O(1) | 释放节点 |
   | 取最优价 | O(1) | 无 |

   - **复杂度已经不差，慢的是访存**：树节点、链表节点、哈希节点都是各自 `new` 出来的，散在内存里，每跳一次都可能缓存缺失。
   - **算一笔撤单**：哈希表先找桶、再找节点，拿到链表节点，再从树根走到那一档。假设有 100 档，树要走约 7 层。这一路十来次跳转，每次都要等上一次的地址回来才能走下一步，CPU 没法并行。落在 L2 每次约 3–5 ns，落到内存每次约 100 ns，所以同样是 O(log n)，快慢能差一个数量级。
   - **下面的取舍主要在减少这些跳转。**

## 4. 基础版每一块换成什么：价格档、委托、定位、撤单、内存 {#choices}

第 3 节的五个部件逐个看能换成什么、换了以后快在哪、代价是什么，第 5 节把选好的拼起来。

### 4.1 价格档：树、哈希表、排序数组，还是按价格下标 {#levels}

1. **四种存法**

   | 存法 | 找一档 | 最优价那档空了以后 | 代价 | 谁这样做 |
   |---|---|---|---|---|
   | 平衡树 | O(log 档数)，每层可能缺失一次 | 取相邻节点 | 节点分散 | [CppTrader](https://github.com/chronoxor/CppTrader)（AVL 树） |
   | 哈希表 | 期望 O(1) | 没有顺序，下一档只能遍历，或者另存一份顺序 | 读盘口麻烦 | 价格范围很大、档位很稀的场景 |
   | 排序数组 | 从最优价那头往里找 | 弹掉末尾 | 在深处插入要搬动后面的元素 | [itch-order-book](https://github.com/charles-cooper/itch-order-book) |
   | 按价格下标 | 一次减法 | 往外扫，用位图加速 | 价格范围要有界，空档也占内存 | 有涨跌停的市场 |

2. **平衡树：AVL 和红黑树**

   > AVL 和红黑树的本质：AVL 平衡更严、树更矮、查得快，红黑树放松平衡，换来删除最多旋转 3 次。

   | | 平衡条件 | 树高 | 插入 | 删除 |
   |---|---|---|---|---|
   | AVL | 每个节点左右子树高度最多差 1 | 约 1.44 log₂n | 最多 2 次旋转 | 可能一路旋转到根，O(log n) 次 |
   | 红黑树 | 红节点的孩子是黑的，从任一节点到每个空位的黑节点一样多 | 最多 2 log₂(n+1) | 最多 2 次旋转 | 最多 3 次旋转 |

   - **怎么选**：两种树查找、插入、删除都是 O(log n)，差在常数。查得多用 AVL，删得多用红黑树。`std::map` 在 libstdc++、libc++、MSVC 里都是红黑树。
   - **订单簿的树是查得多**：树里存的是档，不是委托。每笔新委托都要按价格查一次档，只有新开一档或一档空了才改树。撤单和成交按委托里记的档直接改，不碰树。CppTrader 就是这样：价格档放在它自己的侵入式 AVL 树里，买一、卖一另存指针，那一档删掉时取树上相邻的节点。
   - **用 `std::map` 写**：买盘用 `std::greater`，`begin()` 就是最优价，吃空了 `erase(begin())`，新开一档用 `try_emplace(price)`。委托里存档的迭代器，插删别的档不会让它失效，撤单不用再 `find`。

3. **排序数组靠的是大部分操作离最优价很近**
   - **最优价放在数组末尾**：新增时从末尾往前找，通常几步就到，而且元素连续。
   - **例子**：买盘有 10.00、9.99、9.98 三档，按 9.98、9.99、10.00 存。来一笔 9.99 的买单，从末尾看两步就找到。10.00 吃空了，弹掉末尾，新的买一就是 9.99，什么都不用搬。
   - **最坏情况**：有人在离最优价很远的地方新开一档，比如跌停价附近，它要插在数组开头，后面的元素全要搬。A 股开盘时常有人直接挂在涨跌停价上，这种情况不少见。
     - **慢在搬，不在找**：换成二分查找，找位置从 O(n) 变成 O(log n)，但插进开头以后每个元素还是要往后挪一格，这一步仍是 O(n)。
     - **平常从末尾线性找比二分快**：新委托大多在最优价附近，从末尾看一两步就到，访问连续、分支好预测。二分在 200 档里要比 8 次左右，每次跳到不同位置，比较结果近乎一半一半，分支常预测错。

4. **按价格下标靠的是涨跌停**
   - **10 元的主板股票**：涨跌 10%，价格在 9.00–11.00 之间，一共 201 档。每档 16 字节，一边约 3 KB，一级缓存就放得下。
   - **1500 元的主板股票**：价格在 1350–1650 之间，有 30001 档，一边约 480 KB。实际访问的只有最优价附近那一小段，所以占内存多，但不怎么占缓存。

5. **位图解决“下一个非空档在哪”**
   - **问题**：买一吃空以后，要往低价找下一个有委托的价位。低价股几乎每档都有单，高价股可能隔几十档。
   - **做法**：每档对应一位，有委托就置 1。一个 64 位整数管 64 档，用 `countl_zero` 或 `countr_zero` 一条指令找到最近的 1。
   - **例子**：买盘只有下标 130、125、60 三档有委托，130 被吃空了。
     1. 整数从 0 数起，130 在第 2 个里（管 128–191），清掉它那一位以后，这个整数是 0，说明这 64 档都空了。
     2. 看第 1 个整数（管 64–127），它的第 61 位是 1。`countl_zero` 数出高位有 2 个 0，所以最高的 1 在 63 − 2 = 61。
     3. 1 × 64 + 61 = 125，新的买一就是下标 125。
   - **省了多少**：一档一档看要看 5 次，这里看 2 个整数。隔得越远差得越多：连着空 600 档，逐档看要 600 次，位图只要看约 10 个整数。
     - **和 map 比，实测快一个数量级左右**：map 只存非空档，不用找，比的是“最优档吃空、换到下一档”这一步。最优 200 档有委托、数据在缓存里时，map 每次约 22 ns，位图 2–4 ns；每次先冲掉缓存，位图快 3–10 倍（Ryzen 5 5600GT，GCC 15 `-O2`）。map 慢在删节点要调整平衡、要 `free`，节点又散在堆里。
   - **价位特别多时再加一层**：30001 档要 469 个整数。再用一组位图记“哪个整数不是 0”，只要 8 个整数，找一次最多看几下。

6. **价格越界怎么办**
   - **新股上市头 5 个交易日没有涨跌幅限制**：沪深都是这样，价格范围定不下来。
   - **两种处理**：这几天改用树或排序数组；或者先开一段范围，价格快出界时换一个更大的数组，整体搬过去。前一种常态代码最简单，后一种搬的那一下会有延迟尖刺。

### 4.2 每档里排队，还是只记总量 {#per-order}

两种做法都有一张委托表，差别在每一档里存什么：排队是把这一档的委托按先后串成一条队，只记总量是这一档只存一个数。

1. **委托表两种都省不掉**
   - **原因**：撤单和成交消息只带委托号，不带价格和方向。
   - **例子**：开头图里买一 10.00 有 102 号 200 股、105 号 700 股、108 号 100 股。来一条“撤 105 号”，要先在委托表里查到它是 10.00 的买单、剩 700 股，才知道去 10.00 这一档减 700。

2. **只记总量，省掉的是队列**
   - **存什么**：10.00 这一档只存 1000 这个数。委托表里每笔只存剩余量和它在哪一档，[itch-order-book](https://github.com/charles-cooper/itch-order-book) 就是这样，另外记一下属于哪只股票。
   - **撤 105 号**：这一档 1000 − 700 = 300，再删掉委托表里的 105。
   - **记队列时多一步**：把 105 从队列中间摘掉，102 的后一笔改成 108，108 的前一笔改成 102。
   - **代价**：不知道一档里有哪几笔，也不知道 102 排在 108 前面。

3. **要知道一档里有哪几笔、谁先谁后，就得记队列**
   - **自己撮合**：时间优先，要知道谁排在最前面。
   - **算排队位置**：我的单前面还有多少股，回测里判断能不能成交也靠它。
   - **看一档由哪几笔组成**：比如买一是一笔大单还是很多小单。

4. **只用盘口价量，只记总量就够**：价差、不均衡、前十档深度都只用每档总量。

### 4.3 委托号怎么定位：哈希表，还是按序号下标 {#lookup}

1. **深圳可以直接用序号当下标**
   - **编号是连续的**：逐笔委托和逐笔成交在一个频道里共用一串从 1 开始的序号（`ApplSeqNum`），成交和撤单里引用的也是它（[A 股行情第 3 节](/zh/ref/a-share-market/#seq)）。
   - **查一次就是一次数组访问**：没有哈希计算，没有冲突，也不会中途扩容。
   - **例子**：1003 号是成交，买方 1001、卖方 1002。直接看数组的第 1001 格和第 1002 格，就拿到了两笔委托的槽位。
   - **对缓存也友好**：新委托的序号一个挨一个，一条缓存行能放 16 个 4 字节的格子。大部分撤单撤的是刚挂不久的委托，它们的格子多半还在缓存里。
   - **代价是内存**：数组长度是频道一天的消息数。每格只放 4 字节的槽位号，按 3000 万条算是 120 MB。成交占掉的序号也有一格，只是用不上。
   - **启动时要先写一遍**：操作系统第一次写到某一页才真正分配内存，盘中每写到新的 4 KB 就缺页一次，那一条行情会慢上一截。启动时全部填一遍“空”，顺便就把页面分配好了。
     - **TLB 装不下整张表，但常碰的只有最近几页**：4 KiB 页时 120 MB 是 3 万多页，STLB 约 2000 项只盖约 8 MiB。新委托和撤单多落在最近几页，翻译留在 TLB 里；撤早上挂的老单才查页表，多 15–30 ns。换成 2 MiB 大页只要 60 页，全装得下，启动预写也只缺页 60 次（[内存延迟与带宽 3.2](/zh/posts/low-latency-memory-latency-bandwidth/#32-tlb-与大页地址翻译这一步)）。

2. **为什么数组里放槽位号，不直接放委托**
   - **省内存**：一笔委托 32 字节，3000 万格要将近 1 GB，而同时挂着的委托远没有这么多。
   - **多一次访问**：先查槽位号，再去对象池取委托。内存够大，也可以直接把委托放进去，省掉这一次。

3. **编号不连续就用哈希表**
   - **上海的成交引用的是订单号**（`OrderNo`），不是业务序号。它分布得密不密，先拿真实数据看一眼再定。
   - **哈希表用开放寻址的**：元素连续放，比 `std::unordered_map` 的链表少几次缓存缺失。启动时按最大数量预留，避免盘中扩容。

### 4.4 撤单怎么做到 O(1) {#cancel}

1. **撤单要从队列中间删**
   - **数组或 `deque` 不合适**：删中间要搬后面的元素，热门价位上可能排着几千笔。
   - **单链表不合适**：删一个节点要先找到它的前一个，得从队头走过去。

2. **侵入式双向链表：前后指针放在委托自己身上**
   - **做法**：委托里存 `prev` 和 `next`。按委托号拿到委托以后，把前后两笔互相接上，就删掉了。
   - **“侵入式”是和 `std::list` 比**：`std::list` 把元素包在它分配的节点里，另外还要存一个迭代器才能找到节点。侵入式的委托自己就是节点，只分配一次，也只访问一次。

   - **四种位置，改的东西不一样**：

   | 被删的在哪 | 前一笔的 `next` | 后一笔的 `prev` | 档的队头 | 档的队尾 |
   |---|---|---|---|---|
   | 中间 | 改成后一笔 | 改成前一笔 | 不变 | 不变 |
   | 队头 | 没有前一笔 | 改成空 | 改成后一笔 | 不变 |
   | 队尾 | 改成空 | 没有后一笔 | 不变 | 改成前一笔 |
   | 只有它一笔 | 没有 | 没有 | 改成空 | 改成空，这一档也空了 |

   - **代码里只有两行**：有前一笔就改前一笔的 `next`，没有就改队头；有后一笔就改后一笔的 `prev`，没有就改队尾。四种情况都包含在里面。
   - **只有从队头往后走才会 pointer chasing**：要读到当前这笔，才知道下一笔在哪。这只发生在自己撮合、一笔大单连吃好几笔的时候，被吃的每一笔本来也要访问，可以顺手预取下一笔的下一笔。撤单、重建时的成交、算排队位置（第 7 节）都按编号直接找到那一笔，不走链表。

3. **另一种是标记删除**
   - **做法**：队列用数组，撤单只把那一格标成无效，撮合走到时跳过。
   - **代价**：撤单最多的价位会堆很多空格，要找时机压缩，压缩那一次就是延迟尖刺。

4. **委托里记下自己在哪一档**
   - **撤单不用再按价格找档**：第 3 节的版本撤单时还要 `find` 一次价格。委托里存档的下标，这一步就没有了。

### 4.5 委托节点：对象池，还是 new {#memory}

1. **热路径上不调 `new`**
   - **平时不慢，偶尔很慢**：分配器大多数时候从线程缓存里拿，缓存空了要去加锁或者向系统要内存，那一次就是尾延迟（[#3](/zh/posts/hot-path-memory-allocators/#pool)）。
   - **位置也不受控制**：节点散在堆里，多一些缓存缺失和 TLB 缺失。

2. **对象池：启动时分配一整块，用空闲栈管理**
   - **后还的先用**：刚撤掉的委托多半还在缓存里，下一笔新单接着用它。
   - **用 4 字节的下标代替 8 字节的指针**：`prev`、`next` 一共省 8 字节，委托正好 32 字节，一条缓存行放两笔。

3. **池子用完要有明确的处理**
   - **大小按峰值留余量**：看的是同时挂着的委托数，不是一天的总数。
   - **用完就报错停下**：继续跑，订单簿就是错的，而且不会有任何提示。下面的代码直接抛异常。

## 5. 数组版：按价格下标、位图、侵入式链表、对象池 {#array}

1. **四块数据怎么连起来**

   <svg viewBox="0 0 760 330" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="数组版订单簿的四块数据：序号数组按委托序号存槽位号；对象池按槽位存委托，同一档的委托用 prev 和 next 连成双向链表；价格档数组按价格减跌停价存总量、队头和队尾；位图每档一位，表示这一档有没有委托。撤 1007 号时，从序号格找到槽位 4，再从委托找到它所在的档和前后两笔。" style="display:block;width:760px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
     <style>
       .obd-bg { fill: #fbfaf7; }
       .obd-c  { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.3; }
       .obd-o  { fill: #f3efe6; stroke: #b8ab8c; stroke-width: 1.3; }
       .obd-h  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.8; }
       .obd-hd { fill: #1c1b18; font-size: 13px; font-weight: 700; }
       .obd-t  { fill: #1c1b18; font-size: 12px; }
       .obd-s  { fill: #6b6558; font-size: 11.5px; }
       .obd-l  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
       .obd-r  { stroke: #c0392b; stroke-width: 1.8; fill: none; }
       .obd-ah { fill: #6b6558; }
       .obd-ar { fill: #c0392b; }
         :root:is([data-theme="dark"], [data-theme="black"]) .obd-bg { fill: #17161b; }
         :root:is([data-theme="dark"], [data-theme="black"]) .obd-c { fill: #23262c; stroke: #3f4650; }
         :root:is([data-theme="dark"], [data-theme="black"]) .obd-o { fill: #2a2721; stroke: #6b6250; }
         :root:is([data-theme="dark"], [data-theme="black"]) .obd-h { fill: #33421f; stroke: #8fb257; }
         :root:is([data-theme="dark"], [data-theme="black"]) .obd-hd, :root:is([data-theme="dark"], [data-theme="black"]) .obd-t { fill: #e9e7ef; }
         :root:is([data-theme="dark"], [data-theme="black"]) .obd-s { fill: #a19caf; }
         :root:is([data-theme="dark"], [data-theme="black"]) .obd-l { stroke: #a19caf; }
         :root:is([data-theme="dark"], [data-theme="black"]) .obd-ah { fill: #a19caf; }
         :root:is([data-theme="dark"], [data-theme="black"]) .obd-r { stroke: #ff7b72; }
         :root:is([data-theme="dark"], [data-theme="black"]) .obd-ar { fill: #ff7b72; }
     </style>
     <defs>
       <marker id="obdm" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="obd-ah"/></marker>
       <marker id="obdr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="obd-ar"/></marker>
     </defs>
     <rect class="obd-bg" width="760" height="330" rx="10"/>
     <text class="obd-hd" x="20" y="30">序号数组：序号 → 槽位</text>
     <g text-anchor="middle">
       <rect class="obd-c" x="20" y="42" width="72" height="44"/><text class="obd-s" x="56" y="60">1005</text><text class="obd-t" x="56" y="78">2</text>
       <rect class="obd-c" x="92" y="42" width="72" height="44"/><text class="obd-s" x="128" y="60">1006</text><text class="obd-t" x="128" y="78">空</text>
       <rect class="obd-h" x="164" y="42" width="72" height="44"/><text class="obd-s" x="200" y="60">1007</text><text class="obd-t" x="200" y="78">4</text>
       <rect class="obd-c" x="236" y="42" width="72" height="44"/><text class="obd-s" x="272" y="60">1008</text><text class="obd-t" x="272" y="78">空</text>
       <rect class="obd-c" x="308" y="42" width="72" height="44"/><text class="obd-s" x="344" y="60">1009</text><text class="obd-t" x="344" y="78">7</text>
     </g>
     <text class="obd-s" x="396" y="60">撤 1007：查到槽位 4</text>
     <text class="obd-s" x="396" y="78">“空”是成交消息，或者已经撤掉的委托</text>
     <path class="obd-r" d="M200 86 L320 136" marker-end="url(#obdr)"/>
     <text class="obd-hd" x="20" y="128">对象池：同一档连成链表</text>
     <g text-anchor="middle">
       <rect class="obd-o" x="80" y="140" width="150" height="52" rx="6"/><text class="obd-t" x="155" y="162">槽位 2：1005</text><text class="obd-s" x="155" y="181">300 股，队头</text>
       <rect class="obd-h" x="300" y="140" width="150" height="52" rx="6"/><text class="obd-t" x="375" y="162">槽位 4：1007</text><text class="obd-s" x="375" y="181">500 股，档 101</text>
       <rect class="obd-o" x="520" y="140" width="150" height="52" rx="6"/><text class="obd-t" x="595" y="162">槽位 7：1009</text><text class="obd-s" x="595" y="181">200 股，队尾</text>
     </g>
     <path class="obd-l" d="M232 166 L298 166" marker-start="url(#obdm)" marker-end="url(#obdm)"/>
     <path class="obd-l" d="M452 166 L518 166" marker-start="url(#obdm)" marker-end="url(#obdm)"/>
     <text class="obd-s" x="265" y="158" text-anchor="middle">prev</text>
     <text class="obd-s" x="485" y="158" text-anchor="middle">next</text>
     <path class="obd-r" d="M375 192 L375 232" marker-end="url(#obdr)"/>
     <text class="obd-hd" x="20" y="222">价格档：下标 = 价格 − 跌停价</text>
     <g text-anchor="middle">
       <rect class="obd-c" x="80" y="236" width="150" height="40"/><text class="obd-t" x="155" y="261">档 100：0 股</text>
       <rect class="obd-h" x="300" y="236" width="150" height="40"/><text class="obd-t" x="375" y="261">档 101：1000 股</text>
       <rect class="obd-c" x="520" y="236" width="150" height="40"/><text class="obd-t" x="595" y="261">档 102：0 股</text>
       <rect class="obd-c" x="80" y="288" width="150" height="26"/><text class="obd-t" x="155" y="306">0</text>
       <rect class="obd-h" x="300" y="288" width="150" height="26"/><text class="obd-t" x="375" y="306">1</text>
       <rect class="obd-c" x="520" y="288" width="150" height="26"/><text class="obd-t" x="595" y="306">0</text>
     </g>
     <text class="obd-hd" x="20" y="306">位图</text>
   </svg>

   - **撤单沿箭头走一遍**：序号查到槽位，槽位取到委托，委托里有档的下标和前后两笔。全程没有查找。
   - **把这次撤单的数字列出来**：10.01 元这一档（跌停价 9.00，下标 101）有 1005、1007、1009 三笔买单，撤掉 1007，再来一笔 1010 号 100 股。

   | | 初始 | 撤 1007 以后 | 来了 1010 以后 |
   |---|---|---|---|
   | 档的总量 | 1000 | 500 | 600 |
   | 队列（槽位） | 2 → 4 → 7 | 2 → 7 | 2 → 7 → 4 |
   | 槽位 2 的 `next` | 4 | 7 | 7 |
   | 槽位 7 的 `prev` / `next` | 4 / 空 | 2 / 空 | 2 / 4 |
   | 序号格 1007 | 4 | 空 | 空 |
   | 序号格 1010 | 空 | 空 | 4 |
   | 空闲栈顶 | 别的槽位 | 4 | 别的槽位 |

   - **1010 拿到的就是刚还回去的槽位 4**：它还在缓存里。槽位号和排队先后没有关系，先后只看链表。
   - **这一档空了才碰位图**：把那一位清成 0，如果它正好是最优价，再扫一次找下一档。

2. **委托、价格档和对象池**

   ```cpp
   constexpr uint32_t kNil = UINT32_MAX;

   struct Order {                  // 32 B，一条缓存行放两笔
       uint64_t id;                // 委托号，这里用频道内序号
       int64_t  qty;               // 剩余量
       uint32_t prev, next;        // 同一档里前一笔、后一笔的槽位
       int32_t  level;             // 价位下标 = 价格 − 跌停价
       bool     is_bid;
   };

   struct Level {                  // 16 B，一条缓存行放四档
       int64_t  qty  = 0;          // 这一档的总量
       uint32_t head = kNil;       // 最早来的那笔
       uint32_t tail = kNil;       // 最晚来的那笔
   };

   // 一个频道一份，频道里的股票共用
   class OrderStore {
       std::vector<Order>    pool_;
       std::vector<uint32_t> free_;     // 空闲槽位，后还的先用
       std::vector<uint32_t> slot_of_;  // 序号 → 槽位
   public:
       OrderStore(size_t max_live, size_t max_seq) : pool_(max_live), slot_of_(max_seq + 1, kNil) {
           free_.reserve(max_live);
           for (size_t i = max_live; i-- > 0;) free_.push_back(uint32_t(i));
       }
       uint32_t alloc(uint64_t id) {
           if (free_.empty()) throw std::runtime_error("order pool exhausted");
           uint32_t s = free_.back();
           free_.pop_back();
           slot_of_[id] = s;
           return s;
       }
       void release(uint32_t s) {
           slot_of_[pool_[s].id] = kNil;
           free_.push_back(s);
       }
       uint32_t find(uint64_t id) const { return id < slot_of_.size() ? slot_of_[id] : kNil; }
       Order& operator[](uint32_t s) { return pool_[s]; }
   };
   ```

   - **一个频道一份**：序号在频道内连续，频道里的股票共用这个数组和池子。一个频道只由一个线程处理，所以不用加锁。

3. **一边的价格档和位图**

   ```cpp
   // 买卖各一份。位图里第 i 位是 1，表示下标 i 这一档有委托
   struct Side {
       std::vector<Level>    levels;
       std::vector<uint64_t> bits;
       int32_t best = -1;              // 最优价的下标，空的时候是 -1
       bool    is_bid;

       Side(size_t n, bool bid) : levels(n), bits((n + 63) / 64), is_bid(bid) {}

       void set(int32_t i) {
           bits[i >> 6] |= 1ull << (i & 63);
           if (best < 0 || (is_bid ? i > best : i < best)) best = i;
       }
       void clear(int32_t i) {
           bits[i >> 6] &= ~(1ull << (i & 63));
           if (i == best) best = is_bid ? next_below(i) : next_above(i);
       }
       // 从下标 i 起往低价找第一个非空档，包括 i 自己
       int32_t next_below(int32_t i) const {
           if (i < 0) return -1;
           int32_t w = i >> 6;
           uint64_t b = bits[w] & (~0ull >> (63 - (i & 63)));   // 去掉比 i 高的位
           while (b == 0) {
               if (--w < 0) return -1;
               b = bits[w];
           }
           return w * 64 + 63 - std::countl_zero(b);
       }
       // 从下标 i 起往高价找
       int32_t next_above(int32_t i) const {
           if (i >= int32_t(levels.size())) return -1;
           int32_t w = i >> 6;
           uint64_t b = bits[w] & (~0ull << (i & 63));          // 去掉比 i 低的位
           while (b == 0) {
               if (++w >= int32_t(bits.size())) return -1;
               b = bits[w];
           }
           return w * 64 + std::countr_zero(b);
       }
   };
   ```

   - **买卖各一份，不共用一个数组**：重建深圳的订单簿时，一笔够得着对面的委托先加进来，它的成交稍后才到，这中间同一个价位上会同时有买单和卖单。
   - **`best` 只在两种时候变**：加了一档更好的，或者最优价那档空了。别的操作都不碰它，所以取最优价就是读一个整数。
   - **两个掩码**：从下标 i 往低价找，要先把同一个整数里比 i 高的位去掉，不然会找到更高的价位。往高价找同理。

4. **订单簿**

   ```cpp
   class ArrayBook {
       OrderStore& store_;
       int32_t lo_;                    // 跌停价，单位是最小价位
       Side bid_, ask_;
       Side& side(bool is_bid) { return is_bid ? bid_ : ask_; }

   public:
       ArrayBook(OrderStore& store, int32_t lo, int32_t hi)
           : store_(store), lo_(lo), bid_(hi - lo + 1, true), ask_(hi - lo + 1, false) {}

       // 挂到队尾
       void add(uint64_t id, bool is_bid, int32_t px, int64_t qty) {
           Side& sd = side(is_bid);
           int32_t i = px - lo_;
           Level& lv = sd.levels[i];
           uint32_t s = store_.alloc(id);
           store_[s] = {id, qty, lv.tail, kNil, i, is_bid};
           if (lv.tail != kNil) store_[lv.tail].next = s;
           else { lv.head = s; sd.set(i); }                     // 这一档原来是空的
           lv.tail = s;
           lv.qty += qty;
       }

       // 扣量，扣到 0 就从队列里摘掉。成交和撤单都走这里
       bool reduce(uint64_t id, int64_t qty) {
           uint32_t s = store_.find(id);
           if (s == kNil) return false;
           Order& o = store_[s];
           Side& sd = side(o.is_bid);
           Level& lv = sd.levels[o.level];
           lv.qty -= qty;
           o.qty  -= qty;
           if (o.qty > 0) return true;
           if (o.prev != kNil) store_[o.prev].next = o.next; else lv.head = o.next;
           if (o.next != kNil) store_[o.next].prev = o.prev; else lv.tail = o.prev;
           if (lv.head == kNil) sd.clear(o.level);              // 这一档空了
           store_.release(s);
           return true;
       }

       // 撤单：把这笔剩下的量全部扣掉
       bool cancel(uint64_t id) {
           uint32_t s = store_.find(id);
           return s != kNil && reduce(id, store_[s].qty);
       }

       // 下单：先和对面撮合，没成交完的挂上去。和第 3 节 MapBook::submit 一样
       void submit(uint64_t id, bool is_bid, int32_t px, int64_t qty, std::vector<Trade>& out) {
           Side& opp = side(!is_bid);
           int32_t limit = px - lo_;
           while (qty > 0 && opp.best >= 0 && (is_bid ? opp.best <= limit : opp.best >= limit)) {
               Order& maker = store_[opp.levels[opp.best].head];
               uint64_t maker_id = maker.id;
               int64_t q = std::min(qty, maker.qty);
               out.push_back({maker_id, id, opp.best + lo_, q});
               qty -= q;
               reduce(maker_id, q);
           }
           if (qty > 0) add(id, is_bid, px, qty);
       }
   };
   ```

   - **重建只用 `add` 和 `reduce`**：深圳的成交对买卖双方各调一次 `reduce`，撤单调 `cancel`。
   - **撮合多一个 `submit`**：它也是用 `reduce` 扣挂着的那一边，所以两种用法共享同一套增删代码。
   - **读前十档**：从最优价往外走，每一步跳到下一个非空档。下面这个函数也放在 `ArrayBook` 里：

   ```cpp
       // 从最优价往外取最多 n 档，返回实际取到几档
       int top(bool is_bid, int n, std::pair<int32_t, int64_t>* out) const {
           const Side& sd = is_bid ? bid_ : ask_;
           int cnt = 0;
           for (int32_t i = sd.best; i >= 0 && cnt < n;
                i = is_bid ? sd.next_below(i - 1) : sd.next_above(i + 1))
               out[cnt++] = {i + lo_, sd.levels[i].qty};
           return cnt;
       }
   ```

   - **价格和序号要先检查**：代码默认价格在涨跌停之间、序号不超过数组长度，越界的要在调用前拦下来。

5. **一次操作碰几处内存**

   | 操作 | 碰到的数据 |
   |---|---|
   | 新增 | 序号格、新委托、档、原来的队尾委托 |
   | 部分成交 | 序号格、委托、档 |
   | 撤单 | 序号格、委托、档、前一笔、后一笔 |

   - **最多串行 3 次**：序号格 → 委托 → 档和前后两笔，前一步读完才知道下一步去哪。第三步的几处地址都写在委托里，可以同时发出去。成交也走这条链，只是把删掉换成扣量。
   - **最容易缺失的是被撤的委托和它的前后两笔**：它们可能是很久以前挂的，早就不在缓存里。序号格和档一般更热，因为新序号挨着，交易集中在最优价附近。
   - **工作集分热的和冷的**：

   | 数据 | 一共多大 | 常碰的部分 |
   |---|---|---|
   | 序号表 | 120 MB（4.3） | 最近几页 |
   | 对象池 | 同时挂着的委托数 × 32 B，10 万笔是 3.2 MB | 刚用过的槽位，空闲栈后还的先用 |
   | 价格档 | 1000 只股票约 13 MB（第 6 点） | 各自最优价附近的几条缓存行 |

   - **热的在 L1、L2，冷的去 L3 或内存**：撤刚挂的单、在最优价附近成交，三步都在 L1、L2，一共几到十几纳秒。撤早上挂的老单，三步多半都要去内存，每步约百纳秒，串起来两三百纳秒，序号格还要再查一次页表。L2 512 KiB、L3 16 MiB 都装不下全部，留得住的只有热的那部分。
   - **只记总量的版本省的就是前后那两笔**：这是 4.2 那个取舍在访存上的样子。
   - **可以提前把它们取进缓存**：一个包里有好几条消息，解码第一条时就知道后面几条的委托号。先对那几笔委托发预取，轮到处理时数据已经在路上了。只处理一条时没有东西可以提前取，所以它提高的是高峰时的吞吐（[#14](/zh/posts/prefetch-warmup-double-buffer/)）。

6. **一个频道有很多只股票时怎么放**
   - **`ArrayBook` 放进数组，用股票下标取**：启动时把代码映射成 0 到 N−1，消息解码后直接取第几个。
   - **内存算一笔**：20 元的股票涨跌 10%，一共 401 档，买卖两边约 13 KB。1000 只股票约 13 MB，比 L2 大，但同一时刻活跃的只有各自最优价附近的几条缓存行。
   - **多个频道分给多个线程**：每个频道有自己的 `OrderStore` 和一组订单簿，线程之间什么都不共享。

## 6. 集合竞价：竞价期间只挂单，到点照交易所的成交扣 {#auction}

1. **从 9:30 才开始维护，订单簿一开盘就是错的**
   - **竞价期间挂的单会留到连续竞价**：9:15–9:25 挂上去、没成交完的部分，带着原来的排队位置进入 9:30，之后被成交或撤单时，要按委托号找回它。
   - **漏掉它们，后面的扣量就找不到委托**：9:30 以后一笔成交打到这样一笔委托，`reduce` 查不到这个委托号，这一档的总量从此一直多出它那部分。
   - **所以订单簿从 9:15 的第一笔委托就开始建**。

2. **竞价期间来的委托只能 `add`，不能 `submit`**
   - **用 `submit` 会撮出交易所没有的成交**：9:16 先来一笔 10.02 元卖 300 股，再来一笔 10.03 元买 200 股。按连续竞价的规则，它们当场在 10.02 成交 200 股。但集合竞价期间交易所只收单，这两笔要等到 9:25 和别的单一起定价，成交价也不一定是 10.02。
   - **重建不用改**：重建本来就只照着消息加减。竞价期间行情里没有成交消息，自然只会挂单；9:15–9:20 的撤单照常 `cancel`。
   - **模拟撮合要按阶段分流**：竞价期间只挂单，连续竞价才撮合。

   ```cpp
   enum class Phase { CallAuction, Continuous };

   void on_order(ArrayBook& book, Phase ph, uint64_t id, bool is_bid,
                 int32_t px, int64_t qty, std::vector<Trade>& out) {
       if (ph == Phase::Continuous) book.submit(id, is_bid, px, qty, out);
       else book.add(id, is_bid, px, qty);
   }
   ```

   - **这段时间买一高于卖一是正常的**：上面那两笔都挂着，买一 10.03 高过卖一 10.02。买卖两边各用一份价格档（[第 5 节](#array)），所以交叉不会弄坏数据。第 8 节“买一低于卖一”的检查要跳过这一段。

3. **9:25 照交易所的成交扣，不自己配对**
   - **按委托号两边各扣一次**：9:25 那批成交价格相同、时间相同，每条带买卖双方的委托号，对两边各调一次 `reduce`。上海用 `N` 标出这批成交，两边也都扣（[A 股行情 5.1](/zh/ref/a-share-market/#book-rules)）。
   - **不自己配对，是因为配对顺序复现不了**：同一价位上哪笔先配上，取决于交易所内部的处理顺序，自己算很难每笔都对上。成交已经在行情里了，照着扣一定对。
   - **没成交完的单不丢位置**：`reduce` 只改剩余量，不动链表里的前后关系，所以剩下的部分带着竞价期间的排队位置进入 9:30。
   - **9:25–9:30 的委托到 9:30 才处理**：深交所这 5 分钟只接受申报，买卖申报和撤单都不处理（深交所交易规则 2012 年版 3.3.1）。上交所 2006 年版规则这段不接受申报（3.4.1），委托在券商那边等到 9:30 才报上来。
   - **模拟撮合先把这段委托放进队列，9:30 逐笔 `submit`**：`submit` 就是第 5 节代码里的撮合函数。它拿进来的委托去吃对面价格够得着的档，从最优价一档档往外吃，每吃一笔记一条成交，并用 `reduce` 扣掉被吃的挂单；吃完还有剩，就 `add` 挂到自己这边。9:30 按序号从小到大，队列里的买卖委托各调一次 `submit`，撤单调 `cancel`。
     - **例子**：9:25 扣完后，卖一 10.01 元 100 股，卖二 10.02 元 600 股，买一 10.00 元 500 股（就是下面第 4 点的例子扣完的样子）。9:27 来一笔 10.02 元买 300 股，先放进队列。9:30 对它 `submit`：先在 10.01 吃 100 股，再在 10.02 吃 200 股，出两条成交，这笔买单全部成交，不挂单。卖二剩 400 股，变成新的卖一。
     - **不能来了就 `submit`**：这几分钟没有别的事件，提前撮出来的结果和 9:30 撮的一样，但时间错了。9:27 的订单簿上会多出交易所 9:30 才产生的成交，回测里的策略等于提前 3 分钟看到了未来。
   - **这段委托的时间戳要核**：它们在逐笔数据里带什么时间戳、什么时候推出来，以数据商的文档为准，再拿真实数据核一遍。
   - **收盘 14:57–15:00 一样**：14:57 起只挂单，15:00 照那批成交扣。后面没有连续竞价了，扣完这一天就结束。

4. **自己算参考价：取成交量最大的那个价**
   - **快照里的参考价太慢**：快照带着交易所算的虚拟参考价和匹配量，但大约 3 秒才一张。用逐笔自己算，每来一笔委托就能更新一次。
   - **还能看到快照不给的东西**：成交价上哪一边没配完、剩多少，临近 9:20、9:25 怎么变。开盘方向、竞价抢筹这类策略看的就是这些。
   - **自己算的价也拿来对拍**：和 9:25 那批成交的价格、总量比，对上了说明 9:15 以来的委托一笔没漏。对不上时以交易所为准，原因可能是丢包，也可能是平局规则写错了。
   - **价格 p 上能成交多少**：愿意按 p 买的是出价不低于 p 的买单，愿意按 p 卖的是要价不高于 p 的卖单，能成交的是这两个累计量里小的那个。

   - **例子**：前收盘价 10.00，9:24 时订单簿如下，买一 10.03 高于卖一 9.99：

   | 价格 | 买单 | 卖单 | 出价不低于此价的买单 | 要价不高于此价的卖单 | 能成交 |
   |---|---|---|---|---|---|
   | 10.03 | 200 | | 200 | 1600 | 200 |
   | 10.02 | 300 | 600 | 500 | 1600 | 500 |
   | 10.01 | 400 | 300 | 900 | 1000 | **900** |
   | 10.00 | 500 | 400 | 1400 | 700 | 700 |
   | 9.99 | | 300 | 1400 | 300 | 300 |

   - **成交价 10.01，成交 900 股**：出价不低于 10.01 的 900 股买单全部成交。要价 9.99、10.00 的 700 股卖单全部成交，10.01 的 300 股卖单成交 200 股，剩 100 股。
   - **剩下的就是 9:30 的盘口**：买一 10.00 有 500 股，卖一 10.01 有 100 股，交叉没有了。
   - **卖方剩 100 股要记下来**：这就是上面说的“哪一边没配完、剩多少”。

5. **几个价位成交量一样大时，沪深取法不同**
   - **深圳先比累计量之差，再比离参考价多近**：两个以上价格成交量一样大时，取“该价以上的买单累计与该价以下的卖单累计之差”最小的。还一样，开盘取最接近前收盘价的，收盘取最接近最近成交价的（深交所交易规则 2012 年版 3.5.2）。
   - **上海先比未成交量，再取中间价**：先取未成交量最小的；还一样，取这几个价的中间价，不在最小价位上的四舍五入（上交所交易规则 2006 年版 3.6.2、3.6.4）。
   - **两边的第一级比的是同一个量**：买单累计减卖单累计，就是成交价上没配上的那部分。

   - **例子**：前收盘价 10.00，只有一笔 10.02 元买 300 股和一笔 10.00 元卖 300 股。

   | 价格 | 能成交 | 没配上的 |
   |---|---|---|
   | 10.02 | 300 | 0 |
   | 10.01 | 300 | 0 |
   | 10.00 | 300 | 0 |

   - **深圳取 10.00**：三个价成交量和没配上的量都一样，离前收盘价 10.00 最近的是 10.00。
   - **上海取 10.01**：三个价都一样，取中间价。
   - **规则里另外两条只用来核对**：比成交价高的买单、比成交价低的卖单要全部成交；成交价上至少一边全部成交。代码只按“成交量最大，差最小，离参考价最近”这个顺序取，算出来的价和 9:25 的成交对拍，对不上再回头看是不是碰上了这两条管到的情况。

6. **代码：从最高价往下走一遍**

   ```cpp
       struct AuctionPx {
           int32_t px  = -1;   // 成交价，-1 表示没有能成交的
           int64_t vol = 0;    // 成交量
           int64_t imb = 0;    // 买单累计 − 卖单累计，正数是买方没配上的量
       };

       // 按深交所规则算集合竞价成交价，也放在 ArrayBook 里。
       // ref 开盘传前收盘价，收盘传最近成交价，单位都是最小价位
       AuctionPx auction_price(int32_t ref) const {
           int32_t n = int32_t(bid_.levels.size());
           // 1. 先算卖单总量，往下走时再一档档减掉
           int64_t sell_le = 0;
           for (int32_t i = 0; i < n; ++i) sell_le += ask_.levels[i].qty;
           int64_t buy_ge = 0;
           AuctionPx best;
           for (int32_t i = n - 1; i >= 0; --i) {
               // 2. 这时 buy_ge 是出价不低于 i 的买单，sell_le 是要价不高于 i 的卖单
               buy_ge += bid_.levels[i].qty;
               int64_t vol = std::min(buy_ge, sell_le);
               int64_t imb = buy_ge - sell_le;
               int32_t px  = i + lo_;
               // 3. 成交量大的优先；一样大比差的绝对值，再比离参考价多近
               bool better = vol > best.vol;
               if (vol > 0 && vol == best.vol) {
                   if (std::llabs(imb) != std::llabs(best.imb))
                       better = std::llabs(imb) < std::llabs(best.imb);
                   else
                       better = std::abs(px - ref) < std::abs(best.px - ref);
               }
               if (better) best = {px, vol, imb};
               // 4. 下一档价更低，要价为 i 的卖单不再算进去
               sell_le -= ask_.levels[i].qty;
           }
           return best;
       }
   ```

   - **第 1 步先算卖单总量**：价格 i 上要价不高于 i 的卖单，等于全部卖单减去要价比 i 高的。从最高价往下走，每走一档减掉一档，就不用另开数组存前缀和。
   - **第 2 步两个累计量同时更新**：买单从高往低越加越多，卖单越减越少，所以成交量先升后降，最大值在两条线交叉的地方附近。
   - **第 3 步就是上面的平局规则**：上海要改这一步，把并列最优的价都记下来，最后取中间价。
   - **全扫一遍就够快**：20 元的股票买卖各 401 档，一次是几遍顺序访问、一千来次加法，竞价期间每来一笔委托算一次也不成问题。
   - **`imb` 就是要记下来的剩余量**：上面那个例子算出来是 10.01、900、−100，负号表示剩下的是卖单。

7. **回测里判断自己的单能不能成交，要完整撮一遍**
   - **实盘不需要**：自己的单成交了没有，看交易所回报就知道。
   - **回测需要**：历史行情里没有自己的单，要把它加进当时的订单簿，按上面的规则算出成交价，再按价格优先、时间优先分配到每一笔，才知道自己能成交多少。这属于回测的成交模拟，不在订单簿本身的范围里。

## 7. 回测里的排队位置：挂单时记下前面的股数，之后只减排在前面的 {#queue-position}

1. **要解决的问题**
   - **回测里自己的单是虚拟的**：历史行情里没有它。想知道它什么时候能成交，就要知道它前面还有多少股。
   - **不能用“这一档成交了多少”直接减**：排在后面的单也会撤，那不会让自己往前挪。

2. **做法：挂上去时记一个数，之后只减前面的**
   - **挂上去那一刻**：这一档的总量就是前面的股数。再记下频道处理到了几号。
   - **之后每次扣量**：被扣的那笔如果序号不大于记下的号，说明它排在前面，就减去扣掉的量。序号更大的排在后面，不用管。
   - **减到 0 就轮到自己了**：再有成交打到这一档，才轮到自己成交。

   ```cpp
   // 一笔虚拟委托前面还有多少股
   struct QueuePos {
       bool     is_bid;
       int32_t  level;     // 挂在哪一档
       uint64_t after;     // 挂上去那一刻，频道处理到了几号
       int64_t  ahead;     // 那一刻这一档的总量，之后只减不增

       // 订单簿每扣一次量就调一次，o 是被扣的那笔
       void on_reduce(const Order& o, int64_t qty) {
           if (o.is_bid == is_bid && o.level == level && o.id <= after) ahead -= qty;
       }
   };
   ```

3. **例子**
   - **挂单**：10.01 元买方已有 1005 号 300 股、1007 号 500 股，处理到 1008 号时我挂了 100 股。`after` 是 1008，`ahead` 是 800。
   - **1009 号在后面挂了 200 股**：`ahead` 不变。
   - **1007 号撤了**：1007 ≤ 1008，`ahead` 变成 300。
   - **1009 号撤了**：1009 > 1008，`ahead` 不变。
   - **1005 号成交 300 股**：`ahead` 变成 0，下一笔打到 10.01 的卖单就轮到我。

4. **这样做为什么快**
   - **每次扣量只多几次比较**：不用从队头走到自己的位置去数。
   - **前提是记了每一笔委托**：要看到被扣的是哪一笔。只有每档总量的数据，比如快照，只能猜撤掉的是前面的还是后面的。

5. **它仍然只是近似**
   - **自己的单会影响别人**：真挂上去以后，别人看到盘口变厚，行为可能就变了，历史数据反映不出来。
   - **延迟要另外加**：从决定下单到进入订单簿有一段时间，`after` 要取延迟之后的序号，不是决策那一刻的。

## 8. 验证订单簿：不变量、两个版本互相比、单元测试、和快照比 {#check}

1. **每一步之后都该成立的条件**
   - **档的总量等于队列里剩余量之和**。
   - **档空当且仅当位图那一位是 0**。
   - **连续竞价撮合完，买一低于卖一**。
   - **数量守恒**：一笔委托的原始量，等于成交量、撤掉的量和剩余量之和。

2. **两个版本互相比**
   - **做法**：随机生成新增和撤单，同时喂给第 3 节和第 5 节的版本，每一步比成交明细和全部价位。排队位置也一样，用最笨的办法从队头数一遍，和增量算的比。
   - **数据要偏向边界**：价位只有 1 档、正好 64 档、跨好几个 64 位整数的都要有，位图的错多半出在这里。
   - **先证明检查抓得到错**：故意改坏一行，看它会不会报。

3. **单元测试至少包括这些**
   - 一笔单吃掉多档，有剩余。
   - 部分成交以后再撤。
   - 撤队头、队中、队尾，以及一档里唯一的一笔。
   - 撤不存在的、已经成交完的委托号。
   - 买一那档撤空以后，买一跳到下一个非空档。
   - 竞价期间来一对价格交叉的买卖单，不成交；9:25 按给定的成交扣完，剩下的单还在原来的排队位置。
   - 第 6 节两个例子的参考价：前一个是 10.01、900 股、卖方剩 100 股，后一个按深圳规则是 10.00。

4. **用真实数据时和交易所快照比**：见 [A 股行情 5.2](/zh/ref/a-share-market/#book-check)。
