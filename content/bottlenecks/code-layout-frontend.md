---
title: "Frontend Fetch and Code Layout"
num: 16
signal: "TMA Frontend Bound (Fetch Latency / Fetch Bandwidth), more icache-misses or iTLB-misses, lower DSB coverage, cold branches interleaved in a hot loop"
source: "Written for this site (absent from Intel's performance-patterns), based on the Intel Optimization Reference Manual, BOLT (CGO 2019) and Propeller (ASPLOS 2023)"
---

> - **Signal**
>   - **TMA** shows high `Frontend Bound`. Check `Fetch Latency` for gaps in micro-op delivery and `Fetch Bandwidth` for insufficient delivery.
>   - **Fetch misses rise**. Compare L1 instruction cache misses (`icache-misses`) or instruction translation misses (`iTLB-misses`) for equal work.
>   - **Micro-op cache (uOP cache) coverage drops**. On Intel cores with a Decoded Stream Buffer (DSB), compare the share of micro-ops it delivers.
>   - **Disassembly shows cold branches interleaved in a hot loop**. Check alignment at hot function entries and loop headers.
> - **Confirm & Exclusions**. `Frontend Bound` indicates where to investigate. It cannot establish a layout problem.
>   - **Validate PMU events**. Names vary by model. Probe unsupported events or zero readings with known work and treat unverified results as unknown.
>   - **Rule out refetch after misprediction**. Compare branch miss samples with [Unpredictable Branch](/ref/bottlenecks/#unpredictable-branch).
>   - **Rule out decoder throughput limits**. Check whether the instruction mix saturates the decoders.
>   - **Map actual addresses**. Locate hot samples in release disassembly and compare function addresses, hot code size in bytes and basic block order.
> - **Cause**
>   - Hot instructions scattered over more cache lines and pages increase L1 instruction cache and iTLB pressure.
>   - Padding can push a loop across extra fetch boundaries and increase stalls. On some Intel cores, check 32-byte DSB regions and 64-byte instruction cache lines.
> - **Fix (Phase B, light to heavy)**. Choose tiers the toolchain supports and skip inapplicable or exhausted options.
>   1. **Annotate hot and cold paths** with `[[unlikely]]`, `[[gnu::cold]]` or `[[gnu::hot]]`. For cold functions see [Unmarked Cold Path](/ref/bottlenecks/#cold-path).
>   2. **Adjust local alignment**. `-falign-functions`, `-falign-loops` and `-falign-jumps` constrain local alignment only. They cannot freeze whole-program layout. Measure the code size added by padding.
>   3. **Use Profile-Guided Optimization (PGO)**. Keep training workloads separate from confirmation workloads. PGO can also change inlining, vectorization and other code generation decisions. Report a build gain unless you isolate the layout effect.
>   4. **Reorder binary code**.
>      - **BOLT (CGO 2019)** uses sampled profiles to rewrite an existing binary after linking.
>      - **Propeller (ASPLOS 2023)** places basic blocks in separate sections and relinks them in profile-guided order.
> - **Verify & Two-Phase Separation**
>   - **Phase A** freezes the build configuration. Compare `S0+B0 -> S1+B0` and record layout drift accompanying source logic changes.
>   - **Phase B** freezes accepted source logic. Compare `S1+B0 -> S1+B1` with only authorized annotation, build or layout changes.
>   - **End to end**, independently compare `S0+B0 -> S1+B1` on fresh pairs. Do not add the two percentages.
>   - **Recheck** output and secondary workloads for regressions. Compare frontend metrics and hot code size. Establish speedup with paired timings.
> - **References**
>   - [PerfHone Architecture & Workflow](/projects/opt-skill-architecture/)
>   - [Intel 64 and IA-32 Architectures Optimization Reference Manual](https://www.intel.com/content/www/us/en/developer/articles/technical/intel64-and-ia32-architectures-optimization.html)
>   - [BOLT (CGO 2019)](https://arxiv.org/abs/1807.06735)
>   - [Propeller (ASPLOS 2023)](https://research.google/pubs/propeller-a-profile-guided-relinking-optimizer-for-warehouse-scale-applications/)
