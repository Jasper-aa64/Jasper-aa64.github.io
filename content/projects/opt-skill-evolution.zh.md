---
title: "性能优化 Skill：演进复盘（从朴素 AI 循环到 vnext）"
date: 2026-12-27
slug: "opt-skill-evolution"
description: "把性能优化流程本身当成一条优化线：记录 performance-optimization-skill 从最初朴素 AI 跑分循环出发，在真实项目里踩到的早停、错杀、虚机漂移、多重比较、18 次上下文压缩与低延迟盲区，以及每次改法与实测对比。"
weight: 8
toc: true
---

前两篇分别讲这套框架[现在的架构与工作流](/zh/projects/opt-skill-architecture/)和[门禁背后的统计建模](/zh/projects/promotion-gate-modeling/)；这一篇把**优化流程本身**当成一条独立演进线，按真实提交（`c917ff6` 到 `e4d041a`）与多条实测线（订单簿 Line 1/2/3、WonderTrader）的时间顺序，记录每一步最初撞到了什么痛点、怎么改的、改完实测有什么变化，以及下一版还要补什么。

> 自动化性能优化流程的本质：不是让模型一次写出更聪明的补丁，而是把测量噪声、正确性漏洞和上下文膨胀关进机械规则里，让每一轮改动都可归因、可复现、可恢复。

<svg viewBox="0 0 800 476" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="性能优化 Skill 六阶段演进路线图：从阶段 0 朴素 AI 循环，到阶段 1 连续线与双底线，阶段 2 固定轮数配对区间与双机分工，阶段 3 多重比较校正与变异门禁，阶段 4 vnext 单候选新会话轮换与统一执行器（压缩次数从 18 降至 0），再到阶段 5 下一轮四层漏斗、TMA/Roofline 与低延迟尾延迟补强。" style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .ose-bg  { fill: #fbfaf7; }
    .ose-hdr { fill: #6b6558; font-size: 11.5px; font-weight: 700; }
    .ose-ln  { stroke: #b8b0a0; stroke-width: 1.5; fill: none; }
    .ose-s0  { fill: #f6ddd6; stroke: #c98a76; stroke-width: 1.3; }
    .ose-s1  { fill: #eef1f4; stroke: #9aa6b2; stroke-width: 1.3; }
    .ose-s2  { fill: #e3ecf7; stroke: #5b7fa6; stroke-width: 1.4; }
    .ose-s3  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.6; }
    .ose-s4  { fill: #f3efe6; stroke: #b8ab8c; stroke-width: 1.4; stroke-dasharray: 5 3; }
    .ose-box { fill: #ffffff; stroke: #dfd9cc; stroke-width: 1.1; }
    .ose-hd  { fill: #1c1b18; font-size: 12px; font-weight: 700; }
    .ose-t   { fill: #1c1b18; font-size: 11.5px; }
    .ose-mut { fill: #6b6558; font-size: 11px; }
    .ose-arr { stroke: #6b6558; stroke-width: 1.3; fill: none; }
    .ose-ah  { fill: #6b6558; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-bg  { fill: #17161b; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-hdr { fill: #a19caf; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-ln  { stroke: #555264; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-s0  { fill: #4a2f2c; stroke: #9e6253; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-s1  { fill: #23262c; stroke: #5a6470; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-s2  { fill: #1f2b3a; stroke: #769ec9; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-s3  { fill: #2c3a1d; stroke: #8fb257; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-s4  { fill: #2a2721; stroke: #8c7f64; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-box { fill: #201f26; stroke: #383642; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-hd  { fill: #e9e7ef; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-t   { fill: #e9e7ef; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-mut { fill: #a19caf; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-arr { stroke: #a19caf; }
  :root:is([data-theme="dark"], [data-theme="black"]) .ose-ah  { fill: #a19caf; }
  </style>
  <rect class="ose-bg" width="800" height="476" rx="10"/>
  <text class="ose-hdr" x="20" y="30">阶段</text>
  <text class="ose-hdr" x="164" y="30">撞到的真实痛点</text>
  <text class="ose-hdr" x="488" y="30">对应改法与实测效果</text>
  <path class="ose-ln" d="M84 74V426"/>
  <rect class="ose-s0" x="18" y="44" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="68">S0 起点</text>
  <text class="ose-mut" x="28" y="88">朴素 AI 跑分循环</text>
  <rect class="ose-box" x="162" y="44" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="68">把波动当优化；单测漏边界与偷移工作；</text>
  <text class="ose-t" x="172" y="88">上下文膨胀后忘掉旧尝试、反复绕圈</text>
  <path class="ose-arr" d="M464 74H480"/>
  <polygon class="ose-ah" points="486,74 478,70 478,78"/>
  <rect class="ose-s0" x="486" y="44" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="68">立三条原则：正确性一票否决、新数据确认、</text>
  <text class="ose-t" x="496" y="88">路由与卡片渐进式披露</text>
  <rect class="ose-s1" x="18" y="114" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="138">S1 10 月</text>
  <text class="ose-mut" x="28" y="158">连续线与双底线</text>
  <rect class="ose-box" x="162" y="114" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="138">按补丁计数在 8h 里仅跑 44m 就早停；</text>
  <text class="ose-t" x="172" y="158">无 PMU 看不出卡在算还是等数据</text>
  <path class="ose-arr" d="M464 144H480"/>
  <polygon class="ose-ah" points="486,144 478,140 478,148"/>
  <rect class="ose-s1" x="486" y="114" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="138">只读合同 + 按假设停机 + 磁盘账本 +</text>
  <text class="ose-t" x="496" y="158">双底线 C/D + 瓶颈卡片按需检索</text>
  <rect class="ose-s1" x="18" y="184" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="208">S2 12 上旬</text>
  <text class="ose-mut" x="28" y="228">统计判优与双机</text>
  <rect class="ose-box" x="162" y="184" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="208">A/A 最大差错杀 8/8 全赢的真优化；</text>
  <text class="ose-t" x="172" y="228">虚机伪造 cycles 且底噪 ±9 ns，漏极值 bug</text>
  <path class="ose-arr" d="M464 214H480"/>
  <polygon class="ose-ah" points="486,214 478,210 478,218"/>
  <rect class="ose-s1" x="486" y="184" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="208">固定轮数配对 t 区间 + 内容与极值校验 +</text>
  <text class="ose-t" x="496" y="228">开发机计数、本机计时双机分工</text>
  <rect class="ose-s2" x="18" y="254" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="278">S3 12-24</text>
  <text class="ose-mut" x="28" y="298">防假阳性与变异</text>
  <rect class="ose-box" x="162" y="254" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="278">4 组检验误触发 ~18.5%；多变体碰运气；</text>
  <text class="ose-t" x="172" y="298">核对路径与计时路径脱节，单测拦不住回归</text>
  <path class="ose-arr" d="M464 284H480"/>
  <polygon class="ose-ah" points="486,284 478,280 478,288"/>
  <rect class="ose-s2" x="486" y="254" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="278">Bonferroni 校正 + 单变体确认 + 终态校验和 +</text>
  <text class="ose-t" x="496" y="298">131 个行为变异体，放行无卡假设</text>
  <rect class="ose-s3" x="18" y="324" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="348">S4 12-25</text>
  <text class="ose-mut" x="28" y="368">vnext 调度与额度</text>
  <rect class="ose-box" x="162" y="324" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="348">150k 强压触发 18 次压缩（50.4% 写缓存）；</text>
  <text class="ose-t" x="172" y="368">每步全量验证耗时 25–30 分钟（1.1 个/h）</text>
  <path class="ose-arr" d="M464 354H480"/>
  <polygon class="ose-ah" points="486,354 478,350 478,358"/>
  <rect class="ose-s3" x="486" y="324" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="348">单候选新会话 + 三态执行器 + 分层变异 →</text>
  <text class="ose-t" x="496" y="368">Line 3 全程 0 次压缩，速率提至 ~5.2 个/h</text>
  <rect class="ose-s4" x="18" y="394" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="418">S5 下一版</text>
  <text class="ose-mut" x="28" y="438">漏斗、TMA 与低延迟</text>
  <rect class="ose-box" x="162" y="394" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="418">加单测重跑耗 13% 预算；背靠背掩盖尾延迟；</text>
  <text class="ose-t" x="172" y="438">缺四层漏斗与真机 TMA 路由，C 混杂分支猜错</text>
  <path class="ose-arr" d="M464 424H480"/>
  <polygon class="ose-ah" points="486,424 478,420 478,428"/>
  <rect class="ose-s4" x="486" y="394" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="418">二进制哈希缓存 + 四层漏斗与 TMA/Roofline +</text>
  <text class="ose-t" x="496" y="438">冷缓存间隔复测、P99 与跨核门禁</text>
</svg>

## 1. 起点（S0）：朴素 AI 跑分循环的三个盲区

最早让 AI 直接优化代码，做法很简单：给一段热路径和压测命令，让模型反复“改代码 → 跑单测 → 跑分 → 变快就保留”。这套循环跑不到半小时就会暴露出三个结构性缺口：

1. **把机器波动和选择偏差当成真提速**
   - 公开对照案例 [auto_optimization](https://github.com/zjusharkyu/auto_optimization) 在订单簿上 30 分钟跑 20 轮、保留 7 个改动，其中 5 个各自仅快 0.2%–0.8%，没有噪声区间记录。
   - 用同一批数据既做筛选又下最终结论，连续试 20 次总能撞到几次偏快的测量波动，最终账面提升无法复现。
2. **弱单测拦不住隐蔽正确性回退**
   - 原有单测多覆盖常规输入，模型一旦把部分工作移出计时区间、改坏极值边界或悄悄改动输出状态，单测照样绿灯。
3. **单会话上下文持续膨胀，后期原地打转**
   - 优化手册、完整剖析日志和失败补丁全堆在同一个会话里，越往后越占上下文；触发压缩后模型忘掉此前被淘汰的思路，反复尝试同一种无效改法。

**对应立下的三条底座原则**（也是后面所有版本的红线）：
- **正确性一票否决**：输出与基线不一致直接退回，无论快了多少。
- **筛选与确认分数据**：筛选只决定是否进入确认，是否落地只看重新采集的确认数据。
- **渐进式披露**：主入口只放路由表，命中瓶颈信号后才读取对应的单张卡片或规程，不一次性塞满上下文。

## 2. 连续线与双底线（S1，2026-10）：解决早停与无 PMU 定位

把框架拆成独立通用仓库（`c917ff6`、`76cc230`）后，第一批长时运行撞上了三个问题：

1. **按落地补丁数停机导致严重早停**：在一条 8 小时预算的线上，因为按“落地补丁数”计数，只跑了 44 分钟就提前结束，大批候选方向根本没排到。
2. **无硬件 PMU 环境下盲调方向**：在虚拟机或 WSL1 里拿不到 `perf` 硬件计数器，无法判断程序主要是卡在“指令计算”还是卡在“等待内存”。
3. **上下文中断后状态丢失、环境基线飘移**：跨窗口重连后模型不知道哪些方向试过；编译选项或测试负载没锁死，优化结果和生产构建脱节。

**改法与机制落地（`6180d26` → `673d186`）**：
- **只读合同 + 磁盘账本**：开线前冻结编译选项、代表性负载、护栏指标与停止条件；每轮把进展写回 `ledger.md` 和只追加的 `candidates.tsv`，会话中断可直接从磁盘恢复。
- **按假设与空转停机**：改按假设总数、连续未落地次数和测速预算停机；某个实现失败只关闭该实现，不提前关闭整个优化方向（`7bcb6f3`）。
- **引入计算底线 `C` 与数据底线 `D`**：没有 PMU 时，把工作集压进 L1/L2 测纯计算下限 `C`，去掉计算保留相同地址读写测搬数据下限 `D`（`74a086a` 明确需保留写操作且保持访存地址独立），对照实测 `T` 判断先降算还是先改布局。

## 3. 统计判优与双机分工（S2，2026-12 上旬）：不再凭感觉设门槛

12 月在 WonderTrader 优化线上，流程接连撞到统计错杀和虚拟化环境失真：

1. **临时门槛错杀真优化**：12-10 曾临时用“A/A 实测最大差”作为硬门槛，结果直接误杀了一个在配对测试里 **8/8 轮全赢**的真实优化。
2. **虚拟机计数器失真与底噪过大**：CentOS 7.9 VMware 开发机的 raw event `0x3c` 是虚拟化层合成值，且计时底噪高达 ±9 ns；空计时间隔本身占 26.7 ns，新编译程序还出现加载地址偏移与分配器双模态（同一程序在 ~200 ns 与 ~470 ns 间跳变）。
3. **弱汇总校验漏掉输出异常**：只比对粗粒度统计量时，部分明细或极值分支的语义偏差没有被拦住。

**改法与实测验证（`7405ae3` → `02dd653`）**：
- **固定轮数配对 t 置信区间**：按声明的最小效应量与 80% 检验力预先算好配对轮数（`92e1d0d`）；最终裁决只看确认阶段的配对差 95% 区间是否严格小于 0，彻底废除手拍门槛（`02dd653`）。
- **双机按能力分工**：开发机负责 `callgrind` 精确指令计数与 Linux 检查，物理 Windows 桌面负责多份拷贝轮换计时与 ETW 计数器（`09aeb34`、`89e648f`）；两机先核对全量输出内容哈希，确认跑的是同一逻辑，绝不跨机相减纳秒数。
- **实测效果**：WonderTrader 热路径落地 5 组补丁，物理机从 431 降至 210 ns/tick（`-221 ± 4`），虚机从 566 降至 361 ns/tick（`-204 ± 10`），单笔指令数从 3,158 降至 1,942。

## 4. 防假阳性与行为变异（S3，2026-12-24）：堵住多重比较和弱单测

把流程搬到 `szse-orderbook` 多场景回放后，暴露出两类“单轮统计模型管不到”的漏网风险：

1. **多格检验与多变体碰运气抬高整线假阳性**：同时看 4 个测试格（如两只股票 × 正常/丢包两种负载）且各按未校正阈值判定，整线至少误触一次的概率约 18.5%；同一想法连续改三五个变体挑最快的送确认，本质仍是把筛选偏差带进确认阶段。
2. **计时路径与校验路径脱节，常规单测拦不住隐蔽回退**：如果计时二进制不校验最终状态，模型可能跳过必要更新；而只靠手工单测，很难保证没有漏测的边界分支。
3. **强制套卡片限制新思路**：早期要求每个假设必须引用既有瓶颈卡片，遇到不在卡片里的项目特有优化时容易被流程卡住。

**改法与机制落地（`88bd53d`、`4e8b969`）**：
- **多重比较校正 + 单变体确认**：多格同时判定引入 Bonferroni 校正；每个假设只许 1 个实现变体进入确认，合同强制拆为独立只读文件。
- **终态校验和 + 行为变异门禁**：计时结束后立刻核对不计入时间的全量终态校验和；在订单簿仓库构建 131 个行为变异体，反向验证测试套件本身具备捕获隐蔽语义破坏的能力。
- **放行无卡假设（`card=none`）**：允许基于剖析证据提出卡片外假设，整线收尾后再将验证有效的模式沉淀为新卡片。

## 5. vnext 调度与成本优化（S4，2026-12-25）：从 18 次压缩降到 0 次

Line 2（订单簿核心）跑完后，对执行轨迹做全链路审计，发现**最大的成本和耗时已经不在统计门禁，而在编排方式本身**：

1. **150k 自动压缩阈值引发 18 次压缩死循环**：设了 `CLAUDE_CODE_AUTO_COMPACT_WINDOW=150000`，扣除预留余量在 ~120k tokens 就强压一次，全线触发 **18 次压缩**，50.4% 的 token 消耗花在反复重建缓存上。
2. **落地成本过高、边际收益失衡**：淘汰 1 个假设只需 ~2 分钟，而每落地 1 个假设都要跑满 220 个测速进程、全天回放 ASan/UBSan、双平台 60 轮变异重编、`callgrind` 全量重剖和重录底线 `D`，单次耗时 **25–30 分钟**，推进速率只有 **~1.1 个假设/小时**。

**vnext 改法与 Line 3 实测对比（`e4d041a`）**：
- **单候选一新会话轮换**：每个假设在独立短会话内读取磁盘账本、完成改码与裁决后直接落盘结束，彻底消除长会话压缩抖动。
- **统一执行器 + `line_state` 状态脚本**：脚本直接输出明确裁决态与剩余预算，模型不再手工解析大段计时日志。
- **消毒器后置与验证分级**：ASan/UBSan 移至确认通过后执行，变异测试按风险分级、底线按阶段重测，不再每次落地全量重编 60 次。

| 指标 | Line 2（vnext 前） | Line 3 M3（vnext 后） |
|---|---|---|
| 上下文强制压缩次数 | 18 次（50.4% 写缓存） | **0 次** |
| 假设推进速率 | ~1.1 个/小时 | **~5.2 个/小时** |
| 落地与同台重测结果 | 核心回放落地多步但单步重验 25–30 分钟 | 18 个假设落地 12 步，inorder 降 **-64.7% / -64.2%**，相邻 48 组对比 **47 胜 1 未分辨 0 退化** |

## 6. 下一版演进方向（S5）：四层漏斗、TMA/Roofline 与低延迟补强

Line 3 收尾后做了一次流程体检，加上结合低延迟交易系统的真实约束，定位出下一版最值得补的四类缺口：

1. **消掉无效重跑，修补双底线测量盲区**
   - **二进制哈希缓存**：Line 3 中仅修改单元测试也触发了测速重跑，白耗约 13% 预算；下一版按被测目标二进制哈希判定，产物字节不变直接跳过重复计时。
   - **计算底线 `C` 的分支预测混淆警告**：把输入压进 L1/L2 反复重放测 `C` 时，小样本循环会让分支预测器变得异常准确，可能低估真实长序列里的分支猜错代价，需在 `floors.md` 中显式标注。

2. **把平铺症状路由升级为四层诊断漏斗**
   - 原先路由表平铺且把 CPU hot 放在靠前位置，模型容易过早扎进汇编与微架构，不仅漏掉外层更大的系统调用、I/O 或锁开销，还会被大头开销掩蔽（例如双机案例中一个补丁初试仅 `+0.3 ns`，消掉外层大开销后重测变成 `-14.2 ± 6.9 ns`）。
   - 下一版改为固定顺序的四层漏斗：
     - **第 0 层（测量可信度）**：先确认计时入口、A/A 波动、负载代表性与输出一致性；
     - **第 1 层（架构、系统与 I/O）**：先切掉多余工作、系统调用、内核协议栈与调度抖动；
     - **第 2 层（并发与跨核）**：再排查锁竞争、伪共享与跨核交接；
     - **第 3 层（单核 on-CPU）**：最后按代码形态分流——规则流式吞吐型走 **Roofline**，控制流/延迟型在真机 Linux 走 **TMA**，无 PMU 环境再退回双底线 `C / D`（两套模型的边界与选型见[屋顶线与自顶向下微架构分析](/zh/posts/roofline-tma-bottleneck-analysis/)）。

3. **补齐低延迟系统的三项实盘失真门禁**
   - **消除背靠背回放的跨消息重叠**：连续循环喂消息会产生实盘不存在的乱序重叠与热指令缓存；新增带空闲间隔（paced / cold-cache）复测并跟踪热函数代码体积变化。
   - **从“均值”补到“尾延迟”**：离线均摊耗时会被 99% 的常规路径淹没，需在不插桩快路径计时外，配套慢路径定向回放与单条 P99 / P99.9 门禁。
   - **补齐跨核交接的连续线模板**：把 `perf c2c`、TSan 与核间隔离从零散原则升级为可直接写进合同的门禁项。

4. **把代码布局混淆从经验规避推进到统计建模**
   - 单二进制加轮数反而拉高假落地率的机理、双边 $K$ 份随机布局变体构建与整线多重检验核算，已独立成研究线，见[性能门禁：统计建模与研究设计](/zh/projects/promotion-gate-modeling/)。
