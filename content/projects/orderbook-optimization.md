---
title: "Order Book: Performance Optimization"
date: 2026-12-26
slug: "orderbook-optimization"
description: "Two optimization stories from one order book project. In the core book engine, 2 of 15 steps account for about 80% of the sparse speedup, which took the median from 40.09 / 53.41 to 10.28 / 13.70 ns per tick. In market-data decode and ingress there was no single big win: four kinds of change each contributed about a quarter of the drop from 41.01 / 41.53 to 14.56 / 14.86 ns per frame. With convergence charts, rejected ideas and the state in which each line stopped."
weight: 6
parent_track: "track-optimization"
toc: true
---

I optimized two parts of an order book for Shenzhen market data: the core book engine and the ingress path in front of it. The speedups came about in very different ways.

- **Core order book: two steps did most of the work.** Of 15 optimization steps, `S1` and `v1` account for about 80% of the speedup on sparse replay, on both stocks. Both attack the same 130 MB array indexed by order id. On dense replay, where that array was never the main cost, the 11 steps after `v1` still cut latency by another 33% and 37%.
- **M3 ingress: there was no silver bullet.** Checksum vectorization, fewer copies, an in-order fast path and fixed-width branchless decode each contributed roughly a quarter of the speedup (23–26%).

| | Core order book | M3 decode and ingress |
|---|---|---|
| What is timed | One order or trade message applied to the book | One frame from raw packet to the queue and back out |
| Steps landed | 15 optimizations and 1 hardening commit | 12 optimizations |
| Primary workload, 000001 | 40.09 → 10.28 ns/tick (−74.4%) | 41.01 → 14.56 ns/frame (−64.5%) |
| Primary workload, 300750 | 53.41 → 13.70 ns/tick (−74.4%) | 41.53 → 14.86 ns/frame (−64.2%) |
| Why it stopped | Benchmark budget ran out | Benchmark budget ran out |

What these numbers cover:

- **Setup**: single-threaded replay from memory on one desktop machine (Ryzen 5 5600GT, WSL1).
- **Excluded**: the network card, handoff between cores, and idle gaps between packets.
- **Units**: Section 1 is per tick and Section 2 is per frame, so the two cannot be added together.

The code is on [GitHub](https://github.com/Jasper-aa64/szse-orderbook). Related posts: [Order Book: Structure](/zh/projects/orderbook-structure/) (Chinese), [Order Book: Retrospective](/zh/projects/orderbook-retrospective/) (Chinese), and [Performance Optimization Skill](../opt-skill-architecture/), which describes the workflow and the rules for accepting a change. Confidence intervals for every step and the raw samples are kept in the project's local `perf/` logs.

## 1. Core Order Book (Line 1 + Line 2)

The engine was optimized in two rounds. Line 1 was manual and landed `C1`, `S1` and `P3`. A hardening commit, `G`, then made the book ignore trades and cancels with a non-positive quantity. Line 2 was an automated line and landed `v1` to `v12`. `M2` is the code before all of this.

There are two workloads:

- **Sparse (primary)**: one stock is replayed with its original order ids. Ids are shared by the whole channel, so two consecutive orders of one stock have ids far apart.
- **Dense (guard)**: the same messages with ids renumbered 1, 2, 3 and so on. It catches changes that help sparse at the expense of everything else.

### 1.1 Convergence curves and results

<figure style="margin:1.5em auto;max-width:780px">
<p style="margin:0 0 8px;font-weight:600">Sparse (primary)</p>
<p style="margin:0 0 14px"><a href="/images/projects/orderbook-opt/book-sparse-000001.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/book-sparse-000001.en.svg" alt="Sparse replay, 000001: median latency over 17 versions falls from 40.09 to 10.28 ns per tick. The large drops are S1 and v1." style="width:100%;height:auto;display:block;border-radius:6px" loading="lazy" decoding="async"></a></p>
<p style="margin:0 0 18px"><a href="/images/projects/orderbook-opt/book-sparse-300750.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/book-sparse-300750.en.svg" alt="Sparse replay, 300750: median latency over 17 versions falls from 53.41 to 13.70 ns per tick. The large drops are S1 and v1, followed by v5." style="width:100%;height:auto;display:block;border-radius:6px" loading="lazy" decoding="async"></a></p>
<p style="margin:0 0 8px;font-weight:600">Dense (guard)</p>
<p style="margin:0 0 14px"><a href="/images/projects/orderbook-opt/book-dense-000001.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/book-dense-000001.en.svg" alt="Dense replay, 000001: median latency over 17 versions falls from 17.15 to 9.86 ns per tick. It is flat until v1 and then declines gradually." style="width:100%;height:auto;display:block;border-radius:6px" loading="lazy" decoding="async"></a></p>
<p style="margin:0 0 10px"><a href="/images/projects/orderbook-opt/book-dense-300750.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/book-dense-300750.en.svg" alt="Dense replay, 300750: median latency over 17 versions falls from 23.47 to 13.41 ns per tick. S1 is marked in red as a regression of 0.61 ns." style="width:100%;height:auto;display:block;border-radius:6px" loading="lazy" decoding="async"></a></p>
<figcaption>Each workload pair shares one y-axis. Every point is labeled with its median across interleaved rounds (20 sparse, 10 dense) and step name. Filled blue: faster than the previous version. Hollow: unresolved. Red: slower. Sparse 300750 contains three outlier readings, spread over two of its 20 rounds, and all three stay in the raw data.</figcaption>
</figure>

| Workload | Stock | Start (ns/tick) | End (ns/tick) | Change | Peak memory |
|---|---|---|---|---|---|
| Sparse | 000001 | 40.09 | 10.28 | −74.4% | −50.7% |
| Sparse | 300750 | 53.41 | 13.70 | −74.4% | −39.7% |
| Dense | 000001 | 17.15 | 9.86 | −42.5% | −50.7% |
| Dense | 300750 | 23.47 | 13.41 | −42.9% | −39.7% |

Four things to keep in mind when reading the curves:

- **`S1` made dense 300750 slower, by 0.6 ns.** Line 1 had no dense guard, so the regression went unnoticed until all 17 versions were measured together.
- **The 18 ns gain of `v1` on sparse will not carry over to a full channel.** With a single stock the new index is small and stays in cache. A real channel holds every stock and needs a larger one.
- **A hollow point means "not resolved in this session".** It does not show that the change has no effect.
- **Steps below 0.4 ns may come from code layout.** Editing one line can move unrelated code, and that effect was not measured separately. This applies to both sections.

### 1.2 What actually got faster

**The order-id index and memory layout (`S1`, `P3`, `v1`, `v7`, `v9`, `v10`).** The original index was a flat array with one 4-byte entry for every order id in the channel, 130 MB in total. On sparse replay, nearly every new order touched a cache line that was not in the cache, and the CPU waited for memory. `S1` removed the read: an id higher than any seen before cannot be in use, so there is no need to look it up. `v1` removed the array itself. In its place is a hash table sized by the pool of live orders, small enough to stay in cache.

The later steps shortened the path from an order to its price level. `v7` put the levels of both sides into one array, so an order can store its position directly. `v9` keeps the fixed table addresses in the book and checks a new order's id and price range once instead of twice. `v10` uses price-time priority: a trade should hit the front of the best opposite level, so the code tries that order first and usually skips the index lookup. `P3` merged two lookups per cancel into one, but its gain did not show up in this session.

**Avoiding repeated cage and session checks (`C1`, `v2`, `v4`, `v5`, `v8`, `v12`).** 300750 trades under a price cage: an order priced too far from the market is hidden until the market moves toward it. The old code kept asking whether a hidden order could be released and whether continuous trading was still on, and each question cost divisions and percentage arithmetic. Most of the time the answer could not have changed.

`C1` and `v12` skip the question when the prices it depends on are unchanged. `v5` found a cheaper test: when both sides have orders, comparing against the best bid and ask is enough and no percentages are needed. `v8` lets a limit order that does not reach the opposite side rest immediately, because such an order is always inside the cage. `v2` computes the trading session only when it matters. 000001 has no cage, so this group saved about 1.8 ns there and 4.6 ns on 300750.

**A lighter hot path (`v3`, `v6`, `v11`).** `v3` fixed a store-forwarding stall. A pending order was written in small pieces and read back in 16-byte blocks, so each read had to wait for the writes to reach the cache. It is now written and read field by field. `v6` and `v11` moved rare cases, such as a full pool or a level becoming empty, into separate functions. The common path then has no calls in the middle and saves fewer registers.

Step sizes below are for sparse replay, in ns/tick against the previous version. ○ marks a step that was unresolved on that stock.

| Step | Change | 000001 | 300750 | Commit |
|---|---|---|---|---|
| `C1` | Skip the hidden-order scan while prices are unchanged | ○ −0.25 | ○ −0.53 | `dda94ff` |
| `S1` | Do not read the index for a new order id | −5.67 | −12.87 | `af53ce4` |
| `P3` | One index lookup per cancel instead of two | ○ +0.45 | ○ +0.03 | `4475a7b` |
| `G` | Hardening: ignore non-positive quantities | −0.96 | ○ −0.26 | `fc4ddbf` |
| `v1` | Hash index sized by the order pool | −18.14 | −18.11 | `3473c40` |
| `v2` | Compute the trading session only when needed | −1.26 | −0.92 | `307fb12` |
| `v3` | Read and write the pending order field by field | −0.28 | −0.36 | `2e8cf40` |
| `v4` | Compute cage limits once per scan | ○ +0.04 | −0.46 | `5787284` |
| `v5` | Decide cage releases from the best prices alone | ○ −0.06 | −1.69 | `9ef65fa` |
| `v6` | Move rare paths out of the hot functions | −0.74 | −0.57 | `d0c8df3` |
| `v7` | Price levels of both sides in one array | −1.21 | −1.02 | `718d9fe` |
| `v8` | Rest non-crossing limit orders immediately | −0.10 | −1.22 | `6c36f00` |
| `v9` | Keep table addresses in the book, check new orders once | −0.39 | −0.76 | `e141e3c` |
| `v10` | Match trades against the front of the best level | −0.57 | −0.38 | `6fb83ff` |
| `v11` | No register saves for common trades and cancels | −0.46 | ○ +0.12 | `d78bd22` |
| `v12` | Ask cage and clock only when the answer can change | −0.19 | ○ +0.20 | `30637d0` |

`G` only adds a comparison, which cannot make code faster by itself. Its −0.96 ns on 000001 is probably a layout effect.

### 1.3 Distance to the floor and where the instructions go

**The penalty for scattered ids is nearly gone.** Dense and sparse replay contain the same messages, so the gap between them is the cost of ids being far apart. On 000001, sparse and dense started at 40.1 and 17.1 ns and ended at 10.3 and 9.9 ns. On 300750 they started at 53.4 and 23.5 ns and ended at 13.7 and 13.4 ns.

**Line 2 also cut the instruction count by 42–50%.** Callgrind on sparse replay counts 145.9 → 85.3 instructions per tick on 000001 and 216.2 → 108.7 on 300750, from `G` to `v12`:

| File | 000001, `G` → `v12` | 300750, `G` → `v12` |
|---|---|---|
| `book_builder_sz.h` | 73.6 → 33.3 | 88.8 → 41.3 |
| `array_book.h` | 47.8 → 31.9 | 63.9 → 40.4 |
| `order_store.h` | 7.8 → 15.0 | 8.0 → 16.2 |
| `price_cage_sz.h` | 1.0 → 0.7 | 37.4 → 5.5 |
| Standard library | 15.7 → 4.4 | 18.1 → 5.2 |
| **Total** | **145.9 → 85.3** | **216.2 → 108.7** |

The cage code on 300750 shrank by 85%. The order store went the other way: a hash lookup takes more instructions than an array access, yet `v1` was by far the largest gain. What it saved was waiting for memory, and instruction counts do not show that.

**What remains is mostly computation.** To estimate a floor, I replayed the same code with dense ids and a small table, so that almost all data sits in cache. The real program reads about 0.5 ns above that floor. That gap should not be taken literally, because on 300750 two runs of the same binary also differed by about 0.5 ns.

### 1.4 What did not work

- **Simulated branch misses were a bad guide.** Callgrind reported that choosing between the buy and sell side was often mispredicted, so I tried five branchless versions across three ideas. None was faster. In the clearest failure, later loads had to wait for the computed side, while a predicted branch lets them start early. The simulated predictor is not the one in this CPU.
- **A gain on one stock often cost the other.** `H6` and `H7` both helped 300750 and slowed down 000001. Neither landed.
- **A rejected idea can come back in a better form.** `H6` tried to check prices before the cage rules and returned as `v8`. `H15` simplified how a resting order finds its level and became part of `v9`.

| Idea | Result on sparse replay | Outcome |
|---|---|---|
| `H3`: choose the side without a branch | 0.8 to 3.3 ns slower | Dropped |
| `H6`: compare prices before cage limits and time | 0.74 ns faster on 300750, 0.16 ns slower on 000001 | Reworked as `v8` |
| `H7`: link and unlink orders without branches | Up to 1.05 ns faster on 300750, 0.38 ns slower on 000001 | Still open |
| `H12`: strip the date from the timestamp once a day | No confirmed gain | Clock check reworked in `v12` |
| `H13`: keep the best opposite price ready | No measurable gain | Dropped |
| `H14`: side of a trade or cancel without a branch | No measurable gain | Dropped |
| `H15`: find a resting order's level without loading the side | 0.29 ns faster on 300750, no change on 000001 | Merged into `v9` |

### 1.5 Why the line stopped, and its state at that point

Line 1 was manual work with no stop rule. Line 2 had a fixed budget, counted in benchmark runs. **One benchmark run is one launch of the timed program, and it yields one reading.** Comparing two versions reliably takes many of them, on both stocks and in random order.

| | At stop | Limit |
|---|---|---|
| Benchmark runs left | 124 | 208 needed for a full candidate, or 138 without floor measurements |
| Hypotheses used | 19 | 36 |
| Misses in a row | **0** | 16 |

- **It stopped because of the budget.** The remaining runs could not pay for another candidate, even at the lower price.
- **Gains were still coming.** The last four hypotheses all landed, as `v9` to `v12`. Together they took the median down by another 1.6 ns on 000001 and 2.0 ns on 300750.
- **The best concrete next step** is a branchless append to a price level, along the lines of `H7`. It showed −1.05 ns on 300750 but +0.38 ns on 000001, so the task is to find a form that does not hurt 000001.

This line did not prove that it had converged. It ran out of budget while changes were still landing.

## 2. M3 Market-Data Decode and Ingress (Line 3)

M3 is the module between the network and the book. The timed path decodes exchange packets of 16 frames, merges the redundant feeds A and B, restores sequence order, writes each message to a single-producer single-consumer queue, and reads it back. Every message arrives once on each feed, so half of the frames are duplicates when nothing is lost.

- **In-order (primary)**: neither feed loses a packet.
- **Lossy (guard)**: each feed independently loses 5% of its packets, and a retransmit fills in whatever both have lost.

### 2.1 Convergence curves and results

<figure style="margin:1.5em auto;max-width:780px">
<p style="margin:0 0 8px;font-weight:600">In-order (primary)</p>
<p style="margin:0 0 14px"><a href="/images/projects/orderbook-opt/line3-inorder-000001.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/line3-inorder-000001.en.svg" alt="In-order ingress, 000001: median latency over 13 versions falls steadily from 41.01 to 14.56 ns per frame. Every step is faster." style="width:100%;height:auto;display:block;border-radius:6px" loading="lazy" decoding="async"></a></p>
<p style="margin:0 0 18px"><a href="/images/projects/orderbook-opt/line3-inorder-300750.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/line3-inorder-300750.en.svg" alt="In-order ingress, 300750: median latency over 13 versions falls steadily from 41.53 to 14.86 ns per frame. Every step is faster." style="width:100%;height:auto;display:block;border-radius:6px" loading="lazy" decoding="async"></a></p>
<p style="margin:0 0 8px;font-weight:600">Lossy (guard)</p>
<p style="margin:0 0 14px"><a href="/images/projects/orderbook-opt/line3-lossy-000001.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/line3-lossy-000001.en.svg" alt="Lossy ingress, 000001: median latency over 13 versions falls from 43.82 to 17.34 ns per frame. Every step is faster." style="width:100%;height:auto;display:block;border-radius:6px" loading="lazy" decoding="async"></a></p>
<p style="margin:0 0 10px"><a href="/images/projects/orderbook-opt/line3-lossy-300750.en.svg" target="_blank" rel="noopener"><img src="/images/projects/orderbook-opt/line3-lossy-300750.en.svg" alt="Lossy ingress, 300750: median latency over 13 versions falls from 44.18 to 17.69 ns per frame. The last step, v12, is unresolved." style="width:100%;height:auto;display:block;border-radius:6px" loading="lazy" decoding="async"></a></p>
<figcaption>All four charts share one y-axis. Every point is labeled with its median across interleaved rounds (20 in-order, 10 lossy) and step name. Filled blue: faster than the previous version. Hollow: unresolved. No step was slower.</figcaption>
</figure>

| Workload | Stock | Start (ns/frame) | End (ns/frame) | Change | Peak memory |
|---|---|---|---|---|---|
| In-order | 000001 | 41.01 | 14.56 | −64.5% | +8 KB |
| In-order | 300750 | 41.53 | 14.86 | −64.2% | +8 KB |
| Lossy | 000001 | 43.82 | 17.34 | −60.4% | +24 KB |
| Lossy | 300750 | 44.18 | 17.69 | −60.0% | +24 KB |

These curves look different from those in Section 1. There is no cliff, only a steady descent, and the two stocks behave almost identically because decoding a frame does not depend on order ids. Of the 48 step comparisons, 47 were faster. The exception is `v12` on lossy 300750, which was unresolved.

### 2.2 What actually got faster

**Checksum vectorization and unrolling (`v1`, `v7`).** The checksum is the sum of all bytes modulo 256. The compiler's version widened every byte to 32 bits before adding it, then handled the last 10 or 11 bytes one at a time. `v1` uses the SSE2 instruction `psadbw`, which adds 16 bytes in one go, and covers the tail with one overlapping load.

`v7` then exploited the fact that order and trade frames have fixed lengths. With the length known at compile time, the checksum becomes straight-line code with no loop and no call. The same step also inlined the common form of the security code, which removed a store-forwarding stall.

**Fewer copies and values kept in registers (`v2`, `v8`, `v9`).** A message used to be copied several times between the packet and the queue, usually through the stack. `v2` stopped wrapping every message in the structure used for out-of-order buffering, which only messages that arrive early need. `v8` writes into the queue slot directly and no longer zeroes memory that is about to be overwritten.

`v9` was the big one. The parser wrote its fields to the stack in small pieces, and delivery read them back in 16-byte blocks, which stalled in the same way as the case fixed by `v3` in Section 1. After inlining the parsers and the small functions around them, fields go from registers straight into the queue slot.

**In-order fast path and outlined cold paths (`v3`, `v10`, `v11`, `v12`).** Most of the time nothing is missing, but every message still paid for the gap logic. `v3` checks three simple conditions in place and skips two function calls that had nothing to do. `v10` stopped preparing data for frames that might need to be skipped. `v11` compares message type and length as a single 8-byte value and sends every rare case to a separate function. `v12` tests for duplicates before converting any fields, which saves the conversion for half of the frames.

**Fixed-width decode and branchless arithmetic (`v4`, `v5`, `v6`).** `v4` gave the largest gain in the in-order workload. Reading a big-endian integer was a function call, made 4 to 6 times per message, and the security code was parsed byte by byte. Both are now single loads followed by integer arithmetic.

`v5` and `v6` removed branches that are hard to predict, because orders and trades, and buys and sells, arrive in a nearly random mix. `v5` branches on message type once instead of twice. `v6` computes the side arithmetically and replaces the divisibility check and division by 100 with a single multiplication.

Step sizes below are for the in-order workload, in ns/frame against the previous version. All of them were resolved as faster.

| Step | Change | 000001 | 300750 | Commit |
|---|---|---|---|---|
| `v1` | Checksum adds 16 bytes at a time | −2.76 | −2.78 | `8208902` |
| `v2` | No buffering wrapper for messages delivered directly | −2.67 | −2.35 | `a8e382d` |
| `v3` | Skip gap checks when nothing is missing | −4.57 | −4.63 | `f4b361e` |
| `v4` | Read each fixed-width field in one load | −4.87 | −5.07 | `405065f` |
| `v5` | One branch on message type per frame | −0.34 | −0.31 | `d243b97` |
| `v6` | Side and trade type without branches, one multiplication for ÷100 | −1.40 | −1.60 | `aa6c69b` |
| `v7` | Checksum unrolled at a constant length | −3.41 | −3.43 | `92946e2` |
| `v8` | One copy less into the queue, no zeroing | −0.23 | −0.26 | `a6ebf77` |
| `v9` | Fields stay in registers from parser to queue | −4.06 | −3.99 | `c4d3d67` |
| `v10` | Read skip information only when skipping | −1.34 | −1.38 | `527e5bc` |
| `v11` | Compare the 8-byte frame header at once | −0.60 | −0.56 | `24dd602` |
| `v12` | Test for duplicates before converting fields | −0.36 | −0.35 | `ce289e6` |

### 2.3 Distance to the floor and where the instructions go

**Almost all of the saving was computation.** The compute floor here is the same binary replaying 16 packets over and over, so all data stays in the L1 and L2 caches.

| Version | Stock | Real replay (ns/frame) | Compute floor | Gap |
|---|---|---|---|---|
| `v0` | 000001 | 40.50 | 36.92 | 3.6 |
| `v0` | 300750 | 40.95 | 37.02 | 3.9 |
| `v12` | 000001 | 14.62 | 11.20 | 3.4 |
| `v12` | 300750 | 14.98 | 10.82 | 4.2 |

The floor fell from about 37 to about 11 ns, while the gap stayed between 3.4 and 4.2 ns. That gap is not purely time spent waiting for data. The branch predictor can memorize 16 repeating packets, so the floor also hides part of the cost of mispredicted branches. WSL1 has no hardware counters to separate the two.

**Half of the remaining instructions are in the decoder.** Callgrind on `v12`, in-order 000001:

| File | Instructions per frame | Share |
|---|---|---|
| `binary_codec_sz.h` | 109.8 | 50% |
| `channel_sequencer.h` | 35.5 | 16% |
| `m3_replay.cpp` (benchmark harness) | 25.1 | 11% |
| `emmintrin.h` (checksum SSE2) | 18.4 | 8% |
| `spsc_queue.h` | 17.4 | 8% |
| Rest of the standard library | 15.2 | 7% |
| **Total** | **221.5** | **100%** |

**Fewer instructions stopped meaning less time.** From `v6` to `v12` the count fell from 371.8 to 221.5 per frame and the time fell with it. After that, `H17` and `H18` removed another 4 to 11 instructions, and their four variants measured between 0.00 and 0.29 ns slower. From this point on, instruction count alone cannot rank ideas.

### 2.4 What did not work

- **Removing instructions reached diminishing returns.** `H17` and `H18` did what they were designed to do and still gained nothing. `H11` shows a related trap: inlining removed a call, but the total instruction count went up slightly.
- **The compiler has the last word.** `H12` was meant to postpone the branch on message type. In one variant, GCC generated a second jump on type, and the code got slower. Reading the disassembly before benchmarking would have caught that.
- **Prefetching sequential memory gave no gain.** The packets sit next to each other in memory, and asking for the next lines early did not help. A network card's ring buffer may behave differently, but this workload cannot test that.

| Idea | Average on in-order replay | Outcome |
|---|---|---|
| `H11`: inline frame decoding into the packet loop | 0.7 to 1.0 ns slower | Dropped |
| `H12`: read shared fields before branching on type | 0.2 to 0.9 ns slower | Open: remove the extra jump |
| `H13`: prefetch within the packet | 0.1 to 0.4 ns slower | Dropped for this workload |
| `H16`: write queue slots field by field | 0.5 to 1.4 ns slower | Not worth retrying on the push side alone |
| `H17`: merge the per-field validity checks | 0.0 to 0.3 ns slower | Dropped |
| `H18`: fold the checksum once, one function per type | 0.0 to 0.3 ns slower | Dropped |

These are averages over a short screening, so the smallest differences are within noise.

### 2.5 Why the line stopped, and its state at that point

The budget was again counted in benchmark runs, where one run is one timed process. A full hypothesis needs 144: 24 for a quick screening and 120 for confirmation.

| | At stop | Limit |
|---|---|---|
| Benchmark runs left | 136 | 144 needed for a full hypothesis |
| Hypotheses used | 18 | 24 |
| Misses in a row | **3** | 8 |

- **It stopped because of the budget.** The remaining runs could cover a screening but not the confirmation after it.
- **Returns were visibly flattening.** The last three landed steps gained 1.3, 0.6 and 0.4 ns, and the three hypotheses after them all failed screening.
- **The best concrete next step** is to remove the extra type jump that GCC emitted in `H12` and measure again. Whether that jump caused the slowdown is not yet proven.

This line did not prove that it had converged either. It stopped on the same kind of limit as Line 2, but in the opposite state: Line 2 was still landing changes, while Line 3 had slowed to small gains and then misses.

## 3. Is it still correct, and what do these numbers not prove?

Both final commits passed the same kinds of checks:

| Check | Core order book | M3 ingress |
|---|---|---|
| Unit tests | 175 passed | 192 passed |
| Deliberately broken versions caught | 131 of 131 by the unit tests, 131 of 131 by replay | 91 of 91 by the unit tests, 91 of 91 by replay |
| ASan + UBSan | Clean, and an injected bad read was reported | Clean, and an injected bad read was reported |

Line 2 also uncovered an old blind spot in the fuzz test. Its random opening auction left the book crossed for the whole session, so hidden orders were never released and that path went untested. Half of the random seeds now skip the auction, and the test checks after every message that no order is wrongly left hidden.

Single-threaded replay from memory does not prove:

- **Latency after an idle gap.** In replay, packets arrive back to back and the caches stay warm. In production, the market goes quiet between bursts.
- **The cost of crossing cores.** One thread fills and drains the queue here, so cache-line transfer, false sharing and memory-ordering bugs are out of view.
- **Latency from the wire.** No real network card is involved. An end-to-end claim needs its own measurement on real hardware.
