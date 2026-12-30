---
title: "Paper Exploration Track: Overall Progress"
date: 2026-12-30
slug: "track-paper"
description: "All three active Phase 2 candidates (D3, D2, D1) finished fast falsification probes and were stopped or paused; D4 remains deferred. Next decision: revisit the Wave 5 empirical backup or open a new candidate pool."
weight: 3
toc: true
---

I’m looking for a new question worth taking to a top systems, programming languages or software engineering venue. I check prior work and try to disprove the key assumption with a small experiment before spending months on a full implementation.

## Milestones {#milestones}

{{< track-timeline "paper" >}}

## Phase 2 research decisions {#directions}

**All three active Phase 2 directions (D3, D2, D1) have completed fast falsification probes and are stopped or paused; D4 remains deferred.** Next step is open: either revisit the Wave 5 empirical backup or scout a fresh candidate pool.

| Direction and target venues | Closest prior work | Decision and evidence |
|---|---|---|
| D1 · C++ type-property propagation<br>PLDI / OOPSLA / ICSE / FSE | Baráth and Porkoláb (2015), abicheck, clang-tidy, CopySanitizer RFC, Perspect | **Paused.** Screened 58 verified commits (30 relevant patches) with 0 full multi-layer counterfactual real cases; controlled tests hit all 4 classes, where simple single-edit revert already solved 8/9. |
| D3 · Same-state performance reversals<br>ASPLOS / EuroSys / ICSE / FSE | PerfSyn synthesized two-way differences. Geriatrix showed ranking reversals after aging. | **Stopped.** Across 2,340 blocks, none of four candidates passed the sign reversal, undo and restore checks. |
| D2 · Joint copying from shared buffers<br>ASPLOS / EuroSys / OSDI | Arrow #12184 and #12888, Polars #31605, DataFusion #25800, Copier | **Stopped.** The offline optimum saved less than 10% over online TailPaced in all 64 cases. Selecting long-lived references remains useful in practice. |
| D4 · Stalled delivery in lock-free queues<br>ASPLOS / EuroSys / OOPSLA | *Ode to a Vyukov Queue* (2017), Lincheck, Fray | **Deferred.** Revisit if a real contract violation escapes existing progress classifications. |

## Phase 1 archived (Waves 1–5) {#archive}

| Direction | Decision | Evidence |
|---|---|---|
| An agent optimization loop or another validation of PerfHone rules | Dropped | The review covered 35 papers from 2024–2026. PerfAgent, KernelPro and Agent-CoEvo already cover key steps in the loop. Rechecking engineering rules alone adds no new question. |
| I. Cross-build sequential lower bounds and shared parent builds | NO-GO | The review covered 52 prior-art checks and related claims. The leading cost term reduces to existing theory. In the worked example estimating the mean gain of two changes, sharing the parent costs more than rebuilding independently at n ≥ 2 measurements per change. |
| II. Maintaining fault-revealing test sequences (witnesses) across refactors | PIVOT | Wave 5 compared equal budgets across four domains. After Holm correction, witness maintenance had 0/40 significant wins over cheap fixed stratification. On synthetic deep chains, it had 0/400 wins once the static generator reused the same key throughout. |

**One empirical question remains as a backup.** Can domain knowledge in the generator change how verification methods rank? Answering that requires blind tests on real defects in independent projects.

## Related research and repositories

- [Statistical modeling and experimental design for the promotion gate](/projects/promotion-gate-modeling/)
- [promotion-gate-audit repository](https://github.com/Jasper-aa64/promotion-gate-audit)
- [PerfHone bibliography (`literature.md`)](https://github.com/Jasper-aa64/performance-optimization-skill/blob/main/references/literature.md)
