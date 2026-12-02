---
title: "N2：同余、逆元与中国剩余定理"
date: 2026-12-02
slug: "n2-congruences-inverses-crt"
categories: [Number Theory]
tags: [math, number-theory, exgcd, inverse, crt, euler]
description: "模运算里的除法、解方程、降指数都靠这一篇的工具：扩展欧几里得解 ax + by = c，逆元把除法换成乘法（素数模用费马小定理，否则用 exgcd），欧拉定理和扩展欧拉定理把很大的指数降下来，CRT 和 exCRT 把几个同余式合成一个，勒让德公式数 n! 里有几个 p。例题：洛谷 P1082 同余方程、P4777 exCRT、P5091 扩展欧拉定理、P3934 区间加的指数塔、P2043 阶乘分解。"
weight: 21
math: true
toc: true
---
模运算里有三件事要靠专门的工具：

- **除法**：模 $m$ 下不能直接除，要乘逆元。模数是素数时用费马小定理，不是素数时用扩展欧几里得。
- **解方程**：$ax + by = c$、$ax \equiv c \pmod m$ 用扩展欧几里得，几个同余式合并用中国剩余定理。
- **降指数**：指数大到存不下时，用扩展欧拉定理把指数对 $\varphi(m)$ 取模。

[N1](/zh/algo/n1-number-theory-facts/) 讲的是“某个量其实很小”的结论，这篇是写代码时天天要用的几样工具。积性函数和莫比乌斯反演见 [N3](/zh/algo/n3-mobius-inversion/)。

## 1. 工具：怎么算

### 1.1 gcd、lcm 和扩展欧几里得

**$\gcd(a, b) = \gcd(b, a \bmod b)$。扩展欧几里得在算 gcd 的同时，给出 $ax + by = \gcd(a, b)$ 的一组解。**

1. **gcd 和 lcm 的几条性质**
   - **减去倍数不改变 gcd**：$\gcd(a, b) = \gcd(a, b - ka)$。区间 gcd 因此可以换成相邻差的 gcd：$\gcd(a_l, \dots, a_r) = \gcd(a_l, |a_{l+1} - a_l|, \dots, |a_r - a_{r-1}|)$，区间加之后差分只改两个位置。
   - **公约数整除 gcd**：$d \mid a$ 且 $d \mid b$，当且仅当 $d \mid \gcd(a, b)$。莫比乌斯反演换掉 $[d \mid \gcd(i, j)]$ 时用的就是它（N3 1.5）。
   - **lcm 先除后乘**：$\operatorname{lcm}(a, b) = a / \gcd(a, b) \cdot b$，先乘会溢出。
   - **$1$ 到 $n$ 的 lcm**：每个质数取不超过 $n$ 的最高次幂，$\operatorname{lcm}(1, \dots, n) = \prod_{p \le n} p^{\lfloor \log_p n \rfloor}$。
     - **核对 $n = 6$**：$2^2 \cdot 3 \cdot 5 = 60$。
2. **裴蜀定理：$ax + by = c$ 有整数解，当且仅当 $\gcd(a, b) \mid c$**
   - **为什么**：$ax + by$ 能取到的值恰好是 $\gcd(a, b)$ 的全部倍数，最小的正值就是 $\gcd(a, b)$。
   - **多个变量**：$\sum a_i x_i = c$ 有整数解，当且仅当 $\gcd(a_1, \dots, a_n) \mid c$。
   - **只许用非负整数时**：$a$、$b$ 互质，$ax + by$ 凑不出的最大数是 $ab - a - b$。
     - **核对 $a = 3$、$b = 5$**：7 凑不出，8、9、10 分别是 $3 + 5$、$3 \cdot 3$、$5 \cdot 2$，之后每个数加 3 都能凑出。$ab - a - b = 7$。
3. **扩展欧几里得的递推**
   - **从下一层的解推回来**：设已经有 $b x' + (a \bmod b) y' = g$。把 $a \bmod b = a - \lfloor a/b \rfloor b$ 代进去，整理成 $a y' + b (x' - \lfloor a/b \rfloor y') = g$，所以 $x = y'$、$y = x' - \lfloor a/b \rfloor y'$。
   - **通解**：$(x_0, y_0)$ 是一组解时，全部解是 $x = x_0 + k \frac{b}{g}$、$y = y_0 - k \frac{a}{g}$。最小的非负 $x$ 是 $x_0$ 模 $b/g$ 规范到 $[0, b/g)$。
   - **解 $ax + by = c$**：先解 $ax + by = g$，再把 $x$、$y$ 都乘 $c / g$。
   - **复杂度**：$O(\log \min(a, b))$，和求 gcd 一样。
   - **模板**：下面的例题都接在这段后面。`qp` 里的乘法用 `__int128`，模数到 $10^{18}$ 也不溢出。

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
   ```

   - **`inv` 要求 $\gcd(a, m) = 1$**：不互质时逆元不存在，返回的数没有意义。
   - **`r = 1 % m`**：$m = 1$ 时任何数模 1 都是 0，写成 `r = 1` 会输出 1。

### 1.2 逆元：模意义下的除法

**$a$ 模 $m$ 的逆元是满足 $ax \equiv 1 \pmod m$ 的 $x$，存在当且仅当 $\gcd(a, m) = 1$。**

1. **三种求法，看模数选**
   - **模数是素数 $p$：费马小定理**。$a^{p-1} \equiv 1$，所以 $a^{-1} \equiv a^{p-2}$，就是 `qp(a, p - 2, p)`，$O(\log p)$。
   - **模数任意、和 $a$ 互质：扩展欧几里得**。$ax + my = 1$ 里的 $x$ 就是逆元，就是 `inv(a, m)`，$O(\log m)$。
   - **模数是素数、要 $1$ 到 $n$ 全部的逆元：线性递推**。$\mathrm{inv}[1] = 1$，$\mathrm{inv}[i] = (p - \lfloor p/i \rfloor) \cdot \mathrm{inv}[p \bmod i] \bmod p$，$O(n)$。
     - **为什么**：$p = \lfloor p/i \rfloor \cdot i + (p \bmod i)$，模 $p$ 得 $0 \equiv \lfloor p/i \rfloor \cdot i + (p \bmod i)$，两边乘 $i^{-1} (p \bmod i)^{-1}$ 就是上式。
     - **核对 $p = 7$、$i = 3$**：$(7 - 2) \cdot \mathrm{inv}[1] = 5$，$3 \cdot 5 = 15 \equiv 1$。
   - **只要阶乘的逆元**：先求 $(n!)^{-1}$，再倒着乘回去，见 [K1](/zh/algo/k1-binomial-coefficients/) 1.2。
2. **逆元不存在时不能硬除**
   - **例子**：模 4 下 2 没有逆元，$2x \equiv 1 \pmod 4$ 无解。
   - **办法**：先把公因子约掉再取模，或者换成只用加法和乘法的算法，比如模数不是素数时算组合数（K1 1.2 第 3 点）。

### 1.3 欧拉函数和欧拉定理

**$\varphi(n)$ 是 $1$ 到 $n$ 里和 $n$ 互质的数的个数。$\gcd(a, m) = 1$ 时 $a^{\varphi(m)} \equiv 1 \pmod m$。**

1. **$\varphi$ 怎么算**
   - **公式**：$\varphi(n) = n \prod_{p \mid n} (1 - \frac{1}{p})$。每个质因子 $p$ 独立地去掉 $\frac{1}{p}$ 的数。
     - **核对 $n = 12$**：$12 \cdot \frac12 \cdot \frac23 = 4$，就是 1、5、7、11。
   - **单个 $\varphi(n)$**：试除分解，$O(\sqrt n)$。遇到质因子 $p$ 时先除后乘，`ans = ans / p * (p - 1)`。2.3 的代码里有。
   - **$1$ 到 $N$ 全部的 $\varphi$**：线性筛 $O(N)$，见 [N3](/zh/algo/n3-mobius-inversion/) 1.1。
   - **$\sum_{d \mid n} \varphi(d) = n$**：把 $1$ 到 $n$ 按 $\gcd(i, n) = d$ 分组，每组有 $\varphi(n/d)$ 个数，各组加起来是 $n$。N3 用它把 $\gcd$ 展开成求和。
     - **核对 $n = 6$**：$\varphi(1) + \varphi(2) + \varphi(3) + \varphi(6) = 1 + 1 + 2 + 2 = 6$。
2. **欧拉定理和费马小定理**
   - **欧拉定理**：$\gcd(a, m) = 1$ 时 $a^{\varphi(m)} \equiv 1 \pmod m$。和 $m$ 互质的 $\varphi(m)$ 个余数都乘上 $a$，得到的还是这一组余数，只是换了顺序。两边连乘，约掉这些余数的乘积，就剩 $a^{\varphi(m)} \equiv 1$。
   - **费马小定理**：$m$ 是素数 $p$ 时 $\varphi(p) = p - 1$，就是 $a^{p-1} \equiv 1$。
   - **和阶的关系**：$a$ 的阶整除 $\varphi(m)$，见 [N1](/zh/algo/n1-number-theory-facts/) 1.6。
3. **扩展欧拉定理：指数大到存不下时怎么降**

   $$a^b \equiv \begin{cases} a^{b \bmod \varphi(m)}, & \gcd(a, m) = 1, \\ a^b, & b < \varphi(m), \\ a^{b \bmod \varphi(m) + \varphi(m)}, & b \ge \varphi(m). \end{cases} \pmod m$$

   - **第三行不要求互质**：最常用的是第二、三行，按 $b$ 是否达到 $\varphi(m)$ 分。
   - **$b < \varphi(m)$ 时不能加 $\varphi(m)$**：底数和模数不互质时，加了会错。
     - **核对 $a = 2$、$m = 4$、$b = 1$**：$\varphi(4) = 2$，$b < 2$，答案是 $2^1 = 2$。错加 $\varphi$ 会算成 $2^{3} = 8 \equiv 0$。
4. **指数塔：模数一层层换成 $\varphi$**
   - **递归**：$a_1^{a_2^{a_3^{\cdots}}} \bmod m$，最外层模 $m$，它的指数只需要模 $\varphi(m)$ 的值，再下一层模 $\varphi(\varphi(m))$，依此类推。
   - **只用算 $O(\log m)$ 层**：$m$ 是偶数时 $\varphi(m) \le m/2$，$m > 2$ 时 $\varphi(m)$ 是偶数，所以每两步至少减半，$O(\log m)$ 步就到 1。到 1 以后，再往上的层都不影响答案。
   - **怎么知道真实指数有没有达到 $\varphi$：抬高模**。每层返回的不只是余数，而是

     $$\operatorname{Mod}(x, m) = \begin{cases} x, & x < m, \\ x \bmod m + m, & x \ge m. \end{cases}$$

     快速幂里每次乘完都用它。返回值 $\ge m$ 就说明真实值 $\ge m$，上一层可以直接把它当作 $b \bmod \varphi + \varphi$ 用。
   - **从顶到底只模 $\varphi$、不抬高，一般是错的**：比如 $2^{3^{4^{\cdots^{2023}}}} \bmod 2023$，只模 $\varphi$ 碰巧对，是因为塔里恰好有一层底数是 $\varphi(2023) = 1632$，模 1632 直接变成 0。换一座塔就不成立。

### 1.4 同余方程组：CRT 和 exCRT

**几个同余式 $x \equiv r_i \pmod{m_i}$ 合并成一个 $x \equiv r \pmod{\operatorname{lcm}(m_i)}$。模数两两互质时有现成公式（CRT），不互质时两个两个合并（exCRT）。**

1. **两个式子怎么合并（exCRT）**
   - **代入**：$x \equiv r_1 \pmod{m_1}$ 写成 $x = r_1 + m_1 t$，代入第二个式子，得到 $m_1 t \equiv r_2 - r_1 \pmod{m_2}$。
   - **有解的条件**：记 $g = \gcd(m_1, m_2)$，有解当且仅当 $g \mid (r_2 - r_1)$（裴蜀定理）。
   - **解出 $t$**：exgcd 求出 $m_1 x + m_2 y = g$，$t_0 = x \cdot \frac{r_2 - r_1}{g} \bmod \frac{m_2}{g}$。
   - **合并结果**：$x \equiv r_1 + m_1 t_0 \pmod{\operatorname{lcm}(m_1, m_2)}$。
     - **核对 $x \equiv 2 \pmod 4$、$x \equiv 4 \pmod 6$**：$g = 2$，$4x + 6y = 2$ 的一组解是 $x = -1$，$t_0 = -1 \cdot 1 \bmod 3 = 2$，合并成 $x \equiv 2 + 4 \cdot 2 = 10 \pmod{12}$。10 模 4 余 2、模 6 余 4。
   - **$n$ 个式子**：从 $x \equiv 0 \pmod 1$ 开始依次合并，$O(n \log m)$。
2. **CRT：模数两两互质时的公式**
   - **公式**：$M = \prod m_i$，$M_i = M / m_i$，$x = \sum_i r_i M_i (M_i^{-1} \bmod m_i) \bmod M$。第 $i$ 项模 $m_i$ 余 $r_i$，模其他 $m_j$ 余 0。
     - **核对 $x \equiv 2 \pmod 3$、$x \equiv 3 \pmod 5$**：$M = 15$，两项是 $2 \cdot 5 \cdot 2 = 20$ 和 $3 \cdot 3 \cdot 2 = 18$，和 38 模 15 得 8。8 模 3 余 2、模 5 余 3。
   - **什么时候用 CRT 而不是 exCRT**：模数是合数时，拆成几个素数幂分别算，再用 CRT 合起来。比如模 $2023 = 7 \cdot 17^2$，或者扩展 Lucas。只是解方程组时，直接用 exCRT 就够了。

### 1.5 勒让德公式：$n!$ 里有几个 $p$

**$\nu_p(n!) = \sum_{k \ge 1} \lfloor n / p^k \rfloor = \frac{n - S_p(n)}{p - 1}$，$S_p(n)$ 是 $n$ 在 $p$ 进制下的数位和。**

- **为什么**：$1$ 到 $n$ 里，$p$ 的倍数各贡献一个 $p$，$p^2$ 的倍数再多贡献一个，依此类推。
  - **核对 $n = 10$、$p = 2$**：$5 + 2 + 1 = 8$。$10 = 1010_2$，数位和 2，$(10 - 2) / 1 = 8$。
- **代码**：`for (int t = n; t; t /= p) e += t / p;`，$O(\log_p n)$。
- **用途**：$n!$ 末尾 0 的个数是 $\nu_5(n!)$。$\binom{n}{m}$ 里 $p$ 的次数是 $\nu_p(n!) - \nu_p(m!) - \nu_p((n-m)!)$，可以判断组合数能不能被 $p$ 整除。

## 2. 用途：几种题

### 2.1 解线性同余方程：洛谷 P1082

**考法是 $ax \equiv c \pmod m$：写成 $ax + my = c$，用 exgcd 解，再把解规范到题目要的范围。**

[洛谷 P1082 同余方程](https://www.luogu.com.cn/problem/P1082)

1. **题面**：求 $ax \equiv 1 \pmod b$ 的最小正整数解（$2 \le a, b \le 2 \times 10^9$，保证有解）。
   - **样例**：输入 `3 10` 输出 `7`。
2. **思路**
   - **就是求逆元**：保证有解说明 $\gcd(a, b) = 1$，答案是 `inv(a, b)`。$b \ge 2$ 时逆元不会是 0，规范到 $[0, b)$ 后就是最小正整数解。
     - **核对样例**：$3 \cdot 7 = 21 \equiv 1 \pmod{10}$。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int a, b;
       cin >> a >> b;
       cout << inv(a, b) << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(\log b)$。
   - **一般的 $ax \equiv c \pmod m$**：$g = \gcd(a, m)$ 不整除 $c$ 时无解。否则 $x \equiv x_0 \cdot \frac{c}{g} \pmod{\frac{m}{g}}$，模 $m$ 下有 $g$ 个解。
   - **$a$、$b$ 到 $2 \times 10^9$**：超过 `int`，模板里的 `#define int long long` 已经处理。

### 2.2 合并同余方程组：洛谷 P4777

**考法是“几个条件各给一个余数”：逐个合并成一个同余式，模数不互质也能做。**

[洛谷 P4777 【模板】扩展中国剩余定理（EXCRT）](https://www.luogu.com.cn/problem/P4777)

1. **题面**：给 $n$ 组 $a_i, b_i$，求 $x \equiv b_i \pmod{a_i}$ 全部成立的最小非负整数解（$n \le 10^5$，$1 \le a_i \le 10^{12}$，$0 \le b_i \le 10^{12}$，所有 $a_i$ 的 lcm 不超过 $10^{18}$，保证有解）。
   - **样例**：输入 `3` / `11 6` / `25 9` / `33 17`，输出 `809`。
2. **思路**
   - **按 1.4 第 1 点逐个合并**：当前结果是 $x \equiv r \pmod m$，和 $x \equiv b \pmod a$ 合并。
     - **核对样例**：809 模 11 余 6，模 25 余 9，模 33 余 17。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n;
       cin >> n;
       int r = 0, m = 1;
       for (int i = 0; i < n; i++) {
           int a, b;
           cin >> a >> b;
           int x, y;
           int g = exgcd(m, a, x, y);
           int md = a / g;
           int t = (__int128)((x % md + md) % md) * (((b - r) / g % md + md) % md) % md;
           int l = m / g * a;
           r = ((r + (__int128)m * t) % l + l) % l;
           m = l;
       }
       cout << r << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(n \log a)$。
   - **乘法用 `__int128`**：$m$ 到 $10^{18}$，$m \cdot t$ 会超过 `long long`。
   - **一般要判无解**：$(b - r)$ 不能被 $g$ 整除时无解。这题保证有解，所以没判。

### 2.3 指数存不下：洛谷 P5091

**考法是“指数以字符串给出”：边读边对 $\varphi(m)$ 取模，同时记下真实指数有没有达到 $\varphi(m)$。**

[洛谷 P5091 【模板】扩展欧拉定理](https://www.luogu.com.cn/problem/P5091)

1. **题面**：求 $a^b \bmod m$（$1 \le a \le 10^9$，$1 \le m \le 10^8$，$1 \le b \le 10^{20000000}$）。
   - **样例**：输入 `2 7 4` 输出 `2`；输入 `998244353 12345 98765472103312450233333333333` 输出 `5333`。
2. **思路**
   - **先求 $\varphi(m)$**：试除分解 $m$，$O(\sqrt m)$。
   - **再按 1.3 第 3 点降指数**：读入时一位一位算 $b \bmod \varphi(m)$，一旦中间值达到 $\varphi(m)$ 就记下 `big`。最后 `big` 为真时指数加上 $\varphi(m)$。
     - **核对样例 1**：$\varphi(7) = 6$，$b = 4 < 6$，$2^4 = 16 \equiv 2 \pmod 7$。

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int a, m;
       string s;
       cin >> a >> m >> s;
       int ph = m, t = m;
       for (int p = 2; p * p <= t; p++) {
           if (t % p == 0) {
               ph = ph / p * (p - 1);
               while (t % p == 0) t /= p;
           }
       }
       if (t > 1) ph = ph / t * (t - 1);
       int b = 0;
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

3. **复杂度和坑**
   - **复杂度**：分解 $O(\sqrt m)$，读指数 $O(|b|)$。
   - **`big` 要在取模之前判断**：取完模的 $b$ 一定小于 $\varphi(m)$，看不出真实指数大不大。

### 2.4 区间加的指数塔：洛谷 P3934

**考法是“查询一段数叠成的指数塔，模数每次不同”：按 $\varphi$ 链递归，每层用抬高模，层数只有 $O(\log p)$，和区间长度无关。**

[洛谷 P3934 [Ynoi Easy Round 2016] 炸脖龙 I](https://www.luogu.com.cn/problem/P3934)（牛客 NC17190 是同一题）

1. **题面**：长为 $n$ 的序列，$m$ 次操作，`1 l r x` 是区间 $[l, r]$ 加 $x$，`2 l r p` 是查询 $a_l^{a_{l+1}^{\cdots^{a_r}}} \bmod p$（$n, m \le 5 \times 10^5$，$a_i \in [1, 2 \times 10^9]$，$x \le 2 \times 10^9$，$p \le 2 \times 10^7$）。
   - **样例**：序列 `1 2 3 4 5 6`，操作 `2 1 2 10000007`、`2 2 3 5`、`1 1 4 1`、`2 2 4 10`，输出 `1`、`3`、`1`。
2. **思路**
   - **区间加、单点查：树状数组存差分**。`ask(i)` 直接得到当前的 $a_i$。
   - **查询：按 1.3 第 4 点递归**。`dfs(i, r, m)` 返回 $a_i^{a_{i+1}^{\cdots}}$ 的抬高模值，到 $i = r$ 或 $m = 1$ 停下。
   - **$\varphi$ 预处理到 $2 \times 10^7$**：线性筛，原理见 N3 1.1。
     - **核对第 3 个询问**：加完以后 $a_2, a_3, a_4 = 3, 4, 5$。$4^5 = 1024$ 是 4 的倍数，$3^4 \equiv 1 \pmod{10}$，所以 $3^{1024} \equiv 1$。

   ```cpp
   const int MX = 20000001;
   int32_t phi[MX];
   bool vis[MX];
   vector<int32_t> pr;
   int n, bit[500005];
   void add(int i, int v) {
       for (; i <= n; i += i & -i) bit[i] += v;
   }
   int ask(int i) {
       int s = 0;
       for (; i; i -= i & -i) s += bit[i];
       return s;
   }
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
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       phi[1] = 1;
       for (int i = 2; i < MX; i++) {
           if (!vis[i]) {
               pr.push_back(i);
               phi[i] = i - 1;
           }
           for (int p : pr) {
               if (i * p >= MX) break;
               vis[i * p] = true;
               if (i % p == 0) {
                   phi[i * p] = phi[i] * p;
                   break;
               }
               phi[i * p] = phi[i] * (p - 1);
           }
       }
       int m;
       cin >> n >> m;
       for (int i = 1; i <= n; i++) {
           int a;
           cin >> a;
           add(i, a);
           add(i + 1, -a);
       }
       while (m--) {
           int op, l, r, x;
           cin >> op >> l >> r >> x;
           if (op == 1) {
               add(l, x);
               add(r + 1, -x);
           } else {
               cout << dfs(l, r, x) % x << "\n";
           }
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：预处理 $O(p)$。每次查询走 $O(\log p)$ 层，每层一次快速幂和一次树状数组查询，$O(\log p \cdot (\log a + \log n))$。
   - **输出前再模一次 $p$**：抬高模的返回值可能在 $[p, 2p)$。
   - **`phi` 用 32 位**：$2 \times 10^7$ 个 `long long` 要 160 MB。
   - **抬高模下的乘法不溢出**：两个因子都小于 $2p \le 4 \times 10^7$，乘积小于 $1.6 \times 10^{15}$。

### 2.5 阶乘分解：洛谷 P2043

**考法是“$n!$、组合数里某个质数有几个”：对每个质数用勒让德公式，不用真的把 $n!$ 算出来。**

[洛谷 P2043 质因子分解](https://www.luogu.com.cn/problem/P2043)

1. **题面**：对 $N!$ 做质因子分解（$N \le 10000$），每行输出 `p a`，按 $p$ 从小到大。
   - **样例**：输入 `10`，输出 `2 8`、`3 4`、`5 2`、`7 1`。
2. **思路**
   - **对每个质数 $p \le N$ 用 1.5 的公式**：次数是 $\sum_k \lfloor N/p^k \rfloor$。
     - **核对样例**：$p = 3$ 时 $3 + 1 = 4$，$p = 5$ 时 $2$。

   ```cpp
   signed main() {
       int n;
       cin >> n;
       for (int p = 2; p <= n; p++) {
           bool prime = true;
           for (int d = 2; d * d <= p; d++) {
               if (p % d == 0) prime = false;
           }
           if (!prime) continue;
           int e = 0;
           for (int t = n; t; t /= p) e += t / p;
           cout << p << " " << e << "\n";
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：试除判素数 $O(N \sqrt N)$，$N = 10^4$ 时约 $10^6$。$N$ 到 $10^7$ 时改用线性筛，勒让德公式本身每个质数只要 $O(\log N)$。

## 3. 计算上的坑

1. **溢出**
   - **两个 $10^{9}$ 以上的数相乘取模用 `__int128`**：exCRT、模数到 $10^{18}$ 的快速幂都会遇到。
   - **lcm 先除后乘**：$a / \gcd \cdot b$。
2. **负数取模**
   - **C++ 的 `%` 结果和被除数同号**：exgcd 给出的 $x$ 可能是负数，规范成 `(x % m + m) % m`。
3. **逆元的前提**
   - **$\gcd(a, m) = 1$ 才有逆元**：模数不是素数时不能用费马小定理，`qp(a, m - 2, m)` 算出的不是逆元。
4. **扩展欧拉定理**
   - **$b < \varphi(m)$ 时不能加 $\varphi(m)$**：底数和模数不互质时会错（1.3 第 3 点的核对）。
   - **“是否达到 $\varphi$”要在取模前记下**：读字符串时记 `big`，指数塔里用抬高模。

## 练习

每题后面写的是用到哪一节。

**必做**

1. [洛谷 P1082 同余方程](https://www.luogu.com.cn/problem/P1082)：2.1。
2. [洛谷 P4777 【模板】扩展中国剩余定理（EXCRT）](https://www.luogu.com.cn/problem/P4777)：2.2。
3. [洛谷 P5091 【模板】扩展欧拉定理](https://www.luogu.com.cn/problem/P5091)：2.3。
4. [洛谷 P3934 炸脖龙 I](https://www.luogu.com.cn/problem/P3934)：2.4。
5. [洛谷 P2043 质因子分解](https://www.luogu.com.cn/problem/P2043)：2.5。

**选做**

6. [洛谷 P3811 【模板】模意义下的乘法逆元](https://www.luogu.com.cn/problem/P3811)：1.2 第 1 点的线性递推。
7. [洛谷 P1495 【模板】中国剩余定理（CRT）](https://www.luogu.com.cn/problem/P1495)：1.4 第 2 点。
8. [洛谷 P4549 【模板】裴蜀定理](https://www.luogu.com.cn/problem/P4549)：1.1 第 2 点，多个变量。
9. [洛谷 P4139 上帝与集合的正确用法](https://www.luogu.com.cn/problem/P4139)：无穷层的 $2^{2^{2^{\cdots}}} \bmod p$，1.3 第 4 点的 $\varphi$ 链，到 $\varphi = 1$ 就停。

## 和其他文章的连接

- [N1](/zh/algo/n1-number-theory-facts/) 1.6 的“阶整除 $\varphi(m)$”是欧拉定理的加强。
- [K1](/zh/algo/k1-binomial-coefficients/) 1.2 的阶乘逆元用的是 1.2 的费马小定理。模数不是素数时，换成 1.2 第 2 点说的写法。
- [N3](/zh/algo/n3-mobius-inversion/) 用线性筛求出全部 $\varphi$，再用 $\sum_{d \mid n} \varphi(d) = n$ 把 $\gcd$ 展开。
- [G1](/zh/algo/g1-convolution-ntt/) 的 NTT 模数 998244353 是素数，所以 NTT 里的除法都用费马小定理求逆元。
