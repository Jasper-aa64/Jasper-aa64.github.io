---
title: "性能优化 Skill：流程演进"
date: 2026-12-27
slug: "opt-skill-evolution"
description: "把性能优化流程本身当成一条演进线：按“问题 → 改法 → 效果”一一对应，讲清楚这套框架如何从朴素 AI 跑分循环演进到当前版本，以及留到下一版的待补漏洞。"
weight: 8
toc: true
---

前两篇分别讲这套框架[现在的架构与工作流](/zh/projects/opt-skill-architecture/)和[门禁背后的统计建模](/zh/projects/promotion-gate-modeling/)；这一篇按演进顺序，把每个阶段**撞到的问题**和**对应的改法**一对一写清，最后一节留给下一版待补的漏洞。

> 自动化性能优化流程的本质：难点不是让 AI 写出更聪明的补丁，而是把测量波动、漏测的 bug 和长对话遗忘关进机械规则里，让每一步都经得起复核。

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

最早的做法很直白：把慢函数和压测命令交给 AI，循环“改代码 → 跑单测 → 跑分 → 变快就留”。跑不到半小时就暴露出三个问题，由此立下贯穿全程的三条红线：

1. **把机器波动当成真提速**
   - **问题**：机器每次跑分都有波动，用同一批数据既挑候选又下结论，连试几十次总能撞到偏快的运气。例如公开案例 [auto_optimization](https://github.com/zjusharkyu/auto_optimization) 在订单簿上 30 分钟跑 20 轮、留 7 个改动，其中 5 个各自只快 0.2%–0.8%，没有误差范围。
   - **改法（筛选与确认分数据）**：第一遍测速只用来挑候选；能不能合并，必须靠**重新跑一遍**的确认数据单独裁决。

2. **常规单测拦不住隐蔽改坏**
   - **问题**：单测大多只盖常规路径。AI 为了压低耗时，有时会把工作挪出计时范围、算错边界极值，或省掉一次状态更新，单测却照样全绿。
   - **改法（正确性一票否决）**：只要输出和改前有任何不一致，不管快了多少，立刻退回。

3. **对话越跑越长，后期原地打转**
   - **问题**：优化手册、剖析日志和几十次失败记录全堆在一个对话里，信息越堆越杂；触发上下文截断后，AI 忘掉试过的死胡同，反复改出同样的无效补丁。
   - **改法（按需查资料）**：入口只放轻量的症状路由表，看到具体瓶颈信号再去读对应的单张卡片，不一次性把整本手册塞进对话。

## 2. 第一轮升级：能持续跑完，没硬件计数器也能找方向

开始跑几小时的连续优化线后，马上撞上三个工程问题：

1. **按落地补丁数停机，导致严重早停**
   - **问题**：给了一条 8 小时预算的优化线，原本设成“落地够几个补丁就停”，结果只跑了 44 分钟就收工，后面大批更有潜力的方向根本没试到。
   - **改法**：改成按**总假设数、连续未落地次数、测速预算**停机；同时区分“一种具体写法失败”和“整个方向走不通”，一种写法不行不提前关死整个方向。

2. **对话中断就失忆，编译选项和输入还容易飘**
   - **问题**：重开对话后 AI 记不清前面试过什么；不提前锁死编译参数和测试负载，AI 容易在 Debug 配置或失真小数据上跑出线上不存在的收益。
   - **改法**：开线前写死**只读合同**（锁定生产编译选项、负载差异、护栏指标和停机条件）；每试完一个想法立刻落盘进**磁盘账本**，对话随时断都能从磁盘续跑。

3. **虚拟机和 WSL1 读不到硬件计数器，看不出卡在算还是等内存**
   - **问题**：没有 Linux 硬件性能计数器（PMU）时，就算知道函数很慢，也分不清 CPU 是在埋头算指令，还是在干等内存把数据搬回来。
   - **改法**：引入**双底线 `C` 与 `D`** 手工拆账：
     - 把输入压进 L1/L2 缓存反复跑，测出“几乎不等内存”的纯计算下限 `C`；
     - 去掉计算、只保留一模一样的读写地址和顺序，测出“几乎不算”的纯搬数据下限 `D`；
     - 拿正常实测耗时 `T` 对照：`T` 贴着 `C` 优先删指令，`T` 贴着 `D` 优先改内存布局。

## 3. 第二轮升级：废除手拍门槛，跨机器也能测准

放到 WonderTrader 交易引擎上实战后，撞到了统计错杀、虚机计时失真和弱校验三个坑：

1. **拿“空跑最大波动”当门槛，把真优化错杀了**
   - **问题**：曾临时拿改前版本自己跟自己空跑（A/A）的最大差值当硬门槛，结果一个在配对测试里 **8 轮全赢**的真优化直接被错杀。
   - **改法**：废除手拍门槛，改用**固定轮数配对测速**：
     - 每轮里把新旧版本按随机顺序紧挨着各跑一次再相减，抵消机器发热和后台波动；
     - 提前按目标最小提升算好轮数，跑完只看差值的 **95% 置信区间**——整个区间严格在 0 以下才认。

2. **虚拟机计数器失真、计时底噪大，同一程序还跑出两种速度**
   - **问题**：Linux 开发机是 VMware 虚拟机，周期计数是模拟的、计时底噪高达 ±9 ns，空计时调用本身就占 26.7 ns；同一程序还曾在 ~200 ns 和 ~470 ns 之间跳变（查指令数发现是内存分配器走了慢路径）。
   - **改法**：**双机按能力分工**——Linux 虚拟机只跑精确指令计数（`callgrind`，不怕时间抖）和 Linux 检查；安静的物理 Windows 桌面专门做多份拷贝轮换计时和硬件计数器，且绝不跨机直接相减纳秒数。
   - **效果**：WonderTrader 热路径落地 5 组补丁，物理机从 431 降至 210 ns/tick（`-221 ± 4`），虚拟机从 566 降至 361 ns/tick（`-204 ± 10`），单笔指令从 3,158 降至 1,942。

3. **只比总条数或汇总值，会漏掉边界错误**
   - **问题**：两台机器或新旧版本只核对汇总统计量时，藏在明细和极值分支里的语义偏差没有被拦住。
   - **改法**：两台机器和每次测速先比对**全量输出内容的哈希值**，确保跑的是完全一致的逻辑。

## 4. 第三轮升级：多场景不撞运气，反向检验测试能不能抓 bug

搬到 `szse-orderbook`（深交所逐笔行情订单簿）的多场景回放后，又补齐了五个缺口：

1. **同时测 4 个场景不做校正，假提速概率暴涨**
   - **问题**：订单簿同时看 4 组场景（两只股票 × 正常/丢包回放）。单组把误判压在 2.5%，但 4 组各自按老标准判，整条线至少误判一次的概率升到约 18.5%。
   - **改法**：引入 **Bonferroni 多重比较校正**，同时考 4 门就把每门的区间标准相应收紧，把整体误判率重新按住。

2. **一个想法试好几个写法、挑最快的去确认，会把运气带进确认阶段**
   - **问题**：同一思路连改三五个变体再送最快的去确认，本质上又犯了“挑运气”的错。
   - **改法**：**每个假设最多只允许 1 个实现变体进入确认**；并把只读合同独立成单独文件，不和台账混放。

3. **测速程序和校验程序分开跑，容易“偷工减料”**
   - **问题**：只给校验程序算完整结果、测速程序跳过部分状态更新时，常规检查抓不到。
   - **改法**：**测速停表后立刻算全量终态哈希**——把订单簿所有最终档位和状态拼起来比对基线，不影响计时，彻底堵死偷省步骤。

4. **常规单测全过，无法证明测试本身足够严**
   - **问题**：手工写的单测常常偏松，细微逻辑改坏了也可能照样全绿。
   - **改法**：用 **131 个行为变异体反向考测试**——故意往核心逻辑逐个埋进 131 个小 bug（比如 `<` 改成 `<=`、删掉一行边界更新），验证测试套件能把它们全抓出来；漏抓就先补测试再优化。

5. **强制要求关联既有瓶颈卡片，卡住项目特有的新思路**
   - **问题**：早期规定每个假设都得挂靠已有卡片，遇到卡片外的好点子反而被流程挡住。
   - **改法**：放开卡片外的新假设（只要有剖析证据即可），整线收尾后再把跑通的新模式整理成新卡片。

## 5. 第四轮升级：短会话轮换与验证分级，打通推进效率

订单簿核心线跑完后，统计和正确性都站住了，真正卡住推进速度的是调度方式和验证过重：

1. **所有假设挤在一个长对话里，越往后越容易乱**
   - **问题**：跑上十几个假设后，单会话里塞满大段编译输出、测速日志和历史尝试；AI 一边手工翻几百行日志算区间，一边维护账本，容易漏状态或口径漂移。
   - **改法**：改成**一个假设开一个干净的短会话**（从磁盘账本续接、跑完记账即退出）；同时由统一执行脚本直接输出明确裁决（通过 / 淘汰 / 预算不足）和剩余额度，不再让 AI 手工看原始日志。

2. **淘汰只要 2 分钟，落地却要半小时，重验证边际收益失衡**
   - **问题**：淘汰无效想法只要 ~2 分钟，但每落地一步都要全套重跑：220 个测速进程 + 全天回放内存越界检查（ASan/UBSan）+ 双平台 60 轮变异重编 + 慢 20–30 倍的 `callgrind` 重剖 + 重录数据底线，单步耗时 **25–30 分钟**，每小时只推进 **~1.1 个假设**。
   - **改法**：验证按成本与风险分级——ASan/UBSan 移到确认通过后才跑；小改动不再每次全量重编 60 轮变异，改在触及高风险核心逻辑或阶段收尾时全量跑；双底线和重剖改为阶段性刷新。

**实测效果（订单簿 Line 2 → Line 3 行情解码线）**：

| 指标 | 升级前（Line 2） | 升级后（Line 3 M3） |
|---|---|---|
| 会话与日志处理 | 单长会话持续累积，AI 手工看日志 | **单假设独立短会话**，脚本直出裁决 |
| 假设推进速率 | ~1.1 个/小时（落地 1 步需 25–30 分钟） | **~5.2 个/小时**（提速约 4.7 倍） |
| 实测落地表现 | 核心回放落地多步但吞吐受限 | 18 个假设落地 12 步，正常回放降 **-64.7% / -64.2%**；48 组相邻同台重测 **47 胜 1 未分辨 0 退化** |

## 6. 下一版待补的漏洞（留到下次开线前落地）

对照最新一轮订单簿实测与低延迟交易系统的真实要求，还定位出七个尚未写进现行流程的漏洞。这些内容已登记在 skill 仓库的待办清单里，暂不动现有稳定流程，下次开新优化线前再落地：

1. **只改测试文件却白跑了一整套测速**
   - **问题**：Line 3 里有几次只是补写单元测试、根本没动热路径代码，流程还是把测速全跑了一遍，白耗约 13% 预算。
   - **计划改法**：按**被测程序二进制哈希**做缓存——编译产物一个字节没变，直接跳过重复计时。

2. **测计算底线 `C` 时分支预测偏乐观**
   - **问题**：把输入缩得很小、塞进缓存反复重放时，CPU 分支预测器很快“背下”小循环规律，猜错率偏低，容易低估真实长行情里的分支猜错开销。
   - **计划改法**：在双底线规程里加上显式提醒，判读 `C` 时把分支预测失真算进去。

3. **平铺的症状对照表容易过早扎进微架构、撞上掩蔽效应**
   - **问题**：现有路由表把“CPU 热点”排在最前面，AI 容易一上来就调汇编，既漏掉外层更大的系统调用、网络 I/O 或锁等待，也会被大头开销盖住小优化（双机实战里某补丁初试仅 `+0.3 ns`，砍掉外层大开销后重测变成 `-14.2 ± 6.9 ns`）。
   - **计划改法**：改为固定顺序的**四层诊断漏斗**——第 0 层（测速可信与哈希一致）→ 第 1 层（多余工作、系统调用、I/O 与调度抖动）→ 第 2 层（锁竞争、伪共享与跨核交接）→ 第 3 层（单核按代码形态分流：流式批处理走 **Roofline**，逐条多分支走 **TMA**，无 PMU 再退回双底线 `C / D`，详见[屋顶线与自顶向下微架构分析](/zh/posts/roofline-tma-bottleneck-analysis/)）。

4. **背靠背回放掩盖线上冷缓存**
   - **问题**：离线压测让几百万条消息紧挨着连跑，CPU 会提前把下一条消息预读进来、指令缓存一直滚烫；但线上消息之间往往有空闲间隔，缓存早冷了。
   - **计划改法**：增加**带空闲间隔的冷缓存复测**，同时监控热函数代码体积有没有变胖。

5. **只看平均耗时，抓不出尾延迟尖刺**
   - **问题**：低延迟系统真正怕的是那 0.1% 突然抖成几百 ns 的慢路径（如偶尔扩容、批量触发风控），平均耗时会被 99% 正常消息彻底淹没。
   - **计划改法**：在不加埋点的快路径测速之外，配套**慢路径定向回放与单条 P99 / P99.9 尾延迟门禁**。

6. **跨核交接缺可直接落地的合同模板**
   - **问题**：跨核伪共享（`perf c2c`）、线程安全消毒器（TSan）和绑核隔离目前只停留在原则说明，开线时不能直接套用。
   - **计划改法**：升级成可直接抄进合同的标准门禁模板。

7. **代码布局漂移会造出“换次编译就消失”的假提速**
   - **问题**：哪怕源码没省掉任何工作，重新编译后指令在内存里的对齐位置变了，也可能跑出看似稳定、其实换次编译就消失的假提速；只编一份程序狂加测速轮数，反而更容易误判成真优化。
   - **计划改法**：引入双边多份随机布局变体与整线多重检验核算，详见配套研究页[性能门禁：统计建模与研究设计](/zh/projects/promotion-gate-modeling/)。
