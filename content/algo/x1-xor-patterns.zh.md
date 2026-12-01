---
title: "X1：异或的考法"
date: 2026-12-01
slug: "x1-xor-patterns"
description: "异或是不进位的加法：能“相减”所以有前缀异或，每一位独立所以能按位拆，和加法差的正好是进位，又是 GF(2) 上的加法。按这四条性质讲五种考法：前缀异或计数（CF 1109A）、按位拆求和（ABC147 D）、异或和加法的关系（CF 1325D）、异或不变量（CF 1516B、牛客多校第五场 I），以及认出异或方程和线性基（2025 吉林 L）。附练习。"
weight: 20
math: true
toc: true
---
异或题的题面五花八门：区间异或、两两异或求和、已知和与异或求原数、反复合并相邻数、开关灯……

- **背后只有四条性质**：异或能“相减”、每一位独立、和加法只差进位、是 GF(2) 上的加法。
- **每条性质对应一种考法**：看出题目用的是哪一条，做法基本就定了。
- **这篇不重复两样东西**：解异或方程组见 [L2 高斯消元](/zh/algo/l2-gaussian-elimination/)第 5 节，线性基见 [L3](/zh/algo/l3-xor-basis/)。2.6 只讲怎么从题面认出该用它们。

<style>.chroma .line.hl{background:rgba(56,139,253,.15)}</style>

## 1. 异或的四条性质

> 异或的本质：不进位的加法，每一位各自模 2 相加。

### 1.1 能“相减”：$x \oplus x = 0$

**异或自己就是自己的逆运算，所以区间异或能像前缀和那样用两个前缀“相减”。**

1. **前缀异或**
   - **$a_l \oplus \cdots \oplus a_r = p_r \oplus p_{l-1}$**：$p_i$ 是前 $i$ 个数的异或，前 $l - 1$ 个数在 $p_r$ 和 $p_{l-1}$ 里各出现一次，抵消了。
   - **例子**：$a = (1, 2, 3)$，$p = (0, 1, 3, 0)$。$a_2 \oplus a_3 = 2 \oplus 3 = 1$，也等于 $p_3 \oplus p_1 = 0 \oplus 1$。
2. **区间异或为 0 等于两个前缀相等**
   - **$p_r \oplus p_{l-1} = 0 \iff p_r = p_{l-1}$**：数“异或为 0 的区间”就是数相等的前缀对，用哈希表计数。
   - **树上同理**：$d_u$ 是根到 $u$ 的路径异或，$u$ 到 $v$ 的路径异或是 $d_u \oplus d_v$，公共部分抵消了。
3. **同一个数异或 $k$ 次**
   - **$k$ 是偶数得 0，奇数得它自己**：所以“$m$ 个相同的量异或起来”的式子要按 $m$ 的奇偶分开化简。
   - **例子**：2025 吉林 L 好矩阵就是按 $n$、$m$ 的奇偶分四种，见 2.6。

### 1.2 每一位独立

**异或不进位，第 $b$ 位的结果只看各数的第 $b$ 位，所以可以拆成 60 个 0/1 问题分别算，再按 $2^b$ 加权合起来。**

1. **按位拆**
   - **两两异或求和，拆成每一位“一个是 1、一个是 0”的对数**：第 $b$ 位有 $c$ 个 1，这一位贡献 $c(n - c) \cdot 2^b$。
   - **例子**：$(1, 2, 3)$ 两两异或是 3、2、1，和为 6。第 0 位 1 的个数是 2（1 和 3），贡献 $2 \cdot 1 \cdot 1 = 2$；第 1 位也是 2 个（2 和 3），贡献 $2 \cdot 1 \cdot 2 = 4$；共 6。
2. **按位贪心**
   - **从高位往低位定，高位能取 1 就取**：高位的 1 比所有低位加起来都大。01-Trie 求最大异或、线性基求最大值都是这个贪心，见 [A6](/zh/algo/a6-strings-and-design/) 和 [L3](/zh/algo/l3-xor-basis/)。

### 1.3 和加法只差进位

**$a + b = (a \oplus b) + 2(a \mathbin{\&} b)$：异或是不进位的加法，$a \mathbin{\&} b$ 是每一位的进位，进位要左移一位，所以乘 2。**

1. **推出的几个关系**
   - **$a \oplus b \le a + b$**：差的是 $2(a \mathbin{\&} b) \ge 0$。
   - **$a \oplus b$ 和 $a + b$ 奇偶相同**：差是偶数。
   - **$a + b + (a \oplus b) = 2(a \mid b)$**：因为 $a \mid b = (a \oplus b) + (a \mathbin{\&} b)$，两边乘 2 再代入第一式。
2. **推广到多个数**
   - **$n$ 个数的和减去它们的异或，一定是非负偶数**：每一位上 1 的个数减去它模 2 的余数，是非负偶数。
   - **例子**：$(1, 1, 1)$ 的和是 3，异或是 1，差 2。

### 1.4 异或是 GF(2) 上的加法

**数是 0/1 向量，异或是向量加法，“任选若干个异或起来”就是线性组合。**

1. **线性代数的工具直接能用**
   - **任选子集的异或值组成线性空间**：用线性基表示它，见 [L3](/zh/algo/l3-xor-basis/)。
   - **“若干个量的异或等于给定值”是模 2 的线性方程**：用高斯消元解，见 [L2](/zh/algo/l2-gaussian-elimination/)第 5 节。
2. **异或不变量**
   - **操作把若干个数同时异或上同一组值，异或和的变化可以直接算出来**：变化为 0 的就是不变量。
   - **例子**：把相邻两个数换成它们的异或，总异或和不变，见 2.4。这和 [I1 不变量与构造](/zh/algo/i1-invariants-construction/)是同一套思路。

## 2. 五种考法

### 2.1 前缀异或计数：CF 1109A

**考法是“数满足某个异或条件的区间”：用 1.1 把区间换成两个前缀，再用哈希表或数组计数。**

[CF 1109A Sasha and a Bit of Relax](https://codeforces.com/problemset/problem/1109/A)

1. **题面**

   长为 $n$ 的数组 $a$。区间 $[l, r]$ 长度为偶数，且左半段的异或等于右半段的异或，就叫“有趣的”。求有趣区间的个数。

   - **输入**：第一行 $n$（$2 \le n \le 3 \times 10^5$），第二行 $a_1..a_n$（$0 \le a_i < 2^{20}$）。
   - **输出**：一个整数。

   **输入**

   ```text
   5
   1 2 3 4 5
   ```

   **输出**

   ```text
   1
   ```
2. **思路**
   1. **左右两半异或相等，等于整段异或为 0**：$x = y \iff x \oplus y = 0$，整段异或是左半异或右半。
   2. **整段异或为 0，等于 $p_r = p_{l-1}$**：见 1.1。
   3. **长度为偶数，等于 $r$ 和 $l - 1$ 奇偶相同**。
   4. **计数**：从左往右扫，`cnt[v][t]` 记前面有多少个下标奇偶为 $t$、前缀异或为 $v$ 的位置。扫到 $r$ 先加上 `cnt[p_r][r % 2]`，再把自己记进去。$a_i < 2^{20}$，直接开数组。
   5. **样例**：$p_0..p_5 = 0, 1, 3, 0, 4, 1$。值相等的对是 $(0, 3)$ 和 $(1, 5)$，前者奇偶不同，只有 $(1, 5)$ 算，对应区间 $[2, 5]$：$2 \oplus 3 = 1 = 4 \oplus 5$。

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n;
       cin >> n;
       vector<array<int, 2>> cnt(1 << 20, {0, 0});
       cnt[0][0] = 1;
       int p = 0, ans = 0;
       for (int i = 1; i <= n; i++) {
           int a;
           cin >> a;
           p ^= a;
           ans += cnt[p][i % 2];
           cnt[p][i % 2]++;
       }
       cout << ans << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(n + 2^{20})$。
   - **$p_0 = 0$ 要先记进去**：否则从第 1 个数开始的区间数不到。
   - **答案会超 `int`**：最多约 $n^2/4 \approx 2.25 \times 10^{10}$。
   - **求最大异或的区间时换成 01-Trie**：计数用哈希表，求最大值用 Trie 按位贪心，见 [A6](/zh/algo/a6-strings-and-design/)。

### 2.2 按位拆求和：ABC147 D

**考法是“对所有数对或所有区间，把异或值加起来”：用 1.2 拆成每一位数“这一位不同”的对数。**

[AtCoder ABC147 D Xor Sum 4](https://atcoder.jp/contests/abc147/tasks/abc147_d)

1. **题面**

   给 $n$ 个数，求 $\sum_{i < j} (a_i \oplus a_j)$ 模 $10^9 + 7$。

   - **输入**：第一行 $n$（$2 \le n \le 3 \times 10^5$），第二行 $a_1..a_n$（$0 \le a_i < 2^{60}$）。
   - **输出**：一个整数。

   **输入**

   ```text
   3
   1 2 3
   ```

   **输出**

   ```text
   6
   ```
2. **思路**
   1. **第 $b$ 位只看这一位**：一对数在第 $b$ 位异或为 1，当且仅当一个是 1、一个是 0。第 $b$ 位有 $c$ 个 1，这样的对有 $c(n - c)$ 个。
   2. **答案** $= \sum_b c_b (n - c_b) \cdot 2^b$。样例的计算见 1.2。
   3. **区间版本**：所有子区间异或的和，先换成前缀异或 $p_0..p_n$ 两两异或的和（1.1），再按位拆，是 2.1 和 2.2 合起来。

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 1e9 + 7;

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n;
       cin >> n;
       vector<int> a(n);
       for (auto& x : a) cin >> x;
       int ans = 0;
       for (int b = 0; b < 60; b++) {
           int c = 0;
           for (int x : a)
               if (x >> b & 1) c++;
           ans = (ans + c * (n - c) % M * ((1LL << b) % M)) % M;
       }
       cout << ans << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(60n)$。
   - **$2^b$ 先取模再乘**：$2^{59}$ 乘上 $c(n - c)$ 会溢出 `long long`。
   - **不能先对 $a_i$ 取模**：异或不和取模交换，取模只能放在按位算出的贡献上。

### 2.3 已知和与异或：CF 1325D

**考法是“题里同时出现和与异或”：用 1.3 的 $a + b = (a \oplus b) + 2(a \mathbin{\&} b)$，把和换成异或加进位。**

[CF 1325D Ehab the Xorcist](https://codeforces.com/problemset/problem/1325/D)

1. **题面**

   给 $u, v$，构造最短的正整数数组，使所有元素的异或为 $u$、和为 $v$。不存在输出 $-1$。

   - **输入**：一行 $u, v$（$0 \le u, v \le 10^{18}$）。
   - **输出**：$-1$；或者第一行长度 $k$，第二行 $k$ 个数（$k = 0$ 时没有第二行）。

   **样例**（原题四组，每组一行 $u, v$）

   - **`2 4`**：输出长度 2，数组 `3 1`。
   - **`1 3`**：输出长度 3，数组 `1 1 1`。
   - **`8 5`**：输出 `-1`。
   - **`0 0`**：输出长度 0。

2. **思路**
   1. **必要条件**：和减异或是非负偶数（1.3 推广到多个数），所以 $u \le v$ 且 $v - u$ 是偶数，否则 $-1$。
   2. **$u = v$**：$u = 0$ 时空数组；否则一个数 $u$。
   3. **其余情况三个数一定够**：记 $x = (v - u)/2$，取 $(u, x, x)$。两个 $x$ 异或抵消，异或是 $u$；和是 $u + 2x = v$。
   4. **能不能两个**：要 $a \oplus b = u$、$a + b = v$，由 1.3 得 $a \mathbin{\&} b = x$。异或为 1 的位上两数一个 0 一个 1，与为 1 的位上两数都是 1，两者不能在同一位，所以要 $u \mathbin{\&} x = 0$。满足时取 $a = u + x$、$b = x$。
   5. **样例**：$(2, 4)$：$x = 1$，$2 \mathbin{\&} 1 = 0$，输出 $3, 1$。$(1, 3)$：$x = 1$，$1 \mathbin{\&} 1 \ne 0$，只能三个 $1, 1, 1$。$(8, 5)$：$u > v$，$-1$。

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;

   signed main() {
       int u, v;
       cin >> u >> v;
       if (u > v || (v - u) % 2) {
           cout << -1 << '\n';
       } else if (u == v) {
           if (u == 0) cout << 0 << '\n';
           else cout << 1 << '\n' << u << '\n';
       } else {
           int x = (v - u) / 2;
           if ((u & x) == 0) cout << 2 << '\n' << u + x << ' ' << x << '\n';
           else cout << 3 << '\n' << u << ' ' << x << ' ' << x << '\n';
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(1)$。
   - **`u & x` 要加括号**：`==` 的优先级比 `&` 高，`u & x == 0` 会算成 `u & (x == 0)`。
   - **同类题 [CF 76D Plus and xor](https://codeforces.com/problemset/problem/76/D)**：给 $X + Y$ 和 $X \oplus Y$ 求最小的 $X$：最小的 $X$ 就是第 4 步里的 $x$，另一个数是 $x$ 加上异或值。

### 2.4 异或不变量判可行：CF 1516B

**考法是“反复做某个操作，问最后能不能变成某种样子”：先算操作对异或和的影响，异或和不变就用它定下终态的样子。**

[CF 1516B AGAGA XOOORRR](https://codeforces.com/problemset/problem/1516/B)

1. **题面**

   长为 $n$ 的数组，每次选相邻两个数，删掉它们并在原位放上它们的异或（长度减 1）。问能否让数组最后所有元素相等，且至少剩 2 个元素。

   - **输入**：第一行 $t$（$1 \le t \le 15$）。每组第一行 $n$（$2 \le n \le 2000$），第二行 $a_1..a_n$（$0 \le a_i < 2^{30}$）。
   - **输出**：每组 YES 或 NO。

   **输入**

   ```text {hl_lines=["2-3"]}
   2
   3
   0 2 2
   4
   2 3 1 10
   ```

   **输出**

   ```text {hl_lines=[1]}
   YES
   NO
   ```
2. **思路**
   1. **总异或和 $X$ 是不变量**：两个数换成它们的异或，总异或不变。最后剩 $k$ 个 $y$，所以 $X$ 等于 $k$ 个 $y$ 的异或（1.1 第 3 块）。
   2. **终态只需考虑 2 个或 3 个**：4 个相等的数可以把前 3 个合成 1 个，变成 2 个；所以多于 3 个时总能减到 2 或 3 个。
      - **剩 2 个**：$y \oplus y = 0$，要求 $X = 0$。反过来 $X = 0$ 时，任取一个切点，左边异或等于右边异或，一定行。
      - **剩 3 个**：要求 $X = y$，即能把数组切成 3 段，每段异或都是 $X$。
   3. **切段用贪心**：从左往右累计异或，一到 $X$ 就切一刀、清零。总异或是 $X \ne 0$，所以切下的段数是奇数，剩下的尾巴异或为 0，并进最后一段即可。段数至少 3 就 YES。
   4. **样例**：第一组 $X = 0$，YES。第二组 $X = 2 \oplus 3 \oplus 1 \oplus 10 = 10$，贪心只能在最后切出 1 段，NO。

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int t;
       cin >> t;
       while (t--) {
           int n;
           cin >> n;
           vector<int> a(n);
           int X = 0;
           for (auto& x : a) {
               cin >> x;
               X ^= x;
           }
           if (X == 0) {
               cout << "YES\n";
               continue;
           }
           int cur = 0, cnt = 0;
           for (int x : a) {
               cur ^= x;
               if (cur == X) {
                   cnt++;
                   cur = 0;
               }
           }
           if (cnt >= 3) cout << "YES\n";
           else cout << "NO\n";
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：每组 $O(n)$。
   - **$X \ne 0$ 时不能只要 2 段**：两段异或都是 $X$，总异或就是 0，和 $X \ne 0$ 矛盾；必须 3 段。
   - **“至少剩 2 个”是关键**：只剩 1 个总是能做到，题目才排除它。

### 2.5 异或不变量加构造：2026 牛客多校第五场 I

**考法是“给出一种方案，做到最好”：先用异或不变量证明最好只能做到哪一步，再构造出这一步。**

2026 牛客多校第五场 I 题列序2，时限 1 秒。

1. **题面**

   给 $n$，令 $N = 2^n - 1$，有长度为 $N$ 的 01 串 $s$（下标 $1 \sim N$）。依次进行编号 $x = 1, \dots, N$ 的操作，第 $x$ 个操作可以跳过，或者选一对 $y \ne z$（$1 \le y, z \le N$）满足 $x = y \oplus z$，同时翻转位置 $x, y, z$。给出一种方案，使最终至多一个位置是 1。第 $x$ 个操作执行就输出 $y$，跳过输出 0。可以证明一定有解，样例输出只是其中一种方案。

   - **输入**：第一行 $T$（$1 \le T \le 1000$）。每组第一行 $n$（$1 \le n \le 20$），第二行长度为 $N$ 的 01 串。所有组的 $\sum N \le 2 \times 10^6$。
   - **输出**：每组一行 $N$ 个整数 $b_1, \dots, b_N$。

   **输入**（8 组里取 3 组）

   ```text {hl_lines=["2-3"]}
   3
   2
   110
   2
   101
   2
   111
   ```

   **输出**

   ```text {hl_lines=[1]}
   0 1 0
   0 0 1
   0 3 0
   ```
2. **思路**
   1. **“1 所在位置的编号的异或和”是不变量**：一次翻转的三个编号满足 $x \oplus y \oplus z = 0$。每翻一个位置，这个异或和就异或上它的编号，三个一起翻，总变化是 $x \oplus y \oplus z = 0$。
   2. **所以最好只能做到至多一个 1**：异或和非 0 时，至少要剩一个 1（就在编号等于异或和的位置）。题目要的“至多一个 1”正是最好情况。
   3. **构造：从小到大扫，已扫过的部分至多留一个 1**。`pos` 记已扫部分里唯一可能是 1 的位置。扫到 $i$：
      - **$s_i = 0$**：跳过。
      - **$s_i = 1$ 且没有 `pos`**：令 `pos` $= i$，跳过。
      - **$s_i = 1$ 且有 `pos`**：执行操作 $i$，取 $y = $ `pos`，翻转 $i$、`pos`、$i \oplus$ `pos`。$i \oplus$ `pos` $< i$ 时它原来是 0、现在变 1，`pos` 改成它；否则它在后面，已扫部分全是 0，`pos` 清空。
   4. **合法**：$i \ne$ `pos`，所以 $i \oplus$ `pos` 非 0；两者都小于 $2^n$，异或也小于 $2^n$，在 $[1, N]$ 里。
   5. **样例 `110`**：扫到 1，`pos` $= 1$；扫到 2，执行操作 2 取 $y = 1$，翻 2、1、3，串变成 `001`，3 在后面，`pos` 清空；扫到 3，`pos` $= 3$。输出 `0 1 0`，剩一个 1。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;

   int main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int T;
       cin >> T;
       while (T--) {
           int n;
           string s;
           cin >> n >> s;
           int N = (1 << n) - 1;
           vector<int> v(N + 1), b(N + 1, 0);
           for (int i = 1; i <= N; i++) v[i] = s[i - 1] - '0';
           int pos = 0;
           for (int i = 1; i <= N; i++) {
               if (!v[i]) continue;
               if (!pos) {
                   pos = i;
                   continue;
               }
               b[i] = pos;
               v[i] ^= 1;
               v[pos] ^= 1;
               v[i ^ pos] ^= 1;
               if ((i ^ pos) < i) pos = i ^ pos;
               else pos = 0;
           }
           for (int i = 1; i <= N; i++) cout << b[i] << " \n"[i == N];
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：$O(N)$。
   - **翻到后面的位要在数组上改**：$i \oplus$ `pos` $> i$ 时那一位被翻了，扫到它时要看翻过之后的值。
   - **输出量大**：$\sum N$ 到 $2 \times 10^6$，要关同步、用 `'\n'`。

### 2.6 认出异或方程和线性基：2025 吉林 L

**考法是题面不提线性代数，但条件是“若干个量的异或等于某值”或“任选若干个异或”：前者是异或方程，后者是线性基。**

先看怎么从题面认出来：

1. **“任选若干个数异或”“子集异或”** → 线性空间，用线性基
   - **能不能异或出、最大是多少、第 $k$ 小、有几种值**：都是 [L3](/zh/algo/l3-xor-basis/) 第 2 节的基本操作。
2. **“不同的异或集合有几种”“两个集合能否异或出同样的值”** → 比较两个空间
   - **规范化的线性基是空间的标准形**：两个空间相同，当且仅当规范化后的基相同。这和 [I1](/zh/algo/i1-invariants-construction/) 1.2 的“走到同一个标准形”是同一个想法。例题是 L3 5.1 的 CCPC Final 2025 L，数不同的区间张成空间。
3. **“按开关会翻转若干个位置”“每格等于某些格的异或”** → 异或方程组
   - **变量少时直接高斯消元**：每个开关按或不按是一个 0/1 变量，见 L2 第 5 节。
   - **规模是 $10^{18}$ 时手解**：方程很规整，按 1.1 第 3 块把“$m$ 个相同的量异或”按奇偶化简，下面的好矩阵就是这样。

[Gym 105922L 好矩阵](https://codeforces.com/gym/105922/problem/L)，时限 1 秒。

1. **题面**

   $n \times m$ 的 01 矩阵 $A$，如果对每个 $(i, j)$，第 $i$ 行所有元素的异或和再异或第 $j$ 列所有元素的异或和等于 $A_{i,j}$，就叫好矩阵。求好矩阵的个数，对 998244353 取模。

   - **输入**：第一行 $T$（$T \le 2 \times 10^5$），每组一行 $n, m$（$1 \le n, m \le 10^{18}$）。
   - **输出**：每组一个整数。

   **输入**

   ```text {hl_lines=[2,4,6]}
   5
   1 5
   2 5
   3 5
   3 3
   123 456
   ```

   **输出**

   ```text {hl_lines=[1,3,5]}
   16
   2
   64
   16
   400944928
   ```
2. **思路**
   1. **记号**：$r_i$ 是第 $i$ 行的异或和，$c_j$ 是第 $j$ 列的异或和，$R = \bigoplus_i r_i$，$C = \bigoplus_j c_j$。条件是 $A_{i,j} = r_i \oplus c_j$。
   2. **$R = C$**：两者都是整个矩阵的异或和，这是双重计数。
   3. **把条件代回行、列的定义**，用 1.1 第 3 块化简：

      $$r_i = \bigoplus_{j=1}^{m} (r_i \oplus c_j) = ([m \text{ 奇}] \cdot r_i) \oplus C, \qquad c_j = ([n \text{ 奇}] \cdot c_j) \oplus R$$

      - **$m$ 奇**：$r_i$ 两边消掉，得 $C = 0$，$r_i$ 不受限。
      - **$m$ 偶**：每个 $r_i = C$。
      - **$n$ 同理**：$n$ 奇时 $R = 0$，$n$ 偶时每个 $c_j = R$。
   4. **数 $(r, c)$ 就是数矩阵**：$r, c$ 由 $A$ 唯一确定；反过来满足上面条件的 $(r, c)$，按 $A_{i,j} = r_i \oplus c_j$ 填出的矩阵一定是好矩阵。
   5. **分四种**：
      - **$n, m$ 都奇**：$R = C = 0$，$r$ 是异或和为 0 的长 $n$ 向量，$2^{n-1}$ 种；$c$ 有 $2^{m-1}$ 种，共 $2^{n+m-2}$。
      - **$n, m$ 都偶**：所有 $r_i = C$，$R$ 是偶数个 $C$ 异或，为 0；同理 $C = 0$。只有全零矩阵，1 种。
      - **$n$ 奇 $m$ 偶**：所有 $r_i = C$，$R$ 是奇数个 $C$ 异或，$R = C$；$n$ 奇又给出 $R = 0$，所以 $r$ 全 0。$c$ 是异或和为 0 的向量，$2^{m-1}$ 种。
      - **$n$ 偶 $m$ 奇**：对称，$2^{n-1}$ 种。
   6. **样例第 1 组（$1 \times 5$）**：每列一个元素，$c_j = A_j$，条件化成行异或 $r = 0$，即 1 的个数是偶数：$1 + 10 + 5 = 16$ 种，等于 $2^{1+5-2}$。

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 998244353;

   int qp(int b, int e = M - 2) {
       int r = 1;
       for (b %= M; e; e >>= 1, b = b * b % M)
           if (e & 1) r = r * b % M;
       return r;
   }

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int T;
       cin >> T;
       while (T--) {
           int n, m;
           cin >> n >> m;
           if (n % 2 && m % 2) cout << qp(2, n + m - 2) << '\n';
           else if (n % 2 == 0 && m % 2 == 0) cout << 1 << '\n';
           else if (n % 2) cout << qp(2, m - 1) << '\n';
           else cout << qp(2, n - 1) << '\n';
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：每组 $O(\log(n + m))$。
   - **不能真的消元**：变量有 $nm$ 个，规模到 $10^{36}$，只能利用方程的对称性手解。
   - **$A_{i,j}$ 在条件里算了两次**：行异或和列异或都含它，按 $A_{i,j} = r_i \oplus c_j$ 推就不用单独处理。

## 练习

每题后面写的是用到哪一节。

**必做**

1. [LC 1310 子数组异或查询](https://leetcode.cn/problems/xor-queries-of-a-subarray/)：1.1，前缀异或的直接应用。
2. [LC 421 数组中两个数的最大异或值](https://leetcode.cn/problems/maximum-xor-of-two-numbers-in-an-array/)：1.2 按位贪心，用 01-Trie。
3. [洛谷 P4551 最长异或路径](https://www.luogu.com.cn/problem/P4551)：1.1 树上前缀异或，加 01-Trie。
4. [CF 1109A Sasha and a Bit of Relax](https://codeforces.com/problemset/problem/1109/A)：2.1。
5. [AtCoder ABC147 D Xor Sum 4](https://atcoder.jp/contests/abc147/tasks/abc147_d)：2.2。
6. [CF 1325D Ehab the Xorcist](https://codeforces.com/problemset/problem/1325/D)：2.3。
7. [CF 1516B AGAGA XOOORRR](https://codeforces.com/problemset/problem/1516/B)：2.4。
8. [Gym 105922L 好矩阵](https://codeforces.com/gym/105922/problem/L)：2.6。

**选做**

9. [CF 76D Plus and xor](https://codeforces.com/problemset/problem/76/D)：2.3 的两数版本。

## 和其他文章的连接

- 1.1 前缀异或是 [A1](/zh/algo/a1-complexity-binary-search-two-pointers-prefix-sums/) 前缀和的异或版，[A2](/zh/algo/a2-hash-greedy-bits/) 3.3 的“全部异或找只出现一次的数”也是 $x \oplus x = 0$。
- 1.2 的按位贪心在 [A6](/zh/algo/a6-strings-and-design/) 是 01-Trie，在 [L3](/zh/algo/l3-xor-basis/) 是线性基求最大值：前者只能选一个数，后者能选任意子集。
- 2.4、2.5 的异或不变量是 [I1 不变量与构造](/zh/algo/i1-invariants-construction/) 1.3 第 4 块的展开。
- 2.6 的两类问题分别在 [L2](/zh/algo/l2-gaussian-elimination/) 第 5 节和 [L3](/zh/algo/l3-xor-basis/) 讲做法。
