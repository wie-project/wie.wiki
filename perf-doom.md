# DOOM Retro performance

DOOM Retro runs in a real macOS window at around **50 fps** on WIE's default Hypervisor.framework VM backend (`WIE_CPU=vm`) on Apple Silicon.

## Why DOOM Retro drove the move from JIT to VM

DOOM Retro was the workload that made the ceiling of the pure Cranelift JIT obvious. On the software-MMU JIT, every guest memory load and store goes through software address translation, region-table lookups, and permission checks, and cold or complex blocks pay compile latency before they ever run hot. For short console utilities that overhead is tolerable; for a real frame-paced game touching software framebuffers, WAD assets, and audio/input loops every frame, the JIT spent too much of its frame budget translating addresses and compiling blocks instead of running game code.

Moving execution into Apple's Hypervisor.framework VM (`WIE_CPU=vm`) removed that bottleneck at the root:

- **Hardware address translation:** guest virtual addresses translate through the VM's stage-2 page tables instead of software region lookups on every load and store.
- **Direct ARM64 translation:** guest x86-64 units lower straight to ARM64 and chain unit-to-unit inside the VM, exiting to the host only on uncached blocks, WinAPI calls, faults, or the 10 ms preemption slice.
- **In-guest virtual clock:** guest time advances inside the VM without trapping to the host on every timer check, so SDL2's frame pacing loop stays responsive.
- **Guest-side heap fast path:** small allocations stay in guest memory rather than bouncing through host WinAPI handlers on every frame.
- **Zero-copy Core Animation presentation:** frames land directly in rotated `IOSurface`-backed `CALayer` contents with no `wgpu` swapchain overhead.

Together, those architectural changes lifted DOOM Retro from an early unplayable JIT/VM bring-up to a steady ~50 fps on Apple Silicon.

## Running DOOM Retro

Fetch DOOM Retro and Freedoom once, then run in a dedicated bottle:

```bash
./scripts/fetch.sh doomretro
./scripts/fetch.sh freedoom
./target/release/wie run --gui real_exes/doomretro/doomretro.exe -- -iwad real_exes/freedoom/freedoom2.wad
```

To profile a run, set `WIE_RUNTIME_PROFILE=1` and `WIE_VM_STATS=1`:

```bash
WIE_RUNTIME_PROFILE=1 WIE_VM_STATS=1 \
  ./target/release/wie run --gui real_exes/doomretro/doomretro.exe -- -iwad real_exes/freedoom/freedoom2.wad
```

## Related pages

- [VM backend](vm): how the Hypervisor.framework translator and stage-2 page tables work.
- [CPU and memory](cpu-and-memory): how the VM compares to the selectable Cranelift JIT and iced-x86 interpreter.
- [Where time goes](where-time-goes): historical 2026-11-29 VM baseline profile for Notepad and DOOM Retro.
- [Perf backlog](perf-backlog): cross-workload performance measurements and open optimizations.
- [Status](status): current headline numbers across workloads.
