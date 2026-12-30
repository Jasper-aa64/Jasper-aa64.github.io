---
title: "PerfHone + 毕设线：总体进展"
date: 2026-12-30
slug: "track-perfhone"
description: "通用版 PerfHone 0.1 已正式发布（2cedea6）。下一步用 0.1 跑实战，验证通用化后在原低延迟 C++ 任务上效果不打折扣，并评估 Phase B 布局与多分支搜索收益。"
weight: 1
toc: true
---

一次跑得更快，换个构建还能复现吗？我在做一套通用性能优化 Skill，让不同项目都能按同一套规则定位瓶颈、检查结果是否正确，再用独立复测决定是否保留改动。这套流程和实验记录也是毕设的基础。

## 从 PerfHone 0.0 到通用版 0.1

| 项目 | 已发布状态（`2cedea6`） |
|---|---|
| 通用流程 | Universal PerfHone 0.1 已推送上线，`SKILL.md` 共 284 行。 |
| 规则检查 | `scripts/decision_check.py` 提供 10 个只依赖 Python 标准库的规则函数。 |
| 单元测试 | 三个脚本合计通过 53/53 项。 |
| 参考资料 | 共 29 项，含 BOLT 和 Propeller 论文。 |
| 瓶颈卡片 | 新增 B16，介绍如何判断取指瓶颈与代码布局的关系。 |

## 0.1 实战验证与可选实验

PerfHone 0.1 已发布到 Skill 仓库。接下来用新版流程跑实战，重点确认**改通用后在原有低延迟 C++ 任务上的优化效果不打折扣**，并只对结果尚不确定的问题做小规模实验：

- **Phase B 实战首测已完成（订单簿 `51e5e20`）**：直接导入 `decision_check.py` 跑完 444 个计时与验证进程，5 个核心接口全部正常跑通、终态哈希 444/444 全过；实战揪出 1 处小体验瑕疵（`summarize_attempts` 尚缺给成功记录用的 `failure_scope` 空值选项，后续小版本补齐）。
- **多留几个候选有用吗？** 选仍有多条优化路径的未压干 C++ 任务。给多分支搜索（Beam）和单链相同预算，比较最终正确版本的复测收益，同时验证通用化后在原有低延迟 C++ 任务上效果不打折扣。

## 文章与仓库

- [架构与工作流](/zh/projects/opt-skill-architecture/)
- [流程演进](/zh/projects/opt-skill-evolution/)
- [性能门禁的统计建模与实验设计](/zh/projects/promotion-gate-modeling/)
- [用变异测试动态维护测试套件](/zh/posts/ai-native-dynamic-correctness/)
- [B16 前端取指与代码布局](/zh/ref/bottlenecks/#code-layout-frontend)
- [performance-optimization-skill](https://github.com/Jasper-aa64/performance-optimization-skill) 提供流程和检查脚本。
- [promotion-gate-audit](https://github.com/Jasper-aa64/promotion-gate-audit) 保存验收规则的审计数据。
