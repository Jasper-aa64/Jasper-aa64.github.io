---
title: "2024 ICPC 香港站"
date: 2026-12-09T00:00:00+08:00
slug: "regional-2024-hongkong"
description: "2024 ICPC 香港站，浙江大学命题。金线以内 5 题：C 起点只能是最大值；K 能删出来当且仅当是子序列，且 s 以 L 开头时 t 也以 L 开头、s 以 R 结尾时 t 也以 R 结尾；L 每条路径在每条反对角线上正好一格，按主对角线从右上往左下逐条修，最后只剩第一列和最后一行；G 字典树上答案是 Σ⌊sz/k⌋，插入时只更新 sz 的约数；H 顺子每种最多 2 个，枚举 3⁶ 种顺子组合，再用模 3 前缀桶加双指针计数。"
contest: station
weight: 33
build:
  list: local
math: true
toc: true
---

2024 ICPC 香港站 2024 年 12 月 22 日比，正式队 149 支。官方题目分析的封面写着 By Zhejiang University，题目由浙江大学出。铜线 2 题、银线 3 题、金线 5 题，分档与浙大几套题的共同考点见 [浙大命题区域赛总览](/zh/algo/zju-contests/#hongkong-2024)。

这一页写金线以内的 5 题。题目在 [QOJ #1885](https://qoj.ac/contest/1885)（只有比赛页），官方有一份英文题目分析。每题按“题面 → 思路 → 代码 → 复杂度和坑”写，题面照原题的格式，样例用官方样例。思路按官方题解讲，代码没在本地跑过，对错以 QOJ 的评测为准。

<style>.chroma .line.hl{background:rgba(56,139,253,.15)}</style>

| 题 | 过题 / 交过 | 档 |
| --- | --- | --- |
| C The Story of Emperor Bie | 149 / 149 | 签到 |
| K LR String | 128 / 149 | 签到 |
| L Flipping Paths | 44 / 83 | 银 |
| G Yelkrab | 24 / 31 | 金 |
| H Mah-jong | 16 / 65 | 金 |
| B Defeat the Enemies | 12 / 19 | 金线外 |
| F Money Game 2 | 10 / 43 | 金线外 |
| E Concave Hull | 2 / 13 | 金线外 |
| A General Symmetry | 0 / 9 | 金线外 |
| J Reconstruction | 0 / 5 | 金线外 |
| D Master of Both VI | 0 / 5 | 金线外 |
| I Ma Meilleure Ennemie | 0 / 4 | 金线外 |
| M Godzilla | 0 / 3 | 金线外 |

过题、交过都只算正式队，取自 XCPCIO 的终榜；交过不算只有编译错误的队。官方按想法难度排的顺序是 C < K < L < H < G < B < F < E < D < A < J < I < M，赛时 G 比 H 过得多。

## 签到：C、K

### C The Story of Emperor Bie：起点只能是最大值，所有最大值都行 {#c}

[QOJ #1885 C](https://qoj.ac/contest/1885)，过题 / 交过 149 / 149。

**知识点**：结论题、倒推。

1. **题面**

   要造一个长 $n$ 的数组 $A$。先选起点 $p$，给 $A_p$ 填一个正整数，令 $l = r = p$。然后做 $n - 1$ 次操作，每次二选一：
   - **向左扩**（要求 $l > 1$）：选 $0 \le k < A_r$，令 $A_{l-1} = A_r - k$，$l$ 减 1。
   - **向右扩**（要求 $r < n$）：选 $0 \le k < A_l$，令 $A_{r+1} = A_l - k$，$r$ 加 1。

   给出最后的数组，求所有可能的起点 $p$。

   - **输入**：第一行 $T$（$1 \le T \le 10^5$）。每组第一行 $n$（$1 \le n \le 5 \cdot 10^5$），第二行 $A_1, \dots, A_n$（$1 \le A_i \le 10^9$）。所有 $n$ 之和 $\le 5 \cdot 10^5$，保证至少有一个合法的 $p$。
   - **输出**：每组一行，从小到大输出所有可能的 $p$。

   **样例输入**

   ```text {hl_lines=["2-3","6-7"]}
   3
   1
   5
   2
   1 3
   3
   3 3 3
   ```

   **样例输出**

   ```text {hl_lines=[1,3]}
   1
   2
   1 2 3
   ```

2. **思路**

   1. **新加的数不超过另一端**：向左扩填的是 $A_r - k \le A_r$，向右扩填的是 $A_l - k \le A_l$。归纳下去，每个数都不超过 $A_p$，所以 $A_p$ 必须是最大值。
   2. **所有最大值都行**：倒着看，每次从当前区间删掉一个端点，删掉的数要不超过另一端。只要 $p$ 是最大值，总能删一个不是 $p$ 的端点：
      - $p$ 在区间中间：两端的数一大一小，删小的那个，它不超过另一端；
      - $p$ 就是左端点：右端点不超过最大值 $A_p$，删右端点；
      - $p$ 就是右端点：同理删左端点。
      - 核对样例：`1 3` 只有 2 号是最大值；`3 3 3` 三个都是。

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
           vector<int> a(n + 1);
           int mx = 0;
           for (int i = 1; i <= n; i++) {
               cin >> a[i];
               mx = max(mx, a[i]);
           }
           vector<int> ans;
           for (int i = 1; i <= n; i++)
               if (a[i] == mx) ans.push_back(i);
           for (int i = 0; i < (int)ans.size(); i++) cout << ans[i] << " \n"[i + 1 == (int)ans.size()];
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：每组 $O(n)$。
   - **向左扩看的是右端点**：题面里左扩用 $A_r$、右扩用 $A_l$，容易看反。看反了会去想“单调”之类的条件，其实结论只和最大值有关。

### K LR String：子序列，再加开头、结尾两个条件 {#k}

[QOJ #1885 K](https://qoj.ac/contest/1885)，过题 / 交过 128 / 149。

**知识点**：子序列判定、找不能删的字符。

1. **题面**

   字符串 $s$ 只含 `L` 和 `R`。每次操作可以：
   - 选一个不在开头的 `L`，删掉它左边紧挨着的字符；
   - 选一个不在结尾的 `R`，删掉它右边紧挨着的字符。

   有 $q$ 个询问，每个给一个串 $t_i$，问 $s$ 能否经过若干次操作变成 $t_i$。

   - **输入**：第一行 $T$（$1 \le T \le 10^5$）。每组第一行 $s$（$1 \le |s| \le 5 \cdot 10^5$），第二行 $q$（$1 \le q \le 5 \cdot 10^5$），接下来 $q$ 行每行一个 $t_i$（$1 \le |t_i| \le |s|$）。所有 $|s|$、所有 $q$、所有 $|t_i|$ 之和各不超过 $10^6$。
   - **输出**：每个询问一行，能变成输出 `YES`，否则输出 `NO`。

   **样例输入**

   ```text {hl_lines=["2-7"]}
   2
   RRLLRRLL
   4
   LLLLL
   LLR
   LRLR
   R
   RLLLLLL
   3
   LLLLL
   RL
   RRL
   ```

   **样例输出**

   ```text {hl_lines=["1-4"]}
   NO
   YES
   NO
   YES
   YES
   YES
   NO
   ```

2. **思路**

   1. **看保留下来的字符把删掉的字符分成几段**：每一段都要被删光。
      - 段左边保留的是 `R`：它能把右边的字符一个个吃掉。
      - 段右边保留的是 `L`：它能把左边的字符一个个吃掉。
      - 左边是 `L`、右边是 `R`：这一段剩最后一个字符时，左邻居 `L` 只删左边，右邻居 `R` 只删右边，它自己也删不掉自己，所以这一段必须是空的。
      - 开头那段（第一个保留字符左边）：第一个保留的是 `L` 才能删光；最后那段同理，最后一个保留的是 `R` 才能删光。
   2. **所以 $t$ 能变出来，当且仅当它在 $s$ 里有一种匹配位置满足**：
      - $t$ 以 `R` 开头时，这个 `R` 匹配在 $s_1$；
      - $t$ 以 `L` 结尾时，这个 `L` 匹配在 $s$ 的最后一位；
      - $t$ 里每对相邻的 `LR` 匹配到 $s$ 里相邻的两个位置。
   3. **第三条总能调出来**：`L` 匹配在 $x$、`R` 匹配在 $y > x$ 时，$s_x \dots s_y$ 从 `L` 变到 `R`，中间一定有一对相邻的 `LR`。把这对 `L`、`R` 都往中间挪过去，不影响前后其他字符的匹配。
   4. **前两条化成对 $s$ 的条件**：$t$ 是子序列时，以 `R` 开头能匹配到 $s_1$ 当且仅当 $s_1$ 是 `R`；以 `L` 结尾同理。所以最后的条件是：
      - $t$ 是 $s$ 的子序列；
      - $s$ 以 `L` 开头时，$t$ 也要以 `L` 开头；
      - $s$ 以 `R` 结尾时，$t$ 也要以 `R` 结尾。
      - 核对样例第 1 组：$s$ 以 `R` 开头、`L` 结尾，两个附加条件都不起作用。`LLLLL` 有 5 个 `L` 而 $s$ 只有 4 个，不是子序列；`LRLR` 在最后一个 `R` 之后找不到 `R`，也不是；`LLR`、`R` 是子序列，输出 `YES`。
   5. **官方题目分析把字母写反了**：幻灯片上写的是“$s$ 以 R 开头时 $t$ 以 R 开头”。按那个写，样例第 1 组的 `LLR` 会判成 `NO`，和样例输出对不上。
   6. **子序列判定**：预处理每个位置往后下一个 `L`、下一个 `R` 的位置，每个询问 $O(|t|)$ 跳完。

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
           string s;
           int q;
           cin >> s >> q;
           int n = s.size();
           vector<array<int, 2>> nxt(n + 1);          // nxt[i][c]：i 及以后第一个字符 c 的位置，没有就是 n
           nxt[n] = {n, n};
           for (int i = n - 1; i >= 0; i--) {
               nxt[i] = nxt[i + 1];
               nxt[i][s[i] == 'R'] = i;
           }
           while (q--) {
               string t;
               cin >> t;
               bool ok = true;
               if (s[0] == 'L' && t[0] == 'R') ok = false;
               if (s[n - 1] == 'R' && t.back() == 'L') ok = false;
               int pos = 0;
               for (char ch : t) {
                   if (!ok) break;
                   int j = nxt[pos][ch == 'R'];
                   if (j == n) ok = false;
                   else pos = j + 1;
               }
               if (ok) cout << "YES\n";
               else cout << "NO\n";
           }
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：预处理 $O(|s|)$，每个询问 $O(|t|)$。
   - **别照抄官方幻灯片的条件**：两个字母写反了，用样例核对一下就能发现。
   - **`nxt[pos]` 越界**：`pos` 最大到 $n$，数组要开到 $n + 1$，`nxt[n]` 填“没有”。
   - **输出量大**：$\sum q$ 到 $10^6$，用 `'\n'` 不要用 `endl`。

## 银：L

### L Flipping Paths：按主对角线从右上往左下逐条修，最后只剩第一列和最后一行 {#l}

[QOJ #1885 L](https://qoj.ac/contest/1885)，过题 / 交过 44 / 83。

**知识点**：构造、奇偶不变量、对角线。

1. **题面**

   $n \times m$ 的格子纸，每格黑或白。每次操作画一条从左上 $(1, 1)$ 到右下 $(n, m)$、只往右或往下走的路径，把路径上每格的颜色翻转。最多 400 次操作，要让所有格子同色，或者判断做不到。

   - **输入**：第一行 $T$（$1 \le T \le 500$）。每组第一行 $n, m$（$1 \le n, m \le 200$，$nm \ge 2$），接下来 $n$ 行每行 $m$ 个字符，`W` 或 `B`。所有 $n$ 之和、所有 $m$ 之和各不超过 1000。
   - **输出**：做不到输出 `NO`。做得到先输出 `YES`，再输出操作数 $k$（$0 \le k \le 400$），接下来 $k$ 行每行一条路径，用 `R`（右）和 `D`（下）表示。

   **样例输入**

   ```text {hl_lines=["2-5","8-10"]}
   4
   3 3
   WBB
   BWB
   BBW
   1 5
   WWWWW
   2 2
   BB
   BB
   4 1
   W
   B
   B
   W
   ```

   **样例输出**

   ```text {hl_lines=["1-4","7-8"]}
   YES
   2
   RRDD
   DDRR
   YES
   0
   YES
   0
   NO
   ```

2. **思路**

   1. **先定目标颜色**：两种颜色都试一遍，下面说的“错格”是颜色和目标不同的格子。
   2. **每条路径在每条反对角线上正好一格**：路径每走一步 $i + j$ 加 1，所以在每条 $i + j = s$ 上正好经过一格。每次操作让每条反对角线上错格数的奇偶同时翻转。所以有解的必要条件是：所有反对角线上错格数的奇偶相同。
   3. **逐条修主对角线**：主对角线 $d = j - i$ 从右上角 $d = m - 1$ 往左下修到 $d = 2 - n$。修第 $D$ 条时，路径沿着它左下方的第 $D - 1$ 条走：
      - **起点段**：从 $(1, 1)$ 直走到第 $D - 1$ 条的左上端（在第一行或第一列）。
      - **中间段**：从第 $D - 1$ 条的一格 $(i, j)$ 到下一格 $(i + 1, j + 1)$ 有两种走法。第 $D$ 条上的 $(i, j + 1)$ 是错格就走 `RD` 经过它，否则走 `DR` 经过第 $D - 2$ 条上的 $(i + 1, j)$。
      - **终点段**：从第 $D - 1$ 条的右下端直走到 $(n, m)$（沿最后一列或最后一行）。
   4. **这条路径不碰已经修好的格子**：它碰到的格子都在第 $D$ 条及以下，例外只有第一列和最后一行的格子。第 $D$ 条上不在第一列、不在最后一行的格子，正好错的被翻、对的不动。从右上往左下修，后面的路径不会再碰前面修好的格子，第一列和最后一行除外。
   5. **最后只剩第一列和最后一行**：每条反对角线上正好有一个格子在第一列或最后一行。按第 2 步，所有反对角线奇偶相同，所以这些格子要么全错、要么全对。全错就再走一次 `D…DR…R`（先沿第一列往下、再沿最后一行往右），正好翻这些格子。
   6. **检查**：最后全对就输出，两种颜色都不行就是 `NO`。主对角线一共 $n + m - 1$ 条，修了 $n + m - 2$ 条，加上收尾最多 $n + m - 1 \le 399$ 次。
      - 核对样例第 1 组，目标白色：第 2 条对角线上 $(1, 3)$ 错，路径 `R` + `RD` + `D` = `RRDD`，翻完后剩下的错格正好是第一列和第三行，收尾 `DDRR`，和样例输出一样。
      - 样例第 4 组：目标白色时第 3、4 条反对角线上错格数是 1、1，第 2 条是 0，奇偶不同；目标黑色同理，输出 `NO`。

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
           int n, m;
           cin >> n >> m;
           vector<string> c(n);
           for (auto &row : c) cin >> row;
           bool found = false;
           for (char target : {'W', 'B'}) {
               vector<vector<int>> w(n + 2, vector<int>(m + 2, 0));   // 1 表示错格
               for (int i = 1; i <= n; i++)
                   for (int j = 1; j <= m; j++) w[i][j] = (c[i - 1][j - 1] != target);
               vector<string> ops;
               auto apply = [&](const string &path) {
                   int i = 1, j = 1;
                   w[i][j] ^= 1;
                   for (char ch : path) {
                       if (ch == 'R') j++;
                       else i++;
                       w[i][j] ^= 1;
                   }
                   ops.push_back(path);
               };
               for (int D = m - 1; D >= 2 - n; D--) {
                   bool need = false;                   // 第 D 条上不在第一列、不在最后一行的错格
                   for (int i = max(1LL, 2 - D); i <= n - 1 && i + D <= m; i++)
                       if (w[i][i + D]) need = true;
                   if (!need) continue;
                   int i = 1, j = D;                     // 第 D-1 条的左上端
                   if (D - 1 < 0) {
                       i = 2 - D;
                       j = 1;
                   }
                   string path = string(j - 1, 'R') + string(i - 1, 'D');
                   while (i + 1 <= n && j + 1 <= m) {
                       if (w[i][j + 1]) path += "RD";
                       else path += "DR";
                       i++;
                       j++;
                   }
                   path += string(n - i, 'D') + string(m - j, 'R');
                   apply(path);
               }
               bool anyWrong = false;
               for (int i = 1; i <= n; i++)
                   for (int j = 1; j <= m; j++)
                       if (w[i][j]) anyWrong = true;
               if (anyWrong) apply(string(n - 1, 'D') + string(m - 1, 'R'));
               bool allRight = true;
               for (int i = 1; i <= n; i++)
                   for (int j = 1; j <= m; j++)
                       if (w[i][j]) allRight = false;
               if (allRight) {
                   cout << "YES\n" << ops.size() << '\n';
                   for (auto &p : ops) cout << p << '\n';
                   found = true;
                   break;
               }
           }
           if (!found) cout << "NO\n";
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：最多 $n + m - 1$ 条路径，每条 $O(n + m)$，判断要不要修是 $O(\min(n, m))$，每组 $O((n + m)^2)$。
   - **不用先判奇偶**：直接按构造做，最后检查是否全对；有解时构造一定成功，无解时检查不过。
   - **修的顺序必须从右上往左下**：修第 $D$ 条的路径会弄乱第 $D - 1$、$D - 2$ 条，它们要在后面修。
   - **第一列和最后一行留到最后**：起点段会走第一列，终点段会走最后一行，这些格子修了也会被后面的路径弄乱。
   - **$n = 1$ 或 $m = 1$**：所有格子都在第一列或最后一行，只靠最后那一步判断。
   - **样例输出只是其中一种**：路径不唯一，有些组的操作数也可能和样例不同。

## 金：G、H

### G Yelkrab：字典树上答案是 Σ⌊sz/k⌋，插入时只更新 sz 的约数 {#g}

[QOJ #1885 G](https://qoj.ac/contest/1885)，过题 / 交过 24 / 31。

**知识点**：字典树、贪心的交换论证、枚举约数。

1. **题面**

   有 $n$ 个名字 $s_1, \dots, s_n$（小写字母串）。要组队参赛，第 $k$ 个赛道要求每队正好 $k$ 人，一个人最多进一队。一队的分数是队员名字的最长公共前缀长度，学校的分数是各队分数之和。$f(i, j)$ 是只用前 $i$ 个人、全部报第 $j$ 个赛道时学校的最大分数。对每个 $i$，输出 $\bigoplus_{j=1}^{i} \big(f(i, j) \times j\big)$（$\oplus$ 是按位异或）。

   - **输入**：第一行 $T$（$1 \le T \le 5 \cdot 10^5$）。每组第一行 $n$（$1 \le n \le 5 \cdot 10^5$），接下来 $n$ 行每行一个名字。所有 $n$ 之和 $\le 5 \cdot 10^5$，所有名字总长 $\le 10^6$。
   - **输出**：每组一行 $n$ 个数，第 $i$ 个是 $\bigoplus_{j=1}^{i} \big(f(i, j) \times j\big)$。

   **样例输入**

   ```text {hl_lines=["2-7"]}
   2
   5
   aa
   ab
   ab
   ac
   d
   1
   aaaaa
   ```

   **样例输出**

   ```text {hl_lines=[1]}
   2 6 1 9 8
   5
   ```

2. **思路**

   1. **固定队伍大小 $k$，贪心组队是对的**：每次在剩下的人里挑公共前缀最长的 $k$ 个组成一队。官方题解用交换论证：任何更优的分法，把这 $k$ 个人挪进同一队、其他队用被挤出来的人补齐，每队的分数都不会变小。
   2. **贪心在字典树上从深往浅做**：把名字插进字典树，从最深的结点开始，每个结点把子树里还没组队的人尽量凑成 $k$ 人一队，剩下的交给父亲。结点 $x$ 的子树里一共组成 $\lfloor sz_x / k \rfloor$ 队，$sz_x$ 是经过 $x$ 的名字数。
   3. **一队的分数按结点拆开**：一队的分数是它们公共前缀的长度，等于从根往下这些人共同经过的非根结点个数。所以总分 $f = \sum_{x \ne \text{根}} \lfloor sz_x / k \rfloor$。
   4. **插入时只改约数**：加入第 $i$ 个名字，它经过的每个结点 $sz$ 加 1。$\lfloor sz / k \rfloor$ 加 1 当且仅当 $k$ 整除新的 $sz$。所以对路径上每个结点，枚举新 $sz$ 的所有约数 $k$，让 $F_k$ 加 1。
   5. **异或和随改随维护**：维护 $X = \bigoplus_k F_k \cdot k$。$F_k$ 变化时先异或掉旧的 $F_k \cdot k$，再异或上新的。$k > i$ 时 $F_k = 0$，不影响，所以每插一个名字直接输出 $X$。
      - 核对样例第 1 组前两个：插 `aa`，结点 a、aa 的 $sz$ 变成 1，$F_1 = 2$，输出 $2$。插 `ab`，a 的 $sz$ 变成 2，$F_1, F_2$ 各加 1；ab 的 $sz$ 变成 1，$F_1$ 再加 1。$F_1 = 4$、$F_2 = 1$，输出 $4 \oplus 2 = 6$。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long

   const int MAXN = 500000, MAXL = 1000000 + 5;
   vector<int> divs[MAXN + 1];
   int32_t ch[MAXL][26];      // 字典树用 32 位省一半内存
   int sz[MAXL], tot;

   int newNode() {
       tot++;
       memset(ch[tot], 0, sizeof ch[tot]);
       sz[tot] = 0;
       return tot;
   }

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       for (int d = 1; d <= MAXN; d++)
           for (int x = d; x <= MAXN; x += d) divs[x].push_back(d);
       int T;
       cin >> T;
       while (T--) {
           int n;
           cin >> n;
           vector<int> F(n + 1, 0);
           int X = 0;
           tot = 0;
           int root = newNode();
           for (int i = 1; i <= n; i++) {
               string s;
               cin >> s;
               int u = root;
               for (char c : s) {
                   int k = c - 'a';
                   if (!ch[u][k]) ch[u][k] = newNode();
                   u = ch[u][k];
                   sz[u]++;
                   for (int d : divs[sz[u]]) {        // floor(sz/d) 加 1
                       X ^= F[d] * d;
                       F[d]++;
                       X ^= F[d] * d;
                   }
               }
               cout << X << " \n"[i == n];
           }
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：预处理约数 $O(N \ln N)$。一个结点的 $sz$ 从 1 涨到 $S$，枚举的约数总数约 $S \ln S$，所有结点加起来约 $\sum |s| \cdot \ln n$。
   - **乘了 $j$ 再异或**：输出的是 $f(i, j) \times j$ 的异或和，不是 $f$ 本身的。
   - **根不算分**：公共前缀长度是共同经过的非根结点数，根的 $sz$ 不参与。
   - **多组数据**：$T$ 到 $5 \cdot 10^5$，每组只清用到的字典树结点，$F$ 按 $n$ 开。

### H Mah-jong：顺子每种最多 2 个，枚举 3⁶ 种组合，再用模 3 前缀桶计数 {#h}

[QOJ #1885 H](https://qoj.ac/contest/1885)，过题 / 交过 16 / 65。

**知识点**：枚举、前缀和取模分桶、双指针。

1. **题面**

   一个正整数多重集是“刻子”，如果它是 $\{x, x, x\}$；是“顺子”，如果它是 $\{x, x+1, x+2\}$。一个多重集是“和牌”，如果它能分成若干个（可以是 0 个）刻子和顺子。给 $n$ 个数 $a_1, \dots, a_n$，求有多少个区间 $[l, r]$（$1 \le l \le r \le n$）的多重集 $\{a_l, \dots, a_r\}$ 是和牌。

   - **输入**：第一行 $T$（$1 \le T \le 100$）。每组第一行 $n$（$1 \le n \le 10^5$），第二行 $a_1, \dots, a_n$（$1 \le a_i \le 8$）。所有 $n$ 之和 $\le 10^5$。
   - **输出**：每组一行，答案。

   **样例输入**

   ```text {hl_lines=["2-3","6-7","10-11"]}
   5
   4
   1 1 1 1
   6
   1 2 3 1 2 3
   7
   6 5 8 7 6 3 2
   8
   1 2 1 2 1 2 1 3
   9
   2 2 4 4 1 1 1 3 3
   ```

   **样例输出**

   ```text {hl_lines=[1,3,5]}
   2
   5
   1
   3
   2
   ```

2. **思路**

   1. **同一种顺子最多用 2 个**：3 个 $\{x, x+1, x+2\}$ 等于 3 个刻子 $\{x,x,x\}, \{x+1,x+1,x+1\}, \{x+2,x+2,x+2\}$。顺子起点 $x = 1, \dots, 6$，每种用 $0, 1, 2$ 个，一共 $3^6 = 729$ 种组合。
   2. **固定一种顺子组合**：设它用掉第 $i$ 种牌 $d_i$ 张。区间里第 $i$ 种牌有 $e_i$ 张，剩下的要全组成刻子，所以对每种牌：
      - $e_i \ge d_i$；
      - $e_i \equiv d_i \pmod 3$。
   3. **不同组合不会重复计数**：$d_1 = c_1$，$d_2 = c_1 + c_2$，……，由 $d \bmod 3$ 能依次解出每个 $c_x \in \{0, 1, 2\}$。一个区间的 $e \bmod 3$ 固定，最多只对应一种组合，所以 729 种组合的答案直接相加。
   4. **同余条件用前缀桶**：$P(k)$ 是前 $k$ 个数里各种牌的张数。$e = P(r) - P(l-1)$，同余条件是 $P(l - 1) \equiv P(r) - d \pmod 3$。把每种牌的张数模 3 拼成一个三进制数当键，$3^8 = 6561$ 个桶。
   5. **不等式条件用双指针**：$e_i \ge d_i$ 等价于 $P_i(l - 1) \le P_i(r) - d_i$，满足的 $l - 1$ 是一个前缀 $[0, K(r)]$，$K(r)$ 随 $r$ 不减。
      - 用第 $i$ 种牌第 $t$ 次出现的位置 $\text{occ}_i[t]$ 直接算：$K(r) = \min_i \big(\text{occ}_i[P_i(r) - d_i + 1] - 1\big)$，只看 $d_i > 0$ 的牌，再和 $r - 1$ 取小。
      - 指针把 $P(0), \dots, P(K(r))$ 的键依次放进桶，答案加上键等于“$P(r) - d$ 模 3”的个数。
   6. **键的平移预处理**：“三进制键每一位减 $d_i$ 再模 3”对每种组合打一张 6561 的表，一共 $729 \times 6561$ 个数，所有数据共用。
      - 核对样例第 2 组 `1 2 3 1 2 3`：和牌区间是 $[1,3]$、$[2,4]$、$[3,5]$、$[4,6]$ 各一个顺子，$[1,6]$ 两个顺子，答案 5。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long

   int pw3[9], dd[729][9], shiftTab[729][6561];
   int bucket[6561];

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       pw3[0] = 1;
       for (int i = 1; i <= 8; i++) pw3[i] = pw3[i - 1] * 3;
       for (int c = 0; c < 729; c++) {
           int cc[7] = {0}, x = c;
           for (int t = 1; t <= 6; t++) {
               cc[t] = x % 3;
               x /= 3;
           }
           for (int i = 1; i <= 8; i++)                       // 第 i 种牌被起点 i-2..i 的顺子用到
               for (int t = max(1LL, i - 2); t <= min(6LL, i); t++) dd[c][i] += cc[t];
           for (int key = 0; key < 6561; key++) {
               int res = 0;
               for (int i = 1; i <= 8; i++)
                   res += ((key / pw3[i - 1] % 3 - dd[c][i]) % 3 + 3) % 3 * pw3[i - 1];
               shiftTab[c][key] = res;
           }
       }
       int T;
       cin >> T;
       while (T--) {
           int n;
           cin >> n;
           vector<int> a(n + 1), key(n + 1, 0);
           vector<array<int, 9>> P(n + 1);
           vector<vector<int>> occ(9, vector<int>(1, 0));     // occ[i][t]：第 i 种牌第 t 次出现的位置
           P[0].fill(0);
           for (int r = 1; r <= n; r++) {
               cin >> a[r];
               P[r] = P[r - 1];
               P[r][a[r]]++;
               occ[a[r]].push_back(r);
               for (int i = 1; i <= 8; i++) key[r] += P[r][i] % 3 * pw3[i - 1];
           }
           int ans = 0;
           for (int c = 0; c < 729; c++) {
               vector<int> need;
               for (int i = 1; i <= 8; i++)
                   if (dd[c][i] > 0) need.push_back(i);
               int ptr = 0;
               for (int r = 1; r <= n; r++) {
                   int K = r - 1;                             // l-1 的上界
                   for (int i : need) {
                       int t = P[r][i] - dd[c][i];
                       if (t < 0) {
                           K = -1;
                           break;
                       }
                       K = min(K, occ[i][t + 1] - 1);
                   }
                   while (ptr <= K) {
                       bucket[key[ptr]]++;
                       ptr++;
                   }
                   ans += bucket[shiftTab[c][key[r]]];
               }
               for (int k = 0; k < ptr; k++) bucket[key[k]]--;  // 只撤销用过的桶
           }
           cout << ans << '\n';
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：预处理 $729 \times 6561 \times 8 \approx 3.8 \times 10^7$；每组 $O(729 \cdot n \cdot 8)$，最坏约 $6 \times 10^8$ 次简单运算，时限 3 秒。
   - **平移表要全局只算一次**：每组都重新打表，100 组就是 $4.8 \times 10^8$ 个格子再乘 8，会超时。
   - **桶不要每次清 6561 个**：只撤销放进去的那些键，代价和指针走的步数一样。
   - **空区间不算**：$l - 1$ 的上界和 $r - 1$ 取小，不让 $l = r + 1$。
   - **只有 $d_i > 0$ 的牌才查出现位置**：$d_i = 0$ 时不等式总成立，而且 $t + 1$ 可能超过出现次数，越界。
