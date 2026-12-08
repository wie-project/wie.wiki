# VM backend (`vm`)

**Where this fits.** The default backend on Apple silicon. [PE loading](pe-loading) built
the address space, this page runs code in it, [Runtime](runtime) drives it.

```
PE loading -> VM backend -> Runtime -> WinAPI handling
```

`DEFAULT_BACKEND` is `"vm"` for `target_os = "macos", target_arch = "aarch64"` and
`"jit"` elsewhere. If the VM cannot open, `wie` warns and runs the Cranelift JIT;
an explicit `WIE_CPU=vm` fails rather than switching silently. It needs macOS on Apple
silicon plus the `com.apple.security.hypervisor` entitlement `cc-sign.sh` adds.
[Next](next) has open work, [Status](status) the measured state.

## Why the VM exists

A [JIT](https://en.wikipedia.org/wiki/Just-in-time_compilation) in the host process
has a translation problem it can never remove. Guest code says `mov rax, [rbx]`,
but the host maps guest memory elsewhere, so before that load runs something turns
a guest address into a host one: page lookup,
[TLB](https://en.wikipedia.org/wiki/Translation_lookaside_buffer) probe, region
pin, permission check.

The VM deletes that problem instead of optimising it. The guest runs at EL0 in a
machine whose stage-1 page tables are the guest's, so a guest address *is* the
hardware's: one x86 access becomes one ARM64 load or store, with the
[MMU](https://en.wikipedia.org/wiki/Memory_management_unit) doing the permission
check the JIT does in software, violations arriving as faults.

## How it plugs into the emulator

```mermaid
flowchart TD
    R["wie-runtime<br/>load PE, run loop, threads"] --> E["CpuEngine<br/>the one seam"]
    W["wie-winapi<br/>API handlers"] --> E
    E --> J["JitCpu<br/>Cranelift block JIT"]
    E --> I["IcedCpu<br/>iced-x86 interpreter"]
    E --> V["VmCpu<br/>a64 translator + Hypervisor.framework"]
    J --> M["GuestMemory<br/>the one memory authority"]
    I --> M
    V --> M
    V --> F["owns an IcedCpu<br/>for fallbacks"]
    F --> M
```

| Seam | What happens |
| --- | --- |
| Memory | `VmCpu` holds the same `Arc<RwLock<GuestMemory>>` an `IcedCpu` would. Allocation, protection, `VirtualQuery` and region bookkeeping stay in `GuestMemory`; only the page tables are the VM's |
| API calls | A stop bitmap over the fake API range. A branch there returns a code-hook stop and the usual dispatch runs |
| Handlers, stubs | `wie-winapi` handlers reach registers and memory through `CpuEngine` and cannot tell which backend they are on. The stubs and accelerators the runtime plants are x86 code, translated like any guest code |
| Threads, TEB | `mt_runtime.rs` builds `WorkerEngine::Vm` inside the new thread, because a vCPU belongs to its creator. `set_gs_base` writes the register translated code adds for `gs:` and `fs:` operands |

Shared: `GuestMemory` and its page map, the PE loader, runtime, WinAPI handlers, guest
stubs, the iced interpreter as fallback and oracle, and the `iced-x86` decoder.
Unused: the Cranelift JIT, `JitShared`, its software TLB, code cache and fast-API path,
so `cpu_stats` returns `None` and `WIE_VM_STATS` is the VM's own switch.

### What it cost the rest of the tree

`mem/` gained `page_host`, `committed_ranges` and `host_extent`, plus a serial number per
arena, because `mmap` reuses addresses. The differential harness then found interpreter
bugs in `exec/`: 32-bit address wrap, default-NaN sign, `movmsk`, `unpcklpd` from
memory, `rcl`/`rcr`, rotate `CF`, 16-bit `push`, `lodsw`, `idiv` overflow, `bt` into
memory, `xadd r, r`, x87 loads, missing fences and `wait`. `jit/lower/gpr.rs` had the
same 32-bit bug.

## Execution

1. The runtime calls `run_until_stop` with a guest address.
2. `VmCpu` looks it up in this vCPU's table. On a miss it translates a **unit**: that
   address plus whatever untranslated direct branches reach, up to 512 guest instructions
   or 1024 host words.
3. The vCPU runs, guest registers staying in ARM64 registers; on exit, one of these:

| Exit | `VmCpu` does |
| --- | --- |
| `Exit::Call(EXIT_LOOKUP, guest)` | Translates the target, publishes it in the lookup slot, retries |
| `Exit::Call(EXIT_UNSUPPORTED, ip)` | Runs that one instruction in iced, on the same memory |
| `Exit::Call(EXIT_INVALID_ACCESS, addr)` | Reports `InvalidMemoryAccess`: the address was in the translator's half |
| `Exit::Call(EXIT_ILLEGAL, ip)` | Reports `ILLEGAL_INSTRUCTION` at the guest's own `ud2` |
| `Exit::Call(EXIT_DIVIDE, ip)` | Reports the divide error iced would report, at `ip` |
| `Exit::Fault { syndrome, far, pc }` | Maps a committed page and retries, or reports `InvalidMemoryAccess` |
| `Exit::Slice` | Parks the vCPU, records `(rip, pc, pstate)`, hands the pump its turn |

A fake API address is not an exit: the stop bitmap makes it one, on the unit entry.

### Units and the lowering order

`translate_from` discovers the unit, computes flag liveness over the whole thing,
then emits. Each instruction goes to five lowerings, first taker wins:

```text
vex_forms -> instruction -> vector_forms -> general_forms -> state_forms
```

A lowering that half-emitted and then refused has its words, fixups, misses, guards,
exits and literals truncated. Only an instruction all five refuse becomes
`EXIT_UNSUPPORTED`, and such a unit is re-emitted with the flag record forced live.

Flag liveness makes flags cheap: a producer whose flags nothing can read later
skips them. `CF`, `ZF`, `SF` and `OF` live in `NZCV`; `PF` and `AF` are never
materialised, because the host settles them at every stop (`settle_flags`).

### Preemption and fallbacks

The vCPU runs with a 10 ms slice deadline armed, so a guest loop with no API call
cannot hold the host forever. Mid-run the exit is `Exit::Slice`: the engine parks
the vCPU, records `(entered, pc, pstate)` and returns, and the next leg resumes at
that `pc` instead of re-entering the unit, which would re-run every store it made.
A fallback costs about 2.5 µs, almost all of it moving registers between the vCPU and
the interpreter's state.

### Register map

| x86 | ARM64 |
| --- | --- |
| `rax`..`r15` | `x0`..`x15`, never spilled |
| `xmm0`..`xmm15` | `v0`..`v15` |
| `ymm0`..`ymm15`, upper halves | one page per vCPU, cleared by every VEX.128 write, because `v16`..`v31` are all in use |
| `CF` `ZF` `SF` `OF` | `NZCV`, carry stored inverted so `cmp` needs no fix-up |
| `PF` `AF` `DF` | `PRES`/`PTMP` while a unit runs, settled into `x20` at every stop; `DF` is a bit of `x20`, written by `cld`/`std` |
| x87 `st(0)`..`st(7)` | `v24`..`v31`, rotated on push and pop so no top-of-stack index is read at run time |
| x87 status and control words, `MXCSR` | lanes of `v20` and `v21`, each XOR its reset value so a fresh vCPU's zeroed registers are a reset FPU |
| `gs` base, shadow return stack | `x22`, and `sp` |

### Calls, returns, indirect branches

- `call` writes the x86 return address to the guest stack and pushes a
  (host, guest) pair on a per-vCPU shadow stack.
- `ret` peeks the pair and uses the host `ret` when the guest address still
  matches, so the common case never leaves translated code.
- An indirect branch, an unmatched `ret`, or an untranslated target probes a
  64 K-slot direct-mapped table. Only a miss exits, and the slot holds
  `(guest, host)`, so a stale slot cannot jump elsewhere. A forged `ret` past the
  sentinel faults on the guard page under the shadow stack.

## Memory

`GuestMemory` decides what exists and with which rights. `Mirror` copies that
decision into the machine's page tables.

- **Demand mapping.** A committed page gets a descriptor when translated code first
  touches it, and one fault maps 64 pages (256 KiB). Mapping at commit was rejected: a
  1 GiB heap is 262 144 descriptors.
- **After a change.** `virtual_alloc`, `virtual_free`, `virtual_protect` and
  `mem_map` refresh the mapped pages; changes made without the engine are invisible.
- **Host memory.** Arenas attach in 16 MiB windows (`hv_vm_map` each), detach when
  the arena dies, and carry serial numbers because `mmap` reuses addresses.
- **Windows.** The flat image window is 64 MiB at IPA 1 GiB; memory attaches through
  a 64 GiB physical window at IPA 2 GiB, and `TCR_EL1.IPS` being 40-bit leaves room.
  An attach past it fails with "the GuestMemory physical window is full".
- **Rights.** Read-only and `PAGE_NOACCESS` are hardware-enforced; execute rights
  are checked at translation, and the translator's half is `XN` except the cache.
- **Ordering.** `ACTLR_EL1.EnTSO` gives x86 memory ordering, so the host does not
  reorder stores under code that assumes it would not; `FPCR.{AH,NEP}` supply x86
  NaN rules and keep the upper half of scalar results. Guest code runs at EL0, and the
  translator's memory above `0xFFFF_8000_0000_0000` faults a guest store with an
  `EXIT_INVALID_ACCESS` naming width and direction.

## Threads

- One VM per process, one vCPU per guest thread, at most 64 (`hv::SLOTS`).
- Each vCPU owns its code cache (4 MiB, `CODE_STRIDE`), lookup table (2^16 slots
  of 16 bytes, 1 MiB), vector area, `ymm` upper-half page, shadow stack (256 KiB
  less a guard page) and fallback interpreter. Translations are **not** shared.
- Page tables and the mirror are shared behind one mutex. A thread past the limit, or
  past what the host allows, runs interpreted on the same memory. Page-table changes and
  code flushes reach another thread's TLB at its next exit.

## Changed code

Translations are keyed by guest address, so invalidating them is dropping entries:

| Trigger | What is dropped |
| --- | --- |
| `FlushInstructionCache(addr, size)` | That range, or everything when `size == 0` |
| `VirtualFree` that succeeds | The freed span, read before the free forgets it |
| `VirtualProtect` that removes execute | The range, the same rule the JIT uses |
| A peer's drop | Everything that engine holds, at its next unit entry |

Dropping a range also clears the lookup slots pointing into it, since a slot reaching
dropped words would run what the engine no longer owns. Two holes remain: a unit keeps
direct branches into a dropped address until it is re-translated, and dropped words are
not recycled.

## Instruction coverage

The target is that nothing a guest runs reaches the interpreter.

| Command | Shows |
| --- | --- |
| `./scripts/vm.sh coverage <exe>...` | Static: forms in a binary that the interpreter would run and the translator refuses |
| `WIE_VM_STATS=1` | Dynamic: what a running guest sends to the interpreter, plus units, syncs, faults and slice exits |

Coverage is wide: the general integer and SSE families, MMX, AVX and AVX2 with the
`ymm` upper halves, FMA, AES-NI, PCLMULQDQ, SHA-256, and the x87 transcendentals
(`fsin`, `fcos`, `fsincos`, `f2xm1`, `fyl2x`, `fyl2xp1`, `fptan`, `fpatan`,
`fscale`, `fprem`, `fprem1`, `fxtract`, `fxam`, `fcmov*`). By design the interpreter
keeps an atomic crossing a 16-byte boundary, and string instructions with a segment
prefix.

**Missing from every backend**, so a guest that uses one stops: BCD
(`fbld`/`fbstp`), the x87 environment saves (`fnstenv`/`fldenv`/`fsave`/`frstor`), and
SHA-1 (`sha1*`; SHA-256 is translated). `cpuid` advertises accordingly: leaf 1 ECX
`0x1E98_3203` (SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, PCLMULQDQ, AES, XSAVE, OSXSAVE,
AVX, FMA), leaf 7 EBX `0x128` (BMI1, AVX2, BMI2), SHA withheld, vendor
`GenuineIntel`, Haswell-class, `xgetbv` XCR0 `0x7`.

Advertising is a performance decision: a feature bit sends a guest down a new path, and
every instruction on it the translator lacks leaves the VM for one interpreter step.
`movntps` alone once took DOOM Retro to about 1 fps, so a bit lands only once the
guest's time to frame 100 stops moving.

Where it differs from hardware: x87 computes in 64 bits, 80-bit loads and stores
converting exactly; `MXCSR` is stored with rounding ignored, `popfq`/`pushfq` keep `DF`
but not `AC` or `ID`; and `rdtsc` is `cntvct_el0` at 24 MHz, a rate the interpreter
derives from the same `mach_timebase_info`, leaving only `vtimer_offset` between them.

## Known gaps

- **A unit's outgoing direct branches outlive the target** until it is re-translated.
- **A misaligned `lock` costs an exit each time**, unverified atomic when interpreted.
- **Flags that every later path overwrites can be stale** in an exception `CONTEXT`,
  because the shadow record is settled at stops, not per instruction.
- **No guest test resumes after a fault**: `AddVectoredExceptionHandler` is missing.

## Testing

| Command | Checks |
| --- | --- |
| `./scripts/vm.sh check` | Translated code against iced from random states, the state left at a refused access, written-out scenarios |
| `./scripts/vm.sh pe` | A real PE with its protections, fault retry, memory reuse |
| `./scripts/vm.sh compare`, `throughput` | Kernels against Rosetta 2; iced against the VM on fixed guest work, host-timed |
| `micro-exes/out/mt_atomics.exe` | Atomics under three threads |

The harness has its own run loop and tests the translator, not `VmCpu`: eviction,
demand faults and fallbacks show up only with real guests. Knobs (`WIE_VM_STATS`,
`WIE_VM_CACHE_WORDS`, `WIE_VM_SEGMENTS`, `WIE_VM_GUARD`, `WIE_VM_WATCH`): [RUNBOOK](RUNBOOK).

## Where the code lives

| Path | What it holds |
| --- | --- |
| `crates/wie-cpu/src/a64/translate.rs` | Unit discovery, lowering dispatch, branches, exits, the lowering order |
| `crates/wie-cpu/src/a64/vex.rs`, `avx.rs`, `avx2.rs`, `crypto.rs` | VEX encodings, the `ymm` upper halves, FMA as one rounding, AES-NI, PCLMULQDQ, SHA-256 |
| `crates/wie-cpu/src/a64/int/`, `sse.rs`, `general.rs` | The specialised integer and SSE lowerings tried first, then integer forms of any width, `cl` shifts, bit tests, strings, wide divides |
| `crates/wie-cpu/src/a64/vector.rs`, `neon.rs`, `sse_ext.rs`, `pcmp.rs`, `mmx.rs` | The rest of SSE and SSE2, mostly one NEON instruction each, and the MMX forms that share their mnemonics |
| `crates/wie-cpu/src/a64/x87_ops.rs`, `x87_math.rs`, `state.rs` | The x87 stack, the transcendentals `x87_math` writes once for both engines, `MXCSR`, `cpuid`, `rdtsc`, `xgetbv` |
| `crates/wie-cpu/src/a64/rmw.rs`, `flags.rs`, `asm.rs` | Read-modify-write, `lock`, `xchg`, `xadd`, `cmpxchg16b`; flag liveness; ARM64 encodings |
| `crates/wie-cpu/src/vm/hv.rs` | The machine: VM, vCPUs, vectors, page tables, registers, the upper-half layout |
| `crates/wie-cpu/src/vm/mirror.rs`, `cpu_engine.rs` | `Mirror` into the page tables, and `VmCpu`, the `CpuEngine` the runtime drives |
| `crates/wie-cpu/src/vm/report.rs`, `hot.rs`, `examples/vm/` | The `WIE_VM_STATS` summary, both profilers, and the harness: differential checks, benchmarks, PE probe, coverage sweep |

## Related pages

- [CPU and memory](cpu-and-memory) — the other two backends, and the memory model.
- [Runtime](runtime) — the pump behind `run_until_stop`.
- [PE loading](pe-loading) — the address space this backend runs in.
- [Next](next) — the open work behind the gaps above.
