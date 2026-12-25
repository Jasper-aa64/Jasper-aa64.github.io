---
title: "IV. CV map"
date: 2026-11-18T00:00:00+08:00
slug: "cv-map"
description: "简历的专业技能、实习经历、项目 1、项目 2 四块原文，每一句都能点：点进去是这一句的讲法、背后的知识点，或者能跑的完整代码。"
weight: -2
toc: true
---

这一页是简历原文，留有**专业技能、实习经历、项目 1、项目 2**，以及待收尾定稿的**项目 3（草案）**，**每一句都能点**：

- **技能行**：每个词点进去是讲它的博客；行末的“问答”是这一行最可能被问的题（[技能行](/zh/interview/cv-skills-review/)）。
- **实习、项目**：每一句点进去是这一句的讲法；行末的“代码”是能跑的完整代码，没有“代码”的那几句是做法和数字，点进去看怎么讲。

## 1. 专业技能 {#skills}

**C++**：熟练掌握 C++，熟悉 [STL](/zh/ref/stl-containers/)、[智能指针](/zh/ref/smart-pointers/)、[模板](/zh/ref/templates/)、[RAII](/zh/ref/special-members-raii/#4-raii把释放写进析构函数) 与[移动语义](/zh/ref/move-semantics/)，熟悉 [CRTP 静态多态](/zh/posts/crtp-static-polymorphism/)。　→ [问答](/zh/interview/cv-skills-review/#cpp)

**体系结构**：熟悉计算机体系结构对延迟的影响：[缓存层次与 CPU cache line](/zh/ref/cpu-memory/#map)、[MESI 缓存一致性](/zh/posts/low-latency-mesi-cache-coherence/)、[store buffer](/zh/posts/memory-ordering-false-sharing-dependency-chains/#store-buffer)、[乱序执行（ROB）](/zh/posts/low-latency-memory-latency-bandwidth/#132-rob-与指令窗口乱序执行能往后看多远)、[内存延迟与带宽](/zh/posts/low-latency-memory-latency-bandwidth/#1-两个量延迟与带宽)、[内存级并行（LFB）](/zh/ref/cpu-memory/#in-flight)、[分支预测](/zh/posts/branch-prediction-branch-optimization/#1-分支预测器cpu-为什么要猜猜错多贵)、[TLB 与大页](/zh/posts/low-latency-memory-latency-bandwidth/#32-tlb-与大页地址翻译这一步)、[NUMA 访存](/zh/posts/cpu-affinity-core-isolation-numa/#numa)。　→ [问答](/zh/interview/cv-skills-review/#cpu)

**低延迟优化**：熟悉[缓存友好的数据布局与算法](/zh/posts/alignment-layout-cache-dram-geometry/#2-布局一次访问碰几条缓存行)、[伪共享规避](/zh/posts/memory-ordering-false-sharing-dependency-chains/#false-sharing)、高性能组件（[无锁队列](/zh/posts/lock-free-queue-logger-micro-batching/#spsc)、[对象池](/zh/posts/hot-path-memory-allocators/#pool)、[arena 内存分配器](/zh/posts/hot-path-memory-allocators/#arena)）、[缓存预取与预热](/zh/posts/prefetch-warmup-double-buffer/)、[SIMD 指令向量化](/zh/posts/simd-vectorization-intrinsics/)、[分支优化](/zh/posts/branch-prediction-branch-optimization/#2-消除分支把猜往哪走换成按条件选)、[循环优化与指令级并行](/zh/posts/loop-optimization/)、[强度削弱与定点数运算](/zh/posts/strength-reduction-arithmetic/)。　→ [问答](/zh/interview/cv-skills-review/#optimization)

**Linux 调优**：熟悉 [CPU 绑核与核心隔离](/zh/posts/cpu-affinity-core-isolation-numa/#1-绑核与隔离让这个核上只跑你的线程)、[NUMA 亲和性](/zh/posts/cpu-affinity-core-isolation-numa/#numa)、[中断亲和](/zh/posts/cpu-affinity-core-isolation-numa/#irq-affinity)、[实时调度策略与优先级](/zh/posts/scheduling-priority-inversion-kernel-tuning/#sched-classes)、[大页内存](/zh/posts/scheduling-priority-inversion-kernel-tuning/#47-应用层内存锁定与绑核)。　→ [问答](/zh/interview/cv-skills-review/#linux-tuning)

**并发编程**：熟悉[多线程](/zh/ref/thread-sync/)与 [lock-free 无锁编程](/zh/posts/lock-free-queue-logger-micro-batching/)，掌握 [std::atomic 与内存序](/zh/posts/memory-ordering-false-sharing-dependency-chains/#release-acquire)、[互斥锁、条件变量](/zh/ref/thread-sync/#2-互斥锁同一时刻只放一个线程进去)、[线程池](/zh/ref/thread-pool-future/#3-线程池)；理解 [lock-free / wait-free 的进度保证](/zh/posts/wait-free-sticky-counter/#11-进度保证锁lock-freewait-free-差在哪)，熟悉 [SPSC 无锁队列](/zh/posts/lock-free-queue-logger-micro-batching/#spsc)、[SPMC 广播队列](/zh/interview/md-feed-spmc/#ring)、[自旋锁（TTAS、票据锁、MCS）](/zh/posts/spinlock-implementation/#1-自旋锁怎么写从-cas-循环到-ttas-和-pause)、[共享内存通信](/zh/ref/ipc/#3-共用物理页共享内存)与 [micro-batching](/zh/posts/lock-free-queue-logger-micro-batching/#micro-batching)。　→ [问答](/zh/interview/cv-skills-review/#concurrency)

**系统编程**：熟悉 Linux 系统编程（[进程与 IPC](/zh/ref/ipc/)、[epoll](/zh/ref/epoll-internals/)、[mmap](/zh/interview/md-feed-spmc/#shm)、[虚拟内存与缺页](/zh/ref/new-malloc-page-fault/#4-第一次写缺页才拿到物理页)）；了解 [TCP/IP](/zh/ref/tcp-states/)、[HTTP](/zh/ref/http-basics/)、[WebSocket](/zh/interview/cv-projects/#av-wss)。　→ [问答](/zh/interview/cv-skills-review/#system)

**性能分析**：熟练使用 [perf](/zh/posts/low-latency-perf-profiling/)、[Valgrind](/zh/posts/low-latency-valgrind/)、火焰图做性能剖析与[汇编级分析](/zh/interview/cv-skill/#triage-perf-three)；掌握[基于 TSC 的延迟测量](/zh/posts/tsc-latency-measurement/)与[分位数统计](/zh/posts/trading-system-latency-metrics/#12-统计指标看分布不看平均)；使用 [ASan/UBSan](/zh/ref/sanitizers/)、GTest 保障正确性；熟悉 CMake、vcpkg、Git。　→ [问答](/zh/interview/cv-skills-review/#tools)

**AI Native**：深度使用 Claude Code、Codex 等 AI 编程工具[完成工程开发与性能优化](/zh/interview/cv-skill/#skill-why)，能[编写 Agent skill 约束 Agent 的工作流程](/zh/interview/cv-skill/#skill-what)；具备 MCP Server 框架完整落地经验，了解大模型底层原理、RAG。

> **没有链接的词，本站还没有单独讲**：火焰图、GTest、CMake、vcpkg、Git、MCP Server、RAG。被问到按做过的事答。

### 1.1 AI Native：用 AI 写代码的流程 {#ai-flow}

| 步 | 做什么 | 我在这一步负责的 |
| --- | --- | --- |
| 1. AI 写第一版 | 我先说清楚需求和边界，让 AI 写一版 | 需求和边界 |
| 2. 审查和追问 | 逐段读它的代码，问它这里在做什么、为什么这样设计、换一种写法会怎样 | 弄懂每一行 |
| 3. 质疑和讨论 | 对看着不对、不必要或有隐患的地方提出来，和它讨论，定下改不改 | 判断 |
| 4. 测试保证正确 | 新测试先在改之前的代码上跑，必须失败，说明它测得到这个问题；再在改好的代码上跑，必须通过。涉及并发的再开 TSan 跑一遍 | 验收标准 |
| 5. 性能优化 | 有性能需求时，再按性能优化的流程和 AI 一起做 | 判据和停止条件 |

性能优化那步被追问再展开：[项目 1 的分诊、剖析和验证](#project)。每一步的例子见 [AI coding 第 2 节](/zh/interview/ai-coding/#examples)。

## 2. 实习经历 {#internship}

在 Linux 上开发和优化量化交易的低延迟 C++ 系统，负责[行情接入](/zh/interview/md-feed-spmc/#md-feed)与[因子开发](/zh/interview/cv-factor/#factor-dev)，并优化[行情链路](/zh/interview/md-feed-spmc/#md-opt)、[因子计算](/zh/interview/cv-factor/#factor-opt)与[因子回测](/zh/interview/backtest-framework/#opt)的性能。

### 2.1 行情接入 {#md-feed}

[对接两家厂商的 Level-2 行情 SDK（快照、逐笔委托、逐笔成交），在 SDK 回调中转换为统一结构落盘](/zh/interview/md-feed-spmc/#usage)，[回调线程经 SPMC 广播队列向落盘线程交付数据](/zh/interview/md-feed-spmc/#ring)；[基于真实行情校验价格、委托类型、成交金额等字段](/zh/interview/md-feed-spmc/#md-verify)，[经整日 4.5 亿条行情回放验证](/zh/interview/md-feed-spmc/#md-replay)。

> **实习在行情这里做了什么**： {{< star-link anchor="ring-star" >}}
>
> - 对接一家数据商、一家券商的 Level-2 行情 SDK，收快照、逐笔委托、逐笔成交。
> - SDK 回调里转成统一结构，经 SPMC 广播环交给落盘进程。
> - 用真实行情核字段，整日 4.5 亿条回放验证。
> - 没有接过券商柜台。
>
> **被追问细节时的名字和分工**：
>
> - 沪深 A 股 Level-2，收快照、逐笔委托、逐笔成交，不自己收包，SDK 收包解码后回调。接过两家：
>   - 券商国泰海通的 Sipuix：替换原来的恒生 NSQ，写了解析器 ParserSipuix；只在模拟 SDK 上测过，没接真实行情。
>   - 数据商宏汇的 TDF（入口 `TDF_OpenExt`）：写了解析器 PsiParserTdf，配置 `tdparsers.yaml` 里用 `module` 选用哪家。
> - 回调里转成统一结构（华鑫结构），经 SPMC 广播环交给落盘进程。
> - 真实行情只在宏汇上跑过：
>   - 核字段：价格倍数、深圳委托类别、上海成交金额。
>   - 整日约 4.5 亿条回放，内存稳定。
>
> 收包、解码、补缺这些 SDK 前面的环节也了解过：[每一站收消息、解码、按序号排好、转成自己的结构、分发出去](/zh/interview/market-access/#hop)、[按序号补缺](/zh/interview/market-access/#seq)；委托那条线到[交易网关](/zh/interview/market-access/#trade-gateway)。
>
> → 在整条链路里的位置：[速览 2.3](/zh/interview/market-access/#sdk)；代码：[SPMC 专页 3.1](/zh/interview/md-feed-spmc/#hw-md-feed)

**被追问：沪深字段的差异是怎么发现的**

> 核字段的本质：模拟数据是按自己的理解编的，只能证明代码符合我的理解，证明不了我的理解符合真实行情。

1. **沪深逐笔有什么不同**
   - **深圳**：委托一路、成交一路，各自编号；撤单放在成交那一路，价格是 0。
   - **上海**：委托、撤单、成交都在同一路里，按统一的业务序号排先后。
   - **细节**：[SPMC 专页 1.6.1](/zh/interview/md-feed-spmc/#md-fields)、[A 股市场](/zh/ref/a-share-market/)。
2. **这些问题是怎么发现的**
   - **靠真实行情**：深圳委托类别有哪些取值、上海撤单的买卖方向有两种写法、上海成交金额被截掉了角分，这些模拟数据都测不出来，因为模拟数据是照我的理解编的，跑多少遍都会通过。
   - **真实行情怎么用，有两种办法**：
     - **统计每个字段实际出现过哪些值**：深圳委托类别一整天只出现 0、1、U 三种，才对上限价、市价、本方最优。
     - **拿两个本该相等的量对比**：成交金额应该等于价×量。上海约 7% 的成交少了不到 1 元，少的全是量不是 100 整数倍的单子，原来厂商给的是整数元，把角分截掉了。
   - **细节**：[SPMC 专页 1.6.1](/zh/interview/md-feed-spmc/#md-fields)。

### 2.2 行情优化 {#md-opt}

[基于原有环形队列的代码，重构为 SPMC 广播环（每格带序号、读位置由各读者私有、写序号独占一条缓存行），同时消除原先读写下标的伪共享问题](/zh/interview/md-feed-spmc/#false-sharing)；[启动时预触队列内存页，消除回调线程首轮缺页](/zh/interview/md-feed-spmc/#prefault)；[小结构清零改为定长 SSE2 存储，避开 `rep stos` 的启动开销](/zh/interview/md-feed-spmc/#zero)；[回调自行读时钟，去掉对共享时间字段的跨核读取](/zh/interview/md-feed-spmc/#clock)；[市场开关在初始化时算好，证券代码只拷贝一次](/zh/interview/md-feed-spmc/#market-flags)。[经以上优化，回调单包处理耗时中位数降低 38.6%、P99 降低 78.4%](/zh/interview/md-feed-spmc/#opt-measure)

→ 代码：[伪共享改之前 / 改之后](/zh/interview/md-feed-spmc/#false-sharing)、[预触](/zh/interview/md-feed-spmc/#prefault)、[清零](/zh/interview/md-feed-spmc/#zero)、[读时钟](/zh/interview/md-feed-spmc/#clock)、[市场开关和代码](/zh/interview/md-feed-spmc/#market-flags)；完整程序 [SPMC 专页 3.2](/zh/interview/md-feed-spmc/#hw-md-opt) {{< star-link anchor="cb-star" >}}

### 2.3 因子开发 {#factor-dev}

[将研究侧的因子落地为 C++ 逐 tick 增量实现（on_tick）](/zh/interview/cv-factor/#factor-ontick)，[与研究原型逐值对拍，保证研究与生产结果一致](/zh/interview/cv-factor/#factor-diff)。

→ 实习迁的因子：[加权买卖价差率突变](/zh/interview/cv-factor/#factor-spread)；代码：[增量滚动标准差](/zh/interview/cv-factor/#factor-ontick)；完整程序 [因子专页 4.1](/zh/interview/cv-factor/#hw-factor-dev)（增量算法、按 key 对拍、边界单元测试） {{< star-link anchor="factor-star" >}}

### 2.4 因子计算优化 {#factor-opt}

针对逐 tick 调用的 CPU 密集计算路径做日常调优：[多个因子共用的中间量每条行情只算一次](/zh/interview/cv-factor/#opt-shared)；[滚动窗口统计由每次重算改为增量更新](/zh/interview/cv-factor/#opt-rolling)；[用下标计算或哈希替代线性查找](/zh/interview/cv-factor/#opt-index)；[将依赖数据的分支改为无分支写法](/zh/interview/cv-factor/#opt-branchless)；[精简行情数据布局](/zh/interview/cv-factor/#opt-layout)；[拆分串行累加的依赖链](/zh/interview/cv-factor/#opt-dep-chain)；用 [CRTP](/zh/posts/crtp-static-polymorphism/) [替代虚函数调用，消除间接跳转并让编译器能够内联](/zh/interview/cv-factor/#opt-crtp)；[消除热循环里的内存分配与拷贝](/zh/interview/cv-factor/#opt-alloc)。

→ 代码：每一类的改之前 / 改之后都在点进去的那一节；完整程序 [因子专页 4.2](/zh/interview/cv-factor/#hw-factor-opt)（每一类都比对输出） {{< star-link anchor="factor-opt-star" >}}

### 2.5 因子回测框架 {#backtest-flow}

[回测框架按交易日回放历史行情](/zh/interview/backtest-framework/#steps)。[为其性能优化搭建验证流程](/zh/interview/backtest-framework/#backtest-flow)：[改动后先确认输出与原版一致](/zh/interview/backtest-framework/#flow-output)，[再与原版交替运行多轮对比耗时，提速超出程序自身的运行波动才保留](/zh/interview/backtest-framework/#flow-paired)。

→ 代码：[框架一天 4 步](/zh/interview/backtest-framework/#steps)、[装载](/zh/interview/backtest-framework/#load)、[回放和写结果](/zh/interview/backtest-framework/#replay)、[框架完整程序](/zh/interview/backtest-framework/#full)；验证流程 [回测专页第 4 节](/zh/interview/backtest-framework/#backtest-flow) {{< star-link anchor="backtest-flow-star" >}}

### 2.6 因子回测优化 {#backtest-opt}

[去掉每个交易日重复执行的初始化，运行耗时降低约 22%](/zh/interview/backtest-framework/#opt-init)；[再用 perf 剖析定位到行情装载的开销](/zh/interview/backtest-framework/#opt-load)：[每个交易日为每只股票按固定 6000 条预分配行情数组，一天约 17.5 GB，时间大量耗在缺页与内存分配上](/zh/interview/backtest-framework/#opt-load)；[改为按实际条数分配、行情结构体精简一半以上、bar 时间轴与字符串改为共享，行情记录用 arena 统一分配、跨交易日复用](/zh/interview/backtest-framework/#opt-load)，[耗时在此基础上再降约 44%](/zh/interview/backtest-framework/#opt-load)。

→ 代码：[改之前的定长数组](/zh/interview/backtest-framework/#load)、[改之后的 `Tick`、`StockDay`、`Arena`](/zh/interview/backtest-framework/#data)；完整程序 [回测专页 7.1](/zh/interview/backtest-framework/#hw-backtest-opt) {{< star-link anchor="backtest-star" >}}

## 3. 项目 1：C++ 性能优化 Agent Skill {#project}

专页：[项目 1](/zh/interview/cv-skill/)，一条一节。

针对 coding agent 榨干 C++ 程序性能时的两类问题：一是[缺少领域经验，优化补丁效果不稳定](/zh/interview/cv-skill/#skill-signals)；二是[缺少可靠的性能测量方法，常把测量波动误判为提速](/zh/interview/cv-skill/#verify-paired)。为此[把优化流程写成 Agent skill](/zh/interview/cv-skill/#skill-what)：[按瓶颈类型加载修复方法](/zh/interview/cv-skill/#skill-signals)，[用统计方法验证提速](/zh/interview/cv-skill/#skill-verify)。

### 3.1 分诊与 perf 剖析 {#triage}

[先比较墙钟与 CPU 时间](/zh/interview/cv-skill/#triage-two-clocks)，[据此把瓶颈分为 CPU 热点、等待与 I/O、锁竞争和多核扩展四类，再选剖析手段](/zh/interview/cv-skill/#triage-four-classes)；[CPU 热点用 perf 逐层深入：perf stat 看整体指标，perf report 找热点函数，perf annotate 看热点汇编](/zh/interview/cv-skill/#triage-perf-three)；[多核扩展问题用 perf c2c 定位跨核争用的缓存行](/zh/interview/cv-skill/#triage-c2c)。

→ 命令和输出：[perf 专题](/zh/posts/low-latency-perf-profiling/)

### 3.2 按信号渐进式披露性能瓶颈修复方法 {#signals}

[Agent 根据剖析结果或源码中的信号判断性能瓶颈类型（如热点集中在一条浮点加法指令上，同时 IPC 低、缓存缺失少，即判定为单累加器串行累加）](/zh/interview/cv-skill/#signals-index)；[瓶颈类型命中后才加载该瓶颈的成因、修复方法与验证方法](/zh/interview/cv-skill/#signals-card)，[按需加载以控制上下文占用](/zh/interview/cv-skill/#signals-why)；[新增一类瓶颈只需新增一条信号索引](/zh/interview/cv-skill/#signals-add)。

→ 信号表：[性能瓶颈速查](/zh/ref/bottlenecks/)

### 3.3 开跑前锁定条件 {#contract}

[编译器版本、-O2 或 -O3 这类优化级别以及全部编译选项都与生产构建一致](/zh/interview/cv-skill/#verify-contract)；[固定并记录 CPU 频率与睿频、绑核与隔离核、大页和 NUMA 放置](/zh/interview/cv-skill/#verify-contract)。

### 3.4 性能验证 {#verify}

[提速必须稳定地超出程序自身的运行波动才采纳](/zh/interview/cv-skill/#verify-model)。[先不改代码，把同一个程序成对多跑几轮（A/A 测试），量出这个波动有多大，据此定轮数](/zh/interview/cv-skill/#verify-aa)；[再让新旧版本逐轮交替运行、先后随机，抵消机器状态变化和运行顺序的影响](/zh/interview/cv-skill/#verify-paired)；[最后在新跑的数据上看差值的置信区间是否全在提速一侧](/zh/interview/cv-skill/#verify-confirm)。

→ 比对输出（简历没写，被问再讲）：[skill 4.3](/zh/interview/cv-skill/#verify-correctness)

→ 流程：[回测专页第 4 节](/zh/interview/backtest-framework/#backtest-flow)

### 3.5 缓存性能瓶颈案例 {#case}

[以公开的 C++ 低延迟期权定价程序为案例，每条行情到来时要重算对应股票的 64 个期权，共访问约 140 条缓存行，瓶颈在访存延迟和长依赖链](/zh/interview/cv-skill/#case-what)；[Agent 按流程](/zh/interview/cv-skill/#case-diagnose)依次采用[批量访存以提高内存级并行（MLP）](/zh/interview/cv-skill/#case-batch)、[软件预取](/zh/interview/cv-skill/#case-prefetch)、[双核分担](/zh/interview/cv-skill/#case-split)和[SIMD 向量化](/zh/interview/cv-skill/#case-simd)，[P50 延迟降低约 67%](/zh/interview/cv-skill/#case-honest)。

→ 代码：[缓存案例博客](/zh/posts/low-latency-cache-case-study/)里的 8 段，[1.1 数据布局](/zh/posts/low-latency-cache-case-study/#11-数据怎么摆期权的地址在股票记录里)、[1.2 基线](/zh/posts/low-latency-cache-case-study/#12-基线一个期权一个期权地取数计算)、[2.2 两趟](/zh/posts/low-latency-cache-case-study/#22-两趟先把一批的行都要过来再集中算)、[3.2 预取](/zh/posts/low-latency-cache-case-study/#32-什么时候要第一趟之后第二趟之前)、[4.2 clflushopt](/zh/posts/low-latency-cache-case-study/#42-clflush-与-clflushopt一个串行一个能并行)、[5.1 两个核 40 / 24](/zh/posts/low-latency-cache-case-study/#51-怎么拆主核留-40-个辅核拿-24-个)、[5.2 读回刚写的行](/zh/posts/low-latency-cache-case-study/#52-读回自己刚写的行对面一读副本就没了)、[6.2 SIMD](/zh/posts/low-latency-cache-case-study/#simd-code)；四个版本的完整程序 [第 12 节](/zh/interview/cv-skill/#handwrite)

### 3.6 项目 1 按 STAR 讲 {#project-star}

> **S（背景）**：我让 Agent 自己做 C++ 性能优化，发现两个问题：
>
> - 缺少这个领域的经验，给出的优化补丁效果不稳定：同一段代码让它改几次，方案都不一样，有时有用，有时没用（[第 3 节](/zh/interview/cv-skill/#skill-signals)）。
> - 缺少可靠的性能测量方法，常把测量波动误判为提速：机器频率、温度、别的进程会让同一个程序两次运行差几个百分点，一个改动的收益往往也就这么多，只测一次分不出是改动起了作用还是碰巧赶上机器状态好（[4.4](/zh/interview/cv-skill/#verify-paired)）。
>
> **T（任务）**：把性能优化的流程写成一个 Agent skill，让 Agent 按流程自己走完：找瓶颈、改代码、验证、决定留不留。
>
> **A（做法）**：
>
> 1. **先分诊**（[第 2 节](/zh/interview/cv-skill/#skill-triage)）：
>    - 判断是不是 CPU 密集：比墙钟时间和 CPU 时间。两个接近，是在算；CPU 时间远小于墙钟，是在等 I/O 或锁。
>    - 是 CPU 密集，就用 perf 一层层往下：
>      - `perf stat` 看整体比例，比如：
>        - IPC 低于 1、缓存缺失多：在等内存。
>        - 分支预测失败率超过 5%：卡在分支。
>        - IPC 很低但缓存缺失不多：一串前后相依的运算在排队。
>      - `perf record` 加 `perf report`：找时间花在哪个函数。
>      - `perf annotate`：看这个函数里哪几条指令吃了样本。
>    - 多线程加核不变快：用 `perf c2c` 找在核之间来回搬的缓存行。
> 2. **把经验写成卡片**：每类瓶颈一张（[第 3 节](/zh/interview/cv-skill/#skill-signals)）。
>    - 写什么：看到什么现象算命中、成因、怎么改、改完怎么验证。
>    - 怎么组织：渐进式披露。Agent 平时只看索引，索引里只写命中信号，命中了才读那张卡片，几十类修法不用一次塞进上下文。
> 3. **每个改动过三道关**（[第 4 节](/zh/interview/cv-skill/#skill-verify)）：
>    - 比输出：新旧输出必须一致，不一致直接否决。
>    - 配对计时：新旧版本交替跑、顺序随机；先拿同一个版本跑两遍看噪声多大，提速超过噪声才算数。
>    - 停的条件：开跑前就写好，不看结果再定。
>
> **R（结果）**：在一个公开的低延迟案例上按流程走了一遍，P50 延迟降低约 67%（[第 5 节](/zh/interview/cv-skill/#skill-case)）。

## 4. 项目 2：C++17 实时语音雅思训练平台 {#project2}

专页：[项目 2](/zh/interview/cv-projects/)，一条一节。

[C++17 实时语音雅思训练平台](/zh/interview/cv-projects/#ielts-why)，[集成 ASR、TTS、VAD 和 LLM](/zh/interview/cv-projects/#ielts-what)，提供雅思口语与写作训练。

→ 范围：[简历写的是 3 月的 C++ 原型，现在的产品结构不同](/zh/interview/cv-projects/#ielts-now)；现在的全貌见[代码结构](/zh/projects/ielts-studio-structure/)

### 4.1 架构与状态机 {#p2-arch}

[四层架构（通用层 / 服务层 / 业务层 / UI 层），模块间通过抽象接口解耦](/zh/interview/cv-projects/#arch-layers)；[线程安全的全局状态机作为唯一协调中心](/zh/interview/cv-projects/#arch-why-sm)，[跨线程行为通过事件投递驱动](/zh/interview/cv-projects/#arch-events)。

→ 代码：[四层的接口](/zh/interview/cv-projects/#arch-layers)、[事件投递](/zh/interview/cv-projects/#arch-events)；问题：[全局单例的代价](/zh/interview/cv-projects/#arch-honest)

### 4.2 并发模型 {#p2-threads}

[主线程、麦克风、播放、接收四个线程](/zh/interview/cv-projects/#threads-what)，用 [std::atomic](/zh/interview/cv-projects/#threads-atomic)、[std::mutex、condition_variable](/zh/interview/cv-projects/#threads-queue) 协调，[各线程职责单一](/zh/interview/cv-projects/#threads-what)。

→ 代码：[播放队列](/zh/interview/cv-projects/#threads-queue)、[原子变量](/zh/interview/cv-projects/#threads-atomic)；问题：[后来发现的三个问题](/zh/interview/cv-projects/#threads-honest)

### 4.3 音频与网络 {#p2-audio-net}

[跨平台音频采集与播放](/zh/interview/cv-projects/#av-portaudio)；[Boost.Beast WSS 长连接](/zh/interview/cv-projects/#av-wss)承载[自定义二进制协议（帧头 / 事件 / 压缩）](/zh/interview/cv-projects/#av-frame)。

→ 代码：[帧的打包和解包](/zh/interview/cv-projects/#av-frame)；问题：[跨平台只验证了一部分](/zh/interview/cv-projects/#av-honest)

### 4.4 LLM 集成 {#p2-llm}

[基于 libcurl 封装 OpenAI 兼容客户端](/zh/interview/cv-projects/#llm-client)，[约束 LLM 返回结构化 JSON，实现实时评分](/zh/interview/cv-projects/#llm-json)；[逐句评估，支持原地修改、把认可的表达加入个人语料库、改完重新评分](/zh/interview/cv-projects/#llm-sentence)。

→ 代码：[HTTP 客户端](/zh/interview/cv-projects/#llm-client)、[JSON 校验](/zh/interview/cv-projects/#llm-json)、[逐句结果](/zh/interview/cv-projects/#llm-sentence)；问题：[LLM 调用同步卡在线程里](/zh/interview/cv-projects/#llm-honest)

### 4.5 工程质量 {#p2-quality}

[Pimpl 隔离 Boost.Beast、PortAudio、PoDoFo 等重依赖](/zh/interview/cv-projects/#quality-pimpl)；[spdlog 日志、GTest 单元测试、AddressSanitizer](/zh/interview/cv-projects/#quality-test)；[Qt6 桌面界面，支持导出 JSON 报告](/zh/interview/cv-projects/#quality-ui)。

→ 代码：[Pimpl](/zh/interview/cv-projects/#quality-pimpl)、[测试](/zh/interview/cv-projects/#quality-test)

## 5. 项目 3：深交所逐笔订单簿与行情接入（草案） {#project3}

专页：[代码结构](/zh/projects/orderbook-structure/)、[工程复盘](/zh/projects/orderbook-retrospective/)（M4 优化收尾后定稿进正式简历）。

基于 C++20 实现的深交所 Level-2 逐笔行情接入与订单簿重建系统，覆盖[行情接收、协议解析、双路容错、逐笔建簿与本地撮合](/zh/projects/orderbook-structure/#1-整体架构)。

### 5.1 订单簿数据结构与内存布局 {#p3-book}

[以涨跌停价为基址的平坦数组价位簿](/zh/projects/orderbook-structure/#2-底层订单簿arraybook-与-orderstore) + [64-bit 位图（`ctz`/`clz` `O(1)` 定位最优价）](/zh/projects/orderbook-structure/#2-底层订单簿arraybook-与-orderstore) + [同价位槽位双向链表与频道级平坦对象池（`OrderStore`）](/zh/projects/orderbook-structure/#2-底层订单簿arraybook-与-orderstore)，热路径零动态分配。

→ 设计取舍：[订单簿与逐笔重建层 7.1](/zh/projects/orderbook-structure/#71-订单簿与逐笔重建层)、[复盘第 1 节](/zh/projects/orderbook-retrospective/#1-m1-订单簿2026-12-14)

### 5.2 逐笔重建、撮合与三层对拍 {#p3-rebuild}

[实现深交所 Level-2 逐笔委托/成交重建，支持“暂存等成交”与“本地模拟撮合”双模式切换](/zh/projects/orderbook-structure/#replay)，覆盖[五种市价单与本方最优](/zh/projects/orderbook-structure/#42-五种市价单与本方最优)、[集合竞价](/zh/projects/orderbook-structure/#43-集合竞价)与[创业板 2% 价格笼子](/zh/projects/orderbook-structure/#41-创业板价格笼子pricecagesz)；经[逐笔成交、参照模型、交易所十档快照三层对拍](/zh/projects/orderbook-retrospective/#29-三层对拍)及[单元测试、模糊测试与 ASan/UBSan/TSan 验证](/zh/projects/orderbook-structure/#6-离线验证与脚手架)。

→ 坑与边界：[复盘第 2 节](/zh/projects/orderbook-retrospective/#2-m2-重建2026-12-16)、[与上交所差异](/zh/projects/orderbook-structure/#44-与上交所的差异暂未实现)

### 5.3 行情接入、协议解析与容错架构 {#p3-feed}

[按深交所 Binary 规范实现逐笔委托/成交、重传与心跳的流式解析](/zh/projects/orderbook-structure/#5-行情接入轻版与收包层m3)，[以逐字节大端移位替代结构体指针强转](/zh/posts/type-punning-calls-compiler-hints/#wire-struct)，[规避对象生存期、严格别名与未对齐访问 UB](/zh/posts/type-punning-calls-compiler-hints/#punning-need)；抽象 [`recvmsg` 阻塞、`recvmmsg` 忙轮询与 DPDK PMD 三种收包后端](/zh/projects/orderbook-structure/#5-行情接入轻版与收包层m3)；实现[单频道序号重组与 A/B 双路组播仲裁（双路越过缺口或独立宽限期超时才触发补发）](/zh/projects/orderbook-structure/#72-行情接入ab-仲裁与冷热分离)，通过 [SPSC 无锁队列将 TCP 补发隔离到冷线程，热核靠本地在途计数做到无缺口时零队列访问](/zh/projects/orderbook-structure/#72-行情接入ab-仲裁与冷热分离)。

→ 复盘与补强：[M3 补强 4.3](/zh/projects/orderbook-retrospective/#43-m3-补强ab-双路组播仲裁与冷热线程分离2026-12-22)、[7 处边界缺陷审查 4.4](/zh/projects/orderbook-retrospective/#44-m3-独立审查暴露的-7-处边界缺陷与更正2026-12-22)

### 5.4 热点剖析、访存优化与分段测量（M4 待定稿） {#p3-opt}

〔待 M4 优化收尾后填入实测〕在真实逐笔回放上定位瓶颈，挑 2–3 条能讲清底层原理的访存/布局改动写百分比收益；附[收包 → 解码 → 重组 → 改订单簿的分段 P50/P99 对比](/zh/projects/orderbook-retrospective/#42-m4端到端分段延迟toolsm4_benchcpp)（注明环境与计时边界）。

→ 已有记录：[优化实测 3.7](/zh/projects/orderbook-retrospective/#opt-results)

## 6. CV 上没写、讨论过的知识点 {#extra}

简历上没有、准备时聊到的知识点，从 11-20 起记在这里，一条一句话加链接。

| 知识点 | 一句话 | 看哪里 |
|---|---|---|
| MPMC 队列（rte_ring） | CAS 抢位置，各写各的槽，写完按抢到的顺序推进 tail 才算发布。消费者一侧对称。 | [#18 线程安全队列 2.1](/zh/posts/thread-safe-queue/#21-rte_ring先抢位置再按抢的顺序发布) |
| Disruptor | 每个消费者都读全部（广播），生产者等最慢的那个，不覆盖。多个生产者时 `fetch_add` 抢号，每一格自己标圈数，生产者之间不互相等。 | [#18 线程安全队列 2.2](/zh/posts/thread-safe-queue/#22-disruptor每一格自己标写好了)、[2.3](/zh/posts/thread-safe-queue/#23-背压和等待策略满了等最慢的消费者空了怎么等) |
| CPU 调度（通用） | 只做两个决定：什么时候换下当前线程，换谁上。策略在平均等待最短和谁都很快轮到之间取舍。 | [#19 调度 1.1](/zh/posts/scheduling-priority-inversion-kernel-tuning/#how-scheduling)，Linux 的做法见 [1.2](/zh/posts/scheduling-priority-inversion-kernel-tuning/#sched-classes) |
| SIMD 追问：AoS 改成 SoA 为什么可能更快 | SoA 把同一字段排成连续数组，一条向量 load 就装满，AoS 要洗牌挑出来。循环只用一个字段时，SoA 只搬这个字段，缓存和带宽不浪费，硬件预取也最好认。 | [#15 SIMD 2.3](/zh/posts/simd-vectorization-intrinsics/#layout) |
| SIMD 追问：数据布局和 SIMD 有什么关系 | 一条向量 load 只能读一段连续地址，要同时算的数挨着放，一条指令才装得满。 | [#15 SIMD 2.3](/zh/posts/simd-vectorization-intrinsics/#layout) |
| SIMD 追问：手写 intrinsics 还是靠编译器 | 先靠编译器，看报告和汇编确认它做了。它做不到的热点才手写，缓存案例里手写了 AVX2。 | [#15 SIMD 3.1](/zh/posts/simd-vectorization-intrinsics/#31-什么时候值得)、[缓存案例的 SIMD](/zh/posts/low-latency-cache-case-study/#simd-code) |
| SIMD 追问：编译器什么时候才能自动向量化 | 它能证明“一排同时算”和“一个一个算”结果一样的时候：指针不重叠，没有跨迭代依赖，数据连续，归约允许重排。 | [#15 SIMD 2.2](/zh/posts/simd-vectorization-intrinsics/#22-挡住向量化的几种情况) |
| RAII | 资源在构造函数里拿、在析构函数里还，不管正常返回还是抛异常，离开作用域都会调析构，所以锁、内存、文件不会漏释放。 | [构造、拷贝、析构和 RAII 第 4 节](/zh/ref/special-members-raii/#4-raii把释放写进析构函数) |
| 自旋锁的几次迭代 | 每一版压掉一种等锁代价：CAS 循环不睡，TTAS 等时只读，没有缓存行乒乓，PAUSE 免掉放锁时的流水线冲刷，退避错开一起冲，票据锁排队不饿死，MCS 每个核盯自己的行，交接只搬一次行。 | [自旋锁第 4 节](/zh/posts/spinlock-implementation/#iterations)、[2.3 三种锁对比](/zh/posts/spinlock-implementation/#23-三种锁放在一起比) |
| SPMC 撕裂读怎么防 | 撕裂读是读者读到一半，生产者绕一圈回来重写同一格，读到的一半旧一半新。<br>防法：生产者先把戳作废成 0，再写数据，最后 release 盖新号。读者复制完再读一次戳，变了就丢。 | [SPMC 专页 1.7](/zh/interview/md-feed-spmc/#classic) |
| SPMC 跨进程怎么传下标 | 不传。读者的进度 `next_idx` 各自私有，不放进共享内存，生产者从不看读者。<br>共享内存里是环、每格的戳和写序号 `write_idx`，新读者只在 `getReader` 时读一次 `write_idx` 定起点。 | [SPMC 专页 1.2](/zh/interview/md-feed-spmc/#ring) |
| 系统调用为什么慢 | 要切到内核态、保存恢复寄存器，还会污染缓存和 TLB。热路径上避免，读时钟这类走 vDSO。 | [epoll 4.1](/zh/ref/epoll-internals/#syscall-vs-switch)、[SPMC 专页 2.4](/zh/interview/md-feed-spmc/#clock) |
| Valgrind 是干什么的 | 在软件模拟的 CPU 上跑程序，每条指令都经过它，所以不用重新编译就能查内存错误、数指令。 | [Valgrind 第 1 节](/zh/posts/low-latency-valgrind/#what) |
| memcheck 和 ASan 怎么选 | 日常用 ASan，慢约 2 倍，能抓栈上越界。查未初始化的值，或者只有二进制时用 memcheck，慢约 15 倍。 | [Valgrind 2.4](/zh/posts/low-latency-valgrind/#vs-asan) |
| 没有硬件计数器，怎么知道函数为什么慢 | perf 的时间占比除以 callgrind 的指令占比。接近 1 是活多，几十倍是系统调用，3–5 倍且函数很短多半是原子指令。 | [Valgrind 4.1](/zh/posts/low-latency-valgrind/#ratio) |
| AVL 和红黑树 | AVL 左右高度最多差 1，树更矮、查得快，删除可能旋转到根。红黑树最长路径不超过最短的 2 倍，插入最多旋转 2 次、删除最多 3 次，`std::map` 用它。 | [#24 订单簿 4.1](/zh/posts/order-book-design/#levels) |
