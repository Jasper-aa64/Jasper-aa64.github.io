---
title: "N1: Number Theory Tricks"
date: 2026-12-01
slug: "n1-number-theory-facts"
categories: [Number Theory]
tags: [math, number-theory]
description: "Six small number-theory facts, each giving a small bound: consecutive primes are close (CF 1474B), powers of 10 mod n must cycle (ABC174 C), the number of prime factors is at most log n (CF 1538D), enumerating multiples is a harmonic series (ABC162 E), with a fixed right end the gcd of a range takes only log values (CF 475D), the order divides φ(m) (POJ 3696). For each: why it holds, the signals in a statement, and one example. With practice problems."
weight: 21
math: true
toc: true
---
Many number-theory problems need no Möbius inversion and no sieve: knowing that "some quantity is actually small" is enough for brute force or enumeration to pass.

- **Every fact is an upper bound**: the next prime is not far, remainders cycle within a few steps, there are only a few dozen prime factors, there are only $V \ln V$ multiples in total, a range gcd takes only $\log V$ values, an order can only be a divisor of $\varphi(m)$.
- **The pattern hides the fact in the statement**: a problem never says "the next prime is close"; it asks you to construct a prime, or to find the smallest number up to $10^9$ satisfying something. Recognise which fact applies and the method is mostly settled.
- **This post skips the basic tools of number theory**: exgcd, inverses, Euler's theorem and CRT are in [N2](/algo/n2-congruences-inverses-crt/); linear sieves, divisor blocks and Möbius inversion in [N3](/algo/n3-mobius-inversion/); Du's sieve, Min_25 and Pollard rho in [N4](/algo/n4-large-n-sieves/).

<style>.chroma .line.hl{background:rgba(56,139,253,.15)}</style>

## 1. Six Facts

> The essence of these small facts: each gives a small upper bound, which keeps the number of brute-force or enumeration steps under control.

### 1.1 Consecutive Primes Are Close

**Near $n$ there is roughly one prime every $\ln n$ numbers and the largest gap is only a few hundred, so "try upwards from $n$ one by one until you hit a prime" stops quickly.**

1. **Concrete numbers**
   - **Density**: there are about $n / \ln n$ primes up to $n$; near $10^9$, one in every 21 numbers on average.
   - **Largest gap**: consecutive primes below $10^5$ differ by at most 72, below $10^9$ by at most 282, below $10^{18}$ by at most 1442.
   - **Bertrand's postulate**: there is always a prime between $n$ and $2n$. Construction problems use it to show "the next prime is within some range".
2. **Cost**
   - **Finding the next prime upwards**: the number of tries is the gap, each by trial division; near $10^9$ about $282 \times \sqrt{10^9} \approx 9 \times 10^6$, and usually far less.
3. **Signals in the statement**
   - **"Construct a prime" or "the smallest number satisfying a condition"**: turn the condition into a requirement on primes, then search upwards from the lower bound, see 2.1.
   - **A construction that needs a prime number of things**: build a nearby structure first, then pad up to the next prime, see CF 1178D in the practice list.

### 1.2 Powers of 10 Mod $n$ Must Cycle

**$10^i \bmod n$ takes only $n$ values, so it repeats within $n$ steps and cycles from then on; when $\gcd(10, n) = 1$ it cycles from $i = 0$, i.e. it must come back to 1.**

1. **Why it cycles**
   - **The next remainder depends only on the previous one**: $r_{i+1} = 10 r_i \bmod n$. There are only $n$ remainders, so two of the first $n + 1$ coincide, and from there it repeats.
   - **Coprime means purely periodic**: when $\gcd(10, n) = 1$, 10 is invertible mod $n$, so $r_i$ can be recovered from $r_{i+1}$; the cycle has no "tail" before it, $r_0 = 1$ is itself on the cycle, and the sequence must return to 1.
2. **Relation to repeating decimals**
   - **The period of $1/n$ is the smallest $k$ with $10^k \equiv 1 \pmod n$** (for $n$ coprime to 10): each step of long division has remainder $10^i \bmod n$.
   - **Example**: $1/7 = 0.\overline{142857}$, period 6; $10^i \bmod 7$ runs $3, 2, 6, 4, 5, 1$ and returns to 1 at the 6th step.
3. **Signals in the statement**
   - **Whether a number made of one repeated digit ($7, 77, 777, \dots$) is divisible by $n$**: $\underbrace{d \cdots d}_{k} = d \cdot \dfrac{10^k - 1}{9}$, which reduces to $10^k \equiv 1$. Simulate remainders for small $n$, see 2.2; use the order of 1.6 for large $n$, see 2.6.
   - **Check factors 2 and 5 of $n$ first**: $10^k - 1$ is odd and not a multiple of 5, so such $n$ often have no solution at all.

### 1.3 The Number of Prime Factors Is at Most $\log_2 n$

**Every prime factor is at least 2, so $n$ has at most $\log_2 n$ prime factors counted with multiplicity; distinct prime factors and divisors are also few.**

1. **Bounds on three quantities**
   - **$\Omega(n)$, prime factors with multiplicity**: $\le \log_2 n$, at most 29 below $10^9$ and 59 below $10^{18}$.
   - **$\omega(n)$, distinct prime factors**: the product of the first 9 primes, $223092870$, is below $10^9$ and the 10th pushes it over, so at most 9 below $10^9$; at most 15 below $10^{18}$.
   - **$d(n)$, number of divisors**: at most 1344 below $10^9$ and 103680 below $10^{18}$.
2. **Signals in the statement**
   - **"Divide by a factor greater than 1 each step" happens at most $\Omega(n)$ times**: every step removes at least one prime factor, see 2.3.
   - **Inclusion–exclusion over subsets of prime factors**: only $2^{\omega(n)} \le 2^9 = 512$ subsets.
   - **An $O(\log)$ operation per divisor**: only $d(n)$ times in total, far fewer than $\sqrt n$.

### 1.4 Enumerating Multiples Is a Harmonic Series

**Enumerating all multiples of every $d = 1..V$ takes $V/1 + V/2 + \cdots + V/V \approx V \ln V$ steps in total.**

1. **Concrete numbers**
   - **About $1.2 \times 10^6$ for $V = 10^5$ and $1.4 \times 10^7$ for $V = 10^6$**: up to $10^6$ multiples can be enumerated directly.
2. **"Exactly" by subtracting multiples from large to small**
   - **"The gcd is a multiple of $d$" is easy, "the gcd is exactly $d$" is hard**: the former just needs every number to be a multiple of $d$.
   - **Go from large to small**: $f(d) = g(d) - \sum_{k \ge 2} f(kd)$, where $g(d)$ counts "gcd is a multiple of $d$" and $f(d)$ counts "gcd is exactly $d$". When $f(d)$ is computed every larger multiple is already known, and the subtractions add up to the harmonic series. This is Möbius inversion; N2 will write it as a formula.
3. **Signals in the statement**
   - **Values up to $V \le 10^6$, counting or summing something about gcds, multiples or divisors**: enumerate multiples of each value $d$, see 2.4.

### 1.5 Range gcds Take Only $\log$ Values

**With the right end $r$ fixed, moving the left end leftwards only turns $\gcd(a_l..a_r)$ into one of its divisors, at least halving each time it changes, so there are only $\log_2 V + 1$ distinct values.**

1. **Why**
   - **Adding a number turns the gcd into a divisor of itself**: $\gcd(g, a_l)$ divides $g$.
   - **Each change at least halves it**: a proper divisor of $g$ is at most $g/2$. Starting from at most $V$, it reaches 1 after at most $\log_2 V$ halvings.
   - **Bitwise AND and OR behave the same**: moving the left end leftwards, AND only loses 1 bits and OR only gains them; each bit changes at most once, so there are only $\log V$ values.
2. **How to use it**
   - **Keep a short list per right end**: "gcd value and the number of left ends giving it", at most $\log V$ entries. When the right end moves one step, take the gcd of the new number with every entry and merge equal ones, see 2.5.
   - **gcd is monotone, so binary search or two pointers work**: with the left end fixed, a longer range has a smaller gcd (by divisibility); query range gcds with a sparse table.
3. **Signals in the statement**
   - **Counting, summing, or optimising "the gcd / AND / OR of all subarrays"**.

### 1.6 The Order Divides $\varphi(m)$

**When $\gcd(a, m) = 1$, the smallest positive $k$ with $a^k \equiv 1 \pmod m$ is the order of $a$ mod $m$, and it always divides $\varphi(m)$; for a prime $m = p$ it divides $p - 1$.**

1. **Why**
   - **$a^k \equiv 1$ iff the order $d$ divides $k$**: write $k = qd + r$ with $0 \le r < d$; then $a^k = (a^d)^q a^r \equiv a^r$. Since $r < d$ and $a^r \equiv 1$, $r$ must be 0.
   - **Euler's theorem gives one such $k$**: $a^{\varphi(m)} \equiv 1$, so $d \mid \varphi(m)$.
2. **How to compute it**
   - **Enumerate divisors of $\varphi(m)$ from small to large**: the first with $a^k \equiv 1$ is the order. There are only $d(\varphi(m))$ divisors (1.3), each checked by fast power in $O(\log m)$.
   - **No need to try all of $1..\varphi(m)$**: this is the saving over the direct simulation of 1.2; $m$ up to $10^{10}$ is fine.
3. **Signals in the statement**
   - **"The smallest $k$ such that something to the $k$-th power $\equiv 1$"**: periods of repeating decimals, divisibility of repeated-digit numbers, when $m$ is too large to simulate, see 2.6.

## 2. Six Examples

### 2.1 Searching Upwards for Primes: CF 1474B

**The pattern is "find the smallest number satisfying a condition": first prove that the answer is a product of two primes, then search upwards from the lower bounds using 1.1.**

[CF 1474B Different Divisors](https://codeforces.com/problemset/problem/1474/B)

1. **Statement**

   Given $d$, find the smallest positive integer $a$ with at least 4 divisors such that any two divisors differ by at least $d$.

   - **Input**: first line $t$ ($1 \le t \le 3000$); each test is one line with $d$ ($1 \le d \le 10000$).
   - **Output**: one integer $a$ per test.

   **Input**

   ```text {hl_lines=[2]}
   2
   1
   2
   ```

   **Output**

   ```text {hl_lines=[1]}
   6
   15
   ```

2. **Idea**
   1. **Guess the shape of the answer**: let $p$ be the smallest prime $\ge 1 + d$ and $q$ the smallest prime $\ge p + d$; the answer is $pq$.
   2. **$pq$ is valid**: its divisors are exactly $1, p, q, pq$. Consecutive differences are $p - 1 \ge d$, $q - p \ge d$, $pq - q = q(p - 1) \ge d$.
   3. **Nothing smaller works**: let $a$ be valid and $p'$ its smallest prime factor.
      - **$p' \ge p$**: $p'$ and 1 are both divisors, $p' - 1 \ge d$, and $p'$ is prime.
      - **If $a$ has a second prime factor $q'$**: $q'$ and $p'$ are divisors, $q' \ge p' + d \ge p + d$, and $q'$ is prime, so $q' \ge q$ and $a \ge p' q' \ge pq$.
      - **If $a$ has only one prime factor**: 4 divisors need $a \ge p'^3 \ge p \cdot p^2$. By Bertrand's postulate (1.1) there is a prime between $p + d - 1$ and twice that, so $q \le 2(p + d - 1) \le 4p - 4 \le p^2$ (using $d \le p - 1$), and still $a \ge pq$.
   4. **Samples**:
      - **$d = 1$**: $p = 2$, $q = 3$, $a = 6$.
      - **$d = 2$**: $p = 3$, $q = 5$, $a = 15$.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;

   bool isp(int x) {
       if (x < 2) return false;
       for (int i = 2; i * i <= x; i++)
           if (x % i == 0) return false;
       return true;
   }

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int t;
       cin >> t;
       while (t--) {
           int d;
           cin >> d;
           int p = 1 + d;
           while (!isp(p)) p++;
           int q = p + d;
           while (!isp(q)) q++;
           cout << p * q << '\n';
       }
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $p, q$ are around $2 \times 10^4$, where consecutive primes differ by a few dozen at most; each test tries a few dozen numbers at $O(\sqrt q)$ each.
   - **Why the `while` loops stop quickly**: that is 1.1. The problem does not say so, but it is why searching by brute force is safe.
   - **Use `long long` for $pq$**: about $4 \times 10^8$, which fits in `int`, but make it a habit.

### 2.2 Cycling Remainders: ABC174 C

**The pattern is "the first number made of one repeated digit that is divisible by $K$": for moderate $K$ simulate the remainders; 1.2 says $K$ steps are enough.**

[AtCoder ABC174 C Repsept](https://atcoder.jp/contests/abc174/tasks/abc174_c)

1. **Statement**

   In the sequence $7, 77, 777, \dots$, at which position is the first multiple of $K$? Output $-1$ if there is none.

   - **Input**: one line $K$ ($1 \le K \le 10^6$).
   - **Output**: one integer.

   **Samples** (three in the original, one line $K$ each)

   - **`101`**: output `4`. None of $7, 77, 777$ is a multiple of 101, but $7777$ is.
   - **`2`**: output `-1`. Every term is odd.
   - **`999983`**: output `999982`.

2. **Idea**
   1. **Keep only the remainder**: term $i + 1$ is term $i$ times 10 plus 7, so the remainders satisfy $r_{i+1} = (10 r_i + 7) \bmod K$; no big numbers needed.
   2. **At most $K$ steps**: there are only $K$ remainders; if 0 does not appear in $K$ steps, the sequence only revisits remainders already seen and never reaches 0, so output $-1$.
   3. **When there is no solution**: term $i$ is $7 \cdot \dfrac{10^i - 1}{9}$. If $K$ has a factor 2 or 5, this number is odd and ends in 7, so no solution. If $K$ is coprime to 10, then by 1.2 $10^i$ mod $9K$ returns to 1 and that term is a multiple of $K$. The code needs no special case: simulating $K$ steps gives $-1$ by itself.
   4. **Sample 1 through 1.2**: $10^2 = 100 \equiv -1 \pmod{101}$, so $10^4 \equiv 1$ and term 4 is the first.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;

   signed main() {
       int k;
       cin >> k;
       int r = 0;
       for (int i = 1; i <= k; i++) {
           r = (r * 10 + 7) % k;
           if (r == 0) {
               cout << i << '\n';
               return 0;
           }
       }
       cout << -1 << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(K)$.
   - **The loop bound must be $K$**: sample 3's answer is $K - 1$; a smaller bound fails.
   - **For $K$ up to $10^9$ simulation no longer works**: use the order of 1.6, see 2.6.

### 2.3 Counting Prime Factors: CF 1538D

**The pattern is "remove a factor each step, can it be done in exactly $k$ steps": the maximum number of steps is $\Omega(a) + \Omega(b)$ from 1.3.**

[CF 1538D Another Problem About Dividing Numbers](https://codeforces.com/problemset/problem/1538/D)

1. **Statement**

   Given $a, b, k$. Each step picks $a$ or $b$ and divides it by one of its divisors greater than 1. Can $a = b$ after exactly $k$ steps?

   - **Input**: first line $t$ ($1 \le t \le 10^4$); each test one line $a, b, k$ ($1 \le a, b, k \le 10^9$).
   - **Output**: YES or NO per test.

   **Input**

   ```text {hl_lines=[2,4,6,8]}
   8
   36 48 2
   36 48 3
   36 48 4
   2 8 1
   2 8 2
   1000000000 1000000000 1000000000
   1 2 1
   2 2 1
   ```

   **Output**

   ```text {hl_lines=[1,3,5,7]}
   YES
   YES
   YES
   YES
   YES
   NO
   YES
   NO
   ```

2. **Idea**
   1. **At most $\Omega(a) + \Omega(b)$ steps**: each step removes at least one prime factor, and dividing both down to 1 takes at most that many.
   2. **For $k \ge 2$, every count from 2 to $\Omega(a) + \Omega(b)$ is achievable**: divide both down to 1. $a$ uses $i$ steps and $b$ uses $k - i$, and each side's count can be anything from 1 to its $\Omega$ (dividing several prime factors at once saves steps). If $a = 1$, $a$ uses 0 steps and $b$ takes all.
   3. **$k = 1$ separately**: one side is divided once, which needs $a \ne b$ and one dividing the other. If $a = b$, one step makes them unequal.
   4. **Samples**:
      - **`36 48 4`**: $36 = 2^2 3^2$, $48 = 2^4 \cdot 3$, $\Omega$ sum $4 + 5 = 9 \ge 4$, YES.
      - **`1000000000 1000000000 1000000000`**: $10^9 = 2^9 5^9$, $\Omega$ sum 36, far below $k$, NO.
      - **`2 2 1`**: $a = b$ and $k = 1$, NO.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;

   vector<int> pr;

   int omega(int x) {
       int c = 0;
       for (int p : pr) {
           if (p * p > x) break;
           while (x % p == 0) {
               x /= p;
               c++;
           }
       }
       if (x > 1) c++;
       return c;
   }

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int N = 31623;
       vector<bool> np(N + 1);
       for (int i = 2; i <= N; i++) {
           if (np[i]) continue;
           pr.push_back(i);
           for (int j = i * i; j <= N; j += i) np[j] = true;
       }
       int t;
       cin >> t;
       while (t--) {
           int a, b, k;
           cin >> a >> b >> k;
           if (k == 1) {
               if (a != b && (a % b == 0 || b % a == 0)) cout << "YES\n";
               else cout << "NO\n";
           } else {
               if (k <= omega(a) + omega(b)) cout << "YES\n";
               else cout << "NO\n";
           }
       }
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: about 3400 primes below $\sqrt{10^9}$, two factorisations per test, about $10^4 \times 2 \times 3400 \approx 7 \times 10^7$.
   - **Sieve first, then trial-divide**: trial division up to $\sqrt{10^9}$ directly is $10^4 \times 2 \times 31623 \approx 6 \times 10^8$, likely too slow.
   - **Huge $k$ is simply NO**: the $\Omega$ sum is at most $2 \times 29 = 58$; the comparison in the code already covers it.

### 2.4 Exactly $d$ by Enumerating Multiples: ABC162 E

**The pattern is "sum the gcd over all sequences": classify by the gcd value $d$, and use 1.4 to subtract multiples from large to small to count "exactly $d$".**

[AtCoder ABC162 E Sum of gcd of Tuples (Hard)](https://atcoder.jp/contests/abc162/tasks/abc162_e)

1. **Statement**

   There are $K^N$ sequences of length $N$ with entries in $1..K$; find the sum of $\gcd(A_1, \dots, A_N)$ over all of them, mod $10^9 + 7$.

   - **Input**: one line $N, K$ ($2 \le N \le 10^5$, $1 \le K \le 10^5$).
   - **Output**: one integer.

   **Samples** (three in the original, one line $N, K$ each)

   - **`3 2`**: output `9`. Of the 8 sequences only $(2, 2, 2)$ has gcd 2, the rest gcd 1, $7 + 2 = 9$.
   - **`3 200`**: output `10813692`.
   - **`100000 100000`**: output `742202979`.

2. **Idea**
   1. **Classify by gcd**: answer $= \sum_{d=1}^{K} d \cdot f(d)$, where $f(d)$ counts sequences with gcd exactly $d$.
   2. **"A multiple of $d$" is easy**: the gcd is a multiple of $d$ iff every entry is. There are $\lfloor K/d \rfloor$ multiples in $1..K$, so $\lfloor K/d \rfloor^N$ such sequences.
   3. **Subtract larger multiples**: a gcd that is a multiple of $d$ is exactly $d$ or exactly $2d, 3d, \dots$, so $f(d) = \lfloor K/d \rfloor^N - \sum_{k \ge 2} f(kd)$. Going from $d = K$ down, every $f(kd)$ needed is already known.
   4. **Sample 1**: $f(2) = 1^3 = 1$, $f(1) = 2^3 - f(2) = 7$, answer $1 \cdot 7 + 2 \cdot 1 = 9$.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;
   const int M = 1e9 + 7;

   int qp(int a, int e) {
       int r = 1;
       a %= M;
       while (e) {
           if (e & 1) r = r * a % M;
           a = a * a % M;
           e >>= 1;
       }
       return r;
   }

   signed main() {
       int n, k;
       cin >> n >> k;
       vector<int> f(k + 1);
       int ans = 0;
       for (int d = k; d >= 1; d--) {
           f[d] = qp(k / d, n);
           for (int j = 2 * d; j <= k; j += d) f[d] = (f[d] - f[j] + M) % M;
           ans = (ans + d * f[d]) % M;
       }
       cout << ans << '\n';
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: subtracting multiples $O(K \ln K)$, fast powers $O(K \log N)$.
   - **Add $M$ before reducing after a subtraction**: $f$ holds values mod $M$, and a difference can be negative.
   - **Only from large to small**: $f(d)$ needs every $f(kd)$; in the other order they are still 0.

### 2.5 Counting Range gcds: CF 475D

**The pattern is "for each query $x$, how many subarrays have gcd exactly $x$": with 1.5, keep a list of at most $\log V$ entries per right end and tally the gcds of all subarrays by value.**

[CF 475D CGCDSSQ](https://codeforces.com/problemset/problem/475/D)

1. **Statement**

   An array of length $n$ and $q$ queries; each gives $x$ and asks for the number of pairs $(l, r)$ with $\gcd(a_l, \dots, a_r) = x$.

   - **Input**: first line $n$ ($1 \le n \le 10^5$), second line $a_1..a_n$ ($1 \le a_i \le 10^9$), third line $q$ ($1 \le q \le 3 \times 10^5$), then $q$ lines with one $x$ each ($1 \le x \le 10^9$).
   - **Output**: one line per query.

   **Sample 1 input**

   ```text
   3
   2 6 3
   5
   1
   2
   3
   4
   6
   ```

   **Sample 1 output**

   ```text
   1
   2
   2
   0
   1
   ```

   **Sample 2 input**

   ```text
   7
   10 20 3 15 1000 60 16
   10
   1
   2
   3
   4
   5
   6
   10
   20
   60
   1000
   ```

   **Sample 2 output**

   ```text
   14
   0
   2
   2
   2
   0
   2
   2
   1
   1
   ```

2. **Idea**
   1. **There are $n^2/2$ subarrays but few gcd values**: with the right end $r$ fixed, all subarrays ending at $r$ have only $\log V$ distinct gcds (1.5).
   2. **From the list of $r - 1$ to the list of $r$**: a subarray ending at $r$ is either just $a_r$, or a subarray ending at $r - 1$ extended by $a_r$. So the new list is $(a_r, 1)$ plus every old entry $(g, c)$ turned into $(\gcd(g, a_r), c)$.
   3. **Equal entries are adjacent, merge them**: the list is ordered by left end from right to left and the gcds form a divisibility chain, so equal values are adjacent; comparing with the last entry is enough, and the list never exceeds $\log V$ entries.
   4. **Add every right end's list to a global table**: `tot[g] += c`, and answer queries by lookup.
   5. **Sample 1**:
      - **$r = 1$**: list $(2, 1)$.
      - **$r = 2$**: $(6, 1)$, and the old $(2, 1)$ becomes $(\gcd(2, 6), 1) = (2, 1)$; list $(6, 1), (2, 1)$.
      - **$r = 3$**: $(3, 1)$, and the two old entries become $(3, 1)$ and $(1, 1)$; the first merges with $(3, 1)$; list $(3, 2), (1, 1)$.
      - **Table**: 1 appears once, 2 twice, 3 twice, 6 once, matching the sample output.

   ```cpp
   #include <bits/stdc++.h>
   #define int long long
   using namespace std;

   signed main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       int n;
       cin >> n;
       map<int, int> tot;
       vector<pair<int, int>> cur;
       for (int i = 0; i < n; i++) {
           int x;
           cin >> x;
           vector<pair<int, int>> nxt;
           nxt.push_back({x, 1});
           for (auto [g, c] : cur) {
               int h = __gcd(g, x);
               if (nxt.back().first == h) nxt.back().second += c;
               else nxt.push_back({h, c});
           }
           for (auto [g, c] : nxt) tot[g] += c;
           cur = nxt;
       }
       int q;
       cin >> q;
       while (q--) {
           int x;
           cin >> x;
           if (tot.count(x)) cout << tot[x] << '\n';
           else cout << 0 << '\n';
       }
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $O(n \log V \cdot (\log V + \log n))$: the first $\log V$ is the list length, the rest is the gcd and the `map` lookup.
   - **Answers need `long long`**: up to about $5 \times 10^9$ subarrays.
   - **Do not query with `tot[x]` directly**: a miss inserts a 0 into the `map`, and $3 \times 10^5$ queries make it big and slow.

### 2.6 The Order: POJ 3696

**The pattern is "the shortest number made of one repeated digit that is divisible by $L$", but $L$ goes up to $2 \times 10^9$ and cannot be simulated as in 2.2: turn it into $10^x \equiv 1 \pmod m$ and, by 1.6, try only the divisors of $\varphi(m)$.**

[POJ 3696 The Luckiest number](http://poj.org/problem?id=3696)

1. **Statement**

   Given $L$, find the number of digits of the smallest positive multiple of $L$ made only of the digit 8. Output 0 if none exists.

   - **Input**: several tests, one line $L$ each ($1 \le L \le 2 \times 10^9$), ending with a line 0.
   - **Output**: one line `Case i: answer` per test, $i$ from 1.

   **Input**

   ```text {hl_lines=[1,3]}
   8
   11
   16
   0
   ```

   **Output**

   ```text {hl_lines=[1,3]}
   Case 1: 1
   Case 2: 2
   Case 3: 0
   ```

2. **Idea**
   1. **Write it as a formula**: $x$ eights are $8 \cdot \dfrac{10^x - 1}{9}$. It is a multiple of $L$ iff $9L \mid 8(10^x - 1)$.
   2. **Cancel the 8**: let $g = \gcd(L, 8)$ (9 and 8 are coprime, so $\gcd(9L, 8) = g$); the condition becomes $m \mid 10^x - 1$ with $m = 9L/g$. So we want the smallest $x$ with $10^x \equiv 1 \pmod m$, the order of 10 mod $m$.
   3. **Not coprime means no solution**: $10^x - 1$ is odd and not a multiple of 5, so if $m$ has a factor 2 or 5 it cannot divide it; output 0.
   4. **When coprime the order divides $\varphi(m)$**: compute $\varphi(m)$ and enumerate its divisors $i$ from small to large; the first with $10^i \equiv 1 \pmod m$ is the answer. Enumerate up to $\sqrt{\varphi(m)}$, trying both $i$ and $\varphi(m)/i$.
   5. **Samples**:
      - **$L = 8$**: $m = 9 \cdot 8 / 8 = 9$, $10 \equiv 1 \pmod 9$, answer 1.
      - **$L = 11$**: $m = 99$, $10 \not\equiv 1$, $100 \equiv 1 \pmod{99}$, answer 2.
      - **$L = 16$**: $m = 9 \cdot 16 / 8 = 18$, even, answer 0.

   ```cpp
   #include <iostream>
   #include <algorithm>
   #define int long long
   using namespace std;

   int mul(int a, int b, int m) {
       int r = 0;
       a %= m;
       while (b) {
           if (b & 1) r = (r + a) % m;
           a = a * 2 % m;
           b >>= 1;
       }
       return r;
   }

   int qp(int a, int e, int m) {
       int r = 1;
       a %= m;
       while (e) {
           if (e & 1) r = mul(r, a, m);
           a = mul(a, a, m);
           e >>= 1;
       }
       return r;
   }

   int phi(int n) {
       int r = n;
       for (int i = 2; i * i <= n; i++) {
           if (n % i) continue;
           r = r / i * (i - 1);
           while (n % i == 0) n /= i;
       }
       if (n > 1) r = r / n * (n - 1);
       return r;
   }

   signed main() {
       int L, cs = 0;
       while (cin >> L && L) {
           cs++;
           int m = 9 * L / __gcd(L, 8LL);
           int ans = 0;
           if (__gcd(m, 10LL) == 1) {
               int f = phi(m);
               ans = f;
               for (int i = 1; i * i <= f; i++) {
                   if (f % i) continue;
                   if (qp(10, i, m) == 1) {
                       ans = i;
                       break;
                   }
                   if (qp(10, f / i, m) == 1) ans = min(ans, f / i);
               }
           }
           cout << "Case " << cs << ": " << ans << '\n';
       }
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: $m \le 1.8 \times 10^{10}$; computing $\varphi$ and enumerating divisors are $O(\sqrt m) \approx 1.3 \times 10^5$; there are at most a few thousand divisors, each a fast power in $O(\log^2 m)$.
   - **Multiplication overflows**: with $m$ up to $1.8 \times 10^{10}$ a product of two remainders reaches $3 \times 10^{20}$, beyond `long long`. POJ does not support `__int128`, hence the addition-based `mul`; elsewhere use `(__int128)a * b % m`.
   - **POJ does not support `bits/stdc++.h`**: list the headers separately.
   - **Stop as soon as a small $i$ hits**: every $\varphi(m)/i'$ tried before is at least $\sqrt{\varphi(m)} \ge i$, so the first hit $i$ is the smallest.
   - **Another way to compute the order**: start from $x = \varphi(m)$ and, for each prime factor $q$ of $\varphi(m)$, set $x \gets x/q$ while $q \mid x$ and $10^{x/q} \equiv 1$. This rests on 1.6, item 1: the $k$ with $10^k \equiv 1$ are exactly the multiples of the order.

## Practice

The note after each problem says which section it uses.

**Required**

1. [CF 1474B Different Divisors](https://codeforces.com/problemset/problem/1474/B): 2.1.
2. [AtCoder ABC174 C Repsept](https://atcoder.jp/contests/abc174/tasks/abc174_c): 2.2.
3. [CF 1538D Another Problem About Dividing Numbers](https://codeforces.com/problemset/problem/1538/D): 2.3.
4. [AtCoder ABC162 E Sum of gcd of Tuples (Hard)](https://atcoder.jp/contests/abc162/tasks/abc162_e): 2.4.
5. [CF 475D CGCDSSQ](https://codeforces.com/problemset/problem/475/D): 2.5.
6. [POJ 3696 The Luckiest number](http://poj.org/problem?id=3696): 2.6.

**Optional**

7. [CF 1178D Prime Graph](https://codeforces.com/problemset/problem/1178/D): 1.1. Start with a cycle on $n$ vertices ($n$ edges, every degree 2), then add edges $i$–$i + n/2$, each raising two degrees to 3, until the edge count is prime. The next prime is at most $n + n/2$, so there are enough edges to add.
8. [Luogu P2398 GCD SUM](https://www.luogu.com.cn/problem/P2398): 1.4, compute $\sum_{i,j \le n} \gcd(i, j)$ by subtracting multiples from large to small as in 2.4, with $g(d) = \lfloor n/d \rfloor^2$.
9. [CF 1548B Integers Have Friends](https://codeforces.com/problemset/problem/1548/B): 1.5. Being congruent mod $m$ means consecutive differences are multiples of $m$, so the task becomes the longest subarray of the difference array with gcd greater than 1, by gcd monotonicity with two pointers or a sparse table.

## Related Posts

- The $10^k \equiv 1$ of 1.2 and 1.6 rests on Euler's theorem $a^{\varphi(m)} \equiv 1$; the order of 1.6 is also the concept behind the primitive roots used by NTT, see [G1](/algo/g1-convolution-ntt/) 1.2.
- Subtracting multiples from large to small in 1.4 is Möbius inversion written directly over values; [N3](/algo/n3-mobius-inversion/) 1.3 writes it as a formula with $\mu$. The gcd sum of [C0](/algo/c0-contest-math-overview/) 2.6 can also be done this way.
- The monotonicity of range gcds in 1.5 belongs with the two pointers and binary search of A1: a quantity that changes monotonically as the range grows lets you move the ends.
- The $\log V$ values of AND and OR in 1.5 have the same cause as the bit independence in [X1](/algo/x1-xor-patterns/) 1.2: each bit changes at most once.
