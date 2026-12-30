---
title: "Paper Exploration Track: Overall Progress"
date: 2026-12-30
slug: "track-paper"
description: "The first five waves are archived. Four candidates await prior-art checks and small falsification tests, starting with regressions caused by C++ type changes."
weight: 3
toc: true
---

I’m looking for a new question worth taking to a top systems, programming languages or software engineering venue. I check prior work and try to disprove the key assumption with a small experiment before spending months on a full implementation.

## Phase 1 archived (Waves 1–5)

| Direction | Decision | Evidence |
|---|---|---|
| An agent optimization loop or another validation of PerfHone rules | Dropped | The review covered 35 papers from 2024–2026. PerfAgent, KernelPro and Agent-CoEvo already cover key steps in the loop. Rechecking engineering rules alone adds no new question. |
| I. Cross-build sequential lower bounds and shared parent builds | NO-GO | The review covered 52 prior-art checks and related claims. The leading cost term reduces to existing theory. In the worked example estimating the mean gain of two changes, sharing the parent costs more than rebuilding independently at n ≥ 2 measurements per change. |
| II. Maintaining fault-revealing test sequences (witnesses) across refactors | PIVOT | Wave 5 compared equal budgets across four domains. After Holm correction, witness maintenance had 0/40 significant wins over cheap fixed stratification. On synthetic deep chains, it had 0/400 wins once the static generator reused the same key throughout. |

**One empirical question remains as a backup.** Can domain knowledge in the generator change how verification methods rank? Answering that requires blind tests on real defects in independent projects.

## Phase 2 candidates in priority order

Each candidate awaits a prior-art check and a one-week falsification test. I’ll drop a direction if earlier work already solves the same problem. No topic is settled yet.

| Priority and target venues | Problem | One-week test and stopping rule |
|---|---|---|
| 1. C++ type-property propagation and performance regressions<br>PLDI / OOPSLA / ICSE / FSE | A move constructor loses `noexcept`. A distant `vector` may switch to deep copies on growth. Can we trace the slowdown to the edit? | Search three real C++ project histories. Lower priority unless at least three natural regressions have measurable costs and are hard to locate with existing checks. |
| 2. Joint copy-out and early release in shared zero-copy buffers<br>ASPLOS / EuroSys / OSDI | Several tasks each hold a small slice, keeping the entire buffer alive. Which slices are worth copying together? | Compare zero-copy, immediate copying and a density threshold on Arrow slices and asynchronous C++ messages. Stop if even an offline optimum with known release times barely improves on simple policies. |
| 3. Synthesizing operation histories that reverse a patch’s speedup<br>ASPLOS / EuroSys / ICSE / FSE | Can different insertion and deletion histories leave identical keys and values yet turn a speedup into a slowdown? | Test real patches on two hash tables and one tree. Stop if only absolute times change and the direction of the gain never reliably flips. |
| 4. Effective progress vulnerabilities in lock-free queues<br>ASPLOS / EuroSys / OOPSLA | A producer pauses after reserving a slot. Consumers keep getting failures from `try_pop`. Which pauses block delivery of committed messages? | Inject pauses at reservation, write, publication and consumption in four queues. Stop if public API contracts and existing progress classifications predict every outcome. |

## Related research and repositories

- [Statistical modeling and experimental design for the promotion gate](/projects/promotion-gate-modeling/)
- [promotion-gate-audit repository](https://github.com/Jasper-aa64/promotion-gate-audit)
- [PerfHone reference directory](https://github.com/Jasper-aa64/performance-optimization-skill/tree/main/references) (the 0.1 bibliography, `literature.md`, is pending release)

<!-- After the 0.1 release, link to https://github.com/Jasper-aa64/performance-optimization-skill/blob/main/references/literature.md -->
