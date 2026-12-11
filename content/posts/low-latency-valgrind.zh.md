---
title: "低时延交易 —— Valgrind：查内存错误、数指令"
date: 2026-12-11
slug: "low-latency-valgrind"
description: "Valgrind 把程序放在软件模拟的 CPU 上跑，所以能检查每次内存访问，也能数出每条指令。memcheck 查越界、释放后使用、未初始化和泄漏，不用重新编译，但栈上越界查不到。callgrind 数每个函数执行了多少条指令，结果几乎不受机器噪声影响。和 perf 的时间占比一除，就能看出哪个函数指令不多却很花时间。最后用一个开源交易框架实测：每笔行情 10 条指令的函数占了 20% 的时间，原因是系统调用。"
summary: "memcheck 查内存错误，callgrind 数指令，都不用重新编译，也不需要硬件计数器。perf 的时间占比除以 callgrind 的指令占比，就能分出是活太多，还是在等。实测里一个每笔只有 10 条指令的函数占了 20% 的时间，查出来是每笔行情都多一次系统调用。"
chapter: 2
list_after: "low-latency-perf-profiling"
categories: [Systems]
tags: [valgrind, memcheck, callgrind, profiling, linux, cpp]
toc: true
math: true
---

perf 告诉你时间花在哪，但有两件事它答不了：程序有没有用错内存，一个函数到底执行了多少条指令。Valgrind 正好补这两块。

下面的输出都是真跑出来的：CentOS 7 虚拟机，valgrind 3.15，gcc 12.2。

## 1. Valgrind 是什么 {#what}

> **Valgrind 的本质：把程序放在软件模拟的 CPU 上跑，每条指令都经过它**。

1. **怎么做到的**
   - **边翻译边执行**：它把程序的机器码一段一段翻译成自己的中间表示，插进检查或计数的代码，再翻译回机器码执行。
   - **不用重新编译**：检查是运行时插进去的，拿到二进制就能查，没有源码的第三方库也一样查得到。
   - **多线程轮流跑**：同一时刻只有一个线程在执行，所以看不出锁竞争和缓存行乒乓。

2. **它是一个框架，用 `--tool=` 选工具**

   | 工具 | 回答什么 |
   |---|---|
   | `memcheck`（默认） | 有没有用错内存，有没有泄漏 |
   | `callgrind` | 每个函数执行了多少条指令，谁调用了谁 |
   | `cachegrind` | 每行代码执行了多少条指令，加 `--cache-sim=yes` 还有模拟的缓存缺失 |
   | `helgrind`、`drd` | 多线程有没有数据竞争 |
   | `massif` | 堆内存随时间怎么涨 |

3. **代价是慢**：同一段字符串查表的程序，各跑 3 次。

   | 怎么跑 | 耗时 | 慢多少 |
   |---|---|---|
   | 直接跑 | 0.10 秒 | 1 倍 |
   | ASan | 0.18 秒 | 约 2 倍 |
   | memcheck | 1.5 秒 | 约 15 倍 |
   | helgrind | 2.2 秒 | 约 22 倍 |
   | callgrind | 2.6 秒 | 约 26 倍 |
   | callgrind，加缓存和分支模拟 | 7.3 秒 | 约 73 倍 |

   所以它只用在测试和分析里，量不了真实延迟。

## 2. memcheck：查内存错误 {#memcheck}

**痛点**：越界、释放后使用这类错误多半不崩，只是结果悄悄错了，换个优化级别又不出现。

### 2.1 一次抓四种错误 {#memcheck-demo}

下面 5 个函数各有一个错误：

```cpp
int uninit() {                       // 1. 用了没初始化的值
    Order* o = (Order*)malloc(sizeof(Order));
    o->id = 1;                       // 忘了填 qty
    int r = 0;
    if (o->qty > 100) r = 1;
    free(o);
    return r;
}
int overflow() {                     // 2. 堆上越界读
    int* a = new int[4]{1, 2, 3, 4};
    int s = 0;
    for (int i = 0; i <= 4; ++i) s += a[i];
    delete[] a;
    return s;
}
int use_after_free() {               // 3. 释放后使用
    Order* o = new Order{7, 10, 3.5};
    delete o;
    return o->id;
}
void leak() {                        // 4. 泄漏
    char* buf = new char[256];
    strcpy(buf, "never freed");
}
int stack_overflow() {               // 5. 栈上越界读
    volatile int a[4] = {1, 2, 3, 4};
    volatile int n = 4;
    return a[n];
}
```

```bash
g++ -O0 -gdwarf-4 mem.cpp -o mem
valgrind --leak-check=full --track-origins=yes ./mem
```

输出节选：

```text
Conditional jump or move depends on uninitialised value(s)
   at 0x400773: uninit() (mem.cpp:11)
 Uninitialised value was created by a heap allocation
   by 0x400753: uninit() (mem.cpp:8)

Invalid read of size 4
   at 0x4007F1: overflow() (mem.cpp:18)
 Address 0x5b4cce0 is 0 bytes after a block of size 16 alloc'd

Invalid read of size 4
   at 0x400862: use_after_free() (mem.cpp:25)
 Address 0x5b4cd20 is 0 bytes inside a block of size 16 free'd

256 bytes in 1 blocks are definitely lost in loss record 1 of 1
   by 0x400877: leak() (mem.cpp:28)

ERROR SUMMARY: 4 errors from 4 contexts (suppressed: 0 from 0)
```

- **抓到 4 个**：每条都带出错的行号，以及这块内存在哪分配、在哪释放。
- **漏了栈上越界**：第 5 个没报，原因见 2.2。

### 2.2 怎么判断一次访问对不对 {#memcheck-how}

> **memcheck 的本质：每个字节记能不能访问，每个比特记有没有初始化**。

1. **能不能访问**
   - **堆**：它接管了 `malloc` 和 `free`，知道每块内存的边界，块的前后也留了不能访问的空隙，所以越界和释放后使用都能报。
   - **栈**：它只知道栈指针，`a[4]` 还在当前栈帧里，是能访问的内存，所以不报。编译器才知道数组的边界，这要靠 ASan。

2. **有没有初始化**
   - **拷贝不报**：只是复制一个没初始化的值，它只把“没初始化”这个标记一起复制过去。
   - **影响结果才报**：这个值决定了 `if` 往哪走、被当成地址用，或者传给系统调用时才报。
   - **找源头**：报错的地方常常离源头很远，加 `--track-origins=yes` 会指出它是在哪分配的。

### 2.3 泄漏报告怎么看 {#leak}

程序退出时，它扫一遍内存，看每块没释放的堆内存还有没有指针指着。

| 分类 | 意思 | 要不要管 |
|---|---|---|
| definitely lost | 没有任何指针指着它 | 是泄漏，先修 |
| indirectly lost | 指着它的那块内存自己泄漏了，比如树的根丢了 | 修好上一类通常就没了 |
| possibly lost | 只有指向块中间的指针 | 要看代码确认 |
| still reachable | 还有指针指着，只是退出前没释放 | 多半是全局对象，一般不管 |

**一直涨的内存不一定在这里**：往全局容器里只加不删，退出时还有指针指着，只会算成 still reachable。这种要用 massif 看内存随时间怎么涨（第 5 节）。

### 2.4 memcheck 和 ASan 选哪个 {#vs-asan}

| | memcheck | [ASan](/zh/ref/sanitizers/) |
|---|---|---|
| 重新编译 | 不用 | 要加 `-fsanitize=address` |
| 慢多少 | 约 15 倍 | 约 2 倍 |
| 堆上越界、释放后使用 | 能 | 能 |
| 栈和全局数组越界 | 不能 | 能 |
| 未初始化 | 能 | 不能 |
| 泄漏 | 能 | 能 |
| 没有源码的库 | 能查 | 库里的普通读写查不到 |

- **日常测试用 ASan**：快，能抓栈上越界，适合每次提交都跑。
- **这两种情况用 memcheck**：怀疑有未初始化的值，或者手上只有二进制。

## 3. callgrind：数指令 {#callgrind}

**痛点**：一处改动让每笔快了约 100 ns，单独一轮的差却能上下波动 100 多 ns。只跑几轮，分不清是真快了还是碰巧。

> **callgrind 的本质：不采样，逐条计数，所以同一个程序跑两次结果几乎一样**。

### 3.1 怎么用 {#callgrind-use}

```bash
valgrind --tool=callgrind \
  --toggle-collect='Parser::handleQuote(Tick*, unsigned int)' \
  --callgrind-out-file=cg.out ./prog
callgrind_annotate cg.out
```

- **`--toggle-collect`**：只统计这个函数和它调用的所有函数，启动、读配置、造数据都不算进来。要写完整的函数签名。
- **`callgrind_annotate`**：按函数列出指令数。有图形界面时，用 KCachegrind 看调用图更直观。
- **算到每一次**：总指令数除以调用次数，得到每笔行情多少条指令，这个数才好比较。

### 3.2 缓存模拟能信多少 {#cache-sim}

加 `--cache-sim=yes --branch-sim=yes`，会多出模拟的缓存缺失和分支预测失败次数。它只能用来比较，不能当成真实命中率：

- **只有两级**：L1 和最后一级，中间那级没有。可以用 `--LL=` 把最后一级设成 L2 的大小，看有多少访问出了 L2。
- **没有预取**：顺序扫数组时，缺失会比真实的多。
- **没有乱序执行**：只知道缺失了几次，不知道真正等了多久。
- **次数不能直接换算成时间**：第 4 节那个程序，模拟的指令缓存缺失和分支失败各乘上常见的周期数，加起来比实测的总时间还长，说明模型高估了。

### 3.3 指令少不等于快 {#ir-not-time}

- **一次缓存缺失**可能要等上百个周期，在这里仍然只算一条指令。
- **系统调用**在内核里的开销完全不算。
- **锁竞争**看不到，因为线程是轮流跑的。

所以它用来找候选、解释计时结果。改动到底有没有用，还是以实测的延迟为准。

**指令变多也可能更快**。预取、把对方的读写位置缓存一份、用自旋代替睡眠，都是多执行几条指令，换来少等一次内存或少唤醒一次线程。这类改动不要用指令数排先后，直接计时。

## 4. 和 perf 结合：分清是活太多，还是在等 {#with-perf}

**痛点**：虚拟机常常拿不到硬件计数器，perf 看不到 IPC 和缓存缺失（[perf 2.3](/zh/posts/low-latency-perf-profiling/#events)），只知道某个函数占了 20% 的时间，不知道为什么。

### 4.1 时间占比除以指令占比 {#ratio}

perf 用 `cpu-clock` 采样，得到每个函数的时间占比。callgrind 得到每个函数的指令占比。两个相除：

$$\text{比值} = \frac{\text{时间占比}}{\text{指令占比}}$$

| 比值 | 说明什么 | 下一步 |
|---|---|---|
| 1 左右或更小 | 时间和指令数相称 | 减少要做的事：少调用、缓存结果 |
| 3–5，函数很短 | 单条指令很贵 | 看汇编有没有 `lock` 前缀、`xchg`、除法 |
| 3–5，模拟的缓存缺失也集中在这里 | 可能在等内存 | 改数据布局，再实测 |
| 几十以上，指令只有几条 | 系统调用的包装函数 | 用 `strace -c` 数次数，再查是谁调的 |

比值要和时间占比一起看：一个函数只占 1% 的时间，比值再高也最多省 1%。

### 4.2 估算 IPC {#ipc}

没有计数器，也能粗略算出整条路径的 IPC：

$$\text{IPC} \approx \frac{\text{每笔指令数}}{\text{每笔耗时} \times \text{实际频率}}$$

- **实际频率要自己测**：`lscpu` 里显示的可能不是实际跑的频率。让 `dec; jnz` 这样的循环跑 10 亿次，它在新一些的 Intel CPU 上每次正好 1 个周期，次数除以耗时就是频率。下面那台机器标称 2.0 GHz，测出来是 2.68 GHz。
- **只看量级**：指令数不含内核，两个数又来自两次运行，能分清 0.5 和 2，分不清 2.0 和 2.2。

### 4.3 实测：10 条指令占了 20% 的时间 {#case}

程序是一个开源 C++ 交易框架，量的是从收到一笔行情到发出报单。三个版本依次改进：

| 版本 | 每笔指令数 | 每笔耗时 | 估算 IPC |
|---|---|---|---|
| 原版 | 9543 | 8.3 µs | 0.4 |
| 记账挪到后台线程 | 8493 | 4.5 µs | 0.7 |
| 再缓存时间换算 | 5630 | 0.95 µs | 2.2 |

1. **第二版：比值约 170**
   - **现象**：libc 里的 `__xstat` 每笔只执行 10 条指令，占指令的 0.1%，却占了 20% 的时间。另外还有 15% 的时间在内核里。
   - **原因**：它是系统调用的包装函数。没有设 `TZ` 环境变量时，glibc 2.17 的 `mktime` 每次都要 `stat` 一遍 `/etc/localtime`，看时区文件有没有变。`strace` 数出来，100 万笔行情正好约 100 万次 `stat`。
   - **改法**：同一个小时内的时间换算结果缓存下来，只在换小时的时候调 `mktime`。
   - **效果**：指令少了 34%，时间少了 79%。多省的时间主要是系统调用，callgrind 数不到它。

2. **第三版：没有明显在等的地方**
   - **最高的比值是 3–5**：集中在几个很短的函数，反汇编里都有 `lock` 前缀的原子指令，合起来约占 5% 的时间。
   - **数据缓存不是瓶颈**：每笔只有约 8 次模拟的 L1 数据缺失，出 L2 的不到 1 次，IPC 又有 2.2。
   - **剩下的是活多**：指令分散在很多次用字符串当 key 的查表里。
   - **还不能下结论的**：模拟的指令缓存缺失每笔有 114 次，是不是真的拖慢了，要有硬件计数器才知道。

3. **计时还分不清的改动，先看指令数**
   - **指令数**：一处改动每笔少了 664 条，约 12%。同一个程序跑两次，指令数只差 0.04%，所以确实少做了事。
   - **预估**：按 IPC 2.2 换算，664 条约 110 ns，值得多花时间去测。
   - **实测**：新旧版本配对跑 32 轮，平均快 133 ns，95% 置信区间是 ±18 ns，和预估接近。

4. **按指令数排先后，继续减查表**
   - **做法**：用 `const char*` 直接查表，合约和标准代码各缓存一次，不再每笔重新解析和拼字符串。
   - **结果**：每笔从 5622 条降到 3137 条，耗时从 0.97 µs 降到 0.56 µs。

## 5. 另外两个工具：helgrind 和 massif {#others}

1. **helgrind：查数据竞争**。两个线程不加锁地做 `++counter`，它会报出两边各在哪一行：

   ```text
   Possible data race during read of size 4 at 0x60215C by thread #3
   Locks held: none
      at 0x400A6F: work() (race.cpp:4)
   This conflicts with a previous write of size 4 by thread #2
   ```

   - **它只认 pthread 的锁和条件变量**：用原子变量自己实现的同步它看不懂，所以无锁代码会有很多误报。
   - **所以优先用 [TSan](/zh/ref/sanitizers/#tsan)**：更快，也认得原子操作。

2. **massif：看堆内存怎么涨**。`valgrind --tool=massif ./prog` 之后用 `ms_print` 看，它画出堆的大小随时间的曲线，并列出最高点时内存是谁分配的。

## 6. 常见的坑 {#pitfalls}

- **报告里没有行号，还有一堆 debug info 警告**：gcc 11 起默认生成 DWARF 5 调试信息，老版本的 valgrind 读不懂，3.15 就是这样。编译时改用 `-gdwarf-4`。
- **用 `-O0` 或 `-O1` 查内存错误**：优化级别高了，行号不准，未初始化的误报也会变多。
- **用 `-O2`、`-O3` 数指令**：callgrind 要数线上用的那个版本，不能换成调试版本。
- **数据量调小**：会慢几十倍，跑线上 1/10 的量就够，再除以次数。
- **遇到不认识的指令，程序会收到 SIGILL**：手册写明 x86-64 支持到 AVX2，在支持 AVX-512 的机器上用 `-march=native` 编译就容易碰到，换成 `-march=haswell` 这类再查。

## 7. 什么问题用什么工具 {#choose}

| 想知道什么 | 用什么 |
|---|---|
| 时间花在哪个函数、哪条指令 | [perf](/zh/posts/low-latency-perf-profiling/) |
| 真实的 IPC 和缓存缺失 | perf，要有硬件计数器 |
| 一个函数执行了多少条指令，改动后少了没有 | callgrind |
| 没有硬件计数器时，为什么这个函数慢 | perf 加 callgrind，看比值 |
| 越界、释放后使用 | ASan |
| 未初始化的值，或者只有二进制 | memcheck |
| 数据竞争 | TSan |
| 内存一直涨 | massif |
