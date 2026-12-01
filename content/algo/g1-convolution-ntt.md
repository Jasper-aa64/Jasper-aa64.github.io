---
title: "G1: Convolution and NTT"
date: 2026-12-01
slug: "g1-convolution-ntt"
categories: [Combinatorics]
tags: [math, combinatorics, convolution, ntt]
description: "Convolution is polynomial multiplication, and NTT is a black box: forward transform O(n log n), pointwise product O(n), inverse transform O(n log n). The real skill is recognising a convolution: indices that add (SPOJ TSUM, counting by value), indices that subtract (CF 528D, reverse one side), indices mod n (2025 Henan Ring Trick II, duplicate one side), a long product of polynomials (Wannafly team selection, divide-and-conquer NTT). Also the other use of point values: Lagrange interpolation (CF 622F)."
weight: 22
math: true
toc: true
---
Many counting problems end with a formula of this shape:

$$c_k = \sum_{i + j = k} a_i \, b_j .$$

- **It is just multiplying two polynomials**: with $A(x) = \sum a_i x^i$ and $B(x) = \sum b_j x^j$, the coefficient of $x^k$ in $A(x) B(x)$ is exactly $c_k$. Done directly it is $O(n^2)$; NTT brings it down to $O(n \log n)$.
- **You never need NTT's internals in a contest**: it is enough to know it splits the product into "forward transform, pointwise product, inverse transform", what each step costs, which moduli it works with, and to keep one copy of the template.
- **The hard part is recognising the convolution**: a statement never writes $\sum_{i+j=k}$. It says "the difference of two indices", "wraps around", "each group picks some". This post shows how each of these shapes turns into the formula above.
- **This post is only about convolution itself**: how to write a counting problem as polynomials (generating functions) is [G2](/algo/g2-ogf-modeling/); inverse, square root, ln and exp are in [G3](/algo/g3-egf-power-series/).

## 1. Convolution and NTT

> The essence of convolution: two independent parts put together, sizes add and counts multiply; written as polynomials, that is multiplication.

### 1.1 Convolution Is Polynomial Multiplication

**Coefficients are counts and exponents are sizes; multiplying two polynomials adds the exponents and multiplies the coefficients of every pair of terms, which is exactly the count for "size $i$ on the left, size $j$ on the right, size $i + j$ together".**

1. **Two representations**
   - **Coefficient form**: $a_0, \dots, a_n$ represent $f(x) = a_n x^n + \cdots + a_0$. Convolution here is $O(n^2)$.
   - **Point-value form**: pick $n + 1$ distinct points $x_0, \dots, x_n$ and record $f(x_0), \dots, f(x_n)$. A degree-$n$ polynomial is determined by $n + 1$ values (three points fix a parabola).
   - **Multiplication in point-value form is pointwise**: $(fg)(x_t) = f(x_t) g(x_t)$, only $O(n)$.
2. **Example**: $(1 + 2x)(3 + x) = 3 + 7x + 2x^2$. The coefficient 7 is $1 \cdot 1 + 2 \cdot 3$: "take $x^0$ on the left and $x^1$ on the right" plus "take $x^1$ on the left and $x^0$ on the right".

### 1.2 NTT: Transform, Pointwise Product, Inverse Transform

**Convert coefficients to point values, multiply pointwise, convert back; choosing roots of unity as the points makes both conversions divide-and-conquer in $O(n \log n)$.**

$$
\underbrace{(\text{coefficients}\to\text{values})}_{O(n\log n)} \;+\;
\underbrace{(\text{pointwise product})}_{O(n)} \;+\;
\underbrace{(\text{values}\to\text{coefficients})}_{O(n\log n)}
\;=\;O(n\log n).
$$

1. **FFT and NTT differ only in the points**
   - **FFT uses complex roots of unity** $\omega_n = e^{2\pi i / n}$: floating-point error, wrong for large coefficients, but works without a modulus.
   - **NTT replaces the root of unity with a primitive root mod $p$**, $g^{(p-1)/n}$: integer arithmetic, no error, results mod $p$. A primitive root is an element of order $p - 1$; order is in [N1](/algo/n1-number-theory-facts/) 1.6.
   - **NTT needs $p = r \cdot 2^k + 1$**: the transform length must divide $p - 1$ and is a power of 2, so $p - 1$ needs enough factors of 2.
2. **Common moduli**
   - **$998244353 = 119 \cdot 2^{23} + 1$, primitive root 3**: lengths up to $2^{23} \approx 8 \times 10^6$; the most common in contests.
   - **$1004535809 = 479 \cdot 2^{21} + 1$, primitive root 3**: above $10^9$; the connected-graphs problem ([G3](/algo/g3-egf-power-series/) 2.2) uses it.
   - **$469762049 = 7 \cdot 2^{26} + 1$, primitive root 3**: the third modulus of three-modulus NTT.
3. **The length must be enough**
   - **A linear convolution has length $|a| + |b| - 1$**: take the transform length as the next power of 2. If it is too short, high terms wrap around onto low ones and you get a cyclic convolution (2.3 uses exactly that).

#### Complexity

$O(n \log n)$, where $n$ is the length after padding to a power of 2. At $n = 2^{20}$ one product is about $3 \times 20 \times 10^6 \approx 6 \times 10^7$ modular multiplications.

#### Template (NTT mod 998244353)

```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int M = 998244353;
const int G = 3;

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

void ntt(vector<int> &a, bool inv) {
    int n = a.size();
    static vector<int> rev, roots{0, 1};
    if ((int)rev.size() != n) {
        int L = __builtin_ctz(n);
        rev.assign(n, 0);
        for (int i = 0; i < n; i++) rev[i] = (rev[i >> 1] >> 1) | ((i & 1) << (L - 1));
    }
    for (int i = 0; i < n; i++)
        if (i < rev[i]) swap(a[i], a[rev[i]]);
    if ((int)roots.size() < n) {
        int k = __builtin_ctz(roots.size());
        roots.resize(n);
        while ((1 << k) < n) {
            int e = qp(G, (M - 1) >> (k + 1));
            for (int i = 1 << (k - 1); i < (1 << k); i++) {
                roots[2 * i] = roots[i];
                roots[2 * i + 1] = roots[i] * e % M;
            }
            k++;
        }
    }
    for (int len = 1; len < n; len <<= 1)
        for (int i = 0; i < n; i += 2 * len)
            for (int j = 0; j < len; j++) {
                int u = a[i + j], v = a[i + j + len] * roots[len + j] % M;
                a[i + j] = u + v;
                if (a[i + j] >= M) a[i + j] -= M;
                a[i + j + len] = u - v;
                if (a[i + j + len] < 0) a[i + j + len] += M;
            }
    if (inv) {
        reverse(a.begin() + 1, a.end());
        int in = qp(n);
        for (int &x : a) x = x * in % M;
    }
}

vector<int> multiply(vector<int> a, vector<int> b) {
    int sz = a.size() + b.size() - 1;
    int n = 1;
    while (n < sz) n <<= 1;
    a.resize(n);
    b.resize(n);
    ntt(a, false);
    ntt(b, false);
    for (int i = 0; i < n; i++) a[i] = a[i] * b[i] % M;
    ntt(a, true);
    a.resize(sz);
    return a;
}
```

- **There is one function to use**: `multiply(a, b)` returns $a * b$ of length $|a| + |b| - 1$. Every example below writes only `main` and goes after this block.
- **`rev` is the bit-reversal permutation**: the leaves of the divide and conquer appear in bit-reversed order, so sorting them first lets the merge run bottom-up.
- **`roots` caches all roots of unity**: `roots[len + j]` is the $j$-th root of the layer of length $2 \cdot len$; repeated calls do not recompute them.
- **Inverse = forward transform, then reverse $a_1..a_{n-1}$ and multiply by $n^{-1}$**: using $\omega^{-1}$ instead of $\omega$ is the same as visiting the points in reverse order.

### 1.3 The Other Use of Point Values: Lagrange Interpolation

**If the answer is a degree-$d$ polynomial in $n$, compute $d + 1$ values by brute force and interpolate at any point; with the points $0, 1, \dots, d$ a single evaluation is $O(d)$.**

1. **Formula**: $n$ points $(x_i, y_i)$ determine a unique polynomial of degree $n - 1$:

   $$f(x)=\sum_{i=1}^n y_i\prod_{j\neq i}\frac{x-x_j}{x_i-x_j}.$$

   - **Arbitrary points**: one evaluation is $O(n^2)$.
   - **Points $0, 1, \dots, n - 1$**: the numerators come from prefix and suffix products, the denominator is $i! \, (n - 1 - i)!$ with sign $(-1)^{n-1-i}$, one evaluation is $O(n)$.
2. **How to see the answer is a polynomial**
   - **A prefix sum raises the degree by one**: if $F(x) = \sum_{t \le x} G(t)$ and $G$ has degree $d$, then $F$ has degree $d + 1$. Each layer of a DP that takes "a prefix sum up to $x$" adds one degree.
   - **The variable only appears in the bounds**: when it is never multiplied into a coefficient or convolved, it is very likely a (piecewise) polynomial.
   - **The bounds signal**: $x$ up to $10^9$ while the other dimension is only a few thousand usually means interpolation.
   - **A recurrence criterion**: if the generating function of $a_n$ is $\dfrac{R(x)}{(1-x)^k}$ with $\deg R < k$, then $a_n$ is a polynomial of degree $k - 1$; any characteristic root other than 1 produces an $r^n$ term and it is not a polynomial.

[CF 622F The Sum of the k-th Powers](https://codeforces.com/problemset/problem/622/F)

1. **Statement**: compute $\sum_{i=1}^{n} i^k \bmod (10^9 + 7)$, $1 \le n \le 10^9$, $0 \le k \le 10^6$.
2. **Idea**
   1. **The sum is a polynomial of degree $k + 1$**: $i^k$ has degree $k$, and the prefix sum adds one. Alternatively $i^k = \sum_j S_2(k, j)\, i^{\underline{j}}$ and $\sum_{i \le n} i^{\underline{j}} = \dfrac{(n+1)^{\underline{j+1}}}{j+1}$, each a polynomial in $n$ of degree at most $k + 1$.
   2. **Compute $k + 2$ values**: $y_i = \sum_{t=1}^{i} t^k$ for $i = 0..k+1$, each $t^k$ by fast power.
   3. **Interpolate $f(n)$**: the points are $0..k+1$, so use the $O(k)$ version.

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

   int lagrange(const vector<int> &y, int v) {
       int n = y.size();
       vector<int> pre(n + 1), suf(n + 1), fac(n + 1), ifac(n + 1);
       fac[0] = 1;
       for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % M;
       ifac[n] = qp(fac[n]);
       for (int i = n; i > 0; i--) ifac[i - 1] = ifac[i] * i % M;
       pre[0] = 1;
       for (int i = 0; i < n; i++) pre[i + 1] = pre[i] * ((v - i) % M + M) % M;
       suf[n] = 1;
       for (int i = n - 1; i >= 0; i--) suf[i] = suf[i + 1] * ((v - i) % M + M) % M;
       int ans = 0;
       for (int i = 0; i < n; i++) {
           int den = ifac[i] * ifac[n - 1 - i] % M;
           if ((n - 1 - i) & 1) den = (M - den) % M;
           ans = (ans + y[i] * (pre[i] * suf[i + 1] % M) % M * den) % M;
       }
       return ans;
   }

   signed main() {
       int n, k;
       cin >> n >> k;
       vector<int> y(k + 2);
       for (int i = 1; i <= k + 1; i++) y[i] = (y[i - 1] + qp(i, k)) % M;
       cout << lagrange(y, n) << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: values $O(k \log k)$, interpolation $O(k)$.
   - **Points = degree + 1**: a degree-$(k + 1)$ polynomial needs $k + 2$ points; one fewer is wrong.
   - **The formula still works when $v$ is a node**: only the $i = v$ term has a non-zero numerator, and the result is $y_v$.

## 2. Recognising a Convolution

> The essence of recognising a convolution: rewrite the double sum so that "the sum of two indices is fixed"; when that fails, think of reversing, duplicating, or divide and conquer.

### 2.1 Indices That Add: Counting by Value, SPOJ TSUM

**The pattern is "pick several of $n$ numbers, count the ways for each total": use the value as the exponent and the number of occurrences as the coefficient; picking $t$ numbers is the $t$-th power.**

[SPOJ TSUM Triple Sums](https://www.spoj.com/problems/TSUM/)

1. **Statement**: $n$ integers $s_1..s_n$ ($n \le 4 \times 10^4$, $|s_i| \le 2 \times 10^4$). For every possible $v$, count the triples $i < j < k$ with $s_i + s_j + s_k = v$, and print `v : count` in increasing order of $v$.
2. **Idea**
   1. **Count by value**: $S(x) = \sum_i x^{s_i}$, so the coefficient of $x^v$ is the number of elements equal to $v$. The coefficient of $x^v$ in $S(x)^3$ counts ordered triples $(i, j, k)$ with $s_i + s_j + s_k = v$, but it allows equal indices.
   2. **Remove equal indices by inclusion–exclusion**: let $S_2(x) = \sum_i x^{2 s_i}$ and $S_3(x) = \sum_i x^{3 s_i}$.
      - **Triples with $i = j$**: the value is $2 s_i + s_k$, counted by $S_2(x) S(x)$; $j = k$ and $i = k$ are the same, one copy each.
      - **All three indices equal**: $S_3(x)$, counted once in each of those three copies and once in $S^3$.
      - **Ordered triples with distinct indices**: $S^3 - 3 S_2 S + 2 S_3$.
   3. **Divide by $3!$**: with distinct indices, every $i < j < k$ corresponds to 6 ordered triples:

      $$\text{answer} = \frac{1}{6}\Bigl(S(x)^3 - 3 S_2(x) S(x) + 2 S_3(x)\Bigr).$$

   4. **Shift negative exponents**: add $2 \times 10^4$ to every $s_i$; the sum of three is then off by $6 \times 10^4$.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   using cd = complex<double>;
   const double PI = acos(-1);

   void fft(vector<cd> &a, bool inv) {
       int n = a.size();
       for (int i = 1, j = 0; i < n; i++) {
           int bit = n >> 1;
           for (; j & bit; bit >>= 1) j ^= bit;
           j |= bit;
           if (i < j) swap(a[i], a[j]);
       }
       for (int len = 2; len <= n; len <<= 1) {
           double ang = 2 * PI / len;
           if (inv) ang = -ang;
           cd wl(cos(ang), sin(ang));
           for (int i = 0; i < n; i += len) {
               cd w(1);
               for (int j = 0; j < len / 2; j++) {
                   cd u = a[i + j], v = a[i + j + len / 2] * w;
                   a[i + j] = u + v;
                   a[i + j + len / 2] = u - v;
                   w *= wl;
               }
           }
       }
       if (inv)
           for (cd &x : a) x /= n;
   }

   vector<int> conv(const vector<int> &A, const vector<int> &B) {
       int sz = A.size() + B.size() - 1, n = 1;
       while (n < sz) n <<= 1;
       vector<cd> fa(A.begin(), A.end()), fb(B.begin(), B.end());
       fa.resize(n);
       fb.resize(n);
       fft(fa, false);
       fft(fb, false);
       for (int i = 0; i < n; i++) fa[i] *= fb[i];
       fft(fa, true);
       vector<int> r(sz);
       for (int i = 0; i < sz; i++) r[i] = llround(fa[i].real());
       return r;
   }

   signed main() {
       int n, D = 20000;
       cin >> n;
       vector<int> s1(2 * D + 1), s2(4 * D + 1), s3(6 * D + 1);
       for (int i = 0; i < n; i++) {
           int x;
           cin >> x;
           s1[x + D]++;
           s2[2 * (x + D)]++;
           s3[3 * (x + D)]++;
       }
       vector<int> p2 = conv(s1, s1), p3 = conv(p2, s1), q = conv(s2, s1);
       for (int v = 0; v <= 6 * D; v++) {
           int c = p3[v] - 3 * q[v] + 2 * s3[v];
           if (c) cout << v - 3 * D << " : " << c / 6 << '\n';
       }
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: length about $1.2 \times 10^5$, three FFT products, $O(V \log V)$ with $V$ around $6 \times 10^4$.
   - **This problem cannot use NTT mod 998244353**: counts reach $n^3 \approx 6.4 \times 10^{13}$, beyond the modulus, so use FFT without a modulus (a `double` still copes at this size) or three-modulus NTT (section 3).
   - **Do the inclusion–exclusion before dividing by 6**: $S^3$ alone is not a multiple of 6.

### 2.2 Indices That Subtract: Reverse One Side, CF 528D

**The pattern is "slide a pattern across every position": $c_k = \sum_j a_{k+j} b_j$ is a difference of indices equal to $k$; reversing $b$ turns the difference into a sum.**

1. **Where to read a difference convolution**: let $R$ be the highest index of $b$, $b^{\text{rev}}_t = b_{R-t}$, $D = a * b^{\text{rev}}$. Then

   $$c_k = \sum_{j=0}^{R} a_{k+j}\, b_j = \sum_j a_{k+j}\, b^{\text{rev}}_{R-j} = D_{k+R}.$$

   - **Reverse $b$ and read $D_{R+k}$**: the index sum $(k + j) + (R - j) = k + R$ does not depend on $j$.
   - **Reverse $a$ and read $D_{R-k}$**: the same argument, read to the left of the middle.

[CF 528D Fuzzy Search](https://codeforces.com/problemset/problem/528/D)

1. **Statement**: a text $S$ of length $n$ and a pattern $T$ of length $m$ over A, C, G, T, with tolerance $k$ ($1 \le m \le n \le 2 \times 10^5$, $0 \le k \le 2 \times 10^5$). Placing $T$ at position $i$ matches if for every $j$ the text has the character $T_j$ somewhere within $k$ of $i + j$. Count the matching positions.
2. **Idea**
   1. **One character at a time**: for a character $c$, $A_c[p] = 1$ when $S$ has $c$ within $k$ of $p$. Each occurrence $q$ of $c$ covers $[q - k, q + k]$; a difference array does it in $O(n)$.
   2. **$B_c[j] = [T_j = c]$**: at position $i$, the number of pattern positions with character $c$ that match is $\sum_j A_c[i + j] B_c[j]$, a difference convolution.
   3. **Reverse $B_c$ and convolve**: the highest index is $R = m - 1$, so read entry $i + m - 1$. Add the four characters; positions where the total is $m$ match.

   ```cpp
   signed main() {
       int n, m, k;
       string S, T;
       cin >> n >> m >> k >> S >> T;
       vector<int> acc(n + m - 1);
       for (char c : string("ACGT")) {
           vector<int> A(n), d(n + 1), B(m);
           for (int p = 0; p < n; p++)
               if (S[p] == c) {
                   d[max(0LL, p - k)]++;
                   d[min(n - 1, p + k) + 1]--;
               }
           int cur = 0;
           for (int i = 0; i < n; i++) {
               cur += d[i];
               if (cur > 0) A[i] = 1;
           }
           for (int j = 0; j < m; j++)
               if (T[j] == c) B[m - 1 - j] = 1;
           vector<int> C = multiply(A, B);
           for (int i = 0; i < n + m - 1; i++) acc[i] += C[i];
       }
       int ans = 0;
       for (int i = 0; i + m <= n; i++)
           if (acc[i + m - 1] == m) ans++;
       cout << ans << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: 4 NTT products, $O(n \log n)$.
   - **Read entry $i + m - 1$**: after reversing $B$, alignment $i$ is at $D_{i + R}$ with $R = m - 1$.
   - **Values never exceed $m$, so the modulus is safe**: each entry is a number of matched positions.

### 2.3 Indices Mod $n$: Duplicate One Side, 2025 Henan Ring Trick II

**The pattern is "shift everything cyclically and score every shift": indices wrap around; duplicating one array to twice its length lets a linear convolution cover the wrap-around.**

1. **Two ways to get a cyclic convolution**
   - **When the length is exactly a power of 2, $N$**: do a length-$N$ NTT without padding; the result is the cyclic convolution mod $N$ (the wrap-around from 1.2, item 3).
   - **Any $n$**: compute the linear convolution and add entry $i + n$ back into entry $i$: $c_i = (a * b)_i + (a * b)_{i+n}$.
   - **Scoring shifts, a difference convolution**: duplicate the array being shifted and combine with the reversal of 2.2; no index ever needs a modulus.

[Gym 105941 K Ring Trick II](https://codeforces.com/gym/105941) (2025 CCPC Henan Provincial)

1. **Statement**: a sequence of length $n$ with $a_i \in [0, m)$ ($1 \le n, m \le 2 \times 10^5$). You may choose an integer $k$ and set every $a_i \gets (a_i + k) \bmod m$. $H(x)$ is the number of "holes" in the decimal digits of $x$ (0, 4, 6, 9 have one, 8 has two). Find $\max_k \sum_i H\bigl((a_i + k) \bmod m\bigr)$.
2. **Idea**
   1. **Count by value**: $f[x]$ is how many elements equal $x$, $h[x] = H(x)$, and the score of shift $k$ is $S(k) = \sum_x f[x]\, h[(x + k) \bmod m]$.
   2. **Duplicate to remove the modulus**: let $h'$ be $h$ written twice, length $2m$; then $h'[x + k] = h[(x + k) \bmod m]$ for all $0 \le x, k < m$, so $S(k) = \sum_x f[x]\, h'[x + k]$, the difference convolution of 2.2.
   3. **Reverse $f$**: its highest index is $R = m - 1$, $D = f^{\text{rev}} * h'$, and $S(k) = D_{m - 1 + k}$.

   ```cpp
   signed main() {
       int n, m;
       cin >> n >> m;
       vector<int> A(m), B(2 * m);
       for (int i = 0; i < n; i++) {
           int x;
           cin >> x;
           A[m - 1 - x]++;
       }
       for (int x = 0; x < m; x++) {
           int h = 0, t = x;
           do {
               int d = t % 10;
               if (d == 0 || d == 4 || d == 6 || d == 9) h++;
               if (d == 8) h += 2;
               t /= 10;
           } while (t);
           B[x] = h;
           B[x + m] = h;
       }
       vector<int> C = multiply(A, B);
       int ans = 0;
       for (int k = 0; k < m; k++) ans = max(ans, C[m - 1 + k]);
       cout << ans << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(m \log m)$.
   - **Read $D_{m-1+k}$, not $D_{m-1-k}$**: the latter is $\sum_{x \ge k} f[x] h[x - k]$; the terms with $x < k$ have negative indices and are dropped, so the wrap-around is lost.
   - **$H(0) = 1$**: zero itself has a hole; the `do while` makes $x = 0$ enter the loop.
   - **Scores stay below $2 \times 10^5 \times 12$**: far below the modulus, so the NTT result is the true value.

### 2.4 A Long Product of Polynomials: Divide-and-Conquer NTT, Wannafly Team Selection

**The pattern is "$m$ groups each pick some, $k$ picked in total": one polynomial per group, the answer is their product; with total degree $n$, multiplying in a balanced binary tree costs $O(n \log^2 n)$.**

1. **Why divide and conquer**
   - **Multiplying one by one into the result**: the result keeps growing, $O(n^2 \log n)$ in total, worse than brute force.
   - **Split the index range in half, multiply each half, then multiply once**: the total degree on each level of the recursion is $n$, so a level costs $O(n \log n)$, over $\log m$ levels.
   - **Merging the two shortest first (like Huffman) also works**: a priority queue that repeatedly multiplies the two shortest has the same complexity.

[Nowcoder Wannafly Challenge 20 D: Picking Teammates](https://ac.nowcoder.com/acm/contest/133/D)

1. **Statement**: $m$ groups, group $i$ has $s_i$ distinct people; choose $k$ people with at least one from every group, count mod 998244353 ($m \le k \le \sum s_i = n \le 10^5$).
2. **Idea**
   1. **One group's polynomial**: choosing $t$ of $s_i$ distinct people has $\binom{s_i}{t}$ ways and $t \ge 1$, so $F_i(x) = \sum_{t \ge 1} \binom{s_i}{t} x^t = (1 + x)^{s_i} - 1$.
   2. **Distinct people mean coefficients other than 1**: if only "how many from each group" mattered (people identical), the factor would be $x + x^2 + \cdots$ and this would count solutions of an equation, a different problem.
   3. **Answer** $= [x^k] \prod_i F_i(x)$, multiplied by divide and conquer.

   ```cpp
   vector<int> fac, ifac;

   int C(int n, int r) {
       if (r < 0 || r > n) return 0;
       return fac[n] * ifac[r] % M * ifac[n - r] % M;
   }

   vector<vector<int>> P;

   vector<int> build(int l, int r) {
       if (l == r) return P[l];
       int mid = (l + r) / 2;
       return multiply(build(l, mid), build(mid + 1, r));
   }

   signed main() {
       int m, k;
       cin >> m >> k;
       vector<int> s(m);
       int n = 0;
       for (int &x : s) {
           cin >> x;
           n += x;
       }
       fac.assign(n + 1, 1);
       ifac.assign(n + 1, 1);
       for (int i = 1; i <= n; i++) fac[i] = fac[i - 1] * i % M;
       ifac[n] = qp(fac[n]);
       for (int i = n; i > 0; i--) ifac[i - 1] = ifac[i] * i % M;
       P.resize(m);
       for (int i = 0; i < m; i++) {
           P[i].assign(s[i] + 1, 0);
           for (int t = 1; t <= s[i]; t++) P[i][t] = C(s[i], t);
       }
       vector<int> F = build(0, m - 1);
       cout << F[k] << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(n \log n \log m)$.
   - **The constant term is 0**: $F_i$ excludes "pick nobody from this group", so `P[i][0] = 0`.
   - **A similar problem**: [Nowcoder Practice Contest 50 F](https://ac.nowcoder.com/acm/contest/1080/F), each round picks one of two sides, the factor is $(1 + x)^{a_i} + 2^{b_i} - 2$, multiplied the same way.

## 3. Pitfalls in the Computation

1. **When results exceed the modulus**
   - **Counting without a modulus**: once a coefficient can exceed 998244353, single-modulus NTT is out. Up to about $10^{15}$, FFT works (2.1).
   - **A modulus that is not NTT-friendly (such as $10^9 + 7$)**: three-modulus NTT, one transform each mod 998244353, 1004535809 and 469762049, combined by CRT. The combined true value reaches about $10^{26}$, so use `__int128`. Code in [G3](/algo/g3-egf-power-series/) 2.5.
2. **When exponents are negative**
   - **Shift everything**: add the same offset $D$ to every exponent; a product of $t$ factors is then shifted by $tD$ (2.1).
   - **Repeated products keep only a window**: after each product keep only $[-n, n]$, a banded convolution, see [G2](/algo/g2-ogf-modeling/) 2.2.
3. **When only the first $K$ terms matter**
   - **Truncate after every product**: `multiply`, then `resize(K)`. Truncating at every step of divide and conquer or fast power keeps lengths from doubling.
4. **Boolean reachability**
   - **Only whether a coefficient is non-zero matters**: after each product set every non-zero coefficient to 1, so a coefficient that happens to be a multiple of the modulus is not mistaken for 0, and with FFT the values do not keep growing.

## Practice

The note after each problem says which section it uses.

**Required**

1. [Luogu P3803 Polynomial Multiplication](https://www.luogu.com.cn/problem/P3803): 1.2, the template.
2. [CF 622F The Sum of the k-th Powers](https://codeforces.com/problemset/problem/622/F): 1.3.
3. [SPOJ TSUM Triple Sums](https://www.spoj.com/problems/TSUM/): 2.1.
4. [CF 528D Fuzzy Search](https://codeforces.com/problemset/problem/528/D): 2.2.
5. [Gym 105941 K Ring Trick II](https://codeforces.com/gym/105941): 2.3.
6. [Nowcoder Wannafly Challenge 20 D](https://ac.nowcoder.com/acm/contest/133/D): 2.4.

**Optional**

7. [Nowcoder Practice Contest 50 F](https://ac.nowcoder.com/acm/contest/1080/F): a variant of 2.4.

## Related Posts

- The primitive root in 1.2 is a special case of order from [N1](/algo/n1-number-theory-facts/) 1.6: an element whose order is $p - 1$.
- Convolution under bitwise operations ($\oplus$, $\mid$, $\&$ instead of $+$) is FWT, in a later post F1; splitting by bits in [X1](/algo/x1-xor-patterns/) is a special case.
- How to model a problem as polynomials is [G2](/algo/g2-ogf-modeling/); inverse, ln and exp are all built from `multiply`, see [G3](/algo/g3-egf-power-series/).
