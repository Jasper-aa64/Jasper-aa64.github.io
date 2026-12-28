---
title: "Performance Optimization Skill: Architecture & Workflow"
date: 2026-12-24
slug: "opt-skill-architecture"
description: "An engineering framework for coding-agent performance work: repository layers, a five-stage workflow, diagnosis without hardware counters, correctness gates, the verdict rule, and how a continuous line runs and stops."
weight: 7
toc: true
---

This page describes the architecture and workflow of the performance optimization skill, as of commit `e4d041a` of the public repository [performance-optimization-skill](https://github.com/Jasper-aa64/performance-optimization-skill). The research overview, the decision-rule script and the frozen experiment data are in [promotion-gate-audit](https://github.com/Jasper-aa64/promotion-gate-audit). For how this workflow evolved step by step from naive AI loops to vnext, see [Performance Optimization Skill: Evolution from Naive AI Loops to vnext](/projects/opt-skill-evolution/); for the statistical model behind the verdict rule, its error sources and the next experiments, see [Promotion Gate: Statistical Modeling & Research Design](/projects/promotion-gate-modeling/).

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

<svg viewBox="0 0 800 388" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Layered structure of the performance optimization skill. Left: the trigger description and the SKILL.md router. Middle: bottleneck cards, reference specs and the project adapter, read on condition. Right: the files of one optimization line on disk: a read-only contract, ledger.md rewritten after every step, append-only candidates.tsv, and raw records. SKILL.md routes to the middle column, whose rules govern the right column; after a context reset the line resumes from ledger.md." style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="osa-d" x="32" y="86">One sentence, always in context</text>
  <path class="osa-l" d="M115 104 L115 138" marker-end="url(#osam1)"/>
  <text class="osa-d" x="124" y="125">triggered</text>
  <rect class="osa-m" x="20" y="140" width="190" height="126" rx="8"/>
  <text class="osa-hd" x="32" y="164">SKILL.md</text>
  <text class="osa-t" x="32" y="188">Symptom → first evidence</text>
  <text class="osa-t" x="32" y="210">In hand → what to read</text>
  <text class="osa-t" x="32" y="232">Contract, landing, stop rules</text>
  <text class="osa-d" x="32" y="253">Routes only, no details</text>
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
  <text class="osa-d" x="302" y="260">Standalone, read when needed</text>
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
  <text class="osa-hd" x="602" y="65">Contract (read-only)</text>
  <text class="osa-t" x="602" y="87">Scope, rules, commits</text>
  <text class="osa-d" x="602" y="108">Changes: dated amendments</text>
  <rect class="osa-m" x="590" y="138" width="190" height="82" rx="8"/>
  <text class="osa-hd" x="602" y="161">ledger.md</text>
  <text class="osa-t" x="602" y="183">Landed chain, budget, next</text>
  <text class="osa-d" x="602" y="204">Rewritten per step; resume here</text>
  <rect class="osa-c" x="590" y="234" width="190" height="62" rx="8"/>
  <text class="osa-hd" x="602" y="257">candidates.tsv</text>
  <text class="osa-d" x="602" y="279">Append one row per candidate</text>
  <rect class="osa-c" x="590" y="310" width="190" height="58" rx="8"/>
  <text class="osa-hd" x="602" y="333">Raw records</text>
  <text class="osa-d" x="602" y="354">One directory per run</text>
  <path class="osa-l" d="M510 213 L550 213"/>
  <path class="osa-l" d="M550 83 L550 339"/>
  <path class="osa-l" d="M550 83 L588 83" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M550 179 L588 179" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M550 265 L588 265" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M550 339 L588 339" marker-end="url(#osam1)"/>
</svg>

An optimization line moves through five stages and returns to stage 2 after each landing:

<svg viewBox="0 0 800 342" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Five-stage state machine. 1, contract and accepted measurement; 2, find the time; 3, match the bottleneck; 4, patch and judge; 5, stop and re-measure. A landing in stage 4 becomes the baseline and returns to stage 2; a candidate that does not land returns to stage 3 for the next hypothesis; a stop rule leads to stage 5. Stage 4 is expanded below: correctness, screening, confirmation and guards, ending in accepted, rejected or not confirmed." style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <defs>
    <marker id="osam2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="osa-ah"/></marker>
  </defs>
  <rect class="osa-bg" width="800" height="342" rx="10"/>
  <path class="osa-l" d="M556 62 L556 34 L244 34 L244 60" marker-end="url(#osam2)"/>
  <text class="osa-d" x="400" y="26" text-anchor="middle">Landed: becomes the new baseline, profile again</text>
  <rect class="osa-o" x="20" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="32" y="85">1 Contract</text>
  <text class="osa-t" x="32" y="107">Fix conditions</text>
  <text class="osa-d" x="32" y="126">Accept the timing</text>
  <rect class="osa-s" x="176" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="188" y="85">2 Find the time</text>
  <text class="osa-t" x="188" y="107">Wall vs CPU time</text>
  <text class="osa-d" x="188" y="126">perf / two floors</text>
  <rect class="osa-s" x="332" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="344" y="85">3 Hypothesize</text>
  <text class="osa-t" x="344" y="107">Card or own idea</text>
  <text class="osa-d" x="344" y="126">Distill new cards later</text>
  <rect class="osa-m" x="488" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="500" y="85">4 Patch, judge</text>
  <text class="osa-t" x="500" y="107">One idea at a time</text>
  <text class="osa-d" x="500" y="126">Expanded below</text>
  <rect class="osa-o" x="644" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="656" y="85">5 Stop</text>
  <text class="osa-t" x="656" y="107">Re-measure all</text>
  <text class="osa-d" x="656" y="126">Convergence chart</text>
  <path class="osa-l" d="M156 100 L174 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M312 100 L330 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M468 100 L486 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M624 100 L642 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M530 138 L530 164 L400 164 L400 140" marker-end="url(#osam2)"/>
  <text class="osa-d" x="390" y="168" text-anchor="end">Not landed: next hypothesis</text>
  <path class="osa-l" d="M590 138 L590 196" stroke-dasharray="4 3"/>
  <text class="osa-d" x="600" y="168">Stage 5 when a stop rule fires</text>
  <rect class="osa-c" x="20" y="196" width="760" height="126" rx="8"/>
  <text class="osa-hd" x="34" y="219">Inside stage 4</text>
  <rect class="osa-m" x="34" y="234" width="136" height="72" rx="6"/>
  <text class="osa-hd" x="46" y="257">Correctness</text>
  <text class="osa-d" x="46" y="276">Exact output, mutants</text>
  <text class="osa-d" x="46" y="293">Sanitizer builds</text>
  <rect class="osa-s" x="190" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="202" y="257">Screen</text>
  <text class="osa-d" x="202" y="276">A few rounds</text>
  <text class="osa-d" x="202" y="293">Direction only</text>
  <rect class="osa-s" x="336" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="348" y="257">Confirm</text>
  <text class="osa-d" x="348" y="276">Fresh, fixed rounds</text>
  <text class="osa-d" x="348" y="293">Whole interval</text>
  <rect class="osa-s" x="482" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="494" y="257">Guards</text>
  <text class="osa-d" x="494" y="276">Memory, tails, etc.</text>
  <text class="osa-d" x="494" y="293">Each has a tolerance</text>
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
   - **Read when triggered**: `SKILL.md`, with the scope table, symptom routing, contract items and landing rules.
   - **Read on condition**: one reference spec, the project adapter, one section of the blog, or one bottleneck card.
   - **Rarely read**: the posts behind a card and the raw experiment records.

2. **Bottleneck cards are maintained apart from the skill**
   - **Location**: one file per card in the blog's `content/bottlenecks/`, collected in the [bottleneck lookup](/ref/bottlenecks/#lookup).
   - **Search**: each card has one `signal:` line stating what in a profile or in source counts as a match; the search scans only that line.
   - **Extension and post-line feedback**: a new kind of bottleneck is a new file; the lookup gains a row and `SKILL.md` stays unchanged. During post-line review, recurring general patterns that landed without a card are distilled into new card files, while project-specific tricks stay in the project's own docs.
   - **Constraint and escape hatch**: when a signal matches an existing card, read the card before editing instead of fixing from memory. **Cards do not need to cover every bottleneck**: an uncarded project-specific or novel idea may proceed directly from profile evidence (recorded as `card=none`) through the exact same correctness gate and fresh confirmation.

3. **The five stages**
   - **Stage 1, contract and acceptance**: before any run, write down the metric, workload, build configuration, host state, allowed changes, correctness checks, budget and stop conditions. No number supports a conclusion until the measurement entry passes acceptance.
   - **Stage 2, find the time**: separate the symptoms with a cheap measurement, then choose a profiling tool.
   - **Stage 3, form a hypothesis**: check the bottleneck lookup for a matching card; if none matches, write one testable hypothesis directly from the profile and source evidence.
   - **Stage 4, patch and judge**: each candidate carries one hypothesis and passes correctness, screening, confirmation and guards in turn.
   - **Stage 5, stop and re-measure**: when a stop rule fires, the original and every landed version are measured again in one session.

## 3. Diagnosis and the Two Floors

1. **Classify the symptom before choosing a tool**

   | Symptom | First evidence |
   |---|---|
   | CPU-hot: samples concentrate in a few functions | Samples of the real workload, plus assembly of the actual binary |
   | Waiting or I/O: wall time far above CPU time | Blocking points, events or service statistics |
   | Lock contention | The wait chain and the shared structure |
   | Poor scaling: throughput stops rising with cores | Throughput against core count |
   | Unreliable measurement | Fix the measurement before optimizing |

2. **Drill down with `perf`**
   - **Order**: `perf stat` for the ratios, `perf report` for the functions, then `perf annotate` for any function with at least 20% of samples. Commands and readings are in the [perf guide](/posts/low-latency-perf-profiling/#commands).
   - **Cross-core contention**: [`perf c2c`](/posts/low-latency-perf-profiling/#c2c) finds the cache line, then the offsets within it.
   - **Missing counters**: `<not supported>` or 0 means the counter is unavailable, not that the cost is zero. Sample with `cpu-clock` instead.
   - **Upper bound first**: work out the hotspot's share of the end-to-end metric, which is the most a patch can save.

3. **Two floors stand in for missing hardware counters**
   - **Compute floor C**: the same code path and the same work per item, with the data shrunk to fit in cache.
   - **Data floor D**: the computation removed and the loads and stores kept, at the same addresses and in the same order. Loaded values go into a checksum that is written out, so the compiler cannot drop the loads.
   - **Method**: the real version T, C and D run interleaved in one session with equal run counts, and again after every landing.

     | Reading | Meaning |
     |---|---|
     | C well below T, D close to T | Mostly waiting for data |
     | C close to T, D well below T | Mostly computation |
     | T close to C + D | The two take turns; overlapping them is the headroom |
     | C + D well below T | Time goes elsewhere, or D understates the waiting |

   - **Limit**: max(C, D) is a reference for the current design only. A change to the data layout, the bytes touched or the core count can go below it.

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
   - **Sensitivity**: a deliberate slowdown of a declared size must be detected.
   - **The timed path is the checked path**: a checksum of the final state, taken after the timer stops, must be equal across the checked run and every timed arm. Otherwise the check may cover code that was never timed.

2. **The correctness gate is accepted too**
   - **Compare contents, not counts**: hash every field of every output, compare accumulated state with an independently computed value, and compare extremes as well as final values.
   - **Behavioral mutation checks**: keep a set of deliberately wrong versions, at least one per kind of risk, such as a lost update, a wrong boundary or a reordered sum.
     - The unbroken version passes first; otherwise a rejection means nothing.
     - Every mutation must be caught. One that no longer applies to the code is stale, and a stale mutation fails the check.
     - The whole set runs again after each landing, because the landed patch may have moved the code a mutation targets.
   - **Sanitizers**: ASan and UBSan builds, plus TSan where threads are involved. One extra fault, such as an out-of-bounds read, shows that the sanitizers are on.
   - **What the gate cannot see**: such properties are recorded as gaps and checked by reading each landed patch.

3. **Screening and confirmation are separate**
   - **Screening**: starts at 6 rounds, looks only at direction and may be loose. Its data is never merged into confirmation.
   - **At most one variant per hypothesis is confirmed**: the best-screened one. Confirming several gives one idea several chances to land by luck.
   - **Confirmation interval**: each round runs both versions in random order. With $d$ the candidate minus the baseline, $n$ the number of rounds and $s_d$ the standard deviation of the differences:

     $$\bar{d} \pm t_{0.975,\,n-1}\,\frac{s_d}{\sqrt{n}}$$

   - **Rounds fixed in advance**: with $\delta$ the smallest effect worth detecting and $s_d$ the largest value seen across the A/A sessions, this many rounds detect it about 80% of the time:

     $$n \approx \left(\frac{2.8\,s_d}{\delta}\right)^2$$

   - **$\delta$ is not a landing threshold**: it only sets the number of rounds, and no rounds are added because a result came close.

4. **Three outcomes**
   - **Accepted**: the whole interval lies on the faster side, and every check and guard holds.
   - **Rejected**: the whole interval lies on the slower side, or correctness or a guard fails.
   - **Not confirmed**: the interval contains 0. This means "not confirmed at this resolution", not "no effect".

5. **Several intervals in one decision**
   - **Any one can decide**: for example, an A/A check over four workloads fails if one interval excludes 0. Each of the $m$ intervals is widened to a confidence of $1 - 0.05/m$ (Bonferroni), which is 98.75% for $m = 4$. Uncorrected, four independent intervals raise a false alarm about 19% of the time.
   - **All must hold**: for example, every target workload has to be faster. Each interval stays at 95%, and the chance of a false landing does not rise. Power multiplies instead: two independent workloads at 80% each pass together only 64% of the time, so plan more rounds or authorize one rerun in the contract.

6. **Guard metrics carry a tolerance**
   - **Scope**: memory, startup time, CPU used by other threads, throughput, and the other tail of the distribution.
   - **Judgment**: a guard fails only when its whole interval is beyond the tolerance on the worse side.
   - **No tolerance**: the guard is reported and does not affect the verdict.

7. **Two limits on interpretation**
   - **Workload distance is stated per major cost**: a test workload can be closer to production on one cost and further away on another, so it is never called "closer" overall.
   - **Layout attribution**: a gain smaller than the measured layout spread is reported as "faster for this binary", not credited to the source change. More runs of one binary do not reduce this bias; the derivation and simulation are in [Pillar 1](/projects/promotion-gate-modeling/#2-pillar-1-code-layout-confounding-and-why-more-runs-make-it-worse).

## 5. Continuous Lines and Version Governance

1. **One opening authorization**
   - **What it fixes**: the patch-generating model and reasoning effort, the total budget, the candidate cap, the reserve for the final re-measure, the allowed changes, the screening and confirmation rules, and the stop rule.
   - **Afterwards**: work continues within that scope without approval for each step. A change of model or a wider scope needs a new confirmation.

2. **The contract is its own file**
   - **Read-only**: it is never rewritten after signing. Later changes are appended as amendments with a date and source, and apply only to candidates opened afterwards.
   - **Pinned versions**: it names the commit of the skill and of the blog that holds the cards. Both are read from frozen exports, so editing either repository does not change the rules of a running line.
   - **Overriding defaults**: each difference from the default stop rules is named before the first candidate. Anything not named stays at the default.

3. **State, session rotation and a unified runner (vnext)**
   - **`state.json` and `ledger.jsonl`**: the runner writes a `<2 KB` `state.json` (base SHA, candidate ID, stage, verdicts and log paths) and appends to `ledger.jsonl` (queried with a 10-line cap). Human-readable `ledger.md` and `candidates.tsv` are rendered at checkpoints, avoiding repeated full-file reads. Reference helper: `scripts/line_state.py`.
   - **One fresh session per candidate**: keep the default auto-compact window (e.g., 300k) as a backstop and rotate to a fresh session at candidate boundaries so typical candidates finish with zero compactions; if compaction still fires, a `SessionStart` (`compact`) hook injects `state.json`.
   - **Single-entry runner and output caps**: wrap build, unit tests, replay, sanitizers, mutants, screen and confirm behind one entry point plus an audited `exec --reason` escape hatch, returning `PASS`, `FAIL` or `INFRA` (infrastructure failures never count as rejects or mutant kills). Cap PASS at 300 chars (1 line), FAIL at 3k chars (first error + log path), and ad-hoc commands at 6k chars; exclude `/runs/` via `.git/info/exclude`.
   - **Gate timing and bypass control**: run sanitizers once after `confirm` passes on the exact tree to be landed (no `PASS` caching by default); run tiered mutations per landing and the full suite every 3rd landing and before checkpoint re-measurement; measure floors and callgrind on demand (marking them `stale` on layout changes). Once runner verbs cover common steps, block direct bypasses with a `PreToolUse` hook and optionally use three worktrees (`base`, `cand`, `mut`) to avoid checkout churn.

4. **The baseline moves with each landing**
   - **Comparison**: each candidate is compared with the last landed version, not with the original.
   - **After a landing**: profile again, re-measure the two floors and rerun the mutation checks. Screening results against the previous version are stale.

5. **Stop rules**
   - **Budget**: normally the budget ends the line.
   - **N consecutive hypotheses without a landing**: hypotheses are counted, not patches, and variants of one idea count once.
   - **Close to the floor**: allowed only when the layout, bytes touched and core count are frozen.
   - **Closing a direction**: this takes a measured cost that the direction itself cannot avoid. One failed implementation closes only that implementation.

6. **Final re-measure and convergence chart**
   - **One interleaved session**: the original and every landed version are re-measured together, and the chart uses only those numbers. Confirmation results from different sessions are never joined into one line.
   - **Steps that do not reproduce**: they stay on the chart, as a regression when the whole interval is on the slower side, or as unresolved when it contains 0.
   - **Landed optimizations only**: all other candidates go in a table under the chart, which shows why the line stopped.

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
     - Before-and-after telemetry observations: introducing a deterministic runner, tiered mutations and on-demand floors raised throughput from `1.1` to `3.9` hypotheses/hour; forcing `150k` auto-compact caused 18 compactions in 243 calls (27.5 min, `50.4%` of equiv. token cost in 2× cache writes), whereas a fresh `300k` wrap-up session with `/runs/` excluded ran 49 calls with 0 compactions and `31.2%` cache writes—directly motivating the vnext rules above.

5. **What these cases do not test**
   - **Rule versions**: the first two cases ran in October 2026. The third case tested multi-interval correction, one variant per hypothesis, final-state checksums and tiered mutations in December, while `INFRA` verdicts, per-candidate session rotation and `PreToolUse` bypass hooks landed afterwards in `e4d041a`.
   - **Scope of the conclusion**: these cases support the overall workflow but are not controlled tests of the newest vnext rules. Planned experiments are in the [next-phase experimental suite](/projects/promotion-gate-modeling/#6-next-phase-experimental-suite-v2--thesis-plan).
