# Next: what is missing

The open work on WIE's default VM backend. What already exists is in [Status](status) and [VM backend](vm); the WinAPI gaps are in [Missing WinAPI handlers](missing-winapi-handlers).

In one line: the VM still has correctness holes around self-modifying code and atomics, every backend is missing some x87 and SIMD instructions, and only one real game is verified end to end.

## VM backend: correctness

- Changed code is noticed per thread, with two holes left. `VirtualFree`, a `VirtualProtect` that takes execute away, and `FlushInstructionCache` drop the translations of the range they name; a generation counter makes a peer drop all of its own at its next unit entry. A unit already translated keeps any direct branch it compiled into a dropped address until it is re-translated, and the dropped words are not recycled, so a guest that flushes in a loop grows the cache until `recycle`.
- The interpreted form of a misaligned `lock` is not verified atomic against translated atomics on other threads.
- `MXCSR` rounding is ignored. `popfq` drops `AC` and `ID`.
- Flags that every later path overwrites can be stale in an exception `CONTEXT`.

## Missing from every backend

A guest that uses one of these stops.

- x87 BCD and environment saves: `fsave`/`frstor`, `fbld`/`fbstp`. The VM already translates x87 transcendentals, MMX, AVX/AVX2/FMA, AES-NI, PCLMULQDQ and SHA-256; SHA-1 remains missing.
- In the C library, the `double` siblings `fmin`, `fmax` and `sqrt` of `fminf`/`sqrtf`, and `log10`, which reads its argument from RCX instead of XMM0.
- `AddVectoredExceptionHandler`. No guest test resumes after a fault.

## Verification

- One game is verified on the VM, the rest are not. DOOM Retro runs at ~50 fps in a real window under `--gui` and Ctrl+C stops it cleanly; see [DOOM Retro performance](perf-doom).
- In-process tests run on the JIT. Only the signed `wie` binary can open the VM, so `cargo nextest` test binaries fall back. The micro-suite is the VM's end-to-end gate, and CI runners without a hypervisor fall back too.
- The harness has its own run loop, so eviction, demand faults and fallbacks in `VmCpu` are exercised only by running guests.

## Host and GUI

- A guest `SetWindowTextW` or `WM_SETTEXT` after the window exists never reaches the macOS title bar. `crates/wie-winapi/src/user32/window/text.rs` writes the guest's `window.title` and requests a paint, but `PresentState`'s `windows_rev` does not move, so the host's `reconcile_windows` never re-reads it and the title keeps the caption the window was created with. [Architecture](Architecture) covers the identity rules around it.
- Two shapes would close it. Host-only polling has `crates/wie-cli/src/gui/app.rs` take a per-frame or throttled `GuestHandle::guest_top_level_windows()` snapshot, keep the last caption per `hwnd`, and call `Window::set_title` when one changes; it touches `app.rs` alone, but pays a state lock and a `Vec<(u64, String, i32, i32)>` allocation on the present path. A revision hook bumps a caption revision from `SetWindowText` and the `WM_SETTEXT` dispatch arm in the same `text.rs`, publishes it through the present state and surfaces it on `GuestHandle` in `crates/wie-runtime/src/session/window/mod.rs` with `crates/wie-runtime/src/session/mod.rs`, so `app.rs` reacts only when the revision moves; it is cheaper per frame, but it edits `wie-winapi` and `wie-runtime`, which the app-identity lane does not own.

## Performance and limits

Where the time actually goes in two real guests, with the ranked fixes, is in [Where time goes](where-time-goes).

- Translations are not shared between threads: measured at 2566 units per worker on `mt_stress`, 0.06 ms each engine, and 565 units / 29.6 ms on a 7-Zip compress. The duplicate work a shared cache would remove is about 1% of those runs, so re-measure before building it.
- A misaligned atomic costs an exit each time.
- MMX, and string instructions with a segment prefix, are interpreted.
- `WIE_RUNTIME_PROFILE` has no VM counters; `WIE_VM_STATS=1` is separate.
- `call`/`ret` runs at about 1.5x Rosetta 2, the price of a verified shadow stack. A translated unit already branches straight into any unit it knows, so unit-to-unit chaining lives in the translator, not the host loop; what remains per entry is the exits that need the host: translate, interpret, fault.
- Limits: 64 vCPUs, with further threads interpreted, and 2 GiB of attached guest memory.

## The gate

`check.sh` passes every step, and `cargo clippy --workspace --all-targets -D warnings` reports nothing. The perf step skips itself on a loaded host, so read its own line rather than assuming it measured.

## Later

- Retire the Cranelift JIT once the VM covers CI and the test binaries.
- Reuse Wine or DXMT components for the WinAPI and graphics surface.
- 32-bit guests, after a stable version.
