---
title: "高频系统的代码骨架：组件交换什么、怎么接、热循环长什么样"
description: "高频架构页讲一条行情经过哪几段，这页讲代码怎么写：组件之间交出去的是哪几种定长结构体，热路径上为什么是直接调用、队列只放在线程边界，一个热线程的主循环长什么样、为什么一轮行情要有上限，发现缺口时哪个线程做什么，回报怎么改订单状态和风控额度，热路径上为什么不分配内存，打点放在哪；最后标出订单簿项目和实习的行情接入各在这条链的哪一段。"
date: 2026-12-10
slug: "hft-skeleton"
chapter: "0"
categories: [Systems]
weight: 16
toc: true
mermaid: true
---

[高频架构页](/zh/ref/hft-architecture/)讲的是一条行情经过哪几段、每段多久。这页往下走一层，讲代码怎么写：组件之间交出去的是什么，怎么接起来，一个热线程的主循环长什么样，打点放在哪。最后标出订单簿项目和实习在这条链的哪一段。

> 代码骨架的本质：一个热线程从收包一路调用到发单，组件之间传的是定长结构体，队列只放在线程边界上。

下面的代码只用来说明结构，省掉了成员定义。[4.4](#exec-report) 的订单状态和额度那段逻辑最容易错，单独编译过，用打乱、重复的回报随机测过。

## 1. 整体：一个热线程，旁路出去，指令进来 {#overview}

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 18, "rankSpacing": 20, "padding": 6, "subGraphTitleMargin": {"top": 2, "bottom": 16}}, "themeVariables": {"fontSize": "13px"}}}%%
flowchart TB
  subgraph HOT[热线程：实线都是函数调用]
    MD[行情接收：收包、解码、查序号] --> BOOK[订单簿]
    BOOK --> STR[策略]
    STR --> RISK[事前风控]
    RISK --> OM[订单管理]
    OM --> GW[下单网关：发单、收回报]
    GW -. 回报 .-> OM
  end
  STR -. 写一条就走 .-> SIDE[旁路线程：日志、落盘、监控]
  CTRL[控制台：启停、改参数、一键撤单] -. 队列 .-> STR
```

- **实线都在同一个热线程里，是函数调用，不是队列。** 一条行情从收包到发单，一个函数接一个函数调下去，见[高频架构 3.1](/zh/ref/hft-architecture/#run-to-completion)。
- **虚线是跨线程的，走队列。** 往外的是日志、落盘、监控，热线程写一条就走；往里的是交易员的指令，热线程在两条行情之间顺手读一下。
- **回报也由这个热线程收。** 它一边轮询行情，一边轮询下单连接，收到回报就更新订单状态和持仓。

## 2. 组件之间交出去的是什么 {#messages}

### 2.1 四种结构体：行情、订单簿变化、报单、回报 {#structs}

```cpp
// 行情接收 → 订单簿：解码后的一条逐笔
struct MdEvent {
    uint64_t seq;        // 通道序号，查缺口用
    uint32_t channel;
    uint32_t sec;        // 证券下标：启动时把代码映射成 0..N-1
    uint64_t order_id;   // 交易所的委托编号，成交和撤单靠它找回原委托
    int64_t  price;      // 整数，单位是最小价位，不用 double
    int64_t  qty;
    Side     side;
    MdType   type;       // 新增委托 / 成交 / 撤单
    uint64_t exch_ts;    // 交易所时间
    uint64_t rx_tsc;     // 收到这个包时读的 TSC，打点用
};

// 订单簿 → 策略：只说哪里变了，盘口本身按引用读，不复制
struct BookUpdate {
    uint32_t sec;
    Side     side;
    int64_t  price;      // 变动的价位
    bool     top_changed;// 买一或卖一变了没有
};

// 策略 → 风控 → 订单管理 → 下单网关
struct OrderRequest {
    uint64_t cl_ord_id;  // 本地编号，订单管理分配
    uint32_t sec;
    Side     side;
    int64_t  price;
    int64_t  qty;
    ReqType  type;       // 新单 / 撤单
};

// 下单网关 → 订单管理：交易所或柜台的回报
struct ExecReport {
    uint64_t cl_ord_id;
    uint64_t exch_ord_id;
    OrdStatus status;    // 已报、部分成交、全部成交、已撤、撤单被拒、拒单
    int64_t  fill_price;
    int64_t  cum_qty;    // 到这条回报为止累计成交多少，去重靠它（4.4）
};
```

### 2.2 这几种结构体的共同点 {#struct-rules}

- **定长、没有指针、没有 `std::string`。** 能直接拷进队列、写进共享内存、落盘再读回来；字符串要在热路径之外先变成下标。
- **价格用整数。** 单位取最小价位，比较、相加都是整数运算，不会有浮点误差。
- **证券用下标，不用代码字符串。** 订单簿、持仓、风控额度都按下标放在数组里，查一次就是一次数组访问。
- **行情带着收包时间。** `rx_tsc` 一路跟着往下传，发单时减一下就是这一条的软件 tick-to-trade（第 5 节）。

## 3. 组件怎么接：热路径直接调用，队列只放在线程边界 {#wiring}

### 3.1 热路径上：编译期就定下调谁 {#direct-call}

```cpp
// 解码器在编译期就知道下游是哪个类型，调用能被内联
template <class Book>
class Decoder {
public:
    explicit Decoder(Book& book) : book_(book) {}

    void on_packet(const Packet& p, uint64_t rx_tsc) {
        for (const auto& raw : messages_in(p)) {
            MdEvent ev = decode(raw, rx_tsc);
            switch (seq_.check(ev.channel, ev.seq)) {
                case Seq::Dup: break;                        // 另一路已经给过，丢掉
                case Seq::Gap: on_gap(ev); break;            // 缺了，先存起来，见 3.3
                case Seq::Next: book_.apply(ev); break;      // 直接调用，不经过队列
            }
        }
        book_.flush(rx_tsc);   // 包里最后一只股票也叫一次策略，见 4.3
    }

private:
    Book& book_;
    SeqTracker seq_;
};
```

- **下游是模板参数，不是虚函数。** 一个进程接哪家交易所、跑哪个策略，上线前就定了，所以用模板或 CRTP，编译器能把整条链内联起来（[#8 1.3.1](/zh/posts/crtp-static-polymorphism/#131-静态接口替代热路径上的虚函数)）。
- **为什么不在组件之间放队列：** 每过一次队列就是一次跨核交接，几十纳秒，外加一份抖动；整条 tick-to-trade 才几微秒（[高频架构第 2 节](/zh/ref/hft-architecture/#numbers)）。
- **另一种做法：一个组件一个线程，中间用 SPSC 队列连。** 好处是组件好拆、好单测，坏处就是每一跳都要交接。教学代码和延迟要求不那么紧的系统常这么做；拼延迟的系统把关键路径合进一个线程。

### 3.2 线程边界上：队列 {#queues}

| 方向 | 放什么 | 用什么 | 满了怎么办 |
|---|---|---|---|
| 热线程 → 落盘、多个监控读者 | 行情、订单事件 | SPMC 广播环（[#5](/zh/posts/spmc-shared-memory-broadcast-ring/)） | 不存在满：写者一直往前写，被套圈的读者自己发现、自己补 |
| 热线程 → 日志线程 | 日志参数，格式化留给日志线程 | SPSC 队列（[#4](/zh/posts/lock-free-queue-logger-micro-batching/)） | 丢这一条，计数加一，事后能看出丢了多少 |
| 热线程 → 统计线程 | 打点记录 | SPSC 队列（[#20 1.5](/zh/posts/tsc-latency-measurement/#15-热路径打点先记-tick换算和输出交给别的线程)） | 丢，计数加一。满的时候往往正是最忙的时候，丢多了，算出来的尾延迟会偏低 |
| 控制台 → 热线程 | 启停、改参数、一键撤单 | SPSC 队列，热线程在两条行情之间 `try_pop` | 控制台那边等着重试。一键撤单绝不能丢 |

- **队列满了的处理，原则是热线程永远不等别人。** 往外的队列，热线程发现满了就丢或者覆盖，因为等一次旁路线程，延迟就没有上限了。往里的队列反过来，热线程是读的一方，满了由控制台等。
- **丢了必须能看见。** 每个会丢的队列都带一个丢弃计数，监控定时读。日志悄悄少几行，排查问题时会把人带偏。

### 3.3 发现缺口：哪个线程做什么 {#gap}

判断丢、重、乱只靠一个数：这个频道下一条要几号。规则见[行情接入 2.2](/zh/interview/market-access/#seq)，这里讲落到线程上谁做什么。

```cpp
enum class Seq : uint8_t { Next, Dup, Gap };

Seq SeqTracker::check(uint32_t channel, uint64_t seq) {
    uint64_t& next = next_[channel];
    if (seq == next) { ++next; return Seq::Next; }
    return seq < next ? Seq::Dup : Seq::Gap;
}
```

1. **先等另一路。** A、B 两路发的内容一样，A 路少了一个包，B 路的那份多半几微秒后就到。所以刚发现缺口时，热线程只把后面的消息存进缓存，不急着去要重传。
2. **等不到就把整个频道标成不可信。** 丢掉的那条是哪只股票的，没收到就不知道，所以不能只停一只。热线程通知策略撤掉这个频道里所有股票的挂单，停止报价。
3. **重传交给另一个线程。** 重传走 TCP，要连接、要等、可能限流，放在热线程里会卡住别的频道。补数据线程把要回来的消息放进 SPSC 队列。
4. **补回来的消息仍由热线程处理。** 它从队列里取出来，按序号先补缺的，再接上缓存里的，追上实时以后恢复报价。订单簿从头到尾只有一个线程写，所以不用加锁。

- **缓存要有上限。** 缺口长时间补不上，缓存会一直涨。超过上限就放弃这段，把频道从头重放，这期间保持停报。

## 4. 热线程的主循环 {#hot-loop}

### 4.1 主循环：轮询行情、回报、指令、定时器 {#run-loop}

```cpp
void HotThread::run() {
    pin_to_isolated_core(cfg_.core);   // 绑一个隔离核，见 #1
    warmup();                          // 开盘前用假行情把整条路跑几遍，见 #14
    while (running_) {
        // 1. 行情：非阻塞地收，一轮最多处理 kMaxBurst 个包
        for (int i = 0; i < kMaxBurst; ++i) {
            const Packet* p = md_rx_.poll();
            if (!p) break;
            decoder_.on_packet(*p, rdtsc());   // 解码 → 查序号 → 改订单簿 → 策略
        }
        // 2. 回报：一定要全部处理完，策略才知道自己现在的持仓
        while (const ExecReport* r = order_rx_.poll()) {
            om_.on_exec_report(*r);            // 改订单状态和持仓，再通知策略
        }
        // 3. 控制指令
        while (auto cmd = ctrl_q_.try_pop()) {
            apply(*cmd);
        }
        // 4. 定时器：超时撤单、心跳
        timers_.poll(rdtsc());
    }
}
```

- **不睡眠，一直轮询。** 睡下去再被唤醒要几微秒，比整条 tick-to-trade 还长（[#1](/zh/posts/cpu-affinity-core-isolation-numa/)）。
- **收包是非阻塞的。** 内核旁路时是轮询网卡的收包队列；走内核时是非阻塞的 `recv` 或 `recvmmsg`。
- **只有一个线程，所以轮到谁要自己排。** 处理行情的时候，没人收回报，也没人看指令。四件事的顺序和每件一次做多少，决定了另外三件最多等多久。

**四件事各自一次做多少：**

| 事情 | 一轮做多少 | 为什么 |
|---|---|---|
| 行情 | 最多 `kMaxBurst` 个包 | 数量由市场定，开盘时可能一直收不完，必须有上限 |
| 回报 | 全部 | 数量由自己定，发了多少单就有多少回报，不会没完没了。处理下一批行情之前，持仓必须是最新的 |
| 控制指令 | 全部 | 人点出来的，一天没几条 |
| 定时器 | 到期的 | 平时只比较一次最近的到期时间 |

**行情不设上限会怎样：**

1. 开盘那几秒，包来得比处理得快，`while (poll())` 一直出不来。
2. 这期间自己的买单已经成交了，回报躺在队列里没人收。策略还按旧的持仓报价，该对冲的没对冲，该撤的没撤。
3. 一键撤单和超时撤单也轮不上，最需要停下来的时候停不下来。

**`kMaxBurst` 是上限，不是凑够才走。** 队列里只有 1 个包，处理完这 1 个，下一次 `poll()` 返回空，立刻去看回报。平时几乎都是这样，所以这个数只在积压时起作用。

**那为什么不干脆每次只收一个：** 每转一圈，都要把回报、指令、定时器各看一次，多半是空的。这一圈空查的代价，看回报从哪收：

- **内核旁路**：回报队列在用户态内存里，看一眼就是读一次内存，多半命中缓存，三样加起来几十 ns。
- **走内核**：看一眼回报就是一次非阻塞的 `recv`，没有数据也要进出一次内核，一两百到几百 ns。

算一个例子。队列里已经积压 20 个包，每个处理 0.5 µs，刚开始处理第 1 个时来了一条成交回报。空查一圈，旁路按 30 ns、走内核按 300 ns 算，都是假设的数：

| `kMaxBurst` | 回报等多久 | 20 个包处理完：内核旁路 | 20 个包处理完：走内核 |
|---|---|---|---|
| 1 | 0.5 µs | 10.6 µs | 15.7 µs |
| 5 | 2.5 µs | 10.1 µs | 10.9 µs |
| 20 | 10 µs | 10.0 µs | 10.0 µs |
| 不设上限 | 一直等到队列收空 | 10.0 µs | 10.0 µs |

- **从 1 到 5，空查的代价就去掉了大半。** 再往 20 加，行情只快一点点，回报却要多等 7.5 µs，不划算。
- **内核旁路时取 1 也行。** 只慢约 6%，换来回报最多等一个包。走内核时取 1 就不行，慢了一半多。

**所以这个数从两头夹：**

1. **上界看回报最多能等多久。** 最多等 10 µs，一个包 0.5 µs，上界是 10 ÷ 0.5 = 20。
2. **下界看空查占多少。** 想让空查不超过处理时间的 5%，走内核时是 300 ÷ (500 × 5%) = 12，旁路时是 30 ÷ 25，取 2。
3. **在范围里取靠小的那头。** 走内核取 12 左右，旁路取 2 到几个。不用把 10 µs 的预算用满。处理一个包多久、空查一圈多久，都要在自己机器上实测。

- **它解决不了处理不过来。** 如果每个包的处理时间一直比到达间隔长，取多少都会越积越多，要靠减少每条的活，或者再分出线程（[高频架构 3.4](/zh/ref/hft-architecture/#burst)）。

### 4.2 一条行情触发一笔报单：策略 → 风控 → 订单管理 → 下单网关 {#tick-to-order}

```cpp
void Strategy::on_book(const Book& book, const BookUpdate& u, uint64_t rx_tsc) {
    auto intent = decide(book, u);              // 挂单、撤单、吃单，或者什么都不做
    if (!intent) return;

    OrderRequest& req = om_.create(*intent);    // 从对象池取，分配本地编号，状态“待发”
    if (!risk_.check(req)) {                    // 单笔数量、价格偏离、持仓和资金上限、自成交
        om_.reject(req);
        return;
    }
    gw_.send(req);                              // 报文模板提前填好，这里只改价格、数量、编号
    om_.mark_sent(req);
    lat_.record(rx_tsc, rdtsc());               // 这一条的软件 tick-to-trade，写进打点队列
}
```

- **风控在发单前同步检查。** 全在内存里查表；检查不过就不发，订单管理把这笔记成拒绝。
- **持仓检查要把在途单也算进去，见 [4.4](#exec-report)。**
- **下单网关不现拼报文。** 报文模板提前填好固定字段，热路径上只改几个字段（[高频架构 6.1](/zh/ref/hft-architecture/#md-vs-order)）。

### 4.3 什么时候叫策略：先查盘口，换股票就叫 {#when-to-call}

订单簿每处理一条消息就变一次。问题是：变一次就叫一次策略，还是攒一会儿再叫？

**交易所里的一个动作，行情里可能是好几条消息。** 用[订单簿设计](/zh/posts/order-book-design/)开头那本订单簿举例：买一 10.00 元有 1000 股，卖一 10.01 元有 800 股，排在队头的是 103 号，300 股。现在来了 109 号，限价 10.02 元买 300 股，立刻和 103 号全部成交。

在交易所里这是一步完成的。深圳的行情却分两条发：先发 109 号的委托，再发它和 103 号的成交。本地订单簿照着一条条改，就会经过一个中间状态：

| 本地处理到哪 | 买一 | 卖一 | 交易所里有过这个盘口吗 |
|---|---|---|---|
| 109 号来之前 | 10.00，1000 股 | 10.01，800 股 | 有 |
| 处理完“109 号委托” | **10.02，300 股** | 10.01，800 股 | **没有** |
| 处理完“109 号和 103 号成交” | 10.00，1000 股 | 10.01，500 股 | 有 |

**中间那行不能给策略看。** 买一 10.02 比卖一 10.01 还高，策略会以为有人愿意用更高的价格买，可能照着这个假盘口去下单。每条消息叫一次策略，就一定会碰到它。

**挡住它只要查一次：买一不低于卖一，就先不叫。** 这说明后面还有成交没处理到。一笔大的限价单连吃好几档时也一样，没成交完之前，它的价格一直不低于卖一，所以每一步都会被挡住，直到最后一条成交处理完。这次检查只比较两个数，几乎不花时间。

**成交落在下一个包里，也是靠它挡住。** 这时要等下一个包，但只有这只股票等，别的股票不受影响。

**剩下的问题是多久叫一次。** 假设一个包里有 30 条消息，第 1 条是股票 A 的，后面 29 条都是股票 B 的普通挂单。再假设改一次订单簿 50 纳秒，算一次策略 200 纳秒：

| 什么时候叫 | A 算完 | B 第一次算完 | B 按最新盘口算完 | 策略算了几次 |
|---|---|---|---|---|
| 整个包处理完 | 1700 ns | 1900 ns | 1900 ns | 2 |
| 每条消息 | **250 ns** | **500 ns** | 7500 ns | 30 |
| 下一条换了股票 | **250 ns** | 1900 ns | **1900 ns** | 2 |

- **等整个包：A 白等了。** A 的盘口早就改好了，却要等 B 的 29 条处理完，多花 1450 纳秒。
- **每条都叫：第一次反应最快，但后面会排队。** 策略每算一次，后面的消息就晚 200 纳秒。B 的最新盘口要到 7500 纳秒才算完。
- **换股票就叫：A 不用等，B 也不重复算。** 下一条是别的股票，说明这只股票暂时没有新消息了，马上叫。

**没有特别要求时，用“换股票就叫”，再加上面那次检查。**

```cpp
// 每条消息：换股票了，先替上一只叫策略，再改这一只的订单簿
void apply(const MdEvent& ev) {
    if (cur_ != kNone && cur_ != ev.sec) notify(cur_, ev.rx_tsc);
    books_[ev.sec].apply(ev);
    cur_ = ev.sec;
}

// 包尾：最后一只股票也叫一次
void flush(uint64_t rx_tsc) {
    if (cur_ != kNone) notify(cur_, rx_tsc);
    cur_ = kNone;
}

void notify(uint32_t sec, uint64_t rx_tsc) {
    const Book& b = books_[sec];
    if (b.crossed()) return;    // 买一不低于卖一，等后面的成交；有一边没挂单时不算
    strategy_.on_book(b, update_of(sec), rx_tsc);
}
```

**什么时候该每条都叫：**

- **策略算得很快，又要抢第一条消息。** 这时重复算的代价小，照样要做上面那次检查。
- **策略自己能推出成交结果。** 看到 109 号限价 10.02 元，又知道卖一 10.01 元排着 800 股，不等成交消息也能算出它会吃掉 300 股。这样最快，代价是策略里要多写一份撮合逻辑，等真正的成交到了还要核对，不能重复扣。

**不管哪种叫法，订单簿都要一条不落地改。** 能省的只有策略的计算，漏改一条，后面就全错了。

**两个例外：**

- **集合竞价期间不做这个检查。** 这时只收单、不成交，买一高于卖一是正常的。
- **上海查不出来。** 它先发成交，没成交完的剩余量才作为委托发出来，主动方不会先进盘口，所以买一不会高于卖一（[A 股行情 5.1](/zh/ref/a-share-market/#book-rules)）。一笔大单吃到一半时，盘口看起来是正常的。“换股票就叫”能把同一个包里连着的几条成交并成一次，分到两个包里时仍然会看到吃到一半的盘口。

### 4.4 收到回报：订单状态、持仓和额度一起改 {#exec-report}

一笔单发出去以后，状态不是由自己决定的，是跟着回报走的：

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 26, "rankSpacing": 34, "padding": 6}, "themeVariables": {"fontSize": "13px"}}}%%
flowchart LR
  P[已发出] -->|已报| L[挂单中]
  P -->|拒单| R[已拒绝]
  L -->|全部成交| F[全部成交]
  L -->|发出撤单| C[撤单中]
  C -->|撤单被拒| L
  C -->|已撤| X[已撤]
  C -->|撤单到达前先成交了| F
```

```cpp
enum class OrdState : uint8_t { PendingNew, Live, PendingCancel, Filled, Canceled, Rejected };
inline bool is_final(OrdState s) { return s >= OrdState::Filled; }

struct LiveOrder {
    uint32_t sec;
    Side     side;
    int64_t  qty;
    int64_t  filled   = 0;   // 已经记进持仓的成交量
    int64_t  reserved = 0;   // 还占着风控额度的量
    OrdState state    = OrdState::PendingNew;
};

// 每只股票一份。buy_open、sell_open 是发出去还没了结的量
struct Exposure { int64_t pos = 0, buy_open = 0, sell_open = 0; };

// 发单前：按“在途单全部成交”算最坏的持仓
bool check_position(const Exposure& e, Side side, int64_t qty, int64_t limit) {
    if (side == Side::Buy) return e.pos + e.buy_open + qty <= limit;
    return e.pos - e.sell_open - qty >= -limit;
}

void reserve(LiveOrder& o, Exposure& e) {
    o.reserved = o.qty;
    (o.side == Side::Buy ? e.buy_open : e.sell_open) += o.qty;
}

void release(LiveOrder& o, Exposure& e, int64_t qty) {
    qty = std::min(qty, o.reserved);
    o.reserved -= qty;
    (o.side == Side::Buy ? e.buy_open : e.sell_open) -= qty;
}

void on_exec_report(LiveOrder& o, Exposure& e, const ExecReport& r) {
    // 1. 先记成交。用累计成交量算差，重复的、晚到的回报算出来不大于 0
    int64_t newly = r.cum_qty - o.filled;
    if (newly > 0) {
        o.filled = r.cum_qty;
        e.pos += (o.side == Side::Buy ? newly : -newly);
        release(o, e, newly);
    }
    // 2. 再改状态。已经了结的不再往回改
    if (is_final(o.state)) return;
    switch (r.status) {
        case OrdStatus::Accepted:                     // 撤单已经发出去的，保持“撤单中”
            if (o.state == OrdState::PendingNew) o.state = OrdState::Live;
            break;
        case OrdStatus::PartFilled:
            if (o.state == OrdState::PendingNew) o.state = OrdState::Live;
            break;
        case OrdStatus::CancelRejected:               // 撤单被拒：单子还在
            if (o.state == OrdState::PendingCancel) o.state = OrdState::Live;
            break;
        case OrdStatus::Filled:   o.state = OrdState::Filled;   break;
        case OrdStatus::Canceled: o.state = OrdState::Canceled; break;
        case OrdStatus::Rejected: o.state = OrdState::Rejected; break;
    }
    // 3. 了结了，把没成交的那部分额度还回去
    if (is_final(o.state)) release(o, e, o.reserved);
}
```

1. **撤单发出去不等于撤掉了。** 撤单在路上时，这笔单照样可能成交。所以“撤单中”仍然要能接收成交，持仓照改，额度要等到“已撤”回来才能全部放掉。
2. **成交量用累计值算差，不用单次成交量累加。** 断线重连后柜台常把回报重发一遍，两条回报也可能先后颠倒。用 `cum_qty` 减去已经记过的量，重复的算出来是 0，晚到的算出来是负数，都自动跳过。
3. **先记成交，再看状态。** “已撤”先到、最后一笔成交后到的情况是有的。如果一看到单子已了结就直接返回，这笔成交就漏了，持仓从此对不上。
4. **额度按最坏情况占。** 例子：持仓上限 1000 股，现在持仓 0，已经挂出去一笔 1000 股的买单。只看持仓，还能再买 1000；算上在途单，一股都不能再买。发单时占住，成交的部分转成持仓，没成交的部分等了结时还回去。
   - **A 股卖出还要看可卖数量**：当天买的不能卖，可卖量是昨天的持仓减去今天已卖的，再减去在途的卖单。
5. **柜台一直不回怎么办。** 发出去很久没有任何回报，不能当成没发。定时器发现超时就去查单，查清楚之前额度一直占着，宁可少下单，不能重复下单。

- **自成交也在发单前查。** 自己在 10.00 挂着买单，又要发一笔 10.00 的卖单，两笔会互相成交，交易所会当成异常交易来查。做法是按股票记下自己买单的最高价和卖单的最低价，新单价格够得着就先撤旧单，或者不发。

## 5. 内存：热路径上不分配 {#memory}

- **订单、在途单从对象池取。** 启动时一次分配好，热路径上只是从空闲链表拿一个、还一个（[#3](/zh/posts/hot-path-memory-allocators/#pool)）。
- **订单簿的价位和委托节点也预分配。** 委托按编号放进数组或预先开好的哈希表，价位按价格算下标；怎么选见[订单簿设计](/zh/posts/order-book-design/#choices)。
- **证券、账户全用下标。** 启动时把代码映射成 0..N-1，之后不再查字符串。
- **内存页启动时就碰一遍。** 不然第一次写到某一页时会缺页，那一条行情就慢几微秒（[#14](/zh/posts/prefetch-warmup-double-buffer/)）。

## 6. 打点放在哪 {#measure}

| 打点位置 | 读什么 | 量到的是 |
|---|---|---|
| 收到包（`rx_tsc`） | TSC | 软件段的起点 |
| 解码完、改完订单簿、策略决定完 | TSC | 组件内每一段各花多少 |
| 发单前 | TSC | 和 `rx_tsc` 相减，是软件 tick-to-trade |
| 网卡收包、发包 | 网卡硬件时间戳 | 加上网卡和内核那两段，是线上的 tick-to-trade |

- **热线程只记原始 tick，写进队列就走。** 换算成纳秒、算分位数交给统计线程（[#20 1.5](/zh/posts/tsc-latency-measurement/#15-热路径打点先记-tick换算和输出交给别的线程)）。
- **单线程跑到底时，组件之间没有排队。** 所以这里只有组件内的函数打点；组件各占一个线程时，还要在每个线程边界打点，才能拆出排队时间（[#21 1.3](/zh/posts/trading-system-latency-metrics/#13-在哪打点组件内看函数组件间看排队)）。
- **软件打点量不到网卡和内核那两段。** 要用网卡的硬件时间戳，或在交换机上镜像抓包（[#21 1.5](/zh/posts/trading-system-latency-metrics/#15-测量手段汇总哪一段用什么量)）。

## 7. 订单簿项目和实习各在哪一段 {#where}

| 一段 | 订单簿项目 | 实习的行情接入 |
|---|---|---|
| 收包、解码 | 做：组播收深交所格式的包，按规范解码 | 厂商 SDK 做，我拿到的是 SDK 回调出来的结构体 |
| 查序号、补数据 | 做：发现缺口，向重传端口要回缺的那段 | 厂商 SDK 做，断点续传也是 SDK 的功能 |
| 订单簿 | 做：逐笔重建，和快照十档对拍 | 不做 |
| 交给下游 | 给策略留回调接口，不做策略 | 转成统一结构，写进 SPMC 广播环，交给落盘线程 |
| 策略、风控、订单管理、下单网关 | 不做 | 不做 |

- **订单簿项目做的是图里“行情接收 + 订单簿”这两块。** 交给下游的回调照 WonderTrader `IParserSpi` 的分法，分快照、逐笔委托、逐笔成交三种（[高频架构 1.4](/zh/ref/hft-architecture/#wondertrader)）。
- **实习是在 SDK 回调之后接手。** SDK 替我做了收包、解码、查序号、补数据；我做的是回调里转结构、写广播环、交给落盘线程。程序只落盘、不交易，相当于图里通往落盘的那条旁路。
- **被问到“你做过高频吗”时这样分开说：** 实习做的是中低频平台的行情接入，接在厂商 SDK 后面；订单簿项目补的是 SDK 内部那段和订单簿。
