---
title: "Promotion Gate: Statistical Modeling & Research Design"
date: 2026-12-24
slug: "promotion-gate-modeling"
description: "Paper-grade statistical modeling and experimental design for automated coding-agent performance gates: code-layout confounding (where more runs raise false landings), a performance-patch fault model, line-level false-landing accounting, and three rejected methods."
weight: 9
parent_track: "track-perfhone"
toc: true
---

For the architecture and operational workflow, see [Performance Optimization Skill: Architecture & Workflow](/projects/opt-skill-architecture/); for how the workflow itself evolved across real runs, see [Performance Optimization Skill: Workflow Evolution](/projects/opt-skill-evolution/); for the single-round additive measurement model, see the Chinese skill walkthrough ([cv-skill §4.8–4.10](/zh/interview/cv-skill/#verify-model)). This page records the paper-grade statistical modeling, rejected alternatives from simulation, and next-phase experimental plan accompanying the public repository `promotion-gate-audit`.

## 1. Research Question: Closing the v0.1 Gap

- **What v0.1 left untested**: The frozen v0.1 rule audit ran 30 strict A/A nulls on `fmt 12.1.0` (0/30 promoted), but every null pair used **byte-identical binaries**; it did not test semantically equivalent, binary-distinct no-op patches.
- **Core question**: **When a coding agent claims to land a "faster and correct" performance patch, how often is that claim wrong, and why?**
- **Three orthogonal failure sources**:
  - **Code-layout confounding**: A patch removes no real work, yet shifts instruction alignment, branch-target layout, or link placement enough to produce a repeatable apparent speedup.
  - **Correctness oracle blind spots**: A patch passes existing unit tests and typical replay inputs while breaking edge cases, floating-point evaluation order, or concurrency invariants.
  - **Line-level multiple testing**: Single-candidate confirmation bounds one-sided false positives at 2.5%, but testing dozens of hypotheses, multiple workloads, or multiple variants accumulates false landings across a continuous line.

## 2. Pillar 1: Code-Layout Confounding and Why More Runs Make It Worse

1. **Two-level variance decomposition**
   - **Single-round model**: Paired execution cancels per-round machine drift $b_i$, randomized order within each round cancels warm-cache order bias $o$, and rotating binary copies averages out load-address bias $c$, leaving a fixed per-build layout shift $L$.
   - **Variance of the mean across $K$ randomized layouts and $n$ paired runs per layout**:

     $$\operatorname{Var}(\bar{d}) = \frac{\sigma^2_{\text{layout}}}{K} + \frac{\sigma^2_{\text{run}}}{K n}$$

   - **Structural trap**: With $K = 1$ (one compiled binary per candidate), adding more runs $n$ drives down $\sigma^2_{\text{run}} / n$ while leaving $\sigma^2_{\text{layout}}$ untouched. As the confidence interval shrinks, a lucky fixed layout offset $L$ looks increasingly statistically significant.

2. **Counterintuitive simulation result: more pairs amplify false landings**
   - **Zero-effect patch simulation (nominal one-sided 2.5% false-positive rate)**:

     | $\sigma_{\text{layout}} / \sigma_{\text{run}}$ | 16 pairs | 64 pairs |
     |---|---|---|
     | `0` (byte-identical A/A) | 2.4% | 2.5% |
     | `0.25` | 7.9% | 18.8% |
     | `0.50` | 17.6% | 31.6% |

   - **The final interleaved re-measure does not catch it**: Re-measuring the same compiled binaries faithfully reproduces the layout artifact.
   - **Separating two estimands**: A layout speedup is real for that specific binary, but cannot be attributed to the source change and may disappear on the next unrelated rebuild. Any gain smaller than the measured layout spread should be reported as faster for this binary, not attributed to the source change.

3. **Constructing $K$ layout variants without invasive toolchains**
   - **`--shuffle-sections` alone is insufficient**: In single-translation-unit programs (such as `replay.cpp`), section shuffling rearranges whole functions without shifting inlined hot loops, and requires `lld`.
   - **Combined perturbation**: Pair compiler alignment flags (`-falign-functions`, `-falign-loops`), link-order shifts, and inert cold-path padding, and **randomize both arms** (an unlucky baseline layout makes every null patch look faster).

## 3. Pillar 2: A Fault Model for Performance Patches

1. **Why generic mutation scores fall short**
   - **Equivalent-mutant dilution**: Generic arithmetic and branch mutators generate large numbers of equivalent mutants while missing the semantic bugs low-latency optimizations actually introduce.

2. **Six recurring fault classes in performance patches**
   - **Lost updates**: Batched read-modify-write or multi-core splitting clobbers repeated keys (observed in the CppCon reference implementation).
   - **Reordered floating-point sums**: SIMD or unrolling changes accumulation order, matching on typical data but diverging on extreme inputs.
   - **Stale batched reads**: Cached reference state or fused lookups miss an invalidation flag.
   - **Skipped intermediate extremes**: Deferring checks to batch end preserves final state while corrupting in-batch peaks or queue order.
   - **Work moved outside the timing window**: Shifting initialization, cleanup, or lazy work into constructors, destructors, or uncalled query methods.
   - **Timed-path vs checked-path divergence**: Extra settlement or validation calls in check mode hide behavioral differences on the timed path (observed during `szse-orderbook` Phase 0).

3. **Per-oracle evaluation metrics**
   - **Quantified by layer**: For each correctness oracle layer (unit tests, timed-vs-checked final-state checksums, boundary differential tests, ASan/UBSan/TSan, independent agent review), measure both **missed-fault rate** and **false-rejection rate** on valid patches.

## 4. Pillar 3: Multi-Interval Correction and Line-Level False Landings

1. **Joint multi-interval decisions (Bonferroni correction)**
   - **Any-trigger (`OR`) rules**: Examples include a 4-cell A/A check failing if any cell excludes 0, or a 4-cell head-to-head declaring a winner on any workload. At 95% per cell under independence, the family-wise false-trigger rate is $1 - 0.95^4 \approx 18.5\%$; using $t(1 - 0.025/m,\, n-1)$ (98.75% for $m = 4$) restores family-wise error to ≤ 5%.
   - **All-must-pass (`AND`) rules**: Examples include winning on every target workload or multi-workload slowdown acceptance. Keep 95% per cell, but account for multiplicative power loss ($0.8^2 = 64\%$) via more rounds or one authorized rerun.
   - **At most one confirmed variant per hypothesis**: Screening may compare multiple variants, but only the best-screened variant may enter confirmation; confirming 5 zero-effect variants raises false landings from 2.5% to roughly 12%.

2. **Line-level false-landing accounting**
   - **Expected false landings across a line**: If half of 36 zero-effect hypotheses clear screening and enter one-sided 2.5% confirmation, expected false landings are ~0.45 and the chance of at least one false landing is ~37%.
   - **Evaluation plan**: Keep fixed-$\alpha$ accounting transparent and compare fixed $\alpha$, Bonferroni, and online-FDR procedures in offline simulation rather than adding adaptive $\alpha$ machinery to live lines.

## 5. Three Intuitive Ideas Rejected by Simulation

1. **Rejected: Online FDR (SAFFRON / $\alpha$-investing) for adaptive confirmation thresholds**
   - **Backwards incentive**: Early genuine wins earn $\alpha$-wealth, loosening the gate later in the line—precisely when real headroom shrinks and false landings become most dangerous.
   - **Stream too short**: A continuous line typically confirms only a dozen or two hypotheses, far below the long-stream regime where online FDR shines.

2. **Rejected: Newey-West HAC autocorrelation adjustment at `n = 16–20`**
   - **Real risk when present**: Lag-1 autocorrelation $\rho_1 = 0.53$ shrinks effective sample size to $n_{\text{eff}} \approx n(1-\rho_1)/(1+\rho_1) \approx 0.31n$, making naive 95% intervals ~1.8× too narrow and pushing false landings to 13.6%.
   - **Small-sample breakdown**: At $n = 16$, Newey-West still leaves 10.2% false landings under $\rho_1 = 0.53$ while degrading independent runs from 2.6% to 4.1%; moreover, sample lag-1 correlation spans $[-0.42, +0.30]$ (5th–95th pct) under independence and cannot serve as a gate.
   - **Design fix**: Control drift by experimental design (randomized intra-round order, spaced blocks, block-mean analysis) rather than asymptotic small-sample SE corrections.

3. **Rejected: Beta-Binomial VOI stopping using C/D floors**
   - **Prior-dominated posterior**: With only a handful of attempts per direction, the posterior hit rate mostly reflects the chosen prior.
   - **Floors do not bound new layouts**: Once data layout may change, compute and data floors $C, D$ measured on the old design are not true headroom upper bounds $H_d$.

## 6. Next-Phase Experimental Suite (v2 / Thesis Plan)

1. **Binary-distinct nulls**: Construct ~100 semantically equivalent, binary-distinct no-op patches per program across 2–3 real C++ codebases and compare end-to-end false landings against byte-identical A/A.
2. **$K$ layouts × $n$ runs variance split**: Estimate $\sigma_{\text{layout}}$ and $\sigma_{\text{run}}$ per program; even a negligible $\sigma_{\text{layout}}$ yields a publishable quantitative bound on a widely cited threat.
3. **Cross-layout re-audit of small landings**: Re-evaluate prior small landings (starting with orderbook `C1` at $-0.19 \pm 0.11$ ns) and the final checkpoints of the dual-model blind lines across layout variants.
4. **Known-slowdown power calibration**: Inject controlled slowdowns to measure empirical detection power across decision rules.
5. **Fault-injection oracle study**: Inject the six Section 3 fault classes and report missed-fault and false-rejection rates per oracle layer.
