---
title: "N2: Congruences, Inverses and CRT"
date: 2026-12-02
slug: "n2-congruences-inverses-crt"
categories: [Number Theory]
tags: [math, number-theory, exgcd, inverse, crt, euler]
description: "Division, equation solving and exponent reduction modulo m all rest on the tools in this post: extended Euclid solves ax + by = c, inverses turn division into multiplication (Fermat for a prime modulus, exgcd otherwise), Euler's theorem and its extension reduce huge exponents, CRT and exCRT merge congruences, and Legendre's formula counts the p's in n!. Problems: Luogu P1082 linear congruence, P4777 exCRT, P5091 extended Euler, P3934 power towers under range add, P2043 factorising n!."
weight: 21
math: true
toc: true
---
Three things in modular arithmetic need dedicated tools:

- **Division**: you cannot divide modulo $m$ directly, you multiply by an inverse. Use Fermat's little theorem for a prime modulus and extended Euclid otherwise.
- **Solving equations**: $ax + by = c$ and $ax \equiv c \pmod m$ go through extended Euclid, and several congruences merge through the Chinese remainder theorem.
- **Reducing exponents**: when an exponent is too large to store, the extended Euler theorem takes it modulo $\varphi(m)$.

[N1](/algo/n1-number-theory-facts/) is about facts saying "this quantity is actually small"; this post covers the tools you write code with every day. Multiplicative functions and Möbius inversion are in [N3](/algo/n3-mobius-inversion/).

## 1. Tools: How to Compute

### 1.1 gcd, lcm and Extended Euclid

**$\gcd(a, b) = \gcd(b, a \bmod b)$. Extended Euclid computes the gcd and, along the way, one solution of $ax + by = \gcd(a, b)$.**

1. **A few properties of gcd and lcm**
   - **Subtracting a multiple keeps the gcd**: $\gcd(a, b) = \gcd(a, b - ka)$. So a range gcd can be rewritten over adjacent differences, $\gcd(a_l, \dots, a_r) = \gcd(a_l, |a_{l+1} - a_l|, \dots, |a_r - a_{r-1}|)$, and a range add changes only two differences.
   - **Common divisors divide the gcd**: $d \mid a$ and $d \mid b$ if and only if $d \mid \gcd(a, b)$. Möbius inversion uses this to replace $[d \mid \gcd(i, j)]$ (N3 1.5).
   - **Divide before multiplying in lcm**: $\operatorname{lcm}(a, b) = a / \gcd(a, b) \cdot b$; multiplying first overflows.
   - **The lcm of $1$ to $n$**: take each prime to its highest power not above $n$, $\operatorname{lcm}(1, \dots, n) = \prod_{p \le n} p^{\lfloor \log_p n \rfloor}$.
     - **Check $n = 6$**: $2^2 \cdot 3 \cdot 5 = 60$.
2. **Bézout's identity: $ax + by = c$ has an integer solution if and only if $\gcd(a, b) \mid c$**
   - **Why**: the values $ax + by$ can take are exactly the multiples of $\gcd(a, b)$, and the smallest positive one is $\gcd(a, b)$ itself.
   - **More variables**: $\sum a_i x_i = c$ has an integer solution if and only if $\gcd(a_1, \dots, a_n) \mid c$.
   - **With non-negative coefficients only**: for coprime $a$, $b$, the largest number $ax + by$ cannot reach is $ab - a - b$.
     - **Check $a = 3$, $b = 5$**: 7 is unreachable, while 8, 9, 10 are $3 + 5$, $3 \cdot 3$, $5 \cdot 2$, and adding 3 reaches everything after. $ab - a - b = 7$.
3. **The recursion of extended Euclid**
   - **Lift the solution from the next level**: suppose $b x' + (a \bmod b) y' = g$. Substituting $a \bmod b = a - \lfloor a/b \rfloor b$ and regrouping gives $a y' + b (x' - \lfloor a/b \rfloor y') = g$, so $x = y'$ and $y = x' - \lfloor a/b \rfloor y'$.
   - **All solutions**: if $(x_0, y_0)$ is one, all are $x = x_0 + k \frac{b}{g}$, $y = y_0 - k \frac{a}{g}$. The smallest non-negative $x$ is $x_0$ reduced into $[0, b/g)$.
   - **Solving $ax + by = c$**: solve $ax + by = g$, then multiply both $x$ and $y$ by $c / g$.
   - **Complexity**: $O(\log \min(a, b))$, the same as the gcd.
   - **Template**: every problem below is appended to this block. `qp` multiplies through `__int128`, so moduli up to $10^{18}$ do not overflow.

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

   - **`inv` needs $\gcd(a, m) = 1$**: otherwise no inverse exists and the returned number means nothing.
   - **`r = 1 % m`**: modulo 1 everything is 0, and `r = 1` would print 1.

### 1.2 Inverses: Division Modulo m

**An inverse of $a$ modulo $m$ is an $x$ with $ax \equiv 1 \pmod m$; it exists if and only if $\gcd(a, m) = 1$.**

1. **Three ways to compute it, chosen by the modulus**
   - **Prime modulus $p$: Fermat's little theorem**. $a^{p-1} \equiv 1$, so $a^{-1} \equiv a^{p-2}$, which is `qp(a, p - 2, p)` in $O(\log p)$.
   - **Any modulus coprime to $a$: extended Euclid**. The $x$ in $ax + my = 1$ is the inverse, which is `inv(a, m)` in $O(\log m)$.
   - **Prime modulus, all inverses of $1$ to $n$: a linear recurrence**. $\mathrm{inv}[1] = 1$ and $\mathrm{inv}[i] = (p - \lfloor p/i \rfloor) \cdot \mathrm{inv}[p \bmod i] \bmod p$, in $O(n)$.
     - **Why**: $p = \lfloor p/i \rfloor \cdot i + (p \bmod i)$; modulo $p$ this is $0 \equiv \lfloor p/i \rfloor \cdot i + (p \bmod i)$, and multiplying both sides by $i^{-1} (p \bmod i)^{-1}$ gives the formula.
     - **Check $p = 7$, $i = 3$**: $(7 - 2) \cdot \mathrm{inv}[1] = 5$, and $3 \cdot 5 = 15 \equiv 1$.
   - **Inverse factorials only**: compute $(n!)^{-1}$ once and multiply back down, see [K1](/algo/k1-binomial-coefficients/) 1.2.
2. **When no inverse exists, do not divide anyway**
   - **Example**: 2 has no inverse modulo 4; $2x \equiv 1 \pmod 4$ has no solution.
   - **What to do**: cancel the common factor before reducing, or switch to an algorithm that only adds and multiplies, as with binomials modulo a composite (K1 1.2 point 3).

### 1.3 Euler's Totient and Euler's Theorem

**$\varphi(n)$ counts the numbers from $1$ to $n$ coprime to $n$. If $\gcd(a, m) = 1$ then $a^{\varphi(m)} \equiv 1 \pmod m$.**

1. **Computing $\varphi$**
   - **Formula**: $\varphi(n) = n \prod_{p \mid n} (1 - \frac{1}{p})$. Each prime factor $p$ independently removes a $\frac{1}{p}$ share of the numbers.
     - **Check $n = 12$**: $12 \cdot \frac12 \cdot \frac23 = 4$, namely 1, 5, 7, 11.
   - **A single $\varphi(n)$**: factor by trial division in $O(\sqrt n)$. At each prime factor $p$ divide before multiplying, `ans = ans / p * (p - 1)`. The code is in 2.3.
   - **All $\varphi$ from $1$ to $N$**: a linear sieve in $O(N)$, see [N3](/algo/n3-mobius-inversion/) 1.1.
   - **$\sum_{d \mid n} \varphi(d) = n$**: group $1$ to $n$ by $\gcd(i, n) = d$; each group has $\varphi(n/d)$ numbers and the groups add up to $n$. N3 uses this to expand a $\gcd$ into a sum.
     - **Check $n = 6$**: $\varphi(1) + \varphi(2) + \varphi(3) + \varphi(6) = 1 + 1 + 2 + 2 = 6$.
2. **Euler's theorem and Fermat's little theorem**
   - **Euler's theorem**: if $\gcd(a, m) = 1$ then $a^{\varphi(m)} \equiv 1 \pmod m$. Multiplying the $\varphi(m)$ residues coprime to $m$ by $a$ gives the same residues in another order. Take the product of both lists and cancel it, and $a^{\varphi(m)} \equiv 1$ remains.
   - **Fermat's little theorem**: for a prime $p$, $\varphi(p) = p - 1$, so $a^{p-1} \equiv 1$.
   - **Relation to the order**: the order of $a$ divides $\varphi(m)$, see [N1](/algo/n1-number-theory-facts/) 1.6.
3. **The extended Euler theorem: reducing an exponent too large to store**

   $$a^b \equiv \begin{cases} a^{b \bmod \varphi(m)}, & \gcd(a, m) = 1, \\ a^b, & b < \varphi(m), \\ a^{b \bmod \varphi(m) + \varphi(m)}, & b \ge \varphi(m). \end{cases} \pmod m$$

   - **The third line does not need coprimality**: the second and third lines, split by whether $b$ reaches $\varphi(m)$, are the ones you use most.
   - **Do not add $\varphi(m)$ when $b < \varphi(m)$**: if the base shares a factor with the modulus, the result is wrong.
     - **Check $a = 2$, $m = 4$, $b = 1$**: $\varphi(4) = 2$ and $b < 2$, so the answer is $2^1 = 2$. Wrongly adding $\varphi$ gives $2^{3} = 8 \equiv 0$.
4. **Power towers: replace the modulus by $\varphi$ level by level**
   - **Recursion**: for $a_1^{a_2^{a_3^{\cdots}}} \bmod m$, the outer level is taken modulo $m$, its exponent is only needed modulo $\varphi(m)$, the next one modulo $\varphi(\varphi(m))$, and so on.
   - **Only $O(\log m)$ levels matter**: for even $m$, $\varphi(m) \le m/2$, and for $m > 2$, $\varphi(m)$ is even, so it at least halves every two steps and reaches 1 in $O(\log m)$ steps. Once it is 1, the levels above no longer affect the answer.
   - **Knowing whether the true exponent reached $\varphi$: the lifted modulus**. Each level returns not just the residue but

     $$\operatorname{Mod}(x, m) = \begin{cases} x, & x < m, \\ x \bmod m + m, & x \ge m. \end{cases}$$

     Fast power applies it after every multiplication. A return value $\ge m$ means the true value is $\ge m$, so the level above can use it directly as $b \bmod \varphi + \varphi$.
   - **Reducing modulo $\varphi$ all the way down without lifting is wrong in general**: for $2^{3^{4^{\cdots^{2023}}}} \bmod 2023$ it happens to work only because one level has base $\varphi(2023) = 1632$, which is 0 modulo 1632. A different tower breaks it.

### 1.4 Systems of Congruences: CRT and exCRT

**Several congruences $x \equiv r_i \pmod{m_i}$ merge into one, $x \equiv r \pmod{\operatorname{lcm}(m_i)}$. Pairwise coprime moduli have a closed formula (CRT); otherwise merge two at a time (exCRT).**

1. **Merging two congruences (exCRT)**
   - **Substitute**: write $x \equiv r_1 \pmod{m_1}$ as $x = r_1 + m_1 t$ and plug it into the second one, giving $m_1 t \equiv r_2 - r_1 \pmod{m_2}$.
   - **When a solution exists**: with $g = \gcd(m_1, m_2)$, exactly when $g \mid (r_2 - r_1)$ (Bézout).
   - **Solve for $t$**: exgcd gives $m_1 x + m_2 y = g$, and $t_0 = x \cdot \frac{r_2 - r_1}{g} \bmod \frac{m_2}{g}$.
   - **Merged result**: $x \equiv r_1 + m_1 t_0 \pmod{\operatorname{lcm}(m_1, m_2)}$.
     - **Check $x \equiv 2 \pmod 4$, $x \equiv 4 \pmod 6$**: $g = 2$, one solution of $4x + 6y = 2$ has $x = -1$, so $t_0 = -1 \cdot 1 \bmod 3 = 2$ and the merge is $x \equiv 2 + 4 \cdot 2 = 10 \pmod{12}$. 10 leaves 2 modulo 4 and 4 modulo 6.
   - **$n$ congruences**: start from $x \equiv 0 \pmod 1$ and merge one by one, $O(n \log m)$.
2. **CRT: the formula for pairwise coprime moduli**
   - **Formula**: $M = \prod m_i$, $M_i = M / m_i$, $x = \sum_i r_i M_i (M_i^{-1} \bmod m_i) \bmod M$. Term $i$ leaves $r_i$ modulo $m_i$ and 0 modulo every other $m_j$.
     - **Check $x \equiv 2 \pmod 3$, $x \equiv 3 \pmod 5$**: $M = 15$, the terms are $2 \cdot 5 \cdot 2 = 20$ and $3 \cdot 3 \cdot 2 = 18$, and 38 modulo 15 is 8. 8 leaves 2 modulo 3 and 3 modulo 5.
   - **When to use CRT instead of exCRT**: for a composite modulus, compute modulo each prime power and combine with CRT, as with $2023 = 7 \cdot 17^2$ or the generalised Lucas theorem. For just solving a system, exCRT is enough.

### 1.5 Legendre's Formula: How Many p's in n!

**$\nu_p(n!) = \sum_{k \ge 1} \lfloor n / p^k \rfloor = \frac{n - S_p(n)}{p - 1}$, where $S_p(n)$ is the digit sum of $n$ in base $p$.**

- **Why**: among $1$ to $n$, each multiple of $p$ contributes one $p$, each multiple of $p^2$ one more, and so on.
  - **Check $n = 10$, $p = 2$**: $5 + 2 + 1 = 8$. $10 = 1010_2$ has digit sum 2, and $(10 - 2) / 1 = 8$.
- **Code**: `for (int t = n; t; t /= p) e += t / p;`, in $O(\log_p n)$.
- **Uses**: the number of trailing zeros of $n!$ is $\nu_5(n!)$. The power of $p$ in $\binom{n}{m}$ is $\nu_p(n!) - \nu_p(m!) - \nu_p((n-m)!)$, which tells whether $p$ divides the binomial.

## 2. Uses: Problem Types

### 2.1 Linear Congruences: Luogu P1082

**The pattern is $ax \equiv c \pmod m$: write it as $ax + my = c$, solve with exgcd, and normalise the solution into the range asked for.**

[Luogu P1082 Linear congruence](https://www.luogu.com.cn/problem/P1082)

1. **Statement**: find the smallest positive solution of $ax \equiv 1 \pmod b$ ($2 \le a, b \le 2 \times 10^9$, a solution is guaranteed).
   - **Sample**: input `3 10`, output `7`.
2. **Idea**
   - **It is just an inverse**: a guaranteed solution means $\gcd(a, b) = 1$, and the answer is `inv(a, b)`. With $b \ge 2$ the inverse is never 0, so after normalising into $[0, b)$ it is the smallest positive solution.
     - **Check the sample**: $3 \cdot 7 = 21 \equiv 1 \pmod{10}$.

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int a, b;
       cin >> a >> b;
       cout << inv(a, b) << "\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(\log b)$.
   - **General $ax \equiv c \pmod m$**: no solution if $g = \gcd(a, m)$ does not divide $c$. Otherwise $x \equiv x_0 \cdot \frac{c}{g} \pmod{\frac{m}{g}}$, with $g$ solutions modulo $m$.
   - **$a$, $b$ up to $2 \times 10^9$**: beyond `int`, which the template's `#define int long long` already handles.

### 2.2 Merging a System of Congruences: Luogu P4777

**The pattern is "several conditions, each giving a remainder": merge them one by one into a single congruence, coprime moduli or not.**

[Luogu P4777 Template: extended Chinese remainder theorem](https://www.luogu.com.cn/problem/P4777)

1. **Statement**: given $n$ pairs $a_i, b_i$, find the smallest non-negative $x$ with $x \equiv b_i \pmod{a_i}$ for all $i$ ($n \le 10^5$, $1 \le a_i \le 10^{12}$, $0 \le b_i \le 10^{12}$, the lcm of all $a_i$ is at most $10^{18}$, a solution is guaranteed).
   - **Sample**: input `3` / `11 6` / `25 9` / `33 17`, output `809`.
2. **Idea**
   - **Merge one by one as in 1.4 point 1**: the running result is $x \equiv r \pmod m$, merged with $x \equiv b \pmod a$.
     - **Check the sample**: 809 leaves 6 modulo 11, 9 modulo 25 and 17 modulo 33.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(n \log a)$.
   - **Multiply through `__int128`**: $m$ reaches $10^{18}$ and $m \cdot t$ overflows `long long`.
   - **Normally check for no solution**: if $g$ does not divide $b - r$ there is none. This problem guarantees a solution, so the check is left out.

### 2.3 An Exponent Too Large to Store: Luogu P5091

**The pattern is "the exponent comes as a string": reduce it modulo $\varphi(m)$ while reading, and record whether the true exponent reached $\varphi(m)$.**

[Luogu P5091 Template: extended Euler theorem](https://www.luogu.com.cn/problem/P5091)

1. **Statement**: compute $a^b \bmod m$ ($1 \le a \le 10^9$, $1 \le m \le 10^8$, $1 \le b \le 10^{20000000}$).
   - **Samples**: input `2 7 4`, output `2`; input `998244353 12345 98765472103312450233333333333`, output `5333`.
2. **Idea**
   - **First compute $\varphi(m)$**: factor $m$ by trial division, $O(\sqrt m)$.
   - **Then reduce the exponent as in 1.3 point 3**: compute $b \bmod \varphi(m)$ digit by digit, and set `big` as soon as the running value reaches $\varphi(m)$. If `big` is set, add $\varphi(m)$ to the exponent at the end.
     - **Check sample 1**: $\varphi(7) = 6$ and $b = 4 < 6$, so $2^4 = 16 \equiv 2 \pmod 7$.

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

3. **Complexity and pitfalls**
   - **Complexity**: factoring is $O(\sqrt m)$ and reading the exponent $O(|b|)$.
   - **Decide `big` before reducing**: after reduction $b$ is always below $\varphi(m)$ and no longer shows whether the true exponent was large.

### 2.4 Power Towers Under Range Add: Luogu P3934

**The pattern is "query the power tower of a range, with a different modulus each time": recurse along the $\varphi$ chain with the lifted modulus. Only $O(\log p)$ levels matter, regardless of the range length.**

[Luogu P3934 [Ynoi Easy Round 2016] Zhabolong I](https://www.luogu.com.cn/problem/P3934) (Nowcoder NC17190 is the same problem)

1. **Statement**: a sequence of length $n$ and $m$ operations: `1 l r x` adds $x$ to $[l, r]$, and `2 l r p` asks for $a_l^{a_{l+1}^{\cdots^{a_r}}} \bmod p$ ($n, m \le 5 \times 10^5$, $a_i \in [1, 2 \times 10^9]$, $x \le 2 \times 10^9$, $p \le 2 \times 10^7$).
   - **Sample**: sequence `1 2 3 4 5 6`, operations `2 1 2 10000007`, `2 2 3 5`, `1 1 4 1`, `2 2 4 10`, output `1`, `3`, `1`.
2. **Idea**
   - **Range add, point query: a Fenwick tree over differences**. `ask(i)` returns the current $a_i$.
   - **Query: recurse as in 1.3 point 4**. `dfs(i, r, m)` returns the lifted value of $a_i^{a_{i+1}^{\cdots}}$ and stops at $i = r$ or $m = 1$.
   - **Precompute $\varphi$ up to $2 \times 10^7$**: a linear sieve, explained in N3 1.1.
     - **Check the third query**: after the add, $a_2, a_3, a_4 = 3, 4, 5$. $4^5 = 1024$ is a multiple of 4 and $3^4 \equiv 1 \pmod{10}$, so $3^{1024} \equiv 1$.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(p)$ preprocessing. Each query visits $O(\log p)$ levels, each with one fast power and one Fenwick query, $O(\log p \cdot (\log a + \log n))$.
   - **Reduce modulo $p$ once more before printing**: the lifted value may lie in $[p, 2p)$.
   - **Keep `phi` 32-bit**: $2 \times 10^7$ values of `long long` take 160 MB.
   - **Products under the lifted modulus do not overflow**: both factors are below $2p \le 4 \times 10^7$, so the product is below $1.6 \times 10^{15}$.

### 2.5 Factorising n!: Luogu P2043

**The pattern is "how many of some prime in $n!$ or in a binomial": apply Legendre's formula to each prime without ever computing $n!$.**

[Luogu P2043 Prime factorisation](https://www.luogu.com.cn/problem/P2043)

1. **Statement**: factorise $N!$ ($N \le 10000$), printing `p a` per line in increasing $p$.
   - **Sample**: input `10`, output `2 8`, `3 4`, `5 2`, `7 1`.
2. **Idea**
   - **Apply 1.5 to each prime $p \le N$**: the exponent is $\sum_k \lfloor N/p^k \rfloor$.
     - **Check the sample**: $3 + 1 = 4$ for $p = 3$, and $2$ for $p = 5$.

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

3. **Complexity and pitfalls**
   - **Complexity**: trial-division primality is $O(N \sqrt N)$, about $10^6$ for $N = 10^4$. For $N$ up to $10^7$ switch to a linear sieve; Legendre's formula itself costs only $O(\log N)$ per prime.

## 3. Pitfalls in the Arithmetic

1. **Overflow**
   - **Multiply two numbers above $10^{9}$ modulo something through `__int128`**: exCRT and fast power with moduli up to $10^{18}$ both need it.
   - **Divide before multiplying in lcm**: $a / \gcd \cdot b$.
2. **Negative remainders**
   - **C++ `%` takes the sign of the dividend**: the $x$ from exgcd may be negative, so normalise with `(x % m + m) % m`.
3. **When an inverse exists**
   - **Only if $\gcd(a, m) = 1$**: with a composite modulus Fermat does not apply, and `qp(a, m - 2, m)` is not an inverse.
4. **The extended Euler theorem**
   - **Do not add $\varphi(m)$ when $b < \varphi(m)$**: it breaks when the base and modulus share a factor (the check in 1.3 point 3).
   - **Record "reached $\varphi$" before reducing**: keep a `big` flag when reading a string, and the lifted modulus inside a tower.

## Practice

Each problem lists the section it uses.

**Core**

1. [Luogu P1082 Linear congruence](https://www.luogu.com.cn/problem/P1082): 2.1.
2. [Luogu P4777 Template: exCRT](https://www.luogu.com.cn/problem/P4777): 2.2.
3. [Luogu P5091 Template: extended Euler theorem](https://www.luogu.com.cn/problem/P5091): 2.3.
4. [Luogu P3934 Zhabolong I](https://www.luogu.com.cn/problem/P3934): 2.4.
5. [Luogu P2043 Prime factorisation](https://www.luogu.com.cn/problem/P2043): 2.5.

**Optional**

6. [Luogu P3811 Template: modular inverses](https://www.luogu.com.cn/problem/P3811): the linear recurrence in 1.2 point 1.
7. [Luogu P1495 Template: Chinese remainder theorem](https://www.luogu.com.cn/problem/P1495): 1.4 point 2.
8. [Luogu P4549 Template: Bézout's identity](https://www.luogu.com.cn/problem/P4549): 1.1 point 2, several variables.
9. [Luogu P4139 The correct use of God and sets](https://www.luogu.com.cn/problem/P4139): the infinite tower $2^{2^{2^{\cdots}}} \bmod p$; walk the $\varphi$ chain of 1.3 point 4 and stop at $\varphi = 1$.

## Connections

- "The order divides $\varphi(m)$" in [N1](/algo/n1-number-theory-facts/) 1.6 strengthens Euler's theorem.
- The inverse factorials of [K1](/algo/k1-binomial-coefficients/) 1.2 use Fermat from 1.2. For a composite modulus, switch to what 1.2 point 2 says.
- [N3](/algo/n3-mobius-inversion/) sieves all $\varphi$ linearly and uses $\sum_{d \mid n} \varphi(d) = n$ to expand a $\gcd$.
- The NTT modulus 998244353 in [G1](/algo/g1-convolution-ntt/) is prime, so every division in NTT uses a Fermat inverse.
