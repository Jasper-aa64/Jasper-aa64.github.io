---
title: "IV. 行情接入和券商柜台：一条行情、一笔委托各怎么走"
date: 2026-11-27T00:00:00+08:00
slug: "market-access"
description: "交易所、券商、数据商之间有两种流：行情是交易所一对多广播、带序号的消息流，委托是经券商代理、结果异步回来的请求。行情每经过一站，都要收消息、解码、按序号排好、转成自己的结构、分发出去；用 SDK 时，收消息到排序由 SDK 做。低延迟的做法、一个能跑的简化 feed handler、券商柜台做什么、两类柜台，以及招聘里各种“接入经验”指什么。"
weight: 3
toc: true
---

> 行情接入和券商柜台的本质：行情是交易所一对多广播、带序号的消息流，委托是经券商代理、结果异步回来的请求。

## 概览 {#overview}

- **三方**：交易所发行情、收委托；券商代理下单，也转发行情；数据商只转发行情（[第 1 节](#model)）。
- **行情每经过一站，做的事都一样**：收消息、解码、按序号排好、转成自己的结构、分发出去（[2.2](#hop)）。
- **用 SDK 收行情**：前三件 SDK 做了，回调交出结构体，后两件自己写（[2.3](#sdk)）。
- **低延迟的做法**：直连交易所收行情，机器离交易所近，一个线程从收包跑到报单；下单仍然经券商的极速柜台（[2.4](#path)–[2.6](#hft-code)）。
- **券商柜台**：券商替客户管账、把关、转交委托的服务器，分普通柜台和极速柜台（[第 3 节](#counter)）。
- **我的经验在行情这一侧**：用 SDK 收沪深 Level-2，做回调之后这一段，没接过柜台（[行情接入和 SPMC 广播环](/zh/interview/md-feed-spmc/)）。

## 1. 交易所、券商、数据商和两种流 {#model}

<svg viewBox="0 0 680 300" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="三个角色、两种流。三个角色从左到右：交易所（撮合，发行情，收委托）；中间商（券商代理下单、做风控，也转发行情；数据商只转发行情）；你的程序（用行情，下单）。行情是从交易所经中间商到你的一对多广播；委托从你经券商到交易所；回报从交易所经券商回到你。" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .md1bg  { fill: #fbfaf7; }
    .md1b   { fill: #ffffff; stroke: #8a8f98; stroke-width: 1.3; }
    .md1ink { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .md1sm  { fill: #4a463e; font-size: 12px; }
    .md1mut { fill: #6b6558; font-size: 12px; }
    .md1q   { stroke: #3f8f6a; stroke-width: 2.2; fill: none; }
    .md1o   { stroke: #6b6558; stroke-width: 1.6; fill: none; }
    .md1r   { stroke: #6b6558; stroke-width: 1.6; fill: none; stroke-dasharray: 5 4; }
    .md1hq  { fill: #3f8f6a; }
    .md1hh  { fill: #6b6558; }
      :root:is([data-theme="dark"], [data-theme="black"]) .md1bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .md1b { fill: #1d1c22; stroke: #6f7380; }
      :root:is([data-theme="dark"], [data-theme="black"]) .md1ink { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .md1sm, :root:is([data-theme="dark"], [data-theme="black"]) .md1mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .md1q { stroke: #6cc49a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .md1hq { fill: #6cc49a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .md1o, :root:is([data-theme="dark"], [data-theme="black"]) .md1r { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .md1hh { fill: #a19caf; }
  </style>
  <defs>
    <marker id="md1aq" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="md1hq"/></marker>
    <marker id="md1ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="md1hh"/></marker>
  </defs>
  <rect class="md1bg" x="0" y="0" width="680" height="300" rx="10"/>
  <rect class="md1b" x="40" y="30" width="160" height="210" rx="10"/>
  <text class="md1ink" x="120" y="56" text-anchor="middle">交易所</text>
  <text class="md1sm" x="120" y="82" text-anchor="middle">撮合</text>
  <text class="md1sm" x="120" y="100" text-anchor="middle">发行情</text>
  <text class="md1sm" x="120" y="118" text-anchor="middle">收委托、发回报</text>
  <rect class="md1b" x="260" y="30" width="160" height="210" rx="10"/>
  <text class="md1ink" x="340" y="56" text-anchor="middle">中间商</text>
  <text class="md1sm" x="340" y="82" text-anchor="middle">券商：代理下单、风控</text>
  <text class="md1sm" x="340" y="100" text-anchor="middle">也转发行情</text>
  <text class="md1sm" x="340" y="118" text-anchor="middle">数据商：只转发行情</text>
  <rect class="md1b" x="480" y="30" width="160" height="210" rx="10"/>
  <text class="md1ink" x="560" y="56" text-anchor="middle">你的程序</text>
  <text class="md1sm" x="560" y="82" text-anchor="middle">用行情</text>
  <text class="md1sm" x="560" y="100" text-anchor="middle">下单</text>
  <path class="md1q" d="M200 160 L256 160" marker-end="url(#md1aq)"/>
  <path class="md1q" d="M420 160 L476 160" marker-end="url(#md1aq)"/>
  <path class="md1o" d="M480 192 L424 192" marker-end="url(#md1ah)"/>
  <path class="md1o" d="M260 192 L204 192" marker-end="url(#md1ah)"/>
  <path class="md1r" d="M200 222 L256 222" marker-end="url(#md1ah)"/>
  <path class="md1r" d="M420 222 L476 222" marker-end="url(#md1ah)"/>
  <path class="md1q" d="M60 272 L96 272"/>
  <text class="md1mut" x="104" y="276">行情：一对多广播，带序号</text>
  <path class="md1o" d="M290 272 L326 272"/>
  <text class="md1mut" x="334" y="276">委托：请求</text>
  <path class="md1r" d="M440 272 L476 272"/>
  <text class="md1mut" x="484" y="276">回报：异步回来</text>
</svg>

- **行情是一路广播的消息流**：交易所发出，所有订阅者收到同一份，每条消息带序号。和消息队列一样，频道像分区，序号像偏移量；和 TCP 一样，靠序号发现丢了、重复了，丢了再要回来。
- **委托是经代理的请求-响应**：你不能直接找交易所，要经券商代理，券商先做风控再转过去；结果不是函数的返回值，而是之后异步回来的回报：确认、成交、撤单。
- **数据商只在行情这条线上**：它和券商一样转发行情，但不管下单。

### 1.1 常见的名字分别是什么 {#who}

| 名字 | 是什么 | 在行情上 | 在交易上 |
| --- | --- | --- | --- |
| 上证信息、深证信息 | 交易所下属的信息公司 | 发布 Level-2，卖行情授权 | 不涉及 |
| 万得宏汇（TDF） | 数据商，万得旗下 | 直连交易所，用 SDK 转发给机构客户（[万得](https://wind.com.cn/portal/en/WDS/marketdata.html)） | 不涉及 |
| 国泰海通、开源证券、中泰、华鑫 | 券商 | 给自己的客户提供行情 SDK | 柜台代理客户下单 |
| 恒生、华锐、宽睿、金证、顶点 | 系统厂商 | 卖行情系统给券商部署，比如恒生的 NSQ | 卖柜台软件给券商，比如恒生 UFT、华锐 ATP |
| 做行情软件的信息商 | 直连交易所的行情公司 | 加工后推给大量 App 用户 | App 里的“交易”接各家券商的柜台 |
| 量化私募、HFT | 用行情、下单的一方 | 直连交易所，或者用数据商、券商的 SDK | 经券商的极速柜台下单 |

从用行情的一方看，来源只有两种：数据商的 SDK，或者券商给的 SDK；券商的那套底下可能是自研的，也可能是恒生这类厂商的软件。

## 2. 行情：从交易所到你的程序 {#feed}

### 2.1 一条行情经过的每一站 {#full}

<svg viewBox="0 0 680 470" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="完整的行情接入架构，分三层。第一层交易所：委托从券商柜台经交易网关进来，撮合主机撮合，产生每笔委托和成交，行情系统按频道编号，用组播发出，缺的用 TCP 补。第二层是直连交易所的公司（HFT、券商、数据商、信息商）各自写的 feed handler：收包（组播或 TCP）、解码（分帧、大端、FAST）、查序号和补缺（按频道，去重传端口要），这三步是前半段；然后转成自家格式，从这里起是后半段。HFT、券商、数据商、信息商都在这一层。第三层是各家拿去做什么：同一台机器上由同一个热线程接着更新订单簿、跑策略，落盘读广播环；数据商和券商经专线推给自己的客户；信息商经行情服务器推给 App。客户那边怎么接，见 2.3 的图。" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .fa1bg  { fill: #fbfaf7; }
    .fa1bd  { fill: #f4f3ef; stroke: #b9b6ac; stroke-width: 1; stroke-dasharray: 5 4; }
    .fa1fr  { fill: #ffffff; stroke: #8a8f98; stroke-width: 1.3; }
    .fa1bk  { fill: #e6f2ec; stroke: #5f9a80; stroke-width: 1.4; }
    .fa1ink { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .fa1sm  { fill: #4a463e; font-size: 11.5px; }
    .fa1hd  { fill: #1c1b18; font-size: 13.5px; font-weight: 700; }
    .fa1mut { fill: #6b6558; font-size: 12px; }
    .fa1ar  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .fa1hh  { fill: #6b6558; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fa1bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fa1bd { fill: #1f1e24; stroke: #4a4855; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fa1fr { fill: #1d1c22; stroke: #6f7380; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fa1bk { fill: #1c2a24; stroke: #5f9a80; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fa1ink, :root:is([data-theme="dark"], [data-theme="black"]) .fa1hd { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fa1sm, :root:is([data-theme="dark"], [data-theme="black"]) .fa1mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fa1ar { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fa1hh { fill: #a19caf; }
  </style>
  <defs><marker id="fa1ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="fa1hh"/></marker></defs>
  <rect class="fa1bg" x="0" y="0" width="680" height="470" rx="10"/>
  <rect class="fa1bd" x="20" y="14" width="640" height="112" rx="12"/>
  <text class="fa1hd" x="36" y="36">① 交易所</text>
  <text class="fa1mut" x="644" y="36" text-anchor="end">委托从券商柜台经交易网关进来，回报原路回去（第 3 节）</text>
  <rect class="fa1fr" x="40" y="52" width="160" height="56" rx="8"/>
  <text class="fa1ink" x="120" y="75" text-anchor="middle">交易网关</text>
  <text class="fa1sm" x="120" y="95" text-anchor="middle">收券商报来的委托</text>
  <path class="fa1ar" d="M200 80 L224 80" marker-end="url(#fa1ah)"/>
  <rect class="fa1fr" x="226" y="52" width="176" height="56" rx="8"/>
  <text class="fa1ink" x="314" y="75" text-anchor="middle">撮合主机</text>
  <text class="fa1sm" x="314" y="95" text-anchor="middle">撮合，产生委托、成交</text>
  <path class="fa1ar" d="M402 80 L426 80" marker-end="url(#fa1ah)"/>
  <rect class="fa1fr" x="428" y="52" width="212" height="56" rx="8"/>
  <text class="fa1ink" x="534" y="75" text-anchor="middle">行情系统</text>
  <text class="fa1sm" x="534" y="95" text-anchor="middle">按频道编号，组播发出，TCP 补</text>
  <rect class="fa1bd" x="20" y="150" width="640" height="122" rx="12"/>
  <text class="fa1hd" x="36" y="258">② 直连交易所的公司，各自写 feed handler</text>
  <text class="fa1mut" x="644" y="258" text-anchor="end">HFT、券商、数据商、信息商各有一套</text>
  <rect class="fa1fr" x="41" y="166" width="135" height="56" rx="8"/>
  <text class="fa1ink" x="108" y="189" text-anchor="middle">收包</text>
  <text class="fa1sm" x="108" y="209" text-anchor="middle">组播或 TCP</text>
  <path class="fa1ar" d="M176 194 L192 194" marker-end="url(#fa1ah)"/>
  <rect class="fa1fr" x="194" y="166" width="135" height="56" rx="8"/>
  <text class="fa1ink" x="261" y="189" text-anchor="middle">解码</text>
  <text class="fa1sm" x="261" y="209" text-anchor="middle">分帧、大端、FAST</text>
  <path class="fa1ar" d="M329 194 L345 194" marker-end="url(#fa1ah)"/>
  <rect class="fa1fr" x="347" y="166" width="135" height="56" rx="8"/>
  <text class="fa1ink" x="414" y="189" text-anchor="middle">查序号、补缺</text>
  <text class="fa1sm" x="414" y="209" text-anchor="middle">按频道，去重传端口</text>
  <path class="fa1ar" d="M482 194 L498 194" marker-end="url(#fa1ah)"/>
  <rect class="fa1bk" x="500" y="166" width="135" height="56" rx="8"/>
  <text class="fa1ink" x="567" y="189" text-anchor="middle">转成自家格式</text>
  <text class="fa1sm" x="567" y="209" text-anchor="middle">每家定义自己的结构</text>
  <rect class="fa1bd" x="20" y="300" width="640" height="122" rx="12"/>
  <rect class="fa1bk" x="40" y="326" width="190" height="56" rx="8"/>
  <text class="fa1ink" x="135" y="349" text-anchor="middle">HFT：自己用</text>
  <text class="fa1sm" x="135" y="369" text-anchor="middle">同一线程接着跑订单簿、策略</text>
  <rect class="fa1bk" x="245" y="326" width="190" height="56" rx="8"/>
  <text class="fa1ink" x="340" y="349" text-anchor="middle">数据商、券商：卖给客户</text>
  <text class="fa1sm" x="340" y="369" text-anchor="middle">专线推给客户，客户用 SDK 收</text>
  <rect class="fa1bk" x="450" y="326" width="190" height="56" rx="8"/>
  <text class="fa1ink" x="545" y="349" text-anchor="middle">信息商：给 App 用户</text>
  <text class="fa1sm" x="545" y="369" text-anchor="middle">行情服务器一级级推到 App</text>
  <text class="fa1hd" x="36" y="408">③ 同一份数据，各家拿去做什么</text>
  <text class="fa1mut" x="644" y="408" text-anchor="end">数据商、券商的客户怎么收，见 2.3</text>
  <text class="fa1mut" x="340" y="452" text-anchor="middle">白框是前半段（收到完整、按顺序的消息）；绿框是后半段（转成自己的结构，送给用的人）</text>
  <path class="fa1ar" d="M534 108 L534 138 L108 138 L108 164" marker-end="url(#fa1ah)"/>
  <path class="fa1ar" d="M567 222 L567 288 L135 288"/>
  <path class="fa1ar" d="M135 288 L135 324" marker-end="url(#fa1ah)"/>
  <path class="fa1ar" d="M340 288 L340 324" marker-end="url(#fa1ah)"/>
  <path class="fa1ar" d="M545 288 L545 324" marker-end="url(#fa1ah)"/>
</svg>

- **① 交易所**：券商柜台报来的委托经交易网关进入撮合主机（回报也从交易网关回去，见[第 3 节](#counter)）。撮合主机每接受一笔委托、产生一笔成交，行情系统就打包成一条消息，按频道编号发出去；组播发实时数据，缺了的用 TCP 补。
- **② 是谁**：直接向交易所买行情、收交易所原始数据的公司，有四类：HFT、券商、数据商（如万得宏汇）、信息商（如做行情软件的公司）。交易所发的是自己的二进制协议，没人替它们解，所以每家都要自己写 feed handler：收包、解码、排好序，再转成自家的格式。
- **② 不是给 ③ 送数据**：② 和 ③ 是同一家公司的前后两步。图里分三格，是因为四类公司拿到数据以后用途不同。
- **③ 各家拿去做什么**：
  - 在同一个热线程里接着更新订单簿、跑策略，另写一份进广播环给落盘、监控：HFT（[2.5](#hft)）。
  - 数据商、券商：把自家格式的行情经专线推给自己的客户，客户用它们给的 SDK 收。
  - 信息商：加工以后经一级级行情服务器推给大量 App 用户。
- **有两次“转格式”，不是一回事**：
  - 数据商、券商在 ② 转成的是它们自家的格式，SDK 回调交给客户的就是这个结构体（比如宏汇的、国泰的）。
  - 客户拿到以后，再转成客户自己的统一结构（[2.3](#sdk) 的图），因为客户往往同时接好几家，下游只想认一种。

### 2.2 每一站：收消息、解码、按序号排好、转成自己的结构、分发出去 {#hop}

<svg viewBox="0 0 680 230" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="消息流每一跳的通用形状：收消息（网络收包）、解码（字节变字段）、按序号排好（去重、补缺），这三步是前半段，得到完整、按顺序的消息，用 SDK 时由 SDK 做；转统一结构（自己的格式）、分发（给多个读者），这两步是后半段，是自己写的。" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .hp1bg  { fill: #fbfaf7; }
    .hp1fr  { fill: #ffffff; stroke: #8a8f98; stroke-width: 1.3; }
    .hp1bk  { fill: #e6f2ec; stroke: #5f9a80; stroke-width: 1.4; }
    .hp1ink { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .hp1sm  { fill: #4a463e; font-size: 11.5px; }
    .hp1hd  { fill: #1c1b18; font-size: 12.5px; font-weight: 700; }
    .hp1mut { fill: #6b6558; font-size: 12px; }
    .hp1ar  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .hp1br  { stroke: #8a8f98; stroke-width: 1.2; fill: none; }
    .hp1hh  { fill: #6b6558; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hp1bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hp1fr { fill: #1d1c22; stroke: #6f7380; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hp1bk { fill: #1c2a24; stroke: #5f9a80; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hp1ink, :root:is([data-theme="dark"], [data-theme="black"]) .hp1hd { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hp1sm, :root:is([data-theme="dark"], [data-theme="black"]) .hp1mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hp1ar, :root:is([data-theme="dark"], [data-theme="black"]) .hp1br { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hp1hh { fill: #a19caf; }
  </style>
  <defs><marker id="hp1ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="hp1hh"/></marker></defs>
  <rect class="hp1bg" x="0" y="0" width="680" height="230" rx="10"/>
  <rect class="hp1fr" x="32" y="30" width="112" height="56" rx="8"/>
  <text class="hp1ink" x="88" y="53" text-anchor="middle">收消息</text>
  <text class="hp1sm" x="88" y="73" text-anchor="middle">网络收包</text>
  <path class="hp1ar" d="M144 58 L156 58" marker-end="url(#hp1ah)"/>
  <rect class="hp1fr" x="158" y="30" width="112" height="56" rx="8"/>
  <text class="hp1ink" x="214" y="53" text-anchor="middle">解码</text>
  <text class="hp1sm" x="214" y="73" text-anchor="middle">字节 → 字段</text>
  <path class="hp1ar" d="M270 58 L282 58" marker-end="url(#hp1ah)"/>
  <rect class="hp1fr" x="284" y="30" width="112" height="56" rx="8"/>
  <text class="hp1ink" x="340" y="53" text-anchor="middle">按序号排好</text>
  <text class="hp1sm" x="340" y="73" text-anchor="middle">去重、补缺</text>
  <path class="hp1ar" d="M396 58 L408 58" marker-end="url(#hp1ah)"/>
  <rect class="hp1bk" x="410" y="30" width="112" height="56" rx="8"/>
  <text class="hp1ink" x="466" y="53" text-anchor="middle">转统一结构</text>
  <text class="hp1sm" x="466" y="73" text-anchor="middle">变成自己的格式</text>
  <path class="hp1ar" d="M522 58 L534 58" marker-end="url(#hp1ah)"/>
  <rect class="hp1bk" x="536" y="30" width="112" height="56" rx="8"/>
  <text class="hp1ink" x="592" y="53" text-anchor="middle">分发</text>
  <text class="hp1sm" x="592" y="73" text-anchor="middle">给多个读者</text>
  <path class="hp1br" d="M32 100 L32 110 L396 110 L396 100"/>
  <text class="hp1hd" x="214" y="134" text-anchor="middle">前半段：收到完整、按顺序的消息</text>
  <text class="hp1mut" x="214" y="154" text-anchor="middle">用 SDK 时，SDK 替你做了</text>
  <path class="hp1br" d="M410 100 L410 110 L648 110 L648 100"/>
  <text class="hp1hd" x="529" y="134" text-anchor="middle">后半段：变成自己的，交出去</text>
  <text class="hp1mut" x="529" y="154" text-anchor="middle">不管谁做前半段，都要自己写</text>
  <text class="hp1mut" x="340" y="200" text-anchor="middle">行情每经过一跳（中间商、你、你进程里的下游），都重复这个形状</text>
</svg>

- **收消息、解码**：网络上来的是字节，按消息头里的长度切成一条条，再按格式读出字段；交易所的整数是大端，上海还要先解 FAST。组播会丢包，怎么补、内核旁路会不会丢，见 [2.5 收包](#recv)。
- **按序号排好**：每个频道记一个“下一条要几号”，丢、重、乱都靠它判断，下面单独讲。
- **转统一结构**：不同来源的字段、单位、枚举不一样，统一成自己的一种格式，下游只认这一种，换来源不用改下游。
- **分发**：同一份数据交给多个读者。同一台机器上用广播环（共享内存），对外用网络推送。

#### 按序号排好：丢、重、乱序从哪来，怎么处理 {#seq}

> 按序号排好的本质：每个频道是一条连续编号的消息流，收的一方只记“下一条要几号”，丢、重、乱都拿这一个数判断。

- **为什么非排不可**：订单簿是逐笔一条条改出来的，少一条或顺序错一条，后面全错，而且错了看不出来。
- **三种情况从哪来**：
  - 丢：组播是 UDP，不重传。交换机缓冲满、网卡接收环满、程序读得慢，都会丢（[2.5 收包](#recv)）。
  - 重：A、B 两路各发一遍同样的行情，两路都收，每条都会来两次。
  - 乱：UDP 不保证顺序，但同一条线路上的组播包基本按发出顺序到。真正打乱顺序的是这几种：
    - A、B 两路快慢不同，两路的包交错着到。
    - 补缺时，重传要回来的旧消息，比之后的实时消息晚到。
    - 网络里有几条等价路径，前后两个包走了不同的路。
- **TCP 有没有这个问题**：
  - 一条连接之内没有：TCP 在内核里按序号重排、丢了自动重传、重复的丢掉，交给程序的已经是不丢、不重、有序的字节流。
  - 代价是队头阻塞：丢一个包，后面的数据全卡着等它重传，延迟一下跳上去；而且一个接收方一条连接，交易所没法发一次就让所有人收到。所以实时行情走组播，TCP 用在重传、登录会话这些地方。
  - 断线重连以后还是要序号：重连是一条新连接，从哪接着要、哪些已经收过，TCP 不管，要靠消息里的序号。SDK 的断点续传就是这么做的。
- **怎么判断**：每个频道单独记“下一条要几号”，频道之间互不相干。设现在要 100 号：

| 收到 | 说明 | 做法 |
| --- | --- | --- |
| 小于 100 | 收过了：另一路晚到的那份，或者重传回来的重复 | 丢掉 |
| 正好 100 | 接上了 | 交给下游，改成要 101；再看缓存里有没有 101、102……能接上的按顺序一起交出去 |
| 大于 100，比如 102 | 中间缺了 100、101 | 102 先放进缓存，不交给下游；缓存原来是空的，说明刚发现缺口，去要 100–101 |
| 缓存里已经有的号 | 重复 | 丢掉 |

- **缺口怎么补**，从快到慢：
  1. A/B 两路：一路丢了，另一路多半还在，按上表就自动补上了。
  2. 重传：两路都缺，连交易所的重传服务（TCP），按频道和序号区间要回缺的那段。可靠，但慢，有限流。
  3. 补齐之前：缓存里的消息先不交出去，受影响股票的订单簿标成不可信，策略暂停用它；补回来以后按序号一起交出去，追上实时。
  4. 补不回来：重传服务有时间窗口，缺口太老就要不回来，只能把这个频道从头重新要、重新回放。
- **不能拿快照重建订单簿**：A 股的快照只有十档和买一卖一前 50 笔委托，十档以外的挂单、每笔委托是谁都没有。订单簿只能靠逐笔补齐，快照只用来对拍前十档（[A 股行情](/zh/ref/a-share-market/)）。快照这类消息自己丢了可以不补，等下一张。
- **代码**：[2.6](#hft-code) 的 `Sequencer` 就是上面这张表，例子里故意丢了 3 号、重复了 4 号。

### 2.3 用 SDK 收行情 {#sdk}

<svg viewBox="0 0 680 425" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="用 SDK 收行情的客户进程。上面是数据商或券商的行情系统，也就是 2.1 图里的第二、三层：直连交易所，解码、排序，再经专线推给客户（多为 TCP，同机房也可以是组播）。下面是客户的进程：SDK 收包、解码、断线续传，这是前半段，是 SDK 写的；回调交出厂商的结构体，转成统一结构，再写两处，这是后半段，自己写：按股票写进各热线程的 SPSC 队列，策略的热线程读自己的队列，在同一个线程里更新订单簿、算信号；全量写一份进广播环，给落盘、监控这些不急的读者。" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .sd1bg  { fill: #fbfaf7; }
    .sd1bd  { fill: #f4f3ef; stroke: #b9b6ac; stroke-width: 1; stroke-dasharray: 5 4; }
    .sd1fr  { fill: #ffffff; stroke: #8a8f98; stroke-width: 1.3; }
    .sd1bk  { fill: #e6f2ec; stroke: #5f9a80; stroke-width: 1.4; }
    .sd1rd  { fill: #ffffff; stroke: #8a8f98; stroke-width: 1.2; stroke-dasharray: 4 3; }
    .sd1ink { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .sd1sm  { fill: #4a463e; font-size: 11.5px; }
    .sd1hd  { fill: #1c1b18; font-size: 13.5px; font-weight: 700; }
    .sd1mut { fill: #6b6558; font-size: 12px; }
    .sd1ar  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .sd1hh  { fill: #6b6558; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sd1bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sd1bd { fill: #1f1e24; stroke: #4a4855; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sd1fr, :root:is([data-theme="dark"], [data-theme="black"]) .sd1rd { fill: #1d1c22; stroke: #6f7380; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sd1bk { fill: #1c2a24; stroke: #5f9a80; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sd1ink, :root:is([data-theme="dark"], [data-theme="black"]) .sd1hd { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sd1sm, :root:is([data-theme="dark"], [data-theme="black"]) .sd1mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sd1ar { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .sd1hh { fill: #a19caf; }
  </style>
  <defs><marker id="sd1ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="sd1hh"/></marker></defs>
  <rect class="sd1bg" x="0" y="0" width="680" height="425" rx="10"/>
  <rect class="sd1fr" x="170" y="16" width="340" height="48" rx="8"/>
  <text class="sd1ink" x="340" y="36" text-anchor="middle">数据商 / 券商的行情系统</text>
  <text class="sd1sm" x="340" y="54" text-anchor="middle">2.1 图里的 ② ③：直连交易所，解码、排好序，再转发</text>
  <text class="sd1mut" x="350" y="84">专线推送，多为 TCP；同机房也可以是组播</text>
  <rect class="sd1bd" x="20" y="100" width="640" height="282" rx="12"/>
  <text class="sd1hd" x="644" y="122" text-anchor="end">客户的进程</text>
  <rect class="sd1fr" x="40" y="136" width="180" height="56" rx="8"/>
  <text class="sd1ink" x="130" y="159" text-anchor="middle">SDK</text>
  <text class="sd1sm" x="130" y="179" text-anchor="middle">收包、解码、断线续传</text>
  <rect class="sd1bk" x="250" y="136" width="180" height="56" rx="8"/>
  <text class="sd1ink" x="340" y="159" text-anchor="middle">回调</text>
  <text class="sd1sm" x="340" y="179" text-anchor="middle">SDK 的线程交出厂商结构体</text>
  <rect class="sd1bk" x="460" y="136" width="180" height="56" rx="8"/>
  <text class="sd1ink" x="550" y="159" text-anchor="middle">转统一结构</text>
  <text class="sd1sm" x="550" y="179" text-anchor="middle">字段、单位、枚举对齐</text>
  <rect class="sd1bk" x="250" y="216" width="180" height="56" rx="8"/>
  <text class="sd1ink" x="340" y="239" text-anchor="middle">按股票写 SPSC 队列</text>
  <text class="sd1sm" x="340" y="259" text-anchor="middle">每个热线程只拿自己那份</text>
  <rect class="sd1bk" x="460" y="216" width="180" height="56" rx="8"/>
  <text class="sd1ink" x="550" y="239" text-anchor="middle">写广播环</text>
  <text class="sd1sm" x="550" y="259" text-anchor="middle">全量一份，给不急的读者</text>
  <rect class="sd1rd" x="40" y="308" width="400" height="56" rx="8"/>
  <text class="sd1ink" x="240" y="331" text-anchor="middle">策略的热线程（按股票分片）</text>
  <text class="sd1sm" x="240" y="351" text-anchor="middle">忙轮询读自己的队列 → 更新订单簿 → 算信号、下单</text>
  <rect class="sd1rd" x="460" y="308" width="180" height="56" rx="8"/>
  <text class="sd1ink" x="550" y="331" text-anchor="middle">落盘、监控</text>
  <text class="sd1sm" x="550" y="351" text-anchor="middle">隔几毫秒醒一次，批量读</text>
  <text class="sd1mut" x="340" y="408" text-anchor="middle">白框是 SDK 做的前半段；绿框是自己写的后半段；虚线框是下游</text>
  <path class="sd1ar" d="M340 64 L340 94 L130 94 L130 134" marker-end="url(#sd1ah)"/>
  <path class="sd1ar" d="M220 164 L248 164" marker-end="url(#sd1ah)"/>
  <path class="sd1ar" d="M430 164 L458 164" marker-end="url(#sd1ah)"/>
  <path class="sd1ar" d="M550 192 L550 214" marker-end="url(#sd1ah)"/>
  <path class="sd1ar" d="M550 203 L340 203 L340 214" marker-end="url(#sd1ah)"/>
  <path class="sd1ar" d="M340 272 L340 306" marker-end="url(#sd1ah)"/>
  <path class="sd1ar" d="M550 272 L550 306" marker-end="url(#sd1ah)"/>
</svg>

- **在架构里的位置**：这个进程在 2.1 图的“数据商、券商：卖给客户”下面。前三件是数据商、券商的系统和它给的 SDK 做的；从回调开始的转统一结构、往队列和环里写，是接 SDK 的一方自己写的。
- **SDK 做了前三件**：连接、登录、订阅以后，SDK 在自己的线程上收包、解码、断线续传，回调交出厂商的结构体：快照、逐笔委托、逐笔成交、委托队列。
- **回调线程是 SDK 的**：回调里不能做慢活，慢了 SDK 会积压；也不能在回调里关连接，关闭要等这个线程退出，会卡死自己。
- **后两件自己写**：回调里转成统一结构，写两处：按股票写进策略热线程的 SPSC 队列；全量写一份进广播环，给落盘、监控。
- **热线程读 SPSC，广播环只给不急的读者**：
  - 策略的热线程按股票分片，每个只要自己那部分股票，读自己的 SPSC 队列，读到一条就在本线程更新订单簿、算信号、下单。订单簿各线程一份，互不加锁。
  - 广播环给落盘、监控：它们要全量、可以落后、随时挂上来，隔几毫秒醒一次批量读，跨核的代价落在它们身上。
  - 热线程不读广播环：它得盯着最新一格，每条都要跨核走两趟，还会让回调线程每次写都变贵；而且每条都要过一遍全量，别人的股票也得跳过。为什么这样分，见 [#5 1.6.4 和 1.7](/zh/posts/spmc-shared-memory-broadcast-ring/)。
- **为什么接 SDK 时热线程前面要隔一个队列，HFT 不用**：
  - HFT 收包的线程是自己的，收包、解码、订单簿、策略可以在一个线程里跑完，环只给落盘、监控。
  - 用 SDK 时，收包的线程是 SDK 的，在回调里跑策略会拖慢 SDK、卡住后面的行情，几个策略也没法各占一个核。所以回调里只转格式、写队列，策略的热线程从读队列开始一个线程跑完。
  - 代价是多一次跨核交接，约百纳秒级，比 SDK 本身几十微秒的延迟小得多。只有一个快策略时，也可以直接在回调里跑。
- **接 SDK 的热线程，快慢看在跟谁比**：
  - 慢在 SDK 之前：交易所到数据商、券商，再经专线到你的回调，已经几十到几百微秒，还带着厂商库的抖动。进程里那一次队列交接只有百纳秒级，不是瓶颈。
  - 所以拼微秒的策略不用 SDK，直接收交易所或券商的组播、自己写 feed handler（[2.4](#path)）。
  - 用 SDK 的，是对几十微秒到毫秒级不敏感的策略，比如日内 T0、指数增强、做市以外的大部分量化。这时热线程、绑核、不分配，图的不是再省几微秒，而是开盘行情突发时处理得过来、不积压，延迟不抖。
- **要自己核的**：厂商头文件常常写不全，价格倍数、委托类型、成交金额要拿真实行情逐个字段核；断线续传要验证前后不丢不重。
- **延迟**：从交易所到回调几十到几百微秒，抖动由厂商的库决定（[A 股行情 1.3](/zh/ref/a-share-market/#feed-path)）。

#### SDK 的线程在哪个核、绑没绑 {#sdk-thread}

> SDK 线程的本质：它是你进程里的普通线程，只是不是你创建的，用看自己线程的办法就能查到，也能改。

- **在回调里问**：回调就跑在 SDK 的线程上，第一次进回调时打一行日志就知道：

```cpp
#include <sched.h>
#include <pthread.h>
#include <sys/syscall.h>
#include <unistd.h>
#include <cstdio>

void logCallbackThread() {                        // 在第一次回调里调一次
    pid_t tid = (pid_t)syscall(SYS_gettid);       // 内核里的线程号，和 ps、top 里看到的对得上
    cpu_set_t set; CPU_ZERO(&set);
    pthread_getaffinity_np(pthread_self(), sizeof(set), &set);
    int allowed = CPU_COUNT(&set);                // 允许跑的核数：等于机器核数就是没绑
    std::printf("callback tid=%d now on cpu %d, allowed %d cpus
", tid, sched_getcpu(), allowed);
}
```

- **在进程外看**：
  - 列出所有线程和它们现在在哪个核：`ps -L -o tid,psr,comm -p <pid>`（`psr` 是当前所在的核）；`top -H -p <pid>` 看每个线程占多少 CPU。
  - 看一个线程允许跑在哪些核：`taskset -cp <tid>`，或者 `grep Cpus_allowed_list /proc/<pid>/task/<tid>/status`。列表是全部核，就是没绑。
  - 分清哪些是 SDK 的：初始化、登录前后各列一次，多出来的就是 SDK 起的；或者 `gdb -p <pid>` 里 `thread apply all bt`，栈底在 SDK 库里的就是。
- **没绑怎么办**：
  - 先看 SDK 文档有没有绑核的配置项，有就用它的。
  - 进程启动时用 `taskset -c` 限定一组核：之后创建的线程会继承创建它的线程的亲和性，SDK 的线程也在这组核里，但还是会在组内漂。
  - 精确到一个核：第一次进回调时，对 `pthread_self()` 调 `pthread_setaffinity_np`，或者在外面 `taskset -cp <核> <tid>`。这是改别人的线程，要先确认 SDK 不会自己再改回去、它的线程不会退出重建。
- **为什么要查**：回调线程没绑核，会被调度器挪来挪去，缓存跟着冷掉，还可能和热线程抢同一个核；延迟抖动常常就出在这里（[绑核与 NUMA](/zh/posts/cpu-affinity-core-isolation-numa/)）。

#### 行情的几种来源 {#feed-sources}

| 来源 | 谁在用 | 怎么收 |
| --- | --- | --- |
| 交易所直连 | 信息商、券商、数据商、量化 | 向上证信息、深证信息买 Level-2 授权，在离交易所最近的机房收，自己解码 |
| 券商提供 | 券商的客户，常和极速柜台一起开 | 券商给的行情 SDK |
| 券商的组播行情 | 机器放在券商机房或同机房的量化客户 | 券商在机房里把行情用组播转发过来（交易所原始格式或券商自己的二进制格式），客户自己写 feed handler 解码，不经过 SDK |
| 数据商的 SDK | 机构客户 | 数据商转发，客户用 SDK 回调收 |
| 期货柜台的行情 API | 期货量化 | CTP 的行情 API 按合约订阅，回调 `OnRtnDepthMarketData` 交出深度行情 |

### 2.4 低延迟的做法：直连交易所 {#path}

<svg viewBox="0 0 680 540" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="行情接入的两条路。最上面是交易所，撮合后按频道编号发出行情。左边是直连交易所的低延迟做法：网卡收组播（机器放在交易所旁，内核旁路），自己写的 feed handler（解码、按频道查序号、缺了补），订单簿重建（用逐笔还原每只股票的盘口），策略下单（同一台机器，全程几微秒）。右边是用数据商或券商的 SDK：数据商的 feed handler（它直连交易所，做左边那套），数据商转发（自己的协议，专线发给客户），你进程里的 SDK（收包、解码、断线续传），最后回调进入你的代码（统一结构、写环、落盘）。左边每一层都自己写；右边上三层是别人做好的，你从回调开始。" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .mk1bg  { fill: #fbfaf7; }
    .mk1ex  { fill: #f1efe8; stroke: #8a8f98; stroke-width: 1.3; }
    .mk1lnA { fill: #f1eef6; stroke: #c3b9d6; stroke-width: 1; stroke-dasharray: 5 4; }
    .mk1lnB { fill: #eaf3ef; stroke: #9cc5b3; stroke-width: 1; stroke-dasharray: 5 4; }
    .mk1b   { fill: #ffffff; stroke: #8a8f98; stroke-width: 1.3; }
    .mk1me  { fill: #fbe7df; stroke: #c4673f; stroke-width: 1.8; }
    .mk1ink { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .mk1sm  { fill: #4a463e; font-size: 11.5px; }
    .mk1hd  { fill: #1c1b18; font-size: 13.5px; font-weight: 700; }
    .mk1mut { fill: #6b6558; font-size: 12px; }
    .mk1ar  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .mk1hh  { fill: #6b6558; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mk1bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mk1ex { fill: #2a2925; stroke: #6f7380; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mk1lnA { fill: #23202b; stroke: #4c4560; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mk1lnB { fill: #1c2723; stroke: #3f5a4f; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mk1b { fill: #1d1c22; stroke: #6f7380; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mk1me { fill: #3d261d; stroke: #d88a63; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mk1ink, :root:is([data-theme="dark"], [data-theme="black"]) .mk1hd { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mk1sm, :root:is([data-theme="dark"], [data-theme="black"]) .mk1mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mk1ar { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .mk1hh { fill: #a19caf; }
  </style>
  <defs><marker id="mk1ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="mk1hh"/></marker></defs>
  <rect class="mk1bg" x="0" y="0" width="680" height="540" rx="10"/>
  <rect class="mk1ex" x="190" y="20" width="300" height="56" rx="8"/>
  <text class="mk1ink" x="340" y="43" text-anchor="middle">交易所</text>
  <text class="mk1sm" x="340" y="63" text-anchor="middle">撮合，按频道编号发出行情</text>
  <path class="mk1ar" d="M290 76 L200 106" marker-end="url(#mk1ah)"/>
  <path class="mk1ar" d="M390 76 L480 106" marker-end="url(#mk1ah)"/>
  <rect class="mk1lnA" x="30" y="110" width="300" height="366" rx="12"/>
  <text class="mk1hd" x="180" y="134" text-anchor="middle">直连交易所（低延迟）</text>
  <rect class="mk1lnB" x="350" y="110" width="300" height="366" rx="12"/>
  <text class="mk1hd" x="500" y="134" text-anchor="middle">用数据商或券商的 SDK</text>
  <rect class="mk1b" x="50" y="150" width="260" height="56" rx="8"/>
  <text class="mk1ink" x="180" y="173" text-anchor="middle">网卡收组播</text>
  <text class="mk1sm" x="180" y="193" text-anchor="middle">机器放在交易所旁，内核旁路</text>
  <path class="mk1ar" d="M180 206 L180 230" marker-end="url(#mk1ah)"/>
  <rect class="mk1b" x="50" y="234" width="260" height="56" rx="8"/>
  <text class="mk1ink" x="180" y="257" text-anchor="middle">自己写的 feed handler</text>
  <text class="mk1sm" x="180" y="277" text-anchor="middle">解码、按频道查序号、缺了补</text>
  <path class="mk1ar" d="M180 290 L180 314" marker-end="url(#mk1ah)"/>
  <rect class="mk1b" x="50" y="318" width="260" height="56" rx="8"/>
  <text class="mk1ink" x="180" y="341" text-anchor="middle">订单簿重建</text>
  <text class="mk1sm" x="180" y="361" text-anchor="middle">用逐笔还原每只股票的盘口</text>
  <path class="mk1ar" d="M180 374 L180 398" marker-end="url(#mk1ah)"/>
  <rect class="mk1b" x="50" y="402" width="260" height="56" rx="8"/>
  <text class="mk1ink" x="180" y="425" text-anchor="middle">策略下单</text>
  <text class="mk1sm" x="180" y="445" text-anchor="middle">同一台机器，全程几微秒</text>
  <rect class="mk1b" x="370" y="150" width="260" height="56" rx="8"/>
  <text class="mk1ink" x="500" y="173" text-anchor="middle">数据商的 feed handler</text>
  <text class="mk1sm" x="500" y="193" text-anchor="middle">它直连交易所，做左边那套</text>
  <path class="mk1ar" d="M500 206 L500 230" marker-end="url(#mk1ah)"/>
  <rect class="mk1b" x="370" y="234" width="260" height="56" rx="8"/>
  <text class="mk1ink" x="500" y="257" text-anchor="middle">数据商转发</text>
  <text class="mk1sm" x="500" y="277" text-anchor="middle">自己的协议，专线发给客户</text>
  <path class="mk1ar" d="M500 290 L500 314" marker-end="url(#mk1ah)"/>
  <rect class="mk1b" x="370" y="318" width="260" height="56" rx="8"/>
  <text class="mk1ink" x="500" y="341" text-anchor="middle">SDK（在你的进程里）</text>
  <text class="mk1sm" x="500" y="361" text-anchor="middle">收包、解码、断线续传</text>
  <path class="mk1ar" d="M500 374 L500 398" marker-end="url(#mk1ah)"/>
  <rect class="mk1me" x="370" y="402" width="260" height="56" rx="8"/>
  <text class="mk1ink" x="500" y="425" text-anchor="middle">回调 → 你的代码</text>
  <text class="mk1sm" x="500" y="445" text-anchor="middle">统一结构 → 写环 → 落盘</text>
  <text class="mk1mut" x="340" y="506" text-anchor="middle">左边每一层都自己写；右边上三层是别人做好的，你从回调开始</text>
</svg>

- **左边是低延迟的做法**：自己直连交易所收行情，自己写 feed handler，后面紧接着订单簿和策略，从收到行情到报单全程几微秒。
- **右边是用 SDK**：数据商或券商在它那边直连交易所，再用自己的协议转发；你进程里的 SDK 收包、解码、续传，回调交出结构体。
- **两边做的事一样**：都是 2.2 那一套，区别只是收消息、解码、排序谁做、离交易所多远、中间转了几手。
- **券商那边也有两种给法**：
  - SDK：解码在 SDK 里，你在回调里拿结构体。方便，但多了一层库和 SDK 的线程。
  - 组播：券商在机房里把行情用组播直接转发给客户的机器，客户自己收包、解码、补缺。省掉了 SDK 这一层，更快，代价是前三件要自己写。
- **所以问“用 SDK 还是组播”**：问的是前三件是谁做的。用 SDK 就是别人做了前三件，自己从回调开始写。
- **SDK 不等于 TCP**：传输方式和谁解码是两件事。
  - 走专线、跨机房时多用 TCP：可靠，断了能续传，每个客户一条会话。
  - 和券商同机房时，有的 SDK 也能收组播，比如中泰 XTP 的行情 API 登录时可以选 TCP 或 UDP；这时包还是 SDK 收、SDK 解，你照样从回调拿结构体。

#### 两种做法的区别 {#compare}

| 项 | 直连交易所 | 用 SDK |
| --- | --- | --- |
| feed handler 谁写 | 自己 | 数据商或券商；你只接 SDK |
| 机器在哪 | 离交易所最近的机房 | 自己的机房，经专线收推送 |
| 延迟 | 软件几微秒；收包、解码改由 FPGA 做，到亚微秒 | 几十到几百微秒，抖动由厂商的库决定 |
| 拿到的是什么 | 网卡上的原始字节 | 回调里的结构体 |
| 要懂的 | 交易所协议、组播、重传、内核旁路 | SDK 的线程模型、字段口径、断线续传 |

#### 用 FPGA 收包、解码 {#fpga}

- **FPGA 是替换，不是在软件后面再加一步**：
  - 软件做法：网卡只收包，收包、解码、查序号都在 CPU 上跑，几微秒。
  - FPGA 做法：把这几步直接做进网卡上的 FPGA，包一进网卡就在硬件里解码、查序号，CPU 拿到的已经是解好的结构体，省掉 PCIe 搬运和软件解码，到亚微秒。
  - 再往前一步，连订单簿和简单的触发条件也放进 FPGA，满足条件直接在网卡上发单，CPU 只负责调参数和监控。
  - 代价是开发慢、改一次要重新综合，逻辑只能写简单的，所以复杂策略还留在 CPU 上。

#### 机器放在哪，单子走不走券商 {#colo}

- **下单一定经过券商**：只有会员券商有交易单元，委托都要经券商报给交易所（[3.2](#counter-what)）。低延迟的做法用的是券商的极速柜台，柜台和自己的机器放在同一个机房。
- **“直连”说的是行情和距离**：行情可以买授权，直接收交易所发的数据；报单还是自己的程序 → 券商极速柜台 → 交易所交易网关。
- **以前的托管机房**：交易所直属的托管机房要经券商、期货公司申请，私募用券商的机柜，或者自己租。
- **2026 年 7 月底起变了**：交易所关闭托管机房里的局域网交易、行情线路，统一改走广域网，交易和行情线路的双向时延都按 2 ms 的标准；量化私募的服务器搬出交易所机房，转到周边的第三方机房（[第一财经](https://finance.eastmoney.com/a/202608053832389059.html)、[财联社](https://www.cls.cn/detail/2475131)）。

### 2.5 低延迟程序怎么跑 {#hft}

- **盘前**：
  - 起进程、绑核，订单簿和缓冲区一次性分配好，加载当天的代码表。
  - 连上行情的实时会话和重传会话、柜台的交易会话，各自登录。
  - 预热：把热路径的代码和数据先跑几遍，让它们进缓存。
- **盘中**：一个绑核的线程忙轮询，来一个包就从收包一路跑到策略；要报单，也在这个线程里编码发出去。
- **盘后**：对账；当天收到的原始包已经录成录像，用来回放复现问题、做回测。

<svg viewBox="0 0 680 390" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="HFT 行情热路径：一个绑核、忙轮询的线程里，依次是网卡组播包、收包（忙轮询、内核旁路）、分帧校验（按长度切、验校验和）、解码（大端转结构体）、查序号（跳号先缓存再去补）、订单簿（逐笔改盘口）、策略（算信号）、报单（编码发给柜台）。线程外面有三样：查序号缺号时找重传会话（TCP）补；订单簿之后写一份进广播环，给别的核上的落盘和监控；报单发往柜台和交易所。" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .hf1bg  { fill: #fbfaf7; }
    .hf1th  { fill: #f1eef6; stroke: #c3b9d6; stroke-width: 1; stroke-dasharray: 5 4; }
    .hf1b   { fill: #ffffff; stroke: #8a8f98; stroke-width: 1.3; }
    .hf1o   { fill: #eaf3ef; stroke: #6f9f8a; stroke-width: 1.3; }
    .hf1ink { fill: #1c1b18; font-size: 13px; font-weight: 700; }
    .hf1sm  { fill: #4a463e; font-size: 11.5px; }
    .hf1hd  { fill: #1c1b18; font-size: 13.5px; font-weight: 700; }
    .hf1mut { fill: #6b6558; font-size: 12px; }
    .hf1ar  { stroke: #6b6558; stroke-width: 1.4; fill: none; }
    .hf1ad  { stroke: #6b6558; stroke-width: 1.3; fill: none; stroke-dasharray: 5 4; }
    .hf1hh  { fill: #6b6558; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1th { fill: #23202b; stroke: #4c4560; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1b { fill: #1d1c22; stroke: #6f7380; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1o { fill: #1c2723; stroke: #5f8f7a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1ink, :root:is([data-theme="dark"], [data-theme="black"]) .hf1hd { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1sm, :root:is([data-theme="dark"], [data-theme="black"]) .hf1mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1ar, :root:is([data-theme="dark"], [data-theme="black"]) .hf1ad { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .hf1hh { fill: #a19caf; }
  </style>
  <defs><marker id="hf1ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="hf1hh"/></marker></defs>
  <rect class="hf1bg" x="0" y="0" width="680" height="390" rx="10"/>
  <rect class="hf1th" x="20" y="20" width="640" height="232" rx="12"/>
  <text class="hf1hd" x="340" y="44" text-anchor="middle">一个绑核的线程，忙轮询，从收包跑到报单</text>
  <rect class="hf1b" x="41" y="64" width="130" height="52" rx="8"/>
  <text class="hf1ink" x="106" y="85" text-anchor="middle">网卡</text>
  <text class="hf1sm" x="106" y="104" text-anchor="middle">交易所的组播包</text>
  <path class="hf1ar" d="M171 90 L195 90" marker-end="url(#hf1ah)"/>
  <rect class="hf1b" x="197" y="64" width="130" height="52" rx="8"/>
  <text class="hf1ink" x="262" y="85" text-anchor="middle">收包</text>
  <text class="hf1sm" x="262" y="104" text-anchor="middle">忙轮询，内核旁路</text>
  <path class="hf1ar" d="M327 90 L351 90" marker-end="url(#hf1ah)"/>
  <rect class="hf1b" x="353" y="64" width="130" height="52" rx="8"/>
  <text class="hf1ink" x="418" y="85" text-anchor="middle">分帧、校验</text>
  <text class="hf1sm" x="418" y="104" text-anchor="middle">按长度切，验校验和</text>
  <path class="hf1ar" d="M483 90 L507 90" marker-end="url(#hf1ah)"/>
  <rect class="hf1b" x="509" y="64" width="130" height="52" rx="8"/>
  <text class="hf1ink" x="574" y="85" text-anchor="middle">解码</text>
  <text class="hf1sm" x="574" y="104" text-anchor="middle">大端 → 结构体</text>
  <path class="hf1ar" d="M574 116 L574 138 L106 138 L106 170" marker-end="url(#hf1ah)"/>
  <rect class="hf1b" x="41" y="172" width="130" height="52" rx="8"/>
  <text class="hf1ink" x="106" y="193" text-anchor="middle">查序号</text>
  <text class="hf1sm" x="106" y="212" text-anchor="middle">跳号先缓存，去补</text>
  <path class="hf1ar" d="M171 198 L195 198" marker-end="url(#hf1ah)"/>
  <rect class="hf1b" x="197" y="172" width="130" height="52" rx="8"/>
  <text class="hf1ink" x="262" y="193" text-anchor="middle">订单簿</text>
  <text class="hf1sm" x="262" y="212" text-anchor="middle">逐笔改盘口</text>
  <path class="hf1ar" d="M327 198 L351 198" marker-end="url(#hf1ah)"/>
  <rect class="hf1b" x="353" y="172" width="130" height="52" rx="8"/>
  <text class="hf1ink" x="418" y="193" text-anchor="middle">策略</text>
  <text class="hf1sm" x="418" y="212" text-anchor="middle">算信号，决定报不报</text>
  <path class="hf1ar" d="M483 198 L507 198" marker-end="url(#hf1ah)"/>
  <rect class="hf1b" x="509" y="172" width="130" height="52" rx="8"/>
  <text class="hf1ink" x="574" y="193" text-anchor="middle">报单</text>
  <text class="hf1sm" x="574" y="212" text-anchor="middle">编码，发给柜台</text>
  <path class="hf1ad" d="M106 224 L106 278" marker-end="url(#hf1ah)"/>
  <path class="hf1ad" d="M262 224 L340 278" marker-end="url(#hf1ah)"/>
  <path class="hf1ar" d="M574 224 L574 278" marker-end="url(#hf1ah)"/>
  <rect class="hf1o" x="31" y="280" width="150" height="52" rx="8"/>
  <text class="hf1ink" x="106" y="301" text-anchor="middle">重传会话（TCP）</text>
  <text class="hf1sm" x="106" y="320" text-anchor="middle">要回缺的那段</text>
  <rect class="hf1o" x="250" y="280" width="180" height="52" rx="8"/>
  <text class="hf1ink" x="340" y="301" text-anchor="middle">广播环 → 别的核</text>
  <text class="hf1sm" x="340" y="320" text-anchor="middle">落盘录像、监控</text>
  <rect class="hf1o" x="499" y="280" width="150" height="52" rx="8"/>
  <text class="hf1ink" x="574" y="301" text-anchor="middle">柜台 → 交易所</text>
  <text class="hf1sm" x="574" y="320" text-anchor="middle">回报从这里回来</text>
  <text class="hf1mut" x="340" y="364" text-anchor="middle">框里是热路径，中间不经过队列、不换线程；框外的旁路不挡它</text>
</svg>

- **一个线程跑到底，是为了中间不交接**：每交接一次，就多一次跨核搬缓存行和等待，抖动也跟着来（[交易系统架构 3.1](/zh/ref/trading-architecture/#run-to-completion)）。
- **忙轮询、内核旁路，是为了收包不进内核**：网卡的包直接进用户态，线程一直在问“有新包吗”，不睡，也不等中断。
- **落盘、监控放在框外**：热路径只往环里写一份就走，慢活在别的核上做。

#### 收包：组播丢包和内核旁路 {#recv}

> 收包的本质：组播只管快不管丢，丢没丢靠序号发现，丢了靠 A/B 两路和 TCP 重传补回来。

- **实时行情走组播**：组播是 UDP，交易所发一次，所有订阅的机器都收到。UDP 不重传、不保序，丢了发送方也不知道。
- **丢包发生在哪几处**：
  - 网络上：行情突发时，交换机端口的缓冲一下子满了，后面的包被丢掉。
  - 网卡上：网卡的接收环满了，程序来不及取走。
  - 内核里（不旁路时）：socket 接收缓冲满了，程序读得慢。
- **丢了怎么发现、怎么补**：靠序号，A/B 两路先挡，再找重传服务要，见 [2.2 按序号排好](#seq)。
- **内核旁路是什么**：不经过内核协议栈收包。网卡把包直接 DMA 到映射进用户态的接收环，程序的线程绑核、忙轮询这个环，没有中断，没有系统调用，也不用从内核缓冲再拷一遍。常见的有 Solarflare 的 ef_vi 和 Onload、DPDK。
- **内核旁路照样会丢**：
  - 网络上、交换机上丢的包，旁路管不着。
  - 旁路去掉了内核 socket 缓冲这一层，程序读得慢，网卡接收环一满，新包就直接被丢掉，前面没有缓冲兜底。
  - 它换来的是延迟低、抖动小，不是不丢包。丢了照样靠序号发现，再用 A/B 两路、重传补。
- **怎么少丢**：热线程只做收包到出结果这一段，慢活放到环外；接收环开大；行情和别的流量分开，各走各的网卡。

### 2.6 代码：一个简化的 feed handler {#hft-code}

下面把热路径写成一个能跑的程序：消息格式仿深交所 Binary（头是 MsgType 和 BodyLength，尾是校验和，整数都是大端），包用手工造的代替网卡。故意让第 1 个包装两条消息、3 号丢掉、4 号重复，看序号检查怎么处理。

```cpp
// HFT 行情热路径的简化版：收包 → 分帧校验 → 大端解码 → 按频道查序号、缺了补 → 订单簿 → 策略
// 消息格式仿深交所 Binary：头 MsgType(u32) + BodyLength(u32)，体，尾 Checksum(u32)，整数都是大端
// 真实程序里包来自网卡（组播 + 内核旁路），这里用一串手工造的包代替，好在一个文件里跑起来
// g++ -std=c++20 -O2 -Wall -Wextra feed_handler.cpp -o feed && ./feed
#include <cstdint>
#include <cstdio>
#include <cstring>
#include <map>
#include <vector>

// ---------- 1. 大端读写 ----------
static uint32_t rd32(const uint8_t* p) { uint32_t v; std::memcpy(&v, p, 4); return __builtin_bswap32(v); }
static uint64_t rd64(const uint8_t* p) { uint64_t v; std::memcpy(&v, p, 8); return __builtin_bswap64(v); }
static void wr32(std::vector<uint8_t>& b, uint32_t v) { for (int i = 3; i >= 0; --i) b.push_back(uint8_t(v >> (8 * i))); }
static void wr64(std::vector<uint8_t>& b, uint64_t v) { for (int i = 7; i >= 0; --i) b.push_back(uint8_t(v >> (8 * i))); }

// ---------- 2. 解码后的统一结构 ----------
constexpr uint32_t kOrder = 300192;   // 逐笔委托
constexpr uint32_t kTrade = 300191;   // 逐笔成交
struct Tick {
    uint32_t type;
    uint16_t channel;
    uint64_t seq;          // 频道内连续编号（深交所叫 ApplSeqNum）
    int64_t  price;        // 定点数，4 位小数：186400 = 18.64 元
    int64_t  qty;
    char     side;         // '1' 买，'2' 卖；成交里填主动方
};

// ---------- 3. 订单簿和策略：只做一只股票，只记每个价位的总量 ----------
struct Book {
    std::map<int64_t, int64_t, std::greater<>> bids;   // 价高的在前
    std::map<int64_t, int64_t> asks;                    // 价低的在前
    void apply(const Tick& t) {
        if (t.type == kOrder) {
            (t.side == '1' ? bids[t.price] : asks[t.price]) += t.qty;
        } else if (t.side == '1') {                     // 成交：主动买吃卖一，主动卖吃买一
            eat(asks, t.qty);
        } else {
            eat(bids, t.qty);
        }
    }
    static void eat(auto& lv, int64_t qty) {
        auto it = lv.begin();
        if (it != lv.end() && (it->second -= qty) <= 0) lv.erase(it);
    }
};
struct Strategy {
    void onBook(const Book& b, uint64_t seq) {
        int64_t bid = b.bids.empty() ? 0 : b.bids.begin()->first;
        int64_t ask = b.asks.empty() ? 0 : b.asks.begin()->first;
        std::printf("seq %2llu  买一 %.2f  卖一 %.2f\n", (unsigned long long)seq, bid / 1e4, ask / 1e4);
        // 真实策略在这里判断要不要报单，报单也在这个线程里编码发出去
    }
};

// ---------- 4. 按频道查序号：重复丢掉，跳号先缓存，同时要求重传 ----------
template <class Deliver, class Resend>
struct Sequencer {
    uint64_t expected = 1;
    std::map<uint64_t, Tick> pending;   // 先到的、序号靠后的消息
    Deliver deliver; Resend resend;
    void on(const Tick& t) {
        if (t.seq < expected || pending.count(t.seq)) return;           // 收过了，丢
        if (t.seq > expected) {                                         // 中间缺了
            if (pending.empty()) resend(t.channel, expected, t.seq - 1);
            pending.emplace(t.seq, t);
            return;
        }
        deliver(t); ++expected;
        for (auto it = pending.begin(); it != pending.end() && it->first == expected; it = pending.erase(it)) {
            deliver(it->second); ++expected;                            // 补齐了，按顺序放出去
        }
    }
};

// ---------- 5. 分帧、校验、解码：一个包里可能有好几条消息 ----------
template <class OnTick>
void onPacket(const uint8_t* p, size_t n, OnTick onTick) {
    while (n >= 12) {
        uint32_t type = rd32(p), len = rd32(p + 4);
        if (n < 8 + len + 4) return;                                    // 半条，等下一个包（TCP 才会有）
        uint32_t sum = 0;
        for (size_t i = 0; i < 8 + len; ++i) sum += p[i];
        if (sum % 256 != rd32(p + 8 + len)) return;                     // 校验和不对，丢掉这个包
        const uint8_t* b = p + 8;
        Tick t{type, uint16_t(rd32(b)), rd64(b + 4), int64_t(rd64(b + 12)), int64_t(rd64(b + 20)), char(b[28])};
        onTick(t);
        p += 8 + len + 4; n -= 8 + len + 4;
    }
}

// ---------- 造包：模拟交易所发出来的东西 ----------
static std::vector<uint8_t> msg(uint32_t type, uint64_t seq, int64_t price, int64_t qty, char side) {
    std::vector<uint8_t> b;
    wr32(b, type); wr32(b, 29);
    wr32(b, 2011); wr64(b, seq); wr64(b, uint64_t(price)); wr64(b, uint64_t(qty)); b.push_back(uint8_t(side));
    uint32_t sum = 0; for (uint8_t c : b) sum += c;
    wr32(b, sum % 256);
    return b;
}

int main() {
    std::vector<std::vector<uint8_t>> m = {
        msg(kOrder, 1, 186300, 500, '1'),   // 买 18.63
        msg(kOrder, 2, 186500, 300, '2'),   // 卖 18.65
        msg(kOrder, 3, 186400, 200, '1'),   // 买 18.64
        msg(kTrade, 4, 186500, 300, '1'),   // 主动买吃掉卖一
        msg(kOrder, 5, 186600, 100, '2'),   // 卖 18.66
    };
    Book book; Strategy strat;
    std::vector<uint64_t> resendFrom;
    auto deliver = [&](const Tick& t) { book.apply(t); strat.onBook(book, t.seq); };
    auto resend  = [&](uint16_t ch, uint64_t from, uint64_t to) {
        std::printf("频道 %u 缺 %llu..%llu，到重传端口要\n", ch, (unsigned long long)from, (unsigned long long)to);
        resendFrom.push_back(from);
    };
    Sequencer<decltype(deliver), decltype(resend)> seq{1, {}, deliver, resend};
    auto onTick = [&](const Tick& t) { seq.on(t); };

    // 组播包：第 1 个包里装两条；3 号丢了；4 号到了两次
    std::vector<uint8_t> pkt = m[0]; pkt.insert(pkt.end(), m[1].begin(), m[1].end());
    onPacket(pkt.data(), pkt.size(), onTick);
    onPacket(m[3].data(), m[3].size(), onTick);
    onPacket(m[3].data(), m[3].size(), onTick);
    onPacket(m[4].data(), m[4].size(), onTick);
    // 重传端口把 3 号补回来，3、4、5 按顺序放出
    onPacket(m[2].data(), m[2].size(), onTick);

    bool ok = book.bids.begin()->first == 186400 && book.asks.begin()->first == 186600 && resendFrom.size() == 1;
    std::puts(ok ? "全部测试通过！" : "结果不对");
    return ok ? 0 : 1;
}
```

输出：

```text
seq  1  买一 18.63  卖一 0.00
seq  2  买一 18.63  卖一 18.65
频道 2011 缺 3..3，到重传端口要
seq  3  买一 18.64  卖一 18.65
seq  4  买一 18.64  卖一 0.00
seq  5  买一 18.64  卖一 18.66
全部测试通过！
```

4 号先到，没有直接用，先缓存起来并要求重传；3 号补回来以后，3、4、5 按顺序放出。重复的那个 4 号被丢掉了。

真实程序里，包从网卡来。用普通 socket 收组播是下面这样，HFT 会把 `recv` 换成内核旁路的接口，循环不变：

```cpp
int fd = socket(AF_INET, SOCK_DGRAM, 0);
sockaddr_in addr{};
addr.sin_family = AF_INET;
addr.sin_port = htons(port);
addr.sin_addr.s_addr = htonl(INADDR_ANY);
bind(fd, reinterpret_cast<sockaddr*>(&addr), sizeof addr);

ip_mreq mreq{};                                    // 加入组播组：交易所往这个组地址发
mreq.imr_multiaddr.s_addr = inet_addr(group);
mreq.imr_interface.s_addr = inet_addr(nic_ip);     // 从哪块网卡收
setsockopt(fd, IPPROTO_IP, IP_ADD_MEMBERSHIP, &mreq, sizeof mreq);
fcntl(fd, F_SETFL, O_NONBLOCK);

uint8_t buf[2048];
for (;;) {                                         // 线程绑在独占的核上，一直问，不睡
    ssize_t n = recv(fd, buf, sizeof buf, 0);
    if (n > 0) onPacket(buf, size_t(n), onTick);
}
```

**真实程序还要做的**：

- **收包**：真实的用 ef_vi、DPDK 或 Onload 绕过内核；再快就把收包、解码整段换成 FPGA 网卡来做（[2.4](#fpga)）。
- **上海要先解 FAST**：字段按“没带值就沿用上一条”编码，解码要记住每个字段上一条的值。
- **A、B 两路择优**：同一份数据从两条线路各收一份，按序号谁先到用谁。
- **重传要设超时**：补不回来要报警；快照不补，等下一张。
- **频道多**：按频道分给几个线程，一个频道只能一个线程处理，才能保证顺序。
- **订单簿不用 `std::map`**：按价位下标的数组，盘前一次分配好，热路径上不分配内存；还要处理撤单（深圳的撤单在成交消息里）和没有价格的市价单。

### 2.7 行情软件公司和 HFT 的不同 {#vendor-vs-hft}

- **收行情这一段一样**：都直连交易所，自己收包、解码、查序号、补缺。
- **转成统一结构以后不一样**：HFT 交给同一个线程里的订单簿和策略，要的是自己最快下单；行情软件公司要加工，再一级级推给大量用户，要的是吞吐和稳定。

| 项 | HFT | 行情软件公司（信息商） |
| --- | --- | --- |
| 目标 | 自己比别人先下单 | 把行情及时、稳定地推给大量用户 |
| 延迟要求 | 微秒级，看单线程的延迟和抖动 | 用户看盘，毫秒级就够；更看吞吐和稳定 |
| 难点 | 热路径上每一步的耗时 | 扇出：全市场加工（K 线、指标）、多级转发、海量连接、处理不过来的客户端 |
| 下游 | 同一台机器上的策略 | 一级级行情服务器，最后到 App |
| 常用做法 | 内核旁路、绑核、忙轮询、一个线程跑到底 | 先发全量快照再发增量，慢客户端合并更新只发最新值，主备和水平扩展 |

- **交易这条，行情软件公司接的是各家券商的柜台**：App 里的“交易”背后，是登录某家券商的账户，委托经这家券商的集中交易柜台报出去。
- **所以在这类公司，“行情接入”可能指服务端，也可能指客户端**：
  - 服务端从交易所或数据源收行情。
  - 客户端从自己的行情服务器收推送。

行情软件公司内部具体怎么实现，没有公开资料；上面是按业务推出来的。

## 3. 交易：券商柜台 {#counter}

### 3.1 例子：在手机上买 1000 股 {#counter-example}

> 柜台的本质：券商替你管账、把关、转交委托的那套服务器。

<svg viewBox="0 0 680 400" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="在手机 App 上买 1000 股的过程。三方从左到右：你的 App、券商柜台、交易所。第 1 步，App 把“买 1000 股，限价 10.00 元”发给柜台。柜台查资金够不够，冻结 1 万元。第 2 步，柜台按交易所的协议把委托报给交易所。第 3 步，交易所回确认，状态变成已报。第 4 步，交易所撮合成交后回成交回报。柜台扣钱、加 1000 股持仓。第 5 步，柜台把“已成交”推给 App。" style="max-width:100%;height:auto;font-family:'PingFang SC','Microsoft YaHei','Noto Sans CJK SC',ui-sans-serif,system-ui,sans-serif">
  <style>
    .ct1bg  { fill: #fbfaf7; }
    .ct1b   { fill: #ffffff; stroke: #8a8f98; stroke-width: 1.3; }
    .ct1n   { fill: #fff4dc; stroke: #b8964a; stroke-width: 1.3; }
    .ct1ink { fill: #1c1b18; font-size: 14px; font-weight: 700; }
    .ct1sm  { fill: #3a372f; font-size: 12px; }
    .ct1mut { fill: #6b6558; font-size: 12px; }
    .ct1ln  { stroke: #b9b6ac; stroke-width: 1.2; stroke-dasharray: 4 4; fill: none; }
    .ct1ar  { stroke: #6b6558; stroke-width: 1.5; fill: none; }
    .ct1hh  { fill: #6b6558; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ct1bg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ct1b { fill: #1d1c22; stroke: #6f7380; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ct1n { fill: #3a3220; stroke: #b8964a; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ct1ink { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ct1sm { fill: #d2cfdb; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ct1mut { fill: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ct1ln { stroke: #4a4855; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ct1ar { stroke: #a19caf; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ct1hh { fill: #a19caf; }
  </style>
  <defs><marker id="ct1ah" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0,0 L10,5 L0,10 z" class="ct1hh"/></marker></defs>
  <rect class="ct1bg" x="0" y="0" width="680" height="400" rx="10"/>
  <rect class="ct1b" x="50" y="20" width="140" height="40" rx="8"/>
  <text class="ct1ink" x="120" y="45" text-anchor="middle">你的 App</text>
  <rect class="ct1b" x="270" y="20" width="140" height="40" rx="8"/>
  <text class="ct1ink" x="340" y="45" text-anchor="middle">券商柜台</text>
  <rect class="ct1b" x="490" y="20" width="140" height="40" rx="8"/>
  <text class="ct1ink" x="560" y="45" text-anchor="middle">交易所</text>
  <path class="ct1ln" d="M120 60 L120 370"/>
  <path class="ct1ln" d="M340 60 L340 120"/>
  <path class="ct1ln" d="M340 160 L340 268"/>
  <path class="ct1ln" d="M340 308 L340 370"/>
  <path class="ct1ln" d="M560 60 L560 370"/>
  <text class="ct1sm" x="230" y="86" text-anchor="middle">① 买 1000 股，限价 10.00</text>
  <path class="ct1ar" d="M120 96 L336 96" marker-end="url(#ct1ah)"/>
  <rect class="ct1n" x="250" y="120" width="180" height="40" rx="6"/>
  <text class="ct1sm" x="340" y="145" text-anchor="middle">查资金，冻结 1 万元</text>
  <text class="ct1sm" x="450" y="182" text-anchor="middle">② 报盘：按交易所协议发</text>
  <path class="ct1ar" d="M340 192 L556 192" marker-end="url(#ct1ah)"/>
  <text class="ct1sm" x="450" y="214" text-anchor="middle">③ 确认：已报</text>
  <path class="ct1ar" d="M560 224 L344 224" marker-end="url(#ct1ah)"/>
  <text class="ct1sm" x="450" y="246" text-anchor="middle">④ 成交回报：成交 1000 股</text>
  <path class="ct1ar" d="M560 256 L344 256" marker-end="url(#ct1ah)"/>
  <rect class="ct1n" x="250" y="268" width="180" height="40" rx="6"/>
  <text class="ct1sm" x="340" y="293" text-anchor="middle">扣钱，加 1000 股持仓</text>
  <text class="ct1sm" x="230" y="330" text-anchor="middle">⑤ 推给你：已成交</text>
  <path class="ct1ar" d="M340 340 L124 340" marker-end="url(#ct1ah)"/>
  <text class="ct1mut" x="340" y="388" text-anchor="middle">黄框是柜台自己做的事：下单前把关，成交后记账</text>
</svg>

- **柜台就是券商的交易服务器**：名字来自以前营业部的柜台，人去窗口填单、柜员录入；现在窗口没了，那套“替客户下单、记账”的系统还叫柜台。
- **它在中间管账、把关、转交、记结果**：
  - 管账：你有多少钱、多少股。
  - 把关：下单前查钱够不够、股够不够卖，先把钱冻结住，防止同一笔钱下两次单。
  - 转交：把委托翻译成交易所的协议，发给交易所。
  - 记结果：交易所回来确认、成交、撤单，柜台据此扣钱、加股，再告诉你。
- **交易所只认券商，不认你**：交易所那边看到的是“某券商的某个交易单元报了一笔买单”，你是谁、钱够不够，全由柜台负责。
- **类比**：像银行的核心系统。你在手机银行转账，扣款、限额检查、发给对方银行，都是银行的系统替你做的；柜台对股票交易就是这个角色。

### 3.2 柜台做什么 {#counter-what}

- **为什么一定要经过券商**：只有交易所的会员（券商）有交易单元（俗称席位），个人和机构的委托都要经券商报出去，券商还要替交易所把风控和清算这两关。
- **柜台做的事**：
  - 账户：客户资料、资金、持仓。
  - 事前风控：资金够不够买；持仓够不够卖，A 股当天买的当天不能卖（T+1）；价格和数量合不合规。
  - 报盘：把委托按交易所的协议发给交易所的交易网关。
  - 回报：收交易所的确认、成交、撤单，更新资金和持仓，再推给客户。
  - 清算：盘后和中国结算清算交收、对账。
- **一般分三块**：柜台核心（账户、资金、持仓那些表），对外接口（App、网上交易、程序化客户从这里进），报盘（和交易所交易网关通信）。

### 3.3 两类柜台 {#counter-types}

| 类 | 面向谁 | 放在哪 | 快慢 | 常见产品 |
| --- | --- | --- | --- | --- |
| 集中交易柜台（普通柜台） | 全体经纪客户；App、网上交易都落在这里 | 券商自己的数据中心 | 毫秒级 | 恒生 UF、金证、顶点 A5 |
| 极速柜台 | 量化私募等机构，客户用 API 程序化下单 | 离交易所最近的机房（2026 年 7 月底前在交易所托管机房里） | 微秒级 | 恒生 UFT、华锐 ATP、宽睿 OES、顶点 HTS、金证 FOS、盛立 REM；中泰 XTP 是券商自研的 |
| 期货柜台 | 期货公司的客户 | 期货公司机房或交易所托管 | 视部署 | CTP（上期技术）最常见，同一套给交易 API 和行情 API |

**举例**：

- **普通柜台**：你用券商 App 或行情软件里的“交易”买股票，就是它。散户的下单、撤单、查资金，还有两融、新股申购、理财，全在这一套里；一笔单子在柜台里走一遍几毫秒，人感觉不到。
- **极速柜台**：量化私募的程序一秒可能要报几十上百笔，几毫秒就太慢了。券商给它单独开极速柜台的账户，程序通过 API（比如中泰的 XTP）下单；柜台只做下单、撤单、查询和必要的风控，数据都在内存里，机器放在离交易所最近的机房，一笔在柜台里只要几十微秒。
- **类比**：普通柜台像银行大厅的窗口，什么业务都办；极速柜台像只办一件事的快速通道。

极速柜台快，是因为功能砍到只剩下单、撤单、查询，内存里做风控，而且机器离交易所近。

### 3.4 柜台和交易所之间：交易网关 {#trade-gateway}

- **交易网关是交易所给会员的报单入口**：和收行情的行情网关对应，也部署在接入方的机房。
- **深交所是 TGW**：2016 年起用流式报盘，协议是 Binary 或 STEP。
- **上交所是 TDGW**：2022 年 7 月起分批上线，替换原来的 EzOES 数据库报盘。
- **数据库报盘和流式报盘的区别**：
  - 数据库报盘：券商把委托写进报盘库的表，交易所的报盘程序去读。
  - 流式报盘：券商和交易网关之间是一条 TCP 会话，委托和回报都是消息，直接收发，延迟低得多。

### 3.5 接柜台 API 要处理什么 {#counter-api}

- **下单是异步的**：下单函数返回只说明请求发出去了，柜台风控过没过、交易所确没确认、成没成交，都在之后的回调里。
- **每笔订单有状态**：
  - 正常走完：未报 → 已报 → 部分成交 → 全部成交。
  - 中途结束：已撤、部撤，或者被柜台、交易所拒掉成了废单。
- **两个编号要对上**：自己生成的报单编号（CTP 叫 OrderRef）和柜台、交易所回的委托编号，建一张映射，回报靠它找回自己的订单。
- **回报会乱序、会重复**：成交回报可能比委托确认先到，同一条回报可能来两次，按编号去重、按状态只往前走。
- **断线重连以后先查询再继续**：查委托、成交、持仓，和本地状态对账；不对账就重发，可能重复报单。
- **报单有流控**：柜台和交易所都限制每秒报单数，超了直接拒单，自己要先限速。

## 4. 招聘和面试里的说法 {#phrases}

### 4.1 各种“接入经验”指什么 {#experience}

| 说法 | 指什么 | 被问时会问到 |
| --- | --- | --- |
| 行情接入经验 | 收行情：连接、订阅、解码、序号检查、补缺，变成统一结构 | 用的哪家 SDK、回调线程怎么处理、丢包怎么发现、字段怎么核 |
| 交易所直连经验 | 自己对接交易所的协议，不经过 SDK | 行情网关或交易网关的会话、心跳、重传，组播为什么还要 TCP |
| 券商柜台对接经验（交易接口经验） | 调柜台的 API 下单、撤单、查询 | 订单状态、回报乱序、两个编号怎么对、断线以后怎么对账 |
| CTP、XTP 经验 | 用过某一家具体柜台的 API | Api 发请求、Spi 收回调的模型；报单编号；流控 |
| FIX 经验 | 国际通用的交易协议，对接海外券商或交易所用 | 下单和执行回报这两类消息，会话序号和重发 |
| 低延迟经验 | 离交易所近、绑核、忙轮询、内核旁路、FPGA | 延迟怎么测、抖动从哪来 |

### 4.2 常问 {#qa}

| 问 | 答 |
| --- | --- |
| 你了解行情接入吗 | 了解整体结构：交易所按频道编号发出来，接入方收包、解码、查序号、缺了到重传端口补，再转成统一结构分发出去；低延迟的做法还会在同一个线程里接着做订单簿和策略。实习里我用的是 SDK，做的是回调之后这一段：转统一结构、经广播环交给落盘，加上字段核对和断线续传的验证。 |
| 你写过 feed handler 吗 | 没在生产上写过。结构和难点知道：分帧、大端解码、按频道查序号、缺了先缓存再补，上海还要解 FAST。 |
| 你有券商柜台的对接经验吗 | 没有，实习做的是行情这一侧。柜台的流程了解：下单是异步的，结果走回调；要维护订单状态，断线重连先查询对账再继续。 |
| 券商柜台是干什么的 | 券商的交易核心：管账户、资金、持仓，下单前做风控，再报给交易所；回报回来更新资金和持仓，盘后清算。 |
| 普通柜台和极速柜台有什么区别 | 普通柜台服务全体客户、功能全、毫秒级；极速柜台面向量化机构，放在离交易所最近的机房，功能精简、微秒级。 |
| 为什么不能直接报给交易所 | 只有会员券商有交易单元，委托必须经券商报出去，风控和清算也由券商负责。 |
| 下单函数返回了，单子就成了吗 | 没有。返回只说明请求发出去了；风控、交易所确认、成交都在之后的回报里，可能被拒成废单。 |
| 行情 SDK 和柜台 API 有什么共同点 | 都是对方的线程回调你，回调里不能做慢活，都要处理断线。不同的是行情丢了可以等下一张快照或者补，回报丢了必须查回来。 |
| 交易网关和行情网关是一回事吗 | 不是。行情网关是交易所发行情的出口，交易网关是会员报单的入口。 |
| HFT 和行情软件公司的行情系统有什么不同 | 收行情这一段一样，都直连交易所解码、补缺；之后 HFT 要自己最快下单，拼单线程延迟，行情软件公司要推给大量用户，拼吞吐、扇出和稳定。 |

## 来源

- 万得宏汇行情系统：[万得](https://wind.com.cn/portal/en/WDS/marketdata.html)。
- 极速柜台的厂商和定位：[财联社](https://www.cls.cn/detail/663513)、[财联社](https://www.cls.cn/detail/1082242)。
- 集中交易柜台的结构、行情软件公司和券商交易接口：[人人都是产品经理](https://www.woshipm.com/pd/5499131.html)、[格隆汇](https://m.gelonghui.com/p/467243)。
- 上交所 TDGW 替换 EzOES、深交所 2016 年起流式报盘：[证券之星](https://stock.stockstar.com/IG2022072100011207.shtml)、[深交所 Binary 交易数据接口规范](https://www.szse.cn/marketServices/technicalservice/interface/P020250328367803673293.pdf)。
- 2026 年托管机房改广域网：[第一财经](https://finance.eastmoney.com/a/202608053832389059.html)、[财联社](https://www.cls.cn/detail/2475131)。
- 券商行情分发用 UDP 组播或 TCP：[天翼云](https://www.ctyun.cn/newsboard/1000023853)。
- CTP 行情回调：[CTP 客户端开发指南](https://eastmoneyfutures.com/software/9809db08-c8cb-4cc4-b631-8a16f0c2dfb9/0f757a06-10a5-48c2-817e-362b42202b51/a7a19350-141d-48c0-b586-253cb3ec5b18/CTPcdg_ch_2016-10-27.pdf)。
