# How WIE works

You have a Windows `.exe`. It contains machine code written for an Intel-style processor and calls into libraries that only exist on Windows. You are holding a Mac with an ARM processor and no Windows anywhere on it. WIE makes that file run, and this page explains the trick.

You do not need emulator experience to follow it. If you have read [Getting started](Getting-Started), you have already watched the result; this is the same story from the inside.

## The three problems, and the one idea

Running a Windows program on a Mac means solving three separate problems:

1. **The instruction set.** x86-64 code cannot execute on an ARM64 processor.
2. **The operating system.** The program calls `ReadFile`, `CreateWindowExW`, `GetMessageW`. Those functions are part of Windows, and Windows is not installed.
3. **The environment.** The program expects a `C:` drive, a desktop, a printer, a registry.

The first problem has standard answers: translate the code, or emulate the processor instruction by instruction. The second and third are where most projects reach for Wine, and Wine solves them by reimplementing the Windows DLLs as Unix programs.

WIE takes a different route, and the whole design follows from one decision: **the guest's addresses are not host addresses, and the emulator owns every one of them.**

Nothing about the program's view of the world comes from macOS. Its `C:` drive is a directory the emulator interprets. Its windows are records in the emulator's own window model. Its calls to `ReadFile` never reach a library, because the call site was rewritten before the program started.

That rewrite is the idea. The rest of this page follows it.

## The lifetime of one program

Take `notepad.exe`, the `katahiromz/RNotepad` build that [Getting started](Getting-Started) fetches. Everything below happens between you pressing Enter on `wie run --gui real_exes/notepad.exe` and a window appearing.

### 1. The loader reads the file and rewrites it

A Windows executable is a PE file: a header, a table of sections, and an import table naming the DLLs and functions it wants. On Windows, the OS maps the file into memory and patches the import table with the real addresses of `CreateWindowExW`, `ReadFile`, `TextOutW`.

WIE does the patching itself, and it patches those slots with addresses that belong to no DLL at all. Every import lands in one reserved window of the guest address space:

```text
0x0000_7000_0000_0000 .. 0x0000_7000_0040_0000    4 MiB, 16-byte stride
```

The address is not an opaque handle. It encodes what it stands for, in its own bits: two kind bits, sixteen payload bits, four alignment bits. Read the low bits of the slot and you know which API the program is calling.

This is what lets WIE exist without Windows. The loader never has to find a real `kernel32.dll`, because the program will never call one. It calls an address that WIE chose, and WIE is listening there.

The loader also derives each section's memory protection from the COFF flags, leaves gaps `NOACCESS`, and marks the headers read-only, so the guest's later `VirtualQuery` calls get answers that match what Windows would say. [PE loading](pe-loading) follows the whole pipeline.

### 2. Memory becomes a real address space, not a simulation

Now the program has an address space, and the processor has to run code in it.

The older approach, and the one WIE shipped first, is a software memory map: guest memory lives in host arenas, and before every guest load or store the emulator computes a host address from the guest one. Sticky page, TLB probe, region pin, permission check. Every access pays for it, because a guest address is a number the hardware knows nothing about.

The default engine now deletes that work. It creates a machine through Hypervisor.framework, gives the guest EL0 execution, and hands the guest's page tables to the hardware as the machine's own stage-1 tables. A guest address is then the address the hardware reads. One x86 access becomes one ARM64 load or store, and the MMU does the permission check that the software map used to do in the middle of the hot path.

The consequences reach further than speed:

- A protection violation arrives as a hardware fault, not as a decision the emulator makes and then has to report convincingly.
- The guest cannot reach the translator's own memory, because that half of the address space is unmapped from EL0 except for the three regions the guest genuinely needs.
- A fallback out of translated code costs microseconds rather than a software emulation loop.

`WIE_CPU=vm` is the default on Apple silicon. If the VM cannot open, WIE warns and runs the Cranelift JIT instead; an explicit `WIE_CPU=vm` fails rather than switching behind your back, so a bisect never silently changes engine. [VM backend](vm) covers the machine, the page-table mirroring and the translator's layout.

### 3. Hot code becomes ARM64, cold code is interpreted

x86-64 has to become ARM64 somehow. WIE translates blocks as they become hot, and it has two ways of doing it:

- Hot blocks are lowered to ARM64 by the translator in `wie-cpu/src/a64/`, and the VM executes the result directly. Most instructions map to one or two ARM64 instructions: SSE arithmetic onto NEON, the x87 stack onto its own lowered sequences, AES-NI onto ARMv8's crypto extensions.
- Cold, rarely executed or awkward code steps through the iced-x86 interpreter instead. Paying a translation cost for a block that runs once is worse than decoding it in place.

Between two translated blocks, the live guest registers stay in native registers, so a chain of blocks does not spill and reload its state at every boundary. The registers are only written back to the guest context when the translator genuinely needs them: a dispatcher miss, a host stop, or self-modifying code. That hand-off is the reason tight loops come close to native speed while the code around them stays correct.

Translation is where the interesting bugs live, so it is also where the tests concentrate: a parity check runs the same guest instructions through two engines and compares registers and memory. [CPU and memory](cpu-and-memory) covers the engine trait and the JIT; [VM backend](vm) covers the ARM64 translator.

### 4. A Windows API call leaves the guest

Sooner or later the program calls one of those rewritten import slots. The guest executes a `call` to, say, `0x0000_7000_0000_03c0`, and the address is inside the reserved window, so the engine stops and hands control back to the runtime session.

Decoding is a shift and a mask, then a dense `u16` match:

```text
guest:  call [IAT slot]            -> fake VA
engine: stop, report the address
runtime: kind = Export, id = 98    -> WinApiId::Kernel32Readfile
runtime: dispatch_winapi_id(id)    -> kernel32::handle_read_file(ctx)
```

The handler is an ordinary Rust function. It gets a `HandlerContext` holding the CPU engine, the environment (image base, command line) and `&mut WinApiState`, and it does the work: reads guest arguments through the typed memory model, touches the bottle, fills a guest buffer.

One convention holds everywhere: **handlers do not write registers.** A handler returns `WinApiHandlerResult { return_address, return_value }`, and the runtime pops the guest's return address and jumps. RAX gets the return value because the runtime puts it there, not because the handler reached into a register file. That split is what keeps several hundred handlers testable in isolation.

There are 484 dense API ids in the dispatch table, plus a soft, string-dispatched path for the libraries where a name-to-function table is the honest structure. Adding an API is one row in a macro plus one function. [WinAPI handling](winapi-handling) shows the dispatch table, the ANSI/wide string contract, the guest heap and the SEH walk.

### 5. Files come from the bottle, windows come from a model

`ReadFile` on `C:\notes.txt` resolves inside the bottle: `C:\` is `~/Library/Application Support/WIE/bottle/drive_c/`. Anything outside the bottle fails closed unless you picked it in a native Open panel, in which case it is mounted at a unique `Z:\pickN\...` path and edited in place. There is no path where a guest string becomes an arbitrary host path.

`CreateWindowExW` and the GDI text calls are equally self-contained. USER32 and GDI32 handlers build `WindowRecord` entries in WIE's own window model: handle, parent, style, client rect, text, control kind, window procedure. Draws fill a per-window surface, which is a plain `Vec<u32>` of 0RGB pixels.

The point is that the guest's GUI is modelled, not borrowed. Windows are records, painting is memory writes, and the macOS window is a consumer of the result.

### 6. Pixels reach your screen through Core Animation

A paint does not draw to the screen. It marks a window invalidated and bumps the top-level window's content revision. At the idle boundary, the synthesizer queues a `WM_PAINT` for the first invalidated window, the control or window procedure paints into the top-level surface, and the surface is published as a frame.

The host side then does one job: it takes the published frame and makes it the `contents` of a Core Animation layer. On the CPU path the presenter copies the frame into one of its own rotated `IOSurface`s. On the Metal path (`WIE_D3D9=gpu`) the D3D9 renderer draws into an `IOSurface` and publishes it once the command buffer completes, with no copy and no intervening texture. Both paths go through `safe-metal`, the one crate that names a Metal binding.

There is no `wgpu` in this picture and no `CAMetalLayer` drawable. Those were tried and removed: compositing the surface the guest already drew into is less work than copying it into a texture. [GUI](gui) covers the repaint pipeline and the native dialog bridges; [D3D9](d3d9) covers the renderer and the shader path.

## The whole trip on one diagram

```mermaid
sequenceDiagram
    autonumber
    participant U as you
    participant CLI as wie-cli
    participant PE as wie-pe
    participant VM as wie-cpu (Hypervisor VM)
    participant RT as wie-runtime
    participant WA as wie-winapi
    participant OS as macOS

    U->>CLI: wie run --gui notepad.exe
    CLI->>PE: parse PE64, map sections
    PE-->>CLI: image + IAT slots
    CLI->>PE: rewrite each import
    PE-->>CLI: fake VAs in 0x7000_0000_0000 window
    CLI->>VM: create machine, mirror guest page tables
    CLI->>RT: RuntimeSession::new_with_options
    RT->>WA: build WinApiState, map bottle
    RT->>VM: run_until_stop(entry)
    VM->>VM: lower x86-64 block to ARM64, execute
    Note over VM: guest calls [IAT slot]<br/>address inside the fake window
    VM-->>RT: stop, report the fake VA
    RT->>RT: decode kind + id (shift, mask)
    RT->>WA: dispatch_winapi_id, run the handler
    WA->>WA: read guest args, touch bottle
    WA-->>RT: WinApiHandlerResult
    RT->>VM: RAX = value, RIP = pop(stack)
    Note over WA: GDI paint fills a Surface
    WA->>RT: Publish, becoming a SurfaceFrame
    RT->>CLI: wake callback
    CLI->>OS: layer.contents = IOSurface
    OS-->>U: window on screen
```

Read it as three loops nested inside each other: the guest executes translated ARM64 until it hits a fake address; the runtime handles one API call and resumes it; the host drains whatever was published and puts one frame on screen. Everything else in this wiki is detail inside one of those three.

## Where each step is explained

| Step | Page | What you get there |
| --- | --- | --- |
| Load the image, rewrite imports | [PE loading](pe-loading) | The load pipeline, the fake-VA encoding, section protections |
| Run code, translate blocks | [VM backend](vm), [CPU and memory](cpu-and-memory) | The Hypervisor machine, the ARM64 translator, the engine trait, the JIT and interpreter |
| Turn a stop into a handler call | [Runtime](runtime) | `RuntimeSession`, the run loop, guest stubs, threading |
| The API surface itself | [WinAPI handling](winapi-handling) | Dispatch table, string contract, heap, bottle VFS, SEH |
| Windows, controls, dialogs | [GUI](gui) | Window model, repaint pipeline, native panels |
| Drawing and shaders | [D3D9](d3d9) | Software rasterizer, shader translation, the Metal path |
| Exceptions across the boundary | [C++ exceptions](cpp-exceptions) | The `.pdata` walk, funclets, MSVC catch frames |

## What this design does not do

Honesty about the edges saves you a wasted afternoon:

- **32-bit guests are out of scope.** The engine is x86-64 only.
- **D3D9 is the weak spot.** 61 of 119 `IDirect3DDevice9` methods are implemented, about 51%. Shader model 2.0 works with flow control; anything past that falls back or fails.
- **The WinAPI surface is deliberately incomplete.** Many handlers are stubs that return success and do nothing. A guest that depends on one behaves strangely rather than crashing, which is worse. [Missing WinAPI handlers](missing-winapi-handlers) lists what is missing and what is deliberate.
- **This is not a compatibility layer for everything.** Full Windows compatibility is not a goal; running real classic applications with real behaviour is.

Current capability, measured performance and the roadmap live in [Status](status) and [Next](next). If you would rather read the code than the explanation, [Contributing guide](Contributing-Guide) has the map and the inner loop.
