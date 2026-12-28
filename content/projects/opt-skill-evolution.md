---
title: "Performance Optimization Skill: Workflow Evolution"
date: 2026-12-27
slug: "opt-skill-evolution"
description: "Treating the optimization workflow itself as an evolution line: how performance-optimization-skill grew from a naive AI score-tracking loop across early stops, false rejections, VM noise, multiple testing, heavy verification, and low-latency gaps."
weight: 8
toc: true
---

The two companion pages cover the framework's [current architecture and workflow](/projects/opt-skill-architecture/) and the [statistical modeling behind the promotion gate](/projects/promotion-gate-modeling/). This page treats **the optimization workflow itself** as an evolution line—following the real bottlenecks hit in practice to show how a simple "let the AI edit and benchmark" loop grew into its current form, and which known gaps remain queued for the next revision.

> Core principle of an automated optimization workflow: the hard part is not getting the model to write cleverer patches, but boxing measurement noise, correctness blind spots, and long-session drift behind mechanical rules so every step stays attributable, reproducible, and resumable.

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

## 1. Starting Point: Why a Naive AI Score Loop Breaks Down Fast

The most direct way to automate optimization with a coding agent is simple: hand it a hot path and a benchmark command, then loop "edit code -> run unit tests -> run benchmark -> keep if faster". Within half an hour, three structural flaws appear:

1. **Mistaking machine noise and luck for real speedups**
   - In the public reference [auto_optimization](https://github.com/zjusharkyu/auto_optimization), running this loop on an order-book program for 30 minutes ran 20 rounds and kept 7 edits; 5 of the 7 claimed only 0.2%–0.8% each with no noise bounds reported.
   - Using the same benchmark run both to pick a winner and to declare a speedup lets lucky fluctuations land and fail to reproduce later.
2. **Routine unit tests miss silent semantic regressions**
   - Ordinary tests focus on happy paths; if the model shifts work out of the timed window, breaks extreme boundary values, or skips state updates, the suite still passes.
3. **Long single sessions drift and loop back into dead ends**
   - Piling guides, profiler dumps, and rejected tries into one growing conversation buries relevant evidence; once context truncates, the model forgets prior dead ends and retries the same failed ideas.

**Three ground rules established from the start**:
- **Correctness is an absolute veto**: any output mismatch rejects the patch regardless of reported speedup.
- **Separate screening from confirmation**: screening only decides what advances; landing relies strictly on fresh confirmation runs.
- **Progressive disclosure**: load a compact routing table first, and read only the single card or spec matched by observed signals.

## 2. First Upgrade: Sustaining Long Runs and Finding Direction Without PMU

Once the baseline rules were split into a standalone, project-agnostic workflow, the first extended runs hit three practical walls:

1. **Patch-count limits caused premature stops**: on an 8-hour budget, capping landed patches halted a line after only 44 minutes while most candidate directions remained untested.
2. **Blind tuning without hardware counters**: on virtual machines or WSL1 where `perf` hardware counters are unavailable, seeing a hot function still could not separate instruction work from memory wait.
3. **Lost progress across resets and drifting build baselines**: session resets erased explored history, while unlocked compiler flags or synthetic workloads produced gains unrelated to production builds.

**What changed**:
- **Read-only contract + disk ledger**: freeze production build flags, workload distance, guard metrics, and stopping rules up front; persist every step to disk so interrupted sessions resume cleanly.
- **Hypothesis- and stall-based stopping**: stop by total hypotheses, consecutive non-landings, or timing budget; close a failed implementation before closing the broader direction.
- **Compute floor `C` and data floor `D`**: without PMU, shrink the working set into L1/L2 to measure compute-only `C`, and strip compute while preserving the exact loads and stores to measure memory-only `D` (ensuring stores survive optimization and addresses stay distinct), comparing both against measured `T` before choosing edits.

## 3. Second Upgrade: Replacing Ad-Hoc Cutoffs and Splitting Machines

Real WonderTrader optimization runs then exposed statistical false rejections and virtualization distortion:

1. **An ad-hoc cutoff rejected a genuine speedup**: using the "largest A/A difference" as a hard cutoff discarded a real patch that won **8 out of 8 paired rounds**.
2. **Synthesized VM counters and high timing noise**: on the CentOS 7.9 VMware box, cycle events were synthesized by the hypervisor and timing noise reached ±9 ns; empty clock calls alone took 26.7 ns, and fresh builds showed load-address shifts and allocator bimodality (~200 ns vs. ~470 ns).
3. **Aggregate checks missed boundary bugs**: checking only coarse summaries let subtle per-record or extreme-value mismatches slip through.

**What changed and measured impact**:
- **Fixed-round paired confidence interval**: size paired rounds ahead of time from the target minimum effect and 80% power; decide solely on whether the confirmation paired 95% confidence interval sits strictly below 0.
- **Split work across machines by capability**: use the VM/Linux box for exact `callgrind` instruction counts and Linux checks, and a quiet physical Windows desktop for rotated multi-copy timing and hardware counters; verify identical full output hashes on both machines first and never subtract nanoseconds across machines.
- **Measured result**: five WonderTrader patch groups reduced desktop latency from 431 to 210 ns/tick (`-221 ± 4`), VM latency from 566 to 361 ns/tick (`-204 ± 10`), and instructions per tick from 3,158 to 1,942.

## 4. Third Upgrade: Defending Multi-Scenario Lines and Proving Test Sensitivity

Moving the workflow onto multi-scenario `szse-orderbook` replays exposed three gaps beyond single-pair statistics:

1. **Multi-cell testing and variant cherry-picking inflated false positives**: judging 4 workload cells simultaneously (two symbols × inorder/lossy) at uncorrected thresholds pushed the family-wise false-trigger probability to ~18.5%; trying several variants of one idea and confirming only the fastest leaked selection bias into confirmation.
2. **Checked paths diverged from timed paths, and routine tests lacked proven sensitivity**: if the timed binary skipped final-state checks, dropped updates could slip past; hand-written unit tests alone could not prove subtle semantic breaks would be caught.
3. **Mandatory card tags constrained novel ideas**: requiring every hypothesis to map onto a preexisting bottleneck card stalled valid project-specific optimizations.

**What changed**:
- **Multiple-testing correction + single-variant confirmation**: apply Bonferroni correction across simultaneously judged cells, allow at most one implementation variant per hypothesis into confirmation, and isolate the contract in its own read-only file.
- **Post-timer full-state hash + behavioral mutation gate**: hash the complete final state immediately after the timed loop; construct 131 behavioral mutants in the order-book repository to prove the test suite itself kills subtle semantic breaks.
- **Allow uncarded hypotheses**: permit profile-backed ideas outside existing cards and distill validated patterns into new cards after the line finishes.

## 5. Fourth Upgrade: Short-Session Rotation and Tiered Verification

After running the order-book core line, **the main bottleneck was no longer statistical rigor, but orchestration overhead and verification granularity**:

1. **Long conversations accumulated log clutter and state drift**: after a dozen hypotheses in one continuous chat, massive benchmark dumps, compiler logs, and prior attempts forced the model to parse raw output by hand while tracking state, inviting drift and bookkeeping mistakes.
2. **Fast rejects vs. heavy landings skewed marginal return**: rejecting a hypothesis took ~2 minutes, whereas landing one ran 220 timing processes, full-day sanitizer replay (ASan/UBSan), 60 cross-platform mutation rebuilds, a full `callgrind` re-profile, and a fresh data-floor trace—**25–30 minutes per landing**, capping throughput at **~1.1 hypotheses/hour**.

**What changed and before/after comparison**:
- **One fresh short session per candidate**: each hypothesis starts clean from the disk ledger, completes its edit, measurement, and bookkeeping, and exits—instead of carrying an entire line's history in one chat.
- **Unified verdict runner + state helper**: scripts run the pipeline and return explicit verdicts and remaining budgets directly, eliminating manual log parsing.
- **Post-confirm sanitizers & tiered checks**: run ASan/UBSan only after confirmation passes, tier mutation checks by risk, and refresh floors at milestones instead of rebuilding 60 mutants on every landing.

| Metric | Before (Order-Book Line 2) | After (Order-Book Line 3 M3) |
|---|---|---|
| Session & state handling | Single growing chat; manual log parsing | **1 fresh short session/hyp**; script verdicts |
| Hypothesis throughput | ~1.1 / hour (25–30m verify per landing) | **~5.2 / hour** |
| Measured line outcome | Core wins landed, but throughput-limited | 12/18 landed; inorder **-64.7% / -64.2%**; 48 adjacent re-checks: **47 faster, 1 unresolved, 0 regressions** |

## 6. Known Gaps Queued for the Next Revision (Deferred Until the Next Line)

Combining the latest order-book run with production low-latency requirements surfaced four remaining gaps. They are logged in the skill repository's gap tracker without altering the current stable workflow, ready to be implemented before the next optimization line opens:

1. **Engineering waste and a floor measurement blind spot**
   - **Test-only edits triggered full re-timing**: in Line 3, adding unit tests without changing the hot binary still re-ran the full timing gate and wasted ~13% of the budget; caching by benchmark binary hash will skip redundant runs.
   - **Optimistic branch prediction under compute floor `C`**: shrinking inputs into L1/L2 to measure `C` makes branch history artificially regular and can understate true misprediction cost on long sequences; this caveat belongs explicitly in the floors guide.

2. **Upgrade the flat symptom table into a four-layer diagnostic funnel**
   - A flat table listing CPU-hot first pulls the agent straight into microarchitecture, missing larger outer-layer syscall, I/O, or lock costs and running into masking (in the split-machine run, one patch measured `+0.3 ns` initially and `-14.2 ± 6.9 ns` after larger outer costs were removed).
   - Enforce a strict top-down sequence:
     - **Layer 0 (Measurement validity)**: timing entry, A/A noise, workload representativeness, and output hash parity;
     - **Layer 1 (Architecture, OS & I/O)**: redundant work, syscalls, kernel networking, and scheduling jitter;
     - **Layer 2 (Concurrency & cross-core)**: lock contention, false sharing, and inter-core handoff;
     - **Layer 3 (Single-core on-CPU)**: route by code shape—streaming/throughput code to **Roofline**, control-flow/latency code to **TMA** on bare-metal Linux, and fallback to two floors `C / D` without PMU (see [Roofline Model and Top-Down Microarchitecture Analysis](/posts/roofline-tma-bottleneck-analysis/)).

3. **Close three low-latency production fidelity gaps**
   - **Back-to-back replay hides cold-cache and single-message critical paths**: continuous loops create cross-message OoO overlap and artificially warm I-cache/BTB; add paced/idle-gap cold-cache re-checks and track hot-function code size.
   - **Mean latency hides tail spikes**: total replay time is dominated by 99% normal traffic; pair uninstrumented fast-path timing with targeted slow-path replay and per-message P99 / P99.9 gates.
   - **Cross-core handoff lacks reusable contract templates**: promote `perf c2c`, TSan, and core-isolation checks from general principles into continuous-line gate templates.

4. **Statistical resolution of code-layout confounding**
   - Why adding rounds on a single binary inflates false landings, how to build randomized layout variants on both sides, and line-level multiple-testing accounting are tracked in [Promotion Gate: Statistical Modeling & Research Design](/projects/promotion-gate-modeling/).
