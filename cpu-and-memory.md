# CPU backends and guest memory (`wie-cpu`)

**Where this fits.** `wie-pe` produced a guest address space; this crate executes code in it.
[VM backend](vm) is the default and has its own page; here is what every backend shares, plus
the [JIT](https://en.wikipedia.org/wiki/Just-in-time_compilation) and the iced interpreter.

```
PE loading -> VM backend (default) / CPU and memory (JIT, iced) -> Runtime -> WinAPI handling
```

Three engines implement one trait, `CpuEngine`, all against the same `GuestMemory`: one
place decides what exists, what it is called, and which rights it has.

## Which backend runs

| `WIE_CPU` | Backend | Role |
| --- | --- | --- |
| unset, on macOS aarch64 | `VmCpu` | **Default.** Translated code inside a Hypervisor.framework VM |
| unset, anywhere else | `JitCpu` | Default where the VM cannot exist |
| `jit` | `JitCpu` | Cranelift block JIT plus iced fallback; also the automatic fallback when the VM cannot open |
| `iced` | `IcedCpu` | Pure iced-x86 interpreter. The oracle |
| `vm` | `VmCpu` | Explicit. Fails if the VM cannot open, so a bisect never silently changes backend |

Three engines because they answer different questions: the VM how fast a guest runs, iced what
the correct result is, and the JIT what a guest does without a hypervisor — on Intel Macs, on CI
hosts inside a VM, and as a second opinion.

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

`JitCpu` compiles hot, pure basic blocks to ARM64 and runs them natively, stepping iced for
cold code, unusual instructions and API stops. `IcedCpu` decodes and executes one
instruction at a time over `Arc<RwLock<GuestMemory>>`.

## Guest memory

| Component | Role |
| --- | --- |
| `MmapArena` / `ArenaSet` | One contiguous `mmap` region per arena, sorted with binary search by guest VA. Every arena carries a serial number, because `mmap` reuses addresses |
| `RegionTable` | Named guest regions (image, heap, stack, fake-API window, …) with permissions |
| `PageMap` | Sparse run-length page states plus a packed hot-run cache: the software permission oracle. Its `runs` map sits behind an `RwLock`, because one thread's `VirtualFree` can race another's walk |
| `VadTable`, `generation` | `VirtualAlloc` bookkeeping (free regions searched upward from 4 GiB), and the counter every structural mutation bumps, invalidating [TLB](https://en.wikipedia.org/wiki/Translation_lookaside_buffer) entries, pins and stale compiled code |

Two protection encodings exist on purpose: `RwxPerms` carries rwx bits, `PageProtect` Windows
`PAGE_*` values. They collide numerically (`PAGE_READWRITE == 4 == EXEC`), so the type split
turns silent misuse into a compile error.

### Why `mprotect` is never the oracle

Guests use 4 KiB pages, Darwin host pages are 16 KiB, and a mapped guest page sits inside a
wider host page, so making one guest page read-only makes three neighbours read-only too.
Software checks in `PageMap` are therefore the correctness plane, and `mprotect` a supplement
(`WIE_MPROTECT`) for aligned ranges. The VM lacks the problem: its stage-1 tables are 4 KiB and
the [MMU](https://en.wikipedia.org/wiki/Memory_management_unit) enforces them.

## Soft translation and the TLB (JIT only)

On the JIT, host address computation happens in one place, `MemPin::translate`, with `GuestVa`
and `HostAddr` distinct so nothing can pass one for the other:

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

- **Stack pin first**, because the stack is the hottest region in every guest. Then **refill
  slots**: 256 direct-mapped slots of 32 bytes, indexed by a folded page key and validated against
  `mem_gen` XOR the page key. One slot is half a cache line, so the probe's three loads never
  span two lines.
- **Region pins.** Eight slots ranked by size, with `translate()` enforcing containment first.
  `wie_jit_load` / `wie_jit_store` are the last resort, consulting `PageMap::check_access`
  all-or-nothing over the access span.

One `mem_gen` bump on any map, protect or free invalidates the whole ladder. Nothing
removes entries: a stale entry fails its generation compare and falls through.

## The Cranelift JIT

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

- **Hotness and chaining.** A pure self-loop needs 8 visits (`pure_loop_hotness`) to earn
  compilation, while UCRT fast-API call sites compile eagerly. Compiled blocks `call` known
  successors directly, falling back to `wie_jit_chain_lookup`, capped at
  `MAX_CHAIN_DEPTH = 32` to protect the host stack.
- **The super path.** Stack-heavy self-loops can take a block-wide guard: one prologue check,
  then bare host pointer arithmetic with no probe per access (`WIE_JIT_SUPER=0` turns it off).
  It is the biggest single speedup for pure compute, and why `WIE_JIT_SUPER=all` SIGSEGV'd on
  `7za h`.
- **Trampolines.** One- to three-instruction micro-stubs (`ret`, `xor eax,eax; ret`,
  `GetLastError` reading the TEB slot) skip Cranelift. Guest stores to code pages are
  recorded, and `drain_pending_code_writes` drops every `Ready` block overlapping one.
- **[SIMD](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data) and background compiles.** SSE2 lowers to NEON through Cranelift's ISLE rules
  (`WIE_JIT_SIMD=1`); `WIE_JIT_SIMD=0` calls scalar `wie_sse_*` helpers, and tests
  dual-execute every operation. Compiles run on `cores / 2` workers, clamped to 1..4
  (`JitConfig::jit_workers`), with contexts pooled so steady state allocates nothing.
- **Direct register hand-off: not built.** Chained blocks still cross the `JitCtx` spill and
  reload boundary; the x19..x28 residency design in [ADR 0002](0002-direct-register-abi) has no
  lowering call sites, and its inert `WIE_JIT_DIRECT_REGS` gate was removed.

## The iced interpreter

`IcedCpu` decodes one instruction with `iced-x86` and executes it against the same
`GuestMemory`. No code cache, no TLB, no compilation decision: every instruction costs a decode
and a dispatch. That is the point. It is the oracle and the fallback, and the answer to whether
the emulator or the guest is wrong. An instruction no backend implements stops the run with the
mnemonic and address; `WIE_DEGRADE=1` makes it a one-time warning, a measurement switch rather
than a correctness mode.

## Guest faults versus retryable conditions

**A lost race is never a guest-visible fault, and a guest fault is never retried.**

A **retryable condition** is one where the emulator's own bookkeeping was momentarily
inconsistent while the guest's view of memory was not; the canonical instance is the mapping
generation, which every structural mutation bumps. A **guest fault** is where the access itself
is illegal: the page is absent, or the permission bits deny the width and direction.

### Why a generation bump cannot be retried on its own

A protection change *is* a generation bump. `guest_store_observes_protection_change_jit` is
the discriminating row: a store runs, the guest makes the page read-only, and the next store
**must** fault. A generic "generation changed, so try again" retry re-resolves the page,
finds it present, and turns a protection violation into a silent write. That retry was
implemented, measured and **reverted**.

The red tests of that week were not its doing: seventeen fault-path rows failed because a
scripted edit to the stub fault arms had deleted `set_fault`, so the stubs logged a refusal
and returned as if the access succeeded. Toggling each edit proved it (stub reverted, rows
pass; restored, 17 fail; `set_fault` restored, 534/534).

So the admissible shape is narrower than a retry on the generation:

1. re-resolve the page;
2. if the generation is unchanged, the previous answer was exact;
3. if it changed, **re-check the access against the current protection**: permitted and
   present means the refusal was a race, denied or absent means a guest fault;
4. a bounded attempt count, and on exhaustion report the fault, never a silent success.

Rule 3 is the whole content: a bump is retryable only when the post-bump state permits.

### The test shape that discriminates them

- **The race row.** Retried across a bump that leaves the page present and permitting, the
  access must **succeed**; delete the retry and it must fail.
- **The fault row.** After a protection change that now **denies** it, the access must
  **fault** with the right address, size and direction; widen the retry to "any generation
  change" and it must fail.
- **The real-fault rows** stay untouched: unmapped and present-but-denied fault on the first
  attempt, so assert the attempt count, not just the error.

### Two confirmed instances, and one counter-instance

- **Decode fetch (fixed, mechanism confirmed).** `decode_at` collapsed every `fetch_into` error
  into "no decode", so `exec::step` reported `invalid instruction at …` on bytes that were valid
  and briefly unreadable. It now returns `Decoded | InvalidEncoding | FetchFailed`, retrying a
  generation-changed fetch (bounded, `WIE_DECODE_RETRY=0` to disable). Observed:
  `[decode] rip=0x1400012be mgen=60 attempts=1 fetch-failed: …`, then `n=15 mgen=66 attempts=2`.
  The field fault it aimed at, `0x140001481`, never reproduced in 120 runs and stays
  **unattributed**.
- **Data access (attributed, not confirmed).** `mem_read`/`mem_write` refuse an access whose
  generation moved mid-validation, and every caller turns that into a guest `0xc0000005`.
  Four spurious violations were attributed to it (`addr=0x1000a0fff exc=0xc0000005 size=1
  rip=0x14000138d`, on the fixture's own 4096-byte allocation). Sixty runs with the retry
  disabled produced zero `[mem]` events, so the attribution is code-shape, not measurement;
  the `[stub]` line in `lower/mem.rs` can settle it.
- **Counter-instance (guard added, mutation-proven).** A decode from a buffer short because the
  *mapping* ended is a whole instruction; short while more bytes were readable is a **prefix**,
  and a prefix decodes as some other instruction. `exec::cache::shortfall_unexplained` refuses
  that case, and forcing it to `false` fails
  `a_truncated_fetch_with_more_bytes_readable_is_not_decoded`.

### The third category: `unmapped` on a committed page

| Outcome | Meaning | Correct handling |
| --- | --- | --- |
| generation moved, page present and permitting | emulator bookkeeping raced; the guest's view unchanged | retry, after the protection re-check above |
| page absent or denied | the guest's access is illegal | **guest fault**, no retry |
| **`unmapped` for a page that is committed and stays committed** | **the emulator lost a page the guest owns** | **a visibility bug, neither retry nor fault** |

No retry makes a lost page appear, and reporting it as a fault is a lie the guest acts on: a
program reading its own committed memory and told it is unmapped corrupts data silently.

The `[stub]` line caught one in `micro-exes/mt_contention.exe`, 300 runs, `WIE_MT_DEBUG=1`:
`read addr=0x10008b000 size=1 rip=0x1400013e0 access=0 fault: mem_read unmapped 0x10008b000`.
That `rip` is `movzbl (%rax), %ecx` with `addq $0x100, %rax`, `phase_readers` reading
`g_shared_read`: a buffer `VirtualAlloc`'d once at startup, 256 KiB, with **no free site
anywhere in the fixture**. The page is committed for the process lifetime and the read must
succeed; a delivered `0xc0000005` there is a dead thread, which is what the four fatal deaths
were.

The one mutation in flight is a peer thread's `VirtualFree(p, 0, MEM_RELEASE)` of *its own*
region while the JIT's stub reads guest memory through a raw pointer with no lock:
`PageMap::runs` was a bare `BTreeMap` walked through `&self` by the reader while the churn
thread mutated it through `&mut self`. Aliasing UB, not merely incoherent — the tear
surfaces as a run entry reporting `unmapped` on a live page. `jit/lower/mem_fault_race_tests.rs`
reproduces it with a 2 s-per-phase harness whose writer churns one region while the reader
walks a *different*, never-freed region through a raw `*const GuestMemory`; against the
unlocked map it panicked at `pagemap.rs:202`, both sides **equal**:

```
assertion `left == right` failed
  left: 131072
 right: 131072
```

Only a torn read fails an equality between two values it prints as equal: the writer
replaced the entry between the two loads.

`PageMap::runs` is now `RwLock<BTreeMap<u64, PageRun>>`, the guard taken inside the structure
and dropped at every accessor's return, so none escapes the module and the emitted TLB fast
path never reaches it. Acceptance: `losses=0` over the 2 s budget while the duplicate-writer
control stays non-zero (`refusals=3084 … 14271`), `alloc_failures=0`, the `debug_assert_eq!` at
`pagemap.rs:202` silent in a debug build, and the whole `wie-cpu` suite green. Uncontended the
guard costs 5.3 ns per acquire (20 M acquires), the guarded walk 16.5 ns; contended, unmeasured.

## Invariants and gotchas

- **`unsafe` confinement:** workspace-wide `unsafe_code = deny`, except `wie-cpu/src/jit`
  (Cranelift function pointers, host memory helpers) and `mem/arena.rs` (mmap wrappers).
  `host_span(write)` denies executable spans, so self-modifying-code invalidation never depends on
  a returned slice. Background-compiled blocks are validated at install: if `mem_gen` moved or a
  code page was written, the result is dropped.
- **`cpuid` and `rdtsc` are shared between backends.** `exec::cpuid_leaf` answers the same
  Haswell-class leaf set for the interpreter and the VM, and an advertised bit means guests take a
  path the translator must already handle. `rdtsc` is the host's monotonic counter at 24 MHz on
  both, from the same `mach_timebase_info`, so only differences are meaningful.

## Where the code lives

| Path | What it holds |
| --- | --- |
| `crates/wie-cpu/src/lib.rs` | `CpuEngine`, `DEFAULT_BACKEND`, `active_backend_name`, `open_cpu` |
| `crates/wie-cpu/src/mem/` | Arenas, `RegionTable`, `RwxPerms`/`PageProtect`, `VadTable`; `pagemap.rs` for `PageMap` and its `runs` lock; `tests.rs` for the fault-path rows |
| `crates/wie-cpu/src/jit/`, `exec/cache.rs`, `iced_cpu.rs` | `tier0.rs` and `block.rs` for `decode_pure_gpr_block` and `compile_block`, `gen_tlb.rs` and `shared/` for `MemPin::translate` and `JitShared`, `lower/mem.rs` and `lower/mem_fault_race_tests.rs` for the slow path and its torn-read harness, `cache.rs` for `decode_at` and `shortfall_unexplained`, and `IcedCpu` |

## Related pages

- [VM backend](vm) — the default backend, and what changes when hardware translates.
- [PE loading](pe-loading) — the image and protections this memory model receives.
- [Runtime](runtime) — the pump behind `run_until_stop`, and the threading model.
- [WinAPI handling](winapi-handling) — the handlers behind the fake VAs.
