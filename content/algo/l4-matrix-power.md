---
title: "L4: Matrix Fast Power"
date: 2026-12-02
slug: "l4-matrix-power"
categories: [Matrix]
tags: [math, matrix, fast-power, linear-recurrence, semiring, segment-tree, kitamasa]
description: "If a state vector is multiplied by the same matrix at every step, n steps are a multiplication by M^n, and fast power does it in O(k³ log n). Four things: writing linear recurrences as matrices (homogeneous, with a constant, with a polynomial, several mutually dependent sequences); swapping add and multiply for (OR, AND), (min, +) or (max, +), which keeps fast power valid; turning a range add into a right multiplication by one matrix, so matrices become lazy tags in a segment tree; and Kitamasa, which brings large orders k down to O(k² log n). Problems: CF 1117D, Nowcoder 17890, Luogu P2886, CF 719E, Luogu P6327."
weight: 17
math: true
toc: true
---
If a state vector is multiplied by the same matrix $M$ at every step, then $n$ steps multiply it by $M^n$. Matrix multiplication is associative, so $M^n$ comes from fast power in $O(k^3 \log n)$, where $k$ is the number of states. Even $n = 10^{18}$ takes only about 60 matrix multiplications.

- **Modelling**: choose the state vector so that every component of the next step is a linear combination of the current one, with coefficients that do not change from step to step.
- **Swapping the operations**: fast power only needs associativity. Replace "add, multiply" with "or, and" or "min, add" to get reachability or the shortest walk of exactly $n$ steps.
- **Inside data structures**: if a range update means "every position's vector is right-multiplied by the same matrix", the matrix can serve as a lazy tag in a segment tree.

Why a matrix is a linear map and multiplication is composition is in section 5 of [L1](/algo/l1-linear-algebra/).

## 1. Tools: Building and Computing

### 1.1 Matrix Multiplication and Fast Power

**The entries of $C = AB$ are $c_{ij} = \sum_k a_{ik} b_{kj}$. Multiplication is associative, so $M^n$ comes from squaring and multiplying along the binary digits of $n$, just like integer fast power.**

1. **Complexity**
   - **One multiplication is $O(k^3)$**: a triple loop over $k \times k$ matrices.
   - **Fast power is $O(k^3 \log n)$**: $\log n$ squarings plus at most $\log n$ multiplications.
   - **Half the work when only $M^n v$ is needed**: skip $M^n$ itself and multiply the vector directly by the $M^{2^t}$ you use. Squaring is still $O(k^3)$, but the product of the result matrix with $M^{2^t}$ is gone.
   - **Many queries with different $n$**: store $M^{2^t}$ once; each query then does only vector products, $O(k^2 \log n)$.
2. **Two implementation points**
   - **Order the loops $i$, $k$, $j$**: the innermost loop then walks rows of $B$ and $C$ contiguously, faster than $i$, $j$, $k$.
   - **Skip $a_{ik} = 0$**: transition matrices are usually sparse.
3. **Template**: every problem below is appended to this block.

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

   - **`mpowVec` does not care about order**: every factor is a power of $M$, so they commute.

### 1.2 Writing Linear Recurrences as Matrices

**Put everything needed for the next term into the state vector, so each new component is a linear combination of the old ones; the coefficients form one row of the matrix. They must be constants, not depending on $n$.**

1. **A homogeneous recurrence of order $k$**: $f(n) = a_1 f(n-1) + \cdots + a_k f(n-k)$. Keep the last $k$ terms; the first row holds the coefficients and every other row shifts a term down:

   $$\begin{pmatrix} f(n) \\ f(n-1) \\ \vdots \\ f(n-k+1) \end{pmatrix} = \begin{pmatrix} a_1 & a_2 & \cdots & a_{k-1} & a_k \\ 1 & 0 & \cdots & 0 & 0 \\ \vdots & & \ddots & & \vdots \\ 0 & 0 & \cdots & 1 & 0 \end{pmatrix} \begin{pmatrix} f(n-1) \\ f(n-2) \\ \vdots \\ f(n-k) \end{pmatrix}.$$

   - **Check with Fibonacci**: $M = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$ and $M^k = \begin{pmatrix} F_{k+1} & F_k \\ F_k & F_{k-1} \end{pmatrix}$; $M^2 = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$, $M^3 = \begin{pmatrix} 3 & 2 \\ 2 & 1 \end{pmatrix}$.
2. **With a constant term**: $f(n) = a_1 f(n-1) + a_2 f(n-2) + C$. Add a component that is always 1, and write $C$ in its column:

   $$\begin{pmatrix} f(n) \\ f(n-1) \\ 1 \end{pmatrix} = \begin{pmatrix} a_1 & a_2 & C \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} f(n-1) \\ f(n-2) \\ 1 \end{pmatrix}.$$

3. **With a polynomial in $n$**: $f(n) = a_1 f(n-1) + a_2 f(n-2) + c_2 n^2 + c_1 n + c_0$. Add $n^2$, $n$ and $1$ to the state; the next $(n+1)^2 = n^2 + 2n + 1$ and $n + 1$ are linear combinations of them:

   $$\begin{pmatrix} f(n) \\ f(n-1) \\ (n+1)^2 \\ n+1 \\ 1 \end{pmatrix} = \begin{pmatrix} a_1 & a_2 & c_2 & c_1 & c_0 \\ 1 & 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 2 & 1 \\ 0 & 0 & 0 & 1 & 1 \\ 0 & 0 & 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} f(n-1) \\ f(n-2) \\ n^2 \\ n \\ 1 \end{pmatrix}.$$

   - **$n^d$ needs $d + 1$ components**: expanding $(n+1)^d$ with the binomial theorem uses $n^0$ through $n^d$.
4. **Several mutually dependent sequences**: $f(n) = a_{11} f(n-1) + a_{12} g(n-1)$ and $g(n) = a_{21} f(n-1) + a_{22} g(n-1)$. Put both in the state; the matrix is the coefficients themselves.
5. **Prefix sums**: for $S(n) = S(n-1) + f(n)$, add $S$ to the state; its row is a 1 for $S$ plus the row for $f(n)$.
6. **Walking $n$ steps on a graph**: with adjacency matrix $G$, $(G^n)_{ij}$ counts walks of exactly $n$ steps from $i$ to $j$. Bitmask DP works the same way: the states are vertices and the allowed transitions are edges (2.2).

### 1.3 Another Pair of Operations: Counting, Reachability, Shortest, Longest

**Fast power only uses associativity of the product, and that only needs "add" and "multiply" to be associative and commutative where required, with "multiply" distributing over "add" (a semiring). Swap in another pair and the same fast power computes something else.**

1. **Four common ones**
   - **Counting $(+, \times)$**: walks and arrangements; the template of 1.1.
   - **Reachability $(\mathrm{OR}, \mathrm{AND})$**: $(G^n)_{ij} = 1$ means $j$ is reachable from $i$ in exactly $n$ steps. Store each row as a 64-bit word or a `bitset`, $O(k^3 / 64)$ per product.
   - **Shortest $(\min, +)$**: $(G^n)_{ij}$ is the shortest walk with exactly $n$ edges. The "zero" is $\infty$ and the "identity" has 0 on the diagonal and $\infty$ elsewhere.
   - **Longest $(\max, +)$**: the largest gain over exactly $n$ edges, with $-\infty$ as zero.
2. **At most $n$ steps**
   - **Reachability**: $(I \lor G)^n = I \lor G \lor \cdots \lor G^n$, because OR-ing something twice changes nothing.
   - **Shortest paths**: add a zero-weight self-loop at every vertex, and "exactly $n$ steps" then covers fewer steps too.
3. **The $(\min, +)$ template**: appended to 1.1; used in 2.3.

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

   - **`INF` is $10^{18}$**: two of them add to $2 \times 10^{18}$, still below the `long long` limit of $9.2 \times 10^{18}$.
   - **Check**: with one edge of weight 5 between two vertices, the shortest walk of exactly 2 steps goes there and back, so $G^2$ has 10 on the diagonal and $\infty$ off it.

### 1.4 Matrices Inside a Segment Tree

**If a range update means "every position in the range has its vector right-multiplied by the same matrix $T$", then the range sum is also right-multiplied by $T$: $\sum_i v_i T = \left(\sum_i v_i\right) T$. The matrix becomes a lazy tag, and combining tags is matrix multiplication.**

1. **Why this works**
   - **Nodes store vector sums**: right multiplication distributes over addition, so a whole range's sum is multiplied by $T$ without visiting the leaves.
   - **Lazy tags store matrices**: applying $T_1$ and then $T_2$ combines into $T_1 T_2$, and the order cannot be swapped.
2. **Two typical forms**
   - **Range add, sum of Fibonacci values**: store $(F(a), F(a-1))$ at each position; adding $x$ is right multiplication by $M^x$ (2.4).
   - **Range add, sum of sines**: store $(\cos a, \sin a)$; adding $v$ is right multiplication by a rotation matrix (2.5).
3. **Complexity**: $O(k^3 \log n)$ per update or query, where $k$ is the vector length, usually 2 or 3.
4. **The general form: dynamic DP**. Write DP transitions as $(\max, +)$ matrices; changing one position changes one matrix, and a segment tree maintains range products ([Luogu P4719](https://www.luogu.com.cn/problem/P4719)).

### 1.5 Kitamasa: O(k² log n) for Large Orders

**The $n$-th term of an order-$k$ recurrence is a linear combination of the first $k$ terms, and the coefficients are those of $x^n \bmod P(x)$ with $P(x) = x^k - c_1 x^{k-1} - \cdots - c_k$. Polynomial fast power with reduction costs $O(k^2)$ per multiplication.**

1. **Why**
   - **Read $x^i$ as $a_i$**: $x^k \equiv c_1 x^{k-1} + \cdots + c_k \pmod{P}$ is exactly the recurrence $a_k = c_1 a_{k-1} + \cdots + c_k a_0$. Multiplying by $x^{i-k}$ makes it hold for every $i \ge k$, so reducing modulo $P$ never changes the value $x^i$ stands for.
   - **Result**: if $x^n \bmod P = \sum_{i<k} r_i x^i$, then $a_n = \sum_{i<k} r_i a_i$.
2. **Complexity**: $O(k^2 \log n)$, one factor of $k$ less than matrix power. Use it when $k$ reaches the thousands. With NTT for the multiplication and reduction it becomes $O(k \log k \log n)$ ([Luogu P4723](https://www.luogu.com.cn/problem/P4723)).
3. **Template**: appended to 1.1, using its `P`. `c[t]` is $c_{t+1}$, and `init` holds $a_0$ to $a_{k-1}$.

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

   - **Reduce from high degree to low**: replace $x^i$ ($i \ge k$) by $\sum_t c_{t+1} x^{i-1-t}$, going from high degrees down, so terms pushed down are reduced again later in the loop.
   - **For $k = 1$, $x \bmod P = c_1$**: $x$ itself is not of lower degree than $P$, so reduce it once first.
   - **Check with Fibonacci**: `init = {0, 1}`, `c = {1, 1}` and $n = 10$ give 55.

## 2. Uses: Problem Types

### 2.1 A Linear Recurrence: CF 1117D

**The pattern is "$n$ up to $10^{18}$, and the answer satisfies a recurrence of small order": write the recurrence, then the matrix of 1.2 point 1.**

[CF 1117D Magic Gems](https://codeforces.com/problemset/problem/1117/D)

1. **Statement**: a magic gem can be split into $m$ normal gems, and both kinds take 1 unit of space. Choose some magic gems to split so the total space is exactly $n$. Configurations differ if the number of split gems or the set of split gems differs. Count them modulo $10^9 + 7$ ($n \le 10^{18}$, $2 \le m \le 100$).
   - **Samples**: `4 2` gives `5`; `3 2` gives `3`.
2. **Idea**
   - **Recurrence**: look at the last gem. Unsplit it takes 1 unit, split it takes $m$, so $f(n) = f(n-1) + f(n-m)$; for $n < m$ nothing can be split and $f(n) = 1$.
   - **Matrix**: state $(f(i), f(i-1), \dots, f(i-m+1))$; the first row has 1 in columns 1 and $m$, and the other rows shift down. Start from $i = m - 1$ (all ones) and multiply $n - m + 1$ times.
     - **Check sample 1**: for $m = 2$ this is Fibonacci, $f(0..4) = 1, 1, 2, 3, 5$.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(m^3 \log n)$, about $6 \times 10^7$ for $m = 100$.
   - **Special-case $n < m$**: the exponent $n - m + 1$ would be negative.

### 2.2 A Bitmask DP with a Constant Transition: Nowcoder 17890

**The pattern is "fill column by column, few rows, very many columns": compress a column into a mask, write whether two adjacent columns fit as a matrix, and $n$ columns are $n - 1$ multiplications.**

[Nowcoder 17890 Grid coloring](https://ac.nowcoder.com/acm/problem/17890)

1. **Statement**: an $m \times n$ grid, each cell black or white. Two horizontally adjacent cells cannot both be white, and two adjacent columns cannot both be entirely black. Count colorings modulo $10^9 + 7$ ($1 \le m \le 5$, $1 \le n \le 10^{18}$).
   - **Samples**: `3 1` gives `8`; `3 5` gives `1640`; `5 5` gives `351032`.
2. **Idea**
   - **A column is an $m$-bit mask**: 1 is black and 0 is white, all black is $2^m - 1$.
   - **Both constraints involve only adjacent columns**: every row having a black cell means the OR of the two masks is all ones. Not both all black means the two masks are not both $2^m - 1$.
   - **Transition matrix $A_{\text{current}, \text{previous}}$**: 1 when both hold. Start from the all-ones vector (any first column), multiply $n - 1$ times and add up the components.
     - **Check sample 1**: with $n = 1$ there are no adjacent columns, $2^3 = 8$.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(2^{3m} \log n)$; for $m = 5$ the matrix is $32 \times 32$.
   - **Do not swap rows and columns**: here rows are the current column and columns the previous one, acting on a column vector.

### 2.3 Shortest Walk with Exactly N Edges: Luogu P2886

**The pattern is "a fixed number of steps, minimum cost": switch to $(\min, +)$, and the $N$-th power of the adjacency matrix is the shortest walk with exactly $N$ edges.**

[Luogu P2886 [USACO07NOV] Cow Relays G](https://www.luogu.com.cn/problem/P2886)

1. **Statement**: an undirected graph with $T$ edges ($2 \le T \le 100$) and vertex labels between $1$ and $1000$. Find the shortest walk from $S$ to $E$ using exactly $N$ edges ($N \le 10^6$, weights at most 1000). The first line is `N T S E`, then `w u v` per edge.
   - **Sample**: `2 6 6 4` with edges `11 4 6`, `4 4 8`, `8 4 9`, `6 6 8`, `2 6 9`, `3 8 9`; output `10`.
2. **Idea**
   - **Compress the labels first**: 100 edges touch at most 200 vertices, so the matrix is $200 \times 200$.
   - **Run $(\min, +)$ fast power as in 1.3**: the answer is entry $(S, E)$ of $G^N$.
     - **Check the sample**: $6 \to 8 \to 4$ costs $6 + 4 = 10$, and $6 \to 9 \to 4$ costs $2 + 8 = 10$.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(V^3 \log N)$, about $1.6 \times 10^8$ simple operations for $V = 200$.
   - **Without compression it times out**: $1000^3 \log N$ is too much.
   - **The identity has 0 on the diagonal**: not all zeros, not all $\infty$.

### 2.4 Range Add, Sum of Fibonacci Values: CF 719E

**The pattern is "range add, query the sum of some recurrence value over a range": adding $x$ is right multiplication by $M^x$, so use matrices as lazy tags as in 1.4.**

[CF 719E Sasha and Array](https://codeforces.com/problemset/problem/719/E)

1. **Statement**: an array of length $n$ and $m$ operations: `1 l r x` adds $x$ on a range, and `2 l r` asks for $\sum_{i=l}^{r} F(a_i) \bmod (10^9 + 7)$ with $F(1) = F(2) = 1$ ($n, m \le 10^5$, $a_i, x \le 10^9$).
   - **Sample**: array `1 1 2 1 1`, operations `2 1 5`, `1 2 4 2`, `2 2 4`, `2 1 5`, output `5`, `7`, `9`.
2. **Idea**
   - **Store the row vector $(F(a), F(a-1))$ at each position**: with $M = \begin{pmatrix} 1 & 1 \\ 1 & 0 \end{pmatrix}$, $(F(a), F(a-1)) \, M = (F(a+1), F(a))$, so adding $x$ is right multiplication by $M^x$.
   - **Initial leaf values**: $(1, 0) \, M^{a-1}$, the first row of $M^{a-1}$.
   - **Nodes store the sum of their vectors, tags store $2 \times 2$ matrices**: compute $M^x$ once per update, then tag the segment tree.
     - **Check the second query of the sample**: after adding 2, $a_2, a_3, a_4 = 3, 4, 3$, $F = 2, 3, 2$, total 7.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(n \log a)$ to build, $O(\log x + \log n)$ per update and $O(\log n)$ per query, each with a constant of $2^3$.
   - **Compute $M^x$ once per update**: outside the tree, then pass it in; do not recompute it at every node.
   - **Combine tags by right multiplication in order**: `tag = tag * T`. Here every matrix is a power of $M$, so the wrong order would still pass; with other matrices it would not.

### 2.5 The Floating-Point Version: Luogu P6327

**Same pattern as 2.4, but the maintained value is $\sin$: adding $v$ to $(\cos a, \sin a)$ is a rotation matrix, and the entries become `double`.**

[Luogu P6327 Range add, range sum of sin](https://www.luogu.com.cn/problem/P6327)

1. **Statement**: an integer sequence of length $n$ and $m$ operations: `1 l r v` adds $v$ on a range, and `2 l r` asks for $\sum_{i=l}^{r} \sin(a_i)$ rounded to one decimal ($n, m, a_i, v \le 2 \times 10^5$).
   - **Sample**: sequence `1 3 1 5 5`, operations `1 5 5 5`, `2 3 3`, `2 1 5`, `2 2 2`, `2 4 4`, output `0.8`, `0.3`, `0.1`, `-1.0`.
2. **Idea**
   - **The angle-addition formulas are a right multiplication by a rotation matrix**:

     $$(\cos a, \sin a) \begin{pmatrix} \cos v & \sin v \\ -\sin v & \cos v \end{pmatrix} = (\cos(a+v), \sin(a+v)).$$

   - **Everything else is as in 2.4**: nodes store vector sums, tags store matrices, and the answer is the sum of the second components.
     - **Check the first query of the sample**: $a_3 = 1$ and $\sin 1 \approx 0.84$, printed as 0.8.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(\log n)$ per operation with a constant of $2^3$.
   - **Do not store $a_i$ and recompute $\sin$**: a range add would then have to reach every leaf. Storing $(\cos, \sin)$ is what lets the whole range be multiplied at once.
   - **Error**: products of rotation matrices do not amplify error, and the problem guarantees the second decimal is never 4 or 5, so one decimal rounds correctly.

## 3. Pitfalls in the Arithmetic

1. **Modelling**
   - **Coefficients must be constant**: if they depend on $n$ (for example $f(n) = n f(n-1)$), matrix fast power does not apply directly.
   - **Align the initial vector with the indices**: know which term of $f$ the first component is after multiplying; an exponent off by one is the most common bug.
2. **Multiplication**
   - **Products of two values below $P$, accumulated**: reducing after every addition keeps `long long` from overflowing.
   - **The identity of $(\min, +)$**: 0 on the diagonal, $\infty$ elsewhere.
3. **Size**
   - **Estimate $k^3 \log n$ first**: about $6 \times 10^7$ for $k = 100$ and $5 \times 10^8$ for $k = 200$. Beyond that use Kitamasa, or shrink the state first (compress labels, merge equivalent states).

## Practice

Each problem lists the section it uses.

**Core**

1. [CF 1117D Magic Gems](https://codeforces.com/problemset/problem/1117/D): 2.1.
2. [Nowcoder 17890 Grid coloring](https://ac.nowcoder.com/acm/problem/17890): 2.2.
3. [Luogu P2886 Cow Relays G](https://www.luogu.com.cn/problem/P2886): 2.3.
4. [CF 719E Sasha and Array](https://codeforces.com/problemset/problem/719/E): 2.4.
5. [Luogu P6327 Range add, range sum of sin](https://www.luogu.com.cn/problem/P6327): 2.5.

**Optional**

6. [Luogu P1939 Matrix acceleration (sequence)](https://www.luogu.com.cn/problem/P1939): $a_x = a_{x-1} + a_{x-3}$, 1.2 point 1, many queries.
7. [Luogu P4159 [SCOI2009] Lost](https://www.luogu.com.cn/problem/P4159): weights 1 to 9; split each edge into a chain of unit edges, then count walks of exactly $T$ steps, 1.2 point 6.
8. [Luogu P2151 [SDOI2009] HH's walk](https://www.luogu.com.cn/problem/P2151): you may not immediately walk back along the edge you just used, so the states are edges rather than vertices.
9. [LeetCode: Number of ZigZag Arrays II](https://leetcode.cn/problems/number-of-zigzag-arrays-ii/): arrays with values in $[l, r]$, adjacent values distinct, and no three consecutive values monotone. Alternate the up matrix $U_{ij} = [i > j]$ and down matrix $D_{ij} = [i < j]$ and compute $(DU)^{t/2}$.
10. [Luogu P4723 Template: linear recurrence with constant coefficients](https://www.luogu.com.cn/problem/P4723): Kitamasa from 1.5; with $k$ up to 32000 it needs the NTT version.
11. [Luogu P4719 Template: dynamic DP](https://www.luogu.com.cn/problem/P4719): 1.4 point 4.

## Connections

- Section 5 of [L1](/algo/l1-linear-algebra/): a matrix is a linear map and multiplication is composition, so associativity holds automatically, which is what makes fast power work.
- Section 1 of [C0](/algo/c0-contest-math-overview/): $n \le 10^{18}$ suggests an $O(\log n)$ fast power, a matrix power or a closed form.
- The polynomial reduction of 1.5 uses the same tools as polynomial multiplication in [G1](/algo/g1-convolution-ntt/) and power-series operations in [G3](/algo/g3-egf-power-series/).
- When the recurrence is unknown and only the first terms are, Berlekamp-Massey recovers it first, then 1.1 or 1.5 takes over.
