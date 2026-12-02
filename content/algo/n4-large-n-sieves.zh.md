---
title: "N4：n 到 1e10 以上：杜教筛、min_25、Pollard rho"
date: 2026-12-02
slug: "n4-large-n-sieves"
categories: [Number Theory]
tags: [math, number-theory, du-sieve, min25, pollard-rho, miller-rabin, cipolla]
description: "线性筛只够到 1e7。n 到 1e10 要积性函数的前缀和时，杜教筛找一个辅助函数 g，用卷积把前缀和递归到 ⌊n/d⌋ 上，O(n^{2/3})；min_25 先模拟埃筛求出质数处的和，再按最小质因子把合数加回来，O(n^{3/4}/log n)。1e18 级的数判素用 Miller-Rabin，分解用 Pollard rho；模素数开平方用 Cipolla。这几样都当黑箱用：知道接口、复杂度和什么时候想到它。例题：洛谷 P4213、P3768、P5325、P4718、P5491。"
weight: 21
math: true
toc: true
---
[N3](/zh/algo/n3-mobius-inversion/) 的式子最后都要一个前缀和，比如 $\sum_{d \le n} \mu(d)$、$\sum_{d \le n} \varphi(d)$。线性筛只能预处理到 $10^7$ 左右，$n$ 再大就要换工具：

- **杜教筛**：积性函数 $f$ 配上一个辅助函数 $g$，使 $f * g$ 和 $g$ 的前缀和都有公式，$O(n^{2/3})$ 求出 $f$ 的前缀和。
- **min_25 筛**：积性函数在质数处是低次多项式、在质数幂处好算时用，$O(n^{3/4} / \log n)$。
- **Miller-Rabin 和 Pollard rho**：判断 $10^{18}$ 级的数是不是素数、把它分解。
- **Cipolla**：解 $x^2 \equiv a \pmod p$。

这几样在赛场上都当黑箱用：要知道接口、复杂度、什么时候想到它，模板直接套。原理只写到能看懂模板为止。

## 1. 工具：接口、复杂度和原理

### 1.1 杜教筛：积性函数前缀和

**要求 $S(n) = \sum_{i \le n} f(i)$，找一个 $g$，让 $f * g$ 和 $g$ 的前缀和都能 $O(1)$ 算出来。于是 $g(1) S(n) = \sum_{i \le n} (f * g)(i) - \sum_{d=2}^{n} g(d) \, S(\lfloor n/d \rfloor)$。**

1. **递推式从哪来**
   - **交换求和**：

     $$\sum_{i \le n} (f * g)(i) = \sum_{i \le n} \sum_{d \mid i} g(d) \, f\!\left(\frac{i}{d}\right) = \sum_{d \le n} g(d) \sum_{k \le n/d} f(k) = \sum_{d \le n} g(d) \, S\!\left(\left\lfloor \frac{n}{d} \right\rfloor\right).$$

     第二步是先枚举 $d$，$i = dk$ 里的 $k$ 跑到 $\lfloor n/d \rfloor$（[C0](/zh/algo/c0-contest-math-overview/) 2.2）。把 $d = 1$ 这一项移到左边就是上面的式子。
   - **右边用数论分块**：$g$ 的前缀和有公式，$\lfloor n/d \rfloor$ 相同的 $d$ 一起算（N3 1.4）。
2. **$g$ 怎么选**
   - **$f = \mu$**：取 $g = \mathbf{1}$，$\mu * \mathbf{1} = \varepsilon$，所以 $S(n) = 1 - \sum_{d \ge 2} S(\lfloor n/d \rfloor)$。
   - **$f = \varphi$**：取 $g = \mathbf{1}$，$\varphi * \mathbf{1} = \mathrm{id}$，所以 $S(n) = \frac{n(n+1)}{2} - \sum_{d \ge 2} S(\lfloor n/d \rfloor)$。
   - **$f = \varphi \cdot \mathrm{id}^k$**：取 $g = \mathrm{id}^k$。$\sum_{d \mid n} \varphi(d) d^k (n/d)^k = n^k \sum_{d \mid n} \varphi(d) = n^{k+1}$，卷完只剩 $n$，前缀和是幂和公式（2.2）。
   - **找 $g$ 的思路**：让卷积里 $d$ 和 $n/d$ 的因子凑成只和 $n$ 有关的式子，前缀和才有公式。
3. **复杂度**
   - **只会用到 $\lfloor n/d \rfloor$ 形式的值**：$\lfloor \lfloor n/a \rfloor / b \rfloor = \lfloor n/(ab) \rfloor$，递归下去的参数都是 $n$ 的某个商，只有 $O(\sqrt n)$ 种。用哈希表记住算过的，每个只算一次。
   - **小的部分用线性筛**：前 $N \approx n^{2/3}$ 个直接查表，总复杂度 $O(n^{2/3})$。不预处理是 $O(n^{3/4})$。
   - **小值必须查表，不能只靠哈希表**：哈希表只存大于 $N$ 的值。小值不查表，会在不同的递归分支里被反复重算，直接超时。
   - **模板**：2.1、2.2 接在这段后面，`N` 取 $n^{2/3}$ 左右，按内存调。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long
   const int N = 2000001;
   vector<int> pr;
   int32_t spf[N], mu[N], phi[N];
   int smu[N], sphi[N];
   unordered_map<int, int> cmu, cphi;
   void sieve() {
       mu[1] = phi[1] = 1;
       for (int i = 2; i < N; i++) {
           if (spf[i] == 0) {
               spf[i] = i;
               pr.push_back(i);
               mu[i] = -1;
               phi[i] = i - 1;
           }
           for (int p : pr) {
               if (p > spf[i] || i * p >= N) break;
               spf[i * p] = p;
               if (i % p == 0) {
                   mu[i * p] = 0;
                   phi[i * p] = phi[i] * p;
               } else {
                   mu[i * p] = -mu[i];
                   phi[i * p] = phi[i] * (p - 1);
               }
           }
       }
       for (int i = 1; i < N; i++) {
           smu[i] = smu[i - 1] + mu[i];
           sphi[i] = sphi[i - 1] + phi[i];
       }
   }
   int getMu(int n) {
       if (n < N) return smu[n];
       if (cmu.count(n)) return cmu[n];
       int ans = 1;
       for (int l = 2, r; l <= n; l = r + 1) {
           r = n / (n / l);
           ans -= (r - l + 1) * getMu(n / l);
       }
       return cmu[n] = ans;
   }
   int getPhi(int n) {
       if (n < N) return sphi[n];
       if (cphi.count(n)) return cphi[n];
       int ans = n * (n + 1) / 2;
       for (int l = 2, r; l <= n; l = r + 1) {
           r = n / (n / l);
           ans -= (r - l + 1) * getPhi(n / l);
       }
       return cphi[n] = ans;
   }
   ```

   - **`getMu`、`getPhi` 对应第 2 点的前两行**：$g = \mathbf{1}$ 的区间和就是区间长度 `r - l + 1`。
   - **`n * (n + 1) / 2` 不取模时**：$n < 2^{31}$ 才不溢出 `long long`。要取模时先各自模再乘逆元（2.2）。

### 1.2 min_25 筛：质数处好算的积性函数

**$f$ 是积性函数，$f(p)$ 是 $p$ 的低次多项式，$f(p^e)$ 能直接算。分两步：先对每个 $\lfloor n/i \rfloor$ 求出“不超过它的质数的 $f$ 之和”，再按最小质因子把合数加回来。**

1. **第一步：只对质数求和**
   - **要算什么**：对每个 $w = \lfloor n/i \rfloor$（共 $O(\sqrt n)$ 个），求 $G(w) = \sum_{p \le w} p^t$。$f(p)$ 是几个 $p^t$ 的组合，每个次数分开算再合起来。
   - **模拟埃筛**：一开始把 $2$ 到 $w$ 全部当成质数，$G(w) = \sum_{x=2}^{w} x^t$，用幂和公式。然后按顺序用每个质数 $p \le \sqrt n$ 筛：对 $w \ge p^2$，

     $$G(w) \mathrel{-}= p^t \left( G(\lfloor w/p \rfloor) - G(p - 1) \right).$$

   - **为什么减这些**：用 $p$ 筛掉的，是最小质因子为 $p$ 的合数 $px$，其中 $x \le w/p$，且 $x$ 没有比 $p$ 小的质因子。筛到 $p$ 之前，表上剩下的正是质数和“最小质因子 $\ge p$ 的合数”。$G(\lfloor w/p \rfloor) - G(p-1)$ 就是这些剩下的数里 $\ge p$ 的部分，乘上 $p^t$ 就是要扣掉的权值。
   - **$w < p^2$ 时不变**：$px \le w$ 又 $x \ge p$，要 $w \ge p^2$ 才有东西可筛。
2. **第二步：按最小质因子递归**
   - **定义**：$S(x, j)$ 是 $2$ 到 $x$ 里最小质因子大于 $p_j$ 的数的 $f$ 之和，答案是 $S(n, 0) + f(1)$。
   - **递归**：质数部分直接用第一步的结果，合数部分枚举最小质因子 $p_k$ 和它的次数 $e$：

     $$S(x, j) = \sum_{p_j < p \le x} f(p) + \sum_{k > j, \, p_k^2 \le x} \ \sum_{e \ge 1, \, p_k^{e+1} \le x} \left( f(p_k^e) \, S\!\left(\left\lfloor \frac{x}{p_k^e} \right\rfloor, k\right) + f(p_k^{e+1}) \right).$$

     第一项是 $p_k^e$ 乘上一个最小质因子更大的数，第二项是纯质数幂 $p_k^{e+1}$。
   - **不用记忆化**：直接递归，总复杂度和第一步同阶。
3. **复杂度**：$O(n^{3/4} / \log n)$，$n$ 到 $10^{10}$ 到 $10^{11}$。代码见 2.3。

### 1.3 Miller-Rabin 和 Pollard rho：判素和分解

**Miller-Rabin 用 12 个固定的底，确定性地判断 64 位整数是不是素数。Pollard rho 期望 $O(n^{1/4})$ 找到合数的一个非平凡因子，递归下去就分解完了。**

1. **Miller-Rabin**
   - **依据**：$p$ 是奇素数时，$x^2 \equiv 1 \pmod p$ 只有 $x \equiv \pm 1$ 两个解，再加上费马小定理。
   - **做法**：把 $n - 1$ 写成 $d \cdot 2^s$，$d$ 是奇数。对底 $a$，算 $a^d$，再连续平方 $s - 1$ 次。开头是 1，或者中途出现 $n - 1$，就通过这个底。否则 $n$ 一定是合数。
   - **底取前 12 个质数**（2 到 37）：对所有 64 位整数都是确定性的。
2. **Pollard rho**
   - **思路**：取伪随机序列 $x_{k+1} = x_k^2 + c \bmod n$。设 $p$ 是 $n$ 的一个质因子，序列模 $p$ 的值在 $O(\sqrt p)$ 步内就会重复（生日悖论），重复时 $\gcd(|x_i - x_j|, n)$ 是 $p$ 的倍数。$p \le \sqrt n$，所以期望 $O(n^{1/4})$ 步。
   - **加速**：每 128 步才求一次 gcd，中间把 $|x_i - x_j|$ 累乘起来，用 Brent 的倍增找环。
   - **分解**：素数直接收下，否则用 rho 找一个因子 $d$，递归分解 $d$ 和 $n/d$。
3. **模板**：单独一份文件，2.4、2.5 接在这段后面。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long
   mt19937_64 rng(20261202);
   int mul(int a, int b, int m) {
       return (__int128)a * b % m;
   }
   int power(int a, int e, int m) {
       int r = 1 % m;
       a %= m;
       while (e) {
           if (e & 1) r = mul(r, a, m);
           a = mul(a, a, m);
           e >>= 1;
       }
       return r;
   }
   bool isPrime(int n) {
       if (n < 2) return false;
       int s = __builtin_ctzll(n - 1), d = (n - 1) >> s;
       for (int a : {2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37}) {
           if (n == a) return true;
           int x = power(a, d, n);
           if (x == 1 || x == n - 1) continue;
           bool ok = false;
           for (int i = 1; i < s; i++) {
               x = mul(x, x, n);
               if (x == n - 1) {
                   ok = true;
                   break;
               }
           }
           if (!ok) return false;
       }
       return true;
   }
   int rho(int n) {
       if (n % 2 == 0) return 2;
       while (true) {
           int c = rng() % (n - 1) + 1;
           int y = rng() % n, x = y, ys = y, g = 1, q = 1;
           for (int len = 1; g == 1; len <<= 1) {
               x = y;
               for (int i = 0; i < len; i++) y = (mul(y, y, n) + c) % n;
               for (int k = 0; k < len && g == 1; k += 128) {
                   ys = y;
                   for (int i = 0; i < min(128LL, len - k); i++) {
                       y = (mul(y, y, n) + c) % n;
                       q = mul(q, abs(x - y), n);
                   }
                   g = gcd(q, n);
               }
           }
           if (g == n) {
               g = 1;
               while (g == 1) {
                   ys = (mul(ys, ys, n) + c) % n;
                   g = gcd(abs(x - ys), n);
               }
           }
           if (g != n) return g;
       }
   }
   void factor(int n, vector<int> &ps) {
       if (n == 1) return;
       if (isPrime(n)) {
           ps.push_back(n);
           return;
       }
       int d = rho(n);
       factor(d, ps);
       factor(n / d, ps);
   }
   ```

   - **`rho` 只对合数调用**：对素数调用会一直找不到因子。
   - **`g == n` 时退回去一步一步找**：累乘的 128 步里恰好把 $n$ 的所有质因子都乘进去了，就从这一段的开头 `ys` 重走，每步单独求 gcd。还是 $n$，就换一个 $c$ 重来。
   - **`factor` 的结果没排序**：要按大小用时先 `sort`。

### 1.4 Cipolla：模素数开平方

**解 $x^2 \equiv a \pmod p$（$p$ 是奇素数）：先用欧拉判别法判断有没有解，再在 $\mathbb{F}_p(\sqrt{r^2 - a})$ 里算一次快速幂。**

1. **有没有解**：$a \not\equiv 0$ 时，$a^{(p-1)/2} \equiv 1$ 有两个解，$\equiv -1$ 无解（欧拉判别法）。$a \equiv 0$ 时只有 $x = 0$。
2. **怎么求**
   - **找一个 $r$**：随机取 $r$，使 $\omega^2 = r^2 - a$ 不是平方数。一半的 $r$ 满足，期望试 2 次。
   - **扩域里算幂**：数写成 $u + v\omega$，乘法按 $\omega^2 = r^2 - a$ 展开。$(r + \omega)^{(p+1)/2}$ 的结果虚部是 0，实部就是一个解 $x$，另一个是 $p - x$。
   - **复杂度**：$O(\log p)$。
3. **模板**：接在 1.3 后面，用 1.3 的 `power`。

   ```cpp
   int P, W;
   struct Cx {
       int u, v;
   };
   Cx cmul(Cx a, Cx b) {
       return {(a.u * b.u + a.v * b.v % P * W) % P, (a.u * b.v + a.v * b.u) % P};
   }
   int sqrtMod(int a) {
       a %= P;
       if (a == 0) return 0;
       if (power(a, (P - 1) / 2, P) != 1) return -1;
       int r;
       while (true) {
           r = rng() % P;
           W = ((r * r - a) % P + P) % P;
           if (power(W, (P - 1) / 2, P) == P - 1) break;
       }
       Cx res = {1, 0}, b = {r, 1};
       for (int e = (P + 1) / 2; e; e >>= 1) {
           if (e & 1) res = cmul(res, b);
           b = cmul(b, b);
       }
       return res.u;
   }
   ```

   - **返回 $-1$ 表示无解**：另一个解是 $P - x$，$x = 0$ 时两个解相同。
   - **乘法不溢出**：$P \le 10^9 + 9$ 时两个小于 $P$ 的数相乘约 $10^{18}$，两项相加也在 `long long` 范围内。

## 2. 用途：几种题

### 2.1 μ 和 φ 的前缀和：洛谷 P4213

**考法是“$n$ 到 $2^{31}$ 的 $\sum \mu$、$\sum \varphi$”：就是 1.1 的模板。它也是 N3 的式子在 $n$ 很大时的最后一步。**

[洛谷 P4213 【模板】杜教筛](https://www.luogu.com.cn/problem/P4213)

1. **题面**：$T$ 组询问，每组给 $n$，输出 $\sum_{i \le n} \varphi(i)$ 和 $\sum_{i \le n} \mu(i)$（$T \le 10$，$1 \le n < 2^{31}$）。
   - **样例**：$n = 1, 2, 8, 13, 30, 2333$，输出 `1 1`、`2 0`、`22 -2`、`58 -3`、`278 -3`、`1655470 2`。
2. **思路**
   - **直接调用 1.1 的 `getPhi`、`getMu`**：哈希表在询问之间保留，后面的询问能复用前面算过的值。
     - **核对 $n = 8$**：$\varphi(1..8) = 1, 1, 2, 2, 4, 2, 6, 4$，和 22。$\mu(1..8) = 1, -1, -1, 0, -1, 1, -1, 0$，和 $-2$。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       sieve();
       int T;
       cin >> T;
       while (T--) {
           int n;
           cin >> n;
           cout << getPhi(n) << " " << getMu(n) << "\n";
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：预处理 $O(N)$，每组 $O(n^{2/3})$。
   - **$\sum \varphi$ 到 $1.4 \times 10^{18}$**：要 `long long`，$n(n+1)/2$ 在 $n < 2^{31}$ 时还不溢出。
   - **循环变量用 `long long`**：$n$ 接近 $2^{31}$ 时 `r + 1` 会超过 `int`。

### 2.2 换一个辅助函数：洛谷 P3768

**考法是“N3 推出来的前缀和不是 $\mu$、$\varphi$ 本身”：给它配一个 $g$，让卷积的前缀和有公式，再套杜教筛。**

[洛谷 P3768 简单的数学题](https://www.luogu.com.cn/problem/P3768)

1. **题面**：求 $\sum_{i=1}^{n} \sum_{j=1}^{n} ij \gcd(i, j) \bmod p$（$n \le 10^{10}$，$5 \times 10^8 \le p \le 1.1 \times 10^9$ 且 $p$ 是素数）。输入顺序是 `p n`。
   - **样例**：输入 `998244353 2000`，输出 `883968974`。
2. **思路**
   - **用 $\varphi$ 展开 gcd，再交换求和（N3 1.5）**：

     $$\sum_{i, j \le n} ij \gcd(i, j) = \sum_{d} \varphi(d) \sum_{d \mid i, \, d \mid j} ij = \sum_d \varphi(d) \, d^2 \left( \sum_{k \le n/d} k \right)^2.$$

   - **外层分块**：$\left( \sum_{k \le t} k \right)^2 = \sum_{k \le t} k^3$，有公式。要的是 $f(d) = \varphi(d) d^2$ 的前缀和在 $O(\sqrt n)$ 个点上的值。
   - **配 $g = \mathrm{id}^2$**：按 1.1 第 2 点，$f * g = \mathrm{id}^3$。$\sum_{i \le n} i^3 = \left( \frac{n(n+1)}{2} \right)^2$，$\sum_{i \le n} i^2 = \frac{n(n+1)(2n+1)}{6}$，都有公式。

   ```cpp
   int MD, inv2, inv6;
   vector<int> sf;
   unordered_map<int, int> cf;
   int qp(int a, int e) {
       int r = 1;
       a %= MD;
       while (e) {
           if (e & 1) r = r * a % MD;
           a = a * a % MD;
           e >>= 1;
       }
       return r;
   }
   int s2(int n) {
       n %= MD;
       return n * (n + 1) % MD * ((2 * n + 1) % MD) % MD * inv6 % MD;
   }
   int s3(int n) {
       n %= MD;
       int t = n * (n + 1) % MD * inv2 % MD;
       return t * t % MD;
   }
   int getF(int n) {
       if (n < N) return sf[n];
       if (cf.count(n)) return cf[n];
       int ans = s3(n);
       for (int l = 2, r; l <= n; l = r + 1) {
           r = n / (n / l);
           ans = (ans - (s2(r) - s2(l - 1) + MD) % MD * getF(n / l)) % MD;
       }
       ans = (ans + MD) % MD;
       return cf[n] = ans;
   }
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n;
       cin >> MD >> n;
       inv2 = qp(2, MD - 2);
       inv6 = qp(6, MD - 2);
       sieve();
       sf.assign(N, 0);
       for (int i = 1; i < N; i++) sf[i] = (sf[i - 1] + phi[i] * i % MD * i) % MD;
       int ans = 0;
       for (int l = 1, r; l <= n; l = r + 1) {
           r = n / (n / l);
           ans = (ans + (getF(r) - getF(l - 1) + MD) % MD * s3(n / l)) % MD;
       }
       cout << ans << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(n^{2/3})$。外层分块用到的 $r$ 也都是 $n$ 的商，和递归里的共享哈希表。
   - **先取模再相乘**：$n$ 到 $10^{10}$，$n(n+1)$ 不取模会溢出。
   - **`inv2`、`inv6` 先算好**：放在 `s2`、`s3` 里每次重新求逆元，会多一个 $\log$，可能超时。

### 2.3 min_25 模板：洛谷 P5325

**考法是“积性函数在质数幂处给了闭式，求前缀和，$n$ 到 $10^{10}$”：把 $f(p)$ 拆成 $p$ 的几个幂，第一步分别筛，第二步递归。**

[洛谷 P5325 【模板】Min_25 筛](https://www.luogu.com.cn/problem/P5325)

1. **题面**：积性函数 $f(p^k) = p^k (p^k - 1)$，求 $\sum_{i=1}^{n} f(i) \bmod (10^9 + 7)$（$n \le 10^{10}$）。
   - **样例**：`10` 输出 `263`；`1000000000` 输出 `710164413`。
2. **思路**
   - **$f(p) = p^2 - p$**：第一步对 $t = 1$、$t = 2$ 各筛一次，得到 $\sum_{p \le w} p$ 和 $\sum_{p \le w} p^2$，相减就是质数处 $f$ 的和。
   - **第二步按 1.2 第 2 点递归**：$f(p^e)$ 直接按定义算。
   - **数组怎么存**：所有 $w = \lfloor n/i \rfloor$ 从大到小存在 `w` 里。$w \le \sqrt n$ 的下标记在 `id1[w]`，$w > \sqrt n$ 的记在 `id2[n / w]`，两个数组都只有 $\sqrt n$ 大。
     - **核对样例 1**：$f(1..10) = 1, 2, 6, 12, 20, 12, 42, 56, 72, 40$，和 263。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long
   const int MOD = 1e9 + 7, inv2 = 500000004, inv6 = 166666668;
   int n, sq;
   vector<int> p, sp1, sp2, w, g1, g2, id1, id2;
   int idx(int v) {
       if (v <= sq) return id1[v];
       return id2[n / v];
   }
   int f(int pe) {
       pe %= MOD;
       return pe * ((pe - 1 + MOD) % MOD) % MOD;
   }
   int S(int x, int j) {
       if (p[j] >= x) return 0;
       int k0 = idx(x);
       int res = (g2[k0] - g1[k0] - sp2[j] + sp1[j]) % MOD;
       for (int k = j + 1; k < (int)p.size() && p[k] * p[k] <= x; k++) {
           for (int pe = p[k]; pe * p[k] <= x; pe *= p[k]) {
               res = (res + f(pe) * S(x / pe, k) + f(pe * p[k])) % MOD;
           }
       }
       return (res + MOD) % MOD;
   }
   signed main() {
       cin >> n;
       sq = sqrtl(n);
       while (sq * sq > n) sq--;
       while ((sq + 1) * (sq + 1) <= n) sq++;
       vector<bool> comp(sq + 1);
       p.push_back(1);
       for (int i = 2; i <= sq; i++) {
           if (comp[i]) continue;
           p.push_back(i);
           for (int j = i * i; j <= sq; j += i) comp[j] = true;
       }
       sp1.assign(p.size(), 0);
       sp2.assign(p.size(), 0);
       for (int j = 1; j < (int)p.size(); j++) {
           sp1[j] = (sp1[j - 1] + p[j]) % MOD;
           sp2[j] = (sp2[j - 1] + p[j] * p[j]) % MOD;
       }
       id1.assign(sq + 2, 0);
       id2.assign(sq + 2, 0);
       for (int l = 1, r; l <= n; l = r + 1) {
           int v = n / l;
           r = n / v;
           int t = v % MOD;
           w.push_back(v);
           g1.push_back((t * (t + 1) % MOD * inv2 % MOD - 1 + MOD) % MOD);
           g2.push_back((t * (t + 1) % MOD * ((2 * t + 1) % MOD) % MOD * inv6 % MOD - 1 + MOD) % MOD);
           if (v <= sq) id1[v] = w.size() - 1;
           else id2[n / v] = w.size() - 1;
       }
       for (int j = 1; j < (int)p.size(); j++) {
           int q = p[j];
           for (int k = 0; k < (int)w.size() && w[k] >= q * q; k++) {
               int t = idx(w[k] / q);
               g1[k] = ((g1[k] - q * (g1[t] - sp1[j - 1]) % MOD) % MOD + MOD) % MOD;
               g2[k] = ((g2[k] - q * q % MOD * (g2[t] - sp2[j - 1]) % MOD) % MOD + MOD) % MOD;
           }
       }
       cout << (S(n, 0) + 1) % MOD << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(n^{3/4} / \log n)$，$n = 10^{10}$ 时约 $10^8$ 量级的简单运算。
   - **`p[0] = 1` 占位**：$S(n, 0)$ 表示不限最小质因子，`sp1[0] = sp2[0] = 0`。
   - **$p^2$ 不超过 $10^{10}$**：`q * q` 在 `long long` 范围内，但 `q * q % MOD` 再乘一个数之前要先取模。
   - **初值减 1**：幂和公式从 1 开始，1 不是质数。

### 2.4 判素和分解大数：洛谷 P4718

**考法是“数到 $10^{18}$，要判素、要质因子”：直接调用 1.3 的 `isPrime` 和 `factor`。**

[洛谷 P4718 【模板】Pollard-Rho](https://www.luogu.com.cn/problem/P4718)

1. **题面**：$T$ 个数（$T \le 350$，$2 \le n \le 10^{18}$），是素数输出 `Prime`，否则输出它最大的质因子。
   - **样例**：`2`、`13`、`134`、`8897`、`1234567654321`、`1000000000000`，输出 `Prime`、`Prime`、`67`、`41`、`4649`、`5`。
2. **思路**
   - **素数直接输出，合数分解后取最大**。
     - **核对**：$134 = 2 \cdot 67$，$8897 = 7 \cdot 31 \cdot 41$。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int T;
       cin >> T;
       while (T--) {
           int n;
           cin >> n;
           if (isPrime(n)) {
               cout << "Prime\n";
               continue;
           }
           vector<int> ps;
           factor(n, ps);
           cout << *max_element(ps.begin(), ps.end()) << "\n";
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：每个数期望 $O(n^{1/4} \log n)$。
   - **乘法一律 `__int128`**：两个接近 $10^{18}$ 的数相乘，`long long` 放不下。

### 2.5 模素数开平方：洛谷 P5491

**考法是“方程里有 $x^2$，模数是奇素数”：判断有没有解，有解就给出两个。**

[洛谷 P5491 【模板】二次剩余](https://www.luogu.com.cn/problem/P5491)

1. **题面**：$T$ 组（$T \le 10^4$），每组给 $N$、$p$（$p$ 是奇素数，$0 \le N < p \le 10^9 + 9$），解 $x^2 \equiv N \pmod p$。有解按从小到大输出全部解，两解相同只输出一个，无解输出 `Hola!`。
   - **样例**：`5 1000000009` 输出 `383008016 616991993`；`4 1000000009` 输出 `2 1000000007`；`0 19260817` 输出 `0`。
2. **思路**
   - **调用 1.4 的 `sqrtMod`**：得到一个解 $x$，另一个是 $p - x$。
     - **核对样例 2**：$4$ 的两个平方根是 $2$ 和 $-2 \equiv 1000000007$。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int T;
       cin >> T;
       while (T--) {
           int a;
           cin >> a >> P;
           int x = sqrtMod(a);
           if (x < 0) {
               cout << "Hola!\n";
               continue;
           }
           int y = (P - x) % P;
           if (x == y) cout << x << "\n";
           else cout << min(x, y) << " " << max(x, y) << "\n";
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：每组期望 $O(\log p)$。
   - **$N = 0$ 只有一个解**：`sqrtMod` 返回 0，$p - 0$ 模 $p$ 还是 0，只输出一次。

## 3. 计算上的坑

1. **杜教筛**
   - **线性筛的部分要够大**：$N$ 取 $n^{2/3}$ 左右，太小会变慢，太大占内存。
   - **哈希表在多组询问间保留**：同一个 $n$ 的商会反复用到。
2. **取模和溢出**
   - **$n$ 到 $10^{10}$ 时先取模再相乘**：$n(n+1)(2n+1)$ 不取模会溢出。
   - **除以 2、6 用逆元**：模数是素数，提前算好。
3. **min_25**
   - **两类下标别混**：$w \le \sqrt n$ 用 `id1[w]`，$w > \sqrt n$ 用 `id2[n / w]`。
4. **Pollard rho**
   - **只对合数调用 `rho`**：先用 `isPrime` 判掉素数。
   - **随机种子固定也可以**：rho 的随机只影响速度，不影响正确性。

## 练习

每题后面写的是用到哪一节。

**必做**

1. [洛谷 P4213 【模板】杜教筛](https://www.luogu.com.cn/problem/P4213)：2.1。
2. [洛谷 P3768 简单的数学题](https://www.luogu.com.cn/problem/P3768)：2.2。
3. [洛谷 P5325 【模板】Min_25 筛](https://www.luogu.com.cn/problem/P5325)：2.3。
4. [洛谷 P4718 【模板】Pollard-Rho](https://www.luogu.com.cn/problem/P4718)：2.4。
5. [洛谷 P5491 【模板】二次剩余](https://www.luogu.com.cn/problem/P5491)：2.5。

**选做**

6. [51Nod 1237 最大公约数之和 V3](https://vjudge.net/problem/51Nod-1237)：$\sum_{i, j \le n} \gcd(i, j) = \sum_d \varphi(d) \lfloor n/d \rfloor^2$，$n$ 到 $10^{10}$，$\varphi$ 的前缀和用 2.1。
7. [LOJ 6053 简单的函数](https://loj.ac/p/6053)：$f(p^c) = p \oplus c$。奇素数时 $f(p) = p - 1$，$p = 2$ 时是 3，第一步筛出 $\sum p$ 和质数个数，再补上 2 的差。
8. [PTA 天梯赛 L3-030 可怜的简单题](https://pintia.cn/problem-sets/994805046380707840/exam/problems/type/7?problemSetProblemId=1386335159927652366)：期望长度化成 $M(n) - n \sum_{d \ge 2} \frac{\mu(d)}{n - \lfloor n/d \rfloor}$，按块用 $\mu$ 的前缀和。$n$ 到 $10^{11}$，模数到 $10^{12}$，乘法用 `__int128`。

## 和其他文章的连接

- 1.1 的递推是 [C0](/zh/algo/c0-contest-math-overview/) 2.2 交换求和的直接应用，用到的卷积恒等式见 [N3](/zh/algo/n3-mobius-inversion/) 1.2。
- N3 的式子落在 $\mu$、$\varphi$ 或 $f * \mu$ 的前缀和上，$n$ 到 $10^{10}$ 时就用这篇的 1.1 或 1.2 收尾。
- 1.3 的快速幂和 [N2](/zh/algo/n2-congruences-inverses-crt/) 1.1 的一样，只是乘法换成 `__int128`。
- 1.4 的欧拉判别法是 N2 1.3 欧拉定理的推论：$a^{p-1} \equiv 1$，所以 $a^{(p-1)/2}$ 只能是 $\pm 1$。
