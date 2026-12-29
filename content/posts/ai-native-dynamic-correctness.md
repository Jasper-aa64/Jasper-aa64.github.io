---
title: "Keeping Test Suites Sharp with Mutation Testing"
date: 2026-12-28
slug: "ai-native-dynamic-correctness"
description: "Under frequent AI refactoring, a green test run can silently stop catching bugs. Four cases from szse-orderbook explain what mutation testing actually does and how to cut its maintenance cost."
summary: "Mutation testing does not test business logic directly; it audits whether your tests still catch faults. See how it keeps unit and fuzz suites evolving with code, and how to make it lightweight."
categories: [AI, Workflow]
tags: [ai-native, ai-coding, agent-workflow, testing, mutation-testing, differential-fuzzing]
toc: true
---

An AI agent can refactor the same hot path several times in an afternoon. After every pass, the unit tests and fuzzers run again and stay green.

The real danger is not a failing test—failures get fixed right away—it is **a suite that stays green after it has stopped catching bugs**. On `szse-orderbook`, I deliberately broke the code that stores the side of a held order. All 150 unit tests still passed because every held order in the suite happened to be a buy.

## 1. Why a green test suite silently goes dull

During continuous refactoring, test suites rarely break loudly. They go dull quietly in three ways:

- **Shared blind spots**: When AI writes both the code and the tests, both often share the same default assumptions (only testing buy-side holds, missing exact boundary values, never filling a fixed pool). Asking it to add tests mostly covers paths it already thought of.
- **Weak assertions or bypassed paths**: After adding a fast path, old tests can still pass while checking only that an order ID exists rather than its visible quantity on the book, or the new path can bypass the branch an old test exercised.
- **Biased fuzz generators**: A fuzzer can replay thousands of messages cleanly while a critical state—such as releasing a hidden order from a price cage—triggers **zero times** across every seed.

## 2. What mutation testing actually does

> The essence of mutation testing: it does not verify that production code is correct; it injects a known fault to verify whether the existing test suite can detect it.

Put alongside ordinary checks, the division of labor is straightforward:

- **Ordinary checks catch bugs in production code**: Unit tests pin down business rules, differential fuzzing uses the previous version (`v0`) as an oracle for multi-step state transitions, a post-timer final-state hash verifies the exact timed path, and sanitizers (ASan / UBSan / TSan) catch out-of-bounds memory accesses, undefined behavior, and data races.
- **Coverage only proves code ran, not that faults fail**: A line or branch can show 100% coverage even when the boundary case is missing or the assertion is too weak.
- **Mutation testing audits the checks themselves**: Introduce one deliberate mistake in a temporary copy (a mutant) and rerun the suite. If everything stays green, the suite has a concrete gap.

**In continuous AI refactoring, its real value is turning test maintenance into an executable feedback loop.** When tests are green, neither humans nor agents reliably question whether the checks are still strict enough. Mutation testing adds explicit red lights: verify the unmodified build passes, then inject faults and inspect what slips through.

<div class="dc-loop">
<style>
.dc-loop{--dc-ink:#183047;--dc-line:#576e85;--dc-box:#f3f6fa;--dc-ok:#dbf5ec;--dc-rule:#ffefd6;--dc-test:#e5ecff;max-width:400px;margin:1.3em auto}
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

A refactor produces two distinct signals, and each tells you exactly what to fix next:

1. **`BROKEN` (rule failed to match or compile)**: The refactor moved or reshaped the original code, so the fault injection did not run.
   - Inspect the diff and migrate the rule to the equivalent operation so the old safeguard stays intact.
   - **Never let an agent silently delete a broken rule to pass the check.** Delete it only when the underlying behavior is genuinely gone, and record why the fault no longer applies.
2. **`MISSED` (the suite stayed green on the faulty copy)**: Existing checks failed to catch the injected fault.
   - First check whether any valid input can distinguish the two versions; if not, it is an equivalent mutant—document why and replace it with a behavior-changing edit.
   - For a real behavioral difference, add a focused assertion or fix the fuzz generator, then re-verify: **unmodified passes, mutant fails**.

Keep in mind that mutation testing audits only the checks actually run against the altered copy. In this project, unit tests and replay (including fuzzing) run on mutants, while sanitizers run separately—so mutation results say nothing about sanitizer coverage.

## 3. One price limit, four distinct checks

Suppose a buy order stays hidden when `price > upper_limit` (100 ticks), and the tests only check 99 and 101. Line and branch coverage are already 100%. Change `>` to `>=`, and both tests still pass:

- **The inputs miss the boundary**: Only `price == 100` changes the outcome; 99 and 101 look identical.
- **Weak assertions miss it too**: Adding a bid at 100 and checking only that the order ID exists (a hidden order exists too) still passes; the test must verify visible bid quantity at level 100.

| Check | What it verifies | What can still slip through | Main cost |
| --- | --- | --- | --- |
| Unit tests | Chosen inputs match specified business rules | Unwritten scenarios, weak assertions | Writing cases; reruns are cheap |
| Code coverage | Which lines and branches executed | Executed branches with wrong results or loose assertions | Instrumentation + separate run |
| Differential fuzzing | First step where old and new versions diverge on random sequences | Unreachable generator states, bugs shared by both versions | One build; replaying many seeds is cheap |
| Mutation testing | Whether existing checks catch a deliberate fault | Logic without targeted mutants | Rebuilds, reruns, triaging survivors |

**For behavior-preserving optimization, differential fuzzing offers the highest return per build.** The original version (`v0`) acts as a ready-made behavioral baseline: feed identical random sequences to both binaries and compare book state after every message. It catches multi-step state bugs (such as stale indices after partial fills and cancellations) in seconds, and new seeds need no recompilation.

Historical diffing checks whether behavior stayed the same; an independent reference model checks whether the implementation matches the specification. That leaves differential fuzzing with two clear limits:

- **It cannot catch bugs already present in `v0`**: When both versions are equally wrong, differential checks stay green—independent unit assertions must pin down the specification.
- **It cannot test states the generator never creates**: If the generator is biased, running ten times more seeds still leaves the blind spot untouched.

## 4. Four test gaps uncovered on the order book

On the second `szse-orderbook` optimization line, the behavioral mutant list grew from **30 to 131** and unit tests grew from **148 to 175**. Each finding below exposed a blind spot in the tests themselves rather than a new production regression (`v` denotes a landed version, `H` an experiment):

1. **v12 / H19: Zero hidden-order releases ever happened in the fuzzer**
   - **Injected fault**: Three mutants breaking price-cage hidden-order release.
   - **Why everything stayed green**: Replay passed all three; digging into `fuzz_builder` revealed that random opening auctions left the book crossed until close, so actual cage releases across every seed were **zero**.
   - **Safeguard added**: Half the seeds now skip the opening auction, and after every continuous-trading message a copied cage attempts an extra release to catch missed releases.
2. **v3 / H4: 150 unit tests had never held a sell order**
   - **Injected fault**: `hold_side_lost` dropped the side when storing a crossing order.
   - **Why everything stayed green**: The default side happened to be buy, and every held order in the 150 unit tests was a buy.
   - **Safeguard added**: `HeldSellRestsOnTheSellSide` (bid 40 at 1000, sell 100 at 999, fill 40, then assert the resting order is **sell, price 999, qty 60**).
3. **v4 / H5: Unit tests missed boundaries; replay missed a state toggle**
   - **Injected fault**: 11 new price-cage mutants.
   - **Why everything stayed green**: Unit tests missed 8 (sell side and exact inclusive edges); replay missed 2 (the fuzzer never hid orders while the cage was disabled).
   - **Safeguard added**: Three `PriceCageTest` cases for inclusive edges, opposite-quote stops, and disabled-cage release; an `enabled` toggle in the fuzzer.
4. **H8: No test had ever filled the order pool**
   - **Injected fault**: `pool_never_full` bypassed the capacity check.
   - **Why everything stayed green**: Neither unit tests nor the fuzzer ever allocated past pool capacity.
   - **Safeguard added**: `FullPoolThrowsAndLeavesTheBookAlone` (fill 3 slots, verify the 4th throws `std::length_error` without mutating the 3 orders, cancel one, then verify the 4th succeeds) plus `check_full_pool` in the fuzzer.

By v12, both unit tests and replay independently caught all 131 mutants. The sharper warning was **17**: H19 alone broke 17 of the 108 existing rules, all of which had to be migrated alongside 23 new rules.

## 5. Cutting the cost: making mutation testing practical

Maintaining 131 static `sed` rules has two real costs: editing a C++ header forces a rebuild per mutant, and every major refactor leaves broken rules to migrate. (General tools like [Mull](https://mull.readthedocs.io/en/latest/HowMullWorks.html) and [PIT](https://pitest.org/quickstart/mutators/) remove hand-written rules, but generate thousands of survivors that are just as expensive to triage.)

Instead of copying a 131-rule static list everywhere, **push high-frequency verification into cheaper checks, keep a small permanent set of critical behavioral mutants, and run incremental mutations on the current change**:

1. **Prevent zero-trigger blind spots at near-zero cost with event-hit thresholds**
   - Assert at the end of fixed-seed fuzz and integration runs that key states actually occurred (e.g., `cage_release_count > 0`, `held_sell_count > 0`, `pool_full_reject_count > 0`), paired with state assertions (a hit proves the path ran, not that assertions are strict).
   - With zero extra builds, this catches silent generator blind spots like v12 / H19 on targeted scenarios.
2. **Run cheap checks often, and distinguish a historical baseline from a reference model**
   - Run unit tests, new-code branch coverage (so new fast paths cannot go unexecuted), differential fuzzing, and post-timer hashes on routine edits, with risk-based sanitizers.
   - **`v0` differential fuzzing is free only for behavior-preserving optimization**; for new features without a prior version, a small, naive independent reference model is still well worth writing whenever the core rules fit in dozens of clear lines—only duplicating complex production logic should be avoided in favor of invariants and sharp boundary tests.
3. **Shrink mutation testing to a tiny anchor set plus ephemeral diff mutations**
   - **Tiny core anchors (sized by risk)**: Keep a small permanent set of critical **fault semantics** (side symmetry, cage boundaries/release, priority rules, full-pool rejection). Their injection rules still require migration after refactors, but the small count keeps maintenance bounded while catching silent test decay across rounds.
   - **Pre-merge ephemeral diff mutations**: On `git diff` hunks touching core conditions, run 5–10 targeted boundary mutations (preferring mechanical operator/condition flips over letting the coding agent pick only faults it already imagined), triage survivors into uncovered/weak-assertion/equivalent cases, and discard the temporary rules afterward.

Green tests are only the floor; repeatedly proving at low cost that deliberate faults actually turn red is what keeps a test suite evolving alongside the code.
