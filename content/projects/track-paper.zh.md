---
title: "Paper 探索线：总体进展"
date: 2026-12-30
slug: "track-paper"
description: "第二阶段三个主推方向（D3、D2、D1）均已完成快速实证排雷并停止立项，D4 暂缓。下一步决定是否启用 Wave 5 实证备选或重开高壁垒新题池。"
weight: 3
toc: true
---

我想在系统、编程语言和软件工程领域找到值得投顶会的新问题。先查已有工作，再用小实验找反例。只有关键假设经得起检验，才投入几个月做完整实现。

## 里程碑 {#milestones}

{{< track-timeline "paper" >}}

## 第二阶段的四个方向 {#directions}

**第二阶段三个主推方向（D3、D2、D1）均已在一周级快测中完成排雷，均暂停独立立项，D4 暂缓。** 下一步待定：可评估重启 Wave 5 实证备选，或开辟下一批新候选方向。

| 方向与目标会议 | 最接近的已有工作 | 决定与依据 |
|---|---|---|
| D1 · C++ 类型属性传播<br>PLDI / OOPSLA / ICSE / FSE | Baráth 与 Porkoláb（2015）、abicheck、clang-tidy、CopySanitizer RFC、Perspect | **暂停**。核验 58 条真实提交筛出 30 个补丁，但满足完整跨层反事实验证的为 0 个；受控实验复现 4 类退化，简单逐项回退已命中 8/9。 |
| D3 · 同终态性能翻转<br>ASPLOS / EuroSys / ICSE / FSE | PerfSyn 已合成双向差异，Geriatrix 已展示老化导致的排名反转。 | **停止**。2,340 个区组中，四个候选都没通过反号、撤销和恢复检验。 |
| D2 · 共享缓冲区联合复制<br>ASPLOS / EuroSys / OSDI | Arrow #12184、#12888、Polars #31605、DataFusion #25800、Copier | **停止**。64 组实测中，离线最优相对在线 TailPaced 的额外收益均低于 10%。保留按尾部选择引用的工程经验。 |
| D4 · 无锁队列交付停滞<br>ASPLOS / EuroSys / OOPSLA | 2017 年的 *Ode to a Vyukov Queue*、Lincheck、Fray | **暂缓**。找到现有进度分类无法解释、且违反队列契约的真实反例时再重启。 |

## 第一阶段已归档（Wave 1–5） {#archive}

| 方向 | 决定 | 依据 |
|---|---|---|
| 只做 Agent 优化循环，或重验 PerfHone 规则 | 停止 | 查阅了 2024–2026 年的 35 篇论文。PerfAgent、KernelPro 和 Agent-CoEvo 等已有工作覆盖了循环中的关键步骤。重复验证工程规则也不足以提出新问题。 |
| I. 跨构建序贯下界与共享父构建 | NO-GO | 审查了 52 项先行工作与相关命题。成本下界的首项可归约到已有理论。在估计两项改动平均收益的算例里，每项测量 n ≥ 2 次时，共享父构建比独立重建更贵。 |
| II. 跨重构维护能检出错误的测试序列（见证） | PIVOT | Wave 5 在四个领域按相同预算比较。经 Holm 校正，见证维护对低成本固定分层的显著胜场为 0/40。在构造的深操作链上，让静态生成器连续使用同一个键后，显著胜场为 0/400。 |

**只保留一个实证备选**。生成器掌握的业务约束会不会改变验证方法的排名？还需要在独立项目的真实缺陷上盲测。

## 相关研究与仓库

- [性能门禁的统计建模与实验设计](/zh/projects/promotion-gate-modeling/)
- [promotion-gate-audit 审计仓库](https://github.com/Jasper-aa64/promotion-gate-audit)
- [PerfHone 文献索引（literature.md）](https://github.com/Jasper-aa64/performance-optimization-skill/blob/main/references/literature.md)
