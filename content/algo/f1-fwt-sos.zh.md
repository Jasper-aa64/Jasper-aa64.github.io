---
title: "F1：FWT 与 SOS DP"
date: 2026-12-01
slug: "f1-fwt-sos"
categories: [Combinatorics]
tags: [math, combinatorics, fwt, sos-dp]
description: "下标从加法换成位运算的卷积：或卷积的变换是子集和，与卷积是超集和，异或卷积是带正负号的和，三种都按位做蝴蝶，正变换、点乘、逆变换各 O(n 2^n)。子集和单独拿出来就是 SOS DP，加法换成 max 就是“对所有子集取最优”；按元素个数分层得到子集卷积。例题：CF 662C 异或卷积、CF 453D 点值求幂和偶数模数、CF 1464E 卷积的几何级数、牛客挑战赛 36 G 一串二项式的异或积、CCPC 2025 网络赛 H 的 max 版 SOS、杭电多校奸商的布尔版 SOS、ABC 236 Ex 集合划分。"
weight: 26
math: true
toc: true
---
状压题写到最后，常出现这样一个式子：

$$c_k = \sum_{i \mathbin{\mathrm{op}} j = k} a_i \, b_j, \qquad \mathrm{op} \in \{\,\mid,\ \&,\ \oplus\,\}.$$

- **它和 [G1](/zh/algo/g1-convolution-ntt/) 的卷积只差一处**：下标的加法换成了按位或、与、异或。直接算是 $O(4^n)$，FWT（快速沃尔什变换）把它降到 $O(n 2^n)$。
- **FWT 和 NTT 是同一个流程**：正变换、点乘、逆变换。赛场上要知道的是三种卷积各自变换成什么、为什么能变成点乘，板子抄一份就够。
- **或卷积的正变换就是子集和，也就是 SOS DP**：把加法换成 max，就是状压 DP 里最常用的“对所有子集取最优”，很多题用的只是这一半。
- **难的是认出来**：题面写的是“翻转若干行”“异或和为 0 的概率”“把集合拆成两部分”，不会写 $\sum_{i \oplus j = k}$。第 2 节讲这几种样子各自怎么化成上面的式子。

## 1. 位运算卷积和 FWT

### 1.1 下标是集合

**$n$ 个元素的子集用 $n$ 位二进制数表示：交、并、对称差分别是按位与、或、异或。**

1. **三种卷积**
   - **或卷积**：$c_S = \sum_{i \cup j = S} a_i b_j$，两部分合起来恰好是 $S$，允许重叠。
   - **与卷积**：$c_S = \sum_{i \cap j = S} a_i b_j$，两部分的公共部分恰好是 $S$。
   - **异或卷积**：$c_S = \sum_{i \oplus j = S} a_i b_j$，对称差恰好是 $S$，重叠的元素抵消。
2. **例子**：$n = 1$ 时下标只有 0、1。或卷积 $c_0 = a_0 b_0$，$c_1 = a_0 b_1 + a_1 b_0 + a_1 b_1$；异或卷积 $c_0 = a_0 b_0 + a_1 b_1$，$c_1 = a_0 b_1 + a_1 b_0$。
3. **枚举一个集合的所有子集**
   - **写法**：`for (T = S; T; T = (T - 1) & S)`，从大到小走遍 $S$ 的非空子集，空集单独处理。
   - **对所有 $S$ 一共走 $3^n$ 步**：每个元素有三种状态，不在 $S$ 里、在 $S$ 里不在 $T$ 里、在 $T$ 里。$n = 16$ 时约 $4.3 \times 10^7$，能过；$n = 20$ 时约 $3.5 \times 10^9$，过不了，这时就要下面的变换。

### 1.2 FWT：变换、点乘、逆变换

**每种卷积都找一种“对每个 $S$ 求一个和”的变换，让“$i$ 和 $j$ 合起来满足条件”拆成“$i$ 满足且 $j$ 满足”，卷积就变成逐点相乘。**

$$
\underbrace{(\text{正变换})}_{O(n 2^n)} \;+\;
\underbrace{(\text{逐点相乘})}_{O(2^n)} \;+\;
\underbrace{(\text{逆变换})}_{O(n 2^n)}
\;=\; O(n 2^n).
$$

1. **或卷积：变换是子集和**
   - **定义**：$\hat a_S = \sum_{i \subseteq S} a_i$。
   - **为什么能变成点乘**：$i \cup j \subseteq S$ 当且仅当 $i \subseteq S$ 且 $j \subseteq S$，所以

     $$\hat c_S = \sum_{k \subseteq S} \sum_{i \cup j = k} a_i b_j = \sum_{i \cup j \subseteq S} a_i b_j = \Big(\sum_{i \subseteq S} a_i\Big) \Big(\sum_{j \subseteq S} b_j\Big) = \hat a_S \, \hat b_S.$$

   - **逆变换是把子集和减回去**：和前缀和、差分是一对一样。
   - **核对 $n = 1$**：$\hat a = (a_0,\ a_0 + a_1)$，点乘得 $(a_0 b_0,\ (a_0 + a_1)(b_0 + b_1))$，减回去得 $c_1 = (a_0 + a_1)(b_0 + b_1) - a_0 b_0 = a_0 b_1 + a_1 b_0 + a_1 b_1$，和 1.1 的例子一致。

   > **FWT 的本质**：找一种求和，把“合起来满足条件”拆成“两边各自满足”，卷积就成了乘法。

2. **与卷积：变换是超集和**
   - **定义**：$\hat a_S = \sum_{i \supseteq S} a_i$。
   - **为什么**：$i \cap j \supseteq S$ 当且仅当 $i \supseteq S$ 且 $j \supseteq S$，推法和或卷积一样。
3. **异或卷积：变换带正负号**
   - **定义**：$\hat a_S = \sum_i (-1)^{|i \cap S|} a_i$。
   - **为什么**：$i \oplus j$ 落在 $S$ 里的元素个数，和 $|i \cap S| + |j \cap S|$ 奇偶相同（两边都有的元素被抵消，少了 2 个）。所以 $(-1)^{|(i \oplus j) \cap S|} = (-1)^{|i \cap S|} (-1)^{|j \cap S|}$，求和拆成两边的乘积。
   - **逆变换是再做一次正变换，再除以 $2^n$**：做两次正变换，每个数会变成原来的 $2^n$ 倍。
   - **和 NTT 的关系**：把每一位看成一个变量 $x_b$，异或就是每一位上 $x_b^2 = 1$ 的多元多项式乘法；变换就是在每一位取 $x_b = 1$ 和 $x_b = -1$ 两个点求值。NTT 取的是单位根，这里取的是 $\pm 1$。
   - **核对 $n = 1$**：$\hat a = (a_0 + a_1,\ a_0 - a_1)$。$\hat c_1 = c_0 - c_1 = a_0 b_0 + a_1 b_1 - a_0 b_1 - a_1 b_0 = (a_0 - a_1)(b_0 - b_1)$。
4. **三种变换都能按位做**
   - **每一位的条件互不影响**：$i \subseteq S$ 就是每一位都有 $i_b \le S_b$；$(-1)^{|i \cap S|}$ 是每一位的符号相乘。所以整个变换可以一位一位地做。
   - **做第 $b$ 位时**：把下标只在第 $b$ 位不同的每一对 $(u, v)$（$u$ 这一位是 0，$v$ 是 1）换掉。这一步叫蝴蝶，三种卷积只差这一步：

     | 卷积 | 正变换 | 逆变换 |
     |---|---|---|
     | 或 | $(u,\ u + v)$ | $(u,\ v - u)$ |
     | 与 | $(u + v,\ v)$ | $(u - v,\ v)$ |
     | 异或 | $(u + v,\ u - v)$ | $\big(\frac{u + v}{2},\ \frac{u - v}{2}\big)$ |

   - **$n$ 位做完就是整个变换**：每位 $2^{n-1}$ 对，一共 $O(n 2^n)$。
5. **只要逆变换后的一个位置时，单点容斥就够**
   - **或卷积在 $S$ 处的逆变换**：$c_S = \sum_{T \subseteq S} (-1)^{|S \setminus T|} \hat c_T$，单点 $O(2^n)$。
   - **异或卷积在 0 处**：$c_0 = 2^{-n} \sum_T \hat c_T$，就是点值的平均数。
   - **什么时候用得上**：对 $d = 1, 2, \dots$ 反复求“$d$ 个相卷后全集处的值”，每次只做单点，比整个逆变换省 $n$ 倍。2.3 和 2.4 的答案都是这样取出来的。

#### 复杂度

正变换、逆变换各 $O(n 2^n)$，点乘 $O(2^n)$。$n = 20$ 时一次变换约 $2 \times 10^7$ 次加减。

#### 模板（模 998244353）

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

- **`fwt` 的 `op`**：0 是或，1 是与，2 是异或；`inv` 为真时做逆变换。三种只在蝴蝶那一步不同，对应上面的表。
- **`conv` 的输入**：两个数组长度相同、都是 2 的幂，值已经在 $[0, M)$ 里。
- **`subset_conv`**：子集卷积，下一节 1.4 讲。

### 1.3 SOS DP：子集和就是按位做前缀和

**或卷积的正变换单独拿出来，就是 SOS DP（sum over subsets）：对每个 $S$ 求它所有子集的和，$O(n 2^n)$，比 1.1 的枚举子集 $O(3^n)$ 快。**

1. **代码就是或变换的那一层循环**

   ```cpp
   for (int b = 0; b < n; b++)
       for (int S = 0; S < (1 << n); S++)
           if (S >> b & 1) f[S] += f[S ^ (1 << b)];
   ```

   - **为什么对**：做完第 $0..b$ 位以后，`f[S]` 是“$S$ 的子集里、只在第 $0..b$ 位上和 $S$ 不同的那些 $T$”的和。每多做一位，就把这一位为 0 的那一半并进来。它是 $n$ 维、每维长 2 的前缀和，和二维前缀和先按行、再按列加是一回事。
   - **位必须放在外层**：位在外层时，每个 $T$ 沿唯一一条路径加进 `f[S]`；把 $S$ 放外层会重复计数。
   - **超集和**：条件换成 `!(S >> b & 1)`，加的是 `f[S | (1 << b)]`。
2. **加法可以换成别的运算**
   - **能换成什么**：满足结合律和交换律的运算都行。max、min 得到“所有子集里的最优”，布尔或得到“有没有一个子集满足”，乘法得到所有子集的积。
   - **换了以后没有逆变换**：max 没法减回去，所以 max 版只能求“所有子集里的最优”这一步，做不了 1.2 那种“变换、点乘、逆变换”。
   - **收集和传播两种写法等价**：`f[S] = max(f[S], f[S ^ bit])` 是从子集收集，`f[S | bit] = max(f[S | bit], f[S])` 是向超集传播，循环顺序一样，结果一样。
3. **max-plus 子集卷积只有特殊情形能加速**
   - **一般情形**：$h_S = \max_{T \subseteq S} \big(f_T + W_{S \setminus T}\big)$ 只能枚举子集，$O(3^n)$。max 没有逆变换，FWT 用不上。
   - **$W$ 可加，$W_U = \sum_{i \in U} w_i$**：$h_S = W_S + \max_{T \subseteq S} (f_T - W_T)$，后面是 max 版 SOS，$O(n 2^n)$。2.5 就是这一种。
   - **$W$ 只看大小，$W_U = w_{|U|}$**：先用 SOS 求 $\text{best}_k[S] = \max_{T \subseteq S, |T| = k} f_T$（每个 $S$ 存一个长 $n + 1$ 的数组，传播时不改 $k$），再 $h_S = \max_k \big(\text{best}_k[S] + w_{|S| - k}\big)$，$O(n^2 2^n)$。

### 1.4 子集卷积：两部分不能重叠

**$h_S = \sum_{T \subseteq S} f_T \, g_{S \setminus T}$ 是把 $S$ 拆成不相交的两部分；或卷积会把重叠的拆法也算进去，按元素个数分层就能把它们筛掉。**

1. **为什么分层能筛掉重叠的**：$i \cup j = S$ 时 $|i| + |j| \ge |S|$，**等号成立当且仅当 $i \cap j = \varnothing$**。所以只留 $|i| + |j| = |S|$ 的那些对。
2. **做法**
   - **按大小拆开**：$F_k[S] = f_S$（$|S| = k$），其余为 0；$G_k$ 同理。
   - **每层做或变换**：$n + 1$ 层，$O(n^2 2^n)$。
   - **按大小卷**：$\hat H_k = \sum_{i=0}^{k} \hat F_i \, \hat G_{k-i}$，逐点做，$O(n^2 2^n)$。
   - **逆变换后取对角线**：$h_S = H_{|S|}[S]$。$H_k$ 在 $S$ 处是 $\sum_{i \cup j = S,\ |i| + |j| = k} f_i g_j$，取 $k = |S|$ 正好只剩不相交的。
3. **什么时候不用它**：$n \le 16$ 左右时直接枚举子集（1.1，$O(3^n)$）更好写，2.7 就是这样。

#### 复杂度

$O(n^2 2^n)$。$n = 20$ 时约 $4 \times 10^8$ 次乘加，内存是 $3(n + 1) 2^n$ 个数，用 `long long` 约 500 MB，要改成 32 位整数或者变换完就地乘进 $H$。

## 2. 认出位运算卷积

### 2.1 翻转若干行：异或卷积，CF 662C

**考法是“枚举一个掩码 $s$，答案是 $\sum_x \text{cnt}_x \, w(x \oplus s)$”：这正是异或卷积在 $s$ 处的值。**

[CF 662C Binary Table](https://codeforces.com/problemset/problem/662/C)

1. **题面**：$n \times m$ 的 0/1 表格，每次可以把一整行或一整列取反，次数不限，求最后 1 的个数最少是多少（$n \le 20$，$m \le 10^5$）。
2. **思路**
   - **行翻转只有 $2^n$ 种，定下来以后每列独立**：设行翻转的集合是 $s$，第 $j$ 列原来是掩码 $x_j$，行翻转后变成 $x_j \oplus s$，有 $\mathrm{popcount}(x_j \oplus s)$ 个 1；这一列翻不翻自己选，留下 $w(x_j \oplus s)$ 个，$w(x) = \min(\mathrm{popcount}(x),\ n - \mathrm{popcount}(x))$。
   - **按列的掩码计数**：$\text{cnt}_x$ 是掩码为 $x$ 的列数，

     $$\text{ans}_s = \sum_{j} w(x_j \oplus s) = \sum_x \text{cnt}_x \, w(x \oplus s) = \sum_{x \oplus y = s} \text{cnt}_x \, w_y.$$

     最后一步令 $y = x \oplus s$，于是 $x \oplus y = s$，是 $\text{cnt}$ 和 $w$ 的异或卷积。
   - **直接枚举是 $2^n m \approx 10^{11}$**：卷积以后 $O(n 2^n)$，答案取 $\min_s \text{ans}_s$。
   - **取模不影响答案**：真实值不超过 $nm / 2 \le 10^6$，比模数小，模 998244353 算出来就是真值。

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

3. **复杂度和坑**
   - **复杂度**：$O(nm + n 2^n)$。
   - **枚举对象换成行**：$n \le 20$ 而 $m$ 很大，信号就是“枚举小的那一维，大的那一维按状态计数”。

### 2.2 同一个卷积做 $t$ 次：点值求幂，CF 453D

**卷积满足结合律，$t$ 次卷积在变换以后就是每个点值的 $t$ 次方。**

[CF 453D Little Pony and Elements of Harmony](https://codeforces.com/problemset/problem/453/D)

1. **题面**：结点 $0, \dots, 2^m - 1$，$e_i[u] = \sum_v e_{i-1}[v] \, b[\mathrm{popcount}(u \oplus v)]$。给 $e_0$、$b$，求 $e_t$ 模 $p$（$m \le 20$，$t \le 10^{18}$，$2 \le p \le 10^9$）。
2. **思路**
   - **一步就是一次异或卷积**：令 $c_x = b[\mathrm{popcount}(x)]$，则 $e_i = e_{i-1} \ast c$（$\ast$ 是异或卷积），所以 $e_t = e_0 \ast c^{\ast t}$。
   - **变换以后逐点求幂**：$\hat e_t = \hat e_0 \cdot \hat c^{\,t}$，正变换、$2^m$ 次快速幂、逆变换。
   - **$\hat c$ 只看 $\mathrm{popcount}(S)$**：$c$ 只看下标里 1 的个数，交换任意两位不变，所以 $\hat c_S$ 也只看 $|S|$。只要对 $m + 1$ 个值求幂。
   - **模数可能是偶数，2 没有逆元**：异或的逆变换要除以 $2^m$。改在模 $p \cdot 2^m$ 下算：两次正变换得到的是 $2^m e_t$，它模 $p \cdot 2^m$ 的值正好是 $2^m (e_t \bmod p)$，最后整除 $2^m$。
   - **模数到 $10^9 \times 2^{20} \approx 10^{15}$**：两个数相乘会超 `long long`，用 `__int128`。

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

3. **复杂度和坑**
   - **复杂度**：$O(m 2^m + m \log t)$。
   - **不能先模 $p$ 再除**：$p$ 是偶数时 $2^m$ 在模 $p$ 下没有逆元，必须把 $2^m$ 留在模数里。
   - **逆变换用的是正变换**：异或的逆变换就是正变换再除以 $2^m$，代码里第三次调用 `fwt_xor` 后整除 `N`。

### 2.3 异或和为 0 的概率：卷积的几何级数，CF 1464E

**“随机放 $K$ 个、$K$ 服从几何分布”在变换以后是每个点值上的几何级数，求和变成求倒数。**

[CF 1464E No Game No Life](https://codeforces.com/problemset/problem/1464/E)

1. **题面**：$n$ 个点 $m$ 条边的 DAG（$n, m \le 10^5$），每个点上可以有任意多枚棋子，两人轮流把一枚棋子沿边移动一步，不能动的输。开始前反复从 $1..n+1$ 里等概率取 $v$：$v \le n$ 就在点 $v$ 上放一枚棋子，$v = n + 1$ 就开始游戏。求先手赢的概率，模 998244353。
2. **思路**
   - **SG 定理**：多枚棋子的局面是各枚棋子的和，先手输当且仅当所有棋子所在点的 SG 值异或为 0。
   - **一枚棋子的 SG 值分布**：$\text{cnt}_x$ 是 SG 值为 $x$ 的点数，一枚棋子落在 SG 值 $x$ 的概率是 $\text{cnt}_x / n$。$k$ 枚棋子的异或分布是它的 $k$ 次异或卷积。
   - **棋子数服从几何分布**：恰好放 $k$ 枚的概率是 $\frac{1}{n+1} \big(\frac{n}{n+1}\big)^k$。
   - **变换以后逐点求和**：在每个点 $S$ 上，记 $\hat q_S = \widehat{\text{cnt}}_S / n$，

     $$\sum_{k \ge 0} \frac{1}{n+1} \Big(\frac{n}{n+1}\Big)^k \hat q_S^{\,k} = \frac{1}{n + 1 - n \hat q_S} = \frac{1}{n + 1 - \widehat{\text{cnt}}_S}.$$

     $|\hat q_S| \le 1$，公比的绝对值小于 1，级数收敛。
   - **只要 0 处的值**：先手输的概率是逆变换在 0 处的值，也就是上面这些倒数的平均数（1.2 的单点）。答案是 1 减去它。
   - **SG 值很小**：SG 值为 $k$ 的点至少要连向 SG 值为 $0..k-1$ 的点，层层往下，至少用掉 $k(k+1)/2$ 条边，所以 SG 值不超过约 $\sqrt{2m} \approx 447$，长度取 512。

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

3. **复杂度和坑**
   - **复杂度**：$O(n + m + L \log L)$，$L = 512$。
   - **SG 值的上界要估出来**：长度按 $n$ 开会是 $2^{17}$，也能过，但估出 $\sqrt{2m}$ 才知道 512 够。
   - **同一个套路还能做求逆**：异或卷积的单位元是 $x^0$，变换后是全 1，所以 $f$ 的逆就是每个点值取倒数再逆变换。

### 2.4 一串 $(1 + b x^a)$ 的异或积：牛客挑战赛 36 G

**$n$ 个只有两项的因子相乘：每个因子变换以后在每个点上只有两种值，所以整个积可以直接按位乘出来，不用一个一个卷。**

[牛客挑战赛 36 G Nim 游戏](https://ac.nowcoder.com/acm/contest/3782/G)

1. **题面**：$n$ 个数 $a_1, \dots, a_n$，第 $i$ 个的权值是 $b_i$。从中选至少 2 个，使异或和为 0，求所有方案里权值之积的和，模 998244353（$n \le 10^7$，$1 \le a_i, b_i \le 10^5$）。
2. **思路**
   - **写成集合幂级数**：答案是 $\prod_i (1 + b_i x^{a_i})$（异或意义下相乘）在 $x^0$ 处的系数减 1，减掉的是空集。只选一个数时 $a_i \ge 1$，异或不可能为 0，不用另减。
   - **每个因子的变换只有两种值**：$1 + b x^a$ 在 $S$ 处的变换是 $1 + b (-1)^{|a \cap S|}$，$|a \cap S|$ 为偶数时是 $1 + b$，为奇数时是 $1 - b$。
   - **按 $a$ 合并**：$\text{even}_a = \prod_{a_i = a} (1 + b_i)$，$\text{odd}_a = \prod_{a_i = a} (1 - b_i)$。积的变换是 $\hat P_S = \prod_a \big(\text{even}_a \text{ 或 } \text{odd}_a\big)$，按 $|a \cap S|$ 的奇偶取。
   - **对所有 $S$ 一起算，蝴蝶改成乘法**：每个下标存一对 $(E, O)$，表示“目前看过的位上奇偶为偶 / 为奇时的积”。合并第 $b$ 位的一对（低半 $\ell$，高半 $h$，高半的 $a$ 这一位是 1）：
     - **$S$ 这一位是 0**：高半的奇偶不变，$E' = E_\ell E_h$，$O' = O_\ell O_h$。
     - **$S$ 这一位是 1**：高半的奇偶翻转，$E' = E_\ell O_h$，$O' = O_\ell E_h$。
   - **取答案**：做完所有位，$E[S] = \hat P_S$；$x^0$ 的系数是它们的平均数（1.2 的单点）。
   - **核对**：$a = (1, 1)$，$b = (2, 3)$，只有两个都选一种方案，答案 6。$E_1 = 3 \cdot 4 = 12$，$O_1 = (-1)(-2) = 2$，下标 0 处都是 1。一位的合并得 $E[0] = 12$，$E[1] = 2$，平均 7，减 1 得 6。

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

3. **复杂度和坑**
   - **复杂度**：$O(n + N \log N)$，$N = 2^{17}$。逐个因子做变换是 $O(nN)$，分治 FWT 也要多一个 $\log$。
   - **读入有 $2 \times 10^7$ 个数**：赛时最好换成 `getchar` 快读。
   - **认出它的信号**：因子很多、每个因子只有一两项，就去看每个因子变换以后长什么样。

### 2.5 对所有子集取最优：max 版 SOS，CCPC 2025 网络赛 H

**状压 DP 的转移是“把 $S$ 拆成旧的一部分和新的一部分，取最优”，新部分的收益又能按元素拆开时，枚举子集的 $3^n$ 能换成 SOS 的 $n 2^n$。**

[QOJ 14554 教师](https://qoj.ac/contest/2534/problem/14554)

1. **题面**：$n \le 14$ 门课，$m \le 50$ 位教师，时间上限 $T \le 50$。第 $i$ 门课的能力值从 0 到 $k$，能力为 $a$ 时收益 $v_{i,a}$，随 $a$ 不降。每位教师有耗时，选中后会把若干门课的能力提到至少给定的值。选若干教师，耗时相加。对每个 $i = 1..T$，求总耗时不超过 $i$ 时最大的总收益。
2. **思路**
   - **每门课只看给它能力最高的那位教师**：收益随能力不降，所以总收益是“每门课在已选教师（加上什么都不做的默认情况）里取最好的收益”再求和。把默认情况当成一位耗时 0 的教师，教师 $p$ 对课 $j$ 能给的收益记为 $\text{val}_p[j]$。
   - **状态**：$f[t][S]$ 是耗时不超过 $t$、只算 $S$ 里这些课时的最大收益。初值是默认收益 $\sum_{j \in S} v_{j,0}$。
   - **加入一位教师，像 0/1 背包一样 $t$ 倒序**：把 $S$ 拆成仍由旧教师负责的 $A$ 和改由新教师负责的 $S \setminus A$，

     $$G[S] = \max_{A \subseteq S} \Big( f[t][A] + \sum_{j \in S \setminus A} \text{val}[j] \Big), \qquad f[t + t_p][S] \leftarrow \max\big(f[t + t_p][S],\ G[S]\big).$$

   - **枚举子集会超时**：每次 $3^{14} \approx 4.8 \times 10^6$，乘上 $m T = 2500$ 次，约 $1.2 \times 10^{10}$。
   - **新部分的收益按元素可加，就是 1.3 的 max 版 SOS**：$G[S] = W_S + \max_{A \subseteq S} (f[t][A] - W_A)$，$W$ 是 $\text{val}$ 的子集和。代码里直接用传播写法：逐位决定这门课交不交给新教师，交出去就加上 $\text{val}[j]$。做完第 $0..j$ 位时，$G[S]$ 是“$A$ 只在第 $0..j$ 位上比 $S$ 少”的那些拆法里的最优，和 1.3 的证明一样。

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

3. **复杂度和坑**
   - **复杂度**：$O(m T n 2^n)$，约 $5.7 \times 10^8$ 次简单比较。
   - **$t$ 必须倒序**：和 0/1 背包一样，保证每位教师只被加入一次。
   - **能这样做的前提是收益可加**：如果新教师负责一组课的收益不是各门课之和（比如带整体奖励），就回到 1.3 第 3 点的一般情形，只能 $3^n$。

### 2.6 把“不合法”传给所有子集：布尔版 SOS，杭电多校奸商

**“选的集合和某个 $g$ 不相交就不合法”等价于“选的集合是 $g$ 的补集的子集”：在补集上打标记，再用 SOS 把标记传给所有子集。**

[杭电多校第 1 场 奸商](https://acm.hdu.edu.cn/contest/problem?cid=1172&pid=1003)

1. **题面**：长为 $n$ 的字符串，只含 a 到 q 共 17 个字母。一个子串若存在一对关于中心对称、字符相同的位置，就叫优秀。可以花 $w_c$ 让字母 $c$ 被“错看”成 $c$ 到 q 之间的任意字母（每次检查可以分别选）。要让所有长度不小于 len 的子串都能被看成优秀，求最小花费。
2. **思路**
   - **只用检查一个长度**：奇数长度的子串中心和自己对称，一定优秀；长度为偶数 $L$ 的都优秀时，更长的偶数长度子串包含一个长 $L$ 的、关于同一中心对称的子串，也优秀。所以 len 是奇数就加 1，只检查这一个长度。
   - **一个子串能被修好，当且仅当错看集合碰到某个 $g$**：子串里每一对对称位置字符不同，只有较小的字母被错看才能变成较大的那个。把每一对较小的字母收进掩码 $g$，错看集合 $S$ 和 $g$ 有交，这个子串就能修好。
   - **不合法的集合是 $g$ 补集的所有子集**：$S \cap g = \varnothing$ 当且仅当 $S \subseteq \overline{g}$。在 $\overline{g}$ 上打标记，SOS 向子集传播布尔或，之后没被标记的集合都合法。
   - **在合法集合里取最便宜的**：集合的花费用最低位递推，$\text{cost}[S] = \text{cost}[S \setminus \text{lowbit}] + w_{\text{lowbit}}$。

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

3. **复杂度和坑**
   - **复杂度**：枚举子串 $O(n \cdot \text{len})$，SOS $O(17 \cdot 2^{17}) \approx 2.2 \times 10^6$。
   - **标记往子集传，不是往超集传**：一个集合不合法，它的子集碰到 $g$ 的机会更少，也不合法。

### 2.7 钦定相等再容斥：集合划分 DP，ABC 236 Ex

**“两两不同”难数，钦定若干对相等、其余不管就好数；钦定的边把下标连成连通块，容斥的系数只和块的大小有关，于是变成对集合划分求和。**

[ABC 236 Ex Distinct Multiples](https://atcoder.jp/contests/abc236/tasks/abc236_h)

1. **题面**：给 $N$ 和 $M$，以及 $D_1, \dots, D_N$（$N \le 16$，$M \le 10^{18}$）。数有多少个序列 $A$ 满足 $1 \le A_i \le M$、$D_i \mid A_i$、各项两两不同，模 998244353。
2. **思路**
   - **不要求两两不同时**：答案是 $\prod_i \lfloor M / D_i \rfloor$。
   - **对“相等”的边容斥**：在 $N$ 个下标之间，任选一个边集 $E$，钦定 $E$ 里每条边的两端相等，带符号 $(-1)^{|E|}$ 求和（C0 2.5 的容斥）。钦定以后每个连通块 $C$ 里的数全相等，且要被块里所有 $D$ 整除，方案数是 $\lfloor M / \operatorname{lcm}(D_C) \rfloor$。
   - **同一个划分的所有边集合并算**：一块 $C$ 上所有连通图的 $(-1)^{|E|}$ 之和是 $(-1)^{|C|-1} (|C| - 1)!$。核对 $|C| = 3$：3 条路径各 $+1$，三角形 $-1$，和是 2，等于 $2!$。所以

     $$\text{ans} = \sum_{\text{划分}} \prod_{C} g(C), \qquad g(C) = \Big\lfloor \frac{M}{\operatorname{lcm}(D_C)} \Big\rfloor (-1)^{|C|-1} (|C| - 1)!.$$

   - **对集合划分求和，固定最低位**：$\text{dp}[S] = \sum_{T \subseteq S,\ \text{lowbit}(S) \in T} g(T) \, \text{dp}[S \setminus T]$。规定 $T$ 必须含 $S$ 的最低位，每个划分只数一次。枚举子集 $O(3^N)$，$3^{16} \approx 4.3 \times 10^7$。
   - **$N$ 再大一些**：这个和是集合幂级数的 exp，可以用子集卷积做到 $O(N^2 2^N)$，$N \le 16$ 用不上。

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

3. **复杂度和坑**
   - **复杂度**：$O(3^N)$。
   - **lcm 会超过 $10^{18}$**：超过 $M$ 时向下取整已经是 0，截成 $M + 1$ 就行；求乘积用 `__int128`。
   - **符号看块的大小**：$|C|$ 为偶数时系数是负的。

## 3. 计算上的坑

1. **模数**
   - **或、与变换只有加减**：任何模数都能用，不取模时直接用 `long long`，注意 $2^n$ 乘最大值不溢出。
   - **异或的逆变换要除以 $2^n$**：模数是奇数就乘 2 的逆元；模数可能是偶数时，在模 $p \cdot 2^n$ 下算，最后整除（2.2）。
   - **真实值比模数小时**：取模算出来就是真值，计数和最值题可以直接套模 998244353 的板子（2.1）。
2. **循环顺序**
   - **SOS 的位放在外层**：放在内层会重复计数（1.3）。
   - **DP 里一次转移只用一次**：像 2.5 那样另开一个数组做 SOS，或者按 0/1 背包的方向枚举。
3. **复杂度的分界**
   - **$n \le 15$ 左右**：枚举子集 $O(3^n)$ 最好写。
   - **$n$ 到 20**：只能 $O(n 2^n)$ 或 $O(n^2 2^n)$；子集卷积在 $n = 20$ 时还要注意内存（1.4）。
4. **下标从 0 还是从 1**
   - **集合用 0-index 的位**：题目里元素从 1 编号时，进掩码前先减 1。

## 练习

每题后面写的是用到哪一节。

**必做**

1. [洛谷 P4717 快速莫比乌斯 / 沃尔什变换](https://www.luogu.com.cn/problem/P4717)：1.2，模板。
2. [洛谷 P6097 子集卷积](https://www.luogu.com.cn/problem/P6097)：1.4，模板。
3. [CF 662C Binary Table](https://codeforces.com/problemset/problem/662/C)：2.1。
4. [CF 453D Little Pony and Elements of Harmony](https://codeforces.com/problemset/problem/453/D)：2.2。
5. [CF 1464E No Game No Life](https://codeforces.com/problemset/problem/1464/E)：2.3。
6. [牛客挑战赛 36 G Nim 游戏](https://ac.nowcoder.com/acm/contest/3782/G)：2.4。
7. [QOJ 14554 教师](https://qoj.ac/contest/2534/problem/14554)：2.5。
8. [ABC 236 Ex Distinct Multiples](https://atcoder.jp/contests/abc236/tasks/abc236_h)：2.7。

**选做**

9. [CF 165E Compatible Numbers](https://codeforces.com/problemset/problem/165/E)：1.3，找和自己与为 0 的数，就是在补集的子集里找。
10. [杭电多校第 1 场 奸商](https://acm.hdu.edu.cn/contest/problem?cid=1172&pid=1003)：2.6。
11. [杭电多校第 1 场 树上 LCM](https://acm.hdu.edu.cn/contest/problem?cid=1172&pid=1007)：1.3，lcm 按质因子压成掩码，树上合并时用超集和配对。
12. [杭电多校 8-cat 的 max](https://acm.hdu.edu.cn/contest/problem?cid=1177&pid=1008)：1.1 和 1.3 第 3 点，max-plus 的一般情形，枚举子集 $O(k \cdot 3^m)$。

## 和其他文章的连接

- 1.2 的流程和 [G1](/zh/algo/g1-convolution-ntt/) 的 NTT 一样，只是求值的点从单位根换成了每一位上的 $\pm 1$。
- 异或卷积按位拆开就是 [X1](/zh/algo/x1-xor-patterns/) 里的按位拆；异或作为 GF(2) 上的加法，另一条路是 [L3](/zh/algo/l3-xor-basis/) 的线性基。
- 2.3 的 SG 定理和 2.7 的容斥都是先建模再套卷积，建模的方法见 [G2](/zh/algo/g2-ogf-modeling/) 和 [C0](/zh/algo/c0-contest-math-overview/) 2.5。
