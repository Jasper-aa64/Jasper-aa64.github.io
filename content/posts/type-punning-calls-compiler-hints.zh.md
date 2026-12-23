---
title: "交易系统笔记 #13：类型双关、函数调用与编译提示"
date: 2026-10-15
lastmod: 2026-12-23
slug: "type-punning-calls-compiler-hints"
description: "在 CPU 眼里内存是一排字节，在 C++ 里内存住着有类型、有生存期的对象：把字节流或 double 强转成别的指针去读，会违反对象生存期与严格别名，还会踩未对齐、填充与字节序四层坑；合法写法只有两类——拷进目标变量（memcpy、std::bit_cast、逐字节移位）或原地开启生存期（C++23 std::start_lifetime_as），编译后都是单条指令。后半讲调用约定、传值与 const&、尾调用优化、inline 链接规则和内联汇编。"
summary: "编译器能优化到什么程度，取决于它敢假设什么、看得见什么：C++ 内存模型里住的是有类型的对象，跨类型强转读的是不存在的对象；看不见函数体就照调用约定传参，展不展开由它估计，替它做的决定不一定对。"
chapter: 1
categories: [Systems]
tags: [cpp, type-punning, strict-aliasing, bit-cast, calling-convention, compiler-optimization, hft, low-latency]
toc: true
math: true
light: true
---

编译器能把代码优化到什么程度，取决于它敢假设什么、看得见什么。这一篇的两节各讲一件：

- **编译器假设类型不同的指针不指向同一块内存**：把收包缓冲区里的 8 个字节当成 `double` 读、把 `double` 的位当成整数改，用指针强转来写，编译器照这个假设优化，读到的可能是旧值（第 1 节）。
- **编译器看不见函数体时，只能按调用约定传参，并且往保守的方向假设**：传值还是传引用会差出几条指令，还可能挡住优化。看得见时，展不展开由编译器自己估计；`always_inline`、按函数改优化选项这类替它做的决定，有的反而让代码更慢（第 2 节）。

## 1. 类型双关与严格别名：硬件里是字节，C++ 里是对象 {#type-punning}

### 1.1 对象生存期与严格别名：为什么跨类型强转指针是 UB {#punning-need}

> **类型双关踩坑的本质：在 CPU 眼里内存是一排无类型的字节，在 C++ 抽象机里内存住着有类型、有生存期的对象，跨类型强转指针读的是一个不存在的对象**。

<svg viewBox="0 0 760 330" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="CPU 视角与 C++ 对象模型对照，以及严格别名的单向字节例外" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .bg{fill:#fbfaf7}.card{fill:#fff;stroke:#d6d1c4;stroke-width:1.2}.cell{fill:#eef1f4;stroke:#b9c2cc;stroke-width:1.1}.obj{fill:#e4f0e8;stroke:#4f8a65;stroke-width:1.4}.ok{fill:#e4f0e8;stroke:#4f8a65;stroke-width:1.3}.bad{fill:#f6ddd6;stroke:#c98a76;stroke-width:1.3}.src{fill:#f3f1ea;stroke:#bfb9aa;stroke-width:1.2}.ttl{fill:#1c1b18;font-size:14px;font-weight:700}.ink{fill:#1c1b18;font-size:13px}.muted{fill:#6b6558;font-size:12px}.code{fill:#1c1b18;font-size:12px;font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}.arr{stroke:#6b6558;stroke-width:1.5;fill:none}
    :root:is([data-theme="dark"],[data-theme="black"]) .bg{fill:#17161b}
    :root:is([data-theme="dark"],[data-theme="black"]) .card{fill:#201f26;stroke:#383645}
    :root:is([data-theme="dark"],[data-theme="black"]) .cell{fill:#262932;stroke:#424857}
    :root:is([data-theme="dark"],[data-theme="black"]) .obj{fill:#1f3528;stroke:#5ca376}
    :root:is([data-theme="dark"],[data-theme="black"]) .ok{fill:#1f3528;stroke:#5ca376}
    :root:is([data-theme="dark"],[data-theme="black"]) .bad{fill:#4a2f2c;stroke:#b06d5b}
    :root:is([data-theme="dark"],[data-theme="black"]) .src{fill:#26252e;stroke:#454254}
    :root:is([data-theme="dark"],[data-theme="black"]) .ttl,:root:is([data-theme="dark"],[data-theme="black"]) .ink,:root:is([data-theme="dark"],[data-theme="black"]) .code{fill:#e9e7ef}
    :root:is([data-theme="dark"],[data-theme="black"]) .muted{fill:#a19caf}
    :root:is([data-theme="dark"],[data-theme="black"]) .arr{stroke:#a19caf}
  </style>
  <rect class="bg" x="0" y="0" width="760" height="330" rx="10"/>
  <text class="ttl" x="24" y="28">同一块 8 字节内存：CPU 视角 vs C++ 对象模型</text>
  <rect class="card" x="24" y="42" width="344" height="96" rx="8"/>
  <text class="ink" x="38" y="64" font-weight="700">CPU / 硬件视角：无类型字节</text>
  <rect class="cell" x="38" y="74" width="36" height="28" rx="4"/><text class="code" x="48" y="92">b0</text>
  <rect class="cell" x="78" y="74" width="36" height="28" rx="4"/><text class="code" x="88" y="92">b1</text>
  <rect class="cell" x="118" y="74" width="36" height="28" rx="4"/><text class="code" x="128" y="92">b2</text>
  <rect class="cell" x="158" y="74" width="36" height="28" rx="4"/><text class="code" x="168" y="92">b3</text>
  <rect class="cell" x="198" y="74" width="36" height="28" rx="4"/><text class="code" x="208" y="92">b4</text>
  <rect class="cell" x="238" y="74" width="36" height="28" rx="4"/><text class="code" x="248" y="92">b5</text>
  <rect class="cell" x="278" y="74" width="36" height="28" rx="4"/><text class="code" x="288" y="92">b6</text>
  <rect class="cell" x="318" y="74" width="36" height="28" rx="4"/><text class="code" x="328" y="92">b7</text>
  <text class="muted" x="38" y="124">硬件没有类型标签，任何指令都能直接 load 这 8 字节</text>
  <rect class="card" x="392" y="42" width="344" height="96" rx="8"/>
  <text class="ink" x="406" y="64" font-weight="700">C++ 抽象机视角：存活对象 + 类型</text>
  <rect class="obj" x="406" y="74" width="316" height="28" rx="4"/>
  <text class="ink" x="424" y="93">当前存活对象：unsigned char[8]（或 double）</text>
  <text class="muted" x="406" y="124">同一地址某一刻只住着一种对象，访问规则绑定在它身上</text>
  <text class="ttl" x="24" y="168">跨类型访问规则：字节例外是单向的</text>
  <rect class="src" x="24" y="182" width="176" height="34" rx="6"/><text class="ink" x="38" y="204">任意对象 T（如 double）</text>
  <line class="arr" x1="200" y1="199" x2="454" y2="199"/><polygon points="454,195 462,199 454,203" fill="#6b6558"/>
  <text class="code" x="218" y="192">char* / unsigned char* / byte*</text>
  <rect class="ok" x="466" y="182" width="270" height="34" rx="6"/><text class="ink" x="480" y="204">合法：允许按字节观察任何对象</text>
  <rect class="src" x="24" y="228" width="176" height="34" rx="6"/><text class="ink" x="38" y="250">unsigned char[] 缓冲</text>
  <line class="arr" x1="200" y1="245" x2="454" y2="245"/><polygon points="454,241 462,245 454,249" fill="#6b6558"/>
  <text class="code" x="234" y="238">reinterpret_cast&lt;Header*&gt;</text>
  <rect class="bad" x="466" y="228" width="270" height="34" rx="6"/><text class="ink" x="480" y="250">UB：地址上无存活的 Header 对象</text>
  <rect class="src" x="24" y="274" width="176" height="34" rx="6"/><text class="ink" x="38" y="296">double 对象</text>
  <line class="arr" x1="200" y1="291" x2="454" y2="291"/><polygon points="454,287 462,291 454,295" fill="#6b6558"/>
  <text class="code" x="230" y="284">reinterpret_cast&lt;uint64_t*&gt;</text>
  <rect class="bad" x="466" y="274" width="270" height="34" rx="6"/><text class="ink" x="480" y="296">UB：违反严格别名，视作不重叠</text>
</svg>

1. **实际代码里最常踩坑的两种跨类型强转**

   ```cpp
   struct Header { uint32_t seq; uint16_t len; uint16_t type; };   // 8 字节包头

   void on_packet(const unsigned char* buf) {
       const Header* h = reinterpret_cast<const Header*>(buf);        // 1. 字节流强转结构体
       double px = *reinterpret_cast<const double*>(buf + 8);         // 2. 字节流强转标量
       handle(h->seq, h->type, px);
   }

   uint64_t hash_bits(double x) {
       return *reinterpret_cast<const uint64_t*>(&x) * 0x9E3779B97F4A7C15ull; // 3. double 强转整数
   }
   ```

   - **收包缓冲区强转成结构体或标量（注释 1、2）**：`recvmsg` 写进 `buf` 的是 `unsigned char` 数组，那块地址上从来没有开始过 `Header` 或 `double` 的对象生存期，强转指针解引用就是读一个不存在的对象。
   - **把 `double` 的位强转成 `uint64_t`（注释 3）**：`&x` 处存活的是 `double` 对象，拿 `uint64_t*` 去读违反严格别名规则。
   - **编译器不会替你兜底**：GCC 16.2 开 `-Wall` 实测只对注释 3 报 `dereferencing type-punned pointer will break strict-aliasing rules`，对参数传进来的 `buf`（注释 1、2）一声不吭，因为跨函数边界后编译器看不到 `buf` 原本存放的对象类型。

2. **严格别名规则的精确边界与“单向例外”**
   - **一个存活的 `T` 对象只允许通过几类左值访问**：`T` 本身（含 `const`、`volatile`）、`T` 对应的有符号或无符号整数类型，以及字节类型（`char`、`unsigned char`、`std::byte`）。
   - **字节类型例外只朝一个方向开**：
     - **对象 → 字节指针（合法）**：内存里确实存在一个已构造的 `double` 或 `Header`，标准规定每个对象天然自带底层字节表示，用 `unsigned char*` 读取它（序列化、算校验和、`memcpy`）完全合法；编译器对字节指针也保持保守，默认它可能别名任意对象，不会跨字节写把别的对象错留在寄存器里。
     - **字节数组 → 具体类型指针（UB）**：反过来把 `unsigned char[]` 强转成 `Header*` 并不在例外列表里——编译器对具体类型指针默认成立三条激进前提（不同类型互不重叠、满足 `alignof(T)` 对齐、地址上确实住着存活的 `T` 对象），如果允许任意字节缓冲直接强转解引用，这些优化前提会整体失效。
   - **`reinterpret_cast` 本身不违规，解引用才违规**：把指针转成别的类型再转回原类型后使用是合法的，真正触发 UB 的是通过不匹配类型的指针去读写内存。
   - **同类写法踩的是同一条规则**：
     - **用 `union` 读非活跃成员**：写入 `pun.f` 后读取 `pun.u` 在 C 里合法，在 C++ 里属于 UB（GCC 和 Clang 作为扩展支持，换编译器或开激进优化没有保证）。
     - **包一层辅助函数**：`bit_cast_ref<To>(ptr)` 内部如果写成 `*reinterpret_cast<const To*>(ptr)`，名字里带 `bit_cast` 也同样违规。

### 1.2 编译器为什么定这条规则：不重叠假设换来寄存器缓存和向量化 {#alias-rule}

1. **编译器靠类型断定两块内存不重叠**
   - **不同类型指针默认互不影响**：往 `uint64_t*` 写完数据，编译器就能确定没有任何 `double` 对象被修改，寄存器里的 `double` 不用回内存重读，循环边界和系数也能提到循环外完成向量化。
   - **和 `__restrict` 提供同类信息**：`__restrict` 需要手工承诺两个指针不重叠（[#10](/zh/posts/pointer-memory-access/)），严格别名由编译器按指针类型自动推导。
   - **字节指针写入会让编译器整体变保守**：因为 `char` 和 `unsigned char`（`uint8_t` 即 `unsigned char`）可以合法别名任何对象，热循环里通过 `uint8_t*` 写内存时，编译器不得不把其他指针指向的值每轮重新读回内存（实测见 [未定义行为 3.2](/zh/ref/undefined-behavior/#alias-benefit)）。

2. **违规后编译器仍按“不重叠”优化，直接返回寄存器旧值**

   ```cpp
   double alias(double* d, uint64_t* u) {
       *d = 1.0;
       *u = 0;          // 编译器认为 u 和 d 不指向同一对象
       return *d;       // 不重读内存，直接返回寄存器里的 1.0
   }
   ```

   ```text
   alias(double*, unsigned long long*):
       movsd   .LC0(%rip), %xmm0    # .LC0 = 1.0
       movsd   %xmm0, (%rdi)        # *d = 1.0
       movq    $0, (%rsi)           # *u = 0
       ret                          # 返回的仍是 %xmm0 里的 1.0
   ```

   - **写 `*u = 0` 后不会重新读 `*d`**：调用 `alias(&x, reinterpret_cast<uint64_t*>(&x))` 时，内存里的位已经被清零，实测 `-O2` 仍返回 1。
   - **同函数内偶尔跑对只是碰巧**：局部 `double x = 100;` 后紧跟 `*(uint64_t*)&x |= 0x8000000000000000;`，GCC `-O2` 实测能打印 −100（同时报 `'x' is used uninitialized`），因为编译器在同一函数里看出了两个指针同源；一旦隔了一层函数调用就会退化成上面的 `alias`。
   - **全局关掉这条规则代价很高**：加上 `-fno-strict-aliasing` 会让 `alias` 重新读内存（Linux 内核就是这样编译的），代价是上面所有依赖类型不重叠的寄存器复用和循环向量化一起消失。

### 1.3 两条合法写法：拷进目标变量，或原地开始生存期 {#alias-fix}

既然问题出在“目标地址上没有存活的 `T` 对象”，合法的绕行方式就只剩两条：要么把字节拷进一个真正声明出来的目标变量，要么在不动底层字节的前提下原地开启一个 `T` 对象的生存期。两条路在 `-O2` 下都不花钱。

1. **第一条路：拷进一个真正存活的目标变量（`std::memcpy`、`std::bit_cast`、逐字节移位）**
   - **为什么合法**：读源端走的是字节语义（字节类型允许读取任意对象），写目标端写进的是已经声明出来的真实对象（如 `uint64_t u`），全程访问的都是合法存活对象。
   - **同尺寸对象之间换解释优先用 `std::bit_cast`（C++20）**：它在编译期检查两边大小相等且可平凡拷贝，支持 `constexpr`；定长小拷贝和 `std::memcpy` 在 `-O2` 下生成同一条寄存器搬运指令。

   ```cpp
   uint64_t bits_memcpy(double x) { uint64_t u; std::memcpy(&u, &x, sizeof u); return u; }
   uint64_t bits_cast(double x)   { return std::bit_cast<uint64_t>(x); }
   ```

   ```text
   bits_memcpy(double):
       movq    %xmm0, %rax          # 浮点寄存器里的 64 位原样搬进整数寄存器
       ret
   bits_cast(double):
       movq    %xmm0, %rax
       ret
   ```

   - **从字节缓冲读大端整数：`std::memcpy` 和 `uint8_t*` 逐字节移位编译出完全相同的机器码**：

   ```cpp
   uint32_t read_be32_memcpy(const uint8_t* p) {
       uint32_t v;
       std::memcpy(&v, p, sizeof v);
       return std::byteswap(v);     // C++23，大端转小端
   }

   uint32_t read_be32_shift(const uint8_t* p) {
       return (uint32_t(p[0]) << 24) | (uint32_t(p[1]) << 16) |
              (uint32_t(p[2]) << 8)  | uint32_t(p[3]);
   }
   ```

   ```text
   read_be32_memcpy(unsigned char const*):   # Linux GCC 15.2 -std=c++23 -O2 实测
       movl    (%rdi), %eax
       bswap   %eax
       ret
   read_be32_shift(unsigned char const*):    # 64 位版本同样合成为 movq + bswap %rax
       movl    (%rdi), %eax
       bswap   %eax
       ret
   ```

   - **零额外开销、零对齐限制**：即使 `p` 落在奇数地址，这两种写法都不触发未对齐 UB，也不会调用库函数或逐字节循环，64 位逐字节移位版本在 Linux GCC 15.2 `-O2` 下同样实测折叠成单条 `movq (%rdi), %rax` 加 `bswap %rax`。

2. **第二条路：原地开启对象生存期，不动底层字节（C++23 `std::start_lifetime_as`）**
   - **原地转完之后，收包缓冲区还在吗**：
     - **物理内存和数组对象本身都在**：C++ 标准专门赋予 `unsigned char[]` / `std::byte[]` “提供存储空间（provides storage）”的角色。调 `std::start_lifetime_as<Header>(buf)` 时，数组 `buf` 的生存期不会结束，只是把其中那几字节的位置登记成一个嵌套存活的 `Header` 对象，底层比特一动不动。
     - **下一包来了照常复用**：下次 `recvmsg` 或 DMA 往 `buf` 覆盖写入新字节时，由于 `Header` 是平凡可析构的，旧对象的生存期自动结束、旧指针作废，缓冲区照常复用；对新包再调一次 `std::start_lifetime_as` 即可。
   - **为什么不能用 placement new**：在收包缓冲上写 `new (p) Header{}` 会值初始化把网卡收进来的字节清零，写 `new (p) Header`（默认初始化）在标准里会让标量成员变成未定值，读取仍是 UB。
   - **`std::start_lifetime_as<T>(p)` 只改抽象机的对象登记，不跑构造、不拷贝字节**：GCC 16.2 实测同样只编译成一条 4 字节 `mov`。

   ```cpp
   uint32_t seq_of(unsigned char* p) {
       return std::start_lifetime_as<Header>(p)->seq;   // 不动字节，仅在抽象机里开启 Header 生存期
   }
   ```

   - **它有三条硬前提，缺一条都不能用**：
     - **隐式生存期类型**：`T` 必须是隐式生存期类型（implicit-lifetime type）——对结构体而言，核心要求是**平凡可析构**（覆盖时无需调析构）且**至少有一个平凡构造函数**（无需跑构造逻辑）。
     - **地址已满足对齐**：指针 `p` 必须按 `alignof(T)` 对齐，未对齐地址传进去仍是 UB。
     - **内存布局与字节序完全一致**：缓冲区里的字节序和字段偏移必须与主机结构体定义逐字节吻合。
   - **不用拷贝，性能是不是真的更快**：
     - **小对象没有性能差距**：8 字节包头、几十字节的逐笔帧用 `memcpy` 或逐字节移位，`-O2` 下根本不产生拷贝，机器码和 `start_lifetime_as` 完全一致。
     - **大结构体稀疏读取才真更快**：面对几百上千字节的快照或共享内存大槽位，如果整块 `memcpy` 到栈上却只读其中一两个字段，编译器未必能消掉整块拷贝，会白搬内存并污染 L1 缓存行；原地拿指针只读目标字段，CPU 只加载真正访问的那一条缓存行（使用前检查宏 `__cpp_lib_start_lifetime_as`，GCC 16.2 的 libstdc++ 已支持）。

### 1.4 回到网络字节流：把收包缓冲强转成结构体不只踩严格别名 {#wire-struct}

把 `recvmsg` 收进来的字节流直接 `reinterpret_cast` 成协议结构体，即便加上 `-fno-strict-aliasing` 关掉严格别名，依然会撞上另外三层独立问题。

1. **对象生存期与严格别名（第一层）**
   - 收包缓冲区底层是 `uint8_t` 数组，地址上没有存活的协议结构体对象，直接强转即违反 1.1 的规则。

2. **内存未对齐（第二层，独立 UB）**
   - **本质同样是“硬件能扛不等于 C++ 允许”**：C++ 规定每个类型都有对齐要求 `alignof(T)`（如 `uint64_t` 为 8），指向 `T` 的指针实际地址必须满足 `address % alignof(T) == 0`；只要对不满足该条件的地址解引用 `T*`，就已经触发未对齐访问 UB。
   - **对照两个具体地址例子**：
     - **`double` 强转 `uint64_t*` 没有这一层 UB**：64 位平台上两者的 `alignof` 都是 8，正常声明的 `double x` 地址必然是 8 的倍数（例如 `0x1008`），满足 `0x1008 % 8 == 0`，只踩第一层的对象生存期与严格别名。
     - **`uint8_t*` 强转结构体或 `uint64_t*` 必然踩中**：`alignof(uint8_t) == 1` 只保证地址是 1 的倍数（任意奇偶地址都合法）。即便包头 `buf` 碰巧对齐在 `0x1000`，深交所 Binary 300192 委托帧总长 63 字节（奇数），帧内 8 字节序号落在 `buf + 10`（`0x100a`，`% 8 == 2`）、价格落在 `buf + 33`（`0x1021`，`% 8 == 1`）、同一 UDP 包的第 2 帧落在 `buf + 63`（`0x103f`，奇数地址）——强转成要求 4/8 字节对齐的指针解引用，立刻触发未对齐 UB。
   - **在 x86-64 上会怎么真出事故**（x86 普通标量 `mov` 虽然硬件容忍未对齐，但编译器仍按“指针必对齐”做优化）：
     - **自动向量化崩溃**：编译器信任 `uint64_t*` / `double*` 天然对齐，优化或向量化时可能发出要求 16 字节对齐的 `movaps` / `movdqa` 指令，落到未对齐地址立刻触发硬件异常崩溃；
     - **低位假设误优化**：编译器知道 8 字节对齐指针的低 3 位必为 0，可能把对齐检查直接折叠为常量或基于该假设做错误化简；
     - **跨平台与工具报错**：严格对齐架构直接触发 `SIGBUS`，UBSan 在测试阶段直接报错中止。连 `std::start_lifetime_as` 也要求地址对齐，无法绕过这一层。
   - **为什么 `memcpy` 和 `uint8_t*` 逐字节移位免疫这一层**：`alignof(uint8_t) == 1`，任何奇数偏移都是 1 的倍数；`memcpy` 按字节语义搬运，编译器不会对源指针做高对齐假设，只生成不要求对齐的加载指令。

3. **结构体填充（padding）与 `packed` 扩展的陷阱（第三层）**
   - 普通 C++ 结构体为了满足成员对齐，编译器会自动在字段之间插入填充字节，成员偏移与紧凑的网络协议线格式根本对不上。
   - 加上 `#pragma pack(1)` 或 `__attribute__((packed))` 虽然能去掉填充，但它是非标准扩展；一旦对 packed 成员取地址或传给接收 `const uint64_t&` 的函数（例如 `std::min` 或字节序转换包装函数），packed 属性会丢失，重新退化成未对齐引用 UB（GCC 专门提供 `-Waddress-of-packed-member` 警告）。

4. **大端字节序与业务字段换算（第四层）**
   - 深交所 Binary、Nasdaq ITCH 等协议的整数字段普遍采用网络字节序（大端），而 x86-64 是小端，强转完成后仍要对每个整数字段做 `bswap`。
   - 协议报文里还常混有定长 ASCII 证券代码（如 `"000001  "`）、定点小数缩放因子（如除以 100 换算成分和股）以及字符枚举校验，本来就必须逐字段解析；直接用 `memcpy` 或 `uint8_t*` 逐字节移位按偏移读出，指令数与 `packed` 强转完全一样，且零 UB、零扩展依赖。

5. **四种场景怎么选**

| 场景 | 正确写法 | 原因 |
|---|---|---|
| 两个已存在的同尺寸对象换位解释（如 `double` ↔ `uint64_t`） | `std::bit_cast`（C++20） | 编译期校验尺寸和平凡可拷贝，支持 `constexpr`，编译为单条寄存器搬运 |
| 网络包或文件流逐字段解码（不对齐、大端、含编码换算） | `std::memcpy` 或 `uint8_t*` 逐字节移位 | 无严格别名 UB、无对齐限制，`-O2` 下直接折叠成 `mov` + `bswap` |
| DMA 或共享内存里已对齐、本机字节序、布局一致的大结构体 | `std::start_lifetime_as`（C++23） | 零拷贝原地开启生存期，须同时满足对齐与隐式生存期前提 |
| 同一块内存存放多种互斥消息类型 | `std::variant`（见 1.6） | 带类型标签防止读错非活跃成员，访问编译为普通分支跳转 |

### 1.5 IEEE 754：改符号用不着双关 {#ieee754}

> **本质：double 的符号单独占最高位，所以取反、取绝对值都只是一次位运算**。

- **直接写数学式子就行**：`-x`、`std::fabs(x)` 编译器自己就编成位运算。
- **手写双关反而更长**：比直接写式子多两条指令。

- **64 位分三段**：最高 1 位是符号，接着 11 位是指数，剩下 52 位是尾数。它表示的值是：

$$x = (-1)^{s} \times 1.f \times 2^{\,e - 1023}$$

- **尾数前面默认有一个 1，不占位置**：存的只是 $1.f$ 里小数点后面的部分。
- **指数存的时候加了 1023（偏置）**：这样就不用存负数。
- **例子：100 存成 0x4059000000000000**：$100 = 1.5625 \times 2^{6}$，符号存 0；指数存 $6 + 1023 = 1029$，也就是 0x405；1.5625 写成二进制是 1.1001，尾数只存小数点后面的 1001，后面补 0。

<svg viewBox="0 0 760 196" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="100.0 这个 double 的 64 位：符号 1 位、指数 11 位、尾数 52 位" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .fbg   { fill: #fbfaf7; }
    .fs    { fill: #f6ddd6; stroke: #c98a76; stroke-width: 1.4; }
    .fe    { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.4; }
    .fm    { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.4; }
    .ink   { fill: #1c1b18; font-size: 13px; }
    .muted { fill: #6b6558; font-size: 12px; }
    .bits  { fill: #1c1b18; font-size: 15px; font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; }
    .ttl   { fill: #1c1b18; font-size: 14px; font-weight: 700; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fbg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fs { fill: #4a2f2c; stroke: #8f5a4c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fe { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fm { fill: #23262c; stroke: #3f4650; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ink { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .bits { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ttl { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .muted { fill: #a19caf; }
  </style>
  <rect class="fbg" x="0" y="0" width="760" height="196" rx="10"/>
  <text class="ttl" x="24" y="30">100.0 的 64 位（double，IEEE 754）</text>
  <text class="muted" x="40" y="58">第 63 位</text>
  <text class="muted" x="126" y="58">第 62–52 位</text>
  <text class="muted" x="362" y="58">第 51–0 位</text>
  <rect class="fs" x="40" y="66" width="80" height="58" rx="6"/>
  <rect class="fe" x="120" y="66" width="236" height="58" rx="6"/>
  <rect class="fm" x="356" y="66" width="364" height="58" rx="6"/>
  <text class="ink" x="52" y="86">符号</text>
  <text class="bits" x="74" y="112">0</text>
  <text class="ink" x="132" y="86">指数（11 位）</text>
  <text class="bits" x="132" y="112">100 0000 0101</text>
  <text class="ink" x="368" y="86">尾数（52 位）</text>
  <text class="bits" x="368" y="112">1001 0000 0000 … 0000</text>
  <text class="muted" x="40" y="150">0 → 正</text>
  <text class="muted" x="40" y="170">置 1 → 负</text>
  <text class="muted" x="132" y="150">0x405 = 1029</text>
  <text class="muted" x="132" y="170">1029 − 1023 = 6</text>
  <text class="muted" x="368" y="150">前面补上不存的 1：1.1001₂ = 1.5625</text>
  <text class="muted" x="368" y="170">1.5625 × 2⁶ = 100</text>
</svg>

- **只改最高位就是取反**：第 63 位置 1、别的位不动，得到 −100，也就是 0xC059000000000000。float 的结构一样，只是 1 + 8 + 23 位、偏置 127：2.0f 是 0x40000000，−2.0f 是 0xC0000000。
- **改符号、取绝对值，直接写数学式子**：

```cpp
double neg(double x)    { return -x; }
double absd(double x)   { return std::fabs(x); }
double negabs(double x) { return -std::fabs(x); }    // 把第 63 位置 1
```

```text
neg(double):
    xorpd   .LC1(%rip), %xmm0    # 和 0x8000000000000000 异或：符号位取反
    ret
absd(double):
    andpd   .LC2(%rip), %xmm0    # 和 0x7FFFFFFFFFFFFFFF 与：符号位清 0
    ret
negabs(double):
    orpd    .LC1(%rip), %xmm0    # 和 0x8000000000000000 或：符号位置 1
    ret
```

- **`-std::fabs(x)` 就是一条 `orpd`**：值一直待在浮点寄存器里。
- **手写 `bit_cast` 改位反而是三条**：`std::bit_cast<double>(std::bit_cast<uint64_t>(x) | 0x8000000000000000)` 实测编成 `movq` 搬进整数寄存器、`btsq` 置位、再 `movq` 搬回来。1.3 的写法留给数据本来就是字节、或者要的就是位本身的时候。

### 1.6 `std::variant`：union 不记得自己放的是什么，variant 记得 {#variant}

> **本质：union 不记得自己现在放的是哪种类型，`std::variant` 多存一个下标记住它**。

- **union 读错成员就是双关**：读的不是最后写入的那个成员，和 1.1 一样是未定义行为。
- **variant 的代价**：多几个字节，访问时按下标分派一次。

- **典型用途是行情消息**：一条消息可能是新增订单、撤单或成交，字段各不相同，放进同一块内存省地方。

```cpp
union U3 { int i; float f; std::array<char, 16> a; };    // 16 字节
using V3 = std::variant<int, float, std::array<char, 16>>; // 20 字节
```

- **variant 多了几个字节**：实测 `sizeof` 分别是 16 和 20，下标占 1 字节，再按 4 字节对齐补齐。
- **取错类型会抛异常**：`std::get<int>(v)` 在 `v` 里放的不是 `int` 时，抛 `std::bad_variant_access`。
- **按当前类型分发用 `std::visit`**：

```cpp
std::variant<int, float> v{42};
std::visit([](auto&& x) { std::cout << x << '\n'; }, v);
```

- **`std::visit` 不走虚函数**：编出来就是读下标、比较、跳到对应的分支，和手写 `switch` 一样。`std::variant<int, float, double>` 的 visit 实测是一条 `movzbl` 读下标，加两次 `cmp`。

## 2. 函数调用与内联：看不见函数体时怎么传参，看得见时谁决定展开 {#calls}

### 2.1 调用约定（calling convention）：参数先放寄存器 {#calling-convention}

> **本质：函数调不进去时，参数按调用约定放进固定的寄存器，函数被内联时就没有这一步**。

- **整数和指针参数**：Linux x86-64 上前 6 个依次放 `rdi`、`rsi`、`rdx`、`rcx`、`r8`、`r9`。
- **浮点参数**：前 8 个放 `xmm0` 到 `xmm7`。
- **放不下的才压栈**：从第 7 个整数参数、第 9 个浮点参数开始走栈。

- **函数被内联时，参数怎么传都无所谓**：编译器把函数体直接展开在调用的地方。
- **有几种情况调不进去**：函数定义在别的文件或库里，通过函数指针或虚函数调用，递归，或者函数太大、编译器不愿意展开。
- **调不进去时，参数按调用约定摆好**：Linux x86-64 用 System V 约定，前 6 个整数或指针参数依次放进 `rdi`、`rsi`、`rdx`、`rcx`、`r8`、`r9`，前 8 个浮点参数放进 `xmm0`–`xmm7`，放不下的才压栈。
- **返回值放在 `rax` 或 `xmm0`**：大的返回值走 [#11](/zh/posts/rvo-pure-functions/) 讲的那个隐藏地址。

### 2.2 小的传值，大的传 `const&` {#pass-by}

> **本质：调不进去时，放得进寄存器的按值传，拷一份很贵、寄存器也放不下的才传 `const&`**。

- **按引用传的是地址**：被调用的函数要多读一次内存。
- **调用方还得先把值存进栈里**：这样才有地址可传。

1. **按引用传一个 `int`，调用两边各多一步内存操作**

   下面的函数都标了 `noinline`，模拟调不进去的情况：

   ```cpp
   [[gnu::noinline]] int use_val(int x)        { return x * 3; }
   [[gnu::noinline]] int use_ref(const int& x) { return x * 3; }
   int call_val(int a) { return use_val(a + 1); }
   int call_ref(int a) { return use_ref(a + 1); }
   ```

   ```text
   use_val(int):
       leal    (%rdi,%rdi,2), %eax  # x 就在 %edi 里
       ret
   use_ref(int const&):
       movl    (%rdi), %eax         # 先按地址读出 x
       leal    (%rax,%rax,2), %eax
       ret
   call_val(int):
       addl    $1, %edi
       jmp     use_val(int)         # 参数已经在位，直接跳过去
   call_ref(int):
       subq    $16, %rsp            # 开一块栈
       addl    $1, %edi
       movl    %edi, 12(%rsp)       # 把 a + 1 存进栈里，才有地址
       leaq    12(%rsp), %rdi
       call    use_ref(int const&)
       addq    $16, %rsp
       ret
   ```

   - **按值传，值就在寄存器里**：`use_val` 直接拿 `%edi` 算，`call_val` 算完 `a + 1` 参数已经在位，一条 `jmp` 跳过去。
   - **按 `const int&` 传，传进去的是地址**：`use_ref` 要先读一次内存；`call_ref` 还得先开栈、把 `a + 1` 存进去，才有地址可传。

2. **结构体：不超过 16 字节的拆进寄存器，再大就在栈上复制一份**

   ```cpp
   struct Small { double px; int64_t qty; };              // 16 字节
   struct Big   { double px; int64_t qty; int64_t id; };  // 24 字节
   ```

   - **`f_small(Small)` 的两个字段分别从 `xmm0` 和 `rdi` 进来**：不超过 16 字节、能按字节拷贝的结构体，按值传时被拆进两个寄存器。
   - **`f_big(Big)` 从栈上读字段**：实测调用方先在栈上搭了一份 24 字节的副本。
   - **所以小东西按值传，拷一份很贵的传 `const&`**：标量、迭代器、`std::string_view`、`std::span` 按值传；`std::vector`、大结构体这种拷一份很贵、也放不进寄存器的，传 `const&`。

### 2.3 `const&` 还会挡住优化：编译器得假设它会变 {#const-ref-alias}

> **本质：按引用传进来的值，编译器得假设别的写操作可能改掉它，所以不敢一直放在寄存器里**。

- **`const` 只说这个引用不能拿来写**：它不承诺别的指针、别的线程不会改那块内存。
- **按值传就没这个问题**：传进来的是函数自己的副本，可以一直放在寄存器。

- **引用指向的值，可能被别的写操作改掉**：下面这个缩放函数，`f` 按引用传时，它可能就指向 `v` 里的某个元素，写一次 `v[i]` 就可能改了 `f`，所以每轮都要重新读。

```cpp
void scale_ref(double* v, int n, const double& f) { for (int i = 0; i < n; ++i) v[i] *= f; }
void scale_val(double* v, int n, double f)        { for (int i = 0; i < n; ++i) v[i] *= f; }
```

```text
scale_ref(double*, int, double const&):    # 循环部分
.L9:
    movsd   (%rdi), %xmm0
    mulsd   (%rdx), %xmm0        # 每轮重新从内存读 f
    addq    $8, %rdi
    movsd   %xmm0, -8(%rdi)
    cmpq    %rax, %rdi
    jne     .L9
scale_val(double*, int, double):           # 循环部分
.L13:
    movsd   (%rdi), %xmm0
    addq    $8, %rdi
    mulsd   %xmm1, %xmm0         # f 一直在寄存器 %xmm1 里
    movsd   %xmm0, -8(%rdi)
    cmpq    %rax, %rdi
    jne     .L13
```

- **多读的那一次多半命中 L1，单看不贵**：但它说明编译器不敢把 `f` 当成不变的值。
- **开 `-O3` 想向量化时，循环要先分版本**：GCC 的报告写着“因为可能重叠，循环先分了版本”，先插一段检查 `f` 和 `v` 重不重叠的代码，重叠就走慢的那份；`scale_val` 没有这一步。
- **这和 1.2 是同一个问题，只是类型帮不上忙**：严格别名让编译器按类型断定不重叠，可 `f` 和 `v` 都是 `double`，只有按值传（或者加 `__restrict`），编译器才能确定两者不重叠。
- **大对象照样传 `const&`，热循环里先拷一份要反复用的值**：几百字节的结构体按值传，拷贝比多读几次贵得多。循环前写一句 `const double k = f;`，循环里用 `k`：局部变量没人能改，GCC 实测只在循环前读一次 `f`，循环里一直用寄存器。

### 2.4 递归：尾调用编译器自己变循环 {#tail-call}

> **本质：递归调不进去，但尾调用（最后一步才调用自己）编译器会自己改成跳转**。

- **手写成循环多半是重复劳动**：编译器已经替你做了。

- **递归调不进去**：函数要调用自己，展开一层还有下一层。每次调用都要在栈上留返回地址、保存寄存器，递归太深还会把栈用完。
- **尾调用的开销，编译器自己会去掉**：函数最后一步才调用自己时（尾调用），调用完不用再回来做事，GCC 直接把这次调用变成一次跳转。前序遍历里遍历右子树的那次调用就是尾调用：

```cpp
void preorder(Node* root) {
    if (root) {
        visit(root);
        preorder(root->left);
        preorder(root->right);   // 最后一步：尾调用
    }
}
```

```text
.L30:                            # GCC -O2 编出来的最内层（节选）
    movq    %r14, %rdi
    call    visit(Node*)
    movq    8(%r14), %rdi        # root->left
    call    preorder(Node*)      # 左子树：真的递归调用
    movq    16(%r14), %r14       # root = root->right
    testq   %r14, %r14
    jne     .L30                 # 右子树：跳回开头，没有 call
```

- **GCC 还把递归往里展开了好几层**：所以手写“把尾递归改成循环”，多半是在重复编译器的工作。
- **真要彻底去掉递归，用固定大小的数组做显式栈**：别用 `std::stack`，它底下是 `std::deque`，要分配内存。
- **遍历树时，调用开销往往不是大头**：每走一步都要等下一个节点从内存里读回来，这是 [#10](/zh/posts/pointer-memory-access/) 讲的指针追逐；节点不在缓存里时，一步就是一次内存延迟。

### 2.5 `inline`：这个关键字管的是链接，不是内联 {#inline}

> **本质：`inline` 关键字一定生效的只有链接规则，展不展开由编译器按成本估计决定**。

- **链接规则**：同一个定义可以出现在多个 `.cpp` 里。
- **真要编译器听你的**：得用 `always_inline` 这类属性。

前面几节讲的都是调不进去的函数；函数被内联（展开）时，参数怎么摆都无所谓。`inline` 有两个含义，共用一个词：一个是语言规则，一定生效；一个是给编译器的提示，编译器可以不听。

1. **第一个含义：允许同一个定义在多个 `.cpp` 里各出现一次**
   - **函数定义写在头文件里，被两个 `.cpp` 包含，链接时就有两份同名定义**：链接器报 `multiple definition`，因为它不知道该留哪一份。
   - **标上 `inline`，就是告诉链接器这几份是同一个定义，留一份就行**：同一个头文件，GCC 16 实测不加 `inline` 链接报错，加了就通过。
   - **类里直接写出函数体的成员函数、函数模板，都隐式是 `inline`**：所以只有头文件的库（header-only）也能链接通过。
   - **C++17 的 `inline` 变量把这条规则扩展到全局变量**：头文件里写 `inline int counter = 0;`，所有 `.cpp` 用的都是同一个对象，实测两个 `.cpp` 里取到的地址相同。以前要在头文件里写 `extern` 声明，再挑一个 `.cpp` 写定义。

2. **第二个含义：建议编译器把调用处换成函数体，但编译器按自己的估计决定**
   - **展开省的不只是调用本身**：参数不用按 2.1 的约定摆，没有 `call` 和 `ret`。更值钱的是，展开以后函数体和调用处能放在一起优化：常量能传进去，分支能删掉，循环能向量化。
   - **`-O2` 起，编译器按自己的成本估计决定展不展开**：没标 `inline` 的小函数照样展开，标了的大函数照样不展开。看不见函数体的一定展不开，比如定义在别的 `.cpp` 里、又没开 LTO。
   - **所以同一个函数可能“必须标 `inline`，却没被展开”**：两个含义各管各的。

3. **真要编译器听你的：`always_inline`、`flatten`，以及反方向的 `noinline`**
   - **`__attribute__((always_inline))`**：这个函数在每个调用处都必须展开。用在 profile 过、确认编译器判断错了的小函数上。
   - **`__attribute__((flatten))`**：把这个函数里调用的函数，也尽量一层层展开进来。用在一条又小又热的调用链上。
   - **`noinline` 加 `cold`**：把很少走的错误处理挪出热函数（[#7](/zh/posts/branch-prediction-branch-optimization/)），省出来的是指令缓存。
   - **这几个都是 GCC 和 Clang 的扩展，不是标准 C++**。

4. **按函数改优化选项会挡住内联：`#pragma GCC optimize`**

   ```cpp
   #define HPC_FAST_BEGIN _Pragma("GCC push_options") \
   _Pragma("GCC optimize (\"O3,unroll-loops,associative-math,no-signed-zeros\")")
   #define HPC_FAST_END _Pragma("GCC pop_options")
   ```

   - **项目里常有这样一对宏，夹在中间的函数改用 `-O3`、展开循环、放开浮点加法的结合律**：效果是真的，一个 float 求和循环放进去，实测编成了 `addps` 向量加法，放在外面的同一个循环是一次加一个的 `addss`。浮点结合律放开以后结果会变，见 [#12 第 3.2 节](/zh/posts/strength-reduction-arithmetic/)。
   - **代价在内联：GCC 不把优化选项不同的函数互相内联**：区域里的函数调区域外的小函数，区域外的调区域里的，实测连一行的 `static inline` 函数都变成了真的 `call`。
   - **热路径上到处是这种小函数，包一层宏反而可能更慢**：取个字段、算个下标，每个都多一次调用，展开以后才有的常量传播、删分支也没了。
   - **GCC 文档对 `optimize` 属性说得直接：它只该用来调试，不适合放进生产代码**：要更激进的选项，就给整个文件或整个构建目标加编译选项。

5. **展开太多，热代码反而变慢：指令也占缓存**
   - **L1i 只有 32 KiB 左右，按缓存行装指令**：错误处理被展开进热函数，就算从不执行，它的指令字节也夹在热代码中间，把常跑的指令挤出 L1i。
   - **所以强制展开以后要用 perf 验**：看总耗时，再看 L1i 缺失（`L1-icache-load-misses`）有没有涨。

### 2.6 内联汇编：只写 C++ 表达不了的那几条指令 {#inline-asm}

> **本质：内联汇编只用来写 C++ 和 intrinsics 都表达不了的指令**。

- **编译器看不进汇编块**：优化到它的边界就断了。
- **约束写漏了会静默算错**：编译器以为那些寄存器没变，也不报错。

1. **能不写就不写**
   - **编译器看不进汇编块**：常量传播、寄存器分配，到汇编块的边界就断了。
   - **多数需求已经有现成的写法**：SIMD 有 intrinsics（[#15](/zh/posts/simd-vectorization-intrinsics/)），读 TSC 有 `__rdtsc()`，预取有 `__builtin_prefetch`。

2. **GNU 写法分四段，用冒号隔开：指令、输出、输入、会被改动的东西**

   ```cpp
   static inline uint64_t rdtsc() {
       uint32_t lo, hi;
       asm volatile("rdtsc" : "=a"(lo), "=d"(hi));   // 输出：eax → lo，edx → hi
       return (uint64_t)hi << 32 | lo;
   }
   ```

   - **约束告诉编译器值在哪个寄存器**：`"=a"` 是 `eax`，`"=d"` 是 `edx`，`=` 表示只写。这个函数和 `__rdtsc()` 读到的是同一个计数器（[#20](/zh/posts/tsc-latency-measurement/)）。
   - **第四段漏写，编译器会以为那些寄存器没变**：结果是错的，而且不报错。
   - **第四段写 `"memory"`，表示汇编块会读写内存**：编译器不能把前后的读写挪过它。一行指令都没有的 `asm volatile("" ::: "memory")`，就是常说的编译器屏障。
   - **`volatile` 不让编译器删掉或合并这个汇编块**：读 TSC 每次结果都不一样，不能当成没有副作用的计算。

3. **AVX 和老的 SSE 指令混着用，要在切换前加 `vzeroupper`**
   - **不加的话，CPU 要保存和恢复向量寄存器的高半部分**：每次几十个周期。
   - 怎么在 perf 里认出它、怎么修，见卡片 {{% bottleneck-ref "missing-vzeroupper" %}}。
