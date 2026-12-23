---
title: "Trading System Notes #13: Type Punning, Function Calls, and Compiler Hints"
date: 2026-10-15
lastmod: 2026-12-23
slug: "type-punning-calls-compiler-hints"
description: "Hardware sees raw bytes, while the C++ abstract machine sees typed objects with lifetimes: casting a byte buffer or a double to another pointer type breaks object lifetime and strict aliasing, and on wire buffers adds misalignment, padding and endianness hazards. Only two approaches are legal—copying into a live target object (memcpy, std::bit_cast, byte shifts) or starting a lifetime in place (C++23 std::start_lifetime_as)—and both compile to a single load. Section 2 covers calling conventions, pass-by-value vs const&, tail calls, inline linkage and inline assembly."
summary: "How far the compiler can optimize depends on what it dares to assume and what it can see: C++ memory holds typed objects rather than raw bytes, so cross-type pointer casts read objects that do not exist; an invisible function body means arguments go by the calling convention, and inlining is the compiler's own cost estimate."
chapter: 1
categories: [Systems]
tags: [cpp, type-punning, strict-aliasing, bit-cast, calling-convention, compiler-optimization, hft, low-latency]
toc: true
math: true
light: true
---

How far the compiler can optimize depends on what it dares to assume and what it can see. The two sections of this post take one each:

- **The compiler assumes pointers of different types never point to the same memory**: read 8 bytes of a receive buffer as a `double`, or change the bits of a `double` as an integer, through a pointer cast, and the compiler optimizes on that assumption and may hand back a stale value (Section 1).
- **When the compiler can't see a function body, it passes arguments by the calling convention and assumes the worst**: by value versus by reference costs a few instructions and can block optimizations. When it can see the body, whether to expand the call is its own estimate; decisions made for it, such as `always_inline` or per-function optimization options, sometimes make the code slower (Section 2).

## 1. Type Punning and Strict Aliasing: Raw Bytes in Hardware, Typed Objects in C++ {#type-punning}

### 1.1 Object Lifetime and Strict Aliasing: Why Cross-Type Pointer Casts Are UB {#punning-need}

> **The essence of type-punning UB: hardware sees raw untyped bytes, whereas the C++ abstract machine sees typed objects with lifetimes, so a cross-type pointer cast reads an object that does not exist**.

<svg viewBox="0 0 760 330" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="CPU byte view vs C++ object model and the one-way byte exception of strict aliasing" style="max-width:100%;height:auto;font-family:ui-sans-serif,system-ui,-apple-system,'Segoe UI',sans-serif">
  <style>
    .bg{fill:#fbfaf7}.card{fill:#fff;stroke:#d6d1c4;stroke-width:1.2}.cell{fill:#eef1f4;stroke:#b9c2cc;stroke-width:1.1}.obj{fill:#e4f0e8;stroke:#4f8a65;stroke-width:1.4}.ok{fill:#e4f0e8;stroke:#4f8a65;stroke-width:1.3}.bad{fill:#f6ddd6;stroke:#c98a76;stroke-width:1.3}.src{fill:#f3f1ea;stroke:#bfb9aa;stroke-width:1.2}.ttl{fill:#1c1b18;font-size:14px;font-weight:700}.ink{fill:#1c1b18;font-size:13px}.muted{fill:#6b6558;font-size:12px}.code{fill:#1c1b18;font-size:12px;font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}.arr{stroke:#6b6558;stroke-width:1.5;fill:none}
    :root:is([data-theme="dark"],[data-theme="black"]) .bg{fill:#17161b}
    :root:is([data-theme="dark"],[data-theme="black"]) .card{fill:#201f26;stroke:#383645}
    :root:is([data-theme="dark"],[data-theme="black"]) .cell{fill:#262932;stroke:#424857}
    :root:is([data-theme="dark"],[data-theme="black"]) .obj{fill:#1f3528;stroke:#5ca376}
    :root:is([data-theme="dark"],[data-theme="black"]) .ok{fill:#1f3528;stroke:#5ca376}
    :root:is([data-theme="dark"],[data-theme="black"]) .bad{fill:#4a2f2c;stroke:#b06d5b}
    :root:is([data-theme="dark"],[data-theme="black"]) .src{fill:#26252e;stroke:#454254}
    :root:is([data-theme="dark"],[data-theme="black"]) .ttl,:root:is([data-theme="dark"],[data-theme="black"]) .ink,:root:is([data-theme="dark"],[data-theme="black"]) .code{fill:#e9e7ef}
    :root:is([data-theme="dark"],[data-theme="black"]) .muted{fill:#a19caf}
    :root:is([data-theme="dark"],[data-theme="black"]) .arr{stroke:#a19caf}
  </style>
  <rect class="bg" x="0" y="0" width="760" height="330" rx="10"/>
  <text class="ttl" x="24" y="28">The Same 8 Bytes: CPU View vs C++ Object Model</text>
  <rect class="card" x="24" y="42" width="344" height="96" rx="8"/>
  <text class="ink" x="38" y="64" font-weight="700">CPU / Hardware View: Untyped Bytes</text>
  <rect class="cell" x="38" y="74" width="36" height="28" rx="4"/><text class="code" x="48" y="92">b0</text>
  <rect class="cell" x="78" y="74" width="36" height="28" rx="4"/><text class="code" x="88" y="92">b1</text>
  <rect class="cell" x="118" y="74" width="36" height="28" rx="4"/><text class="code" x="128" y="92">b2</text>
  <rect class="cell" x="158" y="74" width="36" height="28" rx="4"/><text class="code" x="168" y="92">b3</text>
  <rect class="cell" x="198" y="74" width="36" height="28" rx="4"/><text class="code" x="208" y="92">b4</text>
  <rect class="cell" x="238" y="74" width="36" height="28" rx="4"/><text class="code" x="248" y="92">b5</text>
  <rect class="cell" x="278" y="74" width="36" height="28" rx="4"/><text class="code" x="288" y="92">b6</text>
  <rect class="cell" x="318" y="74" width="36" height="28" rx="4"/><text class="code" x="328" y="92">b7</text>
  <text class="muted" x="38" y="124">No type tags in RAM; any load instruction can read these bytes</text>
  <rect class="card" x="392" y="42" width="344" height="96" rx="8"/>
  <text class="ink" x="406" y="64" font-weight="700">C++ Abstract Machine: Live Object + Type</text>
  <rect class="obj" x="406" y="74" width="316" height="28" rx="4"/>
  <text class="ink" x="424" y="93">Live object: unsigned char[8] (or double)</text>
  <text class="muted" x="406" y="124">At any moment an address holds one live typed object</text>
  <text class="ttl" x="24" y="168">Cross-Type Access Rule: The Byte Exception Is One-Way</text>
  <rect class="src" x="24" y="182" width="170" height="34" rx="6"/><text class="ink" x="34" y="204">Any object T (double)</text>
  <line class="arr" x1="194" y1="199" x2="450" y2="199"/><polygon points="450,195 458,199 450,203" fill="#6b6558"/>
  <text class="code" x="212" y="192">char* / unsigned char* / byte*</text>
  <rect class="ok" x="462" y="182" width="274" height="34" rx="6"/><text class="ink" x="476" y="204">Legal: byte access works in this direction</text>
  <rect class="src" x="24" y="228" width="170" height="34" rx="6"/><text class="ink" x="34" y="250">unsigned char[] buffer</text>
  <line class="arr" x1="194" y1="245" x2="450" y2="245"/><polygon points="450,241 458,245 450,249" fill="#6b6558"/>
  <text class="code" x="232" y="238">reinterpret_cast&lt;Header*&gt;</text>
  <rect class="bad" x="462" y="228" width="274" height="34" rx="6"/><text class="ink" x="476" y="250">UB: no live Header at this address</text>
  <rect class="src" x="24" y="274" width="170" height="34" rx="6"/><text class="ink" x="34" y="296">double object</text>
  <line class="arr" x1="194" y1="291" x2="450" y2="291"/><polygon points="450,287 458,291 450,295" fill="#6b6558"/>
  <text class="code" x="228" y="284">reinterpret_cast&lt;uint64_t*&gt;</text>
  <rect class="bad" x="462" y="274" width="274" height="34" rx="6"/><text class="ink" x="476" y="296">UB: breaks strict aliasing (no overlap)</text>
</svg>

1. **Two common cross-type pointer casts in real code**

   ```cpp
   struct Header { uint32_t seq; uint16_t len; uint16_t type; };   // 8-byte header

   void on_packet(const unsigned char* buf) {
       const Header* h = reinterpret_cast<const Header*>(buf);        // 1. bytes cast to struct
       double px = *reinterpret_cast<const double*>(buf + 8);         // 2. bytes cast to scalar
       handle(h->seq, h->type, px);
   }

   uint64_t hash_bits(double x) {
       return *reinterpret_cast<const uint64_t*>(&x) * 0x9E3779B97F4A7C15ull; // 3. double cast to int
   }
   ```

   - **Casting a receive buffer to a struct or scalar (comments 1 and 2)**: `recvmsg` writes raw bytes into an `unsigned char` array; no `Header` or `double` object ever began its lifetime at that address, so dereferencing the cast pointer reads a nonexistent object.
   - **Casting a `double`'s bits to `uint64_t` (comment 3)**: `&x` holds a live `double` object, so dereferencing it as a `uint64_t*` violates strict aliasing.
   - **The compiler will not necessarily warn you**: with `-Wall`, GCC 16.2 measurably warns only on comment 3 (`dereferencing type-punned pointer will break strict-aliasing rules`) and stays silent on comments 1 and 2 because `buf` arrives across a function boundary.

2. **Exact boundaries of strict aliasing and the one-way byte exception**
   - **Only a few glvalue types may access a live object of type `T`**: `T` itself (with or without `const` / `volatile`), the signed or unsigned counterpart of `T`, and the byte types (`char`, `unsigned char`, `std::byte`).
   - **The byte exception works in one direction only**:
     - **Live object → byte pointer (legal)**: a real `double` or `Header` already lives in memory, and every object has an underlying byte representation, so reading it via `unsigned char*` (serialization, checksums, `memcpy`) is legal; the compiler also stays conservative around byte pointers and assumes they may alias anything.
     - **Byte array → concrete type pointer (UB)**: casting an `unsigned char[]` buffer to `Header*` is not covered by the exception—the compiler makes three aggressive assumptions for concrete type pointers (no overlap across unrelated types, alignment to `alignof(T)`, and a live `T` object at that address), all of which would break if arbitrary byte buffers could be dereferenced directly as structs.
   - **`reinterpret_cast` itself is not UB; dereferencing is**: casting a pointer to another type and back to its original type before use is legal; UB occurs when reading or writing through the mismatched pointer type.
   - **Equivalent patterns break the same rule**:
     - **Reading an inactive union member**: writing `pun.f` and reading `pun.u` is legal in C but UB in C++ (GCC and Clang allow it as an extension, not a standard guarantee).
     - **Wrapping the cast in a helper**: `bit_cast_ref<To>(ptr)` implemented as `*reinterpret_cast<const To*>(ptr)` is still UB regardless of its name.

### 1.2 Why the Compiler Has This Rule: Non-Overlap Enables Register Caching and Vectorization {#alias-rule}

1. **Types alone tell the compiler two pointers do not overlap**
   - **Different pointer types are assumed independent**: after storing through `uint64_t*`, the compiler knows no `double` changed, so a `double` stays in a register without reloading and loop bounds or coefficients can be hoisted so the loop vectorizes.
   - **Same information as `__restrict`**: unlike `__restrict` ([#10](/posts/pointer-memory-access/)), which you annotate by hand, strict aliasing lets the compiler infer non-overlap from types alone.
   - **Writing through byte pointers forces conservative reloads**: because `char` and `unsigned char` (`uint8_t` is `unsigned char`) may legally alias any object, a store through `uint8_t*` inside a hot loop forces the compiler to reload other pointed-to values on every iteration and can disable vectorization.

2. **When you break it, the compiler still optimizes on non-overlap and returns stale registers**

   ```cpp
   double alias(double* d, uint64_t* u) {
       *d = 1.0;
       *u = 0;          // compiler assumes u and d do not point to the same object
       return *d;       // returns 1.0 from register without reloading
   }
   ```

   ```text
   alias(double*, unsigned long long*):
       movsd   .LC0(%rip), %xmm0    # .LC0 = 1.0
       movsd   %xmm0, (%rdi)        # *d = 1.0
       movq    $0, (%rsi)           # *u = 0
       ret                          # still returns 1.0 from %xmm0
   ```

   - **`*d` is not reloaded after `*u = 0`**: calling `alias(&x, reinterpret_cast<uint64_t*>(&x))` clears the bits in memory yet measurably returns `1` at `-O2`.
   - **Working inside one function is luck**: `double x = 100;` followed by `*(uint64_t*)&x |= 0x8000000000000000;` measurably prints `−100` under GCC `-O2` (with an `'x' is used uninitialized` warning) because both pointers visibly stem from `&x`; add a function boundary and it degrades into `alias` above.
   - **Turning the rule off globally is expensive**: `-fno-strict-aliasing` restores reloading (the Linux kernel builds this way), at the cost of losing type-based register caching and vectorization across the entire binary.

### 1.3 Two Legal Paths: Copy into a Live Variable, or Start a Lifetime in Place {#alias-fix}

Because the root fault is reading a nonexistent `T` object, there are exactly two legal ways around it: copy the bytes into a real target variable, or start a `T` lifetime in place without touching the underlying bytes. Neither adds runtime overhead at `-O2`.

1. **Path 1: Copy into a real target variable (`std::memcpy`, `std::bit_cast`, byte shifts)**
   - **Why it is legal**: reading the source uses byte semantics (which may inspect any object), and writing populates a genuine declared target variable (`uint64_t u`), so every access targets a live object.
   - **Prefer `std::bit_cast` (C++20) between two same-size live objects**: it checks equal size and trivial copyability at compile time, works in `constexpr`, and compiles to the same single register move as `std::memcpy`.

   ```cpp
   uint64_t bits_memcpy(double x) { uint64_t u; std::memcpy(&u, &x, sizeof u); return u; }
   uint64_t bits_cast(double x)   { return std::bit_cast<uint64_t>(x); }
   ```

   ```text
   bits_memcpy(double):
       movq    %xmm0, %rax          # move 64 bits from FP register to integer register as is
       ret
   bits_cast(double):
       movq    %xmm0, %rax
       ret
   ```

   - **Reading big-endian integers from a byte buffer: `std::memcpy` and `uint8_t*` byte shifts emit identical machine code**:

   ```cpp
   uint32_t read_be32_memcpy(const uint8_t* p) {
       uint32_t v;
       std::memcpy(&v, p, sizeof v);
       return std::byteswap(v);     // C++23, big-endian to little-endian
   }

   uint32_t read_be32_shift(const uint8_t* p) {
       return (uint32_t(p[0]) << 24) | (uint32_t(p[1]) << 16) |
              (uint32_t(p[2]) << 8)  | uint32_t(p[3]);
   }
   ```

   ```text
   read_be32_memcpy(unsigned char const*):   # measured on Linux GCC 15.2 -std=c++23 -O2
       movl    (%rdi), %eax
       bswap   %eax
       ret
   read_be32_shift(unsigned char const*):    # 64-bit version also folds to movq + bswap %rax
       movl    (%rdi), %eax
       bswap   %eax
       ret
   ```

   - **Zero overhead and zero alignment restriction**: even when `p` sits on an odd address, both versions avoid misaligned-access UB and avoid any library call or byte loop; the 64-bit shift version likewise folds to a single `movq (%rdi), %rax` plus `bswap %rax` on Linux GCC 15.2 `-O2`.

2. **Path 2: Start an object lifetime in place without altering bytes (C++23 `std::start_lifetime_as`)**
   - **Does the receive buffer disappear after starting a lifetime in place**:
     - **Both the physical memory and the byte array remain alive**: the C++ standard gives `unsigned char[]` and `std::byte[]` the special role of *providing storage*. Calling `std::start_lifetime_as<Header>(buf)` does not end `buf`'s lifetime; it simply registers a nested live `Header` object at those bytes without touching a single bit.
     - **Reusing the buffer for the next packet**: when the next `recvmsg` or DMA write overwrites `buf`, the old `Header` ends its lifetime automatically (it is trivially destructible, so no destructor runs), the old pointer becomes invalid, and you call `std::start_lifetime_as` again for the new packet.
   - **Why placement new cannot do this**: `new (p) Header{}` runs value-initialization and zeroes out received bytes, while `new (p) Header` leaves scalar members indeterminate under the standard—both destroy the incoming payload.
   - **`std::start_lifetime_as<T>(p)` changes abstract-machine lifetime without touching a bit**: it runs no constructor and copies no memory; GCC 16.2 measurably compiles it to a single 4-byte `mov`.

   ```cpp
   uint32_t seq_of(unsigned char* p) {
       return std::start_lifetime_as<Header>(p)->seq;   // bytes untouched; Header lifetime starts at p
   }
   ```

   - **Three hard preconditions must all hold**:
     - **Implicit-lifetime type**: `T` must be an implicit-lifetime type—for a struct, this means it is **trivially destructible** (safe to overwrite without running a destructor) and has **at least one eligible trivial constructor** (no constructor logic needed).
     - **Proper alignment**: `p` must already be aligned to `alignof(T)`; passing a misaligned address is still UB.
     - **Matching layout and endianness**: field offsets and byte order in memory must match the host C++ struct definition byte for byte.
   - **Is skipping the copy actually faster**:
     - **No difference for small objects**: for an 8-byte header or a few-dozen-byte tick frame, `memcpy` and byte shifts produce zero memory copies at `-O2`—identical machine code to `start_lifetime_as`.
     - **Faster for sparse reads on large structs**: for multi-hundred-byte snapshots or shared-memory slots where you only read one or two fields, a whole-struct `memcpy` onto the stack may not be elided and pollutes L1 cache lines, whereas an in-place pointer loads only the cache line you actually touch (check `__cpp_lib_start_lifetime_as`, supported in GCC 16.2 libstdc++).

### 1.4 Back to Wire Buffers: Casting Packet Bytes to a Struct Breaks Four Separate Things {#wire-struct}

Even if you pass `-fno-strict-aliasing`, casting a `recvmsg` byte buffer directly to a wire struct still runs into three additional hazards.

1. **Object lifetime and strict aliasing (layer 1)**
   - The receive buffer holds an `unsigned char` / `uint8_t` array with no live protocol struct object, breaking the rule in 1.1.

2. **Misaligned access (layer 2, independent UB)**
   - **Same root gap: hardware tolerance is not language permission**: C++ gives every type `T` an alignment requirement `alignof(T)` (e.g. 8 for `uint64_t`), and any dereferenced `T*` must hold an actual address satisfying `address % alignof(T) == 0`; dereferencing a pointer that fails this condition is immediately UB.
   - **Two concrete address examples**:
     - **Casting `double` to `uint64_t*` does not hit this layer**: on 64-bit platforms both have `alignof == 8`, so a live `double x` always sits on an 8-byte boundary (e.g. `0x1008`, `0x1008 % 8 == 0`), hitting only layer 1 (object lifetime and strict aliasing).
     - **Casting `uint8_t*` to a struct or `uint64_t*` inevitably hits it**: `alignof(uint8_t) == 1` only guarantees a 1-byte boundary (any odd or even address). Even if the packet buffer `buf` happens to start at `0x1000`, an SZSE Binary 300192 order frame is 63 bytes (odd), placing the 8-byte sequence number at `buf + 10` (`0x100a`, `% 8 == 2`), price at `buf + 33` (`0x1021`, `% 8 == 1`), and the second frame in the same UDP datagram at `buf + 63` (`0x103f`, odd)—casting and dereferencing as a 4- or 8-byte-aligned type immediately triggers misaligned-access UB.
   - **How this breaks even on x86-64** (scalar `mov` tolerates misalignment in hardware, but the compiler still optimizes under the alignment contract):
     - **Vectorization crashes**: trusting that `uint64_t*` or `double*` is aligned, the compiler can emit 16-byte-aligned SIMD instructions (`movaps` / `movdqa`), which immediately fault on a misaligned address;
     - **Low-bit assumption miscompiles**: knowing the bottom 3 bits of an 8-byte-aligned pointer are zero, the optimizer can fold alignment checks to constants or simplify address math erroneously;
     - **Cross-architecture and sanitizer failures**: strict-alignment CPUs raise `SIGBUS`, and UBSan aborts in testing. Even `std::start_lifetime_as` requires alignment and cannot bypass this layer.
   - **Why `memcpy` and `uint8_t*` byte shifts are immune**: `alignof(uint8_t) == 1` holds for every odd address, and `memcpy` operates on byte semantics, so the compiler never makes high-alignment assumptions and only emits unaligned-safe loads.

3. **Struct padding and `packed` pitfalls (layer 3)**
   - Normal C++ structs insert padding between members for natural alignment, breaking wire offsets.
   - `#pragma pack(1)` or `__attribute__((packed))` removes padding but is a non-standard extension; taking the address of a packed member or binding it to `const uint64_t&` (such as passing it to `std::min` or a byte-swap wrapper) strips the packed qualifier and brings back misaligned-reference UB (flagged by GCC's `-Waddress-of-packed-member`).

4. **Big-endian byte order and wire-to-domain conversion (layer 4)**
   - Exchange protocols such as SZSE Binary and Nasdaq ITCH encode integers big-endian while x86-64 is little-endian, so every integer still needs `bswap`.
   - Wire frames also contain fixed-width ASCII security codes (e.g. `"000001  "`), fixed-point scaling factors and character enum flags that must be validated and converted anyway; reading each field by offset with `memcpy` or `uint8_t*` byte shifts emits the same instruction count with zero UB and zero compiler extensions.

5. **Choosing the right tool**

| Scenario | Legal Approach | Why |
|---|---|---|
| Reinterpreting bits between two same-size live objects (`double` ↔ `uint64_t`) | `std::bit_cast` (C++20) | Compile-time size and trivial-copyability checks, `constexpr`-friendly, single register move |
| Decoding wire packets or file streams (unaligned, big-endian, field scaling) | `std::memcpy` or `uint8_t*` byte shifts | No strict-aliasing UB, no alignment requirement, folds to `mov` + `bswap` at `-O2` |
| Large aligned native-endian struct already populated via DMA or shared memory | `std::start_lifetime_as` (C++23) | Zero-copy in-place lifetime start when alignment and implicit-lifetime preconditions hold |
| Storing mutually exclusive message types in one slot | `std::variant` (Section 1.6) | Tracks the active type tag and dispatches without virtual calls |

### 1.5 IEEE 754: Changing the Sign Doesn't Need Punning {#ieee754}

> **Essence: A double's sign has the top bit to itself, so negating or taking an absolute value is a single bit operation**.

- **Just write the math**: the compiler turns `-x` and `std::fabs(x)` into that bit operation itself.
- **Punning by hand is longer**: two instructions more than writing the math.

- **The 64 bits form three fields**: the top bit is the sign, the next 11 bits are the exponent, and the remaining 52 bits are the mantissa. The value is:

$$x = (-1)^{s} \times 1.f \times 2^{\,e - 1023}$$

- **There's an implicit 1 in front of the mantissa that isn't stored**: only the part of $1.f$ after the point is stored.
- **The exponent is stored with 1023 added (the bias)**: so no negative numbers need to be stored.
- **Example: 100 is stored as 0x4059000000000000**: $100 = 1.5625 \times 2^{6}$, so the sign stores 0; the exponent stores $6 + 1023 = 1029$, i.e. 0x405; 1.5625 is 1.1001 in binary, so the mantissa stores the 1001 after the point, followed by zeros.

<svg viewBox="0 0 760 196" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="The 64 bits of the double 100.0: 1 sign bit, 11 exponent bits, 52 mantissa bits" style="max-width:100%;height:auto;font-family:ui-sans-serif,system-ui,-apple-system,'Segoe UI',sans-serif">
  <style>
    .fbg   { fill: #fbfaf7; }
    .fs    { fill: #f6ddd6; stroke: #c98a76; stroke-width: 1.4; }
    .fe    { fill: #dcecc6; stroke: #6f8f3f; stroke-width: 1.4; }
    .fm    { fill: #eef1f4; stroke: #b9c2cc; stroke-width: 1.4; }
    .ink   { fill: #1c1b18; font-size: 13px; }
    .muted { fill: #6b6558; font-size: 12px; }
    .bits  { fill: #1c1b18; font-size: 15px; font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; }
    .ttl   { fill: #1c1b18; font-size: 14px; font-weight: 700; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fbg { fill: #17161b; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fs { fill: #4a2f2c; stroke: #8f5a4c; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fe { fill: #33421f; stroke: #8fb257; }
      :root:is([data-theme="dark"], [data-theme="black"]) .fm { fill: #23262c; stroke: #3f4650; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ink { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .bits { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .ttl { fill: #e9e7ef; }
      :root:is([data-theme="dark"], [data-theme="black"]) .muted { fill: #a19caf; }
  </style>
  <rect class="fbg" x="0" y="0" width="760" height="196" rx="10"/>
  <text class="ttl" x="24" y="30">100.0 as a double: 64 bits (IEEE 754)</text>
  <text class="muted" x="40" y="58">bit 63</text>
  <text class="muted" x="126" y="58">bits 62–52</text>
  <text class="muted" x="362" y="58">bits 51–0</text>
  <rect class="fs" x="40" y="66" width="80" height="58" rx="6"/>
  <rect class="fe" x="120" y="66" width="236" height="58" rx="6"/>
  <rect class="fm" x="356" y="66" width="364" height="58" rx="6"/>
  <text class="ink" x="52" y="86">sign</text>
  <text class="bits" x="74" y="112">0</text>
  <text class="ink" x="132" y="86">exponent (11 bits)</text>
  <text class="bits" x="132" y="112">100 0000 0101</text>
  <text class="ink" x="368" y="86">mantissa (52 bits)</text>
  <text class="bits" x="368" y="112">1001 0000 0000 … 0000</text>
  <text class="muted" x="40" y="150">0 → positive</text>
  <text class="muted" x="40" y="170">1 → negative</text>
  <text class="muted" x="132" y="150">0x405 = 1029</text>
  <text class="muted" x="132" y="170">1029 − 1023 = 6</text>
  <text class="muted" x="368" y="150">add the implicit 1: 1.1001₂ = 1.5625</text>
  <text class="muted" x="368" y="170">1.5625 × 2⁶ = 100</text>
</svg>

- **Changing only the top bit negates the value**: set bit 63, leave the rest alone, and you get −100, i.e. 0xC059000000000000. A float has the same structure with 1 + 8 + 23 bits and a bias of 127: 2.0f is 0x40000000 and −2.0f is 0xC0000000.
- **To change the sign or take an absolute value, write the math**:

```cpp
double neg(double x)    { return -x; }
double absd(double x)   { return std::fabs(x); }
double negabs(double x) { return -std::fabs(x); }    // set bit 63
```

```text
neg(double):
    xorpd   .LC1(%rip), %xmm0    # XOR with 0x8000000000000000: flip the sign bit
    ret
absd(double):
    andpd   .LC2(%rip), %xmm0    # AND with 0x7FFFFFFFFFFFFFFF: clear the sign bit
    ret
negabs(double):
    orpd    .LC1(%rip), %xmm0    # OR with 0x8000000000000000: set the sign bit
    ret
```

- **`-std::fabs(x)` is a single `orpd`**: the value stays in a floating-point register throughout.
- **Changing the bit by hand with `bit_cast` takes three**: `std::bit_cast<double>(std::bit_cast<uint64_t>(x) | 0x8000000000000000)` measurably compiles to `movq` into an integer register, `btsq` to set the bit, and `movq` back. Keep the techniques of 1.3 for data that really is bytes, or when the bits themselves are what you want.

### 1.6 `std::variant`: A Union Doesn't Remember What It Holds, a Variant Does {#variant}

> **Essence: A union doesn't remember which type it holds, and `std::variant` stores an extra index to remember it**.

- **Reading the wrong union member is punning**: reading a member other than the last one written is undefined behaviour, just like 1.1.
- **What variant costs**: a few extra bytes and one dispatch on the index per access.

- **The typical use is market data messages**: a message might be a new order, a cancel or a trade, each with different fields, kept in the same memory to save space.

```cpp
union U3 { int i; float f; std::array<char, 16> a; };    // 16 bytes
using V3 = std::variant<int, float, std::array<char, 16>>; // 20 bytes
```

- **The variant costs a few bytes**: the measured `sizeof` values are 16 and 20; the index takes 1 byte, padded to 4-byte alignment.
- **Asking for the wrong type throws**: `std::get<int>(v)` throws `std::bad_variant_access` when `v` doesn't hold an `int`.
- **Dispatching on the current type is `std::visit`**:

```cpp
std::variant<int, float> v{42};
std::visit([](auto&& x) { std::cout << x << '\n'; }, v);
```

- **`std::visit` makes no virtual call**: it compiles to reading the index, comparing, and jumping to the matching branch, like a hand-written `switch`. For `std::variant<int, float, double>` the visit measures one `movzbl` to read the index plus two `cmp`s.

## 2. Function Calls and Inlining: Passing Arguments When the Body Is Invisible, and Who Decides to Expand It When It Isn't {#calls}

### 2.1 The Calling Convention: Arguments Go in Registers First {#calling-convention}

> **Essence: When a call can't be inlined, arguments go into fixed registers by the calling convention, and when the function is inlined this step disappears**.

- **Integer and pointer arguments**: on Linux x86-64 the first 6 go in `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`.
- **Floating-point arguments**: the first 8 go in `xmm0` through `xmm7`.
- **Only the rest go on the stack**: from the 7th integer argument and the 9th floating-point argument on.

- **When a function is inlined, it doesn't matter how arguments are passed**: the compiler expands the body right at the call site.
- **Some calls can't be inlined**: the function is defined in another file or a library, it's called through a function pointer or a virtual function, it's recursive, or it's too big for the compiler to want to expand.
- **Then the arguments are laid out by the calling convention**: Linux x86-64 uses the System V convention, where the first 6 integer or pointer arguments go into `rdi`, `rsi`, `rdx`, `rcx`, `r8` and `r9`, the first 8 floating-point arguments into `xmm0`–`xmm7`, and only the rest go on the stack.
- **The return value goes in `rax` or `xmm0`**: a large return value uses the hidden address covered in [#11](/posts/rvo-pure-functions/).

### 2.2 Small by Value, Large by `const&` {#pass-by}

> **Essence: When a call can't be inlined, pass by value whatever fits in registers, and pass `const&` only for things that are expensive to copy and don't fit**.

- **Passing by reference passes an address**: the callee needs an extra memory read.
- **The caller has to store the value on the stack first**: otherwise there is no address to pass.

1. **Passing an `int` by reference adds a memory operation on each side of the call**

   The functions below are marked `noinline` to stand in for calls that can't be inlined:

   ```cpp
   [[gnu::noinline]] int use_val(int x)        { return x * 3; }
   [[gnu::noinline]] int use_ref(const int& x) { return x * 3; }
   int call_val(int a) { return use_val(a + 1); }
   int call_ref(int a) { return use_ref(a + 1); }
   ```

   ```text
   use_val(int):
       leal    (%rdi,%rdi,2), %eax  # x is right there in %edi
       ret
   use_ref(int const&):
       movl    (%rdi), %eax         # first load x through the address
       leal    (%rax,%rax,2), %eax
       ret
   call_val(int):
       addl    $1, %edi
       jmp     use_val(int)         # the argument is already in place, just jump
   call_ref(int):
       subq    $16, %rsp            # make room on the stack
       addl    $1, %edi
       movl    %edi, 12(%rsp)       # store a + 1 on the stack so it has an address
       leaq    12(%rsp), %rdi
       call    use_ref(int const&)
       addq    $16, %rsp
       ret
   ```

   - **By value, the value sits in a register**: `use_val` computes straight from `%edi`, and once `call_val` has computed `a + 1`, the argument is already in place, so a single `jmp` gets there.
   - **By `const int&`, what goes in is an address**: `use_ref` first has to load from memory, and `call_ref` first has to make room on the stack and store `a + 1` there to have an address to pass.

2. **Structs: up to 16 bytes are split across registers; anything bigger is copied onto the stack**

   ```cpp
   struct Small { double px; int64_t qty; };              // 16 bytes
   struct Big   { double px; int64_t qty; int64_t id; };  // 24 bytes
   ```

   - **`f_small(Small)` receives its two fields in `xmm0` and `rdi`**: a trivially copyable struct of up to 16 bytes passed by value is split across two registers.
   - **`f_big(Big)` reads its fields from the stack**: measured, the caller first builds a 24-byte copy there.
   - **So pass small things by value and expensive-to-copy things by `const&`**: scalars, iterators, `std::string_view` and `std::span` go by value; `std::vector` and large structs, which are expensive to copy and don't fit in registers, go by `const&`.

### 2.3 `const&` Also Blocks Optimization: The Compiler Must Assume It Changes {#const-ref-alias}

> **Essence: For a value passed by reference, the compiler has to assume other stores may change it, so it doesn't dare keep it in a register**.

- **`const` only says this reference can't be used to write**: it doesn't promise that other pointers or other threads won't change that memory.
- **Passing by value avoids this**: the function gets its own copy, which can stay in a register throughout.

- **The referenced value may be changed by other stores**: in the scaling function below, when `f` is passed by reference it might point at an element of `v`, so any write to `v[i]` might change `f`, and it has to be reloaded every iteration.

```cpp
void scale_ref(double* v, int n, const double& f) { for (int i = 0; i < n; ++i) v[i] *= f; }
void scale_val(double* v, int n, double f)        { for (int i = 0; i < n; ++i) v[i] *= f; }
```

```text
scale_ref(double*, int, double const&):    # loop body
.L9:
    movsd   (%rdi), %xmm0
    mulsd   (%rdx), %xmm0        # reload f from memory every iteration
    addq    $8, %rdi
    movsd   %xmm0, -8(%rdi)
    cmpq    %rax, %rdi
    jne     .L9
scale_val(double*, int, double):           # loop body
.L13:
    movsd   (%rdi), %xmm0
    addq    $8, %rdi
    mulsd   %xmm1, %xmm0         # f stays in register %xmm1
    movsd   %xmm0, -8(%rdi)
    cmpq    %rax, %rdi
    jne     .L13
```

- **The extra load usually hits L1 and isn't expensive by itself**: but it shows the compiler won't treat `f` as unchanging.
- **At `-O3`, to vectorize, the loop first gets versioned**: GCC's report says the loop was "versioned for vectorization because of possible aliasing": it inserts a check of whether `f` and `v` overlap and takes the slow copy if they do. `scale_val` has no such step.
- **This is the problem from 1.2, except the types don't help**: strict aliasing lets the compiler rule out overlap by type, but `f` and `v` are both `double`, so only passing by value (or `__restrict`) lets it be sure they don't overlap.
- **Large objects still go by `const&`; in a hot loop, copy the value you reuse first**: passing a struct of a few hundred bytes by value costs far more than a few extra loads. Write `const double k = f;` before the loop and use `k` inside: nothing can change a local, and GCC measurably reads `f` once before the loop and keeps it in a register throughout.

### 2.4 Recursion: The Compiler Turns Tail Calls into Loops Itself {#tail-call}

> **Essence: Recursion can't be inlined, but the compiler turns a tail call (calling itself as the last step) into a jump by itself**.

- **Rewriting it as a loop by hand mostly repeats work**: the compiler has already done it.

- **Recursion can't be inlined**: the function calls itself, and expanding one level leaves another. Every call leaves a return address on the stack and saves registers, and recursion that goes too deep runs out of stack.
- **The compiler removes the overhead of tail calls itself**: when calling itself is the last thing a function does (a tail call), nothing is left to do after it returns, so GCC turns the call into a jump. In a preorder traversal, the call for the right subtree is a tail call:

```cpp
void preorder(Node* root) {
    if (root) {
        visit(root);
        preorder(root->left);
        preorder(root->right);   // the last step: a tail call
    }
}
```

```text
.L30:                            # innermost level emitted by GCC -O2 (excerpt)
    movq    %r14, %rdi
    call    visit(Node*)
    movq    8(%r14), %rdi        # root->left
    call    preorder(Node*)      # left subtree: a real recursive call
    movq    16(%r14), %r14       # root = root->right
    testq   %r14, %r14
    jne     .L30                 # right subtree: jump back to the top, no call
```

- **GCC also unrolled the recursion several levels deep**: so rewriting tail recursion as a loop by hand mostly repeats the compiler's work.
- **To remove recursion entirely, use an explicit stack backed by a fixed-size array**: not `std::stack`, which sits on `std::deque` and allocates.
- **For walking a tree, the call overhead often isn't the main cost**: every step waits for the next node to come back from memory, the pointer chasing covered in [#10](/posts/pointer-memory-access/), and when a node isn't in cache, a step costs a full memory latency.

### 2.5 `inline`: The Keyword Is About Linking, Not Inlining {#inline}

> **Essence: The only part of the `inline` keyword that always takes effect is the linking rule, and whether a call is expanded is the compiler's own cost estimate**.

- **The linking rule**: the same definition may appear in several `.cpp` files.
- **To make the compiler obey you**: you need attributes such as `always_inline`.

The sections so far were about calls that can't be inlined; when a call is inlined (expanded), how arguments are laid out doesn't matter. `inline` has two meanings sharing one word: one is a language rule that always applies; the other is a hint the compiler is free to ignore.

1. **The first meaning: the same definition may appear once in each of several `.cpp` files**
   - **A function defined in a header and included by two `.cpp` files gives the linker two definitions of the same name**: the linker reports `multiple definition`, because it doesn't know which one to keep.
   - **Marking it `inline` tells the linker these are all the same definition and one copy is enough**: with the same header, GCC 16 measurably fails to link without `inline` and links with it.
   - **Member functions with their body written inside the class, and function templates, are implicitly `inline`**: which is why header-only libraries link.
   - **C++17's `inline` variables extend the rule to global variables**: write `inline int counter = 0;` in a header and every `.cpp` uses the same object; measured, two `.cpp` files get the same address. Before that, you wrote an `extern` declaration in the header and picked one `.cpp` for the definition.

2. **The second meaning: a suggestion to replace the call with the body, which the compiler decides on by its own estimate**
   - **Expansion saves more than the call itself**: arguments don't have to be laid out by the convention from 2.1, and there's no `call` or `ret`. More valuable, after expansion the body and the call site are optimized together: constants propagate in, branches get removed, loops get vectorized.
   - **From `-O2` up, the compiler decides by its own cost estimate**: small functions not marked `inline` get expanded anyway, and large ones marked `inline` don't. A function whose body it can't see is never expanded, for example one defined in another `.cpp` without LTO.
   - **So the same function can "need `inline`, yet not be expanded"**: the two meanings are independent.

3. **To make the compiler do what you say: `always_inline`, `flatten`, and the opposite, `noinline`**
   - **`__attribute__((always_inline))`**: the function must be expanded at every call site. Use it on small functions that profiling shows the compiler misjudged.
   - **`__attribute__((flatten))`**: expand the functions this one calls, and theirs, as far as possible. Use it on a small, hot call chain.
   - **`noinline` plus `cold`**: move rarely taken error handling out of a hot function ([#7](/posts/branch-prediction-branch-optimization/)); what it saves is instruction cache.
   - **All of these are GCC and Clang extensions, not standard C++**.

4. **Per-function optimization options block inlining: `#pragma GCC optimize`**

   ```cpp
   #define HPC_FAST_BEGIN _Pragma("GCC push_options") \
   _Pragma("GCC optimize (\"O3,unroll-loops,associative-math,no-signed-zeros\")")
   #define HPC_FAST_END _Pragma("GCC pop_options")
   ```

   - **Projects often have a pair of macros like this, compiling the functions between them with `-O3`, loop unrolling, and associativity for floating-point addition**: the effect is real; a float sum loop inside measurably compiles to `addps` vector additions, while the same loop outside is `addss`, one addition at a time. Allowing floating-point reassociation changes results; see [#12, section 3.2](/posts/strength-reduction-arithmetic/).
   - **The cost is inlining: GCC won't inline functions with different optimization options into each other**: a function inside the region calling a small function outside it, or the other way round, measurably turns even a one-line `static inline` function into a real `call`.
   - **The hot path is full of such small functions, so wrapping it in the macro can make it slower**: reading a field or computing an index each costs a call, and the constant propagation and branch removal that expansion would have enabled are gone.
   - **GCC's documentation is blunt about the `optimize` attribute: it's meant for debugging and isn't suitable for production code**: for more aggressive options, set compiler flags for the whole file or build target.

5. **Expanding too much makes hot code slower: instructions take up cache too**
   - **L1i is only about 32 KiB and holds instructions by cache line**: error handling expanded into a hot function sits between the hot instructions even if it never runs, pushing frequently run code out of L1i.
   - **So verify forced expansion with perf**: look at total time, then at whether L1i misses (`L1-icache-load-misses`) went up.

### 2.6 Inline Assembly: Only for the Few Instructions C++ Can't Express {#inline-asm}

> **Essence: Inline assembly is only for instructions neither C++ nor intrinsics can express**.

- **The compiler can't see into an asm block**: optimization stops at its boundary.
- **A missing constraint silently gives wrong results**: the compiler assumes those registers didn't change and reports nothing.

1. **Don't write it if you can avoid it**
   - **The compiler can't see into an asm block**: constant propagation and register allocation stop at its boundary.
   - **Most needs already have a ready-made form**: SIMD has intrinsics ([#15](/posts/simd-vectorization-intrinsics/)), reading the TSC has `__rdtsc()`, and prefetching has `__builtin_prefetch`.

2. **The GNU syntax has four parts separated by colons: instructions, outputs, inputs, and what gets clobbered**

   ```cpp
   static inline uint64_t rdtsc() {
       uint32_t lo, hi;
       asm volatile("rdtsc" : "=a"(lo), "=d"(hi));   // outputs: eax → lo, edx → hi
       return (uint64_t)hi << 32 | lo;
   }
   ```

   - **Constraints tell the compiler which register holds a value**: `"=a"` is `eax`, `"=d"` is `edx`, and `=` means write-only. This function reads the same counter as `__rdtsc()` ([#20](/posts/tsc-latency-measurement/)).
   - **Leave out the fourth part and the compiler assumes those registers are unchanged**: the result is wrong, with no error.
   - **Writing `"memory"` in the fourth part says the block reads or writes memory**: the compiler can't move loads and stores across it. With no instructions at all, `asm volatile("" ::: "memory")` is the usual compiler barrier.
   - **`volatile` keeps the compiler from removing or merging the block**: reading the TSC gives a different result every time and can't be treated as a computation without side effects.

3. **When mixing AVX and legacy SSE instructions, put a `vzeroupper` before switching**
   - **Without it, the CPU has to save and restore the upper halves of the vector registers**: tens of cycles each time.
   - How to spot it in perf and fix it: see the card {{% bottleneck-ref "missing-vzeroupper" %}}.
