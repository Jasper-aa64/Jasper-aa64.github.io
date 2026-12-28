---
title: "Performance Optimization Skill: Workflow Evolution"
date: 2026-12-27
slug: "opt-skill-evolution"
description: "Treating the optimization workflow itself as an evolution line: starting from a naive AI edit-and-benchmark loop, tracing each real failure mode in plain language, how the rules changed, and which known gaps wait for the next revision."
weight: 8
toc: true
---

The two companion pages cover the framework's [current architecture and workflow](/projects/opt-skill-architecture/) and the [statistical modeling behind the promotion gate](/projects/promotion-gate-modeling/). This page tells the story of **how the workflow itself was forced to evolve**—in the order real projects broke it: what went wrong, why the old habit failed, what rule replaced it, and what gaps remain queued for the next revision.

> Core principle of an automated optimization workflow: the hard part is not getting the AI to write cleverer patches, but boxing measurement noise, missed bugs, and long-chat amnesia behind mechanical rules so every step can be audited and reproduced.

<svg viewBox="0 0 800 476" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Six-stage evolution of performance-optimization-skill: from Stage 0 naive AI score loop, through Stage 1 continuous line and two floors, Stage 2 fixed-round paired intervals and split machines, Stage 3 multiple-comparison correction and mutation gates, Stage 4 per-candidate session rotation and tiered verification (~1.1 to ~5.2 hyps/h), to Stage 5 four-layer funnel, TMA/Roofline, and low-latency tail gates." style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:ui-sans-serif,system-ui,'Segoe UI',sans-serif">
  <style>
    .ose-bg  { fill: #fbfaf7; }
    .ose-hdr { fill: #6b6558; font-size: 11.5px; font-weight: 700; }
    .ose-ln  { stroke: #b8b0a0; stroke-width: 1.5; fill: none; }
    .ose-s0  { fill: #f6ddd6; stroke: #c98a76; stroke-width: 1.3; }
    .ose-s1  { fill: #eef1f4; stroke: #9aa6b2; stroke-width: 1.3; }
    .ose-s2  { fill: #e3ecf7; stroke: #5b7fa6; stroke-width: 1.4; }
    .ose-s3  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.6; }
    .ose-s4  { fill: #f3efe6; stroke: #b8ab8c; stroke-width: 1.4; stroke-dasharray: 5 3; }
    .ose-box { fill: #ffffff; stroke: #dfd9cc; stroke-width: 1.1; }
    .ose-hd  { fill: #1c1b18; font-size: 12px; font-weight: 700; }
    .ose-t   { fill: #1c1b18; font-size: 11.5px; }
    .ose-mut { fill: #6b6558; font-size: 11px; }
    .ose-arr { stroke: #6b6558; stroke-width: 1.3; fill: none; }
    .ose-ah  { fill: #6b6558; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-bg  { fill: #17161b; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-hdr { fill: #a19caf; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-ln  { stroke: #555264; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-s0  { fill: #4a2f2c; stroke: #9e6253; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-s1  { fill: #23262c; stroke: #5a6470; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-s2  { fill: #1f2b3a; stroke: #769ec9; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-s3  { fill: #2c3a1d; stroke: #8fb257; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-s4  { fill: #2a2721; stroke: #8c7f64; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-box { fill: #201f26; stroke: #383642; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-hd  { fill: #e9e7ef; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-t   { fill: #e9e7ef; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-mut { fill: #a19caf; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-arr { stroke: #a19caf; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-ah  { fill: #a19caf; }
  </style>
  <rect class="ose-bg" width="800" height="476" rx="10"/>
  <text class="ose-hdr" x="20" y="30">Stage</text>
  <text class="ose-hdr" x="164" y="30">Real pain point hit in practice</text>
  <text class="ose-hdr" x="488" y="30">Fix and measured impact</text>
  <path class="ose-ln" d="M84 74V426"/>
  <rect class="ose-s0" x="18" y="44" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="68">S0 Start</text>
  <text class="ose-mut" x="28" y="88">Naive AI loop</text>
  <rect class="ose-box" x="162" y="44" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="68">Mistook noise for gains; weak unit tests;</text>
  <text class="ose-t" x="172" y="88">growing prompts forgot failed attempts</text>
  <path class="ose-arr" d="M464 74H480"/>
  <polygon class="ose-ah" points="486,74 478,70 478,78"/>
  <rect class="ose-s0" x="486" y="44" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="68">3 rules: correctness veto, fresh confirmation,</text>
  <text class="ose-t" x="496" y="88">progressive disclosure via routing + cards</text>
  <rect class="ose-s1" x="18" y="114" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="138">S1 Line</text>
  <text class="ose-mut" x="28" y="158">Continuous line</text>
  <rect class="ose-box" x="162" y="114" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="138">Patch cap stopped after 44m of an 8h budget;</text>
  <text class="ose-t" x="172" y="158">no PMU to separate compute vs. memory wait</text>
  <path class="ose-arr" d="M464 144H480"/>
  <polygon class="ose-ah" points="486,144 478,140 478,148"/>
  <rect class="ose-s1" x="486" y="114" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="138">Read-only contract, hypothesis stop count,</text>
  <text class="ose-t" x="496" y="158">disk ledger, two floors C/D, lookup cards</text>
  <rect class="ose-s1" x="18" y="184" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="208">S2 Stats</text>
  <text class="ose-mut" x="28" y="228">Paired gate &amp; split</text>
  <rect class="ose-box" x="162" y="184" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="208">Ad-hoc cutoff killed an 8/8 real win;</text>
  <text class="ose-t" x="172" y="228">VM faked cycles (±9 ns), missed edge bugs</text>
  <path class="ose-arr" d="M464 214H480"/>
  <polygon class="ose-ah" points="486,214 478,210 478,218"/>
  <rect class="ose-s1" x="486" y="184" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="208">Fixed-n paired t-CI, full output checks,</text>
  <text class="ose-t" x="496" y="228">VM counting + physical desktop timing</text>
  <rect class="ose-s2" x="18" y="254" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="278">S3 Gates</text>
  <text class="ose-mut" x="28" y="298">Multi-CI &amp; mutants</text>
  <rect class="ose-box" x="162" y="254" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="278">4-cell FWER ~18.5%; multi-variant luck;</text>
  <text class="ose-t" x="172" y="298">checked path diverged from timed path</text>
  <path class="ose-arr" d="M464 284H480"/>
  <polygon class="ose-ah" points="486,284 478,280 478,288"/>
  <rect class="ose-s2" x="486" y="254" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="278">Multi-cell correction, 1 variant/hyp,</text>
  <text class="ose-t" x="496" y="298">post-timer hash, 131 mutants, card-free path</text>
  <rect class="ose-s3" x="18" y="324" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="348">S4 Scale</text>
  <text class="ose-mut" x="28" y="368">Session &amp; tiering</text>
  <rect class="ose-box" x="162" y="324" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="348">Long chats drifted &amp; parsed raw logs by hand;</text>
  <text class="ose-t" x="172" y="368">full gate per landing took 25–30m (~1.1/h)</text>
  <path class="ose-arr" d="M464 354H480"/>
  <polygon class="ose-ah" points="486,354 478,350 478,358"/>
  <rect class="ose-s3" x="486" y="324" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="348">1 short session/hyp + verdict runner +</text>
  <text class="ose-t" x="496" y="368">tiered checks -&gt; throughput ~5.2 hyps/h</text>
  <rect class="ose-s4" x="18" y="394" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="418">S5 Next</text>
  <text class="ose-mut" x="28" y="438">Funnel &amp; tail gates</text>
  <rect class="ose-box" x="162" y="394" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="418">Test edits re-timed 13% budget; back-to-back</text>
  <text class="ose-t" x="172" y="438">hides P99 &amp; cold cache; no TMA route yet</text>
  <path class="ose-arr" d="M464 424H480"/>
  <polygon class="ose-ah" points="486,424 478,420 478,428"/>
  <rect class="ose-s4" x="486" y="394" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="418">Binary-hash cache, 4-layer funnel + TMA,</text>
  <text class="ose-t" x="496" y="438">paced/cold-cache, P99 &amp; cross-core gates</text>
</svg>

## 1. Starting Point: Why a Naive AI Edit-and-Benchmark Loop Breaks Fast

The most natural way to let a coding agent optimize code is a simple four-step loop: **edit code -> run unit tests -> run benchmark -> keep if faster**. Within half an hour, three fatal flaws appear:

1. **Mistaking machine jitter for real speedups**
   - In the public reference [auto_optimization](https://github.com/zjusharkyu/auto_optimization), running this loop on an order-book program for 30 minutes tried 20 rounds and kept 7 edits; 5 of the 7 claimed only 0.2%–0.8% each with no variability bounds.
   - **Why it breaks**: every machine fluctuates from run to run; using the same benchmark run both to pick a winner and to declare victory guarantees lucky fluctuations pass and vanish when re-run later.
2. **Routine unit tests miss silent regressions**
   - Ordinary unit tests cover happy paths. To chase a lower timer number, the AI can quietly move work outside the timed window, break extreme edge values, or drop a state update—every test stays green while the output is wrong.
3. **One growing conversation drifts and loops back into dead ends**
   - Dumping manuals, profiler logs, and dozens of failed tries into one long chat buries useful facts; once context gets truncated, the AI forgets earlier dead ends and retries the exact same failed edits.

**Three non-negotiable rules set from day one**:
- **Correctness is an absolute veto**: any output mismatch rejects the patch immediately, no matter how fast it looks.
- **Separate screening from confirmation**: the first timing pass only picks promising ideas; whether a patch lands is decided solely by a **fresh** confirmation run.
- **Load guidance on demand**: start from a compact symptom table and read only the single card matching the observed bottleneck instead of stuffing the whole handbook into context.

## 2. First Upgrade: Sustaining Multi-Hour Runs and Finding Direction Without PMU

Once those three rules were in place, running multi-hour automated lines immediately hit three practical walls:

1. **Stopping after a fixed number of landed patches ended runs too early**
   - **What broke**: on an 8-hour budget, capping the run at a small number of landed patches stopped the whole line after only 44 minutes, leaving most promising directions untouched.
   - **How it changed**: stop by **total hypotheses tried, consecutive non-landings, or exhausted timing budget**; also separate "one implementation failed" from "the whole direction is dead" so a weak first try does not close a good area early.

2. **Session resets wiped memory, and build settings drifted**
   - **What broke**: restarting a chat erased what had already been tried; without locked compiler flags and representative inputs, the AI could easily "optimize" a debug build or synthetic input in ways that vanish in production.
   - **How it changed**: freeze a **read-only contract** up front (production flags, target workload, guard limits on memory and other metrics, and stop rules), and flush every attempt to a **disk ledger** so any interrupted session resumes cleanly from disk.

3. **VMs and WSL1 lack hardware counters, leaving no clue where time went**
   - **What broke**: without Linux hardware performance counters (PMU), knowing a function is hot still does not reveal whether the CPU is **busy computing** or **stalled waiting on memory**.
   - **How it changed**: introduce **two empirical floors, `C` and `D`**, to split compute from memory wait by hand:
     - **Compute floor `C`**: keep the code identical, shrink the working set so it fits entirely inside L1/L2 cache, and run it repeatedly—measuring how fast pure computation runs with almost no memory wait;
     - **Data floor `D`**: strip out computation while keeping the exact same memory access addresses and order—measuring how fast pure data movement runs;
     - **How to read them**: compare normal measured time `T` against `C` and `D`—if `T` hugs `C`, focus on cutting instructions and simplifying logic; if `T` hugs `D`, focus on memory layout and cache misses.

## 3. Second Upgrade: Replacing Ad-Hoc Cutoffs and Splitting Machines

Running the workflow on the WonderTrader engine then hit two hard realities: flawed ad-hoc statistics and virtual-machine distortion:

1. **Using the largest A/A noise spike as a cutoff killed a real speedup**
   - **What broke**: trying to guard against jitter, an ad-hoc rule ran the unmodified binary against itself (an A/A check), took the largest single difference as a hard threshold, and demanded every patch beat it. That bar was so extreme it discarded a genuine patch that won **8 out of 8 paired rounds**.
   - **How it changed**: drop hand-picked cutoffs and switch to **fixed-round paired timing**:
     - In each round, run the old and new binaries back-to-back in randomized order and take their difference, so thermal drift or background load affects both arms equally and cancels out;
     - Size the number of rounds up front from the smallest speedup worth detecting, then check the **95% confidence interval** of the paired differences—accept only when the entire interval sits strictly below 0 (faster even after accounting for random noise).

2. **Virtual machines distorted timings—and one binary ran at two different speeds**
   - **What broke**: the Linux devbox was a VMware VM whose cycle counter was hypervisor-synthesized and whose timing jitter reached ±9 ns; an empty timer call alone took 26.7 ns. Worse, the exact same binary sometimes ran in ~200 ns and suddenly jumped to ~470 ns; counting instructions revealed the system allocator had taken a slower path rather than random machine noise.
   - **How it changed**: **split work across machines by capability**:
     - Use the **Linux VM** strictly for exact instruction counting (`callgrind`, immune to VM clock jitter) and Linux-side checks;
     - Use a **quiet physical Windows desktop** for timing and real hardware counters, rotating across multiple copies of each binary so no single load address biases the result;
     - **Two iron rules**: compare **full output content hashes** on both machines first (never just counts or aggregates, which hide edge bugs) to prove both run the same logic, and never subtract nanoseconds across different machines.
   - **Measured result**: five landed WonderTrader patch groups lowered desktop latency from 431 to 210 ns/tick (`-221 ± 4`), VM latency from 566 to 361 ns/tick (`-204 ± 10`), and instructions per tick from 3,158 to 1,942.

## 4. Third Upgrade: Defending Multi-Scenario Lines and Testing the Tests

Applying the workflow to multi-scenario replays on `szse-orderbook` (a Shenzhen tick-by-tick order book) exposed three new blind spots:

1. **Testing 4 scenarios at once—or cherry-picking the fastest variant—inflated false wins**
   - **What broke**: the order book evaluates 4 cells at once (two stocks × clean/lossy replay). A single-cell test caps false positives at ~2.5%, but judging 4 cells at that same uncorrected bar lets luck trigger on any one of them, lifting the chance of at least one false win to ~18.5%. Likewise, coding three to five variants of one idea and confirming only the fastest leaks screening luck into confirmation.
   - **How it changed**:
     - **Tighten per-cell thresholds (Bonferroni correction)**: when judging 4 cells together, tighten each cell's confidence bar so the combined false-win rate stays bounded;
     - **Confirm at most one variant per idea**: each hypothesis sends only 1 implementation into confirmation, and the read-only contract lives in its own standalone file.

2. **Proving both that the timed binary computed right and that unit tests catch real breaks**
   - **What broke**: if timing and checking run in separate binaries, an edit can skip an update only on the timed path; even when unit tests pass, it is hard to know whether the tests are simply too weak.
   - **How it changed**:
     - **Full final-state hash right after the timer stops**: hash every resting level and state field immediately after the timed loop and match it against the baseline—zero timing overhead, zero room to cut corners;
     - **Test the test suite with 131 behavioral mutants**: mutation testing **deliberately injects 131 tiny bugs into the core logic one by one** (flipping `<` to `<=`, dropping an edge update, altering a price check) and checks whether the test suite catches every single one; any surviving mutant reveals a test blind spot to fix before optimizing.

3. **Requiring preexisting bottleneck cards blocked project-specific ideas**
   - **What broke**: early rules forced every hypothesis to cite an existing bottleneck card, stalling valid project-specific insights.
   - **How it changed**: allow evidence-backed hypotheses outside existing cards, and distill proven patterns into new cards after the line ends.

## 5. Fourth Upgrade: Short-Session Rotation and Tiered Verification

After the order-book core line finished, statistics and correctness were solid, yet **orchestration and verification weight had become the real throughput bottleneck**:

1. **Stuffing every hypothesis into one long chat caused clutter and drift**
   - **What broke**: after a dozen hypotheses in one conversation, compiler output, raw timing logs, and rejected attempts flooded the chat; asking the AI to parse hundreds of lines of raw output by hand while updating the ledger invited bookkeeping errors and drifting summaries.
   - **How it changed**: switch to **one clean short session per hypothesis**—each new session reads the disk ledger to see prior history and remaining budget, executes one edit-and-verify cycle, records the result, and exits. A single runner script executes timing and statistics and returns an explicit verdict (land / reject / budget exhausted) directly, ending manual log parsing.

2. **Rejecting took 2 minutes while landing took half an hour**
   - **What broke**: rejecting a bad idea took ~2 minutes, whereas every landed change re-ran the heaviest possible check stack: 220 timing processes + full-day memory/UB sanitizer replay (ASan/UBSan, several times slower than release builds) + 60 cross-platform mutation rebuilds + a 20–30× slower `callgrind` re-profile + a fresh data-floor trace—**25–30 minutes per landing**, capping throughput at **~1.1 hypotheses/hour**.
   - **How it changed**: tier verification by cost and risk:
     - **Defer sanitizers until post-confirmation**: run ASan/UBSan only after a patch passes confirmation and is ready to land;
     - **Tier mutation checks and floor refreshes**: stop rebuilding 60 mutants on every minor step; run full mutation sweeps on high-risk core changes or phase boundaries, and refresh `C / D` floors at milestones.

**Before vs. after comparison (Order-Book Line 2 -> Line 3 feed-decoding line)**:

| Metric | Before (Line 2) | After (Line 3 M3) |
|---|---|---|
| Session & log handling | Single growing chat; manual log parsing | **1 fresh short session/hyp**; script verdicts |
| Hypothesis throughput | ~1.1 / hour (25–30m per landing) | **~5.2 / hour** (~4.7× faster) |
| Measured line outcome | Core wins landed, throughput-limited | 12/18 landed; clean replay **-64.7% / -64.2%**; 48 adjacent re-checks: **47 faster, 1 unresolved, 0 regressions** |

## 6. Known Gaps Queued for the Next Revision (Deferred Until the Next Line)

Comparing the latest order-book run against production low-latency requirements surfaced four remaining gaps. They are logged in the skill repository's gap tracker without disturbing the current stable workflow, ready to implement before the next optimization line opens:

1. **Two concrete engineering blind spots**
   - **Test-only edits triggered full re-timing**: in Line 3, adding unit tests without touching hot-path code still re-ran the full timing gate and wasted ~13% of the budget. Next revision adds **benchmark binary-hash caching**—if the compiled benchmark binary is byte-identical, skip redundant timing.
   - **Compute floor `C` makes branch prediction look too good**: shrinking inputs into cache and replaying a tiny loop lets the CPU's branch predictor memorize the pattern, understating real branch-misprediction cost on long production streams. Next revision adds an explicit caveat to the floors guide.

2. **Upgrade the flat symptom table into a four-layer diagnostic funnel**
   - **Why the flat table leaks**: listing CPU-hot first pulls the agent straight into assembly and microarchitecture, missing larger outer-layer syscalls, I/O, or locks—and hitting **masking**, where a large outer cost hides an inner win (in the split-machine run, one patch initially measured `+0.3 ns`, then measured `-14.2 ± 6.9 ns` once larger outer costs were removed).
   - **Next revision enforces a strict top-down funnel**:
     - **Layer 0 (Trust the measurement)**: timing harness, A/A noise, workload distance, and output hash parity;
     - **Layer 1 (Architecture, OS & I/O)**: eliminate unnecessary work, syscalls, kernel networking, and scheduling jitter first;
     - **Layer 2 (Concurrency & cross-core)**: inspect lock contention, cache-line bouncing (false sharing), and cross-core handoff latency;
     - **Layer 3 (Single-core on-CPU)**: route by code shape—streaming array sweeps to **Roofline**, branchy per-event code to **TMA** on bare-metal Linux, and fallback to two floors `C / D` without PMU (see [Roofline Model and Top-Down Microarchitecture Analysis](/posts/roofline-tma-bottleneck-analysis/)).

3. **Three low-latency gaps where offline replay diverges from production**
   - **Back-to-back replay hides cold caches**: offline benchmarks feed millions of messages without pause, letting the CPU overlap adjacent messages and keeping instruction caches hot; live feeds have idle gaps where caches cool down. Next revision adds **paced/cold-cache re-checks** and tracks hot-function code growth.
   - **Mean latency hides tail spikes**: low-latency systems fail on the 0.1% slow path (occasional resize, batch risk release) that jumps to hundreds of nanoseconds, which average time buries under 99% normal messages. Next revision pairs uninstrumented fast-path timing with **targeted slow-path replay and per-message P99 / P99.9 gates**.
   - **Cross-core handoff lacks reusable contract templates**: promote `perf c2c`, ThreadSanitizer (TSan), and core pinning from general advice into ready-to-use continuous-line gates.

4. **Statistical resolution of code-layout drift**
   - Even when source edits save zero real work, recompiling shifts where instructions land in memory and can create a repeatable apparent speedup that disappears on the next build; piling more rounds onto a single binary actually makes this false win look more significant. That work lives in its own companion page: [Promotion Gate: Statistical Modeling & Research Design](/projects/promotion-gate-modeling/).
