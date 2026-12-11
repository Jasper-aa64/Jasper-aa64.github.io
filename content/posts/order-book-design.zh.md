---
title: "交易系统笔记 #24：订单簿设计"
date: 2026-12-11
slug: "order-book-design"
description: "订单簿要同时回答三个问题：这个价位上有谁、这个委托号在哪、现在最优价是多少。先讲价格优先、时间优先的撮合规则和一个能当场写的版本，再讲五处取舍：价格档用树、排序数组还是按价格下标，要不要记每一笔委托，委托号用哈希表还是序号下标，撤单怎么做到 O(1)，节点从哪来。最后给出数组版的完整代码和检查办法。"
summary: "撮合规则、能当场写的版本、五处取舍（价格档、逐笔还是总量、委托定位、O(1) 撤单、内存），以及按 A 股涨跌停写的数组版。"
chapter: 5
categories: [Systems]
tags: [order-book, matching-engine, data-structures, cpp, hft, low-latency]
toc: true
---

订单簿按价格和时间排着所有还没成交的委托。难点在于同一批委托要按三种方式找：按价格找、按委托号找、直接取最优价，而且行情高峰时每一种都不能慢。这篇先写一个能当场写出来的版本，再看每一块换成什么会更快、代价是什么。

## 1. 订单簿要支持的操作 {#ops}

1. **一本订单簿有四种操作**

   | 操作 | 手里有什么 | 要找到什么 |
   |---|---|---|
   | 新增委托 | 价格、方向、数量 | 这个价位的队尾 |
   | 撤单 | 只有委托号 | 那笔委托，以及它在哪一档 |
   | 成交 | 撮合时是对面最优价；重建时是双方的委托号 | 最优价那一档的队头，或者那笔委托 |
   | 读盘口 | 什么都没有 | 买一、卖一，以及往外几档 |

   - **新增和撤单最多**：大部分委托没成交就撤了，所以这两种操作最该快。
   - **撤单只带委托号**：深圳的撤单消息里价格是 0，价格、方向、剩余量都要自己记着（[A 股行情 3.3](/zh/ref/a-share-market/#lookup)）。

2. **三份数据各管一种找法**
   - **价格 → 档**：新增时定位队尾，读盘口时往外走几档。
   - **委托号 → 委托**：撤单和成交回报用。
   - **最优价**：单独记着，不用每次去找。

3. **撮合和重建用同一套结构**
   - **撮合自己决定谁和谁成交**：交易所、回测里的模拟撮合、测试用的模拟交易所都是这样。
   - **重建只照着消息加减**：成交已经由交易所撮合好了，按委托号扣量就行。每类消息怎么改盘口，见 [A 股行情 5.1](/zh/ref/a-share-market/#book-rules)。

## 2. 撮合规则 {#matching}

1. **价格优先、时间优先**
   - **先比价格**：买单出价高的先成交，卖单要价低的先成交。
   - **价格相同比先后**：同一个价位上，先到的先成交，所以每一档是一个先进先出的队列。

2. **一笔买单吃掉两档**
   - **原来的卖盘**：10.01 元有 1 号 300 股、2 号 500 股，10.02 元有 3 号 400 股。
   - **来一笔买单**：4 号，限价 10.02 元，买 1000 股。

   | 次序 | 和谁成交 | 成交价 | 数量 | 4 号还剩 |
   |---|---|---|---|---|
   | 1 | 1 号 | 10.01 | 300 | 700 |
   | 2 | 2 号 | 10.01 | 500 | 200 |
   | 3 | 3 号 | 10.02 | 200 | 0 |

   - **成交价是挂着的那笔的价格**：4 号愿意出 10.02，前 800 股仍按 10.01 成交。
   - **部分成交不丢位置**：3 号剩下的 200 股还在 10.02 的队头。
   - **买单没买够，剩下的就挂上去**：如果 4 号要买 2000 股，吃完 1200 股以后，剩下的 800 股排到买方 10.02 的队尾，成为新的买一。

3. **别的委托类型都是在限价单上加一条规则**

   | 类型 | 怎么撮合 | 剩下的怎么办 |
   |---|---|---|
   | 限价 | 吃到限价为止 | 挂在限价上 |
   | 即时成交剩余撤销 | 一直吃 | 撤掉 |
   | 最优五档即时成交剩余撤销 | 最多吃五档 | 撤掉 |
   | 全额成交或撤销 | 先看够不够，不够就一股都不成交 | 没有剩余 |
   | 对手方最优 | 限价取对面的最优价 | 挂在这个价上 |
   | 本方最优 | 限价取自己这边的最优价 | 排到这一档队尾 |

   - **A 股没有改单**：想改价格或数量，只能撤了重报，排队位置也就没了。

4. **集合竞价不是一笔笔撮合**
   - **先收单，到点用一个价格一起成交**：取成交量最大的那个价，规则见 [A 股行情第 4 节](/zh/ref/a-share-market/#auction)。
   - **这期间买一可以高于卖一**：下面的代码只管连续竞价。

## 3. 能当场写的版本：map、list、哈希表 {#basic}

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
               if (maker.qty == 0) {
                   where_.erase(maker.id);
                   best->second.pop_front();
                   if (best->second.empty()) side.erase(best);
               }
           }
       }

       template <class Side>
       void rest(const Order& o, Side& side) {                  // 剩下的排到这一档队尾
           Queue& q = side[o.px];
           q.push_back(o);
           where_[o.id] = std::prev(q.end());
       }

       template <class Side>
       void erase(Queue::iterator it, Side& side) {
           auto level = side.find(it->px);
           level->second.erase(it);
           if (level->second.empty()) side.erase(level);
       }

   public:
       void submit(uint64_t id, bool is_bid, int32_t px, int64_t qty, std::vector<Trade>& out) {
           Order in{id, is_bid, px, qty};
           if (is_bid) {
               match(in, asks_, [&](int32_t ask) { return ask <= px; }, out);
               if (in.qty > 0) rest(in, bids_);
           } else {
               match(in, bids_, [&](int32_t bid) { return bid >= px; }, out);
               if (in.qty > 0) rest(in, asks_);
           }
       }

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

3. **每个操作的代价**

   | 操作 | 复杂度 | 慢在哪 |
   |---|---|---|
   | 新增 | O(log 档数) | 走树，还要分配一个链表节点和一个哈希节点 |
   | 撤单 | O(log 档数) | 哈希查找，再按价格找一次档，然后释放节点 |
   | 成交一笔 | 均摊 O(1) | 释放节点 |
   | 取最优价 | O(1) | 无 |

   - **复杂度已经不差，慢的是访存**：树节点、链表节点、哈希节点都是各自 `new` 出来的，散在内存里，每跳一次都可能缓存缺失。下面的取舍主要在减少这些跳转。

## 4. 五处取舍 {#choices}

### 4.1 价格档：树、哈希表、排序数组，还是按价格下标 {#levels}

1. **四种存法**

   | 存法 | 找一档 | 最优价那档空了以后 | 代价 | 谁这样做 |
   |---|---|---|---|---|
   | 平衡树 | O(log 档数)，每层可能缺失一次 | 取相邻节点 | 节点分散 | [CppTrader](https://github.com/chronoxor/CppTrader)（AVL 树） |
   | 哈希表 | 期望 O(1) | 没有顺序，下一档只能遍历，或者另存一份顺序 | 读盘口麻烦 | 价格范围很大、档位很稀的场景 |
   | 排序数组 | 从最优价那头往里找 | 弹掉末尾 | 在深处插入要搬动后面的元素 | [itch-order-book](https://github.com/charles-cooper/itch-order-book) |
   | 按价格下标 | 一次减法 | 往外扫，用位图加速 | 价格范围要有界，空档也占内存 | 有涨跌停的市场 |

2. **排序数组靠的是大部分操作离最优价很近**
   - **最优价放在数组末尾**：新增时从末尾往前找，通常几步就到，而且元素连续。
   - **最坏情况**：有人在离最优价很远的地方新开一档，后面的元素全要搬。

3. **按价格下标靠的是涨跌停**
   - **10 元的主板股票**：涨跌 10%，价格在 9.00–11.00 之间，一共 201 档。每档 16 字节，一边约 3 KB，一级缓存就放得下。
   - **1500 元的主板股票**：价格在 1350–1650 之间，有 30001 档，一边约 480 KB。实际访问的只有最优价附近那一小段，所以占内存多，但不怎么占缓存。

4. **位图解决“下一个非空档在哪”**
   - **问题**：买一吃空以后，要往低价找下一个有委托的价位。低价股几乎每档都有单，高价股可能隔几十档。
   - **做法**：每档对应一位，有委托就置 1。一个 64 位整数管 64 档，用 `countl_zero` 或 `countr_zero` 一条指令找到最近的 1。

5. **价格越界怎么办**
   - **新股上市头 5 个交易日没有涨跌幅限制**：沪深都是这样，价格范围定不下来。
   - **两种处理**：这几天改用树或排序数组；或者先开一段范围，价格快出界时换一个更大的数组，整体搬过去。前一种常态代码最简单，后一种搬的那一下会有延迟尖刺。

### 4.2 记每一笔委托，还是只记每档总量 {#per-order}

1. **“只记总量”也省不掉委托表**
   - **原因**：撤单和成交只带委托号，要查出它的价格、方向、剩余量，才知道去扣哪一档。
   - **省掉的是队列**：委托之间不用前后相连，新增和删除时少改相邻的委托。itch-order-book 就是这样，每笔委托只存数量、档的下标和属于哪只股票。

2. **什么时候要记队列**
   - **自己撮合**：时间优先要知道谁排在最前面。
   - **算排队位置**：我的单前面还有多少股，回测里估计能不能成交也靠它。
   - **算逐笔特征**：比如买一那档是一笔大单还是很多小单。

3. **什么时候只记总量就够**
   - **只要盘口价量**：价差、不均衡、前十档深度都只用每档总量。

### 4.3 委托号怎么定位：哈希表，还是按序号下标 {#lookup}

1. **深圳可以直接用序号当下标**
   - **编号是连续的**：逐笔委托和逐笔成交在一个频道里共用一串从 1 开始的序号（`ApplSeqNum`），成交和撤单里引用的也是它（[A 股行情第 3 节](/zh/ref/a-share-market/#seq)）。
   - **查一次就是一次数组访问**：没有哈希计算，没有冲突，也不会中途扩容。
   - **代价是内存**：数组长度是频道一天的消息数。每格只放 4 字节的槽位号，按 3000 万条算是 120 MB。成交占掉的序号也有一格，只是用不上。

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
   - **读前十档**：从 `best` 开始，每次对下一个下标再调一次 `next_below` 或 `next_above`。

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

       bool cancel(uint64_t id) {
           uint32_t s = store_.find(id);
           return s != kNil && reduce(id, store_[s].qty);
       }

       // 撮合：先吃对面，剩下的挂上去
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
   - **价格和序号要先检查**：代码默认价格在涨跌停之间、序号不超过数组长度，越界的要在调用前拦下来。

5. **一次操作碰几处内存**

   | 操作 | 碰到的数据 |
   |---|---|
   | 新增 | 序号格、新委托、档、原来的队尾委托 |
   | 部分成交 | 序号格、委托、档 |
   | 撤单 | 序号格、委托、档、前一笔、后一笔 |

   - **最容易缺失的是被撤的委托和它的前后两笔**：它们可能是很久以前挂的，早就不在缓存里。序号格和档一般更热，因为新序号挨着，交易集中在最优价附近。
   - **只记总量的版本省的就是前后那两笔**：这是 4.2 那个取舍在访存上的样子。

## 6. 怎么检查写对了 {#check}

1. **每一步之后都该成立的条件**
   - **档的总量等于队列里剩余量之和**。
   - **档空当且仅当位图那一位是 0**。
   - **连续竞价撮合完，买一低于卖一**。
   - **数量守恒**：一笔委托的原始量，等于成交量、撤掉的量和剩余量之和。

2. **两个版本互相比**
   - **做法**：随机生成新增和撤单，同时喂给第 3 节和第 5 节的版本，每一步比成交明细和全部价位。
   - **数据要偏向边界**：价位只有 1 档、正好 64 档、跨好几个 64 位整数的都要有，位图的错多半出在这里。
   - **先证明检查抓得到错**：故意改坏一行，看它会不会报。

3. **单元测试至少包括这些**
   - 一笔单吃掉多档，有剩余。
   - 部分成交以后再撤。
   - 撤队头、队中、队尾，以及一档里唯一的一笔。
   - 撤不存在的、已经成交完的委托号。
   - 买一那档撤空以后，买一跳到下一个非空档。

4. **用真实数据时和交易所快照比**：见 [A 股行情 5.2](/zh/ref/a-share-market/#book-check)。
