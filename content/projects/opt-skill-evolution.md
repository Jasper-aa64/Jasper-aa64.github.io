---
title: "PerfHone 0.0: Workflow Evolution"
date: 2026-12-28
slug: "opt-skill-evolution"
description: "Six stages of performance-optimization-skill, from noisy benchmark wins to PerfHone 0.0. How the runner, change-triggered tests, RSS guard lessons, L0–L3 diagnosis and low-latency checks evolved across real optimization runs."
weight: 8
toc: true
---

On the order book, rejecting an idea took two minutes. Verifying a successful change could take half an hour. The six stages below trace which checks earned that time and which ones we changed. See the [current workflow](/projects/opt-skill-architecture/) for the rules and the [statistical model](/projects/promotion-gate-modeling/) for their limits.

> Every reported speedup needs a reproducible comparison and a test that detects the failure at risk.

<svg viewBox="0 0 800 476" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Six stages from an AI benchmark loop to a unified runner and tiered checks, then PerfHone 0.0 with continuous sessions, L0–L3 diagnosis and low-latency checks." style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:ui-sans-serif,system-ui,'Segoe UI',sans-serif">
  <style>
    .ose-bg  { fill: #fbfaf7; }
    .ose-hdr { fill: #6b6558; font-size: 11.5px; font-weight: 700; }
    .ose-ln  { stroke: #b8b0a0; stroke-width: 1.5; fill: none; }
    .ose-s0  { fill: #f6ddd6; stroke: #c98a76; stroke-width: 1.3; }
    .ose-s1  { fill: #eef1f4; stroke: #9aa6b2; stroke-width: 1.3; }
    .ose-s2  { fill: #e3ecf7; stroke: #5b7fa6; stroke-width: 1.4; }
    .ose-s3  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.6; }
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
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-box { fill: #201f26; stroke: #383642; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-hd  { fill: #e9e7ef; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-t   { fill: #e9e7ef; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-mut { fill: #a19caf; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-arr { stroke: #a19caf; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-ah  { fill: #a19caf; }
  </style>
  <rect class="ose-bg" width="800" height="476" rx="10"/>
  <text class="ose-hdr" x="20" y="30">Stage</text>
  <text class="ose-hdr" x="164" y="30">Problem</text>
  <text class="ose-hdr" x="488" y="30">Change and result</text>
  <path class="ose-ln" d="M84 74V426"/>
  <rect class="ose-s0" x="18" y="44" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="68">S0 Start</text>
  <text class="ose-mut" x="28" y="88">Naive AI loop</text>
  <rect class="ose-box" x="162" y="44" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="68">Mistook noise for gains; weak unit tests;</text>
  <text class="ose-t" x="172" y="88">prior failures lost in long conversations</text>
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
  <rect class="ose-s2" x="18" y="324" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="348">S4 Scheduling</text>
  <text class="ose-mut" x="28" y="368">Runner &amp; tiers</text>
  <rect class="ose-box" x="162" y="324" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="348">Manual log review and repeated full checks</text>
  <text class="ose-t" x="172" y="368">Verification took 25–30 min per landing</text>
  <path class="ose-arr" d="M464 354H480"/>
  <polygon class="ose-ah" points="486,354 478,350 478,358"/>
  <rect class="ose-s2" x="486" y="324" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="348">Unified verdict runner and tiered checks</text>
  <text class="ose-t" x="496" y="368">Observed 1.1 → 3.9 → ~5.2 hypotheses/h</text>
  <rect class="ose-s3" x="18" y="394" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="411">S5 PerfHone 0.0</text>
  <text class="ose-hd" x="28" y="429">Lean workflow</text>
  <text class="ose-mut" x="28" y="445">Funnel &amp; low latency</text>
  <rect class="ose-box" x="162" y="394" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="410">Session resets, read caps and setup overhead</text>
  <text class="ose-t" x="172" y="427">Test-only re-timing used ~13% of the budget</text>
  <text class="ose-t" x="172" y="444">Flat routing, missing low-latency checks</text>
  <path class="ose-arr" d="M464 424H480"/>
  <polygon class="ose-ah" points="486,424 478,420 478,428"/>
  <rect class="ose-s3" x="486" y="394" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="408">Continuous · Core / Paper/Audit / Low-Latency</text>
  <text class="ose-t" x="496" y="421">Fast/Fine · Change-triggered mutations</text>
  <text class="ose-t" x="496" y="434">L0–L3 · Full-key cache · Tail checks</text>
  <text class="ose-t" x="496" y="447">SKILL.md shrank 32.5%</text>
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

Once multi-hour continuous runs began, four problems emerged:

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

## 5. Stage 4 — One Runner and Tiered Verification

1. **Reading logs and recording verdicts competed for context**
   - **Problem.** After a dozen hypotheses, the conversation contained pages of compiler output. Recording the wrong baseline or missing a failed check became easy.
   - **Fix.** A single runner saved the logs and returned the verdict, evidence path and remaining budget. A tool failure could then be recorded separately from a rejected candidate.

2. **Rejecting a patch took two minutes. Landing one took 25–30 minutes.**
   - **Problem.** Each successful change triggered 220 timing processes, a full day of sanitizer replay, 60 mutation rebuilds across platforms, another Callgrind profile and a new data probe.
   - **Fix.** Run sanitizers after confirmation. Reserve full mutation runs for high-risk changes and checkpoints. Refresh expensive profiles and probes when they can change the next decision.

| Observation | Line 2 · Core book | Line 3 M3 · Feed decoding |
|---|---|---|
| Hypotheses per hour | ~1.1 initially → ~3.9 with the runner and tiered checks | ~5.2 |
| Landings | 12 of 19 | 12 of 18 |
| Clean replay medians | Different workload | **-64.5% / -64.2%** |
| Adjacent comparisons | Separate core replay | **47 faster, 1 unresolved, 0 regressions** out of 48 |

After an earlier context overflow we also tried a fresh session for every candidate and hard reading limits of 200/120/10 lines. The workloads and verification costs changed between lines. Those rates cannot isolate the effect of rotating sessions. Stage 5 revisited that precaution.

## 6. Stage 5 — PerfHone 0.0: A Leaner Workflow, Diagnostic Funnel and Low Latency

Named **PerfHone 0.0** (`perf-hone`), this release cut `SKILL.md` from **382 to ~260 lines (about −30%)**. The skill defines the checks and their triggers. Each project implements them in its runner.

### 6.1 Less overhead per candidate

1. **Session resets discarded useful context**
   - **Problem.** Starting over for each candidate meant rebuilding context from a state file capped at `<2 KB`. The 200/120/10-line limits also cut off relevant source, disassembly and ledger entries.
   - **Fix.** Keep one continuous session with native auto-compaction. The runner limits noisy stdout, saves full logs and reloads state automatically after compaction or interruption. State has no size cap. Inspect source and assembly as needed and use `find --limit 0` for all matching events.

2. **Small edits triggered the entire suite**
   - **Problem.** Full mutation rebuilds and full sanitizer replay on every edit repeated checks for untouched behavior.
   - **Fix.** Match the checks to what could have changed. Apply the strongest applicable rule.
     - Run the full mutation suite at opening and again without caching at final acceptance and before merge.
     - For an ordinary edit, check every rule still applies and run mutants for affected invariants, including indirect callers.
     - Changes to the oracle, harness, representation or invariants require the full affected suite.
     - Indexing, overflow, parsing, raw buffers, aliasing, alignment and lifetime risks require full representative ASan/UBSan replay and boundary tests. Only low-risk edits qualify for a shorter run.
     - Every mode requires concurrent tests under load and a separate TSan build or equivalent for concurrent changes.

3. **Routine comparisons required a publication setup**
   - **Problem.** Even a request for the overall gain required frozen exports, three equal-length worktrees, a `PreToolUse` hook and a full `v0..vk` re-measure.
   - **Fix.** Choose the evidence needed for the claim up front.
     - **Core** defaults to ordinary branches with isolated mutants and a fresh paired comparison of `v0` vs `v_final`.
     - **Paper/Audit** freezes skill and blog exports, randomizes build layouts on both sides, accounts for multiple tests across the line and interleaves `v0..vk` for a convergence chart.
     - The hook and three-worktree layout are optional in either mode. The runner enforces the rules.

4. **One sample size for a 30% gain and a 0.5% gain**
   - **Problem.** A plan sensitive to a half-percent change can spend far more pairs than a large structural gain needs.
   - **Fix.** Before screening, freeze the detectable effects, pair counts and an exhaustive Fast/Fine selection rule. Calibrate each tier from the worst relevant A/A standard deviation and verify sensitivity with a known slowdown. Use Fast for qualifying large effects and Fine for small or ambiguous cases. Record the tier before confirmation. A valid Fast miss ends the candidate, with no extra rounds or retry at Fine. Size guards independently.

5. **Hardcoding a zero-tolerance RSS cutoff turned 4 KB page jitter into false kills**
   - **Anti-example.** In `szse-orderbook` Line 4b, tightening the peak-RSS guard to strict `cand <= base` (`0%` tolerance) killed **12 of 17** failed candidates on `+2 KB` to `+8 KB` (`+0.001%–0.0039%`, 1–2 Windows 4 KB pages of allocator jitter), including confirmed latency wins (`-0.18` to `-0.50 ns`).
   - **Fix.** Drop the default hardcoded RSS kill-switch: measure and report peak RSS on every run so space-time tradeoffs stay visible, and set a hard memory ceiling only when the project explicitly requires one (with headroom well above OS page granularity). In addition, dry-run all mutation rules before spending timing budget (classifying stale rules as `INFRA`) and inspect `nm -C` / `objdump -dC` hot call sites when accidental out-of-line regressions are suspected.

### 6.2 Finding hidden costs and testing latency claims

6. **Test-only edits consumed about 13% of Line 3’s timing budget**
   - **Problem.** An extra unit test could trigger another timing run even with identical benchmark binaries.
   - **Fix.** Reuse a completed run only for the same candidate with a complete matching key. Record the original run ID. A missing field forces a rerun.
     - Compare both binary hashes, baseline revision, inputs, seeds, pacing and reset.
     - Match loaded dependencies, environment and observed host configuration.
     - Match the harness, evaluator, stage and active contract.
     - Reuse adds no fresh pairs. New candidates need fresh confirmation, final comparisons always use new data and correctness runs on the exact tree.

7. **A flat list of symptoms hid larger costs**
   - **Problem.** Going straight to assembly can miss blocking elsewhere. One change measured `+0.3 ns` before larger costs were removed and `-14.2 ± 6.9 ns` afterwards.
   - **Fix.** Always validate the measurement at L0. Then investigate the first plausible constraint, skipping layers already ruled out.
     - **L1** compares wall and CPU time for redundant work, OS scheduling and I/O.
     - **L2** checks scaling, lock contention and cross-core transfers.
     - **L3** uses [Roofline for streaming throughput and TMA for control flow and latency](/posts/roofline-tma-bottleneck-analysis/). Without hardware counters, use `C/D` probes on demand.
     - **Compute probe.** Repeated branch history can make prediction easier and bias `C` down.
     - **Data probe.** Removing address dependencies can increase memory-level parallelism (MLP) and bias `D` down.
     - **Stopping.** Under `floors.md`, disable floor-based stopping if either assumption is doubtful.

8. **Back-to-back replay hid latency under realistic arrivals**
   - **Problem.** Adjacent messages can overlap in execution. A good mean on one thread says little about bursts, rare stalls or a queue between cores.
   - **Fix.** Add **Low-Latency** to either mode for the relevant claims (`references/low-latency.md`).
     - Compare paced arrivals and bursts against back-to-back replay. Verify cold-cache starts separately and track hot functions in bytes.
     - Force slow paths separately. Compare paired run-level P99 and P99.9 with independent tolerances and intervals.
     - For cross-core handoff, pin both ends, specify traffic and ordering, run TSan separately and use `perf c2c` where supported.

**Two questions remain open in `KNOWN_GAPS.md`.**

- [Layout drift and line-wide inference](/projects/promotion-gate-modeling/) remain under study in `promotion-gate-audit`. The audit plan alone cannot quantify false landings across an adaptive line.
- Continuous and rotated sessions still need a matched comparison with the same workload, starting revision, model settings, budget and runner. Line 3 alone cannot isolate rotation.
