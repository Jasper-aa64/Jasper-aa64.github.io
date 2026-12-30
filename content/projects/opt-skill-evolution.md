---
title: "PerfHone 0.1: Workflow Evolution"
date: 2026-12-30
slug: "opt-skill-evolution"
description: "Seven stages from noisy benchmarks to Universal PerfHone 0.1, with branching search, independent confirmation, checks by toolchain and environment, and separate source and build gains."
weight: 8
parent_track: "track-perfhone"
toc: true
---

On the order book, rejecting an idea took two minutes. Verifying a successful change could take half an hour. The seven stages through PerfHone 0.1 trace which checks earned that time and which ones we changed. See the [current workflow](/projects/opt-skill-architecture/) for the rules and the [statistical model](/projects/promotion-gate-modeling/) for their limits.

> Every reported speedup needs a reproducible comparison and a test that detects the failure at risk.

<svg viewBox="0 0 800 548" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Seven stages from AI benchmarks to Universal PerfHone 0.1 with branching search, one landed chain and separate source and build gains." style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:ui-sans-serif,system-ui,'Segoe UI',sans-serif">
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
  <text class="ose-hd" x="28" y="501">Universal workflow</text>
  <text class="ose-mut" x="28" y="518">Self-contained</text>
  <rect class="ose-box" x="162" y="464" width="302" height="64" rx="6"/>
  <text class="ose-t" x="172" y="478">A refactor may pay off only in combination</text>
  <text class="ose-t" x="172" y="492">Toolchains support different checks</text>
  <text class="ose-t" x="172" y="506">Shared hosts can disturb both arms</text>
  <text class="ose-t" x="172" y="520">Layout bias persists across reruns</text>
  <path class="ose-arr" d="M464 496H480"/>
  <polygon class="ose-ah" points="486,496 478,492 478,500"/>
  <rect class="ose-s3" x="486" y="464" width="298" height="64" rx="6"/>
  <text class="ose-t" x="496" y="478">Beam · Two-step edits · One landed chain</text>
  <text class="ose-t" x="496" y="492">Event templates and anchors · Alive2 · Mull</text>
  <text class="ose-t" x="496" y="506">AB/BA · Duet · TUNA screening</text>
  <text class="ose-t" x="496" y="520">Separate source and build tests · 29 sources</text>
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

## 7. Sixth Revision · Universal PerfHone 0.1 {#universal-perfhone}

**Projects share acceptance rules and choose checks to fit their risks and environment.**

- **Core**. The skill includes the entire workflow from diagnosis through independent confirmation. The personal blog and bottleneck cards are optional.
- **Scenario**. Choose correctness checks and pairing by toolchain and host capabilities. The project runner performs the measurements.
- **Worked example**. The order book below illustrates event coverage. Each project specifies its own events, thresholds and budget.

### 7.1 Why Core keeps fixed pairs over anytime E-values or a 20-way error budget {#fixed-pairs}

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

4. **Splitting 5% across 20 steps leaves 0.25% per step.** With fixed sample sizes, a stricter cutoff can miss genuine 1%–2% gains.
   - **Loose mean screen and one formal confirmation**. Freeze the selected candidate and artifacts. Under a true null, a continuous one-sided 2.5% test on independent fresh data still has about **2.5%** false positives conditional on selection. The screen only ranks candidates.
   - **Two independent formal confirmations**. For the same fixed null winner, require both tests to pass, independently of each other and of screening. Only then does $2.5\%\times2.5\%=0.0625\%$ apply. Across 20 independent null candidates, the chance of any false win is about 1.2%.
   - **Fixed layout bias.** If code placement alone makes one binary 1% faster, fresh timings of the same binaries can reproduce that 1%. Isolating the effect requires independent layout variation on both arms.
   - **Core policy.** Screening can be loose, so the illustrative 1.2% carries no line-wide guarantee. Select at most one variant per hypothesis. Lock Fast or Fine by a predeclared rule and confirm on a fixed number of fresh pairs without extending or switching tiers.
   - **Paper/Audit targets.** Only this mode considers anytime stopping and online error spending. Familywise error rate (FWER) measures the probability of any false landing. `e-LOND` controls false discovery rate (FDR), the expected fraction of false wins among accepted results.

### 7.2 Pairing and `HOST_NOISY` {#pairing}

**Choose pairing for the environment and calibrate it with A/A and a known slowdown.**

- **Isolated resources or likely interference**. Randomize serial AB/BA order and check for carryover.
- **Common jitter on shared cloud hosts**. Evaluate [Duet](https://arxiv.org/abs/2001.05811v2) `[B4]` with synchronized starts on separate cores and swapped placements. Validate symmetric interference, lower paired variance and detection of known slowdowns, then calibrate a ratio interval.
- **Time-varying service traffic**. Match replicas or cross over in blocks by traffic, machine and time window.
- **Noisy tuning**. Use validated [TUNA](https://arxiv.org/abs/2503.01801v2) `[B5]` stability feedback only to rank candidates during screening. Keep all raw data, including adverse samples, and leave formal confirmation unchanged.

**Diagnose host noise separately.** Set a trigger, diagnostic pair count and reserve per cell. The 3× multiplier and 2 pairs below are a reference policy with no universal error guarantee.

Line 4c passed opening A/A checks, then grew noisier. Continuing would consume budget and could turn host instability into consecutive misses. PerfHone 0.1 checks the standard deviation of paired differences at fixed screening and confirmation boundaries before scoring either outcome.

1. **Freeze the trigger at opening.** One choice is three times the larger of opening A/A paired standard deviation and timer resolution. With 2 ns and 1 ns respectively, 6 ns triggers two fresh A/A pairs under matching conditions. Use the **same baseline executable** on both arms. Exclude diagnostic pairs from the estimate.
2. **Compare each absolute difference with the trigger.**
   - **7 ns and 8 ns.** Both reach 6 ns. Log `INFRA / HOST_NOISY`, invalidate the stage and pause. Charge the runs without adding a miss. Retry only after A/A recovers and the contract permits it.
   - **7 ns and 2 ns.** One falls below the trigger. Keep the original decision rule and flag possible candidate variability. Two pairs cannot establish the cause. A wide interval alone never justifies a retry.

### 7.3 Correctness by behavior and toolchain {#correctness}

1. **Count only complete sequences in stateful differential fuzzing**
   - **Same-key template**. A million runs with different order IDs might never cancel a partial fill. On one ID, place 10 shares, fill 4 and cancel the remaining 6. Compare level quantity with an independent model after each step.
   - **Coverage floor**. For example, require 10 complete hits per critical event per seed in advance. Count the linked precondition, trigger and checked outcome separately.
   - **Classify failures**. Inadequate generation or instrumentation is `INFRA`. Wrong candidate state or a missing required transition is `FAIL`.
2. **Use behavioral anchors to test fault detection**
   - **Keep one deliberate fault per risk**. Require a passing original and count `KILLED` only when the intended check detects the fault. A surviving required anchor blocks landing.
   - **Stale rules, mutation build failures, timeouts and framework errors always count as `INFRA`**. None qualifies as `KILLED`.
3. **Combine checks by risk and toolchain**
   - **Alive2** checks bounded LLVM IR refinement from original to candidate for supported local rewrites, including new undefined behavior on defined inputs. Equivalence requires both directions. Timeouts, cases beyond the unrolling bound and unsupported IR remain inconclusive.
   - **Mull** supports compatible C/C++ Clang/LLVM builds. Select incremental mutations on `git diff` lines against the actual base, review survivors and retain checks for indirect callers and shared state.
   - **Rust** combines property and differential tests with Miri where applicable. An LLVM backend alone does not imply Mull support.
   - **Concurrency** requires real multithreaded stress for ordering, safety and progress, with separate race detection where supported.
   - **Floating point** requires preset absolute, relative or ULP error bounds, rounding and special-value behavior, and comparison against a trusted reference.

### 7.4 Branching search and one landed chain {#search}

**Exploration can extend an unlanded parent. Acceptance always compares against the latest landing.**

1. **Choose a search strategy by screening cost**
   - **Beam**. When several directions look plausible and a cheap proxy predicts full measurements, start with 2–3 slots. Branches share one budget and can run serially on one host.
   - **Single chain**. Narrow the search under preset rules when the proxy loses accuracy or gains approach measurement resolution.
   - **Two-step candidate**. For example, split a loop before vectorizing it. Enable this at opening and declare both steps up front. Check the prep locally for correctness only. Charge both patches, land or drop them together and count one miss for a valid failure.

2. **Branches share failure evidence**
   - **Scope the failure**. Record expected savings, observed costs, failed premise, budget spent and evidence needed to revisit. A failed implementation alone rules out only that implementation.
   - **Fusion creates a new candidate**. Record every parent, assign a new ID, repeat checks and screen the full diff. The combination needs independent confirmation and inherits no parent result.

3. **Only verified winners advance the baseline**
   - Select at most one variant per hypothesis. Confirm against the current baseline on fresh pairs, check guards and verify the exact tree.
   - A landing invalidates outstanding comparisons against the previous baseline. Keep the history and screen promising ideas again under new IDs.

### 7.5 Profile evidence and build identity {#evidence}

1. **Keep evidence for every attempt.** Link each candidate ID to the artifacts run and their costs. Charge failed attempts too.
2. **Explain the cost in the profile summary.** Link raw data and record the hot function, share and denominator, suspected cost, instruction delta and inlining changes. Function microbenchmarks or local instrumentation can rank variants. Retain the contracted workload screen. Confirmation and timing guards require fresh pairs of full uninstrumented binaries.
3. **Report peak RSS by default.** When explicitly requested, a growth guard can allow `max(5% of baseline RSS, 1 MiB)`. An 8 MiB baseline gets 1 MiB of headroom so page jitter has less influence on small baselines.
4. **Record executable SHA-256 for every build and measurement arm.** Five records across Lines 4b/4c shared one digest. They count as one build and cannot estimate layout variation.
5. **Log baseline defects separately.** Reproduce on the unmodified version and save the triggering input and evidence. Keep the fix separate so a behavior change cannot count as a speedup.

### 7.6 Source, build and end-to-end gains {#source-build}

**Repeated timing of the same binaries preserves fixed layout differences.** If a loop rewrite and PGO ship in one build, even a reproducible gain cannot separate their contributions.

- **Phase A**. Compare `S0+B0 -> S1+B0` first. Rewrite only the loop under the original build configuration and record changes in function addresses and hot code size.
- **Phase B**. Compare `S1+B0 -> S1+B1` next. Freeze the accepted loop logic and train PGO on inputs separate from confirmation. Inlining and vectorization can also change, so report a build gain unless the layout effect is isolated. See [B16 Frontend Fetch and Code Layout](/ref/bottlenecks/#code-layout-frontend).
- **End to end**. Compare `S0+B0 -> S1+B1` directly on fresh data. If each phase cuts time by 10%, 100 ns becomes 90 ns and then 81 ns, a 19% total reduction. The actual gain still requires an independent measurement.

### 7.7 Rule helpers and project runners {#helpers}

**The project runner builds, schedules, measures and makes statistical decisions.** The bundled scripts process supplied data. The standard-library suite for all three passed 53/53 tests.

- `scripts/line_state.py` persists snapshots and appends and queries ledger events.
- `scripts/decision_check.py` provides 10 pure rule helpers with no third-party dependencies. They check candidate state, lineage, costs, artifact identity, host noise, event coverage and mutation outcomes.
- `scripts/render_convergence_chart.py` renders supplied TSV data. It no longer hardcodes domain fields and leaves the footer blank unless given `--footer`.

### 7.8 Literature and companion paper {#literature}

- [`references/literature.md`](https://github.com/Jasper-aa64/performance-optimization-skill/blob/main/references/literature.md) groups 29 entries by mechanism. The 27 scholarly sources include BOLT and Propeller. The other two entries document GCC and Mull.
- [promotion-gate-audit](https://github.com/Jasper-aa64/promotion-gate-audit) hosts the companion paper and reproducible audit of paired confirmation and line-wide inference.
