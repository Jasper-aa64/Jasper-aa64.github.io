---
title: "G4: Balls and Boxes, Stirling Numbers and Integer Partitions"
date: 2026-12-01
slug: "g4-distribution-models"
categories: [Combinatorics]
tags: [math, combinatorics, stirling, partition]
description: "n balls into k boxes: first decide whether the balls and the boxes are labelled, which fixes OGF or EGF and whether to divide by k!; all twelve cases land on powers, binomials, the two kinds of Stirling numbers and integer partitions. For Stirling and partition numbers: recurrences, generating functions, and how to compute a whole row or column. Patterns: fix one element and count its contribution (CF 961G), the number of prefix maxima is a Stirling number of the first kind (CF 960G), turning a count into integer partitions (CF 2125E)."
weight: 25
math: true
toc: true
---
"Put $n$ balls into $k$ boxes" is the most common shell of a counting problem:

- **The same sentence has twelve meanings**: numbered balls or not, numbered boxes or not, at most one per box or at least one; the answers are completely different.
- **The answers land on a few kinds of numbers**: powers, binomial coefficients, Stirling numbers of the second kind, Stirling numbers of the first kind, integer partitions.
- **Generating functions unify them**: labelled balls use EGF, unlabelled ones OGF; labelled boxes give a $k$-th power, unlabelled boxes divide by $k!$ as well.

This post first separates the models, then covers recurrences, generating functions and batch evaluation of these numbers. Multiplication, inverse and exp are in [G1](/algo/g1-convolution-ntt/) and [G3](/algo/g3-egf-power-series/).

## 1. The Balls-and-Boxes Model and Its Numbers

> The essence of distribution problems: whether the balls and the boxes are labelled fixes the type of generating function; labelled boxes give a $k$-th power, unlabelled boxes divide by $k!$, and an unrestricted number of boxes is exp or $\dfrac{1}{1 - \cdot}$.

### 1.1 First Decide Whether Balls and Boxes Are Labelled

**A box holding $i$ balls has $f_i$ possible forms; with labelled balls one box has EGF $E(x) = \sum f_i \dfrac{x^i}{i!}$, with unlabelled balls OGF $F(x) = \sum f_i x^i$.**

1. **Exactly $k$ boxes**
   - **Labelled balls, labelled boxes**: $E(x)^k$. Distributing labels over $k$ boxes is exactly EGF multiplication (G3 1.1).
   - **Labelled balls, unlabelled boxes**: $\dfrac{E(x)^k}{k!}$. Boxes must be non-empty ($f_0 = 0$), otherwise dividing by $k!$ is wrong.
   - **Unlabelled balls, labelled boxes**: $F(x)^k$.
   - **Unlabelled balls, unlabelled boxes**: no such simple formula; handle it with integer partitions (1.5).
2. **Any number of boxes** (summed over $k$)
   - **Labelled balls, labelled boxes**: $\dfrac{1}{1 - E(x)}$.
   - **Labelled balls, unlabelled boxes**: $\exp E(x)$ (G3 1.2).
   - **Unlabelled balls, labelled boxes**: $\dfrac{1}{1 - F(x)}$.
   - **Unlabelled balls, unlabelled boxes**: $\prod_{i \ge 1} \Bigl(\dfrac{1}{1 - x^i}\Bigr)^{f_i}$: there are $f_i$ kinds of box holding $i$ balls, each usable any number of times.
3. **Example: $f_i = 1$ ($i \ge 1$), non-empty boxes**
   - **Labelled balls, unlabelled boxes**: $\dfrac{(e^x - 1)^k}{k!}$, the Stirling numbers of the second kind.
   - **Unlabelled balls, labelled boxes**: $\Bigl(\dfrac{x}{1-x}\Bigr)^k = \sum_n \binom{n-1}{k-1} x^n$, stars and bars.
   - **Do not mix them up**: the first counts "numbered elements in $k$ groups", the second "the positive integer $n$ written as an ordered sum of $k$ positive integers".

### 1.2 The Twelve Cases

$n$ balls, $m$ boxes, every ball placed ([Luogu P5824 The Twelvefold Way](https://www.luogu.com.cn/problem/P5824)):

| Balls / boxes | No restriction | At most 1 per box | At least 1 per box |
|---|---|---|---|
| L / L | $m^n$ | $m^{\underline{n}}$ | $m! \, S_2(n, m)$ |
| L / U | $\sum_{k=0}^{m} S_2(n, k)$ | $[n \le m]$ | $S_2(n, m)$ |
| U / L | $\binom{n + m - 1}{m - 1}$ | $\binom{m}{n}$ | $\binom{n - 1}{m - 1}$ |
| U / U | $p(n + m, m)$ | $[n \le m]$ | $p(n, m)$ |

(L = labelled, U = unlabelled.)

- **L / L**: each ball chooses a box independently, $m^n$; at most one per box places the balls in distinct boxes, $m^{\underline n}$; at least one per box splits into $m$ groups and then numbers the groups.
- **L / U**: $S_2(n, k)$ is the number of splits into exactly $k$ non-empty groups; without restriction, sum over $k \le m$.
- **U / L**: stars and bars; for at least one, first put one ball in each box.
- **U / U**: $p(n, m)$ writes $n$ as a sum of exactly $m$ positive integers (order ignored); allowing empty boxes, add one ball to each box first, giving $p(n + m, m)$.

### 1.3 Stirling Numbers of the Second Kind $S_2(n, k)$

**$n$ numbered elements split into $k$ non-empty unnumbered groups; the recurrence, the inclusion–exclusion formula and the generating function correspond to computing one value, a row, and a column.**

1. **Three formulas**
   - **Recurrence**: $S_2(n, k) = S_2(n-1, k-1) + k \, S_2(n-1, k)$. Element $n$ forms a group of its own, or joins one of the existing $k$ groups.
   - **Inclusion–exclusion (closed form)**: number the groups and allow empty ones, $k^n$; remove empty groups by inclusion–exclusion and divide by $k!$:

     $$S_2(n, k) = \frac{1}{k!} \sum_{i=0}^{k} (-1)^i \binom{k}{i} (k - i)^n = \sum_{i=0}^{k} \frac{(-1)^i}{i!} \cdot \frac{(k-i)^n}{(k-i)!}.$$

   - **Ordinary powers to falling powers**: $x^n = \sum_k S_2(n, k)\, x^{\underline{k}}$. Sums like $\sum i^k$ are turned into falling powers this way and then summed ([G1](/algo/g1-convolution-ntt/) 1.3).
2. **A single value**: the closed form, $O(k \log n)$.
3. **A row** (fixed $n$, all $k = 0..n$, [Luogu P5395](https://www.luogu.com.cn/problem/P5395))
   - **The second form of the closed form is a convolution**: $A_i = \dfrac{(-1)^i}{i!}$, $B_j = \dfrac{j^n}{j!}$, $S_2(n, k) = (A * B)_k$. One NTT, $O(n \log n)$.
4. **A column** (fixed $k$, all $n = 0..N$, [Luogu P5396](https://www.luogu.com.cn/problem/P5396))
   - **OGF in $n$**: let $f_k(z) = \sum_n S_2(n, k) z^n$; multiplying the recurrence by $z^n$ and summing gives $f_k = z f_{k-1} + k z f_k$, so

     $$f_k(z) = \frac{z^k}{(1 - z)(1 - 2z) \cdots (1 - kz)}.$$

   - **Algorithm**: multiply the $k$ linear factors of the denominator by divide and conquer, invert to $N - k + 1$ terms, shift right by $k$. $O(k \log^2 k + N \log N)$.
   - **The other route is the EGF**: $\sum_n S_2(n, k) \dfrac{x^n}{n!} = \dfrac{(e^x - 1)^k}{k!}$, a $k$-th power of a polynomial with zero constant term, which needs binary powering and costs an extra $\log k$.
5. **Bell numbers**: $B_n = \sum_k S_2(n, k)$, EGF $\exp(e^x - 1)$; one exp gives the first $n$ terms.

**Code for a row** (goes after the NTT template of G1; P5395 uses modulus 167772161 with primitive root 3, so change `M`):

```cpp
signed main() {
    int n;
    cin >> n;
    vector<int> fac(n + 1, 1), ifac(n + 1, 1), A(n + 1), B(n + 1);
    for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % M;
    ifac[n] = qp(fac[n]);
    for (int i = n; i > 0; i--) ifac[i - 1] = ifac[i] * i % M;
    for (int i = 0; i <= n; i++) {
        A[i] = ifac[i];
        if (i & 1) A[i] = (M - ifac[i]) % M;
        B[i] = qp(i, n) * ifac[i] % M;
    }
    vector<int> C = multiply(A, B);
    for (int k = 0; k <= n; k++) cout << C[k] << " \n"[k == n];
}
```

**Code for a column** (goes after the NTT of G1 and `poly_inv` of G3, same modulus):

```cpp
vector<int> build(int l, int r) {
    if (l == r) return {1, (M - l) % M};
    int mid = (l + r) / 2;
    return multiply(build(l, mid), build(mid + 1, r));
}

signed main() {
    int N, k;
    cin >> N >> k;
    vector<int> ans(N + 1);
    if (k == 0) ans[0] = 1;
    else if (k <= N) {
        vector<int> R = poly_inv(build(1, k), N - k + 1);
        for (int n = k; n <= N; n++) ans[n] = R[n - k];
    }
    for (int n = 0; n <= N; n++) cout << ans[n] << " \n"[n == N];
}
```

### 1.4 Stirling Numbers of the First Kind $c(n, k)$

**The number of permutations of $n$ elements with exactly $k$ cycles; they expand rising powers into ordinary powers, so a row is a product of $n$ linear factors.**

1. **Three formulas**
   - **Recurrence**: $c(n, k) = c(n-1, k-1) + (n-1)\, c(n-1, k)$. Element $n$ forms a cycle of its own, or is inserted right after one of the other $n - 1$ elements.
   - **Rising power**: $x^{\overline{n}} = x(x+1)\cdots(x+n-1) = \sum_k c(n, k) x^k$.
   - **EGF**: a cycle has EGF $-\ln(1 - x)$ (G3 1.2), and exactly $k$ unnumbered cycles is $\dfrac{(-\ln(1-x))^k}{k!}$.
2. **A row** ([Luogu P5408](https://www.luogu.com.cn/problem/P5408)): $\prod_{i=0}^{n-1} (x + i)$ by divide-and-conquer NTT, $O(n \log^2 n)$.
3. **A column** ([Luogu P5409](https://www.luogu.com.cn/problem/P5409)): the $k$-th power of the EGF; $-\ln(1 - x)$ has zero constant term, so again binary powering.
4. **Another meaning: prefix maxima**
   - **The number of permutations of length $n$ with exactly $k$ left-to-right maxima is also $c(n, k)$**: the recurrence is the same. Take out the smallest element: placed first it is a new prefix maximum ($c(n-1, k-1)$); placed in any of the other $n - 1$ positions it changes nothing ($(n-1) c(n-1, k)$).
   - **A direct correspondence**: each prefix maximum together with the elements after it, up to the next prefix maximum, forms a segment that starts with its maximum; reading each segment as a cycle gives a permutation with $k$ cycles. 2.2 uses exactly this.
5. **The two kinds are inverse**: $x^n = \sum_k S_2(n, k) x^{\underline k}$ and $x^{\underline n} = \sum_k s_1(n, k) x^k$ (with the signed version $s_1(n, k) = (-1)^{n-k} c(n, k)$); the two matrices are inverses of each other.

### 1.5 Integer Partitions

**Write $n$ as a sum of positive integers, order ignored; draw it as left-aligned rows of cells (a Ferrers diagram), and reading it by rows or by columns gives the same partition, which is where many results come from.**

1. **Exactly $k$ parts, $p(n, k)$**
   - **Recurrence**: $p(n, k) = p(n-1, k-1) + p(n-k, k)$. If the smallest part is 1, remove it; otherwise subtract 1 from every part.
   - **OGF**: read by columns; a diagram with $k$ rows has exactly $k$ cells in the first column and at most $k$ in every column, so "a column of $i$ cells" can appear any number of times:

     $$\sum_n p(n, k)\, x^n = x^k \prod_{i=1}^{k} \frac{1}{1 - x^i}.$$

   - **A consequence of reading by columns**: "at most $k$ parts" and "every part at most $k$" have the same number of partitions; 2.3 uses this.
2. **Any number of parts, $p(n)$**
   - **OGF**: $\prod_{i \ge 1} \dfrac{1}{1 - x^i}$.
   - **The first $N$ values** ([LOJ 6268 Partition Numbers](https://loj.ac/p/6268)):
     - **Pentagonal number theorem**: $\prod (1 - x^i) = \sum_t (-1)^t x^{t(3t-1)/2}$ over all integers $t$, with only $O(\sqrt n)$ non-zero terms, so $p(n) = \sum_{t \ge 1} (-1)^{t-1} \bigl(p(n - \tfrac{t(3t-1)}{2}) + p(n - \tfrac{t(3t+1)}{2})\bigr)$, $O(N \sqrt N)$, any modulus.
     - **ln then exp**: $\ln \prod \dfrac{1}{1-x^i} = \sum_i \sum_j \dfrac{x^{ij}}{j}$, expanded along the harmonic series in $O(N \log N)$, then one exp, $O(N \log N)$. Same as G3 2.5.
3. **Distinct parts: subtract a staircase first**
   - **$k$ distinct parts**: subtract $i - 1$ from the $i$-th smallest part and they become an ordinary partition, $pd(n, k) = p\bigl(n - \binom{k}{2}, k\bigr)$.
   - **$k$ is at most $\sqrt{2n}$**: $1 + 2 + \cdots + k \le n$, so the table costs only $O(n \sqrt n)$.
   - **Partitions into distinct parts are as many as partitions into odd parts**: a one-line proof by generating functions,

     $$\prod_{i \ge 1} (1 + x^i) = \prod_{i \ge 1} \frac{1 - x^{2i}}{1 - x^i} = \prod_{i \ge 1} \frac{1}{1 - x^{2i-1}}.$$

**First $N$ values of $p(n)$ (pentagonal numbers; only the modulus `M` is used, no NTT, any modulus works)**:

```cpp
signed main() {
    int N;
    cin >> N;
    vector<int> p(N + 1);
    p[0] = 1;
    for (int n = 1; n <= N; n++) {
        int s = 0;
        for (int t = 1; t * (3 * t - 1) / 2 <= n; t++) {
            int g1 = t * (3 * t - 1) / 2, g2 = t * (3 * t + 1) / 2, v = p[n - g1];
            if (g2 <= n) v = (v + p[n - g2]) % M;
            if (t & 1) s = (s + v) % M;
            else s = (s - v + M) % M;
        }
        p[n] = s;
    }
    for (int n = 1; n <= N; n++) cout << p[n] << '\n';
}
```

## 2. Patterns

### 2.1 Fix One Element and Count Its Contribution: CF 961G

**The pattern is "over all splits into $k$ groups, sum a weight that depends on group sizes": push the total down to each element, ask for the sum of "the size of this element's group", and use a combinatorial argument to reduce it to two Stirling numbers.**

[CF 961G Partitions](https://codeforces.com/problemset/problem/961/G)

1. **Statement**: $n$ elements with weights $w_i$. A group $S$ weighs $|S| \cdot \sum_{i \in S} w_i$, a partition weighs the sum over its groups. Sum the weights of all partitions into exactly $k$ non-empty groups, mod $10^9 + 7$ ($1 \le k \le n \le 2 \times 10^5$).
2. **Idea**
   1. **Push down to each element**: $|S| \sum_{i \in S} w_i = \sum_{i \in S} w_i |S|$, so the answer $= \sum_i w_i \cdot T$, where $T$ is "the size of $i$'s group" summed over all partitions, independent of $i$.
   2. **Group size = 1 + the number of other elements in the group**:
      - **The "1"**: once per partition, $S_2(n, k)$ in total.
      - **The other elements in the group**: for each $j \ne i$ ($n - 1$ of them), count partitions with $i$ and $j$ together. Glue $i$ and $j$ into one element: $n - 1$ elements in $k$ groups, $S_2(n-1, k)$.
   3. **Answer**: $\Bigl(\sum w_i\Bigr) \cdot \bigl(S_2(n, k) + (n - 1) S_2(n - 1, k)\bigr)$, each Stirling number from the closed form.
   4. **Check sample 1**: $n = 4$, $k = 2$, $\sum w = 10$, $S_2(4, 2) = 7$, $S_2(3, 2) = 3$, $10 \times (7 + 3 \times 3) = 160$.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 1e9 + 7;
   vector<int> fac, ifac;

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

   int S2(int n, int k) {
       int s = 0;
       for (int i = 0; i <= k; i++) {
           int t = ifac[i] * ifac[k - i] % M * qp(k - i, n) % M;
           if (i & 1) s = (s - t + M) % M;
           else s = (s + t) % M;
       }
       return s;
   }

   signed main() {
       int n, k, sw = 0;
       cin >> n >> k;
       for (int i = 0; i < n; i++) {
           int w;
           cin >> w;
           sw = (sw + w) % M;
       }
       fac.assign(n + 1, 1);
       ifac.assign(n + 1, 1);
       for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % M;
       ifac[n] = qp(fac[n]);
       for (int i = n; i > 0; i--) ifac[i - 1] = ifac[i] * i % M;
       cout << sw * ((S2(n, k) + (n - 1) * S2(n - 1, k)) % M) % M << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(k \log n)$.
   - **For $k = n$, $S_2(n-1, n) = 0$**: the closed form gives 0 by itself, no special case.
   - **Without the combinatorial argument**: enumerating the group size $j$ gives $\sum_j j \binom{n-1}{j-1} S_2(n - j, k - 1)$, which needs a whole column of Stirling numbers (1.3, item 4). The combinatorial argument reduces it to two single values.

### 2.2 Counting Prefix Maxima: CF 960G

**The pattern is "how many are visible from the left, how many from the right": the number of prefix maxima is a Stirling number of the first kind; split at the maximum and count the "segments" of both sides together.**

[CF 960G Bandit Blues](https://codeforces.com/problemset/problem/960/G)

1. **Statement**: count permutations of $1..N$ with exactly $A$ prefix maxima from the left and exactly $B$ from the right, mod 998244353 ($N \le 10^5$, $0 \le A, B \le N$).
2. **Idea**
   1. **The maximum $N$ counts on both sides**: the left has $A - 1$ more prefix maxima, the right $B - 1$ more suffix maxima.
   2. **Cut the other $N - 1$ elements into segments**: on the left, each prefix maximum with the elements after it, up to the next prefix maximum, is a segment; the right is symmetric. There are $A + B - 2$ segments, each headed by its maximum, the rest of the segment in any order.
   3. **Segments are cycles**: splitting $N - 1$ elements into $A + B - 2$ segments "headed by the maximum, the rest arbitrary" is counted the same as splitting into that many cycles, $c(N - 1, A + B - 2)$.
   4. **The segments' positions are forced**: choose which $A - 1$ segments go left, $\binom{A + B - 2}{A - 1}$; left segments must be in increasing order of their heads and right ones in decreasing order, so that the heads are exactly the prefix (suffix) maxima.

      $$\text{answer} = c(N - 1, A + B - 2) \binom{A + B - 2}{A - 1}.$$

   5. **A row of $c(N-1, \cdot)$**: $\prod_{i=0}^{N-2} (x + i)$ by divide-and-conquer NTT (1.4, item 2).
   6. **Check sample 4**: $N = 5$, $A = B = 2$, $c(4, 2) = 11$, $\binom{2}{1} = 2$, answer 22.

   ```cpp
   vector<int> build(int l, int r) {
       if (l == r) return {l % M, 1};
       int mid = (l + r) / 2;
       return multiply(build(l, mid), build(mid + 1, r));
   }

   signed main() {
       int N, A, B;
       cin >> N >> A >> B;
       int K = A + B - 2;
       if (A == 0 || B == 0 || K > N - 1) {
           cout << 0 << '\n';
           return 0;
       }
       vector<int> c = {1};
       if (N >= 2) c = build(0, N - 2);
       int binom = 1;
       for (int i = 0; i < A - 1; i++) binom = binom * ((K - i) % M) % M * qp(i + 1) % M;
       cout << c[K] * binom % M << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(N \log^2 N)$.
   - **When $N = 1$**: the product is empty, `c = {1}`, and only $A = B = 1$ is valid.
   - **$A$ or $B$ equal to 0 gives 0**: the maximum is visible from both sides.

### 2.3 Turning a Count into Integer Partitions: CF 2125E

**The pattern is "count strictly increasing sequences satisfying a sum inequality": subtract a staircase to turn strictly increasing into non-decreasing, read the diagram by columns to get "every part at most some bound", and count with a knapsack.**

[CF 2125E Sets of Complementary Sums](https://codeforces.com/problemset/problem/2125/E)

1. **Statement**: take an array $a$ of positive integers (any length) with sum $s$, and let $Q = \{s - a_i\}$ (a set, duplicates removed). Count such $Q$ with exactly $n$ elements, all in $[1, x]$, mod 998244353 (multiple tests, $\sum n, \sum x \le 2 \times 10^5$).
2. **Idea**
   1. **Characterisation**: let $Q = \{q_1 < \cdots < q_n\}$ and $M = q_n$. $Q$ is valid iff $\sum_i (M + 1 - q_i) \le M + 1$.
      - **Sufficient**: take $s = M + 1$, put one $a_i = M + 1 - q_i$ for each element, and if the sum falls short of $s$ pad with 1s (a 1 gives $s - 1 = M$, already in $Q$).
      - **Necessary**: each $q$ needs at least one $a = s - q$, so $s \ge \sum_q (s - q)$, i.e. $(n - 1) s \le \sum q$. The left side does not decrease as $s$ grows, and $s \ge M + 1$, so it also holds at $s = M + 1$.
   2. **Remove the lower bound**: $d_i = M - q_i$, $d_1 > d_2 > \cdots > d_n = 0$, and the condition is $\sum d_i \le M + 1 - n$.
   3. **Subtract a staircase**: $d_i = (n - i) + e_i$ with $e_1 \ge \cdots \ge e_n = 0$. The staircase sums to $\binom{n}{2}$, so the condition becomes $\sum e_i \le U$, $U = M + 1 - \dfrac{n(n+1)}{2}$.
   4. **It is an integer partition**: $e_1..e_{n-1}$ is a partition into at most $n - 1$ parts. Read by columns, equivalently every part is at most $n - 1$. Let $f[u]$ be the number of such partitions of $u$, computed by an unbounded knapsack over items $1..n-1$.
   5. **Sum over $M$**: $M$ runs from $\dfrac{n(n+1)}{2} - 1$ to $x$, so $U$ runs from 0 to $T = x + 1 - \dfrac{n(n+1)}{2}$, and

      $$\text{answer} = \sum_{U=0}^{T} \sum_{u=0}^{U} f[u] = \sum_{u=0}^{T} f[u]\,(T - u + 1).$$

   6. **$n = 1$ separately**: every $\{q\}$ is valid, the answer is $x$; the formula above would also count $M = 0$.
   7. **Check sample 3**: $n = 3$, $x = 10$, $T = 5$. The partitions with parts at most 2 are $f = 1, 1, 2, 2, 3, 3$, answer $1 \cdot 6 + 1 \cdot 5 + 2 \cdot 4 + 2 \cdot 3 + 3 \cdot 2 + 3 \cdot 1 = 34$.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 998244353;

   signed main() {
       int t;
       cin >> t;
       while (t--) {
           int n, x;
           cin >> n >> x;
           if (n == 1) {
               cout << x % M << '\n';
               continue;
           }
           int T = x + 1 - n * (n + 1) / 2;
           if (T < 0) {
               cout << 0 << '\n';
               continue;
           }
           vector<int> f(T + 1);
           f[0] = 1;
           for (int part = 1; part <= min(n - 1, T); part++)
               for (int u = part; u <= T; u++) f[u] = (f[u] + f[u - part]) % M;
           int ans = 0;
           for (int u = 0; u <= T; u++) ans = (ans + f[u] * ((T - u + 1) % M)) % M;
           cout << ans << '\n';
       }
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(\min(n, T) \cdot T)$. $T \ge 0$ requires $\dfrac{n(n+1)}{2} \le x + 1$, so $n = O(\sqrt x)$ and the total is $O(x \sqrt x)$.
   - **$n(n+1)/2$ needs `long long`**: about $2 \times 10^{10}$ at $n = 2 \times 10^5$.
   - **Strictly increasing: subtract the staircase first**: the same trick as 1.5, item 3; subtracting $0, 1, \dots, n-1$ turns "distinct" into "may repeat".

## Practice

The note after each problem says which section it uses.

**Required**

1. [Luogu P5824 The Twelvefold Way](https://www.luogu.com.cn/problem/P5824): 1.2, write all twelve.
2. [Luogu P5395 Stirling Numbers of the Second Kind, Row](https://www.luogu.com.cn/problem/P5395) and [P5396 Column](https://www.luogu.com.cn/problem/P5396): 1.3.
3. [Luogu P5408 Stirling Numbers of the First Kind, Row](https://www.luogu.com.cn/problem/P5408): 1.4.
4. [LOJ 6268 Partition Numbers](https://loj.ac/p/6268): 1.5.
5. [CF 961G Partitions](https://codeforces.com/problemset/problem/961/G): 2.1.
6. [CF 960G Bandit Blues](https://codeforces.com/problemset/problem/960/G): 2.2.
7. [CF 2125E Sets of Complementary Sums](https://codeforces.com/problemset/problem/2125/E): 2.3.

**Optional**

8. [Luogu P5409 Stirling Numbers of the First Kind, Column](https://www.luogu.com.cn/problem/P5409): 1.4, a power of a polynomial with zero constant term.

## Related Posts

- The four generating functions of 1.1 are the modelling rules of [G2](/algo/g2-ogf-modeling/) (unlabelled) and [G3](/algo/g3-egf-power-series/) (labelled) applied to boxes; the exp for any number of boxes is G3 1.2.
- A row of 1.3 is one convolution and a column needs divide and conquer plus an inverse; a row or column of $c(n,k)$ needs divide-and-conquer multiplication, see [G1](/algo/g1-convolution-ntt/) 2.4.
- The ln-then-exp of 1.5 is the same formula as the unbounded knapsack in [G3](/algo/g3-egf-power-series/) 2.5.
