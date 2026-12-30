---
title: "Kernel Bypass and DPDK: Receiving Packets Without the Linux Stack"
date: 2026-12-25
lastmod: 2026-12-30
slug: "kernel-bypass-dpdk"
description: "Explains the essence of DPDK (mapping NIC hardware queues straight into user-space hugepage memory for dedicated-core polling) and how to use it: why kernel sockets are slow, the 4 core concepts (EAL, hugepages/mbuf, PMD/RX ring, NUMA), handling UDP/TCP/IGMP without a kernel, a 4-step receive skeleton with 4 pitfalls, and choosing among SO_BUSY_POLL, io_uring, OpenOnload, and DPDK."
summary: "DPDK maps a NIC's hardware queues straight into user-space hugepage memory and polls them from a dedicated core, eliminating interrupts, kernel stack overhead, and packet copies (5-15 us down to ~1 us) at the cost of losing kernel TCP, ARP, and IGMP. This page explains the core model and four key components, then walks through environment setup, a four-step receive skeleton, common pitfalls, and route selection."
toc: true
math: false
group: cpplinux
topic: net
weight: 122
---

> Essence of DPDK: map a NIC's hardware RX/TX queues directly into user-space hugepage memory and poll them from a dedicated core, bypassing Linux kernel interrupts and protocol stacks completely.

Both the gain and the cost follow directly from that design: eliminating IRQs, the kernel stack, `sk_buff` copies, and thread wakeups cuts receive latency from ~5–15 µs toward ~1 µs, while removing the kernel also removes TCP, ARP, and IGMP—leaving user space with raw Ethernet/IP/UDP frames. Below we walk through **why kernel sockets are slow → the 4 core concepts → protocol split without the kernel → how to set up and write DPDK receive code → choosing the right network path**.

## 1. Where Standard Socket Receive Spends Time {#kernel-path-cost}

<svg viewBox="0 0 760 284" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Kernel socket path vs DPDK kernel bypass: top kernel path goes through DMA, IRQ/softirq, sk_buff and TCP/IP stack, socket buffer wakeup, and syscall copy (5-15 us with tail jitter); bottom DPDK path DMAs straight into hugepage mbufs, polled by a dedicated PMD core with zero copy (0.5-1.5 us)" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .d1bg  { fill: #fbfaf7; }
    .d1sv  { fill: #e3ecf6; stroke: #7d98b8; stroke-width: 1.3; }
    .d1q   { fill: #f6ddd6; stroke: #b4553e; stroke-width: 1.2; stroke-dasharray: 4 2; }
    .d1cl  { fill: #f3e6cf; stroke: #b99254; stroke-width: 1.3; }
    .d1io  { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.3; }
    .d1no  { fill: #f4f2ec; stroke: #a8a296; stroke-width: 1.2; stroke-dasharray: 4 3; }
    .d1ink { fill: #1c1b18; font-size: 12.2px; }
    .d1sm  { fill: #1c1b18; font-size: 11.4px; }
    .d1mut { fill: #6b6558; font-size: 11.5px; }
    .d1ttl { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .d1ln  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .d1net { stroke: #b4553e; stroke-width: 1.5; fill: none; }
    .d1ig  { stroke: #5a7fa6; stroke-width: 1.5; stroke-dasharray: 4 3; fill: none; }
    .d1nt  { fill: #b4553e; font-size: 11.8px; }
    .d1igt { fill: #4a6f96; font-size: 11.5px; }
    .d1hd  { fill: #6b6558; }
    .d1hr  { fill: #b4553e; }
    .d1hb  { fill: #5a7fa6; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1sv { fill: #23303f; stroke: #5d7898; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1q  { fill: #4a2f2c; stroke: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1cl { fill: #3d3222; stroke: #a4824a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1io { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1no { fill: #1f1e24; stroke: #6e6a7a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1ink, :root:is([data-theme="dark"], [data-theme="black"]) .d1sm, :root:is([data-theme="dark"], [data-theme="black"]) .d1ttl { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1ln { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1hd { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1net { stroke: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1nt, :root:is([data-theme="dark"], [data-theme="black"]) .d1hr { fill: #e08a70; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1ig { stroke: #7fa6d1; }
      :root:is([data-theme="dark"], [data-theme="black"]) .d1igt, :root:is([data-theme="dark"], [data-theme="black"]) .d1hb { fill: #7fa6d1; }
  </style>
  <defs>
    <marker id="d1a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="d1hd"/></marker>
    <marker id="d1r" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="d1hr"/></marker>
  </defs>
  <rect class="d1bg" x="0" y="0" width="760" height="284" rx="10"/>
  <rect class="d1no" x="16" y="16" width="728" height="106" rx="8"/>
  <text class="d1ttl" x="30" y="39">Standard Kernel Socket Path (order-of-magnitude ~5–15 µs, tail jitter)</text>
  <rect class="d1sv" x="28" y="54" width="122" height="52" rx="6"/>
  <text class="d1sm" x="89" y="75" text-anchor="middle">NIC DMA</text>
  <text class="d1mut" x="89" y="94" text-anchor="middle">kernel RX ring</text>
  <rect class="d1q" x="174" y="54" width="122" height="52" rx="6"/>
  <text class="d1sm" x="235" y="75" text-anchor="middle">IRQ + softirq</text>
  <text class="d1mut" x="235" y="94" text-anchor="middle">NAPI poll</text>
  <rect class="d1q" x="320" y="54" width="122" height="52" rx="6"/>
  <text class="d1sm" x="381" y="75" text-anchor="middle">Kernel stack</text>
  <text class="d1mut" x="381" y="94" text-anchor="middle">sk_buff + IP/UDP</text>
  <rect class="d1cl" x="466" y="54" width="122" height="52" rx="6"/>
  <text class="d1sm" x="527" y="75" text-anchor="middle">Socket rx buf</text>
  <text class="d1mut" x="527" y="94" text-anchor="middle">wake thread</text>
  <rect class="d1cl" x="612" y="54" width="120" height="52" rx="6"/>
  <text class="d1sm" x="672" y="75" text-anchor="middle">read / recvmmsg</text>
  <text class="d1mut" x="672" y="94" text-anchor="middle">syscall + copy</text>
  <path class="d1net" d="M150,80 L171,80" marker-end="url(#d1r)"/>
  <path class="d1net" d="M296,80 L317,80" marker-end="url(#d1r)"/>
  <path class="d1net" d="M442,80 L463,80" marker-end="url(#d1r)"/>
  <path class="d1net" d="M588,80 L609,80" marker-end="url(#d1r)"/>
  <rect class="d1no" x="16" y="136" width="728" height="106" rx="8"/>
  <text class="d1ttl" x="30" y="159">DPDK Kernel Bypass Path (order-of-magnitude ~0.5–1.5 µs, 1 dedicated core)</text>
  <rect class="d1sv" x="28" y="174" width="140" height="52" rx="6"/>
  <text class="d1sm" x="98" y="195" text-anchor="middle">NIC DMA</text>
  <text class="d1mut" x="98" y="214" text-anchor="middle">hugepage mbuf ring</text>
  <rect class="d1io" x="196" y="174" width="186" height="52" rx="6"/>
  <text class="d1sm" x="289" y="195" text-anchor="middle">PMD dedicated core</text>
  <text class="d1mut" x="289" y="214" text-anchor="middle">rte_eth_rx_burst (no IRQ)</text>
  <rect class="d1io" x="410" y="174" width="186" height="52" rx="6"/>
  <text class="d1sm" x="503" y="195" text-anchor="middle">User-space parse</text>
  <text class="d1mut" x="503" y="214" text-anchor="middle">Eth + IPv4 + UDP → callback</text>
  <rect class="d1cl" x="624" y="174" width="108" height="52" rx="6"/>
  <text class="d1sm" x="678" y="195" text-anchor="middle">Recycle</text>
  <text class="d1mut" x="678" y="214" text-anchor="middle">rte_pktmbuf_free</text>
  <path class="d1ln" d="M168,200 L193,200" marker-end="url(#d1a)"/>
  <path class="d1ln" d="M382,200 L407,200" marker-end="url(#d1a)"/>
  <path class="d1ln" d="M596,200 L621,200" marker-end="url(#d1a)"/>
  <text class="d1mut" x="380" y="266" text-anchor="middle">Note: bypassing the kernel drops TCP/ARP/IGMP; hot UDP feeds use DPDK while cold TCP uses a standard kernel NIC.</text>
</svg>

**Most latency in a standard [socket](/ref/socket-programming/) is spent crossing the kernel boundary and traversing generic protocol-stack layers rather than moving bits on the wire.**

1. **Hardware IRQs and softirq scheduling add latency and tail jitter**
   - **Two interrupts per batch**: After NIC DMA writes into the kernel RX ring, the NIC raises a hardware IRQ; the CPU saves context, runs the top half, and schedules `NET_RX_SOFTIRQ` (NAPI poll), spending several microseconds before user code sees the packet.
   - **Interrupt coalescing intentionally delays packets**: Default drivers batch packets or wait tens of microseconds before firing an IRQ to save CPU, helping throughput at the expense of tail latency.

2. **Generic protocol stack and `sk_buff` add lookups and copies**
   - **Full pipeline per small packet**: The kernel allocates an `sk_buff` descriptor and walks Netfilter/iptables hooks, routing, IP/UDP checks, and socket lookup before queuing the packet.
   - **Extra syscall and memory copy**: Calling `read` or `recvmmsg` still switches privilege level into the kernel and copies payload bytes from `sk_buff` into a user buffer.

3. **Sleep and wakeup leave CPU caches cold**
   - **Cold-cache misses cost more than wakeup itself**: Waking a thread from `epoll_wait` adds scheduler latency and lets other tasks evict L1/L2 lines in the meantime, turning the first parsing instructions into cache misses.

## 2. Four Core Concepts Needed Before Writing DPDK Code {#dpdk-pillars}

**DPDK is not a TCP/IP stack; it is a user-space NIC driver and pre-allocated hugepage memory pool framework built around four concepts.**

1. **EAL (Environment Abstraction Layer): startup entry point**
   - **Takes ownership of hardware resources for the process**: Calling `rte_eal_init(argc, argv)` at startup maps hugepages, pins lcores (`--lcores`), and attaches a physical NIC (`-a <PCI>`) or virtual driver (`--vdev`).

2. **Hugepages + `rte_mempool` / `rte_mbuf`: pre-allocated packet slots**
   - **Shrink dTLB misses and pin DMA memory**: A 1 GiB pool needs ~262,000 4 KiB page-table entries (overflowing dTLB), whereas 2 MiB or 1 GiB hugepages cover it in 512 entries or 1 and stay pinned in physical RAM for NIC DMA.
   - **Zero hot-path allocation and zero copy**: `rte_pktmbuf_pool_create()` pre-allocates fixed `rte_mbuf` slots (often `2^n - 1` such as `8191`, with a 256-slot per-core cache); NIC DMA writes straight into an `mbuf`, user code parses in place, and `rte_pktmbuf_free()` returns the slot immediately.

3. **PMD (Poll Mode Driver) + RX Ring: user-space polling**
   - **Trade a dedicated 100% core for zero interrupts**: Via `vfio-pci`, NIC PCIe registers and DMA descriptor rings map into user space; a pinned isolated core (`isolcpus` / `nohz_full`) loops on `rte_eth_rx_burst()` to pull `mbuf*` batches with zero IRQs, zero syscalls, and hot caches.

4. **NUMA affinity: keep memory and core next to the NIC**
   - **Avoid cross-socket bus hops**: Query `rte_eth_dev_socket_id()` and place the `mempool`, RX queue, and polling core on the same NUMA node as the NIC's PCIe slot.

## 3. Handling UDP, TCP, and IGMP Without the Kernel {#no-kernel-protocols}

**Once a NIC is bound to DPDK, Linux loses all visibility into it—`ip` and `tcpdump` no longer see it, and kernel TCP, ARP, and IGMP vanish—so systems split protocols by hot vs. cold path.**

1. **Hot-path UDP market data: strip three headers in user space**
   - **Stateless and short to parse**: From the `mbuf` payload pointer, advance past the **14 B Ethernet II header** (`ether_type == 0x0800`), the **IPv4 header** (`(version_ihl & 0x0F) * 4`, never hard-coded 20 B; check `IPPROTO_UDP` and destination IP), and the **8 B UDP header** (check destination port and validate `dgram_len - 8` against frame length); pass the remaining contiguous slice straight to the decoder.
   - **Two required details**: Call `rte_eth_allmulticast_enable()` so the NIC accepts multicast MAC frames, and copy each header via `std::memcpy` into stack structs to avoid unaligned-access and strict-aliasing UB.

2. **Handling TCP (retransmission, order entry): three engineering options**
   - **Hot/cold dual-NIC split (standard for market data)**: Dedicate one NIC to DPDK for hot UDP multicast feeds and keep a second normal NIC on Linux for standard TCP sockets (gap retransmission, control, monitoring).
   - **Hardware flow bifurcation (e.g. Mellanox `mlx5`)**: Keep one physical NIC attached to the kernel while hardware rules steer only matching market-data UDP 5-tuples into user-space DPDK queues, leaving ARP, IGMP, and TCP on the kernel.
   - **User-space TCP stacks (ultra-low-latency order entry)**: Commercial bypass libraries such as **OpenOnload** (Solarflare) or **ExaSOCK** (Exablaze) intercept standard `socket` / `epoll` calls via `LD_PRELOAD` with almost no code changes; open-source DPDK stacks include **F-Stack** (FreeBSD port), Seastar, and mTCP.

3. **Replacing ARP and IGMP**
   - **Static switch forwarding**: In colocation racks, switches are typically configured with static multicast forwarding toward the feed port so receivers need no IGMP joins.
   - **User-space control frames or bifurcation**: When dynamic joins or gateway ARP are required, either configure a TX queue to emit small IGMP/ARP frames directly or delegate control traffic to the kernel via flow bifurcation.

## 4. How to Use DPDK: Setup, Four-Step Code, and Pitfalls {#orderbook-impl}

**Using DPDK comes down to three steps: prepare the environment (real NIC or offline pcap), follow a fixed four-step receive loop, and avoid lifetime and CPU-affinity pitfalls.**

1. **Two ways to run: physical NIC vs. dev machine without a NIC**
   - **Physical NIC (production Linux)**: Reserve Hugepages, unbind the NIC from its kernel driver and bind it to `vfio-pci` via `dpdk-devbind.py`, isolate the polling core, and launch with `--pci <BDF> --hugepages`.
   - **Dev machine / WSL1 offline verification (no physical NIC or hugepages)**: Use DPDK's virtual pcap PMD to replay a `.pcap` file through the full pipeline. In the [order book project](/zh/projects/orderbook-structure/), running `dpdk_sub <ref_log> --pcap <in.pcap>` automatically builds `--no-huge --no-pci --in-memory --vdev=net_pcap0,rx_pcap=<in.pcap>`, exercising EAL init, the `mbuf` pool, header stripping, cold-path retransmission, and book verification end-to-end.

2. **The fixed four-step receive skeleton (`dpdk_receiver.h`)**
   - **Drop-in replacement for kernel UDP**: `DpdkRecvBurst` exposes the exact same `poll(on_packet)` interface as kernel `udp_receiver.h`, keeping the SZSE Binary decoder, `ChannelSequencer`, and `BookBuilderSZ` unchanged.

```cpp
// 1. Start EAL: map hugepages (or --no-huge), pin lcore, attach PCI NIC or virtual pcap
rte_eal_init(argc, argv);

// 2. Pre-allocate mbuf pool in hugepages (2^n - 1 entries, 256-slot per-core cache)
pool_ = rte_pktmbuf_pool_create("SZSE_MBUF_POOL", 8191, 256, 0,
                                RTE_MBUF_DEFAULT_BUF_SIZE, rte_socket_id());

// 3. Configure 1 RX queue, 0 TX queues (receive-only), start port, allow multicast MACs
rte_eth_dev_configure(port_id_, /*rxq=*/1, /*txq=*/0, &conf);
rte_eth_rx_queue_setup(port_id_, 0, nb_rxd, sock_id, nullptr, pool_);
rte_eth_dev_start(port_id_);
rte_eth_allmulticast_enable(port_id_);

// 4. Hot loop: burst poll -> strip Eth/IPv4/UDP in place -> consume -> recycle mbuf
std::array<rte_mbuf*, 32> pkts{};
std::uint16_t n = rte_eth_rx_burst(port_id_, 0, pkts.data(), 32);
for (std::uint16_t i = 0; i < n; ++i) {
    if (auto payload = parse_udp_payload(pkts[i])) {  // 14B Eth + IHL*4 IPv4 + 8B UDP
        on_packet(*payload);                          // zero-copy view: decode immediately
    }
    rte_pktmbuf_free(pkts[i]);                        // always free valid and ignored frames
}
```

3. **Four common pitfalls in practice**
   - **Pitfall 1 — Keeping the zero-copy view past the callback**: The `std::span` passed to `on_packet` points directly inside the `mbuf`, which is freed on the very next line; storing that pointer creates immediate use-after-free.
   - **Pitfall 2 — Leaking `mbuf`s on filtered/error branches**: Even ignored or malformed frames must be returned via `rte_pktmbuf_free`; leaking them exhausts the pool and silently halts reception.
   - **Pitfall 3 — Spawning the cold thread after `rte_eal_init`**: `rte_eal_init(--lcores=0)` pins the **calling thread's** CPU affinity to core 0, and any `std::thread` spawned afterward inherits that single-core mask and contends with the spinning DPDK core. `dpdk_sub.cpp` creates `RetransmitWorker(..., /*exclude_cpu=*/0)` first before constructing `DpdkRecvBurst`.
   - **Pitfall 4 — Carrying offline empty-poll exit into live feeds**: Offline `.pcap` playback exits after consecutive empty bursts hit EOF, which would kill a quiet live session; live `--pci` mode tracks packet activity and uses an explicit idle timeout (`--timeout-sec`) alongside exchange heartbeats.

4. **Known boundaries of the current demo before production**
   - **Core and NUMA placement**: `dpdk_receiver.h` hard-codes `--lcores=0` and passes `rte_socket_id()` to `rte_pktmbuf_pool_create`; production hosts should pick an isolated non-zero core and bind the pool to `rte_eth_dev_socket_id(port_id_)`.
   - **Single feed, zero TX queues, and no checksum verification**: `dpdk_sub` currently receives one feed without A/B arbitration, configures 0 TX queues (relying on static switch multicast forwarding), and skips IPv4/UDP checksum checks.

## 5. Choosing a Low-Latency Network Path {#route-comparison}

**Deeper kernel bypass brings heavier protocol and operational overhead—choose by protocol mix and latency budget (numbers are typical industry order-of-magnitude references, not physical-NIC measurements from this project).**

| Approach | What it eliminates | Typical one-way RX latency | Keeps standard TCP / sockets | Trade-offs and best fit |
|---|---|---|---|---|
| Standard `epoll` / `recvmsg` | None (full kernel path) | ~5–15 µs (tail jitter) | Yes | General concurrency, tens of thousands of fds |
| `SO_BUSY_POLL` | IRQ wakeup and sleep | ~3–8 µs | Yes | Short kernel-side poll, tiny change, stack stays |
| `io_uring` (`SQPOLL`) | Syscall switches | ~3–6 µs | Yes | Batched async I/O for high-throughput net & disk |
| **OpenOnload** / ExaSOCK | Kernel stack, IRQs, syscalls | ~1–2 µs | **Yes (`LD_PRELOAD`)** | Dedicated NIC; great for low-latency TCP and UDP |
| **DPDK** / `ef_vi` | Entire kernel stack & copies | ~0.5–1.5 µs | No (raw Ethernet frames) | Dedicated core + hugepages; ideal for UDP feeds |
| **FPGA decode** | PCIe and CPU parse time | < 1 µs | No | High hardware effort; ultra-low-latency market making |

1. **When to skip DPDK**
   - **TCP-heavy services or tens of thousands of connections**: Running a user-space TCP stack costs more than it saves; use kernel `epoll` or an OpenOnload NIC.
   - **Latency budgets above tens of microseconds**: Core pinning, IRQ affinity, disabling interrupt coalescing, and non-blocking `recvmmsg` busy-polling are much simpler to operate.

2. **When DPDK is the right tool**
   - **Colocated UDP multicast market data**: Stateless framing (strip three headers to reach exchange messages), no TX state machine needed, strict P99/P999 tail targets, and dedicated NICs and isolated cores are available.
