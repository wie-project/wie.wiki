# CPU backends and guest memory (`wie-cpu`)

**Where this fits.** `wie-pe` produced a guest address space. This crate executes
code in it. [VM backend](vm) is the default implementation and has its own page,
because the VM needs one. This page covers what every backend shares and what the
two fallbacks are: the Cranelift JIT and the iced interpreter.

```
PE loading -> VM backend (default) / CPU and memory (JIT, iced) -> Runtime -> WinAPI handling
```

Three engines implement one trait, `CpuEngine`. All three execute against the same
`GuestMemory`, which is the only memory model in the project: one place decides
what exists, what it is called, and which rights it has.

## Which backend runs

| `WIE_CPU` | Backend | Role |
| --- | --- | --- |
| unset, on macOS aarch64 | `VmCpu` | **Default.** Translated code inside a Hypervisor.framework VM |
| unset, anywhere else | `JitCpu` | Default where the VM cannot exist |
| `jit` | `JitCpu` | Cranelift block JIT plus iced fallback. Also the automatic fallback when the VM fails to open |
| `iced` | `IcedCpu` | Pure iced-x86 interpreter. The oracle |
| `vm` | `VmCpu` | Explicit. Fails if the VM cannot open, so a bisect never silently changes backend |

`DEFAULT_BACKEND` and `active_backend_name` live in `wie-cpu/src/lib.rs`; `open_cpu`
builds the matching `CpuBackend`. The environment variable is the only selector,
and an explicit `WIE_CPU=vm` that cannot open is an error rather than a quiet
downgrade.

Why keep three? Because they answer different questions. The VM answers "how fast
can a guest run". iced answers "what is the correct result", one instruction at a
time, with no compilation in the way. The JIT answers "what does this guest do
without a hypervisor", which matters on Intel Macs, on CI hosts inside a VM, and
when a VM-only defect needs a second opinion. Every JIT and VM fast path has an
iced counterpart to bisect against, and the VM's differential harness uses iced as
its oracle.

## One trait, three engines

```mermaid
flowchart TD
    subgraph T["CpuEngine"]
        M["mem_map / mem_read / mem_write / host_span"]
        R["run_until_stop(rip, budget, fake-VA window)"]
        W["return_from_win64_api(rax)"]
        S["snapshot / restore_thread_context"]
    end
    V["VmCpu<br/>a64 translator + Hypervisor.framework"] --> T
    J["JitCpu<br/>Cranelift block JIT"] --> T
    I["IcedCpu<br/>iced-x86 step interpreter"] --> T
    J -->|"fallback"| I
    V -->|"fallback"| I
    J --> JS["Arc&lt;JitShared&gt;<br/>compile cache, worker pool"]
    T --> G["GuestMemory<br/>mmap arenas + RegionTable + PageMap + VAD"]
```

- **`VmCpu`** runs guest addresses as machine addresses. See [VM backend](vm).
- **`JitCpu`** compiles hot, pure basic blocks (GPR, memory, ALU, SSE, REP-string)
  to ARM64 and runs them natively. Anything else, meaning cold code, unusual
  instructions and API stops, falls back to iced stepping.
- **`IcedCpu`** decodes and executes one instruction at a time and shares
  `GuestMemory` behind `Arc<RwLock<…>>` across threads.

## Guest memory

| Component | Role |
| --- | --- |
| `MmapArena` / `ArenaSet` | One contiguous `mmap` region per arena, in a sorted set with binary search by guest VA. Every arena carries a serial number, because `mmap` reuses addresses |
| `RegionTable` | Named guest regions (image, heap, stack, fake-API window, …) with permissions |
| `PageMap` | Sparse run-length page states plus a packed hot-run cache: the software permission oracle. Its `runs` map sits behind an `RwLock`, because one thread's `VirtualFree` can race another thread's walk |
| `VadTable` | `VirtualAlloc` bookkeeping, searching for free regions upward from 4 GiB |
| `generation` | Bumped on every structural mutation, which invalidates TLB entries, pins and stale compiled code |

Two protection encodings exist on purpose. `RwxPerms` carries rwx bits and
`PageProtect` carries Windows `PAGE_*` values. They collide numerically
(`PAGE_READWRITE == 4 == EXEC`), so the type split turns silent misuse into a
compile error.

### Why `mprotect` is never the oracle

Guests use 4 KiB pages. Darwin host pages are 16 KiB, and a mapped guest page
sits inside a wider host page. Making one guest page read-only would make its
three neighbours read-only too, which is a whole different program. So software
checks in `PageMap` are the correctness plane, and `mprotect` is an optional
supplement (`WIE_MPROTECT`) applied only where the ranges align to the host's
granularity.

The VM does not have this problem: its stage-1 tables are 4 KiB and the hardware
enforces them. That is one more reason the VM page exists separately.

## Soft translation and the TLB (JIT only)

On the JIT, host address computation happens in exactly one place,
`MemPin::translate`, with `GuestVa` and `HostAddr` as distinct types so nothing
can pass one for the other. A compiled block reaches memory through a short
ladder, cheapest first:

```mermaid
flowchart LR
    A["guest load / store"] --> B{"stack pin hit?"}
    B -->|yes| H["inline host pointer"]
    B -->|no| C{"refill slot hit?<br/>256 direct-mapped"}
    C -->|yes| H
    C -->|no| D{"largest data pin hit?<br/>8 region slots"}
    D -->|yes| H
    D -->|no| E["wie_jit_load / wie_jit_store<br/>PageMap::check_access + arena lookup"]
    E --> H
```

- **Stack pin first.** The stack is the hottest region in every guest, so its
  probe is the first thing the block emits.
- **Refill slots.** A direct-mapped table of 256 slots, each 32 bytes, indexed by
  a folded page key and validated against `mem_gen` XOR the page key. One slot is
  half a cache line, so the probe's three loads never span two lines.
- **Region pins.** Eight slots ranked by size; `translate()` enforces containment
  before any pointer arithmetic.
- **The helper.** `wie_jit_load` / `wie_jit_store` consult `PageMap::check_access`,
  which is all-or-nothing over the access span, and report the refusal
  `GuestMemory` returns.

One `mem_gen` bump on any map, protect or free invalidates the whole ladder at
once. Nothing removes entries: a stale entry fails its generation compare and
falls through.

## The Cranelift JIT

### Compile pipeline

```mermaid
flowchart TD
    A["step_one() at RIP"] --> B{"should_host_stop?"}
    B -->|yes| Z["return to runtime<br/>(fake API dispatch)"]
    B -->|no| C{"cache lookup"}
    C -->|Ready| D["run_compiled"]
    C -->|Hot| E{"cross hotness threshold?"}
    E -->|yes| F["decode_pure_gpr_block<br/>(at most 96 insns)"]
    F -->|NotPure| G["iced step"]
    F -->|Pure| H["compile_block (Cranelift)"]
    H --> I["finalize to CompiledBlock"]
    I --> D
    C -->|Never| G
    E -->|no| G
    D --> J["persist TLB, pins, chain table"]
    J --> K["drain_pending_code_writes<br/>(self-modifying code invalidation)"]
```

Design points that carry weight:

- **Hotness threshold.** A block must be visited a few times before it earns
  compilation; a pure self-loop needs 8 visits (`pure_loop_hotness`), and UCRT
  fast-API call sites are known to run again and compile eagerly. Cold one-shot
  code never pays the compile tax.
- **Chaining.** Compiled blocks `call` their known successors directly, and fall
  back to `wie_jit_chain_lookup` for the ones they do not know yet. Depth is
  capped (`MAX_CHAIN_DEPTH = 32`) to protect the host stack.
- **The super path.** Stack-heavy self-loops can get a block-wide guard: one
  prologue check, then bare host pointer arithmetic for the loop body, with no
  probe per access. `WIE_JIT_SUPER=0` turns it off. It is the biggest single
  speedup for pure compute, and it is also why `WIE_JIT_SUPER=all` (an earlier,
  wider mode) used to die with a SIGSEGV on `7za h`: the guard was the thing
  keeping it honest.
- **Trampolines.** One- to three-instruction micro-stubs (`ret`,
  `xor eax,eax; ret`, `GetLastError` reading the TEB slot) skip Cranelift
  entirely.
- **Self-modifying code.** Guest stores to code pages are recorded; after each
  block run, any `Ready` block overlapping a written page is dropped by
  `drain_pending_code_writes`.
- **SIMD.** SSE2 lowers to NEON through Cranelift's ISLE rules by default
  (`WIE_JIT_SIMD=1`); `WIE_JIT_SIMD=0` calls scalar `wie_sse_*` helpers. The
  tests dual-execute every SSE2 operation on the JIT and on iced and assert
  identical state.
- **Background compiles.** A pool of `cores / 2` workers, clamped to 1..4
  (`JitConfig::jit_workers`), overlaps Cranelift with guest execution. Cranelift
  contexts are pooled, so steady state allocates nothing. Half the cores is the
  point: the other half runs 1:1 guest threads.
- **Direct register hand-off: not built.** Chained blocks still cross the
  `JitCtx` spill and reload boundary. The x19..x28 residency design in
  [ADR 0002](0002-direct-register-abi) has no lowering call sites, and its inert
  `WIE_JIT_DIRECT_REGS` gate was removed in 2026-09.

### What the JIT removed

The shadow return stack is gone (2026-11). It pushed on every guest `call` and ran
a three-block diamond on every `ret`, and nothing consumed the result:
`shadow_pop_check` returned `ret_va` unchanged and `chain_tail` looked successors
up in the chain table, never in the shadow. Pure per-call and per-ret work, so it
went, and `return_from_win64_api` lost its stack-clearing half with it.

## The iced interpreter

`IcedCpu` decodes one instruction with `iced-x86` and executes it against the same
`GuestMemory` the other two backends use. There is no code cache, no TLB and no
compilation decision: every guest instruction costs a decode and a dispatch, and
nothing is reused between them.

That is the point of it. Its value is correctness, not speed:

- **It is the oracle.** The VM's differential harness compares translated code
  against iced from random states, and the JIT's SSE2 tests dual-execute every
  operation on both engines and assert identical state.
- **It is the fallback.** Both `JitCpu` and `VmCpu` step single instructions
  through iced when their own lowerings refuse one.
- **It is the reference for behaviour.** When a guest misbehaves under the VM or
  the JIT, `WIE_CPU=iced` answers whether the emulator is wrong or the guest is.

An instruction no backend implements stops the run with the mnemonic and address.
`WIE_DEGRADE=1` changes that to a one-time warning and continues with no register
or memory effects, which is a measurement switch for finding what a guest needs
next. It is not a correctness mode, and the warning says so.

## Guest faults versus retryable conditions

**The rule: a lost race is never a guest-visible fault, and a guest fault is never
retried.** Both halves are load-bearing, and this campaign has paid for each of
them separately.

A **retryable condition** is one where the emulator's own bookkeeping was
momentarily inconsistent while the guest's view of memory was not. The canonical
instance is the mapping generation: every structural mutation
(`VirtualAlloc`/`VirtualFree`/`VirtualProtect`/`mem_map_image`) bumps one counter,
and the check "did the generation move since I resolved this pointer?" cannot tell
which mutation happened. A **guest fault** is where the guest's own access is
illegal: the page is absent, or the permission bits deny the width and direction
of the access.

### Why a generation bump cannot be retried on its own

A protection change *is* a generation bump. `guest_store_observes_protection_change_jit`
(`mem::tests`) is the discriminating row: a store runs, the guest then makes the
page read-only, and the next store **must** fault. A generic "generation changed,
so try again" retry re-resolves the page, finds it present, and lets the store
through, turning a protection violation into a silent write. That retry was
implemented, measured and **reverted**.

The red tests in the tree at the time were not its doing, and the distinction is
worth keeping. Seventeen fault-path rows were failing because a scripted edit to
the stub fault arms had deleted `set_fault`, so the stubs logged a refusal and
then returned as if the access had succeeded. Toggling each edit separately proved
it: stub reverted, the rows pass; stub restored, 17 fail; `set_fault` put back,
534/534. The retry was reverted on its own merits (a protection change is a
generation bump), and the swallowed fault was an independent defect in the same
window. Two defects, one count, and the count did not say which.

So the only admissible shape is narrower than a retry on the generation:

1. re-resolve the page;
2. if the generation is unchanged, the previous answer was exact;
3. if it changed, **re-check the access against the current protection**. If the
   current protection permits the access and the page is still present, the
   refusal was a race and the access may proceed. If it denies, or the page is
   gone, that is a guest fault and must be reported as one;
4. a bounded attempt count, and on exhaustion report the fault, never a silent
   success.

Rule 3 is the whole content. A generation bump is only retryable when the
post-bump permission state still permits the access. Without that check there is
no distinction to make.

### The test shape that discriminates them

A retry can only be trusted if both rows exist and both are mutation-tested:

- **The race row.** The same access, retried across a bump that leaves the page
  present and permitting, must **succeed**. Delete the retry and this row must
  fail.
- **The fault row.** The same access after a protection change that now **denies**
  it must **fault**, with the right address, size and direction. Widen the retry
  to "any generation change" and this row must fail.
  `guest_store_observes_protection_change_jit` pins the store case; a load with no
  read permission belongs beside it.
- **The real-fault rows stay untouched** either way: unmapped, and
  present-but-denied, must fault on the first attempt with no retry. Assert the
  attempt count, not just the error, because a retry that happens to fail again
  looks identical from outside.

### Two confirmed instances, and one counter-instance

- **Decode fetch (fixed, mechanism confirmed).** `decode_at` collapsed every
  `fetch_into` error into "no decode", and `exec::step` then reported `invalid
  instruction at …` on bytes that were valid and merely unreadable for an instant.
  The result is now split into `Decoded | InvalidEncoding | FetchFailed`; a
  generation-changed fetch is retried (bounded, `WIE_DECODE_RETRY=0` to disable)
  and only a decoded-and-rejected encoding reads as a bad instruction. Confirmed
  from a run: `[decode] rip=0x1400012be mgen=60 attempts=1 fetch-failed:
  instruction fetch generation changed at 0x1400012be (concurrent map/free)`,
  followed by `n=15 mgen=66 attempts=2 reason=retried-after: …`, twice in one
  60-run arm. The field fault it was aimed at (`0x140001481`) did not reproduce in
  120 runs, so that one remains **unattributed**; the conflation fix stands on its
  own.
- **Data access (attributed, not confirmed).** `mem_read`/`mem_write` refuse an
  access whose generation moved mid-validation, and every caller turns that into a
  guest `0xc0000005`. Four spurious-looking violations were attributed to it
  (`addr=0x1000a0fff exc=0xc0000005 size=1 rip=0x14000138d` on the fixture's own
  4096-byte allocation, in-bounds by construction, from `mt_contention.c:395`).
  Sixty runs with the retry disabled produced zero `[mem]` events, so the
  attribution is code-shape, not measurement. The instrument that can settle it is
  the `[stub]` line in `lower/mem.rs`, which prints the verbatim `GuestMemory`
  refusal from the JIT load/store slow path under `WIE_MT_DEBUG=1`.
- **Counter-instance (guard added, mutation-proven).** The truncated-fetch guard: a
  decode from a buffer that was short because the *mapping* ended is a whole
  instruction, but a decode from a buffer that was short while more bytes were
  readable is a **prefix**, and a decoder handed a prefix returns some other
  instruction, silently executing bytes the guest never wrote.
  `exec::cache::shortfall_unexplained` refuses the second case; forcing it to
  `false` makes `a_truncated_fetch_with_more_bytes_readable_is_not_decoded` fail.

### The third category: `unmapped` on a page that is committed and stays committed

There are three outcomes for an access, not two, and the middle one is the worst:

| Outcome | Meaning | Correct handling |
| --- | --- | --- |
| generation moved, page present and permitting | emulator bookkeeping raced; the guest's view unchanged | retry, after the protection re-check above |
| page absent or denied | the guest's access is illegal | **guest fault**, no retry |
| **`unmapped` for a page that is committed and stays committed** | **the emulator lost a page the guest owns** | **a bookkeeping-visibility bug, neither retry nor fault** |

The third is not a delivery decision. No retry policy makes a lost page appear,
and reporting it as a fault is a lie the guest will act on. A real program that
reads its own committed memory and is told it is unmapped corrupts data while
nothing crashes, which is why this category outranks every optimisation in this
file.

The `[stub]` line has caught one instance. `micro-exes/mt_contention.exe`, 300
runs, `WIE_MT_DEBUG=1`:

```
[stub] read addr=0x10008b000 size=1 rip=0x1400013e0 access=0 fault: mem_read unmapped 0x10008b000
```

`rip=0x1400013e0` is `movzbl (%rax), %ecx` with `addq $0x100, %rax`, which is
`phase_readers` (`main.c:365`) reading `g_shared_read`. That buffer is
`VirtualAlloc`'d once at startup (`main.c:534`, 256 KiB) and has **no free site
anywhere in the fixture**: the only `VirtualFree` is `main.c:396`, inside
`va_churn`, on that thread's own 4 KiB region. The page is committed for the
process lifetime and the read must succeed. The fixture contains no `__try`, so a
delivered `0xc0000005` there is unconditionally a dead thread, which is what the
four fatal deaths were, at the same `rip` family.

The one mutation in flight is a peer thread's `VirtualFree(p, 0, MEM_RELEASE)` of
*its own* region, while the JIT's stub reads guest memory through a raw pointer
with no lock. The mechanism is identified: `PageMap::runs` was a bare `BTreeMap`
walked through `&self` by the reader while the churn thread mutated it through
`&mut self` inside `VirtualFree`'s `set_range`. That is aliasing UB, and it is not
merely incoherent. The tear is observable as an incoherent run entry, which in
release is reported as `unmapped` on a live page.

The instrument is `jit/lower/mem_fault_race_tests.rs`: a time-bounded harness
(2 s per phase) whose writer thread churns one region with
`VirtualAlloc`/`VirtualFree` under the guest-memory write lock while the reader
walks a *different*, never-freed region through a raw `*const GuestMemory`.
Against the unlocked map it panicked at `pagemap.rs:202`, and the panic is the
whole diagnosis:

```
thread '…a_peer_free_of_another_region_never_makes_a_stable_page_unmapped' panicked at
crates/wie-cpu/src/mem/pagemap.rs:202:13:
assertion `left == right` failed
  left: 131072
 right: 131072
```

Read that twice: the assertion fires with both sides **equal**. `start` was
captured from the range iteration and `run.start_page` was read afterwards; the
writer replaced the entry between the two loads, and by the time `Debug`
formatted them the tree was whole again. Only a torn read can fail an equality
between two values it prints as equal.

`PageMap::runs` is now `RwLock<BTreeMap<u64, PageRun>>`, with the guard taken
inside the structure and dropped at every accessor's return, so no guard escapes
the module. The emitted TLB fast path never reaches it, because a cache hit
returns before the guard. Acceptance, measured on this host:

- `losses=0` over the 2 s budget, while the duplicate-writer control stays
  non-zero (`refusals=3084 … 14271` across runs), so the sensor is alive;
- `alloc_failures=0`;
- the `debug_assert_eq!` at `pagemap.rs:202` no longer fires in a debug build, and
  it stays for the single-threaded logic bug it can still catch (a key disagreeing
  with `start_page`);
- whole `wie-cpu` suite green in dev and release.

**Why the existing suite never saw this:** nothing in it mutated the page map from
one thread while another walked it. The harness is the first thing that does,
which is why the defect surfaced as `debug_assert` text at line 202 rather than as
a failing test. Uncontended, the guard costs 5.3 ns per acquire (20 M acquires,
shape-matched standalone bench, `rustc -O`, this host) and the guarded walk
16.5 ns. The guard's effect on a real guest under contention is **unmeasured**,
because this host's frame timings are load-sensitive and no quiet window exists.

### Two process rules this cost us

- **After any scripted multi-site edit in a fault path, read the resulting hunk
  before compiling.** A regex written to wrap the two stub fault arms matched
  through `set_fault(…)` and deleted it, so every stub fault became a silent
  success and 17 fault-path tests went red. The count was the only thing that
  showed it.
- **Never say "my edit is not implicated" without a toggle.** Revert your edit,
  run the failing rows, restore, run them again. Measured attribution beats a
  plausible one, and both directions of a toggle are cheaper than a night of the
  wrong theory.

## Invariants and gotchas

- **`unsafe` confinement:** workspace-wide `unsafe_code = deny`, except
  `wie-cpu/src/jit` (Cranelift's finalized function pointers and host memory
  helpers) and `mem/arena.rs` (mmap wrappers and page slices over the raw
  mapping). Those are the only legitimate uses.
- **`host_span(write)` denies executable spans.** JIT code pages never hand out a
  directly writable host pointer, so self-modifying-code invalidation never
  depends on a returned slice.
- **Background-compiled blocks are validated at install.** If `mem_gen` moved or a
  code page was written while the worker compiled, the result is dropped.
- **`cpuid` is shared between backends.** `exec::cpuid_leaf` answers the same
  Haswell-class leaf set for the interpreter and the VM, and the list of advertised
  features is a performance decision: a bit advertised means guests take a code
  path the translator must already handle.
- **`rdtsc` is the host's monotonic counter at 24 MHz on both backends, from the
  same `mach_timebase_info`.** Only the origin differs, and only differences are
  meaningful. The clock stubs are x86 guest code built on `rdtsc`, so a divergent
  rate would pace a guest's frame limiter differently per backend.

## Related pages

- [VM backend](vm) — the default backend, and what changes when the hardware does
  the translation.
- [PE loading](pe-loading) — the image and protections this memory model receives.
- [Runtime](runtime) — the pump that drives `run_until_stop`, and the threading
  model that gives each guest thread its own engine.
- [WinAPI handling](winapi-handling) — the handlers behind the fake VAs.
- [C++ exceptions](cpp-exceptions) — unwinding across the translation boundary.
