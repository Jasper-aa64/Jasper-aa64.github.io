---
title: "N2：同余、逆元与 CRT：做题怎么用"
date: 2026-12-02
slug: "n2-congruences-inverses-crt"
categories: [Number Theory]
tags: [math, number-theory, exgcd, inverse, crt, euler]
description: "做题遇到模意义除法、线性同余方程、多条件合并、超大指数与指数塔、阶乘质因子次数，直接按题面信号选工具：exgcd、逆元三种求法、exCRT 合并、抬高模扩展欧拉降幂、勒让德公式。"
weight: 21
math: true
toc: true
---

数论基础题很少直接让你背定理，常见的是把题面转化成下面五种算式之一。遇到对应信号，直接拿对应的工具和写法。

## 1. 看到什么题面，用哪把工具 {#dispatch}

1. **步长移动、周期相遇、解 $ax + by = c$ 或 $ax \equiv c \pmod m$**
   - **先判无解**：记 $g = \gcd(a, b)$，有整数解当且仅当 $g \mid c$（多个变量同样看 $\gcd(a_1, \dots, a_n) \mid c$）。
   - **求最小非负整数解**：用 `exgcd` 求 $ax_0 + by_0 = g$，令 $t = b / g$，最小非负解是 `((x0 * (c / g)) % t + t) % t`。
   - **只许非负整数解的顺手结论**：若 $\gcd(a, b) = 1$，$ax + by$ 凑不出的最大整数是 $ab - a - b$。

2. **模 $m$ 下的除法（求逆元）**
   - **$m$ 是素数，单次求**：费马小定理 `qp(a, m - 2, m)`，$O(\log m)$。
   - **$m$ 是合数，且 $\gcd(a, m) = 1$**：`exgcd` 求 `inv(a, m)`，$O(\log m)$。
   - **$m$ 是素数，要 $1 \dots n$ 全表**：线性递推 `inv[1] = 1; inv[i] = (m - m / i) * inv[m % i] % m;`，$O(n)$。
   - **$\gcd(a, m) > 1$（逆元不存在）**：不能硬除，先把公因子约掉再取模，或改用只含加乘的做法（如拆素数幂 + CRT）。

3. **多条余数条件 $x \equiv r_i \pmod{m_i}$，或合数模数拆解**
   - **直接统一写 `exCRT`**：不需要区分模数互不互质，从 $x \equiv 0 \pmod 1$ 起两两合并。
   - **合并两式 $x \equiv r \pmod m$ 与 $x \equiv b \pmod a$**：记 $g = \gcd(m, a)$，若 $g \nmid (b - r)$ 直接无解；否则解 $mt \equiv b - r \pmod a$，合并为模 $\operatorname{lcm}(m, a)$。
   - **合数模数拆解**：题目模数 $M$ 不是素数（如 $2023 = 7 \cdot 17^2$），可以拆成各 $p_i^{e_i}$ 分别算，最后用 `exCRT` 合回来。

4. **指数大到存不下，或指数塔 $a_1^{a_2^{\cdots}} \bmod m$**
   - **扩展欧拉降幂（不要求底数与模数互质）**：
     $$a^b \equiv \begin{cases} a^b, & b < \varphi(m), \\ a^{b \bmod \varphi(m) + \varphi(m)}, & b \ge \varphi(m). \end{cases} \pmod m$$
   - **指数以字符串给出**：边读边对 $\varphi(m)$ 取模，一旦中间值 $\ge \varphi(m)$ 就标记 `big = true`，读完后若 `big` 则 `+ phi(m)`。
   - **指数塔 $a_l^{a_{l+1}^{\cdots^{a_r}}} \bmod m$**：模数按 $m \to \varphi(m) \to \varphi(\varphi(m)) \to \cdots \to 1$ 递归，**每两层至少减半，最多 $O(\log m)$ 层**。每层快速幂统一用**抬高模**：
     $$\operatorname{Mod}(x, m) = \begin{cases} x, & x < m, \\ x \bmod m + m, & x \ge m. \end{cases}$$
     返回值自带“是否达到模数”的标记，直接传给上一层当指数。

5. **$n!$ 或 $\binom{n}{m}$ 里质因子 $p$ 的次数、以及区间 $\gcd$ 修改**
   - **勒让德公式**：$\nu_p(n!) = \sum_{k \ge 1} \lfloor n / p^k \rfloor$，代码 `for (int t = n; t; t /= p) e += t / p;`，$O(\log_p n)$。判断 $p^k \mid \binom{n}{m}$ 只需算 $\nu_p(n!) - \nu_p(m!) - \nu_p((n-m)!)$。
   - **区间加 + 查询区间 $\gcd$**：利用 $\gcd(a_l, \dots, a_r) = \gcd(a_l, |a_{l+1} - a_l|, \dots, |a_r - a_{r-1}|)$，区间加变成差分数组单点改两处，线段树维护差分 $\gcd$ + 树状数组查 $a_l$。

## 2. 核心模板 {#template}

- **复杂度**：`qp` / `exgcd` / `inv` 均为 $O(\log m)$；`exCRT` 合并 $n$ 条方程 $O(n \log m)$；单个 $\varphi(m)$ 试除 $O(\sqrt m)$。
- **防溢出**：`qp` 和 `exCRT` 乘法均用 `__int128`，模数到 $10^{18}$ 也不溢出。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

int qp(int a, int e, int m) {
    int r = 1 % m;
    a %= m;
    while (e) {
        if (e & 1) r = (__int128)r * a % m;
        a = (__int128)a * a % m;
        e >>= 1;
    }
    return r;
}

int exgcd(int a, int b, int &x, int &y) {
    if (b == 0) {
        x = 1;
        y = 0;
        return a;
    }
    int x1, y1;
    int g = exgcd(b, a % b, x1, y1);
    x = y1;
    y = x1 - a / b * y1;
    return g;
}

int inv(int a, int m) {
    int x, y;
    exgcd(a, m, x, y);
    return (x % m + m) % m;
}

// 合并 x ≡ r (mod m) 与 x ≡ b (mod a)，无解返回 false
bool mergeCRT(int &r, int &m, int b, int a) {
    int x, y;
    int g = exgcd(m, a, x, y);
    if ((b - r) % g != 0) return false;
    int md = a / g;
    int t = (__int128)((x % md + md) % md) * (((b - r) / g % md + md) % md) % md;
    int l = m / g * a;
    r = ((r + (__int128)m * t) % l + l) % l;
    m = l;
    return true;
}

int getPhi(int m) {
    int ph = m;
    for (int p = 2; p * p <= m; p++) {
        if (m % p == 0) {
            ph = ph / p * (p - 1);
            while (m % p == 0) m /= p;
        }
    }
    if (m > 1) ph = ph / m * (m - 1);
    return ph;
}
```

## 3. 四类实战例题对照 {#examples}

### 3.1 合并同余方程组：洛谷 P4777

[洛谷 P4777 EXCRT](https://www.luogu.com.cn/problem/P4777)：给 $n \le 10^5$ 组 $x \equiv b_i \pmod{a_i}$（$\operatorname{lcm} \le 10^{18}$），求最小非负整数解。直接循环调 `mergeCRT(r, m, b, a)`，初始 `r = 0, m = 1`，最后输出 `r`。

### 3.2 超大指数降幂：洛谷 P5091

[洛谷 P5091 扩展欧拉定理](https://www.luogu.com.cn/problem/P5091)：求 $a^b \bmod m$（$b \le 10^{20000000}$）。

```cpp
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    int a, m;
    string s;
    cin >> a >> m >> s;
    int ph = getPhi(m), b = 0;
    bool big = false;
    for (char c : s) {
        b = b * 10 + (c - '0');
        if (b >= ph) {
            big = true;
            b %= ph;
        }
    }
    if (big) b += ph;
    cout << qp(a, b, m) << "\n";
}
```

### 3.3 区间加的指数塔：洛谷 P3934

[洛谷 P3934 炸脖龙 I](https://www.luogu.com.cn/problem/P3934)：支持区间加 $x$、查询 $a_l^{a_{l+1}^{\cdots^{a_r}}} \bmod p$（$p \le 2 \times 10^7$）。树状数组维护差分查单点 $a_i$，线性筛预处理 $\varphi$ 到 $2 \times 10^7$，询问时抬高模递归：

```cpp
int Mod(int x, int m) {
    if (x >= m) return x % m + m;
    return x;
}
int power(int a, int e, int m) {
    int r = 1;
    a = Mod(a, m);
    while (e) {
        if (e & 1) r = Mod(r * a, m);
        a = Mod(a * a, m);
        e >>= 1;
    }
    return r;
}
int dfs(int i, int r, int m) {
    int v = ask(i);
    if (i == r || m == 1) return Mod(v, m);
    return power(v, dfs(i + 1, r, phi[m]), m);
}
// 答案是 dfs(l, r, p) % p
```

### 3.4 阶乘质因数分解：洛谷 P2043

[洛谷 P2043 质因子分解](https://www.luogu.com.cn/problem/P2043)：求 $n!$ 的质因数分解。筛出 $n$ 以内所有质数 $p$，每个 $p$ 的指数就是 `for (int t = n; t; t /= p) e += t / p;`，总复杂度 $O(n)$。

## 4. 做题高频坑点 {#pitfalls}

- **`qp` 初值必须写 `1 % m`**：$m = 1$ 时写成 `r = 1` 会错输出 1。
- **`exCRT` 中间乘法必用 `__int128`**：$m \cdot t$ 在 $m \le 10^{18}$ 下一定爆 `long long`，且 `lcm` 必须先除后乘 `m / g * a`。
- **扩展欧拉降幂：$b < \varphi(m)$ 时绝不能加 $\varphi(m)$**：例如 $2^1 \bmod 4 = 2$，错加 $\varphi(4) = 2$ 会算成 $2^3 \equiv 0$。
- **指数塔每层都要用抬高模 `Mod`**：不能只把顶层模 $\varphi$，否则真实指数 $< \varphi$ 时会算错；递归终止条件是 `i == r || m == 1`。
