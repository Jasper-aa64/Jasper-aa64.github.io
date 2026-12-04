---
title: "B1：线段树"
date: 2026-12-04
slug: "b1-segment-tree"
description: "线段树只关心两件事：区间信息怎么合并（push_up），修改的标记怎么下推（push_down）。合并要满足结合律，标记要能直接改结点的值、能和下一个标记复合成一个。按这两件事看各种用法：区间乘加（标记是一次函数）、区间最大子段和（结点多存前缀和后缀）、区间加区间 gcd（差分后变成单点修改）、Info + Tag 的通用模板、线段树上二分找第一个满足条件的位置。附 8 道练习。"
weight: 8
math: true
toc: true
---
长为 $n$ 的数组，$q$ 次操作穿插着来：把 $a_l..a_r$ 都加 $v$，或者问 $a_l..a_r$ 的和，$n, q \le 10^5$（[洛谷 P3372](https://www.luogu.com.cn/problem/P3372)）。

- **直接在数组上做太慢**：改和查都要扫一遍区间，最坏 $O(nq) = 10^{10}$。
- **前缀和只照顾了询问**：查一次 $O(1)$，但改一次要重算 $O(n)$ 个前缀和（[A1 第 4 节](/zh/algo/a1-complexity-binary-search-two-pointers-prefix-sums/)）。
- **线段树把两边都做到 $O(\log n)$**：数组按二分切成一棵树，每个结点存一段的和。询问拼 $O(\log n)$ 个结点；修改也只记在 $O(\log n)$ 个结点上，用到时再往下传。

> 线段树的本质：只关心两件事，区间信息怎么合并（push_up），修改的标记怎么下推（push_down）。

换一道题，结点里存什么、标记表示什么会变，递归的骨架一行不用改。

## 1. 线段树只关心两件事：区间怎么合并、标记怎么下推 {#core}

### 1.1 结构：每个结点管一段，任何区间都能拼成 O(log n) 个结点 {#structure}

1. **数组按二分切成一棵树**
   - **根管 $[1, n]$，结点 $[l, r]$ 从中点切开**：$m = \lfloor (l + r) / 2 \rfloor$，左儿子管 $[l, m]$，右儿子管 $[m + 1, r]$，一直切到叶子 $[i, i]$，树高 $\lceil \log_2 n \rceil$。
   - **编号按堆的存法**：结点 $o$ 的左右儿子是 $2o$ 和 $2o + 1$。编号最大不超过 $2^{\lceil \log_2 n \rceil + 1} < 4n$，所以数组开 $4n$。

2. **区间询问拼出 O(log n) 个结点**
   - **递归到一个结点只有三种情况**：和询问不相交，不用管；被询问整个盖住，直接用结点存的值；只盖住一部分，往两个儿子走。
   - **每层只有两个结点是“只盖住一部分”的**：它们是包含询问左端点和右端点的那两个，所以每层最多访问 4 个结点，一次询问 $O(\log n)$。
   - **例子**：$n = 8$，询问 $[2, 7]$ 拼成 $[2, 2]$、$[3, 4]$、$[5, 6]$、$[7, 7]$ 四个结点。

3. **单点修改只改一条路径**
   - **改完叶子，沿路往上重算父结点**：路径长是树高，$O(\log n)$。

### 1.2 区间怎么合并：push_up {#push-up}

1. **父结点的值只能由两个儿子的值算出来**
   - **push_up 就是“父 = 左 ⊕ 右”**：区间和是 `sum[o] = sum[2o] + sum[2o+1]`，最大值、最小值、gcd、异或和都一样写。
   - **⊕ 要满足结合律**：一次询问拼出几个结点，按顺序合并，$(A \oplus B) \oplus C$ 和 $A \oplus (B \oplus C)$ 必须相等。
   - **⊕ 不要求交换律，左右不能写反**：矩阵乘积、字符串哈希、2.2 的最大子段和，左右换了结果就不对。

2. **只存答案本身合并不出来，就多存几个量**
   - **例子：区间最大子段和**：只知道左右两半各自的最大子段和不够，答案可能跨过中点，还要存左半的最大后缀和、右半的最大前缀和（2.2）。
   - **例子：区间绝对众数（出现次数超过一半的数）**：结点存“候选值和抵消后剩下的票数”，两段合并时值相同就票数相加，值不同就互相抵消，留下票多的一方（摩尔投票）。

     ```cpp
     struct Info {
         int x = 0;      // 候选值
         int cnt = 0;    // 抵消后剩下的票数
     };

     Info operator+(Info a, Info b) {
         if (a.x == b.x) {
             return {a.x, a.cnt + b.cnt};
         } else if (a.cnt > b.cnt) {
             return {a.x, a.cnt - b.cnt};
         } else {
             return {b.x, b.cnt - a.cnt};
         }
     }
     ```

     - **合并出来的只是候选**：区间里没有绝对众数时也会留下一个值，还要再数一次它在区间里出现了几次才能确认。

3. **两半的信息拼不出整段的答案，就不能直接用线段树**
   - **例子**：区间中位数、区间里不同的数有几个，只知道两半的答案算不出整段的，要换做法（主席树、离线后按右端点扫）。

### 1.3 标记怎么下推：push_down {#push-down}

1. **区间修改先记在结点上，用到时再往下传**
   - **改到每个叶子太慢**：区间加如果一路改到叶子，一次就是 $O(n)$。
   - **懒标记只改到整个被盖住的结点**：修改像询问一样拼出 $O(\log n)$ 个被整个盖住的结点，每个结点直接改好自己的值，再记一个标记“这一段整体加了 $v$，儿子还没改”，不再往下走。
   - **要进儿子之前，先把标记传给两个儿子**：这一步叫 push_down。不传的话儿子的值是旧的，合并上来就错了。**修改和询问都一样，递归进儿子之前一定先 push_down。**

2. **标记要满足两条**
   - **标记能直接改结点的值，不用看儿子**：区间加 $v$，和加上 $v \times$ 区间长度，最大值加 $v$；区间乘 $k$，和乘 $k$。
     - **反例：区间开根号**：每个数变成 $\lfloor \sqrt{x} \rfloor$ 以后，和是多少只看原来的和算不出来，打不了标记。这类题靠“一个数开几次根就变成 1”，直接改到叶子，整段都是 1 的结点跳过。
   - **两个标记能复合成一个同样形状的标记**：结点上已经有标记，又来一个新的，要能合成一个，不然标记越堆越多。
     - **加和加**：先加 $a$ 再加 $b$，合成加 $a + b$。
     - **乘和加**：标记写成 $x \to kx + b$，再来一个 $x \to cx + d$，合成 $x \to (ck)x + (cb + d)$，还是一次函数。**先乘后加和先加后乘结果不同，复合时顺序不能换**（2.1）。
     - **赋值和加**：赋值会清掉前面所有的加；赋值成 $x$ 之后再加 $d$，合成“赋值成 $x + d$”。

### 1.4 模板：区间加、区间和 {#template}

1. **题目：洛谷 P3372**
   - **操作**：`1 x y k` 把 $a_x..a_y$ 都加 $k$；`2 x y` 输出 $a_x..a_y$ 的和。

2. **复杂度**
   - **建树 $O(n)$，每次修改、询问 $O(\log n)$，空间 $4n$**：修改和询问都只走 1.1 里那 $O(\log n)$ 个结点，每个结点上 push_up、push_down 都是 $O(1)$。

3. **代码**

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   using ll = long long;

   vector<ll> sum, addv;    // 区间和；懒标记：这一段整体加了多少，儿子还没加

   // 合并：父 = 左 + 右
   void push_up(int o) {
       sum[o] = sum[o<<1] + sum[o<<1|1];
   }

   void build(int o, int l, int r, const vector<ll>& a) {
       addv[o] = 0;
       if (l == r) {
           sum[o] = a[l];
           return;
       }
       int m = (l + r) >> 1;
       build(o<<1, l, m, a);
       build(o<<1|1, m+1, r, a);
       push_up(o);
   }

   // 打标记：整段加 v，直接改好自己的和，再记下标记
   void apply(int o, int l, int r, ll v) {
       sum[o] += v * (r - l + 1);
       addv[o] += v;
   }

   // 下推：把标记交给两个儿子，自己清零
   void push_down(int o, int l, int r) {
       if (addv[o] != 0) {
           int m = (l + r) >> 1;
           apply(o<<1,     l,   m, addv[o]);
           apply(o<<1|1, m+1,   r, addv[o]);
           addv[o] = 0;
       }
   }

   void update(int o, int l, int r, int ql, int qr, ll v) {
       if (ql <= l && r <= qr) {
           apply(o, l, r, v);
           return;
       }
       push_down(o, l, r);
       int m = (l + r) >> 1;
       if (ql <= m) update(o<<1,     l,   m, ql, qr, v);
       if (qr >  m) update(o<<1|1, m+1,   r, ql, qr, v);
       push_up(o);
   }

   ll query(int o, int l, int r, int ql, int qr) {
       if (ql <= l && r <= qr) {
           return sum[o];
       }
       push_down(o, l, r);
       int m = (l + r) >> 1;
       ll res = 0;
       if (ql <= m) res += query(o<<1,     l,   m, ql, qr);
       if (qr >  m) res += query(o<<1|1, m+1,   r, ql, qr);
       return res;
   }

   int main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);

       int n, q;
       cin >> n >> q;
       vector<ll> a(n + 1);
       for (int i = 1; i <= n; ++i) cin >> a[i];

       sum.assign(4 * n, 0);
       addv.assign(4 * n, 0);
       build(1, 1, n, a);

       while (q--) {
           int op, l, r;
           cin >> op >> l >> r;
           if (op == 1) {
               ll v;
               cin >> v;
               update(1, 1, n, l, r, v);
           } else {
               cout << query(1, 1, n, l, r) << "\n";
           }
       }
       return 0;
   }
   ```

   - **apply 一次做完“改值 + 记标记”**：update 盖住整段时和 push_down 传给儿子时都调它，标记的含义只写在这一处。换一种修改，主要就是改 apply。
   - **push_down 在进儿子之前，push_up 在儿子改完之后**：update 两个都要，query 只读不改，只要 push_down。
   - **只往和询问相交的那边走**：`if (ql <= m)` 和 `if (qr > m)` 保证进去的儿子一定和询问相交，不用再判“不相交就返回”。
   - **和要开 `long long`**：$10^5$ 个数加上多次修改，和会超过 `int`。

## 2. 能解决什么问题：换掉结点存的值和标记的含义 {#uses}

### 2.1 区间乘、区间加、区间和：标记是一次函数 {#mul-add}

1. **题目：洛谷 P3373**
   - **操作**：`1 x y k` 把 $a_x..a_y$ 都乘 $k$；`2 x y k` 都加 $k$；`3 x y` 输出和模 $m$。

2. **两件事怎么回答**
   - **合并还是求和**：push_up 不变，只是加上取模。
   - **标记是一次函数 $x \to kx + b$**：乘 $k$ 是 $(k, 0)$，加 $b$ 是 $(1, b)$。它能直接改结点：和变成 $k \cdot \text{sum} + b \cdot \text{len}$；也能复合，结点上已有 $(k_1, b_1)$ 再来 $(k, b)$，合成 $(k k_1, k b_1 + b)$（1.3）。

3. **代码：只换 1.4 的标记部分**

   ```cpp
   // 套 1.4 的模板，标记换成两个数：儿子的每个值 x 还要变成 x * mulv + addv
   ll P;
   vector<ll> sum, mulv, addv;

   // 整段的每个 x 变成 k * x + b
   void apply(int o, int l, int r, ll k, ll b) {
       sum[o] = (sum[o] * k + b * (r - l + 1)) % P;
       mulv[o] = mulv[o] * k % P;
       addv[o] = (addv[o] * k + b) % P;
   }

   void push_down(int o, int l, int r) {
       if (mulv[o] == 1 && addv[o] == 0) return;
       int m = (l + r) >> 1;
       apply(o<<1,     l,   m, mulv[o], addv[o]);
       apply(o<<1|1, m+1,   r, mulv[o], addv[o]);
       mulv[o] = 1;
       addv[o] = 0;
   }

   void update(int o, int l, int r, int ql, int qr, ll k, ll b) {
       if (ql <= l && r <= qr) {
           apply(o, l, r, k, b);
           return;
       }
       push_down(o, l, r);
       int m = (l + r) >> 1;
       if (ql <= m) update(o<<1,     l,   m, ql, qr, k, b);
       if (qr >  m) update(o<<1|1, m+1,   r, ql, qr, k, b);
       push_up(o);
   }

   // build、push_up、query 同 1.4，求和的地方都加上 % P；build 里 mulv 初值是 1
   int main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n, q;
       cin >> n >> q >> P;
       vector<ll> a(n + 1);
       for (int i = 1; i <= n; ++i) cin >> a[i];
       sum.assign(4 * n, 0);
       mulv.assign(4 * n, 1);
       addv.assign(4 * n, 0);
       build(1, 1, n, a);
       while (q--) {
           int op, l, r;
           cin >> op >> l >> r;
           if (op == 1) {
               ll k;
               cin >> k;
               update(1, 1, n, l, r, k % P, 0);
           } else if (op == 2) {
               ll k;
               cin >> k;
               update(1, 1, n, l, r, 1, k % P);
           } else {
               cout << query(1, 1, n, l, r) % P << "\n";
           }
       }
   }
   ```

   - **复合的顺序写在 apply 里**：新来的 $(k, b)$ 作用在旧标记之后，所以旧的 `addv` 也要乘 $k$。写成 `addv + b` 再乘 $k$ 就把顺序弄反了。
   - **下推的判断是“不是恒等变换”**：恒等标记是 $(1, 0)$，不是 $(0, 0)$。

4. **只有区间乘的时候，标记只剩一个乘数**
   - **2025 吉林 H 就是这种线段树**：把多重集写成 $\sum B^{a_i}$ 以后，区间加 $v$ 变成区间乘 $B^v$，结点存和，懒标记存乘数（[I1 2.4](/zh/algo/i1-invariants-construction/)）。
   - **标记也可以是矩阵**：区间加如果等价于“每个位置的向量右乘同一个矩阵”，矩阵就能当懒标记（[L4 1.4](/zh/algo/l4-matrix-power/)）。

### 2.2 区间最大子段和：结点多存前缀和后缀 {#max-subarray}

1. **题目：洛谷 P4513 小白逛公园**
   - **操作**：`1 a b` 输出 $[a, b]$ 里和最大的非空连续子段（$a > b$ 时先交换）；`2 p s` 把 $a_p$ 改成 $s$。没有区间修改，不用标记。

2. **两件事怎么回答**
   - **只存最大子段和合并不出来**：整段的最大子段要么全在左半，要么全在右半，要么跨过中点。跨过中点的那种等于“左半的最大后缀和 + 右半的最大前缀和”，所以这两个量也要存。
   - **前缀和后缀又要用到整段的和**：整段的最大前缀和要么只在左半，要么是左半全拿再接右半的最大前缀。所以每个结点存 4 个量：和、最大前缀和、最大后缀和、最大子段和。

3. **代码**

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   using ll = long long;

   struct Node {
       ll sum, pref, suff, best;   // 区间和、最大前缀和、最大后缀和、最大子段和，都至少取一个数
   };

   Node leaf(ll v) { return {v, v, v, v}; }

   // 合并：左右不能交换
   Node merge(const Node& L, const Node& R) {
       Node res;
       res.sum  = L.sum + R.sum;
       res.pref = max(L.pref, L.sum + R.pref);               // 只在左半，或者左半全拿再接右半的前缀
       res.suff = max(R.suff, R.sum + L.suff);               // 只在右半，或者右半全拿再接左半的后缀
       res.best = max({L.best, R.best, L.suff + R.pref});    // 在左、在右、跨过中点
       return res;
   }

   vector<Node> t;

   void build(int o, int l, int r, const vector<ll>& a) {
       if (l == r) {
           t[o] = leaf(a[l]);
           return;
       }
       int m = (l + r) >> 1;
       build(o<<1, l, m, a);
       build(o<<1|1, m+1, r, a);
       t[o] = merge(t[o<<1], t[o<<1|1]);
   }

   void update(int o, int l, int r, int x, ll v) {
       if (l == r) {
           t[o] = leaf(v);
           return;
       }
       int m = (l + r) >> 1;
       if (x <= m) {
           update(o<<1, l, m, x, v);
       } else {
           update(o<<1|1, m+1, r, x, v);
       }
       t[o] = merge(t[o<<1], t[o<<1|1]);
   }

   // 询问只在一边时直接走那边，跨过中点才合并
   Node query(int o, int l, int r, int ql, int qr) {
       if (ql <= l && r <= qr) return t[o];
       int m = (l + r) >> 1;
       if (qr <= m) return query(o<<1, l, m, ql, qr);
       if (ql > m) return query(o<<1|1, m+1, r, ql, qr);
       return merge(query(o<<1, l, m, ql, qr), query(o<<1|1, m+1, r, ql, qr));
   }

   int main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n, q;
       cin >> n >> q;
       vector<ll> a(n + 1);
       for (int i = 1; i <= n; i++) cin >> a[i];
       t.assign(4 * n, leaf(0));
       build(1, 1, n, a);
       while (q--) {
           int op, x, y;
           cin >> op >> x >> y;
           if (op == 1) {
               if (x > y) swap(x, y);
               cout << query(1, 1, n, x, y).best << "\n";
           } else {
               update(1, 1, n, x, y);
           }
       }
   }
   ```

   - **叶子的四个量都是它自己**：题目要求非空子段，全是负数时答案是最大的那个负数。允许空子段的题，叶子的前缀、后缀、最大子段和取 $\max(0, v)$。
   - **query 按询问在哪边分三种情况**：这里没有“空区间”的合法值（全取 0 会把非空的要求弄丢），所以不写“不相交返回空”，而是只往相交的那边走，两边都相交才合并。

### 2.3 区间加、区间 gcd：差分以后修改变成单点 {#gcd}

1. **题目：洛谷 P10463 Interval GCD**
   - **操作**：`C l r d` 把 $a_l..a_r$ 都加 $d$；`Q l r` 输出 $\gcd(a_l, \dots, a_r)$。

2. **gcd 打不了区间加的标记**
   - **只知道 gcd，算不出都加 $d$ 以后的 gcd**：$\{2, 4\}$ 和 $\{2, 6\}$ 的 gcd 都是 2，都加 2 以后变成 $\{4, 6\}$ 和 $\{4, 8\}$，gcd 分别是 2 和 4。1.3 的第一条不满足。

3. **换成差分数组，区间加变成两次单点修改**
   - **gcd 里可以减去前一个数**：$\gcd(x, y) = \gcd(x, y - x)$，逐个用下去得到
     $$\gcd(a_l, a_{l+1}, \dots, a_r) = \gcd(a_l, b_{l+1}, \dots, b_r), \qquad b_i = a_i - a_{i-1}.$$
   - **区间加只改差分的两个位置**：$a_l..a_r$ 都加 $d$，只有 $b_l$ 加 $d$、$b_{r+1}$ 减 $d$，中间的差不变。
   - **$a_l$ 也从差分里求**：$a_l = b_1 + \dots + b_l$。所以一棵线段树建在 $b$ 上，每个结点存区间和与区间 gcd，只有单点修改，不用标记。

4. **代码**

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   using ll = long long;

   int n, q;
   vector<ll> s, g;   // 差分数组 b 在这一段的和、gcd

   void push_up(int o) {
       s[o] = s[o<<1] + s[o<<1|1];
       g[o] = gcd(g[o<<1], g[o<<1|1]);
   }

   void build(int o, int l, int r, const vector<ll>& b) {
       if (l == r) {
           s[o] = b[l];
           g[o] = b[l];
           return;
       }
       int m = (l + r) >> 1;
       build(o<<1, l, m, b);
       build(o<<1|1, m+1, r, b);
       push_up(o);
   }

   // b_x 加 v
   void add(int o, int l, int r, int x, ll v) {
       if (l == r) {
           s[o] += v;
           g[o] = s[o];
           return;
       }
       int m = (l + r) >> 1;
       if (x <= m) {
           add(o<<1, l, m, x, v);
       } else {
           add(o<<1|1, m+1, r, x, v);
       }
       push_up(o);
   }

   ll qsum(int o, int l, int r, int ql, int qr) {
       if (ql <= l && r <= qr) return s[o];
       int m = (l + r) >> 1;
       ll res = 0;
       if (ql <= m) res += qsum(o<<1, l, m, ql, qr);
       if (qr > m) res += qsum(o<<1|1, m+1, r, ql, qr);
       return res;
   }

   ll qgcd(int o, int l, int r, int ql, int qr) {
       if (ql <= l && r <= qr) return g[o];
       int m = (l + r) >> 1;
       ll res = 0;
       if (ql <= m) res = gcd(res, qgcd(o<<1, l, m, ql, qr));
       if (qr > m) res = gcd(res, qgcd(o<<1|1, m+1, r, ql, qr));
       return res;
   }

   int main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       cin >> n >> q;
       vector<ll> a(n + 1), b(n + 1);
       for (int i = 1; i <= n; i++) {
           cin >> a[i];
           b[i] = a[i] - a[i - 1];
       }
       s.assign(4 * n, 0);
       g.assign(4 * n, 0);
       build(1, 1, n, b);
       while (q--) {
           string op;
           int l, r;
           cin >> op >> l >> r;
           if (op == "C") {
               ll d;
               cin >> d;
               add(1, 1, n, l, d);
               if (r + 1 <= n) add(1, 1, n, r + 1, -d);
           } else {
               ll res = qsum(1, 1, n, 1, l);              // a_l
               if (l < r) res = gcd(res, qgcd(1, 1, n, l + 1, r));
               cout << res << "\n";
           }
       }
   }
   ```

   - **差分可能是负数**：`std::gcd` 按绝对值算，结果非负；`gcd(x, 0) = |x|`，所以 $l = r$ 时直接输出 $|a_l|$。
   - **差分是这类题的通用办法**：标记打不了的区间修改，先看能不能换一个量维护，让区间修改变成单点修改。

### 2.4 Info + Tag：把两件事写成两个结构体 {#info-tag}

1. **树的代码不动，每道题只写两个结构体**
   - **Info 是结点存的东西**：`operator+` 就是 push_up 的合并，`Info()` 要是合并的单位元（区间和是 0，最大值是 $-\infty$），区间外的部分返回它。
   - **Tag 是标记**：`Tag::apply` 是标记复合，把新标记接在旧标记后面；`Tag()` 是恒等标记。
   - **`Info::apply(Tag)` 是标记直接改结点的值**：正好对应 1.3 的两条要求。

2. **复杂度**
   - **和 1.4 一样**：建树 $O(n)$，修改、询问、`findFirst` 每次 $O(\log n)$，乘上一次合并或复合的代价。

3. **代码：通用懒标记线段树**

   ```cpp
   // 下标从 0 开始，区间都是左闭右开 [l, r)
   template<class Info, class Tag>
   struct LazySegmentTree {
       int n;
       std::vector<Info> info;
       std::vector<Tag> tag;
       LazySegmentTree(std::vector<Info> init) {
           n = init.size();
           info.assign(4 << std::__lg(n), Info());
           tag.assign(4 << std::__lg(n), Tag());
           std::function<void(int, int, int)> build = [&](int p, int l, int r) {
               if (r - l == 1) {
                   info[p] = init[l];
                   return;
               }
               int m = (l + r) / 2;
               build(2 * p, l, m);
               build(2 * p + 1, m, r);
               pull(p);
           };
           build(1, 0, n);
       }
       void pull(int p) {
           info[p] = info[2 * p] + info[2 * p + 1];
       }
       void apply(int p, const Tag &v) {
           info[p].apply(v);
           tag[p].apply(v);
       }
       void push(int p) {
           apply(2 * p, tag[p]);
           apply(2 * p + 1, tag[p]);
           tag[p] = Tag();
       }
       // 单点赋值：a[x] = v
       void modify(int p, int l, int r, int x, const Info &v) {
           if (r - l == 1) {
               info[p] = v;
               return;
           }
           int m = (l + r) / 2;
           push(p);
           if (x < m) {
               modify(2 * p, l, m, x, v);
           } else {
               modify(2 * p + 1, m, r, x, v);
           }
           pull(p);
       }
       void modify(int p, const Info &v) {
           modify(1, 0, n, p, v);
       }
       Info rangeQuery(int p, int l, int r, int x, int y) {
           if (l >= y || r <= x) {
               return Info();
           }
           if (l >= x && r <= y) {
               return info[p];
           }
           int m = (l + r) / 2;
           push(p);
           return rangeQuery(2 * p, l, m, x, y) + rangeQuery(2 * p + 1, m, r, x, y);
       }
       Info rangeQuery(int l, int r) {
           return rangeQuery(1, 0, n, l, r);
       }
       void rangeApply(int p, int l, int r, int x, int y, const Tag &v) {
           if (l >= y || r <= x) {
               return;
           }
           if (l >= x && r <= y) {
               apply(p, v);
               return;
           }
           int m = (l + r) / 2;
           push(p);
           rangeApply(2 * p, l, m, x, y, v);
           rangeApply(2 * p + 1, m, r, x, y, v);
           pull(p);
       }
       void rangeApply(int l, int r, const Tag &v) {
           return rangeApply(1, 0, n, l, r, v);
       }
       // [x, y) 里第一个满足 pred 的位置，没有返回 -1（2.5）
       template<class F>
       int findFirst(int p, int l, int r, int x, int y, F pred) {
           if (l >= y || r <= x || !pred(info[p])) {
               return -1;
           }
           if (r - l == 1) {
               return l;
           }
           int m = (l + r) / 2;
           push(p);
           int res = findFirst(2 * p, l, m, x, y, pred);
           if (res == -1) {
               res = findFirst(2 * p + 1, m, r, x, y, pred);
           }
           return res;
       }
       template<class F>
       int findFirst(int l, int r, F pred) {
           return findFirst(1, 0, n, l, r, pred);
       }
       // [x, y) 里最后一个满足 pred 的位置，没有返回 -1
       template<class F>
       int findLast(int p, int l, int r, int x, int y, F pred) {
           if (l >= y || r <= x || !pred(info[p])) {
               return -1;
           }
           if (r - l == 1) {
               return l;
           }
           int m = (l + r) / 2;
           push(p);
           int res = findLast(2 * p + 1, m, r, x, y, pred);
           if (res == -1) {
               res = findLast(2 * p, l, m, x, y, pred);
           }
           return res;
       }
       template<class F>
       int findLast(int l, int r, F pred) {
           return findLast(1, 0, n, l, r, pred);
       }
   };
   ```

   - **区间是左闭右开**：题目给的 $[l, r]$（从 1 开始）要写成 `rangeQuery(l - 1, r)`。
   - **`push` 不判标记是不是空的**：空标记下推一次也不会错，只是多做一点事。

4. **例子：1.4 的 P3372 用它写**

   ```cpp
   // 套上面的 LazySegmentTree
   using ll = long long;

   struct Tag {
       ll add = 0;
       void apply(const Tag &t) {         // 复合：先加 add 再加 t.add
           add += t.add;
       }
   };

   struct Info {
       ll sum = 0;
       int len = 0;
       void apply(const Tag &t) {         // 标记直接改结点：和加上 add × 长度
           sum += t.add * len;
       }
   };

   Info operator+(const Info &a, const Info &b) {   // 合并
       return {a.sum + b.sum, a.len + b.len};
   }

   int main() {
       std::ios::sync_with_stdio(false);
       std::cin.tie(nullptr);
       int n, q;
       std::cin >> n >> q;
       std::vector<Info> init(n);
       for (int i = 0; i < n; i++) {
           std::cin >> init[i].sum;
           init[i].len = 1;
       }
       LazySegmentTree<Info, Tag> seg(init);
       while (q--) {
           int op, l, r;
           std::cin >> op >> l >> r;
           if (op == 1) {
               ll v;
               std::cin >> v;
               seg.rangeApply(l - 1, r, Tag{v});
           } else {
               std::cout << seg.rangeQuery(l - 1, r).sum << "\n";
           }
       }
   }
   ```

   - **长度要存进 Info**：`Info::apply` 只能看到自己，和加 $v \times$ 长度就得知道长度，所以叶子的 `len` 设成 1，合并时相加。
   - **2.1 的乘加标记换成 `Tag{k, b}`**：`apply(t)` 写成 `k = k * t.k`、`b = b * t.k + t.b`，`Info::apply` 写成 `sum = sum * t.k + t.b * len`，树的代码不动。

### 2.5 线段树上二分：找区间里第一个满足条件的位置 {#descend}

1. **题目：LeetCode 2940 找到 Alice 和 Bob 可以相遇的建筑**
   - **题意**：[LC 2940](https://leetcode.cn/problems/find-building-where-alice-and-bob-can-meet/)，`heights[i]` 是第 $i$ 栋楼的高度（下标从 0 开始）。从 $i$ 能跳到 $j$ 当且仅当 $i < j$ 且 `heights[i] < heights[j]`。每个询问给 Alice 和 Bob 所在的楼 $a$、$b$，求两人都能到达（可以不动）的最左边的楼，没有就输出 $-1$。$n, q \le 5 \times 10^4$。
   - **先换成找位置**：设 $a < b$。$a = b$ 或 `heights[a] < heights[b]` 时答案是 $b$（Alice 跳过去）。否则 `heights[a]` 是两人里较高的，要找 $b$ 右边第一栋比 `heights[a]` 高的楼。

2. **在树上往下走，一次 O(log n)**
   - **二分加区间最大值要 $O(\log^2 n)$**：二分右端点，每次问一次区间最大值。
   - **直接在树上走只要 $O(\log n)$**：一个结点的最大值不超过 $h$，这一段里就没有比 $h$ 高的，整段跳过；否则先进左儿子找，左边没有再进右儿子。
   - **能这样走的条件**：pred 对一段的 Info 成立，当且仅当这一段里有满足条件的位置。区间最大值配“$> h$”就满足。

3. **代码**

   ```cpp
   // 套 2.4 的 LazySegmentTree：结点存区间最大值，没有区间修改，Tag 是空的
   struct Tag {
       void apply(const Tag &t) {}
   };

   struct Info {
       int mx = -1;                         // 高度都是正数，-1 是单位元
       void apply(const Tag &t) {}
   };

   Info operator+(const Info &a, const Info &b) {
       return {std::max(a.mx, b.mx)};
   }

   class Solution {
   public:
       vector<int> leftmostBuildingQueries(vector<int>& heights, vector<vector<int>>& queries) {
           int n = heights.size();
           vector<Info> init(n);
           for (int i = 0; i < n; i++) init[i] = {heights[i]};
           LazySegmentTree<Info, Tag> seg(init);
           vector<int> ans;
           for (auto& qu : queries) {
               int a = min(qu[0], qu[1]);
               int b = max(qu[0], qu[1]);
               if (a == b || heights[a] < heights[b]) {
                   ans.push_back(b);
               } else {
                   int h = heights[a];
                   ans.push_back(seg.findFirst(b + 1, n, [&](const Info &v) { return v.mx > h; }));
               }
           }
           return ans;
       }
   };
   ```

   - **`findFirst(b + 1, n, ...)` 在 $b$ 是最后一栋时区间为空**：根结点直接判成不相交，返回 $-1$，正好是“没有”。
   - **同一个写法找最后一个**：`findLast` 先进右儿子，用来找“左边最近一个比它大的”这类问题。

## 练习 {#practice}

每题后面一句话提示练的是哪一节。

**必做**

1. [洛谷 P3372 线段树 1](https://www.luogu.com.cn/problem/P3372)：1.4 的模板，区间加、区间和。
2. [洛谷 P3373 线段树 2](https://www.luogu.com.cn/problem/P3373)：2.1，乘加两种标记的复合顺序。
3. [洛谷 P4513 小白逛公园](https://www.luogu.com.cn/problem/P4513)：2.2，结点存 4 个量，$a > b$ 要交换。
4. [洛谷 P10463 Interval GCD](https://www.luogu.com.cn/problem/P10463)：2.3，差分以后单点修改。
5. [LeetCode 2940 找到 Alice 和 Bob 可以相遇的建筑](https://leetcode.cn/problems/find-building-where-alice-and-bob-can-meet/)：2.5，线段树上二分。

**选做**

6. [LeetCode 307 区域和检索 - 数组可修改](https://leetcode.cn/problems/range-sum-query-mutable/)：单点修改、区间和，用树状数组更短。
7. [洛谷 P1253 扶苏的问题](https://www.luogu.com.cn/problem/P1253)：区间赋值、区间加、区间最大值，1.3 的赋值和加怎么复合。
8. [洛谷 P4145 上帝造题的七分钟 2](https://www.luogu.com.cn/problem/P4145)：区间开根号、区间和，打不了标记，直接改到叶子，整段都不超过 1 就跳过（1.3 的反例）。

## 和地图上其他格子的连接 {#links}

- **单点修改、前缀询问用树状数组**：代码只有十几行，常数也小，靠的是 [A2（下）3.1](/zh/algo/a2-hash-greedy-bits/) 的 lowbit。区间修改、要维护复杂信息时再用线段树。
- **线性基放进结点**：合并两个线性基是 $O(60^2)$，线段树就能回答区间的最大异或（[L3](/zh/algo/l3-xor-basis/)）。
- **矩阵当结点和标记**：区间加、区间求斐波那契和，结点存向量和，标记存矩阵（[L4 1.4](/zh/algo/l4-matrix-power/)）。
- **转换值放进线段树**：多重集写成 $\sum B^{a_i}$ 以后，区间加变成区间乘（[I1 2.4](/zh/algo/i1-invariants-construction/)）。
