---
title: "G2：生成函数建模"
date: 2026-12-01
slug: "g2-ogf-modeling"
categories: [Combinatorics]
tags: [math, combinatorics, generating-function, ogf]
description: "生成函数用来数“由几部分拼成、规模相加”的方案：每部分“各规模有几种”写成多项式，指数记规模、系数记方案数，拼在一起就是相乘，乘积一次给出每个规模的方案数。建模按四步走：指数记什么、拆成哪几块、每块的因子、怎么算。考法：带上界的选取写成闭式再按子集展开（CF 451E）、恰好选 k 件是 k 次方（2024 昆明 I，带宽卷积）、系数换成 max（2021 女生赛 E，max-plus 卷积）、树上生成函数和从父亲往下放（2025 EC 网络赛二 K）、按位递归返回多项式（2024 EC 网络赛二 K）。"
weight: 23
math: true
toc: true
---
背包、不定方程、树上选连通块、二分图匹配计数，表面上是四类题，做法却是同一个：把每一部分“各个规模有几种方案”写成多项式，拼在一起就是相乘。这一套叫**生成函数**，它解决什么问题、求出来的是什么，见 1.1。这篇讲做题时怎么用它建模；乘法本身怎么算见 [G1](/zh/algo/g1-convolution-ntt/)，带标号的计数和求逆、ln、exp 见 [G3](/zh/algo/g3-egf-power-series/)。

## 1. 对生成函数的理解

> 生成函数的本质：把“每个规模各有几种方案”这张表写成多项式，互不相交的几部分拼在一起就是多项式相乘。

### 1.1 用处：一次求出每个规模的方案数

**生成函数管的是“方案由几部分拼成、总规模是各部分规模之和”的计数题：每部分写成一个多项式，全部乘起来，乘积里 $x^0$ 到 $x^n$ 的系数就是总规模 0 到 $n$ 各有几种方案。**

1. **要解决的问题**
   - **方案由几部分拼成，规模相加**：背包的总重是各件重量之和，不定方程的总和是各个变量之和，树上连通块的点数是各棵子树里选的点数之和。
   - **问总规模为 $n$ 的方案数，要枚举 $n$ 怎么分给各部分**：两部分时是 $\sum_{i+j=n} a_i b_j$，其中 $a_i$、$b_j$ 是两部分各自规模为 $i$、$j$ 的方案数。部分越多，要嵌套的枚举越多。
   - **直接做就是逐部分 DP**：每并入一部分，对每个总规模枚举新部分占多少，一次 $O(n^2)$。部分很多就要做很多次，$n$ 到 $10^{18}$ 时连数组都开不下。
2. **怎么解决**
   - **每部分写成一个多项式**：把这部分“规模为 0、1、2、… 各有几种”的表写成 $\sum_i a_i x^i$，指数是规模，系数是方案数。
   - **拼起来就是乘起来**：两个多项式相乘，$x^n$ 的系数正好是 $\sum_{i+j=n} a_i b_j$，就是上面要枚举的那个和（1.3 讲为什么）。整道题于是变成“把各部分的多项式乘起来，再读系数”。
   - **乘出来的是每个规模的答案**：乘积里 $x^0, x^1, \dots, x^n$ 的系数，就是总规模 0 到 $n$ 各自的方案数，一次全部得到。$x^0$ 的系数通常是 1，代表什么都不选。题目只问某一个 $n$，就只读 $x^n$ 那一项。
   - **例子**：第 1 种物品最多选 1 个，写成 $1 + x$。第 2 种最多选 2 个，写成 $1 + x + x^2$。乘积是 $(1 + x)(1 + x + x^2) = 1 + 2x + 2x^2 + x^3$，读出来：共选 0 个有 1 种，选 1 个有 2 种（第 1 种或第 2 种），选 2 个有 2 种，选 3 个有 1 种。
3. **写成多项式以后能用的工具**
   - **代数化简**：每部分的多项式有闭式时，乘起来常能约掉，直接写出 $[x^n]$ 的公式，$n$ 到 $10^{18}$ 也是 $O(1)$（1.5）。
   - **快速乘法**：NTT 把一次乘法从 $O(n^2)$ 降到 $O(n \log n)$（[G1](/zh/algo/g1-convolution-ntt/)）。很多个多项式分治相乘，同一个多项式的 $k$ 次方用快速幂。
4. **哪些 DP 能改成乘法**
   - **生成函数不是新的计数方法**：它只是把一类 DP 的转移写成多项式乘法，再借多项式的代数和算法来算。不是所有 DP 都能这样改。
   - **能改的条件：转移是按规模的卷积**：转移形如 $dp'[s] = \sum_i dp[s-i] \cdot a_i$，并入的这一部分有几种只由它自己的规模 $i$ 决定，和已经拼好的规模 $s - i$、总规模 $s$ 都无关。满足时，这一步转移就是乘上 $A(x) = \sum_i a_i x^i$。
     - **0/1 背包计数**：$dp'[s] = dp[s] + dp[s-w]$，就是乘 $(1 + x^w)$。
     - **完全背包计数**：$dp'[s] = \sum_{k \ge 0} dp[s - kw]$，就是乘 $\dfrac{1}{1 - x^w}$。
     - **树上合并子树**：选不选子树 $v$、选几个点，只看子树 $v$ 自己，所以是乘 $(1 + f_v)$（2.4）。
     - **常系数线性递推**：$f_n = \sum_i c_i f_{n-i}$，系数只看 $i$，整个数列是一个分式（1.5）。
   - **不能直接改的情况**
     - **求最大、最小而不是计数**：转移是“加、取 max”，不是“乘、加”，没有 NTT，也化不出闭式。单次合并只能 $O(n^2)$，和 DP 走一步一样。合并仍满足结合律，快速幂照用，省的是合并次数（2.3）。
     - **系数还和总规模 $s$ 有关**：比如 $dp'[s] = \sum_i \binom{s}{i} dp[s-i] \cdot a_i$，普通乘法表示不了。其中系数是 $\binom{s}{i}$ 的这种（带标号，要在两部分之间分编号）换成指数生成函数又是乘法，见 [G3](/zh/algo/g3-egf-power-series/)。
     - **状态不是一个可相加的规模**：区间 DP 的合并代价看两个端点，LIS 的状态是结尾的值，状压 DP 的状态是集合，这些状态之间没有“规模相加”，没有对应的多项式。

### 1.2 一个数组就是一个多项式

**数列 $a_0, a_1, \dots$ 写成 $A(x) = \sum_n a_n x^n$，$x$ 只是占位的符号，从不代入数；$[x^n] A(x)$ 表示取 $x^n$ 的系数。**

1. **对数组的操作都对应多项式的运算**
   - **乘常数**：$c \cdot A(x)$，每项乘 $c$。
   - **右移一位**：$x \cdot A(x)$，规模整体加 1（比如树上“选上自己”多一个点）。
   - **前缀和**：$\dfrac{A(x)}{1 - x}$，因为 $\dfrac{1}{1-x} = 1 + x + x^2 + \cdots$，乘它就是把 $a_0..a_n$ 加到第 $n$ 项。
   - **两部分各选一个，规模相加**：$A(x) B(x)$。
2. **不用管收敛**：这里的多项式叫形式幂级数，只当代数对象运算。$\dfrac{1}{1-x}$ 只是“$1 + x + x^2 + \cdots$ 的简写”，不需要 $|x| < 1$。

### 1.3 不相交合并就是乘法

**一个方案能拆成几块互不影响的部分、总规模是各部分规模之和时，总的多项式是各部分多项式的乘积。**

1. **为什么是乘法**
   - **展开乘积就是在每个括号里各挑一项**：$\prod_i F_i(x)$ 展开时，从第 $i$ 个括号挑 $x^{u_i}$，指数相加 $\sum u_i$，系数相乘。这正是“第 $i$ 部分选规模 $u_i$ 的一种方式，合起来规模 $\sum u_i$”。
   - **系数相乘是乘法原理，指数相加是规模相加**：两件事在一次乘法里同时完成。
2. **为什么要返回整个数组**
   - **题目常常要每个规模的答案**：比如“对每个 $x = 1..n$ 输出大小为 $x$ 的匹配数”。子问题只返回某一个规模的答案，就得对每个规模重算一遍。
   - **返回多项式，一次递归得到全部规模**：合并两部分时做一次卷积，所有规模一起算完。2.4、2.5 都是这样。
3. **例子**：从 3 种物品里选，第 1 种最多 1 个，第 2 种最多 2 个，第 3 种任意多。选 $n$ 个的方案数是

   $$[x^n]\,(1 + x)(1 + x + x^2)\,\frac{1}{1 - x}.$$

   三个因子各管一种物品，乘起来展开，每一项对应“三种各选几个”的一种组合。

### 1.4 建模四步

> **拿到一道计数题：按四个问题写出生成函数**
>
> 1. **指数记什么规模**：总重量、个数、点数、边数、余数。题目问“规模为每个值的方案数”，这个值就是指数。乘完以后，$x^0$ 到 $x^n$ 的系数就是每个规模的方案数（1.1）。
> 2. **方案能不能拆成互不影响的几部分**：各部分的规模相加等于总规模。能拆，总的就是各部分相乘；拆不开（比如有“相邻不能同时选”），先换一种拆法或者回到 DP。
> 3. **每部分的因子是什么**：把这一部分所有合法的选法按规模列出来，$\sum_{\text{选法}} x^{\text{规模}}$。限制（至多 $c$ 个、偶数个、至少 1 个）都写进这个因子。
> 4. **怎么算出要的系数**：
>    - **因子都有闭式**：先化简，常常直接读出系数（1.5、2.1）。
>    - **只要前 $m$ 项**：每次乘完截断，暴力乘 $O(m^2)$，NTT 乘 $O(m \log m)$。
>    - **很多个因子**：分治相乘（[G1](/zh/algo/g1-convolution-ntt/) 2.4）。
>    - **同一个因子的 $k$ 次方**：快速幂（2.2），或者 ln 再 exp（[G3](/zh/algo/g3-egf-power-series/)）。
>    - **因子之间是树形结构**：树形背包（2.4）。

还有两个变化：

- **系数不一定是方案数**：只问能不能凑出就用 0/1（2.2）；问最大价值就把“加、乘”换成“取 max、加”（2.3）；要同时记两个量就用两个变量 $x^{w} y^{v}$。
- **对象带标号**（排列、有编号的点、有编号的人排成一列）时，因子要除以 $n!$，换成指数生成函数，见 [G3](/zh/algo/g3-egf-power-series/)。

### 1.5 常用的闭式

**有限项写成“无限项减去尾巴”，无限项写成几何级数；乘起来以后分子分母常常能消掉。**

1. **闭式表**
   - **等比**：$\sum_{i \ge 0} x^{ki} = \dfrac{1}{1 - x^k}$，$\sum_{i \ge 0} p^i x^i = \dfrac{1}{1 - px}$，$\sum_{i \ge 1} x^i = \dfrac{x}{1 - x}$。
   - **有限项**：$\sum_{i=0}^{c} x^{ki} = \dfrac{1 - x^{k(c+1)}}{1 - x^k}$。
   - **二项式**：$\sum_{i} \binom{n}{i} p^i x^i = (1 + px)^n$。
   - **插板**：$\dfrac{1}{(1 - x)^k} = \sum_{n \ge 0} \binom{n + k - 1}{k - 1} x^n$，系数就是 $x_1 + \cdots + x_k = n$ 的非负整数解数。由广义二项式定理 $(1 - x)^{-k} = \sum_j \binom{-k}{j}(-x)^j$ 展开得到。
2. **例子：8 种物品各有限制，恰好带 $N$ 个（$N \le 10^{18}$）**
   - **列因子**：
     - **两种最多 1 个**：各是 $1 + x = \dfrac{1 - x^2}{1 - x}$。
     - **一种最多 2 个**：$1 + x + x^2 = \dfrac{1 - x^3}{1 - x}$。
     - **一种最多 3 个**：$\dfrac{1 - x^4}{1 - x}$。
     - **一种偶数个**：$\dfrac{1}{1 - x^2}$。
     - **一种奇数个**：$\dfrac{x}{1 - x^2}$。
     - **一种 4 的倍数个**：$\dfrac{1}{1 - x^4}$。
     - **一种 3 的倍数个**：$\dfrac{1}{1 - x^3}$。
   - **乘起来**：分子的 $(1 - x^2)^2 (1 - x^3)(1 - x^4)$ 和分母完全消掉，剩下

     $$G(x) = \frac{x}{(1 - x)^4}, \qquad [x^N] G(x) = \binom{N - 1 + 3}{3} = \binom{N + 2}{3}.$$

   - **结论**：8 个限制最后只是一个组合数，$N$ 到 $10^{18}$ 也是 $O(1)$。**有闭式就先化简，别急着卷积。**
3. **递推也能化成闭式**
   - **$k$ 阶线性递推**：$a_n = \sum_{i=1}^{k} c_i a_{n-i}$（$n \ge k$）时，$A(x) = \dfrac{B(x)}{1 - c_1 x - \cdots - c_k x^k}$，$B$ 是次数小于 $k$ 的多项式，由前 $k$ 项定出。
   - **例子**：斐波那契 $F(x) = \dfrac{x}{1 - x - x^2}$。反过来，分母是这种形状的生成函数，系数就满足对应的递推，[G3](/zh/algo/g3-egf-power-series/) 2.6 用到这一点。

## 2. 考法

### 2.1 带上界的选取：CF 451E

**考法是“每种至多 $f_i$ 个，总共选 $s$ 个”，$s$ 很大、种类很少：因子写成 $\dfrac{1 - x^{f_i+1}}{1 - x}$，分子展开只有 $2^n$ 项，分母是插板。**

[CF 451E Devu and Flowers](https://codeforces.com/problemset/problem/451/E)

1. **题面**：$n$ 种花，第 $i$ 种有 $f_i$ 朵（同种花相同），选 $s$ 朵的方案数模 $10^9 + 7$（$1 \le n \le 20$，$0 \le f_i \le 10^{12}$，$0 \le s \le 10^{14}$）。
2. **思路**
   1. **因子**：第 $i$ 种 $1 + x + \cdots + x^{f_i} = \dfrac{1 - x^{f_i+1}}{1 - x}$。
   2. **分子分母分开**：

      $$F(x) = \underbrace{\prod_{i=1}^{n} \bigl(1 - x^{f_i+1}\bigr)}_{A(x)} \cdot \frac{1}{(1 - x)^n}.$$

   3. **$A(x)$ 按子集展开**：每个括号取 1 或 $-x^{f_i+1}$，所以 $A(x) = \sum_{T} (-1)^{|T|} x^{\sum_{i \in T} (f_i + 1)}$，最多 $2^n$ 项。
   4. **读系数**：$[x^s] F = \sum_T (-1)^{|T|} \binom{s - \sum_{i \in T}(f_i+1) + n - 1}{n - 1}$，组合数的上指标是负数时为 0。这就是容斥“先不管上界，再减去超过上界的”，生成函数把它推了出来。
      - **符号形式（一个都不满足）**：$N\big((1-A_1)(1-A_2)\cdots(1-A_n)\big) = \sum_{i=0}^{n} (-1)^i \sum_{1 \le j_1 < \cdots < j_i \le n} N(A_{j_1} A_{j_2} \cdots A_{j_i})$，$A_i$ 是“第 $i$ 个超过上界”。
   5. **大上指标的组合数**：$\binom{X}{r} = \dfrac{X (X - 1) \cdots (X - r + 1)}{r!}$，$r = n - 1 \le 19$，乘 $r$ 项再乘 $r!$ 的逆元。

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 1e9 + 7;

   int qp(int a, int e = M - 2) {
       int r = 1;
       a %= M;
       while (e > 0) {
           if (e & 1) r = r * a % M;
           a = a * a % M;
           e >>= 1;
       }
       return r;
   }

   signed main() {
       int n, s;
       cin >> n >> s;
       vector<int> f(n);
       for (int &x : f) cin >> x;
       int r = n - 1, ifr = 1;
       for (int i = 1; i <= r; i++) ifr = ifr * i % M;
       ifr = qp(ifr);
       int ans = 0;
       for (int mask = 0; mask < (1 << n); mask++) {
           int X = s + n - 1, sg = 1;
           for (int i = 0; i < n; i++)
               if (mask >> i & 1) {
                   X -= f[i] + 1;
                   sg = -sg;
               }
           if (X < r) continue;
           int c = ifr;
           for (int j = 0; j < r; j++) c = c * ((X - j) % M) % M;
           if (sg == 1) ans = (ans + c) % M;
           else ans = (ans - c + M) % M;
       }
       cout << ans << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(2^n \cdot n)$。
   - **$X < r$ 时组合数是 0**：包括 $X$ 为负，直接跳过。
   - **$r = 0$ 时**：$n = 1$，组合数恒为 1，循环不执行，`c = ifr = 1`。
   - **同类题 [洛谷 P6078 Sweets](https://www.luogu.com.cn/problem/P6078)**：求选 $a$ 到 $b$ 颗的方案数之和，对每个子集把 $\sum_{t=a}^{b} \binom{t - j + n - 1}{n - 1}$ 用 $\sum_{t \le N} \binom{t}{r} = \binom{N+1}{r+1}$ 化成两个组合数之差。

### 2.2 恰好选 $k$ 件：2024 昆明 I

**考法是“每种无限个，恰好选 $k$ 件，总重是否能等于 $m$”：选一件的多项式是 $f(x)$，选 $k$ 件就是 $f(x)^k$；指数范围太大时先平移，只留中间一段。**

[Gym 105588 I Items](https://codeforces.com/gym/105588/problem/I)（2024 ICPC 昆明）

1. **题面**：$n$ 种物品，每种无限个，重量 $w_i \in [0, n]$。能否恰好选 $n$ 个、总重恰好为 $m$（$n \le 10^5$，$0 \le m \le n^2$；多组，$\sum n \le 10^5$）。
2. **思路**
   1. **建模**：$b_i = [\text{有重量为 } i \text{ 的物品}]$，$f(x) = \sum_i b_i x^i$，答案是 $[x^m] f(x)^n$ 是否非零。
   2. **问题是次数**：$f^n$ 的次数到 $n^2 = 10^{10}$，存不下。
   3. **平移让目标落在中间**：令 $B = \lfloor m / n \rfloor$，每个重量减 $B$、$m$ 减 $nB$。选了 $n$ 个，总重正好少 $nB$，问题不变。现在重量在 $[-B, n - B]$，目标 $m \in [0, n)$。
   4. **只留 $[-n, n]$**：官方题解的做法是快速幂每乘一次，只保留指数在 $[-n, n]$ 的项（带宽卷积），这样数组长度始终是 $2n + 1$。依据是每件物品的重量都在 $[-n, n]$ 内、目标在 $[0, n)$，一组能凑出目标的选法可以排成部分和始终不超出这个范围的顺序，被丢掉的项不影响答案。
   5. **系数二值化**：只关心非零，乘完把非零改成 1。这样每个系数都不超过 $2n + 1$，模 998244353 下不会误判成 0。

   ```cpp
   vector<int> band_mul(const vector<int> &A, const vector<int> &B, int n) {
       vector<int> C = multiply(A, B), out(2 * n + 1);
       for (int i = 0; i <= 2 * n; i++)
           if (C[i + n]) out[i] = 1;
       return out;
   }

   signed main() {
       int T;
       cin >> T;
       while (T--) {
           int n, m;
           cin >> n >> m;
           vector<int> vis(n + 1);
           for (int i = 0; i < n; i++) {
               int w;
               cin >> w;
               vis[w] = 1;
           }
           int B = m / n;
           m -= n * B;
           vector<int> base(2 * n + 1), res(2 * n + 1);
           for (int i = 0; i <= n; i++)
               if (vis[i]) base[i - B + n] = 1;
           res[n] = 1;
           int k = n;
           while (k) {
               if (k & 1) res = band_mul(res, base, n);
               k >>= 1;
               if (k) base = band_mul(base, base, n);
           }
           if (res[m + n]) cout << "Yes\n";
           else cout << "No\n";
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(n \log^2 n)$，快速幂 $\log n$ 次，每次长 $4n$ 的 NTT。
   - **下标 $i$ 表示指数 $i - n$**：两个长 $2n + 1$ 的数组相乘，第 $c$ 位表示指数 $c - 2n$，所以指数 $e$ 在 `C[e + 2n]`，存到 `out[e + n]`，即 `out[i] = C[i + n]`。
   - **不二值化时**：模数下系数可能恰好变成 0（概率极小），用 FFT 则会数值溢出。
   - **$f^k$ 的另一种算法**：常数项非零时可以 $\exp(k \ln f)$，见 [G3](/zh/algo/g3-egf-power-series/)；这题有负指数、只要可达性，快速幂更直接。

### 2.3 系数换成 max：2021 女生赛 E

**考法是“恰好买 $k$ 件，按价格和模 $n$ 分类，求每类的最大价值”：卷积的“乘、加”换成“加、取 max”，结合律还在，快速幂照用。**

[Gym 103389 E 被遗忘的计划](https://codeforces.com/gym/103389/problem/E)（2021 CCPC 女生专场）

1. **题面**：$n$ 种商品（$n \le 1000$），第 $i$ 种价格 $i$、价值 $v_i$（$1 \le |v_i| \le 10^9$），每种可买任意件。恰好买 $k$ 件（$1 \le k \le 10^9$），$f_r$ 是价格和模 $n$ 余 $r$ 的方案中价值和的最大值。给出 $v$ 和 $f_0..f_{n-1}$，求任意一个合法的 $k$，没有输出 $-1$。
2. **思路**
   1. **max-plus 卷积**：买一件是在余数 $j$ 上取价值 $a_j$（$a_0 = v_n$，$a_j = v_j$）。两组合并：$(x \star y)_r = \max_{i + j \equiv r} (x_i + y_j)$。买 $k$ 件就是 $f = a^{\star k}$。
   2. **先猜出 $k$**：设 $M = \max v_i$。每件价值不超过 $M$，全买价值最大的那种能取到 $kM$，所以 $\max_r f_r = kM$。$k = \max f / M$ 必须是 $[1, 10^9]$ 里的整数。
   3. **再验证**：算 $a^{\star k}$，逐项和 $f$ 比较。

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   int n;

   vector<int> mp(const vector<int> &a, const vector<int> &b) {
       vector<int> r(n, LLONG_MIN);
       for (int i = 0; i < n; i++)
           for (int j = 0; j < n; j++) r[(i + j) % n] = max(r[(i + j) % n], a[i] + b[j]);
       return r;
   }

   signed main() {
       cin >> n;
       vector<int> v(n), f(n);
       for (int &x : v) cin >> x;
       for (int &x : f) cin >> x;
       int mv = *max_element(v.begin(), v.end()), mf = *max_element(f.begin(), f.end());
       if (mf % mv != 0 || mf / mv < 1 || mf / mv > 1000000000) {
           cout << -1 << '\n';
           return 0;
       }
       int k = mf / mv;
       vector<int> a(n);
       a[0] = v[n - 1];
       for (int i = 1; i < n; i++) a[i] = v[i - 1];
       vector<int> res;
       int e = k;
       while (e) {
           if (e & 1) {
               if (res.empty()) res = a;
               else res = mp(res, a);
           }
           e >>= 1;
           if (e) a = mp(a, a);
       }
       if (res == f) cout << k << '\n';
       else cout << -1 << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(n^2 \log k)$，约 $10^6 \times 60$。
     - **和直接 DP 比**：DP 一次买一件，对 $n$ 个余数各枚举 $n$ 种商品，一步 $O(n^2)$，买 $k$ 件是 $O(k n^2)$，$k = 10^9$ 做不了。
     - **省在合并次数，不在单次合并**：一次 max-plus 卷积也是 $O(n^2)$，和 DP 走一步一样。结合律让快速幂把 $k$ 次合并变成约 $2 \log k$ 次，$\log k$ 就来自这里。
   - **max-plus 不能用 NTT**：NTT 依赖“乘法对加法的分配律”和逆元，max 没有逆，只能 $O(n^2)$ 暴力卷积。
     - **一般序列没有更快的做法**：任意两个序列的 max-plus 卷积，目前没有 $O(n^{2-\varepsilon})$ 的算法，普遍认为做不到。
     - **两个序列都是凹的**：差分都单调不增，把两边的差分像归并排序那样合并，就是结果的差分，$O(n)$（闵可夫斯基和）。
     - **只有一个序列是凹的**：最优拆分点随 $r$ 单调，用决策单调性分治，$O(n \log n)$。
     - **这题用不上**：这里是模 $n$ 的循环卷积，$v$ 也是任意给的，没有凹性。
   - **每个余数都有商品**：价格 $1..n$ 覆盖了所有余数，$a$ 没有 $-\infty$ 项，相加不会溢出（最小约 $-10^{18}$ 量级的两倍）。
   - **负数取模**：C++ 里 `mf % mv` 对负数也是“整除时为 0”，判整除不受影响。

### 2.4 树上生成函数：2025 EC 网络赛二 K

**考法是“数树上大小为 $k$ 的连通块”：每个点返回一个多项式，儿子之间互不相交，合并就是相乘；要“不在子树里”的那一侧，就从父亲往下放。**

1. **向上合并：树形背包就是多项式乘法**
   - **$f_u(z)$ 数的是子树内包含 $u$ 的连通块**：$[z^k] f_u$ 是 $u$ 子树里、包含 $u$、恰好 $k$ 个点的连通块个数。
   - **每个儿子独立地选或不选**：$u$ 自己必选（乘 $z$）。每个儿子 $v$ 要么整个不要（贡献 1），要么接上一个包含 $v$ 的连通块（贡献 $f_v$）。不同儿子的子树互不相交，所以相乘：

     $$f_u(z) = z \prod_{v \in \text{son}(u)} \bigl(1 + f_v(z)\bigr).$$

   - **例子**：$u$ 下面挂两个叶子。叶子的 $f = z$，所以 $f_u = z(1 + z)^2 = z + 2z^2 + z^3$。读出来就是：1 个点的块 1 个（只有 $u$），2 个点的块 2 个（$u$ 加一个叶子），3 个点的块 1 个（全选）。
   - **复杂度 $O(n^2)$**：每次乘法截断到子树大小，任意两个点只在它们的 LCA 处“相遇”一次，总共 $O(n^2)$。这就是树形背包的复杂度证明，写成多项式乘法同样成立。
2. **向下放：从父亲那一侧来的多项式**
   - **$g_u(z)$ 数的是父亲那一侧的连通块**：断开边 $(p, u)$（$p$ 是 $u$ 的父亲），$[z^k] g_u$ 是 $p$ 那一侧里、包含 $p$、恰好 $k$ 个点的连通块个数。
   - **$p$ 的每个邻居（除了 $u$）独立地选或不选**：$p$ 必选（乘 $z$）。往上，要么不要、要么接上 $p$ 那一侧的块（贡献 $1 + g_p$）。$p$ 的其他儿子 $c$ 各自选或不选（贡献 $1 + f_c$）：

     $$g_u(z) = z\,\bigl(1 + g_p(z)\bigr) \prod_{c \in \text{son}(p),\, c \ne u} \bigl(1 + f_c(z)\bigr).$$

   - **兄弟的乘积用前缀积、后缀积**：去掉 $u$ 的乘积 = $u$ 前面的兄弟之积 × $u$ 后面的兄弟之积，不用对每个儿子重乘一遍。
   - **截断到 $u$ 子树的大小**：$g_u$ 只和 $f_u$ 配对用，更高的项用不到；这样每次乘法的代价是 $\text{size}(u) \cdot (\text{size}(p) - \text{size}(u))$ 级，总和仍是 $O(n^2)$。
3. **换根 DP 是同一回事**：普通换根 DP 往下放的是一个数，这里放的是一个多项式，结构完全一样（前后缀、父亲那侧加 1）。

[Gym 106072 K The Only Heart](https://codeforces.com/gym/106072/problem/K)（2025 ICPC 亚洲区域赛网络赛第二场），时限 3 秒

<style>.chroma .line.hl{background:rgba(56,139,253,.15)}</style>

1. **题面**

   给一棵 $n$ 个点的树。删掉一些点，剩下的点要连通（还是一棵树）。树的重心是删掉它以后、剩下最大那块最小的点，可能有两个。问有多少个非空连通点集，它构成的树只有一个重心，模 998244353。

   - **输入**：第一行 $T$（$1 \le T \le 10^3$）。每组第一行 $n$（$1 \le n \le 3000$），接下来 $n - 1$ 行是边。所有 $n$ 之和不超过 $1.5 \times 10^4$。
   - **输出**：每组一行，答案模 998244353。

   **输入**

   ```text {hl_lines=["2-6","13-18"]}
   3
   5
   1 2
   1 3
   3 4
   3 5
   6
   1 2
   1 3
   1 4
   2 5
   2 6
   6
   1 2
   2 3
   2 4
   3 5
   4 6
   ```

   **输出**

   ```text {hl_lines=[1,3]}
   11
   18
   16
   ```

   题面的样例说明：第一组里 1 个点的块都只有一个重心，2 个点的块都有两个重心。其余只有一个重心的是 $\{1,2,3\}$、$\{1,3,4\}$、$\{1,3,5\}$、$\{3,4,5\}$、$\{1,3,4,5\}$、$\{1,2,3,4,5\}$，共 $5 + 6 = 11$ 个。
2. **思路**

   > 这题的本质：重心不唯一，等价于有一条边把这块平分；断开这条边，两半互不影响，一半由 $f_u$ 数、一半由 $g_u$ 数，点数相等的配对相乘就是被这条边平分的块数。

   1. **重心不唯一，等价于有一条边把这块平分**：设这块有 $s$ 个点。重心删掉后，每块都不超过 $s/2$ 个点。
      - **有平分边，就有两个重心**：边 $(p, u)$ 两侧各 $s/2$ 个点。删 $p$，最大的块是 $u$ 那侧，正好 $s/2$。删 $u$ 同理。删别的点 $w$（比如在 $p$ 那侧），$u$ 那侧连同 $p$ 还连在一起，至少 $s/2 + 1$ 个点。所以重心恰好是 $p$ 和 $u$。
      - **有两个重心，就有平分边**：两个重心 $c_1, c_2$。删 $c_1$ 时 $c_2$ 所在的块 $A$、删 $c_2$ 时 $c_1$ 所在的块 $B$ 都不超过 $s/2$。$A \cup B$ 是全部点，所以 $|A| + |B| \ge s$，只能两块各 $s/2$ 且不相交。这说明 $c_1, c_2$ 相邻，$A$、$B$ 就是这条边的两侧。
      - **例子**：样例 1 的 $\{1, 2, 3, 4\}$ 被边 $(1, 3)$ 平分成 $\{1, 2\}$ 和 $\{3, 4\}$，重心是 1 和 3。$\{1, 3, 4, 5\}$ 是以 3 为中心的星，没有平分边，重心只有 3。
   2. **答案 = 连通块总数 − 被某条边平分的块数**：一个块最多一条平分边（就是两个重心之间那条），所以对每条边各数一遍被它平分的块，不会重复减。
   3. **连通块总数 = 所有 $f_u$ 的系数之和**：以 1 为根，每个块按它离根最近的点 $u$ 归类。块包含 $u$、又全在 $u$ 子树里，正好被 $f_u$ 数一次。
   4. **被边 $(p, u)$ 平分的块数 $= \sum_k [z^k] f_u \cdot [z^k] g_u$**：断开这条边，块分成两半。
      - **$u$ 那一半**：在 $u$ 子树里、包含 $u$ 的连通块，由 $f_u$ 数。
      - **$p$ 那一半**：在子树外、包含 $p$ 的连通块，由 $g_u$ 数。
      - **两半独立**：两半只通过边 $(p, u)$ 相连，各自怎么选互不影响。两半都是 $k$ 个点的块数就是 $[z^k] f_u \cdot [z^k] g_u$，再对 $k$ 求和。

      <figure style="margin:1em 0"><svg viewBox="0 0 300 215" width="300" style="max-width:100%;height:auto;color:inherit" font-size="14" xmlns="http://www.w3.org/2000/svg"><g stroke="currentColor" stroke-opacity=".5" stroke-width="2"><line x1="150" y1="40" x2="80" y2="110"/><line x1="220" y1="110" x2="180" y2="180"/><line x1="220" y1="110" x2="260" y2="180"/></g><line x1="150" y1="40" x2="220" y2="110" stroke="rgb(230,120,40)" stroke-width="4"/><g fill="rgb(56,139,253)"><circle cx="150" cy="40" r="15"/><circle cx="80" cy="110" r="15"/><circle cx="220" cy="110" r="15"/><circle cx="180" cy="180" r="15"/></g><circle cx="260" cy="180" r="15" fill="none" stroke="currentColor" stroke-width="2"/><g fill="#fff" text-anchor="middle"><text x="150" y="45">1</text><text x="80" y="115">2</text><text x="220" y="115">3</text><text x="180" y="185">4</text></g><g fill="currentColor" text-anchor="middle"><text x="260" y="185">5</text><text x="65" y="45">p 侧 {1, 2}</text><text x="105" y="190">u 侧 {3, 4}</text></g></svg><figcaption>样例 1 的树，以 1 为根。蓝点是块 {1, 2, 3, 4}，橙色边 (1, 3) 把它平分：u 侧 {3, 4} 由 f₃ 数，p 侧 {1, 2} 由 g₃ 数。</figcaption></figure>

   5. **核对样例 1**：以 1 为根，3 有儿子 4、5。
      - **向上的 $f$**：$f_2 = f_4 = f_5 = z$。$f_3 = z(1 + z)^2 = z + 2z^2 + z^3$。$f_1 = z(1 + f_2)(1 + f_3) = z + 2z^2 + 3z^3 + 3z^4 + z^5$。
      - **连通块总数**：系数和是 $1 + 1 + 1 + 4 + 10 = 17$。
      - **向下的 $g$**：$g_3 = z(1 + f_2) = z + z^2$。$g_2 = z(1 + f_3) = z + z^2 + 2z^3 + z^4$。$g_4 = z(1 + g_3)(1 + f_5)$，只用到 $z^1$ 的系数 1。$g_5$ 同理。
      - **每条边平分的块数**：边 $(1, 3)$ 是 $1 \cdot 1 + 2 \cdot 1 = 3$（$k = 1$ 是 $\{1, 3\}$，$k = 2$ 是 $\{1, 2, 3, 4\}$、$\{1, 2, 3, 5\}$）。另外三条边只有 $k = 1$，各 1 个。共 6 个。
      - **答案**：$17 - 6 = 11$。

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 998244353;

   vector<int> mul(const vector<int> &a, const vector<int> &b, int lim) {
       vector<int> c(min((int)(a.size() + b.size() - 1), lim));
       for (int i = 0; i < (int)a.size() && i < lim; i++)
           for (int j = 0; j < (int)b.size() && i + j < lim; j++) c[i + j] = (c[i + j] + a[i] * b[j]) % M;
       return c;
   }

   vector<vector<int>> adj, f, up;
   vector<int> fa;

   vector<int> plus1(vector<int> a) {
       a[0] = (a[0] + 1) % M;
       return a;
   }

   void dfs1(int x) {
       f[x] = {0, 1};
       for (int y : adj[x])
           if (y != fa[x]) {
               fa[y] = x;
               dfs1(y);
               f[x] = mul(f[x], plus1(f[y]), f[x].size() + f[y].size() - 1);
           }
   }

   int ans;

   void dfs2(int x) {
       vector<int> ch;
       for (int y : adj[x])
           if (y != fa[x]) ch.push_back(y);
       int m = ch.size();
       vector<vector<int>> pre(m + 1), suf(m + 1);
       pre[0] = {1};
       for (int i = 0; i < m; i++) pre[i + 1] = mul(pre[i], plus1(f[ch[i]]), M);
       suf[m] = {1};
       for (int i = m - 1; i >= 0; i--) suf[i] = mul(suf[i + 1], plus1(f[ch[i]]), M);
       for (int i = 0; i < m; i++) {
           int y = ch[i], lim = f[y].size();
           vector<int> g = mul(mul(mul({0, 1}, up[x], lim), pre[i], lim), suf[i + 1], lim);
           for (int k = 0; k < (int)g.size(); k++) ans = (ans - f[y][k] * g[k] % M + M) % M;
           up[y] = plus1(g);
           dfs2(y);
       }
   }

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int T;
       cin >> T;
       while (T--) {
           int n;
           cin >> n;
           adj.assign(n, {});
           f.assign(n, {});
           up.assign(n, {});
           fa.assign(n, -1);
           for (int i = 1; i < n; i++) {
               int x, y;
               cin >> x >> y;
               x--;
               y--;
               adj[x].push_back(y);
               adj[y].push_back(x);
           }
           dfs1(0);
           ans = 0;
           for (int x = 0; x < n; x++)
               for (int v : f[x]) ans = (ans + v) % M;
           up[0] = {1};
           dfs2(0);
           cout << ans << '\n';
       }
   }
   ```

   代码和思路的对应：
   - **`f[x]` 就是 $f_x$**：下标是点数，`f[x] = {0, 1}` 是只选自己的 $z$。`dfs1` 每并入一个儿子乘一次 $1 + f_y$，长度是两边点数相加，不会超过子树大小。
   - **`up[x]` 存的是 $1 + g_x$**：根没有父亲那一侧，`up[0] = {1}`。
   - **`dfs2` 里的 `g` 就是 $g_y$**：开头的 `{0, 1}` 是 $p$ 自己的 $z$，`up[x]` 是往上那一侧，`pre[i]`、`suf[i + 1]` 是 $y$ 前后兄弟的 $1 + f_c$ 之积。乘完截到 `f[y].size()`，因为更高的项在 $f_y$ 里没有对应。
   - **答案先加后减**：主函数先把所有 `f[x]` 的系数加起来（连通块总数），`dfs2` 对每条边 $(x, y)$ 减去 $\sum_k$ `f[y][k] * g[k]`（被这条边平分的块数）。
3. **复杂度和坑**
   - **复杂度**：$O(n^2)$，靠每次乘法都截断。
   - **前后缀积不截断**：兄弟的乘积长度不超过父亲子树大小，用不着截；给儿子用时才截到 `f[y].size()`。
   - **`plus1` 只加常数项**：$1 + f$ 是常数项加 1，不是每一项加 1。
   - **$k = 0$ 那一项自动是 0**：`f[y][0]` 是 0（块至少有 $y$ 自己），空集不会被减掉。

### 2.5 按位递归返回多项式：2024 EC 网络赛二 K

**考法是“二分图按异或条件连边，求每个大小的匹配数”：按二进制位从高往低把点集分成不相交的几块，每块递归返回“各大小匹配数”的多项式，不相交的块相乘。**

[Gym 105358 K Match](https://codeforces.com/gym/105358/problem/K)（2024 ICPC 亚洲区域赛网络赛第二场）

1. **题面**：两个长 $n$ 的序列 $a, b$（$n \le 200$，$a_i, b_j, k < 2^{60}$），左 $i$ 和右 $j$ 连边当且仅当 $a_i \oplus b_j \ge k$。对每个 $x = 1..n$ 求大小为 $x$ 的匹配数，模 998244353。
2. **思路**
   1. **按位比较 $a_i \oplus b_j$ 和 $k$**：从高位往低位，前面各位都和 $k$ 相等时看第 $t$ 位。
      - **$k_t = 1$**：这一位必须是 1，而且还没超过 $k$，要继续看低位。只能在 $(A_1, B_0)$ 和 $(A_0, B_1)$ 里连边，两块点集不相交，答案是两次递归结果的卷积。
      - **$k_t = 0$**：这一位是 0 时继续递归 $(A_1, B_1)$、$(A_0, B_0)$；这一位是 1 时已经超过 $k$，$(A_1, B_0)$ 和 $(A_0, B_1)$ 之间是完全二分图，低位随便。
   2. **完全二分图的多项式**：$K_{u,v}$ 里大小为 $r$ 的匹配数是 $\binom{u}{r}\binom{v}{r} r!$。
   3. **$k_t = 0$ 时要扣掉已用的点**：递归部分在 $A_1$ 用了 $i$ 个点、$A_0$ 用了 $j$ 个点，完全二分图部分只能从剩下的点里再选 $x$、$y$ 条边，乘上对应的组合数和阶乘。
   4. **递归到底**（位用完或一边为空）：整块是完全二分图。

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 998244353, N = 205;
   int fac[N], C[N][N], K;

   vector<int> work(int t, const vector<int> &f, const vector<int> &g) {
       int F = f.size(), Gs = g.size();
       vector<int> ans(F + Gs + 1);
       if (t == -1 || F == 0 || Gs == 0) {
           for (int i = 0; i <= min(F, Gs); i++) ans[i] = C[F][i] * C[Gs][i] % M * fac[i] % M;
           return ans;
       }
       vector<int> a, b, c, d;
       for (int x : f) {
           if (x >> t & 1) a.push_back(x);
           else b.push_back(x);
       }
       for (int x : g) {
           if (x >> t & 1) c.push_back(x);
           else d.push_back(x);
       }
       int A = a.size(), B = b.size(), Cc = c.size(), D = d.size();
       if (K >> t & 1) {
           vector<int> p = work(t - 1, a, d), q = work(t - 1, b, c);
           for (int i = 0; i < (int)p.size(); i++)
               for (int j = 0; j < (int)q.size(); j++)
                   if (i + j < (int)ans.size()) ans[i + j] = (ans[i + j] + p[i] * q[j]) % M;
       } else {
           vector<int> p = work(t - 1, a, c), q = work(t - 1, b, d);
           for (int i = 0; i < (int)p.size() && i <= min(A, Cc); i++)
               for (int j = 0; j < (int)q.size() && j <= min(B, D); j++) {
                   if (!p[i] || !q[j]) continue;
                   for (int x = 0; x + i <= A && x + j <= D; x++)
                       for (int y = 0; y + i <= Cc && y + j <= B; y++) {
                           int w = p[i] * q[j] % M * C[A - i][x] % M * C[D - j][x] % M * fac[x] % M;
                           w = w * C[Cc - i][y] % M * C[B - j][y] % M * fac[y] % M;
                           ans[i + j + x + y] = (ans[i + j + x + y] + w) % M;
                       }
               }
       }
       return ans;
   }

   signed main() {
       fac[0] = 1;
       for (int i = 1; i < N; i++) fac[i] = fac[i - 1] * i % M;
       for (int i = 0; i < N; i++) {
           C[i][0] = 1;
           for (int j = 1; j <= i; j++) C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % M;
       }
       int n;
       cin >> n >> K;
       vector<int> a(n), b(n);
       for (int &x : a) cin >> x;
       for (int &x : b) cin >> x;
       vector<int> ans = work(59, a, b);
       for (int i = 1; i <= n; i++) cout << ans[i] << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：最坏 $O(60 n^4)$，实际上每层点集都在分裂，四重循环的范围很小。
   - **`x + i <= A`**：完全二分图 $(A_1, B_0)$ 那部分，左边只剩 $A_1$ 里没被递归部分用掉的 $A - i$ 个点，右边只剩 $D - j$ 个。
   - **为什么返回多项式**：题目要所有大小的答案，不相交的块相乘就是卷积，这是 1.3 第 2 块。

## 练习

每题后面写的是用到哪一节。

**必做**

1. [CF 451E Devu and Flowers](https://codeforces.com/problemset/problem/451/E)：2.1。
2. [洛谷 P6078 Sweets](https://www.luogu.com.cn/problem/P6078)：2.1 的区间版本。
3. [Gym 105588 I Items](https://codeforces.com/gym/105588/problem/I)：2.2。
4. [Gym 103389 E 被遗忘的计划](https://codeforces.com/gym/103389/problem/E)：2.3。
5. [Gym 106072 K The Only Heart](https://codeforces.com/gym/106072/problem/K)：2.4。
6. [Gym 105358 K Match](https://codeforces.com/gym/105358/problem/K)：2.5。

## 和其他文章的连接

- 2.1 生成函数展开出的就是容斥，[C0](/zh/algo/c0-contest-math-overview/) 2.3 用容斥的语言讲同一件事。
- 2.2 的快速幂、2.4 的乘法在规模大时都要换成 [G1](/zh/algo/g1-convolution-ntt/) 的 NTT；2.3 的 max-plus 不能换。
- 2.4 的“往下放”和普通换根 DP 一样，只是放下去的是多项式。
- 带标号的对象（排列、有编号的点）用指数生成函数，因子求逆、开方、ln、exp 见 [G3](/zh/algo/g3-egf-power-series/)。
