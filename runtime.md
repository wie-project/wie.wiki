# The runtime session (`wie-runtime`)

**Where this fits.** Loading built the address space and a backend runs it, but a guest does not run
itself. Something has to own the process: seed the stack and the
[TEB](https://en.wikipedia.org/wiki/Win32_Thread_Information_Block), plant stubs for cheap APIs,
dispatch fake-address stops, and decide when the guest is waiting rather than running.

```
PE loading -> VM backend / CPU and memory -> Runtime -> WinAPI handling
```

`RuntimeSession` owns everything between "the PE is loaded" and "the guest exited": the CPU
engine, the WinAPI state, the message queue, the guest stubs, and the pump that turns CPU stops
into API calls. [WinAPI handling](winapi-handling) covers the handlers.

## Session creation

A guest asking Windows for its heap, command line or TEB expects answers before `main`, so creation
is ordered: backend, memory the guest will query, its stubs, then the identity the CRT reads.
`new_with_options` reports each step as an `init_phases:` line. Nothing is precompiled, not even the
entry point, which on `crt_hello` was entered once and cost 14 of 472 retired instructions.

```mermaid
flowchart TD
    A["soft-api-preplant<br/>GetProcAddress soft indices"] --> B["pe-file-read + pe-parse-identity<br/>one read, one parse, shared Arc"]
    B --> C["backend-open<br/>VmCpu (default), JitCpu or IcedCpu"]
    C --> D["image-map + image-load-imports<br/>RWX MEM_IMAGE arena, IAT slots to fake VAs"]
    D --> E["image-protects<br/>gaps NOACCESS, headers RO, sections COFF-derived"]
    E --> F["stub-planting+accelerators<br/>x86 stub bodies + stop bitmap"]
    F --> G["runtime-hooks<br/>fake VA window + Arc&lt;[u8]&gt; bitmap"]
    G --> H["stack-map<br/>guest stack, seed RSP"]
    H --> I["teb+env-addrs<br/>TEB, PEB, identity strings"]
    I --> J["heap-map + shadow-map + resource-map<br/>regions registered"]
    J --> K["winapi-state + session<br/>WinApiState::for_session"]
```

### Fixed guest layout

`RuntimeMemoryLayout` is the one place these addresses live, checked pairwise at compile time
(overlap, overflow, page alignment) and again at session start against the loaded image.

| Region | VA | Purpose |
| --- | --- | --- |
| Fake API window, fast API stub | `0x0000_7000_0000_0000` (4 MiB), `0x0000_7000_0040_0000` | fake import targets with their dense kind/payload encoding; shared `ret` stub for void synchronisation APIs |
| Guest I/O code, table, FLS | `0x0000_7000_0040_1000` (8 KiB), `0x0000_7000_0040_3000`, `0x0000_7000_0040_5000` | accelerated file I/O helpers, open-file handle table, `u64[GUEST_FLS_SLOT_COUNT]` |
| Heap control, Heap and MBWC code | `0x0000_7000_0040_6000`, `0x0000_7000_0040_7000`, `0x0000_7000_0040_8000` | bump pointer and freelist heads, `HeapAlloc` and `MultiByteToWideChar` helpers |
| Stub data, clock table, worker TEB pool | `0x0000_7000_0040_9000`, `0x0000_7000_0040_B000`, `0x0000_7000_0040_C000` | metrics, syscolors, cwd blob and planted dialog bodies; a host-refreshed 6 × `u64`; 64 TEB pages, one per worker, reused after exit |
| Process heap, heap shadow | `0x0000_0001_6000_0000` (512 MiB, `WIE_PROCESS_HEAP_MB` overrides), shadow at heap base + 1 GiB | guest heap, and a shadow that tolerates high 32-bit tagged heap-metadata accesses |
| File content mirror | `0x0000_0001_5000_0000`, 64 MiB | `CreateFile` byte ranges readable as guest VAs |
| Guest stack, env page, resource blob | `0x0000_0000_2000_0000` (8 MiB), `0x0000_0000_3000_0000`, `0x0000_0000_6400_0000` (64 KiB) | primary stack; command line, module path, environment; fake resources |
| TEB, PEB | `wie_cpu::GS_BASE` (two pages), `0x0000_0000_7EFD_2000` | `LastError`, `TlsSlots`, `ReservedForOle`; [PEB](https://en.wikipedia.org/wiki/Process_Environment_Block) at +0, `PEB_LDR_DATA` at +0x800, parameters at +0x900 |

Two tuning scalars live here as well, and both are measured rather than guessed:

| Scalar | Value | Meaning |
| --- | --- | --- |
| `instruction_budget` | 20,000,000 | guest instructions between fake API hooks |
| `no_hook_slice_limit` | 4096 | consecutive no-hook slices before the run is called runaway, about 82 G instructions |

The slice limit answers "when is a guest hung". The heaviest legitimate no-hook run is LZMA at
`-mx9` (84 slices), until DOOM Retro's start-up needed 603 for its translucency tables. 4096 keeps
an order of magnitude of headroom while stopping a spin in about two minutes of JIT time;
`WIE_RUNTIME_PROFILE` prints the peak as `no_hook: slices_max=`. An adaptive cap was rejected: it
widens only after a long run has survived, and the fatal run comes first.

## The run loop (the pump)

Every backend stop lands in the pump, which decides what it meant: the whole WinAPI seam.

```mermaid
sequenceDiagram
    participant Host as pump (run_until_stop)
    participant CPU as CpuEngine
    participant API as dispatch (WinApiId)
    participant Guest as guest code

    loop every quantum
        Host->>CPU: run_until_stop(begin, budget, fake range)
        CPU->>Guest: execute (translated, JIT or iced)
        alt RIP hits a fake VA (stop bit set)
            CPU-->>Host: stop (hook.address)
            Host->>Host: resolve_fake_api_at (O(1) dense decode)
            alt callback return trampoline
                Host->>Host: complete_guest_callback
            else SEH continue trampoline
                Host->>Host: continue_pending
            else ExitProcess
                Host->>Host: process_dying = true, break
            else regular API
                Host->>API: HandlerContext to handler
                API-->>Host: WinApiControlSignal
                alt WaitingForMessage (queue empty)
                    Host->>Host: drain_pending_publishes + reconcile_and_publish
                    Host-->>Host: break, yield to host event loop
                else GuestCallbackRequested
                    Host->>CPU: begin_guest_callback (trampoline frame)
                else HostPark
                    Host->>Host: drop the WinAPI lock, wait, write RAX
                end
            end
        else budget exhausted
            CPU-->>Host: continue with the next slice
        end
    end
```

Every API stop pays: bit test, fake VA decode, `HandlerContext`, handler, `return_from_win64_api`.

### The idle boundary

`WaitingForMessage` fires only when the guest queue is empty, and before yielding it runs
`drain_pending_publishes()` then `reconcile_and_publish()`: one frame per complete repaint cycle,
emitted at a defined point rather than whenever the guest calls `GetMessage`, and at any callback
depth, since a modal dialog's nested loop runs inside a bridged callback.

## Guest stubs

Hot APIs never stop the host. The runtime plants x86-64 bodies into guest memory that answer
directly: `GetLastError` reads a guest slot, `Interlocked*` uses host atomics, clock APIs read the
refreshed clock table, `HeapAlloc` walks a guest-side freelist. Whichever backend runs translates
them.

Two deserve a closer look. `DialogBoxParam` runs in-guest: its loop calls `GetMessageA`,
`IsDialogMessageA` and `DispatchMessageA`, each a fake-VA stop the host handles, and `EndDialog`
writes the result to a guest slot the stub reads back. The callback trampoline is
`encode_special(0)`, so `FAKE_API_BASE | (2 << 20)` at `0x0000_7000_0020_0000`: a bridged WndProc
returns there, and the pump pops the `PendingGuestCallback` stack and returns from the outer
`DispatchMessageA`. Stubs apply only where the in-guest body honours the documented contract: a fast
wrong answer is worse than a slow right one.

## Threading model

Guest threads map **1:1 to host threads**, and every guest thread owns a `CpuEngine` no other
thread runs on. `ProcessResources` holds the primary engine plus the shared caches and WinAPI
state; a worker runs `worker_main`.

```mermaid
sequenceDiagram
    participant W as worker (host thread)
    participant E as per-thread engine
    participant L as shared_winapi mutex
    participant O as kernel object (condvar)

    W->>E: run_until_stop (no lock held)
    E-->>W: fake-VA stop
    W->>L: lock: activate(tid) + dispatch
    L-->>W: HostPark { reason }
    W->>W: drop lock
    W->>O: park on WaitTarget / CS queue / multi-wait
    O-->>W: signalled (peer SetEvent / LeaveCS / ExitThread)
    W->>E: return_from_win64_api(WAIT_OBJECT_0)
```

- The **primary** thread runs on the session host thread, with `ProcessResources.engine`. A guest
  `CreateThread` spawns nothing at once: the handler records a `PendingSpawn`, and `drain_spawns`
  spawns the host at the next pump quantum, off the lock's critical path.
- Each worker is named `wie-guest-{tid}` and runs `worker_main` on an 8 MiB host stack, since
  dispatch through the JIT or iced would overflow the ~512 KiB default. Engines are
  `JitCpu::new_shared(Arc<JitShared>)`, `IcedCpu::new_shared`, or a vCPU of the worker's own; only
  WinAPI state sits behind `Arc<Mutex<WinApiState>>`.
- Each worker takes a TEB page from the 64-page pool and returns it on exit, so no worker's `gs:`
  state aliases the primary's. `WIE_MT_DEBUG=1` traces every spawn, park and exit.

### The WinAPI mutex

`GuestHandle` is the cloneable cross-thread window into a session: `window_at`, `post_message`,
`take_frame`, the wake callback and the menu-tree cache. Posting locks **only the message queue**,
never the WinAPI mutex, so a waiting guest wakes on a condvar and a `triggered` atomic, not a poll.

That mutex is held for activate, dispatch and state mutation, and **never across pure
`run_until_stop` guest compute**, so worker quanta overlap. The pump activates the primary under the lock before
each quantum, drops it for `run_until_stop`, and re-locks to dispatch; `worker_main` does the same,
dropping the lock before any park.

`ThreadState.active` is process-global, and a peer may have activated itself while this thread ran
pure guest code without the lock, so `activate(tid)` persists the current `GuestThread` into
`by_tid` and loads `tid`'s. Every dispatch path must re-activate its own TID under the lock before
any handler reading `current_tid()`: CS ownership, TLS, waits. Missing it produced false
critical-section ownership and deadlocks under `7za -mmt2`.

A blocking handler must not hold that mutex while waiting, because the signalling peer needs it to
mutate state. So the handler returns `WinApiControlSignal::HostPark { reason }`, the loop drops
the lock, and the park runs unlocked:

| Reason | What the park does |
| --- | --- |
| `WaitObject` | Resolves a detached `WaitTarget` (an `Arc` clone of the thread, event or semaphore) under the lock, then blocks on the object's own condvar. An `INFINITE` wait polls in 50 ms slices, re-checks `process_dying`, and drains spawns so workers keep starting |
| `WaitMultiple` | Takes the `MultiWaitRequest` keyed by TID, resolves all handles, and polls in 50 ms slices with the same dying check |
| `CriticalSection` | Parks on the critical section's own wait queue, one `CsWaitQueue` per guest CS VA in `SyncState.cs_waiters`. `park_brief` yields briefly, then waits 1 ms on the queue condvar |
| `PthreadWait`, `Sleep` | `PthreadWait` runs through the pthread `WakeQueue` in the handler, so the park sleeps 1 ms for the next entry to re-check. `Sleep` cannot sleep under the lock, so the park sleeps and completes the call with 0 |

The first two and `Sleep` produce a wait result the caller writes into RAX through
`return_from_win64_api`; `CriticalSection` and `PthreadWait` produce nothing, because their handlers
re-enter and re-check, since a `Leave` may have notified before the waiter reached the condvar.
Waking works because the waiter holds nothing: `SetEvent`, `ReleaseSemaphore`, `LeaveCriticalSection`,
`ExitThread` and `thread.finish` notify the condvar, and `return_from_win64_api` writes
`WAIT_OBJECT_0` or `WAIT_TIMEOUT` into RAX. TLS indices are process-wide
(`ThreadState.tls_index_count`, `TlsAlloc`); values live in `GuestThread.tls_values`, and
`activate(tid)` swaps the active vector into place.

### Stacks and teardown

- A guest worker stack is **1 MiB** when `CreateThread`'s `dwStackSize == 0`, the Windows default.
  `join_workers` takes the mutex, sets `process_dying`, notifies every CS wait queue, sets every
  event, wakes every semaphore, then joins. A worker's normal end comes from its own path instead:
  the pthread-return trampoline (or a `ret` to RIP 0) marks the `ThreadObject` finished.
- Working: `CreateThread`/`ExitThread` with joins, `_beginthreadex`/`_endthreadex`,
  `CREATE_SUSPENDED` plus `ResumeThread`, reentrant and contended critical sections, events,
  semaphores, `WaitForMultipleObjects`, `Interlocked*`, and TLS, capped at
  `DEFAULT_MT_MAX_THREADS = 64`.

## Invariants and gotchas

- **Stop-bit coverage.** Every fake VA needs its stop bit set before `install_runtime_hooks`; a
  missing bit means the backend executes the slot's bytes as code. **Soft translation only on the
  JIT**: guest VA is not host VA there, and `mprotect` supplements the oracle, never replaces it.
- **`ExitProcess` is special-cased in the pump:** it sets `process_dying` and breaks rather than
  running a handler; CRT exits (`exit`, `_exit`, `abort`) follow that route.
- **Dynamic imports.** The resolver closes over the soft table, so late-bound DLLs grow it at
  runtime. **`.pdata` feeds SEH**: `RtlLookupFunctionEntry` finds unwind info by RIP, and without it
  a hardware fault such as divide-by-zero has no handler. **The `CreateDialogParam` fifth argument**
  lives at `[rsp+0x90]` from the caller's entry RSP, a one-off convention pinned by a unit
  test (`e4f020a`).

## Where the code lives

| Path | What it holds |
| --- | --- |
| `crates/wie-runtime/src/session/init.rs`, `memory.rs` | `new_with_options`, the `init_phases:` steps, image mapping, stub planting, `RuntimeMemoryLayout` |
| `crates/wie-runtime/src/session/pump.rs`, `mt_runtime.rs` | The pump and its `ExitProcess` case; `ProcessResources`, `worker_main`, `drain_spawns`, `join_workers` |
| `crates/wie-runtime/src/hooks.rs`, `guest_stubs/encode.rs` | `resolve_import_fake_va`, the runtime hooks, the planted stubs and trampolines |
| `crates/wie-runtime/src/gui_loop.rs`, `knobs.rs` | The host event loop, and the `WIE_RUNTIME_PROFILE`, `WIE_MT_DEBUG` and `WIE_DEGRADE` knobs |

## Related pages

- [WinAPI handling](winapi-handling) — the handlers this pump dispatches to, and the message queue.
- [PE loading](pe-loading) — the stage that produces the image this session maps.
- [VM backend](vm) — the default engine behind `run_until_stop`.
- [CPU and memory](cpu-and-memory) — the other two engines and their memory model.
- [GUI](gui), [C++ exceptions](cpp-exceptions) — the host loop and the SEH trampolines.
