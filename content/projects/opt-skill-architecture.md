---
title: "PerfHone 0.1: Architecture & Workflow"
date: 2026-12-30
slug: "opt-skill-architecture"
description: "How PerfHone 0.1 (perf-hone) runs a performance optimization line, from L0–L3 diagnosis and Fast/Fine confirmation to host noise checks, event coverage, automatic recovery and a fresh final comparison."
weight: 7
toc: true
---

This page describes **PerfHone 0.1** (`perf-hone`) of [performance-optimization-skill](https://github.com/Jasper-aa64/performance-optimization-skill). The skill defines the evidence required for a decision. Each project supplies the runner that collects it and enforces the rules. The [workflow history](/projects/opt-skill-evolution/) explains the changes. The [statistical model](/projects/promotion-gate-modeling/) and [audit data](https://github.com/Jasper-aa64/promotion-gate-audit) cover the limits of the verdict.

## 1. Problem and Design Boundary

1. **What a score-tracking loop leaves out**
   - **The loop**: the agent edits the code, runs the tests and the benchmark, keeps the change if it beats the current best, discards it otherwise, and repeats.
   - **A public example**: [auto_optimization](https://github.com/zjusharkyu/auto_optimization) runs this loop on an order-book program: 20 iterations in 30 minutes, 7 changes kept. Five of the seven gained only 0.2–0.8% each, and no measurement variability is reported, so the records alone cannot confirm these small gains.
   - **Three gaps**:
     - **Correctness**: unit tests usually cover typical inputs, so passing them does not show that the results are unchanged.
     - **Selection bias**: the fastest of many attempts is partly lucky; using the same data to select and to judge overstates the gain.
     - **Context**: loading all optimization knowledge into the prompt uses up context and buries the few relevant items.

2. **Three design principles**
   - **Correctness is an absolute veto**: a candidate whose output differs is sent back, however fast it is.
   - **Confirmation uses fresh data**: screening only decides what goes on; landing depends on newly collected confirmation data alone.
   - **Progressive disclosure**: the router is read first, and a single card or spec is read once a signal or condition matches.

3. **Boundary**
   - **Provided**: the workflow, the rules, the reference specs and a convergence-chart script.
   - **Not provided**: a universal benchmark harness or a universal error bound. The target project supplies the metric, workload, correctness checks and budget.
   - **No inherited numbers**: one project's commands, thresholds and past budgets are never defaults for another.

## 2. Repository Layers and the Five-Stage State Machine

The repository is layered by when each part is read, so a task needs only a few small files:

<svg viewBox="0 0 800 388" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="SKILL.md selects an evidence mode and L0–L3 checks. Project runners use the contract, state.json, append-only ledger.jsonl and raw logs." style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="osa-hd" x="32" y="164">SKILL.md</text>
  <text class="osa-t" x="32" y="188">L0–L3 diagnostic funnel</text>
  <text class="osa-t" x="32" y="210">Three evidence modes</text>
  <text class="osa-t" x="32" y="232">Contract and stop rules</text>
  <text class="osa-d" x="32" y="253">Checks before landing</text>
  <text class="osa-hd" x="290" y="28">Read on condition</text>
  <rect class="osa-s" x="290" y="42" width="220" height="98" rx="8"/>
  <text class="osa-hd" x="302" y="65">Bottleneck cards (blog)</text>
  <text class="osa-t" x="302" y="87">Searched by the signal: line</text>
  <text class="osa-t" x="302" y="107">Signal / cause / fix / verify</text>
  <text class="osa-d" x="302" y="127">Only the matching card is read</text>
  <rect class="osa-s" x="290" y="154" width="220" height="118" rx="8"/>
  <text class="osa-hd" x="302" y="177">Specs in references/</text>
  <text class="osa-t" x="302" y="199">floors · splitting-machines</text>
  <text class="osa-t" x="302" y="219">decision-rule · evidence</text>
  <text class="osa-t" x="302" y="239">continuous-line · convergence</text>
  <text class="osa-d" x="302" y="260">low-latency · tail checks</text>
  <rect class="osa-c" x="290" y="286" width="220" height="82" rx="8"/>
  <text class="osa-hd" x="302" y="309">Project adapter</text>
  <text class="osa-t" x="302" y="331">Entrypoints, locks, labels, traps</text>
  <text class="osa-d" x="302" y="352">Kept in the target repository</text>
  <path class="osa-l" d="M210 203 L250 203"/>
  <path class="osa-l" d="M250 91 L250 327"/>
  <path class="osa-l" d="M250 91 L288 91" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M250 213 L288 213" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M250 327 L288 327" marker-end="url(#osam1)"/>
  <text class="osa-hd" x="590" y="28">One line, on disk</text>
  <rect class="osa-o" x="590" y="42" width="190" height="82" rx="8"/>
  <text class="osa-hd" x="602" y="65">Immutable contract</text>
  <text class="osa-t" x="602" y="87">Scope, rules, commits</text>
  <text class="osa-d" x="602" y="108">Changes: dated amendments</text>
  <rect class="osa-m" x="590" y="138" width="190" height="82" rx="8"/>
  <text class="osa-hd" x="602" y="161">state.json</text>
  <text class="osa-t" x="602" y="183">Stage, budget, next step</text>
  <text class="osa-d" x="602" y="204">Atomic update · auto-reload</text>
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

<svg viewBox="0 0 800 342" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Contract, L0–L3 diagnosis, hypothesis, Fast/Fine confirmation and change-triggered checks, then a new baseline or final endpoint or full-chain comparison." style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <defs>
    <marker id="osam2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="osa-ah"/></marker>
  </defs>
  <rect class="osa-bg" width="800" height="342" rx="10"/>
  <path class="osa-l" d="M556 62 L556 34 L244 34 L244 60" marker-end="url(#osam2)"/>
  <text class="osa-d" x="400" y="26" text-anchor="middle">Refresh hotspot evidence on the new baseline</text>
  <rect class="osa-o" x="20" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="32" y="85">1 Contract</text>
  <text class="osa-t" x="32" y="107">Fix conditions</text>
  <text class="osa-d" x="32" y="126">Accept the timing</text>
  <rect class="osa-s" x="176" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="188" y="85">2 Diagnose</text>
  <text class="osa-t" x="188" y="107">L0–L3 funnel</text>
  <text class="osa-d" x="188" y="126">C/D on demand</text>
  <rect class="osa-s" x="332" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="344" y="85">3 Hypothesize</text>
  <text class="osa-t" x="344" y="107">Card or own idea</text>
  <text class="osa-d" x="344" y="126">One idea at a time</text>
  <rect class="osa-m" x="488" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="500" y="85">4 Patch, judge</text>
  <text class="osa-t" x="500" y="107">Fast/Fine confirm</text>
  <text class="osa-d" x="500" y="126">Check by change</text>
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
  <text class="osa-hd" x="34" y="219">Stage 4 · Run change-triggered checks on the exact tree after confirmation and before landing</text>
  <rect class="osa-m" x="34" y="234" width="136" height="72" rx="6"/>
  <text class="osa-hd" x="46" y="257">Correctness</text>
  <text class="osa-d" x="46" y="276">Tests and replay</text>
  <text class="osa-d" x="46" y="293">Post-timer hash</text>
  <rect class="osa-s" x="190" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="202" y="257">Screen</text>
  <text class="osa-d" x="202" y="276">A few rounds</text>
  <text class="osa-d" x="202" y="293">Direction only</text>
  <rect class="osa-s" x="336" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="348" y="257">Confirm</text>
  <text class="osa-d" x="348" y="276">Fast/Fine · fixed n</text>
  <text class="osa-d" x="348" y="293">Whole interval</text>
  <rect class="osa-s" x="482" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="494" y="257">Guards</text>
  <text class="osa-d" x="494" y="276">Memory, tails, etc.</text>
  <text class="osa-d" x="494" y="293">Own sample sizes</text>
  <text class="osa-hd" x="640" y="251">Accepted</text>
  <text class="osa-d" x="710" y="251">landed</text>
  <text class="osa-hd" x="640" y="275">Rejected</text>
  <text class="osa-hd" x="640" y="299">Not confirmed</text>
  <path class="osa-l" d="M170 270 L188 270" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M316 270 L334 270" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M462 270 L480 270" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M608 270 L632 270" marker-end="url(#osam2)"/>
</svg>

1. **Layers by reading time**
   - **Always in context**: a one-sentence `description`, used to decide whether the skill applies.
   - **Read when triggered**: `SKILL.md`, with the scope, evidence modes, L0–L3 diagnosis, contract items and landing rules.
   - **Literature.** The 272-line `SKILL.md` links to [`references/literature.md`](https://github.com/Jasper-aa64/performance-optimization-skill/blob/main/references/literature.md), which groups 25 scholarly sources by mechanism.
   - **Read on condition**: one reference spec, the project adapter, one section of the blog, or one bottleneck card.
   - **Rarely read**: the posts behind a card and the raw experiment records.

2. **Bottleneck cards are maintained apart from the skill**
   - **Location**: one file per card in the blog's `content/bottlenecks/`, collected in the [bottleneck lookup](/ref/bottlenecks/#lookup).
   - **Search**: each card has one `signal:` line stating what in a profile or in source counts as a match; the search scans only that line.
   - **Extension and post-line feedback**: a new kind of bottleneck is a new file; the lookup gains a row and `SKILL.md` stays unchanged. During post-line review, recurring general patterns that landed without a card are distilled into new card files, while project-specific tricks stay in the project's own docs.
   - **Constraint and escape hatch**: when a signal matches an existing card, read the card before editing instead of fixing from memory. **Cards do not need to cover every bottleneck**: an uncarded project-specific or novel idea may proceed directly from profile evidence (recorded as `card=none`) through the exact same correctness gate and fresh confirmation.

3. **The five stages**
   - **Contract and acceptance.** Fix the workload, metric, build, host, permitted changes, checks, budget and stop rules. Validate the measurement before using any numbers.
   - **Diagnosis.** Start at L0 and use existing evidence to choose which of L1–L3 needs investigation.
   - **Hypothesis.** Explain one avoidable cost using the profile, source and a matching card if available.
     - **Two-step candidate.** Opt in at opening and declare the refactor and dependent speedup together. Check the preparation locally. Charge both patches, confirm the combination against the last landing and land or drop both. A valid failure counts as one miss.
   - **Decision.** Verify outputs, screen variants, confirm at most one on fresh pairs and check guards. Run the required checks on the exact tree before landing.
   - **Stop and re-measure.** Each landing updates the baseline. At a stop, compare endpoints or interleave the full chain according to the contract.

4. **Three evidence modes**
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
   | L3 · Single core | Is throughput or latency limiting progress? | [Roofline for streams, TMA for control flow and latency](/posts/roofline-tma-bottleneck-analysis/). Without a PMU, use C/D probes on demand. |

2. **Drill down with `perf`**
   - **Order**: `perf stat` for the ratios, `perf report` for the functions, then `perf annotate` for any function with at least 20% of samples. Commands and readings are in the [perf guide](/posts/low-latency-perf-profiling/#commands).
   - **Cross-core contention**: [`perf c2c`](/posts/low-latency-perf-profiling/#c2c) finds the cache line, then the offsets within it.
   - **Missing counters**: `<not supported>` or 0 means the counter is unavailable, not that the cost is zero. Sample with `cpu-clock` instead.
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

   - **No arithmetic across machines**: times from different machines are never subtracted or averaged; only direction and rough size are compared.
   - **Counts never land a patch**: candidates that remove work are ranked by instructions saved. Candidates that reduce waiting go straight to timing, because instruction counts do not show waiting.
   - **Final check**: the final version is checked once more on the machine closest to production.

## 4. Correctness Gates and the Statistical Verdict

1. **Show that the measurement entry is reliable**
   - **A/A**: the same build runs as both arms, and the interval of the difference should contain 0.
   - **Build identity.** Log executable SHA-256 for every build and arm. Identical digests count as one build.
   - **Sensitivity**: a deliberate slowdown of a declared size must be detected.
   - **The timed path is the checked path**: a checksum of the final state, taken after the timer stops, must be equal across the checked run and every timed arm. Otherwise the check may cover code that was never timed.

2. **Trigger correctness checks by change**

   Compare ordered output fields, independent accumulated state, intermediate extrema and dropped updates. A transient error can disappear before the final hash. Use the strongest matching row.

   | Trigger | Required checks |
   |---|---|
   | Opening | Pass the clean baseline first. Run every behavioral mutant and a deliberate fault that verifies sanitizer detection. |
   | Before timing | Build, run unit tests, differential fuzzing and oracle replay. Dry-run all mutation rules without compiling mutants. Verify each arm’s post-timer hash. |
   | Ordinary edit after confirmation | Run mutants for affected invariants, indirect callers and shared state. |
   | Oracle, harness, representation or invariant change | Run the full affected suite. Re-accept any changed measurement entry. |
   | Final acceptance and pre-merge | Run all correctness, sanitizer and mutation checks without caching on the exact tree. |

   - **Event coverage.** Use same-key sequences in differential fuzzing. Freeze minimum complete counts per critical event. Missing coverage is `INFRA`. An incorrect result is `FAIL`.
   - **Behavioral anchors.** Keep one core fault per risk. Only the intended check detecting it counts as `KILLED`. Stale rules, build failures and timeouts are `INFRA`. Port stale rules and revisit affected landings after missed faults.
   - **Optional Mull.** Run incremental LLVM IR mutations on `git diff` lines before landing.
   - **Optional Alive2.** Check pure local rewrites for bounded equivalence in both directions and new undefined behavior.
   - **Sanitizers.** After confirmation, test the exact tree once before landing. Only low-risk changes qualify for a short subset. Indexing, overflow, parsing, raw buffers, aliasing, alignment or lifetime risks require full representative ASan/UBSan replay and boundary tests.
   - **Concurrency.** In every mode, concurrent changes require full replay with real threads under load and a separate TSan build or equivalent. A sanitizer report blocks landing. A repair needs fresh confirmation.

3. **Screening and confirmation are separate**
   - **Screening**: starts at 6 rounds, looks only at direction and may be loose. Its data is never merged into confirmation.
   - **At most one variant per hypothesis is confirmed**: the best-screened one. Confirming several gives one idea several chances to land by luck.
   - **Confirmation interval**: each round runs both versions in random order. With $d$ the candidate minus the baseline, $n$ the number of rounds and $s_d$ the standard deviation of the differences:

     $$\bar{d} \pm t_{0.975,\,n-1}\,\frac{s_d}{\sqrt{n}}$$

   - **Rounds fixed in advance**: with $\delta$ the smallest effect worth detecting and $s_d$ the largest value seen across the A/A sessions, this many rounds detect it about 80% of the time:

     $$n \approx \left(\frac{2.8\,s_d}{\delta}\right)^2$$

   - **$\delta$ is not a landing threshold**: it only sets the number of rounds, and no rounds are added because a result came close.
   - **Fast / Fine.** If using two tiers, predeclare both detectable effects and a selection rule covering every case before screening. Fix both sample sizes from the worst relevant A/A standard deviation and verify each with a known slowdown. Fast covers qualifying large gains. Small and ambiguous cases use Fine. Lock the tier before the first fresh pair. A valid miss ends the candidate without extending, retrying or switching tiers.
   - **Independent guard sizes.** Set each guard’s pair count from its own variability and the regression it must detect beyond tolerance. Collect those pairs in the same session even if Fast needs fewer.
   - **Host noise.** At screen or confirmation end, if paired SD reaches the preset trigger (e.g. three times the larger of opening A/A SD and timer resolution), run two extra A/A pairs with the same baseline executable.
     - **Both absolute differences reach the trigger.** Log `INFRA / HOST_NOISY`, invalidate and pause. Charge cost without a miss.
     - **Either falls below it.** Keep the original rule. Wide intervals alone never justify retries.

4. **Three outcomes**
   - **Accepted**: the whole interval lies on the faster side, and every check and guard holds.
   - **Rejected**: the whole interval lies on the slower side, or correctness or a guard fails.
   - **Not confirmed**: the interval contains 0. This means "not confirmed at this resolution", not "no effect".

5. **Several intervals in one decision**
   - **Any one can decide**: for example, an A/A check over four workloads fails if one interval excludes 0. Each of the $m$ intervals is widened to a confidence of $1 - 0.05/m$ (Bonferroni), which is 98.75% for $m = 4$. Uncorrected, four independent intervals raise a false alarm about 19% of the time.
   - **All must hold**: for example, every target workload has to be faster. Each interval stays at 95%, and the chance of a false landing does not rise. Power multiplies instead: two independent workloads at 80% each pass together only 64% of the time, so budget extra pairs before screening.

6. **Guard metrics carry a tolerance**
   - **Scope**: memory, startup time, CPU used by other threads, throughput, and the other tail of the distribution.
   - **Judgment**: a guard fails only when its whole interval is beyond the tolerance on the worse side.
   - **Guards without tolerances are report-only.** Report peak RSS by default. If explicitly requested, allow the larger of a relative tolerance and a byte floor, e.g. `max(5% of baseline RSS, 1 MiB)`.

7. **Two limits on interpretation**
   - **Workload distance is stated per major cost**: a test workload can be closer to production on one cost and further away on another, so it is never called "closer" overall.
   - **Layout attribution**: a gain smaller than the measured layout spread is reported as "faster for this binary", not credited to the source change. More runs of one binary do not reduce this bias; the derivation and simulation are in [Pillar 1](/projects/promotion-gate-modeling/#2-pillar-1-code-layout-confounding-and-why-more-runs-make-it-worse).

8. **Low-Latency checks (`references/low-latency.md`)**
   - **Arrival pattern.** Schedule paced and burst traffic independently of completion. Record lateness, queue depth and drops. Verify cache eviction separately from idle gaps and compare hot-symbol sizes in both release builds.
   - **Tails.** Force rare paths separately. Include queueing from scheduled arrival for end-to-end claims. Compare paired run-level P99 and P99.9 with independently sized guards. Report intervals and leave unresolved tolerances open.
   - **Handoff.** Pin both ends, record topology and traffic, verify payload and sequence under contention, run TSan separately and use `perf c2c` where available.

## 5. Continuous Lines and Version Governance

1. **One opening authorization**
   - **What it fixes**: the patch-generating model and reasoning effort, the total budget, the candidate cap, the reserve for the final re-measure, the allowed changes, the screening and confirmation rules, and the stop rule.
   - **Afterwards**: work continues within that scope without approval for each step. A change of model or a wider scope needs a new confirmation.

2. **The contract is its own file**
   - **Read-only**: it is never rewritten after signing. Later changes are appended as amendments with a date and source, and apply only to candidates opened afterwards.
   - **Revisions.** Record the skill, evaluator and blog card revisions directly for routine work. Frozen skill and blog exports are optional in Core and required in Paper/Audit.
   - **Overriding defaults**: each difference from the default stop rules is named before the first candidate. Anything not named stays at the default.

3. **State, continuous sessions and one runner**
   - **One continuous session is the default.** Use native auto-compaction. Before the next action after compaction or interruption, the runner reloads state and reconciles the contract, checkout, candidate diff, ledger tail, budget and unfinished artifacts. Stop on a mismatch. Charge incomplete runs and resume from the last verified stage.
   - **The runner enforces four rules across hosts**, including for ad hoc commands.
     - Verify the contract, baseline, candidate, workload and actual build identities.
     - Enforce stage order, exclusive host lock, budget and final reserve.
     - Persist verdicts, evidence paths and costs automatically. Replace `state.json` atomically and append each event to `ledger.jsonl`, including failed attempts.
     - Reject stale or incomplete records before advancing or landing.
   - **Output stays short.** Keep full logs on disk. Return `PASS`, `FAIL` or `INFRA` with the log path and first error on failure. Infrastructure costs count against budget but never as a rejected idea or detected mutant. No hard cap applies to state size or reading source, disassembly and history. Use `find --limit 0` in `scripts/line_state.py` for all matches.
   - **Baseline defects.** Record reproduction evidence separately and keep fixes out of optimization patches.
   - **Timing reuse requires a complete key.** After a test-only edit, reuse only a completed run of the same candidate, citing its run ID. Missing or changed fields force new timing.
     - Both benchmark binary hashes, baseline revision, inputs, seeds, pacing and reset.
     - Loaded runtime dependencies, environment and observed host configuration.
     - Harness, evaluator, measurement stage and the complete active contract.
   - **Fresh evidence.** Cached observations add no new pairs. They cannot confirm a different candidate, replace final timing or waive exact-tree correctness.
   - **Optional setup.** A `PreToolUse` hook can redirect commands to the runner. Three equal-length worktrees (`base`, `cand`, `mut`) can isolate changes. Ordinary branches work too, provided mutants stay isolated and builds stay off the timing host during measurement.

4. **The baseline moves with each landing**
   - **Before landing**, screen and confirm against the latest landed version. Run the change-triggered checks from Section 4 on the exact tree.
   - **After landing**, refresh hotspot evidence. Use `callgrind` and C/D probes on demand. Drop candidates screened against the old baseline or rebase and screen them again as new candidates.

5. **Stop rules**
   - **Budget**: normally the budget ends the line.
   - **N consecutive hypotheses without a landing**: hypotheses are counted, not patches, and variants of one idea count once.
   - **Close to the floor**: allowed only with fixed layout, bytes touched and core count, valid probe assumptions and precise current measurements.
   - **Closing a direction**: this takes a measured cost that the direction itself cannot avoid. One failed implementation closes only that implementation.

6. **Final comparison and convergence charts**
   - **Final acceptance.** Run full uncached checks on the final tree first. With no landings, report an unchanged baseline and no gain.
   - **Routine.** Use the reserve for fresh randomized pairs of `v0` vs `v_final` on the same host and representative workload. Report aggregate intervals and guards. The comparison cannot attribute individual gains or exclude intermediate regressions.
   - **Paper/Audit.** Interleave `v0..vk` in one session for attribution and the convergence chart. Keep all landed steps, including slower and unresolved ones. List other candidates separately. Never join confirmations from different sessions into a curve.

## 6. Case Studies

1. **CppCon CacheLatency: a blind test with two models**
   - **Setting**: a public tick-to-reprice program that recomputes 64 options per tick. Claude Opus 5.5 and DeepSeek V4.1 Flash had the same authorization, the same version of the skill and the same virtual machine, and neither had seen the speaker's answer.
   - **Result**: the two lines landed 4 and 6 steps and cut the median time per event by 66% and 63%. In one shared session their final versions were 27.0% (95% CI 25.1–28.8%) and 22.4% (20.2–24.7%) faster than the speaker's reference, on this machine only.
   - **Correctness**: the reference failed the bit-exact check in all 15 runs, because it loses an update when the same option appears twice.
   - **What it exposed**: both lines used less than 1 of their 8 budgeted hours because a count rule fired first, and no card matched once the time moved to waiting for data. The stop rule now counts hypotheses, and waiting for data routes straight to the memory guide.

2. **A continuous line on a market-data callback**
   - **Setting**: the per-packet callback of a C++ market-data receiver, on a machine without hardware counters, replaying about 200,000 packets per run.
   - **Result**: 5 of 6 hypotheses landed. The median fell from 120.2 to 93.5 ns (−22%) and the p99 from 1189.8 to 616 ns (−48%).
   - **Steps that did not reproduce**: two gains from earlier landings did not reproduce in the shared session and stay on the convergence charts.

3. **The frozen v0.1 audit (`fmt 12.1.0`)**
   - **Null pairs**: 30 strict A/A pairs, none promoted. Both sides of each pair were byte-identical binaries, so layout differences were not covered.
   - **Real candidate**: the only one measured +6.515% and ended as `accepted_noisy_single` under the rule of the time: kept as evidence, pending independent confirmation.
   - **Status**: code and data are frozen to reproduce those conclusions and are not rewritten under the new rule.

4. **A continuous line on `szse-orderbook` (December 2026)**
   - **Target**: the core rebuild path of the [Shenzhen order book](/zh/projects/orderbook-structure/) (`ArrayBook`, `OrderStore`, `BookBuilderSZ`, `PriceCageSZ`), timed on single-stock sparse (primary) and dense (guard) workloads within a 4,000-process budget (3,966 used).
   - **Result**: 19 hypotheses, 12 landed commits (`30637d0`). In the 13-arm interleaved final re-measure (780 processes, 95% paired intervals):
     - Sparse: `000001` fell from `35.57` to `10.47 ns/tick` (`−70.6%`) and `300750` from `42.64` to `14.14 ns/tick` (`−66.8%`). Most of that comes from v1 (pool-sized hash index, peak RSS −50.7% / −39.7%), which benefits from a warm single-stock table and does not carry over directly to a full channel.
     - Dense (guard): `000001` fell from `16.66` to `10.13 ns/tick` (`−39.2%`) and `300750` from `23.30` to `14.14 ns/tick` (`−39.3%`).
   - **What it exposed**:
     - No version regressed, yet v4 (confirmed earlier at `−0.398 ± 0.123 ns` on `300750`) was unresolved across all four cells (serving mainly as scaffolding for v5's `−1.90 ns`), and v6 was unresolved on sparse `300750`; both remain in the chain and are reported honestly.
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
