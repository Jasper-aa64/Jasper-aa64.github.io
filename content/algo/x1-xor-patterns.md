---
title: "X1: How XOR Problems Are Set"
date: 2026-12-01
slug: "x1-xor-patterns"
categories: [Problem Solving]
tags: [math, xor, bit-manipulation]
description: "XOR is addition without carries: it can 'subtract', so prefix XOR works; every bit is independent, so problems split by bits; it differs from addition exactly by the carries; and it is addition over GF(2). Five patterns built on these four properties: counting by prefix XOR (CF 1109A), summing by bits (ABC147 D), XOR versus addition (CF 1325D), XOR invariants (CF 1516B, Nowcoder Multi-University 5 I), and recognising XOR equations and linear bases (2025 Jilin L). With practice problems."
weight: 20
math: true
toc: true
---
XOR problems come in every disguise: range XOR, the sum of pairwise XORs, recovering numbers from their sum and XOR, repeatedly merging neighbours, switching lights.

- **Only four properties sit behind them**: XOR can "subtract", every bit is independent, it differs from addition only by the carries, and it is addition over GF(2).
- **Each property is one pattern**: see which one a problem uses and the method is mostly settled.
- **Two things are not repeated here**: solving XOR systems is in section 5 of [L2 Gaussian Elimination](/algo/l2-gaussian-elimination/), the linear basis is in [L3](/algo/l3-xor-basis/). Section 2.6 only covers how to recognise them from a statement.

<style>.chroma .line.hl{background:rgba(56,139,253,.15)}</style>

## 1. Four Properties of XOR

> The essence of XOR: addition without carries, each bit added mod 2 on its own.

### 1.1 It Can "Subtract": $x \oplus x = 0$

**XOR is its own inverse, so a range XOR can be obtained by "subtracting" two prefixes, just like prefix sums.**

1. **Prefix XOR**
   - **$a_l \oplus \cdots \oplus a_r = p_r \oplus p_{l-1}$**: $p_i$ is the XOR of the first $i$ numbers; the first $l - 1$ numbers appear once in $p_r$ and once in $p_{l-1}$, and cancel.
   - **Example**: $a = (1, 2, 3)$, $p = (0, 1, 3, 0)$. $a_2 \oplus a_3 = 2 \oplus 3 = 1$, which also equals $p_3 \oplus p_1 = 0 \oplus 1$.
2. **A range XOR of 0 means two equal prefixes**
   - **$p_r \oplus p_{l-1} = 0 \iff p_r = p_{l-1}$**: counting "ranges with XOR 0" is counting pairs of equal prefixes, with a hash table.
   - **The same on trees**: with $d_u$ the XOR on the path from the root to $u$, the path XOR from $u$ to $v$ is $d_u \oplus d_v$; the common part cancels.
3. **The same number XORed $k$ times**
   - **Even $k$ gives 0, odd $k$ gives the number itself**: so a formula with "$m$ equal quantities XORed together" must be simplified separately for even and odd $m$.
   - **Example**: the good matrices of 2025 Jilin L split into four cases by the parity of $n$ and $m$, see 2.6.

### 1.2 Every Bit Is Independent

**XOR has no carries; bit $b$ of the result depends only on bit $b$ of the inputs, so the problem splits into 60 independent 0/1 problems, recombined with weights $2^b$.**

1. **Splitting by bits**
   - **The sum of pairwise XORs becomes, per bit, the number of pairs with "one 1 and one 0"**: if bit $b$ has $c$ ones, it contributes $c(n - c) \cdot 2^b$.
   - **Example**: the pairwise XORs of $(1, 2, 3)$ are 3, 2, 1, summing to 6. Bit 0 has two ones (1 and 3), contributing $2 \cdot 1 \cdot 1 = 2$; bit 1 also has two (2 and 3), contributing $2 \cdot 1 \cdot 2 = 4$; total 6.
2. **Greedy by bits**
   - **Decide from the high bit down, take a 1 whenever possible**: a 1 in a high bit outweighs all lower bits together. The 01-trie for maximum XOR and the linear basis for the maximum are both this greedy, see [A6](/zh/algo/a6-strings-and-design/) (in Chinese) and [L3](/algo/l3-xor-basis/).

### 1.3 It Differs from Addition Only by the Carries

**$a + b = (a \oplus b) + 2(a \mathbin{\&} b)$: XOR is addition without carries, $a \mathbin{\&} b$ marks the carry out of each bit, and a carry moves one place left, hence the factor 2.**

1. **Consequences**
   - **$a \oplus b \le a + b$**: the difference is $2(a \mathbin{\&} b) \ge 0$.
   - **$a \oplus b$ and $a + b$ have the same parity**: the difference is even.
   - **$a + b + (a \oplus b) = 2(a \mid b)$**: because $a \mid b = (a \oplus b) + (a \mathbin{\&} b)$; double it and substitute the first identity.
2. **For several numbers**
   - **The sum of $n$ numbers minus their XOR is always a non-negative even number**: per bit, the count of ones minus its remainder mod 2 is non-negative and even.
   - **Example**: $(1, 1, 1)$ has sum 3 and XOR 1, difference 2.

### 1.4 XOR Is Addition over GF(2)

**Numbers are 0/1 vectors, XOR is vector addition, and "XOR any subset" is a linear combination.**

1. **The tools of linear algebra apply directly**
   - **The XORs of all subsets form a linear space**: represented by a linear basis, see [L3](/algo/l3-xor-basis/).
   - **"The XOR of some quantities equals a given value" is a linear equation mod 2**: solved by Gaussian elimination, see section 5 of [L2](/algo/l2-gaussian-elimination/).
2. **XOR invariants**
   - **When an operation XORs several numbers with the same values, the change in the total XOR can be computed directly**: a change of 0 means an invariant.
   - **Example**: replacing two neighbours by their XOR leaves the total XOR unchanged, see 2.4. This is the same idea as [I1 Invariants and Construction](/algo/i1-invariants-construction/).

## 2. Five Patterns

### 2.1 Counting with Prefix XOR: CF 1109A

**The pattern is "count the ranges satisfying some XOR condition": by 1.1 turn a range into two prefixes, then count with a hash table or an array.**

[CF 1109A Sasha and a Bit of Relax](https://codeforces.com/problemset/problem/1109/A)

1. **Statement**

   An array $a$ of length $n$. A range $[l, r]$ of even length whose left half has the same XOR as its right half is called "funny". Count the funny ranges.

   - **Input**: first line $n$ ($2 \le n \le 3 \times 10^5$), second line $a_1..a_n$ ($0 \le a_i < 2^{20}$).
   - **Output**: one integer.

   **Input**

   ```text
   5
   1 2 3 4 5
   ```

   **Output**

   ```text
   1
   ```
2. **Idea**
   1. **Equal halves means the whole range XORs to 0**: $x = y \iff x \oplus y = 0$, and the whole range's XOR is left half XOR right half.
   2. **The whole range XORs to 0 iff $p_r = p_{l-1}$**: see 1.1.
   3. **Even length means $r$ and $l - 1$ have the same parity**.
   4. **Counting**: scan left to right; `cnt[v][t]` counts earlier positions with index parity $t$ and prefix XOR $v$. At $r$, first add `cnt[p_r][r % 2]`, then record $r$ itself. Since $a_i < 2^{20}$, a plain array works.
   5. **Sample**: $p_0..p_5 = 0, 1, 3, 0, 4, 1$. The equal pairs are $(0, 3)$ and $(1, 5)$; the first has different parities, so only $(1, 5)$ counts, the range $[2, 5]$: $2 \oplus 3 = 1 = 4 \oplus 5$.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(n + 2^{20})$.
   - **Record $p_0 = 0$ first**: otherwise ranges starting at the first element are missed.
   - **The answer exceeds `int`**: up to about $n^2/4 \approx 2.25 \times 10^{10}$.
   - **For the maximum-XOR range use a 01-trie**: counting uses a hash table, the maximum uses a trie with the bitwise greedy, see [A6](/zh/algo/a6-strings-and-design/) (in Chinese).

### 2.2 Summing by Bits: ABC147 D

**The pattern is "add up the XOR over all pairs or all ranges": by 1.2 count, for every bit, the pairs that differ in that bit.**

[AtCoder ABC147 D Xor Sum 4](https://atcoder.jp/contests/abc147/tasks/abc147_d)

1. **Statement**

   Given $n$ numbers, compute $\sum_{i < j} (a_i \oplus a_j)$ mod $10^9 + 7$.

   - **Input**: first line $n$ ($2 \le n \le 3 \times 10^5$), second line $a_1..a_n$ ($0 \le a_i < 2^{60}$).
   - **Output**: one integer.

   **Input**

   ```text
   3
   1 2 3
   ```

   **Output**

   ```text
   6
   ```
2. **Idea**
   1. **Bit $b$ only looks at bit $b$**: a pair XORs to 1 in bit $b$ iff one has a 1 and the other a 0 there. With $c$ ones in bit $b$, there are $c(n - c)$ such pairs.
   2. **Answer** $= \sum_b c_b (n - c_b) \cdot 2^b$. The sample is worked out in 1.2.
   3. **The range version: the sum of the XORs of all subarrays reduces to this problem after turning ranges into prefix pairs.**
      - **Ranges and prefix pairs correspond one to one**: let $p_0 = 0$ and $p_i = a_1 \oplus \cdots \oplus a_i$. The XOR of $[l, r]$ is $p_r \oplus p_{l-1}$ (1.1); record it as the index pair $(l - 1, r)$. $1 \le l \le r \le n$ corresponds exactly to $0 \le l - 1 < r \le n$, so each range is exactly one pair $i < j$ among $p_0..p_n$, and vice versa.
      - **So the question becomes this problem**: the sum of all range XORs $= \sum_{0 \le i < j \le n} (p_i \oplus p_j)$, the sum of pairwise XORs of the $n + 1$ numbers $p_0..p_n$.
      - **Then split by bits**: with $c_b$ ones in bit $b$ among $p_0..p_n$, the answer is $\sum_b c_b (n + 1 - c_b) \cdot 2^b$. Switching to prefixes is the method of 2.1; counting "one 0 and one 1" pairs per bit is the method of this problem.
      - **Check with $a = [1, 2, 3]$**:
        - Directly: the 6 range XORs are $1, 2, 3, 1 \oplus 2 = 3, 2 \oplus 3 = 1, 1 \oplus 2 \oplus 3 = 0$, summing to 10.
        - Via prefixes: $p = 0, 1, 3, 0$, 4 numbers, by bits:
          - Bit 0 is 1 in two of them (1 and 3), contributing $2 \times 2 \times 1 = 4$.
          - Bit 1 is 1 only in 3, contributing $1 \times 3 \times 2 = 6$.
          - Total 10, the same as computed directly.
      - **The pitfall is $p_0$**: count the ones including $p_0 = 0$, and use $n + 1$ rather than $n$ as the total. Leaving out $p_0$ misses every range starting at the first element. The code only needs $a$ replaced by $p_0..p_n$ and `n` by `n + 1`.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(60n)$.
   - **Reduce $2^b$ before multiplying**: $2^{59}$ times $c(n - c)$ overflows `long long`.
   - **Never reduce $a_i$ first**: XOR does not commute with taking remainders; reduce only the per-bit contributions.

### 2.3 Known Sum and XOR: CF 1325D

**The pattern is "a statement involving both sum and XOR": by 1.3, $a + b = (a \oplus b) + 2(a \mathbin{\&} b)$, rewrite the sum as XOR plus carries.**

[CF 1325D Ehab the Xorcist](https://codeforces.com/problemset/problem/1325/D)

1. **Statement**

   Given $u, v$, construct the shortest array of positive integers whose XOR is $u$ and whose sum is $v$. Output $-1$ if none exists.

   - **Input**: one line $u, v$ ($0 \le u, v \le 10^{18}$).
   - **Output**: $-1$, or the length $k$ on the first line and the $k$ numbers on the second (no second line when $k = 0$).

   **Samples** (four in the original, one line $u, v$ each)

   - **`2 4`**: length 2, array `3 1`.
   - **`1 3`**: length 3, array `1 1 1`.
   - **`8 5`**: output `-1`.
   - **`0 0`**: length 0.

2. **Idea**
   1. **Necessary condition**: sum minus XOR is a non-negative even number (1.3 for several numbers), so $u \le v$ and $v - u$ even, otherwise $-1$.
   2. **$u = v$**: the empty array if $u = 0$, otherwise the single number $u$.
   3. **Otherwise three numbers always suffice**: let $x = (v - u)/2$ and take $(u, x, x)$. The two $x$ cancel in the XOR, leaving $u$; the sum is $u + 2x = v$.
   4. **Two numbers work iff $u \mathbin{\&} x = 0$; otherwise the answer has 3.**
      - **The AND is forced**: we need $a \oplus b = u$ and $a + b = v$. Substituting $a + b = (a \oplus b) + 2(a \mathbin{\&} b)$ from 1.3 gives $v = u + 2(a \mathbin{\&} b)$, so $a \mathbin{\&} b$ must be $x = (v - u)/2$. The question becomes: are there $a, b$ with $a \oplus b = u$ and $a \mathbin{\&} b = x$?
      - **Look at the two conditions bit by bit**: in each bit $a, b$ have 4 possible values, and the bits of $u$ and $x$ decide them:
        - $u$ bit 0, $x$ bit 0: equal and not both 1, so both 0.
        - $u$ bit 1, $x$ bit 0: different, one 0 and one 1.
        - $u$ bit 0, $x$ bit 1: both 1.
        - $u$ bit 1, $x$ bit 1: XOR 1 requires them to differ, AND 1 requires both to be 1, a contradiction; no solution in this bit.
      - **So the condition is that no bit belongs to both $u$ and $x$**, i.e. $u \mathbin{\&} x = 0$. A single conflicting bit rules out two numbers, and the answer is the three numbers of step 3.
      - **The construction when it holds**: put 1 in both numbers at the bits of $x$, and give all bits of $u$ to $a$: $a = u + x$, $b = x$ ($u$ and $x$ share no bits, so $u + x = u \mathbin{|} x$). Check: in $a \oplus b$ the bits of $x$ cancel, leaving $u$; $a + b = u + 2x = v$. Here $u < v$, so $x > 0$ and both numbers are positive.
   5. **Samples**:
      - **$(2, 4)$**: $x = 1$. $u = 10_2$, $x = 01_2$, no common bit, so two numbers $a = 11_2 = 3$, $b = 1$.
      - **$(1, 3)$**: $x = 1$. Both $u$ and $x$ have the lowest bit set, which asks the two numbers to "differ" and "both be 1" there; two numbers fail, output three: $1, 1, 1$.
      - **$(8, 5)$**: $u > v$, output $-1$.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(1)$.
   - **Parenthesise `u & x`**: `==` binds tighter than `&`, so `u & x == 0` means `u & (x == 0)`.
   - **A similar problem, [CF 76D Plus and xor](https://codeforces.com/problemset/problem/76/D)**: given $X + Y$ and $X \oplus Y$, find the smallest $X$: it is the $x$ of step 4, and the other number is $x$ plus the XOR.

### 2.4 Deciding Feasibility with an XOR Invariant: CF 1516B

**The pattern is "repeat an operation, can the array end up looking like this": first compute the operation's effect on the total XOR; if the total XOR is invariant, it fixes what the final state can look like.**

[CF 1516B AGAGA XOOORRR](https://codeforces.com/problemset/problem/1516/B)

1. **Statement**

   An array of length $n$; each step picks two neighbours, removes them, and puts their XOR in their place (length drops by 1). Can the array end with all elements equal and at least 2 elements left?

   - **Input**: first line $t$ ($1 \le t \le 15$). Each test: first line $n$ ($2 \le n \le 2000$), second line $a_1..a_n$ ($0 \le a_i < 2^{30}$).
   - **Output**: YES or NO per test.

   **Input**

   ```text {hl_lines=["2-3"]}
   2
   3
   0 2 2
   4
   2 3 1 10
   ```

   **Output**

   ```text {hl_lines=[1]}
   YES
   NO
   ```
2. **Idea**
   1. **The total XOR $X$ is invariant**: replacing two numbers by their XOR keeps the total. If $k$ copies of $y$ remain, $X$ is the XOR of $k$ copies of $y$ (1.1, item 3).
   2. **Only 2 or 3 final elements need checking**: 4 equal numbers can merge the first 3 into 1, leaving 2; so anything above 3 reduces to 2 or 3.
      - **2 left**: $y \oplus y = 0$, which needs $X = 0$. Conversely, if $X = 0$, any cut point gives equal XORs on the two sides, so it works.
      - **3 left**: needs $X = y$, i.e. the array can be cut into 3 pieces each with XOR $X$.
   3. **Cut greedily**: accumulate the XOR from the left, and cut and reset whenever it reaches $X$. The total is $X \ne 0$, so the number of pieces cut is odd and the remaining tail XORs to 0, which merges into the last piece. At least 3 pieces means YES.
   4. **Samples**: in the first test $X = 0$, YES. In the second $X = 2 \oplus 3 \oplus 1 \oplus 10 = 10$ and the greedy only cuts 1 piece at the end, NO.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(n)$ per test.
   - **With $X \ne 0$, two pieces are not enough**: two pieces each with XOR $X$ give a total of 0, contradicting $X \ne 0$; three are needed.
   - **"At least 2 left" is the crux**: a single element is always reachable, which is why the problem excludes it.

### 2.5 XOR Invariant plus Construction: 2026 Nowcoder Multi-University 5 I

**The pattern is "give a scheme that does as well as possible": first use an XOR invariant to prove how far one can get at best, then construct a scheme reaching it.**

2026 Nowcoder Multi-University Training Contest 5, problem I, time limit 1 s.

1. **Statement**

   Given $n$, let $N = 2^n - 1$; there is a 01 string $s$ of length $N$ (indices $1 \sim N$). Operations numbered $x = 1, \dots, N$ are performed in order; operation $x$ may be skipped, or pick $y \ne z$ ($1 \le y, z \le N$) with $x = y \oplus z$ and flip positions $x, y, z$. Give a scheme that leaves at most one 1. Output $y$ if operation $x$ is performed and 0 if skipped. A solution always exists, and the sample output is just one valid scheme.

   - **Input**: first line $T$ ($1 \le T \le 1000$). Each test: first line $n$ ($1 \le n \le 20$), second line the 01 string of length $N$. Over all tests $\sum N \le 2 \times 10^6$.
   - **Output**: one line of $N$ integers $b_1, \dots, b_N$ per test.

   **Input** (3 of the 8 tests)

   ```text {hl_lines=["2-3"]}
   3
   2
   110
   2
   101
   2
   111
   ```

   **Output**

   ```text {hl_lines=[1]}
   0 1 0
   0 0 1
   0 3 0
   ```
2. **Idea**
   1. **"The XOR of the indices holding a 1" is invariant**: the three flipped indices satisfy $x \oplus y \oplus z = 0$. Flipping one position XORs its index into this value, so flipping all three changes it by $x \oplus y \oplus z = 0$.
   2. **So at most one 1 is the best possible**: if the value is non-zero, at least one 1 must remain (at the index equal to the value). "At most one 1", as required, is the best case.
   3. **Construction: scan upwards, keeping at most one 1 among the scanned positions**. `pos` holds the only position among those scanned that may be 1. At $i$:
      - **$s_i = 0$**: skip.
      - **$s_i = 1$ and no `pos`**: set `pos` $= i$, skip.
      - **$s_i = 1$ and a `pos` exists**: perform operation $i$ with $y = $ `pos`, flipping $i$, `pos` and $i \oplus$ `pos`. If $i \oplus$ `pos` $< i$, it was 0 and becomes 1, so `pos` moves there; otherwise it lies ahead, the scanned part is all 0, and `pos` is cleared.
   4. **Validity**: $i \ne$ `pos`, so $i \oplus$ `pos` is non-zero; both are below $2^n$, so is their XOR, which lies in $[1, N]$.
   5. **Sample `110`**: at 1, `pos` $= 1$; at 2, perform operation 2 with $y = 1$, flipping 2, 1, 3; the string becomes `001`, 3 lies ahead, `pos` is cleared; at 3, `pos` $= 3$. Output `0 1 0`, one 1 left.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(N)$.
   - **A bit flipped ahead must be updated in the array**: when $i \oplus$ `pos` $> i$, that bit was flipped, and the scan must see the flipped value when it gets there.
   - **Large output**: $\sum N$ reaches $2 \times 10^6$; turn off synchronisation and use `'\n'`.

### 2.6 Recognising XOR Equations and Linear Bases: 2025 Jilin L

**The pattern is a statement that never mentions linear algebra, yet the condition is "the XOR of some quantities equals a value" or "XOR any subset": the former is an XOR equation, the latter a linear basis.**

First, how to recognise them in a statement:

1. **"XOR any subset", "subset XOR"** → a linear space, use a linear basis
   - **Can a value be formed, what is the maximum, the $k$-th smallest, how many values**: all basic operations from section 2 of [L3](/algo/l3-xor-basis/).
2. **"How many different XOR sets", "can two sets form the same values"** → compare two spaces
   - **The normalised linear basis is the canonical form of a space**: two spaces are equal iff their normalised bases are equal. This is the same idea as "reach the same canonical form" in [I1](/algo/i1-invariants-construction/) 1.2. The example is CCPC Final 2025 L in L3 5.1, counting the distinct spans of ranges.
3. **"Pressing a switch flips some positions", "every cell equals the XOR of some cells"** → a system of XOR equations
   - **Few variables: Gaussian elimination directly**: each switch pressed or not is a 0/1 variable, see L2 section 5.
   - **Size $10^{18}$: solve by hand**: the equations are very regular; simplify "$m$ equal quantities XORed" by parity as in 1.1, item 3. The good matrices below work this way.

[Gym 105922L Good Matrix](https://codeforces.com/gym/105922/problem/L), time limit 1 s.

1. **Statement**

   An $n \times m$ 01 matrix $A$ is good if for every $(i, j)$ the XOR of row $i$ XOR the XOR of column $j$ equals $A_{i,j}$. Count good matrices mod 998244353.

   - **Input**: first line $T$ ($T \le 2 \times 10^5$), each test one line $n, m$ ($1 \le n, m \le 10^{18}$).
   - **Output**: one integer per test.

   **Input**

   ```text {hl_lines=[2,4,6]}
   5
   1 5
   2 5
   3 5
   3 3
   123 456
   ```

   **Output**

   ```text {hl_lines=[1,3,5]}
   16
   2
   64
   16
   400944928
   ```
2. **Idea**
   1. **Notation**: $r_i$ is the XOR of row $i$, $c_j$ of column $j$, $R = \bigoplus_i r_i$, $C = \bigoplus_j c_j$. The condition is $A_{i,j} = r_i \oplus c_j$.
   2. **$R = C$**: both are the XOR of the whole matrix (double counting).
   3. **Substitute the condition back into the definitions of rows and columns**, simplifying with 1.1, item 3:

      $$r_i = \bigoplus_{j=1}^{m} (r_i \oplus c_j) = ([m \text{ odd}] \cdot r_i) \oplus C, \qquad c_j = ([n \text{ odd}] \cdot c_j) \oplus R$$

      - **$m$ odd**: $r_i$ cancels on both sides, giving $C = 0$, and $r_i$ is free.
      - **$m$ even**: every $r_i = C$.
      - **$n$ likewise**: $R = 0$ for odd $n$, every $c_j = R$ for even $n$.
   4. **Counting $(r, c)$ counts matrices**: $r, c$ are determined by $A$; conversely, any $(r, c)$ satisfying the conditions above fills a good matrix via $A_{i,j} = r_i \oplus c_j$.
   5. **Four cases**:
      - **$n, m$ both odd**: $R = C = 0$; $r$ is a length-$n$ vector with XOR 0, $2^{n-1}$ ways; $c$ has $2^{m-1}$; in total $2^{n+m-2}$.
      - **$n, m$ both even**: every $r_i = C$, and $R$ is an even number of copies of $C$, so 0; likewise $C = 0$. Only the zero matrix, 1 way.
      - **$n$ odd, $m$ even**: every $r_i = C$, and $R$ is an odd number of copies of $C$, so $R = C$; odd $n$ also gives $R = 0$, so $r$ is all 0. $c$ is a vector with XOR 0, $2^{m-1}$ ways.
      - **$n$ even, $m$ odd**: symmetric, $2^{n-1}$ ways.
   6. **Sample test 1 ($1 \times 5$)**: each column has one element, $c_j = A_j$, and the condition reduces to the row XOR $r = 0$, i.e. an even number of ones: $1 + 10 + 5 = 16$ ways, which equals $2^{1+5-2}$.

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

3. **Complexity and pitfalls**
   - **Complexity**: $O(\log(n + m))$ per test.
   - **No actual elimination**: there are $nm$ variables, up to $10^{36}$; only the symmetry of the equations makes a hand solution possible.
   - **$A_{i,j}$ appears twice in the condition**: both the row XOR and the column XOR contain it; deriving through $A_{i,j} = r_i \oplus c_j$ handles that automatically.

## Practice

The note after each problem says which section it uses.

**Required**

1. [LC 1310 XOR Queries of a Subarray](https://leetcode.com/problems/xor-queries-of-a-subarray/): 1.1, prefix XOR directly.
2. [LC 421 Maximum XOR of Two Numbers in an Array](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/): 1.2, bitwise greedy with a 01-trie.
3. [Luogu P4551 Longest XOR Path](https://www.luogu.com.cn/problem/P4551): 1.1, prefix XOR on a tree plus a 01-trie.
4. [CF 1109A Sasha and a Bit of Relax](https://codeforces.com/problemset/problem/1109/A): 2.1.
5. [AtCoder ABC147 D Xor Sum 4](https://atcoder.jp/contests/abc147/tasks/abc147_d): 2.2.
6. [CF 1325D Ehab the Xorcist](https://codeforces.com/problemset/problem/1325/D): 2.3.
7. [CF 1516B AGAGA XOOORRR](https://codeforces.com/problemset/problem/1516/B): 2.4.
8. [Gym 105922L Good Matrix](https://codeforces.com/gym/105922/problem/L): 2.6.

**Optional**

9. [CF 76D Plus and xor](https://codeforces.com/problemset/problem/76/D): the two-number version of 2.3.

## Related Posts

- Prefix XOR in 1.1 is the XOR version of the prefix sums of [A1](/algo/a1-complexity-binary-search-two-pointers-prefix-sums/); "XOR everything to find the number that appears once" in A2 3.3 is also $x \oplus x = 0$.
- The bitwise greedy of 1.2 is the 01-trie in A6 and the maximum of a linear basis in [L3](/algo/l3-xor-basis/): the former picks one number, the latter any subset.
- The XOR invariants of 2.4 and 2.5 expand item 4 of [I1 Invariants and Construction](/algo/i1-invariants-construction/) 1.3.
- The two kinds of problem in 2.6 are solved in section 5 of [L2](/algo/l2-gaussian-elimination/) and in [L3](/algo/l3-xor-basis/).
