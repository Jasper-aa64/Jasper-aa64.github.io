---
title: "N1：数论 trick"
date: 2026-12-01
slug: "n1-number-theory-facts"
categories: [Number Theory]
tags: [math, number-theory]
description: "六条数论小结论，每条给出一个很小的上界：相邻质数离得近（CF 1474B）、10 的幂模 n 一定循环（ABC174 C）、质因子个数不超过 log n（CF 1538D）、枚举倍数是调和级数（ABC162 E）、固定右端点的区间 gcd 只有 log 种（CF 475D）、阶整除 φ(m)（POJ 3696）。每条讲为什么成立、题面上的信号和一道例题。附练习。"
weight: 21
math: true
toc: true
---
很多数论题不用莫反、不用筛，只要知道一个“某个量其实很小”的结论，暴力或枚举就能过：

- **结论给的都是上界**：下一个质数不远、余数几步之内就循环、质因子只有几十个、倍数一共只有 $V \ln V$ 个、区间 gcd 只有 $\log V$ 种、阶只能是 $\varphi(m)$ 的约数。
- **考法是把它藏在题面里**：题目不会说“下一个质数很近”，只会让你构造一个质数、或者在 $10^9$ 范围内找最小的满足条件的数。认出该用哪条结论，做法基本就定了。
- **这篇不讲数论的基础工具**：exgcd、逆元、欧拉定理、CRT 见 [N2](/zh/algo/n2-congruences-inverses-crt/)，线性筛、数论分块、莫比乌斯反演见 [N3](/zh/algo/n3-mobius-inversion/)，杜教筛、min_25、Pollard rho 见 [N4](/zh/algo/n4-large-n-sieves/)。

<style>.chroma .line.hl{background:rgba(56,139,253,.15)}</style>

## 1. 六条结论

> 数论小结论的本质：给出一个很小的上界，让暴力或枚举的次数变得可控。

### 1.1 相邻质数离得近

**$n$ 附近大约每 $\ln n$ 个数就有一个质数，最大的间隔也只有几百，所以“从 $n$ 往上一个一个试，直到碰到质数”很快就停。**

1. **具体数字**
   - **密度**：$n$ 以内约有 $n / \ln n$ 个质数，$10^9$ 附近平均每 21 个数一个。
   - **最大间隔**：$10^5$ 以内相邻质数最多差 72，$10^9$ 以内最多差 282，$10^{18}$ 以内最多差 1442。
   - **Bertrand 定理**：$n$ 和 $2n$ 之间一定有质数。构造题里常用它说明“下一个质数不超过某个范围”。
2. **代价**
   - **往上找一个质数**：试的个数是间隔，每个用试除判，$10^9$ 附近约 $282 \times \sqrt{10^9} \approx 9 \times 10^6$，通常远到不了这个数。
3. **题面信号**
   - **要“构造一个质数”或“最小的满足条件的数”**：先把条件化成对质数的要求，再从下界往上找，见 2.1。
   - **构造题要凑出一个质数个东西**：先造一个接近的结构，再补到下一个质数，见练习的 CF 1178D。

### 1.2 10 的幂模 $n$ 一定循环

**$10^i \bmod n$ 只有 $n$ 种取值，所以至多 $n$ 步就重复，之后一直循环；$\gcd(10, n) = 1$ 时它从 $i = 0$ 就开始循环，也就是一定会回到 1。**

1. **为什么会循环**
   - **下一个余数只由上一个余数决定**：$r_{i+1} = 10 r_i \bmod n$。余数只有 $n$ 种，所以前 $n + 1$ 个里一定有两个相同，从那里开始就重复。
   - **互质时是纯循环**：$\gcd(10, n) = 1$ 时 10 模 $n$ 有逆元，能从 $r_{i+1}$ 倒推回 $r_i$，所以循环不会有“前面一段不在环上”的尾巴，$r_0 = 1$ 本身就在环上，一定会回到 1。
2. **和小数循环节的关系**
   - **$1/n$ 的循环节长度就是最小的 $k$ 使 $10^k \equiv 1 \pmod n$**（$n$ 和 10 互质时）：长除法每一步的余数就是 $10^i \bmod n$。
   - **例子**：$1/7 = 0.\overline{142857}$，循环节 6；$10^i \bmod 7$ 依次是 $3, 2, 6, 4, 5, 1$，第 6 次回到 1。
3. **题面信号**
   - **“由同一个数字组成的数”（$7, 77, 777, \dots$）能不能被 $n$ 整除**：$\underbrace{d \cdots d}_{k} = d \cdot \dfrac{10^k - 1}{9}$，归结到 $10^k \equiv 1$。$n$ 小时直接模拟余数，见 2.2；$n$ 大时用 1.6 的阶，见 2.6。
   - **含因子 2 或 5 的 $n$ 先单独判**：$10^k - 1$ 是奇数且不是 5 的倍数，所以这类 $n$ 常常直接无解。

### 1.3 质因子个数不超过 $\log_2 n$

**每个质因子至少是 2，所以 $n$ 的质因子（带重数）最多 $\log_2 n$ 个；不同的质因子和约数个数也都很少。**

1. **三个量的上界**
   - **$\Omega(n)$，带重数的质因子个数**：$\le \log_2 n$，$10^9$ 以内不超过 29，$10^{18}$ 以内不超过 59。
   - **$\omega(n)$，不同质因子个数**：前 9 个质数之积 $223092870 < 10^9$，乘上第 10 个就超了，所以 $10^9$ 以内不超过 9；$10^{18}$ 以内不超过 15。
   - **$d(n)$，约数个数**：$10^9$ 以内最多 1344，$10^{18}$ 以内最多 103680。
2. **题面信号**
   - **“每次除以一个大于 1 的因子”最多做 $\Omega(n)$ 次**：每次至少去掉一个质因子，见 2.3。
   - **对质因子的子集容斥**：只有 $2^{\omega(n)} \le 2^9 = 512$ 个子集。
   - **对每个约数做一次 $O(\log)$ 的事**：总共只有 $d(n)$ 次，比 $\sqrt n$ 少得多。

### 1.4 枚举倍数是调和级数

**对每个 $d = 1..V$ 枚举它的所有倍数，总次数是 $V/1 + V/2 + \cdots + V/V \approx V \ln V$。**

1. **具体数字**
   - **$V = 10^5$ 约 $1.2 \times 10^6$ 次，$V = 10^6$ 约 $1.4 \times 10^7$ 次**：值域到 $10^6$ 都能直接枚举倍数。
2. **“恰好”从大到小减倍数**
   - **“gcd 是 $d$ 的倍数”好算，“gcd 恰好是 $d$”难算**：前者只要每个数都是 $d$ 的倍数。
   - **从大到小算**：$f(d) = g(d) - \sum_{k \ge 2} f(kd)$，其中 $g(d)$ 是“gcd 是 $d$ 的倍数”的个数，$f(d)$ 是“gcd 恰好是 $d$”的个数。算 $f(d)$ 时比它大的倍数都已经算好，减掉的次数正是调和级数。这一步就是莫比乌斯反演，N2 再讲成公式。
3. **题面信号**
   - **值域 $V \le 10^6$，问 gcd、倍数、约数的计数或求和**：按值 $d$ 枚举倍数，见 2.4。

### 1.5 区间 gcd 只有 $\log$ 种

**固定右端点 $r$，左端点往左移时 $\gcd(a_l..a_r)$ 只会变成自己的约数，每变一次至少减半，所以只有 $\log_2 V + 1$ 种不同的值。**

1. **为什么**
   - **多加一个数，gcd 变成原来的约数**：$\gcd(g, a_l)$ 整除 $g$。
   - **变了就至少减半**：$g$ 的真约数不超过 $g/2$。从最大 $V$ 开始，最多减半 $\log_2 V$ 次就到 1。
   - **按位与、按位或同理**：左端点左移，与只会去掉 1、或只会添上 1，每一位最多变一次，也只有 $\log V$ 种值。
2. **怎么用**
   - **对每个右端点维护一个短列表**：存“gcd 值和取到这个值的左端点个数”，最多 $\log V$ 项。右端点右移一格时，用新数和列表里每一项求 gcd，再合并相等的项，见 2.5。
   - **gcd 有单调性，能二分或双指针**：左端点固定时，区间越长 gcd 越小（整除意义上），配 ST 表查区间 gcd。
3. **题面信号**
   - **“所有子区间的 gcd / 与 / 或”的计数、求和、求最值**。

### 1.6 阶整除 $\varphi(m)$

**$\gcd(a, m) = 1$ 时，使 $a^k \equiv 1 \pmod m$ 的最小正整数 $k$ 叫 $a$ 模 $m$ 的阶，它一定整除 $\varphi(m)$；$m$ 是质数 $p$ 时就整除 $p - 1$。**

1. **为什么**
   - **$a^k \equiv 1$ 当且仅当阶 $d$ 整除 $k$**：把 $k$ 写成 $qd + r$（$0 \le r < d$），$a^k = (a^d)^q a^r \equiv a^r$。$r$ 比 $d$ 小又能让 $a^r \equiv 1$，只能 $r = 0$。
   - **欧拉定理给出一个这样的 $k$**：$a^{\varphi(m)} \equiv 1$，所以 $d \mid \varphi(m)$。
2. **怎么求**
   - **枚举 $\varphi(m)$ 的约数，从小到大试**：第一个满足 $a^k \equiv 1$ 的就是阶。约数只有 $d(\varphi(m))$ 个（1.3），每个用快速幂 $O(\log m)$。
   - **不用试遍 $1..\varphi(m)$**：这是和 1.2 的直接模拟相比省下来的地方，$m$ 到 $10^{10}$ 也能做。
3. **题面信号**
   - **“最小的 $k$ 使某个数的 $k$ 次方 $\equiv 1$”**：循环节长度、由同一个数字组成的数整除，$m$ 大到不能模拟时用它，见 2.6。

## 2. 六道例题

### 2.1 往上找质数：CF 1474B

**考法是“求满足条件的最小数”：先证明答案的形状是两个质数之积，再用 1.1 从下界往上找质数。**

[CF 1474B Different Divisors](https://codeforces.com/problemset/problem/1474/B)

1. **题面**

   给 $d$，求最小的正整数 $a$，使 $a$ 至少有 4 个约数，且任意两个约数的差至少是 $d$。

   - **输入**：第一行 $t$（$1 \le t \le 3000$），每组一行 $d$（$1 \le d \le 10000$）。
   - **输出**：每组一个整数 $a$。

   **输入**

   ```text {hl_lines=[2]}
   2
   1
   2
   ```

   **输出**

   ```text {hl_lines=[1]}
   6
   15
   ```

2. **思路**
   1. **猜答案的形状**：设 $p$ 是不小于 $1 + d$ 的最小质数，$q$ 是不小于 $p + d$ 的最小质数，答案是 $pq$。
   2. **$pq$ 合法**：约数恰好是 $1, p, q, pq$。相邻的差依次是 $p - 1 \ge d$、$q - p \ge d$、$pq - q = q(p - 1) \ge d$。
   3. **没有更小的**：设 $a$ 合法，$p'$ 是它最小的质因子。
      - **$p' \ge p$**：$p'$ 和 1 都是约数，差 $p' - 1 \ge d$，$p'$ 又是质数。
      - **$a$ 有第二种质因子 $q'$ 时**：$q'$ 和 $p'$ 都是约数，$q' \ge p' + d \ge p + d$，$q'$ 又是质数，所以 $q' \ge q$，$a \ge p' q' \ge pq$。
      - **$a$ 只有一种质因子时**：要 4 个约数就得 $a \ge p'^3 \ge p \cdot p^2$。由 1.1 的 Bertrand 定理，$p + d - 1$ 到它的 2 倍之间有质数，所以 $q \le 2(p + d - 1) \le 4p - 4 \le p^2$（用到 $d \le p - 1$），仍然 $a \ge pq$。
   4. **样例**：
      - **$d = 1$**：$p = 2$、$q = 3$，$a = 6$。
      - **$d = 2$**：$p = 3$、$q = 5$，$a = 15$。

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

3. **复杂度和坑**
   - **复杂度**：$p, q \le 2 \times 10^4$ 左右，这个范围相邻质数最多差几十，每组试几十个数、每个 $O(\sqrt q)$。
   - **为什么 `while` 一定很快停**：就是 1.1。题目没说，但这是这道题敢暴力找的依据。
   - **$pq$ 用 `long long`**：约 $4 \times 10^8$，`int` 刚好够，但养成习惯。

### 2.2 余数循环：ABC174 C

**考法是“由同一个数字组成的数，第一个被 $K$ 整除的是第几个”：$K$ 不大时直接模拟余数，靠 1.2 知道最多 $K$ 步。**

[AtCoder ABC174 C Repsept](https://atcoder.jp/contests/abc174/tasks/abc174_c)

1. **题面**

   数列 $7, 77, 777, \dots$ 里，第一个是 $K$ 的倍数的是第几项？没有输出 $-1$。

   - **输入**：一行 $K$（$1 \le K \le 10^6$）。
   - **输出**：一个整数。

   **样例**（原题三组，每组一行 $K$）

   - **`101`**：输出 `4`。$7, 77, 777$ 都不是 101 的倍数，$7777$ 是。
   - **`2`**：输出 `-1`。数列里全是奇数。
   - **`999983`**：输出 `999982`。

2. **思路**
   1. **只记余数**：第 $i + 1$ 项是第 $i$ 项乘 10 加 7，所以余数也满足 $r_{i+1} = (10 r_i + 7) \bmod K$，不用存大数。
   2. **最多 $K$ 步**：余数只有 $K$ 种，$K$ 步内不出现 0，之后就只会在已经出现过的余数里循环，再也不会出现 0，可以输出 $-1$。
   3. **什么时候无解**：第 $i$ 项是 $7 \cdot \dfrac{10^i - 1}{9}$。$K$ 含因子 2 或 5 时，这个数是奇数、末位是 7，一定无解。$K$ 和 10 互质时，由 1.2，$10^i$ 模 $9K$ 会回到 1，那一项就是 $K$ 的倍数，一定有解。代码不用单独判，模拟 $K$ 步自然得到 $-1$。
   4. **样例 1 用 1.2 看**：$10^2 = 100 \equiv -1 \pmod{101}$，所以 $10^4 \equiv 1$，第 4 项是第一个。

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

3. **复杂度和坑**
   - **复杂度**：$O(K)$。
   - **循环上界写 $K$**：样例 3 的答案是 $K - 1$，上界写小了会错。
   - **$K$ 到 $10^9$ 就不能模拟了**：那时要用 1.6 的阶，见 2.6。

### 2.3 质因子个数：CF 1538D

**考法是“每次除掉一个因子，问恰好 $k$ 步能不能做到”：最多能做的步数就是 1.3 的 $\Omega(a) + \Omega(b)$。**

[CF 1538D Another Problem About Dividing Numbers](https://codeforces.com/problemset/problem/1538/D)

1. **题面**

   给 $a, b, k$。每步选 $a$ 或 $b$ 之一，除以它的一个大于 1 的约数。问能否恰好 $k$ 步后 $a = b$。

   - **输入**：第一行 $t$（$1 \le t \le 10^4$），每组一行 $a, b, k$（$1 \le a, b, k \le 10^9$）。
   - **输出**：每组 YES 或 NO。

   **输入**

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

   **输出**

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

2. **思路**
   1. **最多 $\Omega(a) + \Omega(b)$ 步**：每步至少去掉一个质因子，两边都除到 1 时最多走这么多步。
   2. **$k \ge 2$ 时，$2$ 到 $\Omega(a) + \Omega(b)$ 之间的步数都能做到**：两边都除到 1。$a$ 用 $i$ 步、$b$ 用 $k - i$ 步，每边的步数可以在 1 到它的 $\Omega$ 之间随便取（一次多除几个质因子就能少走几步）。$a = 1$ 时 $a$ 那边是 0 步，全给 $b$ 也行。
   3. **$k = 1$ 单独判**：只动一边一次，要 $a \ne b$ 且一个整除另一个。$a = b$ 时动一次反而不等了。
   4. **样例**：
      - **`36 48 4`**：$36 = 2^2 3^2$、$48 = 2^4 \cdot 3$，$\Omega$ 之和 $4 + 5 = 9 \ge 4$，YES。
      - **`1000000000 1000000000 1000000000`**：$10^9 = 2^9 5^9$，$\Omega$ 之和 36，远小于 $k$，NO。
      - **`2 2 1`**：$a = b$ 且 $k = 1$，NO。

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

3. **复杂度和坑**
   - **复杂度**：$\sqrt{10^9}$ 以内约 3400 个质数，每组分解两个数，共约 $10^4 \times 2 \times 3400 \approx 7 \times 10^7$。
   - **先筛质数再试除**：直接试除到 $\sqrt{10^9}$ 是 $10^4 \times 2 \times 31623 \approx 6 \times 10^8$，容易超时。
   - **$k$ 很大直接 NO**：$\Omega$ 之和不超过 $2 \times 29 = 58$，$k$ 比它大一定不行，代码里的比较已经包含了。

### 2.4 枚举倍数求恰好：ABC162 E

**考法是“对所有序列求 gcd 的和”：按 gcd 的值 $d$ 分类，用 1.4 从大到小减倍数求“恰好是 $d$”的个数。**

[AtCoder ABC162 E Sum of gcd of Tuples (Hard)](https://atcoder.jp/contests/abc162/tasks/abc162_e)

1. **题面**

   长为 $N$、每个元素在 $1..K$ 之间的序列共 $K^N$ 个，求所有序列的 $\gcd(A_1, \dots, A_N)$ 之和，模 $10^9 + 7$。

   - **输入**：一行 $N, K$（$2 \le N \le 10^5$，$1 \le K \le 10^5$）。
   - **输出**：一个整数。

   **样例**（原题三组，每组一行 $N, K$）

   - **`3 2`**：输出 `9`。8 个序列里只有 $(2, 2, 2)$ 的 gcd 是 2，其余是 1，$7 + 2 = 9$。
   - **`3 200`**：输出 `10813692`。
   - **`100000 100000`**：输出 `742202979`。

2. **思路**
   1. **按 gcd 分类**：答案 $= \sum_{d=1}^{K} d \cdot f(d)$，$f(d)$ 是 gcd 恰好为 $d$ 的序列个数。
   2. **“是 $d$ 的倍数”好数**：gcd 是 $d$ 的倍数，等于每个元素都是 $d$ 的倍数。$1..K$ 里有 $\lfloor K/d \rfloor$ 个，所以这样的序列有 $\lfloor K/d \rfloor^N$ 个。
   3. **减掉更大的倍数**：gcd 是 $d$ 的倍数，要么恰好是 $d$，要么恰好是 $2d, 3d, \dots$，所以 $f(d) = \lfloor K/d \rfloor^N - \sum_{k \ge 2} f(kd)$。$d$ 从 $K$ 往下算，用到的 $f(kd)$ 都已经有了。
   4. **样例 1**：$f(2) = 1^3 = 1$，$f(1) = 2^3 - f(2) = 7$，答案 $1 \cdot 7 + 2 \cdot 1 = 9$。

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

3. **复杂度和坑**
   - **复杂度**：减倍数 $O(K \ln K)$，快速幂 $O(K \log N)$。
   - **减法后加 $M$ 再取模**：$f$ 存的是模意义下的值，相减可能是负数。
   - **只能从大到小**：算 $f(d)$ 时要用到所有 $f(kd)$，顺序反了就是没算好的 0。

### 2.5 区间 gcd 计数：CF 475D

**考法是“对每个询问 $x$，问 gcd 恰好是 $x$ 的子区间有几个”：用 1.5 对每个右端点维护最多 $\log V$ 项的列表，把所有子区间的 gcd 按值统计好。**

[CF 475D CGCDSSQ](https://codeforces.com/problemset/problem/475/D)

1. **题面**

   给长为 $n$ 的数组和 $q$ 个询问，每个询问给 $x$，求满足 $\gcd(a_l, \dots, a_r) = x$ 的 $(l, r)$ 有多少对。

   - **输入**：第一行 $n$（$1 \le n \le 10^5$），第二行 $a_1..a_n$（$1 \le a_i \le 10^9$），第三行 $q$（$1 \le q \le 3 \times 10^5$），接下来 $q$ 行每行一个 $x$（$1 \le x \le 10^9$）。
   - **输出**：每个询问一行。

   **样例 1 输入**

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

   **样例 1 输出**

   ```text
   1
   2
   2
   0
   1
   ```

   **样例 2 输入**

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

   **样例 2 输出**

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

2. **思路**
   1. **子区间有 $n^2/2$ 个，但 gcd 的种类少**：固定右端点 $r$，所有以 $r$ 结尾的区间的 gcd 只有 $\log V$ 种（1.5）。
   2. **列表怎么从 $r - 1$ 推到 $r$**：以 $r$ 结尾的区间，要么只有 $a_r$，要么是以 $r - 1$ 结尾的区间再加上 $a_r$。所以新列表是 $(a_r, 1)$，加上旧列表每一项 $(g, c)$ 变成 $(\gcd(g, a_r), c)$。
   3. **相等的项挨在一起，合并成一项**：列表按左端点从右往左排，gcd 是一条整除链，相等的值一定相邻，比较最后一项就能合并，列表始终不超过 $\log V$ 项。
   4. **把每个右端点的列表加进总表**：`tot[g] += c`，询问直接查表。
   5. **样例 1**：
      - **$r = 1$**：列表 $(2, 1)$。
      - **$r = 2$**：$(6, 1)$，旧的 $(2, 1)$ 变成 $(\gcd(2, 6), 1) = (2, 1)$，列表 $(6, 1), (2, 1)$。
      - **$r = 3$**：$(3, 1)$，旧的两项变成 $(3, 1)$ 和 $(1, 1)$，前一项和 $(3, 1)$ 合并，列表 $(3, 2), (1, 1)$。
      - **总表**：1 出现 1 次，2 出现 2 次，3 出现 2 次，6 出现 1 次，和样例输出一致。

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

3. **复杂度和坑**
   - **复杂度**：$O(n \log V \cdot (\log V + \log n))$，前一个 $\log V$ 是列表长度，后面是求 gcd 和查 `map`。
   - **答案要 `long long`**：子区间最多约 $5 \times 10^9$ 个。
   - **询问不要用 `tot[x]` 直接查**：查不到会往 `map` 里插 0，$3 \times 10^5$ 次询问会让 `map` 变大变慢。

### 2.6 阶：POJ 3696

**考法是“由同一个数字组成的数，最短多长能被 $L$ 整除”，但 $L$ 到 $2 \times 10^9$，不能像 2.2 那样模拟：化成 $10^x \equiv 1 \pmod m$，用 1.6 只试 $\varphi(m)$ 的约数。**

[POJ 3696 The Luckiest number](http://poj.org/problem?id=3696)

1. **题面**

   给 $L$，求只由数字 8 组成、又是 $L$ 的倍数的最小正整数有几位。不存在输出 0。

   - **输入**：多组，每组一行 $L$（$1 \le L \le 2 \times 10^9$），以一行 0 结束。
   - **输出**：每组一行 `Case i: 答案`，$i$ 从 1 开始。

   **输入**

   ```text {hl_lines=[1,3]}
   8
   11
   16
   0
   ```

   **输出**

   ```text {hl_lines=[1,3]}
   Case 1: 1
   Case 2: 2
   Case 3: 0
   ```

2. **思路**
   1. **写成式子**：$x$ 个 8 是 $8 \cdot \dfrac{10^x - 1}{9}$。它是 $L$ 的倍数，等价于 $9L \mid 8(10^x - 1)$。
   2. **把 8 约掉**：设 $g = \gcd(L, 8)$（9 和 8 互质，所以 $\gcd(9L, 8) = g$），条件变成 $m \mid 10^x - 1$，其中 $m = 9L/g$。也就是求最小的 $x$ 使 $10^x \equiv 1 \pmod m$，即 10 模 $m$ 的阶。
   3. **不互质就无解**：$10^x - 1$ 是奇数且不是 5 的倍数，$m$ 含因子 2 或 5 就不可能整除它，输出 0。
   4. **互质时阶整除 $\varphi(m)$**：求出 $\varphi(m)$，从小到大枚举它的约数 $i$，第一个满足 $10^i \equiv 1 \pmod m$ 的就是答案。枚举到 $\sqrt{\varphi(m)}$，每个 $i$ 同时试 $i$ 和 $\varphi(m)/i$。
   5. **样例**：
      - **$L = 8$**：$m = 9 \cdot 8 / 8 = 9$，$10 \equiv 1 \pmod 9$，答案 1。
      - **$L = 11$**：$m = 99$，$10 \not\equiv 1$，$100 \equiv 1 \pmod{99}$，答案 2。
      - **$L = 16$**：$m = 9 \cdot 16 / 8 = 18$，是偶数，答案 0。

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

3. **复杂度和坑**
   - **复杂度**：$m \le 1.8 \times 10^{10}$，求 $\varphi$ 和枚举约数都是 $O(\sqrt m) \approx 1.3 \times 10^5$；约数最多几千个，每个快速幂 $O(\log^2 m)$。
   - **乘法会溢出**：$m$ 到 $1.8 \times 10^{10}$，两个余数相乘到 $3 \times 10^{20}$，超过 `long long`。POJ 不支持 `__int128`，所以用加法版的 `mul`；别的 OJ 上可以换成 `(__int128)a * b % m`。
   - **POJ 不支持 `bits/stdc++.h`**：头文件要分开写。
   - **小的 $i$ 先命中就直接停**：此前试过的 $\varphi(m)/i'$ 都不小于 $\sqrt{\varphi(m)} \ge i$，所以第一个命中的 $i$ 就是最小的。
   - **另一种求阶的写法**：从 $x = \varphi(m)$ 开始，对 $\varphi(m)$ 的每个质因子 $q$，只要 $x$ 还能被 $q$ 整除且 $10^{x/q} \equiv 1$，就 $x \gets x/q$。依据是 1.6 第 1 块：满足 $10^k \equiv 1$ 的 $k$ 恰好是阶的倍数。

## 练习

每题后面写的是用到哪一节。

**必做**

1. [CF 1474B Different Divisors](https://codeforces.com/problemset/problem/1474/B)：2.1。
2. [AtCoder ABC174 C Repsept](https://atcoder.jp/contests/abc174/tasks/abc174_c)：2.2。
3. [CF 1538D Another Problem About Dividing Numbers](https://codeforces.com/problemset/problem/1538/D)：2.3。
4. [AtCoder ABC162 E Sum of gcd of Tuples (Hard)](https://atcoder.jp/contests/abc162/tasks/abc162_e)：2.4。
5. [CF 475D CGCDSSQ](https://codeforces.com/problemset/problem/475/D)：2.5。
6. [POJ 3696 The Luckiest number](http://poj.org/problem?id=3696)：2.6。

**选做**

7. [CF 1178D Prime Graph](https://codeforces.com/problemset/problem/1178/D)：1.1。先连一个 $n$ 个点的环，边数 $n$、度数都是 2；再连 $i$ 和 $i + n/2$ 补边，每补一条两个点的度数变成 3，补到边数是质数为止。下一个质数不超过 $n + n/2$，所以补得完。
8. [洛谷 P2398 GCD SUM](https://www.luogu.com.cn/problem/P2398)：1.4，求 $\sum_{i,j \le n} \gcd(i, j)$，和 2.4 一样从大到小减倍数，$g(d) = \lfloor n/d \rfloor^2$。
9. [CF 1548B Integers Have Friends](https://codeforces.com/problemset/problem/1548/B)：1.5。模 $m$ 同余等于相邻差都是 $m$ 的倍数，问题变成差分数组上 gcd 大于 1 的最长子区间，用 gcd 的单调性加双指针或 ST 表。

## 和其他文章的连接

- 1.2 和 1.6 的 $10^k \equiv 1$ 依赖欧拉定理 $a^{\varphi(m)} \equiv 1$；1.6 的阶也是 NTT 用的原根的前置概念，见 [G1](/zh/algo/g1-convolution-ntt/) 1.2。
- 1.4 从大到小减倍数，就是莫比乌斯反演在值域上的直接写法，[N3](/zh/algo/n3-mobius-inversion/) 1.3 把它写成 $\mu$ 的公式；[C0](/zh/algo/c0-contest-math-overview/) 2.6 的 gcd 求和也能用它做。
- 1.5 区间 gcd 的单调性和 [A1](/zh/algo/a1-complexity-binary-search-two-pointers-prefix-sums/) 的双指针、二分是一类：量随区间伸长单调变化，就能移动端点。
- 1.5 里按位与、按位或只有 $\log V$ 种值，和 [X1](/zh/algo/x1-xor-patterns/) 1.2 的按位独立是同一个原因：每一位最多变一次。
