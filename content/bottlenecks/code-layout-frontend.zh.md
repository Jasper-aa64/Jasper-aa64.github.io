---
title: "前端取指与代码布局"
num: 16
signal: "TMA Frontend Bound（Fetch Latency / Fetch Bandwidth）、icache-misses 或 iTLB-misses 增多、DSB 覆盖率下降、热循环夹杂冷分支"
source: "本站原创（Intel 的 performance-patterns 未收录），参考 Intel Optimization Reference Manual、BOLT（CGO 2019）和 Propeller（ASPLOS 2023）"
---

> - **信号**
>   - **TMA** 的 `Frontend Bound` 偏高。沿 `Fetch Latency` 查微操作供给中断，沿 `Fetch Bandwidth` 查供给不足。
>   - **取指缺失增多**。同等工作量下，L1 指令缓存缺失（`icache-misses`）或指令地址翻译缓存缺失（`iTLB-misses`）增加。
>   - **微操作缓存（uOP cache）覆盖率下降**。在支持 DSB（Decoded Stream Buffer）的 Intel 核上，比较由 DSB 供给的微操作占比。
>   - **反汇编显示热循环中夹着冷分支**。检查热函数入口与循环头的对齐。
> - **确认与排除项**。`Frontend Bound` 只能指明排查方向，无法证明布局有问题。
>   - **核实 PMU 事件**。事件名依机型而异。遇到不支持或读数为零的事件，先用已知负载校验，无法验证就记为未知。
>   - **排除预测失败后的重新取指**。对照分支失败样本，见[难预测的分支](/zh/ref/bottlenecks/#unpredictable-branch)。
>   - **排除解码吞吐限制**。检查指令组合是否使解码器饱和。
>   - **定位实际地址**。把热点样本映射到发布构建的反汇编，比较函数起址、热代码字节数和基本块顺序。
> - **原因**
>   - 热指令分散在更多缓存行和页面上，增加 L1 指令缓存和 iTLB 压力。
>   - 填充可能使循环跨越额外的取指边界，增加停顿。部分 Intel 核要检查 32 字节 DSB 区块和 64 字节指令缓存行。
> - **修法（独立构建与布局阶段，由轻到重）**。Phase B 按工具链能力选做，可跳过不适用或已试过的层级。
>   1. **标注冷热路径**。`[[unlikely]]`、`[[gnu::cold]]`、`[[gnu::hot]]` 可提供冷热提示。冷函数标注见[冷路径没标注](/zh/ref/bottlenecks/#cold-path)。
>   2. **调整局部对齐**。`-falign-functions`、`-falign-loops`、`-falign-jumps` 只约束局部对齐，无法冻结整个程序的布局。检查填充增加的代码字节数。
>   3. **采用 PGO（Profile-Guided Optimization，剖析引导优化）**。训练负载必须与确认负载分开。PGO 还可能改变内联、向量化和其他代码生成决策，未隔离这些影响时只报告构建收益。
>   4. **重排二进制代码**。
>      - **BOLT（CGO 2019）** 依据采样剖析结果，在链接后直接改写已有二进制。
>      - **Propeller（ASPLOS 2023）** 将基本块放入独立的节（section），按剖析结果指定顺序并重新链接。
> - **验证与两阶段边界**
>   - **Phase A** 固定构建配置，比较 `S0+B0 -> S1+B0`，记录源码逻辑变化伴随的布局漂移。
>   - **Phase B** 固定已验收的源码逻辑，比较 `S1+B0 -> S1+B1`，只改获准的标注、构建或布局策略。
>   - **端到端** 用全新配对独立比较 `S0+B0 -> S1+B1`。两阶段的百分比不能直接相加。
>   - **复核输出一致性**，检查次要负载有无退化，同时比较前端指标与热代码大小。提速以配对计时为准。
> - **原理与出处**
>   - [PerfHone 架构与工作流](/zh/projects/opt-skill-architecture/)
>   - [Intel 64 and IA-32 Architectures Optimization Reference Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel64-and-ia32-architectures-optimization.html)
>   - [BOLT（CGO 2019）](https://arxiv.org/abs/1807.06735)
>   - [Propeller（ASPLOS 2023）](https://research.google/pubs/propeller-a-profile-guided-relinking-optimizer-for-warehouse-scale-applications/)
