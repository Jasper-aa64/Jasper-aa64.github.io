---
title: "2025 ICPC 香港站"
date: 2026-12-09T00:00:00+08:00
slug: "regional-2025-hongkong"
description: "2025 ICPC 香港站，浙江大学命题。金线以内 5 题：H 答案只有 n−1 和 n−2 两种，看有没有相邻相同字符；K 每个数连向循环意义下下一个更大的数，建成森林后用倍增哈希比较前缀最大值序列；J 倒着排时间，每次把在场的人里最长的题放到最后，用堆维护；B 免费的一段由一条路径加挂在路径上的整棵子树组成，树形背包；I 合法子树是每个排列里都连续、开头相同的区间，区间 DP 计数。"
contest: station
weight: 32
build:
  list: local
math: true
toc: true
---

2025 ICPC 香港站 2025 年 11 月 30 日在香港科技大学比，正式队 126 支。港科大计算机系的赛事新闻写明题目由浙江大学的命题组出。铜线 2 题、银线 3 题、金线 5 题，分档与浙大几套题的共同考点见 [浙大命题区域赛总览](/zh/algo/zju-contests/#hongkong-2025)。

这一页写金线以内的 5 题。题目在 [QOJ #3169](https://qoj.ac/contest/3169)，官方有一份英文题目分析。每题按“题面 → 思路 → 代码 → 复杂度和坑”写，题面照原题的格式，样例用官方样例。思路按官方题解讲，代码没在本地跑过，对错以 QOJ 的评测为准。

<style>.chroma .line.hl{background:rgba(56,139,253,.15)}</style>

| 题 | 过题 / 交过 | 档 |
| --- | --- | --- |
| H Longest Common Prefix | 126 / 126 | 签到 |
| K Cyclic Shift | 83 / 123 | 签到 |
| J Re: Becoming the Programming Champion | 67 / 116 | 银 |
| B Travelling | 25 / 45 | 金 |
| I DFS Order: Extra Stage | 21 / 25 | 金 |
| F Find the Circuit | 7 / 25 | 金线外 |
| C Stonebag | 5 / 8 | 金线外 |
| G Watering System | 4 / 7 | 金线外 |
| D Dumb Problem | 1 / 4 | 金线外 |
| A Bipartite Graph Matching Problem | 0 / 2 | 金线外 |
| E Bipartite Graph Weighting Problem | 0 / 1 | 金线外 |
| L Cyclic Shift II | 0 / 1 | 金线外 |

过题、交过都只算正式队，取自 XCPCIO 的终榜；交过不算只有编译错误的队。官方预估的难度顺序是 HJ < BIK < GF < AD < CEL。赛时 K 比 J 过得多，按总览页的规则 K 算签到。

## 签到：H、K

### H Longest Common Prefix：答案只有 n−1 和 n−2，看有没有相邻相同字符 {#h}

[QOJ #15439](https://qoj.ac/problem/15439)，过题 / 交过 126 / 126。

**知识点**：结论题、字符串。

1. **题面**

   给一个长 $n$ 的字符串 $s$。$t_i$ 是从 $s$ 里删掉第 $i$ 个字符得到的串。选两个不同的位置 $i < j$，让 $t_i$ 和 $t_j$ 的最长公共前缀尽量长，输出这个长度。

   - **输入**：第一行 $t$（$1 \le t \le 2 \cdot 10^5$）。每组一行小写字母串 $s$（$2 \le |s| \le 5 \cdot 10^5$）。所有 $|s|$ 之和 $\le 5 \cdot 10^5$。
   - **输出**：每组一行，最大的 $\mathrm{lcp}(t_i, t_j)$。

   **样例输入**

   ```text {hl_lines=[2,4,6]}
   5
   abac
   abbbb
   cbacb
   babcc
   aa
   ```

   **样例输出**

   ```text {hl_lines=[1,3,5]}
   2
   4
   3
   4
   1
   ```

2. **思路**

   1. **答案至少 $n - 2$**：删最后两个字符中的一个，$t_{n-1}$ 和 $t_n$ 的前 $n - 2$ 个字符都是 $s_1 \cdots s_{n-2}$。
   2. **答案至多 $n - 1$**：$t_i$ 只有 $n - 1$ 个字符。
   3. **能到 $n - 1$ 当且仅当有相邻相同字符**：$t_i = t_j$（$i < j$）时，两串在 $[i, j]$ 以外完全一样，中间一个是 $s_{i+1} \cdots s_j$、一个是 $s_i \cdots s_{j-1}$，相等当且仅当 $s_i = s_{i+1} = \cdots = s_j$。这样的一段存在，就等于有一对相邻字符相同。
      - 核对样例：`abac` 没有相邻相同，答案 2；`abbbb` 有 `bb`，答案 4；`aa` 答案 1。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int t;
       cin >> t;
       while (t--) {
           string s;
           cin >> s;
           int n = s.size();
           bool same = false;
           for (int i = 0; i + 1 < n; i++)
               if (s[i] == s[i + 1]) same = true;
           if (same) cout << n - 1 << '\n';
           else cout << n - 2 << '\n';
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：每组 $O(n)$。
   - **不用真的求 LCP**：上下界只差 1，判一下相邻字符就够了，写后缀数组反而容易超时。
   - **$n = 2$**：`aa` 输出 1，`ab` 输出 0。

### K Cyclic Shift：每个数连向下一个更大的数，用倍增哈希比较 {#k}

[QOJ #15442](https://qoj.ac/problem/15442)，过题 / 交过 83 / 123。

**知识点**：单调栈、树上倍增、哈希求 LCP。

1. **题面**

   给长 $n$ 的序列 $a_1, \dots, a_n$。对每个起点 $p$，循环移位得到 $b = (a_p, a_{p+1}, \dots, a_n, a_1, \dots, a_{p-1})$，再求前缀最大值序列 $c_i = \max(b_1, \dots, b_i)$。在 $n$ 个循环移位里选一个，让 $c$ 的字典序最小，输出这个 $c$。

   - **输入**：第一行 $t$（$1 \le t \le 2 \cdot 10^5$）。每组第一行 $n$（$1 \le n \le 5 \cdot 10^5$），第二行 $a_1, \dots, a_n$（$1 \le a_i \le n$）。所有 $n$ 之和 $\le 5 \cdot 10^5$。
   - **输出**：每组一行 $n$ 个数，字典序最小的前缀最大值序列。

   **样例输入**

   ```text {hl_lines=["2-3","6-7","10-11"]}
   6
   5
   5 4 3 2 1
   4
   1 3 1 3
   5
   1 2 1 3 1
   5
   2 3 2 1 1
   6
   1 2 1 3 1 4
   6
   2 1 3 1 4 1
   ```

   **样例输出**

   ```text {hl_lines=[1,3,5]}
   1 5 5 5 5
   1 3 3 3
   1 1 2 2 3
   1 1 2 3 3
   1 2 2 3 3 4
   1 2 2 3 3 4
   ```

2. **思路**

   1. **前缀最大值序列是一段段的平台**：从 $p$ 开始，$a_p$ 一直保持到循环意义下下一个严格更大的数出现，然后换成那个数，再保持到下一个更大的数……所以序列可以写成若干对（值，长度）。
   2. **建森林**：每个位置连向循环意义下下一个严格更大的位置，长度是两者的距离。全局最大值没有更大的数，是根，它的平台一直延续到第 $n$ 个数。从 $p$ 出发沿父亲走到根，经过的（值，长度）就是 $p$ 的序列。
      - 下一个更大的位置用倍长数组加单调栈求，全局最大值以外的位置一定在 $n - 1$ 步以内找到。
      - 根的长度记成 0：两条路一路相同走到根时，前面的长度和相同，最后一段的长度也相同，两个序列完全一样。
   3. **比较两个起点**：先求两条路径上（值，长度）序列的最长公共前缀，再看第一个不同的位置：
      - **值不同**：值小的那个序列小。
      - **值相同、长度不同**：长度长的那个小。另一个序列平台结束后换成了更大的数，而这个序列在同一位置还是原来的值。
   4. **最长公共前缀用倍增哈希**：记 $h_j(v)$ 是从 $v$ 往上 $2^j$ 个点的（值，长度）序列的哈希，$h_j(v) = h_{j-1}(v) + B^{2^{j-1}} \cdot h_{j-1}(\text{up}_{j-1}(v))$。比较时从大到小试 $2^j$，哈希相等就两边一起跳。每次比较 $O(\log n)$。
   5. **扫一遍取最小**：拿每个起点和当前最优比，小就替换，最后按最优起点输出前缀最大值。
      - 核对样例第 4 组 $a = (2, 3, 2, 1, 1)$：第一个数要最小，只能从 4 号或 5 号（值 1）开始。4 号的平台长 2（下一个更大的是 1 号的 2），5 号的平台长 1。值相同、4 号更长，答案是 `1 1 2 3 3`。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long

   const int MOD = (1LL << 61) - 1;
   int mulmod(int a, int b) { return (__int128)a * b % MOD; }

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
       int base = rng() % (MOD - 1000) + 500;
       vector<int> pw(20);                              // pw[j] = base^(2^j)
       pw[0] = base;
       for (int j = 1; j < 20; j++) pw[j] = mulmod(pw[j - 1], pw[j - 1]);
       int t;
       cin >> t;
       while (t--) {
           int n;
           cin >> n;
           vector<int> a(n);
           for (auto &x : a) cin >> x;
           vector<int> par(n), len(n, 0), st;
           for (int i = 2 * n - 1; i >= 0; i--) {     // 倍长数组上求下一个严格更大的位置
               while (!st.empty() && a[st.back() % n] <= a[i % n]) st.pop_back();
               if (i < n) {
                   if (st.empty()) {
                       par[i] = i;                      // 全局最大值是根，父亲指向自己
                   } else {
                       par[i] = st.back() % n;
                       len[i] = st.back() - i;
                   }
               }
               st.push_back(i);
           }
           auto code = [&](int v) { return a[v] * (n + 1) + len[v]; };
           vector<int> ord(n), dep(n, 0);
           iota(ord.begin(), ord.end(), 0);
           sort(ord.begin(), ord.end(), [&](int x, int y) { return a[x] > a[y]; });
           for (int v : ord)                            // 父亲的值更大，先算好
               if (par[v] != v) dep[v] = dep[par[v]] + 1;
           int lg = 1;
           while ((1LL << lg) <= n) lg++;
           vector<vector<int>> up(lg, vector<int>(n)), hs(lg, vector<int>(n));
           for (int v = 0; v < n; v++) {
               up[0][v] = par[v];
               hs[0][v] = code(v);
           }
           for (int j = 1; j < lg; j++) {
               for (int v = 0; v < n; v++) {
                   up[j][v] = up[j - 1][up[j - 1][v]];
                   hs[j][v] = (hs[j - 1][v] + mulmod(pw[j - 1], hs[j - 1][up[j - 1][v]])) % MOD;
               }
           }
           auto smaller = [&](int p, int q) {          // 从 p 开始的序列是否严格小于从 q 开始的
               int u = p, w = q;
               for (int j = lg - 1; j >= 0; j--) {
                   if ((1LL << j) <= min(dep[u], dep[w]) && hs[j][u] == hs[j][w]) {
                       u = up[j][u];
                       w = up[j][w];
                   }
               }
               if (code(u) == code(w)) return false;    // 一路相同到根，序列相同
               if (a[u] != a[w]) return a[u] < a[w];
               return len[u] > len[w];                  // 同一个值，平台长的更小
           };
           int best = 0;
           for (int p = 1; p < n; p++)
               if (smaller(p, best)) best = p;
           int mx = 0;
           for (int i = 0; i < n; i++) {
               mx = max(mx, a[(best + i) % n]);
               cout << mx << " \n"[i + 1 == n];
           }
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：建树 $O(n)$，排序和倍增 $O(n \log n)$，$n$ 次比较各 $O(\log n)$。
   - **题面要的是字典序最小**：官方题目分析的描述写成了最大，样例和题面都是最小。
   - **严格更大**：相等的值不换平台，单调栈弹出时用 `<=`。
   - **长度相同的值才比长度**：值不同时直接比值，不要先比长度。
   - **哈希用 $2^{61} - 1$ 模数**：模 $2^{64}$ 的自然溢出哈希能被特殊构造的序列卡掉。
   - **跳的时候不能越过根**：条件 $2^j \le$ 两边深度的最小值，保证跳完还落在路径上。

## 银：J

### J Re: Becoming the Programming Champion：倒着排，每次把在场的人里最长的题放到最后 {#j}

[QOJ #15441](https://qoj.ac/problem/15441)，过题 / 交过 67 / 116。

**知识点**：带截止时间的调度、反向贪心、堆。

1. **题面**

   三个队员只有一台电脑，题目必须一道接一道地做。第 $i$ 题只能由队员 $p_i$ 做，耗时 $c_i$ 分钟，一次通过。队员 $j$ 在第 $\ell_j$ 分钟离场，他做的题必须在离场前做完：开始时间 $s$ 要满足 $s + c_i \le \ell_{p_i}$。罚时是所有题完成时刻之和。问能否排出一个顺序，做完全部 $n$ 题，并且罚时严格小于冠军的罚时 $t$。

   - **输入**：第一行 $q$（$1 \le q \le 10^5$）。每组第一行 $n, \ell_1, \ell_2, \ell_3$（$1 \le n \le 10^5$，$1 \le \ell_j \le 3 \cdot 10^7$）；接下来 $n$ 行每行 $p_i, c_i$（$1 \le p_i \le 3$，$1 \le c_i \le 300$）；最后一行 $t$（$1 \le t \le 10^{13}$）。所有 $n$ 之和 $\le 10^5$。
   - **输出**：每组一行，能做到输出 `YES`，否则输出 `NO`。

   **样例 1 输入**

   ```text {hl_lines=["2-6"]}
   2
   3 100 150 175
   1 100
   2 25
   3 50
   401
   5 100 200 300
   1 30
   1 30
   1 40
   2 110
   3 50
   1275
   ```

   **样例 1 输出**

   ```text {hl_lines=[1]}
   YES
   NO
   ```

   **样例 2 输入**

   ```text
   1
   1 100 300 300
   1 300
   300
   ```

   **样例 2 输出**

   ```text
   NO
   ```

2. **思路**

   1. **中间不留空**：留空只会让后面的题更晚完成，所以最后一题在 $T = \sum c_i$ 时刻完成。
   2. **倒着决定谁最后**：最后一题在 $T$ 完成，只有 $\ell \ge T$ 的队员的题能放在最后。往前推，当前结束时刻是 $\tau$，能放在这里的是 $\ell \ge \tau$ 的队员手里还没排的题。
   3. **放在最后的选最长的题**：在能选的题里选 $c$ 最大的放到 $\tau$，然后 $\tau$ 减去它。
      - 罚时是每题完成时刻之和，长题放后面，前面所有题都早完成。换成任何更短的题放在这里，都可以把两题交换而不变差。
      - 这是单机带截止时间、最小化完成时刻之和的经典做法（Smith 规则）。
   4. **在场的人只会越来越多**：$\tau$ 往前推不断变小，$\ell \ge \tau$ 的人一旦满足就一直满足。三个人按 $\ell$ 从大到小进场，进场时把他的题全部放进大根堆。
   5. **堆空了就无解**：某一步没有能放的题，说明没有人能在这个时刻之前做完，输出 `NO`。全部排完后比较罚时和 $t$。
      - 核对样例 1 第 1 组：$T = 175$。先只有 3 号在场，放 50，罚时 175，$\tau = 125$；2 号进场，放 25，罚时 300，$\tau = 100$；1 号进场，放 100，罚时 400。$400 < 401$，输出 `YES`。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int q;
       cin >> q;
       while (q--) {
           int n, l[4];
           cin >> n >> l[1] >> l[2] >> l[3];
           vector<vector<int>> prob(4);
           int T = 0;
           for (int i = 0; i < n; i++) {
               int p, c;
               cin >> p >> c;
               prob[p].push_back(c);
               T += c;
           }
           int t;
           cin >> t;
           int ord[3] = {1, 2, 3};
           sort(ord, ord + 3, [&](int x, int y) { return l[x] > l[y]; });
           priority_queue<int> pq;
           int tau = T, pen = 0, ptr = 0;
           bool ok = true;
           for (int done = 0; done < n; done++) {
               while (ptr < 3 && l[ord[ptr]] >= tau) {    // 能在 tau 之前做完的人进场
                   for (int c : prob[ord[ptr]]) pq.push(c);
                   ptr++;
               }
               if (pq.empty()) {
                   ok = false;
                   break;
               }
               int c = pq.top();
               pq.pop();
               pen += tau;                               // 这题在 tau 完成
               tau -= c;
           }
           if (ok && pen < t) cout << "YES\n";
           else cout << "NO\n";
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：每题进堆出堆一次，$O(n \log n)$。
   - **正着贪心不对**：正着按“截止早的先做”只保证可行，不保证罚时最小；倒着选最长的才同时管住可行和最优。
   - **罚时要 `long long`**：$T \le 3 \cdot 10^7$，$n$ 题罚时最多 $3 \cdot 10^{12}$，$t$ 也到 $10^{13}$。
   - **严格小于**：罚时等于 $t$ 也是 `NO`。
   - **进场条件是 $\ell \ge \tau$**：完成时刻可以正好等于离场时刻。

## 金：B、I

### B Travelling：免费的一段是一条路径，加上挂在路径上的整棵子树 {#b}

[QOJ #15433](https://qoj.ac/problem/15433)，过题 / 交过 25 / 45。

**知识点**：树的 DFS 序、树形背包。

1. **题面**

   $n$ 个城市由 $n - 1$ 条双向道路连成一棵树，第 $i$ 条路连接 $u_i, v_i$，每走一次花 $c_i$。从城市 1 出发，每秒走一条相邻的路，每条路最多走两次，访问完所有城市并回到 1 时结束，代价是所有移动的花费之和。旅途中可以用一次免费券，接下来连续 $k$ 次移动免费。对每个 $k = 0, 1, \dots, 2n - 2$，求最小代价。

   - **输入**：第一行 $t$（$1 \le t \le 400$）。每组第一行 $n$（$1 \le n \le 2000$），接下来 $n - 1$ 行每行 $u_i, v_i, c_i$（$0 \le c_i \le 10^9$）。所有 $n$ 之和 $\le 2000$。
   - **输出**：每组一行 $2n - 1$ 个数，依次是 $k = 0, \dots, 2n - 2$ 的答案。

   **样例输入**

   ```text {hl_lines=["2-6"]}
   2
   5
   1 2 2
   2 3 3
   2 4 1
   4 5 3
   7
   1 2 1
   1 3 1
   1 4 4
   3 5 5
   3 6 1
   6 7 4
   ```

   **样例输出**

   ```text {hl_lines=[1]}
   18 15 12 10 8 5 3 2 0
   32 27 22 21 17 13 12 8 4 3 2 1 0
   ```

2. **思路**

   1. **每条路正好走两次**：要回到 1，每条路一去一回，总移动数 $2n - 2$，总花费 $2\sum c_i$。所以答案是 $2\sum c_i$ 减去“某条合法路线上连续 $k$ 次移动的最大花费”。
   2. **合法路线就是 DFS**：每条路最多两次，进了一棵子树就要把它走完再回来，路线是从 1 出发的 DFS，孩子的顺序可以随便选。
   3. **连续的一段长什么样**：这一段从点 $A$ 走到点 $B$。
      - 只走一次的边正好是 $A$ 到 $B$ 的树上路径，先往上走到最高点，再往下走。
      - 走两次的边：在路径上的某个点，进了一个不在路径上的孩子，就要把这棵子树整个走完再回来。所以走两次的边是挂在路径上的若干棵完整子树。
      - 孩子顺序可以随便排，所以路径上每个点挂哪些孩子子树可以任选。
   4. **树形背包**：以 1 为根，在路径的最高点合并。对每个点 $u$，$g_s[j]$ 表示在 $u$ 的子树里选了 $s$ 条（$0 \le s \le 2$）从 $u$ 往下的臂、共 $j$ 次移动时的最大花费。逐个合并孩子 $v$（连接边权 $c$，子树 $sz_v$ 个点，子树内边权和 $W_v$）：
      - **不碰**：不变。
      - **整棵走两遍**：移动数加 $2 sz_v$，花费加 $2(c + W_v)$。
      - **做成一条臂**（$s < 2$）：走一次边 $c$，再接 $v$ 往下至多一条臂的最优值 $F_v[j']$。移动数加 $1 + j'$，花费加 $c + F_v[j']$，$s$ 加 1。
   5. **汇总**：$F_u = \max(g_0, g_1)$ 留给父亲用；$\text{best}[j] = \max_u \max(g_0[j], g_1[j], g_2[j])$，答案是 $2\sum c - \text{best}[k]$。
      - 核对样例第 1 组：$2\sum c = 18$。$k = 1$ 取花费 3 的一条边，答案 15；$k = 2$ 把 2–3 这条边整棵走两遍，花费 6，答案 12。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long

   const int NEG = LLONG_MIN / 4;
   vector<vector<pair<int, int>>> g;
   vector<int> sz, W, best;
   vector<vector<int>> F;          // F[v][j]：v 往下至多一条臂、用 j 次移动的最大花费

   void dfs(int u, int fa) {
       sz[u] = 1;
       W[u] = 0;
       vector<vector<int>> f(3, vector<int>(1, NEG));
       f[0][0] = 0;
       for (auto [v, c] : g[u]) {
           if (v == fa) continue;
           dfs(v, u);
           int cur = f[0].size() - 1, add = 2 * sz[v];
           vector<vector<int>> nf(3, vector<int>(cur + add + 1, NEG));
           for (int s = 0; s < 3; s++) {
               for (int j = 0; j <= cur; j++) {
                   if (f[s][j] == NEG) continue;
                   nf[s][j] = max(nf[s][j], f[s][j]);                                // 不碰这棵子树
                   nf[s][j + add] = max(nf[s][j + add], f[s][j] + 2 * (c + W[v]));  // 整棵走两遍
                   if (s == 2) continue;
                   for (int k = 0; k < (int)F[v].size(); k++)                         // 做成一条臂
                       if (F[v][k] != NEG)
                           nf[s + 1][j + 1 + k] = max(nf[s + 1][j + 1 + k], f[s][j] + c + F[v][k]);
               }
           }
           f = nf;
           sz[u] += sz[v];
           W[u] += c + W[v];
           vector<int>().swap(F[v]);
       }
       int len = f[0].size();
       F[u].assign(len, NEG);
       for (int j = 0; j < len; j++) {
           F[u][j] = max(f[0][j], f[1][j]);
           best[j] = max(best[j], max({f[0][j], f[1][j], f[2][j]}));
       }
   }

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int t;
       cin >> t;
       while (t--) {
           int n;
           cin >> n;
           g.assign(n + 1, {});
           sz.assign(n + 1, 0);
           W.assign(n + 1, 0);
           F.assign(n + 1, {});
           best.assign(2 * n - 1, NEG);
           for (int i = 1; i < n; i++) {
               int u, v, c;
               cin >> u >> v >> c;
               g[u].push_back({v, c});
               g[v].push_back({u, c});
           }
           dfs(1, 0);
           for (int k = 0; k <= 2 * n - 2; k++) cout << 2 * W[1] - best[k] << " \n"[k == 2 * n - 2];
       }
   }
   ```

3. **复杂度和坑**
   - **复杂度**：数组长度按子树大小限制，合并的总代价是经典的 $O(n^2)$，再乘上 3 个状态的常数。
   - **$k$ 是正好 $k$ 次**：免费的是连续 $k$ 次移动，不是至多 $k$ 次。边权非负，答案对 $k$ 不增，但 DP 要按正好 $j$ 次算。
   - **最高点以上不能挂子树**：路径最高点的父亲方向不属于这一段，所以以 1 为根只在最高点合并两条臂。
   - **$n = 1$**：只输出一个 0。
   - **递归深度 2000**：不会爆栈；合并完把孩子的 $F$ 释放掉，内存只和当前链有关。

### I DFS Order: Extra Stage：合法子树是每个排列里都连续、开头相同的区间 {#i}

[QOJ #15440](https://qoj.ac/problem/15440)，过题 / 交过 21 / 25。

**知识点**：DFS 序的刻画、区间 DP。

1. **题面**

   给定同一棵未知有根树（根是 1，点标号 $1 \sim n$）的 $m$ 个 DFS 序。每次 DFS 访问一个点的孩子时，孩子的顺序可以任选，不同次 DFS 可以选不同的顺序。问有多少棵以 1 为根的树能同时产生这 $m$ 个 DFS 序，对 $10^9 + 7$ 取模。两棵树不同，指边集不同。

   - **输入**：第一行 $n, m$（$1 \le n, m \le 500$）。接下来 $m$ 行每行一个 $1 \sim n$ 的排列 $p_{k,1}, \dots, p_{k,n}$，保证 $p_{k,1} = 1$。
   - **输出**：一行，树的个数模 $10^9 + 7$。

   **样例 1 输入**

   ```text
   3 2
   1 2 3
   1 3 2
   ```

   **样例 1 输出**

   ```text
   1
   ```

   **样例 2 输入**

   ```text
   4 1
   1 2 3 4
   ```

   **样例 2 输出**

   ```text
   5
   ```

   **样例 3 输入**

   ```text
   5 2
   1 2 3 4 5
   1 2 4 3 5
   ```

   **样例 3 输出**

   ```text
   3
   ```

2. **思路**

   1. **DFS 序的刻画**：一个排列是某棵树的 DFS 序，当且仅当每个点的子树在排列里是连续的一段，并且这段以该点开头。
   2. **树对应第一个排列的区间划分**：在第一个排列 $P$ 里，每棵子树是一个区间 $[l, r]$，根是 $P_l$；它的孩子子树把 $[l + 1, r]$ 切成连续的几段。反过来，任何这样层层切开的方式都对应一棵树。
   3. **区间能当子树的条件**：$P_l, \dots, P_r$ 在每个排列里都连续，并且在每个排列里这一段的第一个都是 $P_l$。固定 $l$、往右扩 $r$，对每个排列维护这些点位置的最小值和最大值，$O(n^2 m)$ 求出所有 `ok[l][r]`。
   4. **区间 DP**：
      - $f[l][r]$：区间 $[l, r]$ 恰好是以 $P_l$ 为根的一棵子树的方案数，`ok[l][r]` 成立时等于 $g[l+1][r]$，否则是 0。
      - $g[l][r]$：把 $[l, r]$ 切成若干棵连续子树的方案数，$g[l][r] = \sum_{k=l}^{r} f[l][k] \cdot g[k+1][r]$，空区间 $g = 1$。
      - 答案是 $f[1][n]$。
      - 核对样例 2：只有一个排列，所有区间都合法，答案是 4 个点的有序森林数，也就是卡特兰数 $C_3 = 5$。
      - 核对样例 3：$\{3, 4\}$ 在第二个排列里以 4 开头，不合法；$[2, 4]$、$[2, 5]$ 和单点合法。1 的孩子切法有 $\{[2,5]\}$、$\{[2,4],[5]\}$、$\{[2],[3],[4],[5]\}$ 三种，答案 3。

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   #define int long long

   const int MOD = 1e9 + 7;

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n, m;
       cin >> n >> m;
       vector<vector<int>> P(m, vector<int>(n + 1)), pos(m, vector<int>(n + 1));
       for (int k = 0; k < m; k++) {
           for (int i = 1; i <= n; i++) {
               cin >> P[k][i];
               pos[k][P[k][i]] = i;
           }
       }
       vector<vector<char>> ok(n + 2, vector<char>(n + 2, 0));
       vector<int> mn(m), mx(m);
       for (int l = 1; l <= n; l++) {
           for (int k = 0; k < m; k++) mn[k] = mx[k] = pos[k][P[0][l]];
           ok[l][l] = 1;
           for (int r = l + 1; r <= n; r++) {
               bool good = true;
               for (int k = 0; k < m; k++) {
                   mn[k] = min(mn[k], pos[k][P[0][r]]);
                   mx[k] = max(mx[k], pos[k][P[0][r]]);
                   if (mx[k] - mn[k] != r - l || mn[k] != pos[k][P[0][l]]) good = false;
               }
               ok[l][r] = good;
           }
       }
       vector<vector<int>> f(n + 2, vector<int>(n + 2, 0)), g(n + 2, vector<int>(n + 2, 0));
       for (int l = 1; l <= n + 1; l++) g[l][l - 1] = 1;   // 空区间
       for (int l = n; l >= 1; l--) {
           for (int r = l; r <= n; r++) {
               if (ok[l][r]) f[l][r] = g[l + 1][r];
               int s = 0;
               for (int k = l; k <= r; k++) s = (s + f[l][k] * g[k + 1][r]) % MOD;
               g[l][r] = s;
           }
       }
       cout << f[1][n] << '\n';
   }
   ```

3. **复杂度和坑**
   - **复杂度**：判合法 $O(n^2 m)$，区间 DP $O(n^3)$，都是 $1.25 \times 10^8$ 量级的简单运算，时限 3 秒。
   - **不合法以后还要继续更新**：某个 $r$ 不连续，后面加进更多点又可能连续，最小、最大位置不能停止维护。
   - **开头也要相同**：只判连续不够，样例 3 的 $\{3, 4\}$ 连续但第二个排列里以 4 开头，不能当 3 的子树。
   - **枚举顺序**：$f[l][r]$ 要用 $g[l+1][r]$，$g[l][r]$ 要用同一行的 $f[l][k]$，所以 $l$ 从大到小、$r$ 从小到大。
