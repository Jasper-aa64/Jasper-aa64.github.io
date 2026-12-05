---
title: "K1：组合数"
date: 2026-12-02
slug: "k1-binomial-coefficients"
categories: [Combinatorics]
tags: [math, combinatorics, binomial, hockey-stick, stars-and-bars]
description: "推式子最后几乎都落在组合数上：模数是大素数时预处理阶乘和逆阶乘，O(1) 取一个组合数；模数是小素数用 Lucas，不是素数用杨辉三角或下降幂。范德蒙德卷积、朱世杰恒等式、两步选、吸收这几条恒等式把一层求和收成一个组合数，两边数的都是同一批方案。插板法把不定方程的解数写成组合数，有上界时再容斥。例题：CF 300C 枚举一个量、CF 869C 分组相乘、CF 1312D 分步选、CF 991E 多重集排列、CF 140E 任意模数、CF 2127F 交换求和再用朱世杰收区间和。"
weight: 21
math: true
toc: true
---
推式子推到最后，几乎都落在组合数上，要过三关：

- **算得出**：模数是大素数时预处理阶乘和逆阶乘，之后每个组合数 $O(1)$；模数是小素数或者不是素数时，换 Lucas 定理、杨辉三角或下降幂。
- **收得掉**：一层带组合数的求和，常靠范德蒙德卷积、朱世杰恒等式这几条收成一个组合数。[C0](/zh/algo/c0-contest-math-overview/) 第 2 节的推导，最后一步大多落在这里。
- **建得出模型**：不定方程的解数（插板）、几组互不干扰再相乘、多重集排列，这些模型要一眼认出来。

容斥和二项式反演见 C0 的 2.3 和 2.5，这篇只在插板有上界时用到一次。

## 1. 组合数：怎么算、怎么收

### 1.1 定义和三条递推

**$\binom{n}{m}$ 是从 $n$ 个不同元素里选 $m$ 个的方案数。$m < 0$ 或 $m > n$ 时约定为 0，推式子时边界就不用单独讨论。**

1. **三条递推，各对应一种数法**
   - **杨辉三角 $\binom{n}{m} = \binom{n-1}{m-1} + \binom{n-1}{m}$**：看最后一个元素选不选。它只用加法，模数不是素数时也能用。
   - **吸收 $m \binom{n}{m} = n \binom{n-1}{m-1}$**：两边都是“选 $m$ 个人再从中定一个组长”，左边先选人再定组长，右边先定组长再补 $m - 1$ 个。求和里出现 $i \binom{n}{i}$ 时，用它把 $i$ 消掉。
   - **相邻项 $\binom{n}{m} = \frac{n-m+1}{m} \binom{n}{m-1}$**：$n$ 固定、$m$ 从小到大一项一项推，$n$ 很大而 $m$ 不大时用。
2. **二项式定理给出的几个和**
   - **定理本身**：$(a+b)^n = \sum_k \binom{n}{k} a^k b^{n-k}$。展开时每个括号挑 $a$ 或 $b$，恰好挑到 $k$ 次 $a$ 的方式有 $\binom{n}{k}$ 种。
   - **全部求和**：$\sum_i \binom{n}{i} = 2^n$，取 $a = b = 1$。
   - **交错和**：$\sum_i (-1)^i \binom{n}{i} = [n = 0]$，取 $a = 1$、$b = -1$。容斥里的正负相消靠的就是它（C0 2.3）。
   - **一阶矩**：$\sum_i i \binom{n}{i} = n 2^{n-1}$，用吸收把 $i$ 消掉，剩下 $n \sum_i \binom{n-1}{i-1}$。
     - **核对 $n = 2$**：$0 + 2 + 2 = 4 = 2 \cdot 2$。
   - **二阶矩**：$\sum_i i^2 \binom{n}{i} = n(n+1) 2^{n-2}$。把 $i^2$ 拆成 $i(i-1) + i$，前一半是“先定两个人”，$\sum_i i(i-1) \binom{n}{i} = n(n-1) 2^{n-2}$，再加上一阶矩。
     - **核对 $n = 2$**：$0 + 1 \cdot 2 + 4 \cdot 1 = 6 = 2 \cdot 3 \cdot 1$。

### 1.2 取模：看模数是不是素数、$n$ 有多大

**组合数怎么算，取决于两件事：模数是不是素数，$n$ 有多大。**

1. **模数是大素数、$n$ 到 $10^7$：预处理阶乘和逆阶乘**
   - **做法**：$\binom{n}{m} = \frac{n!}{m! \, (n-m)!}$，除法换成乘逆元。先算出 $N!$，用费马小定理求一次 $(N!)^{-1}$，再倒着推 $((i-1)!)^{-1} = (i!)^{-1} \cdot i$，整个过程只做一次快速幂。
   - **复杂度**：预处理 $O(N + \log P)$，之后每个组合数 $O(1)$。
   - **模板**：下面的例题都接在这段后面，模数 `P` 按题改。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long
   const int P = 998244353, N = 2000005;
   int fac[N], ifac[N];
   int qp(int a, int e = P - 2) {
       int r = 1;
       a %= P;
       while (e) {
           if (e & 1) r = r * a % P;
           a = a * a % P;
           e >>= 1;
       }
       return r;
   }
   void init(int n) {
       fac[0] = 1;
       for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % P;
       ifac[n] = qp(fac[n]);
       for (int i = n; i >= 1; i--) ifac[i - 1] = ifac[i] * i % P;
   }
   int C(int n, int m) {
       if (m < 0 || m > n) return 0;
       return fac[n] * ifac[m] % P * ifac[n - m] % P;
   }
   ```

   - **`C` 里的越界判断**：$m > n$ 已经包含了 $n < 0$ 的情况，推出来的式子里上指标变成负数时，直接返回 0。
   - **$n$ 很大、$m$ 不大**：比如 $n = 10^{18}$、$m \le 10^6$，用 $\binom{n}{m} = \frac{n(n-1)\cdots(n-m+1)}{m!}$，分子 $m$ 个数先对 $P$ 取模再连乘，$O(m)$。
2. **模数是小素数 $p$、$n$ 很大：Lucas 定理**
   - **定理**：$\binom{n}{m} \equiv \binom{\lfloor n/p \rfloor}{\lfloor m/p \rfloor} \binom{n \bmod p}{m \bmod p} \pmod p$。递归下去，就是把 $n$、$m$ 写成 $p$ 进制，每一位各取一个组合数再相乘。
   - **复杂度**：$O(\log_p n)$ 层，每层算一个上指标小于 $p$ 的组合数。下面这份每层 $O(p)$，$p$ 到 $10^5$ 左右可以；询问很多时，先把模 $p$ 的阶乘预处理出来。

   ```cpp
   int qpm(int a, int e, int p) {
       int r = 1;
       a %= p;
       while (e) {
           if (e & 1) r = r * a % p;
           a = a * a % p;
           e >>= 1;
       }
       return r;
   }
   int lucas(int n, int m, int p) {
       if (m == 0) return 1;
       int a = n % p, b = m % p;
       if (b > a) return 0;
       int x = 1, y = 1;
       for (int i = 0; i < b; i++) {
           x = x * (a - i) % p;
           y = y * (i + 1) % p;
       }
       return x * qpm(y, p - 2, p) % p * lucas(n / p, m / p, p) % p;
   }
   ```

   - **模 2 的推论**：$\binom{n}{i}$ 是奇数，当且仅当 $i$ 的二进制位都在 $n$ 里，也就是 `(i & n) == i`。每一位上的组合数只有 $\binom{0}{1} = 0$ 这一种会是 0。
     - **核对 $n = 4$**：$\binom{4}{i} = 1, 4, 6, 4, 1$，奇数只有 $i = 0$ 和 $i = 4$，正是 $100_2$ 的两个子集。
3. **模数不是素数：只用加法或乘法**
   - **$n$ 到 5000 左右**：杨辉三角 $O(n^2)$ 预处理，只有加法，任何模数都能用。
   - **只需要排列数 $A_m^k = m(m-1) \cdots (m-k+1)$**：直接连乘，不需要除法。很多式子里的 $\binom{m}{k} \cdot k!$ 本来就是 $A_m^k$，模数不是素数时不要拆成组合数再乘阶乘（2.5）。

### 1.3 恒等式：把一层求和收成一个组合数

> 组合恒等式的本质：两边数的是同一批方案，只是分类的方式不同。

下面每一条都先写式子，再写它数的是什么。认式子时看下指标和上指标怎么变。

1. **范德蒙德卷积：两堆合成一堆**
   - **式子**：$\sum_i \binom{a}{i} \binom{b}{n-i} = \binom{a+b}{n}$。
   - **数的是什么**：从 $a + b$ 个里选 $n$ 个，按第一堆里选了几个分类。
   - **下指标相等的变形**：把 $\binom{b}{i}$ 写成 $\binom{b}{b-i}$，下指标加起来就是常数 $b$，得到 $\sum_i \binom{a}{i} \binom{b}{i} = \binom{a+b}{b}$。[C0](/zh/algo/c0-contest-math-overview/) 2.6 例 2 用的就是这个形式。
   - **特例**：$\sum_i \binom{n}{i}^2 = \binom{2n}{n}$。
     - **核对 $n = 2$**：$1 + 4 + 1 = 6 = \binom{4}{2}$。
   - **怎么认出来**：两个组合数相乘、对公共下标求和，两个下指标加起来是常数，或者两个下指标相等。
2. **朱世杰恒等式（hockey stick）：一列组合数求和**
   - **式子**：$\sum_{i=r}^{n} \binom{i}{r} = \binom{n+1}{r+1}$。区间版是 $\sum_{i=a}^{b} \binom{i}{r} = \binom{b+1}{r+1} - \binom{a}{r+1}$。
   - **数的是什么**：从 $0, 1, \dots, n$ 里选 $r + 1$ 个数，按最大的那个是 $i$ 分类，其余 $r$ 个从比它小的 $i$ 个数里选。
     - **核对**：$\sum_{i=1}^{3} \binom{i}{1} = 1 + 2 + 3 = 6 = \binom{4}{2}$。
   - **怎么认出来**：下指标不变，上指标跑过一段连续整数。上下指标一起变的 $\binom{t+r}{t}$，先用对称性换成 $\binom{t+r}{r}$，下指标就不变了。
3. **两步选：先选大的再选小的，等于先选小的再补大的**
   - **式子**：$\binom{n}{r} \binom{r}{k} = \binom{n}{k} \binom{n-k}{r-k}$。
   - **数的是什么**：先选 $r$ 个再从中选 $k$ 个，等于先定这 $k$ 个，再从剩下 $n - k$ 个里补 $r - k$ 个。
   - **用途**：对 $r$ 求和时，右边只剩 $\binom{n-k}{r-k}$ 在变，$\sum_r \binom{n}{r} \binom{r}{k} = \binom{n}{k} 2^{n-k}$。这就是 C0 2.2 里交换求和的例子。
4. **吸收配朱世杰：求和里多乘一个 $t$**
   - **式子**：$t \binom{t+r}{r} = (r+1) \binom{t+r}{r+1}$，是 1.1 的吸收换了个写法。
     - **核对 $t = 2$、$r = 1$**：$2 \cdot \binom{3}{1} = 6$，$2 \cdot \binom{3}{2} = 6$。
   - **用途**：$\sum_t t \binom{t+r}{r}$ 先用这条把 $t$ 去掉，变成 $(r+1) \sum_t \binom{t+r}{r+1}$，再用朱世杰收掉。2.6 用到。

### 1.4 插板：不定方程的解数

**$x_1 + \cdots + x_n = S$ 的非负整数解，相当于 $S$ 个球排成一行、往里插 $n - 1$ 块板，共 $\binom{S+n-1}{n-1}$ 个。**

1. **四种常见的约束，都先化成非负解**
   - **$x_i \ge 0$**：$\binom{S+n-1}{n-1}$。
   - **$x_i \ge 1$**：令 $y_i = x_i - 1$，变成和为 $S - n$ 的非负解，共 $\binom{S-1}{n-1}$ 个。
   - **$x_i \ge l_i$**：令 $y_i = x_i - l_i$，和变成 $S - \sum l_i$。
   - **和不超过 $S$**：加一个松弛变量 $x_{n+1} = S - \sum x_i \ge 0$，变成 $n + 1$ 个变量的和恰好是 $S$。
2. **例子：$x + y + z \le n$ 的正整数解个数**
   - **按和分类，再用朱世杰**：和为 $s$ 的正整数解有 $\binom{s-1}{2}$ 个，$s$ 从 3 到 $n$，$\sum_{s=3}^{n} \binom{s-1}{2} = \binom{n}{3}$。
   - **用松弛变量一步得到**：令 $w = n - (x+y+z) + 1 \ge 1$，四个正整数的和是 $n + 1$，共 $\binom{n}{3}$ 个。两条路得到同一个式子。
     - **核对 $n = 4$**：和为 3 的只有 $(1,1,1)$，和为 4 的有 3 个，共 $4 = \binom{4}{3}$。
3. **每个变量都不超过 $k$：容斥**
   - **钦定 $j$ 个变量超过上界**：这 $j$ 个先各减去 $k + 1$，其余不管，再按 $j$ 带正负号求和：

     $$\sum_{j \ge 0} (-1)^j \binom{n}{j} \binom{S - j(k+1) + n - 1}{n - 1}.$$

     只有 $S - j(k+1) \ge 0$ 的项不为 0，$j$ 到 $\lfloor S/(k+1) \rfloor$ 为止，复杂度 $O(S/k)$。
     - **符号形式（一个都不满足）**：$N\big((1-A_1)(1-A_2)\cdots(1-A_n)\big) = \sum_{j \ge 0} (-1)^j \binom{n}{j} N(A_1 A_2 \cdots A_j)$，$A_i$ 是“$x_i \ge k + 1$”，$N(A_1 \cdots A_j)$ 就是上式里的 $\binom{S - j(k+1) + n - 1}{n - 1}$。
     - **核对 $n = 2$、$k = 1$、$S = 2$**：只有 $(1, 1)$ 一个解。公式是 $\binom{3}{1} - 2 \binom{1}{1} = 1$。
   - **上界各不相同**：容斥要 $2^n$ 项。改成逐个变量乘上 $(1 + x + \cdots + x^{u_i})$，用前缀和做 DP，$O(nS)$，见 [G2](/zh/algo/g2-ogf-modeling/)。

## 2. 用途：几种怎么认出来的题

### 2.1 枚举一个量再乘组合数：CF 300C

**考法是“对象很多，但由一个取值少的量决定形状”：枚举这个量，每个取值对应的对象个数是一个组合数。**

[CF 300C Beautiful Numbers](https://codeforces.com/problemset/problem/300/C)

1. **题面**：给两个数字 $a < b$（$1 \le a < b \le 9$）。只由 $a$、$b$ 组成的正整数叫好数，数字和也是好数的好数叫优秀数。求恰好 $n$ 位的优秀数个数，模 $10^9 + 7$（$n \le 10^6$）。
   - **样例**：输入 `1 3 3` 输出 `1`（只有 111）；输入 `2 3 10` 输出 `165`。
2. **思路**
   - **数字和只由 $a$ 的个数决定**：设有 $k$ 个 $a$，数字和是 $ka + (n-k)b$，和 $a$ 放在哪些位置无关。
   - **每个 $k$ 贡献 $\binom{n}{k}$**：数字和是好数时，从 $n$ 位里选 $k$ 位放 $a$，共 $\binom{n}{k}$ 个优秀数。
     - **核对样例 1**：$k = 3$ 时和为 3，是好数，贡献 $\binom{3}{3} = 1$。$k = 2, 1, 0$ 时和为 5、7、9，都不是。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int a, b, n;
       cin >> a >> b >> n;
       init(n);
       int ans = 0;
       for (int k = 0; k <= n; k++) {
           int s = k * a + (n - k) * b;
           bool ok = true;
           while (s) {
               if (s % 10 != a && s % 10 != b) ok = false;
               s /= 10;
           }
           if (ok) ans = (ans + C(n, k)) % P;
       }
       cout << ans << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(n \log_{10}(9n))$。
   - **模数是 $10^9 + 7$**：模板里的 `P` 要改。

### 2.2 几组互不干扰：各自算完再相乘，CF 869C

**考法是“限制只发生在两组之间”：把限制翻译成每一对组之间的结构，各对独立，方案数相乘。**

[CF 869C The Intriguing Obsession](https://codeforces.com/problemset/problem/869/C)

1. **题面**：红、蓝、紫三种颜色的岛各有 $a$、$b$、$c$ 个（都不超过 5000）。任意两岛之间可以架一座长度为 1 的桥，要求同色的两岛之间最短距离至少为 3。求架桥方案数，模 998244353。
   - **样例**：`1 1 1` 输出 `8`；`1 2 2` 输出 `63`。
2. **思路**
   - **同色之间不能直接连**：距离会是 1。
   - **同色的两个岛不能有公共邻居**：距离会是 2。所以红、蓝两组之间，每个蓝岛最多连一个红岛，每个红岛也最多连一个蓝岛，红蓝之间的桥是一个匹配。
   - **三对颜色之间互不影响**：红蓝、红紫、蓝紫三个匹配各选各的，答案是三个匹配数相乘。
   - **完全二部图 $K_{x,y}$ 的匹配数**：选 $k$ 条边，两边各选 $k$ 个点，再一一配对：$\sum_k \binom{x}{k} \binom{y}{k} k!$。
     - **核对样例 1**：每对颜色是 $1 + 1 = 2$ 种（不连、连），$2^3 = 8$。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int a, b, c;
       cin >> a >> b >> c;
       init(5000);
       auto g = [&](int x, int y) {
           int r = 0;
           for (int k = 0; k <= min(x, y); k++) r = (r + C(x, k) * C(y, k) % P * fac[k]) % P;
           return r;
       };
       cout << g(a, b) * g(a, c) % P * g(b, c) % P << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(a + b + c)$。
   - **“距离至少 3”要拆成两条**：距离 1 是同色不连，距离 2 是同色不共享邻居。只想到第一条，会以为任意两色之间可以随便连。

### 2.3 把方案拆成几步各自选：CF 1312D

**考法是“结构被几个条件钉死”：按“先选哪些值、再定谁重复、最后定放哪边”分步，每步一个组合数，相乘。**

[CF 1312D Count the Arrays](https://codeforces.com/problemset/problem/1312/D)

1. **题面**：数 $n$ 个元素、每个元素在 $1..m$ 里的数组，要求恰好有一对元素相等，并且先严格递增、再严格递减（$2 \le n \le m \le 2 \times 10^5$），模 998244353。
   - **样例**：`3 4` 输出 `6`，是 $[1,2,1]$、$[1,3,1]$、$[1,4,1]$、$[2,3,2]$、$[2,4,2]$、$[3,4,3]$。
2. **思路**
   - **选值**：只有一对相等，所以一共 $n - 1$ 个不同的值，从 $m$ 个里选，$\binom{m}{n-1}$。
   - **定谁重复**：最大值是峰顶，只能出现一次；重复的那个值要在峰顶两边各出现一次，从其余 $n - 2$ 个值里选一个，$n - 2$ 种。
   - **定其余的值放哪边**：剩下 $n - 3$ 个值各自放在峰顶左边或右边，放好以后顺序就定了，$2^{n-3}$ 种。
   - **答案**：$\binom{m}{n-1} (n-2) \, 2^{n-3}$。
     - **核对样例 1**：$\binom{4}{2} \cdot 1 \cdot 2^0 = 6$。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n, m;
       cin >> n >> m;
       if (n == 2) {
           cout << 0 << "\n";
           return 0;
       }
       init(m);
       cout << C(m, n - 1) * (n - 2) % P * qp(2, n - 3) % P << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(m)$ 预处理。
   - **$n = 2$ 要特判**：答案是 0，而且 $2^{n-3}$ 的指数是 $-1$，这份 `qp` 对负指数会死循环。

### 2.4 多重集排列，扣掉首位为 0：CF 991E

**考法是“同一个数字可以出现多次”：枚举每种数字用几个，每种用法是一个多重集排列 $\frac{L!}{\prod c_d!}$，首位不能是 0 用对称性扣掉。**

[CF 991E Bus Number](https://codeforces.com/problemset/problem/991/E)

1. **题面**：给一个看到的车牌号 $n$（$n \le 10^{18}$）。真实车牌号里出现的数字，都在看到的号里出现过；看到的号里出现过的数字，真实号里每种至少出现一次、至多出现看到的那么多次；真实号不能以 0 开头。求可能的真实车牌号个数，不取模。
   - **样例**：`97` 输出 `2`；`2028` 输出 `13`。
2. **思路**
   - **枚举每种数字用几个**：看到的号里数字 $d$ 出现 $\text{cnt}_d$ 次，真实号用 $c_d \in [1, \text{cnt}_d]$ 个。最多 19 位，所有 $(c_0, \dots, c_9)$ 的组合不超过几千种。
   - **一种用法的排列数**：长度 $L = \sum c_d$，多重集排列 $\frac{L!}{\prod_d c_d!}$。
   - **首位为 0 的占 $\frac{c_0}{L}$**：所有排列里，每个位置上是 0 的机会相同，所以首位是 0 的排列占 $\frac{c_0}{L}$。这一种用法的贡献是 $\frac{L!}{\prod c_d!} \cdot \left(1 - \frac{c_0}{L}\right)$。
     - **核对样例 2**：2 用一个时 $L = 3$，$\frac{3!}{1} = 6$，扣掉 $6 \cdot \frac{1}{3} = 2$，剩 4。2 用两个时 $L = 4$，$\frac{4!}{2!} = 12$，扣掉 3，剩 9。合计 13。

   ```cpp
   signed main() {
       string s;
       cin >> s;
       vector<int> cnt(10, 0), c(10, 0), f(20, 1);
       for (char ch : s) cnt[ch - '0']++;
       for (int i = 1; i < 20; i++) f[i] = f[i - 1] * i;
       for (int d = 0; d < 10; d++)
           if (cnt[d]) c[d] = 1;
       int ans = 0;
       while (true) {
           int L = 0, q = 1;
           for (int d = 0; d < 10; d++) {
               L += c[d];
               q *= f[c[d]];
           }
           ans += f[L] / q - f[L] / q * c[0] / L;
           int d = 0;
           while (d < 10 && (cnt[d] == 0 || c[d] == cnt[d])) {
               if (cnt[d]) c[d] = 1;
               d++;
           }
           if (d == 10) break;
           c[d]++;
       }
       cout << ans << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：状态数 $\prod_d \text{cnt}_d$，每个 $O(10)$。
   - **不取模，用精确整数**：$19! \approx 1.2 \times 10^{17}$，在 `long long` 范围内。`f[L] / q * c[0]` 先除后乘，最大约 $2.3 \times 10^{18}$，也不溢出。
   - **`f[L] / q * c[0] / L` 是整数**：它就是首位为 0 的排列数 $\frac{(L-1)!}{(c_0 - 1)! \prod_{d \ne 0} c_d!}$，所以这里的整除没有误差。

### 2.5 模数不是素数：用下降幂代替组合数，CF 140E

**考法是“模数 $p$ 由输入给出、不保证是素数”：不能用逆元，把 $\binom{m}{k} k!$ 写成下降幂 $A_m^k$ 直接连乘。**

[CF 140E New Year Garland](https://codeforces.com/problemset/problem/140/E)

1. **题面**：$m$ 种颜色的灯泡挂成 $n$ 层，第 $i$ 层有 $l_i$ 个灯泡（$l_i \le 5000$，$\sum l_i \le 10^7$，$n, m \le 10^6$）。同一层相邻两个颜色不同，相邻两层用到的颜色集合不同。求方案数模 $p$（$2 \le p \le 10^9$，不一定是素数）。
   - **样例**：`3 2 1000` 和 `3 1 2` 输出 `8`；`1 1 1000` 和 `5` 输出 `0`。
2. **思路**
   - **先不管颜色名**：$a_{s,k}$ 是长度 $s$、恰好用 $k$ 种颜色、相邻不同的方案数，颜色按第一次出现的顺序编号。第 $s$ 个位置用新颜色，从 $a_{s-1,k-1}$ 转移；用旧颜色，不能和前一个相同，有 $k - 1$ 种：

     $$a_{s,k} = a_{s-1,k-1} + (k-1) \, a_{s-1,k}.$$

   - **再给编号配上真实颜色**：编号 $1..k$ 依次配给 $m$ 种颜色里不同的 $k$ 种，有 $A_m^k = m(m-1)\cdots(m-k+1)$ 种。一层恰好用 $k$ 种具体颜色的方案数是 $A_m^k \, a_{l,k}$。
   - **层间 DP 只记本层用了几种颜色**：$d_i[k]$ 是前 $i$ 层都合法、第 $i$ 层用了 $k$ 种的方案数，$S_{i-1} = \sum_t d_{i-1}[t]$。不管“集合不同”时是 $A_m^k \, S_{i-1} \, a_{l_i,k}$；要扣掉和上一层集合相同的情况，只可能出现在上一层也用 $k$ 种时，这时颜色集合已经定了，编号配颜色只有 $k!$ 种：

     $$d_i[k] = a_{l_i,k} \left( A_m^k \, S_{i-1} - k! \, d_{i-1}[k] \right).$$

     - **核对样例 1**：第 1 层长 3、只能用 2 种，$a_{3,2} = 1$，$d_1[2] = A_2^2 = 2$。第 2 层长 1，$d_2[1] = A_2^1 \cdot 2 = 4$。第 3 层长 2、用 2 种，上一层只用了 1 种，不用扣，$d_3[2] = A_2^2 \cdot 4 = 8$。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n, m, p;
       cin >> n >> m >> p;
       vector<int> l(n);
       int mx = 0;
       for (int i = 0; i < n; i++) {
           cin >> l[i];
           mx = max(mx, l[i]);
       }
       vector<vector<int32_t>> a(mx + 1);
       for (int s = 0; s <= mx; s++) a[s].assign(s + 1, 0);
       a[1][1] = 1 % p;
       for (int s = 2; s <= mx; s++)
           for (int k = 1; k <= s; k++) {
               int v = a[s - 1][k - 1];
               if (k <= s - 1) v += a[s - 1][k] * (k - 1) % p;
               a[s][k] = v % p;
           }
       vector<int> A(mx + 1), f(mx + 1), pre(mx + 1, 0), cur(mx + 1, 0);
       A[0] = 1 % p;
       f[0] = 1 % p;
       for (int k = 1; k <= mx; k++) {
           if (k > m) A[k] = 0;
           else A[k] = A[k - 1] * ((m - k + 1) % p) % p;
           f[k] = f[k - 1] * k % p;
       }
       int S = 1 % p, pl = 0;
       for (int i = 0; i < n; i++) {
           int t = 0;
           for (int k = 1; k <= l[i]; k++) {
               int same = 0;
               if (k <= pl) same = f[k] * pre[k] % p;
               cur[k] = a[l[i]][k] * ((A[k] * S - same) % p + p) % p;
               t = (t + cur[k]) % p;
           }
           swap(pre, cur);
           pl = l[i];
           S = t;
       }
       cout << S << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$a$ 表 $O(\max l^2)$，约 $1.25 \times 10^7$ 个格子；层间 DP $O(\sum l_i)$。
   - **$a$ 表用 32 位存**：值都小于 $p \le 10^9$，下三角用 `int32_t` 约 50 MB，用 `long long` 要翻倍。
   - **不要每层清空整个数组**：$n$ 到 $10^6$ 层，每层清 5000 个就是 $5 \times 10^9$。记下上一层的长度 `pl`，只读它以内的部分。
   - **第一层不用特判**：让 $S_0 = 1$、$d_0$ 全为 0，第一层就是 $A_m^k \, a_{l_1,k}$。

### 2.6 交换求和以后用朱世杰收区间和：CF 2127F

**考法是“对每个最大值，算一个带上界的不定方程的加权解数之和”：插板加容斥写出来是三层求和，交换求和、换元以后，内层是一段连续的组合数，用朱世杰收掉。**

[CF 2127F Hamed and AghaBalaSar](https://codeforces.com/problemset/problem/2127/F)

1. **题面**：长为 $n$ 的数组 $a$，元素在 $[0, m]$ 里，和为 $m$，并且 $a_n$ 是最大值，这样的数组叫 snake 数组。$f(a)$ 从 $pos = 1$ 开始：如果 $a_{pos} < a_n$，就跳到右边第一个比它大的位置，把差值加进答案；否则 $pos$ 加 1，直到 $pos = n$。求所有 snake 数组的 $f(a)$ 之和，模 $10^9 + 7$（$2 \le n \le 2 \times 10^5$，$\sum m \le 2 \times 10^5$，最多 $10^4$ 组）。
   - **样例**：`2 5` 输出 `9`；`3 4` 输出 `14`。
2. **思路**
   - **$f(a)$ 是若干段的“最大值减段首”**：记最大值 $M = a_n$。从一个小于 $M$ 的位置出发一路跳“右边第一个更大的”，增量加起来是 $M$ 减去出发点的值，并停在之后第一个等于 $M$ 的位置。所以出发点是 $a_1$（如果 $a_1 < M$），以及紧跟在某个 $M$ 后面、又小于 $M$ 的位置：

     $$f(a) = \sum_{i=1}^{n-1} (M - a_i) \big[\, a_i < M \text{ 且 } (i = 1 \text{ 或 } a_{i-1} = M) \,\big].$$

   - **枚举 $M$，按位置算贡献**：前 $n - 1$ 个数在 $[0, M]$ 里，和为 $S = m - M$。记 $\text{Cnt}(t, y)$ 为 $t$ 个 $[0, M]$ 里的数和为 $y$ 的方案数。位置 1 取 $x < M$ 时，其余 $n - 2$ 个数和为 $S - x$；位置 $i \ge 2$ 要求 $a_{i-1} = M$、$a_i = x$，其余 $n - 3$ 个数和为 $S - M - x$，这样的位置有 $n - 2$ 个，贡献相同：

     $$\begin{aligned} \text{ans} &= \sum_{M=0}^{m} \Big( G(n-2,\ S) + (n-2) \, G(n-3,\ S - M) \Big), \\ G(t, L) &= \sum_{x=0}^{M-1} (M - x) \, \text{Cnt}(t, L - x). \end{aligned}$$

   - **$\text{Cnt}$ 用 1.4 第 3 点的容斥**：记 $r = t - 1$，$\text{Cnt}(t, y) = \sum_j (-1)^j \binom{t}{j} \binom{y - j(M+1) + r}{r}$。代进 $G$ 是三层求和，直接算最坏 $O(m^2)$。
   - **交换求和，把 $j$ 提到外层**：两层都是有限和，可以交换。固定 $j$ 后令 $u = L - j(M+1) - x$，$x$ 从 0 到 $M - 1$ 时，$u$ 跑过一段连续整数 $[\alpha, \beta]$，$\beta = L - j(M+1)$，$\alpha = \max(0,\ \beta - M + 1)$，而 $M - x = u + c_j$，$c_j = M - L + j(M+1)$：

     $$G(t, L) = \sum_j (-1)^j \binom{t}{j} \sum_{u=\alpha}^{\beta} (u + c_j) \binom{u + r}{r}.$$

   - **内层用朱世杰和吸收收掉**：下指标 $r$ 不变、上指标连续，按 1.3 第 2 点和第 4 点，

     $$\begin{aligned} \sum_{u=\alpha}^{\beta} \binom{u+r}{r} &= \binom{\beta+r+1}{r+1} - \binom{\alpha+r}{r+1}, \\ \sum_{u=\alpha}^{\beta} u \binom{u+r}{r} &= (r+1) \left( \binom{\beta+r+1}{r+2} - \binom{\alpha+r}{r+2} \right). \end{aligned}$$

   - **$t = 0$ 单独算**：$\text{Cnt}(0, y) = [y = 0]$，上面的式子在 $r = -1$ 时不成立。这时只有 $x = L$ 一项，$0 \le L \le M - 1$ 时贡献 $M - L$。
     - **核对样例 2（$n = 3$、$m = 4$）**：$t = 1$ 时 $\text{Cnt}(1, y) = [0 \le y \le M]$。$M = 2$ 时位置 1 贡献 $2 + 1 = 3$，位置 2 贡献 $2$；$M = 3$ 时位置 1 贡献 $3 + 2 = 5$；$M = 4$ 时位置 1 贡献 4；$M = 0, 1$ 时都是 0。合计 $5 + 5 + 4 = 14$。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       init(400005);
       auto G = [&](int t, int M, int L) {
           int res = 0;
           if (t < 0 || M == 0) return res;
           if (t == 0) {
               if (0 <= L && L <= M - 1) res = M - L;
               return res;
           }
           int r = t - 1;
           for (int j = 0; j <= t && L - j * (M + 1) >= 0; j++) {
               int be = L - j * (M + 1);
               int al = 0;
               if (be - M + 1 > 0) al = be - M + 1;
               int T0 = (C(be + r + 1, r + 1) - C(al + r, r + 1) + P) % P;
               int T1 = (r + 1) % P * ((C(be + r + 1, r + 2) - C(al + r, r + 2) + P) % P) % P;
               int term = (((M - L + j * (M + 1)) % P + P) % P * T0 + T1) % P * C(t, j) % P;
               if (j % 2 == 1) res = (res - term + P) % P;
               else res = (res + term) % P;
           }
           return res;
       };
       int T;
       cin >> T;
       while (T--) {
           int n, m;
           cin >> n >> m;
           int ans = 0;
           for (int M = 0; M <= m; M++) ans = (ans + G(n - 2, M, m - M) + (n - 2) % P * G(n - 3, M, m - 2 * M)) % P;
           cout << ans << "\n";
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：固定 $M$ 时 $j$ 最多到 $\frac{m}{M+1}$，对 $M$ 求和是调和级数，每组 $O(m \log m)$。
   - **阶乘要开到 $n + m$**：上指标最大是 $\beta + r + 1 \le m + n$，不是 $m$。
   - **题目只保证 $\sum m$ 有界**：$n$ 每组都可以到 $2 \times 10^5$，所以阶乘一次预处理到 $4 \times 10^5$，每组的工作量只能和 $m$ 有关。
   - **模数是 $10^9 + 7$**：模板里的 `P` 要改。

## 3. 计算上的坑

1. **越界的组合数**
   - **`C` 里要判 $m < 0$ 和 $m > n$**：推式子时约定越界为 0，代码里不判就会读到负下标。
   - **朱世杰区间版减的是 $\binom{a}{r+1}$**：区间是 $[a, b]$ 时，减掉的是前 $a$ 项 $\sum_{i < a} \binom{i}{r} = \binom{a}{r+1}$，不是 $\binom{a-1}{r+1}$。
2. **模数**
   - **模数不是素数时不能用逆元**：用杨辉三角、下降幂，或者只用乘法的写法（2.5）。
   - **真实值不大时可以不取模**：2.4 的答案在 `long long` 范围内，用精确整数更简单。
3. **预处理的范围**
   - **按式子里最大的上指标开**：插板是 $S + n - 1$，2.6 是 $n + m$。
4. **快速幂的指数**
   - **指数不能是负数**：$2^{n-3}$ 这类式子在 $n$ 小时要特判（2.3）。

## 练习

每题后面写的是用到哪一节。

**必做**

1. [CF 300C Beautiful Numbers](https://codeforces.com/problemset/problem/300/C)：2.1。
2. [CF 869C The Intriguing Obsession](https://codeforces.com/problemset/problem/869/C)：2.2。
3. [CF 1312D Count the Arrays](https://codeforces.com/problemset/problem/1312/D)：2.3。
4. [CF 991E Bus Number](https://codeforces.com/problemset/problem/991/E)：2.4。
5. [CF 140E New Year Garland](https://codeforces.com/problemset/problem/140/E)：2.5。
6. [CF 2127F Hamed and AghaBalaSar](https://codeforces.com/problemset/problem/2127/F)：2.6。
7. [洛谷 P3807 卢卡斯定理](https://www.luogu.com.cn/problem/P3807)：1.2 第 2 点，模板。

**选做**

8. [洛谷 P2822 组合数问题](https://www.luogu.com.cn/problem/P2822)：1.2 第 3 点，模数不是素数，杨辉三角加二维前缀和。
9. [HDU 7133 Subpermutation](https://vjudge.net/problem/HDU-7133)（2021 CCPC 网络赛重赛）：按 $m$ 排列是否跨过两个相邻的 $n$ 排列分两类。不跨的有 $m! \, (n-m+1)!$ 个，把 $1..m$ 当成一个整体去排。
10. [C0](/zh/algo/c0-contest-math-overview/) 2.6 例 2（CCPC 2026 网络赛 M）：1.3 的范德蒙德卷积和朱世杰恒等式各用一次。

## 和其他文章的连接

- [C0](/zh/algo/c0-contest-math-overview/) 2.2 交换求和的子集对例子，用的是 1.3 的两步选；2.6 例 2 用的是范德蒙德卷积和朱世杰恒等式。
- 1.4 第 3 点的容斥和 C0 2.5 的二项式反演是一回事：钦定一些变量超过上界，按钦定的个数带正负号求和。
- 1.4 上界各不相同时转成生成函数，见 [G2](/zh/algo/g2-ogf-modeling/)；球和盒子各种有区别、没区别的分法见 [G4](/zh/algo/g4-distribution-models/)，插板是“球相同、盒子不同”那一格。
- 1.2 模 2 的 Lucas 推论（$\binom{n}{i}$ 为奇数当且仅当 $i \subseteq n$）是位运算里的子集关系，和 [F1](/zh/algo/f1-fwt-sos/) 的子集和是同一种结构。
