---
title: "Trading System Notes #22: The Compiler: Which Options to Turn On, and How to See What It Did"
date: 2026-11-09
lastmod: 2026-12-27
slug: "compiler-options-lto-linking"
description: "A compiler optimizes under the as-if rule: it transforms anything it can prove keeps observable behavior unchanged, and stops at floating-point associativity, pointer aliasing, and translation-unit boundaries. This post covers -O2 vs. -O3, semantic and floating-point flags, -march and AVX-512 downclocking, breaking file boundaries with LTO and PGO, shared-library PLT/GOT and semantic interposition costs, and verifying results with optimization reports and assembly."
summary: "Compiler optimizations are bounded by two walls: what the compiler cannot prove unchanged, and what translation units and dynamic linking hide from it. Pick the right optimization level and ISA, open cross-file visibility, remove dynamic-call indirection, and verify in the assembly."
chapter: 2
light: true
categories: [Systems]
tags: [cpp, gcc, compiler, optimization, lto, pgo, linking, hft, low-latency]
toc: true
math: false
---

Many hot-path micro-optimizations—constant folding, loop-invariant hoisting, small-function inlining, auto-vectorization—are transformations a modern compiler already knows how to do. When it skips them, it is usually bounded by one of two walls: **it cannot prove the result stays strictly identical for every valid input**, or **translation-unit and dynamic-linking boundaries hide the callee from its view**. Working effectively with the compiler comes down to four steps: choose the right optimization level and target ISA, open cross-file visibility, strip out shared-library indirection, and verify the emitted instructions.

---

## 1. What the Compiler Does and Where It Stops: The as-if Rule and Three Walls {#what-compiler-does}

> **The essence of compiler optimization: under the as-if rule, any transformation that preserves observable behavior for every valid input is allowed; if even one input could differ, the compiler must back off.**

1. **Four transformations mainstream compilers handle reliably on their own**
   - **Constant folding and propagation**: expressions like `3 * 4` are evaluated at compile time, substituted into downstream branches, and dead paths are pruned away.
   - **Common subexpression elimination (CSE) and loop-invariant code motion (LICM)**: identical subexpressions are computed once, and loop-invariant work is hoisted outside the loop.
   - **Strength reduction**: multiplies by constants become shifts and adds, and integer divides by constants become multiplies by a magic constant plus a shift ([#12](/posts/strength-reduction-arithmetic/)).
   - **Inlining, tail-call jumps, and devirtualization**: visible functions with acceptable cost are inlined, and virtual calls whose concrete type is known statically collapse into direct calls ([#8](/posts/crtp-static-polymorphism/)).

2. **Three walls where the compiler cannot prove equivalence**
   - **Floating-point arithmetic is not associative**: IEEE 754 rounds after every operation, so `(a + b) + c` and `a + (b + c)` can differ in the last bit. Without explicitly allowing reassociation, the compiler will not split a serial float sum into parallel SIMD lanes ([#9](/posts/loop-optimization/)).
   - **Pointer aliasing**: when storing to `a[i]`, if the compiler cannot prove `a` does not overlap `b`, it must either reload `b[i]` every iteration or insert a run-time address overlap check ([#10](/posts/pointer-memory-access/) Part 1).
   - **Translation-unit isolation**: each `.cpp` is compiled on its own. For a function declared in a header and defined in another `.cpp`, the compiler sees only the signature—it cannot inline the body and must assume the call might mutate globals (Part 4).

3. **Different compilers and versions differ mainly in aggressiveness**
   - **Typical differences**:
     - **Multiple accumulators**: Clang often splits an integer reduction into several independent accumulators to saturate instruction-level parallelism, whereas GCC usually leaves a single dependency chain ([memory latency and bandwidth special](/posts/low-latency-memory-latency-bandwidth/) 1.5.1).
     - **Loop unrolling**: Clang typically unrolls simple array loops more aggressively than GCC by default.
   - **After switching compilers or upgrading major versions, re-check the assembly of hot functions rather than assuming past optimizations still fire** (Part 6).

---

## 2. Optimization Levels and Semantic Flags: -O2 vs. -O3 and Flags That Change Results {#opt-levels}

### 2.1 The Real Boundary Between -O2 and -O3: Loop Transforms and Code Size {#o2-vs-o3}

| Level | Core optimizations enabled | Typical trade-off and role |
| --- | --- | --- |
| `-O0` | Almost none; variables stay on the stack in source order | Debugging only; several to tens of times slower than `-O2` |
| `-O2` | Inlining, conservative vectorization (`very-cheap`), strength reduction, DCE | Default production baseline; compact code that fits L1i |
| `-O3` | Adds aggressive loop transforms, `dynamic` vectorization, and constant cloning | Noticeably larger code; higher L1i and BTB pressure |
| `-Os` / `-Oz` | Optimizes for code size; suppresses wide unrolling and loop versioning | Useful for huge cold/warm paths limited by instruction cache |

1. **`-O2` already turns on almost every core optimization**
   - **`-Q --help=optimizers` prints the exact flag diff**: in GCC 16.2, `-O2` enables 145 optimizer flags and `-O3` enables 158—a difference of only 13 flags.
   - **Inlining and auto-vectorization do not require `-O3`**: `-finline-functions`, basic loop vectorization, SLP vectorization, and small-loop unrolling are already active at `-O2`.

2. **Two aggressive techniques `-O3` adds on top of `-O2`**
   - **Code-expanding loop transformations**:
     - **Loop unswitching (`-funswitch-loops`)**: hoists a loop-invariant `if` outside the loop by duplicating the loop into two versions.
     - **Loop restructuring**: includes loop interchange (`-floop-interchange`), loop distribution (`-ftree-loop-distribution`), loop peeling and splitting (`-fpeel-loops`, `-fsplit-loops`), and predictive commoning (`-fpredictive-commoning`).
     - **Constant-argument cloning (`-fipa-cp-clone`)**: clones specialized versions of functions for hot constant arguments.
   - **A higher-budget vectorization cost model**: `-O2` uses `very-cheap`, vectorizing only when no run-time aliasing check and no extra epilogue loop are needed. `-O3` switches to `dynamic`, which is willing to emit multi-version loops.

3. **Example: the same array add diverges between `-O2` and `-O3`**

   ```cpp
   void add(float* a, const float* b, const float* c, int n) {
     for (int i = 0; i < n; ++i) a[i] = b[i] + c[i];   // a may overlap b or c
   }
   ```

   - **At `-O2`, it does not vectorize**: `-fopt-info-vec-optimized` reports nothing. Because `a` may alias `b` or `c`, vectorizing requires a run-time pointer-range check that `very-cheap` refuses to pay for.
   - **At `-O3`, it emits a versioned loop**: the report prints `loop versioned for vectorization because of possible aliasing`. The compiler emits both a vector loop and a scalar fallback, comparing pointer ranges at run time.
   - **Adding `__restrict` to all three pointers lets `-O2` vectorize too**: you prove non-aliasing for the compiler, eliminating the run-time check so the cost drops within `very-cheap`.

4. **`-O3` is not automatically faster on a trading hot path**
   - **Code bloat can evict the hot path from L1i**: versioned loops and wide unrolling grow instruction footprints. Once a hot path spills out of the 32 KB L1 instruction cache, I-cache misses and branch target buffer (BTB) conflicts easily outweigh a few cycles saved inside a loop.
   - **Small loop microbenchmarks systematically flatter `-O3`**: a microbenchmark's tiny footprint always stays resident in L1i. Build both `-O2` and `-O3` binaries and compare latency distributions (P50, P99, P999) on full replay data ([#21](/posts/trading-system-latency-metrics/) 1.2).

### 2.2 Semantics-Preserving Hot-Path Flags vs. Result-Changing Math Flags {#semantic-flags}

1. **Flags that preserve numerical results and are commonly used on hot paths**
   - **`-fno-exceptions` and `-fno-rtti`**: zero-cost exceptions avoid branching on the non-throwing path, yet still emit unwind metadata and constrain instruction reordering across potentially throwing calls. Disabling them shrinks code and frees scheduling, provided no linked library relies on throwing exceptions.
   - **`-fomit-frame-pointer`**: enabled by default at `-O2`, freeing `rbp` as a general-purpose register. The trade-off is that `perf` cannot unwind via frame pointers and needs `perf record --call-graph dwarf`, or a profiling build with `-fno-omit-frame-pointer` ([perf special](/posts/low-latency-perf-profiling/) 2.2).
   - **`-g` does not alter generated instructions**: GCC guarantees identical machine code with or without `-g`. Production binaries can keep debug info or split it into a separate symbol file via `objcopy --only-keep-debug`.

2. **Flags that alter floating-point results must match between research and production**
   - **`-ffast-math` bundles several distinct relaxations of IEEE 754**:
     - **`-fassociative-math`**: permits reordering float adds and multiplies, unlocking SIMD reductions at the cost of last-bit rounding differences.
     - **`-ffinite-math-only`**: assumes NaN and Inf never occur, causing `std::isnan(x)` and `std::isinf(x)` to constant-fold to `false` and silently break guards.
     - **`-fno-math-errno`**: tells the compiler that `sqrt`, `log`, and similar functions do not need to set thread-local `errno` on domain errors. Enabling this alone preserves normal-input results while letting `sqrt` lower to a single `sqrtsd` instruction without a fallback branch into `libm`.
   - **FMA (fused multiply-add) contraction**: once `-march` enables FMA, the compiler defaults to `-ffp-contract=fast`, fusing `a * b + c` into one instruction with a single rounding step instead of two. When bit-for-bit parity with research is required, pass `-ffp-contract=off` explicitly.

---

## 3. Target Architecture ISA: -march Unlocks New Instructions and Ties You to a CPU Generation {#march}

| Option | Effect | Cross-machine portability |
| --- | --- | --- |
| No `-march` | Baseline x86-64 ISA only (up to SSE2) | Runs on any x86-64 CPU |
| `-march=native` | Enables every ISA extension on the build machine and tunes for it | High crash risk across hosts; local builds only |
| `-march=x86-64-v3` | Modern generic baseline including AVX2, FMA, and BMI2 | Runs on most servers from the last decade |
| `-march=icelake-server` / `znver4` | Exact match for a specific production CPU generation | Requires that generation or newer |
| `-mtune=<arch>` | Adjusts instruction scheduling only; emits no newer instructions | Preserves baseline ISA compatibility |

1. **Omitting `-march` leaves half of a modern CPU idle**
   - **The default baseline stops at SSE2**: to stay runnable on any x86-64 chip, GCC emits only 128-bit SSE2 instructions by default, leaving 256-bit AVX2, FMA, BMI, and POPCNT unused ([#15](/posts/simd-vectorization-intrinsics/) Part 1).

2. **Separate build-host thinking from production-host targeting**
   - **Pin an explicit model or ISA level for production**: CI build nodes and colocated trading servers often run different CPU generations, so `-march=native` quietly leaks build-machine instructions into the binary. Explicitly targeting `-march=icelake-server` (or `-march=x86-64-v3` across mixed fleets) avoids surprises.
   - **Keep `-mtune` distinct from `-march`**: `-mtune` only tunes instruction scheduling and unroll heuristics without emitting unsupported opcodes, whereas `-march=X` implies `-mtune=X`.

3. **The hidden deployment minefield: `SIGILL` does not fire at startup**
   - **The process crashes only when control flow first hits an unsupported opcode**: an AVX-512 binary launched on an AVX2 host can start cleanly and idle for hours, then die with `SIGILL` (illegal instruction) the moment a burst or cold branch executes the 512-bit instruction.
   - **Verify `/proc/cpuinfo` flags on production hosts before deploying**: if one binary must span CPU generations, select implementations at run time via CPUID dispatch ([#15](/posts/simd-vectorization-intrinsics/) 3.3).

4. **AVX-512 frequency downclocking on older Intel servers**
   - **Heavy 512-bit instructions drop core clocks**: on older Intel servers such as Skylake and Cascade Lake, heavy AVX-512 execution triggers power throttling that cuts core frequency by hundreds of MHz and takes roughly 1 ms to ramp back up, slowing down the scalar hot code that follows.
   - **Newer cores reduce the penalty significantly, but always measure locally**: Intel Ice Lake and newer, as well as AMD Zen 4, downclock far less; rely on measurements on your deployment hardware.
   - **Standard practice**: keep hot paths on 256-bit AVX2 or scalar code using `-mprefer-vector-width=256` (already GCC's default on many older Intel server targets), and isolate heavy 512-bit batch work onto dedicated cores.

---

## 4. Breaking Translation-Unit Walls: LTO, Header Inlining, and PGO {#lto}

> **The essence of LTO: defer lowering to machine code from compile time to link time so the optimizer can inspect the whole program at once.**

<a href="/images/compiler-options-lto-linking/lto-pipeline.en.svg" target="_blank" rel="noopener"><img src="/images/compiler-options-lto-linking/lto-pipeline.en.svg" alt="Top vs. bottom comparison: in separate compilation, strategy.cpp and book.cpp compile independently to machine-code .o files and ld only relocates addresses, leaving cross-file calls un-inlined; with LTO, .o files store GIMPLE or LLVM IR so the linker invokes whole-program cross-file inlining and dead-code elimination before emitting the final binary." loading="lazy" decoding="async"></a>

1. **Pain point: separate compilation cannot see across `.cpp` boundaries**
   - **Example**: `on_tick()` in `strategy.cpp` calls `best_bid()` in `book.cpp` on every tick, even though `best_bid()` is a one-line getter. While compiling `strategy.cpp`, the compiler sees only the header declaration and must emit a cross-file `call`.
   - **The real loss goes far beyond `call` and `ret`**: without seeing the body, the compiler cannot propagate constants at the call site, cannot hoist redundant loads out of loops, and must conservatively assume the callee could modify any global variable or heap memory, blocking a wide swath of surrounding optimizations.

2. **Three engineering ways to cross translation-unit boundaries**

   | Approach | Mechanism | Advantage | Trade-off |
   | --- | --- | --- | --- |
   | Header inlining (`inline` / in-class) | Define small functions directly in `.h` | Zero link-time overhead; precise hot-path control | Changing the body rebuilds all includers |
   | Full LTO (`-flto`) | `.o` stores IR; whole-program optimization at link time | Cross-file inlining and devirtualization without moving code | Slower links and high memory usage |
   | ThinLTO (`-flto=thin`, Clang) | Exchanges compact summaries; parallel per-module backends | Near Full-LTO gains with much faster incremental builds | A few multi-hop global optimizations trail Full LTO |

   - **Header inlining is the default workhorse in low-latency codebases**: putting hot one-liners (such as top-of-book accessors or wire-field decoders) directly in headers (in-class or marked `inline` for ODR linkage, see [#13](/posts/type-punning-calls-compiler-hints/#inline) 2.5) exposes the body to every caller without relying on link-time machinery.
   - **LTO covers large codebases and static-library boundaries**: passing `-flto` at both compile and link steps (GCC `-flto=auto` for parallel codegen; Clang `-flto=thin` for large builds) unlocks cross-file and cross-archive inlining, whole-program dead-code elimination, and cross-TU devirtualization.

3. **Filling the blind spot static analysis can never compute: PGO (Profile-Guided Optimization)**
   - **Static compilers cannot know true branch frequencies**: from source code alone, the compiler cannot tell whether an error check triggers 1% or 0.0001% of the time, so it guesses inline budgets and basic-block layout from heuristics.
   - **The three-step PGO workflow**:
     - **Instrumented run**: compile with `-fprofile-generate` and run on representative traffic to collect branch and call-edge counts (`.gcda` / `.profdata`).
     - **Feedback rebuild**: recompile with `-fprofile-use`. The compiler packs hot blocks tightly into `.text.hot`, pushes cold error handlers into `.text.unlikely` to improve L1i hit rate, concentrates inlining budget on truly hot edges, and can speculatively devirtualize frequent virtual calls.
     - **Sample-based alternatives**: when maintaining an instrumented build is inconvenient, AutoFDO or post-link optimizers like BOLT feed production `perf` hardware LBR samples directly into code layout.
   - **The classic trading-system PGO trap**: if training replays market data that rarely submits orders, the order-entry hot path records near-zero counts. The compiler then demotes it into the cold section and strips inlining, making live order latency worse. Always exercise order entry with dummy orders during profiling, or pass `-fprofile-partial-training` so unexercised code is not treated as cold ([#7](/posts/branch-prediction-branch-optimization/) 3.3).

---

## 5. Static vs. Dynamic Linking: PLT, GOT, and Semantic Interposition {#dynamic-linking}

> **The essence of shared-library call overhead: shared `.text` pages are read-only across processes, so the loader cannot patch call targets in place and must indirect through a per-process writable GOT.**

<a href="/images/compiler-options-lto-linking/plt-got-call.en.svg" target="_blank" rel="noopener"><img src="/images/compiler-options-lto-linking/plt-got-call.en.svg" alt="Three call paths compared: 1. static link or hidden symbol uses a direct call and can be inlined; 2. default shared-library call hops through a PLT stub to a per-process GOT, with the first call triggering _dl_runtime_resolve and a microsecond spike; 3. -fno-plt plus RTLD_NOW resolves GOT eagerly at startup and removes the PLT trampoline." loading="lazy" decoding="async"></a>

1. **Why calling into a `.so` is slower than static linking and blocks inlining**
   - **PLT and GOT add a memory load and an indirect jump**: shared libraries are compiled as position-independent code (`-fPIC`) and loaded at randomized ASLR addresses. A `call foo` in code jumps into a small read-only trampoline (**PLT**, procedure linkage table), which loads `foo`'s runtime address from the process-private **GOT** (global offset table) and performs an indirect jump.
   - **Default lazy binding creates a microsecond latency spike on the first call**: to speed up process startup, Linux defers symbol resolution by default. On the first call to `foo`, the GOT entry points into `_dl_runtime_resolve` in the dynamic linker, which walks symbol hash tables and patches the GOT. That one-time lookup takes microseconds—if it lands on the first live order, it blows up tail latency.
   - **Even intra-library calls are locked down by semantic interposition**: when `f()` and `g()` live in the same `.so` compiled with default `-fPIC` visibility, ELF permits `LD_PRELOAD` to override any exported symbol `g` at load time. Consequently, the compiler refuses to inline `g()` into `f()` and still routes the call through the PLT.

2. **Three tiers of fixes from cleanest to pragmatic**

   | Strategy | Key compile / link flags | Call path | Inlining allowed |
   | --- | --- | --- | --- |
   | Static-link the hot path | Build `.a` archives (or `-static`) + `-flto` | Direct `call`, no PLT / GOT | Yes, across libraries |
   | Tighten symbols inside `.so` | `-fvisibility=hidden`, `-fno-semantic-interposition` | Direct `call` inside the `.so` | Inside `.so` only |
   | Remove PLT & lazy binding across `.so` | `-fno-plt`, `-Wl,-z,now` or `dlopen(..., RTLD_NOW)` | Single GOT-indirect `call`, no first-call spike | No |

   - **Fix one—static-link the hot path**: compile market-data codecs, order books, and core utilities as static archives linked into the trading binary with LTO. Calls collapse to direct `call` instructions or vanish via inlining, which is the standard layout for ultra-low-latency processes.
   - **Fix two—tighten visibility when strategies must ship as `.so` plugins**: when strategies require dynamic loading, independent release cycles, or source isolation, compile with `-fvisibility=hidden` and mark only the narrow host-facing entry points with `__attribute__((visibility("default")))`. Internal helpers bypass the PLT and inline freely. If `LD_PRELOAD` interposition is not needed for exported symbols, add `-fno-semantic-interposition`.
   - **Fix three—resolve eagerly at startup and skip the PLT**: link with `-Wl,-z,now` (or pass `RTLD_NOW` to `dlopen`) so every symbol resolves at startup and missing symbols fail immediately rather than mid-session. Add `-fno-plt` so cross-library calls emit `call *foo@GOTPCREL(%rip)` directly through the GOT without a PLT stub, and cache function pointers returned by `dlsym` once during initialization.

---

## 6. Verifying What the Compiler Actually Did: Flags, Reports, Assembly, and Replay {#inspect}

Passing an optimization flag does not guarantee the optimization fired. Confirming compiler behavior requires a four-step loop: inspect flags, read reports, check assembly, and measure replay latency.

1. **Step one: query the exact enabled flags for your level and target**
   - **Command**: run `g++ -O2 -march=x86-64-v3 -Q --help=optimizers` to list every pass as `[enabled]` or `[disabled]` rather than relying on memory or stale docs (this is how the 145 vs. 158 counts in Section 2.1 were obtained).

2. **Step two: read optimization reports to see what fired and what was blocked**
   - **GCC flags**: `-fopt-info-vec-optimized` reports vectorized loops and `-fopt-info-vec-missed` prints the exact blocker (aliasing, loop-carried dependency, unknown trip count); `-fopt-info-inline` reports inlining decisions.
   - **Clang flags**: `-Rpass=loop-vectorize`, `-Rpass-missed=loop-vectorize`, and `-Rpass=inline` produce concise source-anchored remarks.

3. **Step three: inspect the assembly instead of trusting report wording**
   - **Standard tools**:
     - **Single-file iteration**: `g++ -O3 -march=x86-64-v3 -S -masm=intel foo.cpp` outputs readable Intel-syntax assembly, and Compiler Explorer (godbolt.org) makes side-by-side compiler and flag diffs effortless.
     - **Final binary verification (post-LTO)**: `objdump -d -C -M intel --no-show-raw-insn ./app` disassembles the linked binary so you can verify that cross-file inlining actually happened after LTO.
   - **Four signals to scan for in hot assembly**:
     - **Packed vector instructions vs. scalar fallback**: check for packed ops like `vaddps ymm0, ymm1, ymm2` rather than scalar `addss` / `vaddss`.
     - **Unexpected `call` instructions inside hot loops**: a missed inline or a forgotten `-fno-math-errno` sending `sqrt` into `libm` stands out immediately as a `call`.
     - **Frequent stack spills**: repeated reads and writes to `[rsp + ...]` inside a loop signal register pressure or over-unrolling that often degrades speed.
     - **Stray `@plt` suffixes**: when auditing shared libraries, searching for `@plt` immediately exposes calls still routing through trampolines.
   - **Example (report says vectorized, assembly stays serial)**: summing a `float` array without `-ffast-math` makes GCC 16 `-O3` print `loop vectorized`, yet the assembly still emits a serial chain of `vaddss` instructions to preserve strict left-to-right rounding ([#15](/posts/simd-vectorization-intrinsics/) 2.1).

4. **Step four: judge by `perf annotate` and full replay latency distributions**
   - **Cleaner assembly only proves fewer instructions, not faster execution on real microarchitecture**: run the linked binary on realistic replay traffic, inspect instruction-level stalls with `perf annotate` ([perf special](/posts/low-latency-perf-profiling/) 4.5), and keep or revert the flags based on P50, P99, and P999 latency.

5. **Supplying facts the compiler cannot prove (promise-based hints index)**
   - **Non-overlapping pointers**: `__restrict` ([#10](/posts/pointer-memory-access/) Part 1).
   - **Branch likelihood**: `[[likely]]`, `[[unlikely]]`, and `__builtin_expect` guide basic-block layout rather than the hardware predictor ([#7](/posts/branch-prediction-branch-optimization/) 3.1).
   - **Side-effect-free functions**: `__attribute__((const))` and `__attribute__((pure))` ([#11](/posts/rvo-pure-functions/)).
   - **Software prefetching**: `__builtin_prefetch` ([#14](/posts/prefetch-warmup-double-buffer/)).
   - **Every hint is an unchecked promise from the programmer**: the compiler performs no runtime validation, so violating a hint triggers undefined behavior and can silently corrupt results.
