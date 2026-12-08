# WinAPI handling (`wie-winapi`)

`wie-winapi` is where a Windows program meets macOS. It implements the OS-boundary Win32 surface in Rust (KERNEL32, NTDLL, USER32, GDI32, ADVAPI32, D3D9, OpenGL32, WinSock, WinINet, WinMM, DirectInput8 and hybrid fallbacks), plus the state those handlers share: the guest heap, the bottle filesystem, sync objects, [SEH](https://en.wikipedia.org/wiki/Microsoft-specific_exception_handling_mechanisms#Structured_Exception_Handling) and MSVC C++ exceptions, and the presentation state the GUI paints into. Standard user-mode libraries such as the C/C++ runtimes, COM/OLE, shell and common controls run as Wine 11.0 guest PE DLLs on top of this floor.

The question the crate answers is how a call to `HeapAlloc` reaches a Rust function without a Windows DLL ever existing. The loader rewrites every import to a virtual address in a reserved window, and WIE decodes the intended API from that address. The rest of this page follows that path.

## The fake-VA window

Every IAT slot in the guest image is rewritten to a VA inside `FAKE_API_BASE = 0x0000_7000_0000_0000`, a 4 MiB mapped window with a 16-byte stride. The runtime keeps a stop bitmap over the window; hitting a set bit stops the CPU and returns control to the session, which decodes the VA.

The encoding packs kind and payload into the low bits of the address itself: kind in bits 20-21, payload in bits 4-19, alignment in bits 0-3. Decoding is a shift and a mask, so there is no lookup table on the hot path.

```mermaid
flowchart LR
    A["guest: call [IAT slot]"] --> B["fake VA hit<br/>(stop bit set)"]
    B --> C["fake_va::decode, O(1)<br/>kind | payload"]
    C --> D{"kind"}
    D -->|Export(id)| E["dispatch_winapi_id<br/>(dense u16 match)"]
    D -->|Alias(id)| E
    D -->|Soft / Unresolved| F["soft table → UnsupportedApi"]
    D -->|Com{iface,method}| G["D3D9 vtable dispatch"]
    D -->|Special(u)| H["runtime trampolines<br/>(callback return / SEH continue)"]
    E --> I["handler → WinApiHandlerResult"]
    I --> J["return_from_win64_api<br/>RAX = value, RIP = popped return"]
```

Four kinds share the window. `Export` carries a dense `WinApiId`. `Soft` carries either an alias of a `WinApiId` or, above `0x8000`, an index into the unresolved soft table. `Com` carries an interface byte and a method byte, which is how [COM](https://en.wikipedia.org/wiki/Component_Object_Model) interfaces reach their handlers. `Special` names a runtime trampoline such as the WndProc return, the SEH continue, or the `DllMain` return. Because the guest's own `call` instruction reaches the handler, there is no string compare and no resolver on the hot path.

## One API call, end to end

```mermaid
sequenceDiagram
    participant G as guest code
    participant C as CpuEngine
    participant R as runtime session
    participant D as dispatch_winapi_id
    participant H as handler (e.g. kernel32)
    participant S as WinApiState

    G->>C: call [IAT] (fake VA)
    C-->>R: stop (hit bitmap)
    R->>D: decode → WinApiId
    D->>H: HandlerContext { engine, environment, state }
    H->>S: read/write state, guest memory
    H->>S: guest_struct views (zerocopy, layout-asserted)
    H-->>R: WinApiHandlerResult { return_address, return_value }
    R->>C: RAX = value; RIP = pop(guest stack)
    C-->>G: resume at caller's next instruction
```

Three conventions hold across every handler:

- `HandlerContext` bundles the CPU engine, the `WinApiEnvironment` holding image base, command line VA and heap handle, and `&mut WinApiState`. A handler gets everything from one place, so none of them reach for globals.
- Handlers never write registers. They return `WinApiHandlerResult { return_address, return_value }` and the runtime writes RAX and jumps. `return_from_win64_api` pops 8 bytes off the guest stack as the return address, which means a handler must not push anything there itself.
- Guest structs are read through typed zero-copy views whose layouts are checked against mingw constants at compile time. A wrong offset is a guest crash at best; `WIN32_FIND_DATA` once sent 7-Zip into infinite recursion.

## The dispatch table

`WinApiId` is a dense `#[repr(u16)]` enum: 484 variants spanning 516 discriminants, with 32 holes left where APIs were removed. The discriminant is the dispatch index.

Nobody maintains the table by hand. The `winapi_ids!` macro declares the whole dense surface once in `dispatch_table/decl.rs`, and emits the enum, the hot-path `dispatch_winapi_id` match, and the 485 `(library, export, id)` name rows from a single row each; the extra row is the `getdlgitem`/`getdlgitema` alias pair. A `const` block asserts all three counts, so drift fails the build rather than the guest. Adding a dense API is one row plus the handler, because the fake-VA encoding derives from the id through `encode_export`.

The soft, string-dispatched path is deliberately not single-source, because different DLLs need different things from it. Eight DLLs have the property that every export maps onto one `fn(&mut HandlerContext<'_>) -> Result<WinApiHandlerResult>`, and for those the rows are both the dispatch table and the export census: `soft_exports!` expands 140 rows across `shlwapi`, `winmm`, `ws2_32`, `setupapi`, `winhttp`, `imm32`, `msimg32` and `dinput`, so a name cannot be dispatched without being censused or the reverse.

The other DLLs keep the two lists by hand, each with its reason at the list. `kernel32` also accepts process APIs that are not censused, among them `CreateProcessA/W`, `OpenProcess` and the change-notification family; `user32` delegates to the `enum_caret`, `clipboard` and `raw_input` sub-dispatchers before its own arms. Adding a soft API therefore means the handler plus its row. Missing the row is a hard guest stop at `bail!("unsupported WinAPI call: …")` for a table-driven DLL, and for a hand-kept one it silently degrades `wie inspect` output.

`GetProcAddress`-resolvable APIs live in their own module. `PREPLANTED_SOFT_APIS` are stable-index soft slots whose order is [ABI](https://en.wikipedia.org/wiki/Application_binary_interface) and therefore append-only. The `Interlocked*` family has no handler at all; it resolves entirely through soft slots.

## Strings: the A/W split

| Path | Read, guest to host | Write, host to guest |
| --- | --- | --- |
| **A (ANSI)** | UTF-8 first, because mingw guests emit UTF-8 literals, then a strict WHATWG CP1252 decode | CP1252 encode, `?` for unmappable, matching the Windows ACP |
| **W (wide)** | UTF-16LE, lossy | UTF-16LE |

The A path is asymmetric on purpose: reads favour the UTF-8 that mingw toolchains actually emit, writes stay faithful to codepage 1252 the way Windows does. Anything that must round-trip belongs on the W path, and the GUI demo's dialog echo exists to exercise that contract. Reads stop at 4 KiB page boundaries, so an unmapped tail page cannot fail a valid prefix that happens to end mid-page.

## Guest heap

The guest heap uses 24 size classes from 16 to 65536 bytes with segregated free lists plus bump allocation from the guest arena, and keeps a `live` map so leaks are attributable. `alloc_coherent` and `free_coherent` hand the guest a host-allocated block it can fill with ordinary guest writes, which is what D3D9's `LockRect` needs. Three optional accelerators, `WIE_GUEST_HEAP`, `WIE_GUEST_IO` and `WIE_GUEST_MBWC`, rewire hot APIs to real guest code.

## Files: the bottle

Guest `C:\` maps to `{root}/drive_c/`, with the root from `WIE_ROOT` or `--root`. An optional `D:` bridge maps to `WIE_DRIVE_D`. The native Open and Save panels are the only boundary between the guest and your filesystem: a file you pick is mounted at a unique `Z:\pickN\…` path, deduplicated per host file, and read and written in place. Everything else fails closed, so symlink escapes and unmapped drives do not resolve.

A file-touching program without a bottle does not start: the CLI rejects it during preflight with an error naming the missing bottle, rather than letting the guest discover it halfway through a write.

## SEH and MSVC C++ EH

Win64 SEH dispatch is host-side except for the guest's actual handler bodies. The host walks a copy of the guest's `.pdata` function tables, runs unwind-map actions through guest trampolines, and CALLs MSVC catch funclets, because a funclet returns its continuation IP in RAX and jumping into it would leave `ret` popping garbage. The payload of `__CxxThrowException` is parsed host-side and catch frames are reconstructed. Per-TID pending state keeps concurrent throws from overwriting each other. The full walk from the compiler's `throw` down to the catch block is in [C++ exceptions](cpp-exceptions).

## State

`WinApiState` is the process-global bucket. Sub-state lives in a lazy `DllStateMap`: a fixed array of `Option<Box<dyn Any + Send>>` indexed by `DllId`, one slot per emulated DLL that carries state. That covers Console, Window, D3D9, Pthread, Gdi, Present, Clipboard, Registry, DragDrop, Ws2, Advapi32, Winmm, Wininet, Winhttp and DInput8. Access is an array index and a `TypeId` compare, reached through `get_or_init::<T>`. The array length derives from `DllId::COUNT`, so adding a variant is a compile error until every slot matches.

## Where the code lives

Paths are relative to `crates/wie-winapi/src/`.

| Concern | Path |
| --- | --- |
| Fake-VA encode and decode | `fake_va.rs` |
| Dense id enum, dispatch match, export names | `dispatch_table/decl.rs` |
| Soft-dispatched exports and the export census | `soft_dispatch.rs` |
| `GetProcAddress`-resolvable and preplanted slots | `dynamic_apis.rs` |
| `HandlerContext`, `WinApiState`, `DllStateMap` | `state/mod.rs` |
| `WinApiHandlerResult` | `kernel32/mod.rs` |
| Guest A/W string reads and writes | `guest_string.rs` |
| Guest heap size classes, `alloc_coherent` | `guest_heap.rs` |
| Bottle root and drive mapping | `bottle.rs` |
| SEH dispatch and MSVC C++ EH | `seh.rs`, `msvc_eh.rs` |

## Gotchas

- `WIE_GUEST_HEAP`, `WIE_GUEST_IO` and `WIE_GUEST_MBWC` rewiring is IAT-only, and the in-guest stub code has to exist in the guest image.
- The D3D9 COM vtable encoding preserves unknown interface bytes, so an unimplemented extension gets a trace name instead of a panic.

## Related pages

- [PE loading](pe-loading): how the imports become these fake addresses in the first place.
- [Runtime](runtime): the session and the pump that turns a CPU stop into a handler call.
- [GUI](gui): what the USER32 and GDI32 handlers paint into.
- [D3D9](d3d9): the COM interface this page's dispatch feeds.
- [C++ exceptions](cpp-exceptions): the SEH walk in full.
- [Missing WinAPI handlers](missing-winapi-handlers): what is still absent, and how to check.
