# Glossary

The vocabulary this project uses in code, in issues and in the rest of the wiki. Where a word is a term of art with a specific meaning here, the table gives that meaning rather than the general one. Terms are grouped by what you are doing when you meet them, and alphabetical inside a group.

## Running a program

| Term | Meaning | Where |
| --- | --- | --- |
| **Bottle** | The directory that stands in for a Windows install. Guest `C:\` is `{root}/drive_c/` inside it. The default root is `~/Library/Application Support/WIE/bottle/`, created on demand. | [WinAPI handling](winapi-handling) |
| **Guest DLLs** | The 96 unmodified Wine 11.0 PE system DLLs WIE provides (C/C++/OpenMP/ATL runtimes, COM/OLE, shell, common controls/dialogs, 2D imaging/text, crypto/trust, XML/scripting, system utilities, input/multimedia). Fetched on first use into `~/Library/Caches/WIE/guest-dlls/<release>`. They run as guest code, not as host code. | [Getting started](Getting-Started) |
| **Host stop** | The moment the guest reaches an address the emulator watches, so control returns to the runtime. Every Windows API call is a host stop. `--max-api` caps how many a run may make. | [Runtime](runtime) |
| **Micro-exe** | One small Windows program in `micro-exes/`, built to exercise one area such as heap, threads, GDI or a dialog, and asserted by the test suite. About ninety of them. | [Testing](TESTING) |
| **Named bottle** | A bottle created with `wie bottle create <name>`, living under `~/Library/Application Support/WIE/bottles/<name>/`. Keeps separate programs and files apart without repeating `--root`. | [Runbook](RUNBOOK) |
| **Real exe** | A third-party Windows program fetched into `real_exes/` by `scripts/fetch.sh`: Notepad, 7-Zip, DOOM Retro. Gitignored, built or downloaded once. | [Testing](TESTING) |
| **`Z:\pickN\`** | The mount point handed to a file you chose in a native Open or Save panel. The file is read and written in place, outside the bottle, and only because you picked it. | [WinAPI handling](winapi-handling) |

## Inside the emulator

| Term | Meaning | Where |
| --- | --- | --- |
| **CpuEngine** | The trait the runtime drives to run guest code. Three implementations: the Hypervisor VM, default on Apple silicon; the Cranelift JIT; the iced-x86 interpreter. | [CPU and memory](cpu-and-memory) |
| **Cranelift JIT** | The backend that compiles guest blocks inside the host process, at `WIE_CPU=jit`. Also the automatic fallback when the VM cannot open. | [CPU and memory](cpu-and-memory) |
| **Direct register hand-off** | Keeping live guest registers in native registers across a block-to-block transition, spilling only on a dispatcher miss, a host stop or self-modifying code. | [VM backend](vm) |
| **Fake VA** | A reserved guest address that stands for an imported API. All of them live in a 4 MiB window at `0x0000_7000_0000_0000` with a 16-byte stride, and the low bits encode which API it is. | [PE loading](pe-loading) |
| **Hypervisor.framework** | Apple's framework for running code at EL0 under a hypervisor. WIE's default backend builds a machine with it and hands the guest's page tables to the hardware. | [VM backend](vm) |
| **iced-x86** | The x86-64 decoder WIE uses for two jobs: interpreting cold blocks at `WIE_CPU=iced`, and stepping through code too awkward to translate. | [CPU and memory](cpu-and-memory) |
| **Quantum** | The slice of guest execution the runtime grants before it regains control. A stop ends a quantum early; the budget ends it otherwise. | [Runtime](runtime) |
| **Stop bitmap** | One bit per 16-byte slot over the fake-VA window, so a backend can ask "is this address an API?" with a single bit test instead of a lookup. | [WinAPI handling](winapi-handling) |
| **Soft-translate** | Computing a host address from a guest address on every access, through region tables and software permission checks. What the JIT and interpreter do, and what the VM removes. | [CPU and memory](cpu-and-memory) |

## Windows structures

| Term | Meaning | Where |
| --- | --- | --- |
| **`.pdata`** | The PE section holding the function table Windows uses to unwind a stack. WIE walks a copy of it on the host, then runs the guest's handlers through trampolines. | [C++ exceptions](cpp-exceptions) |
| **Funclet** | A compiler-generated out-of-line fragment of an MSVC `catch` or `finally` block. It returns its continuation address in RAX, so WIE calls it rather than jumping into it. | [C++ exceptions](cpp-exceptions) |
| **IAT** | [Import Address Table](https://en.wikipedia.org/wiki/Portable_Executable#Import_table). The per-import slots the loader fills with function addresses. In WIE every one of them is rewritten to a fake VA, which is why no DLL needs to exist. | [PE loading](pe-loading) |
| **PE64** | The 64-bit Windows [executable format](https://en.wikipedia.org/wiki/Portable_Executable): headers, a section table, an import table, resources. The only format WIE loads. 32-bit PE is out of scope. | [PE loading](pe-loading) |
| **RVA** | Relative Virtual Address. An offset from the image base, the unit everything in a PE header uses. WIE converts an RVA to a file offset using the mapped span, which is the Windows loader's rule. | [PE loading](pe-loading) |
| **SEH** | [Structured Exception Handling](https://en.wikipedia.org/wiki/Microsoft-specific_exception_handling_mechanisms#Structured_Exception_Handling), the Windows mechanism behind access-violation handlers and `__try`/`__except`. Dispatch is host-side in WIE; only the handler bodies are guest code. | [C++ exceptions](cpp-exceptions) |
| **TEB and PEB** | The [Thread Environment Block](https://en.wikipedia.org/wiki/Win32_Thread_Information_Block) and [Process Environment Block](https://en.wikipedia.org/wiki/Process_Environment_Block), the per-thread and per-process structures Windows keeps behind the `gs` and `fs` segment bases. WIE bootstraps a TEB with a stack base, a self pointer and a last-error slot before entry. | [Runtime](runtime) |
| **WinApiId** | The dense `#[repr(u16)]` identifier of one implemented API. 484 variants spanning 516 discriminants. The discriminant is the dispatch index, and the fake-VA encoding derives from it. | [WinAPI handling](winapi-handling) |
| **Wine PE DLL** | A DLL WIE does not reimplement: Wine 11.0's own PE build runs as guest code, and only its OS-boundary imports become host handlers. WIE pins 96 of them in `guest-dlls/wine/`, covering runtimes, COM/OLE, shell/UI, imaging/text, crypto, XML/scripting, utilities and input/multimedia. | [Status](status#2-supported-dlls) |

## Presentation

Five of these words name one pipeline: a guest `Paint` fills a `Surface`, a `Publish` turns part of it into a `Frame`, and the host `Present`s that frame on screen. The rest are the per-frame costs the pipeline must avoid, `Allocation` and `Copy`; the hint the frame carries, `Dirty region`; and the rule that stops publishes queueing up, `Vblank coalescing`.

| Term | Meaning | Where |
| --- | --- | --- |
| **Allocation** | Any host allocation after the present path reaches steady state, measured from the first publish once `generation` stabilises. Counted because a per-frame allocation is a per-frame cost. | [Where time goes](where-time-goes) |
| **Copy** | Pixel bytes duplicated outside `Paint`. A `Publish` must move or swap, never copy, or the frame pays twice for the same pixels. | [Where time goes](where-time-goes) |
| **Dirty region** | The union of writes to a surface since its last publish, carried on the frame as a hint. Empty means the whole surface. | [GUI](gui) |
| **Frame** | The unit the host presents: 0RGB `pixels` plus a region and a background colour. | [GUI](gui) |
| **Paint** | A guest GDI or D3D9 write into a surface: `fill_rect_surface`, `blit_frame`, a rasterized triangle. | [GUI](gui) |
| **Present** | The host step that puts a published frame on screen by making an `IOSurface` the Core Animation layer's contents. Once per frame at most. | [GUI](gui) |
| **Publish** | Turning a surface, or a slice of one, into the current frame for a window, so the host has something to take at the next present. | [GUI](gui) |
| **Surface** | A window's scratch pixel buffer, `width × height` of 0RGB `u32`, that accumulates paints before a publish. | [GUI](gui) |
| **Vblank coalescing** | Latest-wins behaviour per window: several publishes between two presents collapse into one frame over the union of their regions. | [GUI](gui) |

## Host layer

| Term | Meaning | Where |
| --- | --- | --- |
| **IOSurface** | A macOS buffer that both a renderer and the window server can use without a copy into another texture. Both presentation paths end as one, set as a layer's contents. | [GUI](gui) |
| **Layer presenter** | The host object that takes the current frame and sets it as a Core Animation layer's contents, rotating through its own surfaces on the CPU path. | [GUI](gui) |
| **`RuntimeSession`** | The runtime object owning everything between "the PE is loaded" and "the guest exited": engine, WinAPI state, message queue, guest stubs and the pump. | [Runtime](runtime) |
| **`safe-metal`** | The crate wrapping Metal behind safe Rust: device, buffers, textures, pipelines, render targets. The only crate that names a Metal binding. macOS only. | [Architecture](Architecture) |
| **winit** | The window and event-loop library the host uses. It owns the loop, the menu bar and the redraw requests; it draws nothing itself. | [GUI](gui) |

## Working on the code

| Term | Meaning | Where |
| --- | --- | --- |
| **Deep reach** | Code in `wie-runtime` reaching past `wie_winapi::port` into a `wie-winapi` module or `WinApiState` field directly. Blocked by the port boundary check, which needs a one-line exception to allow. | [ADRs](ADRs) |
| **Inner loop** | The edit, build, test cycle, always in the debug profile: `target/debug/wie` and `run-micro-suite.sh --debug`. Release is reserved for performance measurement and the final gate. | [Contributing guide](Contributing-Guide) |
| **Parallel sweep** | `./scripts/run-micro-suite.sh all --debug -j N`: every micro-exe at once, each in its own temporary bottle. The default way to run them; serial runs are for debugging one exe. | [Testing](TESTING) |
| **Port boundary** | The rule that `wie-runtime` uses `wie_winapi::port` and nothing else, checked mechanically by `./scripts/check.sh --only winapi-port`. | [ADRs](ADRs) |
| **Pre-PR gate** | `./scripts/check.sh`: policy checks, formatting, clippy, fixtures, tests, the micro-suite, the entitlement and the performance budget. | [Contributing guide](Contributing-Guide) |
| **Stub** | A handler that accepts its input, returns success and does nothing. Enough for engine bring-up, not enough for a program that depends on the result. | [Missing WinAPI handlers](missing-winapi-handlers) |

## Related

- [How WIE works](How-WIE-Works) for the story these terms belong to.
- [Architecture](Architecture) for the crate-by-crate version.
- [CONTEXT.md](https://github.com/wie-project/wie/blob/main/CONTEXT.md) in the repository for the presentation vocabulary as the code defines it.
