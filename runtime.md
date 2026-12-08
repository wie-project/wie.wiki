# The runtime session (`wie-runtime`)

**Where this fits.** Loading built the address space and a backend runs it, but a
guest does not run itself. Something has to own the process: seed the stack and
the TEB, plant the stubs that answer cheap APIs, watch for the guest branching to
a fake address, dispatch that to a handler, and decide when the guest is waiting
for a message rather than running. That is the runtime.

```
PE loading -> VM backend / CPU and memory -> Runtime -> WinAPI handling
```

`RuntimeSession` owns everything between "the PE is loaded" and "the guest
exited": the CPU engine, the WinAPI state, the message queue, the guest stubs, and
the pump that turns CPU stops into API calls. [WinAPI handling](winapi-handling)
covers what the handlers themselves do.

## Session creation

A guest that asks Windows for its heap, its command line or its TEB expects those
answers during CRT startup, before `main` runs. So creation is ordered: the
backend first, then memory the guest will query, then the stubs it will call, then
the identity data the CRT reads. `new_with_options` (`session/init.rs`) reports
each step as an `init_phases:` line under `WIE_RUNTIME_PROFILE`, so a slow start
is attributable rather than mysterious.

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

Nothing is precompiled, not even the entry point. Guest stubs were the first to
go: enqueuing every planted stub cost `init` on two axes and paid for work a short
run never uses, then the entry point followed. Both are safe because no block can
be entered before the guest executes, and a block that is entered is compiled by
the ordinary promotion path. On `crt_hello` the entry block existed, was entered
once, and accounted for 14 of 472 retired instructions.

### Fixed guest layout

`RuntimeMemoryLayout` (`memory.rs`) is the one place these addresses live. The
fixed set is checked pairwise at compile time (overlap, overflow, page alignment)
and again at session start against the loaded image.

| Region | VA | Purpose |
| --- | --- | --- |
| Fake API window | `0x0000_7000_0000_0000`, 4 MiB | fake import targets, dense kind/payload encoding |
| Fast API stub | `0x0000_7000_0040_0000` | shared `ret` stub for void synchronisation APIs |
| Guest I/O code | `0x0000_7000_0040_1000`, 8 KiB | accelerated file I/O helpers |
| Guest I/O table | `0x0000_7000_0040_3000` | open-file handle table |
| FLS table | `0x0000_7000_0040_5000` | `u64[GUEST_FLS_SLOT_COUNT]` |
| Heap control | `0x0000_7000_0040_6000` | bump pointer and freelist heads |
| Heap, MBWC code | `0x0000_7000_0040_7000`, `…_8000` | `HeapAlloc` helpers, `MultiByteToWideChar` helper |
| Stub data | `0x0000_7000_0040_9000` | metrics, syscolors, cwd blob, planted dialog stub bodies |
| Clock table | `0x0000_7000_0040_B000` | host-refreshed 6 × `u64` |
| Worker TEB pool | `0x0000_7000_0040_C000` | 64 TEB pages, one per worker, reused after exit |
| Process heap | `0x0000_0001_6000_0000`, 512 MiB | guest heap (`WIE_PROCESS_HEAP_MB` overrides) |
| Heap shadow | heap base + 1 GiB | tolerates high 32-bit tagged heap-metadata accesses |
| File content mirror | `0x0000_0001_5000_0000`, 64 MiB | `CreateFile` byte ranges readable as guest VAs |
| Guest stack | `0x0000_0000_2000_0000`, 8 MiB | primary thread stack |
| Env page | `0x0000_0000_3000_0000` | command line, module path, environment block |
| Resource blob | `0x0000_0000_6400_0000`, 64 KiB | fake resource data |
| TEB | `wie_cpu::GS_BASE`, two pages | `LastError`, `TlsSlots`, `ReservedForOle` |
| PEB | `0x0000_0000_7EFD_2000` | `PEB` at +0, `PEB_LDR_DATA` at +0x800, process parameters at +0x900 |

Two tuning scalars live here as well, and both are measured rather than guessed:

| Scalar | Value | Meaning |
| --- | --- | --- |
| `instruction_budget` | 20,000,000 | guest instructions between fake API hooks |
| `no_hook_slice_limit` | 4096 | consecutive no-hook slices before the run is called runaway, about 82 G instructions |

The slice limit is the answer to "when is a guest hung". The heaviest legitimate
no-hook run in the corpus is LZMA at `-mx9` (84 slices), until DOOM Retro's
start-up needed 603 slices to build its translucency tables. 4096 keeps an order of
magnitude of headroom while still stopping a spin in about two minutes of JIT time
instead of never. `WIE_RUNTIME_PROFILE` prints the peak observed as
`no_hook: slices_max=`, so the headroom on a new workload is a measurement too.
An adaptive cap was considered and rejected: it can only widen the limit after a
long run has already survived, and the run that kills the session is the first
one.

## The run loop (the pump)

Every stop the backend reports lands in the pump, and the pump decides what it
meant. That decision is the whole WinAPI seam, so it is written in one place.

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

Every API stop pays: test one bit, decode the fake VA, build a `HandlerContext`,
run the handler, `return_from_win64_api`. That is why the hot APIs are not handled
this way. See guest stubs below.

## The idle boundary

`WaitingForMessage` fires only when the guest queue is empty, and before yielding
it runs `drain_pending_publishes()` then `reconcile_and_publish()`. That pair is
the heartbeat of the GUI: one frame per complete repaint cycle, emitted at a
defined point rather than whenever the guest happens to call `GetMessage`.

It fires regardless of callback nesting depth. A modal dialog's nested
`GetMessage` loop runs inside a bridged callback, and skipping the drain there
would suppress the dialog's painted frame, which is exactly what a dialog that
renders nothing looks like.

## Guest stubs

Hot APIs never stop the host. The runtime plants x86-64 machine-code bodies into
guest memory (`guest_stubs/encode.rs`) that answer directly: `GetLastError` reads
a guest slot, `Interlocked*` uses host atomics, clock APIs read the refreshed clock
table, `HeapAlloc` walks a guest-side freelist. Being guest code, they are
translated by whichever backend runs, and they cost nothing beyond their own
instructions.

Two deserve a closer look:

- **`DialogBoxParam` runs in-guest.** Its loop calls `GetMessageA`,
  `IsDialogMessageA` and `DispatchMessageA`, each a fake-VA stop handled by the
  host, and `EndDialog` writes the result to a guest memory slot the stub reads
  back when the loop exits.
- **The callback trampoline.** A bridged WndProc returns to
  `callback_return_trampoline_va`, which is `encode_special(0)`:
  `FAKE_API_BASE | (2 << 20)`, so `0x0000_7000_0020_0000`. Hitting it tells the
  pump to pop the `PendingGuestCallback` stack and return from the outer
  `DispatchMessageA`.

The planted stubs are only used where the in-guest body honours the documented
contract. An API whose real semantics cannot be expressed in a few instructions
stays on the host path, even if it is hot, because a fast wrong answer is worse
than a slow right one.

## Threading model

Guest threads map **1:1 to host threads**, and every guest thread owns a
`CpuEngine` that no other thread runs on. `ProcessResources` (`mt_runtime.rs`)
holds the primary engine plus the shared backend caches and the WinAPI state; a
spawned worker gets its own engine and runs `worker_main`, a loop of activate,
pure guest compute, dispatch and park that mirrors the session pump.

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

### One host thread per guest thread

- The **primary** thread runs on the session host thread; its engine is
  `ProcessResources.engine`, created at session init.
- A guest `CreateThread` does not spawn anything immediately. The handler records
  a `PendingSpawn` in `SyncState.pending_spawns`, and `drain_spawns` spawns the
  host thread at the next pump quantum. That keeps the spawn off the WinAPI lock's
  critical path.
- Each worker host thread is named `wie-guest-{tid}` and runs `worker_main` with
  an 8 MiB host stack, because dispatch through the JIT or iced would overflow the
  ~512 KiB default a secondary thread gets.
- Worker engines: JIT workers get `JitCpu::new_shared(Arc<JitShared>)`, so the
  compilation cache is shared and the engine is not. iced workers get
  `IcedCpu::new_shared` over the shared `Arc<RwLock<GuestMemory>>`. VM workers get
  a vCPU of their own from the machine. Only WinAPI state sits behind the shared
  `Arc<Mutex<WinApiState>>`.
- Each worker takes a TEB page from the 64-page pool and returns it on exit, so
  sequential spawn/join cycles reuse pages and no worker's `gs:` state aliases the
  primary's.
- `WIE_MT_DEBUG=1` traces every spawn, park and worker exit through a cached
  `OnceLock` env check.

### The WinAPI mutex and its scope

The mutex is held for activate, dispatch and state mutation, and **never across
pure `run_until_stop` guest compute**, so worker quanta overlap instead of
serialising on one engine. Both loops re-enter it once per quantum:

- The pump activates the primary under the lock before each quantum, drops the
  lock for `run_until_stop`, and re-locks to dispatch the stop.
- `worker_main` locks around activate, the process-dying check and dispatch, then
  drops the lock before any host park.

### The active-TID rule

`ThreadState.active` is process-global. A peer may have activated itself while
this thread ran pure guest code without the lock, so `activate(tid)` persists the
current `GuestThread` into `by_tid` and loads `tid`'s. Every dispatch path must
re-activate its own TID under the lock before any handler that reads
`current_tid()`: CS ownership, TLS, waits. The pump re-activates the primary
before each quantum and again after it returns; `worker_main` re-activates at loop
top, at the SEH-continue trampoline, and before every dispatch.

Missing re-activation is not a theoretical bug. It produced false critical-section
ownership and deadlocks under `7za -mmt2`, where workers steal `active` while the
primary runs pure guest code.

### Parking waits outside the lock

A blocking handler must not hold the WinAPI mutex while waiting, because the
signalling peer needs that same mutex to mutate state (`SetEvent`,
`LeaveCriticalSection`, `ExitThread`). Holding it across the wait deadlocks.

So a blocking handler returns `WinApiControlSignal::HostPark { reason }`, the loop
drops the lock, and the park runs with no process lock held:

| Reason | What the park does |
| --- | --- |
| `WaitObject` | Resolves a detached `WaitTarget` (an `Arc` clone of the thread, event or semaphore) under the lock, then blocks on the object's own condvar. An `INFINITE` wait polls in 50 ms slices, re-checks `process_dying`, and drains spawns so workers keep starting while the primary is parked |
| `WaitMultiple` | Takes the `MultiWaitRequest` keyed by TID, resolves all handles to targets, and polls in 50 ms slices with the same dying check |
| `CriticalSection` | Parks on the critical section's own wait queue, one `CsWaitQueue` per guest CS VA in `SyncState.cs_waiters`. `park_brief` yields briefly, then waits 1 ms on the queue condvar |
| `PthreadWait` | Handled through the pthread `WakeQueue` inside the handler; the park just sleeps 1 ms so the next handler entry can re-check the condition |
| `Sleep` | The handler cannot sleep while holding the lock, so the park sleeps instead and completes the call with `Sleep`'s 0 |

The first two and `Sleep` produce a wait result the caller writes into RAX
through `return_from_win64_api`. `CriticalSection` and `PthreadWait` produce
nothing, because their handlers re-enter and re-check: a `Leave` may have notified
before the waiter reached the condvar, so `EnterCriticalSection` must be retried
after the park. The guest retries by re-executing the fake-API stop, and the API
index is not charged twice.

Waking works because the waiter holds nothing. `SetEvent`, `ReleaseSemaphore`,
`LeaveCriticalSection`, `ExitThread` and `thread.finish` notify the relevant
condvar, the parked thread wakes, and `return_from_win64_api` writes
`WAIT_OBJECT_0` or `WAIT_TIMEOUT` into the guest's RAX.

### TLS

TLS indices are process-wide (`ThreadState.tls_index_count`, `TlsAlloc`); values
live per thread in `GuestThread.tls_values`. `activate(tid)` swaps the active
thread's value vector into place, growing it to the process count, so
`TlsGetValue` and `TlsSetValue` handlers read `active.tls_values[index]`.

### Stacks and teardown

- A guest worker stack is **1 MiB** when `CreateThread`'s `dwStackSize == 0`,
  which matches the Windows default and is enough for real workers.
- `join_workers` takes the mutex, sets `process_dying`, notifies every CS wait
  queue, sets every event, wakes every semaphore, and marks unfinished thread
  objects finished, then joins the worker handles.
- Workers check `process_dying` at every activation and dispatch and exit through
  `finish_tid`. A worker's normal end is detected by its own completion path, not
  by the join: the pthread-return trampoline (or a `ret` to RIP 0) marks the
  `ThreadObject` finished and wakes joiners, so `WaitForSingleObject(thread_handle)`
  returns `WAIT_OBJECT_0`.

### What works

`CreateThread`/`ExitThread` with joins, `_beginthreadex`/`_endthreadex`,
`CREATE_SUSPENDED` plus `ResumeThread`, critical sections (reentrant and
contended), events, semaphores, `WaitForMultipleObjects` (any and all),
`Interlocked*` on host atomics, and TLS. The thread cap is
`DEFAULT_MT_MAX_THREADS = 64`.

## Cross-thread handles

`GuestHandle` is the cloneable, cross-thread window into a session: `window_at`
for full-hierarchy hit-testing, `post_message`, `take_frame`, the wake callback,
and the menu-tree cache. Posting locks **only the message queue**, never the big
WinAPI mutex, so a guest thread blocks on API state rather than on the host
posting to it. A waiting guest wakes immediately through a condvar and a
`triggered` atomic, not on a poll tick.

## Invariants and gotchas

- **Stop-bit coverage.** Every fake VA must have its stop bit set before
  `install_runtime_hooks`. A missing bit means the backend executes the slot's
  bytes as code.
- **Soft-translate only on the JIT.** Guest VA is not host VA anywhere in that
  path; `mprotect` supplements the software oracle but never replaces it.
- **`ExitProcess` is special-cased in the pump** (`session/pump.rs`). It sets
  `process_dying` and breaks instead of running a handler. CRT exit paths (`exit`,
  `_exit`, `abort`) are treated the same way through traits.
- **Dynamic imports.** The import resolver is a closure capturing the soft table
  (`session/init.rs`), so late-bound DLLs grow the soft table at runtime.
- **`.pdata` feeds SEH.** `RtlLookupFunctionEntry` uses the registered `.pdata`
  table to find unwind info by RIP. Without it a hardware fault such as
  divide-by-zero has no handler to dispatch to.
- **The `CreateDialogParam` fifth-argument slot** lives at `[rsp+0x90]` relative
  to the caller's entry RSP (stub prologue plus caller stack argument). It is a
  one-off stack offset convention, pinned by a unit test (`e4f020a`).

## Related pages

- [WinAPI handling](winapi-handling) — the handlers this pump dispatches to, the
  guest heap, and the message queue.
- [PE loading](pe-loading) — the stage that produces the image this session maps.
- [VM backend](vm) — the default engine behind `run_until_stop`.
- [CPU and memory](cpu-and-memory) — `GuestMemory`, and the JIT and interpreter
  the session can select instead.
- [GUI](gui) — the host event loop the idle boundary yields to.
- [C++ exceptions](cpp-exceptions) — unwinding through the SEH trampolines.
