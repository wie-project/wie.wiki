# WinAPI handling (`wie-winapi`)

`wie-winapi` is where a Windows program meets macOS. It reimplements the surface a guest actually imports (KERNEL32, USER32, GDI32, D3D9, UCRT and friends) in Rust, plus the state those handlers share: the guest heap, the bottle filesystem, sync objects, SEH and MSVC C++ exceptions, and the presentation state the GUI paints into.

The design question the crate answers is: how does a call to `HeapAlloc` reach a Rust function without a Windows DLL ever existing? The answer is that the loader rewrites every import to a virtual address in a reserved window, and WIE decodes the intended API from that address. The rest of this page follows that path.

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

Four kinds share the window (`FakeVa` in `fake_va.rs`): `Export` carries a dense `WinApiId`; `Soft` carries either an alias of a `WinApiId` or, above `0x8000`, an index into the unresolved soft table; `Com` carries an interface byte and a method byte; `Special` names a runtime trampoline such as the WndProc return, the SEH continue, or the `DllMain` return. Because the guest's own `call` instruction reaches the handler, there is no string compare and no resolver on the hot path.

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

- `HandlerContext` bundles the CPU engine, the `WinApiEnvironment` (image base, command line VA, heap handle), and `&mut WinApiState`. A handler gets everything from one place, so none of them reach for globals.
- Handlers never write registers. They return `WinApiHandlerResult { return_address, return_value }` and the runtime writes RAX and jumps. `return_from_win64_api` pops 8 bytes off the guest stack as the return address, which means a handler must not push anything there itself.
- Guest structs are read through typed zero-copy views (`zerocopy::KnownLayout`) whose layouts are checked against mingw constants at compile time. A wrong offset is a guest crash at best; `WIN32_FIND_DATA` once sent 7-Zip into infinite recursion.

## The dispatch table

`WinApiId` is a dense `#[repr(u16)]` enum: 484 variants spanning 516 discriminants, with 32 holes left where APIs were removed. The discriminant is the dispatch index.

Nobody maintains the table by hand. `dispatch_table/decl.rs` declares the whole dense surface once through the `winapi_ids!` macro, which emits the enum, the hot-path `dispatch_winapi_id` match, and the 485 `(library, export, id)` name rows from a single row each (the extra row is the `getdlgitem`/`getdlgitema` alias pair). A `const` block asserts all three counts, so drift fails the build rather than the guest. Adding a dense API is one row plus the handler; the fake-VA encoding derives from the id through `encode_export`, so registration is not a separate step.

The soft, string-dispatched path is deliberately not single-source, because different DLLs need different things from it. Eight DLLs have the property that every export maps onto one `fn(&mut HandlerContext<'_>) -> Result<WinApiHandlerResult>`, and for those the rows are both the dispatch table and the export census: `soft_exports!` in `soft_dispatch.rs` expands 136 rows across `shlwapi`, `winmm`, `ws2_32`, `setupapi`, `winhttp`, `imm32`, `msimg32` and `dinput`, so a name cannot be dispatched without being censused or the reverse.

The other DLLs keep the two lists by hand, each with its reason at the list. `kernel32` also accepts process APIs (`CreateProcessA/W`, `OpenProcess`, the change-notification family) that are not censused; `user32` delegates to the `enum_caret`, `clipboard` and `raw_input` sub-dispatchers before its own arms. Adding a soft API therefore means the handler plus its row: missing the row is a hard guest stop at `bail!("unsupported WinAPI call: …")` for a table-driven DLL, and for a hand-kept one it silently degrades `wie inspect` output.

`GetProcAddress`-resolvable APIs live in `dynamic_apis.rs`. `PREPLANTED_SOFT_APIS` are stable-index soft slots whose order is ABI and therefore append-only. The `Interlocked*` family has no handler at all; it resolves entirely through soft slots.

## Strings: the A/W split

| Path | Read (guest to host) | Write (host to guest) |
| --- | --- | --- |
| **A (ANSI)** | UTF-8 first (mingw guests emit UTF-8 literals), then a strict WHATWG CP1252 decode | CP1252 encode, `?` for unmappable (Windows ACP behaviour) |
| **W (wide)** | UTF-16LE, lossy | UTF-16LE |

The A path is asymmetric on purpose: reads favour the UTF-8 that mingw toolchains actually emit, writes stay faithful to codepage 1252 the way Windows does. Anything that must round-trip belongs on the W path, and the GUI demo's dialog echo exists to exercise that contract.

## Guest heap

The guest heap uses 24 size classes from 16 to 65536 bytes with segregated free lists plus bump allocation from the guest arena, and keeps a `live` map so leaks are attributable. `alloc_coherent` and `free_coherent` hand the guest a host-allocated block it can fill with ordinary guest writes, which is what D3D9's `LockRect` needs. Optional accelerators (`WIE_GUEST_HEAP`, `WIE_GUEST_IO`, `WIE_GUEST_MBWC`) rewire hot APIs to real guest code.

## Files: the bottle

Guest `C:\` maps to `{root}/drive_c/`, with the root from `WIE_ROOT` or `--root`. An optional `D:` bridge maps to `WIE_DRIVE_D`. The native Open and Save panels are the only boundary between the guest and your filesystem: a file you pick is mounted at a unique `Z:\pickN\…` path, deduplicated per host file, and read and written in place. Everything else fails closed, so symlink escapes and unmapped drives do not resolve.

A file-touching program without a bottle does not start: the CLI rejects it during preflight with an error naming the missing bottle, rather than letting the guest discover it halfway through a write.

## SEH and MSVC C++ EH

Win64 SEH dispatch is host-side except for the guest's actual handler bodies. The host walks a copy of the guest's `.pdata` function tables, runs unwind-map actions through guest trampolines, and, the surprising part, CALLs MSVC catch funclets, because a funclet returns its continuation IP in RAX and jumping into it would leave `ret` popping garbage. `msvc_eh.rs` parses `__CxxThrowException` payloads and reconstructs catch frames. Per-TID pending state keeps concurrent throws from overwriting each other.

The full walk from the compiler's `throw` down to the catch block is in [C++ exceptions](cpp-exceptions).

## State

`WinApiState` is the process-global bucket. Sub-state lives in a lazy `DllStateMap`: a fixed array of `Option<Box<dyn Any + Send>>` indexed by `DllId`, one slot per emulated DLL that carries state (Console, Window, D3D9, Pthread, Gdi, Present, Clipboard, Registry, DragDrop, Ws2, Advapi32, Winmm, Wininet, Winhttp, DInput8). Access is an array index and a `TypeId` compare, reached through `get_or_init::<T>`. The array length derives from `DllId::COUNT`, so adding a variant is a compile error until every slot matches.

## Gotchas

- The fake-VA window is the IAT. There is no separate resolver on the hot path.
- `WIE_GUEST_HEAP`, `WIE_GUEST_IO` and `WIE_GUEST_MBWC` rewiring is IAT-only, and the in-guest stub code has to exist in the guest image.
- Page-safe string reads stop at 4 KiB page boundaries, so an unmapped tail page cannot fail a valid prefix that happens to end mid-page.
- The D3D9 COM vtable encoding preserves unknown interface bytes, so an unimplemented extension gets a trace name instead of a panic.

## Related pages

- [PE loading](pe-loading): how the imports become these fake addresses in the first place.
- [Runtime](runtime): the session and the pump that turns a CPU stop into a handler call.
- [GUI](gui): what the USER32 and GDI32 handlers paint into.
- [D3D9](d3d9): the COM interface this page's dispatch feeds.
- [C++ exceptions](cpp-exceptions): the SEH walk in full.
- [Missing WinAPI handlers](missing-winapi-handlers): what is still absent, and how to check.
