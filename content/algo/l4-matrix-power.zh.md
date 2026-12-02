---
title: "L4：矩阵快速幂"
date: 2026-12-02
slug: "l4-matrix-power"
categories: [Matrix]
tags: [math, matrix, fast-power, linear-recurrence, semiring, segment-tree, kitamasa]
description: "状态向量每一步都乘同一个矩阵，走 n 步就是乘 M^n，快速幂 O(k³ log n)。四件事：线性递推怎么写成矩阵（齐次、带常数、带多项式、几个数列互相依赖）；把加乘换成 (OR, AND)、(min, +)、(max, +)，快速幂照样成立；区间加变成右乘同一个矩阵，矩阵当线段树的懒标记；阶数 k 大时用 Kitamasa 降到 O(k² log n)。例题：CF 1117D、牛客 17890 方格填色、洛谷 P2886、CF 719E、洛谷 P6327。"
weight: 17
math: true
toc: true
---
一个状态向量每走一步都乘同一个矩阵 $M$，走 $n$ 步就是乘 $M^n$。矩阵乘法满足结合律，$M^n$ 可以用快速幂算，$O(k^3 \log n)$，$k$ 是状态个数。$n$ 到 $10^{18}$ 也只要 60 次左右的矩阵乘法。

- **建模**：选好状态向量，让下一步的每个分量都是这一步的线性组合，系数不随步数变。
- **换运算**：快速幂只用到结合律。把“加、乘”换成“或、与”“取 min、加”，就能算可达性、恰好走 $n$ 步的最短路。
- **进数据结构**：区间加如果等价于“每个位置的向量右乘同一个矩阵”，矩阵就能当线段树的懒标记。

矩阵为什么就是线性映射、乘法为什么是复合，见 [L1](/zh/algo/l1-linear-algebra/) 第 5 节。

## 1. 工具：怎么建、怎么算

### 1.1 矩阵乘法和快速幂

**$C = AB$ 的元素是 $c_{ij} = \sum_k a_{ik} b_{kj}$。乘法满足结合律，所以 $M^n$ 能像整数快速幂一样，按 $n$ 的二进制位平方、相乘。**

1. **复杂度**
   - **一次乘法 $O(k^3)$**：$k \times k$ 的矩阵，三重循环。
   - **快速幂 $O(k^3 \log n)$**：$\log n$ 次平方，再加最多 $\log n$ 次相乘。
   - **只要 $M^n v$ 时省一半**：不算 $M^n$ 本身，把向量直接乘上用到的 $M^{2^t}$。平方还是 $O(k^3)$，但省掉了结果矩阵和 $M^{2^t}$ 相乘那一次。
   - **多组询问、$n$ 各不相同**：先存好 $M^{2^t}$，每次询问只做向量乘法，$O(k^2 \log n)$。
2. **写法上的两点**
   - **循环顺序写成 $i$、$k$、$j$**：最内层按行连续访问 $B$ 和 $C$，比 $i$、$j$、$k$ 快。
   - **$a_{ik} = 0$ 时跳过**：转移矩阵大多很稀疏。
3. **模板**：下面的例题都接在这段后面。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long
   const int P = 1000000007;
   using Mat = vector<vector<int>>;
   Mat mul(const Mat &A, const Mat &B) {
       int n = A.size();
       Mat C(n, vector<int>(n));
       for (int i = 0; i < n; i++)
           for (int k = 0; k < n; k++) {
               if (A[i][k] == 0) continue;
               for (int j = 0; j < n; j++) C[i][j] = (C[i][j] + A[i][k] * B[k][j]) % P;
           }
       return C;
   }
   Mat mpow(Mat A, int e) {
       int n = A.size();
       Mat R(n, vector<int>(n));
       for (int i = 0; i < n; i++) R[i][i] = 1;
       while (e) {
           if (e & 1) R = mul(R, A);
           A = mul(A, A);
           e >>= 1;
       }
       return R;
   }
   vector<int> mulVec(const Mat &A, const vector<int> &x) {
       int n = A.size();
       vector<int> y(n);
       for (int i = 0; i < n; i++)
           for (int j = 0; j < n; j++) y[i] = (y[i] + A[i][j] * x[j]) % P;
       return y;
   }
   vector<int> mpowVec(Mat A, int e, vector<int> x) {
       while (e) {
           if (e & 1) x = mulVec(A, x);
           A = mul(A, A);
           e >>= 1;
       }
       return x;
   }
   ```

   - **`mpowVec` 不管乘的顺序**：用到的都是 $M$ 的幂，彼此可交换，先乘哪个都一样。

### 1.2 线性递推怎么写成矩阵

**把“算下一项要用到的量”全部放进状态向量，让新向量的每个分量都是旧向量的线性组合，系数就是矩阵的一行。系数必须是常数，不能随 $n$ 变。**

1. **$k$ 阶齐次递推**：$f(n) = a_1 f(n-1) + \cdots + a_k f(n-k)$。状态存最近 $k$ 项，第一行是递推系数，下面每行把上一项往下挪一格：

   $$\begin{pmatrix} f(n) \\ f(n-1) \\ \vdots \\ f(n-k+1) \end{pmatrix} = \begin{pmatrix} a_1 & a_2 & \cdots & a_{k-1} & a_k \\ 1 & 0 & \cdots & 0 & 0 \\ \vdots & & \ddots & & \vdots \\ 0 & 0 & \cdots & 1 & 0 \end{pmatrix} \begin{pmatrix} f(n-1) \\ f(n-2) \\ \vdots \\ f(n-k) \end{pmatrix}.$$

   - **核对斐波那契**：$M = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$，$M^k = \begin{pmatrix} F_{k+1} & F_k \\ F_k & F_{k-1} \end{pmatrix}$。$M^2 = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$，$M^3 = \begin{pmatrix} 3 & 2 \\ 2 & 1 \end{pmatrix}$。
2. **带常数项**：$f(n) = a_1 f(n-1) + a_2 f(n-2) + C$。状态里放一个恒为 1 的分量，常数 $C$ 写在它那一列：

   $$\begin{pmatrix} f(n) \\ f(n-1) \\ 1 \end{pmatrix} = \begin{pmatrix} a_1 & a_2 & C \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} f(n-1) \\ f(n-2) \\ 1 \end{pmatrix}.$$

3. **带 $n$ 的多项式**：$f(n) = a_1 f(n-1) + a_2 f(n-2) + c_2 n^2 + c_1 n + c_0$。状态里放 $n^2$、$n$、$1$，下一步的 $(n+1)^2 = n^2 + 2n + 1$ 和 $n + 1$ 都是它们的线性组合：

   $$\begin{pmatrix} f(n) \\ f(n-1) \\ (n+1)^2 \\ n+1 \\ 1 \end{pmatrix} = \begin{pmatrix} a_1 & a_2 & c_2 & c_1 & c_0 \\ 1 & 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 2 & 1 \\ 0 & 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} f(n-1) \\ f(n-2) \\ n^2 \\ n \\ 1 \end{pmatrix}.$$

   - **$n^d$ 要放 $d + 1$ 个分量**：$(n+1)^d$ 按二项式定理展开，用到 $n^0$ 到 $n^d$。
4. **几个数列互相依赖**：$f(n) = a_{11} f(n-1) + a_{12} g(n-1)$，$g(n) = a_{21} f(n-1) + a_{22} g(n-1)$。两个都放进状态，矩阵就是系数本身。
5. **要前缀和**：$S(n) = S(n-1) + f(n)$，把 $S$ 也放进状态，它那一行是 $S$ 的系数 1 加上 $f(n)$ 那一行的系数。
6. **图上走 $n$ 步**：邻接矩阵 $G$ 的 $n$ 次幂，$(G^n)_{ij}$ 是从 $i$ 恰好走 $n$ 步到 $j$ 的路径数。状压 DP 也是这样：状态是点，合法转移是边（2.2）。

### 1.3 换一对运算：计数、可达、最短、最长

**快速幂只用到乘法的结合律，而结合律只要求“加”和“乘”满足交换律、结合律，且“乘”对“加”有分配律（数学上叫半环）。换一对运算，同样的快速幂就算出别的东西。**

1. **四种常用的**
   - **计数 $(+, \times)$**：路径数、方案数，就是 1.1 的模板。
   - **可达 $(\mathrm{OR}, \mathrm{AND})$**：$(G^n)_{ij} = 1$ 表示能恰好走 $n$ 步从 $i$ 到 $j$。一行存成一个 64 位整数或 `bitset`，一次乘法 $O(k^3 / 64)$。
   - **最短 $(\min, +)$**：$(G^n)_{ij}$ 是恰好走 $n$ 条边的最短路。“零元”是 $\infty$，“单位元”是对角线 0、其余 $\infty$。
   - **最长 $(\max, +)$**：恰好走 $n$ 条边的最大收益，零元换成 $-\infty$。
2. **至多 $n$ 步**
   - **可达**：$(I \lor G)^n = I \lor G \lor \cdots \lor G^n$，因为 OR 重复算不改变结果。
   - **最短路**：每个点加一条权为 0 的自环，恰好 $n$ 步就包含了不到 $n$ 步。
3. **$(\min, +)$ 的模板**：接在 1.1 后面，2.3 用。

   ```cpp
   const int INF = 1e18;
   Mat mulMin(const Mat &A, const Mat &B) {
       int n = A.size();
       Mat C(n, vector<int>(n, INF));
       for (int i = 0; i < n; i++)
           for (int k = 0; k < n; k++) {
               if (A[i][k] >= INF) continue;
               for (int j = 0; j < n; j++) C[i][j] = min(C[i][j], A[i][k] + B[k][j]);
           }
       return C;
   }
   Mat powMin(Mat A, int e) {
       int n = A.size();
       Mat R(n, vector<int>(n, INF));
       for (int i = 0; i < n; i++) R[i][i] = 0;
       while (e) {
           if (e & 1) R = mulMin(R, A);
           A = mulMin(A, A);
           e >>= 1;
       }
       return R;
   }
   ```

   - **`INF` 取 $10^{18}$**：两个 `INF` 相加是 $2 \times 10^{18}$，还没超过 `long long` 的上界 $9.2 \times 10^{18}$。
   - **核对**：两点之间一条权 5 的边，恰好走 2 步的最短路是去了再回来，$G^2$ 的对角线是 10，非对角线是 $\infty$。

### 1.4 矩阵放进线段树

**区间修改如果等价于“区间里每个位置的向量都右乘同一个矩阵 $T$”，那么区间和也右乘 $T$：$\sum_i v_i T = \left(\sum_i v_i\right) T$。矩阵就能当懒标记，标记合并是矩阵相乘。**

1. **为什么能这样做**
   - **节点存向量和**：右乘对加法有分配律，整个区间的和直接乘 $T$，不用下到叶子。
   - **懒标记存矩阵**：先打了 $T_1$ 又打 $T_2$，合起来是 $T_1 T_2$，顺序不能反。
2. **典型的两种**
   - **区间加、求斐波那契和**：位置上存 $(F(a), F(a-1))$，加 $x$ 就是右乘 $M^x$（2.4）。
   - **区间加、求正弦和**：位置上存 $(\cos a, \sin a)$，加 $v$ 就是右乘一个旋转矩阵（2.5）。
3. **复杂度**：每次修改、询问 $O(k^3 \log n)$，$k$ 是向量长度，一般是 2 或 3。
4. **更一般的形式：动态 DP**。DP 的转移写成 $(\max, +)$ 矩阵，修改一个位置只改一个矩阵，线段树维护矩阵的区间积（[洛谷 P4719](https://www.luogu.com.cn/problem/P4719)）。

### 1.5 Kitamasa：阶数大时 O(k² log n)

**$k$ 阶递推的第 $n$ 项，是前 $k$ 项的线性组合，系数就是 $x^n \bmod P(x)$ 的系数，$P(x) = x^k - c_1 x^{k-1} - \cdots - c_k$。多项式快速幂加取模，每次乘法 $O(k^2)$。**

1. **为什么**
   - **把 $x^i$ 看成 $a_i$**：$x^k \equiv c_1 x^{k-1} + \cdots + c_k \pmod{P}$，这正是递推式 $a_k = c_1 a_{k-1} + \cdots + c_k a_0$。乘上 $x^{i-k}$，对所有 $i \ge k$ 都成立，所以模 $P$ 不改变 $x^i$ 对应的值。
   - **结果**：$x^n \bmod P = \sum_{i<k} r_i x^i$，于是 $a_n = \sum_{i<k} r_i a_i$。
2. **复杂度**：$O(k^2 \log n)$，比矩阵快速幂少一个 $k$。$k$ 到几千时用它。多项式乘法和取模换成 NTT 可以到 $O(k \log k \log n)$（[洛谷 P4723](https://www.luogu.com.cn/problem/P4723)）。
3. **模板**：接在 1.1 后面，用它的 `P`。`c[t]` 是 $c_{t+1}$，`init` 是 $a_0$ 到 $a_{k-1}$。

   ```cpp
   int kitamasa(const vector<int> &init, const vector<int> &c, int n) {
       int k = c.size();
       auto mulMod = [&](const vector<int> &A, const vector<int> &B) {
           vector<int> r(2 * k - 1);
           for (int i = 0; i < k; i++)
               for (int j = 0; j < k; j++) r[i + j] = (r[i + j] + A[i] * B[j]) % P;
           for (int i = 2 * k - 2; i >= k; i--)
               for (int t = 0; t < k; t++) r[i - 1 - t] = (r[i - 1 - t] + r[i] * c[t]) % P;
           r.resize(k);
           return r;
       };
       vector<int> res(k), base(k);
       res[0] = 1;
       if (k == 1) base[0] = c[0];
       else base[1] = 1;
       while (n) {
           if (n & 1) res = mulMod(res, base);
           base = mulMod(base, base);
           n >>= 1;
       }
       int ans = 0;
       for (int i = 0; i < k; i++) ans = (ans + res[i] * init[i]) % P;
       return ans;
   }
   ```

   - **从高次往低次消**：$x^i$（$i \ge k$）换成 $\sum_t c_{t+1} x^{i-1-t}$，次数从高到低处理，换下去的项还会被后面的循环继续消掉。
   - **$k = 1$ 时 $x \bmod P = c_1$**：$x$ 本身已经不比 $P$ 低次，要先取一次模。
   - **核对斐波那契**：`init = {0, 1}`、`c = {1, 1}`、$n = 10$，得 55。

## 2. 用途：几种题

### 2.1 线性递推：CF 1117D

**考法是“$n$ 到 $10^{18}$，答案满足一个阶数不大的递推”：先写出递推，再按 1.2 第 1 点写成矩阵。**

[CF 1117D Magic Gems](https://codeforces.com/problemset/problem/1117/D)

1. **题面**：每颗魔法宝石可以分解成 $m$ 颗普通宝石，两种宝石都占 1 体积。选一些魔法宝石分解，使总体积恰好是 $n$。分解的宝石数量不同、或者分解的是哪几颗不同，都算不同方案。求方案数模 $10^9 + 7$（$n \le 10^{18}$，$2 \le m \le 100$）。
   - **样例**：`4 2` 输出 `5`；`3 2` 输出 `3`。
2. **思路**
   - **递推**：看最后一颗宝石。不分解占 1 体积，分解占 $m$ 体积，所以 $f(n) = f(n-1) + f(n-m)$，$n < m$ 时只能都不分解，$f(n) = 1$。
   - **矩阵**：状态 $(f(i), f(i-1), \dots, f(i-m+1))$，第一行在第 1 列和第 $m$ 列是 1，其余行往下挪。从 $i = m - 1$（全是 1）出发乘 $n - m + 1$ 次。
     - **核对样例 1**：$m = 2$ 时就是斐波那契，$f(0..4) = 1, 1, 2, 3, 5$。

   ```cpp
   signed main() {
       int n, m;
       cin >> n >> m;
       if (n < m) {
           cout << 1 << "\n";
           return 0;
       }
       Mat A(m, vector<int>(m));
       A[0][0] = 1;
       A[0][m - 1] = 1;
       for (int i = 1; i < m; i++) A[i][i - 1] = 1;
       cout << mpowVec(A, n - m + 1, vector<int>(m, 1))[0] << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(m^3 \log n)$，$m = 100$ 时约 $6 \times 10^7$。
   - **$n < m$ 要特判**：指数 $n - m + 1$ 会是负数。

### 2.2 状压 DP 的转移是常矩阵：牛客 17890

**考法是“一列一列填，列很少、列数很多”：一列的状态压成掩码，相邻两列合不合法写成矩阵，$n$ 列就是乘 $n - 1$ 次。**

[牛客 17890 方格填色](https://ac.nowcoder.com/acm/problem/17890)

1. **题面**：$m \times n$ 的方格，每格涂黑或白。同一行左右相邻的两格不能都是白色，相邻两列不能全是黑色。求方案数模 $10^9 + 7$（$1 \le m \le 5$，$1 \le n \le 10^{18}$）。
   - **样例**：`3 1` 输出 `8`；`3 5` 输出 `1640`；`5 5` 输出 `351032`。
2. **思路**
   - **一列压成 $m$ 位掩码**：1 表示黑，0 表示白，全黑是 $2^m - 1$。
   - **两条限制都只看相邻两列**：每行至少一格黑，就是两列的掩码按位或等于全 1。不能两列都全黑，就是两个掩码不同时为全 1。
   - **转移矩阵 $A_{\text{当前}, \text{上一列}}$**：满足两条就是 1。初始向量全 1（第一列任意），乘 $n - 1$ 次后把所有分量加起来。
     - **核对样例 1**：$n = 1$ 时没有相邻的列，$2^3 = 8$。

   ```cpp
   signed main() {
       int m, n;
       cin >> m >> n;
       int S = 1 << m, ALL = S - 1;
       Mat A(S, vector<int>(S));
       for (int cur = 0; cur < S; cur++)
           for (int pre = 0; pre < S; pre++) {
               if ((cur | pre) == ALL && !(cur == ALL && pre == ALL)) A[cur][pre] = 1;
           }
       vector<int> x = mpowVec(A, n - 1, vector<int>(S, 1));
       int ans = 0;
       for (int v : x) ans = (ans + v) % P;
       cout << ans << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(2^{3m} \log n)$，$m = 5$ 时矩阵 $32 \times 32$。
   - **矩阵的行列别弄反**：这里行是当前列、列是上一列，乘的是列向量。

### 2.3 恰好走 N 条边的最短路：洛谷 P2886

**考法是“步数固定、要最小代价”：换成 $(\min, +)$，邻接矩阵的 $N$ 次幂就是恰好 $N$ 条边的最短路。**

[洛谷 P2886 [USACO07NOV] Cow Relays G](https://www.luogu.com.cn/problem/P2886)

1. **题面**：无向图有 $T$ 条边（$2 \le T \le 100$），点的编号在 $1$ 到 $1000$ 之间。求从 $S$ 到 $E$ 恰好经过 $N$ 条边的最短路（$N \le 10^6$，边权不超过 1000）。输入第一行 `N T S E`，之后每行 `w u v`。
   - **样例**：`2 6 6 4`，边 `11 4 6`、`4 4 8`、`8 4 9`、`6 6 8`、`2 6 9`、`3 8 9`，输出 `10`。
2. **思路**
   - **先离散化**：100 条边最多 200 个点，矩阵 $200 \times 200$。
   - **按 1.3 做 $(\min, +)$ 快速幂**：答案是 $G^N$ 在 $(S, E)$ 的值。
     - **核对样例**：$6 \to 8 \to 4$ 是 $6 + 4 = 10$，另一条 $6 \to 9 \to 4$ 是 $2 + 8 = 10$。

   ```cpp
   signed main() {
       int N, T, S, E;
       cin >> N >> T >> S >> E;
       vector<int> id(1001, -1);
       vector<array<int, 3>> es(T);
       int V = 0;
       for (auto &[w, u, v] : es) {
           cin >> w >> u >> v;
           if (id[u] < 0) id[u] = V++;
           if (id[v] < 0) id[v] = V++;
       }
       Mat G(V, vector<int>(V, INF));
       for (auto [w, u, v] : es) {
           G[id[u]][id[v]] = min(G[id[u]][id[v]], w);
           G[id[v]][id[u]] = min(G[id[v]][id[u]], w);
       }
       cout << powMin(G, N)[id[S]][id[E]] << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(V^3 \log N)$，$V = 200$ 时约 $1.6 \times 10^8$ 次简单运算。
   - **不离散化会超时**：$1000^3 \log N$ 太大。
   - **单位元是对角线 0**：不是全 0，也不是全 $\infty$。

### 2.4 区间加、求斐波那契和：CF 719E

**考法是“区间加，问区间里每个数的某个递推值之和”：加 $x$ 等于右乘 $M^x$，按 1.4 用矩阵当懒标记。**

[CF 719E Sasha and Array](https://codeforces.com/problemset/problem/719/E)

1. **题面**：长为 $n$ 的数组，$m$ 次操作：`1 l r x` 把区间加 $x$，`2 l r` 求 $\sum_{i=l}^{r} F(a_i) \bmod (10^9 + 7)$，$F(1) = F(2) = 1$（$n, m \le 10^5$，$a_i, x \le 10^9$）。
   - **样例**：数组 `1 1 2 1 1`，操作 `2 1 5`、`1 2 4 2`、`2 2 4`、`2 1 5`，输出 `5`、`7`、`9`。
2. **思路**
   - **每个位置存行向量 $(F(a), F(a-1))$**：$M = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ 时，$(F(a), F(a-1)) \, M = (F(a+1), F(a))$，所以加 $x$ 就是右乘 $M^x$。
   - **叶子的初值**：$(1, 0) \, M^{a-1}$，就是 $M^{a-1}$ 的第一行。
   - **节点存区间里向量的和，懒标记存 $2 \times 2$ 矩阵**：修改时先算一次 $M^x$，再在线段树上打标记。
     - **核对样例第 2 个询问**：加 2 以后 $a_2, a_3, a_4 = 3, 4, 3$，$F = 2, 3, 2$，和 7。

   ```cpp
   using M2 = array<array<int, 2>, 2>;
   const M2 I2 = {{{1, 0}, {0, 1}}}, FIB = {{{1, 1}, {1, 0}}};
   M2 mul2(const M2 &A, const M2 &B) {
       M2 C = {{{0, 0}, {0, 0}}};
       for (int i = 0; i < 2; i++)
           for (int k = 0; k < 2; k++)
               for (int j = 0; j < 2; j++) C[i][j] = (C[i][j] + A[i][k] * B[k][j]) % P;
       return C;
   }
   M2 pow2(M2 A, int e) {
       M2 R = I2;
       while (e) {
           if (e & 1) R = mul2(R, A);
           A = mul2(A, A);
           e >>= 1;
       }
       return R;
   }
   vector<array<int, 2>> sum;
   vector<M2> tag;
   void applyT(int p, const M2 &T) {
       int x = sum[p][0], y = sum[p][1];
       sum[p] = {(x * T[0][0] + y * T[1][0]) % P, (x * T[0][1] + y * T[1][1]) % P};
       tag[p] = mul2(tag[p], T);
   }
   void push(int p) {
       applyT(2 * p, tag[p]);
       applyT(2 * p + 1, tag[p]);
       tag[p] = I2;
   }
   void pull(int p) {
       sum[p] = {(sum[2 * p][0] + sum[2 * p + 1][0]) % P, (sum[2 * p][1] + sum[2 * p + 1][1]) % P};
   }
   void build(int p, int l, int r, const vector<int> &a) {
       tag[p] = I2;
       if (l == r) {
           M2 t = pow2(FIB, a[l] - 1);
           sum[p] = {t[0][0], t[0][1]};
           return;
       }
       int mid = (l + r) / 2;
       build(2 * p, l, mid, a);
       build(2 * p + 1, mid + 1, r, a);
       pull(p);
   }
   void update(int p, int l, int r, int ql, int qr, const M2 &T) {
       if (ql <= l && r <= qr) {
           applyT(p, T);
           return;
       }
       push(p);
       int mid = (l + r) / 2;
       if (ql <= mid) update(2 * p, l, mid, ql, qr, T);
       if (qr > mid) update(2 * p + 1, mid + 1, r, ql, qr, T);
       pull(p);
   }
   int query(int p, int l, int r, int ql, int qr) {
       if (ql <= l && r <= qr) return sum[p][0];
       push(p);
       int mid = (l + r) / 2, s = 0;
       if (ql <= mid) s += query(2 * p, l, mid, ql, qr);
       if (qr > mid) s += query(2 * p + 1, mid + 1, r, ql, qr);
       return s % P;
   }
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n, m;
       cin >> n >> m;
       vector<int> a(n + 1);
       for (int i = 1; i <= n; i++) cin >> a[i];
       sum.assign(4 * n, {0, 0});
       tag.assign(4 * n, I2);
       build(1, 1, n, a);
       while (m--) {
           int op, l, r;
           cin >> op >> l >> r;
           if (op == 1) {
               int x;
               cin >> x;
               update(1, 1, n, l, r, pow2(FIB, x));
           } else {
               cout << query(1, 1, n, l, r) << "\n";
           }
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：建树 $O(n \log a)$，每次修改 $O(\log x + \log n)$，询问 $O(\log n)$，都带 $2^3$ 的常数。
   - **$M^x$ 每次修改只算一次**：在线段树外面算好再传进去，不要在每个节点上重新算。
   - **标记合并按顺序右乘**：`tag = tag * T`。这题的矩阵都是 $M$ 的幂，顺序反了也对，换成别的矩阵就错了。

### 2.5 浮点版本：洛谷 P6327

**考法和 2.4 一样，只是要维护的是 $\sin$：$(\cos a, \sin a)$ 加 $v$ 等于乘一个旋转矩阵，元素换成 `double`。**

[洛谷 P6327 区间加区间 sin 和](https://www.luogu.com.cn/problem/P6327)

1. **题面**：长为 $n$ 的整数序列，$m$ 次操作：`1 l r v` 区间加 $v$，`2 l r` 求 $\sum_{i=l}^{r} \sin(a_i)$，四舍五入保留一位小数（$n, m, a_i, v \le 2 \times 10^5$）。
   - **样例**：序列 `1 3 1 5 5`，操作 `1 5 5 5`、`2 3 3`、`2 1 5`、`2 2 2`、`2 4 4`，输出 `0.8`、`0.3`、`0.1`、`-1.0`。
2. **思路**
   - **和角公式就是右乘旋转矩阵**：

     $$(\cos a, \sin a) \begin{pmatrix} \cos v & \sin v \\ -\sin v & \cos v \end{pmatrix} = (\cos(a+v), \sin(a+v)).$$

   - **其余和 2.4 相同**：节点存向量和，标记存矩阵，答案取第二个分量的和。
     - **核对样例第 1 个询问**：$a_3 = 1$，$\sin 1 \approx 0.84$，输出 0.8。

   ```cpp
   using D2 = array<array<double, 2>, 2>;
   const D2 ID = {{{1, 0}, {0, 1}}};
   D2 mulD(const D2 &A, const D2 &B) {
       D2 C = {{{0, 0}, {0, 0}}};
       for (int i = 0; i < 2; i++)
           for (int k = 0; k < 2; k++)
               for (int j = 0; j < 2; j++) C[i][j] += A[i][k] * B[k][j];
       return C;
   }
   vector<array<double, 2>> vs;
   vector<D2> tg;
   void applyD(int p, const D2 &T) {
       double x = vs[p][0], y = vs[p][1];
       vs[p] = {x * T[0][0] + y * T[1][0], x * T[0][1] + y * T[1][1]};
       tg[p] = mulD(tg[p], T);
   }
   void pushD(int p) {
       applyD(2 * p, tg[p]);
       applyD(2 * p + 1, tg[p]);
       tg[p] = ID;
   }
   void pullD(int p) {
       vs[p] = {vs[2 * p][0] + vs[2 * p + 1][0], vs[2 * p][1] + vs[2 * p + 1][1]};
   }
   void buildD(int p, int l, int r, const vector<int> &a) {
       tg[p] = ID;
       if (l == r) {
           vs[p] = {cos((double)a[l]), sin((double)a[l])};
           return;
       }
       int mid = (l + r) / 2;
       buildD(2 * p, l, mid, a);
       buildD(2 * p + 1, mid + 1, r, a);
       pullD(p);
   }
   void updateD(int p, int l, int r, int ql, int qr, const D2 &T) {
       if (ql <= l && r <= qr) {
           applyD(p, T);
           return;
       }
       pushD(p);
       int mid = (l + r) / 2;
       if (ql <= mid) updateD(2 * p, l, mid, ql, qr, T);
       if (qr > mid) updateD(2 * p + 1, mid + 1, r, ql, qr, T);
       pullD(p);
   }
   double queryD(int p, int l, int r, int ql, int qr) {
       if (ql <= l && r <= qr) return vs[p][1];
       pushD(p);
       int mid = (l + r) / 2;
       double s = 0;
       if (ql <= mid) s += queryD(2 * p, l, mid, ql, qr);
       if (qr > mid) s += queryD(2 * p + 1, mid + 1, r, ql, qr);
       return s;
   }
   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n, m;
       cin >> n;
       vector<int> a(n + 1);
       for (int i = 1; i <= n; i++) cin >> a[i];
       vs.assign(4 * n, {0, 0});
       tg.assign(4 * n, ID);
       buildD(1, 1, n, a);
       cin >> m;
       cout << fixed << setprecision(1);
       while (m--) {
           int op, l, r;
           cin >> op >> l >> r;
           if (op == 1) {
               int v;
               cin >> v;
               D2 T = {{{cos((double)v), sin((double)v)}, {-sin((double)v), cos((double)v)}}};
               updateD(1, 1, n, l, r, T);
           } else {
               cout << queryD(1, 1, n, l, r) << "\n";
           }
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：每次操作 $O(\log n)$，带 $2^3$ 的常数。
   - **不要存 $a_i$ 本身再现算 $\sin$**：那样区间加就得下到叶子。存 $(\cos, \sin)$ 才能整体右乘。
   - **误差**：旋转矩阵连乘不会放大误差，题目也保证小数点后第二位不是 4 或 5，保留一位不会进错。

## 3. 计算上的坑

1. **建模**
   - **转移系数要是常数**：系数随 $n$ 变（比如 $f(n) = n f(n-1)$）不能直接用矩阵快速幂。
   - **初始向量对齐下标**：想清楚乘完以后第一个分量是 $f$ 的第几项，指数差 1 是最常见的错。
2. **乘法**
   - **两个小于 $P$ 的数相乘再累加**：`long long` 下每加一次就取模，不会溢出。
   - **$(\min, +)$ 的单位元**：对角线 0、其余 $\infty$。
3. **规模**
   - **$k^3 \log n$ 先算一遍**：$k = 100$ 时约 $6 \times 10^7$，$k = 200$ 时约 $5 \times 10^8$。再大就要 Kitamasa，或者先压缩状态（离散化、合并等价状态）。

## 练习

每题后面写的是用到哪一节。

**必做**

1. [CF 1117D Magic Gems](https://codeforces.com/problemset/problem/1117/D)：2.1。
2. [牛客 17890 方格填色](https://ac.nowcoder.com/acm/problem/17890)：2.2。
3. [洛谷 P2886 Cow Relays G](https://www.luogu.com.cn/problem/P2886)：2.3。
4. [CF 719E Sasha and Array](https://codeforces.com/problemset/problem/719/E)：2.4。
5. [洛谷 P6327 区间加区间 sin 和](https://www.luogu.com.cn/problem/P6327)：2.5。

**选做**

6. [洛谷 P1939 矩阵加速（数列）](https://www.luogu.com.cn/problem/P1939)：$a_x = a_{x-1} + a_{x-3}$，1.2 第 1 点，多组询问。
7. [洛谷 P4159 [SCOI2009] 迷路](https://www.luogu.com.cn/problem/P4159)：边权 1 到 9，把一条边拆成一串权为 1 的边，再数恰好走 $T$ 步的路径，1.2 第 6 点。
8. [洛谷 P2151 [SDOI2009] HH 去散步](https://www.luogu.com.cn/problem/P2151)：不能沿刚走过的边立刻走回去，状态换成“边”而不是“点”。
9. [LeetCode：Number of ZigZag Arrays II](https://leetcode.cn/problems/number-of-zigzag-arrays-ii/)：值在 $[l, r]$、相邻不等、任意连续三个不单调的数组个数。上升矩阵 $U_{ij} = [i > j]$、下降矩阵 $D_{ij} = [i < j]$ 交替相乘，算 $(DU)^{t/2}$。
10. [洛谷 P4723 【模板】常系数齐次线性递推](https://www.luogu.com.cn/problem/P4723)：1.5 的 Kitamasa，$k$ 到 32000 要换成 NTT 版本。
11. [洛谷 P4719 【模板】动态 DP](https://www.luogu.com.cn/problem/P4719)：1.4 第 4 点。

## 和其他文章的连接

- [L1](/zh/algo/l1-linear-algebra/) 第 5 节：矩阵就是线性映射，乘法是复合，所以结合律天然成立，快速幂才能用。
- [C0](/zh/algo/c0-contest-math-overview/) 第 1 节：$n \le 10^{18}$ 时想到 $O(\log n)$ 的快速幂、矩阵快速幂或闭式。
- 1.5 的多项式取模和 [G1](/zh/algo/g1-convolution-ntt/) 的多项式乘法、[G3](/zh/algo/g3-egf-power-series/) 的幂级数运算是同一套工具。
- 不知道递推式、只有前若干项时，用 Berlekamp-Massey 先求出递推，再交给 1.1 或 1.5。
