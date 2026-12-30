---
title: "Paper Exploration Track: Overall Progress"
date: 2026-12-30
slug: "track-paper"
description: "Waves 1–5 are archived. Targeted prior-art checks across 38 verified works finished for all four fresh candidates (none outright killed), re-ranking same-final-state performance sign flips to #1 for immediate falsification probing."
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

## Phase 2: prior-art collision verdicts (38 verified works)

All four candidates passed targeted web prior-art checks with `PARTIAL_OVERLAP` verdicts (strong neighbors exist, none fully covers the narrowed delta). Re-ranked by one-week falsifiability against strong baselines to **#3 → #2 → #1 → #4**; the Stage 1 falsification probe on #3 is now underway (no topic locked yet):

| Re-ranked order and target venues | Closest killer prior art | Defensible delta and one-week kill rule |
|---|---|---|
| 1 (was #3). Same-final-state histories that flip a patch’s speedup sign<br>ASPLOS / EuroSys / ICSE / FSE | PerfSyn (CGO'18) synthesizes two-way diffs; Geriatrix (ATC'18) shows aging rank reversals | Lock identical final logical state and read-only query batch, synthesize sign-flipping history pairs, and run reversible structural interventions. One-week probe on real hash-table/tree patches (**in progress**); stop without ≥2 verified undo/restore witnesses or if simple two-way search matches it. |
| 2 (was #2). Joint copy-out and early release in shared zero-copy buffers<br>ASPLOS / EuroSys / OSDI | Arrow PR #12184 / #12888, Polars #31605, DataFusion #25800, SOSP'25 Copier | With known single-buffer lifetimes, sorting suffixes suffices; value lies in online prediction of long-lived tails across shared consumers. Stop if the offline optimistic upper bound adds <10% byte-time gain over 2× density baselines. |
| 3 (was #1). C++ type-property propagation and performance regressions<br>PLDI / OOPSLA / ICSE / FSE | Baráth & Porkoláb (2015), abicheck (2026), clang-tidy, CopySanitizer RFC, OSDI'23 Perspect | Trait-flip reporting exists; remaining gap is tracing from an unchanged hot instantiation back to a minimal compilable upstream edit set that restores performance. Pause without ≥2 real cross-layer cases. |
| 4 (was #4). Effective progress vulnerabilities in lock-free queues<br>ASPLOS / EuroSys / OOPSLA | 2017 *Ode to a Vyukov Queue* already demonstrates the core stall; CAV'23 Lincheck, OOPSLA'25 Fray | Heaviest overlap; deferred unless a real strong-contract counterexample surfaces that existing progress classifications miss. |

## Related research and repositories

- [Statistical modeling and experimental design for the promotion gate](/projects/promotion-gate-modeling/)
- [promotion-gate-audit repository](https://github.com/Jasper-aa64/promotion-gate-audit)
- [PerfHone bibliography (`literature.md`)](https://github.com/Jasper-aa64/performance-optimization-skill/blob/main/references/literature.md)
