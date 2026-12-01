---
title: "F1: FWT and SOS DP"
date: 2026-12-01
slug: "f1-fwt-sos"
categories: [Combinatorics]
tags: [math, combinatorics, fwt, sos-dp]
description: "Convolution where index addition becomes a bitwise operation: the OR transform is the subset sum, AND is the superset sum, XOR is a signed sum, all done bit by bit with butterflies, each of forward transform, pointwise product and inverse in O(n 2^n). The subset sum on its own is SOS DP, and with max instead of + it is the best over all subsets; layering by size gives subset convolution. Problems: CF 662C XOR convolution, CF 453D powers of point values and an even modulus, CF 1464E a geometric series of convolutions, Nowcoder Challenge 36 G an XOR product of binomials, CCPC 2025 Online H max-SOS, HDU multi-school Profiteer boolean SOS, ABC 236 Ex set partitions."
weight: 26
math: true
toc: true
---
At the end of a bitmask problem you often find a formula like this:

$$c_k = \sum_{i \mathbin{\mathrm{op}} j = k} a_i \, b_j, \qquad \mathrm{op} \in \{\,\mid,\ \&,\ \oplus\,\}.$$

- **It differs from the convolution in [G1](/algo/g1-convolution-ntt/) in one place**: index addition is replaced by bitwise OR, AND or XOR. Computing it directly is $O(4^n)$; FWT (the fast Walsh–Hadamard transform) brings it down to $O(n 2^n)$.
- **FWT follows the same pipeline as NTT**: forward transform, pointwise product, inverse transform. What you need in a contest is what each of the three convolutions transforms into and why that turns it into a pointwise product; copying a template is enough for the rest.
- **The forward OR transform is the subset sum, i.e. SOS DP**: with max in place of addition it becomes the most common move in bitmask DP, "the best over all subsets", and many problems only use this half.
- **The hard part is recognising it**: the statement says "flip some rows", "the probability that the XOR is 0", "split the set into two parts", never $\sum_{i \oplus j = k}$. Section 2 shows how each of these shapes turns into the formula above.

## 1. Bitwise Convolution and FWT

### 1.1 Indices Are Sets

**A subset of $n$ elements is an $n$-bit number: intersection, union and symmetric difference are bitwise AND, OR and XOR.**

1. **The three convolutions**
   - **OR convolution**: $c_S = \sum_{i \cup j = S} a_i b_j$; the two parts together are exactly $S$, overlap allowed.
   - **AND convolution**: $c_S = \sum_{i \cap j = S} a_i b_j$; the common part is exactly $S$.
   - **XOR convolution**: $c_S = \sum_{i \oplus j = S} a_i b_j$; the symmetric difference is exactly $S$, overlapping elements cancel.
2. **Example**: for $n = 1$ the indices are 0 and 1. OR convolution gives $c_0 = a_0 b_0$, $c_1 = a_0 b_1 + a_1 b_0 + a_1 b_1$; XOR convolution gives $c_0 = a_0 b_0 + a_1 b_1$, $c_1 = a_0 b_1 + a_1 b_0$.
3. **Enumerating all subsets of a set**
   - **The loop**: `for (T = S; T; T = (T - 1) & S)` visits the non-empty subsets of $S$ from largest to smallest; handle the empty set separately.
   - **Over all $S$ it takes $3^n$ steps in total**: each element is in one of three states, not in $S$, in $S$ but not in $T$, or in $T$. For $n = 16$ that is about $4.3 \times 10^7$, fine; for $n = 20$ it is about $3.5 \times 10^9$, too slow, and that is when you need the transforms below.

### 1.2 FWT: Transform, Pointwise Product, Inverse

**For each convolution, find a transform that computes one sum for each $S$, such that "$i$ and $j$ together satisfy the condition" splits into "$i$ satisfies it and $j$ satisfies it"; the convolution then becomes a pointwise product.**

$$
\underbrace{(\text{forward})}_{O(n 2^n)} \;+\;
\underbrace{(\text{pointwise product})}_{O(2^n)} \;+\;
\underbrace{(\text{inverse})}_{O(n 2^n)}
\;=\; O(n 2^n).
$$

1. **OR convolution: the transform is the subset sum**
   - **Definition**: $\hat a_S = \sum_{i \subseteq S} a_i$.
   - **Why it becomes a pointwise product**: $i \cup j \subseteq S$ holds exactly when $i \subseteq S$ and $j \subseteq S$, so

     $$\hat c_S = \sum_{k \subseteq S} \sum_{i \cup j = k} a_i b_j = \sum_{i \cup j \subseteq S} a_i b_j = \Big(\sum_{i \subseteq S} a_i\Big) \Big(\sum_{j \subseteq S} b_j\Big) = \hat a_S \, \hat b_S.$$

   - **The inverse subtracts the subset sums back out**: the two are a pair, like prefix sums and differences.
   - **Check $n = 1$**: $\hat a = (a_0,\ a_0 + a_1)$, the pointwise product is $(a_0 b_0,\ (a_0 + a_1)(b_0 + b_1))$, and subtracting back gives $c_1 = (a_0 + a_1)(b_0 + b_1) - a_0 b_0 = a_0 b_1 + a_1 b_0 + a_1 b_1$, matching the example in 1.1.

   > **The essence of FWT**: find a sum that splits "together they satisfy the condition" into "each side satisfies it on its own", and the convolution becomes a product.

2. **AND convolution: the transform is the superset sum**
   - **Definition**: $\hat a_S = \sum_{i \supseteq S} a_i$.
   - **Why**: $i \cap j \supseteq S$ holds exactly when $i \supseteq S$ and $j \supseteq S$; the derivation is the same as for OR.
3. **XOR convolution: the transform carries signs**
   - **Definition**: $\hat a_S = \sum_i (-1)^{|i \cap S|} a_i$.
   - **Why**: the number of elements of $i \oplus j$ inside $S$ has the same parity as $|i \cap S| + |j \cap S|$ (elements in both cancel, removing 2 at a time). So $(-1)^{|(i \oplus j) \cap S|} = (-1)^{|i \cap S|} (-1)^{|j \cap S|}$, and the sum splits into a product of the two sides.
   - **The inverse is the forward transform again, divided by $2^n$**: applying the forward transform twice multiplies every entry by $2^n$.
   - **Relation to NTT**: treat each bit as a variable $x_b$; XOR is multiplication of multivariate polynomials with $x_b^2 = 1$ in every bit, and the transform evaluates at $x_b = 1$ and $x_b = -1$ in every bit. NTT evaluates at roots of unity; here the points are $\pm 1$.
   - **Check $n = 1$**: $\hat a = (a_0 + a_1,\ a_0 - a_1)$. $\hat c_1 = c_0 - c_1 = a_0 b_0 + a_1 b_1 - a_0 b_1 - a_1 b_0 = (a_0 - a_1)(b_0 - b_1)$.
4. **All three transforms work bit by bit**
   - **The bits do not interact**: $i \subseteq S$ means $i_b \le S_b$ in every bit; $(-1)^{|i \cap S|}$ is the product of one sign per bit. So the whole transform can be done one bit at a time.
   - **For bit $b$**: replace every pair $(u, v)$ of indices that differ only in bit $b$ ($u$ has a 0 there, $v$ a 1). This step is the butterfly, and the three convolutions differ only here:

     | Convolution | Forward | Inverse |
     |---|---|---|
     | OR | $(u,\ u + v)$ | $(u,\ v - u)$ |
     | AND | $(u + v,\ v)$ | $(u - v,\ v)$ |
     | XOR | $(u + v,\ u - v)$ | $\big(\frac{u + v}{2},\ \frac{u - v}{2}\big)$ |

   - **After all $n$ bits you have the whole transform**: $2^{n-1}$ pairs per bit, $O(n 2^n)$ in total.
5. **When you need only one entry after the inverse, single-point inclusion–exclusion is enough**
   - **The OR inverse at $S$**: $c_S = \sum_{T \subseteq S} (-1)^{|S \setminus T|} \hat c_T$, $O(2^n)$ for one point.
   - **The XOR inverse at 0**: $c_0 = 2^{-n} \sum_T \hat c_T$, the average of the point values.
   - **When this pays off**: when you repeatedly need "the value at the full set after convolving $d$ copies" for $d = 1, 2, \dots$, a single point each time saves a factor of $n$ over the whole inverse. The answers in 2.3 and 2.4 are read off this way.

#### Complexity

Forward and inverse are $O(n 2^n)$ each, the product $O(2^n)$. For $n = 20$ one transform is about $2 \times 10^7$ additions.

#### Template (mod 998244353)

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int M = 998244353;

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

void fwt(vector<int> &a, int op, bool inv) {
    int n = a.size();
    for (int len = 1; len < n; len <<= 1)
        for (int i = 0; i < n; i += len << 1)
            for (int j = i; j < i + len; j++) {
                int u = a[j], v = a[j + len];
                if (op == 0) {
                    if (inv) a[j + len] = (v - u + M) % M;
                    else a[j + len] = (u + v) % M;
                } else if (op == 1) {
                    if (inv) a[j] = (u - v + M) % M;
                    else a[j] = (u + v) % M;
                } else {
                    a[j] = (u + v) % M;
                    a[j + len] = (u - v + M) % M;
                }
            }
    if (inv && op == 2) {
        int iv = qp(n);
        for (int &x : a) x = x * iv % M;
    }
}

vector<int> conv(vector<int> a, vector<int> b, int op) {
    fwt(a, op, false);
    fwt(b, op, false);
    for (int i = 0; i < (int)a.size(); i++) a[i] = a[i] * b[i] % M;
    fwt(a, op, true);
    return a;
}

vector<int> subset_conv(vector<int> f, vector<int> g, int n) {
    int N = 1 << n;
    vector<vector<int>> F(n + 1, vector<int>(N)), G(n + 1, vector<int>(N)), H(n + 1, vector<int>(N));
    for (int S = 0; S < N; S++) {
        F[__builtin_popcountll(S)][S] = f[S];
        G[__builtin_popcountll(S)][S] = g[S];
    }
    for (int k = 0; k <= n; k++) {
        fwt(F[k], 0, false);
        fwt(G[k], 0, false);
    }
    for (int k = 0; k <= n; k++)
        for (int i = 0; i <= k; i++)
            for (int S = 0; S < N; S++) H[k][S] = (H[k][S] + F[i][S] * G[k - i][S]) % M;
    for (int k = 0; k <= n; k++) fwt(H[k], 0, true);
    vector<int> h(N);
    for (int S = 0; S < N; S++) h[S] = H[__builtin_popcountll(S)][S];
    return h;
}
```

- **`op` in `fwt`**: 0 is OR, 1 is AND, 2 is XOR; with `inv` true it does the inverse. The three differ only in the butterfly, as in the table above.
- **Input to `conv`**: two arrays of the same power-of-two length, values already in $[0, M)$.
- **`subset_conv`**: subset convolution, explained in 1.4.

### 1.3 SOS DP: the Subset Sum Is a Prefix Sum Taken Bit by Bit

**The forward OR transform on its own is SOS DP (sum over subsets): for every $S$, the sum over all its subsets, in $O(n 2^n)$ instead of the $O(3^n)$ of enumerating subsets in 1.1.**

1. **The code is the loop of the OR transform**

   ```cpp
   for (int b = 0; b < n; b++)
       for (int S = 0; S < (1 << n); S++)
           if (S >> b & 1) f[S] += f[S ^ (1 << b)];
   ```

   - **Why it is right**: after bits $0..b$, `f[S]` is the sum over the subsets $T$ of $S$ that differ from $S$ only in bits $0..b$. Each new bit merges in the half where that bit is 0. It is a prefix sum in $n$ dimensions of length 2 each, the same idea as a 2D prefix sum done first by rows and then by columns.
   - **The bit loop must be outside**: then each $T$ reaches `f[S]` along exactly one path; with $S$ outside, values are counted more than once.
   - **Superset sums**: change the condition to `!(S >> b & 1)` and add `f[S | (1 << b)]`.
2. **Addition can be replaced by other operations**
   - **What can replace it**: any associative and commutative operation. max or min gives "the best over all subsets", boolean OR gives "does some subset qualify", multiplication gives the product over all subsets.
   - **After the replacement there is no inverse**: max cannot be subtracted back, so the max version only gives "the best over all subsets"; it cannot do the transform–product–inverse of 1.2.
   - **Pull and push are equivalent**: `f[S] = max(f[S], f[S ^ bit])` pulls from a subset, `f[S | bit] = max(f[S | bit], f[S])` pushes to a superset; with the same loop order they give the same result.
3. **Max-plus subset convolution speeds up only in special cases**
   - **In general**: $h_S = \max_{T \subseteq S} \big(f_T + W_{S \setminus T}\big)$ needs subset enumeration, $O(3^n)$. max has no inverse, so FWT does not apply.
   - **$W$ additive, $W_U = \sum_{i \in U} w_i$**: $h_S = W_S + \max_{T \subseteq S} (f_T - W_T)$, and the second part is max-SOS, $O(n 2^n)$. Problem 2.5 is this case.
   - **$W$ depends only on size, $W_U = w_{|U|}$**: first use SOS to get $\text{best}_k[S] = \max_{T \subseteq S, |T| = k} f_T$ (each $S$ stores an array of length $n + 1$, and propagation keeps $k$), then $h_S = \max_k \big(\text{best}_k[S] + w_{|S| - k}\big)$, $O(n^2 2^n)$.

### 1.4 Subset Convolution: the Two Parts May Not Overlap

**$h_S = \sum_{T \subseteq S} f_T \, g_{S \setminus T}$ splits $S$ into two disjoint parts; OR convolution also counts overlapping splits, and layering by number of elements filters them out.**

1. **Why layering filters out overlaps**: if $i \cup j = S$ then $|i| + |j| \ge |S|$, **with equality exactly when $i \cap j = \varnothing$**. So keep only the pairs with $|i| + |j| = |S|$.
2. **The method**
   - **Split by size**: $F_k[S] = f_S$ when $|S| = k$, 0 otherwise; $G_k$ likewise.
   - **OR-transform every layer**: $n + 1$ layers, $O(n^2 2^n)$.
   - **Convolve over sizes**: $\hat H_k = \sum_{i=0}^{k} \hat F_i \, \hat G_{k-i}$ pointwise, $O(n^2 2^n)$.
   - **Inverse, then take the diagonal**: $h_S = H_{|S|}[S]$. At $S$, $H_k$ is $\sum_{i \cup j = S,\ |i| + |j| = k} f_i g_j$, and $k = |S|$ leaves exactly the disjoint pairs.
3. **When not to use it**: for $n$ up to about 16, enumerating subsets directly (1.1, $O(3^n)$) is easier to write; 2.7 does that.

#### Complexity

$O(n^2 2^n)$. For $n = 20$ that is about $4 \times 10^8$ multiply-adds, and memory is $3(n + 1) 2^n$ numbers, about 500 MB as `long long`; switch to 32-bit integers or multiply into $H$ in place right after transforming.

## 2. Recognising Bitwise Convolution

### 2.1 Flipping Some Rows: XOR Convolution, CF 662C

**The pattern is "enumerate a mask $s$; the answer is $\sum_x \text{cnt}_x \, w(x \oplus s)$": that is exactly the XOR convolution at $s$.**

[CF 662C Binary Table](https://codeforces.com/problemset/problem/662/C)

1. **Statement**: an $n \times m$ table of 0s and 1s; any number of times you may invert a whole row or a whole column. Find the minimum number of 1s left ($n \le 20$, $m \le 10^5$).
2. **Idea**
   - **There are only $2^n$ row flips, and once fixed the columns are independent**: let $s$ be the set of flipped rows. Column $j$ was the mask $x_j$ and becomes $x_j \oplus s$, with $\mathrm{popcount}(x_j \oplus s)$ ones; the column can still be flipped, so it keeps $w(x_j \oplus s)$, where $w(x) = \min(\mathrm{popcount}(x),\ n - \mathrm{popcount}(x))$.
   - **Count columns by mask**: let $\text{cnt}_x$ be the number of columns with mask $x$,

     $$\text{ans}_s = \sum_{j} w(x_j \oplus s) = \sum_x \text{cnt}_x \, w(x \oplus s) = \sum_{x \oplus y = s} \text{cnt}_x \, w_y.$$

     The last step sets $y = x \oplus s$, so $x \oplus y = s$: the XOR convolution of $\text{cnt}$ and $w$.
   - **Direct enumeration is $2^n m \approx 10^{11}$**: with the convolution it is $O(n 2^n)$, and the answer is $\min_s \text{ans}_s$.
   - **The modulus does not affect the answer**: the true values are at most $nm / 2 \le 10^6$, below the modulus, so computing mod 998244353 gives the true values.

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n, m;
       cin >> n >> m;
       vector<string> s(n);
       for (int i = 0; i < n; i++) cin >> s[i];
       int N = 1 << n;
       vector<int> cnt(N), w(N);
       for (int j = 0; j < m; j++) {
           int x = 0;
           for (int i = 0; i < n; i++)
               if (s[i][j] == '1') x |= 1LL << i;
           cnt[x]++;
       }
       for (int x = 0; x < N; x++) {
           int p = __builtin_popcountll(x);
           w[x] = min(p, n - p);
       }
       vector<int> c = conv(cnt, w, 2);
       cout << *min_element(c.begin(), c.end()) << "\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(nm + n 2^n)$.
   - **Enumerate the rows instead**: $n \le 20$ while $m$ is large is the signal to enumerate the small dimension and count the large one by state.

### 2.2 The Same Convolution $t$ Times: Powers of Point Values, CF 453D

**Convolution is associative, so $t$ convolutions become the $t$-th power of each point value after the transform.**

[CF 453D Little Pony and Elements of Harmony](https://codeforces.com/problemset/problem/453/D)

1. **Statement**: nodes $0, \dots, 2^m - 1$ with $e_i[u] = \sum_v e_{i-1}[v] \, b[\mathrm{popcount}(u \oplus v)]$. Given $e_0$ and $b$, find $e_t$ modulo $p$ ($m \le 20$, $t \le 10^{18}$, $2 \le p \le 10^9$).
2. **Idea**
   - **One step is one XOR convolution**: let $c_x = b[\mathrm{popcount}(x)]$; then $e_i = e_{i-1} \ast c$ ($\ast$ is XOR convolution), so $e_t = e_0 \ast c^{\ast t}$.
   - **Raise point values to a power after the transform**: $\hat e_t = \hat e_0 \cdot \hat c^{\,t}$: forward transform, $2^m$ fast powers, inverse.
   - **$\hat c$ depends only on $\mathrm{popcount}(S)$**: $c$ depends only on the number of 1s in the index and does not change when two bits are swapped, so neither does $\hat c_S$, which depends only on $|S|$. Only $m + 1$ powers are needed.
   - **The modulus may be even, so 2 has no inverse**: the XOR inverse divides by $2^m$. Work modulo $p \cdot 2^m$ instead: two forward transforms give $2^m e_t$, whose value modulo $p \cdot 2^m$ is exactly $2^m (e_t \bmod p)$; finally divide exactly by $2^m$.
   - **The modulus reaches $10^9 \times 2^{20} \approx 10^{15}$**: a product of two such numbers overflows `long long`, so use `__int128`.

   ```cpp
   int P;

   int mul(int a, int b) {
       return (__int128)a * b % P;
   }

   int pw(int a, int e) {
       int r = 1 % P;
       a %= P;
       while (e > 0) {
           if (e & 1) r = mul(r, a);
           a = mul(a, a);
           e >>= 1;
       }
       return r;
   }

   void fwt_xor(vector<int> &a) {
       int n = a.size();
       for (int len = 1; len < n; len <<= 1)
           for (int i = 0; i < n; i += len << 1)
               for (int j = i; j < i + len; j++) {
                   int u = a[j], v = a[j + len];
                   a[j] = (u + v) % P;
                   a[j + len] = (u - v + P) % P;
               }
   }

   signed main() {
       int m, t, p;
       cin >> m >> t >> p;
       int N = 1LL << m;
       P = p * N;
       vector<int> e(N), b(m + 1), c(N), pk(m + 1);
       for (int i = 0; i < N; i++) {
           cin >> e[i];
           e[i] %= P;
       }
       for (int i = 0; i <= m; i++) cin >> b[i];
       for (int i = 0; i < N; i++) c[i] = b[__builtin_popcountll(i)] % P;
       fwt_xor(e);
       fwt_xor(c);
       for (int k = 0; k <= m; k++) pk[k] = pw(c[(1LL << k) - 1], t);
       for (int i = 0; i < N; i++) e[i] = mul(e[i], pk[__builtin_popcountll(i)]);
       fwt_xor(e);
       for (int i = 0; i < N; i++) cout << e[i] / N % p << "\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(m 2^m + m \log t)$.
   - **Do not reduce mod $p$ and then divide**: when $p$ is even, $2^m$ has no inverse modulo $p$, so $2^m$ has to stay inside the modulus.
   - **The inverse is the forward transform**: the XOR inverse is the forward transform followed by division by $2^m$; the code divides by `N` exactly after the third call to `fwt_xor`.

### 2.3 The Probability That the XOR Is 0: a Geometric Series of Convolutions, CF 1464E

**"Place $K$ items at random, $K$ geometrically distributed" becomes a geometric series at each point value after the transform, and the sum becomes a reciprocal.**

[CF 1464E No Game No Life](https://codeforces.com/problemset/problem/1464/E)

1. **Statement**: a DAG with $n$ vertices and $m$ edges ($n, m \le 10^5$); each vertex can hold any number of chips, and two players alternately move one chip along an edge; whoever cannot move loses. Before the game, repeatedly pick $v$ uniformly from $1..n+1$: if $v \le n$ put a chip on vertex $v$, if $v = n + 1$ start the game. Find the probability that the first player wins, modulo 998244353.
2. **Idea**
   - **Sprague–Grundy**: a position with many chips is the sum of the chips, and the first player loses exactly when the XOR of the SG values of the chips' vertices is 0.
   - **The SG distribution of one chip**: let $\text{cnt}_x$ be the number of vertices with SG value $x$; one chip lands on SG value $x$ with probability $\text{cnt}_x / n$. The XOR distribution of $k$ chips is its $k$-fold XOR convolution.
   - **The number of chips is geometric**: exactly $k$ chips with probability $\frac{1}{n+1} \big(\frac{n}{n+1}\big)^k$.
   - **Sum pointwise after the transform**: at each point $S$, with $\hat q_S = \widehat{\text{cnt}}_S / n$,

     $$\sum_{k \ge 0} \frac{1}{n+1} \Big(\frac{n}{n+1}\Big)^k \hat q_S^{\,k} = \frac{1}{n + 1 - n \hat q_S} = \frac{1}{n + 1 - \widehat{\text{cnt}}_S}.$$

     $|\hat q_S| \le 1$, so the ratio has absolute value below 1 and the series converges.
   - **Only the value at 0 is needed**: the probability that the first player loses is the inverse at 0, i.e. the average of these reciprocals (the single point of 1.2). The answer is 1 minus that.
   - **SG values are small**: a vertex with SG value $k$ must have edges to vertices with SG values $0..k-1$, and so on down, using at least $k(k+1)/2$ edges, so SG values are at most about $\sqrt{2m} \approx 447$ and length 512 is enough.

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n, m;
       cin >> n >> m;
       vector<vector<int>> g(n + 1);
       vector<int> deg(n + 1);
       for (int i = 0; i < m; i++) {
           int u, v;
           cin >> u >> v;
           g[u].push_back(v);
           deg[v]++;
       }
       vector<int> ord;
       for (int u = 1; u <= n; u++)
           if (deg[u] == 0) ord.push_back(u);
       for (int i = 0; i < (int)ord.size(); i++)
           for (int v : g[ord[i]]) {
               deg[v]--;
               if (deg[v] == 0) ord.push_back(v);
           }
       const int L = 512;
       vector<int> sg(n + 1), cnt(L), seen(L + 1);
       for (int i = n - 1; i >= 0; i--) {
           int u = ord[i];
           for (int v : g[u]) seen[sg[v]] = u;
           int x = 0;
           while (seen[x] == u) x++;
           sg[u] = x;
           cnt[x]++;
       }
       fwt(cnt, 2, false);
       int s = 0;
       for (int S = 0; S < L; S++) s = (s + qp(((n + 1 - cnt[S]) % M + M) % M)) % M;
       cout << (1 - s * qp(L) % M + M) % M << "\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(n + m + L \log L)$ with $L = 512$.
   - **Estimate the bound on SG values**: a length based on $n$ would be $2^{17}$, which also passes, but the $\sqrt{2m}$ estimate is what tells you 512 is enough.
   - **The same trick computes inverses**: the identity of XOR convolution is $x^0$, which transforms to all ones, so the inverse of $f$ is the pointwise reciprocal followed by the inverse transform.

### 2.4 An XOR Product of $(1 + b x^a)$: Nowcoder Challenge 36 G

**A product of $n$ two-term factors: each factor's transform takes only two values at every point, so the whole product can be multiplied out bit by bit without convolving the factors one at a time.**

[Nowcoder Challenge 36 G, Nim Game](https://ac.nowcoder.com/acm/contest/3782/G)

1. **Statement**: $n$ numbers $a_1, \dots, a_n$, the $i$-th with weight $b_i$. Choose at least 2 of them with XOR 0; sum the product of weights over all such choices, modulo 998244353 ($n \le 10^7$, $1 \le a_i, b_i \le 10^5$).
2. **Idea**
   - **As a set power series**: the answer is the coefficient of $x^0$ in $\prod_i (1 + b_i x^{a_i})$ (multiplied under XOR) minus 1 for the empty set. Since $a_i \ge 1$, a single number never has XOR 0, so nothing else needs subtracting.
   - **Each factor's transform takes two values**: the transform of $1 + b x^a$ at $S$ is $1 + b (-1)^{|a \cap S|}$, which is $1 + b$ when $|a \cap S|$ is even and $1 - b$ when it is odd.
   - **Group by $a$**: $\text{even}_a = \prod_{a_i = a} (1 + b_i)$, $\text{odd}_a = \prod_{a_i = a} (1 - b_i)$. The transform of the product is $\hat P_S = \prod_a \big(\text{even}_a \text{ or } \text{odd}_a\big)$, chosen by the parity of $|a \cap S|$.
   - **Compute it for all $S$ at once with a multiplicative butterfly**: each index stores a pair $(E, O)$, the product assuming the parity over the bits seen so far is even or odd. Merging a pair for bit $b$ (low half $\ell$, high half $h$, whose $a$ has a 1 in this bit):
     - **$S$ has a 0 in this bit**: the high half's parity is unchanged, $E' = E_\ell E_h$, $O' = O_\ell O_h$.
     - **$S$ has a 1 in this bit**: the high half's parity flips, $E' = E_\ell O_h$, $O' = O_\ell E_h$.
   - **Reading off the answer**: after all bits, $E[S] = \hat P_S$; the coefficient of $x^0$ is their average (the single point of 1.2).
   - **Check**: $a = (1, 1)$, $b = (2, 3)$; the only choice is both, answer 6. $E_1 = 3 \cdot 4 = 12$, $O_1 = (-1)(-2) = 2$, and index 0 holds 1 and 1. Merging the one bit gives $E[0] = 12$, $E[1] = 2$; the average is 7, minus 1 gives 6.

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       const int N = 1 << 17;
       vector<int> E(N, 1), O(N, 1);
       int n;
       cin >> n;
       for (int i = 0; i < n; i++) {
           int a, b;
           cin >> a >> b;
           E[a] = E[a] * (1 + b) % M;
           O[a] = O[a] * ((1 - b + M) % M) % M;
       }
       for (int len = 1; len < N; len <<= 1)
           for (int i = 0; i < N; i += len << 1)
               for (int j = i; j < i + len; j++) {
                   int e0 = E[j], o0 = O[j], e1 = E[j + len], o1 = O[j + len];
                   E[j] = e0 * e1 % M;
                   O[j] = o0 * o1 % M;
                   E[j + len] = e0 * o1 % M;
                   O[j + len] = o0 * e1 % M;
               }
       int s = 0;
       for (int S = 0; S < N; S++) s = (s + E[S]) % M;
       cout << (s * qp(N) % M - 1 + M) % M << "\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(n + N \log N)$ with $N = 2^{17}$. Transforming factor by factor is $O(nN)$, and divide-and-conquer FWT costs an extra $\log$.
   - **The input has $2 \times 10^7$ numbers**: in a contest, switch to a `getchar` fast reader.
   - **The signal**: many factors with only one or two terms each; look at what each factor looks like after the transform.

### 2.5 The Best Over All Subsets: Max-SOS, CCPC 2025 Online H

**When a bitmask DP transition is "split $S$ into an old part and a new part and take the best", and the new part's gain is additive over elements, the $3^n$ subset enumeration becomes $n 2^n$ SOS.**

[QOJ 14554 Teachers](https://qoj.ac/contest/2534/problem/14554)

1. **Statement**: $n \le 14$ courses, $m \le 50$ teachers, time limit $T \le 50$. Course $i$ has an ability level from 0 to $k$, with gain $v_{i,a}$ at level $a$, non-decreasing in $a$. Each teacher takes some time and, when chosen, raises several courses to at least given levels. Choose some teachers; their times add up. For each $i = 1..T$, find the maximum total gain with total time at most $i$.
2. **Idea**
   - **Each course only cares about the teacher who gives it the highest level**: gain is non-decreasing in level, so the total is the sum over courses of the best gain among the chosen teachers (plus the default of doing nothing). Treat the default as a teacher with time 0, and let $\text{val}_p[j]$ be what teacher $p$ gives course $j$.
   - **State**: $f[t][S]$ is the maximum gain over the courses in $S$ with time at most $t$. It starts at the default gain $\sum_{j \in S} v_{j,0}$.
   - **Add one teacher, with $t$ descending as in 0/1 knapsack**: split $S$ into $A$, still served by earlier teachers, and $S \setminus A$, now served by the new one,

     $$G[S] = \max_{A \subseteq S} \Big( f[t][A] + \sum_{j \in S \setminus A} \text{val}[j] \Big), \qquad f[t + t_p][S] \leftarrow \max\big(f[t + t_p][S],\ G[S]\big).$$

   - **Enumerating subsets is too slow**: $3^{14} \approx 4.8 \times 10^6$ each time, times $m T = 2500$, about $1.2 \times 10^{10}$.
   - **The new part's gain is additive over elements, so this is the max-SOS of 1.3**: $G[S] = W_S + \max_{A \subseteq S} (f[t][A] - W_A)$, where $W$ is the subset sum of $\text{val}$. The code uses the push form directly: bit by bit it decides whether this course goes to the new teacher, adding $\text{val}[j]$ if so. After bits $0..j$, $G[S]$ is the best over the splits where $A$ is missing from $S$ only in bits $0..j$; the proof is the same as in 1.3.

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n, m, k, T;
       cin >> n >> m >> k >> T;
       vector<vector<int>> V(n, vector<int>(k + 1));
       for (int i = 0; i < n; i++)
           for (int a = 0; a <= k; a++) cin >> V[i][a];
       int N = 1LL << n;
       vector<int> base(N);
       for (int S = 1; S < N; S++) {
           int b = __builtin_ctzll(S);
           base[S] = base[S ^ (1LL << b)] + V[b][0];
       }
       vector<vector<int>> f(T + 1, base);
       for (int p = 0; p < m; p++) {
           int h, tp;
           cin >> h >> tp;
           vector<int> val(n);
           for (int j = 0; j < n; j++) val[j] = V[j][0];
           for (int q = 0; q < h; q++) {
               int x, y;
               cin >> x >> y;
               x--;
               val[x] = max(val[x], V[x][y]);
           }
           for (int t = T - tp; t >= 0; t--) {
               vector<int> G = f[t];
               for (int j = 0; j < n; j++)
                   for (int S = 0; S < N; S++)
                       if (!(S >> j & 1)) G[S | (1LL << j)] = max(G[S | (1LL << j)], G[S] + val[j]);
               for (int S = 0; S < N; S++) f[t + tp][S] = max(f[t + tp][S], G[S]);
           }
       }
       for (int t = 1; t <= T; t++) cout << f[t][N - 1] << "\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(m T n 2^n)$, about $5.7 \times 10^8$ simple comparisons.
   - **$t$ must go downwards**: as in 0/1 knapsack, so each teacher is added at most once.
   - **This relies on the gain being additive**: if a teacher's gain on a group of courses is not the sum over the courses (say, with a bonus for the whole group), you are back in the general case of 1.3 point 3, $3^n$ only.

### 2.6 Passing "Invalid" Down to All Subsets: Boolean SOS, HDU Multi-School Profiteer

**"The chosen set is invalid when it misses some $g$" means "the chosen set is a subset of the complement of $g$": mark the complement, then let SOS pass the mark down to all its subsets.**

[HDU multi-school round 1, Profiteer (奸商)](https://acm.hdu.edu.cn/contest/problem?cid=1172&pid=1003)

1. **Statement**: a string of length $n$ over the 17 letters a to q. A substring is good if some pair of positions symmetric about its centre hold the same letter. For a cost $w_c$, letter $c$ may be "misread" as any letter from $c$ to q (chosen freshly for each check). Make every substring of length at least len readable as good, at minimum cost.
2. **Idea**
   - **Only one length needs checking**: an odd-length substring has a centre symmetric with itself, so it is always good; if every substring of even length $L$ is good, a longer even substring contains one of length $L$ around the same centre and is good too. So add 1 to an odd len and check that one length.
   - **A substring can be fixed exactly when the misread set hits some $g$**: every symmetric pair in it holds different letters, and only misreading the smaller letter can turn it into the larger one. Collect the smaller letter of every pair into a mask $g$; if the misread set $S$ meets $g$, this substring can be fixed.
   - **The invalid sets are all subsets of the complement of $g$**: $S \cap g = \varnothing$ exactly when $S \subseteq \overline{g}$. Mark $\overline{g}$, push the boolean OR down to subsets with SOS, and every unmarked set is valid.
   - **Take the cheapest valid set**: the cost of a set comes from the lowest bit, $\text{cost}[S] = \text{cost}[S \setminus \text{lowbit}] + w_{\text{lowbit}}$.

   ```cpp
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       const int K = 17, FULL = (1 << K) - 1;
       int T;
       cin >> T;
       while (T--) {
           int n;
           string s;
           cin >> n >> s;
           vector<int> w(K);
           for (int i = 0; i < K; i++) cin >> w[i];
           int len;
           cin >> len;
           if (len % 2 == 1) len++;
           vector<int> bad(FULL + 1), cost(FULL + 1);
           for (int i = 0; i + len <= n; i++) {
               bool ok = false;
               int g = 0;
               for (int j = 0; j < len / 2; j++) {
                   int c1 = s[i + j] - 'a', c2 = s[i + len - 1 - j] - 'a';
                   if (c1 == c2) {
                       ok = true;
                       break;
                   }
                   g |= 1LL << min(c1, c2);
               }
               if (!ok) bad[FULL ^ g] = 1;
           }
           for (int b = 0; b < K; b++)
               for (int S = 0; S <= FULL; S++)
                   if (S >> b & 1) bad[S ^ (1LL << b)] |= bad[S];
           for (int S = 1; S <= FULL; S++) cost[S] = cost[S & (S - 1)] + w[__builtin_ctzll(S)];
           int ans = LLONG_MAX;
           for (int S = 0; S <= FULL; S++)
               if (!bad[S]) ans = min(ans, cost[S]);
           cout << ans << "\n";
       }
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: enumerating substrings is $O(n \cdot \text{len})$, SOS is $O(17 \cdot 2^{17}) \approx 2.2 \times 10^6$.
   - **The mark goes down to subsets, not up to supersets**: if a set is invalid, its subsets have even fewer chances to meet $g$ and are invalid too.

### 2.7 Force Equalities, Then Include–Exclude: a Set-Partition DP, ABC 236 Ex

**"Pairwise distinct" is hard to count, while "these pairs are equal, the rest free" is easy; the forced edges join indices into components, and the inclusion–exclusion coefficient depends only on component sizes, so it becomes a sum over set partitions.**

[ABC 236 Ex Distinct Multiples](https://atcoder.jp/contests/abc236/tasks/abc236_h)

1. **Statement**: given $N$, $M$ and $D_1, \dots, D_N$ ($N \le 16$, $M \le 10^{18}$), count sequences $A$ with $1 \le A_i \le M$, $D_i \mid A_i$ and all entries pairwise distinct, modulo 998244353.
2. **Idea**
   - **Without distinctness**: the answer is $\prod_i \lfloor M / D_i \rfloor$.
   - **Include–exclude over "equal" edges**: over the $N$ indices, pick any edge set $E$, force both ends of each edge to be equal, and sum with sign $(-1)^{|E|}$ (the inclusion–exclusion of C0 2.5). After forcing, every number in a component $C$ is equal and must be divisible by every $D$ in the component: $\lfloor M / \operatorname{lcm}(D_C) \rfloor$ ways.
   - **Combine all edge sets with the same partition**: summing $(-1)^{|E|}$ over all connected graphs on $C$ gives $(-1)^{|C|-1} (|C| - 1)!$. Check $|C| = 3$: three paths give $+1$ each and the triangle gives $-1$, total 2, which is $2!$. So

     $$\text{ans} = \sum_{\text{partitions}} \prod_{C} g(C), \qquad g(C) = \Big\lfloor \frac{M}{\operatorname{lcm}(D_C)} \Big\rfloor (-1)^{|C|-1} (|C| - 1)!.$$

   - **Sum over set partitions by fixing the lowest element**: $\text{dp}[S] = \sum_{T \subseteq S,\ \text{lowbit}(S) \in T} g(T) \, \text{dp}[S \setminus T]$. Requiring $T$ to contain the lowest bit of $S$ counts each partition once. Enumerating subsets is $O(3^N)$, $3^{16} \approx 4.3 \times 10^7$.
   - **For somewhat larger $N$**: the sum is the exp of a set power series, doable in $O(N^2 2^N)$ with subset convolution; not needed for $N \le 16$.

   ```cpp
   signed main() {
       int n, up;
       cin >> n >> up;
       vector<int> d(n);
       for (int i = 0; i < n; i++) cin >> d[i];
       int N = 1LL << n;
       vector<int> L(N), g(N), fac(n + 1), dp(N);
       fac[0] = 1;
       for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % M;
       L[0] = 1;
       for (int S = 1; S < N; S++) {
           int b = __builtin_ctzll(S);
           int pre = L[S ^ (1LL << b)];
           if (pre > up) L[S] = up + 1;
           else {
               __int128 v = (__int128)(pre / __gcd(pre, d[b])) * d[b];
               if (v > up) L[S] = up + 1;
               else L[S] = (int)v;
           }
           int k = __builtin_popcountll(S);
           g[S] = (up / L[S]) % M * fac[k - 1] % M;
           if (k % 2 == 0) g[S] = (M - g[S]) % M;
       }
       dp[0] = 1;
       for (int S = 1; S < N; S++) {
           int low = S & -S;
           for (int T = S; T; T = (T - 1) & S)
               if (T & low) dp[S] = (dp[S] + g[T] * dp[S ^ T]) % M;
       }
       cout << dp[N - 1] << "\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(3^N)$.
   - **The lcm can exceed $10^{18}$**: once it is above $M$ the floor is already 0, so cap it at $M + 1$; compute the product in `__int128`.
   - **The sign depends on block size**: the coefficient is negative when $|C|$ is even.

## 3. Computational Pitfalls

1. **The modulus**
   - **OR and AND transforms only add and subtract**: any modulus works, and without a modulus plain `long long` is fine as long as $2^n$ times the maximum value does not overflow.
   - **The XOR inverse divides by $2^n$**: for an odd modulus multiply by the inverse of 2; when the modulus may be even, work modulo $p \cdot 2^n$ and divide exactly at the end (2.2).
   - **When the true value is below the modulus**: computing mod 998244353 gives the true value, so counting and min/max problems can use the modular template directly (2.1).
2. **Loop order**
   - **Keep the SOS bit loop outside**: inside, it counts values more than once (1.3).
   - **Use each DP transition only once**: do the SOS in a separate array as in 2.5, or loop in the 0/1-knapsack direction.
3. **Complexity thresholds**
   - **$n$ up to about 15**: subset enumeration, $O(3^n)$, is the easiest to write.
   - **$n$ around 20**: only $O(n 2^n)$ or $O(n^2 2^n)$ will do; subset convolution at $n = 20$ also needs attention to memory (1.4).
4. **0- or 1-based elements**
   - **Masks use 0-based bits**: when the problem numbers elements from 1, subtract 1 before putting them into a mask.

## Practice

Each problem lists the section it uses.

**Core**

1. [Luogu P4717 Fast Möbius / Walsh Transform](https://www.luogu.com.cn/problem/P4717): 1.2, template.
2. [Luogu P6097 Subset Convolution](https://www.luogu.com.cn/problem/P6097): 1.4, template.
3. [CF 662C Binary Table](https://codeforces.com/problemset/problem/662/C): 2.1.
4. [CF 453D Little Pony and Elements of Harmony](https://codeforces.com/problemset/problem/453/D): 2.2.
5. [CF 1464E No Game No Life](https://codeforces.com/problemset/problem/1464/E): 2.3.
6. [Nowcoder Challenge 36 G, Nim Game](https://ac.nowcoder.com/acm/contest/3782/G): 2.4.
7. [QOJ 14554 Teachers](https://qoj.ac/contest/2534/problem/14554): 2.5.
8. [ABC 236 Ex Distinct Multiples](https://atcoder.jp/contests/abc236/tasks/abc236_h): 2.7.

**Optional**

9. [CF 165E Compatible Numbers](https://codeforces.com/problemset/problem/165/E): 1.3; finding a number whose AND with yours is 0 means searching the subsets of the complement.
10. [HDU multi-school round 1, Profiteer](https://acm.hdu.edu.cn/contest/problem?cid=1172&pid=1003): 2.6.
11. [HDU multi-school round 1, Tree LCM](https://acm.hdu.edu.cn/contest/problem?cid=1172&pid=1007): 1.3; compress the lcm into a mask by prime factors and pair paths with superset sums while merging subtrees.
12. [HDU multi-school, max of 8-cat](https://acm.hdu.edu.cn/contest/problem?cid=1177&pid=1008): 1.1 and 1.3 point 3, the general max-plus case, subset enumeration in $O(k \cdot 3^m)$.

## Links to Other Posts

- The pipeline of 1.2 is the NTT of [G1](/algo/g1-convolution-ntt/), with the evaluation points changed from roots of unity to $\pm 1$ in every bit.
- Splitting XOR convolution bit by bit is the bitwise splitting of [X1](/algo/x1-xor-patterns/); XOR as addition over GF(2) leads to the other road, the linear basis of [L3](/algo/l3-xor-basis/).
- The SG theorem in 2.3 and the inclusion–exclusion in 2.7 both model first and convolve second; for modelling see [G2](/algo/g2-ogf-modeling/) and [C0](/algo/c0-contest-math-overview/) 2.5.
