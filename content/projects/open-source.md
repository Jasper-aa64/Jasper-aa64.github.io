---
title: "Open-Source Contributions"
date: 2026-12-11
slug: "open-source"
description: "Pull requests to open-source projects, each with the problem, the impact, the fix and how it was checked. One so far: WonderTrader #318, where subscribing to forward-adjusted prices delivered backward-adjusted ones."
summary: "Pull requests to open-source projects: the problem, the impact, the fix and how it was checked. WonderTrader #318: a forward-adjusted subscription delivered backward-adjusted prices because of an off-by-one after stripping the suffix."
weight: 13
toc: true
---
This page records pull requests to open-source projects: the problem, the impact, the fix and how it was checked. The PR page has the current status.

| Project | PR | What it does | Status |
|---|---|---|---|
| [WonderTrader](https://github.com/wondertrader/wondertrader) | [#318](https://github.com/wondertrader/wondertrader/pull/318) | Forward-adjusted subscriptions to ordinary contracts were treated as backward-adjusted | Opened 2026-12-10, awaiting review |

## 1. WonderTrader

WonderTrader is an open-source quantitative trading framework in C++, covering market data, strategy engines, backtesting and execution.

### 1.1 #318: subscribe to forward-adjusted, receive backward-adjusted

1. **Background**
   - **Adjustment suffix**: a strategy can end a subscribed code with a suffix, `-` for forward-adjusted prices and `+` for backward-adjusted. `SSE.STK.600000-` is the forward-adjusted feed of SPD Bank.
   - **Subscription flag**: `WtEngine::sub_tick` strips the suffix and stores it as `flag`, 1 for forward and 2 for backward. When a tick arrives, the engine uses the flag to decide what to push to the strategy.

2. **Problem**
   - **One decrement too many**: the branch for ordinary contracts strips the suffix with `length--`, which leaves the suffix at `stdCode[length]`. The code then reads `stdCode[length - 1]`, the character before it.

   ```cpp
   length--;
   flag = (stdCode[length - 1] == SUFFIX_QFQ) ? 1 : 2;   // for 600000- this reads the last 0
   ```

   - **The flag is always 2**: that character is not `-`, so every forward-adjusted subscription is stored as backward-adjusted.
   - **Main contracts are fine**: their branch in the same function already reads `stdCode[length]`.

3. **Impact**
   - **Wrong code**: the strategy subscribes to `SSE.STK.600000-` and its callback receives `SSE.STK.600000+`.
   - **Wrong price**: the price is multiplied by the adjustment factor, so the strategy gets the backward-adjusted price.
   - **No error**: the program keeps running, and only checking the code or the price reveals it.

4. **Fix**

   ```cpp
   length--;
   flag = (stdCode[length] == SUFFIX_QFQ) ? 1 : 2;
   ```

   - **Live trading**: one line in `WtEngine::sub_tick`.
   - **Backtesting**: four subscription functions in `HisDataReplayer` had the same expression and were changed too. Backtesting does not read this flag today, so its behaviour is unchanged.

5. **Verification**
   - **Method**: the five functions were extracted unchanged from the source before and after the fix, compiled against minimal stub classes, and subscribed with seven codes, checking the stored code and flag. The codes cover ordinary and main contracts, with no suffix, `-` and `+`.
   - **Result**: of 35 checks, 14 failed before the fix, all of them `-` stored as backward-adjusted; all pass after it.
   - **Not covered**: this is a function-level check, not a full strategy run on live market data.
