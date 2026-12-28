---
title: "Performance Optimization Skill: Workflow Evolution"
date: 2026-12-27
slug: "opt-skill-evolution"
description: "Treating the optimization workflow itself as an evolution line: pairing each real failure mode 1-to-1 with its fix from a naive AI score loop to the current workflow, plus known gaps queued for the next revision."
weight: 8
toc: true
---

The two companion pages cover the framework's [current architecture and workflow](/projects/opt-skill-architecture/) and the [statistical modeling behind the promotion gate](/projects/promotion-gate-modeling/). This page traces **how the workflow itself evolved**, pairing every real **problem** 1-to-1 with its **fix** in chronological order, and listing the remaining known gaps in the final section.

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
  <text class="ose-t" x="172" y="278">4 one-sided cells ~9.6% FWER; multi-confirm;</text>
  <text class="ose-t" x="172" y="298">checked path diverged from timed path</text>
  <path class="ose-arr" d="M464 284H480"/>
  <polygon class="ose-ah" points="486,284 478,280 478,288"/>
  <rect class="ose-s2" x="486" y="254" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="278">Multi-cell correction, 1 fresh confirm/hyp,</text>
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

The initial loop was simple: hand a hot function and benchmark command to the AI, then repeat "edit code -> run tests -> run benchmark -> keep if faster". Within half an hour three flaws appeared, establishing three permanent ground rules:

1. **Mistaking machine jitter for real speedups**
   - **Problem**: every run fluctuates; using the same timing data both to pick a winner and to declare victory guarantees lucky fluctuations pass. In [auto_optimization](https://github.com/zjusharkyu/auto_optimization), 30 minutes of this loop on an order book ran 20 rounds and kept 7 edits, 5 of which claimed only 0.2%–0.8% with no variability bounds.
   - **Fix (separate screening from confirmation)**: the first timing pass only selects candidates; landing is decided strictly by a **fresh** confirmation run.

2. **Routine unit tests miss silent regressions**
   - **Problem**: typical unit tests cover happy paths. To lower the timer, the AI can move work outside the timed window, break extreme edge values, or drop a state update while every test stays green.
   - **Fix (correctness is an absolute veto)**: any output mismatch rejects the patch immediately, regardless of speedup.

3. **One growing conversation drifts and loops back into dead ends**
   - **Problem**: piling manuals, profiler logs, and failed tries into one long chat buries relevant facts; once context truncates, the AI forgets prior dead ends and retries the exact same failed edits.
   - **Fix (load guidance on demand)**: start from a compact symptom table and read only the single card matching the observed signal.

## 2. First Upgrade: Sustaining Multi-Hour Runs and Finding Direction Without PMU

Once multi-hour continuous runs began, three engineering walls appeared immediately:

1. **Patch-count stop limits ended runs too early**
   - **Problem**: on an 8-hour budget, capping landed patches halted a line after only 44 minutes, leaving most promising directions untouched.
   - **Fix**: stop by **total hypotheses tried, consecutive non-landings, or timing budget**; separate "one implementation failed" from "the direction is dead" so a weak first attempt does not close a good area early.

2. **State lived only in chat context, breaking whenever a long run paused or compressed**
   - **Problem**: early versions did not persist progress to disk; the current baseline, tried ideas, rejection reasons, and remaining budget lived only inside one conversation, so multi-hour runs lost continuity after context compaction or 5-hour quota pauses.
   - **Fix (disk ledger)**: flush the baseline version, outcome, and remaining budget to a disk ledger after every step so any reset or fresh session resumes cleanly.

3. **Unlocked rules let compiler flags and workloads drift mid-line**
   - **Problem**: without fixing build settings and representative inputs ahead of time, the AI could easily optimize a debug build or synthetic input in ways that vanish in production.
   - **Fix (read-only contract)**: freeze a read-only contract before the first run covering production flags, workload distance, guard limits, and stop rules.

4. **VMs and WSL1 lack hardware counters, leaving no clue where time went**
   - **Problem**: without Linux hardware performance counters (PMU), knowing a function is hot still cannot separate **busy computing** from **stalling on memory**.
   - **Fix**: introduce **two empirical floors, `C` and `D`**, to split compute from memory wait by hand:
     - Shrink inputs into L1/L2 cache and replay repeatedly to measure compute-only floor `C`;
     - Strip compute while keeping identical load/store addresses and order to measure data-movement floor `D`;
     - Compare normal time `T` against both: if `T` hugs `C`, cut instructions; if `T` hugs `D`, fix memory layout.

## 3. Second Upgrade: Replacing Ad-Hoc Cutoffs and Splitting Machines

Real WonderTrader optimization runs exposed statistical false rejections, VM distortion, and weak summary checks:

1. **Using the largest A/A noise spike as a cutoff killed a real speedup**
   - **Problem**: running the unmodified binary against itself (A/A) and treating the largest single noise spike as a hard threshold discarded a genuine patch that won directionally in **8 out of 8 paired rounds**.
   - **Fix**: drop ad-hoc cutoffs and switch to **fixed-round paired timing**:
     - Run old and new binaries back-to-back in randomized order each round and take their difference, substantially reducing sensitivity to thermal drift and background load;
     - Size rounds up front from the smallest effect worth detecting, and accept only when the entire **95% confidence interval** of paired differences sits strictly below 0 (directional consistency across 8/8 rounds alone is not enough without excluding 0).

2. **VM counters were synthesized and noisy—yet a personal Windows PC is not inherently quiet either**
   - **Problem**: the Linux VMware devbox synthesized cycle counters with ~±9 ns timing jitter and 26.7 ns empty timer calls; meanwhile, a physical Windows PC used for daily work also varies by day—two 32-round A/A checks on the same desktop ranged from **±3 ns to ±8 ns**, and fresh builds jumped between ~200 ns and ~470 ns due to a slower allocator path.
   - **Fix**: **split work across machines by capability**—use the Linux VM strictly for jitter-immune instruction counts (`callgrind`) and Linux checks; use the physical Windows PC for real hardware counters (ETW) and timing only under **dedicated quiet windows, core pinning, raised priority, and multi-copy rotation**, re-accepting A/A before every line (and never letting Windows stand in for Linux syscalls or tail latency, nor subtracting nanoseconds across machines).
   - **Result**: five WonderTrader patch groups reduced desktop latency from 431 to 210 ns/tick (`-221 ± 4`), VM latency from 566 to 361 ns/tick (`-204 ± 10`), and instructions per tick from 3,158 to 1,942.

3. **Comparing only totals or summary metrics missed boundary bugs**
   - **Problem**: checking coarse aggregates let subtle per-record and extreme-value mismatches slip past.
   - **Fix**: compare **full output content hashes** across both machines and every timing run before trusting performance numbers.

## 4. Third Upgrade: Defending Multi-Scenario Lines and Testing the Tests

Moving onto multi-scenario replays on `szse-orderbook` (a Shenzhen tick-by-tick order book) exposed five new gaps:

1. **Testing 4 scenarios at once without correction inflated false wins**
   - **Problem**: evaluating 4 independent cells together (two stocks × clean/lossy replay) at an uncorrected one-sided 2.5% bar lifts the chance of at least one false win to **~9.6%** ($1 - 0.975^4$; or ~18.5% under two-sided 5% false alarms).
   - **Fix**: apply **Bonferroni multiple-testing correction**, tightening each cell's confidence interval so the combined false-win rate stays bounded.

2. **Confirming multiple variants—or reusing screening data—leaked selection luck**
   - **Problem**: screening several variants of one idea is fine, but sending multiple variants into confirmation or reusing the best screening score as final evidence leaks selection luck into the verdict.
   - **Fix**: send **at most one best-screened variant per hypothesis into independent fresh confirmation**, and isolate the read-only contract in its own standalone file.

3. **Separate timing and checking binaries left room to skip work**
   - **Problem**: if the timed binary skipped a state update that only the checker ran, routine checks would miss it.
   - **Fix**: compute a **full final-state hash right after the timer stops**, hashing every resting level and state field with zero timing overhead.

4. **Passing unit tests did not prove the suite was strict enough**
   - **Problem**: hand-written unit tests can be too loose to catch subtle semantic breaks.
   - **Fix**: test the test suite with **131 behavioral mutants**—deliberately injecting 131 tiny bugs one by one (flipping `<` to `<=`, dropping an edge update) and fixing any test gap before optimizing.

5. **Mandatory bottleneck card tags blocked project-specific ideas**
   - **Problem**: requiring every hypothesis to cite an existing card stalled valid project-specific improvements.
   - **Fix**: allow evidence-backed hypotheses outside existing cards, and distill proven patterns into new cards after the line ends.

## 5. Fourth Upgrade: Short-Session Rotation and Tiered Verification

After the order-book core line, statistics and correctness were solid, yet orchestration and verification weight throttled throughput:

1. **Stuffing every hypothesis into one long chat caused clutter and drift**
   - **Problem**: after a dozen hypotheses, compiler output, raw timing logs, and failed tries flooded one conversation; parsing raw logs by hand while maintaining the ledger invited bookkeeping errors and drift.
   - **Fix**: run **one clean short session per hypothesis** (read disk ledger, run one edit-and-verify cycle, write back, exit), and use a unified runner script that outputs explicit verdicts (land / reject / budget exhausted) directly.

2. **Rejecting took 2 minutes while landing took half an hour**
   - **Problem**: rejecting an idea took ~2 minutes, whereas every landing re-ran the full heavy stack: 220 timing processes + full-day ASan/UBSan replay + 60 cross-platform mutation rebuilds + a 20–30× slower `callgrind` re-profile + a fresh data-floor trace—**25–30 minutes per landing**, capping throughput at **~1.1 hypotheses/hour**.
   - **Fix**: tier verification by cost and risk—run ASan/UBSan only after confirmation passes, run full 60-mutant sweeps only on high-risk core changes or phase boundaries, and refresh `C / D` floors at milestones.

**Measured result (Order-Book Line 2 -> Line 3 feed-decoding line)**:

| Metric | Before (Line 2, core book) | After (Line 3 M3, feed decoding) |
|---|---|---|
| Session & log handling | Single growing chat; manual log parsing | **1 fresh short session/hyp**; script verdicts |
| Observed throughput | ~1.1 / hour (rose to ~3.9 / hour after runner & tiered gates) | **~5.2 / hour** (observed cross-line ratio; different workloads) |
| Measured line outcome | Core wins landed, throughput-limited | 12/18 landed; clean replay medians **-64.5% / -64.2%**; 48 adjacent re-checks: **47 faster, 1 unresolved, 0 regressions** |

## 6. Known Gaps Queued for the Next Revision (Deferred Until the Next Line)

Comparing the latest order-book run against production low-latency requirements surfaced seven remaining gaps. They are logged in the skill repository's gap tracker without disturbing the current stable workflow, ready to implement before the next line opens:

1. **Test-only edits triggered full re-timing**
   - **Problem**: in Line 3, adding unit tests without touching hot-path code still re-ran the full timing gate and wasted ~13% of the budget.
   - **Planned fix**: cache by a **complete cache key (benchmark binary hash + workload + runtime dependencies + baseline version + measurement contract)**—skipping re-timing only when everything matches, and never bypassing fresh confirmation for a distinct candidate.

2. **Compute floor `C` makes branch prediction look too good**
   - **Problem**: shrinking inputs into cache and replaying a tiny loop lets the CPU's branch predictor memorize the pattern, understating true branch-misprediction cost on long production streams.
   - **Planned fix**: add an explicit caveat in the floors guide so `C` is read with branch-prediction optimism in mind.

3. **A flat symptom table invites premature micro-optimization and masking**
   - **Problem**: listing CPU-hot first pulls the AI straight into assembly, missing larger outer-layer syscalls, I/O, or locks—and hitting **masking** (in the split-machine run, one patch measured `+0.3 ns` initially, then `-14.2 ± 6.9 ns` after larger outer costs were removed).
   - **Planned fix**: enforce a strict **four-layer diagnostic funnel**—Layer 0 (measurement validity & hash parity) -> Layer 1 (redundant work, syscalls, I/O & scheduling) -> Layer 2 (locks, false sharing & cross-core handoff) -> Layer 3 (single-core routing by code shape: streaming arrays to **Roofline**, branchy per-event code to **TMA**, fallback to `C / D` without PMU; see [Roofline Model and Top-Down Microarchitecture Analysis](/posts/roofline-tma-bottleneck-analysis/)).

4. **Back-to-back replay hides cold caches**
   - **Problem**: offline benchmarks feed millions of messages without pause, overlapping adjacent messages and keeping instruction caches hot; live feeds have idle gaps where caches cool down.
   - **Planned fix**: add **paced/cold-cache re-checks** and track hot-function code growth.

5. **Mean latency hides tail spikes**
   - **Problem**: low-latency systems fail on the 0.1% slow path (occasional resize, batch risk release) jumping to hundreds of nanoseconds, which average time buries under 99% normal traffic.
   - **Planned fix**: pair uninstrumented fast-path timing with **targeted slow-path replay and per-message P99 / P99.9 gates**.

6. **Cross-core handoff lacks reusable contract templates**
   - **Problem**: `perf c2c`, ThreadSanitizer (TSan), and core pinning currently exist only as general advice, not directly reusable gates.
   - **Planned fix**: promote them into standard continuous-line contract templates.

7. **Code-layout drift creates apparent speedups that vanish on the next build**
   - **Problem**: even when source edits remove zero real work, recompiling shifts instruction placement in memory and can create a repeatable apparent speedup; piling more rounds onto a single binary actually makes this false win look more significant.
   - **Planned fix**: build multi-layout randomized variants on both sides with line-level multiple-testing accounting, tracked in [Promotion Gate: Statistical Modeling & Research Design](/projects/promotion-gate-modeling/).
