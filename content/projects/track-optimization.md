---
title: "Optimization Track: Overall Progress"
date: 2026-12-30
slug: "track-optimization"
description: "Measurements from C++ hot paths across programs. Phase B build and code-layout testing on the tightened order book branch (51e5e20) finished with B0 kept (cross-board PGO regressed 8.28%)."
weight: 2
toc: true
---

I use PerfHone across C++ programs. In Phase A, I change the source logic while keeping the build settings fixed. In Phase B, I keep the accepted source fixed and vary the build settings and code layout. Measuring each phase separately shows how much each contributes.

## Milestones {#milestones}

{{< track-timeline "optimization" >}}

## Results by program

| Program | Workload or environment | Before → after |
|---|---|---|
| szse-orderbook core (Line 1 + 2) | Sparse replay, 000001 | Median 40.09 → 10.28 ns/msg |
| szse-orderbook core (Line 1 + 2) | Sparse replay, 300750 | Median 53.41 → 13.70 ns/msg |
| szse-orderbook M3 feed decoding and ingestion | No packet loss, 000001 | Median 41.01 → 14.56 ns/frame |
| szse-orderbook M3 feed decoding and ingestion | No packet loss, 300750 | Median 41.53 → 14.86 ns/frame |
| [WonderTrader hot path](/projects/opt-skill-evolution/) | Physical host | 431 → 210 ns/tick |
| WonderTrader hot path | VM | 566 → 361 ns/tick |
| WonderTrader hot path | Instruction count | 3,158 → 1,942 instructions/tick |
| CacheLatency, 64 options per tick | CppCon 2026 talk | Median 510 → 329 ns, P90 1,012 → 550 ns |
| [CacheLatency blind test](/projects/opt-skill-architecture/#worked-examples) | Same VM, Claude Opus 5.5 | Median time per tick fell 66% |
| CacheLatency blind test | Same VM, DeepSeek V4.1 Flash | Median time per tick fell 63% |
| [Market data receiver](/projects/opt-skill-architecture/#worked-examples) | Per-packet callback | Median 120.2 → 93.5 ns, P99 1189.8 → 616 ns |

Core timings are per message and M3 timings are per frame, so they cannot be added.

## Write-ups and references

- [Order book performance optimization](/projects/orderbook-optimization/)
- [Order book code structure](/zh/projects/orderbook-structure/) (ZH)
- [Order book retrospective](/zh/projects/orderbook-retrospective/) (ZH)
- [CacheLatency and repricing 64 options per tick](/posts/low-latency-cache-case-study/)
- [Open-source PRs and verification](/projects/open-source/)
- [Performance bottleneck cards](/ref/bottlenecks/)
