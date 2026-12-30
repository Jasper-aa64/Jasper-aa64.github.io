---
title: "PerfHone 0.1: Architecture & Workflow"
date: 2026-12-30
slug: "opt-skill-architecture"
description: "How Universal PerfHone 0.1 uses L0–L3 diagnosis, branching search, one landed chain, checks and pairing by toolchain and environment, and separate source and build measurements."
weight: 7
parent_track: "track-perfhone"
toc: true
---

This page describes **PerfHone 0.1** (`perf-hone`) of [performance-optimization-skill](https://github.com/Jasper-aa64/performance-optimization-skill). The skill defines the evidence required for a decision. Each project supplies the runner that collects it and enforces the rules. The [workflow history](/projects/opt-skill-evolution/) explains the changes. The [statistical model](/projects/promotion-gate-modeling/) and [audit data](https://github.com/Jasper-aa64/promotion-gate-audit) cover the limits of the verdict.

## 1. Problem and Design Boundary

1. **What a score-tracking loop leaves out**
   - **The loop**: the agent edits the code, runs the tests and the benchmark, keeps the change if it beats the current best, discards it otherwise, and repeats.
   - **A public example**: [auto_optimization](https://github.com/zjusharkyu/auto_optimization) runs this loop on an order-book program: 20 iterations in 30 minutes, 7 changes kept. Five of the seven gained only 0.2–0.8% each, and no measurement variability is reported, so the records alone cannot confirm these small gains.
   - **Three gaps**:
     - **Correctness**: unit tests usually cover typical inputs, so passing them does not show that the results are unchanged.
     - **Selection bias**: the fastest of many attempts is partly lucky. Using the same data to select and to judge overstates the gain.
     - **Context**: loading all optimization knowledge into the prompt uses up context and buries the few relevant items.

2. **Three design principles**
   - **Correctness is an absolute veto**. Reject any violation of required behavior or error bounds.
   - **Confirmation uses fresh data**: screening only decides what goes on. Landing depends on newly collected confirmation data alone.
   - **Load guidance as needed**. Start with the skill and its bundled guides. External cards are optional.

3. **Boundary**
   - **The self-contained skill** supplies the workflow, guides and helpers. The project defines the metric, workload, correctness checks and budget.
   - **Execution requirements**. Without an adapter, begin with read-only diagnosis. Execution then requires authorization and a frozen baseline package (target build, workload, metric with units and correctness gate) to build and validate the measurement entry.
   - **No inherited numbers**: one project's commands, thresholds and past budgets are never defaults for another.

## 2. Repository Layers and the Five-Stage State Machine

The skill is self-contained. Project adapters describe execution entry points. Blog cards are optional.

<svg viewBox="0 0 800 388" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="The self-contained skill provides guides, persistence, rule checks and chart rendering. Blog cards are optional. Project runners measure and decide." style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .osa-bg { fill: #fbfaf7; }
    .osa-c  { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.3; }
    .osa-m  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.8; }
    .osa-s  { fill: #e3ecf7; stroke: #5b7fa6; stroke-width: 1.6; }
    .osa-o  { fill: #f3efe6; stroke: #b8ab8c; stroke-width: 1.3; }
    .osa-hd { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .osa-t  { fill: #1c1b18; font-size: 12px; }
    .osa-d  { fill: #6b6558; font-size: 11px; }
    .osa-l  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .osa-ah { fill: #6b6558; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-c { fill: #23262c; stroke: #3f4650; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-m { fill: #2c3a1d; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-s { fill: #1f2b3a; stroke: #769ec9; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-o { fill: #2a2721; stroke: #6b6250; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-hd, :root:is([data-theme="dark"], [data-theme="black"]) .osa-t { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-d { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-l { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-ah { fill: #a19caf; }
  </style>
  <defs>
    <marker id="osam1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="osa-ah"/></marker>
  </defs>
  <rect class="osa-bg" width="800" height="388" rx="10"/>
  <text class="osa-hd" x="20" y="28">Entry</text>
  <rect class="osa-o" x="20" y="42" width="190" height="62" rx="6"/>
  <text class="osa-hd" x="32" y="65">description</text>
  <text class="osa-d" x="32" y="86">Scope and trigger</text>
  <path class="osa-l" d="M115 104 L115 138" marker-end="url(#osam1)"/>
  <text class="osa-d" x="124" y="125">triggered</text>
  <rect class="osa-m" x="20" y="140" width="190" height="126" rx="8"/>
  <text class="osa-hd" x="32" y="164">SKILL.md · 284 lines</text>
  <text class="osa-t" x="32" y="188">L0–L3 diagnostic funnel</text>
  <text class="osa-t" x="32" y="210">Core / Paper/Audit</text>
  <text class="osa-t" x="32" y="232">Contract and stop rules</text>
  <text class="osa-d" x="32" y="253">Low-Latency add-on</text>
  <rect class="osa-o" x="20" y="286" width="190" height="82" rx="8"/>
  <text class="osa-hd" x="32" y="309">Optional sources</text>
  <text class="osa-t" x="32" y="331">Blog cards · Vendor manuals</text>
  <text class="osa-d" x="32" y="352">Record revisions if used</text>
  <text class="osa-hd" x="290" y="28">Bundled tools and adapter</text>
  <rect class="osa-s" x="290" y="42" width="220" height="98" rx="8"/>
  <text class="osa-hd" x="302" y="65">scripts/ · Helpers</text>
  <text class="osa-t" x="302" y="87">line_state.py</text>
  <text class="osa-t" x="302" y="107">decision_check.py</text>
  <text class="osa-d" x="302" y="127">render_convergence_chart.py</text>
  <rect class="osa-s" x="290" y="154" width="220" height="118" rx="8"/>
  <text class="osa-hd" x="302" y="177">Specs in references/</text>
  <text class="osa-t" x="302" y="199">Continuous search · Acceptance</text>
  <text class="osa-t" x="302" y="219">Checks · Pairing · Build and layout</text>
  <text class="osa-t" x="302" y="239">Probes · Low latency · Charts</text>
  <text class="osa-d" x="302" y="260">literature.md · 29 entries</text>
  <rect class="osa-c" x="290" y="286" width="220" height="82" rx="8"/>
  <text class="osa-hd" x="302" y="309">Project adapter</text>
  <text class="osa-t" x="302" y="331">Entrypoints, locks, labels, traps</text>
  <text class="osa-d" x="302" y="352">Kept in the target repository</text>
  <path class="osa-l" d="M210 203 L250 203"/>
  <path class="osa-l" d="M250 91 L250 327"/>
  <path class="osa-l" d="M250 91 L288 91" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M250 213 L288 213" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M250 327 L288 327" marker-end="url(#osam1)"/>
  <text class="osa-hd" x="590" y="28">Runner · Timing and verdict</text>
  <rect class="osa-o" x="590" y="42" width="190" height="82" rx="8"/>
  <text class="osa-hd" x="602" y="65">Immutable contract</text>
  <text class="osa-t" x="602" y="87">Scope, rules, commits</text>
  <text class="osa-d" x="602" y="108">Changes: dated amendments</text>
  <rect class="osa-m" x="590" y="138" width="190" height="82" rx="8"/>
  <text class="osa-hd" x="602" y="161">state.json</text>
  <text class="osa-t" x="602" y="183">Stage, budget, next step</text>
  <text class="osa-d" x="602" y="204">Reconcile by event ID</text>
  <rect class="osa-c" x="590" y="234" width="190" height="62" rx="8"/>
  <text class="osa-hd" x="602" y="257">ledger.jsonl</text>
  <text class="osa-d" x="602" y="279">Append-only event log</text>
  <rect class="osa-c" x="590" y="310" width="190" height="58" rx="8"/>
  <text class="osa-hd" x="602" y="333">Raw logs</text>
  <text class="osa-d" x="602" y="354">One directory per run</text>
  <path class="osa-l" d="M510 213 L550 213"/>
  <path class="osa-l" d="M550 83 L550 339"/>
  <path class="osa-l" d="M550 83 L588 83" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M550 179 L588 179" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M550 265 L588 265" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M550 339 L588 339" marker-end="url(#osam1)"/>
</svg>

An optimization line moves through five stages and returns to stage 2 after each landing:

<svg viewBox="0 0 800 432" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Beam or single-chain exploration, risk checks and fresh confirmation advance one baseline. Separate source and build measurements precede an independent endpoint comparison." style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <defs>
    <marker id="osam2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="osa-ah"/></marker>
  </defs>
  <rect class="osa-bg" width="800" height="432" rx="10"/>
  <path class="osa-l" d="M556 62 L556 34 L244 34 L244 60" marker-end="url(#osam2)"/>
  <text class="osa-d" x="400" y="26" text-anchor="middle">Advance one baseline after independent confirmation and verification, then refresh profiles</text>
  <rect class="osa-o" x="20" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="32" y="85">1 Contract</text>
  <text class="osa-t" x="32" y="107">Fix conditions</text>
  <text class="osa-d" x="32" y="126">Accept the timing</text>
  <rect class="osa-s" x="176" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="188" y="85">2 Diagnose</text>
  <text class="osa-t" x="188" y="107">L0–L3 funnel</text>
  <text class="osa-d" x="188" y="126">C/D on demand</text>
  <rect class="osa-s" x="332" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="344" y="85">3 Search</text>
  <text class="osa-t" x="344" y="107">Beam or one chain</text>
  <text class="osa-d" x="344" y="126">Two-step candidate</text>
  <rect class="osa-m" x="488" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="500" y="85">4 Screen and test</text>
  <text class="osa-t" x="500" y="107">Fresh pairs</text>
  <text class="osa-d" x="500" y="126">Verify exact tree</text>
  <rect class="osa-o" x="644" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="656" y="85">5 Re-measure</text>
  <text class="osa-t" x="656" y="107">Core: v0 vs v_final</text>
  <text class="osa-d" x="656" y="126">Paper/Audit: v0..vk</text>
  <path class="osa-l" d="M156 100 L174 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M312 100 L330 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M468 100 L486 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M624 100 L642 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M530 138 L530 164 L400 164 L400 140" marker-end="url(#osam2)"/>
  <text class="osa-d" x="390" y="168" text-anchor="end">Not landed: next hypothesis</text>
  <path class="osa-l" d="M590 138 L590 196" stroke-dasharray="4 3"/>
  <text class="osa-d" x="600" y="168">Stage 5 when a stop rule fires</text>
  <rect class="osa-c" x="20" y="196" width="760" height="126" rx="8"/>
  <text class="osa-hd" x="34" y="219">Stage 4 · Check HOST_NOISY before scoring. Verify the exact tree before landing.</text>
  <rect class="osa-m" x="34" y="234" width="136" height="72" rx="6"/>
  <text class="osa-hd" x="46" y="257">Correctness</text>
  <text class="osa-d" x="46" y="276">Events and anchors</text>
  <text class="osa-d" x="46" y="293">Alive2 / Mull if viable</text>
  <rect class="osa-s" x="190" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="202" y="257">Screen</text>
  <text class="osa-d" x="202" y="276">TUNA for ranking</text>
  <text class="osa-d" x="202" y="293">Retain raw data</text>
  <rect class="osa-s" x="336" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="348" y="257">Confirm</text>
  <text class="osa-d" x="348" y="276">Fast/Fine · fixed n</text>
  <text class="osa-d" x="348" y="293">AB/BA or Duet</text>
  <rect class="osa-s" x="482" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="494" y="257">Guards</text>
  <text class="osa-d" x="494" y="276">Memory, tails, etc.</text>
  <text class="osa-d" x="494" y="293">Own sample sizes</text>
  <text class="osa-hd" x="640" y="251">Accepted</text>
  <text class="osa-d" x="710" y="251">landed</text>
  <text class="osa-hd" x="640" y="275">Rejected</text>
  <text class="osa-d" x="710" y="275">drop</text>
  <text class="osa-hd" x="640" y="299">Unclear</text>
  <text class="osa-d" x="710" y="299">unresolved</text>
  <path class="osa-l" d="M170 270 L188 270" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M316 270 L334 270" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M462 270 L480 270" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M608 270 L632 270" marker-end="url(#osam2)"/>
  <rect class="osa-s" x="20" y="342" width="236" height="70" rx="8"/>
  <text class="osa-hd" x="32" y="368">A · Freeze build, edit source</text>
  <text class="osa-t" x="32" y="392">S0+B0 → S1+B0</text>
  <rect class="osa-s" x="282" y="342" width="236" height="70" rx="8"/>
  <text class="osa-hd" x="294" y="368">B · Freeze logic, tune build/layout</text>
  <text class="osa-t" x="294" y="392">S1+B0 → S1+B1</text>
  <rect class="osa-m" x="544" y="342" width="236" height="70" rx="8"/>
  <text class="osa-hd" x="556" y="368">Fresh end-to-end comparison</text>
  <text class="osa-t" x="556" y="392">S0+B0 → S1+B1</text>
  <path class="osa-l" d="M256 377 h24" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M518 377 h24" marker-end="url(#osam2)"/>
</svg>

1. **Load core rules, scenarios and examples as needed**
   - **Core**. The 284 lines of `SKILL.md` define scope, evidence modes, L0–L3 diagnosis, contracts and acceptance.
   - **Scenario**. Consult the bundled guides to choose toolchain checks and pairing for project risks and environment.
   - **Worked example**. [Section 6](#worked-examples) illustrates project choices. Numbers and thresholds apply only to the original experiments.
   - **Sources**. [`references/literature.md`](https://github.com/Jasper-aa64/performance-optimization-skill/blob/main/references/literature.md) groups 29 entries by mechanism. The 27 scholarly sources include BOLT and Propeller. The other two entries document GCC and Mull.

2. **Project runner and helper scripts**
   - **The project runner** handles builds, leases, scheduling, measurement, ranking, recovery and statistical decisions. The standard-library test suite for the three scripts passed 53/53 tests.
   - **`scripts/line_state.py`** persists snapshots and appends and queries ledger events.
   - **`scripts/decision_check.py`** provides 10 pure rule helpers with no third-party dependencies. They validate lineage, transitions, costs and artifact identity and classify host noise, event coverage and mutation results.
   - **`scripts/render_convergence_chart.py`** renders full-chain TSV points as SVG without hardcoded domain fields. The footer stays blank unless supplied with `--footer`.
   - **Blog and vendor material is optional**. The [bottleneck lookup](/ref/bottlenecks/#lookup) uses `signal:` and expands with one file per language. Hypotheses drawn directly from project evidence undergo the same correctness checks and independent confirmation.

3. **The five stages**
   - **Contract and acceptance.** Fix the workload, metric, build, host, permitted changes, checks, budget and stop rules. Validate the measurement before using any numbers.
   - **Diagnosis.** Start at L0 and use existing evidence to choose which of L1–L3 needs investigation.
   - **Explore candidates**. Form testable hypotheses from profiles and source. Choose Beam or a single chain by screening cost, as in [Section 5](#continuous-line).
     - **Two-step candidate.** Opt in at opening and declare the refactor and dependent speedup together. Check the preparation locally. Charge both patches, confirm the combination against the last landing and land or drop both. A valid failure counts as one miss.
   - **Decision**. Verify outputs and screen variants. Confirm at most one per hypothesis on fresh pairs and check guards. Verify the exact tree before landing.
   - **Stop and re-measure.** Each landing updates the baseline. At a stop, compare endpoints or interleave the full chain according to the contract.

4. **Two evidence modes and optional low-latency checks**
   - **Core** is the default. It measures the total change between the initial and final versions.
   - **Paper/Audit** adds frozen exports, randomized layouts on both sides, a plan for multiple tests across confirmations and full-chain attribution.
   - **Low-Latency** adds checks to either mode. Choose it for production latency, tail or cross-core claims. Without those checks, limit conclusions to the measured fixture.

## 3. Diagnosis and the Two Floors

1. **Use the L0–L3 adaptive diagnostic funnel**

   L0 is mandatory. After that, start at the first plausible constraint and skip layers already ruled out. A high sample count inside a function can include time waiting for memory.

   | Layer | Question | Evidence to collect |
   |---|---|---|
   | L0 · Validity | Did both arms do the intended work? | Timing boundary, build identity, reset, A/A noise, sensitivity, output parity and workload distance |
   | L1 · Architecture, OS and I/O | Is work duplicated or blocked? | Wall vs CPU time by stage, system calls, network waits and scheduling jitter |
   | L2 · Concurrency | What limits scaling across cores? | Queue depth, lock waits, false sharing and handoff cost |
   | L3 · On-CPU | Is throughput or latency limiting progress? | [Roofline for compute and bandwidth, TMA for classification where supported](/posts/roofline-tma-bottleneck-analysis/). Use C/D on demand for separable compute and memory paths. |

2. **Drill down with `perf`**
   - **Locate hotspots**. Check ratios with `perf stat`, find functions with `perf report` and map samples to disassembly with `perf annotate`. See the [perf guide](/posts/low-latency-perf-profiling/#commands).
   - **Cross-core contention**: [`perf c2c`](/posts/low-latency-perf-profiling/#c2c) finds the cache line, then the offsets within it.
   - **Validate counters**. Probe `<not supported>` or zero readings with known work and verify event definitions and support. Record unverified counters as unknown and consider `cpu-clock` sampling.
   - **Upper bound first**: work out the hotspot's share of the end-to-end metric, which is the most a patch can save.

3. **Measure C and D on demand**
   - **When to measure.** Use the probes to choose a hypothesis, explain a loss or justify a contracted stop. Opening a line or landing a patch alone does not require a run.
   - **Compute probe C.** Keep the work per item and shrink the working set into cache. Repetition can make branches easier to predict and bias C down. Vary the sequence while keeping the data resident.
   - **Data probe D.** Preserve load and store addresses and order, folding reads into a checksum. Check the assembly. Removing address dependencies can increase memory-level parallelism (MLP), understating D.
   - **Comparison.** Interleave the real version T with C and D in equal counts in one session. Include a short A/A check and report intervals.

     | Reading | Next check |
     |---|---|
     | C well below T, D near T | Data movement and dependent loads |
     | C near T, D well below T | Computation and control flow |
     | T near C + D | Opportunities to overlap computation and memory waits |
     | C + D well below T | Synchronization, timing boundaries or dependencies lost in the probes |

   - **Validity.** `max(C, D)` is a reference for this version. Changes to layout, bytes touched or core count invalidate it. Disable floor-based stopping if estimates are stale, imprecise or confounded.

4. **When one machine cannot do everything, split by capability**

   | Job | Where | What it answers |
   |---|---|---|
   | Output check | Every machine used | Whether they all run the same program |
   | Instruction counts (callgrind) | Any machine, including a VM | Whether work was removed, and where |
   | Timing | The quietest machine, usually physical | Whether it is faster |
   | Hardware counters | A machine that exposes them | Why the remaining time is spent |

   - **No arithmetic across machines**: times from different machines are never subtracted or averaged. Only direction and rough size are compared.
   - **Rank by the cost removed**
     - Rank work-saving candidates by instructions saved where appropriate.
     - Time wait-saving candidates directly because instruction counts miss waiting time.
   - **Final check**: the final version is checked once more on the machine closest to production.

## 4. Correctness Gates and the Statistical Verdict

1. **Show that the measurement entry is reliable**
   - **A/A**: the same build runs as both arms, and the interval of the difference should contain 0.
   - **Build identity**. Verify the artifact actually run for each build and arm. Group identical executable SHA-256 digests as one build and keep every cost. Distinct digests alone cannot establish independent layouts.
   - **Sensitivity**: a deliberate slowdown of a declared size must be detected.
   - **Check the timed path**. Verify observable behavior outside the timer where possible. Compare post-timer state digests for deterministic programs. Characterize baseline variability first for nondeterministic programs.

2. **Trigger correctness checks by change**

   Compare ordered output fields, independent accumulated state, intermediate extrema and dropped updates. A transient error can disappear before the final hash. Use the strongest matching row.

   | Trigger | Required checks |
   |---|---|
   | Opening | Validate the oracle, baseline controls, required anchors, applicable mutations and positive sanitizer controls. |
   | Before timing | Build or load the target, run unit and differential tests, check event floors and each arm’s behavior, and dry-run applicable mutation rules. |
   | After confirmation, before landing | Run affected anchors, mutations and risk checks uncached on the exact tree, including indirect callers and shared state. |
   | Oracle, harness, representation or invariant change | Run the full affected suite. Re-accept any changed measurement entry. |
   | Final acceptance and pre-merge | Run the full applicable correctness, sanitizer and mutation plan uncached on the exact tree. |

   - **Stateful differential fuzzing**. Compare same-key event templates against an independent model. Count linked preconditions, triggers and checked outcomes separately. Set positive coverage floors per critical event and seed. Count only complete sequences. Inadequate generation or instrumentation is `INFRA`. Known wrong outcomes or missing required transitions are `FAIL`.
   - **Behavioral anchors**. Keep one core fault per risk. Require a passing original and count `KILLED` only if the intended check detects the fault. A surviving required anchor blocks landing and triggers review of affected past versions.
   - **Mutation infrastructure**. Stale rules, build failures, framework errors and timeouts are always `INFRA` and never `KILLED`.
   - **Alive2** checks bounded LLVM IR refinement from original to candidate for supported local rewrites, including new undefined behavior on defined inputs. Equivalence requires both directions. Timeouts, cases beyond the unrolling bound and unsupported IR remain inconclusive.
   - **Mull** supports compatible C/C++ Clang/LLVM builds. Select incremental mutations on `git diff` lines against the actual base, review survivors and retain checks for indirect callers and shared state. Use native equivalents for GCC/MSVC projects.
   - **Rust** combines property and differential tests with Miri where applicable. An LLVM backend alone does not imply Mull support.
   - **Concurrency** requires real multithreaded stress for ordering, safety and progress, with separate race detection where supported.
   - **Floating point** requires preset absolute, relative or ULP error bounds, rounding and special-value behavior, and comparison against a trusted reference.
   - **Memory and lifetime risks**. Run representative inputs and boundary cases with ASan/UBSan or equivalents. Findings block landing. A repair needs a new ID and fresh confirmation.

3. **Choose pairing by environment**
   - Freeze the sampling unit, reset, warmup and sample size per cell. Validate A/A and sensitivity under the chosen design.
   - **Isolated resources or likely interference**. Randomize serial AB/BA order and check for carryover.
   - **Common jitter on shared cloud hosts**. Evaluate [Duet](https://arxiv.org/abs/2001.05811v2) `[B4]` with synchronized starts on separate cores and swapped placements. Validate symmetric interference, lower paired variance and detection of known slowdowns, then calibrate a ratio interval.
   - **Time-varying service traffic**. Match replicas or cross over in blocks by traffic, machine and time window.
   - **Noisy tuning**. Use validated [TUNA](https://arxiv.org/abs/2503.01801v2) `[B5]` stability feedback only to rank candidates during screening. Keep all raw data, including adverse samples, and leave formal confirmation unchanged.

4. **Screening and independent confirmation**
   - **Screening**. A serial screen can start with 6 pairs and rank by mean direction. Predeclare target workloads and guards. Confirm at most one variant per hypothesis on fresh data.
   - **False wins**. Under a true null, conditional on selection by a loose mean screen, a single independent nominal one-sided 2.5% test still gives about 2.5% false positives. The 0.0625% example requires two independent formal confirmations of the same fixed winner, both independent of selection. See [Section 7.1](/projects/opt-skill-evolution/#fixed-pairs).
   - **Serial paired interval**. For independent pairs with approximately normal differences or a validated large-sample approximation, use this two-sided 95% interval. Write $d$ for candidate minus baseline, $n$ for pair count and $s_d$ for the standard deviation of differences.

     $$\bar{d} \pm t_{0.975,\,n-1}\,\frac{s_d}{\sqrt{n}}$$

   - **Rounds fixed in advance**: with $\delta$ the smallest effect worth detecting and $s_d$ the largest value seen across the A/A sessions, this many rounds detect it about 80% of the time:

     $$n \approx \left(\frac{2.8\,s_d}{\delta}\right)^2$$

   - **$\delta$ sets the sample size**. It has no role in the acceptance threshold. A near miss never earns extra rounds.
   - **Fast / Fine.** If using two tiers, predeclare both detectable effects and a selection rule covering every case before screening. Fix both sample sizes from the worst relevant A/A standard deviation and verify each with a known slowdown. Fast covers qualifying large gains. Small and ambiguous cases use Fine. Lock the tier before the first fresh pair. A valid miss ends the candidate without extending, retrying or switching tiers.
   - **Independent guard sizes.** Set each guard’s pair count from its own variability and the regression it must detect beyond tolerance. Collect those pairs in the same session even if Fast needs fewer.
   - **Host noise checks are configurable**. Predeclare a positive threshold, diagnostic count and budget per cell. The 3× multiplier and 2 pairs below are a reference policy without a universal error guarantee.
     - **Trigger**. Before scoring a completed screen or confirmation, if paired SD reaches 3 times the larger of opening A/A SD and timer resolution, run 2 extra same-baseline A/A pairs under matched conditions. Exclude them from the estimate. Incomplete data block scoring.
     - **Both absolute differences reach the threshold**. Record `INFRA / HOST_NOISY`, invalidate the stage and pause. Charge costs without a miss. Retry under contract after A/A recovery.
     - **Either falls below it**. Keep the original rule and flag possible candidate variability. Wide intervals alone do not justify retries.

5. **Three outcomes**
   - **Accepted**: the whole interval lies on the faster side, and every check and guard holds.
   - **Rejected**: the whole interval lies on the slower side, or correctness or a guard fails.
   - **Unconfirmed**. The interval includes the null, 0 for differences or 1 for ratios. The effect remains unresolved.

6. **Several intervals in one decision**
   - **Any one can decide**: for example, an A/A check over four workloads fails if one interval excludes 0. Each of the $m$ intervals is widened to a confidence of $1 - 0.05/m$ (Bonferroni), which is 98.75% for $m = 4$. Uncorrected, four independent intervals raise a false alarm about 19% of the time.
   - **All must hold**: for example, every target workload has to be faster. Each interval stays at 95%, and the chance of a false landing does not rise. Power multiplies instead: two independent workloads at 80% each pass together only 64% of the time, so budget extra pairs before screening.

7. **Guard metrics carry a tolerance**
   - **Scope**: memory, startup time, CPU used by other threads, throughput, and the other tail of the distribution.
   - **Judgment**: a guard fails only when its whole interval is beyond the tolerance on the worse side.
   - **Guards without tolerances are report-only.** Report peak RSS by default. If explicitly requested, allow the larger of a relative tolerance and a byte floor, e.g. `max(5% of baseline RSS, 1 MiB)`.

8. **Two limits on interpretation**
   - **Workload distance is stated per major cost**: a test workload can be closer to production on one cost and further away on another, so it is never called "closer" overall.
   - **Layout attribution**: a gain smaller than the measured layout spread is reported as "faster for this binary", not credited to the source change. More runs of one binary do not reduce this bias. The derivation and simulation are in [Pillar 1](/projects/promotion-gate-modeling/#2-pillar-1-code-layout-confounding-and-why-more-runs-make-it-worse).

9. **Low-Latency checks (`references/low-latency.md`)**
   - **Arrival pattern.** Schedule paced and burst traffic independently of completion. Record lateness, queue depth and drops. Verify cache eviction separately from idle gaps and compare hot-symbol sizes in both release builds.
   - **Tails.** Force rare paths separately. Include queueing from scheduled arrival for end-to-end claims. Compare paired run-level P99 and P99.9 with independently sized guards. Report intervals and leave unresolved tolerances open.
   - **Handoff.** Pin both ends, record topology and traffic, verify payload and sequence under contention, run TSan separately and use `perf c2c` where available.

## 5. Continuous Lines and Version Governance {#continuous-line}

**Source and build work share one landed chain.** Confirm increments against the latest landing. Reserve fresh direct comparisons for claims about each phase.

- **Phase A measures source logic**. For `S0+B0 -> S1+B0`, freeze the compiler, flags, linkage and profile inputs. Record actual layout because source edits can still shift function addresses.
- **Phase B measures builds and layout**. For `S1+B0 -> S1+B1`, freeze the accepted logic. Choose hot/cold hints, local alignment, PGO or binary reordering as supported. See [B16 Frontend Fetch and Code Layout](/ref/bottlenecks/#code-layout-frontend).
- **Measure end to end independently**. Compare `S0+B0 -> S1+B1` on representative inputs with fresh pairs. Report this total directly. The two percentages do not add.
- **Local alignment** controls individual positions and cannot freeze whole-program layout.
- **PGO** requires separate training and confirmation workloads. Inlining and vectorization can change too, so report a build gain unless you isolate the layout effect.

**The project runner enforces the contract throughout both phases.**

1. **One opening authorization**
   - **Generation policy**. Record permitted generation methods and actual provenance. Honor user and project restrictions on models and other settings.
   - **Execution scope**. Fix allowed changes, budget, candidate cap, slots, depth, screening and confirmation rules, stops and final reserve. Continue within that authorization.

2. **The contract is its own file**
   - **Read-only**: it is never rewritten after signing. Later changes are appended as amendments with a date and source, and apply only to candidates opened afterwards.
   - **Pin actual dependencies**. Record revisions of the skill, evaluator, runner and dependencies used. Paper/Audit freezes copies of these inputs. Include blog material only when used.
   - **Overriding defaults**: each difference from the default stop rules is named before the first candidate. Anything not named stays at the default.

3. **State, continuous sessions and one runner**
   - **Resume in the same or another session**. Under a single-writer lease, reconcile the snapshot with the ledger and replay only complete verified later events once. Check the contract, checkout, candidate diff, budget and unfinished artifacts. Pause on inconsistencies. Charge incomplete runs and retry only under the agreed policy.
   - **The runner enforces four rules across hosts**, including for ad hoc commands.
     - Verify the contract, baseline, candidate, workload and actual build identities.
     - Check stage order, isolation, lease expiry, budget and final reserve.
     - Record verdicts, evidence paths and costs. Append each event with its ID to `ledger.jsonl`, then atomically replace `state.json` with a snapshot carrying the last applied ID. These are separate writes.
     - Reject stale or incomplete records before advancing or landing.
   - **Output stays short.** Keep full logs on disk. Return `PASS`, `FAIL` or `INFRA` with the log path and first error on failure. Infrastructure costs count against budget but never as a rejected idea or detected mutant. No hard cap applies to state size or reading source, disassembly and history. Use `find --limit 0` in `scripts/line_state.py` for all matches.
   - **Baseline defects.** Record reproduction evidence separately and keep fixes out of optimization patches.
   - **Timing reuse requires a complete key.** After a test-only edit, reuse only a completed run of the same candidate, citing its run ID. Missing or changed fields force new timing.
     - Both benchmark binary hashes, baseline revision, inputs, seeds, pacing and reset.
     - Loaded runtime dependencies, environment and observed host configuration.
     - Harness, evaluator, measurement stage and the complete active contract.
   - **Fresh evidence.** Cached observations add no new pairs. They cannot confirm a different candidate, replace final timing or waive exact-tree correctness.
   - **Optional setup.** A `PreToolUse` hook can redirect commands to the runner. Three equal-length worktrees (`base`, `cand`, `mut`) can isolate changes. Ordinary branches work too, provided mutants stay isolated and builds stay off the timing host during measurement.

4. **Branching search advances one landed chain**
   - **Beam**. Start with 2–3 slots when cheap, predictive screens cover several directions. Branches share a budget and may run serially. Narrow to one chain under preset rules if the proxy weakens or gains approach resolution.
   - **Lineage**. Record exploration parents and the current landing. Local parent deltas rank ideas only. Screen the full diff against the current landing.
   - **Shared failure memory**. Share failed assumptions, actual costs, evidence and revisit conditions across branches. Pruning by rank does not count as a miss.
   - **Fusion**. Record all parents, assign a new ID, repeat checks and screening, then confirm independently on fresh data. Require guards and exact-tree verification before landing.
   - **Baseline update**. Refresh hotspot evidence at every landing and invalidate pending comparisons tied to the old baseline. Keep historical results and drop outstanding ideas or screen them again under new IDs.

5. **Stop rules**
   - **Budget**: normally the budget ends the line.
   - **N consecutive hypotheses without a landing**: hypotheses are counted, not patches, and variants of one idea count once.
   - **Close to the floor**: allowed only with fixed layout, bytes touched and core count, valid probe assumptions and precise current measurements.
   - **Closing a direction**: this takes a measured cost that the direction itself cannot avoid. One failed implementation closes only that implementation.

6. **Final comparison and convergence charts**
   - **Final acceptance.** Run full uncached checks on the final tree first. With no landings, report an unchanged baseline and no gain.
   - **Routine comparison**. Use the reserve for a fresh comparison of `v0` and `v_final` on representative inputs under the declared hosts and pairing design. Report aggregate intervals and guards. An endpoint comparison cannot attribute individual gains or exclude intermediate regressions.
   - **Paper/Audit.** Interleave `v0..vk` in one session for attribution and the convergence chart. Keep all landed steps, including slower and unresolved ones. List other candidates separately. Never join confirmations from different sessions into a curve.

## 6. Worked Examples {#worked-examples}

1. **CppCon CacheLatency: a blind test with two models**
   - **Setting**: a public tick-to-reprice program that recomputes 64 options per tick. Claude Opus 5.5 and DeepSeek V4.1 Flash had the same authorization, the same version of the skill and the same virtual machine, and neither had seen the speaker's answer.
   - **Results apply only to this machine**. Compare median time per event and remeasure both final versions against the speaker's reference in one session.
     - **Claude Opus 5.5** landed 4 steps and cut time by 66%. The final version beat the reference by 27.0% (95% CI 25.1–28.8%).
     - **DeepSeek V4.1 Flash** landed 6 steps and cut time by 63%. The final version beat the reference by 22.4% (95% CI 20.2–24.7%).
   - **Correctness**: the reference failed the bit-exact check in all 15 runs, because it loses an update when the same option appears twice.
   - **What it exposed**: both lines used less than 1 of their 8 budgeted hours because a count rule fired first, and no card matched once the time moved to waiting for data. The stop rule now counts hypotheses, and waiting for data routes straight to the memory guide.

2. **A continuous line on a market-data callback**
   - **Setting**: the per-packet callback of a C++ market-data receiver, on a machine without hardware counters, replaying about 200,000 packets per run.
   - **5 of 6 hypotheses landed**.
     - The median fell from 120.2 to 93.5 ns (−22%).
     - P99 fell from 1189.8 to 616 ns (−48%).
   - **Steps that did not reproduce**: two gains from earlier landings did not reproduce in the shared session and stay on the convergence charts.

3. **The frozen v0.1 audit (`fmt 12.1.0`)**
   - **Null pairs**: 30 strict A/A pairs, none promoted. Both sides of each pair were byte-identical binaries, so layout differences were not covered.
   - **Real candidate**: the only one measured +6.515% and ended as `accepted_noisy_single` under the rule of the time: kept as evidence, pending independent confirmation.
   - **Status**: code and data are frozen to reproduce those conclusions and are not rewritten under the new rule.

4. **A continuous line on `szse-orderbook` (December 2026)**
   - **Target**: the core rebuild path of the [Shenzhen order book](/zh/projects/orderbook-structure/) (`ArrayBook`, `OrderStore`, `BookBuilderSZ`, `PriceCageSZ`), timed on single-stock sparse (primary) and dense (guard) workloads within a 4,000-process budget (3,966 used).
   - **Result**: 19 hypotheses, 12 landed commits (`30637d0`). In the 13-arm interleaved final re-measure (780 processes, 95% paired intervals):
     - **Sparse workload**. In v1 the order ID hash table was sized to the object pool. A warm single-stock cache amplified gains, limiting extrapolation to a full channel.
       - `000001` fell from `35.57` to `10.47 ns/tick` (−70.6%). Peak RSS fell 50.7% in v1.
       - `300750` fell from `42.64` to `14.14 ns/tick` (−66.8%). Peak RSS fell 39.7% in v1.
     - **Dense guard**
       - `000001` fell from `16.66` to `10.13 ns/tick` (−39.2%).
       - `300750` fell from `23.30` to `14.14 ns/tick` (−39.3%).
   - **The final comparison of 13 versions confirmed no stepwise regression**.
     - v4 had confirmed at −0.398 ± 0.123 ns on `300750` but was unresolved in all 4 final cells. It enabled the 1.90 ns reduction in v5.
     - v6 was unresolved on sparse `300750`. Both steps remain in the chain.
   - **Verification and execution costs**
     - The mutation suite grew from 30 to **131 mutants per gate** (unit and replay, 0 stale, 100% killed), caught 2 mid-line `MUTANTS_FAIL`, and exposed a pre-existing fuzz bug where call auctions left the book crossed so hidden price-cage orders never released.
     - Throughput went from `1.1` to `3.9` hypotheses/hour after the runner, tiered mutations and on-demand probes were introduced together.
     - At a forced `150k` context limit, 243 calls triggered 18 compactions (27.5 minutes). Cache writes at double cost accounted for `50.4%` of equivalent token cost.
     - A fresh `300k` wrap-up session with `/runs/` excluded had no compactions in 49 calls. Cache writes accounted for `31.2%`. The sessions covered different work.

5. **What these cases have not validated**
   - **Timing reuse.** The runs predate PerfHone 0.0. They cannot quantify how much time a complete-key cache would save after invalidation checks.
   - **Recovery.** Counting compactions does not establish how often automatic reload resumes at the correct stage.
   - **Confirmation.** Fast/Fine needs a controlled comparison of cost and missed effects against a single resolution.
   - **Session policy.** Compare continuous and rotated sessions with matched workloads, starting revisions, model settings, budgets and runners. Line 3 alone cannot isolate rotation.
   - **Research scope.** `KNOWN_GAPS.md` tracks that comparison and the open questions about layout and line-wide inference. See [promotion-gate modeling](/projects/promotion-gate-modeling/) for the research design.
