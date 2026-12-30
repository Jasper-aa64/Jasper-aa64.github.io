---
title: "PerfHone & Thesis Track: Overall Progress"
date: 2026-12-30
slug: "track-perfhone"
description: "PerfHone 0.1 passed its first order book field test. All five helpers worked and all 444 processes passed final-state checks. Next comes a comparison of beam search and a single chain."
weight: 1
toc: true
---

Does a speedup survive a rebuild? I’m building a general-purpose performance optimization skill that gives projects a common way to locate bottlenecks, check correctness and decide which changes to keep based on independent measurements. The workflow and experiment records form the basis of my thesis.

## Milestones {#milestones}

{{< track-timeline "perfhone" >}}

## How to compare search strategies

Choose low-latency C++ tasks with several promising paths left. Give beam search and a single chain equal budgets, then independently remeasure the final correct versions to see how much extra speed comes from keeping more candidates.

## Articles and repositories

- [Architecture and workflow](/projects/opt-skill-architecture/)
- [Workflow evolution](/projects/opt-skill-evolution/)
- [Statistical modeling and experimental design for the promotion gate](/projects/promotion-gate-modeling/)
- [Keeping test suites sharp with mutation testing](/posts/ai-native-dynamic-correctness/)
- [B16 instruction fetch and code layout](/ref/bottlenecks/#code-layout-frontend)
- [performance-optimization-skill](https://github.com/Jasper-aa64/performance-optimization-skill) contains the workflow and check scripts.
- [promotion-gate-audit](https://github.com/Jasper-aa64/promotion-gate-audit) contains the data used to audit the acceptance rules.
