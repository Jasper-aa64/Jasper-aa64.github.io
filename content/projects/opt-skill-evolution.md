---
title: "Performance Optimization Skill: Evolution from Naive AI Loops to vnext"
date: 2026-12-27
slug: "opt-skill-evolution"
description: "Treating the optimization workflow itself as an optimization line: how performance-optimization-skill evolved from a naive AI score-tracking loop across early stops, false rejections, VM noise, multiple testing, 18 context compactions, and low-latency gaps."
weight: 8
toc: true
---

The two companion pages cover the framework's [current architecture and workflow](/projects/opt-skill-architecture/) and the [statistical modeling behind the promotion gate](/projects/promotion-gate-modeling/). This page treats **the optimization workflow itself** as a dedicated optimization line: tracing real commits (`c917ff6` through `e4d041a`) and live runs (WonderTrader and order-book Lines 1/2/3) to show which failure mode hit at each stage, what changed, what measurements moved, and what remains for the next revision.

> Core principle of an automated optimization workflow: the goal is not to prompt the model into writing cleverer patches on the first try, but to fence measurement noise, correctness blind spots, and context growth behind mechanical rules so every change is attributable, reproducible, and resumable.

<svg viewBox="0 0 800 476" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Six-stage evolution of performance-optimization-skill: from Stage 0 naive AI score loop, through Stage 1 continuous line and two floors, Stage 2 fixed-round paired intervals and split machines, Stage 3 multiple-comparison correction and mutation gates, Stage 4 vnext per-candidate session rotation and single runner (0 compactions), to Stage 5 four-layer funnel, TMA/Roofline, and low-latency tail gates." style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:ui-sans-serif,system-ui,'Segoe UI',sans-serif">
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
  <text class="ose-hd" x="28" y="138">S1 Oct</text>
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
  <text class="ose-hd" x="28" y="208">S2 Early Dec</text>
  <text class="ose-mut" x="28" y="228">Paired gate &amp; split</text>
  <rect class="ose-box" x="162" y="184" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="208">Max A/A diff killed an 8/8 real win;</text>
  <text class="ose-t" x="172" y="228">VM faked cycles (±9 ns), missed peak bugs</text>
  <path class="ose-arr" d="M464 214H480"/>
  <polygon class="ose-ah" points="486,214 478,210 478,218"/>
  <rect class="ose-s1" x="486" y="184" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="208">Fixed-n paired t-CI, content/extreme check,</text>
  <text class="ose-t" x="496" y="228">VM counting + physical desktop timing</text>
  <rect class="ose-s2" x="18" y="254" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="278">S3 Dec 24</text>
  <text class="ose-mut" x="28" y="298">Multi-CI &amp; mutants</text>
  <rect class="ose-box" x="162" y="254" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="278">4-cell FWER ~18.5%; multi-variant luck;</text>
  <text class="ose-t" x="172" y="298">checked path diverged from timed path</text>
  <path class="ose-arr" d="M464 284H480"/>
  <polygon class="ose-ah" points="486,284 478,280 478,288"/>
  <rect class="ose-s2" x="486" y="254" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="278">Bonferroni, 1 variant/hyp, post-timer hash,</text>
  <text class="ose-t" x="496" y="298">131 behavioral mutants, card=none path</text>
  <rect class="ose-s3" x="18" y="324" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="348">S4 Dec 25</text>
  <text class="ose-mut" x="28" y="368">vnext runtime</text>
  <rect class="ose-box" x="162" y="324" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="348">150k cap caused 18 compactions (50.4% write);</text>
  <text class="ose-t" x="172" y="368">full gate per landing took 25–30m (1.1/h)</text>
  <path class="ose-arr" d="M464 354H480"/>
  <polygon class="ose-ah" points="486,354 478,350 478,358"/>
  <rect class="ose-s3" x="486" y="324" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="348">1 session/hyp + 3-state runner + tiered gate</text>
  <text class="ose-t" x="496" y="368">-&gt; Line 3: 0 compactions, ~5.2 hyps/h</text>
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

## 1. Starting Point (S0): Three Gaps in a Naive AI Score Loop

The initial setup for letting a coding agent optimize code is simple: hand it a hot path and a benchmark command, then loop "edit code -> run tests -> run benchmark -> keep if faster". Within half an hour, three structural gaps show up:

1. **Treating machine noise and selection bias as real speedups**
   - In the public reference [auto_optimization](https://github.com/zjusharkyu/auto_optimization), running this loop on an order-book program for 30 minutes produced 20 rounds and kept 7 edits; 5 of the 7 claimed only 0.2%–0.8% each with no variability bounds recorded.
   - Using the same run both to select a candidate and to declare it faster guarantees lucky fluctuations get promoted and fail to reproduce later.
2. **Weak unit tests miss silent semantic regressions**
   - Typical unit tests exercise happy paths; if the model moves work outside the timed window, breaks extreme boundary values, or skips state updates, the suite still passes.
3. **Unbounded single-session context causes late-stage loops**
   - Dumping optimization guides, profiler logs, and rejected patches into one growing conversation fills the context window; once compacted, the model forgets prior dead ends and retries the same failed ideas.

**Three non-negotiable rules set from S0** (preserved across every later version):
- **Correctness is an absolute veto**: any output mismatch rejects the patch regardless of speedup.
- **Fresh data for confirmation**: screening decides what advances; landing relies strictly on newly collected confirmation runs.
- **Progressive disclosure**: load a compact routing table first, and read only the single card or spec matched by observed signals.

## 2. Continuous Line & Two Floors (S1, Oct 2026): Fixing Early Stops and Blind Tuning

After extracting the workflow into a standalone, project-agnostic repository (`c917ff6`, `76cc230`), the first long runs exposed three failure modes:

1. **Patch-count caps caused premature stops**: on an 8-hour budget, stopping after a fixed number of landed patches terminated the run in 44 minutes while most candidate directions remained untested.
2. **No direction signal without hardware PMU**: on virtual machines or WSL1 where `perf` hardware counters are unavailable, there was no way to tell whether the code waited on compute or on memory.
3. **Lost state across resets and drifting baselines**: after session resets the model lost track of tried directions, and unlocked compiler flags or synthetic inputs produced gains disconnected from production builds.

**Fixes introduced (`6180d26` -> `673d186`)**:
- **Read-only contract + disk ledger**: freeze production build flags, workload distance, guard metrics, and stopping rules up front; write each step to `ledger.md` and append-only `candidates.tsv` so any session reset resumes cleanly from disk.
- **Hypothesis- and stall-based stopping**: stop by total hypotheses, consecutive non-landings, or timing budget; close a failed implementation before closing the entire direction (`7bcb6f3`).
- **Compute floor `C` and data floor `D`**: without PMU, shrink the working set into L1/L2 to measure compute-only `C`, and strip compute while keeping the exact loads and stores to measure memory-only `D` (`74a086a` ensured stores are kept and items stay distinct), comparing both against measured `T`.

## 3. Paired Statistical Gate & Split Machines (S2, Early Dec 2026): Ending Ad-Hoc Thresholds

During the December WonderTrader optimization lines, ad-hoc rules and virtualization artifacts broke down:

1. **An ad-hoc threshold killed a real win**: on Dec 10, inventing a "maximum A/A difference" cutoff rejected a genuine optimization that won **8/8 paired rounds**.
2. **Virtual-machine counter synthesis and heavy noise**: on the CentOS 7.9 VMware devbox, raw event `0x3c` was synthesized by the hypervisor and timing noise reached ±9 ns; empty clock calls alone took 26.7 ns, and fresh binaries exhibited load-address drift and allocator bimodality (~200 ns vs. ~470 ns).
3. **Coarse summary checks missed edge bugs**: comparing aggregate summary metrics failed to catch subtle per-record or extreme-value mismatches.

**Fixes and measured impact (`7405ae3` -> `02dd653`)**:
- **Fixed-round paired t-interval**: compute required paired rounds up front from the declared minimum effect size and 80% power (`92e1d0d`), and decide solely on whether the confirmation paired 95% confidence interval sits strictly below 0 (`02dd653`).
- **Split work across machines by capability**: use the VM/Linux box for exact `callgrind` instruction counts and Linux checks, and a quiet physical Windows desktop for multi-copy rotated timing and ETW counters (`09aeb34`, `89e648f`); compare full output hashes on both machines first and never subtract nanoseconds across machines.
- **Measured result**: five WonderTrader patch groups reduced desktop latency from 431 to 210 ns/tick (`-221 ± 4`), VM latency from 566 to 361 ns/tick (`-204 ± 10`), and instructions per tick from 3,158 to 1,942.

## 4. Multiple-Testing Defense & Behavioral Mutants (S3, Dec 24, 2026): Closing Multi-Cell & Test Gaps

Moving the workflow onto multi-scenario `szse-orderbook` replays exposed risks that a single-pair model could not catch:

1. **Multi-cell testing and variant cherry-picking inflated false positives**: judging 4 workload cells simultaneously (two symbols × inorder/lossy) at uncorrected thresholds pushed the family-wise false-trigger rate to ~18.5%; trying several variants of one idea and sending only the fastest to confirmation leaked selection bias into confirmation.
2. **Checked path diverged from timed path, and ordinary tests missed subtle breaks**: if the timed binary did not verify final state, skipped updates went unnoticed; hand-written unit tests alone did not guarantee edge-branch sensitivity.
3. **Mandatory card tags blocked novel ideas**: requiring every hypothesis to cite an existing bottleneck card stalled valid project-specific optimizations.

**Fixes introduced (`88bd53d`, `4e8b969`)**:
- **Bonferroni correction + one variant per hypothesis**: adjust intervals across multiple cells, confirm at most one implementation variant per hypothesis, and move the contract into its own standalone read-only file.
- **Post-timer final-state hash + behavioral mutation gate**: hash the complete final state immediately after the timed loop; build 131 behavioral mutants in the order-book repository to verify that the test suite itself kills subtle semantic breaks.
- **Uncarded hypotheses (`card=none`)**: allow evidence-backed hypotheses outside existing cards and distill validated patterns into new cards after the line ends.

## 5. vnext Orchestration & Cost Control (S4, Dec 25, 2026): From 18 Compactions to 0

A full trajectory audit after order-book Line 2 showed that **the dominant bottleneck in cost and wall-clock time was no longer the statistical gate, but session orchestration**:

1. **A 150k compaction cap triggered an 18-compaction loop**: setting `CLAUDE_CODE_AUTO_COMPACT_WINDOW=150000` forced compaction around ~120k tokens once headroom was reserved, firing **18 compactions** across the line with 50.4% of token spend burned rewriting cache.
2. **Severe cost asymmetry between rejects and landings**: rejecting a hypothesis took ~2 minutes, while landing one ran 220 timing processes, full-day ASan/UBSan replay, 60 cross-platform mutation rebuilds, a full `callgrind` profile, and a fresh data-floor `D` trace—**25–30 minutes per landing**, throttling throughput to **~1.1 hypotheses/hour**.

**vnext changes and Line 3 comparison (`e4d041a`)**:
- **One fresh session per candidate**: each hypothesis starts in a clean short session, reads the disk ledger, runs the experiment, writes back, and exits—eliminating long-session compaction churn.
- **Unified runner + `line_state` helper**: scripts return explicit verdicts and remaining budgets so the model stops pasting raw logs or hand-computing intervals.
- **Post-confirm sanitizers & tiered verification**: run ASan/UBSan only after confirmation passes, tier mutation checks by risk, and refresh floors at milestones rather than rebuilding 60 mutants on every step.

| Metric | Line 2 (pre-vnext) | Line 3 M3 (vnext) |
|---|---|---|
| Forced context compactions | 18 (50.4% cache writes) | **0** |
| Hypothesis throughput | ~1.1 / hour | **~5.2 / hour** |
| Landing & re-check outcome | Landed core wins, but 25–30m verify per step | 12/18 landed; inorder **-64.7% / -64.2%**; 48 adjacent re-checks: **47 faster, 1 unresolved, 0 regressions** |

## 6. Next Revision Roadmap (S5): Four-Layer Funnel, TMA/Roofline & Low-Latency Gates

Reviewing Line 3 alongside production low-latency trading requirements pinpointed four remaining gaps for the next revision:

1. **Eliminate redundant re-timing and close a floor blind spot**
   - **Binary-hash caching**: in Line 3, test-only edits triggered full re-timing and wasted ~13% of the budget; skip re-timing whenever the benchmark binary hash is unchanged.
   - **Branch-predictor confounding warning in `floors.md`**: shrinking inputs into L1/L2 to measure compute floor `C` makes branch history artificially regular and can understate true misprediction cost on long sequences.

2. **Replace the flat symptom table with a four-layer diagnostic funnel**
   - A flat table with CPU-hot first pulls the agent straight into microarchitecture, missing larger outer-layer system/I/O/lock costs and suffering from masking (in the split-machine case, one patch measured `+0.3 ns` initially and `-14.2 ± 6.9 ns` once larger outer costs were removed).
   - Enforce a strict top-down order:
     - **Layer 0 (Measurement validity)**: timing harness, A/A noise, workload representativeness, and output hash parity;
     - **Layer 1 (Architecture, OS & I/O)**: redundant work, syscalls, kernel networking, and scheduling jitter;
     - **Layer 2 (Concurrency & cross-core)**: lock contention, false sharing, and inter-core handoff;
     - **Layer 3 (Single-core on-CPU)**: route by code shape—streaming/throughput code to **Roofline**, control-flow/latency code to **TMA** on bare-metal Linux, and fallback to two floors `C / D` without PMU (see [Roofline Model and Top-Down Microarchitecture Analysis](/posts/roofline-tma-bottleneck-analysis/)).

3. **Close three low-latency production fidelity gaps**
   - **Break back-to-back cross-message overlap**: continuous replay loops overlap adjacent messages in the OoO window and keep I-cache/BTB artificially hot; add paced/idle-gap cold-cache re-checks and track hot-function code size.
   - **Add tail-latency gates beyond mean time**: average replay time is dominated by 99% fast-path traffic; pair uninstrumented fast-path timing with targeted slow-path replay and per-message P99 / P99.9 gates.
   - **Promote cross-core handoff into contract templates**: turn `perf c2c`, TSan, and core-isolation checks from general cards into concrete continuous-line gate templates.

4. **Move code-layout confounding from ad-hoc avoidance to statistical modeling**
   - Why adding rounds on a single binary inflates false landings, how to construct $K$ randomized layout variants on both sides, and line-level multiple-testing accounting are tracked in [Promotion Gate: Statistical Modeling & Research Design](/projects/promotion-gate-modeling/).
