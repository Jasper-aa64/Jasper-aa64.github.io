---
title: "N3：积性函数与莫比乌斯反演"
date: 2026-12-02
slug: "n3-mobius-inversion"
categories: [Number Theory]
tags: [math, number-theory, mobius, dirichlet, sieve, floor-blocks]
description: "gcd、lcm 的求和和“gcd 恰好是 d”的计数，都走同一条路：把条件用 μ 或 φ 展开，交换求和顺序，剩下的 ⌊n/d⌋ 按块算。要用到四样工具：线性筛一次筛出 μ、φ、约数个数，狄利克雷卷积把这些函数连成恒等式，莫比乌斯反演把“恰好”换成好数的“倍数”，数论分块让 ⌊n/i⌋ 只算 O(√n) 次。例题：洛谷 P3455 ZAP、CF 803F、AGC038 C、洛谷 P3327 约数个数和、P1829 Crash 的数字表格、CF 757E。"
weight: 21
math: true
toc: true
---
$\sum_{i \le n} \sum_{j \le m} \gcd(i, j)$、“$\gcd$ 恰好是 $d$ 的数对有几个”这类题，都走同一条路：

- **把条件展开**：$[\gcd(i, j) = 1] = \sum_{d \mid \gcd(i,j)} \mu(d)$，$\gcd(i, j) = \sum_{d \mid \gcd(i,j)} \varphi(d)$。
- **交换求和顺序**：先枚举 $d$，内层只剩“$d$ 的倍数有几个”，就是 $\lfloor n/d \rfloor$。
- **按块算**：$\lfloor n/d \rfloor$ 只有 $O(\sqrt n)$ 种取值，取值相同的 $d$ 一起算。

[C0](/zh/algo/c0-contest-math-overview/) 2.3 和 2.5 讲了莫比乌斯反演是整除关系上的反演，这篇讲怎么算、怎么推。这条路要用到四样工具，第 1 节依次讲，第 2 节是例题。同余和逆元见 [N2](/zh/algo/n2-congruences-inverses-crt/)。

## 1. 工具：怎么算、怎么推

### 1.1 积性函数和线性筛

**$f$ 是积性函数：$\gcd(a, b) = 1$ 时 $f(ab) = f(a) f(b)$，且 $f(1) = 1$。积性函数由它在质数幂上的值决定，$f(n) = \prod f(p_i^{e_i})$。**

1. **常用的积性函数**
   - **最简单的三个**：$\varepsilon(n) = [n = 1]$，$\mathbf{1}(n) = 1$，$\mathrm{id}(n) = n$。
   - **欧拉函数 $\varphi$**：$\varphi(p^e) = p^e - p^{e-1}$，见 [N2](/zh/algo/n2-congruences-inverses-crt/) 1.3。
   - **约数个数 $d$ 和约数和 $\sigma$**：$d(p^e) = e + 1$，$\sigma(p^e) = 1 + p + \cdots + p^e$。
   - **莫比乌斯函数 $\mu$**：$\mu(1) = 1$，$n$ 有平方因子时 $\mu(n) = 0$，否则 $n$ 是 $k$ 个不同质数的乘积，$\mu(n) = (-1)^k$。
     - **核对**：$\mu(6) = 1$，$\mu(12) = 0$，$\mu(30) = -1$。
   - **积性函数相乘还是积性的**：$f(n) g(n)$ 和下一节的狄利克雷卷积 $f * g$ 都是。
2. **单个 $f(n)$**：试除分解，对每个 $p^e$ 乘上 $f(p^e)$，$O(\sqrt n)$。
3. **$1$ 到 $N$ 全部：线性筛**
   - **每个合数只被它的最小质因子筛一次**：枚举 $i$，再枚举不超过 $i$ 的最小质因子的质数 $p$，筛掉 $x = ip$。$x$ 的最小质因子正是 $p$，所以每个 $x$ 只在 $i = x / \mathrm{spf}(x)$ 时被筛到。
   - **积性函数顺带算出来**：$p \nmid i$ 时 $p$ 和 $i$ 互质，$f(ip) = f(i) f(p)$。$p \mid i$ 时 $p$ 就是 $i$ 的最小质因子，要用到它在 $i$ 里的次数 `cnt`：$\mu(ip) = 0$，$\varphi(ip) = \varphi(i) \cdot p$，$d(ip) = d(i) / (c + 1) \cdot (c + 2)$。
   - **复杂度**：$O(N)$，$N$ 到 $10^7$ 都可以。
   - **模板**：下面的例题都接在这段后面，`N` 按题改。数组用 32 位，$N = 10^7$ 时每个 40 MB，用不到的可以删掉。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long
   const int N = 1000001;
   vector<int> pr;
   int32_t spf[N], mu[N], phi[N], dv[N], cnt[N];
   void sieve() {
       mu[1] = phi[1] = dv[1] = 1;
       for (int i = 2; i < N; i++) {
           if (spf[i] == 0) {
               spf[i] = i;
               pr.push_back(i);
               mu[i] = -1;
               phi[i] = i - 1;
               dv[i] = 2;
               cnt[i] = 1;
           }
           for (int p : pr) {
               if (p > spf[i] || i * p >= N) break;
               int x = i * p;
               spf[x] = p;
               if (i % p == 0) {
                   mu[x] = 0;
                   phi[x] = phi[i] * p;
                   cnt[x] = cnt[i] + 1;
                   dv[x] = dv[i] / (cnt[i] + 1) * (cnt[x] + 1);
               } else {
                   mu[x] = -mu[i];
                   phi[x] = phi[i] * (p - 1);
                   cnt[x] = 1;
                   dv[x] = dv[i] * 2;
               }
           }
       }
   }
   ```

   - **`spf` 兼作“是不是质数”**：`spf[i] == 0` 说明没被筛过，$i$ 是质数。查询时用 `spf` 反复除，$O(\log n)$ 分解一个数（2.6）。
   - **别的积性函数照这个改**：只要知道 $f(p^e)$ 怎么算。$p \mid i$ 时如果 $f$ 不方便除，就多存一个数组 `low[i]`，表示 $i$ 去掉最小质因子的全部幂之后剩下的部分，$f(ip) = f(\mathrm{low}[i]) \cdot f(p^{c+1})$。

### 1.2 狄利克雷卷积：把 μ、φ、d、σ 连起来

**$(f * g)(n) = \sum_{d \mid n} f(d) \, g(n/d)$。积性函数的卷积还是积性的。推式子时，这一节的恒等式就是换元的依据。**

1. **几条恒等式**
   - **$\mu * \mathbf{1} = \varepsilon$**：$\sum_{d \mid n} \mu(d) = [n = 1]$。$n$ 有 $k$ 个不同质因子时，只有无平方因子的约数非零，按选了几个质因子分组，得 $\sum_i (-1)^i \binom{k}{i} = [k = 0]$（[K1](/zh/algo/k1-binomial-coefficients/) 1.1 的交错和）。
   - **$\varphi * \mathbf{1} = \mathrm{id}$**：$\sum_{d \mid n} \varphi(d) = n$（N2 1.3）。
   - **$\varphi = \mu * \mathrm{id}$**：上一条用莫比乌斯反演（1.3）倒过来。
   - **$d = \mathbf{1} * \mathbf{1}$，$\sigma = \mathrm{id} * \mathbf{1}$**：按定义，约数个数是对约数数 1，约数和是对约数求和。
   - **$\varepsilon$ 是单位元**：$f * \varepsilon = f$。
2. **用恒等式把条件换成求和**
   - **互质**：$[\gcd(i, j) = 1] = \sum_{d \mid \gcd(i, j)} \mu(d)$。
   - **gcd 本身**：$\gcd(i, j) = \sum_{d \mid \gcd(i, j)} \varphi(d)$。
   - **乘积的约数个数**：$d(ij) = \sum_{a \mid i} \sum_{b \mid j} [\gcd(a, b) = 1]$（2.4）。
3. **算一整张卷积：枚举约数和它的倍数**
   - **做法**：$h = f * g$ 在 $1$ 到 $N$ 上，枚举 $d$ 和 $k$，把 $f(d) g(k)$ 加到 $h(dk)$ 上。
   - **复杂度**：$\sum_d N/d = O(N \log N)$，就是 [N1](/zh/algo/n1-number-theory-facts/) 1.4 的调和级数。

   ```cpp
   for (int d = 1; d <= n; d++)
       for (int k = 1; d * k <= n; k++)
           h[d * k] += f[d] * g[k];
   ```

### 1.3 莫比乌斯反演：恰好换成倍数

**“$\gcd$ 恰好是 $d$”难数，“$\gcd$ 是 $d$ 的倍数”好数：后者只要求每个数都是 $d$ 的倍数，各个数互不影响。先数好数的，再反演回去。**

1. **两种形式**
   - **因子形式（对约数求和）**：

     $$g(n) = \sum_{d \mid n} f(d),$$

     反演得

     $$f(n) = \sum_{d \mid n} \mu(n/d) \, g(d).$$

     用卷积写就是 $g = f * \mathbf{1}$ 当且仅当 $f = g * \mu$，两边卷上 $\mu$，用 $\mathbf{1} * \mu = \varepsilon$ 消掉。
   - **倍数形式（对倍数求和）**：

     $$g(n) = \sum_{n \mid m} f(m),$$

     反演得

     $$f(n) = \sum_{n \mid m} \mu(m/n) \, g(m).$$

     题目里几乎都是这种形式。
2. **精确值和放宽值，以 gcd 计数为例**
   - **精确值 $f(d)$**：$1 \le i \le n$、$1 \le j \le m$ 里 $\gcd(i, j)$ 恰好是 $d$ 的数对个数。
   - **放宽值 $g(d)$**：$\gcd(i, j)$ 是 $d$ 的倍数的数对个数。$\gcd$ 是 $d$ 的倍数，等价于 $d \mid i$ 且 $d \mid j$，所以 $g(d) = \lfloor n/d \rfloor \lfloor m/d \rfloor$。
   - **累计关系**：$\gcd$ 是 $d$ 的倍数的数对，按 $\gcd$ 实际是 $d$ 的哪个倍数分组，$g(d) = \sum_{d \mid d'} f(d')$，正是倍数形式。
   - **反演**：$f(1) = \sum_d \mu(d) \lfloor n/d \rfloor \lfloor m/d \rfloor$。
     - **核对 $n = m = 3$**：$d = 1, 2, 3$ 三项是 $9 - 1 - 1 = 7$。$3 \times 3$ 个数对里只有 $(2, 2)$、$(3, 3)$ 不互质。
3. **不用 μ：从大到小减**
   - **做法**：$d$ 从大到小，$f(d) = g(d) - \sum_{k \ge 2} f(kd)$。用的是累计关系本身，不需要 $\mu$。
   - **复杂度**：$O(V \log V)$，$V$ 是 $d$ 的上界。要求出每个 $d$ 的 $f(d)$、而不只是 $f(1)$ 时，这样更直接。
4. **两条路会合**
   - **展开条件**：把 $[\gcd(i, j) = 1]$ 换成 $\sum_{d \mid i, d \mid j} \mu(d)$ 再交换求和（1.5 第 2 点）。
   - **反演**：上面第 2 点的倍数形式。
   - **两条路得到同一个式子**：$\sum_d \mu(d) \lfloor n/d \rfloor \lfloor m/d \rfloor$。推式子时走哪条都行，走另一条可以用来检查。

### 1.4 数论分块：⌊n/i⌋ 只有 O(√n) 种

**$i$ 从 $1$ 到 $n$，$\lfloor n/i \rfloor$ 至多 $2\sqrt n$ 种取值，取值相同的 $i$ 是一段连续区间。左端点是 $l$ 时，右端点是 $\lfloor n / \lfloor n/l \rfloor \rfloor$。**

1. **为什么只有 $O(\sqrt n)$ 种**
   - **$i \le \sqrt n$**：最多 $\sqrt n$ 个 $i$，取值最多这么多种。
   - **$i > \sqrt n$**：$\lfloor n/i \rfloor < \sqrt n$，取值也最多 $\sqrt n$ 种。
2. **右端点**
   - **公式**：取值 $t = \lfloor n/l \rfloor$ 时，满足 $\lfloor n/i \rfloor = t$ 的最大 $i$ 是 $\lfloor n/t \rfloor$。
     - **核对 $n = 10$**：五段是 $[1, 1]$、$[2, 2]$、$[3, 3]$、$[4, 5]$、$[6, 10]$，取值 10、5、3、2、1。$l = 4$ 时 $r = 10 / 2 = 5$。

   ```cpp
   for (int l = 1, r; l <= n; l = r + 1) {
       r = n / (n / l);
       // [l, r] 里 n / i 都等于 n / l
   }
   ```

3. **用法**
   - **一个根式**：$\sum_i f(i) \, g(\lfloor n/i \rfloor) = \sum_{\text{块}} (F(r) - F(l-1)) \, g(\lfloor n/l \rfloor)$，$F$ 是 $f$ 的前缀和，预处理或者有公式。$O(\sqrt n)$。
   - **两个根式**：$\lfloor n/i \rfloor$、$\lfloor m/i \rfloor$ 要同时不变，右端点取 $\min(n / (n/l), m / (m/l))$，循环到 $\min(n, m)$。$O(\sqrt n + \sqrt m)$。
   - **向上取整**：$\lceil n/i \rceil = \lfloor (n-1)/i \rfloor + 1$，对 $n - 1$ 分块。
   - **对每个 $n \le N$ 都要答案**：$H(n) = \sum_d f(d) \, g(\lfloor n/d \rfloor)$ 对所有 $n$。对每对 $(d, k)$，$n \in [dk, d(k+1) - 1]$ 时 $\lfloor n/d \rfloor = k$，在差分数组上给这一段加 $f(d) g(k)$，最后求一遍前缀和，$O(N \log N)$。

### 1.5 推式子的几个固定动作

**$\gcd$、$\operatorname{lcm}$ 的求和，按下面几个动作一步步推，最后一般落在“一个卷积的前缀和 × 两个 $\lfloor n/T \rfloor$”上。**

1. **$\gcd$ 恰好是 $k$：两边除以 $k$**
   - **式子**：$\sum_{i \le n} \sum_{j \le m} [\gcd(i, j) = k] = \sum_{i \le n/k} \sum_{j \le m/k} [\gcd(i, j) = 1]$。$\gcd(i, j) = k$ 的数对正好是 $(ki', kj')$，$\gcd(i', j') = 1$。
2. **$[\gcd = 1]$ 换成 $\sum \mu$，交换求和**
   - **式子**：

     $$\sum_{i \le n} \sum_{j \le m} [\gcd(i, j) = 1] = \sum_{i \le n} \sum_{j \le m} \sum_{d \mid i, \, d \mid j} \mu(d) = \sum_{d} \mu(d) \left\lfloor \frac{n}{d} \right\rfloor \left\lfloor \frac{m}{d} \right\rfloor.$$

   - **为什么要先换成“$d \mid i$ 且 $d \mid j$”**：$\gcd(i, j)$ 随 $i$、$j$ 变，没法直接枚举它的约数。换成对 $i$、$j$ 各自的条件以后，交换求和，内层就是倍数的个数。
3. **只含 $\gcd$ 的式子：外层枚举 $\gcd$**
   - **式子**：$\sum_{i \le n} \sum_{j \le m} f(\gcd(i, j)) = \sum_d f(d) \sum_{i \le n/d} \sum_{j \le m/d} [\gcd(i, j) = 1]$。
4. **两层的乘积合成一个变量 $T = dk$**
   - **式子**：第 3 点再用第 2 点，得到 $\sum_d f(d) \sum_k \mu(k) \lfloor \frac{n}{dk} \rfloor \lfloor \frac{m}{dk} \rfloor$。式子里只出现乘积 $dk$，令 $T = dk$，先枚举 $T$、再枚举 $d \mid T$：

     $$\sum_{i \le n} \sum_{j \le m} f(\gcd(i, j)) = \sum_{T} \left\lfloor \frac{n}{T} \right\rfloor \left\lfloor \frac{m}{T} \right\rfloor (f * \mu)(T).$$

   - **算法**：$f * \mu$ 用线性筛或 1.2 第 3 点预处理成前缀和，再按 $T$ 分块，每次询问 $O(\sqrt n)$。
   - **例子：$f = \mathrm{id}$**：$\mathrm{id} * \mu = \varphi$，所以 $\sum \sum \gcd(i, j) = \sum_T \varphi(T) \lfloor n/T \rfloor \lfloor m/T \rfloor$。这就是 [C0](/zh/algo/c0-contest-math-overview/) 2.6 例 1 两条路会合的那个式子。
5. **$d$ 换成 $n/d$**
   - **式子**：$\sum_{d \mid n} f(n/d) = \sum_{d \mid n} f(d)$，$d$ 和 $n/d$ 一一对应。哪边好算就换成哪边。
6. **只要 $i < j$ 的一半：利用对称**
   - **式子**：$f(i, j) = f(j, i)$ 时，$\sum_{i < j} f(i, j) = \frac12 \left( \sum_{i, j} f(i, j) - \sum_i f(i, i) \right)$。先算全部有序对，再扣掉对角线、除以 2（2.3）。
7. **给的是一个数组：按值域统计**
   - **做法**：把 $\sum_{d \mid i}$ 换成对值的计数。$\mathrm{cnt}(d)$ 是数组里 $d$ 的倍数的个数，枚举 $d$ 和它的倍数，$O(V \log V)$（2.2、2.3）。

## 2. 用途：几种题

### 2.1 gcd 恰好是 d 的数对：洛谷 P3455

**考法是“数 $\gcd$ 恰好等于某个数的数对，多组询问”：除掉 $d$，展开成 $\mu$ 的求和，两个根式一起分块。**

[洛谷 P3455 [POI 2007] ZAP-Queries](https://www.luogu.com.cn/problem/P3455)

1. **题面**：$n$ 组询问，每组给 $a, b, d$，求 $1 \le x \le a$、$1 \le y \le b$ 且 $\gcd(x, y) = d$ 的数对个数（$n \le 5 \times 10^4$，$1 \le d \le a, b \le 5 \times 10^4$）。
   - **样例**：输入 `2` / `4 5 2` / `6 4 3`，输出 `3`、`2`。
2. **思路**
   - **1.5 第 1、2 点**：令 $a' = \lfloor a/d \rfloor$、$b' = \lfloor b/d \rfloor$，答案是 $\sum_k \mu(k) \lfloor a'/k \rfloor \lfloor b'/k \rfloor$。
   - **按 1.4 第 3 点两个根式分块**：预处理 $\mu$ 的前缀和。
     - **核对样例 1**：$a' = b' = 2$，$k = 1$ 一项是 4，$k = 2$ 一项是 $-1$，共 3。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       sieve();
       vector<int> s(N);
       for (int i = 1; i < N; i++) s[i] = s[i - 1] + mu[i];
       int T;
       cin >> T;
       while (T--) {
           int a, b, d;
           cin >> a >> b >> d;
           a /= d;
           b /= d;
           int ans = 0;
           for (int l = 1, r; l <= min(a, b); l = r + 1) {
               r = min(a / (a / l), b / (b / l));
               ans += (s[r] - s[l - 1]) * (a / l) * (b / l);
           }
           cout << ans << "\n";
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：预处理 $O(N)$，每组 $O(\sqrt a + \sqrt b)$。
   - **两个根式的右端点取 min**：只按 $a$ 分块时，块内 $\lfloor b/i \rfloor$ 可能变。

### 2.2 子序列的 gcd 恰好为 1：CF 803F

**考法是“给一个数组，数 $\gcd = 1$ 的子集”：放宽成“全都是 $d$ 的倍数”，每个 $d$ 的放宽值是 $2^{\mathrm{cnt}(d)} - 1$。**

[CF 803F Coprime Subsequences](https://codeforces.com/problemset/problem/803/F)

1. **题面**：长为 $n$ 的正整数数组，数有多少个非空子序列的 $\gcd$ 是 1，模 $10^9 + 7$。下标不同就算不同的子序列（$n \le 10^5$，$a_i \le 10^5$）。
   - **样例**：`1 2 3` 输出 `5`；`1 1 1 1` 输出 `15`；`1 3 5 15 3 105 35` 输出 `100`。
2. **思路**
   - **精确值 $f(d)$**：$\gcd$ 恰好是 $d$ 的非空子序列个数，答案是 $f(1)$。
   - **放宽值 $g(d)$**：元素全是 $d$ 的倍数的非空子序列个数。数组里 $d$ 的倍数有 $\mathrm{cnt}(d)$ 个，所以 $g(d) = 2^{\mathrm{cnt}(d)} - 1$。
   - **反演**：$g(d) = \sum_{d \mid d'} f(d')$，倍数形式给出 $f(1) = \sum_d \mu(d) (2^{\mathrm{cnt}(d)} - 1)$。$\mathrm{cnt}$ 用 1.5 第 7 点按值域统计。
     - **核对样例 1**：$\mathrm{cnt}(1), \mathrm{cnt}(2), \mathrm{cnt}(3) = 3, 1, 1$，$7 - 1 - 1 = 5$。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       sieve();
       const int MOD = 1e9 + 7, V = 100000;
       int n;
       cin >> n;
       vector<int> w(V + 1), pw(n + 1);
       for (int i = 0; i < n; i++) {
           int a;
           cin >> a;
           w[a]++;
       }
       pw[0] = 1;
       for (int i = 1; i <= n; i++) pw[i] = pw[i - 1] * 2 % MOD;
       int ans = 0;
       for (int d = 1; d <= V; d++) {
           int c = 0;
           for (int k = d; k <= V; k += d) c += w[k];
           ans = (ans + mu[d] * (pw[c] - 1)) % MOD;
       }
       cout << (ans % MOD + MOD) % MOD << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(V \log V)$。
   - **另一种写法**：1.3 第 3 点从大到小减，$f(d) = g(d) - \sum_{k \ge 2} f(kd)$，复杂度一样，不用 $\mu$。
   - **最后规范成非负**：$\mu$ 是负数时 `ans` 可能是负的。

### 2.3 数组两两的 lcm 之和：AGC038 C

**考法是“数组里两两的 lcm 或 gcd 之和”：按值域统计，$\operatorname{lcm} = ab / \gcd$ 里的 $1/\gcd$ 用 1.5 第 4 点合成一个卷积。**

[AtCoder AGC038 C LCMs](https://atcoder.jp/contests/agc038/tasks/agc038_c)

1. **题面**：长为 $N$ 的数组 $A$，求 $\sum_{i < j} \operatorname{lcm}(A_i, A_j)$，模 998244353（$N \le 2 \times 10^5$，$A_i \le 10^6$）。
   - **样例**：`2 4 6` 输出 `22`；`1 2 3 4 6 8 12 12` 输出 `313`。
2. **思路**
   - **先算全部有序对**：记 $S = \sum_{i, j} \operatorname{lcm}(A_i, A_j)$，对角线是 $\sum A_i$，答案是 $(S - \sum A_i) / 2$（1.5 第 6 点）。
   - **精确值和放宽值**：$f(d) = \sum_{\gcd(A_i, A_j) = d} A_i A_j$，放宽成 $g(d) = \sum_{d \mid A_i, \, d \mid A_j} A_i A_j = \left( \sum_{d \mid A_i} A_i \right)^2$，按值域统计 $O(V \log V)$。
   - **反演再合并**：$S = \sum_d \frac{1}{d} f(d) = \sum_d \frac{1}{d} \sum_k \mu(k) g(dk)$。令 $T = dk$：

     $$S = \sum_{T} g(T) \, c(T), \qquad c(T) = \sum_{d \mid T} \frac{1}{d} \, \mu\!\left(\frac{T}{d}\right).$$

     $c$ 是 $\frac{1}{\mathrm{id}}$ 和 $\mu$ 的卷积，用 1.2 第 3 点预处理，$1/d$ 用模逆元（N2 1.2 的线性递推）。
     - **核对样例 1**：$\operatorname{lcm}(2, 4) + \operatorname{lcm}(2, 6) + \operatorname{lcm}(4, 6) = 4 + 6 + 12 = 22$。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       sieve();
       const int P = 998244353, V = 1000000;
       int n;
       cin >> n;
       vector<int> w(V + 1), iv(V + 1), c(V + 1);
       int sumA = 0;
       for (int i = 0; i < n; i++) {
           int a;
           cin >> a;
           w[a]++;
           sumA = (sumA + a) % P;
       }
       iv[1] = 1;
       for (int i = 2; i <= V; i++) iv[i] = (P - P / i) * iv[P % i] % P;
       for (int d = 1; d <= V; d++) {
           for (int k = 1; d * k <= V; k++) {
               c[d * k] = (c[d * k] + mu[k] * iv[d]) % P;
           }
       }
       int all = 0;
       for (int T = 1; T <= V; T++) {
           int s = 0;
           for (int v = T; v <= V; v += T) s = (s + v * w[v]) % P;
           all = (all + (c[T] + P) % P * s % P * s) % P;
       }
       cout << (all - sumA + P) % P * ((P + 1) / 2) % P << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：卷积和按值域统计都是 $O(V \log V)$，$V = 10^6$。
   - **除以 $\gcd$ 和除以 2 都换成乘逆元**：模数是素数，用 N2 1.2。
   - **`c` 里有负数**：每次加完取模，值在 $(-P, P)$ 之间，用之前加 $P$ 再取模。

### 2.4 乘积的约数个数：洛谷 P3327

**考法是“函数作用在乘积 $ij$ 上”：先用一条恒等式把它拆成对 $i$、$j$ 各自的约数求和，再按 1.5 第 2 点展开。**

[洛谷 P3327 [SDOI2015] 约数个数和](https://www.luogu.com.cn/problem/P3327)

1. **题面**：$d(x)$ 是 $x$ 的约数个数，$T$ 组询问，每组求 $\sum_{i=1}^{n} \sum_{j=1}^{m} d(ij)$（$1 \le T, n, m \le 5 \times 10^4$）。
   - **样例**：输入 `2` / `7 4` / `5 6`，输出 `110`、`121`。
2. **思路**
   - **拆开 $d(ij)$**：$d(ij) = \sum_{a \mid i} \sum_{b \mid j} [\gcd(a, b) = 1]$。对每个质数 $p$，设它在 $i$、$j$ 里的次数是 $e$、$f$，$ij$ 的约数在 $p$ 上的次数 $c$ 有 $e + f + 1$ 种。$c \le e$ 时让 $a$ 取 $p^c$、$b$ 不含 $p$；$c > e$ 时让 $a$ 不含 $p$、$b$ 取 $p^{c-e}$。这样每个约数对应唯一一对互质的 $(a, b)$。
   - **展开再交换**：

     $$\sum_{i \le n} \sum_{j \le m} d(ij) = \sum_k \mu(k) \, D\!\left(\left\lfloor \frac{n}{k} \right\rfloor\right) D\!\left(\left\lfloor \frac{m}{k} \right\rfloor\right), \qquad D(t) = \sum_{x \le t} d(x).$$

   - **为什么内层是 $D$**：固定 $k$，$\sum_{i \le n}$ 数的是满足 $k \mid a \mid i$ 的 $(i, a)$ 对。令 $a = k a'$，对每个 $a'$ 有 $\lfloor n/(ka') \rfloor$ 个 $i$，所以内层是 $\sum_{a' \le n/k} \lfloor (n/k)/a' \rfloor$，这正是 $D(\lfloor n/k \rfloor)$：$\sum_{x \le t} d(x)$ 按约数 $a'$ 数，每个 $a'$ 有 $\lfloor t/a' \rfloor$ 个倍数。
   - **线性筛出 $\mu$、$d$ 的前缀和，询问两个根式分块**。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       sieve();
       vector<int> sm(N), sd(N);
       for (int i = 1; i < N; i++) {
           sm[i] = sm[i - 1] + mu[i];
           sd[i] = sd[i - 1] + dv[i];
       }
       int T;
       cin >> T;
       while (T--) {
           int n, m;
           cin >> n >> m;
           int ans = 0;
           for (int l = 1, r; l <= min(n, m); l = r + 1) {
               r = min(n / (n / l), m / (m / l));
               ans += (sm[r] - sm[l - 1]) * sd[n / l] * sd[m / l];
           }
           cout << ans << "\n";
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：预处理 $O(N)$，每组 $O(\sqrt n + \sqrt m)$。
   - **答案要 `long long`**：$D(5 \times 10^4)$ 约 $5 \times 10^5$，两个相乘再累加超过 `int`。

### 2.5 两层分块：洛谷 P1829

**考法是“lcm 的二重和”：外层枚举 $\gcd$，内层是“互质数对的乘积之和”，内外两层各分一次块。**

[洛谷 P1829 [集训队互测 2010] Crash 的数字表格](https://www.luogu.com.cn/problem/P1829)

1. **题面**：求 $\sum_{i=1}^{n} \sum_{j=1}^{m} \operatorname{lcm}(i, j)$，模 20101009（$n, m \le 10^7$，内存 500 MB）。
   - **样例**：输入 `4 5`，输出 `122`。
2. **思路**
   - **外层枚举 $\gcd$（1.5 第 3 点）**：$\operatorname{lcm}(i, j) = ij/\gcd(i, j)$，令 $i = di'$、$j = dj'$：

     $$\sum_{i \le n} \sum_{j \le m} \operatorname{lcm}(i, j) = \sum_d d \cdot h\!\left(\left\lfloor \frac{n}{d} \right\rfloor, \left\lfloor \frac{m}{d} \right\rfloor\right), \qquad h(x, y) = \sum_{i \le x} \sum_{j \le y} [\gcd(i, j) = 1] \, ij.$$

   - **内层展开（1.5 第 2 点）**：把 $[\gcd(i, j) = 1]$ 换成 $\sum_{k \mid i, \, k \mid j} \mu(k)$，再令 $i = k i''$、$j = k j''$，乘积 $ij$ 里多出 $k^2$：

     $$h(x, y) = \sum_k \mu(k) \, k^2 \, S\!\left(\left\lfloor \frac{x}{k} \right\rfloor\right) S\!\left(\left\lfloor \frac{y}{k} \right\rfloor\right), \qquad S(t) = \frac{t(t+1)}{2}.$$

   - **两层都分块**：外层按 $d$ 分块，块内 $d$ 的和是 $S(r) - S(l-1)$。每块调用一次 $h$，$h$ 里再按 $k$ 分块，用 $\mu(k) k^2$ 的前缀和。
   - **模板的 `N` 改成 $10^7 + 1$**：只用到 `spf` 和 `mu`，其余三个数组可以删掉。

   ```cpp
   const int MD = 20101009;
   vector<int> pre;
   int S(int t) {
       return t * (t + 1) / 2 % MD;
   }
   int h(int x, int y) {
       int res = 0;
       for (int l = 1, r; l <= min(x, y); l = r + 1) {
           r = min(x / (x / l), y / (y / l));
           res = (res + (pre[r] - pre[l - 1]) * S(x / l) % MD * S(y / l)) % MD;
       }
       return res;
   }
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       sieve();
       int n, m;
       cin >> n >> m;
       pre.assign(N, 0);
       for (int i = 1; i < N; i++) pre[i] = (pre[i - 1] + mu[i] * i % MD * i) % MD;
       int ans = 0;
       for (int l = 1, r; l <= min(n, m); l = r + 1) {
           r = min(n / (n / l), m / (m / l));
           ans = (ans + (S(r) - S(l - 1) + MD) % MD * h(n / l, m / l)) % MD;
       }
       cout << (ans % MD + MD) % MD << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：外层 $O(\sqrt n)$ 块，第 $l$ 块的 $h$ 花 $O(\sqrt{n/l})$，加起来 $O(n^{3/4})$。预处理 $O(N)$。
   - **内存**：模板的 `spf`、`mu` 各 40 MB，`pre` 用 64 位 80 MB。
   - **中间结果可能是负数**：`pre` 的差和 $\mu$ 都可能负，最后规范成非负。

### 2.6 积性函数反复卷 1：CF 757E

**考法是“函数按约数递推很多轮”：认出每一轮是卷 $\mathbf{1}$，积性不变，只要算每个质数幂上的值。值只和次数有关时，可以对所有质数一起预处理。**

[CF 757E Bash Plays with Functions](https://codeforces.com/problemset/problem/757/E)

1. **题面**：$f_0(n)$ 是满足 $pq = n$ 且 $\gcd(p, q) = 1$ 的有序对 $(p, q)$ 个数，$f_{r+1}(n) = \sum_{uv = n} \frac{f_r(u) + f_r(v)}{2}$。$q$ 次询问 $f_r(n) \bmod (10^9 + 7)$（$q \le 10^6$，$0 \le r \le 10^6$，$1 \le n \le 10^6$）。
   - **样例**：询问 `0 30`、`1 25`、`3 65`、`2 5`、`4 48`，输出 `8`、`5`、`25`、`4`、`630`。
2. **思路**
   - **$f_0(n) = 2^{\omega(n)}$**：$\omega(n)$ 是 $n$ 的不同质因子个数。每个质因子的整个幂只能全给 $p$ 或全给 $q$。它是积性的。
   - **每一轮是卷 $\mathbf{1}$**：$(u, v)$ 和 $(v, u)$ 都出现在求和里，两半合起来是 $\sum_{d \mid n} f_r(d)$，所以 $f_{r+1} = f_r * \mathbf{1}$，还是积性的。
   - **质数幂上的值只和次数有关**：$f_0(p^e) = 2$（$e \ge 1$），$f_{r+1}(p^e) = \sum_{i \le e} f_r(p^i)$。记 $F[r][e] = f_r(p^e)$，就是 $F[r][e] = F[r][e-1] + F[r-1][e]$。
   - **询问**：用 `spf` 分解 $n$，把每个 $F[r][e]$ 乘起来。
     - **核对样例 2**：$25 = 5^2$，$f_1(5^2) = 1 + 2 + 2 = 5$。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       sieve();
       const int MOD = 1e9 + 7, R = 1000000;
       vector<array<int32_t, 20>> F(R + 1);
       F[0][0] = 1;
       for (int e = 1; e < 20; e++) F[0][e] = 2;
       for (int r = 1; r <= R; r++) {
           F[r][0] = 1;
           for (int e = 1; e < 20; e++) F[r][e] = (F[r][e - 1] + F[r - 1][e]) % MOD;
       }
       int q;
       cin >> q;
       while (q--) {
           int r, n;
           cin >> r >> n;
           int ans = 1;
           while (n > 1) {
               int p = spf[n], e = 0;
               while (n % p == 0) {
                   n /= p;
                   e++;
               }
               ans = ans * F[r][e] % MOD;
           }
           cout << ans << "\n";
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：预处理 $O(R \cdot 20)$，每次询问 $O(\log n)$。
   - **次数到 19 就够**：$2^{20} > 10^6$。
   - **表用 32 位**：$10^6 \times 20$ 个数，32 位 80 MB。两个小于模数的数相加不超过 $2^{31}$，不会溢出。

## 3. 计算上的坑

1. **分块**
   - **两个根式时右端点取 min，循环到 $\min(n, m)$**：只看一个会让另一个在块内变化。
   - **$\lfloor \lfloor n/k \rfloor / d \rfloor = \lfloor n/(kd) \rfloor$**：推式子时写右边，代码里先算 $n/k$ 再分块，两者相等。
2. **符号和取模**
   - **$\mu$ 是负数**：带 $\mu$ 的和在取模时会出现负数，输出前规范成非负。
   - **乘积溢出**：$\lfloor n/d \rfloor^2$ 乘上前缀和，$n$ 到 $10^7$ 就要先取模。
3. **线性筛的内存**
   - **$N = 10^7$ 时一个 64 位数组 80 MB**：筛出来的函数值用 32 位，前缀和看范围选 32 位或 64 位。
4. **值域和个数分清**
   - **给数组的题按值域开数组**：$\mathrm{cnt}(d)$ 的 $d$ 跑到值域上界 $V$，不是数组长度 $n$。

## 练习

每题后面写的是用到哪一节。

**必做**

1. [洛谷 P3455 ZAP-Queries](https://www.luogu.com.cn/problem/P3455)：2.1。
2. [CF 803F Coprime Subsequences](https://codeforces.com/problemset/problem/803/F)：2.2。
3. [AtCoder AGC038 C LCMs](https://atcoder.jp/contests/agc038/tasks/agc038_c)：2.3。
4. [洛谷 P3327 约数个数和](https://www.luogu.com.cn/problem/P3327)：2.4。
5. [洛谷 P1829 Crash 的数字表格](https://www.luogu.com.cn/problem/P1829)：2.5。
6. [CF 757E Bash Plays with Functions](https://codeforces.com/problemset/problem/757/E)：2.6。

**选做**

7. [洛谷 P2522 [HAOI2011] Problem b](https://www.luogu.com.cn/problem/P2522)：$x$、$y$ 的下界不是 1，用二维前缀和的容斥拆成四个 2.1。
8. [洛谷 P2257 YY 的 GCD](https://www.luogu.com.cn/problem/P2257)：$\gcd$ 是质数，1.5 第 4 点里的 $f$ 是“是不是质数”，$f * \mu$ 用筛法预处理。
9. [SPOJ LCMSUM](https://www.spoj.com/problems/LCMSUM/)：$\sum_{i \le n} \operatorname{lcm}(i, n) = \frac{n}{2} \left( 1 + \sum_{d \mid n} d \, \varphi(d) \right)$，用 1.5 第 5、6 点推出来。
10. [CF 2176F Omega Numbers](https://codeforces.com/problemset/problem/2176/F)：$\omega(a_i a_j) = \omega(a_i) + \omega(a_j) - \omega(\gcd(a_i, a_j))$。按 $\gcd$ 的倍数统计，同时按 $\omega$ 的值分桶，再用 1.3 第 3 点从大到小减。

## 和其他文章的连接

- [C0](/zh/algo/c0-contest-math-overview/) 2.3 的互质数对、2.5 的莫比乌斯反演、2.6 例 1 的 gcd 求和，都是这篇 1.3 到 1.5 的内容。
- [N1](/zh/algo/n1-number-theory-facts/) 1.4 的调和级数，是 1.2 第 3 点和 1.5 第 7 点 $O(V \log V)$ 的来源。
- $n$ 到 $10^{10}$ 时线性筛装不下，$\mu$、$\varphi$ 的前缀和改用杜教筛，见 [N4](/zh/algo/n4-large-n-sieves/)。
- 1.3 的“恰好换成倍数”和 [K1](/zh/algo/k1-binomial-coefficients/)、C0 2.5 的二项式反演是同一个想法：精确值难数时数放宽值，再按偏序反演回来。
