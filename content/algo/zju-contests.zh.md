---
title: "浙大命题区域赛汇总与考点"
date: 2026-12-09T00:00:00+08:00
slug: "zju-contests"
description: "近两年浙江大学命题的三场区域赛（2024、2025 ICPC 香港站与 2025 CCPC 郑州站）的共同考点归纳与金线以内题目讲解入口。"
contest: overview
weight: 25
math: true
toc: true
---

近两年浙江大学命题的区域赛有三场：2024、2025 两届 ICPC 香港站（官方材料写明），以及 2025 CCPC 郑州站（大概率，当年 CCPC 四站里只有郑州站一支浙大正式队都没有）。这一页整理三套题的共同考点和金线以内的题目讲解入口。

## 浙大的考点 {#zju-topics}

下面按三套题归纳：

- **2024 ICPC 香港**：13 题，149 支正式队，金线 5 题，讲解见 [2024 ICPC 香港站](/zh/algo/regional-2024-hongkong/)。
- **2025 ICPC 香港**：12 题，126 支正式队，金线 5 题，讲解见 [2025 ICPC 香港站](/zh/algo/regional-2025-hongkong/)。
- **2025 CCPC 郑州**：13 题，260 支正式队，金线 6 题，讲解见 [2025 CCPC 郑州站](/zh/algo/regional-2025-zhengzhou/)。

题后括号里是档位和赛时正式队的过题队数；有讲解的题直接链过去。

> 浙大出题的本质：金线以内是结论签到加树和计数 DP，难题用的是拟阵、外代数这类冷门理论。

**1. 结论签到：每套 2–3 道，题面绕、代码短**

先手玩小数据猜结论，再证一句话。结论都不长，难在敢不敢猜。

- **2024 香港 [C The Story of Emperor Bie](/zh/algo/regional-2024-hongkong/#c)**（签到，149 队）：起点只能是最大值，所有最大值都行。
- **2024 香港 [K LR String](/zh/algo/regional-2024-hongkong/#k)**（签到，128 队）：子序列，再加开头、结尾两个条件。
- **2025 香港 [H Longest Common Prefix](/zh/algo/regional-2025-hongkong/#h)**（签到，126 队）：答案只有 $n - 1$ 和 $n - 2$，看有没有相邻相同字符。
- **2025 郑州 [M 替换](/zh/algo/regional-2025-zhengzhou/#m)**（签到，248 队）：只有 4 个位置可能最优。

**2. 树：三套都有，金牌题多半是树**

不考模板，考对树结构的刻画：DFS 序长什么样、直径经过哪里、一段路线由什么组成。

- **2025 香港 [K Cyclic Shift](/zh/algo/regional-2025-hongkong/#k)**（签到，83 队）：每个数连向下一个更大的数建森林，倍增哈希比较。
- **2025 郑州 [D 树的直径](/zh/algo/regional-2025-zhengzhou/#d)**（金，34 队）：以直径中心为根，逐层保留孩子数最少的点。
- **2025 香港 [B Travelling](/zh/algo/regional-2025-hongkong/#b)**（金，25 队）：免费的一段是路径加整棵子树，树形背包。
- **2025 香港 [I DFS Order: Extra Stage](/zh/algo/regional-2025-hongkong/#i)**（金，21 队）：合法子树是每个排列里都连续、开头相同的区间，区间 DP。

**3. 计数：每套都有，从签到到金**

- **2025 郑州 [B 切巧克力](/zh/algo/regional-2025-zhengzhou/#b)**（签到，196 队）：三维各自独立，每刀落在两个分界点之间。
- **2025 郑州 [I 笨蛋题 II](/zh/algo/regional-2025-zhengzhou/#i)**（金，53 队）：从大到小插入算方案数，恰好与钦定互换。
- **2024 香港 [H Mah-jong](/zh/algo/regional-2024-hongkong/#h)**（金，16 队）：顺子每种最多 2 个，枚举 $3^6$ 种组合，模 3 前缀桶加双指针。

**4. 位运算和进位：郑州两道，都在银线以内**

- **2025 郑州 [G Plus Xor](/zh/algo/regional-2025-zhengzhou/#g)**（签到，179 队）：异或只改低位，状态是 $(a \bmod 2^L, a \bmod b)$，跑最短路。
- **2025 郑州 [J 子矩形计数](/zh/algo/regional-2025-zhengzhou/#j)**（银，90 队）：加 1 就是异或一段低位全 1，化成两个条件后用字典树数。

**5. 字典树和哈希：比较、计数都靠它**

- **2024 香港 [G Yelkrab](/zh/algo/regional-2024-hongkong/#g)**（金，24 队）：字典树上答案是 $\sum \lfloor sz / k \rfloor$，插入时只更新 $sz$ 的约数。
- **2025 香港 K**、**2025 郑州 J** 也用到，见上。

**6. 构造 + 不变量、贪心 + 堆：各一道银牌题**

- **2024 香港 [L Flipping Paths](/zh/algo/regional-2024-hongkong/#l)**（银，44 队）：每条路径在每条反对角线上正好一格，按主对角线逐条修。
- **2025 香港 [J Re: Becoming the Programming Champion](/zh/algo/regional-2025-hongkong/#j)**（银，67 队）：倒着排，每次把在场的人里最长的题放到最后。

**7. 金线外：理论偏、过的队极少**

三套的金线外一共 22 题，过题最多的 2024 香港 B 也只有 12 队。

- **区间线性基 / 拟阵**：2025 香港 A（0 队）是区间线性基，向量换成了二分图的行（右侧点能否完美匹配构成线性拟阵），从左往右扫，每次保留下标最靠右的基，见 [L3 3.3](/zh/algo/l3-xor-basis/#33-只许用区间里的数前缀线性基每个主元位留最靠右的)；2024 香港 M（0 队）是 bicircular 拟阵上贪心求最优基。
- **外代数**：2025 郑州 F（0 队）。
- **生成函数**：2025 香港 C（5 队）。
- **几何**：2024 香港 E（2 队）、2025 郑州 E（1 队）、2025 郑州 L（1 队）。
- **Pollard-Rho**：2024 香港 I（0 队）。
- **通信题**：2025 香港 F（7 队）。
- **曲面拓扑**：2025 香港 L（0 队）。
- **bitset**：2024 香港 A（0 队）。
- **线段树合并加 (min, +) 矩阵**：2024 香港 D（0 队）。

**整体判断**

- **签到少**：每套只有 2–3 道签到，铜线 2–3 题。所有正式队都过的只有 2024 香港 C 和 2025 香港 H。
- **金线低，金线内不考模板**：金线 5、5、6 题，金线以内没有数论模板、多项式和几何，考的是树的刻画、计数 DP、位运算和字典树。
- **金线外断层**：金线以外的题最多 12 队过，大半是 0 队，难题用的理论（拟阵、外代数、曲面拓扑）平时很少练到。
- **线性基在金线外**：2025 香港 A 是区间线性基（扫右端点、保留下标最靠右的基），只是向量从数换成了二分图的行；再加上 2024 香港 M 的拟阵最优基、郑州 F 的“无环等于线性无关”，三套都有线性代数，但都是 0 队过，金线以内没有。
- **官方题解有笔误**：2024 香港 K 的条件字母写反了，2025 香港 K 把“最小”写成“最大”。照题解写之前先用样例核对一遍。

**备考优先级**：

- **先练（金线以内）**：结论签到（手玩小数据猜结论）；树形背包、区间 DP、DFS 序和直径的刻画；位运算和进位（加 1 等于异或低位全 1）、同余最短路；字典树计数；对角线、奇偶不变量构造；倒序贪心加堆。
- **再练（金线附近）**：倍增哈希比较序列；前缀和取模分桶加双指针；恰好与钦定互换。
- **先不碰**：拟阵、外代数、Pollard-Rho、曲面拓扑、通信题。

## 三场赛站分档 {#stations}

### 2025 CCPC 郑州站 {#zhengzhou-2025}

- **概况**：2025-11-23 比，260 支正式队；铜线 3 题，银线 4 题，金线 6 题。
- **去哪写**：[QOJ #2661](https://qoj.ac/contest/2661)（只有比赛页）。
- **讲解**：[2025 CCPC 郑州站](/zh/algo/regional-2025-zhengzhou/)，金线以内 6 题。

| 档 | 题 | 过题队数 | 讲解 |
| --- | --- | --- | --- |
| 签到 | M 替换 | 248 | [讲解](/zh/algo/regional-2025-zhengzhou/#m) |
| 签到 | B 切巧克力 | 196 | [讲解](/zh/algo/regional-2025-zhengzhou/#b) |
| 签到 | G Plus Xor | 179 | [讲解](/zh/algo/regional-2025-zhengzhou/#g) |
| 银 | J 子矩形计数 | 90 | [讲解](/zh/algo/regional-2025-zhengzhou/#j) |
| 金 | I 笨蛋题 II | 53 | [讲解](/zh/algo/regional-2025-zhengzhou/#i) |
| 金 | D 树的直径 | 34 | [讲解](/zh/algo/regional-2025-zhengzhou/#d) |

### 2025 ICPC 香港站 {#hongkong-2025}

- **概况**：2025-11-30 比，126 支正式队，浙江大学命题；铜线 2 题，银线 3 题，金线 5 题。
- **去哪写**：[QOJ #3169](https://qoj.ac/contest/3169)。
- **讲解**：[2025 ICPC 香港站](/zh/algo/regional-2025-hongkong/)，金线以内 5 题。

| 档 | 题 | 过题队数 | 讲解 |
| --- | --- | --- | --- |
| 签到 | H [Longest Common Prefix](https://qoj.ac/problem/15439) | 126 | [讲解](/zh/algo/regional-2025-hongkong/#h) |
| 签到 | K [Cyclic Shift](https://qoj.ac/problem/15442) | 83 | [讲解](/zh/algo/regional-2025-hongkong/#k) |
| 银 | J [Re: Becoming the Programming Champion](https://qoj.ac/problem/15441) | 67 | [讲解](/zh/algo/regional-2025-hongkong/#j) |
| 金 | B [Travelling](https://qoj.ac/problem/15433) | 25 | [讲解](/zh/algo/regional-2025-hongkong/#b) |
| 金 | I [DFS Order: Extra Stage](https://qoj.ac/problem/15440) | 21 | [讲解](/zh/algo/regional-2025-hongkong/#i) |

### 2024 ICPC 香港站 {#hongkong-2024}

- **概况**：2024-12-22 比，149 支正式队，浙江大学命题；铜线 2 题，银线 3 题，金线 5 题。
- **去哪写**：[QOJ #1885](https://qoj.ac/contest/1885)（只有比赛页）。
- **讲解**：[2024 ICPC 香港站](/zh/algo/regional-2024-hongkong/)，金线以内 5 题。

| 档 | 题 | 过题队数 | 讲解 |
| --- | --- | --- | --- |
| 签到 | C The Story of Emperor Bie | 149 | [讲解](/zh/algo/regional-2024-hongkong/#c) |
| 签到 | K LR String | 128 | [讲解](/zh/algo/regional-2024-hongkong/#k) |
| 银 | L Flipping Paths | 44 | [讲解](/zh/algo/regional-2024-hongkong/#l) |
| 金 | G Yelkrab | 24 | [讲解](/zh/algo/regional-2024-hongkong/#g) |
| 金 | H Mah-jong | 16 | [讲解](/zh/algo/regional-2024-hongkong/#h) |
