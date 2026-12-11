---
title: "高频系统的代码骨架：组件交换什么、怎么接、热循环长什么样"
description: "高频架构页讲一条行情经过哪几段，这页讲代码怎么写：组件之间交出去的是哪几种定长结构体，热路径上为什么是直接调用、队列只放在线程边界，一个热线程的主循环长什么样，热路径上为什么不分配内存，打点放在哪；最后标出订单簿项目和实习的行情接入各在这条链的哪一段。"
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

下面的代码是示意，没有编译，只用来说明结构。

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
    OrdStatus status;    // 已报、部分成交、全部成交、已撤、拒绝
    int64_t  fill_price;
    int64_t  fill_qty;
    int64_t  leaves_qty; // 还剩多少没成交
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
            if (!seq_.accept(ev)) continue;   // 重复的丢掉；缺口登记，见第 6 节
            book_.apply(ev);                  // 直接调用，不经过队列
        }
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

| 方向 | 放什么 | 用什么 |
|---|---|---|
| 热线程 → 落盘、多个监控读者 | 行情、订单事件 | SPMC 广播环（[#5](/zh/posts/spmc-shared-memory-broadcast-ring/)） |
| 热线程 → 日志线程 | 日志参数，格式化留给日志线程 | SPSC 队列（[#4](/zh/posts/lock-free-queue-logger-micro-batching/)） |
| 热线程 → 统计线程 | 打点记录 | SPSC 队列（[#20 1.5](/zh/posts/tsc-latency-measurement/#15-热路径打点先记-tick换算和输出交给别的线程)） |
| 控制台 → 热线程 | 启停、改参数、一键撤单 | SPSC 队列，热线程在两条行情之间 `try_pop` |

## 4. 热线程的主循环 {#hot-loop}

### 4.1 主循环：轮询行情、回报、指令、定时器 {#run-loop}

```cpp
void HotThread::run() {
    pin_to_isolated_core(cfg_.core);   // 绑一个隔离核，见 #1
    warmup();                          // 开盘前用假行情把整条路跑几遍，见 #14
    while (running_) {
        // 1. 行情：非阻塞地收，有多少处理多少
        while (const Packet* p = md_rx_.poll()) {
            decoder_.on_packet(*p, rdtsc());   // 解码 → 查序号 → 改订单簿 → 策略
        }
        // 2. 回报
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
- **下单网关不现拼报文。** 报文模板提前填好固定字段，热路径上只改几个字段（[高频架构 6.1](/zh/ref/hft-architecture/#md-vs-order)）。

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
