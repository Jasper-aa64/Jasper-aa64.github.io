---
title: "PerfHone 0.1: Workflow Evolution"
date: 2026-12-30
slug: "opt-skill-evolution"
description: "Seven stages from noisy benchmarks to PerfHone 0.1. Why Core keeps fixed pairs, how to detect host noise and how event templates reduce mutation maintenance."
weight: 8
toc: true
---

On the order book, rejecting an idea took two minutes. Verifying a successful change could take half an hour. The seven stages through PerfHone 0.1 trace which checks earned that time and which ones we changed. See the [current workflow](/projects/opt-skill-architecture/) for the rules and the [statistical model](/projects/promotion-gate-modeling/) for their limits.

> Every reported speedup needs a reproducible comparison and a test that detects the failure at risk.

<svg viewBox="0 0 800 548" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Seven stages from AI benchmarks to host noise checks, event coverage and build deduplication in PerfHone 0.1." style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:ui-sans-serif,system-ui,'Segoe UI',sans-serif">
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
  <rect class="ose-bg" width="800" height="548" rx="10"/>
  <text class="ose-hdr" x="20" y="30">Stage</text>
  <text class="ose-hdr" x="164" y="30">Problem</text>
  <text class="ose-hdr" x="488" y="30">Change and result</text>
  <path class="ose-ln" d="M84 74V496"/>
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
  <rect class="ose-s2" x="18" y="394" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="411">S5 PerfHone 0.0</text>
  <text class="ose-hd" x="28" y="429">Lean workflow</text>
  <text class="ose-mut" x="28" y="445">Funnel &amp; low latency</text>
  <rect class="ose-box" x="162" y="394" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="410">Session resets, read caps and setup overhead</text>
  <text class="ose-t" x="172" y="427">Test-only re-timing used ~13% of the budget</text>
  <text class="ose-t" x="172" y="444">Flat routing, missing low-latency checks</text>
  <path class="ose-arr" d="M464 424H480"/>
  <polygon class="ose-ah" points="486,424 478,420 478,428"/>
  <rect class="ose-s2" x="486" y="394" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="408">Continuous · Core / Paper/Audit / Low-Latency</text>
  <text class="ose-t" x="496" y="421">Fast/Fine · Change-triggered mutations</text>
  <text class="ose-t" x="496" y="434">L0–L3 · Full-key cache · Tail checks</text>
  <text class="ose-t" x="496" y="447">SKILL.md shrank 32.5%</text>
  <rect class="ose-s3" x="18" y="464" width="132" height="64" rx="7"/>
  <text class="ose-hd" x="28" y="482">S6 PerfHone 0.1</text>
  <text class="ose-hd" x="28" y="501">Host noise</text>
  <text class="ose-mut" x="28" y="518">Events &amp; builds</text>
  <rect class="ose-box" x="162" y="464" width="302" height="64" rx="6"/>
  <text class="ose-t" x="172" y="478">Mid-run noise wastes the timing budget</text>
  <text class="ose-t" x="172" y="492">100+ hand-written mutations go stale</text>
  <text class="ose-t" x="172" y="506">Prep refactors fail in isolation</text>
  <text class="ose-t" x="172" y="520">Identical builds count as distinct layouts</text>
  <path class="ose-arr" d="M464 496H480"/>
  <polygon class="ose-ah" points="486,496 478,492 478,500"/>
  <rect class="ose-s3" x="486" y="464" width="298" height="64" rx="6"/>
  <text class="ose-t" x="496" y="478">HOST_NOISY control pairs</text>
  <text class="ose-t" x="496" y="492">Event templates · Incremental Mull · Alive2</text>
  <text class="ose-t" x="496" y="506">Two-step atomic edits · SHA-256 dedup</text>
  <text class="ose-t" x="496" y="520">25 sources indexed by mechanism</text>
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

## 7. Sixth revision: PerfHone 0.1 adds a host noise check, simplifies testing and keeps complex statistics out of Core

### 7.1 Why Core keeps fixed pairs over anytime E-values or a 20-way error budget

1. **Each extra look or candidate creates another chance for a false win.**
   - **One candidate.** A fixed 16-pair test must finish even if a large gain looks clear by pair 7. Suppose we recompute an ordinary two-sided 95% interval after every pair and stop as soon as it falls entirely below zero. A null patch needs just one lucky stretch. The 2.5% false-win rate for a single look no longer applies.
   - **One line.** Take 20 independent ineffective candidates, each with a 2.5% false-win rate. Avoiding every false win requires multiplying 0.975 by itself 20 times. The chance of at least one false win is $1-0.975^{20}\approx40\%$.

2. **Anytime stopping requires fair odds on every bet.** Imagine 1,000 people entering a fair casino with one coin each. This represents a patch with zero effect. Players check their balance after every bet and cash out at 40 coins or more. Balances stay nonnegative. Given everything so far, the expected next balance cannot exceed the current one.
   - **Why can they keep looking?** Include cash already taken home. The expected total after any round is at most 1,000 coins. Each winner accounts for at least 40, so the expected number of winners is at most $1000/40=25$. More than 25 can win on a given night. For each player starting with one coin, the chance of ever crossing is at most $1/40=2.5\%$. Each balance is an E-value measuring evidence. The sequence is an anytime-valid e-process.
   - **Large gain.** Multiply by 1.8 on a favorable round and 0.2 otherwise. Equal odds under zero effect give an average multiplier of 1. Seven favorable rounds take the balance through `1 → 1.8 → 3.24 → … → 61.2`. Round 6 yields only 34.0. Round 7 clears 40, so stopping early is valid.
   - **Ineffective patch.** Even after two wins, a single 0.2 multiplier cuts 3.24 to 0.648.

3. **Opening noise cannot guarantee fair odds later.**
   - **Fast exponential test.** The opening jitter sets the odds. On Line 4c, variability rose to about 4.5 times its opening level. Noise alone could now produce apparently large gains often enough for high payouts to push the average multiplier above 1. In an offline stress simulation with that drift, **98.54%** of 20-step null lines had at least one false win. The real Line 4c had zero landings.
   - **Conservative test.** Under assumptions such as symmetric noise, a `tanh` multiplier can avoid a variance bound. Each round returns less than twice the stake. If line-wide correction raises the threshold from 40 to 400, compounding at 1.4 per round yields only about 218 after 16 rounds. Crossing takes 18.

4. **Splitting 5% across 20 steps leaves 0.25% per step.** At fixed sample size, that stricter cutoff can miss many genuine 1%–2% gains. A second check costs extra runs only for the few survivors.
   - **Two independent checks.** Suppose each falsely passes 2.5% of null patches and the second uses fresh independent data. The chance of passing both is $2.5\%\times2.5\%=0.0625\%$. Across 20 independent null candidates, the chance of any false win falls to $1-(1-0.000625)^{20}\approx1.2\%$.
   - **Fixed layout bias.** If code placement alone makes one binary 1% faster, fresh timings of the same binaries can reproduce that 1%. Isolating the effect requires independent layout variation on both arms.
   - **Core policy.** Screening can be loose, so the illustrative 1.2% carries no line-wide guarantee. Select at most one variant per hypothesis. Lock Fast or Fine by a predeclared rule and confirm on a fixed number of fresh pairs without extending or switching tiers.
   - **Paper/Audit targets.** Only this mode considers anytime stopping and online error spending. Familywise error rate (FWER) measures the probability of any false landing. `e-LOND` controls false discovery rate (FDR), the expected fraction of false wins among accepted results.

### 7.2 Detecting host noise during a run (`HOST_NOISY`)

Line 4c passed opening A/A checks, then grew noisier. Continuing would consume budget and could turn host instability into consecutive misses. PerfHone 0.1 checks the standard deviation of paired differences at fixed screening and confirmation boundaries before scoring either outcome.

1. **Freeze the trigger at opening.** One choice is three times the larger of opening A/A paired standard deviation and timer resolution. With 2 ns and 1 ns respectively, 6 ns triggers two fresh A/A pairs under matching conditions. Use the **same baseline executable** on both arms. Exclude diagnostic pairs from the estimate.
2. **Compare each absolute difference with the trigger.**
   - **7 ns and 8 ns.** Both reach 6 ns. Log `INFRA / HOST_NOISY`, invalidate the stage and pause. Charge the runs without adding a miss. Retry only after A/A recovers and the contract permits it.
   - **7 ns and 2 ns.** One falls below the trigger. Keep the original decision rule and flag possible candidate variability. Two pairs cannot establish the cause. A wide interval alone never justifies a retry.

### 7.3 Same-key event templates, optional incremental Mull mutations and Alive2 checks

1. **Count complete events in differential fuzzing.** A generator that keeps changing order IDs can run a million times without canceling a partially filled order. Reuse one ID to place 10 shares, fill 4 and cancel the remaining 6. Check the level quantity against an independent model. For example, require 10 complete sequences per seed and count preconditions, actions and result assertions separately. Insufficient coverage is `INFRA`. A wrong candidate state is `FAIL`.
2. **Keep a small set of behavioral anchors.** A refactor can leave hundreds of static `sed` substitutions `BROKEN`. Keep one deliberate fault per risk. Require the original to pass and count `KILLED` only when the intended check detects the fault. Mutation build failures, timeouts and harness errors always count as `INFRA`.
3. **Choose optional LLVM checks by change.**
   - **Mull.** Before merge, select lines from `git diff` against the actual base for incremental LLVM IR mutations. Review survivors for equivalence. Retain checks on indirect callers and shared state.
   - **Alive2.** For pure local arithmetic, bitwise or SIMD rewrites, check for new undefined behavior (UB) under declared input assumptions and unrolling bounds. Equivalence requires both directions. Timeouts and unsupported IR are inconclusive.

### 7.4 Two-step candidates, profile summaries and build identity

1. **Evaluate a preparatory refactor with its dependent speedup.** Splitting a loop may save nothing until the next patch vectorizes it. Enable two-step candidates at opening and declare both edits in advance. This avoids the complexity of Monte Carlo tree search (MCTS). Check the preparation locally and keep it off the baseline. Screen the combined diff against the last landing, confirm on fresh pairs and check guards and the exact tree. Land or discard both together. Charge two patches and both costs, with one miss for a valid failure.
   - **Dead ends.** Record expected savings, offsetting cost or failed premise, budget spent and evidence needed to revisit. Mark unknown causes explicitly.
2. **Explain the cost in the profile summary.** Link raw data and record the hot function, share and denominator, suspected cost, instruction delta and inlining changes. Function microbenchmarks or local instrumentation can rank variants. Retain the contracted workload screen. Confirmation and timing guards require fresh pairs of full uninstrumented binaries.
3. **Report peak RSS by default.** When explicitly requested, a growth guard can allow `max(5% of baseline RSS, 1 MiB)`. An 8 MiB baseline gets 1 MiB of headroom so page jitter has less influence on small baselines.
4. **Record executable SHA-256 for every build and measurement arm.** Five records across Lines 4b/4c shared one digest. They count as one build and cannot estimate layout variation.
5. **Log baseline defects separately.** Reproduce on the unmodified version and save the triggering input and evidence. Keep the fix separate so a behavior change cannot count as a speedup.

### 7.5 Literature and companion paper

- [`references/literature.md`](https://github.com/Jasper-aa64/performance-optimization-skill/blob/main/references/literature.md) indexes 25 verified scholarly sources by mechanism, plus Mull documentation. Projects set their own thresholds.
- [promotion-gate-audit](https://github.com/Jasper-aa64/promotion-gate-audit) hosts the companion paper and reproducible audit of paired confirmation and line-wide inference.
