---
title: "PerfHone + 毕设线：总体进展"
date: 2026-12-30
slug: "track-perfhone"
description: "PerfHone 0.1 首次用于订单簿 Phase B，5 个接口全部跑通，444 个进程的终态校验全部通过。下一步比较多分支搜索和单链优化。"
weight: 1
toc: true
---

一次跑得更快，换个构建还能复现吗？我在做一套通用性能优化 Skill，让不同项目都能按同一套规则定位瓶颈、检查结果是否正确，再用独立复测决定是否保留改动。这套流程和实验记录也是毕设的基础。

## 里程碑 {#milestones}

{{< track-timeline "perfhone" >}}

## 下一步怎样比较搜索策略

选择仍有多条优化路径的低延迟 C++ 任务，给多分支搜索（Beam）和单链优化相同的预算。分别选出通过正确性检查的最终版本，再独立复测，比较多保留几个候选能带来多少额外提速。

## 文章与仓库

- [架构与工作流](/zh/projects/opt-skill-architecture/)
- [流程演进](/zh/projects/opt-skill-evolution/)
- [性能门禁的统计建模与实验设计](/zh/projects/promotion-gate-modeling/)
- [用变异测试动态维护测试套件](/zh/posts/ai-native-dynamic-correctness/)
- [B16 前端取指与代码布局](/zh/ref/bottlenecks/#code-layout-frontend)
- [performance-optimization-skill](https://github.com/Jasper-aa64/performance-optimization-skill) 提供流程和检查脚本。
- [promotion-gate-audit](https://github.com/Jasper-aa64/promotion-gate-audit) 保存验收规则的审计数据。
