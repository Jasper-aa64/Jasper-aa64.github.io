---
title: "性能优化 Skill：流程演进"
date: 2026-12-27
slug: "opt-skill-evolution"
description: "把性能优化流程本身当成一条演进线：从最初朴素 AI 跑分循环出发，记录真实项目里撞到的早停、错杀、虚机漂移、多重比较、验证过重与低延迟缺口，以及每个阶段的改法与实测变化。"
weight: 8
toc: true
---

前两篇分别讲这套框架[现在的架构与工作流](/zh/projects/opt-skill-architecture/)和[门禁背后的统计建模](/zh/projects/promotion-gate-modeling/)；这一篇把**优化流程本身**当成一条独立演进线，按真实项目里一次次撞墙的顺序，讲清楚它如何从最初的“让 AI 改代码跑分”一步步长成今天的样子，以及下一版还留着哪些待补的漏洞。

> 自动化性能优化流程的本质：难点不是让模型写出更聪明的补丁，而是把测量噪声、正确性漏洞和长对话漂移关进机械规则里，让每一步都可归因、可复现、可续跑。

<svg viewBox="0 0 800 476" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="性能优化 Skill 六阶段演进路线图：从阶段 0 朴素 AI 循环，到阶段 1 连续线与双底线，阶段 2 固定轮数配对区间与双机分工，阶段 3 多重比较校正与变异门禁，阶段 4 单候选短会话轮换与分层验证（推进速率从 1.1 提至 ~5.2 个/h），再到阶段 5 下一版四层漏斗、TMA/Roofline 与低延迟尾延迟补强。" style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="ose-hd" x="28" y="138">S1 连续线</text>
  <text class="ose-mut" x="28" y="158">合同、账本与双底线</text>
  <rect class="ose-box" x="162" y="114" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="138">按补丁计数在 8h 里仅跑 44m 就早停；</text>
  <text class="ose-t" x="172" y="158">无 PMU 看不出卡在算还是等数据</text>
  <path class="ose-arr" d="M464 144H480"/>
  <polygon class="ose-ah" points="486,144 478,140 478,148"/>
  <rect class="ose-s1" x="486" y="114" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="138">只读合同 + 按假设停机 + 磁盘账本 +</text>
  <text class="ose-t" x="496" y="158">双底线 C/D + 瓶颈卡片按需检索</text>
  <rect class="ose-s1" x="18" y="184" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="208">S2 统计双机</text>
  <text class="ose-mut" x="28" y="228">配对区间与双机分工</text>
  <rect class="ose-box" x="162" y="184" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="208">手拍门槛错杀 8/8 全赢的真优化；</text>
  <text class="ose-t" x="172" y="228">虚机伪造 cycles 且底噪 ±9 ns，漏极值 bug</text>
  <path class="ose-arr" d="M464 214H480"/>
  <polygon class="ose-ah" points="486,214 478,210 478,218"/>
  <rect class="ose-s1" x="486" y="184" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="208">固定轮数配对 t 区间 + 全量输出校验 +</text>
  <text class="ose-t" x="496" y="228">开发机计数、物理机计时双机分工</text>
  <rect class="ose-s2" x="18" y="254" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="278">S3 防漏门禁</text>
  <text class="ose-mut" x="28" y="298">多重校正与变异测试</text>
  <rect class="ose-box" x="162" y="254" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="278">4 组场景未校正误触 ~18.5%；多变体碰运气；</text>
  <text class="ose-t" x="172" y="298">核对路径与计时脱节，常规单测拦不住回退</text>
  <path class="ose-arr" d="M464 284H480"/>
  <polygon class="ose-ah" points="486,284 478,280 478,288"/>
  <rect class="ose-s2" x="486" y="254" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="278">多重比较校正 + 单变体确认 + 终态哈希 +</text>
  <text class="ose-t" x="496" y="298">131 个行为变异体，放行卡片外新思路</text>
  <rect class="ose-s3" x="18" y="324" width="132" height="60" rx="7"/>
  <text class="ose-hd" x="28" y="348">S4 调度分级</text>
  <text class="ose-mut" x="28" y="368">短会话与分层验证</text>
  <rect class="ose-box" x="162" y="324" width="302" height="60" rx="6"/>
  <text class="ose-t" x="172" y="348">长对话上下文污染且需手工解析日志；</text>
  <text class="ose-t" x="172" y="368">每步全量重验耗时 25–30 分钟（~1.1 个/h）</text>
  <path class="ose-arr" d="M464 354H480"/>
  <polygon class="ose-ah" points="486,354 478,350 478,358"/>
  <rect class="ose-s3" x="486" y="324" width="298" height="60" rx="6"/>
  <text class="ose-t" x="496" y="348">单候选独立短会话 + 三态脚本 + 分层验证 →</text>
  <text class="ose-t" x="496" y="368">免长对话膨胀，速率提至 ~5.2 个/h</text>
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

## 1. 起点：直接让 AI 改代码跑分，为什么很快失真

最早让 Coding Agent 自动做优化，做法很直白：给一段热路径和压测命令，循环“改代码 → 跑单测 → 跑分 → 变快就保留”。这套循环跑不到半小时就会暴露出三个结构性缺口：

1. **把机器噪声和运气当成真提速**
   - 公开案例 [auto_optimization](https://github.com/zjusharkyu/auto_optimization) 用这种循环在订单簿上 30 分钟跑 20 轮、保留 7 个改动，其中 5 个各自只快 0.2%–0.8%，没有噪声区间记录。
   - 用同一批数据既做筛选又下最终结论，连试几十次总能撞出几次偏快的波动，账面收益换台机器就复现不出来。
2. **常规单测拦不住隐蔽正确性回退**
   - 原有单测多覆盖常规路径，一旦模型把部分计算移出计时区间、写坏边界极值或悄悄漏掉状态更新，单测依然全绿。
3. **单会话越跑越乱，后期原地打转**
   - 优化经验、剖析日志和失败尝试全堆在同一个长对话里，越往后噪声越多；一旦上下文截断，模型忘掉此前被否决的思路，反复尝试同一种无效改法。

**由此立下贯穿全程的三条底座原则**：
- **正确性一票否决**：只要输出和基线有差异就立刻退回，无论账面快多少。
- **筛选与确认分数据**：筛选只决定谁进入下一轮，是否落地只看重新采集的确认数据。
- **按需披露规则**：主入口只放路由表，命中具体瓶颈信号后再读对应的单张卡片或规程。

## 2. 第一轮升级：能持续跑完、没硬件计数器也能找方向

把这套底座拆成独立、不绑定具体项目的流程后，第一批长时优化线立刻撞上三个现实问题：

1. **按落地补丁数停机导致严重早停**：在一条 8 小时预算的线上，因为把停机条件设成“最多落地几个补丁”，只跑了 44 分钟就提前结束，大批候选方向根本没排上队。
2. **没有硬件性能计数器时盲调方向**：在虚拟机或 WSL1 环境里读不到 `perf` 硬件计数器，看到热点函数也分不清它到底是卡在“计算指令太多”还是“等内存”。
3. **跨会话续跑断档、构建基线飘移**：会话一中断就丢掉探索进度；编译选项和代表性负载没写死，模型很容易在非生产配置上跑出虚假提升。

**改法**：
- **只读合同 + 磁盘账本**：开线前锁定生产编译选项、负载差异、护栏指标与停止条件；每轮结果实时落盘到账本，会话随时中断都能从磁盘接着跑。
- **按假设数与连续空转停机**：停机看总假设数、连续未落地次数和测速预算；某个具体实现失败只关闭该实现，不提前关闭整个优化方向。
- **引入计算底线 `C` 与数据底线 `D`**：没有硬件计数器时，把工作集压进 L1/L2 缓存测纯计算下限 `C`，去掉计算保留相同地址读写测纯搬数据下限 `D`（确保写操作不被编译器删掉、访存地址保持独立），拿实测耗时 `T` 对照这两条线，先定方向再改代码。

## 3. 第二轮升级：废除手拍门槛，跨机器也能测准

随后在 WonderTrader 真实优化线上，流程接连撞到统计错杀和虚拟化环境失真：

1. **凭经验设门槛直接错杀真优化**：曾临时拿“空跑 A/A 的最大差值”当硬门槛，结果直接把一个在配对测试里 **8 轮全赢**的真实优化判成噪声丢掉。
2. **虚拟机计数器失真、计时底噪过大**：CentOS 7.9 虚拟机上的周期事件是虚拟化层合成的，计时底噪高达 ±9 ns；空计时间隔本身就占 26.7 ns，新编译程序还出现加载地址偏移和内存分配双模态（同一程序在 ~200 ns 与 ~470 ns 之间跳变）。
3. **只比汇总数会漏掉边界错误**：只核对粗粒度统计值时，部分明细或极值路径的语义偏差滑了过去。

**改法与实测**：
- **固定轮数配对置信区间**：按声明的最小效应量和 80% 检验力提前算好轮数；最终裁决只看确认阶段的配对差 95% 区间是否严格小于 0，彻底废除手拍门槛。
- **双机按能力分工**：虚拟机/Linux 负责精确指令计数（`callgrind`）与系统检查，安静的物理 Windows 桌面负责多份二进制拷贝轮换计时与硬件计数器；两机先核对全量输出内容哈希，确认跑的是同一逻辑，绝不跨机直接相减纳秒数。
- **实测效果**：WonderTrader 热路径落地 5 组补丁，物理机从 431 降至 210 ns/tick（`-221 ± 4`），虚拟机从 566 降至 361 ns/tick（`-204 ± 10`），单笔指令从 3,158 降至 1,942。

## 4. 第三轮升级：多场景不靠撞运气，测试反向检验回退拦截力

把流程搬到 `szse-orderbook` 多场景回放后，暴露出单轮配对模型覆盖不到的三个缺口：

1. **多场景同时检验与多变体挑选抬高假阳性**：同时看 4 个测试格（两只股票 × 正常/丢包两种负载）却各自用未校正阈值判定，整线至少误判一次的概率升到约 18.5%；同一想法先改三五个变体再挑最快的送确认，同样会把筛选运气带进确认阶段。
2. **核对路径与计时路径脱节，常规单测信心不足**：如果计时二进制不校验终态，跳过更新可能逃过检查；靠手工写的常规单测，也很难证明细微语义改动一定会被抓住。
3. **强制套用已有卡片束缚了新思路**：早期要求每个假设必须引用既有瓶颈卡片，遇到不在卡片里的项目特有优化反而容易被流程卡住。

**改法**：
- **多重比较校正 + 单变体确认**：多格同时判定引入 Bonferroni 校正；每个假设只允许 1 个实现变体进入确认，只读合同独立成单独文件管理。
- **终态全量哈希 + 行为变异门禁**：计时结束后立刻核对不计入耗时的终态全量哈希；同时在订单簿仓库构造 131 个行为变异体，反向检验测试套件本身具备捕获隐蔽语义破坏的能力。
- **放行卡片外假设**：允许直接基于剖析证据提出卡片外的新想法，整线收尾后再将跑通的共性模式沉淀成新卡片。

## 5. 第四轮升级：短会话轮换与验证分级，打通推进效率瓶颈

订单簿核心线跑完后，发现**真正的效率瓶颈已经不在统计模型，而在调度方式与验证粒度**：

1. **长对话越跑越重，模型疲于维护状态**：一条连续线跑上十几个假设后，单会话里塞满大段计时日志、编译输出和历史尝试，模型既要手工解析长输出又要维护账本，容易遗漏状态或前后口径漂移。
2. **淘汰快、落地慢，验证边际收益失衡**：淘汰 1 个假设只需 ~2 分钟，但每落地 1 个假设都要跑满 220 个测速进程、全天回放消毒器（ASan/UBSan）、双平台 60 轮变异重编、全量 `callgrind` 重剖和重录数据底线，单步耗时 **25–30 分钟**，整线推进速率只有 **~1.1 个假设/小时**。

**改法与实测对照**：
- **单候选独立短会话轮换**：每个假设在干净的短会话里从磁盘账本启动，完成改码、测量与记账后直接退出，不再把整条线的历史全背在同一个对话里。
- **统一裁决执行器 + 状态汇总脚本**：由脚本自动跑完测量并直接输出明确裁决态与剩余预算，模型不再手工解析原始日志。
- **消毒器后置与验证分级**：ASan/UBSan 移到确认通过后执行；变异测试按风险分级触发，底线按阶段重测，不再每落地一步就全量重编 60 轮。

| 指标 | 升级前（订单簿 Line 2） | 升级后（订单簿 Line 3 M3） |
|---|---|---|
| 会话形态与状态管理 | 单长会话持续累积，手工解析日志 | **单候选独立短会话**，脚本直出裁决态 |
| 假设推进速率 | ~1.1 个/小时（单步重验 25–30 分钟） | **~5.2 个/小时** |
| 实测落地表现 | 核心回放落地多步但吞吐受限 | 18 个假设落地 12 步，inorder 降 **-64.7% / -64.2%**，48 组相邻重测 **47 胜 1 未分辨 0 退化** |

## 6. 下一版待补的漏洞（留到下次开线前落地）

结合订单簿最新一轮实测与低延迟系统的真实约束，目前还定位出四类尚未写进主流程的漏洞。这些改动先统一登记在 skill 仓库的待办清单里，暂不动现有稳定流程，等下次开新优化线前再逐项落地：

1. **工程开销与双底线盲区**
   - **仅改测试文件却触发白重跑**：Line 3 中因为只补单元测试也重跑了整套测速，白耗约 13% 预算；下一版按被测目标二进制哈希判定，产物字节不变直接跳过重复计时。
   - **计算底线 `C` 的分支预测偏乐观**：把输入压进 L1/L2 缓存反复重放测 `C` 时，小样本循环会让分支预测器变得异常准确，可能低估真实长序列的分支猜错代价，需要在双底线规程里补显式提醒。

2. **从平铺症状表升级为四层诊断漏斗**
   - 现有路由表是平铺的且把 CPU 热点放靠前位置，模型容易过早扎进汇编和微架构，既可能漏掉外层更大的系统调用、I/O 或锁开销，也会遭遇掩蔽效应（例如双机实测里某补丁初试仅 `+0.3 ns`，消掉外层大头后重测变成 `-14.2 ± 6.9 ns`）。
   - 下一版改为严格自上而下的四层漏斗：
     - **第 0 层（测量可信度）**：先确认计时入口、空跑波动、负载代表性与输出哈希一致；
     - **第 1 层（架构、系统与 I/O）**：先切掉多余工作、系统调用、内核协议栈与调度抖动；
     - **第 2 层（并发与跨核）**：再排查锁竞争、伪共享与跨核交接；
     - **第 3 层（单核 on-CPU）**：最后按代码形态分流——规则流式吞吐型走 **Roofline**，控制流/延迟型在真机 Linux 走 **TMA**，无 PMU 环境再退回双底线 `C / D`（两套分析模型的边界见[屋顶线与自顶向下微架构分析](/zh/posts/roofline-tma-bottleneck-analysis/)）。

3. **补齐低延迟系统的三项实盘失真门禁**
   - **背靠背回放掩盖冷缓存与单条关键路径**：连续循环喂消息会产生实盘不存在的跨消息乱序重叠和过热的指令缓存；下一版增加带空闲间隔（paced / cold-cache）复测，并监控热函数代码体积。
   - **均摊耗时掩盖尾延迟尖刺**：总耗时会被 99% 常规路径淹没，需在不插桩快路径计时外，配套慢路径定向回放与单条 P99 / P99.9 门禁。
   - **跨核交接缺可直接落地的合同模板**：把 `perf c2c`、TSan 与核间隔离从原则说明升级为标准连续线门禁模板。

4. **代码布局混淆的统计治本**
   - 单二进制狂加轮数反而拉高假落地率的机理、双边随机布局变体构建与整线多重检验核算，见配套研究页[性能门禁：统计建模与研究设计](/zh/projects/promotion-gate-modeling/)。
