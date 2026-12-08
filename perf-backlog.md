# Perf backlog: where time goes, what to make faster

VM backend only, `WIE_CPU` unset, release build, Apple M3, 2026-11-29. Every number below was
measured on this tree; the reproduction commands are at the bottom. [JIT](https://en.wikipedia.org/wiki/Just-in-time_compilation)
and iced comparison runs are deliberately out of scope.

Notepad and DOOM Retro have their own page in [Where time goes](where-time-goes), which also carries
the deeper story on three items shared with this list: the uninterruptible exit-less loop (§8),
per-thread translation sharing (§7), and call/ret, whose `ret`-sentinel fault storm is the *mismatch*
path behind this list's steady-state `chain_hops` number (§8).

## Key takeaways

- **Real guests are already compute-shaped.** 91-97 % of wall is guest execution inside
  `hv_vcpu_run`, translation compile is ~0.7 %, and fallback exits are zero. On `h -scrcsha256` that
  is 1.93 s of wall for 512 MiB.
- **Pure-loop throughput is at the floor.** The `long_loop` body runs at native parity: 0.0955 s
  in-run against 0.09 s for an equivalent native `-O1` loop.
- **Micro guests pay for everything around the guest.** About 50 of them run at 2.7-4.5 ms, and
  70-87 % of that wall is `init_ms` at ~2.4-2.7 ms.
- **The remaining levers are boundaries, threads, handlers and start-up**, not translation.
- **Most of this list has landed.** [Landed since the sweep](#landed-since-the-sweep) has each fix and
  the measurement that closed it; §1-§10 keep the reasoning and whatever is still open.

## Landed since the sweep

The Notepad-profile fixes came first; the perf-backlog items landed after are marked LANDED in the
list. Everything in this table is committed on `feat/vm-translator`.

| Fix | Where | Effect |
| --- | --- | --- |
| Presenter wake gate counted re-takes as drains | `present/mod.rs`, `ef078b3` | typed-character publish→wake 200-270 ms on 2 of 5 characters → median 0.13 ms, none over 50 ms |
| Host facts filled under the WinAPI lock | `host_facts.rs`, `HostParkReason::Sleep`, `e27fbff` | `presenter_max_ms` 88-136 → 0.08-0.49; GUI init pays the prefetch, cold ~199 ms and warm ~26-29 ms |
| Heap and shadow-map frame walk answered in O(1) | `5d96b84` | `heap-map` and `shadow-map` 0.44 → 0.01 ms each; ~0.9 ms off every run's init |
| Misaligned locked RMW run on the host | `ae6606c`, `a380472` | `mt_atomics` fallback steps 9375 → 0, hv runs 9378 → 3128 per worker; aligned locked RMW was already lowered to LSE atomics, only the misaligned form ever fell back |
| `ipa_of` window scan replaced by a BTreeMap | `a36040a` | O(#windows) per page → O(log n) |
| Peer invalidation scoped to changed ranges | `d06dd6e` | a peer's code drop no longer discards the whole translation cache, against DOOM's 21 full drops in 12 s |
| `ret` sentinel tested inline instead of by faulting | `60c4ae4` | `cpp_threads` shadow-guard faults 27 → 0, and the 40 %-of-exits storm loses its round trip |
| Worker engines reported in the profile | `328c9ba` | `mt_stress`'s hidden ~20 ms is visible as `workers: … busy_ms≈17-22` |
| Intern before clone on the API stop path | `39d6f42` | charged and soft stops stop allocating on the hit path |
| `pe-file-read` split from soft-API preplant, stat-then-fill read | `a77febe` | phase 0.23 → 0.04 ms on `crt_hello`, 0.29 → 0.14 ms on `7za` |
| ReadFile and WriteFile hold the open-file borrow across the call | `888e6a1` | 7z hash `readfile` handler 73 → 66 ms; per-call hash lookups 4 → 3 and 5 → 2 |
| Font metrics cache | `5d5506f` | repeat `EnumFontFamiliesExW` in one process costs 0 ms on pass 2; the once-per-process micro is unchanged by design |
| Focus read from the mirror | `7aaed1e` | key, wheel and raw-input handlers no longer take the WinAPI state lock for focus |
| Spare-buffer pool for present hand-backs | `f8a34db` | no per-frame `vec![0; n]` alloc and memset when the host holds the previous frame |
| `vm:` counters in the `WIE_RUNTIME_PROFILE` report | `320e56a` | VM boundary counters no longer need `WIE_VM_STATS=1`; `run_ns` stays gated, see `VmStats` |
| Slice deadlines in translated code, `arm_slice` | vCPU virtual timer | an exit-less loop is interruptible again: Ctrl+C on a `for(;;){}` guest lands in **0.13 s** instead of needing `kill -9`; `long_loop` unchanged at ~109 ms over 2 slices. It also got DOOM Retro its first frame, see [Where time goes](where-time-goes) |
| Adaptive acquisition of the shared WinAPI lock, `lock_timed` | `mt_runtime.rs` | `mt_stress` lock wait **9.84 → 0.83-1.11 ms**, wall **26.9 → 19-20 ms** over 5 runs, presenter wait unchanged at 0.00 |
| Headless link line behind a `gui` cargo feature | `a4452f8`, reverted 2026-12-07 | headless `otool -L` 16 frameworks → 3, `wie --help` −1.1 ms. Reverted: WIE always ships the GUI, so the feature and the headless build were removed |

### Skipped or rejected, with the reason

| Item | Why |
| --- | --- |
| Bridge removal for a *forwarded* control | the round trip is the guest's own subclass proc, 336 `CallWindowProcW` calls per 20 typed characters; skipping it saves ~24 µs a message and drops guest code, rejected with numbers and pinned by `9119ec2` |
| Loopback `connect` at 8-15 ms | a native C repro of the identical sequence costs the same, being the first successful same-process connect per process on macOS; pre-warm measured no win and a warm thread can hang in `connect()` |
| wgpu `TextureView` and `CommandEncoder` reuse | `CommandEncoder::finish` consumes the encoder and wgpu-core builds a fresh texture per `get_current_texture`, see `078c970` |
| Unit-to-unit chaining, SHA-NI/AVX translation, GL rasterizer SIMD | real projects rather than fixes; they stay open below, chaining with the measurement that showed it is already in the translator |

The first two landed fixes move cost rather than delete it, which is why §2 matters: the init budget
grew by the font, language and name prefetch, and every small guest waits for it.

## Where the time goes

Full sweep of every runnable micro-exe under `WIE_RUNTIME_PROFILE=1`, 3 reps and the median, plus
`WIE_VM_STATS=1`, plus two 7-Zip workloads for the one real guest profiled here.

### Micro guests, by what bounds them

| Bucket | Guests | Where the wall goes |
| --- | --- | --- |
| Emu-bound | `long_loop` 105 ms at 98 % emu, `rep_lengths` 11 ms at 78 %, `chain_hops` 13.7 ms at 81 % | inside one long `hv_vcpu_run` |
| Init-bound | ~50 guests at 2.7-4.5 ms | **70-87 % of wall is `init_ms`** at ~2.4-2.7 ms, emu only 0.3-1.2 ms |
| Handler-bound | `font_enum` 26 ms, `ws2_echo` 16.3 ms, `gl_quad` 15.1 ms | one host API call each: 21 ms, 11 ms, 9.5 ms |
| Thread-bound | `mt_stress` 24.8 ms, `mt_atomics` 17.9 ms, `mt_contention` 8 ms | idle residency, lock wait, many small runs |
| Exceptions | `cpp_*` ~8 ms each | 54-61 % emu, 120-130 host stops each |

### Real guests: 7-Zip under `--drive-d`

| Workload | wall | emu | handlers | VM internals |
| --- | ---: | ---: | ---: | --- |
| `h -scrcsha256` 512 MiB | 1.93 s | 91.2 % | 168 ms, 16385 `ReadFile` calls at ~10 µs | 37493 runs; 250 units = 13.4 ms compile; 0 fallbacks; 11 faults |
| `a -mx1` 64 MiB random | 4.72 s | 96.5 % | 162 ms: `WriteFile` 107 ms over 1391 calls, `memcpy` 25 ms over 31270 | 59388 runs; 565 units = 29.6 ms; 0 fallbacks; 34 faults; 8 cache evictions |

For real guests the VM is already compute-shaped; for micro guests the cost is process spawn plus
runtime init. The remaining levers are boundaries, threads, handlers and start-up.

## The list

Ordered by expected impact. Each item gives evidence, then where it lives, then direction.

### 1. Headless runs load the GUI world: ~7 ms of pure spawn tax per run

**LANDED `a4452f8`, cheaper than estimated.**

`./target/release/wie --help` took ~7 ms wall on the GUI-linked binary, against ~4.9 ms for a
libSystem-only floor binary, so the unique tax was ~2-4 ms. The dlopen shim was wrong twice over: the
AppKit call sites are objc2-based rather than manual `extern "C"`, and the frameworks enter the link
line through winit, muda, rfd and wgpu's own `#[link]` attributes.

What landed was a `gui` feature gating the windowed subtree and the native panel bridges, reverted
2026-12-07: WIE does not exist without its GUI. Measured on this macOS 26 build, where dyld preloads
~600 images including Metal into *every* process and our link only forced ~40: `otool -L` 16
frameworks → 3, `wie --help` 7.76 → 6.68 ms (−14 %), `crt_hello` wall 10.19 → 9.24 ms. The ~4.7 ms
exec plus dyld floor dominates, so the per-spawn win was ~1 ms.

### 2. `init_ms` ≈ 2.5 ms: the micro-suite's second-biggest cost

Per-run mean of `init_phases` over the sweep, 67 runs:

| phase | ms | Where | Fix direction |
| --- | ---: | --- | --- |
| `backend-open` | 0.62 | `Vm::bring_up`, `hv.rs` | hv VM create, vCPU bring-up and sysreg. Nothing to pool across processes, but the upper-memory assertions and per-slot setup can go lazy |
| `heap-map` | 0.50 → **0.01** | `memory.rs`, `mem/arena.rs` | **LANDED `5d96b84`.** Wasted on `sync_host_protect`'s fast-path check, which walked **every 16 KiB host frame** of the 512 MiB span, 32768 iterations, to prove nothing was tightened. An arena with an empty `host_prot` cache never had a frame tightened, so the walk is skipped per arena; one holding a tightened frame still gets the exact per-frame walk |
| `shadow-map` | 0.49 → **0.01** | same region | same fix |
| `pe-file-read` | 0.40 → **0.04** | `read_pe_bytes` | **LANDED `a77febe`.** The phase timer had started before the 156-row soft-API preplant, and the read swapped `std::fs::read`'s grow-and-shrink for a stat-then-fill read. The preplant now reports as its own `soft-api-preplant` phase at 0.12-0.20 ms, the remaining lever |
| `vfs-wad-stage` | 0.20 | staging copy | one staging copy per run |
| `seed-skeleton` | 0.17 | guest seed skeleton | guest skeleton writes |
| `stub-planting+accelerators` | 0.16 | in-guest stubs | in-guest stub planting |
| `host-facts` | **0.00 console, 25.5-29.2 GUI** | `host_facts.rs` | the font scan, UI-language probe and host names, prefetched here by `e27fbff` instead of under the WinAPI lock. Gated on the guest importing a GUI library, so a console guest pays nothing and a GUI guest pays mid-handler what it always paid, before anything can block behind it |

The heap and shadow maps plus the PE read are ~1.4 ms of the ~2.5 ms, so reaching ≤1 ms init doubles
the perceived speed of every small guest. `host-facts` is a different kind of line: GUI-only,
once-per-process, and not in the 2.5 ms console mean.

### 3. VM fallback exits cost ~1.3 µs each, and `lock inc [mem]` was the only one left

**Diagnosed and landed `ae6606c`.**

`WIE_VM_STATS` showed `mt_atomics` with every fallback instruction an `Inc_rm32`, 3125 per thread,
over 9378 hv runs at 1.3-2.4 µs each. Every other guest in the sweep: 0 steps.

The follow-up rewrote the premise: **aligned** locked RMWs were already lowered to LSE atomics by the
translator in `rmw.rs` and `general.rs`. The 9375 steps were the fixture's *misaligned* `lock incl G_SPLIT` at offset 14, which faults the LSE alignment check and falls back to one iced step per
instruction, 3 hv runs plus ~40 register FFI calls each. LDXR/STXR cannot express a misaligned atomic
either, since exclusives fault on misalignment too, so the fix is the host-assisted exit: the engine
decodes the faulting instruction and runs the locked integer RMW on the host under the memory write
lock, flags emitted in the translator's conventions. Steps 9375 → **0**, hv runs 9378 → 3128 per
worker, only the alignment fault's ~4 µs svc round trip left. `rmw_emulated` counts them in the
report.

### 4. Host-stop boundary: 120-132 stops dominate exception and CRT micros

`cpp_*` micros take ~120-130 host stops each at 4.5-4.9 ms emu, and `ucrt_coverage` takes 132. Each
stop pays save, restore, dispatch and re-entry at the measured 0.9-2 µs. Two directions: fast-path
more frequent CRT APIs through the in-guest stub and accelerator lane, where `WIE_GUEST_HEAP`,
`WIE_GUEST_IO` and `WIE_GUEST_MBWC` are already the pattern, and shave the boundary constant with
fewer register spills per exit and cached dispatch state.

### 5. `EnumFontFamiliesExW` costs 21 ms in a single call

**Cache landed `5d5506f`.**

`font_enum` spends 82 % of wall inside one handler. `enumerate.rs` walks every system family and calls
`enum_family_metrics` per family in `gdi32/font_system.rs`, opening the face through `with_face_data`
and computing ~95 glyph advances each. The landed cache, `ENUM_FAMILY_METRICS`, is keyed by canonical
family name and its value is fully determined by the read-only fontdb at this lane's fixed selection,
so it cannot go stale; negative results are cached too. Repeat enumeration in one process is free,
which is the real-app case, while the once-per-process micro keeps paying pass 1 by definition.

Still open for the first-call cost: parallelize the per-family metric pass, since the families are
independent, and defer metrics until the guest asks for `ENUMTEXTMETRIC` fields, because many callers
only want the LOGFONT name list.

### 6. Loopback `connect` at 11 ms, `WriteFile` at 76 µs, `ReadFile` at 10 µs per call

- `ws2_echo` spends 68 % of wall in **one** `connect` to an already-listening 127.0.0.1 socket, a
  plain `TcpStream::connect` in `ws2_32.rs`. Native is <1 ms. Investigate the socket options the
  handler sets, `WSAStartup` side effects, and the listener's creation path.
- 7z hash makes 16385 `ReadFile` calls over 512 MiB. The per-call String clones named here originally
  are stale: `OpenGuestFile.path` and `host_path` have been `Arc` since `035e46d`, and
  `cached_streams` already stored `Arc<Mutex<File>>`. What remained was 4 `open_files` hash lookups
  for ReadFile and 5 for WriteFile, plus cursor sync. **Fixed** in `888e6a1` by holding the open-file
  borrow across the call and merging WriteFile's probes into one lookup, taking the `readfile` handler
  total from ~73 ms to ~66 ms. Re-measure before attributing more to this path; handler totals move
  ~2× run to run on this host.
- 7z compress makes 1391 `WriteFile` calls at 76 µs, 107 ms or 2.3 %. Cursor write-back is part of the
  held borrow now, so the remaining cost is the host write itself. Write-behind cursor updates are the
  next lever if it matters.

### 7. Thread lifecycle: unattributed worker time, lock wait, vCPU churn

`mt_stress` with 4 workers and 512 handler calls each: wall 23.7 ms but only 0.5 ms accounted in the
primary engine. `idle_residency_ms=20.6` hides the workers, `winapi_lock_wait: guest_ms=6.87` is
contention on the shared WinAPI lock, and 10292 hv runs at 0.94 µs are the worker-side boundary churn.

- **Worker engines in the report** — **LANDED `328c9ba`**: `WorkerTimeStats` rides the worker hooks
  and the report gains a `workers: emu_ms=… handler_ms=… park_ms=… stops=… busy_ms=…` line, showing
  `busy_ms≈17-22` on `mt_stress`. Per-engine walls overlap, and the line says so.
- **The shared WinAPI mutex — landed, and the measurement inverted the direction.** Parking was
  already what the wait did, since `std::sync::Mutex` parks a contended acquisition in the kernel, and
  that is why 2048 dispatches across four workers cost **9.84 ms of wait and 19.6 ms of system time**:
  a park and wake pair is several syscalls, and a handler holds the lock for microseconds with
  `guest_max_ms=0.032`. `lock_timed` in `mt_runtime.rs` now spins 128 `spin_loop` hints, `LOCK_SPIN`,
  before parking, so a microsecond hold is absorbed without leaving the caller's quantum and a long
  hold still parks. On `mt_stress` over five runs: lock wait **9.84 → 0.83-1.11 ms**, wall
  **26.9 → 19-20 ms**, `presenter_ms` unchanged at 0.000. The guest critical-section park was measured
  the other way and left alone: parking outright takes `mt_contention` from 6.8 to 8.2 ms median,
  worse than `CsWaitQueue::park_brief`'s 14 yields and 1 ms condvar timeout, because those holds are
  longer than a spin can cover.
- **Per-thread translation units are not shared — measured, still open, not yet worth sharing.** Per
  engine `WIE_VM_STATS` on `mt_stress` shows each of the four workers translating 2566-2567 units in
  **0.05-0.08 ms**, so the ~7700 duplicate translations a machine-wide cache would remove are ~0.2 ms
  of a 20 ms run; 7z `a` is 565 units over 29.6 ms of 4.72 s, 0.6 %. The mechanics are known:
  `VmShared` already owns the address window, and a unit's words differ per slot in exactly two
  literal-pool constants, the lookup table base and the shadow-stack top. The fix stays a
  copy-with-relocations step *when* a guest shows the cap.

### 8. Known VM constants worth attacking

From `next.md`, now with numbers. On the last two bullets [Where time goes](where-time-goes) has the
mechanism-level evidence from DOOM Retro: the `ret` sentinel miss is a hypervisor round trip per
occurrence at 40 % of that guest's exits, and the uninterruptible loop is why a 12-second profile
needed `kill -9`.

- **call/ret at ~25 ns per hop**: `chain_hops` does 400k hops in ~10 ms, about 1.5× Rosetta, with the
  verified shadow stack. A fast path for the common leaf-function epilogue and prologue shapes, or
  shadow-stack batching. The *mismatch* half is **LANDED `60c4ae4`**: the spent-stack case no longer
  faults, leaving only the steady-state cost.
- **Misaligned atomics cost an exit each** — **LANDED `ae6606c`**, host-run instead of interpreted;
  the remaining cost is the alignment fault's svc round trip itself.
- **An exit-less loop cannot be interrupted** — **LANDED**: the vCPU's virtual timer is armed per leg
  by `Vm::arm_slice` under `WIE_VM_PREEMPT`, and its activation ends the run as `Exit::Slice` with the
  vCPU parked on the next instruction. A `for(;;){}` guest now takes Ctrl+C in 0.13 s and dumps its
  profile, 21 slices in 1.05 s at one per 50 ms leg, and `WIE_VM_PREEMPT=0` restores the old hang.
  `long_loop` is unchanged at ~109 ms, so the arming costs nothing measurable. The slice is a
  wall-clock deadline, not an instruction count: it bounds how *long* guest code runs between exits,
  not how much.
- **MMX and segment-prefixed string ops are interpreted.** With 0 fallback steps across the whole
  sweep after `ae6606c` these are rare; leave them until a real guest hits them.
- **2 GiB attach window and 64 vCPU slots.** Capacity, not speed, today.

### 9. Software-GL rasterizer: 9.5 ms in six `glEnd` calls

`gl_quad`'s handler time is 73 % of wall and `glEnd` alone is 9.47 ms, in the immediate-mode software
rasterizer in `opengl32`. Direction: SIMD per-span rasterization, tile-parallel fill, and vertex
batching across `glBegin` and `glEnd` instead of a per-primitive flush. It also matters for the D3D9
software renderer, which shares the rasterization story.

### 10. Minor, measured

- `ipa_of`'s linear scan in `mirror.rs` — **LANDED `a36040a`**: `attached` is a host-range `BTreeMap`
  with O(log n) lookup.
- CPUID does not advertise SHA-NI or AVX, because nothing translates them: the leaf-7 return is all
  zeros, so 7-Zip never takes a SHA path. Guest SHA-256 already runs at native *scalar* parity,
  294 MB/s guest against 306 MB/s native scalar on the same 512 MiB, so advertising SHA-NI without
  translating it would be a cliff. The headline "10×" is not reachable per instruction:
  - **The ARM crypto extensions are present**, `hw.optional.arm.FEAT_SHA256` = 1 on this M3, and two of
    the seven x86 instructions map 1:1: `sha256msg1` is `sha256su0`, `sha1msg2` is dword-reverse then
    `sha1su1` then reverse, and `sha1nexte` is `sha1h` plus `ins` plus `add`.
  - **The round instructions do not.** ARM's `sha256h` and `sha256h2` do *four* SHA-256 rounds each on
    packed `(A,B,C,D)` and `(E,F,G,H)`, while x86's `sha256rnds2` does *two* and reads the message from
    `XMM0` implicitly. Lane-wise emulation is ~25-30 NEON ops per two rounds, scalar parity rather than
    a win. The win needs *pair fusion* over the guest's `sha256rnds2 xmm1,xmm0` then
    `sha256rnds2 xmm0,xmm1`, a new translator mechanism rather than an instruction arm. AVX is worse:
    no 256-bit register file exists, and every dispatcher gates AVX on `XGETBV`, which no backend
    implements.
  - `exec/` has no SHA arm either, with the instructions absent from *both* backends and from the
    differential oracle. Land interpreter arms first, since they are the oracle, then the translated
    pair, then measure `7za h -scrcsha256` before the CPUID bit goes on.
- `WIE_RUNTIME_PROFILE` had no VM counters — **LANDED `320e56a`**: a `vm:` line carries
  runs, units, steps, faults, guard-faults and instructions, with `run_ns` still `WIE_VM_STATS`-gated
  in `VmStats`.
- `mtime`-style noise: `dir_watch`'s 213 ms wall is the fixture's own `Sleep(200)` in
  `micro-exes/dir_watch/main.c`, not emulator cost. Ignore it in sweeps.

## Reproducing

```bash
cargo build -p wie-cli --release
# per-guest profile, medians of 3:
WIE_RUNTIME_PROFILE=1 ./target/release/wie run micro-exes/out/<guest>.exe
# VM boundary and fallback breakdown:
WIE_VM_STATS=1 ./target/release/wie run micro-exes/out/mt_atomics.exe
# real guest; the max-api default is 2000 charged stops, raise it:
WIE_RUNTIME_PROFILE=1 WIE_VM_STATS=1 ./target/release/wie run real_exes/7za.exe \
  --max-api 400000000 --drive-d <corpus> -- h -scrcsha256 D:\rnd\r0.bin
```

The original profiling round kept scratch in `/tmp/wie-prof/`, since cleaned; the commands above
regenerate everything. The 7z corpus is `dd if=/dev/urandom of=<corpus>/rnd/r0.bin bs=1m count=512`.

## Related pages

- [Where time goes](where-time-goes): Notepad and DOOM Retro, the two real guests this sweep does not
  cover.
- [DOOM Retro performance](perf-doom): the frame-rate push against the same VM.
- [VM backend](vm): the translator, the exit path and the slice machinery.
- [Status](status): capability matrix and headline numbers.
