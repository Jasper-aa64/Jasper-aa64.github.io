---
title: "Paper 探索线：总体进展"
date: 2026-12-30
slug: "track-paper"
description: "前五轮探索已归档；四个新候选方向已完成 38 项一手文献撞车查重（均无直接撞死），重排后优先启动“同终态性能翻转”一周反证探针。"
weight: 3
toc: true
---

我想在系统、编程语言和软件工程领域找到值得投顶会的新问题。先查已有工作，再用小实验找反例。只有关键假设经得起检验，才投入几个月做完整实现。

## 第一阶段已归档（Wave 1–5）

| 方向 | 决定 | 依据 |
|---|---|---|
| 只做 Agent 优化循环，或重验 PerfHone 规则 | 停止 | 查阅了 2024–2026 年的 35 篇论文。PerfAgent、KernelPro 和 Agent-CoEvo 等已有工作覆盖了循环中的关键步骤。重复验证工程规则也不足以提出新问题。 |
| I. 跨构建序贯下界与共享父构建 | NO-GO | 审查了 52 项先行工作与相关命题。成本下界的首项可归约到已有理论。在估计两项改动平均收益的算例里，每项测量 n ≥ 2 次时，共享父构建比独立重建更贵。 |
| II. 跨重构维护能检出错误的测试序列（见证） | PIVOT | Wave 5 在四个领域按相同预算比较。经 Holm 校正，见证维护对低成本固定分层的显著胜场为 0/40。在构造的深操作链上，让静态生成器连续使用同一个键后，显著胜场为 0/400。 |

**只保留一个实证备选**。生成器掌握的业务约束会不会改变验证方法的排名？还需要在独立项目的真实缺陷上盲测。

## 第二阶段：四个新方向撞车查重结论（已完成，共 38 项核验近邻）

四个方向均完成针对性联网查重，判定均为 `PARTIAL_OVERLAP`（各有直接近邻但均未覆盖完整收窄切口）。综合“一周内能否与最强简单基线分开”和本机可验证性，顺序已重排为 **#3 → #2 → #1 → #4**，当前正按新序推进第 1 顺位的一周反证探针（尚未定题）：

| 查重后顺序与目标会议 | 最危险近邻工作 | 剩余可主张切口与一周证伪门槛 |
|---|---|---|
| 1（原 #3）. 合成逻辑终态相同、补丁收益反号的操作历史<br>ASPLOS / EuroSys / ICSE / FSE | PerfSyn（CGO'18）已合成双向差异；Geriatrix（ATC'18）已展示老化反转排名 | 锁定完全同一逻辑终态与只读查询，自动合成反号历史对并做可逆结构干预验证。一周内在真实哈希表/树补丁上跑探针（**进行中**），找不到 ≥2 例通过撤销/恢复检验的见证或打不过简单双向搜索即停。 |
| 2（原 #2）. 共享零拷贝缓冲区的联合复制与提前释放<br>ASPLOS / EuroSys / OSDI | Arrow PR #12184 / #12888、Polars #31605、DataFusion #25800、SOSP'25 Copier | 单块寿命已知时排序枚举后缀即可，剩余价值在于跨持有者在线预测长寿尾部。一周内测离线乐观上界，相对 2× 密度基线字节时间收益不足 10% 即停。 |
| 3（原 #1）. C++ 类型属性传播引起的性能退化<br>PLDI / OOPSLA / ICSE / FSE | Baráth & Porkoláb（2015）、abicheck（2026）、clang-tidy、CopySanitizer RFC、OSDI'23 Perspect | 仅报 trait 翻转已有先例；剩余切口是从未改热点实际分派反查并验证恢复性能的最小上游编辑集。找不到 ≥2 例跨两层依赖真实案例即暂停。 |
| 4（原 #4）. 无锁队列的有效进度分析<br>ASPLOS / EuroSys / OOPSLA | 2017 年 *Ode to a Vyukov Queue* 已完整演示核心现象；CAV'23 Lincheck、OOPSLA'25 Fray | 重叠最重，暂缓；仅当发现现有契约与进度分类解释不了的真实强契约反例时再重启。 |

## 相关研究与仓库

- [性能门禁的统计建模与实验设计](/zh/projects/promotion-gate-modeling/)
- [promotion-gate-audit 审计仓库](https://github.com/Jasper-aa64/promotion-gate-audit)
- [PerfHone 文献索引（literature.md）](https://github.com/Jasper-aa64/performance-optimization-skill/blob/main/references/literature.md)
