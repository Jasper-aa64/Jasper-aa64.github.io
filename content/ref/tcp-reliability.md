---
title: "TCP and UDP: Reliable Transport, Byte Streams, and Protocol Trade-Offs"
date: 2026-11-02
lastmod: 2026-12-24
slug: "tcp-reliability"
description: "IP only provides best-effort packet delivery. UDP adds minimal framing on top of IP while preserving datagram boundaries without reliability; TCP builds a reliable, ordered byte stream via sequence numbers, acknowledgments, retransmission, flow control, and congestion control. Covers TCP vs. UDP trade-offs, MTU fragmentation and multicast, RTO/fast retransmit/SACK, rwnd/cwnd, coalesced and partial reads with length-prefix framing, Nagle + Delayed ACK stalls, and Keepalive vs. application heartbeats."
summary: "Compares TCP byte-stream and UDP datagram semantics and trade-offs; covers TCP sequence numbers, cumulative ACK, RTO, fast retransmit, SACK, rwnd flow control, and cwnd congestion control; explains why byte streams produce coalesced/partial reads and how to frame messages, plus Nagle/Delayed ACK and Keepalive vs. application heartbeats."
toc: true
math: true
group: cpplinux
topic: net
weight: 119
---

IP only provides best-effort packet delivery: congested router queues drop packets, multipath routing reorders them, and link-layer retries can duplicate them. The transport layer builds two contrasting abstractions on top of IP: UDP preserves datagram boundaries without guaranteeing delivery, while TCP removes message boundaries and delivers an ordered, gap-free, deduplicated byte stream until the connection fails. Connection lifecycle is covered in [TCP States](/zh/ref/tcp-states/) (Chinese) and the system-call interface in [Socket Programming](/zh/ref/socket-programming/) (Chinese); this page focuses on TCP vs. UDP models, TCP reliability and rate control, and practical byte-stream issues (framing, small-packet latency, and liveness detection).

## 1. TCP and UDP: Transport Models and Trade-Offs

### 1.1 Core Differences: Byte Stream vs. Datagram {#tcp-vs-udp}

The two protocols diverge on two axes: whether the application is willing to wait for kernel retransmission to get complete, in-order delivery, and whether it sees a continuous byte stream or discrete datagrams.

| Dimension | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (3-way handshake, 4-way teardown) | Connectionless; sends directly to a target address |
| Delivery | Ordered, gap-free, deduplicated delivery until the connection fails | Best-effort; may drop, reorder, or duplicate |
| Boundaries | Unstructured byte stream; `send` boundaries are not preserved | Preserves datagram boundaries; one `sendto` maps to one `recvfrom` |
| Rate control | Bounded by receive window `rwnd` (flow) and congestion window `cwnd` (congestion) | None; sends as fast as the application writes |
| Header size | 20–60 B (20 B fixed + options) | Fixed 8 B (source port, dest port, length, checksum) |
| Delivery scope | Unicast only (1-to-1) | Unicast, broadcast, and multicast (1-to-many) |

### 1.2 UDP Mechanics: Datagram Boundaries, MTU Fragmentation, Receive-Buffer Overflow, and Multicast {#udp}

1. **Minimal header and discrete datagrams**
   - **8-byte header**: UDP adds only source port, destination port, total length, and checksum over IP, keeping no connection state, sequence numbers, or retransmission timers.
   - **Message boundaries preserved**: One `sendto` emits one UDP datagram and one `recvfrom` consumes that entire datagram; if the user buffer is smaller than the datagram, trailing bytes are truncated and discarded rather than left for the next read.

2. **MTU limit and IP fragmentation risk**
   - **1472 B maximum payload**: Standard Ethernet MTU is 1500 B; subtracting an option-free 20 B IPv4 header and the 8 B UDP header leaves at most 1472 B without fragmentation (1452 B over IPv6, less through tunnels).
   - **Oversized datagrams are fragmented or dropped**: Without DF (Don't Fragment), IPv4 routers fragment an oversized packet, and losing any one fragment discards the whole datagram. With DF set, or over IPv6 where routers never fragment, the packet is dropped and an ICMP error is returned. Low-latency UDP protocols typically cap each datagram at 1200–1400 B.

3. **Receive-buffer overflow on the local host (a very common source of loss)**
   - **No receive auto-tuning for UDP**: Unlike TCP, the kernel never grows a UDP receive buffer on its own; if the application falls slightly behind, the socket queue fills and the host silently drops packets.
   - **Tuning and diagnosis**: Raise `net.core.rmem_max` and set `SO_RCVBUF` explicitly. Confirm local drops with the `RcvbufErrors` counter in `/proc/net/snmp` (or `netstat -su`) and the `SO_RXQ_OVFL` ancillary message.
   - **One slow thread drops both feeds**: If the same slow thread reads feeds A and B, both socket queues overflow together and A/B redundancy cannot help.

4. **Multicast distribution and A/B redundancy**
   - **Native 1-to-many multicast**: A sender transmits one copy to a multicast group address and switches/routers replicate it to all subscribed receivers, matching exchange market-data distribution.
   - **The kernel never holds back later datagrams**: After a loss, later datagrams are still delivered immediately; the application sequencer decides whether to buffer, recover, or skip. Feed handlers typically arbitrate dual A/B multicast feeds to mask single-feed drops, falling back to out-of-band TCP range retransmission by application sequence number only when both feeds miss a packet.

### 1.3 Protocol Selection: When to Use TCP vs. UDP {#when-udp}

> **The essence of choosing UDP vs. TCP: whether you prefer to handle packet loss in the application or wait for kernel retransmission**.

- **Choose TCP**: Workloads that require strict completeness and ordering and can tolerate head-of-line (HoL) blocking, where data that has already arrived must wait until an earlier gap is filled—such as RPC, database protocols, order-entry gateways, and gap recovery streams.
- **Choose UDP**:
  - **Freshness beats completeness**: Real-time voice/video and games gain nothing from stale retransmitted frames; waiting stalls newer frames, so dropping or using forward error correction (FEC) is preferable.
  - **1-to-many low-latency multicast**: Exchange tick feeds must fan out simultaneously without slow receivers stalling others.
  - **Single-round-trip or custom user-space transports**: DNS fits in a single request/response packet without handshake overhead; QUIC (HTTP/3) runs over UDP to implement per-stream recovery and congestion control in user space, avoiding TCP connection-level HoL blocking and slow kernel rollout.

## 2. TCP Reliability: Sequence Numbers, ACKs, and Retransmission

### 2.1 Sequence Numbers and Cumulative ACK {#cumulative-ack}

- **Byte-level numbering and wraparound**: TCP assigns a 32-bit sequence number to every byte in the stream; the header `seq` is the number of the first byte in that segment. Numbers wrap at $2^{32}$, and the timestamp option (PAWS) keeps late segments from an earlier wrap from being accepted.
- **Cumulative ACK semantics**: Returning `ack = N` certifies that all bytes before `N` have been received in order and the receiver next expects `N`. **An ACK only means the peer's kernel has the bytes, not that the peer application has read or processed them**, so order entry still needs application-level acknowledgments.
- **Reordering buffer, deduplication, and head-of-line blocking**: Segments arriving past a gap are held in the kernel's out-of-order queue and cannot be handed to `recv` yet (this is **head-of-line blocking**), while `ack` stays pinned at the gap; once the missing bytes arrive, `ack` jumps past the entire contiguous range. Duplicate segments are dropped by comparing sequence numbers.
- **Core takeaway**: **One byte-numbering scheme handles ordering, deduplication, and gap localization simultaneously**.

### 2.2 Timeout Retransmission and RTO Estimation {#rto}

1. **Why RTO must track RTT dynamically**
   - **Fixed timeouts fail across paths**: Intra-datacenter RTT is tens of microseconds while transoceanic RTT is 100–200 ms; too short triggers spurious retransmissions on minor jitter, while too long stalls recovery after real loss.
   - **RFC 6298 update order (variance first, then the mean)**: The first sample sets $\text{SRTT} = R,\ \text{RTTVAR} = R/2$. For each later sample $R$, update the variation $\text{RTTVAR}$ using the **old $\text{SRTT}$**, then update $\text{SRTT}$; the margin widens as jitter increases:

$$
\begin{aligned}
\text{RTTVAR} &\leftarrow \tfrac{3}{4}\,\text{RTTVAR} + \tfrac{1}{4}\,\lvert \text{SRTT} - R \rvert \\
\text{SRTT} &\leftarrow \tfrac{7}{8}\,\text{SRTT} + \tfrac{1}{8}\,R \\
\text{RTO} &= \text{SRTT} + 4\,\text{RTTVAR}
\end{aligned}
$$

2. **Three key engineering details**
   - **Linux 200 ms floor and tuning**: The floor applies to the variance term, not the total, so RTO starts at about $\text{SRTT} + 200\ \text{ms}$ (`ss -ti` often shows 201–204 ms). The maximum is 120 s, and the initial value is 1 s before any RTT sample exists. On low-latency internal networks, lower the floor per route with `ip route ... rto_min`.
   - **Retransmission ambiguity (Karn's algorithm and timestamps)**: Without timestamps, an ACK for a retransmitted segment could acknowledge either the original or the retry, so Karn's algorithm excludes it from RTT estimation. TCP timestamps, on by default in Linux, identify which transmission was acknowledged and remove the ambiguity.
   - **Exponential backoff**: Repeated timeouts on the same segment double RTO each time (e.g., 1 s → 2 s → 4 s) to avoid pouring traffic into a congested path.

### 2.3 Fast Retransmit and RACK-TLP on Modern Linux {#fast-retransmit}

- **Classic model: three duplicate ACKs trigger fast retransmit**: Each out-of-order segment arriving after a gap prompts an immediate duplicate ACK pinned at the gap; upon receiving 3 consecutive duplicate ACKs, the sender retransmits the missing segment without waiting for an RTO of 200 ms or more.
- **Tail-loss blind spot**: Fast retransmit needs later segments to generate duplicate ACKs. If the last segment is lost, which is typical of small RPCs and order entry, nothing follows it and the classic model can only wait for RTO.
- **Modern Linux uses RACK-TLP by default**: With SACK, loss detection is time-based (RACK), and **Tail Loss Probe (TLP)** sends a probe, usually the last segment again, after about 2 RTTs without an ACK to elicit feedback or fill the hole directly. **With only one segment in flight**, however, Linux adds roughly 200 ms (`rto_min`) to allow for a delayed ACK, so a lone small message gains little unless `rto_min` is lowered.

<svg viewBox="0 0 760 440" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Sender sends seq 1 to 5 and seq 2 is lost; receiver sends ack 2 for seq 1, then three duplicate ack 2 replies for seq 3, 4, 5; sender immediately retransmits seq 2 and receiver acknowledges up to ack 6" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .rl1bg  { fill: #fbfaf7; }
    .rl1ax  { stroke: #6b6558; stroke-width: 2; fill: none; }
    .rl1d   { stroke: #2f6f9f; stroke-width: 1.5; fill: none; }
    .rl1a   { stroke: #6f8f3f; stroke-width: 1.5; fill: none; }
    .rl1rt  { stroke: #bc4c00; stroke-width: 2; fill: none; }
    .rl1x   { stroke: #cf222e; stroke-width: 2.2; fill: none; }
    .rl1ink { fill: #1c1b18; font-size: 12.5px; }
    .rl1mut { fill: #6b6558; font-size: 12px; }
    .rl1ttl { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .rl1red { fill: #cf222e; font-size: 12px; }
    .rl1org { fill: #bc4c00; font-size: 12.5px; }
    .rl1hd  { fill: #6b6558; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1bg { fill: #17161b; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1ax { stroke: #a19caf; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1d { stroke: #6cb6e8; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1a { stroke: #8fb257; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1rt { stroke: #f0883e; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1x { stroke: #ff7b72; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1ink, :root:is([data-theme="dark"], [data-theme="black"]) .rl1ttl { fill: #e9e7ef; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1mut { fill: #a19caf; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1red { fill: #ff7b72; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1org { fill: #f0883e; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl1hd { fill: #a19caf; }
  </style>
  <defs><marker id="rl1m" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="rl1hd"/></marker></defs>
  <rect class="rl1bg" x="0" y="0" width="760" height="440" rx="10"/>
  <text class="rl1ttl" x="150" y="40" text-anchor="middle">Sender</text>
  <text class="rl1ttl" x="610" y="40" text-anchor="middle">Receiver</text>
  <path class="rl1ax" d="M150,52 L150,384"/>
  <path class="rl1ax" d="M610,52 L610,384"/>
  <path class="rl1d" d="M150,70 L608,120" marker-end="url(#rl1m)"/>
  <path class="rl1d" d="M150,95 L380,120"/>
  <path class="rl1x" d="M382,114 L394,126 M394,114 L382,126"/>
  <text class="rl1red" x="400" y="113">lost</text>
  <path class="rl1d" d="M150,120 L608,170" marker-end="url(#rl1m)"/>
  <path class="rl1d" d="M150,145 L608,195" marker-end="url(#rl1m)"/>
  <path class="rl1d" d="M150,170 L608,220" marker-end="url(#rl1m)"/>
  <path class="rl1a" d="M610,120 L152,170" marker-end="url(#rl1m)"/>
  <path class="rl1a" d="M610,170 L152,220" marker-end="url(#rl1m)"/>
  <path class="rl1a" d="M610,195 L152,245" marker-end="url(#rl1m)"/>
  <path class="rl1a" d="M610,220 L152,270" marker-end="url(#rl1m)"/>
  <path class="rl1rt" d="M150,270 L608,320" marker-end="url(#rl1m)"/>
  <path class="rl1a" d="M610,320 L152,370" marker-end="url(#rl1m)"/>
  <text class="rl1ink" x="140" y="74" text-anchor="end">seq 1</text>
  <text class="rl1ink" x="140" y="99" text-anchor="end">seq 2</text>
  <text class="rl1ink" x="140" y="124" text-anchor="end">seq 3</text>
  <text class="rl1ink" x="140" y="149" text-anchor="end">seq 4</text>
  <text class="rl1ink" x="140" y="174" text-anchor="end">seq 5</text>
  <text class="rl1org" x="140" y="274" text-anchor="end">retransmit seq 2</text>
  <text class="rl1ink" x="620" y="124">ack 2</text>
  <text class="rl1ink" x="620" y="174">ack 2 (dup 1)</text>
  <text class="rl1ink" x="620" y="199">ack 2 (dup 2)</text>
  <text class="rl1ink" x="620" y="224">ack 2 (dup 3)</text>
  <text class="rl1ink" x="620" y="324">ack 6</text>
  <text class="rl1mut" x="24" y="408">Numbers denote segments. seq 3, 4, 5 are buffered, but ack stays pinned at gap 2 (3 duplicate ACKs).</text>
  <text class="rl1mut" x="24" y="428">On the 3rd duplicate ACK, sender retransmits seq 2 immediately; once filled, receiver jumps to ack 6.</text>
</svg>

- **Why 3 instead of 1**: One or two duplicate ACKs frequently come from mild packet reordering; three consecutive duplicates strongly indicate true loss. **When later traffic follows the loss, fast retransmit cuts detection from an RTO of hundreds of milliseconds to roughly 1 RTT**.

### 2.4 SACK (Selective Acknowledgment): Retransmitting Only What Is Missing {#sack}

- **Limitation of cumulative ACK**: A cumulative `ack = 2` only identifies the start of the gap and cannot tell the sender which later segments already arrived. Without SACK, NewReno repairs only about one hole per RTT, so recovery from multiple losses is slow.
- **SACK mechanism**: Negotiated during the handshake via `sackOK`, SACK attaches received block ranges to ACK options with an exclusive right edge (e.g., `[3, 6)` means segments 3, 4, and 5 arrived), so the sender retransmits only the missing holes. Enabled by default on Linux.

## 3. TCP Flow Control: Receive Window and Sliding Window

### 3.1 Receive Window (`rwnd`) and Sliding Window {#rwnd}

- **Problem**: Arriving bytes enter the kernel socket receive buffer until the application drains them with `recv` (see [IO Map](/maps/io-map.zh.html#recv), Chinese); a slow reader would otherwise overflow the buffer.
- **Window advertisement**: Every ACK carries `rwnd`, the remaining free space in the receiver's buffer; the sender ensures unacknowledged bytes in flight never exceed `rwnd`.
- **Sender sliding window**: The stream splits into four regions (acknowledged, sent awaiting ACK, sendable within window, outside window); the middle two form the send window `min(rwnd, cwnd)` (`cwnd` is covered in 4.1). The left edge is the oldest unACKed byte and the right edge is `left edge + min(rwnd, cwnd)`, so each ACK moves both edges right even when the window size is constant. That movement is the "slide".

<svg viewBox="0 0 760 230" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Sender byte stream split into four regions: acknowledged, in-flight awaiting ACK, sendable within window, and outside window; the middle two form the send window min(rwnd, cwnd); each ACK moves both edges right, and a larger rwnd or cwnd moves the right edge further" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .rl0bg  { fill: #fbfaf7; }
    .rl0ok  { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.2; }
    .rl0fly { fill: #f6ddd6; stroke: #c98a76; stroke-width: 1.2; }
    .rl0can { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.2; }
    .rl0no  { fill: #ffffff; stroke: #b9c2cc; stroke-width: 1.2; stroke-dasharray: 4 3; }
    .rl0ink { fill: #1c1b18; font-size: 12.5px; }
    .rl0mut { fill: #6b6558; font-size: 12px; }
    .rl0ttl { fill: #1c1b18; font-size: 13.5px; font-weight: 700; }
    .rl0ln  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0bg { fill: #17161b; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0ok { fill: #23262c; stroke: #3f4650; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0fly { fill: #4a2f2c; stroke: #8f5a4c; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0can { fill: #33421f; stroke: #8fb257; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0no { fill: #17161b; stroke: #3f4650; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0ink, :root:is([data-theme="dark"], [data-theme="black"]) .rl0ttl { fill: #e9e7ef; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0mut { fill: #a19caf; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl0ln { stroke: #a19caf; }
  </style>
  <rect class="rl0bg" x="0" y="0" width="760" height="230" rx="10"/>
  <path class="rl0ln" d="M200,64 L200,56 L520,56 L520,64"/>
  <text class="rl0ttl" x="360" y="46" text-anchor="middle">Send window = min(rwnd, cwnd)</text>
  <rect class="rl0ok" x="40" y="74" width="160" height="44"/>
  <rect class="rl0fly" x="200" y="74" width="160" height="44"/>
  <rect class="rl0can" x="360" y="74" width="160" height="44"/>
  <rect class="rl0no" x="520" y="74" width="200" height="44"/>
  <text class="rl0ink" x="120" y="101" text-anchor="middle">Bytes 1–400</text>
  <text class="rl0ink" x="280" y="101" text-anchor="middle">401–800</text>
  <text class="rl0ink" x="440" y="101" text-anchor="middle">801–1200</text>
  <text class="rl0ink" x="620" y="101" text-anchor="middle">1201+</text>
  <text class="rl0mut" x="120" y="140" text-anchor="middle">Sent &amp; ACKed</text>
  <text class="rl0mut" x="280" y="140" text-anchor="middle">In flight (unACKed)</text>
  <text class="rl0mut" x="440" y="140" text-anchor="middle">Usable window</text>
  <text class="rl0mut" x="620" y="140" text-anchor="middle">Outside window</text>
  <text class="rl0mut" x="200" y="164" text-anchor="middle">↑ Left edge: oldest unACKed byte</text>
  <text class="rl0mut" x="24" y="196">Each ACK slides both edges right; a larger rwnd or cwnd pushes the right edge further (cwnd: see 4.1).</text>
  <text class="rl0mut" x="24" y="216">In-flight bytes must stay in the send buffer until acknowledged in case retransmission is needed.</text>
</svg>

### 3.2 Zero Window and Persist Timer {#zero-window}

- **Zero-window deadlock**: When the receive buffer fills, the peer advertises `rwnd = 0` and the sender pauses. When the application later drains space, the receiver sends a window-update ACK—but pure ACKs consume no sequence numbers and are not retransmitted. If that ACK drops, both sides wait forever.
- **Persist timer recovery**: Upon seeing `rwnd = 0`, the sender starts a persist timer and periodically sends a window probe, forcing the peer to reply with an ACK carrying its current `rwnd`. The RFC model probes with 1 byte of data; Linux normally sends an empty segment with an old sequence number, which elicits an ACK just the same.

### 3.3 Bandwidth-Delay Product (BDP) and Window Scaling {#bdp}

- **Window sets single-connection throughput ceiling**: A sender can transmit at most one window per RTT, capping throughput at $\text{Window} / \text{RTT}$. Filling a link requires a window at least equal to the BDP:

$$
\text{BDP} = 1\ \text{Gbit/s} \times 20\ \text{ms} = 125\ \text{MB/s} \times 0.02\ \text{s} = 2.5\ \text{MB}
$$

- **Window Scale option**: The 16-bit TCP header window field maxes out at 64 KiB, far below the BDP of long, fast paths (though 10 Gbit/s × 50 µs inside a datacenter is only 62.5 KB); negotiating Window Scale during the handshake (see [TCP States 1.6](/zh/ref/tcp-states/#handshake-options), Chinese) left-shifts the field by up to 14 bits (up to 1 GiB).
- **Linux auto-tuning caveat**: Linux automatically scales receive buffers using `net.ipv4.tcp_rmem`; manually calling `setsockopt(SO_RCVBUF)` disables auto-tuning for that socket. If you must set it, do so before `connect` / `listen` so it can affect the negotiated window scale; the value is capped by `net.core.rmem_max`, then doubled by the kernel for bookkeeping.

## 4. TCP Congestion Control: `cwnd` and Rate Algorithms

### 4.1 Congestion Window (`cwnd`) and Effective Send Window {#cwnd}

- **Flow control vs. congestion control**: `rwnd` is advertised by the receiver to protect its socket buffer; `cwnd` is estimated by the sender to protect intermediate router queues and links from overload and retransmission collapse.
- **Effective send window takes the minimum**:

$$
\text{Send Window} = \min(\text{rwnd},\ \text{cwnd})
$$

### 4.2 Slow Start and Congestion Avoidance {#slow-start}

- **Slow Start**: Because path capacity is initially unknown, Linux starts `cwnd` at 10 MSS (1 MSS ≈ 1460 B on Ethernet, or 1448 B of payload with timestamps); each newly ACKed segment grows `cwnd` by 1 MSS, doubling `cwnd` every RTT (exponential growth).
- **Congestion Avoidance**: Once `cwnd` reaches `ssthresh`, growth switches to linear probing (+1 MSS per RTT) to approach link capacity smoothly.
- **Shrinking after idle**: `net.ipv4.tcp_slow_start_after_idle` is on by default, so after more than one RTO of idle time `cwnd` decays back toward its initial value and the next burst must ramp up again. Consider setting it to 0 for long-lived, bursty connections.

<svg viewBox="0 0 760 410" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="cwnd over time: Slow Start doubles every RTT until ssthresh 32, then Congestion Avoidance adds 1 MSS per RTT; 3 duplicate ACKs at cwnd 38 set ssthresh to half of cwnd, 19, and cwnd drops to 19; a timeout at cwnd 22 sets ssthresh to 11 and resets cwnd to 1" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .rl2bg  { fill: #fbfaf7; }
    .rl2ax  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .rl2cw  { stroke: #bc4c00; stroke-width: 2.4; fill: none; stroke-linejoin: round; }
    .rl2th  { stroke: #6b6558; stroke-width: 1.2; fill: none; stroke-dasharray: 5 4; }
    .rl2ink { fill: #1c1b18; font-size: 12.5px; }
    .rl2mut { fill: #6b6558; font-size: 12px; }
    .rl2org { fill: #bc4c00; font-size: 12.5px; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2bg { fill: #17161b; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2ax { stroke: #a19caf; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2cw { stroke: #f0883e; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2th { stroke: #a19caf; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2ink { fill: #e9e7ef; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2mut { fill: #a19caf; }
    :root:is([data-theme="dark"], [data-theme="black"]) .rl2org { fill: #f0883e; }
  </style>
  <rect class="rl2bg" x="0" y="0" width="760" height="410" rx="10"/>
  <path class="rl2ax" d="M70,24 L70,330 L736,330"/>
  <text class="rl2mut" x="76" y="20">cwnd (MSS)</text>
  <text class="rl2mut" x="736" y="350" text-anchor="end">Time (RTT)</text>
  <text class="rl2mut" x="62" y="259" text-anchor="end">10</text>
  <text class="rl2mut" x="62" y="184" text-anchor="end">20</text>
  <text class="rl2mut" x="62" y="109" text-anchor="end">30</text>
  <text class="rl2mut" x="62" y="34" text-anchor="end">40</text>
  <path class="rl2th" d="M70,90 L400,90"/>
  <path class="rl2th" d="M400,187.5 L520,187.5"/>
  <path class="rl2th" d="M520,247.5 L730,247.5"/>
  <path class="rl2cw" d="M70,322.5 L100,315 L130,300 L160,270 L190,210 L220,90 L250,82.5 L280,75 L310,67.5 L340,60 L370,52.5 L400,45 L430,187.5 L460,180 L490,172.5 L520,165 L550,322.5 L580,315 L610,300 L640,270 L670,247.5 L700,240 L730,232.5"/>
  <text class="rl2mut" x="74" y="84">ssthresh = 32</text>
  <text class="rl2org" x="228" y="150">← Slow Start: 2x / RTT</text>
  <text class="rl2org" x="250" y="30">Congestion Avoidance: +1 / RTT</text>
  <text class="rl2org" x="436" y="130">3 dup ACKs: halve</text>
  <text class="rl2mut" x="436" y="204">ssthresh = 19</text>
  <text class="rl2org" x="556" y="230">Timeout: reset to 1</text>
  <text class="rl2mut" x="736" y="286" text-anchor="end">ssthresh = 11</text>
  <text class="rl2mut" x="24" y="374">Drawn from cwnd=1 to show doubling clearly; Linux starts at 10 MSS. Reno halves on loss; Linux CUBIC multiplies by 0.7.</text>
  <text class="rl2mut" x="24" y="394">3 dup ACKs: later packets still arrive, so halve. Timeout: no feedback (heavy congestion or tail loss), so reset to 1.</text>
</svg>

### 4.3 Loss Response: Fast Recovery vs. Timeout Backoff {#fast-recovery}

- **Three duplicate ACKs (mild congestion)**: Subsequent segments are still arriving, so the path is not completely stalled. Classic Reno sets `ssthresh = cwnd / 2` (strictly, half the data in flight), then `cwnd = ssthresh`, and enters **Fast Recovery**. This is a separate phase that lasts until the loss is repaired; congestion avoidance resumes afterwards, without resetting to 1.
- **RTO timeout (treated as severe congestion)**: Not even duplicate ACKs are returning. The path may be badly congested, or the loss may simply be at the tail with no later segments to trigger duplicate ACKs. The sender cannot tell, so it conservatively sets `ssthresh` to half the current `cwnd` and drops `cwnd` to 1 MSS to restart Slow Start.
- **Fairness**: Additive Increase / Multiplicative Decrease (AIMD) causes flows with **similar RTTs** sharing a bottleneck link to converge toward roughly equal shares; when RTTs differ widely, shorter-RTT flows grow faster and take more.

### 4.4 Linux Algorithms in Practice: CUBIC and BBR {#cubic-bbr}

- **CUBIC (Linux default)**: Multiplies `cwnd` by 0.7 on loss instead of halving, then recovers along a cubic function of elapsed time—ramping back quickly near the last loss point, probing cautiously there, then accelerating again for high-BDP paths.
- **BBR (bottleneck bandwidth & RTT)**: Continuously estimates bottleneck bandwidth and minimum RTT, paces sending at the estimated bandwidth, and separately caps in-flight data at a multiple of BDP, outperforming CUBIC on links with random loss (e.g., wireless). "Ignores loss" describes v1; later versions also respond to loss rate and ECN.
- **Inspection**: Check the system default via `sysctl net.ipv4.tcp_congestion_control`, and inspect per-connection `cwnd`, `ssthresh`, `rtt`, and algorithm via `ss -ti`.

## 5. Byte-Stream Boundaries: Coalesced/Partial Reads and Framing

### 5.1 Why Coalesced and Partial Reads Happen {#sticky-packets}

> **The essence of coalesced and partial reads (nicknamed "sticky packets" in Chinese-language material): TCP delivers an unstructured byte stream and does not record the sender's `write` boundaries**.

1. **Why TCP exhibits coalesced and partial reads**
   - **Root cause: segment boundaries permanently decouple from `send` boundaries**: The stack splits data by MSS and window, coalesces small writes, may re-slice data when retransmitting, and uses TSO/GRO to split and merge segments between kernel and NIC. Segments on the wire no longer correspond to the original `send` calls. Preserving boundaries would require an explicit framing header, which TCP leaves to the application layer.
   - **Sender-side splitting and coalescing**: The kernel splits send-buffer bytes along MSS boundaries regardless of application messages; consecutive small writes can be merged by Nagle's algorithm or simply while waiting in the send queue.
   - **Receiver-side accumulation**: Arriving bytes append continuously to the kernel receive buffer, and `recv` drains whatever size the caller requests at whatever time it runs.
   - **Disabling Nagle does not remove the need for framing**: With `TCP_NODELAY` set, data can still merge in the send queue and the receive buffer, and partial reads still happen.
   - **Example**: The sender performs two 100 B `send` calls (Msg A and Msg B). The receiver's first `recv` may return 150 B (all of Msg A plus half of Msg B—both coalesced and partial), and the second `recv` returns the remaining 50 B of Msg B.

2. **Why UDP has no coalesced or partial reads**
   - **Per-datagram delivery queue**: One `recvfrom` consumes exactly one datagram and never merges two `sendto` calls (see [1.2](#udp) for boundary and truncation semantics).
   - **Application-level batching inside a datagram**: If a protocol packs multiple fixed/length-prefixed frames into one UDP datagram to amortize headers (e.g., up to 16 frames per market-data datagram), the decoder loops over frames inside that single datagram, but a single frame is never split across two UDP datagrams.

<svg viewBox="0 0 760 430" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Comparison of TCP byte-stream framing, where coalesced and partial reads are reassembled by a length-prefix buffer, and UDP datagrams, where each receive call returns one complete message" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
<style>
.rl3-bg{fill:#fbfaf7}
.rl3-panel{fill:#f4f2ec;stroke:#d6d1c4;stroke-width:1}
.rl3-a{fill:#e3ecf6;stroke:#7d98b8;stroke-width:1.2}
.rl3-b{fill:#f3e6cf;stroke:#b99254;stroke-width:1.2}
.rl3-buf{fill:#dcecc6;stroke:#6f8f3f;stroke-width:1.2}
.rl3-part{fill:#f6ddd6;stroke:#c98a76;stroke-width:1.2}
.rl3-ink{fill:#1c1b18}
.rl3-muted{fill:#6b6558}
.rl3-accent{fill:#bc4c00}
.rl3-cut{stroke:#bc4c00;stroke-width:1.6;stroke-dasharray:4 3;fill:none}
.rl3-line{stroke:#6b6558;stroke-width:1.4;fill:none}
.rl3-head{fill:#6b6558}
.rl3-title{font-size:13px;font-weight:700}
.rl3-h{font-size:11px;font-weight:600}
.rl3-t{font-size:11px}
.rl3-tb{font-size:11px;font-weight:600}
.rl3-s{font-size:10px}
.rl3-mid{text-anchor:middle}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-bg{fill:#17161b}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-panel{fill:#1f1e24;stroke:#3a3842}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-a{fill:#23303f;stroke:#5d7898}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-b{fill:#3d3222;stroke:#a4824a}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-buf{fill:#33421f;stroke:#8fb257}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-part{fill:#4a2f2c;stroke:#8f5a4c}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-ink{fill:#e9e7ef}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-muted{fill:#a19caf}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-accent{fill:#f0883e}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-cut{stroke:#f0883e}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-line{stroke:#a19caf}
:root:is([data-theme="dark"], [data-theme="black"]) .rl3-head{fill:#a19caf}
</style>
<defs>
<marker id="rl3-arrow" viewBox="0 0 8 8" refX="7.5" refY="4" markerWidth="8" markerHeight="8" markerUnits="userSpaceOnUse" orient="auto"><path class="rl3-head" d="M0 0.5 L8 4 L0 7.5 Z"/></marker>
</defs>
<rect class="rl3-bg" x="0" y="0" width="760" height="430" rx="8"/>
<!-- TCP panel -->
<rect class="rl3-panel" x="14" y="14" width="732" height="254" rx="8"/>
<text class="rl3-title rl3-ink" x="28" y="34">TCP: Byte Stream (Coalesced &amp; Partial Reads → Length-Prefix Framing)</text>
<!-- TCP sender -->
<text class="rl3-h rl3-muted rl3-mid" x="103" y="54">Sender: two writes</text>
<rect class="rl3-a" x="28" y="64" width="150" height="44" rx="6"/>
<text class="rl3-tb rl3-ink rl3-mid" x="103" y="83">send #1: [Len|Msg A]</text>
<text class="rl3-s rl3-muted rl3-mid" x="103" y="99">4 + 96 = 100 B</text>
<rect class="rl3-b" x="28" y="122" width="150" height="44" rx="6"/>
<text class="rl3-tb rl3-ink rl3-mid" x="103" y="141">send #2: [Len|Msg B]</text>
<text class="rl3-s rl3-muted rl3-mid" x="103" y="157">4 + 96 = 100 B</text>
<path class="rl3-line" d="M178 74 H213" marker-end="url(#rl3-arrow)"/>
<path class="rl3-line" d="M178 144 H197 V90 H213" marker-end="url(#rl3-arrow)"/>
<!-- TCP kernel byte stream -->
<text class="rl3-h rl3-muted rl3-mid" x="301" y="54">Kernel Byte Stream (no boundaries)</text>
<rect class="rl3-a" x="216" y="64" width="85" height="34"/>
<rect class="rl3-b" x="301" y="64" width="85" height="34"/>
<text class="rl3-t rl3-ink rl3-mid" x="258" y="85">Len|Msg A</text>
<text class="rl3-s rl3-ink rl3-mid" x="322" y="85">B 1/2</text>
<text class="rl3-s rl3-ink rl3-mid" x="365" y="85">B 2/2</text>
<path class="rl3-cut" d="M343.5 60 V103"/>
<text class="rl3-s rl3-accent rl3-mid" x="343" y="114">arbitrary recv cut</text>
<text class="rl3-s rl3-accent rl3-mid" x="343" y="126">@ byte 150</text>
<!-- TCP recv calls -->
<rect class="rl3-part" x="216" y="132" width="170" height="40" rx="6"/>
<text class="rl3-tb rl3-ink rl3-mid" x="301" y="149">recv #1 (150 B)</text>
<text class="rl3-s rl3-ink rl3-mid" x="301" y="164">Msg A + half of Msg B</text>
<rect class="rl3-part" x="216" y="184" width="170" height="40" rx="6"/>
<text class="rl3-tb rl3-ink rl3-mid" x="301" y="201">recv #2 (50 B)</text>
<text class="rl3-s rl3-ink rl3-mid" x="301" y="216">rest of Msg B</text>
<path class="rl3-line" d="M258 98 V129" marker-end="url(#rl3-arrow)"/>
<path class="rl3-line" d="M386 81 H401 V147 a5 5 0 0 1 0 10 V195 H389" marker-end="url(#rl3-arrow)"/>
<path class="rl3-line" d="M386 152 H423" marker-end="url(#rl3-arrow)"/>
<path class="rl3-line" d="M386 213 H423" marker-end="url(#rl3-arrow)"/>
<!-- TCP frame decoder -->
<text class="rl3-h rl3-muted rl3-mid" x="579" y="54">FrameDecoder (buf_)</text>
<rect class="rl3-buf" x="426" y="64" width="306" height="102" rx="6"/>
<text class="rl3-tb rl3-ink" x="440" y="84">After recv #1: emit Msg A,</text>
<text class="rl3-tb rl3-ink" x="440" y="101">keep 50 B half in buf_</text>
<text class="rl3-s rl3-muted" x="440" y="135">emit:</text>
<rect class="rl3-a" x="472" y="118" width="96" height="27" rx="4"/>
<text class="rl3-s rl3-ink rl3-mid" x="520" y="135">Msg A (96 B)</text>
<text class="rl3-s rl3-muted" x="586" y="135">buf_:</text>
<rect class="rl3-part" x="634" y="118" width="84" height="27" rx="4"/>
<text class="rl3-s rl3-ink rl3-mid" x="676" y="135">half B (50 B)</text>
<rect class="rl3-buf" x="426" y="176" width="306" height="60" rx="6"/>
<text class="rl3-tb rl3-ink" x="440" y="194">After recv #2: append 50 B, emit Msg B</text>
<text class="rl3-s rl3-muted" x="440" y="219">buf_:</text>
<rect class="rl3-part" x="488" y="203" width="54" height="25" rx="4"/>
<text class="rl3-s rl3-ink rl3-mid" x="515" y="219">B 1/2</text>
<text class="rl3-tb rl3-muted rl3-mid" x="552" y="219">+</text>
<rect class="rl3-part" x="562" y="203" width="62" height="25" rx="4"/>
<text class="rl3-s rl3-ink rl3-mid" x="593" y="219">B 2/2</text>
<path class="rl3-line" d="M628 215.5 H653" marker-end="url(#rl3-arrow)"/>
<rect class="rl3-b" x="656" y="203" width="62" height="25" rx="4"/>
<text class="rl3-s rl3-ink rl3-mid" x="687" y="219">Msg B</text>
<text class="rl3-t rl3-accent rl3-mid" x="380" y="254">TCP ignores send() boundaries; the length prefix plus buf_ recovers each frame.</text>
<!-- UDP panel -->
<rect class="rl3-panel" x="14" y="282" width="732" height="134" rx="8"/>
<text class="rl3-title rl3-ink" x="28" y="301">UDP: Datagram Queue (Message Boundaries Preserved)</text>
<!-- UDP sender -->
<text class="rl3-h rl3-muted rl3-mid" x="113" y="319">Sender: two sendto()</text>
<rect class="rl3-a" x="28" y="326" width="170" height="25" rx="5"/>
<text class="rl3-t rl3-ink rl3-mid" x="113" y="342.5">sendto #1: Dgram A (100 B)</text>
<rect class="rl3-b" x="28" y="361" width="170" height="25" rx="5"/>
<text class="rl3-t rl3-ink rl3-mid" x="113" y="377.5">sendto #2: Dgram B (100 B)</text>
<path class="rl3-line" d="M198 338.5 H245" marker-end="url(#rl3-arrow)"/>
<path class="rl3-line" d="M198 373.5 H245" marker-end="url(#rl3-arrow)"/>
<!-- UDP kernel queue -->
<text class="rl3-h rl3-muted rl3-mid" x="352" y="319">Kernel Datagram Queue</text>
<rect class="rl3-a" x="248" y="326" width="208" height="25" rx="5"/>
<text class="rl3-tb rl3-ink rl3-mid" x="352" y="342.5">[Dgram A]</text>
<rect class="rl3-b" x="248" y="361" width="208" height="25" rx="5"/>
<text class="rl3-tb rl3-ink rl3-mid" x="352" y="377.5">[Dgram B]</text>
<path class="rl3-line" d="M456 338.5 H501" marker-end="url(#rl3-arrow)"/>
<path class="rl3-line" d="M456 373.5 H501" marker-end="url(#rl3-arrow)"/>
<!-- UDP receiver -->
<text class="rl3-h rl3-muted rl3-mid" x="618" y="319">Receiver: two recvfrom()</text>
<rect class="rl3-a" x="504" y="326" width="228" height="25" rx="5"/>
<text class="rl3-t rl3-ink rl3-mid" x="618" y="342.5">recvfrom #1 → full Dgram A (100 B)</text>
<rect class="rl3-b" x="504" y="361" width="228" height="25" rx="5"/>
<text class="rl3-t rl3-ink rl3-mid" x="618" y="377.5">recvfrom #2 → full Dgram B (100 B)</text>
<text class="rl3-t rl3-accent rl3-mid" x="380" y="404">No coalesced or partial reads; if user buffer is smaller than datagram, trailing bytes are discarded.</text>
</svg>

### 5.2 Application Framing: Fixed-Length, Delimiters, and Length Prefixes {#framing}

1. **Three framing strategies**
   - **Fixed-length frames**: Constant byte stride per message; simple but wastes bandwidth when payload sizes vary.
   - **Delimiters (common in text protocols)**: Special end markers such as `\r\n\r\n` for HTTP headers; requires escaping if the payload can contain the delimiter. Redis RESP is a hybrid: type lines end in `\r\n`, but bulk-string payloads are length-prefixed.
   - **Length prefix (standard for binary protocols)**: A fixed-size network-order length header precedes every payload; the receiver buffers incoming bytes, emits each complete frame, and retains any trailing partial bytes for the next `recv`.

2. **Streaming length-prefix decoder example (teaching code)**

```cpp
// Wire format: 4-byte big-endian length + payload
constexpr uint32_t kMaxFrame = 16u << 20;                  // 16 MiB payload cap, shared by both ends

std::string encode(const std::string& msg) {
    if (msg.size() > kMaxFrame) throw std::length_error("frame too large");
    uint32_t n = static_cast<uint32_t>(msg.size());
    char h[4] = {char(n >> 24), char(n >> 16), char(n >> 8), char(n)};
    return std::string(h, 4) + msg;
}

class FrameDecoder {
public:
    // Feed arbitrary chunks from recv; returns the messages completed by this chunk
    // A throw means the stream can't be trusted: close the connection, don't feed again
    std::vector<std::string> feed(const char* data, size_t n) {
        buf_.append(data, n);
        std::vector<std::string> out;
        size_t pos = 0;
        while (buf_.size() - pos >= 4) {                   // length header complete
            auto p = reinterpret_cast<const unsigned char*>(buf_.data() + pos);
            uint32_t len = uint32_t(p[0]) << 24 | uint32_t(p[1]) << 16 | uint32_t(p[2]) << 8 | p[3];
            if (len > kMaxFrame) throw std::runtime_error("frame too large");
            if (buf_.size() - pos - 4 < len) break;        // payload incomplete: wait for next recv
            out.emplace_back(buf_, pos + 4, len);
            pos += 4 + len;
        }
        buf_.erase(0, pos);                                // drop consumed bytes, keep partial tail
        return out;
    }
    size_t buffered() const { return buf_.size(); }        // bytes not yet forming a full frame
private:
    std::string buf_;
};
```

```cpp
// true: drained, wait for readability; false: peer closed cleanly; throw: close the connection
bool on_readable(int fd, FrameDecoder& dec) {
    char buf[4096];
    for (;;) {
        ssize_t r = recv(fd, buf, sizeof buf, 0);
        if (r > 0) {
            for (auto& msg : dec.feed(buf, static_cast<size_t>(r))) handle(msg);
        } else if (r == 0) {                               // EOF: leftover bytes = truncated frame
            if (dec.buffered() != 0) throw std::runtime_error("truncated frame at EOF");
            return false;
        } else if (errno == EINTR) {
            continue;                                      // interrupted by a signal: retry
        } else if (errno == EAGAIN || errno == EWOULDBLOCK) {
            return true;                                   // non-blocking socket drained
        } else {
            throw std::system_error(errno, std::generic_category(), "recv");
        }
    }
}
```

- **Byte-shift big-endian decoding**: Reading `len` via byte shifts avoids struct-pointer casts, simultaneously sidestepping endianness differences, unaligned access, and strict-aliasing UB.
- **Mandatory upper-bound check (`kMaxFrame`)**: Length headers come from untrusted network bytes. This decoder never allocates from `len`, so a bad length does not trigger an instant multi-GiB allocation; instead `buf_` keeps growing as data arrives, or the stream stalls waiting for bytes that never come.
- **Progress timeout for bad lengths under the cap**: A corrupt length below 16 MiB passes the check and still stalls, so put a deadline on partial frames and reconnect when it expires.
- **A throw means close the connection**: On an oversized frame, messages already decoded in the same `feed` call are lost with the exception, and the bad bytes stay in `buf_`, so every later `feed` throws again. To keep the earlier messages, deliver frames one at a time through a callback.
- **Not hot-path code**: The example allocates a `vector` and `string`s per call; a low-latency path would use a preallocated buffer and hand `std::span` views to a callback.
- **The length is not always the first field**: An SZSE Binary frame is `MsgType(4) + BodyLength(4) + Body + Checksum(4)`, so the decoder first waits for the 8-byte header, then computes the frame size as `8 + BodyLength + 4`; see `decode_one_frame` in [section 5.2 of the order book project](/zh/projects/orderbook-structure/) (Chinese).
- **Chunk-size invariance**: Tested with GCC 15.2 by encoding 4 messages (including an empty one and a 300 B one) and feeding them in chunks of 1, 2, 3, 7, 64, and 1000 B—every chunk size decoded identically.

## 6. Small-Packet Latency: Nagle's Algorithm and Delayed ACK

### 6.1 Nagle's Algorithm: Coalescing Small Writes {#nagle}

- **Problem**: Sending 1–few bytes per write wraps tiny payloads in 40 B of IP+TCP headers, wasting link capacity.
- **Rule**: Linux uses the Minshall variant: while an unacknowledged **small** segment is in flight, hold subsequent small writes in the send buffer until that ACK returns or a full MSS accumulates. The classic rule is stricter and holds small writes while **any** data is unACKed.

### 6.2 Delayed ACK: Coalescing Acknowledgments {#delayed-ack}

- **Problem**: Returning a pure 40 B ACK for every single incoming segment doubles packet count on interactive traffic.
- **Rule**: Delay sending the ACK briefly (about 40–200 ms on Linux, adjusted dynamically) hoping to piggyback it on an outgoing application reply or acknowledge two incoming segments at once.
- **Quick-ACK mode**: Linux often ACKs immediately early in a connection, so short tests may hide the delay until the connection has been running for a while.

### 6.3 The 40 ms Stall When Both Interact {#nagle-delayed-ack}

1. **How a write-write-read pattern stalls for 40 ms**
   - **Step 1**: The client splits one request into two small writes (header, then body). With nothing in flight, the header leaves immediately.
   - **Step 2**: The client writes the body, but because the header is still unacknowledged, Nagle holds the body in the send buffer.
   - **Step 3**: The server has only an incomplete request, so the application sends no reply; with nothing to piggyback on, the ACK is held for at least about 40 ms if delayed ACK is active.
   - **Step 4**: When the delayed-ACK timer fires, the server emits a pure ACK, finally releasing the body—which can add 40 ms or more to the request.

2. **Three engineering fixes**
   - **Disable Nagle (`TCP_NODELAY`)**: Standard for request-response and low-latency protocols (the application should then avoid byte-by-byte writes):

```cpp
int one = 1;
setsockopt(fd, IPPROTO_TCP, TCP_NODELAY, &one, sizeof one);   // send small writes immediately
```

   - **Coalesce into one write**: Assemble header and body in a single user buffer or submit both together via `writev`.
   - **Use `TCP_CORK` for bulk small writes**: Cork the socket before writing multiple small chunks and uncork afterward to flush full-sized segments; if you forget to uncork, a partial segment is held for at most 200 ms. To mark a single write as "more to come", pass `MSG_MORE` to `send`.

## 7. Liveness Detection: TCP Keepalive and Application Heartbeats

### 7.1 TCP Keepalive: Kernel-Level Connection Probing {#keepalive}

- **Half-open connection problem**: If the peer loses power or its cable is pulled, no FIN or RST is sent; an idle connection remains `ESTABLISHED` indefinitely.
- **Kernel probing and defaults**: With `SO_KEEPALIVE` enabled, the kernel probes idle connections; after repeated misses it declares the connection dead, wakes blocked calls with an error, and signals epoll. Linux defaults are far too slow (7200 s idle + 9 probes × 75 s = 7875 s, about 2 h 11 min), so tighten them per socket; the settings below take about 45 s:

```cpp
int on = 1, idle = 30, intvl = 5, cnt = 3;
setsockopt(fd, SOL_SOCKET,  SO_KEEPALIVE,  &on,    sizeof on);
setsockopt(fd, IPPROTO_TCP, TCP_KEEPIDLE,  &idle,  sizeof idle);   // start probing after 30 s idle
setsockopt(fd, IPPROTO_TCP, TCP_KEEPINTVL, &intvl, sizeof intvl);  // probe every 5 s
setsockopt(fd, IPPROTO_TCP, TCP_KEEPCNT,   &cnt,   sizeof cnt);    // drop after 3 missed probes
```

- **`TCP_USER_TIMEOUT` covers unACKed data**: Keepalive only handles idle connections. When sent data goes unacknowledged, failure detection follows the retransmission limit `net.ipv4.tcp_retries2`, roughly 15 minutes by default. `TCP_USER_TIMEOUT` (in milliseconds) directly caps how long data may stay unACKed; trading connections usually set both.

### 7.2 Application Heartbeats: Process Liveness and Middlebox Keep-Alive {#heartbeat}

- **Keepalive cannot detect a wedged process**: Probes are answered by the peer's kernel stack; if the remote process is deadlocked or blocked, its kernel still replies with ACKs.
- **Middlebox idle timeouts are much shorter**: NAT gateways, firewalls, and load balancers routinely evict idle session entries after a few minutes, well before default Keepalive fires.
- **Division of labor**: **Keepalive tests transport-layer reachability of the peer kernel; application heartbeats (periodic ping/pong) verify that the remote process is still actively handling requests while keeping middlebox mappings alive**.
