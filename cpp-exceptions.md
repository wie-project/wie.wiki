# C++ exception handling on Windows x64

This page explains how WIE dispatches Win64 SEH and MSVC C++ exception handling end to end.

The division of labour is the thing to hold onto while reading. WIE hosts the machine-code machinery: it parses `.pdata` function tables, walks the stack, and runs the dispatch loop (`wie-winapi::exception`, `seh.rs`). It also does the type matching itself (`msvc_eh.rs`, `exception/unwind.rs`). The guest's CRT still owns the exception object and the destructor code, which WIE invokes through guest trampolines: UnwindMap actions and MSVC catch funclets. The guest personality functions (`__CxxFrameHandler3`, `__gxx_personality_seh0`) are never called.

The sections below walk from the compiler's `throw` down to the catch block, then describe where each piece lives in WIE and what the guest CRT still does on its own.

## TL;DR

- A `throw` cannot be a `call`. Skipping frames means restoring every non-volatile register and jumping to an address that is not on the stack, so the work needs metadata, an unwinder and a dispatcher.
- `.pdata` gives one `RUNTIME_FUNCTION` per function (12 bytes); `.xdata` holds the `UNWIND_INFO` and the `UWOP` codes that reverse a prologue.
- The dispatcher makes two passes. Pass 1 finds a frame willing to catch. Pass 2 unwinds toward it, running destructors on the way.
- The language-specific handler is the only hard part, and it is hard because MSVC and Mingw describe catches in completely different formats (`FuncInfo` against the Itanium LSDA).
- WIE reimplements layers 1 to 3 host-side and does the catch matching itself, then calls into layer 4 only for the guest code a personality function would have run: destructor bodies and MSVC catch funclets.
- MSVC catch funclets are **CALLed**, not jumped into, because they return their continuation IP in RAX.
- There is no full `CONTEXT64`, no `RtlRestoreContext`, no VEH chain, and no JIT unwind metadata. Each absence is deliberate and section 10 and 12 say why.

## How to read this page

| If you want to | Read |
| --- | --- |
| Why exception handling needs OS machinery at all | Section 1 |
| The whole mechanism as a narrative | Section 2 |
| Why the language handler is where the work is | Section 3 |
| The four-layer model | Section 4 |
| Metadata and unwinding internals | Sections 5 and 6 |
| What WIE actually calls, function by function | Sections 7 and 8, then 11 |
| Register shapes and the missing `CONTEXT64` | Section 9 |
| Why the JIT needs no unwind info | Section 10 |
| What is not implemented, and what that costs | Section 12 |

## 1. Why a `throw` is not a function call

A normal WinAPI call in WIE works like this:

```text
guest calls HeapAlloc → fake VA hit → host handler runs → return_from_win64_api(RAX) → guest resumes
```

The handler reads guest registers (RCX, RDX, R8, R9 for arguments), does its work, sets RAX, and returns. The guest continues at the next instruction. Only one stack frame is involved.

A C++ `throw` needs something fundamentally different:

```cpp
void inner() { throw std::runtime_error("bad"); }
void outer() { inner(); }

int main() {
    try { outer(); }
    catch (std::runtime_error& e) {
        // execution jumps here directly from inner()
    }
    // execution continues here after catch
}
```

When `inner()` executes `throw`, the stack looks like this, growing downward:

```text
Stack:
  [main locals]
  [main's call to outer: return address, saved rbp, ...]
  [outer locals]
  [outer's call to inner: return address, saved rbp, ...]
  [inner locals]                    ← RSP points here
  [throw in progress ...]
```

The `throw` has three jobs:

1. **Skip `outer` entirely.** No return to `outer`, no execution of the code after its call to `inner`.
2. **Restore `main`'s registers.** RSP, RBP, RBX, RDI, RSI and R12-R15 must be exactly as they were when `main` called `outer`.
3. **Jump to the catch block.** That is an address the compiler computed, not a return address on the stack.

No `call`/`ret` sequence can do this. A `ret` pops one return address, and skipping `outer` means discarding two frames' worth of saved data. A `ret` restores nothing but RIP, while exception handling has to restore every non-volatile register, and where those values live differs per function (saved registers in the prologue, stack allocation sizes vary). And a `ret` can only jump to the address it popped, which is never the catch block.

The hardware has no instruction for "unwind N frames and restore all registers", so the OS builds one from three pieces:

- **Metadata** describing each function's stack layout (`.pdata` / `.xdata`).
- **An unwinder** that reads the metadata and reverses the prologue.
- **A dispatcher** that walks the stack, asks each frame whether it can handle the exception, and unwinds to the one that says yes.

## 2. The dispatch loop, step by step

### Step 1: the compiler turns `throw` into a CRT call

```cpp
// What the compiler emits for: throw std::runtime_error("bad");
void* obj = _new(sizeof(runtime_error));  // allocate on heap
runtime_error::runtime_error(obj, "bad");
__cxx_throw_exception(obj, &typeid(runtime_error));
// (never returns)
```

`__cxx_throw_exception` lives in the C++ runtime library (libstdc++ for Mingw, msvcrt for MSVC). It builds the OS-level exception record and calls the OS:

```cpp
void __cxx_throw_exception(void* obj, void* typeinfo) {
    struct {                  // EXCEPTION_RECORD
        uint32_t code;
        uint32_t flags;
        void*   record;
        void*   address;
        uint32_t num_params;
        uint64_t params[15];
    } record;

    record.code = 0xE06D7363;           // "msvc" in ASCII, the C++ magic
    record.flags = 1;                    // non-continuable
    record.params[0] = 0x19930522;       // MSVC EH magic
    record.params[1] = (uint64_t)obj;    // the exception object
    record.params[2] = (uint64_t)typeinfo;
    record.num_params = 3;

    RaiseException(&record);             // call the OS
}
```

The code `0xE06D7363` is how the dispatcher knows this is a C++ exception and not an access violation (`0xC0000005`) or a deliberate crash. Mingw's `_Unwind_RaiseException` uses its own code instead, `0x20474343` (`' GCC'`), and WIE recognises both.

### Step 2: `RaiseException` enters the dispatcher

`RaiseException` stores the `EXCEPTION_RECORD` on the guest stack and calls `RtlDispatchException` with the record and the current register context:

```text
RtlDispatchException(EXCEPTION_RECORD*, CONTEXT*):
    frame = current (RIP is inside RaiseException or __cxx_throw_exception)
    while true:
        // Find unwind info for the function containing frame.RIP
        entry = RtlLookupFunctionEntry(frame.RIP)
        if entry == NULL:
            // Leaf function or JIT code: no handler possible, skip it
            frame = unwind_leaf(frame)
            continue

        // Read the UNWIND_INFO header
        info = read_unwind_info(entry.UnwindData)
        if info.Flags & UNW_FLAG_EHANDLER == 0:
            // This function has no exception handler, so unwind past it
            frame = RtlVirtualUnwind(frame, entry)
            continue

        // This function HAS an exception handler. Call it.
        disposition = call_language_specific_handler(
            info.handler_address,    // e.g. __gxx_personality_v0
            &record,                 // the exception
            &frame                   // current register state
        )

        if disposition == "I can handle this":
            // The handler modified frame to point at the catch block
            RtlRestoreContext(&frame)   // set all registers, jump to catch
            // (never returns)
        elif disposition == "not me, keep looking":
            frame = RtlVirtualUnwind(frame, entry)
            continue
        elif disposition == "collided unwind":
            // already being unwound; should not happen on the first pass
            abort()
        elif no more frames:
            // No handler found anywhere → terminate process
            RtlRaiseStatus(STATUS_FATAL_APP_EXIT)
```

That loop is the entire mechanism. The OS understands three things and nothing else: how to look up a function's unwind info (`RtlLookupFunctionEntry`), how to reverse a prologue (`RtlVirtualUnwind`), and how to call the function's registered handler. Everything C++-specific, meaning type matching, destructor execution and the catch block address, lives inside that handler function.

### Step 3: the language-specific handler decides

When the dispatcher finds a frame with `UNW_FLAG_EHANDLER` set, it calls the function pointer stored in the `.xdata`:

```c
// The function pointer stored in .xdata next to the UWOP codes:
void* handler_address;  // points to __gxx_personality_v0 or __CxxFrameHandler3
```

It receives:

```text
__gxx_personality_v0(
    EXCEPTION_RECORD* record,    // contains 0xE06D7363 + the typeinfo pointer
    void*            image_base, // base address of the module
    CONTEXT*         context,    // registers at the throw site
    void*            handler_data // pointer to FuncInfo (MSVC) or LSDA (Itanium)
)
```

The handler then:

1. Looks at `record.ExceptionCode`. Is it `0xE06D7363`? Good, this is a C++ exception.
2. Extracts the thrown typeinfo from `record.ExceptionInformation[2]`.
3. Reads the function's handler table from the handler data area in `.xdata`: `FuncInfo` for MSVC, the call-site table for Itanium.
4. Finds the entry covering `context.Rip`, the address where the exception was thrown.
5. Iterates that entry's catch types and compares each against the thrown typeinfo using RTTI (`type_info::before()`, or address comparison).
6. If a type matches, it computes the landing pad address (the catch block's code), writes the exception object pointer into the context's RCX (the catch parameter), and either returns `ExceptionCollidedUnwind` for MSVC or modifies `CONTEXT.Rip` to jump to the landing pad.
7. If no type matches, it records that cleanup is needed for unwind-only handlers and returns `ExceptionContinueSearch`.

### Step 4: the two-pass model

Windows uses two passes.

**Pass 1, the search pass.** Walk the stack asking each handler whether it can catch this. Do not run destructors. This pass finds the catching frame and has no side effects.

```text
Search pass:
  Walk from inner() up to main():
    main()'s handler: "yes, I have a catch for std::runtime_error"
  → Found catching frame at main()
```

**Pass 2, the unwind pass.** Walk from the throw site to the catching frame. For each frame in between, call the handler with the terminate action so destructors run, then unwind past it. Stop at the catching frame and jump to the landing pad.

```text
Unwind pass:
  inner()  → run destructors for inner's locals, unwind
  outer()  → run destructors for outer's locals, unwind
  main()   → jump to catch block (RSP restored, RIP = catch address)
```

The catch block now executes with the stack in the state it was when `main` called `outer`: as if `outer` had returned normally, but skipping all the code between the call and the catch.

### Step 5: destructor cleanup

Stack-allocated objects between the throw and the catch need their destructors called. Unwind-only handlers, or cleanup entries in the call-site table, do this.

```cpp
void outer() {
    std::string s = "hello";   // destructor must run if exception passes through
    inner();                   // throws
    // this code never executes if inner() throws
}
```

The compiler generates two entries for `outer`:

| RIP range | Action | Handler |
| --- | --- | --- |
| `[call inner ... throw]` | Call the destructor of `s`, then re-throw | Yes (cleanup) |
| `[rest of function]` | No handler | No |

During pass 2, when the dispatcher unwinds through `outer`, it calls the handler with the cleanup action. The handler emits code that calls `s.~string()` and returns continue-unwind.

## 3. Why the language handler is the hard part

The `.xdata` parses generically. The UWOP codes are well defined. The stack walk is arithmetic. All of that is straightforward to implement.

The language-specific handler is hard because it requires parsing compiler-generated EH data structures that differ between MSVC and Mingw:

| Compiler | Handler function | Data structure | Magic |
| --- | --- | --- | --- |
| **MSVC** | `__CxxFrameHandler3` | `FuncInfo`, `TryBlockMapEntry`, `HandlerType` | `0x19930520`, `0x19930521` or `0x19930522` |
| **Mingw-w64** | `__gxx_personality_v0` | Itanium LSDA (call-site table, type table) | DWARF-based `.gcc_except_table` |
| **Clang (Windows)** | `__CxxFrameHandler3` (MSVC-compatible) or custom | Same as MSVC | Same magics |

These live in different sections (`.xdata` for MSVC, `.gcc_except_table` for Mingw) and use completely different formats for matching types.

WIE's split is **host-side parsing with guest-side actions**:

- **Host side** (`seh.rs` plus `exception/`): WIE parses both `FuncInfo` and the Itanium LSDA out of guest memory, does the catch type matching itself, and plans the transfer as a list of steps (`SehStep`). The personality RVA in `.xdata` is used only to locate the language data; the dispatcher never calls `__CxxFrameHandler3` or `__gxx_personality_seh0`. If guest code reaches the `__c_specific_handler` import directly, the host stub (`ucrt/misc.rs::handle_c_specific_handler`) returns continue-search.
- **Guest side**: only the destructor actions (MSVC `UnwindMap` action RVAs) and the MSVC catch funclets execute as guest code, entered through `setup_guest_call` with the SEH continue trampoline as the return address.

The tradeoff: this avoids a host stop on every CRT import inside a personality function, at the cost of reimplementing the catch matching host-side (`msvc_eh.rs` for `FuncInfo`, `exception/unwind.rs` plus `dwarf.rs` for the LSDA).

## 4. The four layers

```text
┌─────────────────────────────────────────────────────┐
│ Layer 4: C++ Runtime  (__CxxThrowException,         │
│          __CxxFrameHandler3, personality_v0)         │
├─────────────────────────────────────────────────────┤
│ Layer 3: SEH Dispatcher (RtlDispatchException,      │
│          RtlUnwindEx, RaiseException)                │
├─────────────────────────────────────────────────────┤
│ Layer 2: Stack Unwinder (RtlVirtualUnwind,          │
│          RtlLookupFunctionEntry)                     │
├─────────────────────────────────────────────────────┤
│ Layer 1: Metadata     (.pdata / .xdata sections,    │
│          RUNTIME_FUNCTION, UNWIND_INFO)              │
└─────────────────────────────────────────────────────┘
```

WIE must implement layers 1 to 3, the OS machinery. Layer 4 belongs to the guest, and WIE only needs to bridge into it.

## 5. Layer 1: PE unwind metadata

Every x64 PE image has an exception directory pointing at two sections:

| Section | Contains | Size per entry |
| --- | --- | --- |
| `.pdata` | `RUNTIME_FUNCTION[]`: start address, end address, pointer to unwind info | 12 bytes |
| `.xdata` | `UNWIND_INFO` plus an array of `UNWIND_CODE` | variable |

`RUNTIME_FUNCTION`:

```c
typedef struct _RUNTIME_FUNCTION {
    DWORD BeginAddress;   // RVA of function start
    DWORD EndAddress;     // RVA of function end
    DWORD UnwindData;     // RVA of UNWIND_INFO, or 0 if no unwind data
} RUNTIME_FUNCTION;
```

`UNWIND_INFO`:

```c
typedef struct _UNWIND_INFO {
    UBYTE Version       : 3;   // always 1
    UBYTE Flags         : 5;   // UNW_FLAG_NHANDLER, UNW_FLAG_EHANDLER, UNW_FLAG_UHANDLER
    UBYTE SizeOfProlog;       // length of function prologue in bytes
    UBYTE CountOfCodes;       // number of UNWIND_CODE entries
    UBYTE FrameRegister : 4;  // nonvolatile register used as frame pointer (0 = none)
    UBYTE FrameOffset   : 4;  // scaled offset from frame register to RSP at entry
    UNWIND_CODE UnwindCode[];  // variable-length array of unwind codes
    // optionally followed by handler data (if Flags & UNW_FLAG_EHANDLER)
} UNWIND_INFO;
```

Each `UNWIND_CODE` is 2 bytes describing one stack operation in the prologue:

| Opcode | Name | Meaning |
| --- | --- | --- |
| 0 | `UWOP_PUSH_NONVOL` | Push a nonvolatile integer register (RBP, RBX, RDI, RSI, R12-R15) |
| 1 | `UWOP_ALLOC_LARGE` | `sub rsp, large_value` (over 128 bytes, up to 512K) |
| 2 | `UWOP_ALLOC_SMALL` | `sub rsp, small_value` (8 to 128 bytes in 8-byte steps) |
| 3 | `UWOP_SET_FPREG` | Establish a frame pointer: `lea rbp, [rsp + offset]` |
| 4 | `UWOP_SAVE_NONVOL` | Save a nonvolatile register at `[rsp + offset]` |
| 5 | `UWOP_SAVE_NONVOL_FAR` | Save at a large offset (frame of 64KB or more) |
| 6 | `UWOP_SAVE_XMM128` | Save an XMM register at `[rsp + offset]` |
| 7 | `UWOP_SAVE_XMM128_FAR` | Save XMM at a large offset |
| 8 | `UWOP_PUSH_MACHFRAME` | Push a trap, exception or machine frame (interrupt) |

Unwind codes are stored in reverse execution order: the last prologue instruction comes first.

### What WIE does here

- **`.pdata` parsing.** `wie_winapi::exception::parse_pdata` reads the raw section bytes into a sorted `Vec<RuntimeFunction>` at session init, and `wie-runtime/src/session/init.rs` registers the result as `SyncState.function_tables[image_base]`. `.xdata` is not pre-parsed; it stays in guest memory and is read lazily during unwinding.
- **`exception::lookup_function_entry`** takes a guest RIP, range-checks each registered module table, then binary-searches by `BeginAddress` for the covering `RuntimeFunction`.
- **Dynamic tables** are not supported. Only the main module's table is registered today, and `RtlAddFunctionTable` for JIT code or loaded DLLs is not implemented, so a RIP with no covering entry falls back to the leaf unwind path (section 10).
- **JIT integration.** Cranelift emits no unwind metadata (`unwind_info = false`), and no `RtlInstallFunctionTableCallback` exists. The unwind walk only ever sees guest RIPs, so a JIT block address never reaches `lookup_function_entry` (section 10).

## 6. Layer 2: stack unwinding

`RtlVirtualUnwind` reverses one function's prologue. Given a context with RIP inside a function, it produces the caller's context.

### The algorithm

```text
RtlVirtualUnwind(CONTEXT* ctx, RUNTIME_FUNCTION* entry):
    info = read_unwind_info(entry.UnwindData)

    // Start with the current RSP from the context
    let rsp = ctx.Rsp

    // If function uses a frame pointer, compute the original RSP
    if info.FrameRegister != 0:
        let fp_val = ctx.GPR[info.FrameRegister]
        let fp_rsp = fp_val - (info.FrameOffset * 16)
        // Use fp_rsp as the base for UWOP_SAVE_* operations below

    // Process UNWIND_CODEs in forward order (first prologue instruction first).
    // Each code describes one operation. To reverse it, do the opposite.
    let codes = read_unwind_codes(info)
    for code in codes (in order):
        match code.opcode:
            UWOP_PUSH_NONVOL:
                // Reverse: pop register from stack
                rsp -= 8
                ctx.GPR[code.register] = read_guest_memory(rsp)

            UWOP_ALLOC_SMALL:
                rsp += (code.info * 8) + 8

            UWOP_ALLOC_LARGE:
                if code.info == 0:
                    rsp += read_next_code_slot()  // 16-bit scaled
                else:
                    rsp += read_next_two_code_slots()  // 32-bit

            UWOP_SET_FPREG:
                // Already handled above via FrameRegister

            UWOP_SAVE_NONVOL:
                let offset = read_next_code_slot() * 8
                ctx.GPR[code.register] = read_guest_memory(fp_rsp + offset)

            UWOP_SAVE_NONVOL_FAR:
                let offset = read_next_two_code_slots()  // 16-bit scaled * 8
                ctx.GPR[code.register] = read_guest_memory(fp_rsp + offset)

            UWOP_SAVE_XMM128:
                let offset = read_next_code_slot() * 16
                ctx.XMM[code.register] = read_guest_memory_128(fp_rsp + offset)

            UWOP_SAVE_XMM128_FAR:
                let offset = read_next_two_code_slots() * 16
                ctx.XMM[code.register] = read_guest_memory_128(fp_rsp + offset)

            UWOP_PUSH_MACHFRAME:
                // Trap frame: return address + error code pushed by CPU
                // Skip error code (if present) and return address
                rsp += (code.info == 0 ? 24 : 32)

    // After processing all codes, RSP points past the return address.
    // Pop it into RIP.
    ctx.Rip = read_guest_memory(rsp)
    rsp += 8
    ctx.Rsp = rsp

    // If handler info is present, return it
    if info.Flags & UNW_FLAG_EHANDLER:
        return (ctx, handler_function_pointer, handler_data_pointer)
    else:
        return (ctx, null, null)
```

### Edge cases

- **Leaf functions** have no `.pdata` entry. Treat as `RSP += 8; pop RIP`, and return no handler.
- **Chained unwind info** (`UNW_FLAG_CHAININFO`): the unwind info points at another `UNWIND_INFO` for the parent function, so follow the chain.
- **An epilogue in progress**: if RIP is in an epilogue rather than the prologue, the unwind codes do not apply. Pop the return address and stop.

### What WIE does here

- `virtual_unwind` is a pure function that reads guest memory (`wie-winapi/src/exception/unwind.rs`).
- The register shape is an `UnwindContext` (RIP, RSP, GPR[0..15], XMM[0..15]) with no RFLAGS and no segment registers (section 9).
- It returns handler information (`UnwindResult.handler_rva`, `handler_data`, `exception_data_va`) so the dispatcher can decide whether to match a handler or keep unwinding.
- Leaf functions and chained unwind info are handled. **Epilogue detection is not implemented**: the UWOP interpretation assumes RIP is in the prologue region.

## 7. Layer 3: the SEH dispatcher

When guest code calls `RaiseException`:

```c
void RaiseException(EXCEPTION_RECORD* record) {
    CONTEXT ctx;
    RtlCaptureContext(&ctx);      // save current registers
    ctx.Rip = exception_address;   // the throw site
    RtlDispatchException(record, &ctx);  // never returns on success
}
```

`RtlDispatchException` implements the two-pass model. WIE reimplements the same two passes host-side with its own symbols (`dispatch_exception`, `search_and_plan`, `continue_pending` in `seh.rs`) and never calls into the guest's `RtlDispatchException`. The pseudocode below is the canonical Windows flow; the mapping onto WIE's code follows it.

### Pass 1: search

```text
RtlDispatchException(record, ctx):
    // Pass 1: find the handler
    frame_ctx = *ctx  // copy
    while true:
        entry = RtlLookupFunctionEntry(frame_ctx.Rip)
        if entry == null:
            // No unwind info: leaf function, skip
            unwind_leaf(&frame_ctx)
            if frame_ctx.Rsp == 0:  // bottom of stack
                goto no_handler
            continue

        info = read_unwind_info(entry.UnwindData)
        if info.Flags & UNW_FLAG_EHANDLER:
            // Frame has a handler: ask it
            disposition = call_handler(
                info.handler, &record, info.image_base,
                &frame_ctx, info.handler_data
            )
            if disposition == HANDLER_FOUND:
                goto pass_2(record, ctx, &frame_ctx)
            // else: continue searching

        // Unwind to the next frame
        RtlVirtualUnwind(&frame_ctx, entry)

    no_handler:
        // Nobody caught it: terminate or call the unhandled-exception filter
        RtlRaiseStatus(STATUS_FATAL_APP_EXIT)
```

### Pass 2: unwind

```text
pass_2(record, ctx, target_ctx):
    unwind_ctx = *ctx  // copy from the throw site
    while unwind_ctx.Rip != target_ctx.Rip:
        entry = RtlLookupFunctionEntry(unwind_ctx.Rip)
        info = read_unwind_info(entry.UnwindData)

        // Call the handler with terminate action (run destructors)
        if info.Flags & (UNW_FLAG_EHANDLER | UNW_FLAG_UHANDLER):
            call_handler(
                info.handler, &record, info.image_base,
                &unwind_ctx, info.handler_data, ACTION_TERMINATE
            )
            // Handler ran destructors for this frame, re-throwing

        // Unwind past this frame
        RtlVirtualUnwind(&unwind_ctx, entry)

    // At the catching frame: set registers and jump
    RtlRestoreContext(&target_ctx)  // never returns
```

`RtlRestoreContext` writes the context's register values into the CPU and jumps to `target_ctx.Rip`. In WIE, that means writing back into the `CpuEngine`'s register file and setting RIP.

### What WIE does here

**Entry points.** `KERNEL32!RaiseException` reaches `handle_raise_exception` (`kernel32/misc/mod.rs`) and then `seh::dispatch_exception` (`seh.rs`), which recovers a `ThrowPayload` (MSVC `0xE06D7363` or GCC `0x20474343`) from the register arguments or from an `EXCEPTION_RECORD*` in RCX. `msvcrt!_CxxThrowException` reaches `handle_cxx_throw_exception` (`ucrt/misc.rs`), which passes `pExceptionObject` and `pThrowInfo` to `dispatch_exception_with_payload`. Guest hardware faults (access violation, divide by zero) reach `seh::dispatch_hardware_fault`, called from the runtime pump (`wie-runtime/src/session/pump.rs`).

**Search and plan (pass 1).** `dispatch_exception_with_payload` snapshots the `ThreadContext`, reads the throw site (the return address on the guest stack), and calls `search_and_plan`. That walks frames with `unwind_one`, which is `exception::lookup_function_entry` plus `exception::virtual_unwind`, with leaf frames just popping the return address. It resolves a catch with `resolve_landing_pad`: MSVC `FuncInfo` through `msvc_eh::find_msvc_catch`, or the Itanium LSDA through `exception::find_landing_pad_ex`.

Instead of returning a disposition, it **plans** pass 2 as a `Vec<SehStep>` with three step kinds: `Action` (an MSVC `UnwindMap` destructor RVA), `MsvcCatch` (a funclet call) and `Jump` (a Mingw landing pad).

**Step execution (pass 2).** `begin_or_finish` stores the steps in `state.kernel.seh_pending[tid]` and `run_next_step` executes the front one. Guest code runs only for destructor actions and MSVC catch funclets, through `setup_guest_call`: it pushes a return address of `seh_continue_trampoline_va` (a fake VA) and sets RDX to the establisher frame. When the guest `ret`s into that trampoline, the runtime pump (`pump.rs`) or the MT worker (`mt_runtime.rs`) calls `seh::continue_pending`, which pops the next step. For a returned MSVC catch funclet it treats RAX as the continuation IP and resumes the catching function.

**Register restore.** The terminal `SehStep::Jump` or `SehStep::MsvcCatch` restores the catch frame's GPRs, XMMs, RSP and RIP through `engine.restore_thread_context` plus `write_rip`, `write_rsp`, `write_rax` and `write_rdx`. There is no `RtlRestoreContext` symbol.

**`RtlUnwindEx`.** `handle_rtl_unwind_ex` (`kernel32/misc/mod.rs`) calls `seh::forced_unwind_to`. When a Mingw cleanup landing pad left `expect_cleanup_resume` set, this drains the next planned step through `continue_pending`. Otherwise it walks frames with `unwind_one` until `target_frame_rsp` or `target_ip` and restores the resulting context.

**VEH chain.** `RtlAddVectoredExceptionHandler` is not implemented, so no vectored handler runs before the SEH walk.

**The handler bridge.** `setup_guest_call` pushes RA = `seh_continue_trampoline_va`, sets RDX to the establisher, and sets RIP. The host never calls the guest language-specific handler, so there is no disposition to read back from RAX. The only guest-returned value WIE consumes is the MSVC catch funclet's continuation IP.

## 8. Layer 4: the C++ runtime

Layer 4 runs inside the guest, and WIE only bridges into it.

### `FuncInfo` (MSVC)

Each function with try/catch has a `FuncInfo` table pointed at by the handler data in `.xdata`:

```c
struct FuncInfo {
    uint32_t magicNumber;       // 0x19930520, 0x19930521 or 0x19930522
    uint32_t maxState;          // number of unwind states
    UnwindMapEntry* pUnwindMap;   // state → action mapping
    uint32_t nTryBlocks;
    TryBlockMapEntry* pTryBlockMap;  // try blocks with their catch types
    uint32_t nIPMapEntries;
    IPMapEntry* pIPMapEntries;      // code range → state mapping
};
```

### The LSDA and call-site table (Mingw, Itanium ABI)

```c
struct LSDA {
    uint8_t  lpStartEncoding;      // DWARF encoding for landing pad base
    uint8_t  ttypeEncoding;        // DWARF encoding for type info table
    uint8_t  call_site_encoding;   // DWARF encoding for call site entries
    // call-site table:
    //   [start_offset, length, landing_pad, action_index]
    // action table:
    //   [type_index, next_action]  (type 0 = catch all, negative = cleanup)
    // type table:
    //   [typeinfo pointers]  (used with ttype_encoding for RTTI matching)
};
```

### `ThrowInfo` (MSVC)

```c
struct ThrowInfo {
    uint32_t attributes;            // 0 = normal, 1 = const object
    void*    pmfnUnwind;            // destructor for the exception object
    int*     pForwardCompat;        // always 0
    CatchableTypeArray* pCatchableTypeArray;  // list of types this throw matches
};
```

### What the handler would do

When the dispatcher calls `__CxxFrameHandler3` or `__gxx_personality_v0`, the handler:

1. Reads the function's handler table from guest memory.
2. Finds the entry covering the throw site.
3. Iterates the catch types for that entry.
4. Compares each against the thrown typeinfo.
5. On a match, adjusts the exception object pointer for pointer-to-base conversion, writes it into the context's RCX (the catch parameter), and returns the catch block address.
6. With no match but a cleanup handler, runs destructors for objects in scope and lets the unwind continue.

### What WIE does here

WIE does the matching host-side and the actions guest-side. It parses `FuncInfo` (`msvc_eh.rs`) and the Itanium LSDA (`exception/unwind.rs` plus `dwarf.rs`) itself and plans the dispatch as `SehStep`s. The guest's personality and frame handlers are never invoked; only the pieces of guest code those handlers would have run:

- `SehStep::Action`: MSVC `UnwindMap` destructor RVAs collected by `msvc_eh::collect_unwind_actions`, entered through `setup_guest_call` with RDX as the establisher frame and RA as `seh_continue_trampoline_va`.
- `SehStep::MsvcCatch`: the matched MSVC catch funclet, called with the catch object placed at the `HandlerType.dispCatchObj` slot (`place_msvc_catch_object`). On return, RAX holds the continuation IP (`continue_pending`).
- `SehStep::Jump`: a Mingw or Itanium landing pad, entered by restoring the catch frame's registers. Intermediate cleanup pads end in `_Unwind_Resume`, which reaches `RtlUnwindEx` and then `forced_unwind_to`, continuing with the next pending step.

The type matching WIE does host-side: MSVC compares `ThrowInfo` `CatchableType` RVAs against `HandlerType.typeRva` (`msvc_eh::handler_matches`), and Mingw compares the thrown typeinfo pointer against the LSDA type table (`match_action` in `exception/unwind.rs`). Catch-all (`...`) matches without a type table.

## 9. Register contexts: no `CONTEXT64`

WIE does not maintain the full OS `CONTEXT64` (1232 bytes). Exception handling uses two smaller shapes, both indexed by GPR number (RAX=0 through R15=15):

```rust
// wie-cpu/src/regs.rs: thread-switch snapshot, also the dispatch entry/exit shape
pub struct ThreadContext {
    pub gpr: [u64; 16],      // RAX..R15
    pub xmm: [u128; 16],     // XMM0..XMM15
    pub rip: u64,
    pub rflags: Rflags,
}

// wie-winapi/src/exception/mod.rs: what the unwinder walks
pub struct UnwindContext {
    pub rip: u64,
    pub rsp: u64,
    pub gpr: [u64; 16],
    pub xmm: [u128; 16],     // only indices 6..=15 (XMM6–XMM15) are restored
}
```

`RtlCaptureContext` (the host stub `handle_rtl_capture_context` in `kernel32/misc/mod.rs`) writes a **partial** `CONTEXT64` subset into the guest buffer, so filter expressions that read the context see a plausible shape: ContextFlags at +0x30, Rflags at +0x44, RAX through R15 at +0x78 through +0xF8, RIP at +0xF8, and XMM0 through XMM15 at +0x100, 16 bytes each. This is a compatibility subset, and WIE never parses a full `CONTEXT64` back.

### Why the smaller shape is enough

The unwinder only ever has to restore the non-volatile registers: RBX, RBP, RDI, RSI, R12 through R15, and XMM6 through XMM15. The UWOP codes only ever name registers the function saved, and those are exactly the non-volatiles. Volatile registers (RAX, RCX, RDX, R8 through R11, XMM0 through XMM5) can hold anything, because no caller may assume otherwise.

### What WIE does here

No full `CONTEXT64` struct exists, and neither does a `RegFile` to `CONTEXT64` conversion. The dispatcher snapshots a `ThreadContext` through `engine.snapshot_thread_context()` and walks `UnwindContext`; the final register restore is `engine.restore_thread_context` plus `write_rip`, `write_rsp`, `write_rax` and `write_rdx` in `seh.rs::run_next_step`.

## 10. JIT integration

Cranelift-compiled blocks would need unwind metadata only if `lookup_function_entry` could see a JIT block address. Three approaches exist:

1. **Emit `.pdata` and `.xdata` per block.** Cranelift can generate `UNWIND_INFO` when `unwind_info = true` is set, giving each compiled block a `RUNTIME_FUNCTION` entry, and the JIT code range can be registered as a function table through `RtlAddFunctionTable`. This is the cleanest approach.
2. **`RtlInstallFunctionTableCallback`.** Register a callback that returns a synthetic `RUNTIME_FUNCTION` for a given RIP. The callback describes the Cranelift frame layout: a standard prologue (save LR, push frame pointer) and a fixed stack allocation, so no per-block metadata is needed.
3. **Trap and redirect.** If the dispatcher reaches a JIT code address with no function table entry, fall through to the iced interpreter path, which has a normal `.pdata` entry. The simplest MVP, but it means exceptions in hot JIT code always fall back to iced.

None of the three is used. `unwind_info` stays `false` (`wie-cpu/src/jit/engine.rs`), so compiled blocks register no unwind metadata and no function-table callback exists. It is also not needed: the dispatcher unwinds guest stack frames whose RIPs are all guest VAs, so `lookup_function_entry` never sees a JIT block address.

## 11. Where the code lives

### Metadata foundation

- `RuntimeFunction`, `UnwindInfo` and `UnwindCode` structs in `wie-winapi/src/exception/mod.rs`, following the PE/COFF specification section 5.
- `.pdata` parsing: `wie_winapi::exception::parse_pdata` reads the raw section bytes into a sorted `Vec<RuntimeFunction>`, and `wie-runtime/src/session/init.rs` registers the main module's table as `SyncState.function_tables[image_base]`. Loaded DLLs register no table, so unwinding through a DLL frame falls back to the leaf path.
- `SyncState.function_tables: HashMap<u64, Vec<RuntimeFunction>>` (`sync_obj.rs`) maps image base to sorted entries.
- `exception::lookup_function_entry(&sync, control_pc)` returns `Option<FunctionEntry>` by range-checking each module table and binary-searching by `BeginAddress`.

### Virtual unwinding

- `exception::virtual_unwind(read_mem, image_base, entry, ctx)` in `wie-winapi/src/exception/unwind.rs` interprets the UWOP codes and returns the caller's `UnwindContext` plus an `UnwindResult` (handler RVA, language-data DWORD, embedded-LSDA VA).
- Leaf functions (no unwind data) pop the return address through `unwind_leaf`; chained unwind info recurses into the chained `UNWIND_INFO`. **Epilogue detection is not implemented.**
- The Mingw LSDA walk lives in the same module: `find_landing_pad_ex` (catch matching with a type filter and handler switch value) and `find_cleanup_landing_pad` (action-index-0 cleanup pads), with `DW_EH_PE` encodings in `exception/dwarf.rs`.
- The register shape is `UnwindContext`, not a `CONTEXT64`, and no `RegFile` to `CONTEXT64` conversion exists (section 9).

### Exception dispatch

- Entry: `kernel32/misc/mod.rs::handle_raise_exception` to `seh::dispatch_exception` (which recovers the `ThrowPayload`); `ucrt/misc.rs::handle_cxx_throw_exception` to `seh::dispatch_exception_with_payload`; runtime faults to `seh::dispatch_hardware_fault`.
- `seh::search_and_plan` walks frames once through `unwind_one` and produces a `Vec<SehStep>` of `Action`, `MsvcCatch` and `Jump`. `begin_or_finish` stores a `SehPending` per TID in `state.kernel.seh_pending`, `run_next_step` executes the steps, and guest continuations return through the `seh_continue_trampoline_va` fake VA into `seh::continue_pending` (`pump.rs` or `mt_runtime.rs`).
- MSVC catch funclets are called with RDX as the establisher and RAX as the continuation IP on return (`SehStep::MsvcCatch` plus `continue_pending`). Mingw landing pads are entered by register restore (`SehStep::Jump`); cleanup pads end in `_Unwind_Resume` to `RtlUnwindEx` to `forced_unwind_to`, which drains the next pending step (`has_cleanup_resume`).
- Register restore is `engine.restore_thread_context` plus `write_rip`, `write_rsp`, `write_rax` and `write_rdx` in `run_next_step`. There is no `RtlRestoreContext` and no guest personality call.

### C++ integration

- `handle_cxx_throw_exception` (`ucrt/misc.rs`) builds the C++ exception record and enters SEH dispatch rather than aborting the session.
- The Mingw-w64 micro-exes exercise the same path: `throw int; catch(int)`, destructor cleanup between throw and catch, and `__CxxFrameHandler3` `FuncInfo` parsing through `msvc_eh.rs`.

### JIT unwind metadata

Cranelift emits no unwind metadata (`unwind_info = false` in `wie-cpu/src/jit/engine.rs`). JIT blocks do not need it, because the unwind walk only ever sees guest RIPs.

## 12. What WIE does not implement

| Component | Handled by |
| --- | --- |
| Type info comparison (RTTI) | Host: `msvc_eh::handler_matches` (CatchableType RVAs) and `match_action` in `exception/unwind.rs` (typeinfo pointer) |
| Destructor calls during unwind | Guest code, dispatched by the host: MSVC `UnwindMap` action RVAs (`SehStep::Action`) and Mingw cleanup pads (`SehStep::Jump`) |
| Exception object construction and destruction | Guest CRT, heap-allocated by `__cxx_throw_exception` |
| Stack cookie (`/GS`) checks | Guest code, compiled into the binary |
| `SetUnhandledExceptionFilter` logic | Host stub `handle_set_unhandled_exception_filter` ignores the filter and returns NULL (`kernel32/misc/mod.rs`) |
| `longjmp` and `setjmp` | A separate mechanism, not exception-based |
| Vectored exception handlers | Nothing: `RtlAddVectoredExceptionHandler` is not implemented |
| Epilogue-region unwinding | Nothing: the UWOP interpretation assumes RIP is in the prologue |
| `.pdata` for loaded DLLs and JIT blocks | Nothing: only the main module registers a table |

## 13. References

- Microsoft PE/COFF specification section 5 (x64 exception handling).
- `except_x64.c` in the Wine source (`dlls/ntdll/unwind/`).
- The Rust `pelite` crate, as a reference for `.pdata` parsing.
- `_CxxThrowException` and `__CxxFrameHandler3` signatures from the MSVC CRT headers.
- Windows Internals Part 1, chapter 3 (exception dispatching).
- Itanium C++ ABI section 6 (personality function and LSDA layout), for Mingw-w64.
- `libstdc++-v3/libsupc++/eh_personality.cc`, the reference implementation of `__gxx_personality_v0`.

## Related pages

- [WinAPI handling](winapi-handling): the dispatch path that reaches `RaiseException` and `_CxxThrowException`.
- [CPU and memory](cpu-and-memory): the register file and guest memory the unwinder reads.
- [VM backend](vm): the engine whose frames this unwinder never has to see.
- [Architecture](Architecture): where `wie-winapi` and `wie-runtime` sit.
- [Testing model](testing-model): how the micro-exes that exercise these paths are run.
