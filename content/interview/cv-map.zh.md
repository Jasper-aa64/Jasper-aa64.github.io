---
title: "IV. CV map"
date: 2026-11-18T00:00:00+08:00
slug: "cv-map"
description: "简历的专业技能、实习经历、项目 1、项目 2 四块原文，每一句都能点：点进去是这一句的讲法、背后的知识点，或者能跑的完整代码。"
weight: -2
toc: true
---

这一页是简历原文，只留**专业技能、实习经历、项目 1、项目 2** 四块，**每一句都能点**：

- **技能行**：每个词点进去是讲它的博客；行末的“问答”是这一行最可能被问的题（[技能行](/zh/interview/cv-skills-review/)）。
- **实习、项目**：每一句点进去是这一句的讲法；行末的“代码”是能跑的完整代码，没有“代码”的那几句是做法和数字，点进去看怎么讲。

## 1. 专业技能 {#skills}

**C++**：熟练掌握 C++，熟悉 [STL](/zh/ref/stl-containers/)、[智能指针](/zh/ref/smart-pointers/)、[模板](/zh/ref/templates/)、[RAII](/zh/ref/special-members-raii/#4-raii把释放写进析构函数) 与[移动语义](/zh/ref/move-semantics/)，熟悉 [CRTP 静态多态](/zh/posts/crtp-static-polymorphism/)。　→ [问答](/zh/interview/cv-skills-review/#cpp)

**CPU 架构**：熟悉 CPU 体系结构对延迟的影响：[缓存层次与缓存行](/zh/ref/cpu-memory/#map)、[MESI 缓存一致性](/zh/posts/low-latency-mesi-cache-coherence/)、[store buffer](/zh/posts/memory-ordering-false-sharing-dependency-chains/#store-buffer)、[乱序执行（ROB）](/zh/posts/low-latency-memory-latency-bandwidth/#132-rob-与指令窗口乱序执行能往后看多远)、[内存延迟与带宽](/zh/posts/low-latency-memory-latency-bandwidth/#1-两个量延迟与带宽)、[内存级并行（LFB）](/zh/ref/cpu-memory/#in-flight)、[分支预测](/zh/posts/branch-prediction-branch-optimization/#1-分支预测器cpu-为什么要猜猜错多贵)、[TLB 与大页](/zh/posts/low-latency-memory-latency-bandwidth/#32-tlb-与大页地址翻译这一步)、[NUMA 访存](/zh/posts/cpu-affinity-core-isolation-numa/#numa)。　→ [问答](/zh/interview/cv-skills-review/#cpu)

**低延迟优化**：熟悉[缓存友好的数据布局](/zh/posts/alignment-layout-cache-dram-geometry/#2-布局一次访问碰几条缓存行)、[伪共享规避](/zh/posts/memory-ordering-false-sharing-dependency-chains/#false-sharing)、[内存池与 arena 分配器](/zh/posts/hot-path-memory-allocators/)、[缓存预取与预热](/zh/posts/prefetch-warmup-double-buffer/)、[SIMD 向量化](/zh/posts/simd-vectorization-intrinsics/)、[分支优化](/zh/posts/branch-prediction-branch-optimization/#2-消除分支把猜往哪走换成按条件选)、[循环优化与指令级并行](/zh/posts/loop-optimization/)、[强度削弱与定点数运算](/zh/posts/strength-reduction-arithmetic/)。　→ [问答](/zh/interview/cv-skills-review/#optimization)

**Linux 调优**：熟悉 [CPU 绑核与核心隔离](/zh/posts/cpu-affinity-core-isolation-numa/#1-绑核与隔离让这个核上只跑你的线程)、[中断亲和](/zh/posts/cpu-affinity-core-isolation-numa/#irq-affinity)、[实时调度策略与优先级](/zh/posts/scheduling-priority-inversion-kernel-tuning/#sched-classes)、[大页内存](/zh/posts/scheduling-priority-inversion-kernel-tuning/#47-应用层内存锁定与绑核)。　→ [问答](/zh/interview/cv-skills-review/#linux-tuning)

**并发编程**：熟悉[多线程与并发编程](/zh/ref/thread-sync/)，掌握 [std::atomic 与内存序](/zh/posts/memory-ordering-false-sharing-dependency-chains/#release-acquire)、[互斥锁、条件变量](/zh/ref/thread-sync/#2-互斥锁同一时刻只放一个线程进去)、[线程池](/zh/ref/thread-pool-future/#3-线程池)；理解 [lock-free / wait-free 的进度保证](/zh/posts/wait-free-sticky-counter/#11-进度保证锁lock-freewait-free-差在哪)，了解 [SPSC 无锁队列](/zh/posts/lock-free-queue-logger-micro-batching/#spsc)、[SPMC 广播队列](/zh/interview/md-feed-spmc/#ring)、[自旋锁（TTAS、票据锁、MCS）](/zh/posts/spinlock-implementation/#1-自旋锁怎么写从-cas-循环到-ttas-和-pause)、[共享内存通信](/zh/ref/ipc/#3-共用物理页共享内存)与 [micro-batching](/zh/posts/lock-free-queue-logger-micro-batching/#micro-batching)。　→ [问答](/zh/interview/cv-skills-review/#concurrency)

**系统编程**：熟悉 Linux 系统编程（[进程与 IPC](/zh/ref/ipc/)、[epoll](/zh/ref/epoll-internals/)、[mmap](/zh/interview/md-feed-spmc/#shm)、[虚拟内存与缺页](/zh/ref/new-malloc-page-fault/#4-第一次写缺页才拿到物理页)）；了解 [TCP/IP](/zh/ref/tcp-states/)、[HTTP](/zh/ref/http-basics/)、[WebSocket](/zh/interview/cv-projects/#av-wss)。　→ [问答](/zh/interview/cv-skills-review/#system)

**性能分析**：熟练使用 [perf](/zh/posts/low-latency-perf-profiling/)、火焰图做性能剖析与[汇编级分析](/zh/interview/cv-skill/#triage-perf-three)，掌握[基于 TSC 的延迟测量](/zh/posts/tsc-latency-measurement/)与[分位数统计](/zh/posts/trading-system-latency-metrics/#12-统计指标看分布不看平均)；使用 [ASan/UBSan](/zh/ref/sanitizers/)、GTest 保障正确性；熟悉 CMake、vcpkg、Git。　→ [问答](/zh/interview/cv-skills-review/#tools)

**AI Native**：深度使用 Claude Code、Codex 等 AI 编程工具[完成工程开发与性能优化](/zh/interview/cv-skill/#skill-why)，能[编写 Agent skill 约束 Agent 的工作流程](/zh/interview/cv-skill/#skill-what)；具备 MCP Server 框架完整落地经验，了解大模型底层原理、RAG。

> **没有链接的词，本站还没有单独讲**：火焰图、GTest、CMake、vcpkg、Git、MCP Server、RAG。被问到按做过的事答。

## 2. 实习经历 {#internship}

在 Linux 上开发和优化量化交易的低延迟 C++ 系统，负责[行情接入](/zh/interview/md-feed-spmc/#md-feed)与[因子开发](/zh/interview/cv-factor/#factor-dev)，并优化[行情链路](/zh/interview/md-feed-spmc/#md-opt)、[因子计算](/zh/interview/cv-factor/#factor-opt)与[因子回测](/zh/interview/backtest-framework/#opt)的性能。

### 2.1 行情接入 {#md-feed}

[对接两家厂商的 Level-2 行情 SDK（快照、逐笔委托、逐笔成交），在 SDK 回调中转换为统一结构落盘](/zh/interview/md-feed-spmc/#usage)，[回调线程经 SPMC 广播队列向落盘线程交付数据](/zh/interview/md-feed-spmc/#ring)；[基于真实行情校验价格、委托类型、成交金额等字段](/zh/interview/md-feed-spmc/#md-verify)，[经整日 4.5 亿条行情回放验证](/zh/interview/md-feed-spmc/#md-replay)，[开启 SDK 断点续传并断网验证不丢不重](/zh/interview/md-feed-spmc/#md-reconnect)。

**实习在行情这里做了什么**：

- 沪深 A 股 Level-2，收快照、逐笔委托、逐笔成交，不自己收包，SDK 收包解码后回调。接过两家：
  - 券商国泰海通的 Sipuix：替换原来的恒生 NSQ，写了解析器 ParserSipuix；只在模拟 SDK 上测过，没接真实行情。
  - 数据商宏汇的 TDF（入口 `TDF_OpenExt`）：写了解析器 PsiParserTdf，配置 `tdparsers.yaml` 里用 `module` 选用哪家。
- 回调里转成统一结构（华鑫结构），经 SPMC 广播环交给落盘进程。
- 真实行情只在宏汇上跑过：
  - 核字段：价格倍数、深圳委托类别、上海成交金额。
  - 整日约 4.5 亿条回放，内存稳定。
  - 断网约 35 秒，SDK 自己重连续传，1400 万行不丢不重。
- 没有接过券商柜台。

收包、解码、补缺这些 SDK 前面的环节也了解过：[行情每一站做的五件事](/zh/interview/market-access/#hop)、[按序号补缺](/zh/interview/market-access/#seq)；委托那条线到[交易网关](/zh/interview/market-access/#trade-gateway)。

→ 在整条链路里的位置：[速览 2.3](/zh/interview/market-access/#sdk)；代码：[SPMC 专页 3.1](/zh/interview/md-feed-spmc/#hw-md-feed)

### 2.2 行情优化 {#md-opt}

[SPMC 广播队列的读写计数按缓存行隔离、消除伪共享，高频读取场景下写入延迟中位数降低约 40%](/zh/interview/md-feed-spmc/#false-sharing)；[启动时预触内存页消除首轮缺页](/zh/interview/md-feed-spmc/#prefault)，[去掉回调中对共享时间字段的跨核读取](/zh/interview/md-feed-spmc/#clock)，[单包处理延迟中位数降低约 17%、P99 降低约 57%](/zh/interview/md-feed-spmc/#opt-measure)。

→ 代码：[伪共享改之前 / 改之后](/zh/interview/md-feed-spmc/#false-sharing)、[预触](/zh/interview/md-feed-spmc/#prefault)、[读时钟](/zh/interview/md-feed-spmc/#clock)；完整程序 [SPMC 专页 3.2](/zh/interview/md-feed-spmc/#hw-md-opt)

### 2.3 因子开发 {#factor-dev}

[将研究侧的因子落地为 C++ 生产实现，按逐 tick 增量计算（on_tick）编写](/zh/interview/cv-factor/#factor-ontick)；[以研究原型或旧系统结果逐值对拍保证研究与生产一致](/zh/interview/cv-factor/#factor-diff)，[无参考结果时以单元测试覆盖边界情况](/zh/interview/cv-factor/#factor-unit)；[上线前完成计时、优化与回归验证](/zh/interview/cv-factor/#factor-release)。

→ 代码：[增量滚动标准差](/zh/interview/cv-factor/#factor-ontick)；完整程序 [因子专页 4.1](/zh/interview/cv-factor/#hw-factor-dev)（增量算法、按 key 对拍、边界单元测试）

### 2.4 因子计算优化 {#factor-opt}

针对逐 tick 调用的 CPU 密集计算路径做日常调优：[多个因子共用的中间量每条行情只算一次](/zh/interview/cv-factor/#opt-shared)；[滚动窗口统计由每次重算改为增量更新](/zh/interview/cv-factor/#opt-rolling)；[用下标计算或哈希替代线性查找](/zh/interview/cv-factor/#opt-index)；[将依赖数据的分支改为无分支写法](/zh/interview/cv-factor/#opt-branchless)；[精简行情数据布局](/zh/interview/cv-factor/#opt-layout)；[拆分串行累加的依赖链](/zh/interview/cv-factor/#opt-dep-chain)；用 [CRTP](/zh/posts/crtp-static-polymorphism/) [替代虚函数调用，消除间接跳转并让编译器能够内联](/zh/interview/cv-factor/#opt-crtp)；[消除热循环里的内存分配与拷贝](/zh/interview/cv-factor/#opt-alloc)。

→ 代码：每一类的改之前 / 改之后都在点进去的那一节；完整程序 [因子专页 4.2](/zh/interview/cv-factor/#hw-factor-opt)（每一类都比对输出）

### 2.5 因子回测框架 {#backtest-flow}

[回测框架按交易日回放历史行情](/zh/interview/backtest-framework/#steps)。[为其搭建性能验证流程](/zh/interview/backtest-framework/#backtest-flow)：[每次改动先比对输出、确认结果不变](/zh/interview/backtest-framework/#flow-output)，[再与原版配对计时](/zh/interview/backtest-framework/#flow-paired)。

→ 代码：[框架一天 4 步](/zh/interview/backtest-framework/#steps)、[装载](/zh/interview/backtest-framework/#load)、[回放和写结果](/zh/interview/backtest-framework/#replay)、[框架完整程序](/zh/interview/backtest-framework/#full)；验证流程 [回测专页第 4 节](/zh/interview/backtest-framework/#backtest-flow)

### 2.6 因子回测优化 {#backtest-opt}

[去掉每个交易日重复执行的初始化，运行耗时降低约 22%](/zh/interview/backtest-framework/#opt-init)；[再用 perf 剖析定位到行情装载的开销](/zh/interview/backtest-framework/#opt-load)：[每个交易日为每只股票按固定 6000 条预分配行情数组，一天约 17.5 GB，时间大量耗在缺页与内存分配上](/zh/interview/backtest-framework/#opt-load)；[改为按实际条数分配、行情结构体精简一半以上、bar 时间轴与字符串改为共享，行情记录用 arena 统一分配、跨交易日复用](/zh/interview/backtest-framework/#opt-load)，[耗时在此基础上再降约 44%](/zh/interview/backtest-framework/#opt-load)。

→ 代码：[改之前的定长数组](/zh/interview/backtest-framework/#load)、[改之后的 `Tick`、`StockDay`、`Arena`](/zh/interview/backtest-framework/#data)；完整程序 [回测专页 7.1](/zh/interview/backtest-framework/#hw-backtest-opt)

## 3. 项目 1：C++ 性能自动优化 Agent Skill {#project}

专页：[项目 1](/zh/interview/cv-skill/)，一条一节。

[针对 coding agent 自动优化中“改快但改错”“提速实为测量噪声”“过早停止”三类问题](/zh/interview/cv-skill/#skill-three-failures)，[设计性能优化流程并封装为 Agent skill](/zh/interview/cv-skill/#skill-what)，[由 Agent 按流程自主完成剖析、改写、验证与决策，全程留痕、结果可复现](/zh/interview/cv-skill/#skill-why)。

### 3.1 分诊与 perf 剖析 {#triage}

[先比较墙钟与 CPU 时间等低成本指标](/zh/interview/cv-skill/#triage-two-clocks)，[判断瓶颈属于 CPU 热点、等待与 I/O、锁竞争还是多核扩展，再选剖析手段](/zh/interview/cv-skill/#triage-four-classes)；[CPU 热点用 perf 逐层深入：perf stat 看整体指标，perf report 找热点函数，perf annotate 看热点汇编](/zh/interview/cv-skill/#triage-perf-three)；[跨核争用用 perf c2c 定位到具体缓存行](/zh/interview/cv-skill/#triage-c2c)。

→ 命令和输出：[perf 专题](/zh/posts/low-latency-perf-profiling/)

### 3.2 按信号渐进式披露性能瓶颈修复方法 {#signals}

[Agent 以剖析结果或源码中的信号（如某缓存行跨核争用严重、热点循环为单一累加器串行累加）匹配对应的性能瓶颈](/zh/interview/cv-skill/#signals-index)，[命中后才加载其成因、修复方法与验证方法](/zh/interview/cv-skill/#signals-card)；[按需加载控制上下文占用](/zh/interview/cv-skill/#signals-why)，[新增一类性能瓶颈只需新增一条信号索引](/zh/interview/cv-skill/#signals-add)。

→ 信号表：[性能瓶颈速查](/zh/ref/bottlenecks/)

### 3.3 正确性与性能验证 {#verify}

[每个改动单独验证](/zh/interview/cv-skill/#verify-one-change)：[先比对输出，与原版不一致即否决](/zh/interview/cv-skill/#verify-correctness)；[再测速度，每轮让新旧版本紧挨着各跑一次、先后顺序随机，逐轮对比，避免机器频率、温度等随时间漂移偏向某一方](/zh/interview/cv-skill/#verify-paired)，[多轮结果稳定更快才采纳](/zh/interview/cv-skill/#verify-confirm)。

→ 流程：[回测专页第 4 节](/zh/interview/backtest-framework/#backtest-flow)

### 3.4 缓存性能瓶颈案例 {#case}

[公开 C++ 低延迟案例（期权定价，单条行情访问上百条缓存行，性能瓶颈在访存延迟与长依赖链）](/zh/interview/cv-skill/#case-what)，[Agent 按流程优化](/zh/interview/cv-skill/#case-diagnose)，采用[双核分担](/zh/interview/cv-skill/#case-split)、[软件预取](/zh/interview/cv-skill/#case-prefetch)、[SIMD 向量化](/zh/interview/cv-skill/#case-simd)，[P50 延迟降低约 67%](/zh/interview/cv-skill/#case-honest)。

→ 代码：[缓存案例博客](/zh/posts/low-latency-cache-case-study/)里的 8 段，[1.1 数据布局](/zh/posts/low-latency-cache-case-study/#11-数据怎么摆期权的地址在股票记录里)、[1.2 基线](/zh/posts/low-latency-cache-case-study/#12-基线一个期权一个期权地取数计算)、[2.2 两趟](/zh/posts/low-latency-cache-case-study/#22-两趟先把一批的行都要过来再集中算)、[3.2 预取](/zh/posts/low-latency-cache-case-study/#32-什么时候要第一趟之后第二趟之前)、[4.2 clflushopt](/zh/posts/low-latency-cache-case-study/#42-clflush-与-clflushopt一个串行一个能并行)、[5.1 两个核 40 / 24](/zh/posts/low-latency-cache-case-study/#51-怎么拆主核留-40-个辅核拿-24-个)、[5.2 读回刚写的行](/zh/posts/low-latency-cache-case-study/#52-读回自己刚写的行对面一读副本就没了)、[6.2 SIMD](/zh/posts/low-latency-cache-case-study/#simd-code)；四个版本的完整程序 [第 12 节](/zh/interview/cv-skill/#handwrite)

### 3.5 项目 1 按 STAR 讲 {#project-star}

> **S（背景）**：我让 Agent 自己做 C++ 性能优化，发现两个问题：
>
> - 缺少这个领域的经验，给出的优化补丁效果不稳定：同一段代码让它改几次，方案都不一样，有时有用，有时没用（[第 3 节](/zh/interview/cv-skill/#skill-signals)）。
> - 自己验证不可靠：有时为了变快把结果改错了，有时把测量波动当成提速，拿到一点收益就停（[1.1](/zh/interview/cv-skill/#skill-three-failures)）。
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

## 5. CV 上没写、讨论过的知识点 {#extra}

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
| 自旋锁的几次迭代 | 每一版压掉一种等锁代价：CAS 循环不睡，TTAS 等时只读，没有缓存行乒乓，PAUSE 免掉放锁时的流水线冲刷，退避错开一起冲，票据锁排队不饿死，MCS 每个核盯自己的行，交接只搬一次行。 | [自旋锁第 1 节](/zh/posts/spinlock-implementation/#1-自旋锁怎么写从-cas-循环到-ttas-和-pause)、[2.3 三种锁对比](/zh/posts/spinlock-implementation/#23-三种锁放在一起比) |
| SPMC 撕裂读怎么防 | 撕裂读是读者读到一半，生产者绕一圈回来重写同一格，读到的一半旧一半新。<br>防法：生产者先把戳作废成 0，再写数据，最后 release 盖新号。读者复制完再读一次戳，变了就丢。 | [SPMC 专页 1.7](/zh/interview/md-feed-spmc/#classic) |
| SPMC 跨进程怎么传下标 | 不传。读者的进度 `next_idx` 各自私有，不放进共享内存，生产者从不看读者。<br>共享内存里是环、每格的戳和写序号 `write_idx`，新读者只在 `getReader` 时读一次 `write_idx` 定起点。 | [SPMC 专页 1.2](/zh/interview/md-feed-spmc/#ring) |
| 系统调用为什么慢 | 要切到内核态、保存恢复寄存器，还会污染缓存和 TLB。热路径上避免，读时钟这类走 vDSO。 | [epoll 4.1](/zh/ref/epoll-internals/#41-系统调用不等于切换线程)、[SPMC 专页 2.4](/zh/interview/md-feed-spmc/#clock) |

### 5.1 自旋锁的几次迭代 {#spinlock-iterations}

> **自旋锁迭代的本质：把等锁和交接的代价，从睡醒的几 µs，一步步压到交接时只搬一次缓存行**。

0. **起点：`std::mutex`（futex），抢不到就进内核睡**（[1.1](/zh/posts/spinlock-implementation/#11-futexstdmutex-抢不到锁就去睡)）
   - **本质**：等待靠睡，交接要等调度器把线程放回核上，代价按 µs 算。
   - **没人争时**：加锁一次 CAS，放锁一次 `exchange`，都在用户态，各约 2–6 ns。
   - **有人争时**：等的线程进内核睡，放锁的一方再叫醒它，两次系统调用加两次线程切换，约 2–10 µs。
   - **剩下的问题**：持锁时间只有几十到一两百 ns，睡醒却要几 µs，锁早就放开了，等的线程还要过几 µs 才接手。

1. **CAS 循环（或 `exchange`，叫 TAS）：不睡，原地反复试**（[1.3](/zh/posts/spinlock-implementation/#13-最简单的自旋锁一个原子变量循环-cas)）
   - **本质**：用一直占着核，换交接不经过内核。解决的是睡醒慢，带来的问题是等待本身变成了写，引发缓存行乒乓。
   - **省掉的**：锁一放开，下一次 CAS 就能拿到，没有 2–10 µs 的睡醒。
   - **内存序**：加锁用 acquire，放锁用 release。
   - **剩下的问题：缓存行乒乓（cache-line ping-pong）**：CAS 是读改写，等的核每试一次都要把锁所在的行独占过来，这条行在几个等的核之间来回搬，持锁的核放锁也得排在后面（[速查 2.6](/zh/ref/cpu-memory/#cross-core)）。

2. **TTAS：先读，看着空了再抢**（[1.5](/zh/posts/spinlock-implementation/#15-ttas先读看着空了再抢)）
   - **本质**：把等待从写改成读。读的是自己缓存里的共享副本，不产生一致性流量，只在锁放开时才写一次。
   - **做法**：先 `exchange` 抢一次，抢不到就用 relaxed 的 `load` 只读自己 L1 里的副本，看到空了再回去抢。
   - **省掉的**：等锁期间没有缓存行乒乓，临界区不受打扰。
   - **剩下的问题 1**：空转的读在流水线里发得很密，锁放开时这些读全部作废，要冲刷一次流水线，几十个周期。
   - **剩下的问题 2**：锁放开后，所有等的核一起冲去 `exchange`。

3. **TTAS 加 PAUSE：解决问题 1**（[1.6](/zh/posts/spinlock-implementation/#16-pause别让流水线排满对这条行的读)）
   - **本质**：限制读的发射频率。锁放开时流水线里没有一大批投机发出去的读要作废，所以不用冲刷。
   - **做法**：`pause` 让每一圈的读隔约 140 个周期才发一次，锁放开时没有大量读要作废，只剩出口那一次分支猜错。
   - **代价**：最多晚约 35 ns 发现锁空了，换来空转更省电，开超线程时兄弟线程能用上执行资源。

4. **TTAS 加指数退避：缓解问题 2**（[1.7](/zh/posts/spinlock-implementation/#17-放锁的一刻等的核一起冲)）
   - **本质**：把同时抢在时间上错开。抢的人还是那么多，只是不撞在同一刻，所以只是缓解。
   - **做法**：抢输一次，就多歇一倍时间，各个核回来抢的时刻错开。
   - **剩下的问题**：锁放开时大家看到的还是同一件事“空了”，还是要抢，交接时间仍随等的核数变长。谁抢到全凭运气，运气差的核会饿死。下一步就是排队。

5. **票据锁：取号排队**（[2.1](/zh/posts/spinlock-implementation/#21-票据锁ticket-lock取号排队)）
   - **本质**：把“抢”换成“排队”。下一个是谁在放锁前就定好了，放锁后没有读改写冲突，也就没人饿死。
   - **做法**：加锁时 `next_.fetch_add` 取号，等 `serving_` 叫到自己。放锁时 `serving_` 加 1，只有持锁的线程会改它，一条普通的 `mov` 就够。
   - **布局**：`next_` 和 `serving_` 各占一条缓存行，免得取号时把读 `serving_` 的核的副本作废。
   - **省掉的**：先来后到，没人饿死。放锁后只有号对上的那个核出来，没有人去抢。
   - **剩下的问题**：放锁时 N 个等的核都要重读 `serving_` 这一条行，交接仍随 N 变长。轮到的线程如果被换下 CPU，整条队都卡住。

6. **MCS 锁：每个核在自己的那条行上等**（[2.2](/zh/posts/spinlock-implementation/#22-mcs-锁每个核在自己的那条行上等)）
   - **本质**：把所有核共用的一个等待点，拆成每个核一个。放锁只通知下一个，交接固定一次搬行，和等的核数无关。
   - **做法**：加锁时 `tail_.exchange(me)` 排到队尾，只盯自己节点的 `granted`。放锁时后面有人就直接置它的 `granted`。`next` 为空时用 CAS 分清是真没人，还是有人刚排到队尾、还没挂上来。
   - **省掉的**：放锁只作废下一个核的那条行，交接约 20–100 ns，和等的核数无关。
   - **代价**：接口要多传一个节点。没人争时放锁要一次读加一次 CAS，比 TTAS 贵。轮到的线程被换下 CPU，整条队同样卡住。
   - **Linux 内核的 qspinlock 把两头合在一起**：没人争时只改一个 4 字节的字，有人排队才用 MCS 节点。

**怎么选**（[2.3](/zh/posts/spinlock-implementation/#23-三种锁放在一起比)）：

| 场景 | 选法 |
|---|---|
| 2–4 个绑了核的线程偶尔抢一下 | TTAS 加 PAUSE 加退避：没人争时最便宜，也不怕持锁的线程被换下 CPU |
| 很多核长时间抢同一把锁 | MCS：交接时间最稳 |
| 交易热路径上好几个核抢一把锁 | 本身说明设计该改：改成只有一个线程写，别的线程通过队列把要改的东西交给它 |
