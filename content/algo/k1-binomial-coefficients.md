---
title: "K1: Binomial Coefficients"
date: 2026-12-02
slug: "k1-binomial-coefficients"
categories: [Combinatorics]
tags: [math, combinatorics, binomial, hockey-stick, stars-and-bars]
description: "Almost every derivation ends in binomial coefficients. With a large prime modulus, precompute factorials and inverse factorials and get each binomial in O(1); with a small prime use Lucas, with a composite modulus use Pascal's triangle or falling factorials. Vandermonde's convolution, the hockey-stick identity, two-step choice and absorption collapse one layer of a sum into a single binomial, because both sides count the same choices. Stars and bars turns the number of solutions of a linear equation into a binomial, with inclusion-exclusion for upper bounds. Examples: CF 300C enumerate one quantity, CF 869C multiply independent groups, CF 1312D choose in steps, CF 991E multiset permutations, CF 140E arbitrary modulus, CF 2127F swap the sums and collapse an interval with the hockey stick."
weight: 21
math: true
toc: true
---
Almost every derivation ends in binomial coefficients, and there are three hurdles:

- **Computing them**: with a large prime modulus, precompute factorials and inverse factorials, and every binomial is then $O(1)$; with a small prime or a composite modulus, switch to Lucas's theorem, Pascal's triangle or falling factorials.
- **Collapsing sums**: one layer of a sum of binomials usually collapses into a single binomial through Vandermonde's convolution, the hockey-stick identity and a few others. Most derivations in Section 2 of [C0](/algo/c0-contest-math-overview/) end here.
- **Building the model**: the number of solutions of a linear equation (stars and bars), independent groups multiplied together, multiset permutations; these models should be recognised at a glance.

Inclusion–exclusion and binomial inversion are in 2.3 and 2.5 of C0; this post uses them only once, for stars and bars with upper bounds.

## 1. Binomial Coefficients: Computing and Collapsing

### 1.1 Definition and Three Recurrences

**$\binom{n}{m}$ is the number of ways to choose $m$ of $n$ distinct elements. It is defined to be 0 when $m < 0$ or $m > n$, so derivations need no separate boundary cases.**

1. **Three recurrences, each a way of counting**
   - **Pascal's triangle $\binom{n}{m} = \binom{n-1}{m-1} + \binom{n-1}{m}$**: look at whether the last element is chosen. It uses only addition, so it works for any modulus.
   - **Absorption $m \binom{n}{m} = n \binom{n-1}{m-1}$**: both sides count "choose $m$ people and name one of them leader"; the left chooses the people first, the right names the leader first and then adds $m - 1$ others. Use it to remove an $i$ in a sum containing $i \binom{n}{i}$.
   - **Neighbouring terms $\binom{n}{m} = \frac{n-m+1}{m} \binom{n}{m-1}$**: with $n$ fixed, step $m$ upward one term at a time; useful when $n$ is huge and $m$ is small.
2. **Sums that come from the binomial theorem**
   - **The theorem**: $(a+b)^n = \sum_k \binom{n}{k} a^k b^{n-k}$. Expanding picks $a$ or $b$ from each bracket, and there are $\binom{n}{k}$ ways to pick $a$ exactly $k$ times.
   - **Total**: $\sum_i \binom{n}{i} = 2^n$, from $a = b = 1$.
   - **Alternating sum**: $\sum_i (-1)^i \binom{n}{i} = [n = 0]$, from $a = 1$, $b = -1$. This is what makes the signs cancel in inclusion–exclusion (C0 2.3).
   - **First moment**: $\sum_i i \binom{n}{i} = n 2^{n-1}$; absorption removes the $i$ and leaves $n \sum_i \binom{n-1}{i-1}$.
     - **Check with $n = 2$**: $0 + 2 + 2 = 4 = 2 \cdot 2$.
   - **Second moment**: $\sum_i i^2 \binom{n}{i} = n(n+1) 2^{n-2}$. Split $i^2$ into $i(i-1) + i$; the first part is "name two people", $\sum_i i(i-1) \binom{n}{i} = n(n-1) 2^{n-2}$, and then add the first moment.
     - **Check with $n = 2$**: $0 + 1 \cdot 2 + 4 \cdot 1 = 6 = 2 \cdot 3 \cdot 1$.

### 1.2 Modular Arithmetic: Is the Modulus Prime, and How Large Is $n$

**How to compute a binomial depends on two things: whether the modulus is prime, and how large $n$ is.**

1. **Large prime modulus, $n$ up to $10^7$: precompute factorials and inverse factorials**
   - **Method**: $\binom{n}{m} = \frac{n!}{m! \, (n-m)!}$, with division replaced by multiplying by inverses. Compute $N!$, get $(N!)^{-1}$ once by Fermat's little theorem, then go backwards with $((i-1)!)^{-1} = (i!)^{-1} \cdot i$; only one fast power is needed.
   - **Complexity**: $O(N + \log P)$ to precompute, then $O(1)$ per binomial.
   - **Template**: every example below is appended to this block; change the modulus `P` to fit the problem.

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long
   const int P = 998244353, N = 2000005;
   int fac[N], ifac[N];
   int qp(int a, int e = P - 2) {
       int r = 1;
       a %= P;
       while (e) {
           if (e & 1) r = r * a % P;
           a = a * a % P;
           e >>= 1;
       }
       return r;
   }
   void init(int n) {
       fac[0] = 1;
       for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % P;
       ifac[n] = qp(fac[n]);
       for (int i = n; i >= 1; i--) ifac[i - 1] = ifac[i] * i % P;
   }
   int C(int n, int m) {
       if (m < 0 || m > n) return 0;
       return fac[n] * ifac[m] % P * ifac[n - m] % P;
   }
   ```

   - **The bounds check in `C`**: $m > n$ already covers $n < 0$, so when a derived formula produces a negative upper index, it simply returns 0.
   - **Huge $n$, small $m$**: for example $n = 10^{18}$ and $m \le 10^6$, use $\binom{n}{m} = \frac{n(n-1)\cdots(n-m+1)}{m!}$, reducing each of the $m$ numerator factors mod $P$ before multiplying, in $O(m)$.
2. **Small prime modulus $p$, huge $n$: Lucas's theorem**
   - **Theorem**: $\binom{n}{m} \equiv \binom{\lfloor n/p \rfloor}{\lfloor m/p \rfloor} \binom{n \bmod p}{m \bmod p} \pmod p$. Unrolled, it writes $n$ and $m$ in base $p$ and multiplies one binomial per digit.
   - **Complexity**: $O(\log_p n)$ levels, each computing one binomial with upper index below $p$. The version below spends $O(p)$ per level, fine for $p$ up to about $10^5$; with many queries, precompute the factorials mod $p$ first.

   ```cpp
   int qpm(int a, int e, int p) {
       int r = 1;
       a %= p;
       while (e) {
           if (e & 1) r = r * a % p;
           a = a * a % p;
           e >>= 1;
       }
       return r;
   }
   int lucas(int n, int m, int p) {
       if (m == 0) return 1;
       int a = n % p, b = m % p;
       if (b > a) return 0;
       int x = 1, y = 1;
       for (int i = 0; i < b; i++) {
           x = x * (a - i) % p;
           y = y * (i + 1) % p;
       }
       return x * qpm(y, p - 2, p) % p * lucas(n / p, m / p, p) % p;
   }
   ```

   - **Corollary mod 2**: $\binom{n}{i}$ is odd exactly when every bit of $i$ is also set in $n$, that is `(i & n) == i`. The only per-digit binomial that is 0 is $\binom{0}{1}$.
     - **Check with $n = 4$**: $\binom{4}{i} = 1, 4, 6, 4, 1$, odd only for $i = 0$ and $i = 4$, exactly the two subsets of $100_2$.
3. **Composite modulus: use only addition or multiplication**
   - **$n$ up to about 5000**: precompute Pascal's triangle in $O(n^2)$; it uses only addition and works for any modulus.
   - **Only the falling factorial $A_m^k = m(m-1) \cdots (m-k+1)$ is needed**: multiply directly, no division. Many formulas contain $\binom{m}{k} \cdot k!$, which is just $A_m^k$; with a composite modulus, do not split it into a binomial times a factorial (2.5).

### 1.3 Identities: Collapse One Layer of a Sum into One Binomial

> The essence of a combinatorial identity: both sides count the same set of choices, only classified in different ways.

Each identity below gives the formula, then what it counts. To recognise one, watch how the lower and upper indices move.

1. **Vandermonde's convolution: two piles merged into one**
   - **Formula**: $\sum_i \binom{a}{i} \binom{b}{n-i} = \binom{a+b}{n}$.
   - **What it counts**: choose $n$ of $a + b$ elements, classified by how many come from the first pile.
   - **The equal-lower-index form**: writing $\binom{b}{i}$ as $\binom{b}{b-i}$ makes the lower indices add up to the constant $b$, giving $\sum_i \binom{a}{i} \binom{b}{i} = \binom{a+b}{b}$. Example 2 of 2.6 in [C0](/algo/c0-contest-math-overview/) uses this form.
   - **Special case**: $\sum_i \binom{n}{i}^2 = \binom{2n}{n}$.
     - **Check with $n = 2$**: $1 + 4 + 1 = 6 = \binom{4}{2}$.
   - **How to recognise it**: two binomials multiplied and summed over a shared index, with lower indices adding to a constant or equal to each other.
2. **The hockey-stick identity: summing a column of binomials**
   - **Formula**: $\sum_{i=r}^{n} \binom{i}{r} = \binom{n+1}{r+1}$. The interval version is $\sum_{i=a}^{b} \binom{i}{r} = \binom{b+1}{r+1} - \binom{a}{r+1}$.
   - **What it counts**: choose $r + 1$ numbers from $0, 1, \dots, n$, classified by the largest one $i$; the other $r$ come from the $i$ numbers below it.
     - **Check**: $\sum_{i=1}^{3} \binom{i}{1} = 1 + 2 + 3 = 6 = \binom{4}{2}$.
   - **How to recognise it**: the lower index stays fixed while the upper index runs over consecutive integers. For $\binom{t+r}{t}$, where both indices move, first use symmetry to rewrite it as $\binom{t+r}{r}$, which has a fixed lower index.
3. **Two-step choice: big then small equals small then the rest**
   - **Formula**: $\binom{n}{r} \binom{r}{k} = \binom{n}{k} \binom{n-k}{r-k}$.
   - **What it counts**: choosing $r$ and then $k$ of those equals fixing the $k$ first and then adding $r - k$ more from the remaining $n - k$.
   - **Use**: summed over $r$, only $\binom{n-k}{r-k}$ on the right varies, so $\sum_r \binom{n}{r} \binom{r}{k} = \binom{n}{k} 2^{n-k}$. This is the swap-the-sums example in C0 2.2.
4. **Absorption with the hockey stick: an extra factor $t$ in the sum**
   - **Formula**: $t \binom{t+r}{r} = (r+1) \binom{t+r}{r+1}$, the absorption of 1.1 written another way.
     - **Check with $t = 2$, $r = 1$**: $2 \cdot \binom{3}{1} = 6$ and $2 \cdot \binom{3}{2} = 6$.
   - **Use**: for $\sum_t t \binom{t+r}{r}$, remove the $t$ with this identity to get $(r+1) \sum_t \binom{t+r}{r+1}$, then collapse with the hockey stick. 2.6 uses it.

### 1.4 Stars and Bars: Counting Solutions of a Linear Equation

**Non-negative integer solutions of $x_1 + \cdots + x_n = S$ correspond to $S$ balls in a row with $n - 1$ bars inserted, $\binom{S+n-1}{n-1}$ in total.**

1. **Four common constraints, all reduced to non-negative solutions**
   - **$x_i \ge 0$**: $\binom{S+n-1}{n-1}$.
   - **$x_i \ge 1$**: let $y_i = x_i - 1$, giving non-negative solutions with sum $S - n$, $\binom{S-1}{n-1}$ in total.
   - **$x_i \ge l_i$**: let $y_i = x_i - l_i$; the sum becomes $S - \sum l_i$.
   - **Sum at most $S$**: add a slack variable $x_{n+1} = S - \sum x_i \ge 0$, so $n + 1$ variables sum to exactly $S$.
2. **Example: the number of positive integer solutions of $x + y + z \le n$**
   - **Classify by the sum, then use the hockey stick**: sum $s$ has $\binom{s-1}{2}$ positive solutions, with $s$ from 3 to $n$, so $\sum_{s=3}^{n} \binom{s-1}{2} = \binom{n}{3}$.
   - **One step with a slack variable**: let $w = n - (x+y+z) + 1 \ge 1$; four positive integers sum to $n + 1$, giving $\binom{n}{3}$. Both routes give the same formula.
     - **Check with $n = 4$**: sum 3 has only $(1,1,1)$ and sum 4 has 3 solutions, $4 = \binom{4}{3}$ in total.
3. **Every variable at most $k$: inclusion–exclusion**
   - **Force $j$ variables over the bound**: subtract $k + 1$ from each of these $j$, leave the rest free, and sum over $j$ with signs:

     $$\sum_{j \ge 0} (-1)^j \binom{n}{j} \binom{S - j(k+1) + n - 1}{n - 1}.$$

     Only terms with $S - j(k+1) \ge 0$ are nonzero, so $j$ stops at $\lfloor S/(k+1) \rfloor$, in $O(S/k)$.
     - **Symbolic form (none holds)**: $N\big((1-A_1)(1-A_2)\cdots(1-A_n)\big) = \sum_{j \ge 0} (-1)^j \binom{n}{j} N(A_1 A_2 \cdots A_j)$, where $A_i$ means $x_i \ge k + 1$ and $N(A_1 \cdots A_j)$ is the $\binom{S - j(k+1) + n - 1}{n - 1}$ above.
     - **Check with $n = 2$, $k = 1$, $S = 2$**: the only solution is $(1, 1)$. The formula gives $\binom{3}{1} - 2 \binom{1}{1} = 1$.
   - **Different bounds per variable**: inclusion–exclusion needs $2^n$ terms. Instead multiply in $(1 + x + \cdots + x^{u_i})$ one variable at a time with a prefix-sum DP, in $O(nS)$; see [G2](/algo/g2-ogf-modeling/).

## 2. Uses: How to Recognise Each Kind of Problem

### 2.1 Enumerate One Quantity, Multiply by a Binomial: CF 300C

**The pattern: many objects, but their shape is fixed by one quantity with few values. Enumerate that quantity; the number of objects for each value is a binomial.**

[CF 300C Beautiful Numbers](https://codeforces.com/problemset/problem/300/C)

1. **Statement**: given two digits $a < b$ ($1 \le a < b \le 9$), a positive integer using only $a$ and $b$ is good, and a good number whose digit sum is also good is excellent. Count excellent numbers with exactly $n$ digits, modulo $10^9 + 7$ ($n \le 10^6$).
   - **Samples**: input `1 3 3` gives `1` (only 111); input `2 3 10` gives `165`.
2. **Idea**
   - **The digit sum depends only on the number of $a$'s**: with $k$ copies of $a$, the digit sum is $ka + (n-k)b$, regardless of where the $a$'s are.
   - **Each $k$ contributes $\binom{n}{k}$**: when the digit sum is good, choose which $k$ of the $n$ positions hold $a$, giving $\binom{n}{k}$ excellent numbers.
     - **Check with sample 1**: $k = 3$ gives sum 3, which is good, contributing $\binom{3}{3} = 1$. $k = 2, 1, 0$ give sums 5, 7, 9, none of them good.

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int a, b, n;
       cin >> a >> b >> n;
       init(n);
       int ans = 0;
       for (int k = 0; k <= n; k++) {
           int s = k * a + (n - k) * b;
           bool ok = true;
           while (s) {
               if (s % 10 != a && s % 10 != b) ok = false;
               s /= 10;
           }
           if (ok) ans = (ans + C(n, k)) % P;
       }
       cout << ans << "\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(n \log_{10}(9n))$.
   - **The modulus is $10^9 + 7$**: change `P` in the template.

### 2.2 Independent Groups: Solve Each, Then Multiply, CF 869C

**The pattern: every constraint involves only two groups at a time. Translate the constraint into a structure between each pair of groups; the pairs are independent, so the counts multiply.**

[CF 869C The Intriguing Obsession](https://codeforces.com/problemset/problem/869/C)

1. **Statement**: there are $a$ red, $b$ blue and $c$ purple islands (each at most 5000). Any two islands may be joined by one bridge of length 1, and any two islands of the same colour must be at distance at least 3. Count the ways to build bridges, modulo 998244353.
   - **Samples**: `1 1 1` gives `8`; `1 2 2` gives `63`.
2. **Idea**
   - **No bridge between islands of the same colour**: otherwise their distance is 1.
   - **Two islands of the same colour cannot share a neighbour**: otherwise their distance is 2. So between the red and blue groups, each blue island connects to at most one red island and each red island to at most one blue island, so the red–blue bridges form a matching.
   - **The three colour pairs do not affect each other**: the red–blue, red–purple and blue–purple matchings are chosen independently, and the answer is the product of the three matching counts.
   - **Matchings of the complete bipartite graph $K_{x,y}$**: for $k$ edges, choose $k$ vertices on each side and pair them up, $\sum_k \binom{x}{k} \binom{y}{k} k!$.
     - **Check with sample 1**: each colour pair has $1 + 1 = 2$ options (no bridge or one bridge), $2^3 = 8$.

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int a, b, c;
       cin >> a >> b >> c;
       init(5000);
       auto g = [&](int x, int y) {
           int r = 0;
           for (int k = 0; k <= min(x, y); k++) r = (r + C(x, k) * C(y, k) % P * fac[k]) % P;
           return r;
       };
       cout << g(a, b) * g(a, c) % P * g(b, c) % P << "\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(a + b + c)$.
   - **"Distance at least 3" splits into two rules**: distance 1 means same colours are not joined, distance 2 means same colours share no neighbour. With only the first rule, any two colours would seem free to connect arbitrarily.

### 2.3 Split a Choice into Independent Steps: CF 1312D

**The pattern: the structure is pinned down by a few conditions. Proceed in steps, choose the values, then which one repeats, then which side each goes on, one binomial per step, and multiply.**

[CF 1312D Count the Arrays](https://codeforces.com/problemset/problem/1312/D)

1. **Statement**: count arrays of $n$ elements, each in $1..m$, with exactly one pair of equal elements, strictly increasing and then strictly decreasing ($2 \le n \le m \le 2 \times 10^5$), modulo 998244353.
   - **Sample**: `3 4` gives `6`, namely $[1,2,1]$, $[1,3,1]$, $[1,4,1]$, $[2,3,2]$, $[2,4,2]$, $[3,4,3]$.
2. **Idea**
   - **Choose the values**: exactly one pair is equal, so there are $n - 1$ distinct values, chosen from $m$ in $\binom{m}{n-1}$ ways.
   - **Choose which value repeats**: the maximum is the peak and appears once; the repeated value must appear once on each side of the peak, chosen from the other $n - 2$ values in $n - 2$ ways.
   - **Place the remaining values**: each of the other $n - 3$ values goes left or right of the peak, which then fixes the order, $2^{n-3}$ ways.
   - **Answer**: $\binom{m}{n-1} (n-2) \, 2^{n-3}$.
     - **Check with sample 1**: $\binom{4}{2} \cdot 1 \cdot 2^0 = 6$.

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n, m;
       cin >> n >> m;
       if (n == 2) {
           cout << 0 << "\n";
           return 0;
       }
       init(m);
       cout << C(m, n - 1) * (n - 2) % P * qp(2, n - 3) % P << "\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(m)$ precomputation.
   - **Handle $n = 2$ separately**: the answer is 0, and the exponent of $2^{n-3}$ would be $-1$, on which this `qp` loops forever.

### 2.4 Multiset Permutations Minus a Leading Zero: CF 991E

**The pattern: the same digit may appear several times. Enumerate how many of each digit are used; each choice gives a multiset permutation $\frac{L!}{\prod c_d!}$, and a leading zero is removed by symmetry.**

[CF 991E Bus Number](https://codeforces.com/problemset/problem/991/E)

1. **Statement**: given the bus number $n$ that was seen ($n \le 10^{18}$). Every digit of the real number appears in the seen one; every digit that appears in the seen number appears in the real one at least once and at most as many times as in the seen one; the real number has no leading zero. Count the possible real numbers, without a modulus.
   - **Samples**: `97` gives `2`; `2028` gives `13`.
2. **Idea**
   - **Enumerate how many of each digit are used**: digit $d$ appears $\text{cnt}_d$ times in the seen number, and the real number uses $c_d \in [1, \text{cnt}_d]$ of it. With at most 19 digits, there are at most a few thousand choices of $(c_0, \dots, c_9)$.
   - **Permutations for one choice**: with length $L = \sum c_d$, the multiset permutations number $\frac{L!}{\prod_d c_d!}$.
   - **A fraction $\frac{c_0}{L}$ start with 0**: over all permutations, every position is equally likely to hold a 0, so a fraction $\frac{c_0}{L}$ start with 0. The contribution of this choice is $\frac{L!}{\prod c_d!} \cdot \left(1 - \frac{c_0}{L}\right)$.
     - **Check with sample 2**: using one 2, $L = 3$, $\frac{3!}{1} = 6$, minus $6 \cdot \frac{1}{3} = 2$, leaves 4. Using two 2's, $L = 4$, $\frac{4!}{2!} = 12$, minus 3, leaves 9. Total 13.

   ```cpp
   signed main() {
       string s;
       cin >> s;
       vector<int> cnt(10, 0), c(10, 0), f(20, 1);
       for (char ch : s) cnt[ch - '0']++;
       for (int i = 1; i < 20; i++) f[i] = f[i - 1] * i;
       for (int d = 0; d < 10; d++)
           if (cnt[d]) c[d] = 1;
       int ans = 0;
       while (true) {
           int L = 0, q = 1;
           for (int d = 0; d < 10; d++) {
               L += c[d];
               q *= f[c[d]];
           }
           ans += f[L] / q - f[L] / q * c[0] / L;
           int d = 0;
           while (d < 10 && (cnt[d] == 0 || c[d] == cnt[d])) {
               if (cnt[d]) c[d] = 1;
               d++;
           }
           if (d == 10) break;
           c[d]++;
       }
       cout << ans << "\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $\prod_d \text{cnt}_d$ states, $O(10)$ each.
   - **No modulus, so use exact integers**: $19! \approx 1.2 \times 10^{17}$ fits in `long long`. `f[L] / q * c[0]` divides before multiplying, reaching at most about $2.3 \times 10^{18}$, which also fits.
   - **`f[L] / q * c[0] / L` is an integer**: it is exactly the number of permutations starting with 0, $\frac{(L-1)!}{(c_0 - 1)! \prod_{d \ne 0} c_d!}$, so the integer division loses nothing.

### 2.5 Composite Modulus: Falling Factorials Instead of Binomials, CF 140E

**The pattern: the modulus $p$ is part of the input and need not be prime. Inverses are unavailable, so write $\binom{m}{k} k!$ as the falling factorial $A_m^k$ and multiply directly.**

[CF 140E New Year Garland](https://codeforces.com/problemset/problem/140/E)

1. **Statement**: a garland of bulbs in $m$ colours hangs in $n$ layers, layer $i$ holding $l_i$ bulbs ($l_i \le 5000$, $\sum l_i \le 10^7$, $n, m \le 10^6$). Adjacent bulbs in a layer differ in colour, and adjacent layers use different sets of colours. Count the garlands modulo $p$ ($2 \le p \le 10^9$, not necessarily prime).
   - **Samples**: `3 2 1000` with `3 1 2` gives `8`; `1 1 1000` with `5` gives `0`.
2. **Idea**
   - **Ignore colour names first**: $a_{s,k}$ counts sequences of length $s$ using exactly $k$ colours with adjacent ones different, colours numbered by order of first appearance. Position $s$ either takes a new colour, from $a_{s-1,k-1}$, or an old colour different from the previous one, $k - 1$ choices:

     $$a_{s,k} = a_{s-1,k-1} + (k-1) \, a_{s-1,k}.$$

   - **Then map the numbers to real colours**: numbers $1..k$ map in order to $k$ distinct colours out of $m$, in $A_m^k = m(m-1)\cdots(m-k+1)$ ways. A layer using exactly $k$ concrete colours has $A_m^k \, a_{l,k}$ arrangements.
   - **The DP across layers tracks only how many colours the layer uses**: $d_i[k]$ counts arrangements with the first $i$ layers valid and layer $i$ using $k$ colours, and $S_{i-1} = \sum_t d_{i-1}[t]$. Ignoring "sets differ", it is $A_m^k \, S_{i-1} \, a_{l_i,k}$; the same set as the previous layer can only happen when that layer also used $k$ colours, and then the set is fixed, so mapping the numbers to colours has only $k!$ ways:

     $$d_i[k] = a_{l_i,k} \left( A_m^k \, S_{i-1} - k! \, d_{i-1}[k] \right).$$

     - **Check with sample 1**: layer 1 has length 3 and can only use 2 colours, $a_{3,2} = 1$, so $d_1[2] = A_2^2 = 2$. Layer 2 has length 1, $d_2[1] = A_2^1 \cdot 2 = 4$. Layer 3 has length 2 with 2 colours; the previous layer used only 1 colour, so nothing is subtracted, $d_3[2] = A_2^2 \cdot 4 = 8$.

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n, m, p;
       cin >> n >> m >> p;
       vector<int> l(n);
       int mx = 0;
       for (int i = 0; i < n; i++) {
           cin >> l[i];
           mx = max(mx, l[i]);
       }
       vector<vector<int32_t>> a(mx + 1);
       for (int s = 0; s <= mx; s++) a[s].assign(s + 1, 0);
       a[1][1] = 1 % p;
       for (int s = 2; s <= mx; s++)
           for (int k = 1; k <= s; k++) {
               int v = a[s - 1][k - 1];
               if (k <= s - 1) v += a[s - 1][k] * (k - 1) % p;
               a[s][k] = v % p;
           }
       vector<int> A(mx + 1), f(mx + 1), pre(mx + 1, 0), cur(mx + 1, 0);
       A[0] = 1 % p;
       f[0] = 1 % p;
       for (int k = 1; k <= mx; k++) {
           if (k > m) A[k] = 0;
           else A[k] = A[k - 1] * ((m - k + 1) % p) % p;
           f[k] = f[k - 1] * k % p;
       }
       int S = 1 % p, pl = 0;
       for (int i = 0; i < n; i++) {
           int t = 0;
           for (int k = 1; k <= l[i]; k++) {
               int same = 0;
               if (k <= pl) same = f[k] * pre[k] % p;
               cur[k] = a[l[i]][k] * ((A[k] * S - same) % p + p) % p;
               t = (t + cur[k]) % p;
           }
           swap(pre, cur);
           pl = l[i];
           S = t;
       }
       cout << S << "\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(\max l^2)$ for the table $a$, about $1.25 \times 10^7$ cells, and $O(\sum l_i)$ for the layer DP.
   - **Store $a$ in 32 bits**: all values are below $p \le 10^9$; the lower triangle takes about 50 MB as `int32_t` and twice that as `long long`.
   - **Do not clear the whole array every layer**: with up to $10^6$ layers, clearing 5000 entries each is $5 \times 10^9$. Remember the previous layer's length `pl` and read only within it.
   - **No special case for the first layer**: with $S_0 = 1$ and $d_0$ all zero, the first layer is just $A_m^k \, a_{l_1,k}$.

### 2.6 Swap the Sums, Then Collapse an Interval with the Hockey Stick: CF 2127F

**The pattern: for each maximum, sum weighted solution counts of a bounded linear equation. Stars and bars with inclusion–exclusion gives a triple sum; after swapping the sums and substituting, the inner sum is a run of consecutive binomials that the hockey stick collapses.**

[CF 2127F Hamed and AghaBalaSar](https://codeforces.com/problemset/problem/2127/F)

1. **Statement**: an array $a$ of length $n$ with elements in $[0, m]$, summing to $m$, with $a_n$ the maximum, is a snake array. $f(a)$ starts at $pos = 1$: if $a_{pos} < a_n$, jump to the first position to the right with a larger value and add the difference to the answer; otherwise increase $pos$ by 1; stop at $pos = n$. Sum $f(a)$ over all snake arrays, modulo $10^9 + 7$ ($2 \le n \le 2 \times 10^5$, $\sum m \le 2 \times 10^5$, up to $10^4$ tests).
   - **Samples**: `2 5` gives `9`; `3 4` gives `14`.
2. **Idea**
   - **$f(a)$ is a sum of "maximum minus segment start"**: let $M = a_n$. Starting below $M$ and repeatedly jumping to the next larger element, the increments add up to $M$ minus the starting value, and the walk stops at the next element equal to $M$. So the starting points are $a_1$ (if $a_1 < M$) and every position right after an $M$ whose value is below $M$:

     $$f(a) = \sum_{i=1}^{n-1} (M - a_i) \big[\, a_i < M \text{ and } (i = 1 \text{ or } a_{i-1} = M) \,\big].$$

   - **Enumerate $M$, count contributions by position**: the first $n - 1$ numbers lie in $[0, M]$ and sum to $S = m - M$. Let $\text{Cnt}(t, y)$ be the number of ways for $t$ numbers in $[0, M]$ to sum to $y$. When position 1 holds $x < M$, the other $n - 2$ numbers sum to $S - x$; position $i \ge 2$ needs $a_{i-1} = M$ and $a_i = x$, the other $n - 3$ numbers summing to $S - M - x$, and the $n - 2$ such positions contribute equally:

     $$\begin{aligned} \text{ans} &= \sum_{M=0}^{m} \Big( G(n-2,\ S) + (n-2) \, G(n-3,\ S - M) \Big), \\ G(t, L) &= \sum_{x=0}^{M-1} (M - x) \, \text{Cnt}(t, L - x). \end{aligned}$$

   - **$\text{Cnt}$ by the inclusion–exclusion of 1.4, point 3**: with $r = t - 1$, $\text{Cnt}(t, y) = \sum_j (-1)^j \binom{t}{j} \binom{y - j(M+1) + r}{r}$. Substituted into $G$ this is a triple sum, $O(m^2)$ in the worst case if computed directly.
   - **Swap the sums to bring $j$ outside**: both layers are finite, so they can be swapped. With $j$ fixed, let $u = L - j(M+1) - x$; as $x$ runs from 0 to $M - 1$, $u$ runs over consecutive integers $[\alpha, \beta]$ with $\beta = L - j(M+1)$ and $\alpha = \max(0,\ \beta - M + 1)$, and $M - x = u + c_j$ with $c_j = M - L + j(M+1)$:

     $$G(t, L) = \sum_j (-1)^j \binom{t}{j} \sum_{u=\alpha}^{\beta} (u + c_j) \binom{u + r}{r}.$$

   - **Collapse the inner sum with the hockey stick and absorption**: the lower index $r$ is fixed and the upper index is consecutive, so by points 2 and 4 of 1.3,

     $$\begin{aligned} \sum_{u=\alpha}^{\beta} \binom{u+r}{r} &= \binom{\beta+r+1}{r+1} - \binom{\alpha+r}{r+1}, \\ \sum_{u=\alpha}^{\beta} u \binom{u+r}{r} &= (r+1) \left( \binom{\beta+r+1}{r+2} - \binom{\alpha+r}{r+2} \right). \end{aligned}$$

   - **Handle $t = 0$ separately**: $\text{Cnt}(0, y) = [y = 0]$, and the formulas above do not hold for $r = -1$. Only $x = L$ remains, contributing $M - L$ when $0 \le L \le M - 1$.
     - **Check with sample 2 ($n = 3$, $m = 4$)**: for $t = 1$, $\text{Cnt}(1, y) = [0 \le y \le M]$. For $M = 2$, position 1 contributes $2 + 1 = 3$ and position 2 contributes 2; for $M = 3$, position 1 contributes $3 + 2 = 5$; for $M = 4$, position 1 contributes 4; $M = 0, 1$ contribute nothing. Total $5 + 5 + 4 = 14$.

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       init(400005);
       auto G = [&](int t, int M, int L) {
           int res = 0;
           if (t < 0 || M == 0) return res;
           if (t == 0) {
               if (0 <= L && L <= M - 1) res = M - L;
               return res;
           }
           int r = t - 1;
           for (int j = 0; j <= t && L - j * (M + 1) >= 0; j++) {
               int be = L - j * (M + 1);
               int al = 0;
               if (be - M + 1 > 0) al = be - M + 1;
               int T0 = (C(be + r + 1, r + 1) - C(al + r, r + 1) + P) % P;
               int T1 = (r + 1) % P * ((C(be + r + 1, r + 2) - C(al + r, r + 2) + P) % P) % P;
               int term = (((M - L + j * (M + 1)) % P + P) % P * T0 + T1) % P * C(t, j) % P;
               if (j % 2 == 1) res = (res - term + P) % P;
               else res = (res + term) % P;
           }
           return res;
       };
       int T;
       cin >> T;
       while (T--) {
           int n, m;
           cin >> n >> m;
           int ans = 0;
           for (int M = 0; M <= m; M++) ans = (ans + G(n - 2, M, m - M) + (n - 2) % P * G(n - 3, M, m - 2 * M)) % P;
           cout << ans << "\n";
       }
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: for fixed $M$, $j$ goes up to $\frac{m}{M+1}$; summed over $M$ this is a harmonic series, $O(m \log m)$ per test.
   - **Factorials must reach $n + m$**: the largest upper index is $\beta + r + 1 \le m + n$, not $m$.
   - **Only $\sum m$ is bounded**: $n$ can be $2 \times 10^5$ in every test, so precompute factorials once up to $4 \times 10^5$ and keep the per-test work dependent on $m$ only.
   - **The modulus is $10^9 + 7$**: change `P` in the template.

## 3. Computational Pitfalls

1. **Out-of-range binomials**
   - **`C` must check $m < 0$ and $m > n$**: derivations treat out-of-range binomials as 0, and without the check the code reads negative indices.
   - **The interval hockey stick subtracts $\binom{a}{r+1}$**: for the interval $[a, b]$, the part removed is the first $a$ terms $\sum_{i < a} \binom{i}{r} = \binom{a}{r+1}$, not $\binom{a-1}{r+1}$.
2. **The modulus**
   - **No inverses with a composite modulus**: use Pascal's triangle, falling factorials, or formulas with multiplication only (2.5).
   - **Skip the modulus when the true value is small**: the answer of 2.4 fits in `long long`, and exact integers are simpler.
3. **Precomputation range**
   - **Size it by the largest upper index in the formula**: $S + n - 1$ for stars and bars, $n + m$ in 2.6.
4. **Exponents of fast power**
   - **The exponent must not be negative**: formulas like $2^{n-3}$ need a special case for small $n$ (2.3).

## Practice

Each problem lists the section it uses.

**Core**

1. [CF 300C Beautiful Numbers](https://codeforces.com/problemset/problem/300/C): 2.1.
2. [CF 869C The Intriguing Obsession](https://codeforces.com/problemset/problem/869/C): 2.2.
3. [CF 1312D Count the Arrays](https://codeforces.com/problemset/problem/1312/D): 2.3.
4. [CF 991E Bus Number](https://codeforces.com/problemset/problem/991/E): 2.4.
5. [CF 140E New Year Garland](https://codeforces.com/problemset/problem/140/E): 2.5.
6. [CF 2127F Hamed and AghaBalaSar](https://codeforces.com/problemset/problem/2127/F): 2.6.
7. [Luogu P3807 Lucas's theorem](https://www.luogu.com.cn/problem/P3807): 1.2 point 2, template.

**Optional**

8. [Luogu P2822 Binomial problem](https://www.luogu.com.cn/problem/P2822): 1.2 point 3, composite modulus, Pascal's triangle plus 2D prefix sums.
9. [HDU 7133 Subpermutation](https://vjudge.net/problem/HDU-7133) (2021 CCPC Online, rerun): split by whether the $m$-permutation crosses two adjacent $n$-permutations. Those that do not cross number $m! \, (n-m+1)!$, treating $1..m$ as one block.
10. Example 2 of 2.6 in [C0](/algo/c0-contest-math-overview/) (CCPC 2026 Online M): uses Vandermonde's convolution and the hockey stick from 1.3 once each.

## Connections to Other Posts

- The subset-pair example of swapping sums in [C0](/algo/c0-contest-math-overview/) 2.2 uses the two-step choice of 1.3; Example 2 of 2.6 uses Vandermonde's convolution and the hockey stick.
- The inclusion–exclusion in 1.4 point 3 is the same as the binomial inversion of C0 2.5: force some variables over the bound and sum with signs by how many were forced.
- Different bounds in 1.4 turn into generating functions, see [G2](/algo/g2-ogf-modeling/); the ways to distribute distinguishable or identical balls into boxes are in [G4](/algo/g4-distribution-models/), where stars and bars is the "identical balls, distinct boxes" cell.
- The mod-2 corollary of Lucas in 1.2 ($\binom{n}{i}$ is odd exactly when $i \subseteq n$) is the subset relation of bit operations, the same structure as the subset sums of [F1](/algo/f1-fwt-sos/).
