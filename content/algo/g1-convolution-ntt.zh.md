---
title: "G1：卷积与 NTT"
date: 2026-12-01
slug: "g1-convolution-ntt"
categories: [Combinatorics]
tags: [math, combinatorics, convolution, ntt]
description: "卷积就是多项式乘法，NTT 当黑箱用：正变换 O(n log n)、点乘 O(n)、逆变换 O(n log n)。重点是认出题里的卷积：下标相加（SPOJ TSUM 按值计数）、下标相减（CF 528D 反转一边）、下标模 n（2025 河南 Ring Trick II 复制一遍）、一串多项式相乘（Wannafly 挑选队友，分治 NTT）。另附点值表示的另一个用法：拉格朗日插值（CF 622F）。"
weight: 22
math: true
toc: true
---
很多计数题写到最后都是这样一个式子：

$$c_k = \sum_{i + j = k} a_i \, b_j .$$

- **它就是两个多项式相乘**：$A(x) = \sum a_i x^i$、$B(x) = \sum b_j x^j$，$A(x) B(x)$ 里 $x^k$ 的系数正好是 $c_k$。直接算是 $O(n^2)$，NTT 把它降到 $O(n \log n)$。
- **NTT 的内部写法赛场上用不到**：只要知道它把乘法拆成“正变换、点乘、逆变换”三步，每步多少复杂度，对什么模数能用，板子抄一份就够。
- **难的是认出卷积**：题面不会写 $\sum_{i+j=k}$，而是“两个下标之差”“绕一圈”“一堆东西各选一些”。这篇讲这几种样子各自怎么化成上面的式子。
- **这篇只讲卷积本身**：怎么把计数问题写成多项式（生成函数）见 [G2](/zh/algo/g2-ogf-modeling/)，求逆、开方、ln、exp 见 [G3](/zh/algo/g3-egf-power-series/)。

## 1. 卷积和 NTT

> 卷积的本质：两个独立部分拼在一起，规模相加、方案数相乘；写成多项式就是乘法。

### 1.1 卷积就是多项式乘法

**系数是方案数，指数是规模；两个多项式相乘时，每一对项的指数相加、系数相乘，正好是“左边规模 $i$、右边规模 $j$、合起来规模 $i + j$”的计数。**

1. **两种表示**
   - **系数表示**：用 $a_0, \dots, a_n$ 表示 $f(x) = a_n x^n + \cdots + a_0$。卷积在这里是 $O(n^2)$。
   - **点值表示**：取 $n + 1$ 个不同的点 $x_0, \dots, x_n$，记下 $f(x_0), \dots, f(x_n)$。$n$ 次多项式由 $n + 1$ 个点值唯一确定（三个点定一条抛物线）。
   - **点值下乘法是逐点相乘**：$(fg)(x_t) = f(x_t) g(x_t)$，只要 $O(n)$。
2. **例子**：$(1 + 2x)(3 + x) = 3 + 7x + 2x^2$。系数 7 来自 $1 \cdot 1 + 2 \cdot 3$，也就是“左边取 $x^0$、右边取 $x^1$”加上“左边取 $x^1$、右边取 $x^0$”。

### 1.2 NTT：变换、点乘、逆变换

**把系数换成点值、逐点相乘、再换回系数；选的点是单位根，换来换去都能分治到 $O(n \log n)$。**

$$
\underbrace{(\text{系数}\to\text{点值})}_{O(n\log n)} \;+\;
\underbrace{(\text{点值逐点相乘})}_{O(n)} \;+\;
\underbrace{(\text{点值}\to\text{系数})}_{O(n\log n)}
\;=\;O(n\log n).
$$

1. **FFT 和 NTT 的区别只在选什么点**
   - **FFT 选复数单位根** $\omega_n = e^{2\pi i / n}$：有浮点误差，系数大了会算错，但不取模也能用。
   - **NTT 把单位根换成模 $p$ 下的原根** $g^{(p-1)/n}$：整数运算，没有误差，结果是模 $p$ 的值。原根是阶为 $p - 1$ 的数，阶的概念见 [N1](/zh/algo/n1-number-theory-facts/) 1.6。
   - **NTT 要求 $p = r \cdot 2^k + 1$**：变换长度要能整除 $p - 1$，长度又是 2 的幂，所以 $p - 1$ 里要有足够多的因子 2。
2. **常用模数**
   - **$998244353 = 119 \cdot 2^{23} + 1$，原根 3**：长度到 $2^{23} \approx 8 \times 10^6$，比赛里最常见。
   - **$1004535809 = 479 \cdot 2^{21} + 1$，原根 3**：比 $10^9$ 大，城市规划（[G3](/zh/algo/g3-egf-power-series/) 2.2）用它。
   - **$469762049 = 7 \cdot 2^{26} + 1$，原根 3**：三模 NTT 的第三个模数。
3. **长度要够**
   - **线性卷积的长度是 $|a| + |b| - 1$**：变换长度取不小于它的 2 的幂。长度不够时，高次项会绕回低次项，算出来的是循环卷积（2.3 正好利用这一点）。

#### 复杂度

$O(n \log n)$，$n$ 是补到 2 的幂以后的长度。$n = 2^{20}$ 时一次乘法约 $3 \times 20 \times 10^6 \approx 6 \times 10^7$ 次模乘。

#### 模板（NTT，模 998244353）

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

- **用法只有一个函数**：`multiply(a, b)` 返回 $a * b$，长度 $|a| + |b| - 1$。后面所有例题只写 `main`，前面接上这段。
- **`rev` 是位反转置换**：分治的叶子顺序是下标二进制倒过来的顺序，先排好就能自底向上合并。
- **`roots` 缓存所有单位根**：`roots[len + j]` 是长度 $2 \cdot len$ 那一层的第 $j$ 个单位根，多次调用不重复算。
- **逆变换 = 正变换后反转 $a_1..a_{n-1}$ 再乘 $n^{-1}$**：用 $\omega^{-1}$ 代替 $\omega$ 等价于把点的顺序倒过来。

### 1.3 点值的另一个用法：拉格朗日插值

**已知答案是 $n$ 的 $d$ 次多项式，就暴力算出 $d + 1$ 个点值，再插值求任意一点；点取 $0, 1, \dots, d$ 时单点求值是 $O(d)$。**

1. **公式**：$n$ 个点 $(x_i, y_i)$ 唯一确定一个 $n - 1$ 次多项式

   $$f(x)=\sum_{i=1}^n y_i\prod_{j\neq i}\frac{x-x_j}{x_i-x_j}.$$

   - **一般的点**：单点求值 $O(n^2)$。
   - **点是 $0, 1, \dots, n - 1$**：分子用前缀积、后缀积，分母是 $i! \, (n - 1 - i)!$ 带符号 $(-1)^{n-1-i}$，单点求值 $O(n)$。
2. **怎么看出答案是多项式**
   - **前缀和让次数加 1**：$F(x) = \sum_{t \le x} G(t)$，$G$ 是 $d$ 次，$F$ 就是 $d + 1$ 次。DP 里每往上一层做一次“到 $x$ 的前缀和”，次数加 1。
   - **自变量只出现在上下界里**：不和系数相乘、不做卷积时，多半是（分段）多项式。
   - **范围信号**：$x$ 到 $10^9$ 但另一维只有几千，常见做法就是插值。
   - **递推判据**：$a_n$ 的生成函数是 $\dfrac{R(x)}{(1-x)^k}$（$\deg R < k$）时，$a_n$ 是 $k - 1$ 次多项式；特征根里有不等于 1 的根，就会出现 $r^n$ 项，不是多项式。

[CF 622F The Sum of the k-th Powers](https://codeforces.com/problemset/problem/622/F)

1. **题面**：求 $\sum_{i=1}^{n} i^k \bmod (10^9 + 7)$，$1 \le n \le 10^9$，$0 \le k \le 10^6$。
2. **思路**
   1. **和是 $k + 1$ 次多项式**：$i^k$ 是 $k$ 次，前缀和加 1 次。也可以写成 $i^k = \sum_j S_2(k, j)\, i^{\underline{j}}$，而 $\sum_{i \le n} i^{\underline{j}} = \dfrac{(n+1)^{\underline{j+1}}}{j+1}$，每项都是 $n$ 的多项式，最高 $k + 1$ 次。
   2. **算 $k + 2$ 个点**：$y_i = \sum_{t=1}^{i} t^k$，$i = 0..k+1$，每个 $t^k$ 用快速幂。
   3. **插值求 $f(n)$**：点是 $0..k+1$，用 $O(k)$ 的写法。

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

3. **复杂度和坑**
   - **复杂度**：点值 $O(k \log k)$，插值 $O(k)$。
   - **点数是次数加 1**：$k + 1$ 次多项式要 $k + 2$ 个点，少一个就错。
   - **$v$ 恰好是节点时公式照样对**：这时只有 $i = v$ 那一项的分子不为 0，结果就是 $y_v$。

## 2. 认出卷积

> 认出卷积的本质：把题里的二重求和改写成“两个下标之和等于定值”，改写不了的再想反转、复制、分治。

### 2.1 下标相加：按值计数，SPOJ TSUM

**考法是“从 $n$ 个数里选几个，问和为每个值的方案数”：把“值”当指数、“出现次数”当系数，选几个就是几次方。**

[SPOJ TSUM Triple Sums](https://www.spoj.com/problems/TSUM/)

1. **题面**：$n$ 个整数 $s_1..s_n$（$n \le 4 \times 10^4$，$|s_i| \le 2 \times 10^4$），对每个可能的 $v$，求满足 $s_i + s_j + s_k = v$、$i < j < k$ 的三元组个数，按 $v$ 从小到大输出 `v : 个数`。
2. **思路**
   1. **按值计数**：$S(x) = \sum_i x^{s_i}$，$x^v$ 的系数是值为 $v$ 的数的个数。$S(x)^3$ 的 $x^v$ 系数就是满足 $s_i + s_j + s_k = v$ 的有序三元组 $(i, j, k)$ 个数，但其中允许下标相等。
   2. **容斥去掉下标相等的**：设 $S_2(x) = \sum_i x^{2 s_i}$、$S_3(x) = \sum_i x^{3 s_i}$。
      - **$i = j$ 的三元组**：值是 $2 s_i + s_k$，个数是 $S_2(x) S(x)$；$j = k$、$i = k$ 同理，各一份。
      - **三个下标都相等**：$S_3(x)$，在上面三份里各被算了一次，在 $S^3$ 里算了一次。
      - **下标两两不同的有序三元组**：$S^3 - 3 S_2 S + 2 S_3$。
   3. **除以 $3!$**：两两不同时，每个 $i < j < k$ 对应 6 个有序三元组：

      $$\text{答案} = \frac{1}{6}\Bigl(S(x)^3 - 3 S_2(x) S(x) + 2 S_3(x)\Bigr).$$

   4. **指数有负数就整体平移**：每个 $s_i$ 加 $2 \times 10^4$，三个数的和就要减 $6 \times 10^4$。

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

3. **复杂度和坑**
   - **复杂度**：长度约 $1.2 \times 10^5$，三次 FFT 乘法，$O(V \log V)$，$V = 6 \times 10^4$ 级。
   - **这题不能用模 998244353 的 NTT**：个数最多 $n^3 \approx 6.4 \times 10^{13}$，比模数大，只能用不取模的 FFT（这个量级 `double` 还够），或三模 NTT（见第 3 节）。
   - **先容斥再除 6**：$S^3$ 本身不是 6 的倍数，直接除会错。

### 2.2 下标相减：反转一边，CF 528D

**考法是“把模式串放到每个位置去比”：$c_k = \sum_j a_{k+j} b_j$ 是两个下标之差为 $k$，把 $b$ 反转后下标之差就变成下标之和。**

1. **差卷积的取位**：设 $b$ 的最高下标是 $R$，$b^{\text{rev}}_t = b_{R-t}$，$D = a * b^{\text{rev}}$，则

   $$c_k = \sum_{j=0}^{R} a_{k+j}\, b_j = \sum_j a_{k+j}\, b^{\text{rev}}_{R-j} = D_{k+R}.$$

   - **反转 $b$ 就从 $D_{R+k}$ 取**：两个下标之和 $(k + j) + (R - j) = k + R$ 和 $j$ 无关。
   - **反转 $a$ 就从 $D_{R-k}$ 取**：推法一样，取位换到中轴左边。

[CF 528D Fuzzy Search](https://codeforces.com/problemset/problem/528/D)

1. **题面**：主串 $S$（长 $n$）和模式串 $T$（长 $m$），字符只有 A、C、G、T，给误差 $k$（$1 \le m \le n \le 2 \times 10^5$，$0 \le k \le 2 \times 10^5$）。$T$ 放在位置 $i$ 时，若对每个 $j$，$S$ 在 $i + j$ 左右 $k$ 格内有字符等于 $T_j$，就算匹配。求匹配的位置数。
2. **思路**
   1. **四个字符分开做**：对字符 $c$，$A_c[p] = 1$ 表示 $S$ 在 $p$ 左右 $k$ 格内有 $c$。把每个 $c$ 出现的位置 $q$ 覆盖 $[q - k, q + k]$，用差分数组 $O(n)$ 做完。
   2. **$B_c[j] = [T_j = c]$**：放在位置 $i$ 时，字符 $c$ 能匹配上的位数是 $\sum_j A_c[i + j] B_c[j]$，正是差卷积。
   3. **反转 $B_c$ 做普通卷积**：最高下标 $R = m - 1$，所以取第 $i + m - 1$ 位。四个字符的结果相加，等于 $m$ 的位置就是匹配。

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

3. **复杂度和坑**
   - **复杂度**：4 次 NTT 乘法，$O(n \log n)$。
   - **取位用 $i + m - 1$**：反转 $B$ 后，对齐到 $i$ 的结果在 $D_{i + R}$，$R = m - 1$。
   - **结果不超过 $m$，模数够用**：每一位的值是匹配的位数，不会被取模。

### 2.3 下标模 $n$：复制一遍，2025 河南 Ring Trick II

**考法是“整体循环移位，求每种移位的得分”：下标绕一圈要取模，把一边复制成两倍长，线性卷积就自然覆盖了绕回去的部分。**

1. **两种做循环卷积的办法**
   - **长度恰好是 2 的幂 $N$ 时**：不补零直接做长度 $N$ 的 NTT，结果就是模 $N$ 的循环卷积（1.2 第 3 块说的“绕回去”）。
   - **任意 $n$**：先做线性卷积，再把第 $i + n$ 位加回第 $i$ 位：$c_i = (a * b)_i + (a * b)_{i+n}$。
   - **移位得分这类差卷积**：把被移位的那个数组复制一遍，配合 2.2 的反转，下标不用取模。

[Gym 105941 K Ring Trick II](https://codeforces.com/gym/105941)（2025 CCPC 河南省赛）

1. **题面**：长 $n$ 的序列 $a_i \in [0, m)$（$1 \le n, m \le 2 \times 10^5$）。可以选整数 $k$，令所有 $a_i \gets (a_i + k) \bmod m$。$H(x)$ 是 $x$ 十进制各位的“洞”数之和（0、4、6、9 各 1 个，8 有 2 个）。求 $\max_k \sum_i H\bigl((a_i + k) \bmod m\bigr)$。
2. **思路**
   1. **按值计数**：$f[x]$ 是值为 $x$ 的个数，$h[x] = H(x)$，则移位 $k$ 的得分是 $S(k) = \sum_x f[x]\, h[(x + k) \bmod m]$。
   2. **复制去掉取模**：$h'$ 是 $h$ 复制一遍、长 $2m$，$h'[x + k] = h[(x + k) \bmod m]$ 对 $0 \le x, k < m$ 都成立，于是 $S(k) = \sum_x f[x]\, h'[x + k]$，是 2.2 的差卷积。
   3. **反转 $f$**：$f$ 的最高下标 $R = m - 1$，$D = f^{\text{rev}} * h'$，$S(k) = D_{m - 1 + k}$。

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

3. **复杂度和坑**
   - **复杂度**：$O(m \log m)$。
   - **取 $D_{m-1+k}$，不是 $D_{m-1-k}$**：后者是 $\sum_{x \ge k} f[x] h[x - k]$，$x < k$ 的项下标为负被丢掉了，绕回去的部分没算。
   - **$H(0) = 1$**：0 本身有一个洞，`do while` 保证 $x = 0$ 也进循环。
   - **得分不超过 $2 \times 10^5 \times 12$**：远小于模数，NTT 的结果就是真实值。

### 2.4 一串多项式相乘：分治 NTT，Wannafly 挑选队友

**考法是“$m$ 组各选一些，总共选 $k$ 个”：每组一个多项式，答案是它们的乘积；总次数是 $n$ 时，两两分治相乘是 $O(n \log^2 n)$。**

1. **为什么要分治**
   - **一个一个乘到结果上**：结果越来越长，总共 $O(n^2 \log n)$，不如暴力。
   - **按区间二分，左右两半各自乘好再乘一次**：每一层所有多项式的总次数是 $n$，一层做完是 $O(n \log n)$，共 $\log m$ 层。
   - **按次数从小到大合并（像 Huffman）也行**：用优先队列每次取最短的两个相乘，复杂度一样。

[牛客 Wannafly 挑战赛 20 D 挑选队友](https://ac.nowcoder.com/acm/contest/133/D)

1. **题面**：$m$ 个群，第 $i$ 个群有 $s_i$ 个人（人和人不同），选 $k$ 个人，每个群至少选 1 人，求方案数模 998244353（$m \le k \le \sum s_i = n \le 10^5$）。
2. **思路**
   1. **一个群的多项式**：从 $s_i$ 个不同的人里选 $t$ 个有 $\binom{s_i}{t}$ 种，至少选 1 个，所以 $F_i(x) = \sum_{t \ge 1} \binom{s_i}{t} x^t = (1 + x)^{s_i} - 1$。
   2. **人不同，系数就不是 1**：如果只关心每群选几个（人看成相同），因子是 $x + x^2 + \cdots$，那是不定方程的解数，和这题不同。
   3. **答案** $= [x^k] \prod_i F_i(x)$，用分治乘起来。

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

3. **复杂度和坑**
   - **复杂度**：$O(n \log n \log m)$。
   - **常数项是 0**：$F_i$ 去掉了“这群一个不选”，`P[i][0] = 0`。
   - **同类题**：[牛客练习赛 50 F](https://ac.nowcoder.com/acm/contest/1080/F)，每场二选一，因子是 $(1 + x)^{a_i} + 2^{b_i} - 2$，同样分治相乘。

## 3. 计算上的坑

1. **结果会超过模数时**
   - **不取模的计数**：系数最大值超过 998244353 就不能用单模 NTT。值在 $10^{15}$ 以内用 FFT（2.1）。
   - **模数不是 NTT 模数（比如 $10^9 + 7$）**：三模 NTT，在 998244353、1004535809、469762049 下各做一次，再用 CRT 合并。合并出的真实值到 $10^{26}$ 级，要用 `__int128`。代码见 [G3](/zh/algo/g3-egf-power-series/) 2.5。
2. **指数是负数时**
   - **整体平移**：所有指数加同一个偏移量 $D$，$t$ 个相乘后偏移变成 $tD$（2.1）。
   - **反复相乘时只留一段**：每次乘完只保留 $[-n, n]$ 那一段，叫带宽卷积，见 [G2](/zh/algo/g2-ogf-modeling/) 2.2。
3. **只要前 $K$ 项时**
   - **乘完就截断**：`multiply` 后 `resize(K)`。分治、快速幂里每一步都截断，长度就不会翻倍增长。
4. **布尔可达性**
   - **只关心系数是否非零**：每次乘完把非零系数改成 1，防止系数恰好是模数的倍数被误判成 0，用 FFT 时也防止数值越来越大。

## 练习

每题后面写的是用到哪一节。

**必做**

1. [洛谷 P3803 多项式乘法](https://www.luogu.com.cn/problem/P3803)：1.2，模板。
2. [CF 622F The Sum of the k-th Powers](https://codeforces.com/problemset/problem/622/F)：1.3。
3. [SPOJ TSUM Triple Sums](https://www.spoj.com/problems/TSUM/)：2.1。
4. [CF 528D Fuzzy Search](https://codeforces.com/problemset/problem/528/D)：2.2。
5. [Gym 105941 K Ring Trick II](https://codeforces.com/gym/105941)：2.3。
6. [牛客 Wannafly 挑战赛 20 D 挑选队友](https://ac.nowcoder.com/acm/contest/133/D)：2.4。

**选做**

7. [牛客练习赛 50 F](https://ac.nowcoder.com/acm/contest/1080/F)：2.4 的变形。

## 和其他文章的连接

- 1.2 的原根是 [N1](/zh/algo/n1-number-theory-facts/) 1.6 阶的特例：阶等于 $p - 1$ 的数。
- 按位运算的卷积（$\oplus$、$\mid$、$\&$ 代替 $+$）是 FWT，见后面的 F1；[X1](/zh/algo/x1-xor-patterns/) 的按位拆是它的特例。
- 卷积之上的建模（每个部分写成什么多项式）见 [G2](/zh/algo/g2-ogf-modeling/)；求逆、ln、exp 都是用 `multiply` 搭出来的，见 [G3](/zh/algo/g3-egf-power-series/)。
