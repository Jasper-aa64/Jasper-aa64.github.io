---
title: "C0: How to Attack a Math Problem"
date: 2026-10-30
lastmod: 2026-12-01
slug: "c0-contest-math-overview"
categories: [Problem Solving]
tags: [math, problem-solving]
description: "No theorems here, only method: read the constraints and the modulus to fix the complexity, print a table of small answers; derive formulas with five moves (change what you enumerate, swap the order of summation, rewrite a condition so it expands, count contributions, relax 'exactly' and invert), each with a hand-checked example, then CCPC 2026 Online M to show how a sum of binomials is closed off with Vandermonde's convolution and the hockey-stick identity; check the result with small cases by hand, the table, edge cases, and two derivations that meet; end with a checklist for when you are stuck."
weight: 10
math: true
toc: true
tocEnd: 4
---
In the second half of a contest, a math problem rarely stops you because you do not know a theorem. It stops you in one of two ways:

- **You cannot see which tool applies**: you know the theorems, but the statement never says "use Möbius inversion".
- **You know the tool but cannot reach a formula you can code**: half a page of algebra later the complexity is still $O(n^2)$.

This post is only about method: what to look at first, how to derive a formula, how to check it, and what to do when stuck. The actual topics live in their own posts: number-theory facts in [N1](/algo/n1-number-theory-facts/), congruences and inverses in [N2](/algo/n2-congruences-inverses-crt/), Möbius inversion in [N3](/algo/n3-mobius-inversion/), Du's sieve and factoring large numbers in [N4](/algo/n4-large-n-sieves/), binomial coefficients in [K1](/algo/k1-binomial-coefficients/), convolution and generating functions in [G1](/algo/g1-convolution-ntt/)–[G4](/algo/g4-distribution-models/), bitwise convolution in [F1](/algo/f1-fwt-sos/), linear algebra in [L1](/algo/l1-linear-algebra/)–[L4](/algo/l4-matrix-power/), probability and expectation in [P1](/algo/p1-probability-expectation/), invariants in [I1](/algo/i1-invariants-construction/), XOR in [X1](/algo/x1-xor-patterns/).

## 1. What to Look at First

### 1.1 The Constraints Fix the Complexity

**C++ does about $10^8$ simple operations per second; work backwards from the bounds to a complexity, then from the complexity to a method.**

| Bound | Acceptable complexity | Where to look |
|---|---|---|
| $n \le 10^{18}$ | $O(\log n)$, $O(k^3 \log n)$ | fast power, matrix power, closed form |
| $n \le 10^{10}$ or so | $O(\sqrt n)$, $O(n^{2/3})$ | divisor blocks, Du's sieve |
| $n \le 10^7$ | $O(n)$ | linear sieve, factorial tables |
| $n \le 10^6$ with a convolution | $O(n \log n)$ | NTT, polynomial operations |
| $n \le 5000$ | $O(n^2)$ | binomial recurrences, counting DP |
| $n \le 500$ | $O(n^3)$ | Gaussian elimination, determinants |
| $n \le 20$ | $O(2^n n)$ | subset inclusion–exclusion, bitmask DP |

- **When two bounds differ wildly, the large one can only sit in an exponent or a closed form**: with $n \le 10^9$ and $k \le 10^6$, $n$ can only appear inside a fast power, and the method is $O(k \log n)$.
- **A dimension small enough to brute-force is usually the thing to enumerate**: $n \le 20$ says "enumerate subsets", $k \le 60$ says "go bit by bit".

### 1.2 What the Modulus Tells You

**The modulus says less than the bounds; check three things: is it prime, does it allow NTT, is it larger than $n$.**

- **998244353 does not mean convolution**: it is the default modulus of many contests. What it buys is that if the formula turns into a convolution, NTT works directly ($998244353 = 119 \cdot 2^{23} + 1$). **Whether you need a convolution depends on the formula, not on the modulus.**
- **A modulus like $10^9 + 7$ together with a convolution**: use three-modulus NTT or split-coefficient FFT.
- **A prime modulus**: inverses come from Fermat, $a^{-1} \equiv a^{p-2}$.
- **A composite or input-given modulus**: inverses may not exist; use exgcd, and if needed split into prime powers and recombine with CRT.
- **A small prime modulus with $n$ larger than it**: factorials pick up the factor $p$, the factorial table breaks, use Lucas.

### 1.3 Print a Table: What Do Small Answers Look Like

**Before deriving anything, use a few-line brute force to print the answers for $n$ from 0 to about 10 and see what they look like. Look for three things in the table:**

- **Is it multiplicative**: if $f(ab) = f(a) f(b)$ for coprime $a, b$, a linear sieve computes it.
- **Does it satisfy a linear recurrence**: then matrix power or Berlekamp–Massey.
- **Is it a sequence you know**: OEIS is not available in a contest, so the first terms in the table below should look familiar; matching a row points to the method.

**First terms of common sequences** (from $n = 0$ unless noted):

| Sequence | First terms | Where it shows up |
|---|---|---|
| Fibonacci $F_n$ | 0, 1, 1, 2, 3, 5, 8, 13, 21, 34 | tilings, binary strings without adjacent 1s |
| Factorial $n!$ | 1, 1, 2, 6, 24, 120, 720, 5040 | permutations |
| Derangements $D_n$ | 1, 0, 1, 2, 9, 44, 265, 1854 | permutations without fixed points |
| Involutions | 1, 1, 2, 4, 10, 26, 76, 232 | permutations with only 1- and 2-cycles, pairings |
| Central binomial $\binom{2n}{n}$ | 1, 2, 6, 20, 70, 252, 924 | lattice paths, choosing half |
| Catalan $C_n$ | 1, 1, 2, 5, 14, 42, 132, 429, 1430 | bracket sequences, binary trees, paths not crossing the diagonal, stack orders |
| Motzkin | 1, 1, 2, 4, 9, 21, 51, 127 | non-negative paths with flat steps, non-crossing chords |
| Large Schröder | 1, 2, 6, 22, 90, 394, 1806 | paths with diagonal steps not crossing the diagonal |
| Bell $B_n$ | 1, 1, 2, 5, 15, 52, 203, 877, 4140 | set partitions |
| Partitions $p(n)$ | 1, 1, 2, 3, 5, 7, 11, 15, 22, 30, 42 | $n$ as an unordered sum of positive integers |
| Labelled trees $n^{n-2}$ ($n \ge 1$) | 1, 1, 3, 16, 125, 1296 | spanning trees, Prüfer sequences |
| Labelled connected graphs ($n \ge 1$) | 1, 1, 4, 38, 728, 26704 | counting connected graphs |
| Stirling 2nd kind $S_2(n, k)$, $n = 4, 5$ | 1, 7, 6, 1; 1, 15, 25, 10, 1 | splitting into $k$ non-empty groups |
| Stirling 1st kind $c(n, k)$, $n = 4, 5$ | 6, 11, 6, 1; 24, 50, 35, 10, 1 | permutations with $k$ cycles, number of prefix maxima |

- **Look at the growth first**: if the ratio of consecutive terms tends to a constant, it is exponential and probably satisfies a linear recurrence (Fibonacci; Catalan about 4×); if the ratio keeps growing linearly, it is factorial-like (factorial, derangements, Bell); slower than exponential, think partitions.
- **If no row matches**: take differences (constant after $d$ rounds means a degree-$d$ polynomial), look at ratios, divide each term by $n!$ or $2^n$ and look again.

## 2. Five Moves for Deriving a Formula

Almost every derivation is a combination of the five moves below. When stuck, trying them one by one beats staring at the formula. Underneath, the five moves are only two operations:

1. **Group the summation set a different way (2.1, 2.2, 2.4)**: the same sum, grouped by one index before, is regrouped by another.
   - **Change what you enumerate**: group the objects by a characteristic, for example group subsets by their maximum.
   - **Swap the order of summation**: pairs $(i, d)$ are regrouped from by $i$ to by $d$.
   - **Count contributions**: pairs (object, part) are regrouped from by object to by part.
2. **Write a 0/1 condition as a sum whose signs cancel, then invert (2.3, 2.5)**: Möbius inversion, inclusion–exclusion, binomial inversion and min-max inversion are all Möbius inversion on a poset, just on different posets; 2.5 covers them one by one.
3. **Scope**: these apply when the answer is a sum or a count; optimization, construction and game problems rarely need them. For a systematic treatment see *Concrete Mathematics*, Chapter 2 (sums) and Chapter 5 (binomial coefficients).

### 2.1 Change What You Enumerate

> The essence of changing what you enumerate: when there are too many objects but some characteristic takes few values, enumerate that characteristic instead and count how many objects have each value.

1. **Common characteristics**
   - **Subsets → maximum**: there are $2^n$ subsets but only $n$ possible maxima.
   - **Pairs → $\gcd$**: there are $n^2$ pairs but only $n$ possible gcds.
2. **When several quantities take few values, pick the one the condition constrains directly**
   - **Example**: in Example 2 of 2.6 both the length of the subsequence and the middle position take only $n$ values, but "the median is $x$" constrains the middle position. Enumerate the length first and the condition lands in the inner sum, where it cannot be collapsed.
3. **Example: the sum of the maximum over all non-empty subsets**
   - **Enumerate the maximum instead**: sort the numbers; the $i$-th smallest, $a_i$, is the maximum exactly when the subset contains it and every other element comes from the first $i - 1$, which gives $2^{i-1}$ subsets.
   - **Answer**: $\sum_i a_i \, 2^{i-1}$, in $O(n \log n)$.
     - **Check with $a = (1, 2, 3)$**: the 7 subsets have maxima $1, 2, 3, 2, 3, 3, 3$, summing to 17; the formula gives $1 \cdot 1 + 2 \cdot 2 + 3 \cdot 4 = 17$.

### 2.2 Swap the Order of Summation

> When the inner sum of a double sum $\sum_x \sum_{y \sim x}$ is hard, switch to $\sum_y \sum_{x \sim y}$. Here $x \sim y$ means the two indices satisfy the relation the problem puts between them, such as $d \mid i$ or $T \subseteq S$.
>
> The essence of swapping: the two directions of a relation differ in difficulty; count from the regular direction and the inner sum becomes a count you can write down.

| Relation | Forward (the original inner sum) | Reverse (the inner sum after swapping) |
|---|---|---|
| Divisibility | divisors of $i$: their number $d(i)$ jumps around with no pattern | multiples of $d$: evenly spaced, exactly $\lfloor n/d \rfloor$ of them |
| Inclusion | subsets of size $k$ inside $S$: their number $\binom{m}{k}$ changes with $m = \lvert S \rvert$ | sets $S$ containing $T$: each other element is in or out, exactly $2^{n-k}$ of them |

1. **A condition on a single index travels with that index**
   - **Example**: $|T| = k$, or $a_k = x$ in Example 2 of 2.6. Once that index moves outside, the condition becomes a filter on the outer sum and never enters the inner one.
2. **Example: $\sum_{i=1}^{n} d(i)$, where $d(i)$ is the number of divisors of $i$**
   - **Write it as a double sum and swap**:

     $$\sum_{i=1}^{n} \sum_{d \mid i} 1 = \sum_{d=1}^{n} \#\{\, i \le n : d \mid i \,\} = \sum_{d=1}^{n} \left\lfloor \frac{n}{d} \right\rfloor.$$

     - **Check with $n = 4$**: $d(1..4) = 1, 2, 2, 3$, summing to 8; $\lfloor 4/d \rfloor = 4, 2, 1, 1$, also 8.
   - **The next step**: $\lfloor n/d \rfloor$ takes only $O(\sqrt n)$ distinct values, so summing block by block handles $n$ up to $10^{12}$. This step very often follows a swap.
3. **Example: $\sum_{m=0}^{n} \binom{n}{m} \binom{m}{k}$, the number of ways to choose a subset $S$ and then $k$ of its elements as $T$**
   - **Essence**: a binomial coefficient can always be unfolded into a sum of "1 per choice". Inner and outer then just mean which member of the pair $(S, T)$ you fix first and which you count second.
   - **Unfold into a double sum**: $\binom{n}{m} = \sum_{|S| = m} 1$ and $\binom{m}{k} = \sum_{T \subseteq S,\ |T| = k} 1$; substituting gives $S$ outside and $T$ inside:

     $$\sum_{m=0}^{n} \binom{n}{m} \binom{m}{k} = \sum_{S} \sum_{T \subseteq S,\ |T| = k} 1.$$

   - **With $S$ outside, it does not collapse**: for $|S| = m$ the inner sum is $\binom{m}{k}$, which changes with $m$, and the sum over $m$ has no ready formula. The reason is that $T$, which carries the condition $|T| = k$, is inside and tied to the outer $S$ by $T \subseteq S$.
   - **Swap so $T$ is outside**: the inner sum only requires $S \supseteq T$; each of the other $n - k$ elements is in or out, giving $2^{n-k}$. That does not depend on which $T$ it is, so the outer sum just multiplies by the number of $T$:

     $$\sum_{|T| = k} \sum_{S \supseteq T} 1 = \binom{n}{k} \, 2^{n-k}.$$

     - **Check with $n = 3$, $k = 1$**: $3 \cdot 1 + 3 \cdot 2 + 1 \cdot 3 = 12 = 3 \cdot 4$.

### 2.3 Rewrite a Condition So It Expands

**An indicator $[\cdots]$ or an "at least one bad thing" cannot be summed directly; write it as a sum whose signs cancel, expand, and then you can swap the order.** Signs cancelling means the terms are added and subtracted so that they total 1 when the condition holds and cancel exactly to 0 when it does not.

1. **Two common expansions**
   - **$[\gcd(i, j) = 1] = \sum_{d \mid \gcd(i,j)} \mu(d)$**: a property of the Möbius function, the sum is 1 when the gcd is 1 and 0 otherwise.
     - **How it cancels**: $\mu$ takes only $1, -1, 0$. For $\gcd = 6$, $d = 1, 2, 3, 6$ give $1, -1, -1, 1$, summing to 0; for $\gcd = 1$ there is only $\mu(1) = 1$.
   - **"At least one bad condition holds" expands by inclusion–exclusion**: $|A_1 \cup \cdots \cup A_k| = \sum_{S \ne \varnothing} (-1)^{|S|+1} |\bigcap_{i \in S} A_i|$, and intersections are usually easy to count.
     - **Symbolic form (at least one holds)**: $N\big(1 - (1-A_1)\cdots(1-A_k)\big) = N(1) - N\big((1-A_1)\cdots(1-A_k)\big)$, which expands to $\sum_{i=1}^{k} (-1)^{i+1} \sum_{1 \le j_1 < \cdots < j_i \le k} N(A_{j_1} \cdots A_{j_i})$, notation in point 2.
     - **How it cancels**: an element in exactly $t$ bad sets is counted $\binom{t}{r}$ times among the $S$ of size $r$, so with signs it is counted $\sum_{r \ge 1} (-1)^{r+1} \binom{t}{r} = 1$ time, exactly once. For $t = 3$: $3 - 3 + 1 = 1$.
2. **The symbolic form of inclusion–exclusion**
   - **Notation**: treat each condition $A_i$ as a symbol that can be multiplied and subtracted, and let $N(\cdot)$ count the elements satisfying it.
     - **$N(A_i)$**: the number of elements satisfying $A_i$. In particular, $N(1)$ is the number of all elements.
     - **$N(1 - A_i)$**: the number of elements not satisfying $A_i$.
     - **$N(A_{i_1} A_{i_2} \cdots A_{i_k})$**: the number of elements satisfying all of $A_{i_1}, \dots, A_{i_k}$.
     - **$N(a \pm b) = N(a) \pm N(b)$**: $N$ splits over addition and subtraction.
   - **Expansion**: multiply out the brackets, then split term by term with the last rule. There are three cases depending on what is counted, each the sum of point 1 with $|A_{j_1} \cap \cdots \cap A_{j_i}|$ written as $N(A_{j_1} \cdots A_{j_i})$.
     - **None is satisfied**: the $i = 0$ term is $N(1)$, everything,

       $$N\big((1-A_1)(1-A_2)\cdots(1-A_n)\big) = \sum_{i=0}^{n} (-1)^i \sum_{1 \le j_1 < \cdots < j_i \le n} N(A_{j_1} A_{j_2} \cdots A_{j_i}).$$

     - **At least one is satisfied, i.e. the union $|A_1 \cup \cdots \cup A_n|$**: everything minus those satisfying none. The $i = 0$ term $N(1)$ of the previous line cancels, so the sum starts at $i = 1$ with every sign flipped,

       $$\begin{aligned} N\big(1 - (1-A_1)\cdots(1-A_n)\big) &= N(1) - N\big((1-A_1)\cdots(1-A_n)\big) \\ &= \sum_{i=1}^{n} (-1)^{i+1} \sum_{1 \le j_1 < \cdots < j_i \le n} N(A_{j_1} A_{j_2} \cdots A_{j_i}). \end{aligned}$$

     - **$A_1, \dots, A_x$ must hold and none of $A_{x+1}, \dots, A_{x+n}$ holds**: the required conditions are multiplied in front and carried into every term,

       $$N\big(A_1 \cdots A_x (1-A_{x+1}) \cdots (1-A_{x+n})\big) = \sum_{i=0}^{n} (-1)^i \sum_{x < j_1 < \cdots < j_i \le x+n} N(A_1 \cdots A_x A_{j_1} \cdots A_{j_i}).$$

   - **Example: numbers from $1$ to $n$ that are multiples of neither 2 nor 3 but are multiples of 5**: $A_1$, $A_2$, $A_3$ are "is a multiple of 2, 3, 5". This is the third case: $A_3$, which must hold, is multiplied in directly, not written as $1 - A$:

     $$\begin{aligned} N\big((1-A_1)(1-A_2)A_3\big) &= N(A_3 - A_1A_3 - A_2A_3 + A_1A_2A_3) \\ &= N(A_3) - N(A_1A_3) - N(A_2A_3) + N(A_1A_2A_3) \\ &= \lfloor n/5 \rfloor - \lfloor n/10 \rfloor - \lfloor n/15 \rfloor + \lfloor n/30 \rfloor. \end{aligned}$$

     - **Check with $n = 30$**: only 5 and 25 qualify. The formula gives $6 - 3 - 2 + 1 = 2$.
3. **Example: the number of coprime pairs with $1 \le i, j \le n$**
   - **Expand, then swap**:

     $$\sum_{i,j \le n} [\gcd(i,j) = 1] = \sum_{i,j \le n} \sum_{d \mid \gcd(i,j)} \mu(d) = \sum_{d=1}^{n} \mu(d) \left\lfloor \frac{n}{d} \right\rfloor^2.$$

     The second step is 2.2: $d \mid \gcd(i, j)$ means $d \mid i$ and $d \mid j$, with $\lfloor n/d \rfloor$ choices each.
     - **Check with $n = 3$**: of the 9 pairs only $(2, 2)$ and $(3, 3)$ are not coprime, leaving 7; the formula gives $9 - 1 - 1 + 0 = 7$ ($\mu(1) = 1$, $\mu(2) = \mu(3) = -1$).
4. **Example: derangements, the permutations of $1..n$ with no number in its own place**
   - **Bad events**: $A_i$ is "$i$ sits in position $i$". We want no bad event at all, that is everything minus $|A_1 \cup \cdots \cup A_n|$; expanded by inclusion–exclusion this is $\sum_{S} (-1)^{|S|} |\bigcap_{i \in S} A_i|$, where the $S = \varnothing$ term is the full $n!$.
     - **Symbolic form (none holds)**: $N\big((1-A_1)(1-A_2)\cdots(1-A_n)\big) = \sum_{i=0}^{n} (-1)^i \sum_{1 \le j_1 < \cdots < j_i \le n} N(A_{j_1} A_{j_2} \cdots A_{j_i})$.
   - **Intersections are easy to count**: force every number in $S$ into its own place and arrange the rest freely, $(n - |S|)!$ ways, depending only on $|S|$. Grouping by $|S| = k$ (2.1):

     $$D_n = \sum_{k=0}^{n} (-1)^k \binom{n}{k} (n-k)!.$$

     - **Symbolic form (none holds)**: $N\big((1-A_1)(1-A_2)\cdots(1-A_n)\big) = \sum_{k=0}^{n} (-1)^k \binom{n}{k} N(A_1 A_2 \cdots A_k)$, with $N(A_1 \cdots A_k) = (n-k)!$.
     - **Check with $n = 3$**: $6 - 3 \cdot 2 + 3 \cdot 1 - 1 = 2$, which are exactly $231$ and $312$.

### 2.4 Count Contributions

> When the answer is "the sum of some quantity over all objects" and that quantity is a sum over parts, flip it: for each part, count how many objects it appears in.
>
> The essence of counting contributions: swap the sum over (object, part) pairs; the objects are too many to count one by one, but how many objects each part appears in is easy to count.

1. **When to use it**
   - **The objects are intervals, subsets or paths, and the quantity is a sum of elements**: there are too many objects, but each element's number of appearances is easy to count.
   - **Expectation is the probability version of the same idea**: linearity of expectation splits "the expected total" into "the probability of each part", see [P1](/algo/p1-probability-expectation/).
2. **Example: the sum of the element sums of all subarrays**
   - **Count the subarrays containing each element**: $a_i$ (1-indexed) lies in $[l, r]$ exactly when $l \le i \le r$, with $i$ choices of $l$ and $n - i + 1$ choices of $r$.
   - **Answer**: $\sum_i a_i \cdot i \cdot (n - i + 1)$, in $O(n)$.
     - **Check with $a = (1, 2, 3)$**: the 6 subarray sums are $1, 2, 3, 3, 5, 6$, total 20; the formula gives $1 \cdot 1 \cdot 3 + 2 \cdot 2 \cdot 2 + 3 \cdot 3 \cdot 1 = 20$.

### 2.5 Inversion: Trade "Exactly" for a Relaxed Count

When "exactly" is hard to count, count an easier relaxed quantity and invert back. Depending on the relation along which the relaxed quantity accumulates, there are four kinds:

- Möbius inversion: divisibility
- Inclusion–exclusion: subsets
- Binomial inversion: subsets, size only
- Min-max inversion: $\max$ traded for $\min$

#### What they share: Möbius inversion on a poset

- **Essence**: when "exactly" is hard to count, count a relaxed quantity first, which is the "exactly" quantity accumulated along some partial order; then subtract the overcount along that order.
- **Form**: the wanted $f$ ("exactly") and the easy $g$ (some items forced, not "exactly") satisfy $g(y) = \sum_{x \le y} f(x)$, and inverting gives $f(y) = \sum_{x \le y} \mu(x, y) \, g(x)$. $\mu$ depends only on the partial order; each choice of order gives one of the inversions below.
- **How to recognise it**
  - **The problem asks for "exactly"**: use exactly all $m$ colours, $\gcd$ exactly 1, no bad thing at all.
  - **The relaxed version can be written down directly**: force some conditions and ignore the rest, or only require divisibility by $d$; the result is a product, a binomial coefficient or a $\lfloor n/d \rfloor$.
  - **The maximum is hard, the minimum is easy**: you want the expectation or sum of a $\max$, and the $\min$ over any subset is easy.
- **How to use it**
  - **Fix $f$ and $g$**: $f$ is the "exactly" quantity the problem wants, $g$ the relaxed one; write down which $f$ values add up to each $g$.
  - **Identify the order, pick the inversion**: accumulation along divisibility gives Möbius inversion, along subsets gives inclusion–exclusion, depending only on size gives binomial inversion, trading $\max$ for $\min$ gives min-max inversion.
  - **Plug in**: compute each $g$ and apply the matching $\mu$.
- **Relation to prefix sums**: when the partial order is the ordinary order on numbers, $g$ is the prefix sum of $f$ and inversion is just the difference $f(v) = g(v) - g(v-1)$. There $f$ is usually easy to count directly, so no inversion is needed. The four kinds below are all cases where $f$ is hard to count directly and the relaxed $g$ is easy.

#### Möbius inversion: divisibility

- **Order**: $d \le n$ means $d \mid n$; then $\mu(d, n) = \mu(n/d)$, the number-theoretic Möbius function.
- **Inversion formula**: two forms.
  - **Divisor form (summing over divisors)**:

    $$g(n) = \sum_{d \mid n} f(d),$$

    and inverting gives

    $$f(n) = \sum_{d \mid n} \mu(n/d) \, g(d).$$

  - **Multiple form (summing over multiples)**:

    $$g(n) = \sum_{n \mid m} f(m),$$

    and inverting gives

    $$f(n) = \sum_{n \mid m} \mu(m/n) \, g(m).$$

- **The step used most**: $[\gcd(i, j) = 1] = \sum_{d \mid \gcd(i,j)} \mu(d)$; see the coprime pairs in 2.3.

#### Inclusion–exclusion: subsets

- **Order**: set inclusion, with $\mu(T, S) = (-1)^{|S| - |T|}$.
- **Inversion formula**: three cases depending on what is counted. Each is written first with sets, with the matching symbolic form below it. In the set form $U$ is the whole set, and $\bigcap_{i \in T} A_i = U$ for $T = \varnothing$. $|\bigcap_{i \in T} A_i|$ is the $N(A_{j_1} \cdots A_{j_i})$ of the symbolic form.
  - **None holds**: $|U \setminus (A_1 \cup \cdots \cup A_n)| = \sum_{T \subseteq \{1, \dots, n\}} (-1)^{|T|} |\bigcap_{i \in T} A_i|$, where the $T = \varnothing$ term is $|U|$.
    - **Symbolic form**: $N\big((1-A_1)(1-A_2)\cdots(1-A_n)\big) = \sum_{i=0}^{n} (-1)^i \sum_{1 \le j_1 < \cdots < j_i \le n} N(A_{j_1} A_{j_2} \cdots A_{j_i})$.
  - **At least one holds, i.e. the union**: $|A_1 \cup \cdots \cup A_n| = \sum_{\varnothing \ne T \subseteq \{1, \dots, n\}} (-1)^{|T|+1} |\bigcap_{i \in T} A_i|$.
    - **Symbolic form**: $N\big(1 - (1-A_1)\cdots(1-A_n)\big) = N(1) - N\big((1-A_1)\cdots(1-A_n)\big)$, which expands to $\sum_{i=1}^{n} (-1)^{i+1} \sum_{1 \le j_1 < \cdots < j_i \le n} N(A_{j_1} \cdots A_{j_i})$.
  - **$A_1, \dots, A_x$ must hold and none of $A_{x+1}, \dots, A_{x+n}$ holds**: $|(A_1 \cap \cdots \cap A_x) \setminus (A_{x+1} \cup \cdots \cup A_{x+n})| = \sum_{T \subseteq \{x+1, \dots, x+n\}} (-1)^{|T|} |A_1 \cap \cdots \cap A_x \cap \bigcap_{i \in T} A_i|$.
    - **Symbolic form**: $N\big(A_1 \cdots A_x (1-A_{x+1}) \cdots (1-A_{x+n})\big)$, which expands to $\sum_{i=0}^{n} (-1)^i \sum_{x < j_1 < \cdots < j_i \le x+n} N(A_1 \cdots A_x A_{j_1} \cdots A_{j_i})$.
- **When to use it**: the union is hard and the intersections are easy. "No bad thing at all" is everything minus the union; see the derangements in 2.3.

#### Binomial inversion: subsets, depending only on size

- **Partial order**: set inclusion, as for inclusion–exclusion. The two parts of the heading say two different things.
  - **Subsets**: the accumulation runs along inclusion. Summing down over subsets and summing up over supersets each give one inversion formula, the two forms below.
  - **Depending only on size**: this is the extra symmetry over general inclusion–exclusion. $f$ and $g$ depend only on the size of the set, not on which items it holds, so write them $f(i)$ and $g(j)$. Merging the terms of equal size turns the coefficients into binomials. On subsets $\mu(T, S) = (-1)^{|S| - |T|}$ also depends only on size, so the inverted formula is binomials with signs as well.
- **Form 1 (at most, summing down)**:
  - **Exact value $f(j)$**: fix some $j$ items; the number of ways that use all of them, each at least once and nothing else. It depends only on size, so it does not matter which $j$.
  - **Relaxed (cumulative) value $g(m)$**: fix some $m$ items; the number of ways that use only items among them, not necessarily all, i.e. 'at most these $m$'.
  - **How they accumulate**: the items a way in $g(m)$ actually uses form a subset of those $m$; there are $\binom{m}{j}$ subsets of size $j$, each contributing $f(j)$, so

    $$g(m) = \sum_{j=0}^{m} \binom{m}{j} f(j),$$

    and inverting gives

    $$f(m) = \sum_{j=0}^{m} (-1)^{m-j} \binom{m}{j} g(j).$$

  - **Example (form 1): colour $n$ cells in a row, adjacent cells differ, using exactly the $m$ given colours**: "use all of them" is hard, so relax to "use only colours among some $j$". There are $j$ choices for the first cell and each later cell differs from the one before, so

    $$g(j) = j (j-1)^{n-1},$$

    and inverting gives

    $$f(m) = \sum_{j=1}^{m} (-1)^{m-j} \binom{m}{j} \, j \, (j-1)^{n-1}.$$

    - **Check the edge $n = 1$**: $f(m) = \sum_j (-1)^{m-j} \binom{m}{j} j$, which is 1 for $m = 1$ and 0 for $m \ge 2$, as it should be since one cell holds one colour.
    - **Check $n = 2$, $m = 2$**: only "AB" and "BA", 2 ways; the formula gives $-\binom21 \cdot 1 \cdot 0 + \binom22 \cdot 2 \cdot 1 = 2$.

- **Form 2 (at least, summing up)**:
  - **Exact value $f(k)$**: the number of ways in which exactly $k$ conditions hold, whichever $k$ they are, all added up.
  - **Relaxed (cumulative) value $g(k)$**: require some chosen $k$ conditions to hold and leave the rest free, count the ways, then sum over all $\binom{n}{k}$ choices of the $k$.
    - **It is not the number of ways with at least $k$ holding**: the same way is counted again under different choices; how many times is in the accumulation below.
  - **How they accumulate**: a way in which exactly $i$ hold is counted once in $g(k)$ for each $k$-subset of those $i$, $\binom{i}{k}$ times, so

    $$g(k) = \sum_{i=k}^{n} \binom{i}{k} f(i),$$

    and inverting gives

    $$f(k) = \sum_{i=k}^{n} (-1)^{i-k} \binom{i}{k} g(i).$$

  - **Example (form 2): permutations of $n$ numbers with exactly $k$ fixed points**: fix $k$ points and arrange the rest freely,

    $$g(k) = \binom{n}{k} (n-k)! = \frac{n!}{k!},$$

    and inverting gives

    $$f(k) = \sum_{i=k}^{n} (-1)^{i-k} \binom{i}{k} \frac{n!}{i!}.$$

    - **Check $n = 3$, $k = 1$**: $g(1), g(2), g(3) = 6, 3, 1$, and the formula gives $1 \cdot 6 - 2 \cdot 3 + 3 \cdot 1 = 3$, which are $132$, $321$ and $213$.
    - **Check $k = 0$**: $6 - 6 + 3 - 1 = 2$, the derangement number $D_3$ from 2.3.

#### Min-max inversion: trading the maximum for minima

- **Partial order**: subsets of $S$ under inclusion, the same order as inclusion–exclusion. $\max$ and $\min$ are not counts by themselves; fixing a threshold $x$ turns them into a union and an intersection of events, see the derivation below.
- **Formula**: $\max(S) = \sum_{\varnothing \ne T \subseteq S} (-1)^{|T|+1} \min(T)$.
  - **Check with $S = \{1, 3\}$**: $1 + 3 - \min(1, 3) = 3 = \max$.
- **Derivation**: fix $x$. "$\max(S) \ge x$" means "at least one is $\ge x$", the union of the events "$a_i \ge x$"; "$\min(T) \ge x$" means "all of $T$ are $\ge x$", their intersection. Apply inclusion–exclusion to the union, then sum over $x$ (for a non-negative integer, $a = \sum_{x \ge 1} [a \ge x]$).
- **When to use it**: for expectations, when $E[\max]$ is hard and $E[\min]$ is easy, take expectations on both sides. For example, each draw is one of $n$ kinds uniformly at random, and we want the expected number of draws to collect all kinds: $\max$ is the time all are collected, $\min(T)$ is the first time some kind in $T$ appears, which is geometric with mean $n / |T|$.
  - **Check with $n = 2$**: $\binom21 \cdot 2 - \binom22 \cdot 1 = 3$. Directly: the first draw always gives one kind, then the other takes 2 draws on average, 3 in total.

### 2.6 Examples: Putting the Moves Together

#### Example 1: a gcd Sum

**Real problems chain several moves; when two different routes reach the same formula, the derivation is almost certainly right.**

Compute $\sum_{i=1}^{n} \sum_{j=1}^{m} \gcd(i, j)$ for $n, m$ up to $10^7$ and many queries.

1. **Route one: change what you enumerate → expand the condition → swap**
   - **Change what you enumerate**: enumerate $d = \gcd(i, j)$; the answer is $\sum_d d \cdot \#\{(i, j) : \gcd(i, j) = d\}$.
   - **Expand the condition**: $\gcd(i, j) = d$ means $\gcd(i/d, j/d) = 1$, and 2.3 gives the count $\sum_k \mu(k) \lfloor \frac{n}{dk} \rfloor \lfloor \frac{m}{dk} \rfloor$.
   - **Swap**: with $T = dk$,

     $$\sum_{T} \left\lfloor \frac{n}{T} \right\rfloor \left\lfloor \frac{m}{T} \right\rfloor \sum_{d \mid T} d \, \mu\!\left(\frac{T}{d}\right) = \sum_{T} \varphi(T) \left\lfloor \frac{n}{T} \right\rfloor \left\lfloor \frac{m}{T} \right\rfloor.$$

2. **Route two: write the gcd itself as an expandable sum**
   - **$\gcd(i, j) = \sum_{d \mid \gcd(i,j)} \varphi(d)$**: because $\sum_{d \mid n} \varphi(d) = n$.
   - **Swap**: this gives $\sum_d \varphi(d) \lfloor n/d \rfloor \lfloor m/d \rfloor$ directly.
3. **The two routes meet**: the same formula, so the derivation is very likely right. What remains is a prefix sum of $\varphi$ (linear sieve) and divisor blocks, $O(\sqrt n)$ per query.

#### Example 2: Sums of Binomials, CCPC 2026 Online M (Median Equals X)

**A binomial derivation usually ends by collapsing one sum with one of two identities: Vandermonde's convolution turns "choose $i$ on each side" into a single binomial, and the hockey-stick identity turns a run of binomials into a difference of two.** This problem changes what it enumerates first, then uses each identity once. What the two identities count, and more variants, are in 1.3 of [K1](/algo/k1-binomial-coefficients/).

1. **Statement** ([QOJ 20727](https://qoj.ac/contest/4128/problem/20727), 1 second)
   - **What to count**: given an integer sequence $a$ of length $n$ and an integer $x$, count the non-empty subsequences whose median is exactly $x$, modulo $998244353$. Subsequences are distinguished by their index sets, so equal values still count separately.
   - **Median**: sort the $m$ chosen values into $v_1 \le \cdots \le v_m$; for odd $m$ it is $v_{(m+1)/2}$, for even $m$ it is $(v_{m/2} + v_{m/2+1}) / 2$.
   - **Limits**: multiple test cases, $\sum n \le 2 \times 10^5$, $|a_i|, |x| \le 10^9$.
   - **Samples**: $n = 5$, $x = 3$, $a = (1, 3, 5, 3, 2)$ gives 14; $n = 2$, $x = 0$, $a = (-1, 1)$ gives 1.
2. **Idea**
   - **Sort first**: the median depends only on which values are chosen. Sort $a$ into $a_1 \le \cdots \le a_n$, breaking ties by original index; each index set maps to exactly one set of sorted positions, so we count position sets in the sorted array.
   - **Change what you enumerate (2.1)**: there are $2^n$ subsets, but only $n$ possible middle positions, or one pair of them for even length.
   - **Odd length $2i + 1$, middle at position $k$, with $a_k = x$**: enumerate the middle position $k$, which the condition constrains directly, and leave the length $i$ to the inner sum (enumerating the length first gets stuck; see the pitfalls). Choose $i$ of the $k - 1$ positions on the left and $i$ of the $n - k$ on the right,

     $$\sum_i \binom{k-1}{i} \binom{n-k}{i} = \sum_i \binom{k-1}{i} \binom{n-k}{n-k-i} = \binom{n-1}{n-k} = \binom{n-1}{k-1}.$$

     The first step replaces "choose $i$ on the right" with "leave out $n - k - i$ on the right". The chosen ones on the left plus the left-out ones on the right are then exactly $n - k$ positions; conversely, any $n - k$ of these $n - 1$ positions decode back, the left ones as chosen and the right ones as left out. That is Vandermonde's convolution $\sum_i \binom{A}{i} \binom{B}{j-i} = \binom{A+B}{j}$.
     - **Check $n = 5$, $k = 3$**: $i = 0, 1, 2$ give $1 \cdot 1$, $2 \cdot 2$, $1 \cdot 1$, total 6, which is $\binom42$.
   - **Even length $2i + 2$, middle pair at positions $k_1 < k_2$, with $a_{k_1} + a_{k_2} = 2x$**: the middle pair are the $(i + 1)$-th and $(i + 2)$-th smallest chosen values, so no position between $k_1$ and $k_2$ may be chosen; a chosen one would rank between the two middle values. The rest is as for odd length: choose $i$ of the $k_1 - 1$ positions on the left and $i$ of the $n - k_2$ on the right,

     $$\begin{aligned} \sum_i \binom{k_1-1}{i} \binom{n-k_2}{i} &= \sum_i \binom{k_1-1}{i} \binom{n-k_2}{n-k_2-i} \\ &= \binom{n-1+k_1-k_2}{n-k_2} = \binom{n-1+k_1-k_2}{k_1-1}. \end{aligned}$$

     The first step again replaces "choose $i$ on the right" with "leave out $n - k_2 - i$ on the right". The second is Vandermonde's convolution with $A = k_1 - 1$, $B = n - k_2$, so $A + B = n - 1 + k_1 - k_2$, the number of positions left after removing $k_1$, $k_2$ and the $k_2 - k_1 - 1$ between them. The third uses $\binom{A+B}{B} = \binom{A+B}{A}$.
   - **Enumerating pairs is too slow**: with $x = 3$ and half the values 2, half 4, there are $n^2 / 4$ valid $(k_1, k_2)$.
   - **Fix $k_1$ and sum over a run of $k_2$**: only take $a_{k_1} \le x$ (an $a_{k_1} > x$ was already counted from its partner). The positions with $a_{k_2} = 2x - a_{k_1}$ and $k_2 > k_1$ form one run $[p, q]$ of the sorted array. The upper index $n - 1 + k_1 - k_2$ runs over consecutive integers while the lower index stays fixed, so the hockey-stick identity $\sum_{t=0}^{T} \binom{t}{j} = \binom{T+1}{j+1}$ turns it into a difference of prefix sums:

     $$\sum_{k_2=p}^{q} \binom{n-1+k_1-k_2}{k_1-1} = \binom{n+k_1-p}{k_1} - \binom{n-1+k_1-q}{k_1}.$$

     The hockey-stick identity is itself a change of what you enumerate: to choose $j + 1$ numbers from $0..T$, classify by the largest one $t$; the other $j$ come from the $t$ numbers below it.
     - **Check sample 1**: sorted, it is $1, 2, 3, 3, 5$.
       - **Odd length**: $k = 3, 4$, $\binom42 + \binom43 = 10$.
       - **Both middle values 3**: $k_1 = 3$, $[p, q] = [4, 4]$, $\binom{4}{3} - \binom{3}{3} = 3$.
       - **$1 + 5 = 6$**: $k_1 = 1$, $[p, q] = [5, 5]$, $\binom{1}{1} - \binom{0}{1} = 1$.
       - **$2$ with $4$**: there is no 4, so 0.
       - **Total**: $10 + 3 + 1 = 14$.
3. **Complexity and pitfalls**
   - **Complexity**: sorting plus two binary searches per $k_1$, $O(n \log n)$. Upper indices never exceed $n - 1$, so factorials up to $2 \times 10^5$ suffice.
   - **Enumerating the length first gets stuck**: with the length fixed at $2i + 1$, you still have to sum $\binom{k-1}{i} \binom{n-k}{i}$ over all $k$ with $a_k = x$. That layer is filtered by the condition, so no identity applies and the total is $O(n^2)$; even lengths also need a sum over pairs of positions, which is worse. The length and the middle position both take only $n$ values, but the condition constrains the middle position, so enumerate that first (2.1).
   - **Equal values occupy different positions**: the problem distinguishes index sets, so do not deduplicate after sorting; when $a_{k_1} = x$, $p$ must be at least $k_1 + 1$ so a position is not paired with itself.
   - **$2x - a_{k_1}$ can reach $3 \times 10^9$**: it overflows `int`.
   - **Out-of-range binomials return 0**: $n - 1 + k_1 - q$ can be smaller than $k_1$.

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int P = 998244353, N = 200005;
int fac[N], ifac[N];
int qp(int a, int b) {
    int r = 1;
    a %= P;
    while (b) {
        if (b & 1) r = r * a % P;
        a = a * a % P;
        b >>= 1;
    }
    return r;
}
int C(int n, int m) {
    if (m < 0 || n < m) return 0;
    return fac[n] * ifac[m] % P * ifac[n - m] % P;
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);
    fac[0] = 1;
    for (int i = 1; i < N; i++) fac[i] = fac[i - 1] * i % P;
    ifac[N - 1] = qp(fac[N - 1], P - 2);
    for (int i = N - 1; i > 0; i--) ifac[i - 1] = ifac[i] * i % P;
    int T;
    cin >> T;
    while (T--) {
        int n, x;
        cin >> n >> x;
        vector<int> a(n + 1);
        for (int i = 1; i <= n; i++) cin >> a[i];
        sort(a.begin() + 1, a.end());
        int ans = 0;
        for (int k = 1; k <= n; k++) {
            if (a[k] == x) ans = (ans + C(n - 1, k - 1)) % P;
            if (a[k] <= x) {
                int p = max(k + 1, (int)(lower_bound(a.begin() + 1, a.end(), 2 * x - a[k]) - a.begin()));
                int q = upper_bound(a.begin() + 1, a.end(), 2 * x - a[k]) - a.begin() - 1;
                if (p <= q) ans = (ans + C(n + k - p, k) - C(n - 1 + k - q, k) + P) % P;
            }
        }
        cout << ans << "\n";
    }
}
```

## 3. How to Check a Derivation

1. **Plug in small inputs by hand**: like every example in section 2, take $n = 2, 3$, list every object, and compare with the formula.
2. **Look at the edges separately**: $n = 1$, $k = 0$, the empty set, all-equal input, a modulus smaller than $n$. **Formulas often need a special case at the edge**; Items in [G2](/algo/g2-ogf-modeling/) and CF 2125E in [G4](/algo/g4-distribution-models/) both special-case $n = 1$.
3. **Make two routes meet**: derive again with a different set of moves (Example 1 of 2.6), or once with generating functions and once with a combinatorial argument (the inclusion–exclusion in [G2](/algo/g2-ogf-modeling/) 2.1).
4. **Check magnitudes**: whether the answer overflows `long long`, whether a product must be reduced first, whether an exponent must be reduced mod $p - 1$.

## 4. What to Do When Stuck

> **When stuck: try these in order**
>
> 1. **Go back to small inputs**: work out $n = 1, 2, 3, 4$ by hand, or print a table, and see what the answers look like.
> 2. **Try the five moves one by one**: change what you enumerate, swap sums, expand a condition, count contributions per part, relax "exactly" and invert.
> 3. **Write every index and condition as one sum**: write the condition as $[\cdots]$, see which index it sits on, and move that index outside. An inner sum that carries a condition and has no identity to apply usually means the outer index was the wrong choice.
> 4. **Think backwards**: count the complement, run the operation in reverse, work back from the answer.
> 5. **Look at it differently**: split by bits, look for an invariant, treat the sequence as a polynomial, treat numbers as vectors.
> 6. **Say where you are stuck**: write down the current formula, its complexity, and which step is missing. A teammate often spots the missing move at once.

## Practice

Grouped by move; the note after each says which move it mainly uses.

1. [Luogu P2261 Sum of Remainders](https://www.luogu.com.cn/problem/P2261): $k \bmod i = k - i \lfloor k/i \rfloor$, swap and use divisor blocks (2.2).
2. [Luogu P2158 Honour Guard](https://www.luogu.com.cn/problem/P2158): counting coprime pairs (2.3).
3. [Luogu P2398 GCD SUM](https://www.luogu.com.cn/problem/P2398): the $n = m$ case of Example 1 in 2.6.
4. [LC 907 Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/): contribution counting, how many subarrays each element is the minimum of (2.4).
5. [Luogu P1450 Coin Shopping](https://www.luogu.com.cn/problem/P1450): upper bounds by inclusion–exclusion, $2^4$ subsets for four coins (2.3).
6. [Luogu P4859 Nothing to Fear](https://www.luogu.com.cn/problem/P4859): trading exactly for at least, with a DP for the "at least" part (2.5).
