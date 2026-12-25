---
title: "内核旁路与 DPDK：怎么绕开 Linux 协议栈收包"
date: 2026-12-25
lastmod: 2026-12-25
slug: "kernel-bypass-dpdk"
description: "标准 socket 收包要过网卡中断、软中断、sk_buff、内核协议栈和用户态拷贝，单包耗时在几到十几微秒且尾部抖动大。这篇讲 DPDK 怎么靠 PMD 绑核轮询、大页、mbuf 对象池和 NUMA 亲和把网卡队列直通用户态；重点讲清楚拿掉内核后 UDP、TCP、ARP、IGMP 谁来管，对比 SO_BUSY_POLL、io_uring、OpenOnload、ef_vi 与 DPDK，最后落到订单簿项目的真实 DPDK 收包实现与部署坑。"
summary: "DPDK 把网卡驱动搬到用户态，用独占核轮询网卡硬件队列，省掉中断、内核协议栈与数据拷贝，将收包压到 1 µs 级别；代价是内核彻底退出，TCP/ARP/IGMP 全部消失。行情系统通常让热路径 UDP 走 DPDK（手剥 Eth/IPv4/UDP 头），冷路径 TCP 重传留给另一块普通内核网卡，或用 OpenOnload 这类用户态协议栈。"
toc: true
math: false
group: cpplinux
topic: net
weight: 122
---

用标准 [socket](/zh/ref/socket-programming/) 收一个行情包，数据要依次经过网卡 DMA、硬中断、软中断、内核协议栈、`sk_buff` 拷贝和线程唤醒，单包通常在 5–15 µs，遇到调度或中断合并还会拉出几十微秒的尾延迟。内核旁路（kernel bypass）把中间整个内核对象与协议栈拿掉，让用户态程序直接读写网卡的硬件收发队列，把收包压到 1 µs 左右——但拿掉内核之后，原本内核替你干的 TCP、ARP、IGMP 也全都没了。下面从开销来源讲起，拆清 DPDK 的四根支柱、无内核时的协议分工、同类路线选型，以及订单簿项目的实际落地代码。

## 1. 走内核 socket 收包慢在哪 {#kernel-path-cost}

<svg viewBox="0 0 760 284" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="普通内核 socket 收包与 DPDK 内核旁路对比：上方内核路径经过 DMA、硬/软中断、sk_buff 协议栈、socket 缓冲唤醒与拷贝到用户态（约 5 到 15 微秒且有尾抖动）；下方 DPDK 路径网卡 DMA 直接写入用户态大页 mbuf 环，独占核 PMD 轮询后原地剥头处理（约 0.5 到 1.5 微秒）" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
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
  <text class="d1ttl" x="30" y="39">普通内核 socket 路径（典型量级 ~5–15 µs，有中断与调度尾抖动）</text>
  <rect class="d1sv" x="28" y="54" width="122" height="52" rx="6"/>
  <text class="d1sm" x="89" y="75" text-anchor="middle">网卡 DMA</text>
  <text class="d1mut" x="89" y="94" text-anchor="middle">写入内核环</text>
  <rect class="d1q" x="174" y="54" width="122" height="52" rx="6"/>
  <text class="d1sm" x="235" y="75" text-anchor="middle">硬中断 + 软中断</text>
  <text class="d1mut" x="235" y="94" text-anchor="middle">NAPI 调度</text>
  <rect class="d1q" x="320" y="54" width="122" height="52" rx="6"/>
  <text class="d1sm" x="381" y="75" text-anchor="middle">内核协议栈</text>
  <text class="d1mut" x="381" y="94" text-anchor="middle">分配 sk_buff 解包</text>
  <rect class="d1cl" x="466" y="54" width="122" height="52" rx="6"/>
  <text class="d1sm" x="527" y="75" text-anchor="middle">socket 缓冲</text>
  <text class="d1mut" x="527" y="94" text-anchor="middle">唤醒用户线程</text>
  <rect class="d1cl" x="612" y="54" width="120" height="52" rx="6"/>
  <text class="d1sm" x="672" y="75" text-anchor="middle">read / recvmmsg</text>
  <text class="d1mut" x="672" y="94" text-anchor="middle">syscall 拷到 buf</text>
  <path class="d1net" d="M150,80 L171,80" marker-end="url(#d1r)"/>
  <path class="d1net" d="M296,80 L317,80" marker-end="url(#d1r)"/>
  <path class="d1net" d="M442,80 L463,80" marker-end="url(#d1r)"/>
  <path class="d1net" d="M588,80 L609,80" marker-end="url(#d1r)"/>
  <rect class="d1no" x="16" y="136" width="728" height="106" rx="8"/>
  <text class="d1ttl" x="30" y="159">DPDK 内核旁路路径（典型量级 ~0.5–1.5 µs，零中断、零拷贝、独占 1 核）</text>
  <rect class="d1sv" x="28" y="174" width="140" height="52" rx="6"/>
  <text class="d1sm" x="98" y="195" text-anchor="middle">网卡 DMA</text>
  <text class="d1mut" x="98" y="214" text-anchor="middle">直写大页 mbuf 环</text>
  <rect class="d1io" x="196" y="174" width="186" height="52" rx="6"/>
  <text class="d1sm" x="289" y="195" text-anchor="middle">PMD 独占核轮询</text>
  <text class="d1mut" x="289" y="214" text-anchor="middle">rte_eth_rx_burst（无中断）</text>
  <rect class="d1io" x="410" y="174" width="186" height="52" rx="6"/>
  <text class="d1sm" x="503" y="195" text-anchor="middle">用户态原地剥头</text>
  <text class="d1mut" x="503" y="214" text-anchor="middle">Eth + IPv4 + UDP → 业务回调</text>
  <rect class="d1cl" x="624" y="174" width="108" height="52" rx="6"/>
  <text class="d1sm" x="678" y="195" text-anchor="middle">归还对象池</text>
  <text class="d1mut" x="678" y="214" text-anchor="middle">rte_pktmbuf_free</text>
  <path class="d1ln" d="M168,200 L193,200" marker-end="url(#d1a)"/>
  <path class="d1ln" d="M382,200 L407,200" marker-end="url(#d1a)"/>
  <path class="d1ln" d="M596,200 L621,200" marker-end="url(#d1a)"/>
  <text class="d1mut" x="380" y="266" text-anchor="middle">注：绕开内核后没有 TCP / ARP / IGMP；热路径收 UDP 行情，冷路径重传走另一块普通内核网卡。</text>
</svg>

1. **硬中断与软中断带来的延迟和抖动**
   - **每次收包都要打断 CPU**：网卡 DMA 把帧写进内存环后触发硬中断，CPU 保存现场、跑完上半部再触发 `NET_RX_SOFTIRQ` 软中断（NAPI 轮询），这本身就要花掉几微秒。
   - **中断合并放大尾部延迟**：现代网卡为了压低 CPU 占用，默认开启中断合并（interrupt coalescing）——攒够几个包或等几十微秒才发一次中断，对吞吐友好，对低延迟行情却是灾难。

2. **通用协议栈与 `sk_buff` 分配拷贝**
   - **每包走完一整套通用检查**：内核要为每个包分配 `sk_buff` 元数据结构体，再依次过 Netfilter/iptables 钩子、路由表、IP 校验、传输层查表、入队到 socket 接收缓冲区。
   - **额外一次系统调用与内存拷贝**：用户态调 `read` / `recvmmsg` 仍需陷入内核（特权级切换 + 缓存污染），再把数据从内核 `sk_buff` 拷进用户态缓冲区。

3. **休眠唤醒让 CPU 缓存变冷**
   - **哪怕用 `epoll` 也躲不开唤醒代价**：线程睡在 `epoll_wait` 上被唤醒，不仅要付调度器切换的几微秒，更重要的是这段时间别的任务已经把 L1/L2 缓存洗掉，醒来后解析行情的第一批访存全是 cache miss。

## 2. DPDK 怎么做到用户态零中断零拷贝：四根支柱 {#dpdk-pillars}

DPDK（Data Plane Development Kit）不是一套协议栈，而是一套**把网卡控制权从内核接管到用户态的驱动与内存框架**，核心靠四根支柱把上面的开销逐个拆掉：

1. **PMD（Poll Mode Driver）：用独占核忙轮询换掉硬件中断**
   - **接管网卡**：通过 `vfio-pci`（或 `uio`）驱动把网卡的 PCIe BAR 寄存器和 DMA 描述符环直接映射进用户态进程地址空间；Linux 内核从此不再感知这块网卡。
   - **零中断批量拉包**：独占一颗绑定的 CPU 核（配合 `isolcpus` / `nohz_full` 避开内核调度与时钟滴答），死循环调 `rte_eth_rx_burst()` 一次取最多 32 个包——没有硬中断、没有软中断、没有系统调用、线程永不休眠，L1/L2 缓存始终热着。
   - **代价**：这颗核 CPU 占用率永远是 100%，且绝对不能和其他线程混跑在同一颗核上。

2. **Hugepage 大页：压低页表级数和 dTLB miss**
   - **减少 TLB 条目消耗**：普通 4 KiB 页下，一块 1 GiB 的收包缓冲池需要 26 万个页表项，dTLB 根本装不下，频繁触发页表遍历（page walk）；换成 2 MiB 或 1 GiB 大页后，只需 512 项甚至 1 项即可覆盖整块内存池。
   - **大页同时锁在物理内存中**：不会被换出到磁盘，网卡 DMA 地址始终有效，不会在热路径触发缺页异常。

3. **预分配对象池与零拷贝（`rte_mempool` / `rte_mbuf`）**
   - **热路径零动态分配**：启动时通过 `rte_pktmbuf_pool_create()` 一次性在大页里切好固定数量的 `rte_mbuf` 对象（总数常选 `2^n - 1` 如 `8191`，对底层定长环形池对齐最友好），并为每个核配本地缓存（例如 256 个），取还都不必抢共享锁。
   - **原地读取、用完即还**：网卡 DMA 直接把报文写进 `mbuf` 的数据区；业务侧用 `rte_pktmbuf_mtod()` 拿到指针原地解析，处理完立刻 `rte_pktmbuf_free()` 归还对象池——**全程零数据拷贝**，但绝不能把指向 `mbuf` 内部的视图留到 `free` 之后再用。

4. **NUMA 亲和性与无锁环（`rte_ring`）**
   - **就近分配避免跨槽访存**：通过 `rte_eth_dev_socket_id()` 查网卡插在哪个 PCIe 根槽对应的 NUMA 节点，把 `mempool`、RX 队列和轮询 lcore 全绑在同一个节点上，避免跨 UPI/QPI 总线访存。
   - **跨核只传指针不拷包**：确实需要把数据交给其他核处理（如异步落盘或冷路径重传）时，走无锁 `rte_ring`（或自建 `SpscQueue`）只传递指针或轻量请求结构体。

## 3. 拿掉内核之后，TCP、ARP 和 IGMP 谁来管 {#no-kernel-protocols}

**核心事实：DPDK 只管把 L2 原始以太网帧搬进用户态，不包含 IP、UDP 或 TCP 协议栈。** 网卡一旦绑定给 DPDK，内核里的 TCP 状态机、ARP 表和 IGMP 订阅全部消失——工程上按协议冷热拆成三件事处理：

1. **热路径 UDP 行情：用户态自己剥三层包头**
   - **UDP 无握手无状态，手拆极其便宜**：从 `mbuf` 首地址依次跳过 **14 B Ethernet II 头**（检查 `ether_type == 0x0800`）、**IPv4 头**（按 `version_ihl & 0x0F` 乘 4 算真实头长，不能写死 20 B；校验协议号为 `IPPROTO_UDP` 且目的 IP 匹配）和 **8 B UDP 头**（校验目的端口，用 `dgram_len - 8` 算出载荷长度并核对不超过帧长），剩下的连续字节直接交给业务解码器。
   - **组播接收与对齐细节**：网卡被 DPDK 接管后默认只收发往本机 MAC 的单播帧，收组播需调 `rte_eth_allmulticast_enable()`（或配组播 MAC 过滤）；读三层头字段用 `memcpy` 到栈结构体再读取，避开未对齐访问与严格别名 UB。

2. **需要 TCP 时怎么解决：三条工程路线**
   - **冷热双网卡分工（行情系统最常见）**：服务器配多块网卡——专用网卡绑给 DPDK 只收组播 UDP 行情，**另一块普通网卡留在 Linux 内核里跑标准 TCP socket**，负责缺口重传、运维监控与登录控制，完全没必要在 DPDK 上从零重写 TCP。
   - **网卡硬件分流（Flow Bifurcation，如 Mellanox `mlx5`）**：同一块网卡同时留给内核和 DPDK，网卡硬件按流规则只把匹配行情组播五元组的 UDP 队列导进用户态 DPDK，ARP、IGMP、TCP 等控制面流量照常走内核。
   - **用户态 TCP 协议栈（极速报盘场景）**：最省事的是网卡厂商内核旁路库 **OpenOnload**（Solarflare）或 **ExaSOCK**（Exablaze）——通过 `LD_PRELOAD` 拦截标准 `socket` / `epoll` / `read` / `write` 在用户态跑完完整 TCP 协议栈，业务代码几乎不用改；或者基于 DPDK 引入 **F-Stack**（移植 FreeBSD 协议栈）、Seastar、mTCP；只有极少数团队会针对单条报盘连接手写最小子集 TCP。

3. **ARP 与 IGMP 怎么补**
   - **机房静态配置**：托管机房里最常见做法是在直连交换机上给行情网口配置静态组播转发，接收端无需发 IGMP 就能收到流。
   - **用户态自拼或硬件分流**：若必须动态加组或解析网关 MAC，要么由程序自己在用户态拼一个几十字节的 IGMP / ARP 帧经 TX 队列发出，要么走上面的 Flow Bifurcation 交给内核处理。

## 4. 低延迟网络路线怎么选 {#route-comparison}

把常见收包路线按“绕开内核的程度”从浅到深排成一张表（延迟列为行业典型量级参考，非本项目物理网卡实测数据）：

| 路线 | 省掉的环节 | 典型单向收包延迟 | 保留标准 TCP / socket | 代价与适用场景 |
|---|---|---|---|---|
| 标准 `epoll` / `recvmsg` | 无（全走内核） | ~5–15 µs（有尾抖动） | 是 | 通用并发，几万连接首选 |
| `SO_BUSY_POLL` | 硬件中断唤醒与休眠 | ~3–8 µs | 是 | 内核态短轮询，改动最小，仍过协议栈 |
| `io_uring`（`SQPOLL`） | 系统调用切换 | ~3–6 µs | 是 | 批量异步提交，适合高吞吐网络与磁盘 |
| **OpenOnload** / ExaSOCK | 内核协议栈、中断、系统调用 | ~1–2 µs | **是（`LD_PRELOAD`）** | 绑定专用网卡，极速报盘 TCP 与行情皆宜 |
| **DPDK** / `ef_vi` | 整个内核网络栈与拷贝 | ~0.5–1.5 µs | 否（裸以太网帧） | 独占核 + 大页，最适合无状态 UDP 行情 |
| **FPGA 硬件解码** | PCIe 与 CPU 解析延迟 | < 1 µs | 否 | 硬件研发成本高，极速做市与硬件风控 |

1. **什么时候没必要上 DPDK**
   - **以 TCP 为主或需要管理上万条连接**：自己维护完整 TCP 协议栈的复杂度远高于收益；要么用常规内核 `epoll`，要么换带 OpenOnload 的旁路网卡。
   - **延迟预算在几十微秒以上**：调好绑核、中断亲和、关闭中断合并以及非阻塞 `recvmmsg` 忙轮询已经够用，运维简单得多。

2. **什么时候最适合上 DPDK**
   - **托管机房纯 UDP 组播行情接收**：协议极简（剥三层头就是业务帧）、不需要发包状态机、要求压平 P99/P999 尾抖动，且有专用物理网卡和隔离核可用。

## 5. 实战落地：订单簿项目的 DPDK 收包实现 {#orderbook-impl}

在 [订单簿项目](/zh/projects/orderbook-structure/) 里，用户态 DPDK 收包（`include/net/dpdk_receiver.h`）和内核态 UDP 收包（`include/net/udp_receiver.h`）挂在同一个模板入口 `poll(on_packet)` 后面，下游共用同一套深交所 Binary 解码、`ChannelSequencer` 和 `BookBuilderSZ`：

```cpp
// dpdk_receiver.h 核心骨架：EAL 初始化 → mbuf 池 → 批量轮询 → 剥头 → 归还
rte_eal_init(argc, argv);                                        // 1. 启动 EAL（绑核、大页或 --no-huge）
pool_ = rte_pktmbuf_pool_create("SZSE_MBUF_POOL", 8191, 256, 0,
                                RTE_MBUF_DEFAULT_BUF_SIZE, rte_socket_id());
rte_eth_dev_configure(port_id_, /*rxq=*/1, /*txq=*/0, &conf);    // 2. 纯收行情：1 RX 队列、0 TX 队列
rte_eth_rx_queue_setup(port_id_, 0, nb_rxd, sock_id, nullptr, pool_);
rte_eth_dev_start(port_id_);
rte_eth_allmulticast_enable(port_id_);                           // 3. 物理网卡收组播需开全组播放行

// 热路径主循环：零系统调用、零动态分配、零拷贝
std::array<rte_mbuf*, 32> pkts{};
std::uint16_t n = rte_eth_rx_burst(port_id_, 0, pkts.data(), 32);
for (std::uint16_t i = 0; i < n; ++i) {
    if (auto payload = parse_udp_payload(pkts[i])) {             // 手剥 14B Eth + IHL*4 IPv4 + 8B UDP
        on_packet(*payload);                                     // 原地视图直传解码器，零拷贝
    }
    rte_pktmbuf_free(pkts[i]);                                   // 处理完立刻归还对象池
}
```

1. **没有物理网卡也能离线验通整条 DPDK 链路**
   - **虚拟 pcap PMD**：开发机或 WSL1 没有大页和绑定 `vfio-pci` 的网卡时，用户只需执行 `dpdk_sub <ref_log> --pcap <in.pcap>`，`DpdkRecvBurst` 内部会自动拼装 `--no-huge --no-pci --in-memory --vdev=net_pcap0,rx_pcap=<in.pcap>` 传给 `rte_eal_init`，即可离线跑通完整的 EAL、mbuf 池、剥头、解码、冷路径重传与建簿对拍；切到物理网卡则传 `dpdk_sub <ref_log> --pci <BDF> --hugepages`。

2. **冷热路径分工与两个真机部署坑**
   - **冷路径 TCP 重传必须先于 `rte_eal_init` 启动并排除热核**：`rte_eal_init(--lcores=0)` 会把**当前调用线程**的 CPU 亲和掩码钉死在 0 号核；如果之后再创建冷路径 TCP 重传线程 `RetransmitWorker`，真机 Linux 下新建子线程会继承调用线程的单核掩码，直接和 DPDK 热核挤在同一颗核上互抢 CPU。正确顺序是在 `dpdk_sub.cpp` 里**先创建冷线程并显式把核心 0 从其亲和掩码中剔除**，再初始化 `DpdkRecvBurst`。
   - **实盘 `--pci` 不能用固定空轮询次数退出**：离线 `.pcap` 读到文件尾靠连续空轮询判定结束，但实盘遇到盘前静默会误触发退出。当前代码在收包时置位活跃标志，并在后续空轮询检查时顺延空闲截止时间；默认空闲超时为 20 s，若跨越无行情静默时段（如午休），需要上游持续发频道心跳或调大 `--timeout-sec`。

3. **当前演示实现的已知边界（上实盘前需补齐）**
   - **核心与 NUMA 配置**：当前 `dpdk_receiver.h` 硬编码 `--lcores=0`（生产机通常避开 0 号核而用专用隔离核），且 `rte_pktmbuf_pool_create` 传的是当前 lcore 的 `rte_socket_id()`，在多路 NUMA 机器上应改为绑定网卡所在的 `rte_eth_dev_socket_id(port_id_)`。
   - **单路、无发包与未验校验和**：`dpdk_sub` 当前只收单路组播（不含 A/B 双路仲裁），配置了 0 个 TX 队列（因此不能主动发 IGMP 加组报文，依赖交换机静态转发），且 `parse_udp_payload` 未做 IPv4/UDP 校验和校验。
