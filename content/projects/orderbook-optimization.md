---
title: "Order Book: Performance Optimization"
date: 2026-12-26
slug: "orderbook-optimization"
description: "A step-by-step breakdown of three optimization rounds on the order book project. Two rounds on the core book engine landed 15 optimizations plus one hardening commit. Re-measured as 17 versions in one session, they took the median of single-stock sparse replay from 40.09 / 53.41 to 10.28 / 13.70 ns/tick. Twelve steps on market-data decode, sequencing and the SPSC queue went from 41.15 / 41.60 to 14.55 / 14.89 ns/frame. Each step states what the old code did, what changed and why it is faster, with 8 convergence charts, the candidates that did not land and the stop reasons."
weight: 6
toc: true
---

This post covers three optimization rounds on the order book project, with the focus on what each step changed. Section 1, the core book engine, combines two rounds made one after the other on the same engine. Section 2 is a third round on different code:

- **Round 1 (Line 1, Section 1)**: manual changes, 3 landed: C1, S1 and P3.
- **Hardening commit (`fc4ddbf`, Section 1)**: made before Round 2, it rejects trades and cancels with a non-positive quantity (`qty <= 0`). It is not an optimization.
- **Round 2 (Line 2, Section 1)**: an automated continuous line, 12 landed.
- **Round 3 (Line 3, Section 2)**: M3 market-data decode and ingress, 12 landed.

From start to end, the first three items span 17 versions. All 17 were re-measured in one session, interleaved in random order, and the version readings and final differences in Section 1 come from that session.

The source lives on [GitHub (szse-orderbook)](https://github.com/Jasper-aa64/szse-orderbook), the code layout is in [Order Book: Structure](/zh/projects/orderbook-structure/) (Chinese), the problems met along the way are in [Order Book: Retrospective](/zh/projects/orderbook-retrospective/) (Chinese), and the workflow and verdict rules are in [Performance Optimization Skill](../opt-skill-architecture/).

| | Core book engine (Line 1 + Line 2) | Market-data decode and ingress (Line 3) |
|---|---|---|
| Scope | `ArrayBook`, `OrderStore`, `BookBuilder`, `PriceCage` | `binary_codec_sz.h`, `channel_sequencer.h`, `spsc_queue.h` |
| Landed | 15 optimizations + 1 hardening commit, `0c86787` → `30637d0`<br>Line 2 alone: 12 of 19 hypotheses, `fc4ddbf` → `30637d0` | 12 of 18 hypotheses, `3ccd57a` → `ce289e6` |
| Primary, final re-measure (000001 / 300750) | Sparse medians: 40.09 → 10.28 / 53.41 → 13.70 ns/tick<br>Paired mean difference: −29.807 ± 0.355 (−74.4%) / −38.778 ± 2.029 (−72.2%)<br>HL difference: −29.845 / −39.640<br>Line 2 alone: −69.5% / −62.7% | In-order: −64.7% / −64.2% |
| Guard, final re-measure (000001 / 300750) | Dense medians: 17.15 → 9.86 / 23.47 → 13.41 ns/tick<br>Paired mean difference: −7.226 ± 0.165 (−42.3%) / −10.055 ± 0.201 (−42.8%)<br>HL difference: −7.262 / −10.050<br>Line 2 alone: −41.8% / −41.1% | Lossy: −60.4% / −59.9% |
| Peak RSS | −50.7% / −39.7%, all of it from v1 | Almost unchanged: +8 KB in-order, +24 KB lossy |
| Stop trigger | Line 2: 124 candidate processes left, below the 208 a full candidate costs | 136 candidate processes left, below the 144 a full hypothesis costs |
| Correctness gate on the final commit | 175 unit tests, 131 × 2 mutants all caught, ASan + UBSan clean | 192 unit tests, 91 × 2 mutants all caught, ASan + UBSan clean |

The HL difference is the Hodges-Lehmann paired difference: the median of all pairwise averages of the per-round differences. A few abnormal rounds barely move it.

**What these numbers cover**:

- **Measured**: single-threaded replay from memory on one desktop host (Ryzen 5 5600GT, WSL1). All input is in memory before the timer starts.
- **Not measured**: NIC receive, cross-core handoff, idle gaps between packets, and production end-to-end latency.
- **The two sections do not add up**: Section 1 counts each order or trade message. Section 2 counts every frame offered by feeds A and B, so one message appears as one frame on each feed.
- **Where the explanations come from**: the reasons given below for each speedup come from the source, the disassembly and callgrind. WSL1 exposes no hardware counters, so they were not measured directly one by one.

## 1. Core Order-Book Engine (Line 1 + Line 2)

### 1.1 Convergence charts

| Point | Commit | Content |
|---|---|---|
| p0 | `0c86787` | M2 baseline, the book code before either round |
| p1–p3 | `dda94ff`, `af53ce4`, `4475a7b` | Line 1: C1, S1, P3 |
| p4 | `fc4ddbf` | Hardening commit, also `line2-base`, the start of Line 2 |
| p5–p16 | `3473c40` to `30637d0` | Line 2: v1 to v12 |

- **How it was measured**: the 17 versions ran interleaved in random order in one session on 2026-12-27, with 20 rounds (680 processes) for sparse and 10 rounds (340 processes) for dense.
- **What a point is**: the median of that version's readings across rounds, 20 for sparse and 10 for dense. All 17 points are kept, nothing is smoothed, and no confirmation deltas from the individual landings are joined.
- **Relation to earlier numbers**: this session replaces an earlier 13-version re-measure that covered only Line 2. The machine was in a different state, so absolute values from the two sessions cannot be mixed.

Sparse, primary:

<a href="/images/projects/orderbook-opt/book-sparse-000001.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/book-sparse-000001.en.svg" alt="Core book engine convergence chart, sparse 000001, primary, medians of 20 rounds. 17 points from 40.09 ns/tick at p0 to 10.28 at p16, a cumulative gain of 74.4%. The two largest steps are S1, from 39.70 to 34.40, and v1, from 33.82 to 15.47. P3 rises from 34.40 to 34.63 and v4 from 13.89 to 13.98, both unresolved." loading="lazy" decoding="async"></a>

<a href="/images/projects/orderbook-opt/book-sparse-300750.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/book-sparse-300750.en.svg" alt="Core book engine convergence chart, sparse 300750, primary, medians of 20 rounds. 17 points from 53.41 ns/tick at p0 to 13.70 at p16, a cumulative gain of 74.4%. The two largest steps are S1, from 52.21 to 40.19, and v1, from 40.18 to 21.95. P3 goes from 40.19 to 40.30, unresolved. v5, from 20.24 to 18.57, is the largest step after v1." loading="lazy" decoding="async"></a>

Dense, guard:

<a href="/images/projects/orderbook-opt/book-dense-000001.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/book-dense-000001.en.svg" alt="Core book engine convergence chart, dense 000001, guard, medians of 10 rounds. 17 points from 17.15 ns/tick at p0 to 9.86 at p16, a cumulative gain of 42.5%. The first 5 points stay between 16.80 and 17.15, v1 drops to 14.77, and the later steps decline gradually. S1 rises from 16.80 to 17.08 and v4 from 13.08 to 13.21, both unresolved." loading="lazy" decoding="async"></a>

<a href="/images/projects/orderbook-opt/book-dense-300750.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/book-dense-300750.en.svg" alt="Core book engine convergence chart, dense 300750, guard, medians of 10 rounds. 17 points from 23.47 ns/tick at p0 to 13.41 at p16, a cumulative gain of 42.9%. S1 rises from 22.25 to 22.84, a real regression. v1 drops to 21.27, and the later steps decline gradually." loading="lazy" decoding="async"></a>

| Workload | Stock | p0 (M2 baseline) | p4 (`line2-base`) | p16 (`30637d0`) | Full paired mean difference (95%) | HL difference | Change | Rounds won |
|---|---|---|---|---|---|---|---|---|
| Sparse | 000001 | 40.09 | 33.82 | 10.28 | −29.807 ± 0.355 | −29.845 | −74.4% | 20/20 |
| Sparse | 300750 | 53.41 | 40.18 | 13.70 | −38.778 ± 2.029 | −39.640 | −72.2% | 20/20 |
| Dense | 000001 | 17.15 | 16.94 | 9.86 | −7.226 ± 0.165 | −7.262 | −42.3% | 10/10 |
| Dense | 300750 | 23.47 | 22.79 | 13.41 | −10.055 ± 0.201 | −10.050 | −42.8% | 10/10 |

Times are in ns/tick. The three version columns are medians. "Change" is the paired mean difference divided by the p0 mean, so it differs slightly from the median-based percentage on the charts. Peak RSS fell from 259,312 to 127,864 KB on 000001 and from 342,680 to 206,788 KB on 300750.

Split by round, as paired mean differences in ns/tick:

| Workload | Stock | p0 → p4 (Line 1 + hardening) | p4 → p16 (Line 2) | HL difference, Line 2 |
|---|---|---|---|---|
| Sparse | 000001 | −6.436 ± 0.511 (−16.1%) | −23.371 ± 0.384 (−69.5%) | −23.519 |
| Sparse | 300750 | −13.618 ± 0.559 (−25.4%) | −25.160 ± 2.425 (−62.7%) | −26.305 |
| Dense | 000001 | −0.151 ± 0.306 (unresolved) | −7.075 ± 0.188 (−41.8%) | −7.082 |
| Dense | 300750 | −0.700 ± 0.141 (−3.0%) | −9.355 ± 0.128 (−41.1%) | −9.344 |

Of 64 comparisons between adjacent versions, 45 are faster, 18 are unresolved and 1 is slower. Each interval is judged at 95% with no multiple-comparison correction, so a single result close to 0 should not be quoted alone.

**Sparse 300750 has three abnormal readings, and all of them stay in the data** (rounds are numbered from 0):

- **Round 6**: p16 read 37.16 ns against a median of 13.70.
- **Round 9**: p1 read 70.15 ns against a median of 52.21, and p15 read 20.81 ns against 14.39.
- **Cause**: attributed to the desktop system preempting the benchmark process. There is no scheduler trace to confirm it directly.
- **Effect**: the means and their intervals get wider. The full-span interval is ± 2.029, against ± 0.355 on sparse 000001.
- **Handling**:
  - No round was removed. The paired mean differences and intervals include these readings.
  - The charts plot medians, which a single abnormal round barely moves.
  - The table also gives the HL difference, to show how far the mean was affected.

**S1 is much faster on sparse and slower on dense 300750**:

- **Sparse**: −5.668 ± 0.565 / −12.867 ± 1.669, the largest step of Line 1.
- **Dense**: unresolved on 000001 (+0.081 ± 0.729) and slower on 300750 by +0.606 ± 0.136, in all 10 rounds.
- **Why it was missed**: Line 1 measured sparse only and had no dense guard. Dense replay entered the benchmark tool in `fc4ddbf`.
- **How it was resolved**: S1 avoided reading a 130 MB array, and v1 (`3473c40`) replaced that array with a hash table sized by the order pool. All four cells got faster together: sparse −18.138 ± 0.382 / −18.105 ± 0.286, dense −2.127 ± 0.195 / −1.481 ± 0.248. The `next_fresh_id_` field from S1 is still there.
- **Lesson**: the guard has to be measured with the primary from the first step. On sparse alone, S1 is a pure gain. With both workloads side by side, it only avoids reads of the large array, and the array itself remains a problem.

**The two workloads answer different questions**:

- **Sparse**: one stock is replayed with its original channel-wide order ids, so consecutive new orders have ids far apart.
  - v1 alone removes about 18 ns, the largest sparse step.
  - The pool of a single stock is small, and so is the new index. The constructor fills the index just before the timed window, so it starts in the cache.
  - A real channel holds every stock and needs a larger index, so these 18 ns do not carry over to a full channel. The sparse gain of S1 does not either.
- **Dense**: the same data with order ids renumbered 1, 2, 3, and so on. The old index already behaved well under this access order.
  - Line 1 and the hardening commit together gain almost nothing here: unresolved on 000001 and only 3.0% on 300750.
  - v1 gains 2.1 / 1.5 ns here.
  - Over the full span both stocks fall by more than 42%, mostly after v1: 000001 from 14.77 to 9.86, and 300750 from 21.27 to 13.41.

**The versions did not all pass the same checks**:

- **p0–p3**: they predate `fc4ddbf` and have no `qty <= 0` check.
  - They were rebuilt with the `tools/replay.cpp` frozen at `line2-base`.
  - They have no `BadQty` counter, so the state checksum uses 0 in its place. That code runs after the timer stops.
  - All 4 passed `check.sh`, with 32/32 result files byte-identical. The mutation suite and the ASan + UBSan gate do not cover them.
- **p4–p16**: each has the same code section (`.text`) as the binary used in the Line 2 re-measure. The 131 × 2 mutation suite and the ASan + UBSan gate apply from `line2-base` through `30637d0`, with a full fresh run on `30637d0`.

### 1.2 What each step optimized

"Final" at the end of each step is the sparse paired mean difference against the previous version in ns/tick, given as 000001 / 300750. Dense numbers are added where they matter. **Unresolved** means the 95% interval contains 0: this session could not show a difference, which does not prove that the change has no effect.

#### Round 1 manual changes and hardening (p1–p4)

- **C1: no scan of hidden orders while three reference prices are unchanged** (`dda94ff`)
  - Before: while any order was hidden outside the cage, every message ended with a full re-check of all hidden orders.
  - After: `PriceCageSZ` remembers the best bid, best ask and last trade price of its last scan. If all three are unchanged and no order was newly hidden, it returns at once.
  - Why it is faster: whether an order can be released depends only on these three prices, so unchanged prices give an unchanged answer. At landing, callgrind showed 5.5% fewer instructions and 10.8% fewer simulated mispredictions on 300750.
  - Final: −0.253 ± 0.468 / −0.526 ± 1.992, unresolved on both stocks.
    - 300750 is faster in 18/20 rounds with an HL difference of −1.115. The interval is wide because of the abnormal p1 reading in round 9.
    - Dense −0.377 ± 0.348 / −1.231 ± 0.215, faster on both stocks.
    - 000001 has no cage and never reaches this code, so its dense difference cannot be attributed to C1. It may come from code layout.
- **S1: new order ids skip the table read** (`af53ce4`)
  - Before: resting an order first read the id-to-slot table to confirm that the id was free. The table took 130 MB, and in sparse replay almost every new order waited for memory.
  - After: `OrderStore` keeps `next_fresh_id_`, the highest allocated id plus 1. An id at or above it has never been used, so the table is written but not read. Smaller ids are still looked up.
  - Why it is faster: later instructions wait for the result of a read, while a write can sit in the store buffer without blocking them. At landing, callgrind showed 72,258 / 110,090 fewer last-level read misses and almost exactly as many extra write misses, so the saving is waiting time, not memory traffic.
  - Final: −5.668 ± 0.565 / −12.867 ± 1.669, faster in 20/20 rounds on both stocks.
    - Dense +0.081 ± 0.729 / +0.606 ± 0.136: unresolved on 000001, **slower** on 300750.
    - On dense, the line to be read is mostly in the cache already, so skipping the read saves little, while every order pays for the extra comparison and the `next_fresh_id_` update. This explanation was not measured separately.
- **P3: a cancel looks up the order id once** (`4475a7b`)
  - Before: a cancel called `order(id)` for the remaining quantity and then `reduce(id)`, looking up the same id twice.
  - After: `ArrayBook::reduce_clamped` looks it up once, reduces the order and returns the quantity it had before.
  - Expected effect: one lookup less. At landing, callgrind showed 6.3% / 4.5% fewer instructions.
  - Final: +0.446 ± 0.551 / +0.033 ± 0.311, **unresolved in all four cells**.
    - Dense +0.171 ± 0.616 / −0.040 ± 0.138.
    - The landing confirmation was −1.01 ± 0.27 / −0.96 ± 0.16 and did not reproduce in this session.
- **Hardening: trades and cancels with a non-positive quantity leave the book alone** (`fc4ddbf`, not an optimization)
  - Before: a message with quantity 0 removed the whole resting order, and a negative quantity increased what remained of the held order.
  - After: `BookBuilderSZ::on_exec` checks the quantity first. If it is not positive, the message is only counted and recorded as `BadQty`. `PriceCageSZ::reduce` leaves hidden orders alone too.
  - The same commit added dense replay, the replay-based mutation suite and the ASan + UBSan check. The Line 2 gates start here.
  - Final: −0.960 ± 0.378 / −0.258 ± 0.332. Slightly faster on 000001, unresolved on 300750.
    - Dense −0.025 ± 0.200 / −0.035 ± 0.118, both unresolved.
    - An extra comparison does not make code faster by itself. The difference on 000001 may come from code layout, which was not measured. The commit is therefore a point on the chart but not one of the 15 optimizations.

Line 1 also tried P2, which cached the day's continuous-trading boundaries to avoid division and remainder. It was 2.17 ± 1.67 slower on 000001 in screening and did not land.

The 12 steps below belong to Line 2. v1 to v12 are points p5 to p16 on the charts.

#### Index and memory layout (v1, v7, v9)

- **v1: order-id index sized by the order pool** (`3473c40`)
  - Before: the index was an array with 4 bytes for every order id in the channel, 130 MB in total. The ids of one stock are far apart, so each new order wrote to a new cache line.
  - After:
    - A hash table that buckets by the low bits of the id, with the pool capacity rounded up to a power of two as the bucket count.
    - Orders in the same bucket are linked through `Order::chain`.
    - Level index and side share 4 bytes, which makes room for `chain` and keeps the order at 32 bytes.
  - Why it is faster: the written range shrinks from 130 MB to the scale of the order pool and can stay in the cache.
  - Final: −18.138 ± 0.382 / −18.105 ± 0.286. Dense −2.127 ± 0.195 / −1.481 ± 0.248.
- **v7: price levels of both sides in one array** (`718d9fe`)
  - Before: each side had its own level array. Reducing an order meant finding its side, loading that side's array address, and only then computing the level's address.
  - After: one array with asks first and bids after them, and `Order::place` stores the array index directly. The side is worked out only when a level becomes empty. The index mask is also stored as a number instead of being derived from two `vector` pointers each time.
  - Why it is faster: the path from order to level loses a chain of dependent loads.
  - Final: −1.207 ± 0.093 / −1.020 ± 0.245.
- **v9: fixed addresses kept in the book, new-order checks done once** (`e141e3c`)
  - Before: every lookup went through the `OrderStore` reference to get the pool and index addresses. Reducing an order and returning its slot recomputed the order's address from the slot. A new order compared its id against the never-used range twice and its price against the daily limits twice.
  - After:
    - `ArrayBook` keeps the pool address, the index address and the mask, which never change after construction.
    - The order reference found by the lookup is passed on to the reduce and release code.
    - A resting order computes its array index directly from the side, without loading the side object first.
    - The id is compared once, and the price range takes one unsigned comparison.
  - Why it is faster: one indirect load less per message and two comparisons less per new order. In screening, the variant without the new-order checks read +0.100 / −0.306, and the variant with them −0.491 / −0.818, so those checks probably account for most of the gain.
  - Final: −0.390 ± 0.134 / −0.757 ± 0.150.

#### Price cage and trading-session checks (v2, v4, v5, v8, v12)

The price cage applies only to 300750 on the ChiNext board. 000001 is on the main board and has no cage, so v4, v5, v8 and v12 declared 300750 as their only target.

- **v2: work out the trading session only when needed, with one remainder** (`307fb12`)
  - Before: every order asked "is this continuous trading" twice, each time with a division and a remainder to extract hours and minutes.
  - After: a limit order asks only if it crosses the opposite side or if hidden orders exist. A stock without a cage no longer asks the cage. The comparison uses `HHMMSSsss` directly and takes one remainder.
  - Why it is faster: most limit orders skip the computation.
  - Final: −1.261 ± 0.092 / −0.918 ± 0.137.
- **v4: no call when the cage is unchanged, limits computed once per scan** (`5787284`)
  - Before: every check for releasable hidden orders was a function call. A scan recomputed the 102% / 98% limits for each hidden order.
  - After: the caller compares in place whether the book has changed, the scan is a separate function, and the limits are computed once per pass. The cage also records the lowest hidden buy and the highest hidden sell, and skips the scan if neither can be released.
  - Why it is faster: one call less and no repeated percentage arithmetic.
  - Final: +0.038 ± 0.156 / −0.455 ± 0.161. 000001 has no cage and is unresolved. 300750 is faster.
    - Dense +0.125 ± 0.173 / −0.355 ± 0.130, with the same verdicts.
    - The earlier 13-version re-measure was noisier and left all four cells unresolved. The intervals are narrower in this session, and 300750 agrees with its landing confirmation of −0.398 ± 0.123.
    - v5 also uses the lowest hidden buy and highest hidden sell that this step records.
- **v5: with orders on both sides, compare best prices only** (`9ef65fa`)
  - Before: whenever hidden orders existed, the trading session was computed first. A change in the best prices or the last trade price then led to a scan and the percentage limits.
  - After: `may_release` is asked first. The cage's upper limit is always above the best ask and its lower limit always below the best bid, so a hidden order that does not cross the opposite side is always inside the cage. A release is possible only if the lowest hidden buy is below the best ask or the highest hidden sell is above the best bid.
  - Why it is faster: most messages need two price comparisons, with no session check and no percentages.
  - Final: −0.062 ± 0.108 (unresolved, no cage) / −1.690 ± 0.108. The second is the largest sparse step on 300750 after v1.
- **v8: limit orders short of the opposite best rest directly** (`6c36f00`)
  - Before: every limit order asked the cage first and then checked whether it crossed.
  - After: one comparison against the opposite best comes first. A buy below the best ask or a sell above the best bid cannot trade and is always inside the cage, so it rests at once. All other cases are in a separate function.
  - Why it is faster: the resting path has one comparison left and saves no registers for rare cases.
  - Final: −0.100 ± 0.094 / −1.217 ± 0.278. The interval on 000001 only just excludes 0, and dense is unresolved there (−0.127 ± 0.145).
- **v12: ask again only when the answer can have changed** (`30637d0`)
  - Before: while orders were hidden, every message checked again for releasable orders and took a remainder to test for 14:57. A resting order converted the same price several times.
  - After:
    - The cage remembers its last answer. If the best prices are unchanged and no order was newly hidden, it is not asked again. The add and cancel functions of `ArrayBook` report whether the best price changed.
    - The date is remembered, so within one day the 14:57 test is one subtraction and one comparison.
    - The new `add_short` converts the price to an index once and uses it for the opposite-side comparison, the price-limit check and finding the level.
  - Why it is faster: queries whose result cannot change and repeated conversions are gone.
  - Final: −0.193 ± 0.123 / +0.198 ± 2.569.
    - Sparse 300750 is **unresolved**: the 37.16 ns reading of p16 in round 6 widens the interval to ± 2.569. It is faster in 18 of 20 rounds, with an HL difference of −0.646.
    - Dense 300750 has no such spike and reads −0.576 ± 0.142, faster in 10/10 rounds.

#### Hot-path microarchitecture and code layout (v3, v6, v10, v11)

- **v3: the held order is written and read field by field** (`2e8cf40`)
  - Before: a held order was assembled on the stack with several small writes, then copied into the member in 16-byte blocks.
  - After: the fields are written directly into the member and read back one by one.
  - Why it is faster: a 16-byte load that spans several smaller recent stores cannot use store-to-load forwarding and waits until those stores reach the cache. With matching widths there is no such wait.
  - Final: −0.281 ± 0.175 / −0.365 ± 0.175.
- **v6: rare paths moved out of the hot functions** (`d0c8df3`)
  - Before: free slots used `vector::push_back`. Its growth branch never ran, yet it made the reduce function save extra registers. Throwing on a full pool, releasing hidden orders at 14:57 and resting the held order were also inlined into hot functions.
  - After: free slots are a fixed-size array and a counter, and each of those rare paths is its own non-inlined function. The code for a level becoming empty or non-empty is called at the end of the function.
  - Why it is faster: the common path saves and restores fewer registers.
  - Final: −0.744 ± 0.105 / −0.565 ± 0.125.
    - 300750 was unresolved in the earlier 13-version re-measure. Both stocks are faster in this session.
    - Dense is faster on both stocks too: −0.549 ± 0.091 / −0.413 ± 0.196.
- **v10: a trade takes the front of the opposite best level** (`6fb83ff`)
  - Before: each trade looked up the resting order's id in the hash table, then found the order and its level.
  - After: under price-time priority, the held order should trade with the front of the opposite best level. The code loads that order first, checks its id and quantity, and reduces it if they match. If they do not, the book is untouched and the lookup by id runs as before.
  - Why it is faster: one index lookup less. The front order has no predecessor, so unlinking it also takes two checks less.
  - Final: −0.573 ± 0.118 / −0.380 ± 0.097. Dense −0.272 ± 0.318 / −0.087 ± 0.160, both unresolved. The declared target of this step was 000001 only.
- **v11: common trades and cancels save no registers** (`d78bd22`)
  - Before: after every trade, the code checked whether the held order still crossed the opposite side. Cancels used the general reduce path, which computes how much to take and how much remains.
  - After:
    - If the best level is not emptied, neither best price has changed and the function returns after the reduction.
    - A full cancel uses a separate `cancel_whole`, which unlinks in place.
    - Rare cases are in non-inlined functions called at the end.
  - Why it is faster: the common path has no call in the middle, so the compiler does not save registers for one.
  - Final: −0.460 ± 0.113 / +0.116 ± 0.683.
    - Sparse 300750 is **unresolved**: the 20.81 ns reading of p15 in round 9 widens the interval. It is faster in 17 of 20 rounds, with an HL difference of −0.244.
    - Dense 300750 reads −0.378 ± 0.181, faster in 10/10 rounds.

### 1.3 Line 2 candidates that did not land, and why the line stopped

The table lists the 7 hypotheses that did not land. Differences are 000001 / 300750 on sparse in ns/tick, against the latest landed version at the time. Variants of landed hypotheses that were not chosen are not listed.

| Candidate | Result | Handling |
|---|---|---|
| H3: choose the side without a branch | Screening V1 +0.761 ± 0.171 / +1.632 ± 0.226<br>V2 +1.178 ± 0.268 / +3.278 ± 0.191 | Screened out. Without the branch, later loads wait for the selected value |
| H6: compare prices before computing cage limits and session | Confirmation +0.158 ± 0.103 / −0.742 ± 0.129 | Not landed: the whole interval is slower on 000001. The same fact, written differently, became v8 |
| H7: unlink and append without branches | Screening V1 +0.261 ± 0.288 / −0.423 ± 0.677<br>V2 +0.382 ± 0.200 / −1.046 ± 0.420 | Not confirmed: a gain on 300750, a loss on 000001. The direction stays open |
| H12: strip the date once a day | V1 confirmation −0.035 ± 0.182 / +0.815 ± 1.108<br>V2 screening +0.385 ± 0.141 / −0.255 ± 0.655 | V1 not confirmed, V2 screened out. The 14:57 test later landed in another form in v12 |
| H13: keep the opposite best price ready | Screening V1 +0.104 ± 0.957 / −0.144 ± 0.420<br>V2 +0.671 ± 2.075 / −0.040 ± 0.617 | Screened out |
| H14: side of a trade or cancel without a branch | Screening V1 +0.097 ± 0.341 / +0.099 ± 0.318<br>V2 +0.217 ± 0.420 / +0.066 ± 0.341 | Screened out |
| H15: a resting order computes only its level index, without the side object | V1 confirmation −0.021 ± 0.065 / −0.285 ± 0.116<br>V2 screening −0.022 ± 0.129 / +0.123 ± 0.239 | Not confirmed: both stocks were declared targets and 000001 showed no difference. V1 was merged into H16 and landed with v9 |

- **Removing branches did not pay**: H3, H13 V2 and H14 each removed a branch that callgrind counts as often mispredicted, and none got faster. The simulated predictor differs a lot from this CPU's, so simulated mispredictions alone no longer justified a new hypothesis.
- **Stop trigger**: after v12 landed, 124 candidate processes were left and a full candidate costs 208.
- **Limits that were not reached**:
  - 19 hypotheses used, against a cap of 36.
  - At most 4 in a row without a landing, against a limit of 16.

## 2. M3 Market-Data Decode and Ingress (Line 3)

### 2.1 Convergence charts

The timed window is the full single-threaded path. It decodes SZSE Binary packets of 16 frames, arbitrates feeds A and B, restores sequence order, writes to the SPSC queue, reads back and computes a checksum.

- **In-order (primary)**: neither feed loses packets, and B runs one packet behind A.
- **Lossy (guard)**: each feed independently loses 5% of its packets, and packets lost on both are refilled by the retransmit callback.

The 13 versions ran interleaved in one session, with 20 rounds for in-order and 10 for lossy.

In-order, primary:

<a href="/images/projects/orderbook-opt/line3-inorder-000001.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/line3-inorder-000001.en.svg" alt="Line 3 convergence chart, in-order 000001, primary. 13 points from 41.15 ns/frame at v0 to 14.55 at v12, a cumulative gain of 64.7%. Every step is faster, and the larger ones are v3, v4, v7 and v9." loading="lazy" decoding="async"></a>

<a href="/images/projects/orderbook-opt/line3-inorder-300750.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/line3-inorder-300750.en.svg" alt="Line 3 convergence chart, in-order 300750, primary. 13 points from 41.60 ns/frame at v0 to 14.89 at v12, a cumulative gain of 64.2%. Every step is faster, and the shape is close to 000001." loading="lazy" decoding="async"></a>

Lossy, guard:

<a href="/images/projects/orderbook-opt/line3-lossy-000001.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/line3-lossy-000001.en.svg" alt="Line 3 convergence chart, lossy 000001, guard. 13 points from 43.87 ns/frame at v0 to 17.36 at v12, a cumulative gain of 60.4%. Every step is faster." loading="lazy" decoding="async"></a>

<a href="/images/projects/orderbook-opt/line3-lossy-300750.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/line3-lossy-300750.en.svg" alt="Line 3 convergence chart, lossy 300750, guard. 13 points from 44.20 ns/frame at v0 to 17.72 at v12, a cumulative gain of 59.9%. The first 11 steps are faster. The last one, v12, goes from 17.97 to 17.72 and is unresolved." loading="lazy" decoding="async"></a>

| Workload | Stock | v0 | v12 | Paired difference (95%) | Change | Rounds won |
|---|---|---|---|---|---|---|
| In-order | 000001 | 41.15 | 14.55 | −26.599 ± 0.219 | −64.7% | 20/20 |
| In-order | 300750 | 41.60 | 14.89 | −26.712 ± 0.165 | −64.2% | 20/20 |
| Lossy | 000001 | 43.87 | 17.36 | −26.509 ± 0.208 | −60.4% | 10/10 |
| Lossy | 300750 | 44.20 | 17.72 | −26.486 ± 0.166 | −59.9% | 10/10 |

Times are in ns/frame.

- **Adjacent versions**: of 48 comparisons across the four cells, 47 are faster, 1 is unresolved (v12 on lossy 300750, −0.251 ± 0.317) and 0 are slower.
- **v5, v8 and v12 are small**: each gains less than 0.4 ns in both in-order cells. This line did not measure how much code layout alone moves the result, so these three are reported as faster binaries and the gain is not attributed purely to the source change.
- **No multiple-comparison correction**: each of the 48 intervals is judged at 95%, so a single result close to 0 should not be quoted alone.

### 2.2 What the 12 landed changes optimized

"Final" is the in-order paired difference against the previous version in ns/frame, given as 000001 / 300750.

#### Checksum vectorization and fixed-length unrolling (v1, v7)

- **v1: the checksum adds 16 bytes at a time with `psadbw`** (`8208902`)
  - Before: the compiler widened each byte step by step to 32 bits before adding, 15 instructions per 16 bytes. The last 10 or 11 bytes were added one by one.
  - After: the SSE2 instruction `psadbw` sums 16 bytes into two 64-bit totals. For a tail shorter than 16 bytes, the code loads the last 16 bytes and masks off those already added.
  - Why it is faster: the checksum only needs the byte sum modulo 256, so no widening is required, and the tail has no byte loop.
  - Final: −2.762 ± 0.402 / −2.782 ± 0.220.
- **v7: checksum unrolled at a constant length, common security-code form inlined** (`92946e2`)
  - Before: v5 had made the frame length a constant, but GCC still split the checksum into its own function, passed the length as a variable and looped 3 to 4 times per frame. The security-code parser returned an `optional` that was written to the stack as 4 bytes plus 1 byte and read back as 8.
  - After: the checksum is force-inlined and unrolled into straight-line code. The common form of the security code is force-inlined, and other forms stay in a separate function.
  - Why it is faster: the first change removes the loop and the call. The second avoids a failed store-to-load forward caused by narrow writes and a wide read: in screening it removed only about 15 more instructions but was about 1.9 ns faster.
  - Final: −3.412 ± 0.072 / −3.435 ± 0.066.

#### Fewer copies on the direct path, fields kept in registers (v2, v8, v9)

- **v2: directly delivered messages are no longer wrapped in `BufferedTick`** (`a8e382d`)
  - Before: every message was wrapped in the reorder buffer's `BufferedTick` before the code decided whether it was a duplicate, in order or ahead. Duplicates and in-order messages paid for an extra copy.
  - After: messages are passed by const reference and wrapped only when they enter the reorder buffer. Messages ahead of sequence are handled in a separate function, and in-order delivery is written as the fall-through path.
  - Why it is faster: the common message is copied once less. The reference alone was not enough: GCC treated delivery as a cold path and compiled the copy to `rep movs`, which was 2.324 ns slower in screening.
  - Final: −2.670 ± 0.284 / −2.354 ± 0.207.
- **v8: one copy less into the queue, no zeroing of decode results** (`a6ebf77`)
  - Before: `try_push` took a 72-byte message by value, copying it to a stack argument and then into the slot. Decode results were zeroed first and then written field by field.
  - After: `try_push` has reference overloads, is force-inlined and writes straight into the slot. Decode results are no longer zeroed. Atomics and memory ordering are unchanged.
  - Why it is faster: one 72-byte copy and one zeroing less. References without inlining were 0.381 ns slower in screening.
  - Final: −0.229 ± 0.079 / −0.258 ± 0.059, with the attribution limit from 2.1.
- **v9: fields stay in registers from decode to queue** (`c4d3d67`)
  - Before: the parser wrote fields to the stack in 8, 4, 2 and 1-byte pieces. Delivery read them in 16-byte blocks, copied them, patched in the sequence number and channel, and read them again to write the slot.
  - After:
    - The order and trade parsers are force-inlined.
    - The function for messages ahead of sequence takes its argument by value, so the address of the message no longer escapes.
    - Three small functions called for every frame are force-inlined too.
  - Why it is faster: fields go from registers straight into the slot, which removes two wide reads that could not be forwarded and several calls. Their shares were not measured separately.
  - Final: −4.056 ± 0.093 / −3.993 ± 0.068.

#### In-order fast path and cold-path outlining (v3, v10, v11, v12)

- **v3: skip the gap check when nothing is missing** (`f4b361e`)
  - Before: with two feeds, every message called the gap check and every delivery called the function that drains the reorder buffer. Without loss, neither did anything, but both cost a call and register saves.
  - After: three conditions are tested in place: the buffer is empty, no gap is being timed, and the two feeds have not both passed the next sequence number. If all hold, the gap check is not called. The drain loop is entered only when the buffer is non-empty.
  - Why it is faster: the in-order path makes two empty calls less.
  - Final: −4.566 ± 0.122 / −4.625 ± 0.208.
- **v10: skip information is read only for frames that are skipped** (`527e5bc`)
  - Before: to be ready for frames that must be skipped, every frame stored channel, sequence number and security code on the stack and zeroed a skip record. The 4 bytes of the market source were compared one at a time.
  - After: the parser returns only the skip reason, and the fields are read again from the packet once a skip is certain. The market source is loaded and compared as 4 bytes at once.
  - Why it is faster: normal frames no longer write to the stack for a rare case. The cost is a second read for skipped frames. The replay data has none, so that slowdown was not measured.
  - Final: −1.337 ± 0.085 / −1.384 ± 0.061.
- **v11: the 8-byte frame header is compared at once** (`24dd602`)
  - Before: message type and length were read and byte-swapped separately, checked against an upper bound, dispatched through a four-way branch, and the length was then checked again.
  - After: type and length form one 8-byte number that is compared with the fixed values for orders and trades. Retransmits, heartbeats, unknown types and incomplete frames go to a separate function.
  - Why it is faster: the two common frame types need fewer reads and comparisons, and rare frames take no stack or registers in the hot function.
  - Final: −0.599 ± 0.076 / −0.560 ± 0.069.
- **v12: test for duplicates before converting fields** (`ce289e6`)
  - Before: every frame converted its security code to an integer and read its timestamp before the duplicate test.
  - After: the duplicate test comes first. Security code and time are converted only on delivery or on entry to the reorder buffer. The sign of the time is checked from its top byte alone.
  - Why it is faster: with no loss on either feed, half of the frames are duplicates, and that half now skips the conversion.
  - Final: −0.360 ± 0.045 / −0.353 ± 0.056. Lossy reads −0.343 ± 0.113 / −0.251 ± 0.317, and the second is unresolved.

#### Fixed-width field decode and branchless arithmetic (v4, v5, v6)

- **v4: fixed-width fields are read in one load** (`405065f`)
  - Before: `read_be64` was not inlined at `-O2` and was called 4 times per order and 6 times per trade. The security code was parsed byte by byte in three loops, about 70 instructions.
  - After: `read_be64` is force-inlined. The security code is loaded as 8 bytes, the 6 digits and 2 spaces are checked together, and integer arithmetic produces the value. Other forms still take the byte-by-byte path.
  - Why it is faster: the calls and the byte loops are gone.
  - Final: −4.867 ± 0.059 / −5.066 ± 0.104, the largest step in both in-order cells.
- **v5: one branch on message type per frame** (`d243b97`)
  - Before: the code branched on type once to find the frame length and again to decode. Orders and trades alternate, so this branch is hard to predict. In the callgrind simulation the two sites made up 48% of all mispredictions.
  - After: the code branches on type once, and inside each branch the frame length is a constant used to check the header.
  - Why it is faster: one hard-to-predict branch less.
  - Final: −0.337 ± 0.094 / −0.305 ± 0.123, with the attribution limit from 2.1.
- **v6: side and trade type without branches, division by 100 with one multiplication** (`aa6c69b`)
  - Before: side, and trade versus cancel, were handled by branches, and both are close to random. Price and quantity took a remainder to test divisibility and then a separate quotient.
  - After:
    - The side is the byte minus `'1'`.
    - The expected trade-type byte is computed first and then compared once.
    - `div_exact` multiplies by the modular inverse of 25 and rotates right, so one multiplication gives both divisibility and the quotient.
  - Why it is faster: simulated mispredictions fell from 1.30 to 1.00 per frame and instructions from 387 to 372. The two changes were measured together and not separated.
  - Final: −1.404 ± 0.087 / −1.596 ± 0.102.

### 2.3 Distance to the compute floor and where the instructions go

The compute floor C runs the same binary over 16 packets repeatedly, so all data is in L1/L2. T is the real replay. Both ran interleaved in one session, 20 rounds each.

| Version | Stock | T | C | T − C (95%) | C / T |
|---|---|---|---|---|---|
| v0 | 000001 | 40.50 | 36.92 | +3.576 ± 0.102 | 91% |
| v0 | 300750 | 40.95 | 37.02 | +3.929 ± 0.106 | 90% |
| v12 | 000001 | 14.62 | 11.20 | +3.422 ± 0.048 | 77% |
| v12 | 300750 | 14.98 | 10.82 | +4.161 ± 0.113 | 72% |

- **Almost all of the saving is computation**: C fell from about 37 ns to about 11 ns, while T − C stayed between 3.42 and 4.16 ns. The floors of the two versions come from different sessions, so only the rough size is compared.
- **T − C is not all waiting for data**: when 16 packets repeat, the branch predictor can learn them too, so C also hides part of the misprediction cost. Without hardware counters the two cannot be separated.
- **C is not a fixed lower bound**: it moves with the code, and this line itself lowered it by about 26 ns.

Callgrind breakdown of v12 on in-order 000001, 221.5 instructions (Ir) per frame in total:

| File | Ir/frame | Share | Simulated mispredictions/frame |
|---|---|---|---|
| `binary_codec_sz.h` | 109.8 | 50% | 0.473 |
| `channel_sequencer.h` | 35.5 | 16% | 0.235 |
| `spsc_queue.h` | 17.4 | 8% | 0.094 |
| `emmintrin.h` (SSE2 instructions of the checksum) | 18.4 | 8% | 0 |
| Rest of the standard library | 15.2 | 7% | 0.191 |
| `m3_replay.cpp` (replay and checksum sink, frozen) | 25.1 | 11% | 0 |

- **Instructions from v6 to v12**: 371.8 → 331.8 → 322.9 → 260.7 → 247.5 → 228.3 → 221.5 Ir/frame.
- **After v12, fewer instructions no longer mean less time**:
  - The two variants of H17 removed 5.7 and 9.5 instructions and read +0.007 and +0.283 ns.
  - The two variants of H18 removed 4.2 and 10.6 instructions and read +0.001 and +0.289 ns.
  - From here on, instruction count alone is not enough to rank candidates.

### 2.4 Candidates that did not land, and why the line stopped

All 6 hypotheses were eliminated in screening and none entered confirmation. Results are the mean of the two in-order differences over 6 rounds, in ns/frame.

| Candidate | Screening | Handling |
|---|---|---|
| H11: inline frame decoding into the packet loop | V1 +1.031<br>V2 +0.737 | Screened out. The call was gone but instructions did not fall: 247.5 → 251.2 / 248.8 Ir/frame |
| H12: read the fields shared by orders and trades before branching on type | V1 +0.156<br>V2 +0.869 | Screened out. In V2 GCC generated a second jump on type |
| H13: software prefetch within the packet | V1 +0.383<br>V2 +0.100 | Screened out. Packets lie in order in memory, and requesting them early showed no gain. This workload cannot test a NIC ring buffer |
| H16: write queue slots field by field | V1 +1.369<br>V2 +0.549 | Screened out. Changing only the push side does not pay and will not be retried alone |
| H17: merge the per-field checks | V1 +0.007<br>V2 +0.283 | Screened out. Fewer instructions, no less time |
| H18: fold the checksum once at the end, call a separate function per type | V1 +0.001<br>V2 +0.289 | Screened out. Fewer instructions, no less time |

- **Stop trigger**: after H18, 136 candidate processes were left. A full hypothesis costs 144: 24 for screening and 120 for confirmation.
- **Limits that were not reached**:
  - 18 hypotheses used, against a cap of 24.
  - 3 in a row without a landing, against a limit of 8.
- **No direction was closed**: only these implementations were screened out. Cross-core handoff and prefetching queue slots were never tried.

## 3. Correctness Gates and Measurement Boundaries

| Check on the final commit | Line 2 (`30637d0`) | Line 3 (`ce289e6`) |
|---|---|---|
| Unit tests | 175/175, up from 144 at the baseline | 192/192, up from 179 at the baseline |
| Replay output | 8/8 and 32/32 result files byte-identical | Checksums equal in 4/4 cells |
| ASan + UBSan | Clean, and an injected out-of-bounds read is reported | Clean, and an injected out-of-bounds read is reported |
| Mutation suite, unit tests | Full fresh run, 131/131 caught, 0 stale | Full fresh run, 91/91 caught, 0 stale |
| Mutation suite, replay | Full fresh run, 131/131 caught, 0 stale | Full fresh run, 91/91 caught, 0 stale |
| Fuzz | One old blind spot fixed, see below | — |
| Re-measured binaries | p4–p16 each have the same code section (`.text`) as the original Line 2 re-measure binaries. p0–p3 were newly built for this session | Each of the 13 has the same code section as the binary measured when that version landed |
| Frozen files (`tools/`, `CMakeLists.txt`) | No difference from the baseline | No difference from the baseline |

- **Line 1 passed fewer checks**: p0–p3 predate `fc4ddbf` and have no `qty <= 0` check. They passed `check.sh` 32/32, but the mutation suite and ASan + UBSan in the table do not cover them, see 1.1.
- **The blind spot fixed in Line 2**: the call auction in the fuzz test left the book crossed for the whole session, so orders hidden outside the cage were never released and that path was not tested. Half of the seeds now skip the auction, and after every message in continuous trading the test checks that no releasable order is still hidden.
- **What Line 3 cannot see**: memory-ordering errors and false sharing. The atomics, memory ordering and alignment in `spsc_queue.h` are unchanged.

**Conclusions on measurement**:

- **Cumulative gain comes only from the same-session interleaved re-measure.** Each landing was confirmed in its own session under its own machine state, so adding those deltas does not give the final gain.
  - P3 read −1.01 ± 0.27 / −0.96 ± 0.16 at confirmation and is unresolved in all four cells of the 17-version session.
  - v4 went the other way: unresolved in all four cells of the earlier 13-version re-measure, and faster on 300750 under both workloads in this one.
- **Steps that do not reproduce and steps that got slower both stay on the chart.** Unresolved only says that this session lacked the resolution, while S1 on dense 300750 really is slower. Removing them would give a smoother curve that no longer matches what landed.
- **The guard has to be measured from the first step.** Line 1 had no dense guard, and the slowdown from S1 only showed up in the 17-version re-measure.
- **A gain below the layout spread cannot be attributed to the source.** Editing any line can move other code. Where the spread was not measured, a difference under 0.4 ns is reported only as "this binary is faster". Larger differences can come from layout too: the hardening commit only adds a comparison, yet sparse 000001 read 0.960 ns faster.
- **Single-threaded replay is not production latency**:
  - Packets arrive back to back in the replay, so caches and branch predictors stay warm. Live market data has idle gaps.
  - The queue is filled and drained by the same thread, so the gains in `spsc_queue.h` do not include the cost of moving cache lines between cores.
  - Showing an end-to-end improvement needs a separate measurement with a real NIC and a two-thread workload.
