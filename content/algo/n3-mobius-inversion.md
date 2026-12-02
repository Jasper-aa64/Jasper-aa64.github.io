---
title: "N3: Multiplicative Functions and Möbius Inversion"
date: 2026-12-02
slug: "n3-mobius-inversion"
categories: [Number Theory]
tags: [math, number-theory, mobius, dirichlet, sieve, floor-blocks]
description: "Sums over gcd and lcm, and counts of pairs whose gcd is exactly d, all follow one route: expand the condition with μ or φ, swap the order of summation, and sum the remaining ⌊n/d⌋ block by block. Four tools make it work: a linear sieve that produces μ, φ and the divisor count at once, Dirichlet convolution identities linking these functions, Möbius inversion trading 'exactly' for the easy 'multiple of', and floor-division blocks that evaluate ⌊n/i⌋ only O(√n) times. Problems: Luogu P3455 ZAP, CF 803F, AGC038 C, Luogu P3327 divisor-count sum, P1829 Crash's table, CF 757E."
weight: 21
math: true
toc: true
---
Problems like $\sum_{i \le n} \sum_{j \le m} \gcd(i, j)$ or "how many pairs have gcd exactly $d$" all follow one route:

- **Expand the condition**: $[\gcd(i, j) = 1] = \sum_{d \mid \gcd(i,j)} \mu(d)$ and $\gcd(i, j) = \sum_{d \mid \gcd(i,j)} \varphi(d)$.
- **Swap the order of summation**: enumerate $d$ first, and the inner sum is just "how many multiples of $d$", which is $\lfloor n/d \rfloor$.
- **Sum in blocks**: $\lfloor n/d \rfloor$ takes only $O(\sqrt n)$ values, and the $d$ with the same value are handled together.

[C0](/algo/c0-contest-math-overview/) 2.3 and 2.5 explain that Möbius inversion is inversion on the divisibility order; this post is about computing and deriving with it. The route needs four tools, covered in turn in section 1, with problems in section 2. Congruences and inverses are in [N2](/algo/n2-congruences-inverses-crt/).

## 1. Tools: Computing and Deriving

### 1.1 Multiplicative Functions and the Linear Sieve

**$f$ is multiplicative if $f(ab) = f(a) f(b)$ whenever $\gcd(a, b) = 1$, and $f(1) = 1$. Its values on prime powers determine it: $f(n) = \prod f(p_i^{e_i})$.**

1. **Common multiplicative functions**
   - **The three simplest**: $\varepsilon(n) = [n = 1]$, $\mathbf{1}(n) = 1$, $\mathrm{id}(n) = n$.
   - **Euler's totient $\varphi$**: $\varphi(p^e) = p^e - p^{e-1}$, see [N2](/algo/n2-congruences-inverses-crt/) 1.3.
   - **Divisor count $d$ and divisor sum $\sigma$**: $d(p^e) = e + 1$, $\sigma(p^e) = 1 + p + \cdots + p^e$.
   - **The Möbius function $\mu$**: $\mu(1) = 1$; $\mu(n) = 0$ if $n$ has a square factor; otherwise $n$ is a product of $k$ distinct primes and $\mu(n) = (-1)^k$.
     - **Check**: $\mu(6) = 1$, $\mu(12) = 0$, $\mu(30) = -1$.
   - **Products of multiplicative functions stay multiplicative**: both $f(n) g(n)$ and the Dirichlet convolution $f * g$ of the next section do.
2. **A single $f(n)$**: factor by trial division and multiply $f(p^e)$ for each $p^e$, $O(\sqrt n)$.
3. **All of $1$ to $N$: the linear sieve**
   - **Each composite is crossed out once, by its smallest prime factor**: for each $i$, loop over primes $p$ not exceeding the smallest prime factor of $i$ and cross out $x = ip$. The smallest prime factor of $x$ is exactly $p$, so each $x$ is reached only from $i = x / \mathrm{spf}(x)$.
   - **Multiplicative functions come along**: if $p \nmid i$, $p$ and $i$ are coprime and $f(ip) = f(i) f(p)$. If $p \mid i$, $p$ is the smallest prime factor of $i$, and you need its exponent `cnt` in $i$: $\mu(ip) = 0$, $\varphi(ip) = \varphi(i) \cdot p$, $d(ip) = d(i) / (c + 1) \cdot (c + 2)$.
   - **Complexity**: $O(N)$, fine up to $N = 10^7$.
   - **Template**: every problem below is appended to this block; set `N` per problem. The arrays are 32-bit, 40 MB each at $N = 10^7$; drop the ones you do not need.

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

   - **`spf` doubles as the primality flag**: `spf[i] == 0` means $i$ was never crossed out, so it is prime. At query time, dividing by `spf` repeatedly factors a number in $O(\log n)$ (2.6).
   - **Other multiplicative functions follow the same pattern**: you only need $f(p^e)$. If dividing is awkward in the $p \mid i$ case, store `low[i]`, what remains of $i$ after removing the full power of its smallest prime, and use $f(ip) = f(\mathrm{low}[i]) \cdot f(p^{c+1})$.

### 1.2 Dirichlet Convolution: Linking μ, φ, d, σ

**$(f * g)(n) = \sum_{d \mid n} f(d) \, g(n/d)$. The convolution of multiplicative functions is multiplicative. The identities in this section are what justify each substitution in a derivation.**

1. **The identities**
   - **$\mu * \mathbf{1} = \varepsilon$**: $\sum_{d \mid n} \mu(d) = [n = 1]$. If $n$ has $k$ distinct prime factors, only the square-free divisors are non-zero; grouping them by how many primes they use gives $\sum_i (-1)^i \binom{k}{i} = [k = 0]$ (the alternating sum in [K1](/algo/k1-binomial-coefficients/) 1.1).
   - **$\varphi * \mathbf{1} = \mathrm{id}$**: $\sum_{d \mid n} \varphi(d) = n$ (N2 1.3).
   - **$\varphi = \mu * \mathrm{id}$**: the previous identity inverted with Möbius inversion (1.3).
   - **$d = \mathbf{1} * \mathbf{1}$, $\sigma = \mathrm{id} * \mathbf{1}$**: by definition, the divisor count adds 1 per divisor and the divisor sum adds the divisor.
   - **$\varepsilon$ is the identity**: $f * \varepsilon = f$.
2. **Using the identities to turn conditions into sums**
   - **Coprimality**: $[\gcd(i, j) = 1] = \sum_{d \mid \gcd(i, j)} \mu(d)$.
   - **The gcd itself**: $\gcd(i, j) = \sum_{d \mid \gcd(i, j)} \varphi(d)$.
   - **Divisor count of a product**: $d(ij) = \sum_{a \mid i} \sum_{b \mid j} [\gcd(a, b) = 1]$ (2.4).
3. **A whole convolution table: enumerate divisors and their multiples**
   - **Method**: for $h = f * g$ on $1$ to $N$, loop over $d$ and $k$ and add $f(d) g(k)$ to $h(dk)$.
   - **Complexity**: $\sum_d N/d = O(N \log N)$, the harmonic series of [N1](/algo/n1-number-theory-facts/) 1.4.

   ```cpp
   for (int d = 1; d <= n; d++)
       for (int k = 1; d * k <= n; k++)
           h[d * k] += f[d] * g[k];
   ```

### 1.3 Möbius Inversion: Trading "Exactly" for "Multiple Of"

**"The gcd is exactly $d$" is hard to count, "the gcd is a multiple of $d$" is easy: the latter only asks every number to be a multiple of $d$, independently of the others. Count the easy one, then invert.**

1. **Two forms**
   - **Divisor form (summing over divisors)**:

     $$g(n) = \sum_{d \mid n} f(d),$$

     and inverting gives

     $$f(n) = \sum_{d \mid n} \mu(n/d) \, g(d).$$

     In convolution terms, $g = f * \mathbf{1}$ if and only if $f = g * \mu$: convolve both sides with $\mu$ and cancel with $\mathbf{1} * \mu = \varepsilon$.
   - **Multiple form (summing over multiples)**:

     $$g(n) = \sum_{n \mid m} f(m),$$

     and inverting gives

     $$f(n) = \sum_{n \mid m} \mu(m/n) \, g(m).$$

     Problems almost always take this form.
2. **Exact and relaxed values, with gcd counting as the example**
   - **Exact value $f(d)$**: the number of pairs $1 \le i \le n$, $1 \le j \le m$ with $\gcd(i, j)$ exactly $d$.
   - **Relaxed value $g(d)$**: the number of pairs whose gcd is a multiple of $d$. That is equivalent to $d \mid i$ and $d \mid j$, so $g(d) = \lfloor n/d \rfloor \lfloor m/d \rfloor$.
   - **How they accumulate**: grouping the pairs counted in $g(d)$ by which multiple of $d$ their gcd actually is gives $g(d) = \sum_{d \mid d'} f(d')$, exactly the multiple form.
   - **Invert**: $f(1) = \sum_d \mu(d) \lfloor n/d \rfloor \lfloor m/d \rfloor$.
     - **Check $n = m = 3$**: the terms for $d = 1, 2, 3$ are $9 - 1 - 1 = 7$. Among the $3 \times 3$ pairs only $(2, 2)$ and $(3, 3)$ are not coprime.
3. **Without μ: subtract from the top down**
   - **Method**: for $d$ from large to small, $f(d) = g(d) - \sum_{k \ge 2} f(kd)$. This uses the accumulation relation directly, with no $\mu$.
   - **Complexity**: $O(V \log V)$, where $V$ bounds $d$. When you need $f(d)$ for every $d$, not just $f(1)$, this is more direct.
4. **Two routes meet**
   - **Expanding the condition**: replace $[\gcd(i, j) = 1]$ by $\sum_{d \mid i, d \mid j} \mu(d)$ and swap the sums (1.5 point 2).
   - **Inversion**: the multiple form in point 2 above.
   - **Both give the same expression**: $\sum_d \mu(d) \lfloor n/d \rfloor \lfloor m/d \rfloor$. Either route works, and the other one serves as a check.

### 1.4 Floor-Division Blocks: ⌊n/i⌋ Takes O(√n) Values

**As $i$ runs from $1$ to $n$, $\lfloor n/i \rfloor$ takes at most $2\sqrt n$ values, and the $i$ sharing a value form a contiguous range. If the range starts at $l$, it ends at $\lfloor n / \lfloor n/l \rfloor \rfloor$.**

1. **Why only $O(\sqrt n)$ values**
   - **$i \le \sqrt n$**: at most $\sqrt n$ values of $i$, hence at most that many values.
   - **$i > \sqrt n$**: $\lfloor n/i \rfloor < \sqrt n$, again at most $\sqrt n$ values.
2. **The right end**
   - **Formula**: for the value $t = \lfloor n/l \rfloor$, the largest $i$ with $\lfloor n/i \rfloor = t$ is $\lfloor n/t \rfloor$.
     - **Check $n = 10$**: the five blocks are $[1, 1]$, $[2, 2]$, $[3, 3]$, $[4, 5]$, $[6, 10]$ with values 10, 5, 3, 2, 1. For $l = 4$, $r = 10 / 2 = 5$.

   ```cpp
   for (int l = 1, r; l <= n; l = r + 1) {
       r = n / (n / l);
       // n / i equals n / l for every i in [l, r]
   }
   ```

3. **Usage**
   - **One quotient**: $\sum_i f(i) \, g(\lfloor n/i \rfloor) = \sum_{\text{blocks}} (F(r) - F(l-1)) \, g(\lfloor n/l \rfloor)$, where $F$ is the prefix sum of $f$, precomputed or in closed form. $O(\sqrt n)$.
   - **Two quotients**: $\lfloor n/i \rfloor$ and $\lfloor m/i \rfloor$ must both stay fixed, so take the right end $\min(n / (n/l), m / (m/l))$ and loop up to $\min(n, m)$. $O(\sqrt n + \sqrt m)$.
   - **Ceiling division**: $\lceil n/i \rceil = \lfloor (n-1)/i \rfloor + 1$, so block over $n - 1$.
   - **Answers for every $n \le N$**: for $H(n) = \sum_d f(d) \, g(\lfloor n/d \rfloor)$ over all $n$, each pair $(d, k)$ has $\lfloor n/d \rfloor = k$ for $n \in [dk, d(k+1) - 1]$; add $f(d) g(k)$ to that range of a difference array and take one prefix sum at the end, $O(N \log N)$.

### 1.5 The Standard Moves in a Derivation

**Sums over $\gcd$ and $\operatorname{lcm}$ are pushed through the moves below, and usually end as "prefix sums of one convolution times two $\lfloor n/T \rfloor$".**

1. **gcd exactly $k$: divide both by $k$**
   - **Formula**: $\sum_{i \le n} \sum_{j \le m} [\gcd(i, j) = k] = \sum_{i \le n/k} \sum_{j \le m/k} [\gcd(i, j) = 1]$. The pairs with $\gcd(i, j) = k$ are exactly $(ki', kj')$ with $\gcd(i', j') = 1$.
2. **Replace $[\gcd = 1]$ by $\sum \mu$ and swap the sums**
   - **Formula**:

     $$\sum_{i \le n} \sum_{j \le m} [\gcd(i, j) = 1] = \sum_{i \le n} \sum_{j \le m} \sum_{d \mid i, \, d \mid j} \mu(d) = \sum_{d} \mu(d) \left\lfloor \frac{n}{d} \right\rfloor \left\lfloor \frac{m}{d} \right\rfloor.$$

   - **Why first rewrite it as "$d \mid i$ and $d \mid j$"**: $\gcd(i, j)$ changes with $i$ and $j$, so its divisors cannot be enumerated directly. Once the condition is on $i$ and $j$ separately, swapping the sums leaves a count of multiples inside.
3. **Expressions in the gcd only: enumerate the gcd outside**
   - **Formula**: $\sum_{i \le n} \sum_{j \le m} f(\gcd(i, j)) = \sum_d f(d) \sum_{i \le n/d} \sum_{j \le m/d} [\gcd(i, j) = 1]$.
4. **Merge the product of two indices into one variable $T = dk$**
   - **Formula**: applying point 2 after point 3 gives $\sum_d f(d) \sum_k \mu(k) \lfloor \frac{n}{dk} \rfloor \lfloor \frac{m}{dk} \rfloor$. Only the product $dk$ appears, so let $T = dk$, enumerate $T$ first and then $d \mid T$:

     $$\sum_{i \le n} \sum_{j \le m} f(\gcd(i, j)) = \sum_{T} \left\lfloor \frac{n}{T} \right\rfloor \left\lfloor \frac{m}{T} \right\rfloor (f * \mu)(T).$$

   - **Algorithm**: precompute prefix sums of $f * \mu$ with the linear sieve or 1.2 point 3, then block over $T$, $O(\sqrt n)$ per query.
   - **Example: $f = \mathrm{id}$**: $\mathrm{id} * \mu = \varphi$, so $\sum \sum \gcd(i, j) = \sum_T \varphi(T) \lfloor n/T \rfloor \lfloor m/T \rfloor$. This is the expression where the two routes of Example 1 in [C0](/algo/c0-contest-math-overview/) 2.6 meet.
5. **Swap $d$ for $n/d$**
   - **Formula**: $\sum_{d \mid n} f(n/d) = \sum_{d \mid n} f(d)$, since $d$ and $n/d$ pair up one to one. Use whichever side is easier.
6. **Only the half with $i < j$: use symmetry**
   - **Formula**: if $f(i, j) = f(j, i)$, then $\sum_{i < j} f(i, j) = \frac12 \left( \sum_{i, j} f(i, j) - \sum_i f(i, i) \right)$. Compute all ordered pairs, remove the diagonal, halve (2.3).
7. **Given an array: count over the value range**
   - **Method**: turn $\sum_{d \mid i}$ into counts over values. $\mathrm{cnt}(d)$ is the number of array elements divisible by $d$, found by enumerating $d$ and its multiples in $O(V \log V)$ (2.2, 2.3).

## 2. Uses: Problem Types

### 2.1 Pairs with gcd Exactly d: Luogu P3455

**The pattern is "count pairs whose gcd equals a given number, many queries": divide out $d$, expand into a sum over $\mu$, and block over both quotients together.**

[Luogu P3455 [POI 2007] ZAP-Queries](https://www.luogu.com.cn/problem/P3455)

1. **Statement**: $n$ queries, each with $a, b, d$; count pairs $1 \le x \le a$, $1 \le y \le b$ with $\gcd(x, y) = d$ ($n \le 5 \times 10^4$, $1 \le d \le a, b \le 5 \times 10^4$).
   - **Sample**: input `2` / `4 5 2` / `6 4 3`, output `3`, `2`.
2. **Idea**
   - **1.5 points 1 and 2**: with $a' = \lfloor a/d \rfloor$, $b' = \lfloor b/d \rfloor$, the answer is $\sum_k \mu(k) \lfloor a'/k \rfloor \lfloor b'/k \rfloor$.
   - **Block over both quotients as in 1.4 point 3**: precompute prefix sums of $\mu$.
     - **Check sample 1**: $a' = b' = 2$; the $k = 1$ term is 4 and the $k = 2$ term is $-1$, total 3.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(N)$ preprocessing, $O(\sqrt a + \sqrt b)$ per query.
   - **Take the min of the two right ends**: blocking on $a$ alone lets $\lfloor b/i \rfloor$ change inside a block.

### 2.2 Subsequences with gcd Exactly 1: CF 803F

**The pattern is "given an array, count subsets with $\gcd = 1$": relax to "all multiples of $d$", whose count is $2^{\mathrm{cnt}(d)} - 1$.**

[CF 803F Coprime Subsequences](https://codeforces.com/problemset/problem/803/F)

1. **Statement**: an array of $n$ positive integers; count the non-empty subsequences with $\gcd$ 1, modulo $10^9 + 7$. Different index sets count as different subsequences ($n \le 10^5$, $a_i \le 10^5$).
   - **Samples**: `1 2 3` gives `5`; `1 1 1 1` gives `15`; `1 3 5 15 3 105 35` gives `100`.
2. **Idea**
   - **Exact value $f(d)$**: the number of non-empty subsequences with $\gcd$ exactly $d$; the answer is $f(1)$.
   - **Relaxed value $g(d)$**: the number of non-empty subsequences whose elements are all multiples of $d$. The array has $\mathrm{cnt}(d)$ multiples of $d$, so $g(d) = 2^{\mathrm{cnt}(d)} - 1$.
   - **Invert**: $g(d) = \sum_{d \mid d'} f(d')$, and the multiple form gives $f(1) = \sum_d \mu(d) (2^{\mathrm{cnt}(d)} - 1)$. Get $\mathrm{cnt}$ over the value range as in 1.5 point 7.
     - **Check sample 1**: $\mathrm{cnt}(1), \mathrm{cnt}(2), \mathrm{cnt}(3) = 3, 1, 1$, so $7 - 1 - 1 = 5$.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(V \log V)$.
   - **Alternative**: subtract from the top down as in 1.3 point 3, $f(d) = g(d) - \sum_{k \ge 2} f(kd)$, same complexity, no $\mu$.
   - **Normalise at the end**: `ans` can be negative because $\mu$ is.

### 2.3 Sum of Pairwise lcm in an Array: AGC038 C

**The pattern is "sum of pairwise lcm or gcd over an array": count over the value range, and merge the $1/\gcd$ in $\operatorname{lcm} = ab / \gcd$ into one convolution with 1.5 point 4.**

[AtCoder AGC038 C LCMs](https://atcoder.jp/contests/agc038/tasks/agc038_c)

1. **Statement**: an array $A$ of length $N$; compute $\sum_{i < j} \operatorname{lcm}(A_i, A_j)$ modulo 998244353 ($N \le 2 \times 10^5$, $A_i \le 10^6$).
   - **Samples**: `2 4 6` gives `22`; `1 2 3 4 6 8 12 12` gives `313`.
2. **Idea**
   - **First all ordered pairs**: let $S = \sum_{i, j} \operatorname{lcm}(A_i, A_j)$; the diagonal is $\sum A_i$, and the answer is $(S - \sum A_i) / 2$ (1.5 point 6).
   - **Exact and relaxed values**: $f(d) = \sum_{\gcd(A_i, A_j) = d} A_i A_j$, relaxed to $g(d) = \sum_{d \mid A_i, \, d \mid A_j} A_i A_j = \left( \sum_{d \mid A_i} A_i \right)^2$, counted over values in $O(V \log V)$.
   - **Invert, then merge**: $S = \sum_d \frac{1}{d} f(d) = \sum_d \frac{1}{d} \sum_k \mu(k) g(dk)$. With $T = dk$:

     $$S = \sum_{T} g(T) \, c(T), \qquad c(T) = \sum_{d \mid T} \frac{1}{d} \, \mu\!\left(\frac{T}{d}\right).$$

     $c$ is the convolution of $\frac{1}{\mathrm{id}}$ with $\mu$, precomputed as in 1.2 point 3, with $1/d$ as a modular inverse (the linear recurrence in N2 1.2).
     - **Check sample 1**: $\operatorname{lcm}(2, 4) + \operatorname{lcm}(2, 6) + \operatorname{lcm}(4, 6) = 4 + 6 + 12 = 22$.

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

3. **Complexity and pitfalls**
   - **Complexity**: the convolution and the value counts are both $O(V \log V)$ with $V = 10^6$.
   - **Divide by the gcd and by 2 through inverses**: the modulus is prime, so use N2 1.2.
   - **`c` holds negative values**: reducing after every addition keeps it in $(-P, P)$; add $P$ and reduce before use.

### 2.4 Divisor Count of a Product: Luogu P3327

**The pattern is "a function applied to the product $ij$": first split it with an identity into sums over divisors of $i$ and $j$ separately, then expand as in 1.5 point 2.**

[Luogu P3327 [SDOI2015] Divisor-count sum](https://www.luogu.com.cn/problem/P3327)

1. **Statement**: $d(x)$ is the number of divisors of $x$; for $T$ queries, compute $\sum_{i=1}^{n} \sum_{j=1}^{m} d(ij)$ ($1 \le T, n, m \le 5 \times 10^4$).
   - **Sample**: input `2` / `7 4` / `5 6`, output `110`, `121`.
2. **Idea**
   - **Split $d(ij)$**: $d(ij) = \sum_{a \mid i} \sum_{b \mid j} [\gcd(a, b) = 1]$. For each prime $p$ with exponents $e$ in $i$ and $f$ in $j$, a divisor of $ij$ has one of $e + f + 1$ exponents $c$ at $p$. For $c \le e$ let $a$ take $p^c$ and $b$ no $p$; for $c > e$ let $a$ take no $p$ and $b$ take $p^{c-e}$. Each divisor then matches exactly one coprime pair $(a, b)$.
   - **Expand and swap**:

     $$\sum_{i \le n} \sum_{j \le m} d(ij) = \sum_k \mu(k) \, D\!\left(\left\lfloor \frac{n}{k} \right\rfloor\right) D\!\left(\left\lfloor \frac{m}{k} \right\rfloor\right), \qquad D(t) = \sum_{x \le t} d(x).$$

   - **Why the inner part is $D$**: for fixed $k$, $\sum_{i \le n}$ counts pairs $(i, a)$ with $k \mid a \mid i$. Writing $a = k a'$, each $a'$ has $\lfloor n/(ka') \rfloor$ values of $i$, so the inner sum is $\sum_{a' \le n/k} \lfloor (n/k)/a' \rfloor$. That is $D(\lfloor n/k \rfloor)$: counting $\sum_{x \le t} d(x)$ by divisor $a'$, each $a'$ has $\lfloor t/a' \rfloor$ multiples.
   - **Sieve prefix sums of $\mu$ and $d$, and block over both quotients per query**.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(N)$ preprocessing, $O(\sqrt n + \sqrt m)$ per query.
   - **The answer needs `long long`**: $D(5 \times 10^4)$ is about $5 \times 10^5$, and the product of two of them, summed, exceeds `int`.

### 2.5 Two Levels of Blocks: Luogu P1829

**The pattern is "a double sum of lcm": enumerate the gcd outside, the inside is "sum of products over coprime pairs", and both levels are blocked.**

[Luogu P1829 [National Team Mutual Test 2010] Crash's number table](https://www.luogu.com.cn/problem/P1829)

1. **Statement**: compute $\sum_{i=1}^{n} \sum_{j=1}^{m} \operatorname{lcm}(i, j)$ modulo 20101009 ($n, m \le 10^7$, 500 MB memory).
   - **Sample**: input `4 5`, output `122`.
2. **Idea**
   - **Enumerate the gcd outside (1.5 point 3)**: $\operatorname{lcm}(i, j) = ij/\gcd(i, j)$; with $i = di'$, $j = dj'$:

     $$\sum_{i \le n} \sum_{j \le m} \operatorname{lcm}(i, j) = \sum_d d \cdot h\!\left(\left\lfloor \frac{n}{d} \right\rfloor, \left\lfloor \frac{m}{d} \right\rfloor\right), \qquad h(x, y) = \sum_{i \le x} \sum_{j \le y} [\gcd(i, j) = 1] \, ij.$$

   - **Expand the inside (1.5 point 2)**: replace $[\gcd(i, j) = 1]$ by $\sum_{k \mid i, \, k \mid j} \mu(k)$, then write $i = k i''$, $j = k j''$, so the product $ij$ gains a factor $k^2$:

     $$h(x, y) = \sum_k \mu(k) \, k^2 \, S\!\left(\left\lfloor \frac{x}{k} \right\rfloor\right) S\!\left(\left\lfloor \frac{y}{k} \right\rfloor\right), \qquad S(t) = \frac{t(t+1)}{2}.$$

   - **Block both levels**: the outer level blocks over $d$, with $S(r) - S(l-1)$ as the sum of $d$ over a block. Each block calls $h$ once, which blocks over $k$ using prefix sums of $\mu(k) k^2$.
   - **Set the template's `N` to $10^7 + 1$**: only `spf` and `mu` are used, so the other three arrays can go.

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

3. **Complexity and pitfalls**
   - **Complexity**: the outer level has $O(\sqrt n)$ blocks, and $h$ for block $l$ costs $O(\sqrt{n/l})$, $O(n^{3/4})$ in total. Preprocessing is $O(N)$.
   - **Memory**: the template's `spf` and `mu` take 40 MB each, and the 64-bit `pre` 80 MB.
   - **Intermediate values can be negative**: differences of `pre` and $\mu$ itself can be, so normalise at the end.

### 2.6 Convolving a Multiplicative Function with 1 Repeatedly: CF 757E

**The pattern is "a function defined by a divisor recurrence over many rounds": recognise each round as convolving with $\mathbf{1}$, which keeps it multiplicative, so only prime-power values matter. When those depend only on the exponent, precompute them once for all primes.**

[CF 757E Bash Plays with Functions](https://codeforces.com/problemset/problem/757/E)

1. **Statement**: $f_0(n)$ is the number of ordered pairs $(p, q)$ with $pq = n$ and $\gcd(p, q) = 1$, and $f_{r+1}(n) = \sum_{uv = n} \frac{f_r(u) + f_r(v)}{2}$. Answer $q$ queries for $f_r(n) \bmod (10^9 + 7)$ ($q \le 10^6$, $0 \le r \le 10^6$, $1 \le n \le 10^6$).
   - **Sample**: queries `0 30`, `1 25`, `3 65`, `2 5`, `4 48`, output `8`, `5`, `25`, `4`, `630`.
2. **Idea**
   - **$f_0(n) = 2^{\omega(n)}$**: $\omega(n)$ is the number of distinct prime factors of $n$. Each prime's full power goes entirely to $p$ or entirely to $q$. It is multiplicative.
   - **Each round convolves with $\mathbf{1}$**: both $(u, v)$ and $(v, u)$ appear in the sum, so the two halves combine into $\sum_{d \mid n} f_r(d)$. Hence $f_{r+1} = f_r * \mathbf{1}$, still multiplicative.
   - **Prime-power values depend only on the exponent**: $f_0(p^e) = 2$ for $e \ge 1$, and $f_{r+1}(p^e) = \sum_{i \le e} f_r(p^i)$. With $F[r][e] = f_r(p^e)$ this is $F[r][e] = F[r][e-1] + F[r-1][e]$.
   - **Queries**: factor $n$ with `spf` and multiply the $F[r][e]$.
     - **Check sample 2**: $25 = 5^2$, and $f_1(5^2) = 1 + 2 + 2 = 5$.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(R \cdot 20)$ preprocessing, $O(\log n)$ per query.
   - **Exponents up to 19 suffice**: $2^{20} > 10^6$.
   - **Keep the table 32-bit**: $10^6 \times 20$ numbers take 80 MB at 32 bits. Two values below the modulus sum to less than $2^{31}$, so the addition does not overflow.

## 3. Pitfalls in the Arithmetic

1. **Blocks**
   - **With two quotients, take the min of the right ends and loop to $\min(n, m)$**: watching only one lets the other change inside a block.
   - **$\lfloor \lfloor n/k \rfloor / d \rfloor = \lfloor n/(kd) \rfloor$**: derivations use the right side, code divides by $k$ first and then blocks; the two agree.
2. **Signs and moduli**
   - **$\mu$ is negative**: sums involving $\mu$ go negative under the modulus, so normalise before printing.
   - **Product overflow**: $\lfloor n/d \rfloor^2$ times a prefix sum needs reducing first once $n$ reaches $10^7$.
3. **Memory of the linear sieve**
   - **A 64-bit array of size $10^7$ is 80 MB**: keep sieved function values 32-bit and choose the prefix sums' width by their range.
4. **Value range versus count**
   - **For array problems, size arrays by the value range**: $d$ in $\mathrm{cnt}(d)$ runs to the maximum value $V$, not to the array length $n$.

## Practice

Each problem lists the section it uses.

**Core**

1. [Luogu P3455 ZAP-Queries](https://www.luogu.com.cn/problem/P3455): 2.1.
2. [CF 803F Coprime Subsequences](https://codeforces.com/problemset/problem/803/F): 2.2.
3. [AtCoder AGC038 C LCMs](https://atcoder.jp/contests/agc038/tasks/agc038_c): 2.3.
4. [Luogu P3327 Divisor-count sum](https://www.luogu.com.cn/problem/P3327): 2.4.
5. [Luogu P1829 Crash's number table](https://www.luogu.com.cn/problem/P1829): 2.5.
6. [CF 757E Bash Plays with Functions](https://codeforces.com/problemset/problem/757/E): 2.6.

**Optional**

7. [Luogu P2522 [HAOI2011] Problem b](https://www.luogu.com.cn/problem/P2522): lower bounds for $x$ and $y$ other than 1; split into four copies of 2.1 with 2D prefix-sum inclusion–exclusion.
8. [Luogu P2257 YY's GCD](https://www.luogu.com.cn/problem/P2257): the gcd must be prime; in 1.5 point 4, $f$ is "is prime", and $f * \mu$ is precomputed with a sieve.
9. [SPOJ LCMSUM](https://www.spoj.com/problems/LCMSUM/): $\sum_{i \le n} \operatorname{lcm}(i, n) = \frac{n}{2} \left( 1 + \sum_{d \mid n} d \, \varphi(d) \right)$, derived with 1.5 points 5 and 6.
10. [CF 2176F Omega Numbers](https://codeforces.com/problemset/problem/2176/F): $\omega(a_i a_j) = \omega(a_i) + \omega(a_j) - \omega(\gcd(a_i, a_j))$. Count by multiples of the gcd, bucketed by the value of $\omega$, then subtract from the top down as in 1.3 point 3.

## Connections

- The coprime pairs of [C0](/algo/c0-contest-math-overview/) 2.3, the Möbius inversion of 2.5 and the gcd sum of Example 1 in 2.6 are all sections 1.3 to 1.5 here.
- The harmonic series of [N1](/algo/n1-number-theory-facts/) 1.4 is where the $O(V \log V)$ of 1.2 point 3 and 1.5 point 7 comes from.
- When $n$ reaches $10^{10}$, a linear sieve no longer fits, and prefix sums of $\mu$ and $\varphi$ switch to Du's sieve, see [N4](/algo/n4-large-n-sieves/).
- "Trading exactly for multiples" in 1.3 is the same idea as binomial inversion in [K1](/algo/k1-binomial-coefficients/) and C0 2.5: when the exact value is hard, count a relaxed one and invert along the partial order.
