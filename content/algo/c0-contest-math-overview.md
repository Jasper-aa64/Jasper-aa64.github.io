---
title: "C0: How to Attack a Math Problem"
date: 2026-10-30
lastmod: 2026-12-01
slug: "c0-contest-math-overview"
categories: [Problem Solving]
tags: [math, problem-solving]
description: "No theorems here, only method: read the constraints and the modulus to fix the complexity, print a table of small answers; derive formulas with five moves (change what you enumerate, swap the order of summation, rewrite a condition so it expands, count contributions, trade exactly for at-least), each with a hand-checked example; check the result with small cases by hand, the table, edge cases, and two derivations that meet; end with a one-line essence for each topic and a checklist for when you are stuck."
weight: 10
math: true
toc: true
---
In the second half of a contest, a math problem rarely stops you because you do not know a theorem. It stops you in one of two ways:

- **You cannot see which tool applies**: you know the theorems, but the statement never says "use Möbius inversion".
- **You know the tool but cannot reach a formula you can code**: half a page of algebra later the complexity is still $O(n^2)$.

This post is only about method: what to look at first, how to derive a formula, how to check it, and what to do when stuck. The actual topics live in their own posts: number-theory facts in [N1](/algo/n1-number-theory-facts/), convolution and generating functions in [G1](/algo/g1-convolution-ntt/)–[G4](/algo/g4-distribution-models/), linear algebra in [L1](/algo/l1-linear-algebra/)–[L3](/algo/l3-xor-basis/), probability and expectation in [P1](/algo/p1-probability-expectation/), invariants in [I1](/algo/i1-invariants-construction/), XOR in [X1](/algo/x1-xor-patterns/).

## 1. What to Look at First

> The essence of the constraints: they almost fix the allowed complexity, and the complexity narrows the method down to one or two families.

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

> The essence of deriving formulas: almost every derivation is a combination of five moves: change what you enumerate, swap the order of summation, rewrite a condition so it expands, count contributions, trade "exactly" for "at least". When stuck, trying the five one by one beats staring at the formula.

### 2.1 Change What You Enumerate

**When enumerating the objects in the statement is too slow, enumerate a quantity with few values instead, and count how many objects have each value.**

1. **When to use it**
   - **Many objects, but some characteristic takes few values**: there are $2^n$ subsets but only $n$ possible maxima; there are $n^2$ pairs but only $n$ possible gcds.
2. **Example: the sum of the maximum over all non-empty subsets**
   - **Enumerate the maximum instead**: sort the numbers; the $i$-th smallest, $a_i$, is the maximum exactly when the subset contains it and every other element comes from the first $i - 1$, which gives $2^{i-1}$ subsets.
   - **Answer**: $\sum_i a_i \, 2^{i-1}$, in $O(n \log n)$.
   - **Check with $a = (1, 2, 3)$**: the 7 subsets have maxima $1, 2, 3, 2, 3, 3, 3$, summing to 17; the formula gives $1 \cdot 1 + 2 \cdot 2 + 3 \cdot 4 = 17$.

### 2.2 Swap the Order of Summation

**When the inner sum's condition depends on the outer variable, swap the two; the inner sum often becomes a number you can write down.**

1. **When to use it**
   - **The inner sum runs over "all $d$ with $d \mid i$"**: swapped, it becomes "for each $d$, how many $i$ satisfy the condition", which is usually some $\lfloor n/d \rfloor$.
2. **Example: $\sum_{i=1}^{n} d(i)$, where $d(i)$ is the number of divisors of $i$**
   - **Write it as a double sum and swap**:

     $$\sum_{i=1}^{n} \sum_{d \mid i} 1 = \sum_{d=1}^{n} \#\{\, i \le n : d \mid i \,\} = \sum_{d=1}^{n} \left\lfloor \frac{n}{d} \right\rfloor.$$

   - **Check with $n = 4$**: $d(1..4) = 1, 2, 2, 3$, summing to 8; $\lfloor 4/d \rfloor = 4, 2, 1, 1$, also 8.
   - **The next step**: $\lfloor n/d \rfloor$ takes only $O(\sqrt n)$ distinct values, so summing block by block handles $n$ up to $10^{12}$. This step very often follows a swap.

### 2.3 Rewrite a Condition So It Expands

**An indicator $[\cdots]$ or an "at least one bad thing" cannot be summed directly; write it as a sum, expand, and then you can swap the order.**

1. **Two common expansions**
   - **$[\gcd(i, j) = 1] = \sum_{d \mid \gcd(i,j)} \mu(d)$**: a property of the Möbius function, the sum is 1 when the gcd is 1 and 0 otherwise.
   - **"At least one bad condition holds" expands by inclusion–exclusion**: $|A_1 \cup \cdots \cup A_k| = \sum_{S \ne \varnothing} (-1)^{|S|+1} |\bigcap_{i \in S} A_i|$, and intersections are usually easy to count.
2. **Example: the number of coprime pairs with $1 \le i, j \le n$**
   - **Expand, then swap**:

     $$\sum_{i,j \le n} \sum_{d \mid \gcd(i,j)} \mu(d) = \sum_{d=1}^{n} \mu(d) \left\lfloor \frac{n}{d} \right\rfloor^2.$$

     The second step is 2.2: $d \mid \gcd(i, j)$ means $d \mid i$ and $d \mid j$, with $\lfloor n/d \rfloor$ choices each.
   - **Check with $n = 3$**: of the 9 pairs only $(2, 2)$ and $(3, 3)$ are not coprime, leaving 7; the formula gives $9 - 1 - 1 + 0 = 7$ ($\mu(1) = 1$, $\mu(2) = \mu(3) = -1$).

### 2.4 Count Contributions

**When the answer is "the sum of some quantity over all objects" and that quantity is a sum over parts, flip it: for each part, count how many objects it appears in.**

1. **When to use it**
   - **The objects are intervals, subsets or paths, and the quantity is a sum of elements**: there are too many objects, but each element's number of appearances is easy to count.
   - **Expectation is the probability version of the same idea**: linearity of expectation splits "the expected total" into "the probability of each part", see [P1](/algo/p1-probability-expectation/).
2. **Example: the sum of the element sums of all subarrays**
   - **Count the subarrays containing each element**: $a_i$ (1-indexed) lies in $[l, r]$ exactly when $l \le i \le r$, with $i$ choices of $l$ and $n - i + 1$ choices of $r$.
   - **Answer**: $\sum_i a_i \cdot i \cdot (n - i + 1)$, in $O(n)$.
   - **Check with $a = (1, 2, 3)$**: the 6 subarray sums are $1, 2, 3, 3, 5, 6$, total 20; the formula gives $1 \cdot 1 \cdot 3 + 2 \cdot 2 \cdot 2 + 3 \cdot 3 \cdot 1 = 20$.

### 2.5 Trade "Exactly" for "At Least"

**"Exactly $k$" is hard to count, "these $k$ chosen, the rest unconstrained" is easy; binomial inversion connects the two. When "no bad thing at all" is hard, count everything and subtract the bad ones.**

1. **Binomial inversion**
   - **The relation**: let $g(j)$ count the ways that use only some $j$ given items without having to use all of them, and $f(i)$ the ways that use all of exactly $i$ items. Then $g(j) = \sum_{i \le j} \binom{j}{i} f(i)$, so

     $$f(m) = \sum_{j=0}^{m} (-1)^{m-j} \binom{m}{j} g(j).$$

2. **Example: colour $n$ cells in a row, adjacent cells differ, using exactly the $m$ given colours**
   - **"Use all of them" is hard; relax to "use only colours among some $j$"**: $j$ choices for the first cell, and each later cell differs from the one before, so $g(j) = j (j-1)^{n-1}$.
   - **Invert**:

     $$f(m) = \sum_{j=1}^{m} (-1)^{m-j} \binom{m}{j} \, j \, (j-1)^{n-1}.$$

   - **Check the edge $n = 1$**: $f(m) = \sum_j (-1)^{m-j} \binom{m}{j} j$, which is 1 for $m = 1$ and 0 for $m \ge 2$, as it should be since one cell holds one colour.
   - **Check $n = 2$, $m = 2$**: only "AB" and "BA", 2 ways; the formula gives $-\binom21 \cdot 1 \cdot 0 + \binom22 \cdot 2 \cdot 1 = 2$.

### 2.6 Putting the Moves Together: a gcd Sum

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

## 3. How to Check a Derivation

> The essence of checking: the formula must agree with hand calculation and the printed table on small inputs; in contests the errors are mostly edges and signs, not ideas.

1. **Plug in small inputs by hand**: like every example in section 2, take $n = 2, 3$, list every object, and compare with the formula.
2. **Look at the edges separately**: $n = 1$, $k = 0$, the empty set, all-equal input, a modulus smaller than $n$. **Formulas often need a special case at the edge**; Items in [G2](/algo/g2-ogf-modeling/) and CF 2125E in [G4](/algo/g4-distribution-models/) both special-case $n = 1$.
3. **Make two routes meet**: derive again with a different set of moves (2.6), or once with generating functions and once with a combinatorial argument (the inclusion–exclusion in [G2](/algo/g2-ogf-modeling/) 2.1).
4. **Check magnitudes**: whether the answer overflows `long long`, whether a product must be reduced first, whether an exponent must be reduced mod $p - 1$.

## 4. One-Line Essence of Each Kind of Problem

First recognise which kind a problem is, then go to that post for the tools.

- **Counting**: if a configuration splits into independent parts, the total is the product of the parts; written as polynomials, that is a generating function, see [G2](/algo/g2-ogf-modeling/).
- **Labelled counting**: if relabelling the same counts gives a new configuration, use exponential generating functions, see [G3](/algo/g3-egf-power-series/).
- **"Exactly"**: count "these chosen, the rest free" first, then invert or use inclusion–exclusion, see 2.5 and the Stirling numbers in [G4](/algo/g4-distribution-models/).
- **Expectation**: linearity of expectation is contribution counting; split "the expected total" into "the probability of each part", see [P1](/algo/p1-probability-expectation/).
- **Repeated operations, asking whether a target is reachable**: find what the operation preserves (a necessary condition), then a canonical form to prove sufficiency, see [I1](/algo/i1-invariants-construction/).
- **XOR**: XOR is addition without carries and also addition over GF(2); splitting by bits, prefix cancellation and the linear basis all come from this, see [X1](/algo/x1-xor-patterns/) and [L3](/algo/l3-xor-basis/).
- **Number theory where brute force surprisingly passes**: there is a small bound behind it (prime gaps, number of prime factors, the harmonic series, gcd chains), see [N1](/algo/n1-number-theory-facts/).
- **The $10^{18}$-th term of a linear recurrence**: when designing the state, ask "what does one step to the next term need", put all of it in a vector, and it becomes matrix power, see [L1](/algo/l1-linear-algebra/).
- **A $\sum_{i+j=k}$ appears**: it is a convolution; for a difference of indices reverse one side, for indices mod $n$ duplicate one side, see [G1](/algo/g1-convolution-ntt/).

## 5. What to Do When Stuck

> **When stuck: try these in order**
>
> 1. **Go back to small inputs**: work out $n = 1, 2, 3, 4$ by hand, or print a table, and see what the answers look like.
> 2. **Try the five moves one by one**: change what you enumerate, swap sums, expand a condition, count contributions per part, relax "exactly" to "at least".
> 3. **Think backwards**: count the complement, run the operation in reverse, work back from the answer.
> 4. **Look at it differently**: split by bits, look for an invariant, treat the sequence as a polynomial, treat numbers as vectors.
> 5. **Say where you are stuck**: write down the current formula, its complexity, and which step is missing. A teammate often spots the missing move at once.

## Practice

Grouped by move; the note after each says which move it mainly uses.

1. [Luogu P2261 Sum of Remainders](https://www.luogu.com.cn/problem/P2261): $k \bmod i = k - i \lfloor k/i \rfloor$, swap and use divisor blocks (2.2).
2. [Luogu P2158 Honour Guard](https://www.luogu.com.cn/problem/P2158): counting coprime pairs (2.3).
3. [Luogu P2398 GCD SUM](https://www.luogu.com.cn/problem/P2398): the $n = m$ case of 2.6.
4. [LC 907 Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/): contribution counting, how many subarrays each element is the minimum of (2.4).
5. [Luogu P1450 Coin Shopping](https://www.luogu.com.cn/problem/P1450): upper bounds by inclusion–exclusion, $2^4$ subsets for four coins (2.3).
6. [Luogu P4859 Nothing to Fear](https://www.luogu.com.cn/problem/P4859): trading exactly for at least, with a DP for the "at least" part (2.5).
