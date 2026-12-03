---
title: "G3：指数生成函数与幂级数运算"
date: 2026-12-01
slug: "g3-egf-power-series"
categories: [Combinatorics]
tags: [math, combinatorics, generating-function, egf]
description: "对象带标号就用指数生成函数：每项除以 n!，乘法变成二项卷积，exp 是“分成若干个无标号的块”，ln 是从“全部”里取出“连通”。写出闭式以后，求逆、开方、ln、exp 当黑箱用，记住各自对常数项的要求。考法：个数的奇偶（POJ 3734）、连通图（洛谷 P4841，ln）、多项分布的期望（CF 891E）、解方程得闭式（CF 438E，开方加求逆）、完全背包计数取 ln 再 exp（牛客 三轮，三模 NTT）、先化简闭式再算（牛客 卷积）。"
weight: 24
math: true
toc: true
---
[G2](/zh/algo/g2-ogf-modeling/) 的生成函数数的是“个数”：选了几个红球、几个蓝球，同色的球不区分。换成下面几类题，它就不够用了：

- **排成一列**：用数字 1、2、3、4 组成 6 位数，同样是“两个 1、两个 2、一个 3、一个 4”，排法有 $\dfrac{6!}{2!\,2!\,1!\,1!}$ 种。
- **有编号的点**：$n$ 个有编号的点能连成多少个连通图。
- **排列和置换**：错排、圆排列、把排列拆成环。

这些对象**带标号**：同样的个数，换一种标号分配就是不同的方案。这篇讲带标号时用的指数生成函数，以及写出闭式以后用到的求逆、开方、ln、exp。乘法本身见 [G1](/zh/algo/g1-convolution-ntt/)。

## 1. 指数生成函数和幂级数运算

> 指数生成函数的本质：每项预先除以 $n!$，两部分合并时“$n$ 个标号分给两边”的 $\binom{n}{i}$ 就自动出现在乘法里。

### 1.1 有标号就用指数生成函数

**数列 $a_n$ 的指数生成函数（EGF）是 $\hat A(x) = \sum_n a_n \dfrac{x^n}{n!}$；两个 EGF 相乘，系数是二项卷积，最后的答案要乘回 $n!$。**

1. **为什么要除以 $n!$**
   - **合并两类带标号的结构**：第一类用 $i$ 个标号有 $a_i$ 种，第二类用 $n - i$ 个有 $b_{n-i}$ 种。$n$ 个标号先分给两边，有 $\binom{n}{i}$ 种分法：

     $$c_n = \sum_{i=0}^{n} \binom{n}{i} a_i b_{n-i} \iff \frac{c_n}{n!} = \sum_{i=0}^{n} \frac{a_i}{i!} \cdot \frac{b_{n-i}}{(n-i)!}.$$

   - **右边正是两个 EGF 相乘**：$\hat C(x) = \hat A(x) \hat B(x)$。除以 $n!$ 是“费用提前”：每一部分先把自己内部的 $i!$ 除掉，合并时就不用再管谁分到了哪些标号。
2. **例子**：用 1、2、3、4 组成 6 位数，每个数字最多用 2 次。
   - **每个数字的因子**：用 0、1、2 次，内部各 1 种，$1 + x + \dfrac{x^2}{2!}$。
   - **答案**：$6! \cdot [x^6] \Bigl(1 + x + \dfrac{x^2}{2}\Bigr)^4$。**读出的系数是 $\dfrac{\text{答案}}{6!}$，要乘回 $6!$。**

> **OGF 还是 EGF：看同样的“个数”换一种标号算不算新方案**
>
> 1. **只关心每类选了几个**（同类不区分，比如背包、不定方程、选同种的花）：OGF，[G2](/zh/algo/g2-ogf-modeling/)。
> 2. **元素各不相同、要分配位置或编号**（排成一列、有编号的点、有编号的人分组）：EGF。
> 3. **人不同但只是“选出一个子集”**（比如从 $s$ 个不同的人里选 $t$ 个）：把 $\binom{s}{t}$ 写进 OGF 的系数也行，[G1](/zh/algo/g1-convolution-ntt/) 2.4 就是这样。

### 1.2 exp 是分块，ln 是取连通

**$\hat G(x)$ 数“一个块”时，$\exp \hat G(x)$ 数“分成若干个无标号的块”；反过来，知道“全部”求“连通”就取 ln。**

1. **为什么是 exp**
   - **分成恰好 $k$ 个块**：如果块有编号，就是 $k$ 个 EGF 相乘 $\hat G^k$；块之间不区分，同一种分法被块的 $k!$ 种编号各算了一次，所以是 $\dfrac{\hat G^k}{k!}$。
   - **任意个块**：$\sum_k \dfrac{\hat G^k}{k!} = \exp \hat G$。
   - **要求 $\hat G(0) = 0$**：块必须非空，否则可以无限添空块，常数项发散。
2. **几个经典对象都是 exp**
   - **集合划分**：一个块内部只有 1 种结构，$\hat G = e^x - 1$。分成 $k$ 块是 $\dfrac{(e^x - 1)^k}{k!}$，系数是第二类斯特林数 $S_2(n, k)$；任意块数是 $\exp(e^x - 1)$，系数是贝尔数。
   - **排列 = 若干个环**：把 $i \to p_i$ 连边，排列拆成若干个环。$k$ 个点的环有 $(k-1)!$ 种，EGF 是 $\sum_k \dfrac{(k-1)!}{k!} x^k = \sum_k \dfrac{x^k}{k} = -\ln(1 - x)$。于是 $\exp(-\ln(1 - x)) = \dfrac{1}{1-x}$，系数乘 $n!$ 正好是 $n!$。
   - **错排 = 没有长度 1 的环**：去掉 $x^1$ 那一项，$\exp(-\ln(1 - x) - x) = \dfrac{e^{-x}}{1 - x}$。
   - **有根树和森林**：深度不超过 $k$ 的有标号有根树，是一个根接上若干棵深度不超过 $k - 1$ 的树，$\hat T_k = x \exp \hat T_{k-1}$；森林是 $\exp \hat T_k$。
3. **怎么用**
   - **块好数、整体难数**：对块的 EGF 做 exp。
   - **整体好数、块难数**：对整体的 EGF 做 ln。典型是“所有图好数（每条边选或不选），连通图难数”，见 2.2。

几种运算在 OGF 和 EGF 下的含义：

| 运算 | OGF（不带标号） | EGF（带标号） |
|---|---|---|
| $A B$ | 两部分按顺序拼接 | 标号分给两部分，各自成结构 |
| $\dfrac{1}{1 - A}$ | 若干个 $A$ 排成一列 | 若干个 $A$ 排成一列 |
| $\exp A$ | （少用） | 若干个 $A$ 组成无序的集合 |
| $\ln$ | 取出不能再拆的部分 | 从“全部”取出“连通” |

### 1.3 常用的 EGF 闭式

1. **等比**：$e^{px} = \sum_n p^n \dfrac{x^n}{n!}$，数列 $1, p, p^2, \dots$。
2. **只取偶数项或奇数项**：$\dfrac{e^x + e^{-x}}{2}$ 对应 $1, 0, 1, 0, \dots$；$\dfrac{e^x - e^{-x}}{2}$ 对应 $0, 1, 0, 1, \dots$。
3. **排列数**：$(1 + x)^n = \sum_i n^{\underline{i}} \dfrac{x^i}{i!}$。
4. **环**：$-\ln(1 - x) = \sum_{n \ge 1} (n-1)! \dfrac{x^n}{n!}$。

### 1.4 幂级数运算：当黑箱用

**写出 $F = \sqrt{\cdots}$、$F = \exp(\cdots)$ 这样的闭式以后，求逆、开方、ln、exp 都是 $O(n \log n)$ 的黑箱；要记的是每个运算对常数项的要求。**

1. **原理只要一句：牛顿迭代**
   - **要解 $h(F) = 0$**：已知 $F$ 的前 $n$ 项 $F_0$，令 $F_1 = F_0 - \dfrac{h(F_0)}{h'(F_0)} \bmod x^{2n}$，前 $2n$ 项就对了。
   - **每次长度翻倍，每次几次乘法**：总共 $O(n \log n)$。求逆是 $h(G) = \dfrac{1}{G} - f$，迭代式 $G \gets G(2 - fG)$。
2. **各运算的条件**
   - **求逆 $f^{-1}$**：要 $[x^0] f \ne 0$。
   - **开方 $\sqrt f$**：模板要 $[x^0] f = 1$。
   - **对数 $\ln f$**：要 $[x^0] f = 1$。算法是 $(\ln f)' = \dfrac{f'}{f}$，求导、求逆、乘、积分。
   - **指数 $\exp f$**：要 $[x^0] f = 0$。
   - **幂 $f^k$**：$[x^0] f = 1$ 时 $\exp(k \ln f)$，这里 **$k$ 要对模数 $p$ 取模**（$k$ 乘的是系数）。常数项不满足时，先提出 $f = c x^u (1 + \cdots)$，$f^k = c^k x^{uk}(1 + \cdots)^k$。
3. **常数项不满足时**：分子分母同时含因子 $x^u$，就一起除掉 $x^u$ 再求逆，见 2.4。

#### 复杂度

都是 $O(n \log n)$，常数依次变大：求逆约 3 次乘法的量，开方要在每层求逆，ln 是一次求逆加一次乘法，exp 每层要一次 ln。$n = 10^5$ 时 exp 约几百毫秒。

#### 模板（接在 G1 的 NTT 模板后面）

```cpp
vector<int> poly_inv(const vector<int> &f, int m) {
    vector<int> g(1, qp(f[0]));
    for (int len = 1; len < m; len <<= 1) {
        vector<int> fc(f.begin(), f.begin() + min((int)f.size(), 2 * len));
        vector<int> t = multiply(multiply(g, g), fc);
        t.resize(2 * len);
        g.resize(2 * len);
        for (int i = 0; i < 2 * len; i++) g[i] = ((2 * g[i] - t[i]) % M + M) % M;
    }
    g.resize(m);
    return g;
}

vector<int> poly_sqrt(const vector<int> &f, int m) {
    vector<int> g(1, 1);
    int i2 = (M + 1) / 2;
    for (int len = 1; len < m; len <<= 1) {
        vector<int> g2 = multiply(g, g), s(2 * len);
        for (int i = 0; i < 2 * len; i++) {
            if (i < (int)f.size()) s[i] = f[i];
            if (i < (int)g2.size()) s[i] = (s[i] + g2[i]) % M;
        }
        g = multiply(s, poly_inv(g, 2 * len));
        g.resize(2 * len);
        for (int &x : g) x = x * i2 % M;
    }
    g.resize(m);
    return g;
}

vector<int> poly_d(const vector<int> &f) {
    vector<int> g(max(0LL, (int)f.size() - 1));
    for (int i = 1; i < (int)f.size(); i++) g[i - 1] = f[i] * i % M;
    return g;
}

vector<int> poly_int(const vector<int> &f) {
    int n = f.size();
    vector<int> g(n + 1), inv(n + 2, 1);
    for (int i = 2; i <= n; i++) inv[i] = (M - M / i) * inv[M % i] % M;
    for (int i = 0; i < n; i++) g[i + 1] = f[i] * inv[i + 1] % M;
    return g;
}

vector<int> poly_ln(const vector<int> &f, int m) {
    vector<int> q = multiply(poly_d(f), poly_inv(f, m));
    q.resize(m - 1);
    vector<int> r = poly_int(q);
    r.resize(m);
    return r;
}

vector<int> poly_exp(const vector<int> &f, int m) {
    vector<int> g(1, 1);
    for (int len = 1; len < m; len <<= 1) {
        vector<int> l = poly_ln(g, 2 * len), d(2 * len);
        for (int i = 0; i < 2 * len; i++) {
            if (i < (int)f.size()) d[i] = f[i];
            d[i] = (d[i] - l[i] + M) % M;
        }
        d[0] = (d[0] + 1) % M;
        g = multiply(g, d);
        g.resize(2 * len);
    }
    g.resize(m);
    return g;
}

vector<int> poly_pow(const vector<int> &f, int k, int m) {
    vector<int> l = poly_ln(f, m);
    for (int &x : l) x = x * (k % M) % M;
    return poly_exp(l, m);
}
```

- **参数 `m` 是要的项数**：返回 $x^0..x^{m-1}$ 的系数。
- **牛顿迭代要输入的前 `m` 项是全的**：`f` 比 `m` 短时后面当 0，这是对的；但不能把只算了一半的数组传进去。
- **exp 的另一种写法是 CDQ 分治**：由 $F' = F G'$ 得 $k f_k = \sum_{i<k} f_i \cdot (k - i) g_{k-i}$，左半边算完贡献给右半边，比牛顿迭代短，模数不是 NTT 模数时更好改，见 2.6。

## 2. 考法

### 2.1 个数的奇偶：POJ 3734

**考法是“排成一列，某几种的个数必须是偶数”：偶数个的 EGF 是 $\dfrac{e^x + e^{-x}}{2}$，乘开以后全是 $e^{px}$，直接读系数。**

[POJ 3734 Blocks](http://poj.org/problem?id=3734)

1. **题面**：一排 $N$ 块砖，每块涂红、蓝、绿、黄之一，要求红色和绿色的块数都是偶数，求方案数模 10007（$T \le 100$，$N \le 10^9$）。
2. **思路**
   1. **砖有位置，用 EGF**：红、绿各 $\dfrac{e^x + e^{-x}}{2}$，蓝、黄各 $e^x$。
   2. **乘开**：

      $$\Bigl(\frac{e^x + e^{-x}}{2}\Bigr)^2 e^{2x} = \frac{e^{4x} + 2 e^{2x} + 1}{4}.$$

   3. **读系数**：$N \ge 1$ 时常数 $\dfrac14$ 不贡献，$N! \cdot [x^N] = \dfrac{4^N + 2 \cdot 2^N}{4} = 4^{N-1} + 2^{N-1}$。
   4. **核对样例**：$N = 1$ 得 2（蓝或黄），$N = 2$ 得 6。

   ```cpp
   #include <iostream>
   #define int long long
   using namespace std;
   const int M = 10007;

   int qp(int a, int e) {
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
       int T;
       cin >> T;
       while (T--) {
           int n;
           cin >> n;
           cout << (qp(4, n - 1) + qp(2, n - 1)) % M << '\n';
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：每组 $O(\log N)$。
   - **为什么不能用 OGF**：用 OGF 数的是“红几块、蓝几块……”的组合，不含排法；同样的块数排在不同位置是不同的涂法，所以要 EGF。
   - **10007 不能除以 4 再取模**：先化成 $4^{N-1} + 2^{N-1}$ 就不用除法。

### 2.2 连通 = ln（全部）：洛谷 P4841

**考法是“有编号的点，数连通的结构”：所有图好数，所有图 = 若干个连通块，连通图的 EGF 是所有图的 EGF 取 ln。**

[洛谷 P4841 城市规划](https://www.luogu.com.cn/problem/P4841)

1. **题面**：$n$ 个点的有标号简单无向连通图个数，模 1004535809（$n \le 130000$）。
2. **思路**
   1. **所有图好数**：每对点连或不连，$g_n = 2^{\binom{n}{2}}$，$\hat G(x) = \sum_n 2^{\binom n2} \dfrac{x^n}{n!}$。
   2. **一个图 = 若干个连通块**：块是连通图、块之间没有顺序，所以 $\hat G = \exp \hat F$，$\hat F$ 是连通图的 EGF。
   3. **取 ln**：$\hat F = \ln \hat G$，答案 $n! \cdot [x^n] \hat F$。$\hat G$ 的常数项是 1，满足 ln 的条件。

   ```cpp
   signed main() {
       int n;
       cin >> n;
       vector<int> fac(n + 1, 1), ifac(n + 1, 1), g(n + 1);
       for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % M;
       ifac[n] = qp(fac[n]);
       for (int i = n; i > 0; i--) ifac[i - 1] = ifac[i] * i % M;
       for (int i = 0; i <= n; i++) g[i] = qp(2, i * (i - 1) / 2 % (M - 1)) * ifac[i] % M;
       vector<int> f = poly_ln(g, n + 1);
       cout << f[n] * fac[n] % M << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(n \log n)$。
   - **模数是 1004535809**：把 G1 模板里的 `M` 改掉，原根仍是 3。
   - **指数 $\binom n2$ 到 $8 \times 10^9$**：用费马小定理对 $M - 1$ 取模再快速幂。
   - **反过来的题**：给连通的、求全部，就是 exp。

### 2.3 多项分布的期望：CF 891E

**考法是“随机选 $k$ 次，每个位置被选的次数服从多项分布”：概率里的 $\dfrac{k!}{\prod p_i!}$ 正是 EGF 的乘法，各位置独立的因子相乘再取 $x^k$ 的系数。**

[CF 891E Lust](https://codeforces.com/problemset/problem/891/E)

1. **题面**：$n$ 个数 $a_i$，$s = 0$。重复 $k$ 次：等概率选一个 $x$，$s$ 加上 $\prod_{i \ne x} a_i$，再令 $a_x$ 减 1。求 $s$ 的期望，模 $10^9 + 7$（$n \le 5000$，$k \le 10^9$）。
2. **思路**
   1. **每一步加的是前后乘积之差**：$a_x$ 减 1 时，总乘积正好减少 $\prod_{i \ne x} a_i$。所以 $s = \prod a_i - \prod (a_i - p_i)$，$p_i$ 是第 $i$ 个数被选的次数，和顺序无关。
   2. **多项分布**：$\Pr(p) = \dfrac{k!}{\prod p_i!} \cdot \dfrac{1}{n^k}$，于是

      $$\mathbb E\Bigl[\prod (a_i - p_i)\Bigr] = \frac{k!}{n^k} \sum_{\sum p_i = k} \prod_i \frac{a_i - p_i}{p_i!} = \frac{k!}{n^k} [x^k] \prod_i \Bigl(\sum_{j \ge 0} \frac{(a_i - j) x^j}{j!}\Bigr).$$

   3. **每个因子有闭式**：$\sum_j \dfrac{(a_i - j)x^j}{j!} = a_i e^x - x e^x = (a_i - x) e^x$。乘起来是 $e^{nx} P(x)$，$P(x) = \prod_i (a_i - x)$ 只有 $n$ 次。
   4. **取系数**：$P(x) = \sum_i c_i x^i$，$e^{nx} = \sum_t \dfrac{n^t x^t}{t!}$，所以

      $$k! \, [x^k] e^{nx} P(x) = \sum_{i=0}^{\min(n,k)} c_i \, n^{k-i} \, k^{\underline{i}}.$$

   5. **$P(x)$ 暴力展开**：乘一个 $(a - x)$ 是 $c'_j = a c_j - c_{j-1}$，总共 $O(n^2)$。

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
       int n, k;
       cin >> n >> k;
       vector<int> c(n + 1);
       c[0] = 1;
       int S = 1;
       for (int i = 1; i <= n; i++) {
           int a;
           cin >> a;
           a %= M;
           S = S * a % M;
           for (int j = i; j >= 0; j--) {
               int v = a * c[j] % M;
               if (j) v = (v - c[j - 1] + M) % M;
               c[j] = v;
           }
       }
       int sum = 0, fall = 1;
       for (int i = 0; i <= n && i <= k; i++) {
           sum = (sum + c[i] * fall % M * qp(n, k - i)) % M;
           fall = fall * ((k - i) % M) % M;
       }
       cout << (S - sum * qp(qp(n, k)) % M + M) % M << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(n^2 + n \log k)$。
   - **`fall` 是下降幂 $k^{\underline{i}}$**：先用再乘 $(k - i)$。
   - **为什么想到 EGF**：概率里出现 $\dfrac{1}{\prod p_i!}$ 且 $\sum p_i = k$，就是 EGF 乘积的系数。

### 2.4 解方程得闭式：CF 438E

**考法是“二叉树、括号序列这类递归结构”：按根拆开写出 $F = 1 + C F^2$，解二次方程得闭式，用开方和求逆算出来。**

[CF 438E The Child and Binary Tree](https://codeforces.com/problemset/problem/438/E)

1. **题面**：给集合 $\{c_1, \dots, c_n\}$，二叉树每个点的权值属于这个集合，树的权值是点权和。对 $s = 1..m$ 求权值为 $s$ 的有根二叉树个数（左右子树有区别），模 998244353（$n, m, c_i \le 10^5$）。
2. **思路**
   1. **按根拆**：非空树 = 根（权 $c$）+ 左子树 + 右子树，三部分权值相加。设 $C(x) = \sum_i x^{c_i}$，$F$ 是答案的 OGF（$f_0 = 1$ 表示空树）：$F = 1 + C F^2$。
   2. **解方程**：$F = \dfrac{1 \pm \sqrt{1 - 4C}}{2C}$。
   3. **选符号**：$C(0) = 0$。取“$+$”时分子趋于 2、分母趋于 0，不是形式幂级数；只能取“$-$”，再上下同乘 $1 + \sqrt{1 - 4C}$：

      $$F = \frac{1 - \sqrt{1 - 4C}}{2C} = \frac{2}{1 + \sqrt{1 - 4C}}.$$

   4. **右边分母常数项是 2**：能直接求逆。开方的输入 $1 - 4C$ 常数项是 1，满足条件。

   ```cpp
   signed main() {
       int n, m;
       cin >> n >> m;
       vector<int> A(m + 1);
       A[0] = 1;
       for (int i = 0; i < n; i++) {
           int c;
           cin >> c;
           if (c <= m) A[c] = (A[c] - 4 + M) % M;
       }
       vector<int> S = poly_sqrt(A, m + 1);
       S[0] = (S[0] + 1) % M;
       vector<int> F = poly_inv(S, m + 1);
       for (int s = 1; s <= m; s++) cout << F[s] * 2 % M << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(m \log m)$。
   - **另一种写法要处理常数项为 0**：直接算 $\dfrac{1 - \sqrt{1-4C}}{2C}$ 时分母 $2C$ 常数项是 0，不能求逆。设 $u$ 是最小的权值，分子分母都含 $x^u$，一起除掉 $x^u$ 再求逆。
   - **Catalan 数是 $C(x) = x$ 的特例**：$F = \dfrac{1 - \sqrt{1 - 4x}}{2x}$，系数 $\dfrac{1}{n+1}\binom{2n}{n}$。

### 2.5 完全背包计数取 ln 再 exp：牛客 三轮

**考法是“$n$ 种物品各无限个，求凑出每个体积的方案数”：$\prod \dfrac{1}{1 - x^{v_i}}$ 直接乘是 $O(nm)$；取 ln 变成求和，按调和级数展开，再 exp 回来。**

[牛客练习赛 24 F 三轮](https://ac.nowcoder.com/acm/contest/157/F)

1. **题面**：$n$ 种商品，体积 $v_i$，每种 $10^5$ 件（$n, m, v_i \le 5 \times 10^4$，可以当成无限件）。求凑成体积 $1..m$ 的方案数之和，模 19260817。
2. **思路**
   1. **生成函数**：$F(x) = \prod_i \dfrac{1}{1 - x^{v_i}}$，要 $\sum_{k=1}^{m} [x^k] F$。
   2. **取 ln，乘积变求和**：

      $$\ln F = \sum_i -\ln(1 - x^{v_i}) = \sum_i \sum_{j \ge 1} \frac{x^{j v_i}}{j}.$$

      体积相同的合并成个数 $cnt_v$，对每个 $v$ 枚举倍数 $jv \le m$，总共 $\sum_v m/v = O(m \log m)$（[N1](/zh/algo/n1-number-theory-facts/) 1.4 的调和级数）。
   3. **exp 回来**：$F = \exp(\ln F)$。
   4. **模数不是 NTT 模数**：19260817 是质数但 $p - 1$ 没有足够的 2 因子，用三模 NTT 做乘法；exp 用 CDQ 分治写，只需要乘法。

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M1 = 998244353, M2 = 1004535809, M3 = 469762049;

   int pw(int a, int e, int m) {
       int r = 1;
       a %= m;
       while (e > 0) {
           if (e & 1) r = r * a % m;
           a = a * a % m;
           e >>= 1;
       }
       return r;
   }

   vector<int> conv(vector<int> a, vector<int> b, int mod) {
       int need = a.size() + b.size() - 1, n = 1;
       while (n < need) n <<= 1;
       a.resize(n);
       b.resize(n);
       auto dft = [&](vector<int> &v, bool inv) {
           for (int i = 1, j = 0; i < n; i++) {
               int bit = n >> 1;
               for (; j & bit; bit >>= 1) j ^= bit;
               j |= bit;
               if (i < j) swap(v[i], v[j]);
           }
           for (int len = 2; len <= n; len <<= 1) {
               int w = pw(3, (mod - 1) / len, mod);
               if (inv) w = pw(w, mod - 2, mod);
               for (int i = 0; i < n; i += len) {
                   int cur = 1;
                   for (int j = 0; j < len / 2; j++) {
                       int u = v[i + j], t = v[i + j + len / 2] * cur % mod;
                       v[i + j] = (u + t) % mod;
                       v[i + j + len / 2] = (u - t + mod) % mod;
                       cur = cur * w % mod;
                   }
               }
           }
           if (inv) {
               int in = pw(n, mod - 2, mod);
               for (int &x : v) x = x * in % mod;
           }
       };
       dft(a, false);
       dft(b, false);
       for (int i = 0; i < n; i++) a[i] = a[i] * b[i] % mod;
       dft(a, true);
       a.resize(need);
       return a;
   }

   vector<int> multiply(const vector<int> &A, const vector<int> &B, int mod) {
       vector<int> c1 = conv(A, B, M1), c2 = conv(A, B, M2), c3 = conv(A, B, M3), C(c1.size());
       int i12 = pw(M1, M2 - 2, M2), i123 = pw(M1 * M2 % M3, M3 - 2, M3);
       for (int i = 0; i < (int)C.size(); i++) {
           int x1 = c1[i];
           int x2 = ((c2[i] - x1) % M2 + M2) % M2 * i12 % M2;
           int t = (x1 + x2 * M1) % M3;
           int x3 = ((c3[i] - t) % M3 + M3) % M3 * i123 % M3;
           __int128 X = (__int128)x1 + (__int128)x2 * M1 + (__int128)x3 * M1 * M2;
           C[i] = (int)(X % mod);
       }
       return C;
   }

   const int P = 19260817;

   signed main() {
       int n, m;
       cin >> n >> m;
       vector<int> cnt(m + 1), inv(m + 1), g(m + 1), gp(m), f(m + 1);
       for (int i = 0; i < n; i++) {
           int v;
           cin >> v;
           if (v <= m) cnt[v]++;
       }
       inv[1] = 1;
       for (int i = 2; i <= m; i++) inv[i] = (P - P / i) * inv[P % i] % P;
       for (int v = 1; v <= m; v++)
           if (cnt[v])
               for (int k = v; k <= m; k += v) g[k] = (g[k] + cnt[v] * inv[k / v]) % P;
       for (int i = 0; i < m; i++) gp[i] = (i + 1) * g[i + 1] % P;
       function<void(int, int)> cdq = [&](int l, int r) {
           if (l == r) {
               if (l == 0) f[0] = 1;
               return;
           }
           int mid = (l + r) / 2;
           cdq(l, mid);
           vector<int> A(f.begin() + l, f.begin() + mid + 1), B(gp.begin(), gp.begin() + (r - l));
           vector<int> C = multiply(A, B, P);
           for (int k = mid + 1; k <= r; k++) f[k] = (f[k] + C[k - 1 - l] * inv[k]) % P;
           cdq(mid + 1, r);
       };
       cdq(0, m);
       int ans = 0;
       for (int k = 1; k <= m; k++) ans = (ans + f[k]) % P;
       cout << ans << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：ln 是 $O(m \log m)$；CDQ 求 exp 是 $O(m \log^2 m)$，每次乘法 3 个模数，常数较大。
   - **三模合并要用 `__int128`**：真实值在 $M_1 M_2 M_3 \approx 4.6 \times 10^{26}$ 以内，`long long` 放不下。
   - **CDQ 的式子**：$F' = F \cdot (\ln F)'$，即 $k f_k = \sum_{i<k} f_i \cdot (k-i) g_{k-i}$。`gp[j]` 存 $(j + 1) g_{j+1}$，左半边的 $f$ 算完就把贡献加到右半边。
   - **这题直接 DP 是 $O(nm)$**：$2.5 \times 10^9$，过不了；体积相同的合并后，ln 那一步才是调和级数。

### 2.6 先化简闭式：牛客 卷积

**考法是“对 $F$ 的各次幂求和”：$\sum_{i \ge 1} F^i = \dfrac{F}{1 - F}$，代入 $F$ 的闭式常常化成一个线性递推，连 NTT 都不用。**

[牛客 IOI 周赛 17 提高组 B 卷积](https://ac.nowcoder.com/acm/contest/5857/B)

1. **题面**：$f_0 = 0$，$f_1 = 1$，$f_i = a f_{i-1} + b f_{i-2}$，$F(x) = \sum_{i \ge 1} f_i x^i$。求 $\sum_{i \ge 1} F(x)^i$ 的 $x^n$ 系数，模 998244353（$n \le 2 \times 10^6$）。
2. **思路**
   1. **$F$ 的闭式**：由 [G2](/zh/algo/g2-ogf-modeling/) 1.5 第 3 块，$F = \dfrac{x}{1 - a x - b x^2}$。
   2. **等比求和**：$\sum_{i \ge 1} F^i = \dfrac{F}{1 - F}$（$F(0) = 0$，形式上成立）。
   3. **代入化简**：

      $$\frac{F}{1 - F} = \frac{x}{1 - a x - b x^2 - x} = \frac{x}{1 - (a + 1) x - b x^2}.$$

   4. **读成递推**：系数 $g_n$ 满足 $g_n = (a + 1) g_{n-1} + b g_{n-2}$，$g_0 = 0$，$g_1 = 1$，$O(n)$ 算完。
   5. **核对样例**：$a = b = 1$ 时 $g = 0, 1, 2, 5$，$n = 3$ 得 5。

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 998244353;

   signed main() {
       int n, a, b;
       cin >> n >> a >> b;
       int g0 = 0, g1 = 1;
       for (int i = 2; i <= n; i++) {
           int g2 = ((a + 1) % M * g1 + b % M * g0) % M;
           g0 = g1;
           g1 = g2;
       }
       cout << g1 << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(n)$。
   - **直接求逆也能做**：$\dfrac{F}{1-F}$ 用 1.4 的求逆是 $O(n \log n)$，$n = 2 \times 10^6$ 时常数大。**闭式能化简就先化简。**

## 练习

每题后面写的是用到哪一节。

**必做**

1. [洛谷 P4238 多项式乘法逆](https://www.luogu.com.cn/problem/P4238)、[P4725 多项式对数函数](https://www.luogu.com.cn/problem/P4725)、[P4726 多项式指数函数](https://www.luogu.com.cn/problem/P4726)：1.4，模板。
2. [POJ 3734 Blocks](http://poj.org/problem?id=3734)：2.1。
3. [洛谷 P4841 城市规划](https://www.luogu.com.cn/problem/P4841)：2.2。
4. [CF 891E Lust](https://codeforces.com/problemset/problem/891/E)：2.3。
5. [CF 438E The Child and Binary Tree](https://codeforces.com/problemset/problem/438/E)：2.4。
6. [牛客练习赛 24 F 三轮](https://ac.nowcoder.com/acm/contest/157/F)：2.5。
7. [牛客 IOI 周赛 17 提高组 B 卷积](https://ac.nowcoder.com/acm/contest/5857/B)：2.6。

## 和其他文章的连接

- 1.4 的所有运算都由 [G1](/zh/algo/g1-convolution-ntt/) 的 `multiply` 搭出来。
- 1.1 的 OGF 和 EGF 怎么选，对应 [G2](/zh/algo/g2-ogf-modeling/) 1.4 第 4 问“对象带不带标号”：带标号时因子要除以 $n!$。
- 2.5 的 ln 展开用到 [N1](/zh/algo/n1-number-theory-facts/) 1.4 的调和级数枚举倍数。
- 1.2 的斯特林数、贝尔数在 [G4](/zh/algo/g4-distribution-models/) 里系统讲：球盒模型的十二种情况、一行一列怎么求。
