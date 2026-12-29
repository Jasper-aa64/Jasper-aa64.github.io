---
title: "AI-Native Code Reading Workflow: Boundaries, Happy Path, Exceptions, and Oral Recall"
date: 2026-12-28T21:15:00+08:00
slug: "ai-native-code-reading-workflow"
description: "Reading an unfamiliar module from line 1 or asking AI to dump every detail at once both fail from cognitive overload. This note records a four-step AI-assisted code reading workflow: carve boundaries, trace one concrete happy path, attach exceptions and trade-offs by question, and verify via oral recall."
summary: "A four-step workflow for reading unfamiliar engineering code with AI: draw boundaries and drop non-core classes, trace one concrete happy path, attach 1–2 exceptions or trade-offs per turn, and verify with closed-book oral recall."
categories: [AI, Workflow]
tags: [ai-native, code-reading, agent-workflow, software-engineering]
toc: true
---

> The essence of reading code: build a clean data-flow skeleton from the happy path first, then hang each exception branch onto that skeleton by cause and effect.

Generating code with AI is fast; actually understanding a 500–1,000-line module well enough to explain it clearly and survive deep follow-up questions is the real bottleneck. Two common approaches stall quickly:

- **Reading top-to-bottom from line 1**: the first hundred lines are usually headers, helper buffers, and utility structs; attention runs out before the main flow even starts.
- **Asking AI to summarize the entire file at once**: flattening 8–10 normal paths, failure modes, and concurrency guards into one long bullet list removes the data-flow spine and reads like a product manual.

Below is the first working version of a four-step workflow, kept lightweight so it can evolve with practice.

## 1. The Four-Step Workflow

### 1.1 Step 1: Carve boundaries and drop what can wait (1 minute)

Do not enter function bodies yet. Answer only three questions:

- **Which classes are the main actors**: cross out test stubs, mock servers, and logging helpers for now.
- **What is the external surface**: reduce what callers see to the 2–3 public entry points (for example, `submit()` and `drain()`).
- **Which way does data flow**: sketch 2–3 lines of arrows showing who hands data to whom and what queues or buffers sit in between.

### 1.2 Step 2: Trace one concrete happy path

Assume the network never drops, queues never fill, and peers never stall. Pick one concrete input (such as a missing sequence gap `[100, 102]`) and trace it end to end:

- **Follow only the main spine**: request enters → enqueued → encoded and sent by the worker → response framed and parsed → handed back upstream.
- **Intentionally skip all defensive branches**: reconnects, timeouts, backpressure queues, and backoff timers are ignored until the skeleton holds steady.

### 1.3 Step 3: Attach exceptions and trade-offs by question

Once the skeleton is clear, bring **1–2 concrete questions per turn** back to the relevant dozen lines:

- **Performance and isolation**: when no fault occurs, does the cold path touch hot-path cache lines or trigger syscalls?
- **Failure semantics and invariants**: what happens on partial frames, EOF, a peer that sends only heartbeats, or a full queue—and can counters leak?
- **Design trade-offs**: why this design over a more obvious alternative, and what cost was accepted?

Once every `if` maps to a specific failure mode, the code reads as a set of causal decisions rather than scattered guards.

### 1.4 Step 4: Closed-book oral recall

Close the source file and notes, then explain the module out loud in order: purpose → happy path → 2–3 deep follow-up questions.

- **Re-read only where you stall**: jump directly back to the exact lines you could not explain instead of re-reading from the top.
- **Causal clarity is the bar**: being able to state what breaks if a specific branch is removed is enough for both maintenance and interviews.

## 2. Pacing Rules When Working With AI

The workflow succeeds or fails on how tightly AI output is paced:

- **One step per turn, no flat dumps**: advance only the current step and wait for confirmation instead of listing every edge case in one wall of text.
- **Concrete examples before line numbers**: pair every walkthrough step with real numbers (sequence IDs, byte sizes, buffer limits) and exact line ranges.
- **Explicitly name what is being skipped**: stating what to ignore in the current step keeps attention on a few dozen lines at a time.

## 3. Quick Example (Step 1 Boundary Cut)

For a 760-line `tcp_retransmit.h`, Step 1 extracts only three items:

- **Skip for now**: the trailing 150 lines (`TcpRetransmitServer`, a local replay stub).
- **Keep two layers**: outer `RetransmitWorker` (the hot core only calls `submit` and `drain`) wrapping inner `TcpRetransmitClient` (TCP I/O and stream framing on the cold thread).
- **Two-line data flow**:

```text
Hot core ── submit() ──▶ [req_q_]  ──▶ Cold thread (TcpRetransmitClient) ──TCP──▶ Server
Hot core ◀── drain()  ── [resp_q_] ◀── Cold thread (TcpRetransmitClient) ◀─TCP── Server
```

Step 1 stops right here. Only after that picture clicks do we trace `[100, 102]` through Step 2.

---

*First working draft; will be refined as we apply it to larger modules and cross-file pipelines.*
