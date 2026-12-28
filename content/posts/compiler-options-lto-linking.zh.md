---
title: "交易系统笔记 #22：编译器：开哪些选项，怎么看它做了什么"
date: 2026-11-09
lastmod: 2026-12-27
slug: "compiler-options-lto-linking"
description: "编译器按 as-if 规则优化：只要能证明结果不变就会动手，卡住它的通常是浮点结合律、指针别名和翻译单元边界。本文拆解 -O2 与 -O3 的真实差异、语义与浮点开关、-march 指令集与降频代价、LTO 与 PGO 如何打通全局视野、动态库 PLT/GOT 与符号介入开销，以及用优化报告和汇编验货的闭环。"
summary: "编译器优化受限于两件事：证明不了结果不变，以及被翻译单元和动态链接挡住视线。按顺序选对优化级别与指令集、打通跨文件视野、收紧动态链接开销，最后用报告和汇编验货。"
chapter: 2
light: true
categories: [Systems]
tags: [cpp, gcc, compiler, optimization, lto, pgo, linking, hft, low-latency]
toc: true
math: false
---

写低延迟代码时想手抠的常量折叠、循环外提、小函数内联、自动向量化，现代编译器原本就会做。它没有做，通常不是不够聪明，而是受限于两件事：在现有信息下**证明不了改完后结果严格不变**，或者**被翻译单元和动态链接的边界挡住了视线**。和编译器配合其实只做四步：选对优化级别和目标指令集、打通跨文件视野、拆掉动态链接间接层，最后用报告和汇编确认它真的做了。

---

## 1. 编译器能做什么、卡在哪：as-if 规则与三道墙 {#what-compiler-does}

> **编译优化的本质：只要对所有合法输入的可观测行为严格不变（as-if 规则），怎么改都行；但凡存在一种可能改变结果的输入，就必须保守放弃。**

1. **编译器自己就能做好的四类常规变换**
   - **常量折叠与常量传播**：编译期直接算完 `3 * 4` 这类常量表达式，并把已知常量一路代入后续分支，顺手删掉永远走不到的死代码。
   - **公共子表达式消除（CSE）与循环不变代码外提（LICM）**：同一表达式算两遍只保留一次，把循环体里每轮结果相同的计算提到循环外。
   - **强度削弱**：把乘常数换成移位和加法，把除以常数换成乘魔数再移位（[#12](/zh/posts/strength-reduction-arithmetic/)）。
   - **内联、尾调用转跳转与去虚拟化**：只要在当前翻译单元看得到函数体且代价合适就直接展开内联，能静态确定派生类型时把虚调用退化为直接调用（[#8](/zh/posts/crtp-static-polymorphism/)）。

2. **卡住优化的三道证明不了的墙**
   - **浮点运算不满足结合律**：IEEE 754 浮点数每次加法都要舍入，`(a + b) + c` 与 `a + (b + c)` 的末位可能不同。不显式放开浮点重排时，编译器不能把串行浮点求和拆成多路 SIMD 向量加法（[#9](/zh/posts/loop-optimization/)）。
   - **指针别名（aliasing）可能指向同一块内存**：往 `a[i]` 写入时，编译器如果证明不了 `a` 和 `b` 互不重叠，就只能每轮重新从内存读取 `b[i]`，或者在运行时额外插一段地址区间检查（[#10](/zh/posts/pointer-memory-access/) 第 1 节）。
   - **翻译单元边界挡住了视线**：每个 `.cpp` 独立编译，面对只声明在头文件、实现在另一个 `.cpp` 里的函数，编译器只看得到签名而看不到函数体，既不能内联，也不敢假设它没有改写全局变量（第 4 节）。

3. **不同编译器与版本的差别在激进程度**
   - **常见差异例子**：
     - **多累加器拆链**：整数求和拆成多个独立累加器以打满指令级并行，Clang 往往会自动做，GCC 通常不做（[内存延迟与带宽专题](/zh/posts/low-latency-memory-latency-bandwidth/) 1.5.1）。
     - **循环展开幅度**：对简单数组循环，Clang 默认展开的步幅通常比 GCC 更大。
   - **换编译器或升级大版本后，不能凭旧印象假设优化还在，热函数必须重新核对汇编**（第 6 节）。

---

## 2. 优化级别与语义开关：-O2 和 -O3 差在哪，哪些选项会改结果 {#opt-levels}

### 2.1 -O2 与 -O3 的真实边界：差在循环变换和代码体积 {#o2-vs-o3}

| 级别 | 开启的核心优化 | 典型代价与定位 |
| --- | --- | --- |
| `-O0` | 几乎不做优化，变量按源码顺序落栈 | 仅用于调试，比 `-O2` 慢数倍到数十倍 |
| `-O2` | 内联、常规向量化（`very-cheap`）、强度削弱、死代码消除 | 默认生产基线，代码紧凑，很少撑爆 L1i |
| `-O3` | 在 `-O2` 上叠加循环变换、激进向量化（`dynamic`）与常量克隆 | 代码体积明显增大，可能增加 L1i 与 BTB 压力 |
| `-Os` / `-Oz` | 以压缩代码体积为先，抑制大幅展开与多版本复制 | 适合代码极大、受指令缓存限制的冷温路径 |

1. **`-O2` 已经打开了绝大多数关键优化**
   - **用 `-Q --help=optimizers` 可以直接核对实际开关**：以 GCC 16.2 为例，`-O2` 打开 145 个优化开关，`-O3` 打开 158 个，仅多出 13 个。
   - **内联和自动向量化不需要等到 `-O3`**：`-finline-functions`、基本循环向量化、SLP 向量化以及小循环展开在 `-O2` 就已经启用。

2. **`-O3` 多出来的两类激进手段**
   - **高膨胀率的循环变换**：
     - **循环分支外提（`-funswitch-loops`）**：把循环内不变的 `if` 提到循环外，复制出两套独立循环。
     - **循环结构重组**：包括嵌套循环交换（`-floop-interchange`）、循环拆分（`-ftree-loop-distribution`）、循环剥离与分裂（`-fpeel-loops`、`-fsplit-loops`）以及预测性公共子表达式消除（`-fpredictive-commoning`）。
     - **常量参数克隆（`-fipa-cp-clone`）**：为高频常量实参复制一份专用函数副本。
   - **更激进的向量化成本模型**：`-O2` 采用 `very-cheap` 模型，只在无需运行时别名检查、无需额外收尾循环时才向量化。`-O3` 切到 `dynamic` 模型，愿意为此生成多版本分支代码。

3. **例子：同一段数组相加，`-O2` 与 `-O3` 的行为分化**

   ```cpp
   void add(float* a, const float* b, const float* c, int n) {
     for (int i = 0; i < n; ++i) a[i] = b[i] + c[i];   // a 可能和 b、c 重叠
   }
   ```

   - **`-O2` 放弃向量化**：`-fopt-info-vec-optimized` 无输出。因为 `a` 可能与 `b`、`c` 重叠，向量化前必须插入地址区间比对，`very-cheap` 模型拒绝付出这份分支与体积代价。
   - **`-O3` 生成双版本循环**：报告提示 `loop versioned for vectorization because of possible aliasing`。编译器同时编出向量版和标量版，运行时先比对指针区间，不重叠走向量版，重叠退回标量版。
   - **给三个指针加上 `__restrict` 后，`-O2` 也能向量化**：程序员替编译器排除了重叠可能，不再需要运行时检查，代价落回 `very-cheap` 允许的范围内。

4. **`-O3` 在实盘热路径上不一定比 `-O2` 快**
   - **指令体积膨胀会挤出 L1i 指令缓存**：多版本循环与大步幅展开会显著增加热点函数的指令字节数。原本能完整放进 32 KB L1i 的热路径一旦溢出，指令缓存未命中和分支目标缓冲（BTB）冲突带来的损失，往往超过向量化省下的几个周期。
   - **单循环微基准会系统性高估 `-O3`**：微基准的总代码量极小，L1i 永远命中。正确做法是分别编出 `-O2` 与 `-O3` 两份二进制，在完整业务回放上比延迟分布（P50、P99、P999，见 [#21](/zh/posts/trading-system-latency-metrics/) 1.2）。

### 2.2 不改结果的常用开关，与会改数值结果的浮点开关 {#semantic-flags}

1. **不改变计算结果、热路径通常打开或保留的选项**
   - **`-fno-exceptions` 与 `-fno-rtti`**：零开销异常（zero-cost exception）只保证不抛异常时不走查表分支，但仍会留下展开表元数据，并限制编译器跨越可能抛异常的调用做指令重排。关闭后代码更紧凑、跨调用优化更自由，但不能用于依赖异常的第三方库。
   - **`-fomit-frame-pointer`**：`-O2` 默认开启，腾出 `rbp` 作为通用寄存器。代价是 `perf` 无法沿帧指针快速回溯调用栈，采样时需改用 `perf record --call-graph dwarf`，或在排查构建里临时加 `-fno-omit-frame-pointer`（[perf 专题](/zh/posts/low-latency-perf-profiling/) 2.2）。
   - **`-g` 不改变生成的机器指令**：GCC 保证带与不带 `-g` 产出的指令字节完全一致。线上二进制可以直接保留调试符号，或用 `objcopy --only-keep-debug` 拆出独立符号文件留作事后排查。

2. **会改变浮点数值结果的选项，研究侧和实盘必须严格一致**
   - **`-ffast-math` 是一组放宽 IEEE 754 约束的打包开关，拆开看差别很大**：
     - **`-fassociative-math`**：允许重排浮点加乘顺序，解锁向量化求和，但会改变舍入末位。
     - **`-ffinite-math-only`**：假定所有浮点值都不会出现 NaN 和 Inf，直接把 `std::isnan(x)`、`std::isinf(x)` 常量折叠成 `false`，容易引入静默逻辑错。
     - **`-fno-math-errno`**：告诉编译器 `sqrt`、`log` 等数学函数不需要在负数输入时写线程局部 `errno`。单开这一项不改正常输入下的数值结果，却能让 `sqrt` 编成单条 `sqrtsd` 指令，省掉额外的错误处理分支和 `libm` 调用。
   - **FMA（融合乘加）契约**：`-march` 打开 FMA 后，编译器默认按 `-ffp-contract=fast` 把 `a * b + c` 合成单条只舍入一次的乘加指令，结果末位与先乘舍入再加不同。需要与研究侧逐位对齐时，应显式指定 `-ffp-contract=off`（[因子生产](/zh/ref/factor-production/#flags) 4.7）。

---

## 3. 目标架构指令集：-march 放开新指令，同时绑死硬件代际 {#march}

| 选项 | 作用范围 | 跨机器兼容性 |
| --- | --- | --- |
| 不指定 `-march` | 仅使用 x86-64 基础指令集（最高到 SSE2） | 任意 x86-64 机器均可运行 |
| `-march=native` | 启用编译机支持的全部指令集并按它排布 | 极易跨机崩溃，仅限本机自编自跑 |
| `-march=x86-64-v3` | 启用含 AVX2、FMA、BMI2 的现代通用基线 | 近十年主流服务器通用 |
| `-march=icelake-server` / `znver4` | 精确匹配指定生产机架构与调度参数 | 仅限该代及更新 CPU |
| `-mtune=<arch>` | 只按目标微架构调整指令调度，不引入新指令 | 保持原有最低指令集兼容 |

1. **不加 `-march` 会把现代 CPU 的向量与位运算能力锁在 20 年前**
   - **默认基线只有 SSE2**：为了保证编出来的程序在任何 x86-64 机器上都能运行，GCC 默认只发 128 位 SSE2 指令，机器上的 256 位 AVX2、FMA 以及 BMI / POPCNT 等高效指令全部闲置（[#15](/zh/posts/simd-vectorization-intrinsics/) 第 1 节）。

2. **选型原则：把编译机和生产机分开考虑**
   - **生产部署优先显式写死型号或分级基线**：CI 编译机和托管机房的生产机常不是同一代 CPU，用 `-march=native` 会把编译机独有的指令悄悄带进产物。显式写 `-march=icelake-server` 这类生产机型号，或在多代机房共用一份产物时选 `-march=x86-64-v3`，更稳妥。
   - **分清 `-mtune` 与 `-march`**：`-mtune` 只改指令排布顺序与展开策略，绝不发射旧 CPU 不认识的新指令。`-march=X` 则同时隐含了 `-mtune=X`。

3. **跨代部署的隐蔽地雷：`SIGILL` 不会在启动时立刻暴露**
   - **程序在第一次走到未知指令时才崩溃**：用 AVX-512 编译的二进制放到只有 AVX2 的机器上，只要启动和空闲路径没执行到那条指令，进程就能正常跑起来。一旦盘中突发流量或冷分支走到那条指令，进程立刻收到 `SIGILL`（illegal instruction）异常退出。
   - **上线前必须核对生产机 `/proc/cpuinfo` 的 `flags`**：如果同一二进制必须跨多代 CPU 运行，改用运行时 CPUID 检测动态派发（[#15](/zh/posts/simd-vectorization-intrinsics/) 3.3）。

4. **旧一代 Intel 服务器上的 AVX-512 降频代价**
   - **重度 512 位指令会拉低核心主频**：在 Skylake、Cascade Lake 等较老的 Intel 服务器上，执行重度 AVX-512 指令会触发功耗保护，核心降频数百 MHz，且指令结束后约 1 ms 内频率才会缓慢爬回，这段时间里紧随其后的标量热代码也跟着变慢。
   - **新一代核心降幅大幅收窄，仍应以实测为准**：Intel Ice Lake 以后和 AMD Zen 4 的降频代价小得多，最终以部署机器上的实测延迟分布为准。
   - **热路径常用做法**：热路径限制在 256 位 AVX2 或标量，用 `-mprefer-vector-width=256` 封顶自动向量化宽度（GCC 对多数老款 Intel 服务器型号默认如此），把重度 512 位批处理任务隔离到独立核心。

---

## 4. 打破翻译单元壁垒：LTO、头文件内联与 PGO {#lto}

> **LTO 的本质：把“生成机器码”从编译阶段推迟到链接阶段，让优化器在动手前一次性看到整个程序。**

<a href="/images/compiler-options-lto-linking/lto-pipeline.zh.svg" target="_blank" rel="noopener"><img src="/images/compiler-options-lto-linking/lto-pipeline.zh.svg" alt="上下对比：传统分离编译里 strategy.cpp 和 book.cpp 各自编译成机器码 .o，链接器 ld 只做地址重定位，跨文件 call 无法内联；开启 LTO 后 .o 保存 GIMPLE 或 LLVM IR 中间表示，链接阶段送回编译器做全程序跨文件内联与死代码消除，再并行生成最终机器码。" loading="lazy" decoding="async"></a>

1. **痛点：传统分离编译天然看不见跨文件边界**
   - **例子**：`strategy.cpp` 的 `on_tick()` 每笔行情都要调 `book.cpp` 的 `best_bid()`，哪怕函数体只有一行返回买一价。编译 `strategy.cpp` 时，编译器只看到头文件里的声明，只能老老实实发射一条跨文件 `call`。
   - **真正的损失远不止一条 `call` 和 `ret`**：看不到函数体，编译器就无法在调用点做常量传播、无法把循环里的重复读取外提，还必须保守假设这个函数可能改写了任意全局变量或通过指针改写了堆内存，顺带卡死周围一大片优化。

2. **打破编译单元壁垒的三种工程方案**

   | 方案 | 机制 | 优点 | 代价 |
   | --- | --- | --- | --- |
   | 头文件内联（`inline` / 类内定义） | 把小函数体直接放进 `.h` | 无额外链接开销，热路径控制最精确 | 改实现会触发所有包含方重编译 |
   | Full LTO（`-flto`） | `.o` 存 IR 中间表示，链接期全程序优化 | 不改源码布局即可跨文件内联与去虚拟化 | 链接变慢、内存占用高 |
   | ThinLTO（`-flto=thin`，Clang） | 跨模块交换轻量摘要，后端按模块并行 | 接近 Full LTO 效果，增量构建快得多 | 极少数跨多跳全局优化略弱于 Full LTO |

   - **头文件内联是低延迟代码库最常见的做法**：把高频小函数（例如读盘口、解码字段读取）直接定义在头文件里（类内定义或标 `inline` 解决多翻译单元 ODR 链接规则，见 [#13](/zh/posts/type-punning-calls-compiler-hints/#inline) 2.5），不依赖链接器就能被每个调用方内联。
   - **LTO 负责兜底大型工程与跨静态库边界**：编译和链接都加上 `-flto`（GCC 建议 `-flto=auto` 并行后端，Clang 大型工程优先 `-flto=thin`），既能跨 `.cpp` 和 `.a` 静态库内联，还能全程序删除未调用函数、做跨文件去虚拟化。

3. **补上静态分析永远算不出的盲区：PGO（Profile-Guided Optimization）**
   - **静态编译不知道分支的真实概率**：只看源码时，编译器分不清某个异常检查是 1% 还是 0.0001%，只能靠启发式猜测给函数分配内联预算与代码块排布。
   - **PGO 的三步闭环**：
     - **插桩运行**：用 `-fprofile-generate` 编译并在代表性数据上跑一遍，收集各分支和调用边的真实计数（`.gcda` / `.profdata`）。
     - **反馈重编**：用 `-fprofile-use` 重新编译。编译器把真热路径紧挨着排进 `.text.hot`，把冷分支和异常处理统一挪到 `.text.unlikely` 提升 L1i 命中率，把内联预算集中给高频调用边，并可对高频虚调用做投机去虚拟化。
     - **零插桩采样替代**：不想维护插桩构建时，可用 AutoFDO 或链接后优化器 BOLT，直接拿生产环境的 `perf` 硬件 LBR 采样反馈指导布局重排。
   - **交易系统用 PGO 的经典陷阱**：如果训练样本只回放行情、几乎没触发真实发单，下单路径的执行计数会接近 0。编译器就会把下单函数当成冷代码扔进冷区、取消内联，反而拉高下单延迟。必须配合模拟发单（dummy order）跑热下单路径，或开启 `-fprofile-partial-training` 防止把未覆盖函数降级为冷代码（[#7](/zh/posts/branch-prediction-branch-optimization/) 3.3）。

---

## 5. 静态链接与动态链接：PLT、GOT 与符号介入 {#dynamic-linking}

> **动态链接额外开销的本质：共享库的代码页（`.text`）只读且在多进程间共享，加载时无法直接改写跳转目标地址，只能绕道每进程私有的 GOT 数据表间接寻址。**

<a href="/images/compiler-options-lto-linking/plt-got-call.zh.svg" target="_blank" rel="noopener"><img src="/images/compiler-options-lto-linking/plt-got-call.zh.svg" alt="三路对比函数调用路径：1. 静态链接或隐藏符号直接 call foo 且可内联；2. 动态库默认路径经 PLT 跳板读进程私有 GOT，首次调用触发 _dl_runtime_resolve 查符号表并回填 GOT 造成微秒级尖刺；3. 加 -fno-plt 与 RTLD_NOW 后启动期填好 GOT，热路径省去跳板和首次毛刺。" loading="lazy" decoding="async"></a>

1. **为什么调动态库（`.so`）比静态链接慢，还会挡住内联**
   - **PLT 与 GOT 带来额外访存与间接跳转**：动态库以位置无关代码（`-fPIC`）编译，每次加载的虚拟地址受 ASLR 随机化影响。代码里的 `call foo` 实际跳进只读跳板 **PLT**（procedure linkage table），跳板再去读当前进程私有的 **GOT**（global offset table）取出 `foo` 的真实地址，最后间接跳转过去。
   - **默认懒绑定（Lazy Binding）会在首次调用时制造微秒级尖刺**：为了加快启动，Linux 默认推迟解析 `.so` 函数地址。某函数第一次被调用时，GOT 里存的是指向动态链接器 `_dl_runtime_resolve` 的入口，现场查符号表并把真实地址回填进 GOT。这次解析耗时在微秒级，一旦落在实盘首笔发单路径上，会直接打爆尾延迟。
   - **同库内部互相调用同样被符号介入（semantic interposition）锁死**：即便 `f()` 和 `g()` 写在同一个 `.so` 里，只要按默认规则用 `-fPIC` 编译，ELF 允许加载时用 `LD_PRELOAD` 替换掉任意全局可见符号 `g`。编译器因此既不敢把 `g()` 内联进 `f()`，连直接调用都不敢发，被迫照样绕走 PLT。

2. **按业务约束从彻底到折中的三层解法**

   | 方案 | 关键编译与链接参数 | 实际调用路径 | 是否可内联 |
   | --- | --- | --- | --- |
   | 热路径全静态链接 | 编为 `.a` 静态库（或 `-static`）加 `-flto` | 直接 `call`，无 PLT / GOT | 支持跨库内联 |
   | `.so` 内部收紧符号 | `-fvisibility=hidden`、`-fno-semantic-interposition` | 库内直接 `call` | 库内可内联，跨 `.so` 不可 |
   | 跨 `.so` 消除跳板与懒绑定 | `-fno-plt`、`-Wl,-z,now` 或 `dlopen(..., RTLD_NOW)` | 单次读 GOT 间接 `call`，无首次毛刺 | 否 |

   - **解法一：热路径直接静态链接**：把行情解码、订单簿和公共基础设施都编成静态库并入主程序，再配合 LTO。跨库调用退化为直接 `call` 甚至直接内联消除，这是低延迟交易程序的主流做法。
   - **解法二：策略必须做成 `.so` 插件时，收紧可见性与介入规则**：策略需要热插拔、独立发布或对平台代码隔离时，给 `.so` 默认加 `-fvisibility=hidden`，只给对外暴露的少数接口标 `__attribute__((visibility("default")))`，让库内全部内部函数免走 PLT 且自由内联。确认不需要 `LD_PRELOAD` 拦截导出符号时，再加 `-fno-semantic-interposition`。
   - **解法三：在启动期完成解析并省去 PLT 跳板**：链接时加 `-Wl,-z,now`（或 `dlopen` 时传 `RTLD_NOW`），把所有符号解析一次性提前到启动阶段，缺符号还能当场暴露。再加 `-fno-plt`，让外部调用直接执行 `call *foo@GOTPCREL(%rip)` 读 GOT 跳转，省去 PLT 跳板。`dlsym` 取回的插件入口函数指针在启动时存下来，热路径直接通过指针调用。

---

## 6. 验证编译器到底做了什么：开关、报告、汇编与回放闭环 {#inspect}

加了编译选项不等于优化真的落地。确认编译器行为需要按“查开关 → 看报告 → 读汇编 → 测回放”四步闭环验货。

1. **第一步：直接查当前级别实际开启了哪些开关**
   - **命令**：执行 `g++ -O2 -march=x86-64-v3 -Q --help=optimizers`，逐项打印 `[enabled]` 与 `[disabled]`，比背版本文档可靠得多（2.1 节的 145 / 158 个开关数即由此统计）。

2. **第二步：用优化报告定位“做了什么”与“卡在哪”**
   - **GCC 报告参数**：`-fopt-info-vec-optimized` 打印成功向量化的循环位置，`-fopt-info-vec-missed` 打印放弃向量化的原因（如指针别名、跨轮数据依赖、非规范边界）；内联排查可用 `-fopt-info-inline`。
   - **Clang 报告参数**：使用 `-Rpass=loop-vectorize`、`-Rpass-missed=loop-vectorize` 与 `-Rpass=inline`，源码行号和失败原因通常更清晰。

3. **第三步：看汇编核验真实指令，不轻信报告措辞**
   - **常用工具**：
     - **单文件快速对比**：`g++ -O3 -march=x86-64-v3 -S -masm=intel foo.cpp` 生成 Intel 语法汇编，或在 Compiler Explorer（godbolt.org）并排对比不同编译器和选项。
     - **核对最终产物（含 LTO 后）**：`objdump -d -C -M intel --no-show-raw-insn ./app` 反汇编真实链接出来的二进制，确认跨文件内联在链接后确实发生。
   - **看汇编时重点检查四个信号**：
     - **是否真的发出了向量指令**：看循环体里是 `vaddps ymm0, ymm1, ymm2` 这类打包向量指令，还是标量 `addss` / `vaddss`。
     - **热循环里有没有残留 `call`**：小函数没内联、或者忘了 `-fno-math-errno` 导致 `sqrt` 跳进 `libm`，都会留下扎眼的 `call`。
     - **有没有频繁的栈溢写（register spill）**：循环内反复读写 `[rsp + ...]`，说明寄存器不够用或展开过头，往往反而拖慢速度。
     - **有没有残留 `@plt` 后缀**：排查动态库热路径时直接搜 `@plt`，一眼定位还在走跳板的调用。
   - **例子（报告说做了，汇编里其实还是串行）**：不开 `-ffast-math` 对 `float` 数组求和，GCC 16 `-O3` 的优化报告里会出现 `loop vectorized`，但打开汇编一看，为了保住严格的加法顺序，里面排的依然是一串串行 `vaddss`（[#15](/zh/posts/simd-vectorization-intrinsics/) 2.1）。

4. **第四步：用 `perf annotate` 和完整回放分布做终判**
   - **汇编干净只说明指令数少了，不代表实际微架构上更快**：把编好的二进制放进真实业务回放，用 `perf annotate` 核对周期热点是否落在预期指令上（[perf 专题](/zh/posts/low-latency-perf-profiling/) 4.5），再以 P50、P99、P999 延迟分布决定这组编译选项留不留。

5. **把编译器证明不了的事实显式告诉它（承诺型提示索引）**
   - **指针互不重叠**：`__restrict`（[#10](/zh/posts/pointer-memory-access/) 第 1 节）。
   - **分支冷热概率**：`[[likely]]`、`[[unlikely]]`、`__builtin_expect`，影响的是基本块布局而不是硬件预测器（[#7](/zh/posts/branch-prediction-branch-optimization/) 3.1）。
   - **无副作用纯函数**：`__attribute__((const))`、`__attribute__((pure))`（[#11](/zh/posts/rvo-pure-functions/)）。
   - **提前预取数据**：`__builtin_prefetch`（[#14](/zh/posts/prefetch-warmup-double-buffer/)）。
   - **所有提示都是程序员对编译器的单方面承诺，编译器不做运行时校验**：一旦代码实际运行违背了这条承诺，就是未定义行为，结果会在没有任何报错的情况下悄然变错。
