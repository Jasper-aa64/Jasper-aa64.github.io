---
title: "G2: Modelling with Generating Functions"
date: 2026-12-01
slug: "g2-ogf-modeling"
categories: [Combinatorics]
tags: [math, combinatorics, generating-function, ogf]
description: "Generating functions count configurations built from parts whose sizes add up: each part's ways-per-size table is a polynomial, exponents record sizes and coefficients record counts, putting disjoint parts together is multiplication. Whether it applies is decided by six questions; it beats DP through four tools: NTT, fast power, closed forms, and ln then exp. Patterns: bounded choices as a closed form expanded over subsets (CF 451E), exactly k items as a k-th power (2024 Kunming I, banded convolution), coefficients replaced by max (2021 CCPC Girls E, max-plus convolution), tree generating functions pushed down from the parent (2025 EC Online II K), a bitwise recursion returning polynomials (2024 EC Online II K)."
weight: 23
math: true
toc: true
---
Knapsacks, integer equations, connected subsets of a tree, counting bipartite matchings: four kinds of problem on the surface, one method underneath. Write each part's "number of ways for each size" as a polynomial, and putting parts together is multiplication. This is the **generating function**; what problem it solves and what it computes is 1.1. This post is about modelling problems with it; computing the product is [G1](/algo/g1-convolution-ntt/), and labelled counting together with inverse, ln and exp is [G3](/algo/g3-egf-power-series/).

## 1. Understanding Generating Functions

> The essence of generating functions: write the table "how many ways for each size" as a polynomial, and putting disjoint parts together is multiplying polynomials.

This section answers four things in order: what problem generating functions solve (1.1), why putting parts together is multiplication (1.2, 1.3), whether a problem fits and how to model it (1.4), and where they beat a direct DP (1.5). 1.6 lists the closed forms used for simplifying.

### 1.1 What It Is For: Every Size's Count at Once

**Generating functions handle counting problems where a configuration is assembled from parts and the total size is the sum of the parts' sizes: write each part as a polynomial, multiply them all, and the coefficients of $x^0$ through $x^n$ in the product are the numbers of ways for total sizes 0 through $n$.**

1. **The problem being solved**
   - **A configuration is built from parts whose sizes add up**: a knapsack's total weight is the sum of the items' weights, an integer equation's total is the sum of its variables, a tree subset's vertex count is the sum over the subtrees it uses.
   - **Counting total size $n$ means enumerating how $n$ is shared among the parts**: with two parts it is $\sum_{i+j=n} a_i b_j$, where $a_i$ and $b_j$ count the ways for each part to have size $i$ and $j$. More parts mean more nested enumeration.
2. **Done directly: a DP that adds one part at a time**
   - **State**: number the parts $1, 2, \dots, m$; $dp[j][s]$ is the number of ways for the first $j$ parts to reach total size $s$, with $dp[0][0] = 1$.
   - **Transition**: when part $j$ is merged, enumerate its size $i$: $dp[j][s] = \sum_i dp[j-1][s-i] \cdot a^{(j)}_i$, where $a^{(j)}_i$ is the number of ways for part $j$ to have size $i$.
   - **Example**: item 1 can be taken at most once, $a^{(1)} = (1, 1)$. Item 2 at most twice, $a^{(2)} = (1, 1, 1)$. Then $dp[1] = (1, 1)$ and $dp[2][2] = dp[1][2] + dp[1][1] + dp[1][0] = 0 + 1 + 1 = 2$.
   - **Too large to run**: with $n$ up to $10^{18}$, the $s$ dimension of the array does not even fit; only closed forms help (1.5).
3. **As polynomials: one multiplication is one DP step**
   - **Write each part as a polynomial**: the part's table "how many ways for size 0, 1, 2, …" becomes $\sum_i a_i x^i$, with the size as exponent and the count as coefficient.
   - **Putting parts together is multiplying**: in the product of two polynomials, the coefficient of $x^s$ is exactly $\sum_i dp[s-i] \cdot a_i$, the DP transition above (1.3 explains why). The whole problem becomes "multiply the parts' polynomials, then read coefficients".
   - **The product holds the answer for every size**: the coefficients of $x^0, x^1, \dots, x^n$ are the counts for total sizes 0 through $n$. The coefficient of $x^0$ is usually 1, the empty choice. If the problem asks about one $n$ only, read just the $x^n$ term.
   - **Example**: the two items above are $1 + x$ and $1 + x + x^2$, and the product is $1 + 2x + 2x^2 + x^3$. The coefficient 2 of $x^2$ is the DP's $dp[2][2]$, and the other terms count taking 0, 1 and 3 items.
4. **What you gain and what you do not**
   - **No transition to design**: a DP needs its own states and transitions. Written as polynomials, the state is always the size and the transition is always multiplication, so only two things need thought: which parts the configuration splits into, and what each part's factor is.
   - **Rewriting alone is not faster**: multiplying the polynomials by definition computes exactly the DP above. Speed needs tools specific to polynomials, see 1.5.
   - **Not every DP can be written this way**: only counting DPs where a merged part's number of ways depends only on its own size. How to tell is 1.4.

### 1.2 An Array Is a Polynomial

**A sequence $a_0, a_1, \dots$ is written $A(x) = \sum_n a_n x^n$; $x$ is only a placeholder and is never evaluated; $[x^n] A(x)$ denotes the coefficient of $x^n$.**

1. **Operations on arrays are operations on polynomials**
   - **Scale**: $c \cdot A(x)$ multiplies every term by $c$.
   - **Shift right by one**: $x \cdot A(x)$ adds 1 to every size (for instance "include this vertex" in a tree adds one vertex).
   - **Prefix sums**: $\dfrac{A(x)}{1 - x}$, because $\dfrac{1}{1-x} = 1 + x + x^2 + \cdots$ and multiplying by it adds $a_0..a_n$ into term $n$.
   - **Pick one from each of two parts, sizes add**: $A(x) B(x)$.
2. **Convergence never matters**: these are formal power series, used purely as algebraic objects. $\dfrac{1}{1-x}$ is just shorthand for $1 + x + x^2 + \cdots$ and needs no $|x| < 1$.

### 1.3 Disjoint Union Is Multiplication

**When a configuration splits into independent parts and the total size is the sum of the parts' sizes, the total polynomial is the product of the parts' polynomials.**

1. **Why multiplication**
   - **Expanding a product picks one term from each bracket**: expanding $\prod_i F_i(x)$ picks $x^{u_i}$ from bracket $i$, adds the exponents to $\sum u_i$ and multiplies the coefficients. That is exactly "one way for part $i$ to have size $u_i$, together size $\sum u_i$".
   - **Multiplying coefficients is the product rule, adding exponents is adding sizes**: one multiplication does both.
2. **Why return the whole array**
   - **Problems often ask for every size**: for example "for each $x = 1..n$ print the number of matchings of size $x$". If a subproblem returned only one size, you would redo everything per size.
   - **Return a polynomial and one recursion gives every size**: combining two parts is one convolution, and all sizes are computed together. Sections 2.4 and 2.5 both work like this.

### 1.4 The Checklist: Six Questions in Order

**Facing a problem, ask six questions in order: the first four decide whether polynomials apply and which kind, the last two decide how to write the factors and how to compute the coefficients. When a question fails, switch methods in the direction that question gives.**

1. **What is being asked**
   - **The number of ways**: coefficients record counts; go on.
   - **Whether something can be reached**: coefficients record only 0/1, and multiplication works as before (2.2).
   - **A maximum or minimum value**: "multiply, add" becomes "add, take max". It is still a merge, but of the polynomial tools only fast power is left (1.5, 2.3).
2. **Is there a size that adds up**
   - **Yes**: total weight, number of items, vertices, edges, a remainder, where the total is the sum over the parts. It is the exponent.
   - **Two sizes must be tracked at once**: use two variables, one term written $x^{w} y^{v}$.
   - **No**: interval DP merges by both endpoints, LIS keeps the last value, bitmask DP keeps a set. There is no corresponding polynomial; go back to DP.
3. **Does a configuration split into independent parts**
   - **What independent means**: when a part is merged, its number of ways depends only on its own size, not on the parts already assembled. Then the DP transition is $dp'[s] = \sum_i dp[s-i] \cdot a_i$, which is multiplication by that part's polynomial.
   - **Yes**: the total is the product of the parts.
   - **Parts constrain each other**: for example, two adjacent ones cannot both be chosen. First look for another split that keeps the constraint inside one part. If none exists, add a state dimension and go back to DP, or write a transfer matrix whose entries are polynomials.
     - **Example**: binary strings of length $n$ with no two adjacent 1s. Splitting by position, adjacent positions constrain each other. Cut into segments instead: the string is a run of segments "0" or "10", possibly followed by one final "1"; segments do not affect each other, and the answer is $[x^n]\dfrac{1 + x}{1 - x - x^2}$.
4. **Are the objects labelled**
   - **No** (identical items of a kind, numbers, indistinguishable balls): ordinary generating functions, this post.
   - **Yes** (permutations, numbered vertices, numbered people in a row): merging two parts also splits the labels between them, so the coefficients gain $\binom{s}{i}$, which ordinary multiplication cannot express. Divide factors by $n!$ and use exponential generating functions, see [G3](/algo/g3-egf-power-series/).
5. **What is each part's factor**: list every legal choice for the part by size, $\sum_{\text{choices}} x^{\text{size}}$, with constraints (at most $c$, an even number, at least one) written into the factor. Common shapes to apply directly:
   - **Choosing items to reach a total (all knapsacks)**: one factor per item kind, so a 0/1 knapsack has one factor per item. At most 1 is $1 + x^w$, at most $c$ is $\dfrac{1 - x^{(c+1)w}}{1 - x^w}$, unlimited is $\dfrac{1}{1 - x^w}$.
   - **Integer equations, balls into boxes**: $x_1 + \cdots + x_k = n$, one factor per variable, with bounds and parity written into the factor (1.6 block 2, 2.1).
   - **Integer partitions, making change**: each denomination $d$ in unlimited supply; the product is $\prod_d \dfrac{1}{1 - x^d}$.
   - **Cutting a sequence into segments**: if one segment has generating function $S(x)$ (constant term 0), exactly $k$ segments is $S(x)^k$ and any number of segments is $\dfrac{1}{1 - S(x)}$.
     - **Example**: tiling length $n$ with bricks of length 1 and 2, $S = x + x^2$, and the answer is $[x^n]\dfrac{1}{1 - x - x^2}$, the Fibonacci numbers.
   - **Connected subsets of a tree by vertex count**: $f_u = x \prod_v (1 + f_v)$; subtree $v$ is either unused or gives a connected set containing $v$ (2.4).
   - **Constant-coefficient linear recurrences**: $f_n = \sum_i c_i f_{n-i}$ has coefficients depending only on $i$, and the whole sequence is a rational function (1.6 block 3).
6. **How to compute the coefficients**: depending on how large $n$ is and what the factors look like, pick one of the methods in 1.5.

### 1.5 Complexity: When It Beats DP

**Writing a DP as multiplication does not change its complexity by itself; speed comes from four tools specific to polynomials, each saving something different, chosen by how large $n$ is and what the factors look like.**

1. **Multiplying by definition: the same as DP**
   - **Truncate when only the first $n$ terms matter**: after each product drop the terms beyond $x^n$, so no polynomial is longer than $n+1$.
   - **A general part costs $O(n^2)$**: $n+1$ values of $s$, each enumerating up to $n+1$ values of $i$; $m$ parts cost $O(mn^2)$.
   - **A part with only a few non-zero terms costs $O(n)$**: one item has only $a_0$ and $a_w$. Multiplying by $\dfrac{1}{1 - x^w}$ is a single increasing pass of `dp[s] += dp[s - w]`.
   - **Tree structure, truncated to subtree sizes**: $O(n^2)$ in total (2.4), and the same when written as polynomials.
   - **Use this when $n$ is small and only one value is needed**: the polynomials just make the transition clear.
   - **Done wrong, it is slower than DP**: polynomials are not slow in themselves; the slowness comes from not multiplying the way the DP would.
     - **No truncation**: the product's degree grows to the sum of the parts' degrees, for a knapsack $\sum w_i$, far beyond $n$.
     - **Treating a sparse factor as dense**: expanding $\dfrac{1}{1 - x^w}$ into a length-$n$ array and convolving by brute force is $O(n^2)$, while one pass of `dp[s] += dp[s - w]` is $O(n)$.
     - **NTT on small inputs**: NTT has a large constant, and for lengths of tens to hundreds brute-force multiplication is faster.
2. **Four tools, each saving something different**
   - **NTT: one merge gets faster**: one product drops from $O(n^2)$ to $O(n \log n)$ ([G1](/algo/g1-convolution-ntt/)).
     - **Many factors by divide and conquer**: let the total degree be $D$ (the sum of the factors' degrees, each capped at $n$). Each level's lengths add up to at most $D$, and there are $\log m$ levels, so $O(D \log n \log m)$; with $D = O(n)$ this is $O(n \log^2 n)$.
     - **Slower on very sparse factors**: NTT does not know that $1 + x^w$ is all zeros in the middle and still pays for length $w$.
   - **Fast power: fewer merges**: multiplying by the same factor $k$ times becomes about $2 \log k$ products (2.2). It only needs the merge to be associative, so max-plus (2.3) and matrix fast power use it too; it is not specific to generating functions.
   - **Closed forms: no term-by-term computation**: when each part has a closed form, the product often cancels down to a formula for $[x^n]$, which is $O(1)$ even for $n$ up to $10^{18}$ (1.6, 2.1).
   - **ln then exp: a product of many factors becomes a sum**: ln turns $\prod_i F_i$ into $\sum_i \ln F_i$, each $\ln F_i$ often has only a few non-zero terms, and after adding them up, exp brings the product back. The $k$-th power of one factor can also be $\exp(k \ln F)$ ([G3](/algo/g3-egf-power-series/)).
3. **Example: knapsack counting with $m$ item kinds and capacity $n$, the number of ways for every capacity**
   - **How many parts**: one part per item kind. A 0/1 knapsack has one part per item, with factor $1 + x^{w_i}$. An unbounded knapsack has one part per kind, with factor $\dfrac{1}{1 - x^{w_i}}$.
   - **DP, or multiplying one by one: $O(mn)$**: each factor has only a few non-zero terms, so one part costs $O(n)$.
   - **Divide-and-conquer NTT: $O(D \log n \log m)$**: faster when the weights add up to about $n$ (many light items), giving $O(n \log^2 n)$. With arbitrary weights $D$ can reach $mn$, slower than the DP.
   - **ln then exp: $O(m + n \log n)$**: $\ln(1 + x^w) = \sum_{j \ge 1} \dfrac{(-1)^{j+1}}{j} x^{jw}$ and $\ln \dfrac{1}{1 - x^w} = \sum_{j \ge 1} \dfrac{1}{j} x^{jw}$. Items of equal weight are merged, weight $w$ contributes only $n / w$ terms, the total is a harmonic series $O(n \log n)$, and one exp finishes ([G3](/algo/g3-egf-power-series/) 2.5).
   - **Bounded knapsacks work the same way**: $\ln \dfrac{1 - x^{(c+1)w}}{1 - x^w} = \ln(1 - x^{(c+1)w}) - \ln(1 - x^w)$, both expanded as above.
   - **What ln then exp requires**
     - **Counting only, modulo a prime**: the expansion divides by $j$ ($j \le n$), so the modulus must be a prime larger than $n$ for the inverses to exist.
     - **Preferably an NTT-friendly modulus**: otherwise three-modulus NTT or coefficient splitting is needed, multiplying the constant several times ([G3](/algo/g3-egf-power-series/) 2.5 does this).
     - **exp has a large constant**: Newton-iteration exp costs roughly a dozen or more multiplications, and the divide-and-conquer version is $O(n \log^2 n)$.
   - **Which to use**: write the DP when $mn$ is within about $10^8$; it is shorter and faster. When $m$ and $n$ are both $10^5$, the DP is $10^{10}$, and only ln then exp works.
4. **For a maximum or minimum only fast power is left**: "add, take max" has no NTT and no closed form, and one merge stays $O(n^2)$, the same as one DP step. The merge is associative, so fast power carries over and saves the number of merges (2.3).
5. **Generating functions are not more general than DP**: they rewrite only counting DPs that split into independent parts (1.4), and fast power comes from associativity, which the DP already has. What they add is NTT, closed forms, and ln then exp, so they are faster on counting problems while covering fewer DPs.

### 1.6 Common Closed Forms

**Write a finite series as "the infinite series minus its tail" and an infinite one as a geometric series; after multiplying, numerators and denominators often cancel.**

1. **Table of closed forms**
   - **Geometric**: $\sum_{i \ge 0} x^{ki} = \dfrac{1}{1 - x^k}$, $\sum_{i \ge 0} p^i x^i = \dfrac{1}{1 - px}$, $\sum_{i \ge 1} x^i = \dfrac{x}{1 - x}$.
   - **Finite**: $\sum_{i=0}^{c} x^{ki} = \dfrac{1 - x^{k(c+1)}}{1 - x^k}$.
   - **Binomial**: $\sum_{i} \binom{n}{i} p^i x^i = (1 + px)^n$.
   - **Stars and bars**: $\dfrac{1}{(1 - x)^k} = \sum_{n \ge 0} \binom{n + k - 1}{k - 1} x^n$, whose coefficient is the number of non-negative solutions of $x_1 + \cdots + x_k = n$. It follows from the generalised binomial theorem $(1 - x)^{-k} = \sum_j \binom{-k}{j}(-x)^j$.
2. **Example: 8 kinds of items, each with a constraint, take exactly $N$ ($N \le 10^{18}$)**
   - **List the factors**:
     - **Two kinds at most 1**: each $1 + x = \dfrac{1 - x^2}{1 - x}$.
     - **One kind at most 2**: $1 + x + x^2 = \dfrac{1 - x^3}{1 - x}$.
     - **One kind at most 3**: $\dfrac{1 - x^4}{1 - x}$.
     - **One kind an even number**: $\dfrac{1}{1 - x^2}$.
     - **One kind an odd number**: $\dfrac{x}{1 - x^2}$.
     - **One kind a multiple of 4**: $\dfrac{1}{1 - x^4}$.
     - **One kind a multiple of 3**: $\dfrac{1}{1 - x^3}$.
   - **Multiply**: the numerator $(1 - x^2)^2 (1 - x^3)(1 - x^4)$ cancels completely against the denominator, leaving

     $$G(x) = \frac{x}{(1 - x)^4}, \qquad [x^N] G(x) = \binom{N - 1 + 3}{3} = \binom{N + 2}{3}.$$

   - **Conclusion**: eight constraints collapse into one binomial coefficient, $O(1)$ even for $N = 10^{18}$. **If there is a closed form, simplify first before convolving.**
3. **Recurrences also give closed forms**
   - **A linear recurrence of order $k$**: if $a_n = \sum_{i=1}^{k} c_i a_{n-i}$ for $n \ge k$, then $A(x) = \dfrac{B(x)}{1 - c_1 x - \cdots - c_k x^k}$, where $B$ has degree below $k$ and is fixed by the first $k$ terms.
   - **Example**: Fibonacci, $F(x) = \dfrac{x}{1 - x - x^2}$. Conversely, a generating function with such a denominator has coefficients satisfying that recurrence; [G3](/algo/g3-egf-power-series/) 2.6 uses this.

## 2. Patterns

### 2.1 Bounded Choices: CF 451E

**The pattern is "at most $f_i$ of kind $i$, choose $s$ in total", with $s$ huge and few kinds: write each factor as $\dfrac{1 - x^{f_i+1}}{1 - x}$; the numerator expands into only $2^n$ terms and the denominator is stars and bars.**

[CF 451E Devu and Flowers](https://codeforces.com/problemset/problem/451/E)

1. **Statement**: $n$ kinds of flowers, $f_i$ of kind $i$ (flowers of one kind are identical); count the ways to choose $s$ flowers mod $10^9 + 7$ ($1 \le n \le 20$, $0 \le f_i \le 10^{12}$, $0 \le s \le 10^{14}$).
2. **Idea**
   1. **Factor**: kind $i$ is $1 + x + \cdots + x^{f_i} = \dfrac{1 - x^{f_i+1}}{1 - x}$.
   2. **Separate numerator and denominator**:

      $$F(x) = \underbrace{\prod_{i=1}^{n} \bigl(1 - x^{f_i+1}\bigr)}_{A(x)} \cdot \frac{1}{(1 - x)^n}.$$

   3. **Expand $A(x)$ over subsets**: each bracket contributes 1 or $-x^{f_i+1}$, so $A(x) = \sum_{T} (-1)^{|T|} x^{\sum_{i \in T} (f_i + 1)}$, at most $2^n$ terms.
   4. **Read the coefficient**: $[x^s] F = \sum_T (-1)^{|T|} \binom{s - \sum_{i \in T}(f_i+1) + n - 1}{n - 1}$, with the binomial 0 when the top is too small. This is exactly inclusion–exclusion, "ignore the bounds, then subtract those exceeding them", derived by the generating function.
      - **Symbolic form (none holds)**: $N\big((1-A_1)(1-A_2)\cdots(1-A_n)\big) = \sum_{i=0}^{n} (-1)^i \sum_{1 \le j_1 < \cdots < j_i \le n} N(A_{j_1} A_{j_2} \cdots A_{j_i})$, with $A_i$ meaning the $i$-th exceeds its bound.
   5. **A binomial with a huge top**: $\binom{X}{r} = \dfrac{X (X - 1) \cdots (X - r + 1)}{r!}$ with $r = n - 1 \le 19$: multiply $r$ terms and the inverse of $r!$.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 1e9 + 7;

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
       int n, s;
       cin >> n >> s;
       vector<int> f(n);
       for (int &x : f) cin >> x;
       int r = n - 1, ifr = 1;
       for (int i = 1; i <= r; i++) ifr = ifr * i % M;
       ifr = qp(ifr);
       int ans = 0;
       for (int mask = 0; mask < (1 << n); mask++) {
           int X = s + n - 1, sg = 1;
           for (int i = 0; i < n; i++)
               if (mask >> i & 1) {
                   X -= f[i] + 1;
                   sg = -sg;
               }
           if (X < r) continue;
           int c = ifr;
           for (int j = 0; j < r; j++) c = c * ((X - j) % M) % M;
           if (sg == 1) ans = (ans + c) % M;
           else ans = (ans - c + M) % M;
       }
       cout << ans << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(2^n \cdot n)$.
   - **The binomial is 0 when $X < r$**: including negative $X$; just skip.
   - **When $r = 0$**: $n = 1$, the binomial is always 1, the loop does not run and `c = ifr = 1`.
   - **A similar problem, [Luogu P6078 Sweets](https://www.luogu.com.cn/problem/P6078)**: sum the counts for $a$ to $b$ items; for each subset turn $\sum_{t=a}^{b} \binom{t - j + n - 1}{n - 1}$ into a difference of two binomials with $\sum_{t \le N} \binom{t}{r} = \binom{N+1}{r+1}$.

### 2.2 Exactly $k$ Items: 2024 Kunming I

**The pattern is "unlimited items of each kind, exactly $k$ items, can the total weight be $m$": the polynomial for one item is $f(x)$, so $k$ items is $f(x)^k$; when exponents get too large, shift them and keep only the middle window.**

[Gym 105588 I Items](https://codeforces.com/gym/105588/problem/I) (2024 ICPC Kunming)

1. **Statement**: $n$ kinds of items, unlimited supply, weights $w_i \in [0, n]$. Can exactly $n$ items have total weight exactly $m$? ($n \le 10^5$, $0 \le m \le n^2$; multiple tests, $\sum n \le 10^5$.)
2. **Idea**
   1. **Model**: $b_i = [\text{some item has weight } i]$, $f(x) = \sum_i b_i x^i$; the answer is whether $[x^m] f(x)^n$ is non-zero.
   2. **The problem is the degree**: $f^n$ has degree up to $n^2 = 10^{10}$, too large to store.
   3. **Shift so the target lands in the middle**: let $B = \lfloor m / n \rfloor$, subtract $B$ from every weight and $nB$ from $m$. Since exactly $n$ items are chosen, the total drops by exactly $nB$ and the question is unchanged. Weights now lie in $[-B, n - B]$ and the target in $[0, n)$.
   4. **Keep only $[-n, n]$**: the official solution keeps, after each product in the fast power, only the terms with exponent in $[-n, n]$ (a banded convolution), so the array always has length $2n + 1$. The reason: every weight is in $[-n, n]$ and the target in $[0, n)$, so any selection reaching the target can be ordered so that its partial sums never leave this range, and the dropped terms do not affect the answer.
   5. **Binarise the coefficients**: only non-zero matters, so set non-zero values to 1 after each product. Every coefficient then stays at most $2n + 1$ and can never be mistaken for 0 mod 998244353.

   ```cpp
   vector<int> band_mul(const vector<int> &A, const vector<int> &B, int n) {
       vector<int> C = multiply(A, B), out(2 * n + 1);
       for (int i = 0; i <= 2 * n; i++)
           if (C[i + n]) out[i] = 1;
       return out;
   }

   signed main() {
       int T;
       cin >> T;
       while (T--) {
           int n, m;
           cin >> n >> m;
           vector<int> vis(n + 1);
           for (int i = 0; i < n; i++) {
               int w;
               cin >> w;
               vis[w] = 1;
           }
           int B = m / n;
           m -= n * B;
           vector<int> base(2 * n + 1), res(2 * n + 1);
           for (int i = 0; i <= n; i++)
               if (vis[i]) base[i - B + n] = 1;
           res[n] = 1;
           int k = n;
           while (k) {
               if (k & 1) res = band_mul(res, base, n);
               k >>= 1;
               if (k) base = band_mul(base, base, n);
           }
           if (res[m + n]) cout << "Yes\n";
           else cout << "No\n";
       }
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(n \log^2 n)$, $\log n$ products in the fast power, each an NTT of length $4n$.
   - **Index $i$ means exponent $i - n$**: multiplying two arrays of length $2n + 1$, entry $c$ means exponent $c - 2n$, so exponent $e$ is at `C[e + 2n]` and goes to `out[e + n]`, i.e. `out[i] = C[i + n]`.
   - **Without binarising**: a coefficient could become 0 mod the prime (very unlikely), and with FFT the values would overflow.
   - **Another way to compute $f^k$**: with a non-zero constant term, $\exp(k \ln f)$, see [G3](/algo/g3-egf-power-series/); here exponents are negative and only reachability matters, so fast power is more direct.

### 2.3 Coefficients Replaced by max: 2021 CCPC Girls E

**The pattern is "buy exactly $k$ items, group by total price mod $n$, find the maximum value in each group": the "multiply, add" of convolution becomes "add, max"; associativity survives, so fast power still works.**

[Gym 103389 E The Forgotten Plan](https://codeforces.com/gym/103389/problem/E) (2021 CCPC Girls' Contest)

1. **Statement**: $n$ kinds of goods ($n \le 1000$), kind $i$ costs $i$ and has value $v_i$ ($1 \le |v_i| \le 10^9$), unlimited supply. Buy exactly $k$ items ($1 \le k \le 10^9$); $f_r$ is the maximum total value among purchases whose total price is $r$ mod $n$. Given $v$ and $f_0..f_{n-1}$, output any valid $k$, or $-1$.
2. **Idea**
   1. **Max-plus convolution**: buying one item picks remainder $j$ with value $a_j$ ($a_0 = v_n$, $a_j = v_j$). Combining two groups: $(x \star y)_r = \max_{i + j \equiv r} (x_i + y_j)$. Buying $k$ items is $f = a^{\star k}$.
   2. **Guess $k$ first**: let $M = \max v_i$. Every item is worth at most $M$, and buying $k$ copies of the best kind reaches $kM$, so $\max_r f_r = kM$. Then $k = \max f / M$ must be an integer in $[1, 10^9]$.
   3. **Verify**: compute $a^{\star k}$ and compare with $f$ entry by entry.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   int n;

   vector<int> mp(const vector<int> &a, const vector<int> &b) {
       vector<int> r(n, LLONG_MIN);
       for (int i = 0; i < n; i++)
           for (int j = 0; j < n; j++) r[(i + j) % n] = max(r[(i + j) % n], a[i] + b[j]);
       return r;
   }

   signed main() {
       cin >> n;
       vector<int> v(n), f(n);
       for (int &x : v) cin >> x;
       for (int &x : f) cin >> x;
       int mv = *max_element(v.begin(), v.end()), mf = *max_element(f.begin(), f.end());
       if (mf % mv != 0 || mf / mv < 1 || mf / mv > 1000000000) {
           cout << -1 << '\n';
           return 0;
       }
       int k = mf / mv;
       vector<int> a(n);
       a[0] = v[n - 1];
       for (int i = 1; i < n; i++) a[i] = v[i - 1];
       vector<int> res;
       int e = k;
       while (e) {
           if (e & 1) {
               if (res.empty()) res = a;
               else res = mp(res, a);
           }
           e >>= 1;
           if (e) a = mp(a, a);
       }
       if (res == f) cout << k << '\n';
       else cout << -1 << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(n^2 \log k)$, about $10^6 \times 60$.
     - **Compared with direct DP**: the DP buys one item per step, enumerating $n$ item kinds for each of $n$ residues, so one step is $O(n^2)$ and $k$ items cost $O(k n^2)$, impossible for $k = 10^9$.
     - **The saving is in the number of merges, not in one merge**: one max-plus convolution is also $O(n^2)$, the same as one DP step. Associativity lets fast power turn $k$ merges into about $2 \log k$, and that is where $\log k$ comes from.
   - **Max-plus cannot use NTT**: NTT relies on multiplication distributing over addition and on inverses; max has no inverse, so the convolution is brute-force $O(n^2)$.
     - **No faster method for general sequences**: no $O(n^{2-\varepsilon})$ algorithm is known for the max-plus convolution of arbitrary sequences, and it is widely believed impossible.
     - **Both sequences concave**: both difference sequences are non-increasing; merging them like merge sort gives the difference sequence of the result, $O(n)$ (Minkowski sum).
     - **Only one sequence concave**: the best split point is monotone in $r$, so divide and conquer on monotone decisions gives $O(n \log n)$.
     - **Not usable here**: this problem is a cyclic convolution mod $n$, and $v$ is arbitrary, so there is no concavity.
   - **Every remainder has a product**: prices $1..n$ cover all remainders, so $a$ has no $-\infty$ entry and sums do not overflow (the minimum is about twice $-10^{18}$).
   - **Remainder of negatives**: in C++ `mf % mv` is still 0 exactly when it divides, so the divisibility test works for negative values.

### 2.4 Tree Generating Functions: 2025 EC Online II K

**The pattern is "count connected vertex sets of size $k$ in a tree": every vertex returns a polynomial, children are disjoint so combining is multiplication; for "the side outside the subtree", push a polynomial down from the parent.**

1. **Merging upwards: tree knapsack is polynomial multiplication**
   - **$f_u(z)$ counts connected sets inside the subtree that contain $u$**: $[z^k] f_u$ is the number of connected sets in $u$'s subtree that contain $u$ and have exactly $k$ vertices.
   - **Each child is used or not, independently**: $u$ itself is always taken (multiply by $z$). Each child $v$ is either dropped entirely (contributes 1) or attached through a connected set containing $v$ (contributes $f_v$). Different children's subtrees are disjoint, so the factors multiply:

     $$f_u(z) = z \prod_{v \in \text{son}(u)} \bigl(1 + f_v(z)\bigr).$$

   - **Example**: $u$ has two leaf children. A leaf has $f = z$, so $f_u = z(1 + z)^2 = z + 2z^2 + z^3$. Read off: one set of 1 vertex (just $u$), two sets of 2 vertices ($u$ plus one leaf), one set of 3 vertices (everything).
   - **Complexity $O(n^2)$**: truncate every product to the subtree size; any two vertices "meet" only once, at their LCA, so the total is $O(n^2)$. This is the usual tree-knapsack bound, and it holds unchanged when written as polynomial multiplication.
2. **Pushing down: the polynomial from the parent's side**
   - **$g_u(z)$ counts connected sets on the parent's side**: cut the edge $(p, u)$ ($p$ is $u$'s parent); $[z^k] g_u$ is the number of connected sets on $p$'s side that contain $p$ and have exactly $k$ vertices.
   - **Each neighbour of $p$ other than $u$ is used or not, independently**: $p$ is taken (multiply by $z$). Upwards, either nothing or a set on $p$'s own parent side (contributes $1 + g_p$). Each other child $c$ of $p$ is used or not (contributes $1 + f_c$):

     $$g_u(z) = z\,\bigl(1 + g_p(z)\bigr) \prod_{c \in \text{son}(p),\, c \ne u} \bigl(1 + f_c(z)\bigr).$$

   - **The siblings' product comes from prefix and suffix products**: the product without $u$ = the product of the siblings before $u$ × the product of those after $u$, with no remultiplication per child.
   - **Truncate to the size of $u$'s subtree**: $g_u$ is only ever paired with $f_u$, so higher terms are useless; each product then costs about $\text{size}(u) \cdot (\text{size}(p) - \text{size}(u))$, and the total stays $O(n^2)$.
3. **This is rerooting DP**: ordinary rerooting pushes a number down; here it pushes a polynomial, with the same structure (prefix and suffix products, plus one on the parent's side).

[Gym 106072 K The Only Heart](https://codeforces.com/gym/106072/problem/K) (2025 ICPC Asia EC Online Contest II), time limit 3 s

<style>.chroma .line.hl{background:rgba(56,139,253,.15)}</style>

1. **Statement**

   Given a tree with $n$ vertices, delete some vertices so that the rest stays connected (still a tree). A centroid of a tree is a vertex whose removal minimises the largest remaining component; there can be two. Count the non-empty connected vertex sets whose tree has exactly one centroid, mod 998244353.

   - **Input**: the first line has $T$ ($1 \le T \le 10^3$). Each test starts with $n$ ($1 \le n \le 3000$), followed by $n - 1$ edges. The sum of $n$ is at most $1.5 \times 10^4$.
   - **Output**: one line per test, the answer mod 998244353.

   **Input**

   ```text {hl_lines=["2-6","13-18"]}
   3
   5
   1 2
   1 3
   3 4
   3 5
   6
   1 2
   1 3
   1 4
   2 5
   2 6
   6
   1 2
   2 3
   2 4
   3 5
   4 6
   ```

   **Output**

   ```text {hl_lines=[1,3]}
   11
   18
   16
   ```

   From the statement's note: in the first test every 1-vertex set has one centroid and every 2-vertex set has two. The other sets with one centroid are $\{1,2,3\}$, $\{1,3,4\}$, $\{1,3,5\}$, $\{3,4,5\}$, $\{1,3,4,5\}$, $\{1,2,3,4,5\}$, for $5 + 6 = 11$ in total.
2. **Idea**

   > The core: two centroids is the same as an edge splitting the set in half; cut that edge and the halves are independent, one counted by $f_u$ and one by $g_u$, so pairing equal sizes counts the sets this edge splits.

   1. **Two centroids iff some edge splits the set in half**: let the set have $s$ vertices. Removing a centroid leaves components of at most $s/2$ vertices.
      - **A splitting edge gives two centroids**: the edge $(p, u)$ has $s/2$ vertices on each side. Removing $p$, the largest component is $u$'s side, exactly $s/2$. Same for $u$. Removing any other vertex $w$ (say on $p$'s side) leaves $u$'s side still joined to $p$, at least $s/2 + 1$ vertices. So the centroids are exactly $p$ and $u$.
      - **Two centroids give a splitting edge**: take centroids $c_1, c_2$. The component $A$ containing $c_2$ after removing $c_1$, and the component $B$ containing $c_1$ after removing $c_2$, both have at most $s/2$ vertices. $A \cup B$ is everything, so $|A| + |B| \ge s$, which forces both to be $s/2$ and disjoint. Hence $c_1, c_2$ are adjacent and $A$, $B$ are the two sides of that edge.
      - **Example**: in sample 1, $\{1, 2, 3, 4\}$ is split by the edge $(1, 3)$ into $\{1, 2\}$ and $\{3, 4\}$, and its centroids are 1 and 3. $\{1, 3, 4, 5\}$ is a star centred at 3 with no splitting edge, so its only centroid is 3.
      - **Parity only goes one way**: with a splitting edge each side has $s/2$ vertices, so $s$ is even, and a set with an odd number of vertices always has a unique centroid. The converse fails: an even set can also have a single centroid, as $\{1, 3, 4, 5\}$ above has 4 vertices and one centroid. So counting by parity alone is not enough; even-sized sets still need the splitting-edge check.
   2. **Answer = all connected sets − sets split by some edge**: a set has at most one splitting edge (the one between its two centroids), so counting, for each edge, the sets it splits never subtracts a set twice.
   3. **All connected sets = the sum of the coefficients of every $f_u$**: root the tree at 1 and file each set under its vertex $u$ closest to the root. The set contains $u$ and lies inside $u$'s subtree, so $f_u$ counts it exactly once.
   4. **Sets split by the edge $(p, u)$ $= \sum_k [z^k] f_u \cdot [z^k] g_u$**: cutting the edge splits the set into two halves.
      - **$u$'s half**: a connected set inside $u$'s subtree containing $u$, counted by $f_u$.
      - **$p$'s half**: a connected set outside the subtree containing $p$, counted by $g_u$.
      - **The halves are independent**: they touch only through the edge $(p, u)$, so each is chosen freely. The number with $k$ vertices on both sides is $[z^k] f_u \cdot [z^k] g_u$; sum over $k$.

      <figure style="margin:1em 0"><svg viewBox="0 0 300 215" width="300" style="max-width:100%;height:auto;color:inherit" font-size="14" xmlns="http://www.w3.org/2000/svg"><g stroke="currentColor" stroke-opacity=".5" stroke-width="2"><line x1="150" y1="40" x2="80" y2="110"/><line x1="220" y1="110" x2="180" y2="180"/><line x1="220" y1="110" x2="260" y2="180"/></g><line x1="150" y1="40" x2="220" y2="110" stroke="rgb(230,120,40)" stroke-width="4"/><g fill="rgb(56,139,253)"><circle cx="150" cy="40" r="15"/><circle cx="80" cy="110" r="15"/><circle cx="220" cy="110" r="15"/><circle cx="180" cy="180" r="15"/></g><circle cx="260" cy="180" r="15" fill="none" stroke="currentColor" stroke-width="2"/><g fill="#fff" text-anchor="middle"><text x="150" y="45">1</text><text x="80" y="115">2</text><text x="220" y="115">3</text><text x="180" y="185">4</text></g><g fill="currentColor" text-anchor="middle"><text x="260" y="185">5</text><text x="62" y="45">p side {1, 2}</text><text x="105" y="190">u side {3, 4}</text></g></svg><figcaption>The tree of sample 1, rooted at 1. Blue vertices form the set {1, 2, 3, 4}; the orange edge (1, 3) splits it in half: the u side {3, 4} is counted by f₃, the p side {1, 2} by g₃.</figcaption></figure>

   5. **Check on sample 1**: root at 1; vertex 3 has children 4 and 5.
      - **The upward $f$**: $f_2 = f_4 = f_5 = z$. $f_3 = z(1 + z)^2 = z + 2z^2 + z^3$. $f_1 = z(1 + f_2)(1 + f_3) = z + 2z^2 + 3z^3 + 3z^4 + z^5$.
      - **All connected sets**: the coefficient sums give $1 + 1 + 1 + 4 + 10 = 17$.
      - **The downward $g$**: $g_3 = z(1 + f_2) = z + z^2$. $g_2 = z(1 + f_3) = z + z^2 + 2z^3 + z^4$. $g_4 = z(1 + g_3)(1 + f_5)$, of which only the $z^1$ coefficient 1 is used. Same for $g_5$.
      - **Sets split by each edge**: the edge $(1, 3)$ gives $1 \cdot 1 + 2 \cdot 1 = 3$ ($k = 1$ is $\{1, 3\}$; $k = 2$ is $\{1, 2, 3, 4\}$ and $\{1, 2, 3, 5\}$). The other three edges only have $k = 1$, one set each. 6 in total.
      - **Answer**: $17 - 6 = 11$.

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;

   using ll = long long;
   const ll M = 998244353;

   // brute-force ordinary convolution; the result is not truncated
   vector<ll> operator*(const vector<ll>& a, const vector<ll>& b) {
       vector<ll> c(a.size() + b.size() - 1);
       for (int i = 0; i < (int)a.size(); i++) {
           for (int j = 0; j < (int)b.size(); j++) {
               c[i + j] += (ll)a[i] * b[j]%M; c[i + j] %= M; 
           }
       }
       // optional: drop trailing zeros
       while ((int)c.size() > 1 && c.back() == 0) c.pop_back();
       return c;
   }

   int main() {
       ios::sync_with_stdio(false); 
       cin.tie(nullptr); 

       int T; cin >> T;
       while (T--) {
           int n;
           cin >> n;
           vector<vector<int>> adj(n);
           for (int i = 1; i < n; i++) {
               int x, y; cin >> x >> y;
               --x; --y;
               adj[x].push_back(y); adj[y].push_back(x);
           }

           vector<vector<ll>> f(n);
           vector<int> fa(n, -1);

           auto dfs = [&](auto&& self, int x) -> void {
               if (fa[x] != -1) {
                   adj[x].erase(find(adj[x].begin(), adj[x].end(), fa[x]));
               }     // prefix/suffix products in dfs2 must cover children only, so remove the parent from adj here
               f[x] = {0, 1}; // polynomial: z
               for (int y : adj[x]) {
                   fa[y] = x;
                   self(self, y);
                   f[y][0] = 1;
                   f[x] = f[x] * f[y];  // multiply by (1 + f_y)
               }
               if ((int)f[x].size() == 0) f[x].resize(1);
           };
           dfs(dfs, 0);

           // g[x] stores (1 + g_x(z)), where g_x counts parent-side sets that contain the parent
           vector<vector<ll>> g(n);

           auto dfs2 = [&](auto&& self, int x) -> void {
               int m = (int)adj[x].size();
               if (m == 0) return;

               vector<vector<ll>> pre(m + 1), suf(m);
               pre[0] = {1};
               for (int i = 0; i < m; i++) {
                   pre[i + 1] = pre[i] * f[adj[x][i]];
               }
               suf[m - 1] = {1};
               for (int i = m - 1; i > 0; i--) {
                   suf[i - 1] = suf[i] * f[adj[x][i]];
               }

               for (int i = 0; i < m; i++) { // iterate over children (the parent was removed from adj) and compute each child's g
                   int y = adj[x][i];
                   g[y] = {0, 1};               // z
                   g[y] = g[y] * g[x];          // * (1 + g_x)
                   g[y].resize(f[y].size());

                   g[y] = g[y] * pre[i];      
                   g[y].resize(f[y].size());
                   g[y] = g[y] * suf[i];   
                   g[y].resize(f[y].size());

                   g[y][0] = 1;                  // store as (1 + g_y)

                   self(self, y);
               }
           };
           g[0] = {1};  // root: g_root + 1 = 1
           dfs2(dfs2, 0);

           ll res = 0;
           for (int x = 0; x < n; x++) {
               // add up all coefficients of F_x
               for (ll v : f[x]) { res += v; res %= M; }
               // subtract the pointwise product
               for (int k = 0; k < min(f[x].size(), g[x].size()); k++) {
                   res -= f[x][k]*g[x][k]%M;  if(res<0)res += M;
               }
           }
           cout << (res % M + M) % M << '\n';
       }
       return 0;
   }
   ```

   How the code maps to the idea:
   - **`f[x]` starts as $f_x$ and becomes $1 + f_x$ once merged into the parent**: `f[x] = {0, 1}` is $z$, taking only $x$. Before the parent merges child $y$, it sets `f[y][0] = 1`, changing the constant term from 0 to 1, which is $1 + f_y$, and multiplies it into `f[x]`. So after `dfs`, every `f[x]` except the root's stores $1 + f_x$.
   - **`dfs` also removes the parent from the adjacency list**: then `adj[x]` in `dfs2` holds only children, and the prefix and suffix products never include the parent.
   - **The prefix and suffix products in `dfs2` multiply `f[c]` directly**: by then `f[c]` is already $1 + f_c$, so `pre[i]` and `suf[i]` are $\prod (1 + f_c)$ over the siblings before and after $y$.
   - **`g[y]` follows the formula in three multiplications**: `{0, 1}` is the $z$ for $p$ itself, then `g[x]` (which stores $1 + g_p$), `pre[i]` and `suf[i]`. After each product it is truncated to `f[y].size()`, since higher terms have no partner in $f_y$. Finally `g[y][0] = 1` stores $1 + g_y$ for $y$'s children. The root's `g[0] = {1}` means its parent side is empty.
   - **Add first, then subtract**: `main` adds up every coefficient of every `f[x]` (all connected sets), then subtracts each vertex's $\sum_k$ `f[x][k] * g[x][k]` (the sets bisected by the edge between $x$ and its parent).
   - **Every formula is used, and multiplication is brute-force convolution**: the formulas for $f_u$, $g_u$ and the answer map line by line to `dfs`, `dfs2` and `main`. `operator*` is a two-loop brute-force convolution, truncated with `resize`, i.e. the tree-knapsack merge of two subtrees; `dfs2` is a rerooting DP that passes an array down. No NTT, closed form, or ln then exp is used, so the complexity equals that of writing the knapsack directly (1.5 block 1).
3. **Complexity and pitfalls**
   - **Complexity**: $O(n^2)$, because every product computed for a child's `g` is truncated.
   - **The products for `f` and the prefix and suffix products need no truncation**: their lengths never exceed the subtree size anyway.
   - **`f[y][0] = 1` changes only the constant term**: $1 + f$ adds 1 to the constant term, not to every term.
   - **The extra 1 added and the extra 1 subtracted at $k = 0$ cancel**: the true $f_x$ and $g_x$ have constant term 0 (a set has at least one vertex). In the code, `f[x][0]` and `g[x][0]` of every non-root vertex are 1, so the sum adds 1 extra per non-root vertex, and the $k = 0$ term $1 \times 1$ subtracts it again. The root's `f[0][0]` is 0, so nothing is off. If you store them differently, recheck this term.

### 2.5 A Bitwise Recursion Returning Polynomials: 2024 EC Online II K

**The pattern is "a bipartite graph with edges by an XOR condition, count matchings of every size": split the vertex sets bit by bit from the top into disjoint blocks; each recursive call returns the polynomial "number of matchings by size", and disjoint blocks multiply.**

[Gym 105358 K Match](https://codeforces.com/gym/105358/problem/K) (2024 ICPC Asia EC Online Contest II)

1. **Statement**: two sequences $a, b$ of length $n$ ($n \le 200$, $a_i, b_j, k < 2^{60}$); left $i$ and right $j$ are joined iff $a_i \oplus b_j \ge k$. For each $x = 1..n$ output the number of matchings of size $x$, mod 998244353.
2. **Idea**
   1. **Compare $a_i \oplus b_j$ with $k$ bit by bit**: from the top, assume all higher bits equal those of $k$, and look at bit $t$.
      - **$k_t = 1$**: this bit must be 1 and $k$ is not yet exceeded, so keep comparing lower bits. Edges can only be inside $(A_1, B_0)$ and $(A_0, B_1)$; the two blocks are disjoint, so the answer is the convolution of the two recursive results.
      - **$k_t = 0$**: with this bit 0, recurse into $(A_1, B_1)$ and $(A_0, B_0)$; with this bit 1, $k$ is already exceeded, so $(A_1, B_0)$ and $(A_0, B_1)$ are complete bipartite graphs, whatever the lower bits.
   2. **The polynomial of a complete bipartite graph**: $K_{u,v}$ has $\binom{u}{r}\binom{v}{r} r!$ matchings of size $r$.
   3. **For $k_t = 0$, remove the vertices already used**: if the recursive parts used $i$ vertices of $A_1$ and $j$ of $A_0$, the complete bipartite parts can add $x$ and $y$ more edges only among the remaining vertices, multiplied by the matching binomials and factorials.
   4. **Base case** (bits exhausted or one side empty): the whole block is complete bipartite.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 998244353, N = 205;
   int fac[N], C[N][N], K;

   vector<int> work(int t, const vector<int> &f, const vector<int> &g) {
       int F = f.size(), Gs = g.size();
       vector<int> ans(F + Gs + 1);
       if (t == -1 || F == 0 || Gs == 0) {
           for (int i = 0; i <= min(F, Gs); i++) ans[i] = C[F][i] * C[Gs][i] % M * fac[i] % M;
           return ans;
       }
       vector<int> a, b, c, d;
       for (int x : f) {
           if (x >> t & 1) a.push_back(x);
           else b.push_back(x);
       }
       for (int x : g) {
           if (x >> t & 1) c.push_back(x);
           else d.push_back(x);
       }
       int A = a.size(), B = b.size(), Cc = c.size(), D = d.size();
       if (K >> t & 1) {
           vector<int> p = work(t - 1, a, d), q = work(t - 1, b, c);
           for (int i = 0; i < (int)p.size(); i++)
               for (int j = 0; j < (int)q.size(); j++)
                   if (i + j < (int)ans.size()) ans[i + j] = (ans[i + j] + p[i] * q[j]) % M;
       } else {
           vector<int> p = work(t - 1, a, c), q = work(t - 1, b, d);
           for (int i = 0; i < (int)p.size() && i <= min(A, Cc); i++)
               for (int j = 0; j < (int)q.size() && j <= min(B, D); j++) {
                   if (!p[i] || !q[j]) continue;
                   for (int x = 0; x + i <= A && x + j <= D; x++)
                       for (int y = 0; y + i <= Cc && y + j <= B; y++) {
                           int w = p[i] * q[j] % M * C[A - i][x] % M * C[D - j][x] % M * fac[x] % M;
                           w = w * C[Cc - i][y] % M * C[B - j][y] % M * fac[y] % M;
                           ans[i + j + x + y] = (ans[i + j + x + y] + w) % M;
                       }
               }
       }
       return ans;
   }

   signed main() {
       fac[0] = 1;
       for (int i = 1; i < N; i++) fac[i] = fac[i - 1] * i % M;
       for (int i = 0; i < N; i++) {
           C[i][0] = 1;
           for (int j = 1; j <= i; j++) C[i][j] = (C[i - 1][j - 1] + C[i - 1][j]) % M;
       }
       int n;
       cin >> n >> K;
       vector<int> a(n), b(n);
       for (int &x : a) cin >> x;
       for (int &x : b) cin >> x;
       vector<int> ans = work(59, a, b);
       for (int i = 1; i <= n; i++) cout << ans[i] << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: worst case $O(60 n^4)$; in practice the sets split at every level and the four nested loops are small.
   - **`x + i <= A`**: in the complete bipartite part $(A_1, B_0)$, only the $A - i$ vertices on the left and the $D - j$ on the right not used by the recursion remain.
   - **Why return a polynomial**: the problem asks for every size, and disjoint blocks multiply by convolution, which is 1.3, item 2.

## Practice

The note after each problem says which section it uses.

**Required**

1. [CF 451E Devu and Flowers](https://codeforces.com/problemset/problem/451/E): 2.1.
2. [Luogu P6078 Sweets](https://www.luogu.com.cn/problem/P6078): the range version of 2.1.
3. [Gym 105588 I Items](https://codeforces.com/gym/105588/problem/I): 2.2.
4. [Gym 103389 E The Forgotten Plan](https://codeforces.com/gym/103389/problem/E): 2.3.
5. [Gym 106072 K The Only Heart](https://codeforces.com/gym/106072/problem/K): 2.4.
6. [Gym 105358 K Match](https://codeforces.com/gym/105358/problem/K): 2.5.

## Related Posts

- The expansion in 2.1 is inclusion–exclusion; [C0](/algo/c0-contest-math-overview/) 2.3 says the same thing in the language of inclusion–exclusion.
- The fast power in 2.2 and the products in 2.4 become the NTT of [G1](/algo/g1-convolution-ntt/) when sizes are large; the max-plus of 2.3 cannot.
- Pushing down in 2.4 is ordinary rerooting DP, except that the thing pushed down is a polynomial.
- Labelled objects (permutations, numbered vertices) use exponential generating functions; inverse, square root, ln and exp of factors are in [G3](/algo/g3-egf-power-series/).
