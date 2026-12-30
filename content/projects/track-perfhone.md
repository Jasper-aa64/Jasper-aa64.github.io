---
title: "PerfHone & Thesis Track: Overall Progress"
date: 2026-12-30
slug: "track-perfhone"
description: "Universal PerfHone 0.1 is released (2cedea6). Next come live runs to verify that generalizing the skill does not weaken results on low-latency C++ tasks, plus focused checks on code layout and branching search."
weight: 1
toc: true
---

Does a speedup survive a rebuild? I’m building a general-purpose performance optimization skill that gives projects a common way to locate bottlenecks, check correctness and decide which changes to keep based on independent measurements. The workflow and experiment records form the basis of my thesis.

## From PerfHone 0.0 to Universal PerfHone 0.1

| Component | Released milestone (`2cedea6`) |
|---|---|
| Workflow | Universal PerfHone 0.1 is live. `SKILL.md` has 284 lines. |
| Rule checks | `scripts/decision_check.py` provides 10 helpers that use only the Python standard library. |
| Unit tests | 53/53 passed across three scripts. |
| References | 29 entries, including the BOLT and Propeller papers. |
| Bottleneck cards | The new B16 card explains how to tell when code layout limits instruction fetch. |

## Live validation and focused experiments

PerfHone 0.1 is now published in the skill repository. The next step is running live optimizations with 0.1 to confirm that **making the workflow general-purpose does not dilute performance gains on low-latency C++ tasks**, while keeping experiments small and focused on open questions:

- **How much can Phase B add?** Hold the optimized source and workload fixed. Compare builds and code layouts, then independently retest the most promising one.
- **Does keeping several candidates help?** Pick tasks with several promising paths left. Give beam search and a single chain equal budgets. Remeasure the gains of the final correct versions.

## Articles and repositories

- [Architecture and workflow](/projects/opt-skill-architecture/)
- [Workflow evolution](/projects/opt-skill-evolution/)
- [Statistical modeling and experimental design for the promotion gate](/projects/promotion-gate-modeling/)
- [Keeping test suites sharp with mutation testing](/posts/ai-native-dynamic-correctness/)
- [B16 instruction fetch and code layout](/ref/bottlenecks/#code-layout-frontend)
- [performance-optimization-skill](https://github.com/Jasper-aa64/performance-optimization-skill) contains the workflow and check scripts.
- [promotion-gate-audit](https://github.com/Jasper-aa64/promotion-gate-audit) contains the data used to audit the acceptance rules.
