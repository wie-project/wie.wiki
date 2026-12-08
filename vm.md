# VM backend (`vm`)

**Where this fits.** This is the default execution backend on Apple silicon.
[PE loading](pe-loading) built the guest's address space; this page runs code in
it. [Runtime](runtime) drives it through one trait method, and
[WinAPI handling](winapi-handling) receives control whenever the guest calls an
API.

```
PE loading -> VM backend -> Runtime -> WinAPI handling
```

The open work is in [Next](next). What exists today, measured, is in
[Status](status).

**Status:** the default backend on Apple silicon. `DEFAULT_BACKEND` in
`wie-cpu/src/lib.rs` is `"vm"` for `target_os = "macos", target_arch = "aarch64"`
and `"jit"` everywhere else. If the VM cannot open, `wie` warns and runs the
Cranelift JIT; an explicit `WIE_CPU=vm` fails instead, so a bisect never changes
backend behind your back. It needs macOS on Apple silicon and the
`com.apple.security.hypervisor` entitlement, which `scripts/cc-sign.sh` adds when
it links `wie`.

## Why the VM exists

A JIT that runs inside the host process has a translation problem it can never
remove. Guest code says `mov rax, [rbx]`. The host process maps guest memory
somewhere else, so before that load executes, something must compute a host
address from the guest one: sticky page, TLB probe, region pin, permission
check.

The VM deletes the problem instead of optimising it. The guest runs at EL0 inside
a Hypervisor.framework machine whose stage-1 page tables are the guest's page
tables. A guest address *is* the address the hardware reads. One x86 access
becomes one ARM64 load or store, with the MMU doing the permission check the
software oracle does in the JIT.

Everything else follows from that. Memory protection is enforced by hardware, so
a protection violation arrives as a fault rather than as a software decision. The
guest cannot reach translator memory, because the translator's half of the
address space is unmapped from EL0 except for the three regions it needs. And the
cost of a fallback is measurable in microseconds rather than in instructions.

## Layout of the translator

| Path | Role |
| --- | --- |
| `wie-cpu/src/a64/` | The translator: x86-64 to ARM64. No dependency on Hypervisor.framework |
| `a64/translate.rs` | Unit discovery, lowering dispatch, branches, exits, the lowering order |
| `a64/vex.rs`, `a64/avx.rs`, `a64/avx2.rs` | AVX and AVX2: VEX encodings, the `ymm` upper halves, FMA as one rounding |
| `a64/crypto.rs` | AES-NI, PCLMULQDQ and SHA-256 through ARMv8 `FEAT_AES`, `FEAT_PMULL`, `FEAT_SHA256` |
| `a64/int/`, `a64/sse.rs` | The specialised integer and SSE lowerings, tried first; `int/` splits by form (arith, shift, mov, bits, string, operand) |
| `a64/general.rs` | Integer forms of any width and operand, `cl` shifts, bit tests, strings, wide divides |
| `a64/vector.rs`, `a64/neon.rs`, `a64/sse_ext.rs`, `a64/pcmp.rs` | The rest of SSE and SSE2, mostly one NEON instruction each |
| `a64/mmx.rs` | The MMX forms, which share mnemonics with SSE |
| `a64/x87_ops.rs`, `a64/x87_math.rs` | The x87 stack, and the transcendental programs that `crate::x87_math` writes once for both engines |
| `a64/state.rs` | x87, `MXCSR`, `cpuid`, `rdtsc`, `xgetbv` |
| `a64/rmw.rs` | Read-modify-write on memory, `lock`, `xchg`, `xadd`, `cmpxchg16b` |
| `a64/flags.rs` | Which flag writes something later can observe |
| `a64/asm.rs` | ARM64 encodings |
| `vm/hv.rs` | The machine: VM, vCPUs, vectors, page tables, registers, the upper-half layout |
| `vm/mirror.rs` | Projects `GuestMemory` into the machine's page tables |
| `vm/cpu_engine.rs` | `VmCpu`, the `CpuEngine` the runtime drives |
| `vm/report.rs`, `vm/hot.rs` | The `WIE_VM_STATS` summary and the hot-unit/hot-stop profilers |
| `wie-cpu/examples/vm/` | The harness: differential checks, benchmarks, PE probe, coverage sweep |

## How it plugs into the emulator

The crate chain is unchanged: `wie-pe`, `wie-cpu`, `wie-winapi`, `wie-runtime`,
`wie-cli`. The VM is a third implementation of one trait.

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
| Selection | `active_backend_name` reads `WIE_CPU`; `open_cpu` builds `CpuBackend::Vm { engine, guest_mem, shared }` (`wie-cpu/src/lib.rs`) |
| Memory | `VmCpu` holds the same `Arc<RwLock<GuestMemory>>` an `IcedCpu` would. Allocation, protection, `VirtualQuery` and region bookkeeping stay in `GuestMemory`; only the page tables are the VM's |
| API calls | The runtime installs a stop bitmap over the fake API range. When translated code branches there, `VmCpu` returns a code-hook stop and the usual dispatch runs |
| Handlers | `wie-winapi` handlers read and write registers and memory through `CpuEngine`. They cannot tell which backend they are on |
| In-guest stubs | Stubs and accelerators the runtime plants are x86 code, so they are translated like any guest code |
| Faults | A refused access returns `InvalidMemoryAccess`, the value iced returns, with `rip` at the faulting instruction |
| Threads | `wie-runtime/src/mt_runtime.rs` builds `WorkerEngine::Vm` inside the new thread, because a vCPU belongs to the thread that creates it |
| TEB | `set_gs_base` writes the register translated code adds for `gs:` and `fs:` operands |

### Shared with the other backends

`GuestMemory` with its arenas and page map; the PE loader, the runtime, the
WinAPI handlers and the guest stubs; the iced interpreter, as the VM's fallback
and as the harness's oracle; and the `iced-x86` decoder, which the translator
itself uses.

### Not used by the VM

The Cranelift JIT, `JitShared`, its software TLB and its code cache. The JIT's
fast-API path: `precompile_at` and `on_thread_switch` do nothing. And
`cpu_stats` returns `None`, so `WIE_RUNTIME_PROFILE` prints no JIT counters.
`WIE_VM_STATS` is the VM's own reporting switch.

### What the VM cost the rest of the tree

| Where | Change |
| --- | --- |
| `mem/` | `page_host`, `committed_ranges`, `host_extent`; every arena has a serial number |
| `exec/` | Interpreter bugs the differential harness found once it covered these forms: 32-bit address wrap, default-NaN sign, `movmsk`, `unpcklpd` from memory, `rcl`/`rcr`, rotate `CF`, 16-bit `push`, `lodsw`, 8-bit `idiv` overflow, `bt` with a register offset into memory, `xadd r, r`, x87 integer loads and stores and register operands, missing fences and `wait` |
| `jit/lower/gpr.rs` | The same 32-bit address bug, in the fallback backend |
| `wie-runtime` | The `Vm` variant of backend and worker engine |
| Build | `.cargo/config.toml` links through `scripts/cc-sign.sh`; the release profile no longer strips, because the script does |

The pattern is worth naming: the VM did not just add a backend, it built an
oracle strict enough to find bugs in the two backends that already existed.

## Execution

1. The runtime calls `run_until_stop` with a guest address.
2. `VmCpu` looks the address up in this vCPU's lookup table. On a miss it
   translates a **unit**: that address and everything it reaches by direct
   branches that are not translated yet, up to 512 guest instructions or 1024
   emitted host words, whichever comes first.
3. The vCPU runs. Guest registers stay in ARM64 registers between units.
4. The vCPU exits, and one of these is why:

| Exit | `VmCpu` does |
| --- | --- |
| `Exit::Call(EXIT_LOOKUP, guest)` | Translates the target, publishes it in the lookup slot, retries |
| `Exit::Call(EXIT_UNSUPPORTED, ip)` | Runs that one instruction in iced, on the same memory |
| `Exit::Call(EXIT_INVALID_ACCESS, addr)` | Reports `InvalidMemoryAccess`: the address was in the translator's half |
| `Exit::Call(EXIT_ILLEGAL, ip)` | Reports `ILLEGAL_INSTRUCTION` at the guest's own `ud2` |
| `Exit::Call(EXIT_DIVIDE, ip)` | Reports the divide error iced would report, at `ip` |
| `Exit::Fault { syndrome, far, pc }` | Maps a committed page and retries, or reports `InvalidMemoryAccess` |
| `Exit::Slice` | Parks the vCPU, records `(rip, pc, pstate)`, hands the pump its turn |

A fake API address is not an exit in this list because the runtime's stop bitmap
turns it into one before the unit runs: the code-hook check happens on the unit
entry address, so an API stop costs a branch check, not a fault.

### Units and the lowering order

`translate_from` discovers the unit first, computes flag liveness over the whole
thing, then emits. Each instruction is offered to five lowerings in order, and
the first that takes it wins:

```text
vex_forms -> instruction -> vector_forms -> general_forms -> state_forms
```

Every attempt starts from a clean slate: a lowering that half-emitted and then
refused has its words, fixups, misses, guards, exits and literals truncated
before the next one tries. Only an instruction all five refuse becomes
`EXIT_UNSUPPORTED`, and a unit containing one is re-emitted with the flag record
forced live so that the guest's `FLAGS` are exact at the handover.

Flag liveness is what makes the flags cheap. The analysis answers "can anything
later read this flag write?" and a producer whose flags are dead skips them. `CF`,
`ZF`, `SF` and `OF` live in `NZCV`. `PF` and `AF` do not get materialised at all:
the producer leaves the result and `dst ^ src` in `PRES`/`PTMP`, and the host
turns them into real `FLAGS` bits whenever the guest stops (`settle_flags` in
`vm/cpu_engine.rs`). A loop pays nothing for two flags nobody inside it reads.

### Preemption

The vCPU runs with a 10 ms slice deadline armed, so a guest loop with no API call
cannot hold the host forever. When the deadline fires mid-run the exit is
`Exit::Slice`: the engine parks the vCPU, records `(entered, pc, pstate)` and
returns. The next leg resumes at that `pc` with that `pstate` rather than
re-entering the unit from its first instruction, which matters because a unit
covers a whole function and replaying it would re-run every store it had already
made. The slice exists so the pump's instruction budget, `SIGINT` handling and
profiler hooks get a turn. An engine whose first slice cannot be armed runs
without preemption rather than re-asking on every leg.

### Fallbacks

A fallback costs about 2.5 µs, almost all of it moving registers between the
vCPU and the interpreter's state. That price is why coverage is a performance
property and not just a correctness one: the translator's job is that nothing a
guest runs reaches the interpreter.

### Register map

| x86 | ARM64 |
| --- | --- |
| `rax`..`r15` | `x0`..`x15`, never spilled |
| `xmm0`..`xmm15` | `v0`..`v15` |
| `ymm0`..`ymm15`, upper halves | one page per vCPU, cleared by every VEX.128 write, because `v16`..`v31` are all in use |
| `CF` `ZF` `SF` `OF` | `NZCV`, with carry stored inverted so `cmp` needs no fix-up |
| `PF` `AF` | `PRES`/`PTMP` while a unit runs, settled into `x20` at every stop |
| `DF` | a bit of `x20`, the flag record, written by `cld`/`std` and read at each stop |
| x87 `st(0)`..`st(7)` | `v24`..`v31`, rotated on push and pop so no top-of-stack index is read at run time |
| x87 status and control words, `MXCSR` | lanes of `v20` and `v21`, each stored XOR its reset value so a fresh vCPU's zeroed registers are a reset FPU |
| `gs` base | `x22` |
| Shadow return stack | `sp` |

### Calls, returns, indirect branches

- `call` writes the x86 return address to the guest stack and pushes a
  (host, guest) pair on a per-vCPU shadow stack.
- `ret` peeks the pair and uses the host `ret` when the guest address still
  matches, so the common case never leaves translated code.
- An indirect branch, an unmatched `ret`, or a target not yet translated probes a
  64 K-slot direct-mapped table inside the VM. Only a miss exits.
- The table slot holds `(guest, host)` as a pair, so a stale slot cannot jump
  somewhere unrelated: the guest address is compared, not trusted.
- A forged `ret` past the sentinel faults on the guard page under the shadow
  stack instead of walking into the next slot's live pairs.

## Memory

`GuestMemory` decides what exists and with which rights. `Mirror` copies that
decision into the machine's page tables.

- **Demand mapping.** A committed page gets a descriptor when translated code
  first touches it. One fault maps 64 pages around the address (256 KiB), so a
  sequential walk over fresh memory exits once per 256 KiB instead of once per
  page. Mapping at commit time was measured and rejected: a guest heap that
  commits 1 GiB is 262 144 descriptors, most of them never touched.
- **After a change.** `virtual_alloc`, `virtual_free`, `virtual_protect` and
  `mem_map` on `VmCpu` refresh the pages that are already mapped. A change made
  to `GuestMemory` without going through the engine is invisible to them.
- **Host memory.** Arenas are attached to the machine in 16 MiB windows
  (`hv_vm_map` per window) and detached when the arena dies. Arenas are
  identified by serial number, because `mmap` reuses addresses.
- **Windows.** The flat image window is 64 MiB at IPA 1 GiB; guest memory
  attaches through a 64 GiB physical window at IPA 2 GiB. `TCR_EL1.IPS` is 40-bit,
  so 64 GiB fits with room to spare and costs address space only until attached.
  An attach past the window fails with "the GuestMemory physical window is full",
  which is the real ceiling on guest memory.
- **Rights.** Read-only and `PAGE_NOACCESS` are enforced by the hardware. Execute
  rights are checked when code is translated, and every page of the translator's
  own half is mapped `XN` except the code cache.
- **Ordering.** The vCPU runs with x86 memory ordering (`ACTLR_EL1.EnTSO`), so
  stores are not reordered by the host CPU under code that assumes they are not.
  `FPCR.{AH,NEP}` supply x86 NaN rules and keep the upper half of scalar results.

Guest code runs at EL0. The translator's memory sits in the upper half of the
address space, `0xFFFF_8000_0000_0000` upward. A guest store there faults, with
an `EXIT_INVALID_ACCESS` naming the access width and direction; the code cache,
lookup table, vector areas and shadow stacks stay readable and executable.

## Threads

- One VM per process, one vCPU per guest thread, at most 64 (`hv::SLOTS`, which
  is what Hypervisor.framework allows on current Apple cores).
- Each vCPU owns its code cache (4 MiB, `CODE_STRIDE`), lookup table (2^16
  slots of 16 bytes, 1 MiB), vector area, `ymm` upper-half page, shadow stack
  (256 KiB less a guard page) and fallback interpreter. Translations are **not**
  shared between threads.
- Page tables and the mirror are shared, behind one mutex.
- A thread past the limit, or past what the host allows, runs interpreted on the
  same memory.
- A page-table change reaches another thread's TLB at that thread's next exit.
- A code flush reaches another thread the same way: the drop is published as a
  generation with the range that caused it, and each peer compares the generation
  at its next unit entry.

## Changed code

Translations are keyed by guest address, so invalidating them is dropping
entries. Four things drop them:

| Trigger | What is dropped |
| --- | --- |
| `FlushInstructionCache(addr, size)` | That range, or everything when `size == 0` |
| `VirtualFree` that succeeds | The freed span, read before the free forgets it |
| `VirtualProtect` that removes execute | The range, the same rule the JIT uses |
| A peer's drop | Everything that engine holds, at its next unit entry |

Dropping a range also clears the lookup slots that point into it, because a slot
that still reached a dropped translation would run words the engine no longer
owns. Two holes remain, and they are narrower than they were: a unit already
translated keeps any direct branch it compiled into a dropped address until that
unit itself is re-translated, and dropped words are not recycled, so a guest that
flushes in a loop grows the cache until it is recycled.

## Instruction coverage

The target is that nothing a guest runs reaches the interpreter. Two commands
answer the question:

| Command | Shows |
| --- | --- |
| `./scripts/vm.sh coverage <exe>...` | Static: forms in a binary's code that the interpreter would run and the translator refuses |
| `WIE_VM_STATS=1` | Dynamic: what a running guest actually sends to the interpreter, plus units, syncs, faults and slice exits |

What the current translator handles is wide: the general integer and SSE
families, MMX, AVX and AVX2 with the `ymm` upper halves, FMA, AES-NI, PCLMULQDQ,
SHA-256, and the x87 transcendentals (`fsin`, `fcos`, `fsincos`, `f2xm1`,
`fyl2x`, `fyl2xp1`, `fptan`, `fpatan`, `fscale`, `fprem`, `fprem1`, `fxtract`,
`fxam`, `fcmov*`). Earlier coverage reports predate the AVX, crypto and x87
lowerings, so re-run the two commands above before quoting a number.

Still routed to the interpreter by design:

- an atomic whose operand crosses a 16-byte boundary, at the price of one exit
  per occurrence;
- string instructions with a segment prefix.

**Missing from every backend**, so a guest that uses one stops: BCD
(`fbld`/`fbstp`), the x87 environment saves (`fnstenv`/`fldenv`/`fsave`/`frstor`),
and SHA-1 (`sha1*`; SHA-256 is translated). `cpuid` advertises accordingly: leaf
1 ECX `0x1E98_3203` (SSE3, SSSE3, SSE4.1, SSE4.2, POPCNT, PCLMULQDQ, AES, XSAVE,
OSXSAVE, AVX, FMA), leaf 7 EBX `0x128` (BMI1, AVX2, BMI2), SHA withheld, vendor
`GenuineIntel`, Haswell-class family and model, `xgetbv` XCR0 `0x7`.

That advertising is a performance decision, not a completeness one. A guest that
sees a feature bit picks a new code path, and every instruction on it that the
translator lacks leaves the VM for one interpreter step. `movntps` alone once took
DOOM Retro to about 1 fps. A bit is added only once the guest's time to frame 100
does not move with it.

Choices that differ from hardware:

- x87 computes in 64 bits. 80-bit loads and stores convert exactly.
- `MXCSR` is stored, and rounding mode is ignored.
- `popfq`/`pushfq` keep the arithmetic flags and `DF` only, not `AC` or `ID`.
- `rdtsc` is `cntvct_el0`, the host's monotonic counter at 24 MHz. The
  interpreter derives the same rate from the same `mach_timebase_info`, so the
  two agree on every difference; only the origin differs, by the vCPU's
  `vtimer_offset`.

## Known gaps

- **A unit's outgoing direct branches can outlive the target.** A translated unit
  keeps a direct branch into an address whose translation was later dropped, until
  the unit itself is re-translated. Correct code that calls `FlushInstructionCache`
  after every patch does not hit this; code that patches and forgets does.
- **A misaligned `lock` costs an exit each time**, and its interpreted form has
  not been verified atomic against translated atomics on other threads.
- **Flags that every later path overwrites can be stale** in an exception
  `CONTEXT`, because the shadow record is settled at stops, not per instruction.
- **No guest test resumes after a fault**, because `AddVectoredExceptionHandler`
  is not implemented on any backend.

## Testing

| Command | Checks |
| --- | --- |
| `./scripts/vm.sh check` | Translated code against iced from random states, the state left at a refused access, and written-out scenarios |
| `./scripts/vm.sh pe` | A real PE with its protections, fault retry, memory reuse |
| `./scripts/vm.sh compare` | Kernels against Rosetta 2 |
| `./scripts/vm.sh throughput` | iced against the VM on fixed guest work, host-timed |
| `micro-exes/out/mt_atomics.exe` | Atomics under three threads |

The harness has its own small run loop (`examples/vm/engine.rs`). It tests the
translator, not `VmCpu`: eviction, demand faults and fallbacks are exercised only
by running real guests. Knobs (`WIE_VM_STATS`, `WIE_VM_CACHE_WORDS`,
`WIE_VM_SEGMENTS`, `WIE_VM_GUARD`, `WIE_VM_WATCH`) are listed in
[RUNBOOK](RUNBOOK).

## Related pages

- [CPU and memory](cpu-and-memory) — `GuestMemory`, the page map, and the
  Cranelift JIT and iced interpreter backends that remain selectable.
- [Runtime](runtime) — the pump that calls `run_until_stop` and turns API stops
  into calls.
- [C++ exceptions](cpp-exceptions) — exception handling across the translation
  boundary.
- [PE loading](pe-loading) — the address space this backend runs in.
- [Next](next) — the open work, including what is left of the gaps above.
