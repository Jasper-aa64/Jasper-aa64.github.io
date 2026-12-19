---
title: "N3：莫比乌斯反演与积性函数：做题怎么用"
date: 2026-12-02
slug: "n3-mobius-inversion"
categories: [Number Theory]
tags: [math, number-theory, mobius, dirichlet, sieve, floor-blocks]
description: "做题遇到 gcd、lcm 求和或“gcd 恰好是 d”的计数，直接按四步流水线拆：认题面信号选武器（展开 μ/φ 或放宽后从大到小减）、合并乘积变量 T = dk、预处理卷积前缀和、双根式数论分块。附 6 类高频题型对照与核心模板。"
weight: 21
math: true
toc: true
---

看到 $\gcd$、$\operatorname{lcm}$ 求和，或者“$\gcd$ 恰好是 $d$ 的数对 / 子序列个数”，不要从定义慢慢推，直接按下面四步流水线拆：

1. **认题面信号**：区间数对走「展开 + 分块」，数组子集走「值域统计 + 放宽反演」，按约数反复递推走「积性拆质数幂」。
2. **选武器拆掉 $\gcd$**：能用 $\gcd = \sum \varphi$ 就不用 $\mu$；只要全部 $f(d)$ 就从大到小减，连 $\mu$ 都不用。
3. **合并 $T = dk$**：把两层求和压成单层 $(f * \mu)(T) \lfloor n/T \rfloor \lfloor m/T \rfloor$，多组询问必做。
4. **预处理 + 分块**：$V \le 10^6$ 直接 $O(V \log V)$ 暴力卷出前缀和，$V \le 10^7$ 线性筛，询问 $O(\sqrt n)$ 分块。

同余与逆元见 [N2](/zh/algo/n2-congruences-inverses-crt/)，$n$ 到 $10^{10}$ 的杜教筛见 [N4](/zh/algo/n4-large-n-sieves/)。

## 1. 做题四步流水线 {#pipeline}

### 1.1 看到什么题面，走哪条路

- **区间 $[1, n] \times [1, m]$ 上对 $\gcd(i, j)$ 或 $\operatorname{lcm}(i, j)$ 求和**：展开成 $\mu$ 或 $\varphi$ 的求和，交换顺序，合并 $T = dk$ 后数论分块（见 2.1、2.4、2.5）。
- **给定数组 $a_1 \dots a_n$，数 $\gcd$ 恰好为 $d$ 的子序列或数对**：不要套 $\lfloor n/d \rfloor$。开桶 `w[v]` 统计值域，枚举 $d$ 及其倍数算出 $d$ 的倍数个数 `cnt[d]`（$O(V \log V)$），先算放宽值 $g(d)$ 再反演（见 2.2、2.3）。
- **只需要有序对里的 $i < j$ 一半**：如果 $f(i, j) = f(j, i)$，先算全部有序对，减去对角线 $\sum f(i, i)$ 再除以 2（见 2.3）。
- **函数按约数反复递推 $f_{r+1}(n) = \sum_{d \mid n} f_r(d)$**：每轮就是狄利克雷卷 $\mathbf{1}$，积性不变。只算质数幂上的 $f_r(p^e)$，询问时用 `spf` 分解相乘（见 2.6）。

### 1.2 四条必背换元式（做题直接代）

- **$\gcd(i, j) = k$**：两边除 $k$，变成 $i' \le \lfloor n/k \rfloor, j' \le \lfloor m/k \rfloor$ 且 $\gcd(i', j') = 1$。
- **互质条件**：$[\gcd(i, j) = 1] = \sum_{d \mid i, \, d \mid j} \mu(d)$。
- **$\gcd$ 本身**：$\gcd(i, j) = \sum_{d \mid i, \, d \mid j} \varphi(d)$。直接换 $\varphi$ 比换 $\mu$ 少一层求和，推导更短。
- **乘积的约数个数**：$d(ij) = \sum_{a \mid i} \sum_{b \mid j} [\gcd(a, b) = 1]$（见 2.4）。

### 1.3 两种反演写法怎么选

记 $f(d)$ 为“$\gcd$ **恰好**是 $d$”的答案，$g(d)$ 为“$\gcd$ **是 $d$ 的倍数**”（即每个数都是 $d$ 的倍数，彼此独立）的答案，有 $g(d) = \sum_{d \mid m} f(m)$。

- **只要 $f(1)$（或单个 $f(k)$）**：直接套莫比乌斯反演倍数形式，
  $$f(1) = \sum_{d=1}^{V} \mu(d) \, g(d).$$
- **需要每个 $d = 1 \dots V$ 的 $f(d)$**：**不要用 $\mu$**，直接倒着从大到小减，代码只有 3 行、$O(V \log V)$：
  ```cpp
  for (int d = V; d >= 1; d--) {
      f[d] = g[d];
      for (int m = 2 * d; m <= V; m += d) f[d] -= f[m];
  }
  ```

### 1.4 合并变量 $T = dk$ 与数论分块

遇到 $\sum_{i \le n} \sum_{j \le m} f(\gcd(i, j))$，先枚举 $d = \gcd$，再把 $[\gcd = 1]$ 展开成 $\sum_k \mu(k)$，最后令 $T = dk$ 把两层压成一层：

$$\begin{aligned}
\sum_{i \le n} \sum_{j \le m} f(\gcd(i, j))
&= \sum_{d} f(d) \sum_{k} \mu(k) \left\lfloor \frac{n}{dk} \right\rfloor \left\lfloor \frac{m}{dk} \right\rfloor \\
&= \sum_{T} \left\lfloor \frac{n}{T} \right\rfloor \left\lfloor \frac{m}{T} \right\rfloor (f * \mu)(T).
\end{aligned}$$

- **$(f * \mu)(T)$ 怎么预处理**：
  - $V \le 10^6$ 且不想手推积性公式：直接枚举倍数 $O(V \log V)$ 暴力卷出来。
  - $V \le 10^7$：看 $T = p^e$ 处的取值，放进线性筛 $O(V)$ 算。
- **询问怎么 $O(\sqrt n + \sqrt m)$ 回答**：预处理外层系数的前缀和 `S[T]`，双根式数论分块，右端点取 `min(n / (n / l), m / (m / l))`。

### 1.5 核心基础模板（线性筛 + 暴力卷积 + 双根式分块）

- **复杂度**：线性筛 $O(N)$；暴力卷积 $O(V \log V)$；单次分块询问 $O(\sqrt n + \sqrt m)$。
- **说明**：下面第 2 节所有例题共用这段 `sieve()`，用不到的数组直接删；$N = 10^7$ 时数组用 `int32_t`（每个 40 MB）。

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

// 暴力狄利克雷卷积 h = f * g，O(V log V)
// for (int d = 1; d <= V; d++)
//     for (int k = 1; d * k <= V; k++)
//         h[d * k] += f[d] * g[k];

// 双根式数论分块，O(sqrt(n) + sqrt(m))
// for (int l = 1, r; l <= min(n, m); l = r + 1) {
//     r = min(n / (n / l), m / (m / l));
//     ans += (pre[r] - pre[l - 1]) * (n / l) * (m / l);
// }
```

## 2. 六类高频题型对照 {#patterns}

### 2.1 多组询问 $\gcd(x, y) = d$ 的数对：洛谷 P3455

[洛谷 P3455 ZAP-Queries](https://www.luogu.com.cn/problem/P3455)

1. **题面**：$T \le 5 \times 10^4$ 组询问，每组给 $a, b, d \le 5 \times 10^4$，求 $1 \le x \le a, 1 \le y \le b$ 且 $\gcd(x, y) = d$ 的数对个数。
2. **套法**：两边除 $d$ 令 $a' = \lfloor a/d \rfloor, b' = \lfloor b/d \rfloor$，展开 $[\gcd = 1]$ 得 $\sum_k \mu(k) \lfloor a'/k \rfloor \lfloor b'/k \rfloor$，预处理 $\mu$ 前缀和后双根式分块。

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

3. **复杂度和坑**：预处理 $O(N)$，每组 $O(\sqrt a + \sqrt b)$。若下界不是 1（如 $[a, b] \times [c, d]$，洛谷 P2522），用二维前缀和容斥拆成 4 次查询。

### 2.2 数组子序列 $\gcd = 1$ 计数：CF 803F

[CF 803F Coprime Subsequences](https://codeforces.com/problemset/problem/803/F)

1. **题面**：长为 $n \le 10^5$ 的数组（$a_i \le 10^5$），求 $\gcd = 1$ 的非空子序列个数，模 $10^9 + 7$。
2. **套法**：按值域统计 `c` = 数组里 $d$ 的倍数个数，放宽值 $g(d) = 2^c - 1$，只要 $f(1)$ 直接算 $\sum_d \mu(d)(2^c - 1)$。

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

3. **复杂度和坑**：$O(V \log V)$。$\mu(d) = -1$ 会产生负数，输出前必须 `(ans % MOD + MOD) % MOD`。

### 2.3 数组两两 $\operatorname{lcm}$ 之和：AGC038 C

[AtCoder AGC038 C LCMs](https://atcoder.jp/contests/agc038/tasks/agc038_c)

1. **题面**：长为 $N \le 2 \times 10^5$ 的数组（$A_i \le 10^6$），求 $\sum_{i < j} \operatorname{lcm}(A_i, A_j) \bmod 998244353$。
2. **套法**：
   - 先算全部有序对 $S = \sum_{i, j} \operatorname{lcm}(A_i, A_j)$，最后 $(S - \sum A_i) / 2$。
   - 设 $g(d) = \sum_{d \mid A_i, d \mid A_j} A_i A_j = \left(\sum_{d \mid A_i} A_i\right)^2$。反演后令 $T = dk$ 合并：
     $$S = \sum_{T} g(T) \, c(T), \qquad c(T) = \sum_{d \mid T} \frac{1}{d} \mu\!\left(\frac{T}{d}\right).$$
   - $V = 10^6$ 直接暴力卷出 `c[T]`，再按值域累加 `g(T)`。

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

3. **复杂度和坑**：$O(V \log V)$。`c[T]` 含负项，乘 `s * s` 前先 `+ P` 取模。

### 2.4 乘积约数个数和 $\sum d(ij)$：洛谷 P3327

[洛谷 P3327 约数个数和](https://www.luogu.com.cn/problem/P3327)

1. **题面**：$T \le 5 \times 10^4$ 组询问，求 $\sum_{i=1}^{n}\sum_{j=1}^{m} d(ij)$（$n, m \le 5 \times 10^4$）。
2. **套法**：套 1.2 恒等式 $d(ij) = \sum_{a \mid i}\sum_{b \mid j}[\gcd(a, b) = 1]$，展开 $\mu(k)$ 并交换求和，内层自然变成约数个数前缀和 $D(t) = \sum_{x \le t} d(x)$：
   $$\sum_{i \le n} \sum_{j \le m} d(ij) = \sum_k \mu(k) \, D\!\left(\left\lfloor \frac{n}{k} \right\rfloor\right) D\!\left(\left\lfloor \frac{m}{k} \right\rfloor\right).$$
   预处理 $\mu$ 和 $d$ 的前缀和，双根式分块回答。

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

3. **复杂度和坑**：预处理 $O(N)$，每组 $O(\sqrt n + \sqrt m)$。答案必须开 `long long`。

### 2.5 区间 $\operatorname{lcm}$ 求和 $\sum \operatorname{lcm}(i, j)$：洛谷 P1829

[洛谷 P1829 Crash 的数字表格](https://www.luogu.com.cn/problem/P1829)

1. **题面**：求 $\sum_{i=1}^{n}\sum_{j=1}^{m} \operatorname{lcm}(i, j) \bmod 20101009$（$n, m \le 10^7$）。
2. **套法**：
   - 外层枚举 $d = \gcd(i, j)$，令 $i = di', j = dj'$，化为 $\sum_d d \cdot h(\lfloor n/d \rfloor, \lfloor m/d \rfloor)$，其中 $h(x, y) = \sum_{i \le x, j \le y} [\gcd(i, j) = 1] ij$。
   - 对 $h$ 展开 $\mu(k)$，提取公因子 $k^2$ 得 $h(x, y) = \sum_k \mu(k) k^2 S(\lfloor x/k \rfloor) S(\lfloor y/k \rfloor)$，$S(t) = \frac{t(t+1)}{2}$。
   - 单组询问直接内外两层分块 $O(n^{3/4})$ 就能过；若多组询问，令 $T = dk$ 合并并线性筛 $T \sum_{k \mid T} \mu(k) k$ 可压到单次 $O(\sqrt n)$。

```cpp
const int MD = 20101009;
vector<int> pre;
int S(int t) { return t * (t + 1) / 2 % MD; }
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
    sieve(); // N 改为 10000001，只留 spf 和 mu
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

3. **复杂度和坑**：线性筛 $O(N)$，两层分块 $O(n^{3/4})$；`pre[r] - pre[l - 1]` 可能为负，输出前规范非负。

### 2.6 按约数反复递推 $r$ 轮：CF 757E

[CF 757E Bash Plays with Functions](https://codeforces.com/problemset/problem/757/E)

1. **题面**：$f_0(n)$ 为满足 $pq = n$ 且 $\gcd(p, q) = 1$ 的有序对数，$f_{r+1}(n) = \sum_{uv=n} \frac{f_r(u) + f_r(v)}{2}$。$q \le 10^6$ 次询问 $f_r(n) \bmod (10^9 + 7)$（$r, n \le 10^6$）。
2. **套法**：$f_0(n) = 2^{\omega(n)}$ 是积性的；展开对称项得 $f_{r+1} = f_r * \mathbf{1}$，每轮仍保持积性。质数幂处只与指数 $e$ 有关：$F[0][0] = 1, F[0][e] = 2$，转移 $F[r][e] = F[r][e - 1] + F[r - 1][e]$（$e < 20$）。询问时用 `spf` 分解 $n$ 累乘。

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

3. **复杂度和坑**：预处理 $O(20 R)$，单次询问 $O(\log n)$；表用 `int32_t` 省一半内存。

## 3. 做题高频坑点 {#pitfalls}

- **双根式分块右端点必须取 `min`**：`r = min(n / (n / l), m / (m / l))`，循环上界 `min(n, m)`。
- **带 $\mu$ 的取模一定会有负数**：最终输出前统一 `(ans % M + M) % M`。
- **数组题按值域 $V$ 开桶，别开成数组长度 $n$**：`cnt[d]` 的下标跑到 $\max a_i$。
- **$N = 10^7$ 线性筛控内存**：`spf`、`mu`、`phi` 全开 `int32_t`（每个 40 MB），不用的数组删掉。
