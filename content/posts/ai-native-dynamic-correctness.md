---
title: "AI-Native Work: Would the Tests Still Catch a Bug?"
date: 2026-12-28
slug: "ai-native-dynamic-correctness"
description: "All 150 unit tests passed after a change that lost the side of a held sell order. Four examples from szse-orderbook show how targeted mutations keep assertions, fuzz inputs and replay checks useful as AI refactors the code."
summary: "Change one rule on purpose and see which test fails. When nothing fails, the next change may belong in an assertion, a generator or the mutation rule itself."
categories: [AI, Workflow]
tags: [ai-native, ai-coding, agent-workflow, testing, mutation-testing, differential-fuzzing]
toc: true
---

“All unit tests passed” is the easiest result to overtrust when AI can refactor a hot path several times in an afternoon. Each change gets a fresh test run. The developer and the agent can both forget to ask when anyone last checked that a wrong answer would fail.

On `szse-orderbook` I deliberately broke the code that remembers which side a held order belongs to. All 150 tests passed. Every held order in the unit tests was a buy.

**Mutation testing makes that second question repeatable.** Introduce one plausible mistake in a temporary copy, run the checks, then keep the mistake as a test of the checks themselves. The useful part comes after the next refactor, when the same mistake can slip through somewhere else.

## 1. Four ways to check a price limit

Suppose a buy order must stay hidden if `price > upper_limit`. Set the limit to 100 ticks. Test 99 and 101 and check both results. That gives this little decision 100% line and branch coverage. Now change `>` to `>=`. Both tests still pass.

- **The inputs can miss the distinction.** Only 100 changes the answer. Both versions agree on every other integer price.
- **The assertion can miss it too.** Add 100 and check only that the order was stored. A hidden order is also stored. Check that its quantity actually appears at the visible bid level.

| Check | What you learn | What can slip through | Main cost |
| --- | --- | --- | --- |
| Unit tests | Whether a chosen input produces the specified result | Missing cases or weak assertions | Writing cases, cheap reruns |
| Code coverage | Which lines and branch outcomes ran | An executed branch can return the wrong result | Instrumentation and a separate run |
| Differential fuzzing | Where two versions disagree on generated sequences | States the generator skips, bugs both versions share | Build both once, replay many inputs |
| Mutation testing | Which deliberate faults the checks detect | Faults outside the chosen set | Rebuilds, reruns and investigating survivors |

**For a behavior-preserving optimization, differential fuzzing gives me the most evidence per build.** The old version (`v0`) is a ready-made oracle for what should stay the same. Feed both binaries the same messages and compare observable state after each step. A new seed costs another run, with no new compilation.

Consider a six-message sequence. Add a bid at 100, add another at 98, submit a larger sell at 99, fill it against the entire bid at 100, cancel the bid at 98, then cancel the rest of the sell. A stale order index might first become visible on that last cancel. With a per-step comparison, you can save the shortest failing prefix and turn it into a regression test.

Two limits matter. If the generator never produces the partial fill, more seeds may do nothing. If `v0` already mishandles the cancel and both versions agree, you need an independent rule, such as “canceling the remaining quantity removes the order.”

## 2. What actually detects a defect

**A mutation is a controlled fault. It supplies no expected answer.** Change the comparison to `>=` and something else still has to report that the bid at 100 disappeared.

- **Unit tests and differential fuzzing check behavior.** An explicit assertion can catch a mistake shared with `v0`. Comparing versions can expose a sequence nobody thought to write down.
- **A final-state hash checks the path that was timed.** Stop the timer, hash the resulting price levels and compare with the checked replay. This keeps the scan out of the measurement. A transient error can disappear before the end, so keep the intermediate checks too.
- **Sanitizers check execution.** Even matching books can hide an invalid memory access. Pick the build for the risk.
  - ASan detects memory errors such as an out-of-bounds access.
  - UBSan detects selected forms of undefined behavior such as signed overflow.
  - TSan detects data races in concurrent runs.

Mutation testing audits whichever checks you actually run on the altered copy. Here the two mutation runs exercise unit tests and replay, with fuzzing first in the replay run. Sanitizers run separately. A mutation result says nothing about a sanitizer build that never ran that mutant.

## 3. Keeping the tests current through a refactor

**Start with a passing, unmodified build.** Otherwise a pre-existing failure can make a useless test look effective. Copy the headers, apply one named `sed` edit and rerun the selected checks. Each such copy is a mutant.

<div class="dc-loop">
<style>
.dc-loop{--dc-ink:#183047;--dc-line:#576e85;--dc-box:#f3f6fa;--dc-ok:#dbf5ec;--dc-rule:#ffefd6;--dc-test:#e5ecff;max-width:590px;margin:1.6em auto}
:root:is([data-theme="dark"], [data-theme="black"]) .dc-loop{--dc-ink:#eef5ff;--dc-line:#a2b5ca;--dc-box:#202e40;--dc-ok:#12463e;--dc-rule:#523917;--dc-test:#283b68}
.dc-loop svg{display:block;width:100%;height:auto}
.dc-loop rect{fill:var(--dc-box);stroke:var(--dc-line)}
.dc-loop .audit rect{fill:var(--dc-ok)}
.dc-loop .broken rect{fill:var(--dc-rule)}
.dc-loop .missed rect{fill:var(--dc-test)}
.dc-loop text{fill:var(--dc-ink);font:600 20px system-ui,sans-serif;text-anchor:middle}
.dc-loop text.note{font-size:18px;font-weight:450}
</style>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 580 504" role="img" aria-label="How mutation results feed back into the next change">
<title>How mutation results feed back into the next change</title>
<path d="M270 62V85 M270 170V193 M270 250V271H134V285 M270 271H406V285 M134 376V397H406V376 M270 397V411 M473 454H558V37H431" stroke="var(--dc-line)" stroke-width="2.5" fill="none" stroke-linejoin="round"/>
<path d="M264 82h12l-6 10z M264 190h12l-6 10z M128 282h12l-6 10z M400 282h12l-6 10z M264 408h12l-6 10z M434 31v12l-10-6z" fill="var(--dc-line)"/>
<g class="base"><rect x="116" y="12" width="308" height="50" rx="12"/><text x="270" y="44">Code change or refactor</text></g>
<g class="base"><rect x="38" y="92" width="464" height="78" rx="12"/><text x="270" y="124">Unit tests · Coverage · Differential fuzzing</text><text class="note" x="270" y="152">Post-timer hash · Sanitizers</text></g>
<g class="audit"><rect x="116" y="200" width="308" height="50" rx="12"/><text x="270" y="232">Mutation audit</text></g>
<g class="broken"><rect x="8" y="292" width="252" height="84" rx="12"/><text x="134" y="327">BROKEN</text><text class="note" x="134" y="355">Migrate the rule</text></g>
<g class="missed"><rect x="280" y="292" width="252" height="84" rx="12"/><text x="406" y="327">MISSED</text><text class="note" x="406" y="355">Add a unit or fuzz case</text></g>
<g class="audit"><rect x="67" y="418" width="406" height="72" rx="12"/><text x="270" y="447">Recheck the stronger suite</text><text class="note" x="270" y="475">Clean passes · Fault detected</text></g>
</svg>
</div>

A refactor can break the audit in two different ways. The distinction determines what to edit next.

1. **`BROKEN` means the experiment failed.**
   - A renamed field can leave the substitution matching nothing. A changed type can make the edited copy fail to compile. Inspect the diff and move the rule to the equivalent operation.
   - **An agent may never silently delete a broken rule.** If the operation really disappeared, record what removed it and why the fault no longer applies.
2. **`MISSED` means the checks passed on the altered copy.**
   - First find a valid input that distinguishes the two versions. An edit that changes no observable behavior is an equivalent mutant. Replace it with a meaningful fault and document why.
   - For a real difference, add a focused assertion or change the generator to reach the missing state. Rerun both copies. The clean one must pass and the mutant must fail for the expected reason.

The rule names describe mistakes worth repeating. When a new fast path skips a scan after a cancel, add a rule that skips it even when the best price moved. If the scan moves into a helper, follow it there. This preserves the question “would we notice a stranded order?” across several implementations.

General tools such as [Mull](https://mull.readthedocs.io/en/latest/HowMullWorks.html) for LLVM bitcode and [PIT](https://pitest.org/quickstart/mutators/) for JVM bytecode can generate thousands of candidates across a large project. Reviewing every survivor can be expensive. A short list of behavioral edits keeps the review focused, at the cost of maintaining the list by hand.

## 4. Four gaps in the order book tests

On the second `szse-orderbook` optimization line, the list grew from **30 to 131 behavioral mutants** and the unit suite from **148 to 175 tests**. These four findings concerned the checks themselves. The version numbers below identify accepted changes, and H numbers identify the optimization experiments.

1. **v12 / H19 uncovered a generator that never released a hidden order.**
   - A price cage temporarily hides orders outside an allowed range. When the reference price moves, an order can become eligible again. The first full replay run missed three mutants. Investigating the cage checks exposed an older problem in `fuzz_builder`.
   - The random opening auction left the best bid above the best ask for the rest of the session. Across every seed examined, the number of hidden orders released in that random scenario was **zero**. The test could run thousands of messages without ever checking a successful release.
   - Half the seeds now skip the auction. After each continuous-trading message, the test tries another release on a copy of the cage. If that succeeds, the original left an eligible order hidden. The preceding version, v11, passed this check too.
2. **v3 / H4 exposed a missing sell-side case.**
   - `hold_side_lost` dropped the side when saving a crossing order. The default side happened to be buy, so all 150 unit tests passed.
   - `HeldSellRestsOnTheSellSide` starts with a bid for 40 at 1000. A sell for 100 at 999 crosses it. After 40 trade, the test checks all three fields of the resting order. It must be a **sell at 999 for 60**.
3. **v4 / H5 exposed different gaps in the two runs.**
   - Of 11 new price-cage mutants, the unit tests missed eight. Sell-side behavior and exact boundaries were missing. Three new `PriceCageTest` cases cover inclusive edges, the opposite quote as a stopping point and release with the cage disabled.
   - The replay run missed two of the 11. The fuzzer never hid an order with the cage disabled. Varying an `enabled` flag made that combination reachable.
4. **H8 exposed a pool that was never full in tests.**
   - `pool_never_full` bypassed the capacity check. No test tried to allocate one more slot after the last one was taken.
   - `FullPoolThrowsAndLeavesTheBookAlone` fills three slots. A fourth order must throw `std::length_error` and leave the original three orders intact. After one cancellation the fourth order must succeed. The fuzzer gained `check_full_pool` as well.

At v12 both runs independently detected all 131 mutants. The more useful number for the next change was **17**. That many of the 108 existing rules had gone stale in H19 alone. All 17 were migrated and 23 new rules were added.

## 5. When to pay for a full mutation run

In this setup each edited C++ header forces a fresh build of the affected test program. Repeating that for 131 mutants on every small edit would make quick feedback impractical. I schedule the work around what changed.

- **At the start of an optimization line**, run the full set against the baseline. Record any existing misses before changing production code.
- **On ordinary edits**, first apply every rule to a scratch copy and check that it changes the intended code. This cheap pass needs no compiler. Then build and run the mutants for the affected modules, including callers of a changed shared helper.
- **Before merging**, rerun the full set on the exact candidate, through both unit tests and replay. Resolve each broken rule and unexplained survivor.

**Review coverage of new code alongside the mutation list.** A newly added fast path can have zero rules aimed at it while every old mutant is caught. If the path never ran, add an input. If it ran, identify a plausible wrong result and add a mutation that would produce it.

## 6. What a passing run establishes

- **Unit tests** pin down the rules that must hold even if the old implementation is wrong.
- **Coverage and differential fuzzing** show which paths ran and where the versions disagree on the sequences exercised.
- **Post-timer hashes and sanitizers** check the measured result and selected execution errors independently.
- **Mutation testing** records which deliberate mistakes these checks can detect. Keep that evidence current by migrating the rules and rerunning the failing examples after each relevant change.
