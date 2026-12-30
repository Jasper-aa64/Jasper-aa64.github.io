---
title: "优化线：总体进展"
date: 2026-12-30
slug: "track-optimization"
description: "按程序记录 C++ 热路径的实测结果。下一步在已优化的订单簿分支上单独测量构建和代码布局的收益。"
weight: 2
toc: true
---

我把 PerfHone 用在不同的 C++ 程序上。Phase A 固定构建方式，改源码逻辑。Phase B 固定验收过的源码，调整构建方式和代码布局。两阶段分开测，才能看出每一阶段贡献了多少提速。

## 各程序的测量结果

| 程序 | 负载或环境 | 优化前 → 优化后 |
|---|---|---|
| szse-orderbook 核心（Line 1 + 2） | 稀疏回放 000001 | 中位数 40.09 → 10.28 ns/msg |
| szse-orderbook 核心（Line 1 + 2） | 稀疏回放 300750 | 中位数 53.41 → 13.70 ns/msg |
| szse-orderbook M3 行情解码与接入 | 无丢包 000001 | 中位数 41.01 → 14.56 ns/frame |
| szse-orderbook M3 行情解码与接入 | 无丢包 300750 | 中位数 41.53 → 14.86 ns/frame |
| [WonderTrader 热路径](/zh/projects/opt-skill-evolution/) | 物理机 | 431 → 210 ns/tick |
| WonderTrader 热路径 | 虚拟机 | 566 → 361 ns/tick |
| WonderTrader 热路径 | 每笔指令数 | 3,158 → 1,942 条/tick |
| CacheLatency 每笔重算 64 个期权 | CppCon 2026 演讲 | 中位数 510 → 329 ns，P90 1,012 → 550 ns |
| [CacheLatency 双模型盲测](/zh/projects/opt-skill-architecture/#worked-examples) | 同一虚拟机，Claude Opus 5.5 | 每笔耗时中位数下降 66% |
| CacheLatency 双模型盲测 | 同一虚拟机，DeepSeek V4.1 Flash | 每笔耗时中位数下降 63% |
| [行情接收程序](/zh/projects/opt-skill-architecture/#worked-examples) | 逐包回调 | 中位数 120.2 → 93.5 ns，P99 1189.8 → 616 ns |

- **订单簿下一步做 Phase B**。固定已完成源码优化的分支和回放数据，测量构建与代码布局的额外收益。核心按消息计时，M3 按帧计时，两项不能相加。
- **WonderTrader 另有一项正确性修复**。[PR #318](https://github.com/wondertrader/wondertrader/pull/318) 修复前复权订阅被误判为后复权的问题。表中提速来自五组热路径补丁。
- **新程序会逐项加入表中**，每项都附上对应的优化记录。

## 优化记录与参考资料

- [订单簿性能优化](/zh/projects/orderbook-optimization/)
- [订单簿代码结构](/zh/projects/orderbook-structure/)
- [订单簿复盘](/zh/projects/orderbook-retrospective/)
- [CacheLatency 每笔行情重算 64 个期权](/zh/posts/low-latency-cache-case-study/)
- [开源 PR 与验证记录](/zh/projects/open-source/)
- [性能瓶颈卡片](/zh/ref/bottlenecks/)
