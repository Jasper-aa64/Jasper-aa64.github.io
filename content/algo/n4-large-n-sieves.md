---
title: "N4: n Beyond 1e10: Du's Sieve, Min_25, Pollard Rho"
date: 2026-12-02
slug: "n4-large-n-sieves"
categories: [Number Theory]
tags: [math, number-theory, du-sieve, min25, pollard-rho, miller-rabin, cipolla]
description: "A linear sieve stops around 1e7. For prefix sums of multiplicative functions up to 1e10, Du's sieve picks a helper g and recurses on ⌊n/d⌋ through a convolution in O(n^{2/3}); Min_25 first sums over primes by simulating the sieve of Eratosthenes, then adds composites back by smallest prime factor, in O(n^{3/4}/log n). Miller-Rabin tests numbers up to 1e18 for primality and Pollard rho factors them; Cipolla takes square roots modulo a prime. All of these are used as black boxes: know the interface, the complexity and when to reach for them. Problems: Luogu P4213, P3768, P5325, P4718, P5491."
weight: 21
math: true
toc: true
---
The derivations in [N3](/algo/n3-mobius-inversion/) all end with a prefix sum such as $\sum_{d \le n} \mu(d)$ or $\sum_{d \le n} \varphi(d)$. A linear sieve only precomputes up to about $10^7$; beyond that you need other tools:

- **Du's sieve**: pair a multiplicative $f$ with a helper $g$ so that prefix sums of $f * g$ and of $g$ have closed forms, and get prefix sums of $f$ in $O(n^{2/3})$.
- **Min_25 sieve**: for multiplicative functions that are low-degree polynomials at primes and easy at prime powers, in $O(n^{3/4} / \log n)$.
- **Miller-Rabin and Pollard rho**: test numbers up to $10^{18}$ for primality and factor them.
- **Cipolla**: solve $x^2 \equiv a \pmod p$.

In contests these are black boxes: know the interface, the complexity and when to reach for them, and paste the template. The theory here goes only as far as needed to read the templates.

## 1. Tools: Interface, Complexity, Theory

### 1.1 Du's Sieve: Prefix Sums of Multiplicative Functions

**To get $S(n) = \sum_{i \le n} f(i)$, find a $g$ such that prefix sums of $f * g$ and of $g$ are both $O(1)$. Then $g(1) S(n) = \sum_{i \le n} (f * g)(i) - \sum_{d=2}^{n} g(d) \, S(\lfloor n/d \rfloor)$.**

1. **Where the recurrence comes from**
   - **Swap the sums**:

     $$\sum_{i \le n} (f * g)(i) = \sum_{i \le n} \sum_{d \mid i} g(d) \, f\!\left(\frac{i}{d}\right) = \sum_{d \le n} g(d) \sum_{k \le n/d} f(k) = \sum_{d \le n} g(d) \, S\!\left(\left\lfloor \frac{n}{d} \right\rfloor\right).$$

     The second step enumerates $d$ first, and $k$ in $i = dk$ runs up to $\lfloor n/d \rfloor$ ([C0](/algo/c0-contest-math-overview/) 2.2). Moving the $d = 1$ term to the left gives the formula above.
   - **Block the right side**: prefix sums of $g$ have a closed form, and the $d$ with equal $\lfloor n/d \rfloor$ go together (N3 1.4).
2. **Choosing $g$**
   - **$f = \mu$**: take $g = \mathbf{1}$; $\mu * \mathbf{1} = \varepsilon$, so $S(n) = 1 - \sum_{d \ge 2} S(\lfloor n/d \rfloor)$.
   - **$f = \varphi$**: take $g = \mathbf{1}$; $\varphi * \mathbf{1} = \mathrm{id}$, so $S(n) = \frac{n(n+1)}{2} - \sum_{d \ge 2} S(\lfloor n/d \rfloor)$.
   - **$f = \varphi \cdot \mathrm{id}^k$**: take $g = \mathrm{id}^k$. $\sum_{d \mid n} \varphi(d) d^k (n/d)^k = n^k \sum_{d \mid n} \varphi(d) = n^{k+1}$, so the convolution depends only on $n$ and its prefix sum is a power sum (2.2).
   - **How to find $g$**: make the factors of $d$ and $n/d$ in the convolution combine into something depending only on $n$, so its prefix sum has a formula.
3. **Complexity**
   - **Only values of the form $\lfloor n/d \rfloor$ appear**: $\lfloor \lfloor n/a \rfloor / b \rfloor = \lfloor n/(ab) \rfloor$, so every recursive argument is a quotient of $n$, and there are $O(\sqrt n)$ of them. A hash map remembers them, so each is computed once.
   - **Sieve the small part**: look up the first $N \approx n^{2/3}$ values in a table, for $O(n^{2/3})$ in total. Without the table it is $O(n^{3/4})$.
   - **Small values must come from the table, not only the hash map**: the map stores only values above $N$. Without the table, small values are recomputed again and again in different branches, and the program times out.
   - **Template**: 2.1 and 2.2 are appended to this block; set `N` to about $n^{2/3}$, adjusted for memory.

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

   - **`getMu` and `getPhi` are the first two lines of point 2**: the range sum of $g = \mathbf{1}$ is just the range length `r - l + 1`.
   - **`n * (n + 1) / 2` without a modulus**: it stays within `long long` only for $n < 2^{31}$. Under a modulus, reduce each factor first and multiply by an inverse (2.2).

### 1.2 Min_25 Sieve: Multiplicative Functions Easy at Primes

**$f$ is multiplicative, $f(p)$ is a low-degree polynomial in $p$, and $f(p^e)$ is direct to compute. Two steps: for each $\lfloor n/i \rfloor$, sum $f$ over the primes up to it, then add composites back by smallest prime factor.**

1. **Step one: sum over primes only**
   - **What to compute**: for each $w = \lfloor n/i \rfloor$ ($O(\sqrt n)$ of them), $G(w) = \sum_{p \le w} p^t$. $f(p)$ is a combination of a few $p^t$, each degree computed separately and then combined.
   - **Simulate the sieve of Eratosthenes**: start by treating all of $2$ to $w$ as prime, $G(w) = \sum_{x=2}^{w} x^t$ from a power-sum formula. Then sieve with each prime $p \le \sqrt n$ in order: for $w \ge p^2$,

     $$G(w) \mathrel{-}= p^t \left( G(\lfloor w/p \rfloor) - G(p - 1) \right).$$

   - **Why subtract that**: sieving with $p$ removes composites $px$ whose smallest prime factor is $p$, with $x \le w/p$ and no prime factor of $x$ below $p$. Before sieving with $p$, what remains on the table is exactly the primes and the composites with smallest prime factor $\ge p$. $G(\lfloor w/p \rfloor) - G(p-1)$ is the part of those remaining numbers that is $\ge p$, and multiplying by $p^t$ gives the weight to remove.
   - **No change for $w < p^2$**: $px \le w$ with $x \ge p$ needs $w \ge p^2$.
2. **Step two: recurse on the smallest prime factor**
   - **Definition**: $S(x, j)$ is the sum of $f$ over numbers in $2$ to $x$ whose smallest prime factor exceeds $p_j$; the answer is $S(n, 0) + f(1)$.
   - **Recursion**: the prime part comes from step one, and the composite part enumerates the smallest prime factor $p_k$ and its exponent $e$:

     $$S(x, j) = \sum_{p_j < p \le x} f(p) + \sum_{k > j, \, p_k^2 \le x} \ \sum_{e \ge 1, \, p_k^{e+1} \le x} \left( f(p_k^e) \, S\!\left(\left\lfloor \frac{x}{p_k^e} \right\rfloor, k\right) + f(p_k^{e+1}) \right).$$

     The first term is $p_k^e$ times a number with a larger smallest prime factor; the second is the pure prime power $p_k^{e+1}$.
   - **No memoisation**: plain recursion has the same order of cost as step one.
3. **Complexity**: $O(n^{3/4} / \log n)$, for $n$ up to $10^{10}$ or $10^{11}$. The code is in 2.3.

### 1.3 Miller-Rabin and Pollard Rho: Primality and Factoring

**Miller-Rabin with 12 fixed bases decides primality of any 64-bit integer deterministically. Pollard rho finds a non-trivial factor of a composite in expected $O(n^{1/4})$, and recursion finishes the factorisation.**

1. **Miller-Rabin**
   - **Basis**: for an odd prime $p$, $x^2 \equiv 1 \pmod p$ has only the solutions $x \equiv \pm 1$; add Fermat's little theorem.
   - **Method**: write $n - 1 = d \cdot 2^s$ with $d$ odd. For a base $a$, compute $a^d$ and square it $s - 1$ more times. If it starts at 1 or hits $n - 1$ along the way, the base passes. Otherwise $n$ is certainly composite.
   - **Use the first 12 primes as bases** (2 to 37): deterministic for every 64-bit integer.
2. **Pollard rho**
   - **Idea**: take the pseudo-random sequence $x_{k+1} = x_k^2 + c \bmod n$. For a prime factor $p$ of $n$, the sequence modulo $p$ repeats within $O(\sqrt p)$ steps (birthday paradox), and at a repeat $\gcd(|x_i - x_j|, n)$ is a multiple of $p$. Since $p \le \sqrt n$, that is expected $O(n^{1/4})$ steps.
   - **Speed-up**: take a gcd only every 128 steps, multiplying the $|x_i - x_j|$ together in between, and find the cycle with Brent's doubling.
   - **Factoring**: keep primes as they are; otherwise find a factor $d$ with rho and recurse on $d$ and $n/d$.
3. **Template**: a separate file; 2.4 and 2.5 are appended to it.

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

   - **Call `rho` only on composites**: on a prime it never finds a factor.
   - **When `g == n`, back up and go one step at a time**: the 128 multiplied steps happened to include every prime factor of $n$, so replay that stretch from its start `ys` with a gcd at every step. If it is still $n$, retry with a new $c$.
   - **`factor` does not sort its output**: `sort` first if you need the factors in order.

### 1.4 Cipolla: Square Roots Modulo a Prime

**To solve $x^2 \equiv a \pmod p$ for an odd prime $p$: decide solvability with Euler's criterion, then run one fast power in $\mathbb{F}_p(\sqrt{r^2 - a})$.**

1. **Solvability**: for $a \not\equiv 0$, $a^{(p-1)/2} \equiv 1$ means two solutions and $\equiv -1$ means none (Euler's criterion). For $a \equiv 0$ the only solution is $x = 0$.
2. **Finding the root**
   - **Pick an $r$**: choose $r$ at random until $\omega^2 = r^2 - a$ is a non-square. Half of all $r$ work, so about 2 tries are expected.
   - **Exponentiate in the extension**: write numbers as $u + v\omega$ and multiply using $\omega^2 = r^2 - a$. $(r + \omega)^{(p+1)/2}$ has zero $\omega$ part, and its real part is one solution $x$; the other is $p - x$.
   - **Complexity**: $O(\log p)$.
3. **Template**: appended to 1.3, using its `power`.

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

   - **$-1$ means no solution**: the other root is $P - x$, and for $x = 0$ the two coincide.
   - **No overflow**: with $P \le 10^9 + 9$, a product of two values below $P$ is about $10^{18}$, and the sum of two such terms still fits in `long long`.

## 2. Uses: Problem Types

### 2.1 Prefix Sums of μ and φ: Luogu P4213

**The pattern is "$\sum \mu$ and $\sum \varphi$ for $n$ up to $2^{31}$": exactly the template of 1.1. It is also the last step of N3's formulas when $n$ is large.**

[Luogu P4213 Template: Du's sieve](https://www.luogu.com.cn/problem/P4213)

1. **Statement**: $T$ queries, each with $n$; print $\sum_{i \le n} \varphi(i)$ and $\sum_{i \le n} \mu(i)$ ($T \le 10$, $1 \le n < 2^{31}$).
   - **Sample**: $n = 1, 2, 8, 13, 30, 2333$ give `1 1`, `2 0`, `22 -2`, `58 -3`, `278 -3`, `1655470 2`.
2. **Idea**
   - **Call `getPhi` and `getMu` from 1.1 directly**: the hash maps persist across queries, so later queries reuse earlier values.
     - **Check $n = 8$**: $\varphi(1..8) = 1, 1, 2, 2, 4, 2, 6, 4$ sum to 22; $\mu(1..8) = 1, -1, -1, 0, -1, 1, -1, 0$ sum to $-2$.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(N)$ preprocessing, $O(n^{2/3})$ per query.
   - **$\sum \varphi$ reaches $1.4 \times 10^{18}$**: it needs `long long`, and $n(n+1)/2$ does not overflow yet for $n < 2^{31}$.
   - **Loop variables must be `long long`**: with $n$ near $2^{31}$, `r + 1` exceeds `int`.

### 2.2 A Different Helper Function: Luogu P3768

**The pattern is "the prefix sum N3 leaves you with is not $\mu$ or $\varphi$ itself": pair it with a $g$ whose convolution has a prefix-sum formula, then run Du's sieve.**

[Luogu P3768 A simple math problem](https://www.luogu.com.cn/problem/P3768)

1. **Statement**: compute $\sum_{i=1}^{n} \sum_{j=1}^{n} ij \gcd(i, j) \bmod p$ ($n \le 10^{10}$, $5 \times 10^8 \le p \le 1.1 \times 10^9$, $p$ prime). The input order is `p n`.
   - **Sample**: input `998244353 2000`, output `883968974`.
2. **Idea**
   - **Expand the gcd with $\varphi$ and swap the sums (N3 1.5)**:

     $$\sum_{i, j \le n} ij \gcd(i, j) = \sum_{d} \varphi(d) \sum_{d \mid i, \, d \mid j} ij = \sum_d \varphi(d) \, d^2 \left( \sum_{k \le n/d} k \right)^2.$$

   - **Block the outer sum**: $\left( \sum_{k \le t} k \right)^2 = \sum_{k \le t} k^3$ has a formula. What remains is the prefix sum of $f(d) = \varphi(d) d^2$ at $O(\sqrt n)$ points.
   - **Pair with $g = \mathrm{id}^2$**: by 1.1 point 2, $f * g = \mathrm{id}^3$. $\sum_{i \le n} i^3 = \left( \frac{n(n+1)}{2} \right)^2$ and $\sum_{i \le n} i^2 = \frac{n(n+1)(2n+1)}{6}$ both have formulas.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(n^{2/3})$. The $r$ used by the outer blocks are also quotients of $n$ and share the hash map with the recursion.
   - **Reduce before multiplying**: with $n$ up to $10^{10}$, $n(n+1)$ overflows unreduced.
   - **Precompute `inv2` and `inv6`**: recomputing the inverse inside `s2` and `s3` adds a $\log$ factor and may time out.

### 2.3 The Min_25 Template: Luogu P5325

**The pattern is "a multiplicative function given in closed form at prime powers, prefix sum up to $10^{10}$": split $f(p)$ into powers of $p$, sieve each in step one, and recurse in step two.**

[Luogu P5325 Template: Min_25 sieve](https://www.luogu.com.cn/problem/P5325)

1. **Statement**: a multiplicative $f$ with $f(p^k) = p^k (p^k - 1)$; compute $\sum_{i=1}^{n} f(i) \bmod (10^9 + 7)$ ($n \le 10^{10}$).
   - **Samples**: `10` gives `263`; `1000000000` gives `710164413`.
2. **Idea**
   - **$f(p) = p^2 - p$**: step one sieves $t = 1$ and $t = 2$ separately, giving $\sum_{p \le w} p$ and $\sum_{p \le w} p^2$, whose difference is the sum of $f$ over primes.
   - **Step two recurses as in 1.2 point 2**: $f(p^e)$ straight from the definition.
   - **Storage**: all $w = \lfloor n/i \rfloor$ go into `w` in decreasing order. Indices for $w \le \sqrt n$ live in `id1[w]` and for $w > \sqrt n$ in `id2[n / w]`, so both arrays have size $\sqrt n$.
     - **Check sample 1**: $f(1..10) = 1, 2, 6, 12, 20, 12, 42, 56, 72, 40$, summing to 263.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(n^{3/4} / \log n)$, on the order of $10^8$ simple operations for $n = 10^{10}$.
   - **`p[0] = 1` is a placeholder**: $S(n, 0)$ means no bound on the smallest prime factor, with `sp1[0] = sp2[0] = 0`.
   - **$p^2$ stays below $10^{10}$**: `q * q` fits in `long long`, but reduce `q * q % MOD` before multiplying by anything else.
   - **Subtract 1 from the initial values**: power sums start at 1, which is not prime.

### 2.4 Primality and Factoring of Large Numbers: Luogu P4718

**The pattern is "numbers up to $10^{18}$, test for primality or find prime factors": call `isPrime` and `factor` from 1.3 directly.**

[Luogu P4718 Template: Pollard-Rho](https://www.luogu.com.cn/problem/P4718)

1. **Statement**: $T$ numbers ($T \le 350$, $2 \le n \le 10^{18}$); print `Prime` for a prime, otherwise its largest prime factor.
   - **Sample**: `2`, `13`, `134`, `8897`, `1234567654321`, `1000000000000` give `Prime`, `Prime`, `67`, `41`, `4649`, `5`.
2. **Idea**
   - **Print primes directly; factor composites and take the largest**.
     - **Check**: $134 = 2 \cdot 67$ and $8897 = 7 \cdot 31 \cdot 41$.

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

3. **Complexity and pitfalls**
   - **Complexity**: expected $O(n^{1/4} \log n)$ per number.
   - **Multiply through `__int128` everywhere**: a product of two numbers near $10^{18}$ does not fit in `long long`.

### 2.5 Square Roots Modulo a Prime: Luogu P5491

**The pattern is "the equation has an $x^2$ and the modulus is an odd prime": decide solvability, and give both roots if there are any.**

[Luogu P5491 Template: quadratic residues](https://www.luogu.com.cn/problem/P5491)

1. **Statement**: $T$ cases ($T \le 10^4$), each with $N$ and an odd prime $p$ ($0 \le N < p \le 10^9 + 9$); solve $x^2 \equiv N \pmod p$. Print all solutions in increasing order, only once if the two coincide, or `Hola!` if there are none.
   - **Sample**: `5 1000000009` gives `383008016 616991993`; `4 1000000009` gives `2 1000000007`; `0 19260817` gives `0`.
2. **Idea**
   - **Call `sqrtMod` from 1.4**: it returns one root $x$, and the other is $p - x$.
     - **Check sample 2**: the square roots of 4 are $2$ and $-2 \equiv 1000000007$.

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

3. **Complexity and pitfalls**
   - **Complexity**: expected $O(\log p)$ per case.
   - **$N = 0$ has a single root**: `sqrtMod` returns 0, and $p - 0$ modulo $p$ is still 0, so it is printed once.

## 3. Pitfalls in the Arithmetic

1. **Du's sieve**
   - **Sieve a large enough prefix**: $N$ around $n^{2/3}$; too small is slow, too large costs memory.
   - **Keep the hash maps across queries**: the same quotients of $n$ come up again and again.
2. **Moduli and overflow**
   - **Reduce before multiplying once $n$ reaches $10^{10}$**: $n(n+1)(2n+1)$ overflows unreduced.
   - **Divide by 2 and 6 through inverses**: the modulus is prime; precompute them.
3. **Min_25**
   - **Do not mix the two index arrays**: $w \le \sqrt n$ uses `id1[w]`, $w > \sqrt n$ uses `id2[n / w]`.
4. **Pollard rho**
   - **Call `rho` only on composites**: filter primes with `isPrime` first.
   - **A fixed seed is fine**: rho's randomness only affects speed, not correctness.

## Practice

Each problem lists the section it uses.

**Core**

1. [Luogu P4213 Template: Du's sieve](https://www.luogu.com.cn/problem/P4213): 2.1.
2. [Luogu P3768 A simple math problem](https://www.luogu.com.cn/problem/P3768): 2.2.
3. [Luogu P5325 Template: Min_25 sieve](https://www.luogu.com.cn/problem/P5325): 2.3.
4. [Luogu P4718 Template: Pollard-Rho](https://www.luogu.com.cn/problem/P4718): 2.4.
5. [Luogu P5491 Template: quadratic residues](https://www.luogu.com.cn/problem/P5491): 2.5.

**Optional**

6. [51Nod 1237 Sum of gcd V3](https://vjudge.net/problem/51Nod-1237): $\sum_{i, j \le n} \gcd(i, j) = \sum_d \varphi(d) \lfloor n/d \rfloor^2$ with $n$ up to $10^{10}$; the prefix sums of $\varphi$ come from 2.1.
7. [LOJ 6053 A simple function](https://loj.ac/p/6053): $f(p^c) = p \oplus c$. For odd primes $f(p) = p - 1$ and for $p = 2$ it is 3, so step one sieves $\sum p$ and the prime count, then corrects for 2.
8. [PTA Ladder L3-030 Kelian's easy problem](https://pintia.cn/problem-sets/994805046380707840/exam/problems/type/7?problemSetProblemId=1386335159927652366): the expected length becomes $M(n) - n \sum_{d \ge 2} \frac{\mu(d)}{n - \lfloor n/d \rfloor}$, summed in blocks with prefix sums of $\mu$. $n$ goes to $10^{11}$ and the modulus to $10^{12}$, so multiply through `__int128`.

## Connections

- The recurrence in 1.1 is a direct application of swapping sums in [C0](/algo/c0-contest-math-overview/) 2.2, and the convolution identities it uses are in [N3](/algo/n3-mobius-inversion/) 1.2.
- N3's formulas end in prefix sums of $\mu$, $\varphi$ or $f * \mu$; when $n$ reaches $10^{10}$, 1.1 or 1.2 here finishes them.
- The fast power in 1.3 is the one from [N2](/algo/n2-congruences-inverses-crt/) 1.1, with the multiplication switched to `__int128`.
- Euler's criterion in 1.4 follows from Euler's theorem in N2 1.3: $a^{p-1} \equiv 1$, so $a^{(p-1)/2}$ can only be $\pm 1$.
