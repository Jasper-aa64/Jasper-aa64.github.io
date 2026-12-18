---
title: "2025 CCPC 郑州站"
date: 2026-12-09T00:00:00+08:00
slug: "regional-2025-zhengzhou"
description: "第 11 届 CCPC 郑州站，大概率是浙江大学命题。金线以内 6 题：M 替换只要试 4 个位置；B 切巧克力三维各自独立，按排序后的分界点数切法，最后用三维桶核对；G Plus Xor 的状态只看 a mod 2ᴸ 和 a mod b，在状态图上跑最短路；J 子矩形计数用“加 1 就是异或一段低位全 1”化成两个条件，再用字典树计数；I 笨蛋题 II 用二项式反演把恰好换成钦定，从大到小插入后把求和拆成乘积；D 树的直径以中心为根，从中心往下逐层保留孩子数最少的点。"
contest: station
weight: 31
build:
  list: local
math: true
toc: true
---

第 11 届 CCPC 郑州站 2025 年 11 月 23 日比，正式队 260 支。官方材料没有写命题学校。当年 CCPC 四站里，哈尔滨、济南、重庆都有浙江大学的正式队，只有郑州站一支都没有，所以大概率是浙大出的题。铜线 3 题、银线 4 题、金线 6 题，分档与浙大几套题的共同考点见 [浙大命题区域赛总览](/zh/algo/zju-contests/#zhengzhou-2025)。

这一页写金线以内的 6 题。题目在 [QOJ #2661](https://qoj.ac/contest/2661)（只有比赛页），官方有一份中文题目分析。每题按“题面 → 思路 → 代码 → 复杂度和坑”写，题面照原题的格式，样例用官方样例。思路按官方题解讲，代码没在本地跑过，对错以 QOJ 的评测为准。

<style>.chroma .line.hl{background:rgba(56,139,253,.15)}</style>

| 题 | 过题 / 交过 | 档 |
| --- | --- | --- |
| M 替换 | 248 / 260 | 签到 |
| B 切巧克力 | 196 / 247 | 签到 |
| G Plus Xor | 179 / 249 | 签到 |
| J 子矩形计数 | 90 / 141 | 银 |
| I 笨蛋题 II | 53 / 60 | 金 |
| D 树的直径 | 34 / 71 | 金 |
| K 括号与交换 | 7 / 14 | 金线外 |
| H 随机打乱 | 3 / 10 | 金线外 |
| C 基础数数练习题 | 2 / 3 | 金线外 |
| E 嘟嘟嘟 | 1 / 8 | 金线外 |
| L 数三角形 | 1 / 3 | 金线外 |
| A 挑战矩阵乘法 II | 0 / 5 | 金线外 |
| F 挑战 NPC II | 0 / 4 | 金线外 |

过题、交过都只算正式队，取自 XCPCIO 的终榜；交过不算只有编译错误的队。官方预估的难度顺序是 MB < GJ < ID < HEK < AC < LF，和赛时过题数基本一致。

## 签到：M、B、G

### M 替换：只有 4 个位置可能最优，逐个算出来比大小 {#m}

[QOJ #2661 M](https://qoj.ac/contest/2661)，过题 / 交过 248 / 260。

**知识点**：位数估计、分类枚举、二进制高精度。

1. **题面**

   给一个长 $n$ 的 01 串 $s$。把 $s_2, \dots, s_{n-1}$ 中的恰好一个字符换成异或号 $\oplus$，两边各当成一个二进制数做异或。求结果的最大值。

   - **输入**：第一行 $T$（$1 \le T \le 10^5$）。每组一行 01 串 $s$（$3 \le |s| \le 5 \cdot 10^5$）。所有 $|s|$ 之和 $\le 5 \cdot 10^5$。
   - **输出**：每组一行，最大结果的二进制，不带前导 0（结果是 0 时输出 `0`）。

   **样例输入**

   ```text {hl_lines=[2,4,6]}
   5
   010
   0110
   1000
   10101
   01000
   ```

   **样例输出**

   ```text {hl_lines=[1,3,5]}
   0
   10
   10
   100
   10
   ```

2. **思路**

   1. **记号**：换掉第 $k$ 位后，左边是 $L = s_1 \cdots s_{k-1}$，右边是 $R = s_{k+1} \cdots s_n$。设 $s$ 里第一个 1 在第 $p$ 位，$x = n - p + 1$ 是 $s$ 去掉前导 0 后的位数。
   2. **结果的位数不超过 $\max(L \text{ 的有效位数}, R \text{ 的位数})$**：
      - $L$ 的有效位数是 $k - p$（$k \le p$ 时 $L = 0$）；
      - $R$ 的位数是 $n - k$。
   3. **换第 $n-1$ 位已经能拿到 $x - 2$ 位**：$x \ge 4$ 时，$L = s_1 \cdots s_{n-2}$ 有 $x - 2 \ge 2$ 位有效位，异或一个 1 位的 $R$ 不改变位数。所以最优解至少有 $x - 2$ 位。
   4. **能有 $x - 2$ 位的 $k$ 只有两类**：
      - $k - p \ge x - 2$，化简得 $k \ge n - 1$，只有 $k = n - 1$；
      - $n - k \ge x - 2$，化简得 $k \le p + 1$。
   5. **$k < p$ 的位置结果都一样**：这时 $L$ 全是 0，$R$ 去掉前导 0 后都是 $s_p \cdots s_n$，所以只算 $k = 2$ 就够了。
   6. **候选只有 $\{2, p, p + 1, n - 1\}$**：去掉不在 $[2, n-1]$ 里的，每个 $O(n)$ 按位异或，再比大小：位数多的大，位数相同比字典序。
      - $x \le 3$ 时第 3 步不成立，但这时 $p \ge n - 2$，$[2, n-1]$ 里的位置都满足 $k \le p + 1$，第 5 步的论证照样成立，候选集合不变。
      - 核对样例第 4 组 $s = 10101$：$p = 1$，候选是 $\{2, 4\}$。$k = 2$ 得 $1 \oplus 101 = 100$，$k = 4$ 得 $101 \oplus 1 = 100$，答案 `100`。
   7. **官方题解的结论更细**：只有 $k \in \{2, 3, n - 1\}$ 可能最优。上面多试一两个位置不影响复杂度，推起来也更直接。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long

   string s;

   string calc(int k) {                 // 把第 k 位（从 1 数）换成异或号
       string L = s.substr(0, k - 1), R = s.substr(k);
       int len = max(L.size(), R.size());
       string res(len, '0');
       for (int i = 0; i < len; i++) {  // 从最低位往上异或
           int a = 0, b = 0;
           if (i < (int)L.size()) a = L[L.size() - 1 - i] - '0';
           if (i < (int)R.size()) b = R[R.size() - 1 - i] - '0';
           res[len - 1 - i] = char('0' + (a ^ b));
       }
       int p = 0;
       while (p + 1 < len && res[p] == '0') p++;
       return res.substr(p);
   }

   bool better(const string &a, const string &b) {
       if (a.size() != b.size()) return a.size() > b.size();
       return a > b;
   }

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int T;
       cin >> T;
       while (T--) {
           cin >> s;
           int n = s.size();
           size_t f = s.find('1');
           if (f == string::npos) {     // 全是 0
               cout << "0\n";
               continue;
           }
           int p = f + 1;
           string best = "";
           for (int k : {2LL, p, p + 1, n - 1}) {
               if (k < 2 || k > n - 1) continue;
               string cur = calc(k);
               if (best.empty() || better(cur, best)) best = cur;
           }
           cout << best << '\n';
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：每组最多试 4 个位置，每个 $O(n)$，总共 $O(\sum |s|)$。
   - **不能转成整数算**：$|s|$ 到 $5 \cdot 10^5$，只能按字符串逐位异或。
   - **只能换 $s_2 \dots s_{n-1}$**：两端不能换，候选要截到 $[2, n-1]$。
   - **去前导 0**：结果全是 0 时要留一个 `0`，不能输出空串。
   - **比大小先比位数**：去掉前导 0 以后长的一定大，长度相同才比字典序。

### B 切巧克力：三维各自独立，每刀只能落在两个分界点之间 {#b}

[QOJ #2661 B](https://qoj.ac/contest/2661)，过题 / 交过 196 / 247。

**知识点**：计数、排序、三维桶。

1. **题面**

   一块 $L \times W \times H$ 的巧克力里有 $n$ 颗杏仁，第 $i$ 颗在单位立方体 $[x_i - 1, x_i] \times [y_i - 1, y_i] \times [z_i - 1, z_i]$ 的中心，两颗不在同一位置。要在 $x$、$y$、$z$ 三个方向分别切 $p$、$q$、$r$ 刀：
   - **切的位置**：只能切在整数坐标上，同一方向不能切同一个位置，也不能切在边界（坐标 0 或 $L$、$W$、$H$）上。
   - **要求**：切出的 $(p+1)(q+1)(r+1)$ 块里，每块的杏仁数都相同。

   求本质不同的切法数，对 $10^9 + 7$ 取模。两种切法不同，指某个方向上某个位置一种切了、另一种没切。

   - **输入**：第一行 $L, W, H$（$1 \le L, W, H \le 10^9$）；第二行 $p, q, r$（$0 \le p, q, r \le 10^6$）；第三行 $n$（$1 \le n \le 10^6$）；接下来 $n$ 行每行 $x_i, y_i, z_i$（$1 \le x_i \le L$，$1 \le y_i \le W$，$1 \le z_i \le H$）。
   - **输出**：一行，切法数模 $10^9 + 7$。

   **样例 1 输入**

   ```text
   4 4 1
   1 1 0
   4
   1 2 1
   2 4 1
   3 1 1
   4 3 1
   ```

   **样例 1 输出**

   ```text
   1
   ```

   **样例 2 输入**

   ```text
   3 3 3
   1 1 1
   3
   1 1 1
   2 2 2
   3 3 3
   ```

   **样例 2 输出**

   ```text
   0
   ```

   **样例 3 输入**

   ```text
   9 9 9
   1 1 1
   8
   1 1 2
   2 2 8
   1 9 1
   2 8 9
   8 2 1
   9 2 9
   9 8 1
   8 9 7
   ```

   **样例 3 输出**

   ```text
   180
   ```

2. **思路**

   1. **块数要整除 $n$**：记 $S = (p+1)(q+1)(r+1)$。每块 $n / S$ 颗，$n$ 不是 $S$ 的倍数就是 0。$S > n$ 时也不整除（$n \ge 1$），一起判掉。
   2. **每个方向单独看，每层的杏仁数是定的**：每块一样多，沿 $x$ 方向切出的每一层（$p+1$ 层）也一样多，都是 $c = n / (p+1)$。
   3. **第 $j$ 刀的位置是一个区间**：把杏仁的 $x$ 坐标排序成 $v_1 \le v_2 \le \cdots \le v_n$。切在 $x = k$ 会把 $x_i \le k$ 和 $x_i > k$ 分开，第 $j$ 刀左边要正好有 $jc$ 颗，所以 $v_{jc} \le k < v_{jc+1}$，有 $v_{jc+1} - v_{jc}$ 种选法。
      - 区间都落在 $[1, L-1]$ 里，不会切到边界；
      - 不同刀的区间互不相交，不会切到同一位置。
   4. **三个方向乘起来**：每个方向每刀的选法数相乘，三个方向再相乘。
   5. **最后要核对每块真的一样多**：三个方向各自每层一样多，不代表每块一样多。比如 $2 \times 2$ 的底面上两颗杏仁放在对角，横着、竖着各切一刀，每行每列都是 1 颗，但有两块是空的。
      - 只要每个分界区间都非空，切法怎么选都把杏仁分到同样的块里，所以只要核对一次。
      - 每颗杏仁在每个方向上的层号是“排序后的下标 / 每层个数”，用 $S$ 个桶数每块的杏仁数，$S \le n$。
   6. **核对样例 3**：$S = 8$，每层 4 颗。
      - $x$ 排序后第 4、5 个是 2 和 8，有 6 种；
      - $y$ 排序后第 4、5 个是 2 和 8，有 6 种；
      - $z$ 排序后第 4、5 个是 2 和 7，有 5 种。
      - 8 个桶各 1 颗，答案 $6 \cdot 6 \cdot 5 = 180$。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long

   const int MOD = 1e9 + 7;

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int L, W, H, cut[3], n;
       cin >> L >> W >> H >> cut[0] >> cut[1] >> cut[2] >> n;
       vector<array<int, 3>> a(n);
       for (auto &t : a) cin >> t[0] >> t[1] >> t[2];
       int S = (cut[0] + 1) * (cut[1] + 1) * (cut[2] + 1);   // 最大约 1e18，不溢出
       if (n % S != 0) {
           cout << 0 << '\n';
           return 0;
       }
       int ans = 1;
       vector<vector<int>> layer(3, vector<int>(n));      // 每颗杏仁在每个方向上落在第几层
       for (int d = 0; d < 3; d++) {
           vector<int> v(n);
           for (int i = 0; i < n; i++) v[i] = a[i][d];
           sort(v.begin(), v.end());
           int c = n / (cut[d] + 1);
           for (int j = 1; j <= cut[d]; j++) {
               if (v[j * c] == v[j * c - 1]) {             // 分界的两颗在同一层坐标上，切不开
                   cout << 0 << '\n';
                   return 0;
               }
               ans = ans * (v[j * c] - v[j * c - 1]) % MOD;
           }
           for (int i = 0; i < n; i++)
               layer[d][i] = (lower_bound(v.begin(), v.end(), a[i][d]) - v.begin()) / c;
       }
       vector<int> bucket(S, 0);
       for (int i = 0; i < n; i++)
           bucket[(layer[0][i] * (cut[1] + 1) + layer[1][i]) * (cut[2] + 1) + layer[2][i]]++;
       for (int i = 0; i < S; i++) {
           if (bucket[i] != n / S) {
               cout << 0 << '\n';
               return 0;
           }
       }
       cout << ans << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：三次排序 $O(n \log n)$，其余 $O(n + S)$。
   - **$S$ 要先判再开桶**：$p, q, r$ 都到 $10^6$，$S$ 最大约 $10^{18}$。先判 $n \bmod S$，过了才说明 $S \le n$，桶才开得下。
   - **最后的核对不能省**：样例 2 被第一步判掉，但三个方向各自合法、合起来不合法的数据一定有。
   - **层号用 `lower_bound`**：同一坐标的几颗杏仁必须在同一层；分界区间都非空时，取第一次出现的下标除以 $c$ 不会把它们分开。
   - **读入量大**：$3 \cdot 10^6$ 个数，要关同步。

### G Plus Xor：状态只看 a mod 2ᴸ 和 a mod b，每个状态只记最小的 a {#g}

[QOJ #2661 G](https://qoj.ac/contest/2661)，过题 / 交过 179 / 249。

**知识点**：同余最短路、异或只影响低位、Dijkstra。

1. **题面**

   给定整数 $a, b, c$，每次可以做下面两种操作之一：
   - $a \leftarrow a + b$；
   - $a \leftarrow a \oplus b$（$\oplus$ 是按位异或）。

   可以做任意多次，问能不能让 $a$ 最后等于 $c$。

   - **输入**：第一行 $T$（$1 \le T \le 10^3$）。每组一行 $a, b, c$（$0 \le a, c \le 10^{18}$，$1 \le b \le 1000$）。所有数据的 $b^2$ 之和 $\le 10^6$。
   - **输出**：每组一行，能做到输出 `YES`，否则输出 `NO`。

   **样例输入**

   ```text {hl_lines=[2,4,6]}
   5
   1 6 7
   7 5 13
   8 3 16
   7 6 17
   2 7 8
   ```

   **样例输出**

   ```text {hl_lines=[1,3,5]}
   YES
   NO
   YES
   YES
   NO
   ```

2. **思路**

   1. **转化成同余最短路**
      - **只要走到同余且 $\le c$ 的数**：之后一直 $+b$ 就到 $c$，所以只看模 $b$ 余 $c \bmod b$ 的最小可达值是否 $\le c$。
      - **为什么不能只记 $a \bmod b$**：异或的变化量看低位，例如 $b = 3$ 时 $1$ 和 $4$ 模 $3$ 都余 $1$，但 $1 \oplus 3 = 2$、$4 \oplus 3 = 7$，下一跳余数不同。

   2. **状态 $(x, y) = (a \bmod 2^L, a \bmod b)$，同状态只记最小 $a$**
      - **取最小 $2^L > b$**：高位在异或中不变，且必须留满 $L$ 位才能知道 $b$ 最高位对应比特的 0/1，变化量只看 $x$：
        $$a \oplus b = a + \big((x \oplus b) - x\big).$$
      - **转移封闭**：
        - **加 $b$**：走到 $((x + b) \bmod 2^L, y)$，数值 $+b$。
        - **异或 $b$**：走到 $(x \oplus b, (y + (x \oplus b) - x) \bmod b)$，数值 $+(x \oplus b) - x$。
      - **只留最小 $a$**：同状态的两个数做同一串操作，差值始终不变，小的那支严格更优。状态数 $2^L \cdot b < 2b^2$。

   3. **打包消负权边，末尾最多剩 1 次异或**
      - **连续两次异或抵消**：$(u \oplus b) \oplus b = u$，消掉相邻异或后，每个 $\oplus b$ 后面要么紧跟 $+b$，要么是最后一步。
      - **只连两种非负权边跑 Dijkstra**：
        - **加 $b$**：边权 $b > 0$。
        - **异或 $b$ 再加 $b$**：边权 $(x \oplus b) - x + b \ge 0$（异或最多减 $b$）。
      - **尾巴最多 1 次异或**：打包后只剩最后可能落单的 1 个 $\oplus b$（如 `^ + + ^ ^ ^ + ^` 消完后拆成 `(^+)(+)(^+)` 加末尾 1 个 `^`）。

   4. **枚举可达状态判答案**
      - **末尾不异或**：$y = c \bmod b$ 且 $f(x, y) \le c$。
      - **末尾再异或 1 次**：$e = f(x, y) + (x \oplus b) - x$，判 $e \equiv c \pmod b$ 且 $e \le c$。
        - **反例（$a = 8, b = 3, c = 13$）**：$8 \xrightarrow{\oplus 3} 11 \xrightarrow{+3} 14 \xrightarrow{\oplus 3} 13$，只走非负边时模 $3$ 余 $1$ 最小只到 $16$，靠 $f(2, 2) = 14$ 补末尾异或得 $13$。
        - **核对样例第 3 组（$a = 8, b = 3, c = 16$）**：$13 \equiv 16 \pmod 3$ 且 $13 \le 16$，答案 `YES`。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int T;
       cin >> T;
       while (T--) {
           int a, b, c;
           cin >> a >> b >> c;
           int P = 1;
           while (P <= b) P <<= 1;                      // P = 2^L > b
           vector<int> f(P * b, LLONG_MAX);             // 状态 (x, y) 编号为 x * b + y
           priority_queue<pair<int, int>, vector<pair<int, int>>, greater<>> pq;
           f[(a % P) * b + a % b] = a;
           pq.push({a, (a % P) * b + a % b});
           while (!pq.empty()) {
               auto [d, u] = pq.top();
               pq.pop();
               if (d != f[u]) continue;
               int x = u / b, y = u % b;
               int v = ((x + b) % P) * b + y;           // 加 b
               if (d + b < f[v]) {
                   f[v] = d + b;
                   pq.push({f[v], v});
               }
               v = (((x ^ b) + b) % P) * b + ((y + (x ^ b) - x) % b + b) % b;   // 异或 b 再加 b
               if (d + (x ^ b) - x + b < f[v]) {
                   f[v] = d + (x ^ b) - x + b;
                   pq.push({f[v], v});
               }
           }
           bool ok = false;
           for (int x = 0; x < P; x++) {
               for (int y = 0; y < b; y++) {
                   int d = f[x * b + y];
                   if (d == LLONG_MAX) continue;
                   if (y == c % b && d <= c) ok = true;
                   if (((y + (x ^ b) - x) % b + b) % b == c % b && d + (x ^ b) - x <= c) ok = true;
               }
           }
           if (ok) cout << "YES\n";
           else cout << "NO\n";
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：每组 $O(b^2 \log b)$，$\sum b^2 \le 10^6$ 保证总量。
   - **$2^L$ 要严格大于 $b$**：$b$ 正好是 2 的幂时，$L$ 要多取一位，否则异或会碰到第 $L$ 位。
   - **负数取模**：$(x \oplus b) - x$ 可能是负的，C++ 的 `%` 会得到负余数，要加 $b$ 再取模。
   - **别漏了最后一步是异或**：“异或再加”的拆法盖不住以异或结尾的序列，要单独判一次。
   - **不能只看 $a \bmod b$**：异或的变化量取决于低 $L$ 位，只记余数会把不同的状态混在一起。

## 银：J

### J 子矩形计数：加 1 就是异或一段低位全 1，化成两个条件再用字典树数 {#j}

[QOJ #2661 J](https://qoj.ac/contest/2661)，过题 / 交过 90 / 141。

**知识点**：位运算、进位、字典树。

1. **题面**

   给长 $n$ 的序列 $a$ 和长 $m$ 的序列 $b$（$n, m \ge 2$），构造 $n \times m$ 的矩阵 $c_{i,j} = a_i \oplus b_j$。问有多少对 $(i, j)$（$1 \le i < n$，$1 \le j < m$）使得 $2 \times 2$ 子矩形

   $$\begin{pmatrix} c_{i,j} & c_{i,j+1} \\ c_{i+1,j} & c_{i+1,j+1} \end{pmatrix} = \begin{pmatrix} x & x + 1 \\ x + 2 & x + 3 \end{pmatrix}.$$

   - **输入**：第一行 $T$（$1 \le T \le 10^5$）。每组第一行 $n, m$（$2 \le n, m \le 2 \cdot 10^5$），第二行 $a_1, \dots, a_n$，第三行 $b_1, \dots, b_m$（$0 \le a_i, b_j < 2^{30}$）。所有 $n$ 之和、所有 $m$ 之和各不超过 $2 \cdot 10^5$。
   - **输出**：每组一行，满足条件的 $(i, j)$ 个数。

   **样例输入**

   ```text {hl_lines=["2-4","8-10","14-16"]}
   5
   2 2
   0 2
   0 1
   3 3
   6 4 2
   6 7 10
   5 4
   4 6 5 1 3
   1 0 2 3
   7 2
   7 3 1 4 0 0 1
   6 5
   5 5
   1 7 5 3 1
   3 2 7 7 6
   ```

   **样例输出**

   ```text {hl_lines=[1,3,5]}
   1
   2
   1
   0
   6
   ```

2. **思路**

   1. **左右两列迫使 $x$ 为偶数且 $b_j \oplus b_{j+1} = 1$**
      - **加 1 的异或规律**：二进制加 1 会把末尾连续 $s$ 个 `1` 和它前面那个 `0` 全部翻掉，即 $u \oplus (u + 1) = 2^{s+1} - 1$。
      - **两行共享同一个列异或 $D = b_j \oplus b_{j+1}$**：需要同时满足 $x \oplus D = x + 1$ 与 $(x + 2) \oplus D = x + 3$。
      - **$x$ 只能是偶数**：
        - **若 $x$ 为奇数**：$x$ 和 $x + 2$ 末两位一个是 `01`、一个是 `11`，末尾连续 `1` 的个数不同，加 1 翻动的掩码不可能都是同一个 $D$。
        - **若 $x$ 为偶数**：$x$ 和 $x + 2$ 末位都是 `0`，加 1 都只翻第 0 位，所以必有 $D = b_j \oplus b_{j+1} = 1$，且右下角自动满足 $(x + 2) \oplus 1 = x + 3$。

   2. **上下两行钉死 $E = a_i \oplus a_{i+1}$ 和 $x$ 的低 $k$ 位**
      - **左下角满足 $x \oplus E = x + 2$**：因为左下角是 $a_{i+1} \oplus b_j = (a_i \oplus b_j) \oplus (a_i \oplus a_{i+1}) = x \oplus E$。
      - **看偶数 $x$ 加 2 的进位过程**：$x$ 的第 0 位是 `0`，加 2 相当于在第 1 位加 1。进位会一路把第 1 位起连续的 `1` 全翻成 `0`，直到遇到第一个 `0`（设它在第 $k - 1$ 位，$k \ge 2$）翻成 `1` 后停住，更高位不变。
      - **把 $x$ 和 $x + 2$ 的低 $k$ 位对齐**：
        - $x$ 的低 $k$ 位是 $0\,\underbrace{1 \cdots 1}_{k-2}\,0$（值 $= 2^{k-1} - 2$）：第 0 位为 `0`（偶数），中间全是 `1`（让进位传上去），第 $k - 1$ 位为 `0`（让进位在此停住）。
        - $x + 2$ 的低 $k$ 位变成 $1\,\underbrace{0 \cdots 0}_{k-2}\,0$。
        - 两式按位异或得到 $E = x \oplus (x + 2)$ 的二进制必为 $\underbrace{1 \cdots 1}_{k-1}\,0$（值 $= 2^k - 2$）。
      - **反过来，合法的 $E$ 唯一决定 $k$ 和 $x$ 的低 $k$ 位**：$E$ 必须是 $2^k - 2$（$k \ge 2$），且 $x$ 的低 $k$ 位必须恰好是 $2^{k-1} - 2$（进位既不能提前停，也不能继续往高位传）。
        - **例子（$k = 4$，$E = 14 = (1110)_2$）**：$x$ 的低 4 位必为 $(0110)_2 = 6$，此时 $\cdots 0110 + 2 = \cdots 1000$，异或正好是 $1110$。若低 4 位是 `0010` 则进位提前停（异或为 `0110`），若是 `1110` 则会继续进到第 4 位（异或为 `11110`）。

   3. **把条件拆成独立的两边，用 01 字典树按低位往高位计数**
      - **固定满足 $E = 2^k - 2$ 的行 $i$，合法列 $j$ 只需满足两条**：
        - $b_j \oplus b_{j+1} = 1$。
        - $a_i \oplus b_j$ 的低 $k$ 位为 $2^{k-1} - 2$，等价于 $b_j$ 的低 $k$ 位等于 $a_i \oplus (2^{k-1} - 2)$ 的低 $k$ 位。
      - **低位字典树统计**：把所有满足 $b_j \oplus b_{j+1} = 1$ 的 $b_j$ 从第 0 位往高位插进 01 字典树并累计经过次数；对每个合法的 $i$ 沿 $a_i \oplus (2^{k-1} - 2)$ 走 $k$ 步，停住结点的计数就是合法 $j$ 的个数。
        - **核对样例第 2 组（$a = (6, 4, 2)$，$b = (6, 7, 10)$）**：只有 $j = 1$ 满足 $6 \oplus 7 = 1$，树里只有 $b_1 = 6$。
        - **$i = 1$**：$E = 6 \oplus 4 = 2 = 2^2 - 2$（$k = 2$），目标低 2 位 $(6 \oplus 0) \bmod 4 = 2$，匹配 $b_1 \bmod 4 = 2$，子矩形 $(0, 1; 2, 3)$。
        - **$i = 2$**：$E = 4 \oplus 2 = 6 = 2^3 - 2$（$k = 3$），目标低 3 位 $(4 \oplus 2) \bmod 8 = 6$，匹配 $b_1 \bmod 8 = 6$，子矩形 $(2, 3; 4, 5)$，合计 2。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long

   const int N = 200000 * 31 + 10;
   int ch[N][2], cnt[N], tot;

   int newNode() {
       tot++;
       ch[tot][0] = ch[tot][1] = 0;
       cnt[tot] = 0;
       return tot;
   }

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int T;
       cin >> T;
       while (T--) {
           int n, m;
           cin >> n >> m;
           vector<int> a(n), b(m);
           for (auto &x : a) cin >> x;
           for (auto &x : b) cin >> x;
           tot = 0;
           int root = newNode();
           for (int j = 0; j + 1 < m; j++) {
               if ((b[j] ^ b[j + 1]) != 1) continue;
               int u = root;
               for (int t = 0; t < 30; t++) {           // 从低位往高位插
                   int bit = (b[j] >> t) & 1;
                   if (!ch[u][bit]) ch[u][bit] = newNode();
                   u = ch[u][bit];
                   cnt[u]++;
               }
           }
           int ans = 0;
           for (int i = 0; i + 1 < n; i++) {
               int E = a[i] ^ a[i + 1];
               if (E < 2 || ((E + 2) & (E + 1)) != 0) continue;   // E 要是 2^k - 2
               int k = __builtin_ctzll(E + 2);
               int want = a[i] ^ ((1LL << (k - 1)) - 2);
               int u = root;
               for (int t = 0; t < k && u; t++) u = ch[u][(want >> t) & 1];
               if (u) ans += cnt[u];
           }
           cout << ans << '\n';
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：插入和查询都是 30 层，总共 $O((\sum n + \sum m) \cdot 30)$。
   - **答案开 `long long`**：最多 $(n-1)(m-1)$ 对，能到 $4 \cdot 10^{10}$。
   - **$k$ 的范围**：$E < 2^{30}$，所以 $k \le 30$，字典树插 30 层够用。
   - **$x$ 不能是奇数**：只用“差是 1、2、3”去凑会漏掉奇偶的讨论，第 2 步要先排除奇数。
   - **多组数据清字典树**：每组只清用到的结点，按 $\sum m$ 开全局数组。

## 金：I、D

### I 笨蛋题 II：按“哪些下标是一组”数，再用恰好与钦定互换 {#i}

[QOJ #2661 I](https://qoj.ac/contest/2661)（只有比赛页），过题 / 交过 53 / 60，时限 1.5 秒。

**知识点**：期望的线性性、恰好与钦定互换（二项式反演）、从大到小插入数排列、和式按每个数独立拆成乘积。

1. **题面**

   对长度为 $n$ 的排列 $p$，设 $g(p)$ 是前缀最大值的值组成的集合，即所有满足“比前面的数都大”的 $p_i$。从所有长度为 $n$ 的排列中独立、均匀地随机选 $k$ 个排列 $p_1, \dots, p_k$（可以重复），求 $g(p_1), \dots, g(p_k)$ 中期望有多少个不同的集合，答案对 $998244353$ 取模。

   - **输入**：一行两个整数 $n$、$k$（$1 \le n, k \le 5000$）。
   - **输出**：一行一个整数，表示答案对 $998244353$ 取模的结果。

   **样例 1 输入**

   ```text
   1 1
   ```

   **样例 1 输出**

   ```text
   1
   ```

   **样例 2 输入**

   ```text
   3 2
   ```

   **样例 2 输出**

   ```text
   388206139
   ```

   **样例 3 输入**

   ```text
   3 4
   ```

   **样例 3 输出**

   ```text
   408232647
   ```

   **样例 4 输入**

   ```text
   112 646
   ```

   **样例 4 输出**

   ```text
   928854225
   ```

   题面的样例说明：样例 2 的答案是 $\frac{31}{18}$，样例 3 的答案是 $\frac{1711}{648}$。

2. **思路**
   1. **按等价类计数，用二项式反演把“恰好”转成“钦定”**：把 $k$ 个排列按 $g(p)$ 相等分组，不同集合个数即组数。设 $f_p$ 为某指定 $p$ 个下标**恰好**构成一组的概率，$s_j$ 为指定 $j$ 个排列集合全相同（其余不管）的概率。由期望线性性以及 $s_j = \sum_{p=j}^{k} \binom{k-j}{p-j} f_p$，反演得
      $$\begin{aligned} \text{ans} &= \sum_{p=1}^{k} \binom{k}{p} f_p, \\ f_p &= \sum_{j=p}^{k} (-1)^{j-p} \binom{k-p}{j-p} s_j. \end{aligned}$$
      - **化简为一重和**：交换求和次序（或直接对每个集合 $S$ 展开“至少出现一次”的概率 $1 - (1 - q_S)^k$），均可直接得到 $\text{ans} = \sum_{j=1}^{k} (-1)^{j-1} \binom{k}{j} s_j$。
   2. **从大到小插入，算单个集合 $S$ 的概率 $q_S$**：记 $q_S = \Pr[g(p) = S]$，则 $s_j = \sum_S q_S^j$。把 $n, n-1, \dots, 1$ 依次插入排列，插 $x$ 时已有 $n - x$ 个比它大的数，共 $n - x + 1$ 个空位：
      - **$x \in S$**：必须插在最前面（$1$ 种），之后插入的更小数不影响它仍是前缀最大值。
      - **$x \notin S$**：插在任意非最前位置（$n - x$ 种）。
      - **乘起来**：$n$ 必在 $S$ 中，其余各数独立，故
        $$q_S = \frac{1}{n!} \prod_{x \notin S} (n - x).$$
   3. **把 $2^{n-1}$ 个集合的和拆成乘积**：$x = 1, \dots, n - 1$ 各自独立决定在不在 $S$ 中（在贡献 $1$，不在贡献 $(n - x)^j$），由乘法分配律：
      $$\begin{aligned} s_j &= \frac{1}{(n!)^j} \sum_S \prod_{x \notin S} (n - x)^j \\ &= \frac{1}{(n!)^j} \prod_{m=1}^{n-1} \left(1 + m^j\right). \end{aligned}$$
      外层枚举 $j = 1 \dots k$、同步递推 $m^j$，$O(nk)$ 算出全部 $s_j$。
      - **核对样例 2（$n = 3$、$k = 2$）**：$s_1 = 1$，$s_2 = \frac{(1+1)(1+4)}{36} = \frac{5}{18}$，代入得 $2\left(1 - \frac{5}{18}\right) + \frac{5}{18} = \frac{31}{18}$，与样例说明一致。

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

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n, k;
       cin >> n >> k;
       int fn = 1;
       for (int i = 1; i <= n; i++) fn = fn * i % M;
       // s_j = Π_{m=1}^{n-1} (1 + m^j) / (n!)^j，pw[m] 存 m^j
       vector<int> s(k + 1), pw(n, 1);
       for (int j = 1; j <= k; j++) {
           int prod = 1;
           for (int m = 1; m <= n - 1; m++) {
               pw[m] = pw[m] * m % M;
               prod = prod * (1 + pw[m]) % M;
           }
           s[j] = prod * qp(qp(fn, j)) % M;
       }
       vector<vector<int>> C(k + 1, vector<int>(k + 1, 0));
       for (int i = 0; i <= k; i++) {
           C[i][0] = 1;
           for (int j = 1; j <= i; j++) C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % M;
       }
       // ans = Σ_p C(k,p) Σ_{j>=p} C(k-p, j-p) (-1)^{j-p} s_j
       int ans = 0;
       for (int p = 1; p <= k; p++) {
           int t = 0;
           for (int j = p; j <= k; j++) {
               if ((j - p) % 2 == 0) t = (t + C[k - p][j - p] * s[j]) % M;
               else t = (t - C[k - p][j - p] * s[j] % M + M) % M;
           }
           ans = (ans + C[k][p] * t) % M;
       }
       cout << ans << "\n";
   }
   ```

3. **复杂度和坑**
   - **复杂度**：算 $s$ 是 $O(nk)$，双重和是 $O(k^2)$，都是 $2.5 \times 10^7$ 级。
   - **乘积只到 $n - 1$**：$x = n$ 时 $n - x = 0$，它一定是前缀最大值，不参与“在不在 $S$ 里”的选择。
   - **$s_j$ 别和题面的 $g(p)$ 混**：$g(p)$ 是一个排列的集合，$s_j$ 是 $j$ 个排列集合全相同的概率。
   - **两重和可以交换成一重**：交换求和次序后 $\text{ans} = \sum_{j=1}^{k} (-1)^{j+1} \binom{k}{j} s_j$。它也等于对每个集合 $S$ 求“至少出现一次”的概率 $1 - (1 - q_S)^k$ 再求和，按二项式定理展开就是这个式子。复杂度瓶颈在算 $s$，两种写法一样快。

### D 树的直径：以中心为根，从中心往下逐层保留孩子数最少的点 {#d}

[QOJ #2661 D](https://qoj.ac/contest/2661)，过题 / 交过 34 / 71。

**知识点**：树的直径和中心、贪心构造、按层 BFS 求字典序最小路径。

1. **题面**

   给一棵 $n$ 个点的无根树，要给每个点填一个权值，权值是 $1 \sim n$ 的排列。对一种填法，看树上所有的直径（最长简单路径），把路径上的点权按顺序排成序列（两个方向都算），取字典序最大的那条。要让这条“字典序最大的直径”的序列字典序尽量小，输出这个序列。

   - **输入**：第一行 $T$（$1 \le T \le 10^5$）。每组第一行 $n$（$2 \le n \le 2 \cdot 10^5$），接下来 $n - 1$ 行每行一条边 $u, v$。所有 $n$ 之和 $\le 2 \cdot 10^5$。
   - **输出**：每组一行，最优情况下字典序最大的直径的点权序列。

   **样例输入**

   ```text {hl_lines=["2-6","11-16","25-34"]}
   5
   5
   1 2
   1 3
   2 4
   2 5
   4
   1 2
   1 3
   1 4
   6
   1 2
   1 3
   2 4
   2 5
   3 6
   8
   1 2
   2 3
   1 4
   2 5
   3 6
   1 7
   7 8
   10
   1 2
   2 3
   2 4
   4 7
   4 8
   1 5
   5 6
   6 9
   1 10
   ```

   **样例输出**

   ```text {hl_lines=[1,3,5]}
   3 4 5 1
   3 4 2
   3 4 5 6 1
   2 3 4 5 6 1
   3 4 5 6 7 8 1
   ```

2. **思路**

   1. **以直径中心为根**：所有直径都经过中心。直径边数是偶数时中心是一个点；是奇数时中心是一条边，在边中间加一个不占权值的虚点当根，它正好有两个孩子。记直径端点到根的深度都是 $H$。
   2. **只看“好点”**：子树里有深度 $H$ 的点的点叫好点，只有好点会出现在直径上。设深度 $H$ 的点（直径端点）有 $k$ 个，$d_v$ 是 $v$ 的好孩子个数。
   3. **端点填 $1 \sim k$，序列从 $k$ 开始**：直径序列的第一个数是某个端点的权值，$k$ 个端点里最大的至少是 $k$。把 $1 \sim k$ 都给端点，第一个数就是最小的 $k$，其余点的权值都 $> k$。
   4. **前半段是 $k, k+1, \dots$**：从权值 $k$ 的端点走到根的路径是唯一的，路上每个点都要尽量小，依次填 $k + 1, k + 2, \dots$。根是实点时根也接着填。
   5. **后半段每一步都走权值最大的好孩子**：字典序最大的直径到了某个点，下一步一定走它权值最大的好孩子。要让这个最大值小，就把它的好孩子连着填最小的几个数，最大的那个就是“上一个数 + 孩子个数”。
      - **根**：起点那一支已经填过，剩下 $d_{\text{root}} - 1$ 个好孩子，第一个数是 $\text{根的权值} + d_{\text{root}} - 1$。虚根只剩另一边一个孩子，第一个数是前半段最后一个数加 1。
      - **中间**：路径上的点 $v_1, v_2, \dots, v_{H-1}$ 依次加上 $d_{v_1}, d_{v_2}, \dots$。
      - **最后一个端点**：$v_{H-1}$ 的好孩子都是端点，给它们 $1 \sim d_{v_{H-1}}$，序列最后一个数是 $d_{v_{H-1}}$。
   6. **选孩子数序列字典序最小的一条路**：前半段和后半段的第一个数都不受选法影响，后面每个数都由 $d_{v_1}, d_{v_2}, \dots, d_{v_{H-1}}$ 决定。所以要找一条从根往下到深度 $H$ 的好点路径，让 $(d_{v_1}, \dots, d_{v_{H-1}})$ 字典序最小，起点端点放在别的分支里。
   7. **按层 BFS**：所有路径一样长，逐层比较就行。当前层只保留 $d$ 最小的点，下一层是它们的好孩子，再保留最小的，一直到第 $H - 1$ 层。
      - 核对样例第 5 组：直径 7–4–2–1–5–6–9 有 6 条边，中心是 1，$H = 3$，端点 7、8、9，$k = 3$。前半段是 $3, 4, 5$，根填 6。根的好孩子是 2 和 5，第一个数是 $6 + 2 - 1 = 7$。
      - 第 1 层：$d_2 = 1$（好孩子只有 4），$d_5 = 1$，都保留。第 2 层：$d_4 = 2$，$d_6 = 1$，保留 6。
      - 后半段是 $7, 7 + d_5 = 8$，最后一个数是 $d_6 = 1$。答案 `3 4 5 6 7 8 1`，起点在 7 或 8。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int T;
       cin >> T;
       while (T--) {
           int n;
           cin >> n;
           vector<vector<int>> g(n + 1);
           for (int i = 1; i < n; i++) {
               int u, v;
               cin >> u >> v;
               g[u].push_back(v);
               g[v].push_back(u);
           }
           vector<int> dep(n + 1), par(n + 1), order;
           auto bfs = [&](vector<int> src, int d0) {   // 多源 BFS，源点深度 d0、父亲 0
               fill(dep.begin(), dep.end(), -1);
               order.clear();
               for (int s : src) {
                   dep[s] = d0;
                   par[s] = 0;
                   order.push_back(s);
               }
               for (int h = 0; h < (int)order.size(); h++) {
                   int u = order[h];
                   for (int v : g[u]) {
                       if (dep[v] != -1) continue;
                       dep[v] = dep[u] + 1;
                       par[v] = u;
                       order.push_back(v);
                   }
               }
           };
           bfs({1}, 0);
           int A = order.back();
           bfs({A}, 0);
           int B = order.back(), D = dep[B];
           vector<int> path;                                  // 直径上的点，从 B 到 A
           for (int v = B; v != 0; v = par[v]) path.push_back(v);
           bool realRoot = (D % 2 == 0);
           int root = 0;
           if (realRoot) {
               root = path[D / 2];
               bfs({root}, 0);
           } else {
               bfs({path[D / 2], path[D / 2 + 1]}, 1);        // 虚根在两点中间，两点深度都是 1
           }
           int H = 0;
           for (int v = 1; v <= n; v++) H = max(H, dep[v]);
           vector<int> good(n + 1, 0), d(n + 1, 0);
           int k = 0;
           for (int v = 1; v <= n; v++) {
               if (dep[v] == H) {
                   good[v] = 1;
                   k++;
               }
           }
           for (int h = n - 1; h >= 0; h--) {                 // 倒着扫 BFS 序，孩子先于父亲
               int v = order[h];
               if (good[v] && par[v] != 0) {
                   good[par[v]] = 1;
                   d[par[v]]++;
               }
           }
           vector<int> cur;                                   // 第 1 层的候选
           if (realRoot) {
               for (int v : g[root])
                   if (good[v]) cur.push_back(v);
           } else {
               cur = {path[D / 2], path[D / 2 + 1]};
           }
           vector<int> mins;                                  // 每层保留下来的最小孩子数
           for (int layer = 1; layer <= H - 1; layer++) {
               int mn = LLONG_MAX;
               for (int v : cur) mn = min(mn, d[v]);
               mins.push_back(mn);
               vector<int> nxt;
               for (int v : cur) {
                   if (d[v] != mn) continue;
                   for (int w : g[v])
                       if (par[w] == v && good[w]) nxt.push_back(w);
               }
               cur = nxt;
           }
           vector<int> ans;
           for (int i = 0; i < H; i++) ans.push_back(k + i);  // 前半段：端点到深度 1
           int val;
           if (realRoot) {
               ans.push_back(k + H);                          // 根
               val = k + H + d[root] - 1;
           } else {
               val = k + H;
           }
           if (H == 1) {                                      // 根的好孩子直接是端点
               if (realRoot) ans.push_back(d[root] - 1);
               else ans.push_back(1);
           } else {
               ans.push_back(val);
               for (int i = 0; i + 2 < H; i++) {
                   val += mins[i];
                   ans.push_back(val);
               }
               ans.push_back(mins[H - 2]);                    // 最后一个端点
           }
           for (int i = 0; i < (int)ans.size(); i++) cout << ans[i] << " \n"[i + 1 == (int)ans.size()];
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：几次 BFS 加一次按层扫描，每组 $O(n)$。
   - **直径边数分奇偶**：奇数时中心是一条边，加虚根处理；虚根不占权值，后半段第一个数是前半段最后一个数加 1。
   - **根的孩子数要减 1**：实根的好孩子里有一个是起点那一支，已经填过了，后半段第一步只剩 $d_{\text{root}} - 1$ 个。
   - **$H = 1$ 单独处理**：根的好孩子直接是端点，序列是 $k$、根、最后一个端点三个数，没有中间层。
   - **最后一个数不是累加值**：最后一步走到端点，端点的权值在 $1 \sim k$ 里，等于最后一个内部点的孩子数，不能接着往上加。
   - **只在好点里比**：不通向深度 $H$ 的孩子不在任何直径上，它的权值随便填，不参与比较，也不算进 $d$。
