---
title: "I1: Invariants and Construction"
date: 2026-12-01
slug: "i1-invariants-construction"
categories: [Problem Solving]
tags: [math, invariant, construction]
description: "A quantity the operation cannot change is an invariant: if start and target differ in it, the target is unreachable; prove that equal values always suffice and the decision turns from a search into comparing one number. Where invariants come from (multisets, inversion parity, sums and differences, XOR sums, colourings, double counting, monotone quantities), and four patterns: the 8-puzzle's unsolvable cases, characterising reachability in LC 777, colouring plus construction in 2026 Jilin A, transform values plus a segment tree in 2025 Jilin H. With practice problems."
weight: 19
math: true
toc: true
---
Given a state and an operation, can the start reach the target?

- **Too many states to search**: the 8-puzzle has $9!/2$ reachable states, still fine for BFS; for a sequence of $10^5$ numbers the state count is astronomical.
- **The operation cannot change some quantities**: adjacent swaps cannot change the multiset of numbers; each jump of Manhattan length $K$ ($K$ odd) always flips the parity of $x + y$.
- **Comparing that quantity is enough**: if start and target differ in it, the target is unreachable; prove that equal values always suffice and the decision becomes comparing one number instead of searching. That proof is a construction, which is why invariants and construction are always tested together.

<style>.chroma .line.hl{background:rgba(56,139,253,.15)}</style>

## 1. What an Invariant Is

### 1.1 An Invariant Only Gives a Necessary Condition

**No step changes $I$, so every reachable state satisfies $I(\text{target}) = I(\text{start})$; the converse need not hold.**

1. **Ruling out a solution needs only a necessary condition**
   - **Different $I$ means "impossible" immediately**: no search, no need to know how to move.
   - **Example**: remove two opposite corners of an $8 \times 8$ board; can 31 dominoes of size $1 \times 2$ cover the rest? Colour it like a chessboard: each domino covers one black and one white cell, so every domino adds 1 to both counts and they stay equal. The two opposite corners have the same colour, so after removing them there are 2 fewer black cells than white; no tiling exists.
2. **Equal $I$ tells you nothing**
   - **A single necessary condition alone can mislead**: start and target may share $I$ and still be separated by another restriction.
   - **Example**: adjacent swaps do not change "the sum of the numbers", but $[1, 4]$ and $[2, 3]$ both sum to 5 and no swap turns one into the other. What really characterises adjacent swaps is the multiset, see 1.2.

### 1.2 A Complete Invariant: Equal Means Reachable

**If you can prove "equal $I$ implies mutually reachable", then $I$ characterises reachability completely and the decision is just comparing $I$; the proof brings every state to the same canonical form.**

1. **A canonical form turns the proof into a construction**
   - **Two states that both reach the same canonical form reach each other**: with reversible operations, go from the start to the canonical form, then backwards to the target. So you only need a way to bring any state to the canonical form, and that way is exactly the scheme a construction problem asks you to output.
   - **Example**: the canonical form for adjacent swaps is the sorted sequence. Bubble sort is the way, so two sequences with the same multiset can always be swapped into each other.
2. **Restricting the operation refines the invariant**
   - **If the operation only acts between certain positions, the invariant splits into groups by those positions**: one multiset per group.
   - **Example**: if only $a_i$ and $a_{i+k}$ may be swapped, positions congruent mod $k$ form a group; within a group these are adjacent swaps and any order is possible; across groups nothing moves. The complete invariant is "the multiset of each group", and the canonical form sorts each group. 2025 Jilin H has $k = 2$, see 2.4.
3. **When sufficiency will not prove, an invariant is usually missing**
   - **Where the construction gets stuck is often another invariant**: ask why that step cannot be done.
   - **Example**: only half of the 8-puzzle's states are reachable, and the missing half differs exactly in inversion parity, see 2.1.

### 1.3 Where Invariants Come From

**Look at what the operation changes and what it does not: each kind of operation has its usual invariants.**

1. **Swaps → the multiset**
   - **A swap changes only the order, not which numbers are present**: with restricted positions, group them as in 1.2, one multiset per group.
   - **Example**: 2025 Jilin H swaps at distance two, so odd and even positions each have a multiset.
2. **Number of swaps → inversion parity**
   - **Swapping two numbers always flips the parity of the inversion count**: so an odd and an even number of swaps can never reach the same permutation.
   - **Example**: moving a tile vertically in the 8-puzzle makes one number jump over two others in the flattened sequence; the inversion count changes by $0$ or $\pm 2$, keeping its parity.
3. **Additions → sums, differences, remainders mod $k$**
   - **Adding 1 to two numbers at once keeps their difference and raises their sum by 2**: to make everything equal, first check whether these quantities allow it.
   - **Example**: if two numbers are always increased together, one never catches the other; $a - b$ is invariant.
4. **0/1 flips → XOR sums, parity of the number of 1s**
   - **Flipping an even number of bits at a time keeps the parity of the number of 1s**: flipping a whole row, a whole column or a $2 \times 2$ block are all like this.
   - **Example**: if each step negates a whole row or column, the XOR of the four cells of any $2 \times 2$ sub-rectangle is invariant.
5. **Walking and jumping on a grid → colourings**
   - **Colour the cells so that every step moves between fixed colours**: most commonly two colours by the parity of $x + y$, sometimes three by $(x + y) \bmod 3$.
   - **Example**: in 2026 Jilin A each jump has Manhattan length $K$; for odd $K$ every jump flips the parity of $x + y$, so returning to the start takes an even number of jumps, see 2.3.
6. **The same quantity computed two ways → double counting**
   - **Summing by rows and by columns gives the same quantity**: the equation between the two is a constraint between the conditions.
   - **Example**: in the good matrices of 2025 Jilin L, "the XOR of all row XORs" and "the XOR of all column XORs" are both the XOR of the whole matrix, so they are equal. That constraint decides the four cases by the parities of $n$ and $m$.

### 1.4 Monotone Quantities: Only Ever Increasing

**If every step strictly increases (or decreases) some bounded quantity, the process must stop within finitely many steps, and the number of steps is at most the quantity's range.**

1. **Monotone quantities prove termination and count steps**
   - **They are not invariants, but they are used the same way**: the operation's effect on them is known, so conclusions follow directly.
   - **Example**: swapping an adjacent inverted pair decreases the inversion count by exactly 1, so sorting takes exactly "the inversion count" swaps.
2. **A monotone quantity is also a necessary condition for reachability**
   - **If a quantity can only decrease, the target's value cannot exceed the start's**: combined with invariants this is often the complete characterisation.
   - **Example**: in LC 777 an L only moves left, so each L's index in the target cannot exceed its index in the start, see 2.2.
3. **Potentials in expectation problems**
   - **If each step changes a potential by a fixed amount in expectation, the expected number of steps is the potential difference divided by it**: the probabilistic version of a monotone quantity, called a potential function in expectation problems, see [P1 Probability and Expectation](/algo/p1-probability-expectation/).

## 2. Four Patterns

### 2.1 Ruling Out Solutions: Compare the 8-Puzzle's Inversion Parity First

**The pattern is "can it be reached" or "output $-1$ if not": find an invariant first; if it differs, answer "impossible" at once; if equal, then search or construct.**

The setting of [Luogu P1379 Eight Puzzle](https://www.luogu.com.cn/problem/P1379).

1. **Statement**

   A $3 \times 3$ grid holds 1 to 8 and one blank (written 0); each move swaps the blank with an orthogonal neighbour. Given the start and the target (two 9-character strings read row by row), can the start reach the target?

   **Input**

   ```text
   283104765
   123804765
   ```

   **Output**

   ```text
   YES
   ```
2. **Idea**
   1. **Flatten row by row, drop the 0, and look at the inversions of the 8 numbers**.
      - **Horizontal move**: the blank swaps with a left or right neighbour; without the 0 the sequence is unchanged, and so are the inversions.
      - **Vertical move**: a number moves in from below (or above) the blank, jumping over the 2 numbers between in the flattened sequence. Its order relative to each of them flips once, changing the inversion count by $-2$, $0$ or $+2$.
      - **So the parity of the inversion count is invariant**.
   2. **It is also a complete invariant**: for sliding puzzles of odd width, equal inversion parity always means mutually reachable (a classical result). So the $9!$ states split into two halves of $9!/2$ each.
   3. **Sample**: the start without 0 is 2 8 3 1 4 7 6 5, with $1 + 6 + 1 + 0 + 0 + 2 + 1 = 11$ inversions; the target is 1 2 3 8 4 7 6 5, with $4 + 2 + 1 = 7$. Both odd, so reachable; P1379's answer is 4 moves.
   4. **For even width, add the blank's row**: in the $4 \times 4$ fifteen puzzle a vertical move jumps over 3 numbers and flips the inversion parity, but the blank's row also changes by 1, so the parity of "inversions + blank row" is invariant.

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;

   int inv(string s) {
       int c = 0;
       for (int i = 0; i < 9; i++)
           for (int j = i + 1; j < 9; j++)
               if (s[i] != '0' && s[j] != '0' && s[i] > s[j]) c++;
       return c;
   }

   int main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       string s, t;
       cin >> s >> t;
       if (inv(s) % 2 == inv(t) % 2) cout << "YES\n";
       else cout << "NO\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(9^2)$.
   - **0 does not take part in inversions**: counting it would make horizontal moves change the inversions too.
   - **The minimum number of moves still needs BFS**: the invariant only answers whether it is reachable; in P1379 checking parity first saves searching all $9!/2$ states when there is no solution.

### 2.2 Characterising Reachability: LC 777, Order Fixed, L Only Left, R Only Right

**The pattern is "given two states, can one be turned into the other": find all invariants and monotone quantities, prove that together they suffice, and the decision is an item-by-item comparison.**

[LC 777 Swap Adjacent in LR String](https://leetcode.com/problems/swap-adjacent-in-lr-string/)

1. **Statement**

   Strings over `L`, `R`, `X`. One move replaces an `XL` by `LX`, or an `RX` by `XR`. Given `start` and `end` of equal length (at most $10^4$), can `start` become `end`?

   **Input**

   ```text
   RXXLRXRXL
   XRLXXRRLX
   ```

   **Output**

   ```text
   YES
   ```
2. **Idea**
   1. **What the moves really are**: `L` swaps with `X` and moves one step left; `R` swaps with `X` and moves one step right. `L` and `R` never swap with each other.
   2. **One invariant, two monotone quantities**:
      - **Invariant**: the sequence of `L`s and `R`s with all `X` removed, since `L` and `R` never swap.
      - **Monotone**: each `L`'s index only decreases, each `R`'s index only increases.
   3. **Together they suffice**: with `X` removed, the $k$-th letters of the two strings correspond. If the sequences are equal, every `L` has an index in `start` at least its index in `end`, and every `R` at most, then moving each `L` left into place from left to right, and each `R` right into place from right to left, never gets blocked by another letter.
   4. **Compare with two pointers**: each pointer skips `X`, and the current letters are compared: different means no; an `L` with a smaller index in `start` means no; an `R` with a larger one means no.
   5. **Sample**: with `X` removed both are `RLRRL`. The first `R` goes from 0 to 1, rightwards; `L` from 3 to 2, leftwards; the next two `R`s from 4, 6 to 5, 6; the last `L` from 8 to 7. All satisfied, YES.

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;

   int main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       string s, t;
       cin >> s >> t;
       int n = s.size(), i = 0, j = 0;
       bool ok = true;
       while (true) {
           while (i < n && s[i] == 'X') i++;
           while (j < n && t[j] == 'X') j++;
           if (i == n || j == n) {
               ok = (i == n && j == n);
               break;
           }
           if (s[i] != t[j]) ok = false;
           else if (s[i] == 'L' && i < j) ok = false;
           else if (s[i] == 'R' && i > j) ok = false;
           if (!ok) break;
           i++, j++;
       }
       if (ok) cout << "YES\n";
       else cout << "NO\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(n)$.
   - **Comparing the sequences without `X` is not enough**: `start = "XL"`, `end = "LX"` is reachable, but `start = "LX"`, `end = "XL"` has the same sequence and is not; the difference is the monotone quantity.
   - **Both pointers must finish together**: if one side still has letters and the other has none, the letter counts differ and it is unreachable.

### 2.3 A Colouring Proves Impossibility, Then Construct: 2026 Jilin A

**The pattern is "if possible output a scheme or the optimum, otherwise $-1$": use an invariant such as a colouring to prove some cases impossible, and construct a solution directly for the rest.**

[Gym 106567A Manhattan Cycle](https://codeforces.com/gym/106567/problem/A)

1. **Statement**

   Points with both coordinates integers in $[0, n]$ are special. Two special points at Manhattan distance exactly $K$ can jump to each other. Is there a special point from which an odd number of jumps returns to it? If so output the minimum number of jumps, otherwise $-1$.

   - **Input**: first line $T$ ($T \le 10^5$), each test one line $n, K$ ($1 \le n \le 10^8$, $1 \le K \le 2n$).
   - **Output**: one integer per test.

   **Input**

   ```text {hl_lines=[2,4]}
   3
   1 1
   2 2
   4 8
   ```

   **Output**

   ```text {hl_lines=[1,3]}
   -1
   3
   -1
   ```
2. **Idea**
   1. **The question is the shortest odd cycle**: join points that can jump; returning in an odd number of jumps is an odd cycle. An odd cycle exists iff the graph is not bipartite, so look for a 2-colouring first.
   2. **For odd $K$, a colouring proves it impossible**: colour by the parity of $x + y$. A jump changes the coordinates by a total of $K$, so the parity of $x + y$ always flips; every jump changes colour, returning needs an even number of jumps, and the answer is $-1$.
   3. **For even $K$, construct a triangle**: let $t = K/2$, $s = \lfloor t/2 \rfloor$, and take the three points
      $$(0, 0),\quad (t + s,\; t - s),\quad (s,\; 2t - s).$$
      Every pair is at Manhattan distance $2t = K$, so 3 jumps return to the start, and 3 is the shortest possible odd cycle. The largest coordinate is $2t - s = \lceil 3t/2 \rceil$, so we need $3t \le 2n$.
   4. **When $3t > 2n$, a colouring again**: $K$ is so large that two points that can jump must lie near opposite corners of the square. The official solution colours by the four corners and the middle region; points of the same colour are never at distance $K$, the graph is bipartite, and the answer is $-1$.
   5. **Conclusion**: odd $K$ gives $-1$; for even $K$, output 3 if $3t \le 2n$, otherwise $-1$.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int T;
       cin >> T;
       while (T--) {
           int n, K;
           cin >> n >> K;
           if (K % 2 == 1) cout << -1 << '\n';
           else if (3 * (K / 2) <= 2 * n) cout << 3 << '\n';
           else cout << -1 << '\n';
       }
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(1)$ per test.
   - **The third sample**: $n = 4$, $K = 8$; $K$ is even but $3t = 12 > 8$, the triangle does not fit, so $-1$.
   - **The constructed points must lie in range**: all three must have coordinates in $[0, n]$, so besides the distances check the largest coordinate $\lceil 3t/2 \rceil \le n$.

### 2.4 Comparing Ranges: 2025 Jilin H, the Invariant Is a Multiset, Compared by Transform Values in a Segment Tree

**The pattern is "many updates, many queries asking whether a range can be rearranged into some shape": first reduce it to comparing invariants, then find a quantity that represents the invariant and can be updated in bulk.**

[Gym 105922H Another Palindrome Problem](https://codeforces.com/gym/105922/problem/H), time limit 3 s.

1. **Statement**

   A sequence $a$ of length $n$ and $q$ operations:
   - **Update**: given $l, r, v$, add $v$ to all of $a_l..a_r$.
   - **Query**: given $l, r$ (even length), can $a_l..a_r$ become a palindrome by repeatedly swapping $a_i$ and $a_{i+2}$ ($l \le i \le r - 2$)? Queries do not change the sequence.

   - **Input**: first line $n, q$ ($n, q \le 2 \times 10^5$), second line $a_1..a_n$ ($1 \le a_i \le 10^9$). Then lines `0 l r v` ($1 \le v \le 10^9$) or `1 l r`.
   - **Output**: YES or NO for each query.

   **Input**

   ```text
   5 5
   2 1 2 1 2
   0 2 4 1
   1 1 2
   1 2 3
   1 3 4
   1 4 5
   ```

   **Output**

   ```text
   YES
   NO
   NO
   YES
   ```
2. **Idea**
   1. **The invariant is the multiset of odd positions and the multiset of even positions**: $i$ and $i + 2$ have the same parity, the $k = 2$ grouping of 1.2, and each group can be arranged freely.
   2. **Reduce to comparing two multisets**: the range has even length, so each pair of mirror positions $l + t$ and $r - t$ has one odd and one even position. A palindrome is possible iff the multiset of odd positions equals the multiset of even positions.
      - **Necessary**: each mirror pair is one odd and one even position with equal values, so the two multisets match one to one.
      - **Sufficient**: with equal multisets, arrange the odd positions arbitrarily and put matching values at the even positions according to the mirror pairs. This is the construction of 1.2.
   3. **Represent a multiset by a transform value**: with the transform $f(x) = B^x \bmod p$, the transform value of a multiset is $\sum B^x$, i.e. the polynomial $\sum_x t^x$ (the coefficient of $t^v$ is how many times $v$ occurs) evaluated at $t = B$.
      - **It separates multisets**: two different multisets give different polynomials, and a random $B$ is a root of their difference with tiny probability.
      - **It updates in bulk**: adding $v$ to every value multiplies each term, hence the sum, by $B^v$. A range add becomes a range multiply, with the lazy tag storing the multiplier.
      - **$\sum x$ does not work**: it updates in bulk, but $\{1, 4\}$ and $\{2, 3\}$ both sum to 5 and cannot be told apart.
   4. **Each segment-tree node stores the sum over odd positions and over even positions**: a query compares the two.
   5. **The modulus must exceed the values**: $B^x \bmod p$ only depends on $x$ modulo the order of $B$, which divides $p - 1$. Values reach about $2 \times 10^{14}$, so $p - 1$ must be larger: take $p = 2^{61} - 1$ with `__int128` multiplication. The base is 114514, whose order mod $2^{61} - 1$ is about $1.05 \times 10^{17}$.
   6. **Sample**: after the update the sequence is 2 2 3 2 2. $[1,2]$ has $\{2\}$ on both sides, YES; $[2,3]$ is $\{2\}$ against $\{3\}$, NO; $[3,4]$ also NO; $[4,5]$ YES.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = (1LL << 61) - 1, B = 114514;

   int mul(int a, int b) { return (__int128)a * b % M; }

   int qp(int b, int e) {
       int r = 1;
       for (b %= M; e; e >>= 1, b = mul(b, b))
           if (e & 1) r = mul(r, b);
       return r;
   }

   int n, q;
   vector<int> so, se, lz;

   void applyMul(int x, int k) {
       so[x] = mul(so[x], k);
       se[x] = mul(se[x], k);
       lz[x] = mul(lz[x], k);
   }

   void push(int x) {
       if (lz[x] == 1) return;
       applyMul(2 * x, lz[x]);
       applyMul(2 * x + 1, lz[x]);
       lz[x] = 1;
   }

   void pull(int x) {
       so[x] = (so[2 * x] + so[2 * x + 1]) % M;
       se[x] = (se[2 * x] + se[2 * x + 1]) % M;
   }

   void build(int x, int l, int r, const vector<int>& h) {
       lz[x] = 1;
       if (l == r) {
           if (l % 2) so[x] = h[l];
           else se[x] = h[l];
           return;
       }
       int m = (l + r) / 2;
       build(2 * x, l, m, h);
       build(2 * x + 1, m + 1, r, h);
       pull(x);
   }

   void update(int x, int l, int r, int ql, int qr, int k) {
       if (qr < l || r < ql) return;
       if (ql <= l && r <= qr) {
           applyMul(x, k);
           return;
       }
       push(x);
       int m = (l + r) / 2;
       update(2 * x, l, m, ql, qr, k);
       update(2 * x + 1, m + 1, r, ql, qr, k);
       pull(x);
   }

   pair<int, int> query(int x, int l, int r, int ql, int qr) {
       if (qr < l || r < ql) return {0, 0};
       if (ql <= l && r <= qr) return {so[x], se[x]};
       push(x);
       int m = (l + r) / 2;
       auto a = query(2 * x, l, m, ql, qr);
       auto b = query(2 * x + 1, m + 1, r, ql, qr);
       return {(a.first + b.first) % M, (a.second + b.second) % M};
   }

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       cin >> n >> q;
       vector<int> h(n + 1);
       for (int i = 1; i <= n; i++) {
           int a;
           cin >> a;
           h[i] = qp(B, a);
       }
       so.assign(4 * n, 0);
       se.assign(4 * n, 0);
       lz.assign(4 * n, 1);
       build(1, 1, n, h);
       while (q--) {
           int t, l, r;
           cin >> t >> l >> r;
           if (t == 0) {
               int v;
               cin >> v;
               update(1, 1, n, l, r, qp(B, v));
           } else {
               auto [o, e] = query(1, 1, n, l, r);
               if (o == e) cout << "YES\n";
               else cout << "NO\n";
           }
       }
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: building $O(n \log V)$, one extra fast power per update, $O((n + q)\log V + q \log n)$ in total, with $V$ the value bound.
   - **The modulus cannot be 998244353**: $p - 1$ is only around $10^9$, below the value bound. For example $a = [1, 998244353]$ queried on $[1, 2]$: $B^{998244353} \equiv B^1$, the two sides match, and the answer comes out wrongly as YES.
   - **Leaves need not store $a_i$**: a leaf stores $B^{a_i}$; adding $v$ multiplies by $B^v$ to give $B^{a_i + v}$, always $B$ to the current value.

## Practice

The note after each problem says which section it uses.

**Required**

1. [LC 2337 Move Pieces to Obtain a String](https://leetcode.com/problems/move-pieces-to-obtain-a-string/): 2.2 with `_` instead of `X`, almost the same problem.
2. [LC 773 Sliding Puzzle](https://leetcode.com/problems/sliding-puzzle/): 2.1, a $2 \times 3$ sliding puzzle of odd width; check inversion parity, then BFS.
3. [Luogu P1379 Eight Puzzle](https://www.luogu.com.cn/problem/P1379): 2.1, the minimum number of moves.
4. [Gym 105922L Good Matrix](https://codeforces.com/gym/105922/problem/L): 1.3, item 6, double counting plus four cases by parity.
5. [Gym 106567A Manhattan Cycle](https://codeforces.com/gym/106567/problem/A): 2.3.
6. [Gym 105922H Another Palindrome Problem](https://codeforces.com/gym/105922/problem/H): 2.4.

## Related Posts

- The transform value $\sum B^x$ of 2.4 and the string hash $\sum x_i B^{n-i}$ in [A6](/zh/algo/a6-strings-and-design/) (in Chinese) share one idea: write what you compare as a polynomial and evaluate it at a random point. For multisets the value goes in the exponent; for sequences the position does.
- The 0/1 flips of 1.3, item 4, written as equations, are equations mod 2, solved in section 5 of [L2 Gaussian Elimination](/algo/l2-gaussian-elimination/); two problems with XOR invariants are in [X1 How XOR Problems Are Set](/algo/x1-xor-patterns/) 2.4 and 2.5.
- The monotone quantities of 1.4 are called potentials in expectation problems, see [P1 Probability and Expectation](/algo/p1-probability-expectation/).
