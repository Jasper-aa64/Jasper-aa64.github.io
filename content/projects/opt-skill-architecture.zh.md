---
title: "PerfHone 0.1：架构与工作流"
date: 2026-12-30
slug: "opt-skill-architecture"
description: "PerfHone 0.1（perf-hone）如何按 L0–L3 定位瓶颈，选择 Fast/Fine 确认档位，识别主机噪声、验证关键事件，并在连续优化中恢复状态、复用计时和重测收益。"
weight: 7
toc: true
---

本文对应 [performance-optimization-skill](https://github.com/Jasper-aa64/performance-optimization-skill) 的 **PerfHone 0.1**（`perf-hone`）版。Skill 规定每一步需要哪些证据，各项目的执行器负责采集和校验。历次改动见[流程演进](/zh/projects/opt-skill-evolution/)，裁决的适用范围见[统计建模](/zh/projects/promotion-gate-modeling/)和[审计数据](https://github.com/Jasper-aa64/promotion-gate-audit)。

## 1. 问题与设计边界

1. **只看分数的循环缺什么**
   - **做法**：Agent 改代码、跑测试、跑分，比当前最好成绩快就保留，否则丢掉，然后重复。
   - **公开例子**：[auto_optimization](https://github.com/zjusharkyu/auto_optimization) 用这种循环优化一个订单簿程序，30 分钟跑了 20 轮，保留 7 个改动。其中 5 个各自只快 0.2–0.8%，记录里没有给出测量波动，所以只凭这份记录无法确认这些小幅提升。
   - **三个缺口**：
     - **正确性**：单测通常只覆盖典型输入，通过单测不等于结果没变。
     - **选择偏差**：从很多次尝试里挑最快的一次，挑中的往往带着运气；用同一份数据既挑选又下结论，提升会被高估。
     - **上下文**：把所有优化知识一次放进提示词，占掉上下文，真正相关的那几条反而不突出。

2. **三条设计原则**
   - **正确性一票否决**：输出不一致就退回，不看快了多少。
   - **新数据确认**：筛选只决定谁进入下一步，是否落地只看重新采集的确认数据。
   - **渐进式披露**：先读路由，命中信号后再读对应的一张卡片或一份规程。

3. **边界**
   - **提供什么**：流程、规则、参考规程和收敛图脚本。
   - **不提供什么**：不含通用的压测程序，也不保证一个统一的误差上限；指标、负载、正确性检查和预算都由目标项目给出。
   - **不沿用旧数字**：一个项目的命令、阈值和历史预算，不能当成另一个项目的默认值。

## 2. 仓库分层与五阶段状态机

仓库按读取时机分层，每次任务只读几个小文件：

<svg viewBox="0 0 800 388" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="SKILL.md 选择证据模式和 L0–L3 诊断路径。执行器依据只读合约运行，用 state.json、只追加的 ledger.jsonl 和原始日志恢复进度。" style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .osa-bg { fill: #fbfaf7; }
    .osa-c  { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.3; }
    .osa-m  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.8; }
    .osa-s  { fill: #e3ecf7; stroke: #5b7fa6; stroke-width: 1.6; }
    .osa-o  { fill: #f3efe6; stroke: #b8ab8c; stroke-width: 1.3; }
    .osa-hd { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .osa-t  { fill: #1c1b18; font-size: 12px; }
    .osa-d  { fill: #6b6558; font-size: 11px; }
    .osa-l  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .osa-ah { fill: #6b6558; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-c { fill: #23262c; stroke: #3f4650; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-m { fill: #2c3a1d; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-s { fill: #1f2b3a; stroke: #769ec9; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-o { fill: #2a2721; stroke: #6b6250; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-hd, :root:is([data-theme="dark"], [data-theme="black"]) .osa-t { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-d { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-l { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .osa-ah { fill: #a19caf; }
  </style>
  <defs>
    <marker id="osam1" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="osa-ah"/></marker>
  </defs>
  <rect class="osa-bg" width="800" height="388" rx="10"/>
  <text class="osa-hd" x="20" y="28">入口</text>
  <rect class="osa-o" x="20" y="42" width="190" height="62" rx="6"/>
  <text class="osa-hd" x="32" y="65">description</text>
  <text class="osa-d" x="32" y="86">适用范围与触发条件</text>
  <path class="osa-l" d="M115 104 L115 138" marker-end="url(#osam1)"/>
  <text class="osa-d" x="124" y="125">触发</text>
  <rect class="osa-m" x="20" y="140" width="190" height="126" rx="8"/>
  <text class="osa-hd" x="32" y="164">SKILL.md</text>
  <text class="osa-t" x="32" y="188">L0–L3 诊断漏斗</text>
  <text class="osa-t" x="32" y="210">三种证据模式</text>
  <text class="osa-t" x="32" y="232">合约与停止规则</text>
  <text class="osa-d" x="32" y="253">落地前检查</text>
  <text class="osa-hd" x="290" y="28">按条件读取</text>
  <rect class="osa-s" x="290" y="42" width="220" height="98" rx="8"/>
  <text class="osa-hd" x="302" y="65">瓶颈卡片（博客）</text>
  <text class="osa-t" x="302" y="87">按 signal: 一行检索</text>
  <text class="osa-t" x="302" y="107">信号 / 成因 / 修法 / 验证</text>
  <text class="osa-d" x="302" y="127">命中哪张读哪张</text>
  <rect class="osa-s" x="290" y="154" width="220" height="118" rx="8"/>
  <text class="osa-hd" x="302" y="177">参考规程 references/</text>
  <text class="osa-t" x="302" y="199">floors · splitting-machines</text>
  <text class="osa-t" x="302" y="219">decision-rule · evidence</text>
  <text class="osa-t" x="302" y="239">continuous-line · convergence</text>
  <text class="osa-d" x="302" y="260">low-latency · 低延迟检查</text>
  <rect class="osa-c" x="290" y="286" width="220" height="82" rx="8"/>
  <text class="osa-hd" x="302" y="309">项目适配说明</text>
  <text class="osa-t" x="302" y="331">入口、锁、裁决标签、已知陷阱</text>
  <text class="osa-d" x="302" y="352">放在目标项目自己的仓库里</text>
  <path class="osa-l" d="M210 203 L250 203"/>
  <path class="osa-l" d="M250 91 L250 327"/>
  <path class="osa-l" d="M250 91 L288 91" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M250 213 L288 213" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M250 327 L288 327" marker-end="url(#osam1)"/>
  <text class="osa-hd" x="590" y="28">一条优化线的磁盘状态</text>
  <rect class="osa-o" x="590" y="42" width="190" height="82" rx="8"/>
  <text class="osa-hd" x="602" y="65">只读合约 contract</text>
  <text class="osa-t" x="602" y="87">授权、规则、固定的提交号</text>
  <text class="osa-d" x="602" y="108">修改只能追加，注明日期</text>
  <rect class="osa-m" x="590" y="138" width="190" height="82" rx="8"/>
  <text class="osa-hd" x="602" y="161">state.json</text>
  <text class="osa-t" x="602" y="183">阶段、预算、下一步</text>
  <text class="osa-d" x="602" y="204">原子替换，自动重载</text>
  <rect class="osa-c" x="590" y="234" width="190" height="62" rx="8"/>
  <text class="osa-hd" x="602" y="257">ledger.jsonl</text>
  <text class="osa-d" x="602" y="279">逐事件追加，不覆写</text>
  <rect class="osa-c" x="590" y="310" width="190" height="58" rx="8"/>
  <text class="osa-hd" x="602" y="333">原始日志</text>
  <text class="osa-d" x="602" y="354">每次运行一个目录</text>
  <path class="osa-l" d="M510 213 L550 213"/>
  <path class="osa-l" d="M550 83 L550 339"/>
  <path class="osa-l" d="M550 83 L588 83" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M550 179 L588 179" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M550 265 L588 265" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M550 339 L588 339" marker-end="url(#osam1)"/>
</svg>

一条优化线按五个阶段推进，每次落地后回到阶段 2：

<svg viewBox="0 0 800 342" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="合约验收、L0–L3 诊断、形成假设、Fast/Fine 确认与按改动检查。落地后更新基线，停止时按模式复测首尾或全链。" style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <defs>
    <marker id="osam2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="osa-ah"/></marker>
  </defs>
  <rect class="osa-bg" width="800" height="342" rx="10"/>
  <path class="osa-l" d="M556 62 L556 34 L244 34 L244 60" marker-end="url(#osam2)"/>
  <text class="osa-d" x="400" y="26" text-anchor="middle">落地后更新基线，复核热点证据</text>
  <rect class="osa-o" x="20" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="32" y="85">1 合约与验收</text>
  <text class="osa-t" x="32" y="107">先固定条件</text>
  <text class="osa-d" x="32" y="126">再验收测量入口</text>
  <rect class="osa-s" x="176" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="188" y="85">2 定位耗时</text>
  <text class="osa-t" x="188" y="107">L0–L3 诊断漏斗</text>
  <text class="osa-d" x="188" y="126">按需测 C/D</text>
  <rect class="osa-s" x="332" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="344" y="85">3 形成假设</text>
  <text class="osa-t" x="344" y="107">查卡片或直出假设</text>
  <text class="osa-d" x="344" y="126">一次一个假设</text>
  <rect class="osa-m" x="488" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="500" y="85">4 改动与裁决</text>
  <text class="osa-t" x="500" y="107">Fast/Fine 确认</text>
  <text class="osa-d" x="500" y="126">按改动触发检查</text>
  <rect class="osa-o" x="644" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="656" y="85">5 停止与重测</text>
  <text class="osa-t" x="656" y="107">常规 v0 vs v_final</text>
  <text class="osa-d" x="656" y="126">Paper/Audit v0..vk</text>
  <path class="osa-l" d="M156 100 L174 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M312 100 L330 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M468 100 L486 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M624 100 L642 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M530 138 L530 164 L400 164 L400 140" marker-end="url(#osam2)"/>
  <text class="osa-d" x="390" y="168" text-anchor="end">未落地：换下一个假设</text>
  <path class="osa-l" d="M590 138 L590 196" stroke-dasharray="4 3"/>
  <text class="osa-d" x="600" y="168">停止规则触发才进入阶段 5</text>
  <rect class="osa-c" x="20" y="196" width="760" height="126" rx="8"/>
  <text class="osa-hd" x="34" y="219">阶段 4 · 确认通过后、落地前，在待落地代码树上按改动触发检查</text>
  <rect class="osa-m" x="34" y="234" width="136" height="72" rx="6"/>
  <text class="osa-hd" x="46" y="257">正确性门禁</text>
  <text class="osa-d" x="46" y="276">单测和回放</text>
  <text class="osa-d" x="46" y="293">停表后比终态哈希</text>
  <rect class="osa-s" x="190" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="202" y="257">筛选</text>
  <text class="osa-d" x="202" y="276">少量轮次</text>
  <text class="osa-d" x="202" y="293">只看方向</text>
  <rect class="osa-s" x="336" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="348" y="257">确认</text>
  <text class="osa-d" x="348" y="276">Fast/Fine 固定轮数</text>
  <text class="osa-d" x="348" y="293">看整个区间</text>
  <rect class="osa-s" x="482" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="494" y="257">护栏指标</text>
  <text class="osa-d" x="494" y="276">内存、尾延迟等</text>
  <text class="osa-d" x="494" y="293">独立定样本量</text>
  <text class="osa-hd" x="640" y="251">接受</text>
  <text class="osa-d" x="694" y="251">落地</text>
  <text class="osa-hd" x="640" y="275">拒绝</text>
  <text class="osa-d" x="694" y="275">退回或放弃</text>
  <text class="osa-hd" x="640" y="299">未确认</text>
  <text class="osa-d" x="694" y="299">不等于无效</text>
  <path class="osa-l" d="M170 270 L188 270" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M316 270 L334 270" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M462 270 L480 270" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M608 270 L632 270" marker-end="url(#osam2)"/>
</svg>

1. **按读取时机分层**
   - **始终在上下文里**：只有一句 `description`，用来判断要不要触发。
   - **触发后读**：`SKILL.md`，内容是范围划分、证据模式、L0–L3 诊断、合约条目和落地规则。
   - **文献索引。** 0.1 的 `SKILL.md` 共 272 行。[`references/literature.md`](https://github.com/Jasper-aa64/performance-optimization-skill/blob/main/references/literature.md) 按机制列出 25 篇学术文献。
   - **条件成立才读**：一份参考规程、项目适配说明、博客里的一节，或者一张瓶颈卡片。
   - **很少读**：卡片背后的原理文章和原始实验记录。

2. **瓶颈卡片和 Skill 分开维护**
   - **位置**：卡片放在博客的 `content/bottlenecks/`，每张一个文件，汇总在[瓶颈速查表](/zh/ref/bottlenecks/#lookup)。
   - **检索**：每张卡片有一行 `signal:`，写明在 profile 或源码里看到什么算命中；检索只扫这一行。
   - **扩展与复盘闭环**：新增一类瓶颈就新增一个文件，速查表自动多一行，`SKILL.md` 不用改；一条优化线复盘时，把“无卡落地但具有通用性”的常见模式沉淀成新卡片，项目特有的改法则留在项目文档里。
   - **约束与放行**：命中已有卡片时先读卡片再改代码，不凭记忆修；**卡片并不要求囊括所有瓶颈**——未命中的项目特例或新思路可以直接按证据提出假设（账本记 `card=none`），走同一套正确性门禁与新数据确认。

3. **五个阶段**
   - **合约与验收。** 固定负载、指标、构建、主机、允许的改动、检查、预算和停止条件。测量入口先通过验收，再使用测量结果。
   - **定位耗时。** 从 L0 开始，根据已有证据选择 L1–L3 中仍需排查的层。
   - **形成假设。** 结合剖析、源码和命中的卡片，解释一项可能省掉的开销。
     - **两步候选。** 开线可选，预先声明准备重构和依赖它的提速。准备步骤只在本地验正确性。两步计两份补丁成本，组合相对上次落地版本确认，一起落地或放弃，有效失败计一次 miss。
   - **改动与裁决。** 先核对输出，再筛选变体，最多选一个用新样本确认并核对护栏。落地前在待落地代码树上执行所需检查。
   - **停止与重测。** 每次落地都更新基线。触发停止条件后，按合约比较首尾或交错重测全链。

4. **三种证据模式**
   - **Core** 是默认模式，用初版和终版的对比衡量总变化。
   - **Paper/Audit** 额外要求冻结导出、双方随机化布局、预先制定跨确认的多重检验方案，并用全链复测做逐步归因。
   - **Low-Latency** 可以叠加在前两种模式上。要对生产低延迟、尾部或跨核性能下结论，必须补齐对应检查，否则结论只限实测负载。

## 3. 诊断与两条下限

1. **按 L0–L3 诊断漏斗选择检查**

   L0 必做。后面从第一个仍可能限制性能的层级入手，已有证据排除的层可以跳过。函数采样占比高，也可能包含等待内存的时间。

   | 层级 | 要确认的问题 | 先看哪些证据 |
   |---|---|---|
   | L0 测量可信度 | 两边是否完成了约定的工作？ | 计时边界、构建身份、重置、A/A 噪声、灵敏度、输出一致性和负载差异 |
   | L1 架构、系统与 I/O | 是否重复计算或阻塞？ | 各阶段墙钟与 CPU 时间、系统调用、网络等待和调度抖动 |
   | L2 并发与跨核 | 加核后吞吐为什么上不去？ | 队列深度、锁等待、伪共享和跨核交接成本 |
   | L3 单核 | 受限于吞吐还是延迟？ | [流式吞吐用 Roofline，控制流和延迟用 TMA](/zh/posts/roofline-tma-bottleneck-analysis/)。没有 PMU 时按需测 C/D。 |

2. **`perf` 逐层下钻**
   - **顺序**：先 `perf stat` 看比例，再 `perf report` 找函数，对采样占比不低于 20% 的函数做 `perf annotate`。命令和读法见 [perf 专题](/zh/posts/low-latency-perf-profiling/#commands)。
   - **跨核争用**：用 [`perf c2c`](/zh/posts/low-latency-perf-profiling/#c2c) 定位到缓存行，再看行内偏移。
   - **计数器缺失**：`<not supported>` 或 0 表示读不到，不表示没有开销；这时改用 `cpu-clock` 采样。
   - **动手前先估上限**：先算出热点占端到端指标的多少，这就是改动最多能省下的时间。

3. **按需测量 C 和 D 两条经验下限**
   - **何时测。** 只有选下一个假设、解释失败或按合约判断能否停止时才需要测。开线和每次落地都不强制重测。
   - **计算探针 C。** 保持每项工作量，把工作集缩到缓存能容纳。分支历史重复会让预测更容易，导致 C 偏低。可以保持数据驻留，换输入顺序复核。
   - **数据探针 D。** 保留读写地址与顺序，把读取值计入校验和，并在汇编里确认访存仍在。去掉地址依赖会增加内存级并行度（MLP），导致 D 偏低。
   - **同场比较。** 实际版本 T 和 C、D 在同一场等次数交错运行，穿插短 A/A 检查，报告各自区间。

     | 读数 | 下一步查什么 |
     |---|---|
     | C 远小于 T，D 接近 T | 数据搬运和依赖加载 |
     | C 接近 T，D 远小于 T | 计算与控制流 |
     | T 接近 C + D | 计算和访存等待能否更多重叠 |
     | C + D 远小于 T | 同步、计时边界或探针丢掉的依赖 |

   - **有效范围。** `max(C, D)` 只供当前版本参考。改变布局、访问字节数或核数后，旧估计失效。估计过期、精度不足或存在混杂时，停用下限停止规则。

4. **一台机器做不全时，按能力分工**

   | 工作 | 放在哪 | 回答什么 |
   |---|---|---|
   | 输出比对 | 用到的每一台 | 跑的是不是同一个程序 |
   | 指令计数（callgrind） | 任意一台，虚拟机也行 | 有没有少做工作，少在哪 |
   | 计时 | 最安静的一台，通常是物理机 | 有没有变快 |
   | 硬件计数器 | 能读到的那台 | 剩下的时间为什么花掉 |

   - **不跨机器运算**：不同机器的耗时不相减、不平均，只比较方向和大致幅度。
   - **计数不决定落地**：减少工作的候选按省下的指令数排序；减少等待的候选直接计时，因为指令数反映不出等待。
   - **最后复核**：最终版本在最接近生产环境的机器上再查一次。

## 4. 正确性门禁与统计裁决

1. **先证明测量入口可靠**
   - **A/A**：同一份构建当作两个版本对跑，差值的区间应当包含 0。
   - **构建身份。** 每次构建和每个测量臂登记可执行文件 SHA-256。相同摘要只算一次构建。
   - **灵敏度**：故意放慢一个事先声明的幅度，测量必须能检出。
   - **被测路径就是被检路径**：停表之后对最终状态算校验和，正确性检查那次运行和计时的每个版本都必须相等；否则检查的可能是计时器没有覆盖到的代码。

2. **按改动触发正确性检查**

   逐字段按顺序比较输出，独立核算累计状态，检查中间极值和丢弃的更新。瞬时错误可能在停表前消失。下表同时命中多行时按最严格的要求执行。

   | 触发条件 | 必做检查 |
   |---|---|
   | 开线 | 原版先通过，再跑全部行为变异体。另加一个已知错误验证 Sanitizer 确实生效。 |
   | 候选计时前 | 构建、单测、差分 Fuzz、对照回放。空跑全部变异规则检查适用性，不编译变异体。核对每臂停表后的终态哈希。 |
   | 普通改动确认后 | 运行受影响不变量对应的变异体，包含间接调用方和共享状态。 |
   | 改动判定基准、测试框架、数据表示或不变量 | 跑受影响的整套变异测试。测量入口有变化就重新验收。 |
   | 最终验收和合并前 | 在待合并的确切代码树上全量跑正确性、Sanitizer 和变异测试，不用缓存。 |

   - **事件覆盖。** 差分 Fuzz 用同键连续操作模板，预设每种关键事件的完整序列命中下限。覆盖不足记 `INFRA`，结果错误记 `FAIL`。
   - **行为锚点。** 每类风险保留一个核心故障。只有指定检查检出注入错误才记 `KILLED`。规则失效、编译失败或超时均记 `INFRA`。迁移失效规则，漏检后复核受影响的历史版本。
   - **Mull（可选）。** 落地前按 `git diff` 对改动行做增量 LLVM IR 变异。
   - **Alive2（可选）。** 对纯局部改写检查有界双向等价和新增未定义行为。
   - **Sanitizer。** 确认通过后、落地前，在待落地代码树上跑一次。只有低风险改动才可用短子集。涉及下标、溢出、解析、原始缓冲区、别名、对齐或生命周期时，必须用 ASan/UBSan 回放完整代表性负载并检查边界。
   - **并发。** 任何模式下，涉及并发都要用真实线程带载完整回放，并单独用 TSan 或等效工具检查。发现问题就阻止落地，修复后重新独立确认。

3. **筛选和确认分开**
   - **筛选**：起点是 6 轮，只看方向，可以宽松；筛选数据不并入确认。
   - **每个假设最多一个变体进入确认**：只送筛选里最好的那个；多送几个，等于让同一个想法多几次靠运气落地的机会。
   - **确认区间**：每轮新旧版本各跑一次，轮内顺序随机，$d$ 为候选减基线的差值，$n$ 为轮数，$s_d$ 为差值的标准差：

     $$\bar{d} \pm t_{0.975,\,n-1}\,\frac{s_d}{\sqrt{n}}$$

   - **轮数事先定好**：$\delta$ 是希望检出的最小效果，$s_d$ 取各场 A/A 里最大的一个，约 80% 的概率能检出：

     $$n \approx \left(\frac{2.8\,s_d}{\delta}\right)^2$$

   - **$\delta$ 不是落地门槛**：它只决定跑多少轮；结果接近时也不临时加轮。
   - **Fast / Fine 两档确认。** 采用两档时，筛选前声明各档的最小可检出效果和覆盖全部情况的选档规则。用相关 A/A 场次中最大的标准差固定两档轮数，分别用已知减速验证灵敏度。符合大幅提升条件用 Fast，小幅或拿不准的用 Fine。第一对新样本前锁定档位，没通过或未分辨就结束，不加轮、不重试、不换档。
   - **护栏独立定样本量。** 按各自波动和需要检出的超容差退化幅度定轮数。同场采足，即使主指标选 Fast 也不缩减。
   - **主机噪声。** 筛选或确认结束时，若配对标准差达到开线阈值（如开场 A/A 标准差与计时分辨率较大者的 3 倍），用同一基线程序另测两对 A/A。
     - **两对绝对差都达到阈值。** 记 `INFRA / HOST_NOISY`，作废并暂停，计成本不计 miss。
     - **任一对低于阈值。** 按原规则判，区间宽本身不构成重试理由。

4. **三种结果**
   - **接受**：整个区间都在更快一侧，并且所有检查和护栏都通过。
   - **拒绝**：整个区间都在更慢一侧，或者正确性、护栏有一项不通过。
   - **未确认**：区间包含 0。含义是“在这个分辨率下没有确认”，不是“没有效果”。

5. **一次裁决读多个区间**
   - **任意一个就能触发结论**：例如四个负载的 A/A 检查，有一个区间不含 0 就算不通过。$m$ 个区间各自的置信度提高到 $1 - 0.05/m$（Bonferroni 校正），$m = 4$ 时是 98.75%。不校正的话，四个独立区间误触发的概率约 19%。
   - **必须全部成立**：例如要求每个目标负载都更快。各自保持 95%，误落地的概率不会上升，但检出概率会相乘：两个独立负载各 80%，同时通过只有 64%，所以要在筛选前预留更多配对轮数。

6. **护栏指标带容差**
   - **范围**：内存、启动时间、其他线程的 CPU、吞吐、分布的另一侧尾部。
   - **判定**：整个区间都超出容差、落在更差一侧，才算不通过。
   - **未声明容差的护栏只报告。** 峰值 RSS 默认只报告。显式要求限制增长时，取相对容差与绝对下限的较大值，例如 `max(基线 RSS × 5%, 1 MiB)`。

7. **两条解释上的限制**
   - **负载距离按主要成本分别写**：测试负载可能在一项上更接近生产、在另一项上更远，所以不笼统地写“更接近生产”。
   - **布局归因**：提升小于实测的布局波动时，只能写“这一份二进制更快”，不能归因到源码改动。同一份二进制跑再多轮也压不掉这项偏差，推导和仿真见[支柱一](/zh/projects/promotion-gate-modeling/#2-支柱一代码布局混淆与增轮数反增假落地)。

8. **低延迟检查（`references/low-latency.md`）**
   - **到达节奏。** 按预定间隔和突发模式发消息，不等上一条完成。记录迟到、队深与丢弃。空闲间隔和冷缓存分开测，核实缓存驱逐效果，对比两份发布构建的热点函数字节数。
   - **尾延迟。** 单独强制触发罕见慢路径。端到端延迟从计划到达时刻算起，包含排队。逐轮配对比较 P99 和 P99.9，分别定护栏样本量并报告区间，精度不够就保留未决。
   - **跨核交接。** 两端绑核，记录拓扑与流量，竞争下核对载荷与顺序。单独跑 TSan，平台支持时用 `perf c2c` 查共享缓存行。

## 5. 连续优化线与版本管理

1. **开场一次授权**
   - **固定的内容**：生成补丁的模型和推理强度、总预算、候选上限、留给最终重测的部分、允许的改动、筛选与确认规则、停止规则。
   - **授权之后**：在范围内连续推进，不逐条请示；更换模型或扩大范围才需要重新确认。

2. **合约单独成文**
   - **只读**：签署后不重写；后来的修改作为修订追加，注明日期和来源，只对之后新开的候选生效。
   - **固定版本。** 日常直接记录 Skill、裁决器和博客卡片的版本。Core 可选冻结导出，Paper/Audit 必须保留 Skill 和博客的冻结导出。
   - **覆盖默认规则**：合约与默认停止规则不同的地方，要在第一个候选之前逐条写明；没写明的仍按默认执行。

3. **磁盘状态、连续会话与统一执行器**
   - **默认保持长会话。** 使用原生自动压缩。压缩或中断后，执行器在下一步前自动重载状态，核对合约、当前代码、候选差异、账本末尾、预算和未完成的产物。不一致就停。未完成的运行照计成本，从最后验证通过的阶段恢复。
   - **跨主机统一执行四条规则**，临时命令也遵守。
     - 核对合约、基线、候选、负载和实际构建的身份。
     - 检查阶段顺序、主机独占锁、总预算和收尾预留。
     - 自动保存裁决、证据路径和成本，原子替换 `state.json`，每次事件都追加到 `ledger.jsonl`，包括失败尝试。
     - 进入下一步或落地前拒绝过期、不完整的记录。
   - **只精简标准输出。** 完整日志留在磁盘，返回 `PASS`、`FAIL` 或 `INFRA` 和日志路径，失败附首个错误。环境故障计成本，不计候选淘汰或变异检出。状态大小、源码、反汇编和历史记录都没有硬性限额。用 `scripts/line_state.py` 的 `find --limit 0` 查看全部匹配项。
   - **基线缺陷。** 单独登记复现证据，修复与优化补丁分开。
   - **完整键匹配才复用计时。** 只改测试时，限同一候选已完成的运行，并记录原运行编号。以下字段缺失或改变就重测。
     - 双方被测二进制哈希、基线版本、输入、种子、到达节奏和重置方式。
     - 实际加载的运行时依赖、环境与实测主机配置。
     - 测试框架、裁决器、测量阶段和完整生效合约。
   - **新数据要求。** 缓存不计作新样本，不能代替新候选确认、收尾重测或待落地代码树上的正确性验证。
   - **工具配置可选。** `PreToolUse` 钩子可以把命令转到统一入口。三个等长路径的工作树（`base`、`cand`、`mut`）可以隔离改动。普通分支也能用，只要隔离变异副本，计时期间不在测速机上编译或跑变异。

4. **基线随落地前移**
   - **落地前**，对照最近一次落地版本筛选和确认，在待落地代码树上执行第 4 节按改动触发的检查。
   - **落地后**，更新热点证据，按需跑 `callgrind` 和 C/D 探针。旧基线上的筛选结果作废，剩余候选放弃或迁到新基线上重新筛选。

5. **停止规则**
   - **预算**：正常情况下由预算结束这条线。
   - **连续 N 个假设没有落地**：按假设计数，不按补丁计数，同一想法的几个变体只算一次。
   - **接近下限**：仅当布局、访问字节数和核数固定，探针假设成立且当前测量足够精确时才启用。
   - **关闭一个方向**：要有实测证明这个方向本身有避不开的成本；一个实现失败，只关闭这个实现。

6. **最终重测与收敛图**
   - **最终验收。** 先对最终代码树全量检查，不用缓存。没有落地就报告基线未变、没有收益。
   - **日常重测。** 用预留预算在同一台机器、代表性负载上随机配对重测 `v0` 和 `v_final`，报告总变化的区间与护栏。首尾对比不能逐步归因，也不能排除中间回退。
   - **Paper/Audit。** 在同一场交错重测 `v0..vk`，逐步归因并画收敛图。所有落地版本都保留，包括变慢和未分辨的步骤。其他候选单列，不能把不同场次的确认结果拼成曲线。

## 6. 案例概览

1. **CppCon CacheLatency 双模型盲测**
   - **设置**：公开的行情触发定价程序，每个行情事件重算 64 个期权。Claude Opus 5.5 和 DeepSeek V4.1 Flash 使用同一份授权、同一版 Skill 和同一台虚拟机，都没有看过演讲者的答案。
   - **结果**：两条线分别落地 4 步和 6 步，单事件耗时的中位数下降 66% 和 63%。同场重测中，两个最终版本比演讲者的参考版本快 27.0%（95% 区间 25.1–28.8%）和 22.4%（20.2–24.7%），只对这台机器成立。
   - **正确性**：参考版本在 15 次运行里都没有通过逐位比对，原因是同一期权重复出现时会丢更新。
   - **暴露的问题**：两条线都只用了 8 小时预算里的不到 1 小时，计数规则先触发；耗时转为等数据以后，没有卡片可以匹配。后来停止规则改为按假设计数，等数据的情况直接路由到内存专题。

2. **行情回调的连续优化线**
   - **设置**：C++ 行情接收程序的逐包回调，机器没有硬件计数器，每次运行回放约 20 万个包。
   - **结果**：6 个假设落地 5 个；中位数从 120.2 降到 93.5 ns（−22%），p99 从 1189.8 降到 616 ns（−48%）。
   - **没有复现的步骤**：同场重测里，有两处更早落地的提升没有复现，仍留在收敛图上。

3. **冻结的 v0.1 审计（`fmt 12.1.0`）**
   - **空对照**：30 组严格 A/A，误收 0 组；每组两边是字节相同的二进制，所以没有覆盖布局差异。
   - **真实候选**：唯一的候选测得 +6.515%，按当时的规则记为 `accepted_noisy_single`：只作为证据保留，还需要独立确认。
   - **状态**：代码和数据已冻结，用来复现当时的结论，不按新规则改写。

4. **`szse-orderbook` 订单簿连续优化线（2026-12）**
   - **对象**：[深交所订单簿](/zh/projects/orderbook-structure/)核心建簿路径（`ArrayBook`、`OrderStore`、`BookBuilderSZ`、`PriceCageSZ`），按单股稀疏（主指标）与稠密（护栏）双负载测试，预算 4,000 进程（实耗 3,966）。
   - **结果**：19 个假设落地 12 个提交（`30637d0`）。13 版本同场交错复测（780 进程，95% 配对区间）：
     - 稀疏：`000001` 从 `35.57` 降至 `10.47 ns/条`（`−70.6%`），`300750` 从 `42.64` 降至 `14.14 ns/条`（`−66.8%`）；其中 v1（按对象池大小建委托号哈希表，内存降 `50.7% / 39.7%`）受单股缓存热启动放大，不能直接套用到全频道。
     - 稠密护栏：`000001` 从 `16.66` 降至 `10.13 ns/条`（`−39.2%`），`300750` 从 `23.30` 降至 `14.14 ns/条`（`−39.3%`）。
   - **暴露的问题与方法论收益**：
     - 13 版本无一步回退，但单步曾确认的 v4 在 4 组终测中均未分辨（主要作为 v5 降 `1.90 ns` 的前置骨架），v6 在 `300750` 稀疏上未分辨，均如实留在链上。
     - 变异测试随落地从 30 扩至单测与回放各 **131 个**（0 失效、100% 击杀），中途拦下 2 次 `MUTANTS_FAIL`，还顺带挖出随机对拍中“集合竞价使盘口持续交叉导致隐藏价格笼子单从未释放”的历史漏洞。
     - 引入统一执行器、分层变异与按需探针后，每小时验证的假设数从 `1.1` 增至 `3.9`。
     - 强制把上下文上限定为 `150k` 时，243 次调用触发 18 次压缩，耗时 27.5 分钟。按两倍计费的缓存写入占等价 token 成本的 `50.4%`。
     - 收尾换用 `300k` 新会话并排除 `/runs/` 后，49 次调用未触发压缩，缓存写入占比为 `31.2%`。两段会话执行的任务不同。

5. **这些案例还没有验证什么**
   - **计时复用。** 这些实验早于 PerfHone 0.0，无法量化完整键校验和失效重测之后能省多少时间。
   - **状态恢复。** 只统计压缩次数，无法判断自动重载后有多少次从正确阶段恢复。
   - **确认分档。** Fast/Fine 还要和单档确认做对照，比较成本和漏检的提升。
   - **会话策略。** 连续会话和轮换会话要匹配负载、起始版本、模型设置、预算和执行器。仅凭 Line 3 分不出轮换的作用。
   - **研究范围。** `KNOWN_GAPS.md` 保留了会话对照、布局漂移与整线推断问题。实验设计见[门禁统计建模](/zh/projects/promotion-gate-modeling/)。
