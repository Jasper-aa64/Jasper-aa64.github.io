---
title: "G4：球盒模型、斯特林数与整数分拆"
date: 2026-12-01
slug: "g4-distribution-models"
categories: [Combinatorics]
tags: [math, combinatorics, stirling, partition]
description: "n 个球放进 k 个盒子，先看球和盒有没有标号，就定下了用 OGF 还是 EGF、要不要除以 k!；十二种情况的答案都落在幂、组合数、两类斯特林数、整数分拆上。斯特林数和分拆数讲递推、生成函数和一行一列怎么求。考法：钦定一个元素算贡献（CF 961G）、前缀最大值的个数是第一类斯特林数（CF 960G）、把计数化成整数分拆（CF 2125E）。"
weight: 25
math: true
toc: true
---
“把 $n$ 个球放进 $k$ 个盒子”是组合计数里最常见的外壳：

- **同一句话有十二种意思**：球有没有编号、盒有没有编号、每盒至多一个还是至少一个，答案完全不同。
- **答案只落在几类数上**：幂、组合数、第二类斯特林数、第一类斯特林数、整数分拆。
- **生成函数把它们统一起来**：球有标号用 EGF、没标号用 OGF；盒有标号就是 $k$ 次方，没标号再除以 $k!$。

这篇先把模型分清，再讲这几类数的递推、生成函数和成批求值。乘法、求逆、exp 见 [G1](/zh/algo/g1-convolution-ntt/) 和 [G3](/zh/algo/g3-egf-power-series/)。

## 1. 球盒模型和几类数

> 分配问题的本质：先看球和盒有没有标号，定下生成函数的类型；盒有标号是 $k$ 次方，盒没标号再除以 $k!$，盒数不定就是 exp 或 $\dfrac{1}{1 - \cdot}$。

### 1.1 先分清球和盒有没有标号

**一个盒子装 $i$ 个球的方式有 $f_i$ 种；球有标号时一个盒子的 EGF 是 $E(x) = \sum f_i \dfrac{x^i}{i!}$，没标号时 OGF 是 $F(x) = \sum f_i x^i$。**

1. **恰好 $k$ 个盒子**
   - **球有标号、盒有标号**：$E(x)^k$。标号分给 $k$ 个盒子，正是 EGF 的乘法（G3 1.1）。
   - **球有标号、盒没标号**：$\dfrac{E(x)^k}{k!}$。盒要非空（$f_0 = 0$），否则除以 $k!$ 不对。
   - **球没标号、盒有标号**：$F(x)^k$。
   - **球没标号、盒没标号**：没有这样简单的式子，单独用整数分拆（1.4）。
2. **盒子数不定**（对 $k$ 求和）
   - **球有、盒有**：$\dfrac{1}{1 - E(x)}$。
   - **球有、盒没**：$\exp E(x)$（G3 1.2）。
   - **球没、盒有**：$\dfrac{1}{1 - F(x)}$。
   - **球没、盒没**：$\prod_{i \ge 1} \Bigl(\dfrac{1}{1 - x^i}\Bigr)^{f_i}$，有 $f_i$ 种装 $i$ 个球的盒，每种可以用任意多个。
3. **例子：$f_i = 1$（$i \ge 1$），盒非空**
   - **球有、盒没**：$\dfrac{(e^x - 1)^k}{k!}$，系数是第二类斯特林数。
   - **球没、盒有**：$\Bigl(\dfrac{x}{1-x}\Bigr)^k = \sum_n \binom{n-1}{k-1} x^n$，是插板。
   - **这两个不能混用**：前者数的是“有编号的元素分成 $k$ 组”，后者数的是“正整数 $n$ 拆成有顺序的 $k$ 个正整数之和”。

### 1.2 十二种情况

$n$ 个球、$m$ 个盒子，全部放进去（[洛谷 P5824 十二重计数法](https://www.luogu.com.cn/problem/P5824)）：

| 球 / 盒 | 无限制 | 每盒至多 1 个 | 每盒至少 1 个 |
|---|---|---|---|
| 有 / 有 | $m^n$ | $m^{\underline{n}}$ | $m! \, S_2(n, m)$ |
| 有 / 没 | $\sum_{k=0}^{m} S_2(n, k)$ | $[n \le m]$ | $S_2(n, m)$ |
| 没 / 有 | $\binom{n + m - 1}{m - 1}$ | $\binom{m}{n}$ | $\binom{n - 1}{m - 1}$ |
| 没 / 没 | $p(n + m, m)$ | $[n \le m]$ | $p(n, m)$ |

- **有 / 有**：每个球独立选盒，$m^n$；至多 1 个是把球排进不同的盒，$m^{\underline n}$；至少 1 个是先分成 $m$ 组再给组编号。
- **有 / 没**：$S_2(n, k)$ 是分成恰好 $k$ 个非空组，无限制就对 $k \le m$ 求和。
- **没 / 有**：插板，至少 1 个时先每盒放一个。
- **没 / 没**：$p(n, m)$ 是把 $n$ 拆成恰好 $m$ 个正整数（不计顺序）；允许空盒时先每盒补一个球，变成 $p(n + m, m)$。

### 1.3 第二类斯特林数 $S_2(n, k)$

**$n$ 个有编号的元素分成 $k$ 个非空的无编号组；一个看递推，一个看容斥，一个看生成函数，三种求法对应单个、一行、一列。**

1. **三种式子**
   - **递推**：$S_2(n, k) = S_2(n-1, k-1) + k \, S_2(n-1, k)$。第 $n$ 个元素自成一组，或放进已有的 $k$ 组之一。
   - **容斥（通项）**：先给组编号、允许空组，是 $k^n$；容斥掉空组再除以 $k!$：

     $$S_2(n, k) = \frac{1}{k!} \sum_{i=0}^{k} (-1)^i \binom{k}{i} (k - i)^n = \sum_{i=0}^{k} \frac{(-1)^i}{i!} \cdot \frac{(k-i)^n}{(k-i)!}.$$

   - **普通幂转下降幂**：$x^n = \sum_k S_2(n, k)\, x^{\underline{k}}$。$\sum i^k$ 这类和就是靠它化成下降幂再求和（[G1](/zh/algo/g1-convolution-ntt/) 1.3）。
2. **单个值**：用通项，$O(k \log n)$。
3. **一行**（固定 $n$，求 $k = 0..n$，[洛谷 P5395](https://www.luogu.com.cn/problem/P5395)）
   - **通项的第二种写法正是卷积**：$A_i = \dfrac{(-1)^i}{i!}$，$B_j = \dfrac{j^n}{j!}$，$S_2(n, k) = (A * B)_k$。一次 NTT，$O(n \log n)$。
4. **一列**（固定 $k$，求 $n = 0..N$，[洛谷 P5396](https://www.luogu.com.cn/problem/P5396)）
   - **对 $n$ 的 OGF**：设 $f_k(z) = \sum_n S_2(n, k) z^n$，递推式两边乘 $z^n$ 求和得 $f_k = z f_{k-1} + k z f_k$，所以

     $$f_k(z) = \frac{z^k}{(1 - z)(1 - 2z) \cdots (1 - kz)}.$$

   - **算法**：分母 $k$ 个一次式分治相乘，求逆到 $N - k + 1$ 项，再右移 $k$ 位。$O(k \log^2 k + N \log N)$。
   - **另一条路是 EGF**：$\sum_n S_2(n, k) \dfrac{x^n}{n!} = \dfrac{(e^x - 1)^k}{k!}$，要算常数项为 0 的多项式的 $k$ 次方，只能二分幂，慢一个 $\log k$。
5. **贝尔数**：$B_n = \sum_k S_2(n, k)$，EGF 是 $\exp(e^x - 1)$，一次 exp 得到前 $n$ 项。

**一行的代码**（接 G1 的 NTT 模板，P5395 的模数是 167772161，原根 3，把 `M` 改掉）：

```cpp
signed main() {
    int n;
    cin >> n;
    vector<int> fac(n + 1, 1), ifac(n + 1, 1), A(n + 1), B(n + 1);
    for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % M;
    ifac[n] = qp(fac[n]);
    for (int i = n; i > 0; i--) ifac[i - 1] = ifac[i] * i % M;
    for (int i = 0; i <= n; i++) {
        A[i] = ifac[i];
        if (i & 1) A[i] = (M - ifac[i]) % M;
        B[i] = qp(i, n) * ifac[i] % M;
    }
    vector<int> C = multiply(A, B);
    for (int k = 0; k <= n; k++) cout << C[k] << " \n"[k == n];
}
```

**一列的代码**（接 G1 的 NTT 和 G3 的 `poly_inv`，模数同上）：

```cpp
vector<int> build(int l, int r) {
    if (l == r) return {1, (M - l) % M};
    int mid = (l + r) / 2;
    return multiply(build(l, mid), build(mid + 1, r));
}

signed main() {
    int N, k;
    cin >> N >> k;
    vector<int> ans(N + 1);
    if (k == 0) ans[0] = 1;
    else if (k <= N) {
        vector<int> R = poly_inv(build(1, k), N - k + 1);
        for (int n = k; n <= N; n++) ans[n] = R[n - k];
    }
    for (int n = 0; n <= N; n++) cout << ans[n] << " \n"[n == N];
}
```

### 1.4 第一类斯特林数 $c(n, k)$

**$n$ 个元素的排列里恰好有 $k$ 个环的个数；它把上升幂展开成普通幂，所以一行就是 $n$ 个一次式的乘积。**

1. **三种式子**
   - **递推**：$c(n, k) = c(n-1, k-1) + (n-1)\, c(n-1, k)$。第 $n$ 个元素自成一个环，或插到已有元素中某一个的后面（$n - 1$ 种）。
   - **上升幂**：$x^{\overline{n}} = x(x+1)\cdots(x+n-1) = \sum_k c(n, k) x^k$。
   - **EGF**：环的 EGF 是 $-\ln(1 - x)$（G3 1.2），恰好 $k$ 个无编号的环是 $\dfrac{(-\ln(1-x))^k}{k!}$。
2. **一行**（[洛谷 P5408](https://www.luogu.com.cn/problem/P5408)）：$\prod_{i=0}^{n-1} (x + i)$ 分治 NTT，$O(n \log^2 n)$。
3. **一列**（[洛谷 P5409](https://www.luogu.com.cn/problem/P5409)）：EGF 的 $k$ 次方，$-\ln(1 - x)$ 常数项为 0，同样二分幂。
4. **另一个组合意义：前缀最大值**
   - **长为 $n$ 的排列里从左往右恰好有 $k$ 个前缀最大值的个数也是 $c(n, k)$**：递推一样。把最小的元素拿出来，它放在最前面就是一个新的前缀最大值（$c(n-1, k-1)$），放在其余 $n - 1$ 个位置都不改变前缀最大值（$(n-1) c(n-1, k)$）。
   - **直接的对应**：每个前缀最大值连同它后面直到下一个前缀最大值之前的元素组成一段，段以最大值开头；把每段读成一个环，就是 $k$ 个环的排列。2.2 用的就是它。
5. **两类斯特林数互逆**：$x^n = \sum_k S_2(n, k) x^{\underline k}$，$x^{\underline n} = \sum_k s_1(n, k) x^k$（$s_1(n, k) = (-1)^{n-k} c(n, k)$ 是带符号的版本），两个矩阵互为逆矩阵。

### 1.5 整数分拆

**把 $n$ 拆成若干个正整数之和、不计顺序；画成一行一行左对齐的方格（Ferrers 图），按行看和按列看是同一个分拆，很多结论从这里来。**

1. **恰好 $k$ 部分 $p(n, k)$**
   - **递推**：$p(n, k) = p(n-1, k-1) + p(n-k, k)$。最小的部分是 1 就去掉它；否则每部分都减 1。
   - **OGF**：按列看，$k$ 行的图第一列正好 $k$ 个格子，每一列不超过 $k$ 个，所以“有 $i$ 个格子的列”可以出现任意次：

     $$\sum_n p(n, k)\, x^n = x^k \prod_{i=1}^{k} \frac{1}{1 - x^i}.$$

   - **按列看的推论**：“最多 $k$ 部分”和“每部分不超过 $k$”的分拆一样多，2.3 用到。
2. **不限部分数 $p(n)$**
   - **OGF**：$\prod_{i \ge 1} \dfrac{1}{1 - x^i}$。
   - **求前 $N$ 项**（[LOJ 6268 分拆数](https://loj.ac/p/6268)）：
     - **五边形数定理**：$\prod (1 - x^i) = \sum_t (-1)^t x^{t(3t-1)/2}$（$t$ 取所有整数），只有 $O(\sqrt n)$ 项非零，所以 $p(n) = \sum_{t \ge 1} (-1)^{t-1} \bigl(p(n - \tfrac{t(3t-1)}{2}) + p(n - \tfrac{t(3t+1)}{2})\bigr)$，$O(N \sqrt N)$，任意模数都能用。
     - **先 ln 再 exp**：$\ln \prod \dfrac{1}{1-x^i} = \sum_i \sum_j \dfrac{x^{ij}}{j}$，调和级数 $O(N \log N)$ 展开，一次 exp，$O(N \log N)$。和 G3 2.5 一样。
3. **部分互不相同：先减去台阶**
   - **$k$ 个互不相同的部分**：从小到大第 $i$ 个减去 $i - 1$，就变成可以相同的分拆，$pd(n, k) = p\bigl(n - \binom{k}{2}, k\bigr)$。
   - **$k$ 不超过 $\sqrt{2n}$**：$1 + 2 + \cdots + k \le n$，所以打表只要 $O(n \sqrt n)$。
   - **互不相同的分拆数等于全是奇数的分拆数**：用生成函数一行证完，

     $$\prod_{i \ge 1} (1 + x^i) = \prod_{i \ge 1} \frac{1 - x^{2i}}{1 - x^i} = \prod_{i \ge 1} \frac{1}{1 - x^{2i-1}}.$$

**$p(n)$ 前 $N$ 项（五边形数，只用到模数 `M`，不需要 NTT，任意模数都能用）**：

```cpp
signed main() {
    int N;
    cin >> N;
    vector<int> p(N + 1);
    p[0] = 1;
    for (int n = 1; n <= N; n++) {
        int s = 0;
        for (int t = 1; t * (3 * t - 1) / 2 <= n; t++) {
            int g1 = t * (3 * t - 1) / 2, g2 = t * (3 * t + 1) / 2, v = p[n - g1];
            if (g2 <= n) v = (v + p[n - g2]) % M;
            if (t & 1) s = (s + v) % M;
            else s = (s - v + M) % M;
        }
        p[n] = s;
    }
    for (int n = 1; n <= N; n++) cout << p[n] << '\n';
}
```

## 2. 考法

### 2.1 钦定一个元素算贡献：CF 961G

**考法是“对所有分成 $k$ 组的方式，把某个和组大小有关的权值加起来”：把总和拆到每个元素，问“这个元素所在组的大小”之和，再用组合意义化成两个斯特林数。**

[CF 961G Partitions](https://codeforces.com/problemset/problem/961/G)

1. **题面**：$n$ 个元素，权值 $w_i$。一组 $S$ 的权值是 $|S| \cdot \sum_{i \in S} w_i$，一种划分的权值是各组之和。求所有分成恰好 $k$ 个非空组的划分的权值之和，模 $10^9 + 7$（$1 \le k \le n \le 2 \times 10^5$）。
2. **思路**
   1. **拆到每个元素**：$|S| \sum_{i \in S} w_i = \sum_{i \in S} w_i |S|$，所以答案 $= \sum_i w_i \cdot T$，$T$ 是“元素 $i$ 所在组的大小”对所有划分求和，和 $i$ 无关。
   2. **组大小 = 1 + 同组的其他元素个数**：
      - **“1”那部分**：每个划分算一次，共 $S_2(n, k)$。
      - **同组的其他元素**：对每个 $j \ne i$（$n - 1$ 个），数 $i$、$j$ 在同一组的划分。把 $i$、$j$ 捏成一个元素，就是 $n - 1$ 个元素分成 $k$ 组，$S_2(n-1, k)$。
   3. **答案**：$\Bigl(\sum w_i\Bigr) \cdot \bigl(S_2(n, k) + (n - 1) S_2(n - 1, k)\bigr)$，两个斯特林数用通项各算一次。
   4. **核对样例 1**：$n = 4$，$k = 2$，$\sum w = 10$，$S_2(4, 2) = 7$，$S_2(3, 2) = 3$，$10 \times (7 + 3 \times 3) = 160$。

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 1e9 + 7;
   vector<int> fac, ifac;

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

   int S2(int n, int k) {
       int s = 0;
       for (int i = 0; i <= k; i++) {
           int t = ifac[i] * ifac[k - i] % M * qp(k - i, n) % M;
           if (i & 1) s = (s - t + M) % M;
           else s = (s + t) % M;
       }
       return s;
   }

   signed main() {
       int n, k, sw = 0;
       cin >> n >> k;
       for (int i = 0; i < n; i++) {
           int w;
           cin >> w;
           sw = (sw + w) % M;
       }
       fac.assign(n + 1, 1);
       ifac.assign(n + 1, 1);
       for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % M;
       ifac[n] = qp(fac[n]);
       for (int i = n; i > 0; i--) ifac[i - 1] = ifac[i] * i % M;
       cout << sw * ((S2(n, k) + (n - 1) * S2(n - 1, k)) % M) % M << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(k \log n)$。
   - **$k = n$ 时 $S_2(n-1, n) = 0$**：通项照算也是 0，不用特判。
   - **不走组合意义也能做**：枚举组大小 $j$ 写成 $\sum_j j \binom{n-1}{j-1} S_2(n - j, k - 1)$，需要一整列斯特林数（1.3 第 4 块）。组合意义把它化成了两个单值。

### 2.2 前缀最大值的个数：CF 960G

**考法是“从左数能看到几个、从右数能看到几个”：前缀最大值的个数是第一类斯特林数；以最大值为界拆成两边，把两边的“段”合在一起数。**

[CF 960G Bandit Blues](https://codeforces.com/problemset/problem/960/G)

1. **题面**：求 $1..N$ 的排列个数，使从左往右的前缀最大值恰好 $A$ 个、从右往左的恰好 $B$ 个，模 998244353（$N \le 10^5$，$0 \le A, B \le N$）。
2. **思路**
   1. **最大值 $N$ 两边都算**：左边还有 $A - 1$ 个前缀最大值，右边还有 $B - 1$ 个后缀最大值。
   2. **其余 $N - 1$ 个元素切成段**：左边每个前缀最大值带着它后面、下一个前缀最大值之前的元素组成一段；右边对称。一共 $A + B - 2$ 段，每段以段内最大值为“头”，内部其余元素随便排。
   3. **段就是环**：把 $N - 1$ 个元素分成 $A + B - 2$ 个“以最大值开头、其余任意”的段，方案数和分成同样多个环一样，是 $c(N - 1, A + B - 2)$。
   4. **段的位置是定的**：选哪 $A - 1$ 段放左边，$\binom{A + B - 2}{A - 1}$；左边的段只能按头从小到大排，右边只能按头从大到小排，才能让头恰好是前缀（后缀）最大值。

      $$\text{答案} = c(N - 1, A + B - 2) \binom{A + B - 2}{A - 1}.$$

   5. **$c(N-1, \cdot)$ 一行**：$\prod_{i=0}^{N-2} (x + i)$ 分治 NTT（1.4 第 2 块）。
   6. **核对样例 4**：$N = 5$，$A = B = 2$，$c(4, 2) = 11$，$\binom{2}{1} = 2$，答案 22。

   ```cpp
   vector<int> build(int l, int r) {
       if (l == r) return {l % M, 1};
       int mid = (l + r) / 2;
       return multiply(build(l, mid), build(mid + 1, r));
   }

   signed main() {
       int N, A, B;
       cin >> N >> A >> B;
       int K = A + B - 2;
       if (A == 0 || B == 0 || K > N - 1) {
           cout << 0 << '\n';
           return 0;
       }
       vector<int> c = {1};
       if (N >= 2) c = build(0, N - 2);
       int binom = 1;
       for (int i = 0; i < A - 1; i++) binom = binom * ((K - i) % M) % M * qp(i + 1) % M;
       cout << c[K] * binom % M << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(N \log^2 N)$。
   - **$N = 1$ 时**：乘积为空，`c = {1}`，只有 $A = B = 1$ 合法。
   - **$A$ 或 $B$ 为 0 直接是 0**：最大值从两边都看得到。

### 2.3 化成整数分拆：CF 2125E

**考法是“数满足某个和式不等式的严格递增序列”：减去台阶把严格递增变成可以相等，再按列看变成“每部分不超过某个数”的分拆，背包算出来。**

[CF 2125E Sets of Complementary Sums](https://codeforces.com/problemset/problem/2125/E)

1. **题面**：取一个正整数数组 $a$（长度任意），和为 $s$，令 $Q = \{s - a_i\}$（集合，去重）。数恰好有 $n$ 个元素、每个元素在 $[1, x]$ 内的这种 $Q$，模 998244353（多组，$\sum n, \sum x \le 2 \times 10^5$）。
2. **思路**
   1. **判定**：设 $Q = \{q_1 < \cdots < q_n\}$，$M = q_n$。$Q$ 合法当且仅当 $\sum_i (M + 1 - q_i) \le M + 1$。
      - **充分**：取 $s = M + 1$，数组放 $a_i = M + 1 - q_i$ 各一个，和不够 $s$ 就补若干个 1（补的 1 对应 $s - 1 = M$，本来就在 $Q$ 里）。
      - **必要**：每个 $q$ 至少要一个 $a = s - q$，所以 $s \ge \sum_q (s - q)$，即 $(n - 1) s \le \sum q$。左边随 $s$ 增大不减，而 $s \ge M + 1$，所以 $s = M + 1$ 时也成立。
   2. **去掉下界**：$d_i = M - q_i$，$d_1 > d_2 > \cdots > d_n = 0$，条件是 $\sum d_i \le M + 1 - n$。
   3. **减去台阶**：$d_i = (n - i) + e_i$，$e_1 \ge \cdots \ge e_n = 0$。台阶和是 $\binom{n}{2}$，条件变成 $\sum e_i \le U$，$U = M + 1 - \dfrac{n(n+1)}{2}$。
   4. **是整数分拆**：$e_1..e_{n-1}$ 是一个最多 $n - 1$ 部分的分拆。按列看，等价于每部分不超过 $n - 1$。设 $f[u]$ 是 $u$ 的这种分拆数，用完全背包（物品 $1..n-1$）算。
   5. **对 $M$ 求和**：$M$ 从 $\dfrac{n(n+1)}{2} - 1$ 到 $x$，$U$ 从 0 到 $T = x + 1 - \dfrac{n(n+1)}{2}$，所以

      $$\text{答案} = \sum_{U=0}^{T} \sum_{u=0}^{U} f[u] = \sum_{u=0}^{T} f[u]\,(T - u + 1).$$

   6. **$n = 1$ 单独算**：任何 $\{q\}$ 都合法，答案是 $x$；上面的式子会多算 $M = 0$。
   7. **核对样例 3**：$n = 3$，$x = 10$，$T = 5$。每部分不超过 2 的分拆数 $f = 1, 1, 2, 2, 3, 3$，答案 $1 \cdot 6 + 1 \cdot 5 + 2 \cdot 4 + 2 \cdot 3 + 3 \cdot 2 + 3 \cdot 1 = 34$。

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 998244353;

   signed main() {
       int t;
       cin >> t;
       while (t--) {
           int n, x;
           cin >> n >> x;
           if (n == 1) {
               cout << x % M << '\n';
               continue;
           }
           int T = x + 1 - n * (n + 1) / 2;
           if (T < 0) {
               cout << 0 << '\n';
               continue;
           }
           vector<int> f(T + 1);
           f[0] = 1;
           for (int part = 1; part <= min(n - 1, T); part++)
               for (int u = part; u <= T; u++) f[u] = (f[u] + f[u - part]) % M;
           int ans = 0;
           for (int u = 0; u <= T; u++) ans = (ans + f[u] * ((T - u + 1) % M)) % M;
           cout << ans << '\n';
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(\min(n, T) \cdot T)$。$T \ge 0$ 要求 $\dfrac{n(n+1)}{2} \le x + 1$，所以 $n = O(\sqrt x)$，总共 $O(x \sqrt x)$。
   - **$n(n+1)/2$ 要 `long long`**：$n$ 到 $2 \times 10^5$ 时约 $2 \times 10^{10}$。
   - **严格递增先减台阶**：这是 1.5 第 3 块的同一招，“互不相同”减去 $0, 1, \dots, n-1$ 就变成“可以相同”。

## 练习

每题后面写的是用到哪一节。

**必做**

1. [洛谷 P5824 十二重计数法](https://www.luogu.com.cn/problem/P5824)：1.2，十二种都写一遍。
2. [洛谷 P5395 第二类斯特林数·行](https://www.luogu.com.cn/problem/P5395)、[P5396 第二类斯特林数·列](https://www.luogu.com.cn/problem/P5396)：1.3。
3. [洛谷 P5408 第一类斯特林数·行](https://www.luogu.com.cn/problem/P5408)：1.4。
4. [LOJ 6268 分拆数](https://loj.ac/p/6268)：1.5。
5. [CF 961G Partitions](https://codeforces.com/problemset/problem/961/G)：2.1。
6. [CF 960G Bandit Blues](https://codeforces.com/problemset/problem/960/G)：2.2。
7. [CF 2125E Sets of Complementary Sums](https://codeforces.com/problemset/problem/2125/E)：2.3。

**选做**

8. [洛谷 P5409 第一类斯特林数·列](https://www.luogu.com.cn/problem/P5409)：1.4，常数项为 0 的多项式的幂。

## 和其他文章的连接

- 1.1 的四种生成函数就是 [G2](/zh/algo/g2-ogf-modeling/)（不带标号）和 [G3](/zh/algo/g3-egf-power-series/)（带标号）的建模规则用在“盒子”上；盒数不定时的 exp 是 G3 1.2。
- 1.3 一行是一次卷积，一列要分治和求逆，一行、一列的 $c(n,k)$ 都要分治乘法，见 [G1](/zh/algo/g1-convolution-ntt/) 2.4。
- 1.5 的 ln 再 exp 和 [G3](/zh/algo/g3-egf-power-series/) 2.5 完全背包是同一个式子。
