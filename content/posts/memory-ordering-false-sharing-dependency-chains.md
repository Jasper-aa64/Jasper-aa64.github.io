---
title: "Trading System Notes #2: Memory Ordering and Cache Lines"
date: 2026-09-15
lastmod: 2026-12-04
slug: "memory-ordering-false-sharing-dependency-chains"
description: "Which results count as thread-unsafe (not sequentially consistent), and why SC does not need every instruction to be seq_cst; why the store buffer makes your own writes invisible to other cores, why x86 forbids three reorderings and allows one, how release/acquire buys back just enough order, why false sharing is a completely different problem from a stale read, and why loop unrolling has an optimal accumulator count."
summary: "The store buffer and the cache-coherence protocol are one piece of hardware, but they create two unrelated engineering problems. One is correctness: does a thread see the right value, in the right order — solved by memory_order and release/acquire pairing. The other is performance: how many cycles does touching shared or dependent data cost, even when every value read is already correct — solved by cache-line layout and instruction scheduling. Conflating the two is the single most common confusion in this part of systems programming."
chapter: 1
categories: [Systems]
tags: [cpp, memory-model, atomics, cache-coherence, false-sharing, mesi, x86, hft, low-latency, pipelining]
toc: true
homepage: false
math: true
---

Thread A writes `data = 42` and then `ready = 1`. Thread B sees `ready == 1` and then reads `data`. Is it guaranteed to get 42? Now a second, very different question: two threads each increment their *own* counter, with no shared variable and no bug anywhere — so why does the loop run ten times slower when the two counters sit next to each other in one struct?

Both questions are answered by the same hardware — cores, 64-byte cache lines, the coherence protocol that keeps them consistent — and that's exactly why they get mixed up. "The cache line was invalidated and reloaded" appears in the explanation of both, for unrelated reasons. But they are different questions. The first is about **correctness**: is the value I read right? It has a yes-or-no answer, and the tool is the C++ memory model — `std::atomic`, `memory_order`, release/acquire. The second is about **performance**: assuming every value is already correct, how many cycles did it cost? It has no yes-or-no answer, only a number, and the tools are cache-line layout and instruction scheduling.

<!--
╔══════════════════════════════════════════════════════════════════╗
║  🖼  ILLUSTRATION  ——  One cache line, two questions             ║
╠══════════════════════════════════════════════════════════════════╣
║                                                                  ║
║  Academic graphite pencil illustration on clean white paper.     ║
║  16:9. Precise technical linework, careful cross-hatching for    ║
║  shading and depth. Monochrome graphite only — no color, no      ║
║  watercolor, no graph-paper grid. Scientific-journal /           ║
║  textbook figure. NOT cartoon, NOT colorful.                     ║
║                                                                  ║
║  Topic: the same piece of hardware (a cache line) answers two    ║
║  completely unrelated engineering questions — is the value       ║
║  correct, and how many cycles did it cost.                       ║
║                                                                  ║
║  Main metaphor: a single precise rectangular data block labeled  ║
║  "CACHE LINE — 64 BYTES", drawn like a technical cross-section   ║
║  with faint byte divisions, sitting at the center. Two ruled     ║
║  callout lines branch off it to two different instruments on     ║
║  either side.                                                    ║
║                                                                  ║
║  Layout: single central object with two branching callouts       ║
║  (left/right symmetric).                                         ║
║                                                                  ║
║  Objects and labels:                                             ║
║   - center block: "CACHE LINE — 64 BYTES"                        ║
║   - left, a rubber inspection stamp stamping a checkmark onto a  ║
║     small ledger sheet: "CORRECT?" / "memory order /              ║
║     release-acquire"                                             ║
║   - right, a precise mechanical stopwatch/chronometer with a     ║
║     visible dial and sweep hand: "HOW MANY CYCLES?" / "layout /  ║
║     dependency chains"                                           ║
║   - thin dashed rule beneath the center block: "same hardware,   ║
║     two independent axes"                                        ║
║                                                                  ║
║  Title (top, large): "One Cache Line, Two Questions"             ║
║  Subtitle: "The same hardware answers two unrelated questions"   ║
║  Footer caption: "Correctness and performance are orthogonal —   ║
║  conflating them is the most common confusion in this part of    ║
║  systems programming."                                           ║
║                                                                  ║
║  All text in English. No Chinese characters. No color fills.     ║
║  No gradients. Monochrome graphite only.                         ║
╚══════════════════════════════════════════════════════════════════╝
-->

![One cache line, two questions — a correctness stamp and a stopwatch pointed at the same 64-byte cache line](/images/memory-model-cache-line/two-axes.jpg)

This post keeps the two on separate tracks. The first question is what people usually call "not thread-safe": Part 1 defines which results count as wrong, Part 2 is where reordering physically comes from, and Part 3 goes through the memory orders one by one, each buying back just enough order. Part 4 crosses to the performance axis with false sharing — the point where the two usually get confused, so the difference is spelled out there. Part 5 stays on performance but changes resource, from cache lines to the pipeline's dependency chains.

---

## 1. What Thread-Unsafety Really Is: Which Results Count as Wrong {#thread-safety}

> The essence of thread-unsafety: the CPU counts a read or write as done before it takes effect on other cores, so without synchronization, different cores see them in different orders.

### 1.1 The Definition of Wrong: a Result That Is Not Sequentially Consistent {#sc}

**Sequential consistency** (SC): interleave each thread's instructions, each thread kept in its own program order, into a single timeline; execute them one at a time; every load reads the most recent store on that timeline. This is the model everyone has in mind when writing concurrent code.

1. **A single stale read is not wrong**
   - **Example**: A writes `data = 42`, B reads `data` and gets 0. The interleaving "B reads first, A writes later" explains it.
   - **SC does not promise that a store is seen immediately**: two operations with no agreed order may come in either order, as long as the whole result fits on one timeline.

2. **Only a result that no interleaving can explain is wrong**

   ```text
   // data and ready both start at 0
   Thread A: data = 42; ready = 1;
   Thread B: if (ready == 1) r = data;
   ```

   - **Under SC, seeing `ready == 1` guarantees reading 42**: in every interleaving `data = 42` comes before `ready = 1`, and B's load of `ready` comes before its load of `data`, so by the time B sees the new `ready`, `data` has long been written.
   - **On a real machine `r == 0` can happen**: a new flag with old data, a result no interleaving produces. ARM hardware does this (1.2); x86 hardware does not, but the compiler may still swap the two stores or the two loads (2.4).
   - **Consequence**: the contract "once you see the flag, the data is ready" breaks, and B carries on with data that was never finished. Queues, double buffers and run-once initialisation all publish data through this contract.
   - **Another impossible result**: two threads each write their own flag and then read the other's, and both read 0; this one happens on x86 too (2.3).

3. **The hardware is not at fault**
   - **The x86 and ARM memory models explicitly allow their reorderings**: "wrong" is relative to the SC that programmers assume. Where SC is needed, you buy it back with synchronization (1.4).

### 1.2 Why It Goes Wrong: an Operation Counts as Done Before It Takes Effect on Every Core {#no-order}

1. **The CPU counts an operation as done before it takes effect on every core**
   - **So the pipeline never stops for a cross-core round trip**: one cross-core confirmation takes tens of nanoseconds.
   - **Writer side**: the store goes into the store buffer, the instruction completes, and later instructions keep running (2.1).
   - **Reader side**: an invalidation goes into the invalidate queue and is ACKed at once; the line is actually invalidated later (2.2).

   <svg viewBox="0 0 760 430" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Time runs downward. Core A writes data = 42: (1) the store goes into the store buffer and counts as done; an invalidation is sent. (2) Core B puts it in its invalidate queue and ACKs at once. (3) Only after all ACKs does A write 42 into L1D, and only then can other cores see it; between (1) and (3) no other core can get 42. (4) B invalidates the line for data only when the request's turn comes; between (2) and (4) B reads data and gets the old 0." style="display:block;width:760px;max-width:100%;height:auto;margin:1em auto;font-family:ui-sans-serif,system-ui,'Segoe UI',sans-serif">
   <style>
   .gpbg { fill: #fbfaf7; }
   .gppn { fill: #ffffff; stroke: #d9d4c7; stroke-width: 1.5; }
   .gpsb { fill: #fff3c4; stroke: #c9a227; stroke-width: 1.4; }
   .gpq  { fill: #fbe3d4; stroke: #d0773f; stroke-width: 1.4; }
   .gpl1 { fill: #e3f0fb; stroke: #6aa7d8; stroke-width: 1.4; }
   .gpt  { fill: #1c1b18; font-size: 14px; font-weight: 700; }
   .gph  { fill: #1c1b18; font-size: 12.5px; font-weight: 700; }
   .gpm  { fill: #4a463d; font-size: 12px; }
   .gpr  { fill: #c84b3a; font-size: 12px; }
   .gprb { fill: #c84b3a; font-size: 12px; font-weight: 700; }
   .gplag { stroke: #c84b3a; stroke-width: 2; stroke-dasharray: 5 4; fill: none; }
   .gpin { stroke: #d0773f; stroke-width: 2.2; fill: none; }
   .gpak { stroke: #3f8f4a; stroke-width: 2.2; fill: none; }
   .gpil { fill: #d0773f; font-size: 12px; font-weight: 700; }
   .gpal { fill: #3f8f4a; font-size: 12px; font-weight: 700; }
   .gpah-in { fill: #d0773f; } .gpah-ak { fill: #3f8f4a; }
   :root:is([data-theme="dark"], [data-theme="black"]) .gpbg { fill: #17161b; }
   :root:is([data-theme="dark"], [data-theme="black"]) .gppn { fill: #201f26; stroke: #3a3945; }
   :root:is([data-theme="dark"], [data-theme="black"]) .gpsb { fill: #3a3216; stroke: #a8892a; }
   :root:is([data-theme="dark"], [data-theme="black"]) .gpq { fill: #3d2618; stroke: #c06b37; }
   :root:is([data-theme="dark"], [data-theme="black"]) .gpl1 { fill: #16263a; stroke: #3f78ad; }
   :root:is([data-theme="dark"], [data-theme="black"]) .gpt, :root:is([data-theme="dark"], [data-theme="black"]) .gph { fill: #e9e7ef; }
   :root:is([data-theme="dark"], [data-theme="black"]) .gpm { fill: #c3bfcc; }
   :root:is([data-theme="dark"], [data-theme="black"]) .gpr, :root:is([data-theme="dark"], [data-theme="black"]) .gprb { fill: #ff7b72; }
   :root:is([data-theme="dark"], [data-theme="black"]) .gplag { stroke: #ff7b72; }
   :root:is([data-theme="dark"], [data-theme="black"]) .gpin { stroke: #f0883e; }
   :root:is([data-theme="dark"], [data-theme="black"]) .gpah-in, :root:is([data-theme="dark"], [data-theme="black"]) .gpil { fill: #f0883e; }
   :root:is([data-theme="dark"], [data-theme="black"]) .gpak { stroke: #56c26a; }
   :root:is([data-theme="dark"], [data-theme="black"]) .gpah-ak, :root:is([data-theme="dark"], [data-theme="black"]) .gpal { fill: #56c26a; }
   </style>
   <defs>
   <marker id="gpin" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="gpah-in"/></marker>
   <marker id="gpak" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="gpah-ak"/></marker>
   </defs>
   <rect class="gpbg" x="0" y="0" width="760" height="430" rx="10"/>
   <text class="gpt" x="20" y="28">Both sides count it done first and take effect later (time runs down)</text>
   <rect class="gppn" x="20" y="40" width="280" height="376" rx="10"/>
   <rect class="gppn" x="460" y="40" width="280" height="376" rx="10"/>
   <text class="gph" x="36" y="62">Core A (writer)</text>
   <text class="gph" x="476" y="62">Core B (reader)</text>
   <rect class="gpsb" x="36" y="74" width="248" height="66" rx="6"/>
   <text class="gph" x="50" y="94">store buffer: data = 42</text>
   <text class="gpm" x="50" y="114">① the store counts as done here;</text>
   <text class="gpm" x="50" y="131">later instructions keep running</text>
   <path class="gplag" d="M52,146 V252"/>
   <text class="gprb" x="66" y="190">Meanwhile:</text>
   <text class="gpr" x="66" y="208">other cores cannot get 42</text>
   <rect class="gpl1" x="36" y="258" width="248" height="66" rx="6"/>
   <text class="gph" x="50" y="278">L1D: data = 42 (M)</text>
   <text class="gpm" x="50" y="298">③ written once all ACKs are in;</text>
   <text class="gpm" x="50" y="315">only now can other cores see 42</text>
   <rect class="gpl1" x="476" y="74" width="248" height="50" rx="6"/>
   <text class="gph" x="490" y="94">L1D: data = 0 (S)</text>
   <text class="gpm" x="490" y="114">B's old copy</text>
   <rect class="gpq" x="476" y="150" width="248" height="66" rx="6"/>
   <text class="gph" x="490" y="170">invalidate queue: inv data</text>
   <text class="gpm" x="490" y="190">② queued and ACKed at once;</text>
   <text class="gpm" x="490" y="207">invalidated only later</text>
   <path class="gplag" d="M492,222 V334"/>
   <text class="gprb" x="506" y="262">Meanwhile:</text>
   <text class="gpr" x="506" y="280">B reads data and gets the old 0</text>
   <text class="gpr" x="506" y="298">(the line is still marked S)</text>
   <rect class="gpl1" x="476" y="340" width="248" height="66" rx="6"/>
   <text class="gph" x="490" y="360">L1D: line for data invalid (I)</text>
   <text class="gpm" x="490" y="380">④ done when its turn comes;</text>
   <text class="gpm" x="490" y="397">the next load of data fetches 42</text>
   <path class="gpin" d="M286,118 L472,170" marker-end="url(#gpin)"/>
   <text class="gpil" x="380" y="134" text-anchor="middle">invalidate</text>
   <path class="gpak" d="M474,198 L290,274" marker-end="url(#gpak)"/>
   <text class="gpal" x="384" y="258" text-anchor="middle">ACK</text>
   </svg>

2. **So at one moment, different cores hold different versions of the same memory**
   - **While the store is still in the store buffer, the line's data lags behind**: A may already own the line (M), but the new value is not in L1D yet. Another core that reads gets the old value from A; only A itself gets the new value, forwarded from its store buffer.
   - **While the invalidation is still in the invalidate queue, the reader's state lags behind**: A has all its ACKs and is in M, yet B's copy is still marked S and still holds the old data. A load on B now reads that old copy.

3. **Each load looks reasonable alone; together they fit on no timeline**
   - **Walking through the example of 1.1 (ARM)**:
     - **The writer side reorders**: ARM's store buffer is not first-in-first-out, so `ready = 1` may reach the cache, and B, first.
     - **The reader side reorders**: the invalidation for `data` is still in B's invalidate queue, so B's load of `ready` gets the new value and its load of `data` gets the old copy in its own cache.
   - **The fix is to make it wait where it matters**: a release store waits until the stores before it are visible to other cores; loads after an acquire load cannot return anything older than it; seq_cst also waits for the store buffer to drain before loading (Part 3).

### 1.3 Three Symptoms: Atomicity, Visibility, Ordering {#three-bugs}

1. **Another thread slips into the middle of a read-modify-write (atomicity)**
   - **`++count` is three steps**: load into a register, add 1, store back. Two threads both read 5, each adds 1 and stores 6, and one increment is lost.
   - **Fix**: an atomic read-modify-write (`fetch_add`, a single `lock`-prefixed instruction on x86), or a lock (3.2).

2. **After a store, when other threads see it is undefined (visibility)**
   - **Both the writer's store buffer and the reader's invalidate queue delay it**: other cores see the store only after it leaves the store buffer and the invalidation is processed (1.2).
   - **The compiler may also hoist a load out of a loop**: then the loop never sees the store at all (2.4).
   - **Fix**: use `std::atomic`. The compiler can no longer hoist the load, so every iteration really loads; both buffers drain sooner or later, and the reader sees the store sooner or later.

3. **Stores are seen in a different order from the one they were made in (ordering)**
   - **The example is `data` and `ready` from 1.1**: B sees the new `ready` and the old `data`.
   - **Each buffer breaks one kind of order**: the store buffer lets a later load pass an earlier store (StoreLoad); the invalidate queue lets a later load return something older than an earlier load (LoadLoad). x86 keeps loads in order, so only StoreLoad is left; ARM shows both, and reorders stores too (2.3).
   - **Fix**: make `ready` a release store and an acquire load; the `data` A wrote before the release is guaranteed visible to B after the acquire (3.3).

### 1.4 SC Does Not Need Every Instruction to Be seq_cst: No Data Races Is Enough {#drf-sc}

**The fixes fall into two kinds: don't share, with each thread writing its own copy and the copies summed at the end; or synchronize. And synchronizing does not mean paying on every instruction.**

1. **Only shared memory accesses matter**
   - **Private data may be reordered freely**: registers, arithmetic, and variables only this thread touches can be reordered without any other thread noticing.

2. **Making every shared access a `seq_cst` atomic: enough, but expensive**
   - **Enough**: all `seq_cst` operations fall on one timeline every thread agrees on, which is SC (3.5).
   - **Expensive**: on x86 every store becomes an `xchg`, about 20–30 cycles; on ARM every load and store is an `ldar` / `stlr`. The compiler can no longer reorder those accesses either.

3. **The usual approach: no data races gives SC automatically (DRF-SC)**
   - **The C++ guarantee**: if every pair of conflicting accesses (a load and a store, or two stores) is ordered by synchronization, and the synchronization uses only locks or `seq_cst` atomics, the whole program behaves as if SC.
   - **Ordinary data need not be atomic**: two threads each `lock()`, modify a shared struct and `unlock()`; every field is a plain variable, and the result is still SC. A lock covers all three symptoms: locking and unlocking are themselves an acquire and a release.

4. **release / acquire alone does not give SC**
   - **It only guarantees that a matched pair sees each other's stores**: that is enough for `data` and `ready` in 1.1; but in the "each writes, then reads the other" example of 2.3, release stores and acquire loads still allow both to read 0. Forbidding store-then-load reordering takes `seq_cst` (3.5).

---

## 2. Correctness: Is the Value I Read Right?

### 2.1 The Store Buffer: Why Your Own Writes Lie to Everyone Else

Start with a fact that sounds wrong the first time you hear it: **when your thread executes `x = 1`, that write does not go to the cache.** It goes into a small, private, per-core structure called the **store buffer** — think of it as a notebook the core jots the write into before actually filing it away — and the instruction retires immediately. Your thread moves on to the next instruction without waiting.

Why does the hardware do this? Because actually committing a write to a cache line the core doesn't already own outright is expensive: the coherence protocol (MESI) has to send a **Request For Ownership (RFO)** to every other core that might be caching that line, wait for them to invalidate their copies, and only then let the write land. That round-trip is tens of nanoseconds. If the pipeline blocked on every store waiting for that, you'd throw away the entire point of having a pipeline. So the store buffer exists purely to **decouple "the instruction is done" from "the write is globally visible."** The instruction retires the moment it's queued in the notebook; the RFO and the actual cache update happen asynchronously, in the background, whenever the line shows up.

<svg viewBox="0 0 760 410" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="The store buffer sits between the execution units and L1D: a store is done once it enters the tail; the store at the head sends an invalidation to core 1, which queues it in its invalidate queue and ACKs at once; only after all ACKs arrive and the line is owned does the head store enter L1D. On x86 it drains in order, so ready follows data." style="max-width:100%;height:auto;font-family:ui-sans-serif,system-ui,'Segoe UI',sans-serif">
  <style>
    .sb-bg    { fill: #fbfaf7; }
    .sb-panel { fill: #ffffff; stroke: #d9d4c7; stroke-width: 1.5; }
    .sb-muted { fill: #6b6558; }
    .sb-core  { fill: #f1efe8; stroke: #c8c1ad; stroke-width: 1.2; }
    .sb-buf   { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.6; }
    .sb-inbox { fill: #f6ddd6; stroke: #c98a76; stroke-width: 1.6; }
    .sb-line  { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.2; }
    .sb-slot  { fill: #ffffff; stroke: #6f8f3f; stroke-width: 1.2; }
    .sb-empty { fill: none; stroke: #9db577; stroke-width: 1; stroke-dasharray: 4 3; }
    .sb-arrow { stroke: #8a8474; stroke-width: 2; fill: none; marker-end: url(#ahsb); }
    .sb-rfo   { stroke: #c15b3f; stroke-width: 2; fill: none; marker-end: url(#ahsb2); }
    .sb-title { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .sb-lbl   { fill: #3a372f; font-size: 11px; }
    .sb-cap   { fill: #6b6558; font-size: 10.5px; }
    .sb-red   { fill: #c15b3f; font-size: 10.5px; }
    .sb-gap   { fill: #c15b3f; font-size: 11px; font-weight: 700; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-panel { fill: #201f26; stroke: #3a3945; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-muted { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-core { fill: #2a2933; stroke: #47454f; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-buf { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-inbox { fill: #4a2f2c; stroke: #8f5a4c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-line { fill: #23262c; stroke: #3f4650; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-slot { fill: #201f26; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-empty { stroke: #5f7a3a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-arrow { stroke: #9a9384; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-rfo { stroke: #e0795b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-title { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-lbl { fill: #d7d3c8; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-cap { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-red { fill: #e0795b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sb-gap { fill: #e0795b; }
  </style>
  <defs>
    <marker id="ahsb" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0 0L10 5L0 10z" fill="#8a8474"/>
    </marker>
    <marker id="ahsb2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0 0L10 5L0 10z" fill="#c15b3f"/>
    </marker>
  </defs>
  <rect class="sb-bg" x="0" y="0" width="760" height="410" rx="10"/>
  <text class="sb-title" x="24" y="30">The store buffer sits between the pipeline and L1D: the head store waits for ACKs</text>
  <rect class="sb-panel" x="24" y="48" width="420" height="298" rx="8"/>
  <text class="sb-muted" x="40" y="70" font-size="12" font-weight="700">Core 0 (writer)</text>
  <rect class="sb-core" x="40" y="84" width="388" height="46" rx="6"/>
  <text class="sb-lbl" x="52" y="104" font-weight="700">Execution units (pipeline)</text>
  <text class="sb-cap" x="52" y="120">a store is done once it enters the tail; the next instruction runs</text>
  <path class="sb-arrow" d="M234 130 L234 152"/>
  <rect class="sb-buf" x="40" y="154" width="388" height="100" rx="6"/>
  <text class="sb-lbl" x="52" y="174" font-weight="700">store buffer (private, first in first out)</text>
  <rect class="sb-empty" x="56" y="186" width="80" height="34" rx="4"/>
  <rect class="sb-empty" x="148" y="186" width="80" height="34" rx="4"/>
  <rect class="sb-slot" x="240" y="186" width="80" height="34" rx="4"/>
  <text class="sb-lbl" x="280" y="207" text-anchor="middle">ready = 1</text>
  <rect class="sb-slot" x="332" y="186" width="80" height="34" rx="4" stroke-width="2"/>
  <text class="sb-lbl" x="372" y="207" text-anchor="middle" font-weight="700">data = 42</text>
  <text class="sb-cap" x="280" y="240" text-anchor="middle">newer</text>
  <text class="sb-cap" x="372" y="240" text-anchor="middle">head</text>
  <path class="sb-arrow" d="M372 254 L372 286"/>
  <rect class="sb-line" x="40" y="288" width="388" height="46" rx="6"/>
  <text class="sb-lbl" x="52" y="308" font-weight="700">L1D</text>
  <text class="sb-cap" x="52" y="324">the head store enters only once the line is owned (M)</text>
  <rect class="sb-panel" x="536" y="48" width="200" height="298" rx="8"/>
  <text class="sb-muted" x="552" y="70" font-size="12" font-weight="700">Core 1 (has a copy of data)</text>
  <path class="sb-rfo" d="M428 178 L550 178"/>
  <text class="sb-red" x="490" y="170" text-anchor="middle">invalidate</text>
  <path class="sb-arrow" d="M552 204 L430 204"/>
  <text class="sb-cap" x="490" y="222" text-anchor="middle">ACK</text>
  <rect class="sb-inbox" x="552" y="154" width="168" height="62" rx="6"/>
  <text class="sb-lbl" x="564" y="178" font-weight="700">invalidate queue</text>
  <text class="sb-cap" x="564" y="198">ACK now, invalidate later</text>
  <path class="sb-arrow" d="M636 216 L636 286"/>
  <rect class="sb-line" x="552" y="288" width="168" height="46" rx="6"/>
  <text class="sb-lbl" x="564" y="308" font-weight="700">L1D</text>
  <text class="sb-cap" x="564" y="324">old copy of data → I</text>
  <text class="sb-gap" x="24" y="372">The pipeline never waits for ACKs; it stalls only when the store buffer is full.</text>
  <text class="sb-cap" x="24" y="392" font-size="11">On x86 it drains in order: ready goes in only after data, so no other core sees ready first.</text>
</svg>

> Figure: the store buffer is a queue between the execution units and L1D. A store retires once it enters the tail; the store at the head must have the other copies invalidated and collect every ACK before it enters L1D. What waits for ACKs is that store, not the pipeline; the pipeline stalls only when the queue is full.

This creates exactly one gap, and everything about memory ordering in this post is a consequence of it: **for some window of time — typically tens of nanoseconds, an eternity at 4+ GHz — a write has already "happened" from thread A's point of view, but no other core can see it yet, because it's still sitting in A's private notebook.**

Note the asymmetry carefully: thread A itself never notices this gap. If A writes `x` and then reads `x` again three instructions later, the CPU forwards the value straight out of the store buffer (called **store-to-load forwarding**, which section 5.4 comes back to) — A always sees its own writes in program order. The gap is only visible from *outside* — from any other core's perspective, there is a real, physical delay between "A's store instruction retired" and "the write is visible anywhere else." That delay is not a bug and not a compiler artifact; it is a direct, unavoidable consequence of buffering writes to survive at 4 GHz.

Everything from here is about that one gap: how it turns into a specific class of bugs (2.2–2.4), and how C++ gives you a vocabulary to close it exactly where you need to, and nowhere else (Part 3).

### 2.2 The Invalidate Queue: the Inbox on the Receiving Side

The store buffer explains why *A's* write is delayed. There's a mirror-image structure on the *receiving* side that explains why B might keep reading a stale value even after A's write has left the notebook and the RFO has arrived.

When core B's cache holds a line, and core A's RFO shows up asking to invalidate it, B doesn't have to process that invalidation instantly either. It can drop the message into an **invalidate queue** — an inbox — and send the acknowledgment back to A immediately, so A isn't blocked waiting for B. B then works through its inbox whenever it gets around to it. If B executes a load for that address *before* it has processed the pending invalidate sitting in its inbox, it can still read the old, stale cached value — even though, as far as the protocol is concerned, that line was already invalidated.

So there are now two independent buffering structures, one on each side of every cross-core write: the store buffer delays *publishing*, the invalidate queue delays *noticing*. Put together, they are the physical root cause of every kind of memory reordering you'll ever debug on a multi-core x86 box.

<svg viewBox="0 0 760 460" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Store buffer on the writing core and invalidate queue on the reading core create a visibility gap between a store retiring and the write becoming observable elsewhere" style="max-width:100%;height:auto;font-family:ui-sans-serif,system-ui,'Segoe UI',sans-serif">
  <style>
    .bg    { fill: #fbfaf7; }
    .panel { fill: #ffffff; stroke: #d9d4c7; stroke-width: 1.5; }
    .ink   { fill: #1c1b18; }
    .muted { fill: #6b6558; }
    .core  { fill: #f1efe8; stroke: #c8c1ad; stroke-width: 1.2; }
    .buf   { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.6; }
    .inbox { fill: #f6ddd6; stroke: #c98a76; stroke-width: 1.6; }
    .line  { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.2; }
    .arrow { stroke: #8a8474; stroke-width: 2; fill: none; marker-end: url(#ah); }
    .rfo   { stroke: #c15b3f; stroke-width: 2; fill: none; marker-end: url(#ah2); }
    .title { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .lbl   { fill: #3a372f; font-size: 11px; }
    .cap   { fill: #6b6558; font-size: 10.5px; }
    .gap   { fill: #c15b3f; font-size: 11px; font-weight: 700; }
      :root:is([data-theme="dark"], [data-theme="black"]) .bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .panel { fill: #201f26; stroke: #3a3945; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ink { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .muted { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .core { fill: #2a2933; stroke: #47454f; }
      :root:is([data-theme="dark"], [data-theme="black"]) .buf { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .inbox { fill: #4a2f2c; stroke: #8f5a4c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .line { fill: #23262c; stroke: #3f4650; }
      :root:is([data-theme="dark"], [data-theme="black"]) .arrow { stroke: #9a9384; }
      :root:is([data-theme="dark"], [data-theme="black"]) .rfo { stroke: #e0795b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .title { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .lbl { fill: #d7d3c8; }
      :root:is([data-theme="dark"], [data-theme="black"]) .cap { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .gap { fill: #e0795b; }
  </style>
  <defs>
    <marker id="ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0 0L10 5L0 10z" fill="#8a8474"/>
    </marker>
    <marker id="ah2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0 0L10 5L0 10z" fill="#c15b3f"/>
    </marker>
  </defs>
  <rect class="bg" x="0" y="0" width="760" height="460" rx="10"/>
  <text class="title" x="24" y="30">Why B can still read stale x after A's store has "retired"</text>
  <rect class="panel" x="24" y="48" width="320" height="230" rx="8"/>
  <text class="muted" x="40" y="70" font-size="12" font-weight="700">CORE A (writer)</text>
  <rect class="core" x="40" y="86" width="120" height="46" rx="6"/>
  <text class="lbl" x="50" y="106">x = 1</text>
  <text class="cap" x="50" y="122">store instruction</text>
  <rect class="buf" x="40" y="148" width="270" height="46" rx="6"/>
  <text class="lbl" x="50" y="168" font-weight="700">Store Buffer ("the notebook")</text>
  <text class="cap" x="50" y="184">x=1 queued — instruction retires HERE</text>
  <path class="arrow" d="M100 132 L100 148"/>
  <path class="rfo" d="M310 171 C 350 171, 372 200, 392 228"/>
  <text class="cap" x="316" y="214" fill="#c15b3f">RFO sent, async</text>
  <text class="gap" x="40" y="240">A already believes x=1 is done.</text>
  <text class="gap" x="40" y="256">No other core can see it yet.</text>
  <rect class="panel" x="416" y="48" width="320" height="230" rx="8"/>
  <text class="muted" x="432" y="70" font-size="12" font-weight="700">CORE B (reader)</text>
  <rect class="inbox" x="432" y="86" width="270" height="46" rx="6"/>
  <text class="lbl" x="442" y="106" font-weight="700">Invalidate Queue ("the inbox")</text>
  <text class="cap" x="442" y="122">RFO for x sits here, ACKed immediately</text>
  <rect class="core" x="432" y="148" width="120" height="46" rx="6"/>
  <text class="lbl" x="442" y="168">read x</text>
  <text class="cap" x="442" y="184">may run before inbox is drained</text>
  <path class="arrow" d="M492 132 L492 148"/>
  <text class="gap" x="432" y="240">If B's load beats its own inbox,</text>
  <text class="gap" x="432" y="256">B still reads the OLD cached x.</text>
  <rect class="panel" x="220" y="300" width="320" height="140" rx="8"/>
  <text class="title" x="236" y="324" font-size="12.5">What closes this gap</text>
  <text class="cap" x="236" y="346" font-size="11">Nothing, by default — this gap is the hardware's normal behavior.</text>
  <text class="cap" x="236" y="364" font-size="11">x86-TSO forbids reordering it with other loads/stores to</text>
  <text class="cap" x="236" y="380" font-size="11">different addresses (StoreStore/LoadLoad/LoadStore) —</text>
  <text class="cap" x="236" y="396" font-size="11">but StoreLoad reordering, born from exactly this gap,</text>
  <text class="cap" x="236" y="412" font-size="11" font-weight="700">is the one x86 allows. Part 2 shows how to close it.</text>
</svg>

> Figure: A's store retires into its own store buffer instantly, but the RFO that actually claims the cache line is asynchronous. B's invalidate queue absorbs that RFO without stalling B's pipeline, which means a load that races ahead of B's own inbox can still observe the pre-write value. Both buffers exist for the same reason — don't stall the pipeline for a cross-core round trip — and together they are the entire physical cause of the four reorderings in 2.3.

Put the two buffers back on the whole chip and one store travels as below. The invalidation crosses the on-chip interconnect and goes only to cores whose caches hold the line, which the snoop filter next to L3 keeps track of; the new value is never pushed over, and the reader fetches it when it needs it. The step that goes wrong in the figure is the reader ACKing before it processes the invalidation, so it sees the new ready and still reads the old data: the later load returns something older than the earlier one, a load-load reordering. x86 forbids it (2.3) and ARM allows it, which is why an acquire on ARM takes a real instruction (3.3.3).

<iframe src="/maps/store-path.en.html" title="The store path, step by step" loading="lazy" scrolling="no" style="display:block;width:min(100%,860px);height:806px;overflow:hidden;margin:2.2em auto 0;border:1px solid var(--rule);border-radius:12px;background:transparent"></iframe>
<p style="text-align:center;font-size:.9em"><a href="/maps/store-path.en.html" target="_blank" rel="noopener">Open in a new window</a> · <a href="/images/ref/store-path.en.svg" target="_blank" rel="noopener">Static full figure</a></p>

### 2.3 Four Reorderings, and the One x86 Keeps

> **Essence: Reordering is about how this thread's loads and stores to different addresses look to other cores; a thread always sees its own accesses in program order**.

- **Same address: no memory order needed**: the CPU guarantees this thread reads what in-order execution would give.
- **Different addresses: x86 lets only StoreLoad through**: the hardware already stops the other three; ARM can do all four, so acquire, release and seq_cst have to stop them.

1. **A thread looking at itself: all four combinations on one address stay in program order**

   | Same address | How the CPU guarantees it |
   |---|---|
   | store → load | Store-to-load forwarding: the value is still in the store buffer, and the load takes it from there |
   | store → store | Stores to one address reach the cache in program order; x86's store buffer is FIFO anyway |
   | load → store | A store is written to the cache only after everything before it has retired, so the earlier load has long finished |
   | load → load | Out-of-order execution may run the later load first; the load queue checks it and replays it if the result is wrong |

2. **Other cores looking at you: the four reorderings across different addresses**

   | Reordering | Meaning | Allowed on x86? | What x86 relies on | What ARM needs |
   |---|---|---|---|---|
   | **LoadLoad** | two of your loads read memory out of order | No | A later load may read early, but if its line is invalidated by another core before it retires, the CPU flushes the pipeline and re-executes the load | acquire (`ldar`) |
   | **LoadStore** | a later store becomes visible before an earlier load completes | No | A store reaches the cache only after it retires, and the earlier load has already read | acquire on the load, or release on the store |
   | **StoreStore** | two of your stores become visible out of order | No | The store buffer is FIFO | release (`stlr`) |
   | **StoreLoad** | a later load runs before an earlier store becomes visible | **Yes** | Nothing stops it: the store is still in the store buffer while the later load has already read the cache | seq_cst |

3. **Three things that get mixed up**
   - **MESI alone doesn't give LoadLoad**: MESI only keeps one up-to-date value per line at a time and says nothing about which of two loads goes first; the load queue also has to replay a load whose line was invalidated.
   - **Forwarding is about store → load on one address**: not store → store.
   - **LoadStore doesn't need a read-modify-write**: x86 needs nothing, and on ARM one acquire or release is enough. A read-modify-write (`fetch_add` and the like) fuses a load and a store into one atomic operation, which is a different thing.

x86 uses a model called **TSO (Total Store Order)**, and the one-line summary of it is "forbid three, allow one." The forbidden three are guaranteed by hardware for free — a plain `mov` already has that ordering built in, no fence needed. The one that's allowed, StoreLoad, is *exactly* the store-buffer gap from 2.1 given a name: your store sits in the notebook while a subsequent load — to a different address — is free to run immediately, so from another core's point of view your load can appear to have completed before your earlier store did. This is the textbook cause of the classic "I set the flag, then checked another variable, and the other thread saw them in the wrong order" bug — and on x86 it is the *only* reordering you have to explicitly guard against; every other combination the hardware already forbids on its own.

### 2.4 A Bug the Hardware Can't See: the Compiler Got There First

Before blaming the CPU, check the compiler. This loop:

```cpp
while (ready == false) {}
```

looks like it polls memory every iteration. Without `volatile` or `std::atomic`, the compiler is free to assume nothing outside this thread can change `ready`, load it into a register exactly once, and rewrite the whole loop as:

```cpp
if (!ready) { while (true) {} }   // infinite loop — the load never happens again
```

This has *nothing to do with the CPU's memory model.* It's a pure compiler-level optimization, legal precisely because ordinary (non-atomic, non-volatile) memory carries no promise that another thread might be watching it. `volatile` stops the compiler from doing this — it forces a real load every iteration — but that's *all* it does. **`volatile` ≠ synchronization.** It says nothing about ordering relative to other memory operations, and nothing about the store-buffer/invalidate-queue gap from the last two sections. A `volatile bool` still lets a reader see a stale value for the full duration of that gap; it only guarantees the compiler won't hide the memory access from you while you wait. Fixing this loop for real needs `std::atomic<bool>`, which is next.

---

## 3. Memory Orders: No Reordering Where It Matters {#release-acquire}

Part 2 showed where reordering comes from: a write sits in the store buffer before other cores see it, invalidations queue up so a load can return a stale value, and the compiler moves code too. A `memory_order` tells the compiler and the CPU **which of these orderings must hold**. The sections below take the orders one at a time: what each guarantees, then what it costs on x86 and ARM.

### 3.1 The Six Orders at a Glance: What They Guarantee, What They Compile To {#mo-kinds}

**The stronger the order, the more reorderings it rules out; whether it costs anything depends on which reorderings the hardware already allows: x86 allows only store-then-load, so only `seq_cst` stores and read-modify-writes cost extra, while ARM allows all four, so acquire and release need dedicated instructions too**.

| Order | What it guarantees | x86-64 | ARMv8 |
|---|---|---|---|
| `relaxed` (3.2) | Only this variable itself: no tearing, and every thread sees its modifications in the same order; nothing about other variables | plain `mov` | plain `ldr` / `str` |
| `release` (store, 3.3) | Reads and writes before this store can't move after it | plain `mov` | `stlr` |
| `acquire` (load, 3.3) | Reads and writes after this load can't move before it | plain `mov` | `ldar` |
| `acq_rel` (RMW, 3.4) | Both, for `fetch_add`, CAS and the like | a `lock`-prefixed instruction, the same one relaxed RMWs use | `ldaddal` and other instructions with a/l suffixes |
| `seq_cst` (3.5) | On top of acquire/release, all `seq_cst` operations fall into one timeline every thread agrees on, so store-then-load can't reorder either; the default when no order is given | loads are plain `mov`, stores are `xchg` (or `mov` plus `mfence`) | `ldar` / `stlr` |
| `consume` | Discouraged; compilers treat it as `acquire` | as acquire | as acquire |

- **Release only constrains what comes before it, acquire only what comes after it**: a release store followed by an acquire load in the same thread is constrained by neither, and that's exactly the case 3.5 is about.
- **x86 allows only store-then-load reordering (2.3)**: the other three orderings release/acquire need come with every plain `mov`.

> **Easy to forget: leaving out the memory order means `seq_cst`, not `relaxed`**
>
> - **Operators count as leaving it out**: `x = v` and `++x` are both `seq_cst`.
> - **On x86 the cost is on stores**: a `store` compiles to `xchg`, about 20–30 cycles, while `relaxed` is a single `mov`.
> - **On the hot path, write the order on every atomic operation**: forgetting it only makes code slower, writing `relaxed` by mistake is what breaks it.

### 3.2 relaxed: Only the Variable Itself {#mo-relaxed}

**`relaxed` only guarantees things about this one variable: no tearing, every thread sees its modifications in the same order, and read-modify-writes don't lose updates; it says nothing about other variables, so it can't publish other data**.

- **Where it's enough: data for which a stale value isn't wrong**
  - **Statistics counters**: several threads `fetch_add(1, relaxed)`, and only the final total matters.
  - **Reading your own index**: in an SPSC queue the producer reads `write_idx_`, which only it writes, so it always reads the latest value (3.3.2).
  - **A CAS that only hands out slots**: the step in [#18](/posts/thread-safe-queue/) 2.1 where rte_ring claims `prod_head_`; the data travels through the release/acquire that follows.
- **Where it isn't: as a "the data is ready" flag**: if the producer writes the data and then stores the flag relaxed, a consumer that reads the flag relaxed can still read half-written data. That needs release/acquire from 3.3.
- **Cost**: loads and stores are plain instructions on both x86 and ARM; an RMW on x86 is still a `lock` instruction, exactly as expensive as acq_rel (3.4).

### 3.3 release / acquire: Paired Up, Another Thread Sees Your Writes {#mo-ra}

**A release store and an acquire load pair up on the same variable when the acquire reads exactly the value that release wrote: then everything the writer did before the release is visible to everything the reader does after the acquire; without that pairing, nothing is guaranteed**.

#### 3.3.1 Three Rules: Do You See Another Thread's Writes? {#mo-pubsub}

> 1. **Within one thread, what's written first happens first.** This only counts for that thread; it says nothing about when another thread sees it.
> 2. **If B's acquire load reads exactly the value A's release store wrote, everything A did before that store is visible to everything B does after that load.** This is the only way another thread gets to use the order inside A.
> 3. **Beyond that, nobody promises when you'll see another thread's writes.**

**Rule 2 needs a pairing, and both conditions must hold**: the same atomic variable, and the acquire reads the very value that release wrote. Reading an older value means no pairing. Being atomic isn't enough either: atomic only means no tearing, and the variable still falls under rule 3.

The standard use is publish/subscribe, and the other variables don't need to be atomic:

```cpp
struct SPSCFlag {
  std::atomic<bool> ready{false};
  int payload = 0;   // ordinary int, doesn't need to be atomic
};

// producer thread
void publish(SPSCFlag &f, int value) noexcept {
  f.payload = value;                                 // 1. plain write
  f.ready.store(true, std::memory_order_release);    // 2. release: 1 is done
}

// consumer thread
auto try_consume(SPSCFlag &f) noexcept -> std::optional<int> {
  if (f.ready.load(std::memory_order_acquire)) {     // 3. acquire: paired with 2
    return f.payload;                                // 4. guaranteed to see step 1's value
  }
  return std::nullopt;
}
```

`payload` gets across safely because of the shape of the code: **read the flag first, use the data only if the flag was read, and don't touch it otherwise.** If the flag was read, rule 2 applies; if not, the data isn't touched.

Back to the example from the animation in 2.2, now with a release store to `ready` and an acquire load of it. The hardware has the same two buffers; **the only additions are the two ordering constraints in steps 2 and 6**, one for the writer and one for the reader.

<iframe src="/maps/release-acquire.en.html" title="release / acquire, step by step" loading="lazy" scrolling="no" style="display:block;width:min(100%,860px);height:806px;overflow:hidden;margin:2.2em auto 0;border:1px solid var(--rule);border-radius:12px;background:transparent"></iframe>
<p style="text-align:center;font-size:.9em"><a href="/maps/release-acquire.en.html" target="_blank" rel="noopener">Open in a new window</a></p>

#### 3.3.2 Drawing It to Analyze Code {#mo-edges}

Put both threads' code side by side and draw rule 1 as vertical edges and rule 2 as horizontal edges (only where a pairing happens). If you can walk from the other thread's write along vertical, horizontal and vertical edges, you see it; if you can't, rule 3 applies.

> **The procedure: ask one question, would a stale value be wrong?**
>
> 1. **List the data used across threads**, and ask for each: would reading a stale value be wrong?
> 2. **If not**: leave it alone; `relaxed` is enough.
> 3. **If so**: the code must be "use the data only after reading the flag", so the horizontal edge is always there when the data is used.
> - **Two kinds of mistakes show at a glance**: a horizontal edge with only one end means a missing release or a missing acquire; a write to be published drawn below the release, or a read to be used drawn above the acquire, is in the wrong place.
> - **The order in which an atomic itself was modified is not an edge**: another thread having changed the same atomic earlier only says the variable's value changed in that order, not that you can see the other memory it wrote.
> - **A CAS or `fetch_add` right after a release doesn't break the edge**: it writes on top of the previous value and counts as a continuation of that release; a plain `store` is a blind write and does break it.

**An SPSC ring**:

```cpp
template <class T, std::size_t N>   // N is a power of two
class SpscQueue {
    std::array<T, N> buf_;
    alignas(64) std::atomic<std::size_t> read_idx_{0};    // written only by the consumer
    alignas(64) std::atomic<std::size_t> write_idx_{0};   // written only by the producer
public:
    bool push(const T& x) {                                          // producer
        std::size_t w = write_idx_.load(std::memory_order_relaxed);  // own index
        if (w - read_idx_.load(std::memory_order_acquire) == N)      // continue only if a slot is free
            return false;
        buf_[w & (N - 1)] = x;                                       // write the slot
        write_idx_.store(w + 1, std::memory_order_release);          // publish
        return true;
    }
    bool pop(T& out) {                                               // consumer
        std::size_t r = read_idx_.load(std::memory_order_relaxed);   // own index
        if (r == write_idx_.load(std::memory_order_acquire))         // continue only if there's data
            return false;
        out = buf_[r & (N - 1)];                                     // read the slot
        read_idx_.store(r + 1, std::memory_order_release);           // hand the slot back
        return true;
    }
};
```

- **A stale index isn't wrong**: the queue just looks empty or full, and the caller tries again.
- **A stale slot is wrong**, and both places use the data only after reading the flag:
  - The consumer reads the slot only after seeing `write_idx_` beyond its own position: write slot →vertical→ release store of `write_idx_` →horizontal→ acquire load of it →vertical→ read slot.
  - The producer overwrites a slot only after `read_idx_` says it's free: read slot →vertical→ release store of `read_idx_` →horizontal→ acquire load of it →vertical→ overwrite slot.
- **Break one, lose one edge**: make the `write_idx_` release relaxed and the consumer may read a half-written slot; make the `read_idx_` pair relaxed and the producer may overwrite a slot that's still being read.

#### 3.3.3 Cost: Plain `mov` on x86, `ldar` / `stlr` on ARM {#cost}

**On x86, acquire and release compile to plain `mov`s because x86 already provides the orderings they need; ARM may do all four reorderings, so it needs the dedicated `ldar` and `stlr`**.

- **Why x86 charges nothing**: the store buffer is first in, first out, so writes become visible late but never out of order; loads that turn out to have read a line that was since invalidated are squashed and redone, so loads don't reorder either. Those are exactly the two orderings release/acquire need; a write becoming visible late doesn't matter, because the reader only uses the data after reading the flag.
- **Why ARM charges**: its store buffer isn't guaranteed to be first in, first out, and later loads may execute first, so it needs `ldar` and `stlr` (`dmb` barriers on ARMv7).
- **Code that happens to work on x86 reads stale values on ARM**: for instance, using `volatile` instead of `atomic` to pass data. The C++ memory model is specified by meaning, not by copying x86's behaviour, precisely so the same code is correct on both.

### 3.4 acq_rel: One Edge In, One Edge Out per Read-Modify-Write {#mo-acq-rel}

**`acq_rel` is only for read-modify-writes, and makes one operation both an acquire and a release: the read half receives the edge from threads that changed the variable before, and the write half hands what this thread did on to the threads that come after**.

A reference count: each thread decrements when it's done with the object, and whoever brings it to 0 deletes it.

```cpp
use(obj);
if (refs.fetch_sub(1, std::memory_order_acq_rel) == 1)
    delete obj;
```

- **Every decrement needs both halves**: nobody knows in advance who will reach 0. A thread that isn't last uses the release half to hand over what it did with the object; the one that is last uses the acquire half to receive what everyone else did.
- **Cost: on x86 it's as expensive as relaxed, and the money goes to the RMW itself**: x86 can only do an RMW with a `lock` instruction, and `lock` is itself a full barrier, about 20 cycles. The same `fetch_add` written relaxed or acq_rel compiles to the same `lock xadd`; switching to relaxed on x86 saves nothing and only drops the ordering guarantee. To save, do fewer RMWs, for example by giving each thread its own count.
- **Only on ARM does the order make a difference**: `ldadd` (relaxed), `ldadda` (acquire), `ldaddl` (release), `ldaddal` (acq_rel), or an `ldxr`/`stxr` loop with a/l suffixes.
- **Pairing doesn't care how long apart**: it only asks whether the acquire read the value that release wrote, so 100 years later still counts. An RMW is atomic and always reads the variable's previous write, so whatever the timing, all the `fetch_sub`s form one chain in modification order. A plain `store` in between breaks it there.
- **Pairing itself costs nothing extra**: each instruction enforces its order when it executes. A release doesn't drain the store buffer because someone reads later, and an acquire doesn't signal the writer. If the read comes much later, the earlier writes have long been visible to every core and the reader just reads.

### 3.5 seq_cst: Every Thread Agrees on One Timeline, Even Store-Then-Load {#mo-seq-cst}

**`seq_cst` is the strictest because it is the only ordering that orders things for every thread at once: all `seq_cst` operations fall into a single timeline that every thread agrees on, with each thread's own program order kept intact on it; release/acquire only order a pair of threads that meet on the same variable**.

Two threads each write their own variable and then read the other's, and what they need is **at least one of them reads 1**:

```cpp
// x = y = 0 at the start
// thread 1               // thread 2
x.store(1);   // ①        y.store(1);   // ③
r1 = y.load(); // ②       r2 = x.load(); // ④
```

- **Why the vertical edge doesn't help with release/acquire**: ① → ② only counts for thread 1 (rule 1). For thread 2 to see ①, there would have to be a path from ① to ④, and it stops at ②: ② is a load, and a load can't start a horizontal edge. In hardware terms, ① and ③ are still in their store buffers while ② and ④ have already read 0.
- **`seq_cst` makes each thread's order hold for every thread**: ① takes effect before ②, and ③ before ④. The four operations interleave in only 6 ways; whichever comes first is a store, the other thread's load comes after it and reads 1, so no interleaving gives two 0s.
- **Cost: on x86 only the store pays**: a `seq_cst` store compiles to `xchg`, which waits until the store buffer drains and the store is visible to every core, about 20–30 cycles; a `seq_cst` load is still a plain `mov`. `std::atomic` defaults to `seq_cst` when no order is given, so publish/subscribe code written without orders pays this for nothing.
- **ARMv8 charges nothing extra**: it forbids an `ldar` from passing an earlier `stlr`, which already rules out store-then-load, so `seq_cst` uses the same pair.
- **Publish/subscribe doesn't need it**: that pattern already uses the data only after reading the flag, and release/acquire is enough.

---

## 4. False Sharing: When Correctness Was Never the Question

This is where the two axes from the introduction split apart for good, so it's worth being explicit: **everything below can happen with code that is already 100% correct** — every read sees the right value, every `memory_order` is exactly right, there is no bug in the sense of Parts 1 and 2 at all. This is a pure performance problem, and no amount of atomics or fences fixes it.

### 4.1 The Unit of Coherence Is 64 Bytes, Not One Variable

The MESI protocol doesn't invalidate individual variables — it invalidates **cache lines**, and a line is a fixed 64 bytes on essentially every current x86 core. If two threads each own a completely unrelated `int`, and those two `int`s happen to land in the same 64-byte line — say, adjacent fields in a struct — then every write by thread A to *its* variable invalidates the *entire line*, including thread B's variable, forcing B to reload data it never asked to share. This is **false sharing**: the sharing is an accident of memory layout, not a real logical relationship between the two variables.

### 4.2 A Different Mechanism From a Stale Read — and Exactly Why

It's tempting to file this under "the invalidate-queue thing from 2.2" — same MESI messages, same cache lines, same vocabulary. That's the confusion this whole post is structured to head off. Line them up directly:

| | Stale read, 2.2 (correctness) | False sharing (performance) |
|---|---|---|
| What's being protected | *Is the value I read correct?* | *How many cycles did reading it cost?* |
| Failure mode | A stale read, once, in a specific ordering window | Repeated, ongoing exclusive-ownership hand-off, every write, forever |
| Fixed by | `memory_order` / release-acquire | Physical layout (`alignas`) |
| Happens with zero atomics? | No — needs a race on real shared data | **Yes** — two `int`s with no synchronization at all still false-share |
| Happens with perfect `memory_order`? | N/A, this *is* the fix | **Yes** — correct atomics do nothing to stop it |

That last row is the sharpest test: take two completely unrelated, unsynchronized `int` counters, each written only by its own thread, no atomics anywhere, no data race by any reasonable definition of the term — and they will still ping-pong if they share a cache line, because the *protocol* doesn't know or care that the two variables are logically unrelated; it only knows two different cores keep asking for exclusive ownership of the same 64 bytes. The stale-read mechanism requires an actual cross-thread dependency on a value. False sharing requires nothing but unlucky struct layout — it is entirely a statement about the physical cost of *ownership churn*, independent of whether any value was ever read incorrectly.

### 4.3 The Fix, and What It Doesn't Fix

```cpp
struct alignas(64) PaddedCounter {
  std::atomic<uint64_t> value{0};
  // padding is implicit: alignas(64) rounds sizeof() up to the next 64-byte boundary
};

PaddedCounter counters[num_threads];   // each counter now owns a whole cache line
```

`alignas(64)` (or the portable `std::hardware_destructive_interference_size` constant) forces each hot variable onto its own line, so writes from different threads no longer collide. But this only fixes *false* sharing — variables that shouldn't have been coupled in the first place. If multiple threads are genuinely, logically incrementing the *same* atomic counter, padding does nothing: that's **true sharing**, the line has to move because the data really is shared, and that cost is inherent to the algorithm, not a layout accident.

For true sharing that's still too hot, the standard mitigation (the pattern behind LMAX Disruptor-style designs) is to stop touching the shared line on every single operation: keep a **locally-cached copy** of the last-seen cursor/value, batch several operations against the local copy, and only re-synchronize against the real shared line periodically. You trade a bounded amount of staleness for a large reduction in cross-core traffic — conceptually the same "notebook" idea as the store buffer in 2.1, just applied deliberately at the application level instead of automatically by hardware.

### 4.4 A Third, Unrelated Problem Hiding in the Same Word: L3 and Intel CAT

One more distinction worth having on hand, because it uses the word "shared cache" and gets folded into "false sharing" conversations by accident: **L1 and L2 are private per core; L3 is architecturally shared across the whole socket, and that's normal and fine.** A hot L3 isn't a false-sharing problem — there's no coherence protocol churn from *sharing* L3, because sharing L3 was the design. The actual risk is **capacity contention**: an unrelated process on another core, with no logical connection to your program at all, can run through enough data to evict your working set out of the shared L3 purely by using up space — a "noisy neighbor," not a coherence problem. That's what **Intel CAT (Cache Allocation Technology)**, configured via `pqos`, is for: it partitions L3 into ways and reserves a guaranteed slice for your process, so a noisy neighbor can fill the rest of L3 as much as it wants without evicting your data. Three different problems, three different fixes: a stale read is an ordering problem (Part 2); ping-pong between two cooperating threads is a layout problem (Part 4); a hot shared L3 getting evicted by an unrelated process is a capacity problem CAT solves — none of the three fixes solve either of the other two.

---

## 5. Dependency Chains: You're Racing the Longest Chain, Not the Instruction Count

Same performance axis as Part 4, different resource: instead of "which cache line does this address belong to," this section is about "which instruction is the CPU's pipeline actually waiting on." The two-line summary: a modern core is superscalar and pipelined — it can have several instructions in flight simultaneously — but it can only start an instruction once every one of its inputs is ready. **The number of arithmetic operations in your code barely matters. The length of the longest dependency chain is what determines wall-clock time.**

### 5.1 Two Arrangements, Same Op Count, Different Cost

```cpp
// chained: every multiply/add depends on the one before it
double chained(double a, double b, double c, double d) {
  return ((a * b) + c) + d;   // one dependency chain: mul -> add -> add
}

// independent: the multiply is the only thing on the critical path
double parallel(double a, double b, double c, double d) {
  double sum = c + d;         // runs concurrently with the multiply below
  return (a * b) + sum;       // only 1 multiply + 1 add are actually chained
}
```

Same three operations, same result. `chained` forces the CPU to execute mul → add → add strictly in sequence — total latency is the *sum* of all three. `parallel` computes `c + d` and `a * b` at the same time (they don't depend on each other), so the critical path is only one multiply plus one add; the CPU finishes roughly a third faster despite doing "the same work." This is the whole game of instruction-level parallelism: **rearrange independent work so the pipeline can overlap it, instead of leaving accidental dependencies that force it to wait.**

The two things a pipeline actually stalls on are **data hazards** (the next instruction needs a value the previous one hasn't produced yet — everything in this section) and **control hazards** (a branch whose direction isn't known yet, which is what speculative and out-of-order execution are there to hide). Fixing data hazards comes down to three priorities: break unnecessary dependency chains, get data into registers instead of re-reading memory, and balance which execution ports different instruction types compete for.

### 5.2 A Trap in Priority One: Dependencies That Aren't Real

Some instructions — `popcnt`, `lzcnt`, `tzcnt` are the well-documented examples, on several Intel and AMD generations — treat their **destination register as an implicit input**, even though the result they compute never actually depends on the register's previous contents. The hardware doesn't know that; it just sees "this instruction reads register X," and a loop that reuses the same destination register every iteration ends up chained across iterations for no logical reason at all:

```asm
; false dependency: rax "depends" on its own stale value from last iteration,
; even though popcnt's result has nothing to do with rax's old contents
loop:
    popcnt rax, rbx
    ...
    jmp loop

; fix: zero the destination immediately before — the CPU's zeroing-idiom
; detector recognizes xor-self as "no real dependency" and breaks the chain
loop_fixed:
    xor eax, eax
    popcnt rax, rbx
    ...
    jmp loop_fixed
```

This is a narrow, specific erratum — not something you'll spot by reading source, because the false dependency lives in the microarchitecture, not in your code's logic. It's realistically a job for a profiler (`perf stat` counting stalled cycles against expectation) or a compiler that already knows the erratum list, not for eyeballing — the practical takeaway is knowing the *pattern* exists, so an unexplained stall on a chain that "shouldn't" be a chain has somewhere to point.

### 5.3 Priority One, Overused: Register Spills

Breaking dependency chains by hand — the fix in the very first code sample above, and the technique 5.5 pushes further — means creating more *independent* values in flight at once. Independent values need their own registers. x86-64 has 16 general-purpose architectural registers. Unroll too aggressively, chase independence too far, and you run out: the compiler starts **spilling** the extra live values to the stack, which means the "fix" for a dependency stall quietly reintroduces memory traffic — the exact kind of cost priority one was trying to eliminate in the first place. It is a genuinely ironic failure mode: the technique for fixing stalls, used past the point the register file can hold, causes its own kind of stall.

### 5.4 Store-to-Load Forwarding: Back to the Store Buffer

Store-to-load forwarding — mentioned in passing back in 2.1 — is why a store followed immediately by a load to the same address doesn't have to round-trip through the cache: the CPU forwards the value straight out of the store buffer. It's a genuine latency win, but it has a strict physical requirement: **the load's address, width, and alignment have to line up exactly with a single buffered store entry.** Forwarding matches one specific record — it does not stitch together partial overlaps. A concrete failure case: write 4 bytes, then immediately read 8 bytes starting at the same address. The read isn't fully satisfied by any single buffered store, forwarding fails, and the load falls back to the slow path — waiting for the write to actually land in cache before it can be read back. The store buffer that made 2.1's writes cheap is the same structure that makes this shortcut possible, and the same structure whose width/alignment rules make the shortcut fail silently if you're not careful about it.

### 5.5 Turning "Break the Dependency Chain" Into a Formula

The `chained` vs. `parallel` example generalizes directly to loops: instead of one running accumulator (a single, fully serial dependency chain — one operation every `latency` cycles), split the accumulation across `K` independent accumulators and combine them once at the end.

```cpp
// naive: one accumulator, one fully serial dependency chain
double dot_serial(const double *a, const double *b, size_t n) {
  double acc = 0.0;
  for (size_t i = 0; i < n; ++i) acc += a[i] * b[i];   // each += waits on the last
  return acc;
}

// K independent accumulators, combined once — not every iteration
template <size_t K>
double dot_unrolled(const double *a, const double *b, size_t n) {
  double acc[K] = {};
  size_t i = 0;
  for (; i + K <= n; i += K)
    for (size_t k = 0; k < K; ++k)
      acc[k] += a[i + k] * b[i + k];        // K chains, no cross-iteration dependency
  for (; i < n; ++i) acc[0] += a[i] * b[i];  // remainder
  double total = 0.0;
  for (double v : acc) total += v;
  return total;
}
```

How large should `K` be? Exactly large enough to keep the execution ports fed while a single chain's `latency` is still in flight: **K = latency × throughput**, where throughput is how many of that operation the core can *issue* per cycle. For a fused multiply-add with 4-cycle latency and two FMA-capable ports (a fairly typical modern desktop/server core):

| K (accumulators) | cycles per element | ops/cycle achieved | vs. one-port ceiling |
|---|---|---|---|
| 1 | 4 (fully chained) | 0.25 | 25% |
| 4 | 4 | 1.0 | 100% — saturates one port |
| 8 | 4 | 2.0 | 200% — saturates both ports |
| 16 | 4 | 2.0 | no further gain — the ports, not the chain, are now the ceiling |

`K = 8` is the sweet spot here — enough independent work to hide the full 4-cycle latency behind both ports' throughput, with no benefit (and, per the register-spill trap above, real risk) in going further. This is a standard technique (the derivation is the same one Agner Fog's optimization manuals walk through for any latency/throughput pair), and the honest caveat that goes with it: this ceiling assumes the arithmetic units are the bottleneck. In practice, memory bandwidth or the number of load ports feeding data in can cap throughput first — this is exactly the **compute-bound vs. memory-bound** distinction at the heart of the **roofline model** — so the formula tells you the arithmetic ceiling, and `perf` tells you whether you actually reached it.

## In Practice {#in-practice}

False sharing from Part 4 and the dependency chains of Part 5 each match one card below ({{% bottleneck-ref "false-sharing" "num" %}}, {{% bottleneck-ref "serial-accumulator" "num" %}}): what perf shows, how to fix it, how to verify the fix.

{{% bottleneck "false-sharing" %}}

{{% bottleneck "serial-accumulator" %}}
