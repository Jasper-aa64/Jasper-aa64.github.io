---
title: "G3: Exponential Generating Functions and Power Series Operations"
date: 2026-12-01
slug: "g3-egf-power-series"
categories: [Combinatorics]
tags: [math, combinatorics, generating-function, egf]
description: "Labelled objects call for exponential generating functions: divide each term by n!, multiplication becomes a binomial convolution, exp means 'split into some unlabelled blocks', and ln extracts 'connected' from 'all'. Once a closed form is written, inverse, square root, ln and exp are black boxes; what matters is each one's requirement on the constant term. Patterns: parity of counts (POJ 3734), connected graphs by ln (Luogu P4841), expectation under a multinomial distribution (CF 891E), solving an equation for a closed form (CF 438E, square root plus inverse), unbounded-knapsack counts by ln then exp (Nowcoder Three Wheels, three-modulus NTT), simplifying the closed form first (Nowcoder Convolution)."
weight: 24
math: true
toc: true
---
The generating functions of [G2](/algo/g2-ogf-modeling/) count "how many": how many red balls, how many blue balls, with balls of one colour indistinguishable. For the following problems that is not enough:

- **Arranging in a row**: with digits 1, 2, 3, 4, the same multiset "two 1s, two 2s, one 3, one 4" gives $\dfrac{6!}{2!\,2!\,1!\,1!}$ six-digit numbers.
- **Numbered vertices**: how many connected graphs on $n$ numbered vertices.
- **Permutations**: derangements, circular arrangements, splitting a permutation into cycles.

These objects are **labelled**: with the same counts, a different assignment of labels is a different configuration. This post covers the exponential generating functions used for labelled objects, and the inverse, square root, ln and exp you need once a closed form is written. Multiplication itself is in [G1](/algo/g1-convolution-ntt/).

## 1. Exponential Generating Functions and Power Series Operations

> The essence of exponential generating functions: divide every term by $n!$ in advance, and the $\binom{n}{i}$ for "distribute $n$ labels between two parts" appears automatically in the product.

### 1.1 Labelled Objects Call for EGFs

**The exponential generating function (EGF) of $a_n$ is $\hat A(x) = \sum_n a_n \dfrac{x^n}{n!}$; the product of two EGFs has binomial-convolution coefficients, and the final answer must be multiplied back by $n!$.**

1. **Why divide by $n!$**
   - **Combining two labelled structures**: the first uses $i$ labels in $a_i$ ways, the second uses $n - i$ labels in $b_{n-i}$ ways. First distribute the $n$ labels between them, $\binom{n}{i}$ ways:

     $$c_n = \sum_{i=0}^{n} \binom{n}{i} a_i b_{n-i} \iff \frac{c_n}{n!} = \sum_{i=0}^{n} \frac{a_i}{i!} \cdot \frac{b_{n-i}}{(n-i)!}.$$

   - **The right-hand side is exactly the product of two EGFs**: $\hat C(x) = \hat A(x) \hat B(x)$. Dividing by $n!$ pays the cost up front: each part divides out its own $i!$, so combining no longer cares which labels went where.
2. **Example**: six-digit numbers from 1, 2, 3, 4, each digit used at most twice.
   - **Each digit's factor**: used 0, 1 or 2 times, one internal arrangement each, $1 + x + \dfrac{x^2}{2!}$.
   - **Answer**: $6! \cdot [x^6] \Bigl(1 + x + \dfrac{x^2}{2}\Bigr)^4$. **The coefficient read off is $\dfrac{\text{answer}}{6!}$; multiply back by $6!$.**

> **OGF or EGF: does relabelling the same counts give a new configuration**
>
> 1. **Only how many of each kind matters** (items of a kind are identical: knapsacks, integer equations, identical flowers): OGF, [G2](/algo/g2-ogf-modeling/).
> 2. **Elements are distinct and get positions or numbers** (arranging in a row, numbered vertices, numbered people in groups): EGF.
> 3. **People are distinct but you only choose a subset** (for example $t$ of $s$ distinct people): writing $\binom{s}{t}$ into OGF coefficients also works, as in [G1](/algo/g1-convolution-ntt/) 2.4.

### 1.2 exp Splits into Blocks, ln Extracts Connected Ones

**If $\hat G(x)$ counts "one block", then $\exp \hat G(x)$ counts "split into some unlabelled blocks"; conversely, to get "connected" from "all", take ln.**

1. **Why exp**
   - **Exactly $k$ blocks**: if the blocks were numbered this would be the product of $k$ EGFs, $\hat G^k$; the blocks are indistinguishable, so each split was counted once for each of the $k!$ numberings, giving $\dfrac{\hat G^k}{k!}$.
   - **Any number of blocks**: $\sum_k \dfrac{\hat G^k}{k!} = \exp \hat G$.
   - **Requires $\hat G(0) = 0$**: blocks must be non-empty, otherwise empty blocks could be added forever and the constant term diverges.
2. **Several classic objects are exp**
   - **Set partitions**: a block has a single internal structure, $\hat G = e^x - 1$. Exactly $k$ blocks is $\dfrac{(e^x - 1)^k}{k!}$, whose coefficients are the Stirling numbers of the second kind $S_2(n, k)$; any number of blocks is $\exp(e^x - 1)$, the Bell numbers.
   - **A permutation = some cycles**: draw $i \to p_i$ and a permutation splits into cycles. A cycle on $k$ vertices has $(k-1)!$ forms, so its EGF is $\sum_k \dfrac{(k-1)!}{k!} x^k = \sum_k \dfrac{x^k}{k} = -\ln(1 - x)$. Then $\exp(-\ln(1 - x)) = \dfrac{1}{1-x}$, and the coefficient times $n!$ is exactly $n!$.
   - **Derangements = no cycle of length 1**: drop the $x^1$ term, $\exp(-\ln(1 - x) - x) = \dfrac{e^{-x}}{1 - x}$.
   - **Rooted trees and forests**: a labelled rooted tree of depth at most $k$ is a root attached to some trees of depth at most $k - 1$, $\hat T_k = x \exp \hat T_{k-1}$; a forest is $\exp \hat T_k$.
3. **How to use it**
   - **Blocks are easy, the whole is hard**: exp the block's EGF.
   - **The whole is easy, blocks are hard**: ln the whole's EGF. The typical case is "all graphs are easy (each edge in or out), connected graphs are hard", see 2.2.

What the operations mean under OGF and EGF:

| Operation | OGF (unlabelled) | EGF (labelled) |
|---|---|---|
| $A B$ | two parts concatenated in order | labels shared between two parts, each forming a structure |
| $\dfrac{1}{1 - A}$ | several $A$ in a row | several $A$ in a row |
| $\exp A$ | (rarely used) | an unordered set of several $A$ |
| $\ln$ | extract the indecomposable parts | extract "connected" from "all" |

### 1.3 Common EGF Closed Forms

1. **Geometric**: $e^{px} = \sum_n p^n \dfrac{x^n}{n!}$, the sequence $1, p, p^2, \dots$.
2. **Only even or only odd terms**: $\dfrac{e^x + e^{-x}}{2}$ is $1, 0, 1, 0, \dots$; $\dfrac{e^x - e^{-x}}{2}$ is $0, 1, 0, 1, \dots$.
3. **Falling powers**: $(1 + x)^n = \sum_i n^{\underline{i}} \dfrac{x^i}{i!}$.
4. **Cycles**: $-\ln(1 - x) = \sum_{n \ge 1} (n-1)! \dfrac{x^n}{n!}$.

### 1.4 Power Series Operations as Black Boxes

**Once you have a closed form like $F = \sqrt{\cdots}$ or $F = \exp(\cdots)$, inverse, square root, ln and exp are $O(n \log n)$ black boxes; what you must remember is each one's requirement on the constant term.**

1. **The principle in one line: Newton's iteration**
   - **To solve $h(F) = 0$**: knowing the first $n$ terms $F_0$, set $F_1 = F_0 - \dfrac{h(F_0)}{h'(F_0)} \bmod x^{2n}$ and the first $2n$ terms are correct.
   - **Each round doubles the length and costs a few products**: $O(n \log n)$ overall. The inverse uses $h(G) = \dfrac{1}{G} - f$, giving $G \gets G(2 - fG)$.
2. **Requirements**
   - **Inverse $f^{-1}$**: needs $[x^0] f \ne 0$.
   - **Square root $\sqrt f$**: the template needs $[x^0] f = 1$.
   - **Logarithm $\ln f$**: needs $[x^0] f = 1$. The algorithm is $(\ln f)' = \dfrac{f'}{f}$: differentiate, invert, multiply, integrate.
   - **Exponential $\exp f$**: needs $[x^0] f = 0$.
   - **Power $f^k$**: with $[x^0] f = 1$, $\exp(k \ln f)$, where **$k$ is reduced mod $p$** (it multiplies the coefficients). If the constant term does not fit, factor $f = c x^u (1 + \cdots)$ first, $f^k = c^k x^{uk}(1 + \cdots)^k$.
3. **When the constant term does not fit**: if numerator and denominator share the factor $x^u$, divide both by $x^u$ before inverting, see 2.4.

#### Complexity

All $O(n \log n)$ with growing constants: the inverse costs about 3 products, the square root inverts at every level, ln is one inverse plus one product, exp needs one ln per level. For $n = 10^5$, exp takes a few hundred milliseconds.

#### Template (goes after the NTT template of G1)

```cpp
vector<int> poly_inv(const vector<int> &f, int m) {
    vector<int> g(1, qp(f[0]));
    for (int len = 1; len < m; len <<= 1) {
        vector<int> fc(f.begin(), f.begin() + min((int)f.size(), 2 * len));
        vector<int> t = multiply(multiply(g, g), fc);
        t.resize(2 * len);
        g.resize(2 * len);
        for (int i = 0; i < 2 * len; i++) g[i] = ((2 * g[i] - t[i]) % M + M) % M;
    }
    g.resize(m);
    return g;
}

vector<int> poly_sqrt(const vector<int> &f, int m) {
    vector<int> g(1, 1);
    int i2 = (M + 1) / 2;
    for (int len = 1; len < m; len <<= 1) {
        vector<int> g2 = multiply(g, g), s(2 * len);
        for (int i = 0; i < 2 * len; i++) {
            if (i < (int)f.size()) s[i] = f[i];
            if (i < (int)g2.size()) s[i] = (s[i] + g2[i]) % M;
        }
        g = multiply(s, poly_inv(g, 2 * len));
        g.resize(2 * len);
        for (int &x : g) x = x * i2 % M;
    }
    g.resize(m);
    return g;
}

vector<int> poly_d(const vector<int> &f) {
    vector<int> g(max(0LL, (int)f.size() - 1));
    for (int i = 1; i < (int)f.size(); i++) g[i - 1] = f[i] * i % M;
    return g;
}

vector<int> poly_int(const vector<int> &f) {
    int n = f.size();
    vector<int> g(n + 1), inv(n + 2, 1);
    for (int i = 2; i <= n; i++) inv[i] = (M - M / i) * inv[M % i] % M;
    for (int i = 0; i < n; i++) g[i + 1] = f[i] * inv[i + 1] % M;
    return g;
}

vector<int> poly_ln(const vector<int> &f, int m) {
    vector<int> q = multiply(poly_d(f), poly_inv(f, m));
    q.resize(m - 1);
    vector<int> r = poly_int(q);
    r.resize(m);
    return r;
}

vector<int> poly_exp(const vector<int> &f, int m) {
    vector<int> g(1, 1);
    for (int len = 1; len < m; len <<= 1) {
        vector<int> l = poly_ln(g, 2 * len), d(2 * len);
        for (int i = 0; i < 2 * len; i++) {
            if (i < (int)f.size()) d[i] = f[i];
            d[i] = (d[i] - l[i] + M) % M;
        }
        d[0] = (d[0] + 1) % M;
        g = multiply(g, d);
        g.resize(2 * len);
    }
    g.resize(m);
    return g;
}

vector<int> poly_pow(const vector<int> &f, int k, int m) {
    vector<int> l = poly_ln(f, m);
    for (int &x : l) x = x * (k % M) % M;
    return poly_exp(l, m);
}
```

- **The parameter `m` is the number of terms wanted**: the coefficients of $x^0..x^{m-1}$ are returned.
- **Newton's iteration needs the first `m` input terms to be complete**: a shorter `f` is treated as padded with zeros, which is correct; but never pass an array only half computed.
- **exp can also be done by CDQ divide and conquer**: $F' = F G'$ gives $k f_k = \sum_{i<k} f_i \cdot (k - i) g_{k-i}$; the left half, once finished, contributes to the right half. It is shorter than Newton's iteration and easier to adapt to a modulus that is not NTT-friendly, see 2.5.

## 2. Patterns

### 2.1 Parity of Counts: POJ 3734

**The pattern is "arrange in a row, some colours must be used an even number of times": an even count has EGF $\dfrac{e^x + e^{-x}}{2}$; multiplied out everything is $e^{px}$, and the coefficient can be read directly.**

[POJ 3734 Blocks](http://poj.org/problem?id=3734)

1. **Statement**: a row of $N$ blocks, each painted red, blue, green or yellow; red and green must each be used an even number of times. Count mod 10007 ($T \le 100$, $N \le 10^9$).
2. **Idea**
   1. **Blocks have positions, so EGF**: red and green are $\dfrac{e^x + e^{-x}}{2}$ each, blue and yellow $e^x$ each.
   2. **Multiply out**:

      $$\Bigl(\frac{e^x + e^{-x}}{2}\Bigr)^2 e^{2x} = \frac{e^{4x} + 2 e^{2x} + 1}{4}.$$

   3. **Read the coefficient**: for $N \ge 1$ the constant $\dfrac14$ does not contribute, and $N! \cdot [x^N] = \dfrac{4^N + 2 \cdot 2^N}{4} = 4^{N-1} + 2^{N-1}$.
   4. **Check the samples**: $N = 1$ gives 2 (blue or yellow), $N = 2$ gives 6.

   ```cpp
   #include <iostream>
   #define int long long
   using namespace std;
   const int M = 10007;

   int qp(int a, int e) {
       int r = 1;
       a %= M;
       while (e > 0) {
           if (e & 1) r = r * a % M;
           a = a * a % M;
           e >>= 1;
       }
       return r;
   }

   signed main() {
       int T;
       cin >> T;
       while (T--) {
           int n;
           cin >> n;
           cout << (qp(4, n - 1) + qp(2, n - 1)) % M << '\n';
       }
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(\log N)$ per test.
   - **Why not OGF**: an OGF counts the multisets "so many red, so many blue", not the arrangements; the same counts placed differently are different paintings, so EGF is needed.
   - **No division by 4 mod 10007**: rewriting as $4^{N-1} + 2^{N-1}$ avoids the division.

### 2.2 Connected = ln(All): Luogu P4841

**The pattern is "numbered vertices, count connected structures": all graphs are easy, a graph is a set of connected components, so the EGF of connected graphs is the ln of the EGF of all graphs.**

[Luogu P4841 City Planning](https://www.luogu.com.cn/problem/P4841)

1. **Statement**: the number of labelled simple undirected connected graphs on $n$ vertices, mod 1004535809 ($n \le 130000$).
2. **Idea**
   1. **All graphs are easy**: every pair is joined or not, $g_n = 2^{\binom{n}{2}}$, $\hat G(x) = \sum_n 2^{\binom n2} \dfrac{x^n}{n!}$.
   2. **A graph = a set of connected components**: the blocks are connected graphs with no order among them, so $\hat G = \exp \hat F$, where $\hat F$ is the EGF of connected graphs.
   3. **Take ln**: $\hat F = \ln \hat G$, answer $n! \cdot [x^n] \hat F$. The constant term of $\hat G$ is 1, as ln requires.

   ```cpp
   signed main() {
       int n;
       cin >> n;
       vector<int> fac(n + 1, 1), ifac(n + 1, 1), g(n + 1);
       for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % M;
       ifac[n] = qp(fac[n]);
       for (int i = n; i > 0; i--) ifac[i - 1] = ifac[i] * i % M;
       for (int i = 0; i <= n; i++) g[i] = qp(2, i * (i - 1) / 2 % (M - 1)) * ifac[i] % M;
       vector<int> f = poly_ln(g, n + 1);
       cout << f[n] * fac[n] % M << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(n \log n)$.
   - **The modulus is 1004535809**: change `M` in the G1 template; the primitive root is still 3.
   - **The exponent $\binom n2$ reaches $8 \times 10^9$**: reduce it mod $M - 1$ by Fermat before the fast power.
   - **The reverse problem**: given connected, find all, is exp.

### 2.3 Expectation under a Multinomial Distribution: CF 891E

**The pattern is "pick randomly $k$ times, the number of picks of each position is multinomial": the $\dfrac{k!}{\prod p_i!}$ in the probability is exactly an EGF product; multiply the independent factors and take the coefficient of $x^k$.**

[CF 891E Lust](https://codeforces.com/problemset/problem/891/E)

1. **Statement**: $n$ numbers $a_i$ and $s = 0$. Repeat $k$ times: pick $x$ uniformly, add $\prod_{i \ne x} a_i$ to $s$, then decrease $a_x$ by 1. Find the expected $s$ mod $10^9 + 7$ ($n \le 5000$, $k \le 10^9$).
2. **Idea**
   1. **Each step adds the drop of the total product**: when $a_x$ decreases by 1, the total product drops by exactly $\prod_{i \ne x} a_i$. So $s = \prod a_i - \prod (a_i - p_i)$, where $p_i$ is how many times $i$ was picked, regardless of order.
   2. **Multinomial**: $\Pr(p) = \dfrac{k!}{\prod p_i!} \cdot \dfrac{1}{n^k}$, so

      $$\mathbb E\Bigl[\prod (a_i - p_i)\Bigr] = \frac{k!}{n^k} \sum_{\sum p_i = k} \prod_i \frac{a_i - p_i}{p_i!} = \frac{k!}{n^k} [x^k] \prod_i \Bigl(\sum_{j \ge 0} \frac{(a_i - j) x^j}{j!}\Bigr).$$

   3. **Each factor has a closed form**: $\sum_j \dfrac{(a_i - j)x^j}{j!} = a_i e^x - x e^x = (a_i - x) e^x$. The product is $e^{nx} P(x)$ with $P(x) = \prod_i (a_i - x)$ of degree only $n$.
   4. **Take the coefficient**: with $P(x) = \sum_i c_i x^i$ and $e^{nx} = \sum_t \dfrac{n^t x^t}{t!}$,

      $$k! \, [x^k] e^{nx} P(x) = \sum_{i=0}^{\min(n,k)} c_i \, n^{k-i} \, k^{\underline{i}}.$$

   5. **Expand $P(x)$ by brute force**: multiplying by $(a - x)$ is $c'_j = a c_j - c_{j-1}$, $O(n^2)$ in total.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 1e9 + 7;

   int qp(int a, int e = M - 2) {
       int r = 1;
       a %= M;
       while (e > 0) {
           if (e & 1) r = r * a % M;
           a = a * a % M;
           e >>= 1;
       }
       return r;
   }

   signed main() {
       int n, k;
       cin >> n >> k;
       vector<int> c(n + 1);
       c[0] = 1;
       int S = 1;
       for (int i = 1; i <= n; i++) {
           int a;
           cin >> a;
           a %= M;
           S = S * a % M;
           for (int j = i; j >= 0; j--) {
               int v = a * c[j] % M;
               if (j) v = (v - c[j - 1] + M) % M;
               c[j] = v;
           }
       }
       int sum = 0, fall = 1;
       for (int i = 0; i <= n && i <= k; i++) {
           sum = (sum + c[i] * fall % M * qp(n, k - i)) % M;
           fall = fall * ((k - i) % M) % M;
       }
       cout << (S - sum * qp(qp(n, k)) % M + M) % M << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(n^2 + n \log k)$.
   - **`fall` is the falling power $k^{\underline{i}}$**: use it, then multiply by $(k - i)$.
   - **Why think of EGF**: the probability contains $\dfrac{1}{\prod p_i!}$ with $\sum p_i = k$, exactly the coefficient of an EGF product.

### 2.4 Solving an Equation for a Closed Form: CF 438E

**The pattern is "binary trees, bracket sequences and other recursive structures": split at the root to get $F = 1 + C F^2$, solve the quadratic for a closed form, and compute it with a square root and an inverse.**

[CF 438E The Child and Binary Tree](https://codeforces.com/problemset/problem/438/E)

1. **Statement**: a set $\{c_1, \dots, c_n\}$; every vertex of a binary tree has a weight from the set, and the tree's weight is the sum. For $s = 1..m$ count rooted binary trees of weight $s$ (left and right differ), mod 998244353 ($n, m, c_i \le 10^5$).
2. **Idea**
   1. **Split at the root**: a non-empty tree = root (weight $c$) + left subtree + right subtree, weights adding. With $C(x) = \sum_i x^{c_i}$ and $F$ the answer's OGF ($f_0 = 1$ for the empty tree): $F = 1 + C F^2$.
   2. **Solve**: $F = \dfrac{1 \pm \sqrt{1 - 4C}}{2C}$.
   3. **Choose the sign**: $C(0) = 0$. With "$+$" the numerator tends to 2 and the denominator to 0, not a formal power series; only "$-$" works, and multiplying top and bottom by $1 + \sqrt{1 - 4C}$:

      $$F = \frac{1 - \sqrt{1 - 4C}}{2C} = \frac{2}{1 + \sqrt{1 - 4C}}.$$

   4. **The denominator on the right has constant term 2**: it can be inverted directly. The square root's input $1 - 4C$ has constant term 1, as required.

   ```cpp
   signed main() {
       int n, m;
       cin >> n >> m;
       vector<int> A(m + 1);
       A[0] = 1;
       for (int i = 0; i < n; i++) {
           int c;
           cin >> c;
           if (c <= m) A[c] = (A[c] - 4 + M) % M;
       }
       vector<int> S = poly_sqrt(A, m + 1);
       S[0] = (S[0] + 1) % M;
       vector<int> F = poly_inv(S, m + 1);
       for (int s = 1; s <= m; s++) cout << F[s] * 2 % M << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(m \log m)$.
   - **The other form needs the zero constant term handled**: computing $\dfrac{1 - \sqrt{1-4C}}{2C}$ directly, the denominator $2C$ has constant term 0 and cannot be inverted. With $u$ the smallest weight, both numerator and denominator contain $x^u$; divide both by $x^u$ before inverting.
   - **Catalan numbers are the case $C(x) = x$**: $F = \dfrac{1 - \sqrt{1 - 4x}}{2x}$, coefficients $\dfrac{1}{n+1}\binom{2n}{n}$.

### 2.5 Unbounded-Knapsack Counts by ln Then exp: Nowcoder Three Wheels

**The pattern is "$n$ kinds, unlimited of each, count the ways to make every volume": multiplying $\prod \dfrac{1}{1 - x^{v_i}}$ directly is $O(nm)$; ln turns the product into a sum, which expands along the harmonic series, and exp brings it back.**

[Nowcoder Practice Contest 24 F: Three Wheels](https://ac.nowcoder.com/acm/contest/157/F)

1. **Statement**: $n$ kinds of goods with volumes $v_i$, $10^5$ of each ($n, m, v_i \le 5 \times 10^4$, so effectively unlimited). Sum the numbers of ways to make volumes $1..m$, mod 19260817.
2. **Idea**
   1. **Generating function**: $F(x) = \prod_i \dfrac{1}{1 - x^{v_i}}$, and we need $\sum_{k=1}^{m} [x^k] F$.
   2. **ln turns the product into a sum**:

      $$\ln F = \sum_i -\ln(1 - x^{v_i}) = \sum_i \sum_{j \ge 1} \frac{x^{j v_i}}{j}.$$

      Merge equal volumes into counts $cnt_v$ and enumerate multiples $jv \le m$ for each $v$, $\sum_v m/v = O(m \log m)$ in total (the harmonic series of [N1](/algo/n1-number-theory-facts/) 1.4).
   3. **exp back**: $F = \exp(\ln F)$.
   4. **The modulus is not NTT-friendly**: 19260817 is prime but $p - 1$ has too few factors of 2, so multiply with three-modulus NTT; exp is written by CDQ, which only needs multiplication.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M1 = 998244353, M2 = 1004535809, M3 = 469762049;

   int pw(int a, int e, int m) {
       int r = 1;
       a %= m;
       while (e > 0) {
           if (e & 1) r = r * a % m;
           a = a * a % m;
           e >>= 1;
       }
       return r;
   }

   vector<int> conv(vector<int> a, vector<int> b, int mod) {
       int need = a.size() + b.size() - 1, n = 1;
       while (n < need) n <<= 1;
       a.resize(n);
       b.resize(n);
       auto dft = [&](vector<int> &v, bool inv) {
           for (int i = 1, j = 0; i < n; i++) {
               int bit = n >> 1;
               for (; j & bit; bit >>= 1) j ^= bit;
               j |= bit;
               if (i < j) swap(v[i], v[j]);
           }
           for (int len = 2; len <= n; len <<= 1) {
               int w = pw(3, (mod - 1) / len, mod);
               if (inv) w = pw(w, mod - 2, mod);
               for (int i = 0; i < n; i += len) {
                   int cur = 1;
                   for (int j = 0; j < len / 2; j++) {
                       int u = v[i + j], t = v[i + j + len / 2] * cur % mod;
                       v[i + j] = (u + t) % mod;
                       v[i + j + len / 2] = (u - t + mod) % mod;
                       cur = cur * w % mod;
                   }
               }
           }
           if (inv) {
               int in = pw(n, mod - 2, mod);
               for (int &x : v) x = x * in % mod;
           }
       };
       dft(a, false);
       dft(b, false);
       for (int i = 0; i < n; i++) a[i] = a[i] * b[i] % mod;
       dft(a, true);
       a.resize(need);
       return a;
   }

   vector<int> multiply(const vector<int> &A, const vector<int> &B, int mod) {
       vector<int> c1 = conv(A, B, M1), c2 = conv(A, B, M2), c3 = conv(A, B, M3), C(c1.size());
       int i12 = pw(M1, M2 - 2, M2), i123 = pw(M1 * M2 % M3, M3 - 2, M3);
       for (int i = 0; i < (int)C.size(); i++) {
           int x1 = c1[i];
           int x2 = ((c2[i] - x1) % M2 + M2) % M2 * i12 % M2;
           int t = (x1 + x2 * M1) % M3;
           int x3 = ((c3[i] - t) % M3 + M3) % M3 * i123 % M3;
           __int128 X = (__int128)x1 + (__int128)x2 * M1 + (__int128)x3 * M1 * M2;
           C[i] = (int)(X % mod);
       }
       return C;
   }

   const int P = 19260817;

   signed main() {
       int n, m;
       cin >> n >> m;
       vector<int> cnt(m + 1), inv(m + 1), g(m + 1), gp(m), f(m + 1);
       for (int i = 0; i < n; i++) {
           int v;
           cin >> v;
           if (v <= m) cnt[v]++;
       }
       inv[1] = 1;
       for (int i = 2; i <= m; i++) inv[i] = (P - P / i) * inv[P % i] % P;
       for (int v = 1; v <= m; v++)
           if (cnt[v])
               for (int k = v; k <= m; k += v) g[k] = (g[k] + cnt[v] * inv[k / v]) % P;
       for (int i = 0; i < m; i++) gp[i] = (i + 1) * g[i + 1] % P;
       function<void(int, int)> cdq = [&](int l, int r) {
           if (l == r) {
               if (l == 0) f[0] = 1;
               return;
           }
           int mid = (l + r) / 2;
           cdq(l, mid);
           vector<int> A(f.begin() + l, f.begin() + mid + 1), B(gp.begin(), gp.begin() + (r - l));
           vector<int> C = multiply(A, B, P);
           for (int k = mid + 1; k <= r; k++) f[k] = (f[k] + C[k - 1 - l] * inv[k]) % P;
           cdq(mid + 1, r);
       };
       cdq(0, m);
       int ans = 0;
       for (int k = 1; k <= m; k++) ans = (ans + f[k]) % P;
       cout << ans << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: ln is $O(m \log m)$; exp by CDQ is $O(m \log^2 m)$, each product over 3 moduli, so the constant is large.
   - **The three-modulus combination needs `__int128`**: the true value is below $M_1 M_2 M_3 \approx 4.6 \times 10^{26}$, beyond `long long`.
   - **The CDQ formula**: $F' = F \cdot (\ln F)'$, i.e. $k f_k = \sum_{i<k} f_i \cdot (k-i) g_{k-i}$. `gp[j]` stores $(j + 1) g_{j+1}$; once the left half of $f$ is final it contributes to the right half.
   - **Direct DP is $O(nm)$ here**: $2.5 \times 10^9$, too slow; only after merging equal volumes does the ln step become a harmonic series.

### 2.6 Simplify the Closed Form First: Nowcoder Convolution

**The pattern is "sum the powers of $F$": $\sum_{i \ge 1} F^i = \dfrac{F}{1 - F}$, and substituting $F$'s closed form often gives a linear recurrence, with no NTT at all.**

[Nowcoder IOI Weekly 17 (Advanced) B: Convolution](https://ac.nowcoder.com/acm/contest/5857/B)

1. **Statement**: $f_0 = 0$, $f_1 = 1$, $f_i = a f_{i-1} + b f_{i-2}$, $F(x) = \sum_{i \ge 1} f_i x^i$. Find the coefficient of $x^n$ in $\sum_{i \ge 1} F(x)^i$ mod 998244353 ($n \le 2 \times 10^6$).
2. **Idea**
   1. **$F$'s closed form**: by [G2](/algo/g2-ogf-modeling/) 1.5, item 3, $F = \dfrac{x}{1 - a x - b x^2}$.
   2. **Geometric sum**: $\sum_{i \ge 1} F^i = \dfrac{F}{1 - F}$ (valid formally since $F(0) = 0$).
   3. **Substitute and simplify**:

      $$\frac{F}{1 - F} = \frac{x}{1 - a x - b x^2 - x} = \frac{x}{1 - (a + 1) x - b x^2}.$$

   4. **Read it as a recurrence**: the coefficients satisfy $g_n = (a + 1) g_{n-1} + b g_{n-2}$ with $g_0 = 0$, $g_1 = 1$, $O(n)$.
   5. **Check the sample**: with $a = b = 1$, $g = 0, 1, 2, 5$, so $n = 3$ gives 5.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 998244353;

   signed main() {
       int n, a, b;
       cin >> n >> a >> b;
       int g0 = 0, g1 = 1;
       for (int i = 2; i <= n; i++) {
           int g2 = ((a + 1) % M * g1 + b % M * g0) % M;
           g0 = g1;
           g1 = g2;
       }
       cout << g1 << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(n)$.
   - **Inversion also works**: $\dfrac{F}{1-F}$ by the inverse of 1.4 is $O(n \log n)$, with a large constant at $n = 2 \times 10^6$. **If the closed form simplifies, simplify first.**

## Practice

The note after each problem says which section it uses.

**Required**

1. [Luogu P4238 Polynomial Inverse](https://www.luogu.com.cn/problem/P4238), [P4725 Polynomial Logarithm](https://www.luogu.com.cn/problem/P4725), [P4726 Polynomial Exponential](https://www.luogu.com.cn/problem/P4726): 1.4, the templates.
2. [POJ 3734 Blocks](http://poj.org/problem?id=3734): 2.1.
3. [Luogu P4841 City Planning](https://www.luogu.com.cn/problem/P4841): 2.2.
4. [CF 891E Lust](https://codeforces.com/problemset/problem/891/E): 2.3.
5. [CF 438E The Child and Binary Tree](https://codeforces.com/problemset/problem/438/E): 2.4.
6. [Nowcoder Practice Contest 24 F: Three Wheels](https://ac.nowcoder.com/acm/contest/157/F): 2.5.
7. [Nowcoder IOI Weekly 17 (Advanced) B: Convolution](https://ac.nowcoder.com/acm/contest/5857/B): 2.6.

## Related Posts

- Every operation in 1.4 is built from `multiply` in [G1](/algo/g1-convolution-ntt/).
- Choosing OGF or EGF in 1.1 is question 4 of [G2](/algo/g2-ogf-modeling/) 1.4, "are the objects labelled": with labels, the factor is divided by $n!$.
- The ln expansion of 2.5 uses the harmonic-series enumeration of multiples from [N1](/algo/n1-number-theory-facts/) 1.4.
- The Stirling and Bell numbers of 1.2 are treated systematically in [G4](/algo/g4-distribution-models/): the twelvefold way and how to compute a row or a column.
