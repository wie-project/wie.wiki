# Architecture

WIE runs 64-bit Windows user-mode programs on Apple Silicon macOS. Everything in the design follows from one constraint: the guest must never touch a host address it did not ask for, and no part of Windows may need to exist on the host.

## The three translation layers

1. **Image to memory** ([PE loading](pe-loading)). The PE64 file is parsed and laid out in a `MEM_IMAGE` arena. Every imported function gets an IAT slot rewritten to a fake virtual address in the `0x7000` range, so the loader never has to find or map a real DLL.

2. **x86-64 to ARM64** ([VM backend](vm), [CPU and memory](cpu-and-memory)). Hot blocks are translated to ARM64 and executed inside a Hypervisor.framework VM, which is the default backend (`WIE_CPU=vm`). A Cranelift JIT (`WIE_CPU=jit`) and an iced-x86 interpreter (`WIE_CPU=iced`) remain selectable; the JIT is also the fallback when the VM cannot open.

3. **Fake address to Rust handler** ([WinAPI handling](winapi-handling)). A call or jump to a fake address leaves guest code. The runtime decodes the dense API id from that address and calls the handler, which reads guest arguments through the memory model and returns.

Memory translation differs by engine. On the JIT and the interpreter, guest accesses soft-translate through region tables with software permission checks. On the VM, the hardware page tables do the translation and WIE keeps its own view in step.

## Crates

```mermaid
flowchart LR
    CLI["wie-cli<br/>bin: wie"] --> RT["wie-runtime"]
    CLI --> PE["wie-pe"]
    RT --> WAPI["wie-winapi"]
    RT --> CPU["wie-cpu"]
    RT --> PE
    WAPI --> CPU
    WAPI --> PE
    WAPI --> SM["safe-metal"]
    SM --> METAL["objc2-metal"]
```

| Crate | Role |
| --- | --- |
| `wie-pe` | PE64 parse and resource parsing: dialogs, menus, strings, icons |
| `wie-cpu` | The engine trait and its backends (Hypervisor VM, Cranelift JIT, iced interpreter), plus guest memory: mmap arenas, TLB, software page permissions |
| `wie-winapi` | Windows API handlers for KERNEL32, USER32, GDI32 and D3D9; guest heap, bottle VFS, SEH and MSVC C++ exception dispatch |
| `safe-metal` | Safe wrapper over `objc2-metal`: device, buffers, textures, pipelines, render targets. macOS only |
| `wie-runtime` | `RuntimeSession`: PE load, fake-API hooks, guest stubs, the run loop, threading |
| `wie-cli` | `inspect`, `run`, `trace`; the winit host, native dialogs, the presenter that publishes an `IOSurface` to Core Animation |

Two rules hold the graph in place. The CLI has no `wie-winapi` edge: host code reaches guest services through `wie_runtime::host`, the session's published surface, and never through the emulator's crate (ADR-0006, decision 3). Dependency direction is also machine-checked, because `./scripts/check.sh --only dep-direction` compares the real edges against `EXPECTED_EDGES` and fails on an unexpected one.

`safe-metal` exists so the renderer, the shader compiler and the presenter call Metal through safe Rust instead of hand-written `objc2` calls. It is the only crate that names a Metal binding directly.

## Reading order

The pages follow the path a guest takes, then the pieces that cut across it:

| Order | Page | Read it for |
| --- | --- | --- |
| 1 | [PE loading](pe-loading) | How a binary becomes guest memory, and how imports become fake addresses |
| 2 | [CPU and memory](cpu-and-memory) | The engine trait, the JIT, guest memory translation, permission checks |
| 3 | [VM backend](vm) | The default engine: translation inside Hypervisor.framework, threads, coverage, gaps |
| 4 | [WinAPI handling](winapi-handling) | One API call end to end, the dispatch table, the A/W split, heap, bottle VFS, SEH |
| 5 | [GUI](gui) | The window and control model, the repaint pipeline, native dialog bridges |
| 6 | [D3D9](d3d9) | The renderer, shader translation, state tracking, and the opt-in Metal path |
| 7 | [Runtime](runtime) | `RuntimeSession`, the run loop, guest stubs, the threading model |
| 8 | [C++ exceptions](cpp-exceptions) | Unwinding across the translation boundary |

Read 1 through 4 in order if you are new to the codebase. Pages 5 through 8 stand alone once the memory model and the fake-address dispatch are clear.

## Graphics stack

Two paths share one presenter, and both end as a Core Animation layer's `contents`:

| Path | Who draws | What the presenter does |
| --- | --- | --- |
| CPU, the default | GDI and the software D3D9 rasterizer write 0RGB pixels in host memory | Copies the frame into one of its own rotated `IOSurface`s and sets that surface as the layer's contents |
| Metal, opt-in with `WIE_D3D9=gpu` | The D3D9 renderer draws through `safe-metal` into an `IOSurface` of its own and publishes it once the command buffer's completion handler fires | Sets the published surface as the layer's contents, with no copy and no intervening texture |

On the Metal path, shader bytecode is translated to WGSL at create time, then to Metal Shading Language by naga, and compiled by `safe-metal`'s `Library`. The software renderer stays the reference: when a pipeline cannot be expressed on the GPU, the device falls back as a whole rather than per draw.

The presenter used to have a second backend that blitted through a `CAMetalLayer` drawable, selected by a `WIE_PRESENT` knob. Both are gone, because compositing the surface the guest already drew into is less work than copying it into a texture.

## Decisions and open work

Rejected alternatives and their reasons are in the [ADRs](ADRs). What is not implemented yet, with the measurements behind the priorities, is in [Next](next) and [Perf backlog](perf-backlog).
