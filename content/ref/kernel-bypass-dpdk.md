---
title: "Kernel Bypass and DPDK: Receiving Packets Without the Linux Stack"
date: 2026-12-25
lastmod: 2026-12-25
slug: "kernel-bypass-dpdk"
description: "Receiving market data through a standard socket pays for NIC interrupts, softirqs, sk_buff allocation, the kernel stack, and user-space copies, costing 5-15 us with tail jitter. This page explains how DPDK bypasses the kernel via PMD polling, hugepages, mbuf pools, and NUMA affinity; how UDP, TCP, ARP, and IGMP are handled once the kernel is gone; how SO_BUSY_POLL, io_uring, OpenOnload, ef_vi, and DPDK compare; and how the order book project implements DPDK receive."
summary: "DPDK moves the NIC driver into user space and polls hardware queues on a dedicated core, eliminating interrupts, kernel stack work, and packet copies to reach ~1 us latency—at the cost of losing kernel TCP, ARP, and IGMP. Market-data systems typically run hot UDP feeds on DPDK (parsing Eth/IPv4/UDP manually) while leaving cold TCP retransmission on a normal kernel NIC, or use a user-space stack like OpenOnload."
toc: true
math: false
group: cpplinux
topic: net
weight: 122
---

Receiving a market-data packet over a standard [socket](/ref/socket-programming/) passes through NIC DMA, a hardware IRQ, a softirq, the kernel TCP/IP stack, an `sk_buff` copy, and thread wakeup—typically 5–15 µs with tens of microseconds of tail jitter under load. Kernel bypass removes the entire kernel socket and network stack so user space reads and writes the NIC hardware queues directly, cutting receive latency toward ~1 µs. The trade-off is that every service the kernel used to provide—TCP, ARP, and IGMP—disappears with it. This page breaks down where kernel latency comes from, DPDK's four pillars, how protocols are handled without the kernel, how competing routes compare, and how the order book project puts DPDK into practice.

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

1. **Hardware IRQs and softirq scheduling add latency and jitter**
   - **Interrupt cost on arrival**: After the NIC DMAs a frame into the kernel RX ring, it raises a hardware interrupt; the CPU saves context, runs the top half, and schedules `NET_RX_SOFTIRQ` (NAPI polling), spending several microseconds before the packet reaches user code.
   - **Interrupt coalescing widens the tail**: To keep CPU usage down, modern NICs batch interrupts by default—waiting for several packets or tens of microseconds before firing an IRQ, which helps throughput but hurts low-latency market data.

2. **Generic protocol stack and `sk_buff` overhead**
   - **Full generic pipeline per packet**: The kernel allocates an `sk_buff` descriptor, traverses Netfilter/iptables hooks, routing, IP validation, and transport demultiplexing, and enqueues the packet on the socket receive buffer.
   - **Extra syscall and memory copy**: User space still calls `read` or `recvmmsg` (privilege switch plus cache pollution) and copies the payload out of kernel `sk_buff` memory into a user buffer.

3. **Sleep and wakeup cool down CPU caches**
   - **Even `epoll` pays wakeup cost**: Waking a thread sleeping in `epoll_wait` costs scheduler latency and, worse, other work has evicted L1/L2 cache lines in the meantime, turning the first parsing steps into cache misses.

## 2. How DPDK Achieves Zero-IRQ, Zero-Copy Receive: Four Pillars {#dpdk-pillars}

DPDK (Data Plane Development Kit) is not a TCP/IP stack; it is **a user-space driver and memory framework that takes direct ownership of a NIC**. It removes the bottlenecks above through four mechanisms:

1. **PMD (Poll Mode Driver): trade a dedicated core for zero interrupts**
   - **Direct NIC ownership**: Via `vfio-pci` (or `uio`), the NIC's PCIe BAR registers and DMA descriptor rings are mapped straight into the process address space; the Linux kernel no longer sees the interface.
   - **Interrupt-free burst polling**: A dedicated pinned core (paired with `isolcpus` / `nohz_full` to avoid scheduler and timer ticks) loops on `rte_eth_rx_burst()` to drain up to 32 packets at a time—no IRQs, no softirqs, no syscalls, no sleep, and hot L1/L2 caches.
   - **Cost**: That core runs at 100% utilization continuously and must never share the CPU with other threads.

2. **Hugepages: shrink page-table depth and dTLB misses**
   - **Fewer TLB entries**: With 4 KiB pages, a 1 GiB packet pool needs ~262,000 page-table entries—far beyond dTLB capacity—causing frequent hardware page walks. With 2 MiB or 1 GiB hugepages, the entire pool fits in 512 entries or even 1.
   - **Pinned physical memory**: Hugepages are not swapped out, so NIC DMA physical addresses stay valid without hot-path page faults.

3. **Pre-allocated object pools and zero copy (`rte_mempool` / `rte_mbuf`)**
   - **No hot-path allocation**: At startup, `rte_pktmbuf_pool_create()` carves a fixed pool of `rte_mbuf` buffers out of hugepage memory (typically `2^n - 1` entries such as `8191`, which aligns cleanly with the backing ring) with a per-core local cache (e.g. 256 buffers) to avoid cross-core contention.
   - **In-place parse and immediate return**: The NIC DMAs incoming bytes straight into the `mbuf` data room; user code reads in place via `rte_pktmbuf_mtod()` and returns the buffer with `rte_pktmbuf_free()`—**zero data copies**, provided no view into the `mbuf` outlives the free call.

4. **NUMA locality and lock-free rings (`rte_ring`)**
   - **Keep memory next to the NIC**: Query `rte_eth_dev_socket_id()` to place the `mempool`, RX queue, and polling lcore on the same NUMA node as the NIC's PCIe root complex, avoiding cross-socket UPI/QPI traffic.
   - **Pass pointers across cores**: When work must move to another core (logging or cold-path retransmission), send pointers or small structs over a lock-free `rte_ring` (or a custom `SpscQueue`) rather than copying payloads.

## 3. Who Handles TCP, ARP, and IGMP Once the Kernel Is Gone {#no-kernel-protocols}

**Key fact: DPDK delivers raw L2 Ethernet frames and includes no IP, UDP, or TCP stack.** Once a NIC is bound to DPDK, kernel TCP state machines, ARP tables, and IGMP joins vanish. Production systems split the problem by protocol:

1. **Hot-path UDP market data: strip three headers in user space**
   - **Stateless and cheap to parse**: Starting at the `mbuf` payload, skip the **14 B Ethernet II header** (check `ether_type == 0x0800`), the **IPv4 header** (compute header length from `(version_ihl & 0x0F) * 4`, never hard-code 20 B; check `IPPROTO_UDP` and destination IP), and the **8 B UDP header** (check destination port and validate `dgram_len - 8` against the frame length). The remaining contiguous slice feeds directly into the application decoder.
   - **Multicast reception and alignment**: By default a DPDK NIC drops frames whose destination MAC does not match its unicast MAC, so multicast reception enables `rte_eth_allmulticast_enable()` (or explicit multicast MAC filters). Copy each header struct via `memcpy` to avoid unaligned-access and strict-aliasing UB.

2. **Handling TCP: three engineering options**
   - **Hot/cold dual-NIC split (standard for market data)**: Dedicate one NIC to DPDK for hot UDP multicast feeds and **leave a second regular NIC on the Linux kernel for standard TCP sockets** (gap retransmission, control, monitoring)—avoiding a custom TCP stack altogether.
   - **Hardware flow bifurcation (e.g. Mellanox `mlx5`)**: Keep one physical NIC attached to the kernel while hardware flow rules steer only matching market-data UDP 5-tuples into user-space DPDK queues, leaving ARP, IGMP, and TCP on the kernel path.
   - **User-space TCP stacks (ultra-low-latency order entry)**: Vendor bypass libraries such as **OpenOnload** (Solarflare) or **ExaSOCK** (Exablaze) intercept standard `socket` / `epoll` / `read` / `write` calls via `LD_PRELOAD` and run a full TCP stack in user space with almost no code changes. Alternatively, layer an open-source stack (**F-Stack**, Seastar, mTCP) over DPDK, or hand-roll a minimal TCP subset for a single persistent exchange session.

3. **Replacing ARP and IGMP**
   - **Static switch configuration**: In colocation racks, switches are commonly configured with static multicast forwarding toward the feed port so receivers need no IGMP reports.
   - **User-space frames or bifurcation**: When dynamic joins or gateway MAC resolution are required, either craft small IGMP/ARP frames directly on a DPDK TX queue or let flow bifurcation delegate control traffic to the kernel.

## 4. Choosing a Low-Latency Network Path {#route-comparison}

Ordered from shallowest to deepest kernel bypass (latency numbers are typical order-of-magnitude references, not physical-NIC measurements from this project):

| Approach | What it eliminates | Typical one-way RX latency | Keeps standard TCP / sockets | Trade-offs and best fit |
|---|---|---|---|---|
| Standard `epoll` / `recvmsg` | None (full kernel path) | ~5–15 µs (tail jitter) | Yes | General concurrency, tens of thousands of fds |
| `SO_BUSY_POLL` | IRQ wakeup and sleep | ~3–8 µs | Yes | Short kernel-side poll, tiny change, stack stays |
| `io_uring` (`SQPOLL`) | Syscall switches | ~3–6 µs | Yes | Batched async I/O for high-throughput net & disk |
| **OpenOnload** / ExaSOCK | Kernel stack, IRQs, syscalls | ~1–2 µs | **Yes (`LD_PRELOAD`)** | Dedicated NIC; great for low-latency TCP and UDP |
| **DPDK** / `ef_vi` | Entire kernel stack & copies | ~0.5–1.5 µs | No (raw Ethernet frames) | Dedicated core + hugepages; ideal for UDP feeds |
| **FPGA decode** | PCIe and CPU parse time | < 1 µs | No | High hardware effort; ultra-low-latency market making |

1. **When DPDK is overkill**
   - **TCP-heavy services or tens of thousands of connections**: Maintaining a user-space TCP stack costs far more than it saves; use kernel `epoll` or an OpenOnload NIC instead.
   - **Latency budgets above tens of microseconds**: Core pinning, IRQ affinity, disabling interrupt coalescing, and non-blocking `recvmmsg` busy-polling are much simpler to operate.

2. **When DPDK shines**
   - **Colocated UDP multicast market data**: Stateless framing (strip three headers to reach exchange messages), no TX state machine needed, tight P99/P999 tail requirements, and dedicated NICs and isolated cores are available.

## 5. In Practice: DPDK Receive in the Order Book Project {#orderbook-impl}

In the [order book project](/zh/projects/orderbook-structure/) (Chinese), user-space DPDK receive (`include/net/dpdk_receiver.h`) and kernel UDP receive (`include/net/udp_receiver.h`) expose the same template callback interface `poll(on_packet)`, feeding the exact same SZSE Binary decoder, `ChannelSequencer`, and `BookBuilderSZ`:

```cpp
// dpdk_receiver.h core flow: EAL init -> mbuf pool -> burst poll -> strip headers -> free
rte_eal_init(argc, argv);                                        // 1. start EAL (lcore, hugepages or --no-huge)
pool_ = rte_pktmbuf_pool_create("SZSE_MBUF_POOL", 8191, 256, 0,
                                RTE_MBUF_DEFAULT_BUF_SIZE, rte_socket_id());
rte_eth_dev_configure(port_id_, /*rxq=*/1, /*txq=*/0, &conf);    // 2. receive-only: 1 RX queue, 0 TX queues
rte_eth_rx_queue_setup(port_id_, 0, nb_rxd, sock_id, nullptr, pool_);
rte_eth_dev_start(port_id_);
rte_eth_allmulticast_enable(port_id_);                           // 3. enable multicast reception on physical NICs

// Hot-path loop: zero syscalls, zero allocations, zero copies
std::array<rte_mbuf*, 32> pkts{};
std::uint16_t n = rte_eth_rx_burst(port_id_, 0, pkts.data(), 32);
for (std::uint16_t i = 0; i < n; ++i) {
    if (auto payload = parse_udp_payload(pkts[i])) {             // strip 14B Eth + IHL*4 IPv4 + 8B UDP
        on_packet(*payload);                                     // pass in-place span straight to decoder
    }
    rte_pktmbuf_free(pkts[i]);                                   // return buffer to mempool immediately
}
```

1. **Verifying the entire DPDK pipeline without a physical NIC**
   - **Virtual pcap PMD**: On dev machines or WSL1 without hugepages or a `vfio-pci` NIC, run `dpdk_sub <ref_log> --pcap <in.pcap>`. `DpdkRecvBurst` internally builds the EAL flags `--no-huge --no-pci --in-memory --vdev=net_pcap0,rx_pcap=<in.pcap>`, exercising the full EAL init, mbuf pool, header stripping, decoding, cold-path retransmission, and book verification pipeline; on a real NIC, invoke `dpdk_sub <ref_log> --pci <BDF> --hugepages`.

2. **Hot/cold split and two real-host deployment pitfalls**
   - **Start the cold TCP retransmit thread before `rte_eal_init` and exclude the hot core**: `rte_eal_init(--lcores=0)` pins the **calling thread's** CPU affinity mask to CPU 0. Any `std::thread` spawned afterward inherits that single-core mask on real Linux and contends directly with the spinning DPDK core. `dpdk_sub.cpp` creates `RetransmitWorker` first and explicitly removes core 0 from its affinity mask before constructing `DpdkRecvBurst`.
   - **Never exit live `--pci` mode on a fixed empty-poll count**: Offline `.pcap` playback stops after consecutive empty bursts hit EOF, which would prematurely exit a quiet live feed. The code records packet activity and extends the idle deadline on subsequent idle checks; the default idle timeout is 20 s, so silent stretches like lunch breaks require channel heartbeats or a larger `--timeout-sec`.

3. **Current implementation limits to address before production**
   - **Core and NUMA placement**: `dpdk_receiver.h` currently hard-codes `--lcores=0` (production hosts avoid housekeeping CPU 0 and pick an isolated core) and passes `rte_socket_id()` (the lcore's node) to `rte_pktmbuf_pool_create`; multi-socket hosts should place the pool on `rte_eth_dev_socket_id(port_id_)`.
   - **Single feed, zero TX queues, and no checksum verification**: `dpdk_sub` currently consumes a single feed with no A/B arbitration, configures 0 TX queues (so it cannot emit IGMP joins and relies on static switch forwarding), and skips IPv4/UDP checksum verification in `parse_udp_payload`.
