---
title: "L5: Linear Programming and the Simplex Method"
date: 2026-12-02
slug: "l5-linear-programming-simplex"
categories: [Matrix]
tags: [math, matrix, linear-programming, simplex, duality]
description: "Linear programming maximises a linear objective under linear inequalities. Bring it to standard form (max, ≤, non-negative variables) and add slack variables; each simplex step picks a variable that raises the objective to enter the basis and, by the ratio test, a variable to leave it, and that step is one pivot of Gaussian elimination. Negative right-hand sides need a few pivots first to reach a feasible vertex; duality turns min-with-≥ into max-with-≤ and often skips that step. Problems: UOJ 179 linear programming template, Luogu P3980 volunteer recruitment."
weight: 17
math: true
toc: true
---
Linear programming is this kind of problem: $n$ real variables satisfy $m$ linear inequalities, and a linear objective is to be maximised.

- **Relation to Gaussian elimination**: each step of the simplex method is one pivot elimination from [L2](/algo/l2-gaussian-elimination/), only with a different rule for picking the pivot.
- **Use in contests**: mostly for problems that a min-cost flow could model but where the graph is too large or awkward to build; write the inequalities and hand them to the simplex. It runs fast in practice for $n \cdot m$ up to about $10^7$.
- **Use it as a black box**: what you need is to write the problem in standard form and take the dual when useful; the simplex itself is a template.

## 1. Tools: Standard Form, Pivots, Duality

### 1.1 Standard Form: max, ≤, Non-Negative Variables

**Standard form is: maximise $c^{T} x$ subject to $Ax \le b$ and $x \ge 0$. Every other form converts to it.**

1. **Four rewrites**
   - **Minimisation**: minimising $c^{T} x$ is maximising $-c^{T} x$; negate the answer.
   - **A $\ge$ constraint**: multiply both sides by $-1$ to get $\le$.
   - **An equality**: split into one $\le$ and one $\ge$.
   - **A variable of either sign**: write $x = x^{+} - x^{-}$ with both parts non-negative.
2. **Geometry**
   - **The feasible region is a convex polytope**: each inequality cuts away a half-space, and the intersection is convex.
   - **An optimum lies at a vertex**: the objective is linear, so moving across the polytope in a direction that raises it ends at a vertex (or never ends, if it is unbounded). The simplex method walks between adjacent vertices.

### 1.2 The Simplex Method: a Pivot Is One Elimination Step

**Add a slack variable $s_i = b_i - \sum_j a_{ij} x_j \ge 0$ per constraint, so all inequalities become equalities. Each step one variable enters the basis and one leaves, and the leaving row is used as the pivot for an elimination.**

1. **Slack form**
   - **Basic and non-basic variables**: at first the $s_i$ are basic and the $x_j$ non-basic. All non-basic variables are 0, so the basic ones equal the right-hand sides $b_i$; that is the current vertex.
   - **Each row**: basic variable $= b_i - \sum_j a_{ij} \cdot (\text{non-basic variable})$. The objective row: $z = z_0 + \sum_j c_j \cdot (\text{non-basic variable})$.
2. **One step**
   - **Choose the entering column**: a non-basic variable with $c_j > 0$ in the objective row; raising it from 0 raises the objective.
   - **Choose the leaving row (ratio test)**: as that variable grows, the basic variable of each row shrinks, and the row that hits 0 first limits it. That is, among rows with $a_{ic} > 0$, the one with the smallest $b_i / a_{ic}$.
   - **No row limits it**: if every $a_{ic} \le 0$, the variable can grow forever and the objective is unbounded.
   - **The pivot**: solve row $r$ for the variable of column $c$ and substitute into the other rows and the objective. That is exactly Gaussian elimination with $(r, c)$ as the pivot, clearing the rest of that column.
   - **Stop**: once every objective coefficient is $\le 0$, raising any variable no longer helps, and the current vertex is optimal.
3. **Negative right-hand sides: find a feasible vertex first**
   - **The problem**: if some $b_i < 0$, the origin violates a constraint and cannot be the starting point.
   - **Method**: pick any row with $b_r < 0$, any column in it with $a_{rc} < 0$, and pivot on $(r, c)$; repeat until every $b_i \ge 0$. If a row has $b_r < 0$ but no $a_{rc} < 0$, its left side is at least 0 while its right side is negative, so there is no solution (Infeasible).
   - **Choose at random**: picking the row and column at random avoids going round in circles in degenerate cases.
4. **Complexity**: exponential in the worst case, but real problems need few pivots, each $O(nm)$. The code only eliminates over the non-zero columns of the pivot row, which is much faster when sparse.
5. **Template**: every problem below is appended to this block. `a[0]` is the objective row, `a[i][0]` the right-hand side, and the answer is `-a[0][0]`.

   ```cpp
   #include <bits/stdc++.h>
   using namespace std;
   const double eps = 1e-8;
   mt19937 rng(20261202);
   int n, m;
   vector<vector<double>> a;
   vector<int> idB, idN;
   void pivot(int r, int c) {
       swap(idB[r], idN[c]);
       double k = a[r][c];
       a[r][c] = 1;
       vector<int> nz;
       for (int j = 0; j <= n; j++) {
           a[r][j] /= k;
           if (fabs(a[r][j]) > eps) nz.push_back(j);
       }
       for (int i = 0; i <= m; i++) {
           if (i == r || fabs(a[i][c]) < eps) continue;
           double t = a[i][c];
           a[i][c] = 0;
           for (int j : nz) a[i][j] -= t * a[r][j];
       }
   }
   bool init() {
       while (true) {
           int r = 0, c = 0;
           for (int i = 1; i <= m; i++)
               if (a[i][0] < -eps && (r == 0 || rng() % 2)) r = i;
           if (r == 0) return true;
           for (int j = 1; j <= n; j++)
               if (a[r][j] < -eps && (c == 0 || rng() % 2)) c = j;
           if (c == 0) return false;
           pivot(r, c);
       }
   }
   bool simplex() {
       while (true) {
           int c = 0;
           for (int j = 1; j <= n; j++) {
               if (a[0][j] > eps) {
                   c = j;
                   break;
               }
           }
           if (c == 0) return true;
           int r = 0;
           double best = 1e18;
           for (int i = 1; i <= m; i++) {
               if (a[i][c] > eps && a[i][0] / a[i][c] < best) {
                   best = a[i][0] / a[i][c];
                   r = i;
               }
           }
           if (r == 0) return false;
           pivot(r, c);
       }
   }
   ```

   - **`idB[i]` and `idN[j]` hold variable indices**: $1$ to $n$ are the original variables and $n + 1$ to $n + m$ the slacks. After solving, a row whose `idB[i]` is at most $n$ gives that original variable's value as its right-hand side; the other original variables are 0.
   - **`init` returning `false` means infeasible, `simplex` returning `false` means unbounded**.
   - **Why the answer is `-a[0][0]`**: the objective row is eliminated like the others; each time the entering variable grows by $\Delta$, the objective grows by $c \Delta$ and `a[0][0]` drops by the same amount.

### 1.3 Duality: Turning min-with-≥ into max-with-≤

**The primal "maximise $c^{T} x$, $Ax \le b$, $x \ge 0$" and the dual "minimise $b^{T} y$, $A^{T} y \ge c$, $y \ge 0$" have the same optimal value (strong duality).**

1. **Writing the dual**
   - **Variables and constraints swap**: each primal constraint becomes a dual variable, and each primal variable a dual constraint.
   - **The matrix is transposed and the objective and right-hand side swap**; max becomes min and $\le$ becomes $\ge$.
2. **When to use it**
   - **"Minimise cost so that every demand is met"**: that is min with $\ge$ and the demands on the right; in standard form the right-hand sides are all negative, so `init` is needed.
   - **After taking the dual**: it becomes max with $\le$ and the costs on the right, all non-negative, so the origin is feasible and `simplex` runs directly (2.2).
3. **Integer solutions**: if the constraint matrix is totally unimodular (for example, the 1s in each column form one contiguous run), the LP optimum is already integral, and the simplex answer is the answer to the integer program.

## 2. Uses: Problem Types

### 2.1 The Linear Programming Template: UOJ 179

**The pattern is "the standard form is given directly; report infeasible or unbounded, or print the optimum and an optimal solution": exactly the template of 1.2.**

[UOJ 179 Linear programming](https://uoj.ac/problem/179)

1. **Statement**: $n$ non-negative real variables and $m$ constraints $\sum_j a_{ij} x_j \le b_i$; maximise $\sum_j c_j x_j$ ($n, m \le 20$, coefficients at most 100 in absolute value). Print `Infeasible` or `Unbounded` when appropriate, otherwise the maximum, and for $t = 1$ a second line with an optimal solution; errors up to $10^{-6}$ are accepted.
   - **Samples**:
     - **Sample 1**: `2 2 1`, objective `1 1`, constraints `2 1 6` and `-1 2 3`; output `4.2` and `1.8 2.4`.
     - **Sample 3**: negative right-hand sides that contradict each other; output `Infeasible`.
     - **Sample 4**: `2 1 1`, objective `0 1`, constraint `1 0 1`; $x_2$ is unconstrained, output `Unbounded`.
2. **Idea**
   - **The input is already in standard form**: `init` to detect infeasibility, `simplex` to detect unboundedness, then read off the solution.
     - **Check sample 1**: at $x = (1.8, 2.4)$, $2 \cdot 1.8 + 2.4 = 6$ and $-1.8 + 4.8 = 3$; both constraints are tight, so it is a vertex, with objective 4.2.

   ```cpp
   int main() {
       int t;
       cin >> n >> m >> t;
       a.assign(m + 1, vector<double>(n + 1));
       idB.resize(m + 1);
       idN.resize(n + 1);
       for (int j = 1; j <= n; j++) {
           cin >> a[0][j];
           idN[j] = j;
       }
       for (int i = 1; i <= m; i++) {
           for (int j = 1; j <= n; j++) cin >> a[i][j];
           cin >> a[i][0];
           idB[i] = n + i;
       }
       if (!init()) {
           cout << "Infeasible\n";
           return 0;
       }
       if (!simplex()) {
           cout << "Unbounded\n";
           return 0;
       }
       cout << fixed << setprecision(8) << -a[0][0] << "\n";
       if (t == 1) {
           vector<double> x(n + 1);
           for (int i = 1; i <= m; i++) {
               if (idB[i] <= n) x[idB[i]] = a[i][0];
           }
           for (int j = 1; j <= n; j++) cout << max(0.0, x[j]) << " ";
           cout << "\n";
       }
   }
   ```

3. **Complexity and pitfalls**
   - **Complexity**: with size 20 there are very few pivots.
   - **Check infeasibility before unboundedness**: if there is no solution, the result of `simplex` means nothing.
   - **Print `max(0.0, x)`**: floating-point error can produce `-0.00000000`.

### 2.2 Using the Dual to Skip Initialisation: Luogu P3980

**The pattern is "minimise the total cost while every day's demand is met": write the LP, take the dual so the right-hand sides become the non-negative costs, and start from the origin.**

[Luogu P3980 [NOI2008] Volunteer recruitment](https://www.luogu.com.cn/problem/P3980)

1. **Statement**: a project runs $n$ days and day $i$ needs at least $a_i$ people. There are $m$ kinds of volunteer; kind $j$ works from day $s_j$ to day $t_j$ at cost $c_j$ per person, with unlimited supply. Find the minimum total cost ($n \le 1000$, $m \le 10000$, a solution exists).
   - **Sample**: `3 3`, demands `2 3 4`, kinds `1 2 2`, `2 3 5`, `3 3 2`; output `14`.
2. **Idea**
   - **Primal**: $x_j$ people of kind $j$, minimise $\sum_j c_j x_j$, with $\sum_{s_j \le i \le t_j} x_j \ge a_i$ for every day.
   - **Take the dual (1.3)**: one variable $y_i \ge 0$ per day, maximise $\sum_i a_i y_i$, with $\sum_{i = s_j}^{t_j} y_i \le c_j$ for every kind. The right-hand sides $c_j \ge 0$, so no `init`.
   - **The answer is an integer**: each kind covers a contiguous run of days, so the 1s in each column of the primal matrix are contiguous; the matrix is totally unimodular and the LP optimum equals the integer optimum.
     - **Check the sample**: 3 people of kind 1 cover the first two days (6), 4 of kind 3 cover day 3 (8), total 14. Kind 2 costs 5 per person, more than one each of kinds 1 and 3 (4), so it is never used.

   ```cpp
   int main() {
       ios::sync_with_stdio(false);
       cin.tie(nullptr);
       cin >> n >> m;
       a.assign(m + 1, vector<double>(n + 1));
       idB.resize(m + 1);
       idN.resize(n + 1);
       for (int i = 1; i <= n; i++) {
           cin >> a[0][i];
           idN[i] = i;
       }
       for (int j = 1; j <= m; j++) {
           int s, t, c;
           cin >> s >> t >> c;
           for (int i = s; i <= t; i++) a[j][i] = 1;
           a[j][0] = c;
           idB[j] = n + j;
       }
       simplex();
       cout << (long long)(-a[0][0] + 0.5) << "\n";
   }
   ```

3. **Complexity and pitfalls**
   - **Memory**: the tableau holds $(m + 1) \times (n + 1)$ `double`s, about 80 MB, under the 125 MB limit.
   - **Round the output**: the answer is an integer, but the float may be 13.9999999, so add 0.5 before truncating.
   - **Another approach**: this problem is also a min-cost flow; the simplex saves you from designing the graph.

## 3. Pitfalls in the Arithmetic

1. **Precision**
   - **Use `eps` around $10^{-8}$**: too large treats real non-zeros as 0, too small gets stuck on rounding error.
   - **Switch to `long double` for large coefficients**: error accumulates with the number of pivots.
2. **Order of checks**
   - **`init` before `simplex`**: running `simplex` directly with negative right-hand sides starts from an infeasible point, and the result means nothing.
3. **Size**
   - **The tableau is $(m + 1) \times (n + 1)$**: with many constraints and few variables, the dual transposes it; pick whichever is smaller.

## Practice

Each problem lists the section it uses.

1. [UOJ 179 Linear programming](https://uoj.ac/problem/179): 2.1.
2. [Luogu P3980 [NOI2008] Volunteer recruitment](https://www.luogu.com.cn/problem/P3980): 2.2; solve it again with min-cost flow and compare the two models.

## Connections

- [L2](/algo/l2-gaussian-elimination/): a pivot is one elimination step of its section 1, and the loop in `pivot` is almost the same as real Gaussian elimination.
- [L1](/algo/l1-linear-algebra/): duality in 1.3 uses the transpose.
