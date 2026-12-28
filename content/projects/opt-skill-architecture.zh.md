---
title: "性能优化 Skill：架构与工作流"
date: 2026-12-24
slug: "opt-skill-architecture"
description: "一套给 Coding Agent 用的性能优化工程框架：仓库怎么分层、五个阶段怎么衔接、没有硬件计数器时怎么诊断、正确性门禁和统计裁决怎么定，以及一条连续优化线怎么授权、记账、停止和重测。"
weight: 7
toc: true
---

这一页讲性能优化 Skill 的架构和工作流，内容对应公开仓库 [performance-optimization-skill](https://github.com/Jasper-aa64/performance-optimization-skill) 的 `e4d041a` 版本；研究综述、裁决脚本和冻结的实验数据在 [promotion-gate-audit](https://github.com/Jasper-aa64/promotion-gate-audit)。这套流程如何从最初的朴素 AI 循环一步步演进到当前版本，见[性能优化 Skill：流程演进](/zh/projects/opt-skill-evolution/)；裁决规则背后的统计模型、误差来源和下一步实验，见配套的[性能门禁：统计建模与研究设计](/zh/projects/promotion-gate-modeling/)。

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

<svg viewBox="0 0 800 388" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="性能优化 Skill 的分层结构。左列是触发描述和 SKILL.md 路由；中列是按条件读取的瓶颈卡片、参考规程和项目适配说明；右列是一条优化线在磁盘上的文件：只读合约、每步重写的 ledger.md、只追加的 candidates.tsv 和原始记录。SKILL.md 按条件指向中列，中列的规则约束右列；上下文重置后从 ledger.md 恢复。" style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="osa-d" x="32" y="86">一句话，始终在上下文里</text>
  <path class="osa-l" d="M115 104 L115 138" marker-end="url(#osam1)"/>
  <text class="osa-d" x="124" y="125">触发</text>
  <rect class="osa-m" x="20" y="140" width="190" height="126" rx="8"/>
  <text class="osa-hd" x="32" y="164">SKILL.md</text>
  <text class="osa-t" x="32" y="188">症状 → 第一步证据</text>
  <text class="osa-t" x="32" y="210">手里有什么 → 读哪一份</text>
  <text class="osa-t" x="32" y="232">合约、落地与停止规则</text>
  <text class="osa-d" x="32" y="253">只做路由，不展开细节</text>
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
  <text class="osa-d" x="302" y="260">每份独立成文，条件成立才读</text>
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
  <text class="osa-hd" x="602" y="65">合约（只读）</text>
  <text class="osa-t" x="602" y="87">授权、规则、固定的提交号</text>
  <text class="osa-d" x="602" y="108">修改只能追加，注明日期</text>
  <rect class="osa-m" x="590" y="138" width="190" height="82" rx="8"/>
  <text class="osa-hd" x="602" y="161">ledger.md</text>
  <text class="osa-t" x="602" y="183">落地链、预算、下一步</text>
  <text class="osa-d" x="602" y="204">每步重写；中断后从这里恢复</text>
  <rect class="osa-c" x="590" y="234" width="190" height="62" rx="8"/>
  <text class="osa-hd" x="602" y="257">candidates.tsv</text>
  <text class="osa-d" x="602" y="279">每个候选一行，只追加</text>
  <rect class="osa-c" x="590" y="310" width="190" height="58" rx="8"/>
  <text class="osa-hd" x="602" y="333">原始记录</text>
  <text class="osa-d" x="602" y="354">每次运行一个目录</text>
  <path class="osa-l" d="M510 213 L550 213"/>
  <path class="osa-l" d="M550 83 L550 339"/>
  <path class="osa-l" d="M550 83 L588 83" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M550 179 L588 179" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M550 265 L588 265" marker-end="url(#osam1)"/>
  <path class="osa-l" d="M550 339 L588 339" marker-end="url(#osam1)"/>
</svg>

一条优化线按五个阶段推进，每次落地后回到阶段 2：

<svg viewBox="0 0 800 342" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="五阶段状态机。一，合约与验收；二，定位耗时；三，匹配瓶颈；四，改动与裁决；五，停止与重测。阶段四落地后，新版本成为基线并回到阶段二重新剖析；未落地则回到阶段三换下一个假设；停止规则触发后进入阶段五。下方展开阶段四：正确性门禁、筛选、确认、护栏指标，得到接受、拒绝、未确认三种结果。" style="display:block;width:800px;max-width:100%;height:auto;margin:1em auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <defs>
    <marker id="osam2" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" class="osa-ah"/></marker>
  </defs>
  <rect class="osa-bg" width="800" height="342" rx="10"/>
  <path class="osa-l" d="M556 62 L556 34 L244 34 L244 60" marker-end="url(#osam2)"/>
  <text class="osa-d" x="400" y="26" text-anchor="middle">落地：新版本成为基线，重新剖析</text>
  <rect class="osa-o" x="20" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="32" y="85">1 合约与验收</text>
  <text class="osa-t" x="32" y="107">先固定条件</text>
  <text class="osa-d" x="32" y="126">再验收测量入口</text>
  <rect class="osa-s" x="176" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="188" y="85">2 定位耗时</text>
  <text class="osa-t" x="188" y="107">墙钟对 CPU 时间</text>
  <text class="osa-d" x="188" y="126">perf / 两条下限</text>
  <rect class="osa-s" x="332" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="344" y="85">3 形成假设</text>
  <text class="osa-t" x="344" y="107">查卡片或直出假设</text>
  <text class="osa-d" x="344" y="126">复盘可沉淀新卡片</text>
  <rect class="osa-m" x="488" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="500" y="85">4 改动与裁决</text>
  <text class="osa-t" x="500" y="107">一次只验证一件事</text>
  <text class="osa-d" x="500" y="126">展开见下</text>
  <rect class="osa-o" x="644" y="62" width="136" height="76" rx="8"/>
  <text class="osa-hd" x="656" y="85">5 停止与重测</text>
  <text class="osa-t" x="656" y="107">全部版本交错运行</text>
  <text class="osa-d" x="656" y="126">画收敛图</text>
  <path class="osa-l" d="M156 100 L174 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M312 100 L330 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M468 100 L486 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M624 100 L642 100" marker-end="url(#osam2)"/>
  <path class="osa-l" d="M530 138 L530 164 L400 164 L400 140" marker-end="url(#osam2)"/>
  <text class="osa-d" x="390" y="168" text-anchor="end">未落地：换下一个假设</text>
  <path class="osa-l" d="M590 138 L590 196" stroke-dasharray="4 3"/>
  <text class="osa-d" x="600" y="168">停止规则触发才进入阶段 5</text>
  <rect class="osa-c" x="20" y="196" width="760" height="126" rx="8"/>
  <text class="osa-hd" x="34" y="219">阶段 4 展开</text>
  <rect class="osa-m" x="34" y="234" width="136" height="72" rx="6"/>
  <text class="osa-hd" x="46" y="257">正确性门禁</text>
  <text class="osa-d" x="46" y="276">逐位比对、变异检查</text>
  <text class="osa-d" x="46" y="293">Sanitizer 构建</text>
  <rect class="osa-s" x="190" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="202" y="257">筛选</text>
  <text class="osa-d" x="202" y="276">少量轮次</text>
  <text class="osa-d" x="202" y="293">只看方向</text>
  <rect class="osa-s" x="336" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="348" y="257">确认</text>
  <text class="osa-d" x="348" y="276">新数据、轮数固定</text>
  <text class="osa-d" x="348" y="293">看整个区间</text>
  <rect class="osa-s" x="482" y="234" width="126" height="72" rx="6"/>
  <text class="osa-hd" x="494" y="257">护栏指标</text>
  <text class="osa-d" x="494" y="276">内存、尾延迟等</text>
  <text class="osa-d" x="494" y="293">各有容差</text>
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
   - **触发后读**：`SKILL.md`，内容是范围划分、症状路由、合约条目和落地规则。
   - **条件成立才读**：一份参考规程、项目适配说明、博客里的一节，或者一张瓶颈卡片。
   - **很少读**：卡片背后的原理文章和原始实验记录。

2. **瓶颈卡片和 Skill 分开维护**
   - **位置**：卡片放在博客的 `content/bottlenecks/`，每张一个文件，汇总在[瓶颈速查表](/zh/ref/bottlenecks/#lookup)。
   - **检索**：每张卡片有一行 `signal:`，写明在 profile 或源码里看到什么算命中；检索只扫这一行。
   - **扩展与复盘闭环**：新增一类瓶颈就新增一个文件，速查表自动多一行，`SKILL.md` 不用改；一条优化线复盘时，把“无卡落地但具有通用性”的常见模式沉淀成新卡片，项目特有的改法则留在项目文档里。
   - **约束与放行**：命中已有卡片时先读卡片再改代码，不凭记忆修；**卡片并不要求囊括所有瓶颈**——未命中的项目特例或新思路可以直接按证据提出假设（账本记 `card=none`），走同一套正确性门禁与新数据确认。

3. **五个阶段**
   - **阶段 1，合约与验收**：开跑前写下指标、负载、编译配置、机器状态、允许的改动、正确性检查、预算和停止条件；测量入口通过验收之前，数字不能支持任何结论。
   - **阶段 2，定位耗时**：先用低成本的测量区分症状，再选剖析工具。
   - **阶段 3，形成假设**：先用 profile 或源码信号查卡片，命中则按卡推进，未命中则直接依据实测证据写出一个可检查的假设。
   - **阶段 4，改动与裁决**：每个候选只带一个假设，依次过正确性、筛选、确认和护栏。
   - **阶段 5，停止与重测**：停止规则触发后，原版和所有落地版本在同一场里重测。

## 3. 诊断与两条下限

1. **先分症状，再选工具**

   | 症状 | 第一步证据 |
   |---|---|
   | CPU 热点：采样集中在少数函数 | 真实负载的采样，加上实际二进制的汇编 |
   | 等待 / I/O：墙钟时间远大于 CPU 时间 | 阻塞点、事件或服务统计 |
   | 锁竞争 | 等待链和共享结构 |
   | 扩展性差：加核后吞吐不再上升 | 吞吐随核数变化的曲线 |
   | 测量本身不可靠 | 先修测量，再谈优化 |

2. **`perf` 逐层下钻**
   - **顺序**：先 `perf stat` 看比例，再 `perf report` 找函数，对采样占比不低于 20% 的函数做 `perf annotate`。命令和读法见 [perf 专题](/zh/posts/low-latency-perf-profiling/#commands)。
   - **跨核争用**：用 [`perf c2c`](/zh/posts/low-latency-perf-profiling/#c2c) 定位到缓存行，再看行内偏移。
   - **计数器缺失**：`<not supported>` 或 0 表示读不到，不表示没有开销；这时改用 `cpu-clock` 采样。
   - **动手前先估上限**：先算出热点占端到端指标的多少，这就是改动最多能省下的时间。

3. **没有硬件计数器时，用两条下限代替**
   - **计算下限 C**：代码路径和单位工作量不变，把数据缩小到能放进缓存。
   - **数据下限 D**：去掉计算，保留原来的读写地址和顺序，读到的值折进校验和并写出，防止编译器删掉读操作。
   - **测法**：真实版本 T、C、D 在同一场里交错运行，次数相同；每次落地后重测。

     | 读数 | 含义 |
     |---|---|
     | C 远小于 T，D 接近 T | 主要在等数据 |
     | C 接近 T，D 远小于 T | 主要在计算 |
     | T 接近 C + D | 计算和等待轮流发生，让两者重叠就是空间 |
     | C + D 远小于 T | 时间花在别处，或者 D 低估了等待 |

   - **限制**：max(C, D) 只是当前设计的参照。改动数据布局、访问字节数或核数以后，实际耗时可以低于它。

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
   - **灵敏度**：故意放慢一个事先声明的幅度，测量必须能检出。
   - **被测路径就是被检路径**：停表之后对最终状态算校验和，正确性检查那次运行和计时的每个版本都必须相等；否则检查的可能是计时器没有覆盖到的代码。

2. **正确性门禁也要验收**
   - **比内容，不比条数**：逐字段哈希每个输出；累计状态和独立算出的值对比；极值和最终值都要比。
   - **行为变异检查**：准备一组故意改错的版本，每类风险至少一个，例如丢更新、边界错误、累加换序。
     - 没改错的版本先通过，否则“被拒绝”没有意义。
     - 每个变异都必须被抓到；补丁已经套不上代码的变异算失效，检查直接判失败。
     - 每次落地后整组重跑，因为落地的补丁可能移动了变异针对的代码。
   - **Sanitizer**：用 ASan、UBSan 构建，涉及并发时加 TSan；另放一个越界读之类的错误，确认 Sanitizer 确实开着。
   - **看不见的性质**：门禁查不出的问题记为缺口，每个落地补丁都靠读代码核对。

3. **筛选和确认分开**
   - **筛选**：起点是 6 轮，只看方向，可以宽松；筛选数据不并入确认。
   - **每个假设最多一个变体进入确认**：只送筛选里最好的那个；多送几个，等于让同一个想法多几次靠运气落地的机会。
   - **确认区间**：每轮新旧版本各跑一次，轮内顺序随机，$d$ 为候选减基线的差值，$n$ 为轮数，$s_d$ 为差值的标准差：

     $$\bar{d} \pm t_{0.975,\,n-1}\,\frac{s_d}{\sqrt{n}}$$

   - **轮数事先定好**：$\delta$ 是希望检出的最小效果，$s_d$ 取各场 A/A 里最大的一个，约 80% 的概率能检出：

     $$n \approx \left(\frac{2.8\,s_d}{\delta}\right)^2$$

   - **$\delta$ 不是落地门槛**：它只决定跑多少轮；结果接近时也不临时加轮。

4. **三种结果**
   - **接受**：整个区间都在更快一侧，并且所有检查和护栏都通过。
   - **拒绝**：整个区间都在更慢一侧，或者正确性、护栏有一项不通过。
   - **未确认**：区间包含 0。含义是“在这个分辨率下没有确认”，不是“没有效果”。

5. **一次裁决读多个区间**
   - **任意一个就能触发结论**：例如四个负载的 A/A 检查，有一个区间不含 0 就算不通过。$m$ 个区间各自的置信度提高到 $1 - 0.05/m$（Bonferroni 校正），$m = 4$ 时是 98.75%。不校正的话，四个独立区间误触发的概率约 19%。
   - **必须全部成立**：例如要求每个目标负载都更快。各自保持 95%，误落地的概率不会上升，但检出概率会相乘：两个独立负载各 80%，同时通过只有 64%，所以要多排轮数，或者在合约里预先授权一次重跑。

6. **护栏指标带容差**
   - **范围**：内存、启动时间、其他线程的 CPU、吞吐、分布的另一侧尾部。
   - **判定**：整个区间都超出容差、落在更差一侧，才算不通过。
   - **没有容差**：只报告，不参与裁决。

7. **两条解释上的限制**
   - **负载距离按主要成本分别写**：测试负载可能在一项上更接近生产、在另一项上更远，所以不笼统地写“更接近生产”。
   - **布局归因**：提升小于实测的布局波动时，只能写“这一份二进制更快”，不能归因到源码改动。同一份二进制跑再多轮也压不掉这项偏差，推导和仿真见[支柱一](/zh/projects/promotion-gate-modeling/#2-支柱一代码布局混淆与增轮数反增假落地)。

## 5. 连续优化线与版本管理

1. **开场一次授权**
   - **固定的内容**：生成补丁的模型和推理强度、总预算、候选上限、留给最终重测的部分、允许的改动、筛选与确认规则、停止规则。
   - **授权之后**：在范围内连续推进，不逐条请示；更换模型或扩大范围才需要重新确认。

2. **合约单独成文**
   - **只读**：签署后不重写；后来的修改作为修订追加，注明日期和来源，只对之后新开的候选生效。
   - **固定版本**：写明 Skill 的提交号和卡片所在博客的提交号，两者都从冻结的导出目录读取，中途修改仓库不会改变这条线的规则。
   - **覆盖默认规则**：合约与默认停止规则不同的地方，要在第一个候选之前逐条写明；没写明的仍按默认执行。

3. **状态、会话轮换与统一执行器（vnext）**
   - **`state.json` 与 `ledger.jsonl`**：执行器维护 `<2 KB` 的 `state.json`（基线 SHA、当前候选、阶段、裁决与日志路径），过程记录追加写入 `ledger.jsonl`（按词检索最多返 10 行）；人类可读的 `ledger.md` 和 `candidates.tsv` 在检查点由账本渲染，减少每轮整篇重读。辅助脚本见仓库 `scripts/line_state.py`。
   - **按候选轮换新会话**：保留默认自动压缩窗口（如 300k）兜底，在候选边界换干净会话接力，避免长会话反复触发自动压缩并重复支付 2× 缓存写成本；若中途发生压缩，由 `SessionStart`（`compact`）hook 自动重新注入 `state.json`。
   - **单入口执行器与输出硬限**：构建、单测、回放、Sanitizer、变异、筛选和确认收进同一入口，附带审计逃生舱 `exec --reason`，统一返回 `PASS / FAIL / INFRA` 三态（环境故障不计入候选淘汰或变异击杀）；通过输出 ≤ 300 字符，失败输出首错与日志路径 ≤ 3k 字符，通用命令 ≤ 6k 字符，`/runs/` 通过 `.git/info/exclude` 排除出 `git status`。
   - **检查时机与防绕路**：Sanitizer 移至 `confirm` 通过后对最终待提交代码树单次运行（默认不做可能掩盖缺陷的 `PASS` 缓存）；变异测试按“常规落地分层跑 + 每第 3 次及检查点全量跑”推进，下限与 callgrind 改按需重测（改布局即标 `stale`）；动词补齐后用 `PreToolUse` hook 禁用绕路命令，必要时用 `base / cand / mut` 三 worktree 消除切分支抖动。

4. **基线随落地前移**
   - **对照对象**：每个候选都和最近一次落地的版本比，不和原版比。
   - **落地之后**：重新剖析、重测两条下限、重跑变异检查；基于旧版本的筛选结果作废。

5. **停止规则**
   - **预算**：正常情况下由预算结束这条线。
   - **连续 N 个假设没有落地**：按假设计数，不按补丁计数，同一想法的几个变体只算一次。
   - **接近下限**：只有在布局、访问字节数和核数都冻结时才能使用。
   - **关闭一个方向**：要有实测证明这个方向本身有避不开的成本；一个实现失败，只关闭这个实现。

6. **最终重测和收敛图**
   - **同场交错**：原版和所有落地版本在同一场里重测，图只用这一场的数字；不同场次的确认结果不拼成一条线。
   - **没有复现的步骤**：仍留在图上。整个区间在更慢一侧记为回退，包含 0 记为未决。
   - **图上只放落地的优化**：其余候选列在图下的表里，说明这条线为什么停。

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
     - 工程轨迹前后观察：引入确定性脚本、分层变异与按需下限后，假设验证速率从 `1.1` 提至 `3.9 个/h`；强压 `150k` 压缩导致 243 次调用触发 18 次压缩（27.5 分钟、`cache_write` 占 `50.4%`），改回 `300k` 默认并以干净新会话跑终测收尾后，49 次调用 0 次压缩、`cache_write` 降至 `31.2%`，直接催生了上述 vnext 规则。

5. **这些案例没有验证什么**
   - **规则版本**：前两个案例在 2026 年 10 月完成；第三个案例在 12 月验证了多区间校正、单变体确认、终态校验和与分段变异，但 `INFRA` 三态、单候选新会话轮换与 `PreToolUse` 防绕路是在它收官后才沉淀进 `e4d041a` 的。
   - **结论范围**：前三个案例支持整体流程可行，尚未作为最新 vnext 规则的对照实验证据。系统检验方案见[下一阶段实验包](/zh/projects/promotion-gate-modeling/#6-下一阶段实验包v2--毕设实证计划)。
