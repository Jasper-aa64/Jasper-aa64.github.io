---
title: "N4：杜教筛与大 n 数论黑箱：做题怎么用"
date: 2026-12-02
slug: "n4-large-n-sieves"
categories: [Number Theory]
tags: [math, number-theory, du-sieve, min25, pollard-rho, miller-rabin, cipolla]
description: "n 超过 1e7 线性筛装不下时的实战选型：杜教筛怎么 3 秒配出辅助函数 g（附 P4213 与 P3768 套法），以及 min_25 筛、Miller-Rabin/Pollard-Rho、Cipolla 的适用信号与黑箱接口。"
weight: 21
math: true
toc: true
---

[N3](/zh/algo/n3-mobius-inversion/) 推到最后都要算积性函数的前缀和（如 $\sum \mu$、$\sum \varphi$、$\sum d^2 \varphi(d)$）。线性筛最多撑到 $10^7$，$n$ 到 $10^9 \sim 10^{11}$ 甚至 $10^{18}$ 时，直接按规模和题面特征选工具：

## 1. 按规模与题面信号选工具 {#dispatch}

- **$n \le 10^7$**：直接线性筛（见 [N3](/zh/algo/n3-mobius-inversion/)），别折腾杜教筛。
- **$n \le 10^{10}$，能配出辅助函数 $g$ 使 $f * g$ 和 $g$ 的前缀和都有 $O(1)$ 公式**：用**杜教筛**，$O(n^{2/3})$（最常考，手写短）。
- **$n \le 10^{10}$，凑不出好卷积，但 $f(p)$ 是低次多项式、$f(p^e)$ 可直接算**：用 **min_25 筛**，$O(n^{3/4}/\log n)$（抄板子当黑箱）。
- **单个 $n \le 10^{18}$ 判素 / 质因数分解**：**Miller-Rabin + Pollard-Rho**，$O(n^{1/4})$（抄板子当黑箱）。
- **解 $x^2 \equiv a \pmod p$（$p$ 为奇素数）**：**Cipolla**，$O(\log p)$（抄板子当黑箱）。

## 2. 杜教筛：做题怎么 3 秒配出辅助函数 $g$ {#du-sieve}

### 2.1 记住一条递推式

要求 $S(n) = \sum_{i=1}^{n} f(i)$，找一个 $g$ 满足 $(f * g)$ 和 $g$ 的前缀和都能 $O(1)$ 算，则：

$$g(1) S(n) = \sum_{i=1}^{n} (f * g)(i) - \sum_{d=2}^{n} g(d) \, S\!\left(\left\lfloor \frac{n}{d} \right\rfloor\right).$$

右边按 $\lfloor n/d \rfloor$ 做数论分块，前 $N \approx n^{2/3}$（通常取 $2 \times 10^6 \sim 5 \times 10^6$）用线性筛预处理查表，大于 $N$ 的结果丢进哈希表记忆化。

### 2.2 常用配对表（直接套）

核心原则：**想办法把卷积 $\sum_{d \mid n} f(d) g(n/d)$ 里讨厌的 $d^k$ 凑成只跟 $n$ 有关的 $n^k$ 提出来**。

- **$f = \mu$**：配 $g = \mathbf{1}$，$\mu * \mathbf{1} = \varepsilon$，前缀和为 $1$：
  $$S_\mu(n) = 1 - \sum_{d=2}^{n} S_\mu\!\left(\left\lfloor \frac{n}{d} \right\rfloor\right).$$
- **$f = \varphi$**：配 $g = \mathbf{1}$，$\varphi * \mathbf{1} = \mathrm{id}$，前缀和为 $\frac{n(n+1)}{2}$：
  $$S_\varphi(n) = \frac{n(n+1)}{2} - \sum_{d=2}^{n} S_\varphi\!\left(\left\lfloor \frac{n}{d} \right\rfloor\right).$$
- **$f = \varphi \cdot \mathrm{id}^k$**（如 $f(d) = d^2 \varphi(d)$）：配 $g = \mathrm{id}^k$，因为 $\sum_{d \mid n} \varphi(d) d^k (n/d)^k = n^k \sum_{d \mid n} \varphi(d) = n^{k+1}$，所以 $f * \mathrm{id}^k = \mathrm{id}^{k+1}$，$g$ 和 $f*g$ 都是自然数幂和公式！
- **$f = \mu \cdot \mathrm{id}^k$**：配 $g = \mathrm{id}^k$，卷完等于 $\varepsilon$（前缀和为 1）。

### 2.3 杜教筛核心模板（$\mu$、$\varphi$）

- **复杂度**：预处理 $O(N)$，查询 $O(n^{2/3})$（$N \approx n^{2/3}$）。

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

### 2.4 实战套法：莫反 + 杜教筛（洛谷 P3768）

[洛谷 P3768 简单的数学题](https://www.luogu.com.cn/problem/P3768)：求 $\sum_{i=1}^{n}\sum_{j=1}^{n} ij \gcd(i, j) \bmod p$（$n \le 10^{10}$，$p$ 为素数）。

- **第 1 步（N3 换 $\varphi$）**：用 $\gcd(i, j) = \sum_{d \mid i, d \mid j} \varphi(d)$ 展开，令 $i = di', j = dj'$ 得
  $$\sum_{d=1}^{n} \varphi(d) \, d^2 \left(\sum_{k=1}^{\lfloor n/d \rfloor} k\right)^2 = \sum_{d=1}^{n} \varphi(d) d^2 \, S_3\!\left(\left\lfloor \frac{n}{d} \right\rfloor\right).$$
- **第 2 步（外层分块 + 杜教筛）**：需要 $f(d) = d^2 \varphi(d)$ 的前缀和。按 2.2 配 $g = \mathrm{id}^2$，得 $f * g = \mathrm{id}^3$，前缀和分别是 $S_2(n) = \frac{n(n+1)(2n+1)}{6}$ 与 $S_3(n) = \left(\frac{n(n+1)}{2}\right)^2$。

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
    return cf[n] = (ans + MD) % MD;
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

## 3. 另外三样大 $n$ 工具怎么认（黑箱速查） {#blackbox}

这三样代码较长，赛场上直接抄板子即可，重点记住**触发条件**：

- **min_25 筛（$O(n^{3/4}/\log n)$）**：$n \le 10^{11}$，求积性函数前缀和但配不出杜教筛卷积；只需把 $f(p)$ 拆成若干 $p^t$ 线性组合，第一步模拟埃筛求所有 $w = \lfloor n/i \rfloor$ 处的 $\sum_{p \le w} p^t$，第二步按最小质因子递归加回合数（典型题：洛谷 P5325，$f(p^k) = p^k(p^k - 1)$）。
- **Miller-Rabin + Pollard-Rho（$O(n^{1/4})$）**：$n \le 10^{18}$ 的大数判素和质因数分解。Miller-Rabin 用 12 个固定底 `{2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, 37}`（或 7 底 `{2, 325, 9375, 28178, 450775, 9780504, 1795265022}`）对 64 位整数确定性判素；内部乘法必须用 `__int128`。
- **Cipolla（$O(\log p)$）**：解 $x^2 \equiv a \pmod p$（奇素数 $p$）。先用欧拉准则 $a^{(p-1)/2} \equiv 1 \pmod p$ 判有解，随机找 $t$ 使 $w = t^2 - a$ 非二次剩余，在扩域 $\mathbb{F}_p[\sqrt w]$ 上算 $(t + \sqrt w)^{(p+1)/2}$ 即可；两个解互为相反数 $x$ 与 $p - x$。

## 4. 做题高频坑点 {#pitfalls}

- **杜教筛小值必须查预处理表**：只靠 `unordered_map` 不预处理前 $n^{2/3}$ 项，复杂度会退化且 TLE。
- **取模前防溢出**：$n \le 10^{10}$ 时 `n * (n + 1)` 直接爆 `long long`，进 `s2`/`s3` 必须先 `n %= MD`；`inv2`、`inv6` 在 `main` 里预计算，别在递归里重复求逆元。
- **循环上界溢出**：无符号或 `int` 下 `l <= n` 在 `r = n` 时 `r + 1` 可能溢出，统一用 `#define int long long` 且确认 $n < 4 \times 10^{18}$。
