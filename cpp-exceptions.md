# C++ exception handling on Windows x64

This page follows one `throw` from the compiler down to the catch block, and says where WIE does each step.

The division of labour is what to hold onto. WIE hosts the machine-code machinery: it parses `.pdata` function tables, walks the stack, and runs the [SEH](https://en.wikipedia.org/wiki/Microsoft-specific_exception_handling_mechanisms#Structured_Exception_Handling) dispatch loop. It does the type matching itself too. The guest [CRT](https://en.wikipedia.org/wiki/C_standard_library) still owns the exception object and the destructor code, which WIE invokes through guest trampolines: UnwindMap actions and MSVC catch funclets. The guest personality functions `__CxxFrameHandler3` and `__gxx_personality_seh0` are never called.

## TL;DR

- A `throw` cannot be a `call`. Skipping frames means restoring every non-volatile register and jumping to an address that is not on the stack, so the work needs metadata, an unwinder and a dispatcher.
- `.pdata` gives one `RUNTIME_FUNCTION` per function, 12 bytes. `.xdata` holds the `UNWIND_INFO` and the `UWOP` codes that reverse a prologue.
- The dispatcher makes two passes. Pass 1 finds a frame willing to catch. Pass 2 unwinds toward it, running destructors on the way.
- The language-specific handler is the only hard part, because MSVC and Mingw describe catches in completely different formats: `FuncInfo` against the Itanium LSDA.
- WIE reimplements layers 1 to 3 host-side and does the catch matching itself. It calls into layer 4 only for the guest code a personality function would have run: destructor bodies and MSVC catch funclets.
- MSVC catch funclets are **CALLed**, not jumped into, because they return their continuation IP in RAX.
- There is no full `CONTEXT64`, no `RtlRestoreContext`, no VEH chain and no JIT unwind metadata. Each absence is deliberate.

## 1. Why a `throw` is not a function call

A normal WinAPI call in WIE ends in one stack frame:

```text
guest calls HeapAlloc → fake VA hit → host handler runs → return_from_win64_api(RAX) → guest resumes
```

The handler reads guest registers for its arguments, does its work, sets RAX, and the guest continues at the next instruction. A C++ `throw` needs something else:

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

At the throw, the stack grows downward like this:

```text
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

No `call`/`ret` sequence can do this. A `ret` restores nothing but RIP, while exception handling has to restore every non-volatile register, and where those values live differs per function. A `ret` also only jumps to the address it popped, which is never the catch block.

The hardware has no "unwind N frames and restore all registers" instruction, so the OS builds one from three pieces:

- **Metadata** describing each function's stack layout: `.pdata` and `.xdata`.
- **An unwinder** that reads the metadata and reverses the prologue.
- **A dispatcher** that walks the stack, asks each frame whether it can handle the exception, and unwinds to the one that says yes.

## 2. The dispatch loop

### Step 1: the compiler turns `throw` into a CRT call

For `throw std::runtime_error("bad");` the compiler emits an allocation, a constructor call and a call to `__cxx_throw_exception` that never returns. That function lives in the C++ runtime library: libstdc++ for Mingw, msvcrt for MSVC. It builds the OS-level exception record and calls the OS:

```cpp
struct {                  // EXCEPTION_RECORD
    uint32_t code;
    uint32_t flags;
    void*    record;
    void*    address;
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
```

The code `0xE06D7363` is how the dispatcher tells a C++ exception from an access violation at `0xC0000005` or a deliberate crash. Mingw's `_Unwind_RaiseException` uses `0x20474343` instead, and WIE recognises both.

### Step 2: `RaiseException` enters the dispatcher

`RaiseException` stores the `EXCEPTION_RECORD` on the guest stack and calls `RtlDispatchException` with the record and the current register context. The OS understands three things and nothing else: how to look up a function's unwind info through `RtlLookupFunctionEntry`, how to reverse a prologue through `RtlVirtualUnwind`, and how to call the function's registered handler. Everything C++-specific lives inside that handler: type matching, destructor execution and the catch block address. Section 7 has the loop itself.

### Step 3: the language-specific handler decides

When the dispatcher finds a frame with `UNW_FLAG_EHANDLER` set, it calls the function pointer stored in the `.xdata`:

```text
__gxx_personality_v0(
    EXCEPTION_RECORD* record,     // 0xE06D7363 plus the typeinfo pointer
    void*            image_base,  // base address of the module
    CONTEXT*         context,     // registers at the throw site
    void*            handler_data // FuncInfo for MSVC, LSDA for Itanium
)
```

The handler then:

1. Reads `record.ExceptionCode` and checks for `0xE06D7363`.
2. Extracts the thrown typeinfo from `record.ExceptionInformation[2]`.
3. Reads the function's handler table from the handler data area: `FuncInfo` for MSVC, the call-site table for Itanium.
4. Finds the entry covering `context.Rip`.
5. Compares each catch type in that entry against the thrown typeinfo through RTTI.
6. On a match, computes the landing pad address, adjusts the exception object pointer for pointer-to-base conversion, writes that pointer into RCX as the catch parameter, and either returns `ExceptionCollidedUnwind` for MSVC or rewrites `CONTEXT.Rip`.
7. On no match, records that cleanup is needed for unwind-only handlers and returns `ExceptionContinueSearch`.

### Step 4: the two-pass model

**Pass 1, the search pass.** Walk from `inner()` up to `main()` asking each handler whether it can catch this. No destructors run, so the pass has no side effects. It stops at `main()`, whose handler has a catch for `std::runtime_error`.

**Pass 2, the unwind pass.** Walk from the throw site to the catching frame, calling each handler with the terminate action so destructors run, then unwind past the frame. `inner()` runs its destructors, then `outer()`, then `main()` jumps to the catch block with RSP restored and RIP at the catch address.

The catch block then runs with the stack as it was when `main` called `outer`, as if `outer` had returned normally.

### Step 5: destructor cleanup

Objects between the throw and the catch need their destructors called. Cleanup entries in the call-site table, or unwind-only handlers, do that.

```cpp
void outer() {
    std::string s = "hello";   // destructor must run if exception passes through
    inner();                   // throws
}
```

The compiler generates two entries for `outer`:

| RIP range | Action | Handler |
| --- | --- | --- |
| `[call inner ... throw]` | Call the destructor of `s`, then re-throw | Yes (cleanup) |
| `[rest of function]` | No handler | No |

During pass 2 the dispatcher calls the handler with the cleanup action, which emits code that calls `s.~string()` and returns continue-unwind.

## 3. Why the language handler is the hard part

The `.xdata` parses generically, the UWOP codes are well defined and the stack walk is arithmetic. The language-specific handler is hard because the compiler-generated EH data structures differ between MSVC and Mingw:

| Compiler | Handler function | Data structure | Magic |
| --- | --- | --- | --- |
| **MSVC** | `__CxxFrameHandler3` | `FuncInfo`, `TryBlockMapEntry`, `HandlerType` | `0x19930520`, `0x19930521` or `0x19930522` |
| **Mingw-w64** | `__gxx_personality_v0` | Itanium LSDA: call-site table, type table | DWARF-based `.gcc_except_table` |
| **Clang (Windows)** | `__CxxFrameHandler3`, MSVC-compatible, or custom | Same as MSVC | Same magics |

These live in different sections, `.xdata` for MSVC and `.gcc_except_table` for Mingw, and describe catches in completely different ways.

WIE's split is **host-side parsing with guest-side actions**:

- **Host side**, `seh.rs` plus `exception/`: WIE parses both `FuncInfo` and the Itanium LSDA out of guest memory, does the catch type matching itself, and plans the transfer as a list of `SehStep`s. The personality RVA in `.xdata` is used only to locate the language data, and the dispatcher never calls `__CxxFrameHandler3` or `__gxx_personality_seh0`. Guest code that reaches the `__c_specific_handler` import directly gets a host stub that returns continue-search.
- **Guest side**: only the destructor actions, which are MSVC `UnwindMap` action RVAs, and the MSVC catch funclets run as guest code, entered through `setup_guest_call` with the SEH continue trampoline as the return address.

The tradeoff: this avoids a host stop on every CRT import inside a personality function, at the cost of reimplementing catch matching host-side.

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

WIE implements layers 1 to 3, the OS machinery. Layer 4 belongs to the guest, and WIE only bridges into it.

## 5. Layer 1: PE unwind metadata

Every x64 [PE](https://en.wikipedia.org/wiki/Portable_Executable) image has an exception directory pointing at two sections:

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
| 0 | `UWOP_PUSH_NONVOL` | Push a nonvolatile integer register: RBP, RBX, RDI, RSI, R12-R15 |
| 1 | `UWOP_ALLOC_LARGE` | `sub rsp, large_value`, over 128 bytes and up to 512K |
| 2 | `UWOP_ALLOC_SMALL` | `sub rsp, small_value`, 8 to 128 bytes in 8-byte steps |
| 3 | `UWOP_SET_FPREG` | Establish a frame pointer: `lea rbp, [rsp + offset]` |
| 4 | `UWOP_SAVE_NONVOL` | Save a nonvolatile register at `[rsp + offset]` |
| 5 | `UWOP_SAVE_NONVOL_FAR` | Save at a large offset, for a frame of 64KB or more |
| 6 | `UWOP_SAVE_XMM128` | Save an XMM register at `[rsp + offset]` |
| 7 | `UWOP_SAVE_XMM128_FAR` | Save XMM at a large offset |
| 8 | `UWOP_PUSH_MACHFRAME` | Push a trap, exception or interrupt machine frame |

Unwind codes are stored in reverse execution order: the last prologue instruction comes first.

**What WIE does here.** `parse_pdata` reads the raw section bytes into a sorted `Vec<RuntimeFunction>` at session init, and the runtime registers the result under the module's image base. `.xdata` is not pre-parsed; it stays in guest memory and is read lazily while unwinding. `lookup_function_entry` range-checks each registered module table, then binary-searches by `BeginAddress` for the covering `RuntimeFunction`. Only the main module registers a table: `RtlAddFunctionTable` is not implemented, so a RIP with no covering entry falls back to the leaf unwind path, and Cranelift emits no metadata and installs no callback, so a JIT block address never reaches `lookup_function_entry`.

## 6. Layer 2: stack unwinding

`RtlVirtualUnwind` reverses one function's prologue. Given a context with RIP inside a function, it produces the caller's context. Each code in the `UNWIND_INFO` reverses its own prologue operation: `PUSH_NONVOL` steps RSP down 8 and loads the named GPR from it, `ALLOC_SMALL` moves RSP up by `info * 8 + 8`, `ALLOC_LARGE` takes one scaled 16-bit slot when `info == 0` and two unscaled slots otherwise, and `PUSH_MACHFRAME` steps RSP past the machine frame, 24 bytes or 32 with an error code. `SAVE_NONVOL` and `SAVE_XMM128` load the register from the frame base plus the slot offset, scaled by 8 or 16, and the `_FAR` forms read two slots. When `FrameRegister` is set, that base is `fp_val - FrameOffset * 16` rather than the live RSP.

After the codes, RSP sits past the return address: pop it into RIP, advance RSP by 8, and return the handler pointer and data when `info.Flags & UNW_FLAG_EHANDLER` is set.

Three edge cases:

- **Leaf functions** have no `.pdata` entry: `rsp += 8`, pop RIP, no handler.
- **Chained unwind info**, `UNW_FLAG_CHAININFO`, points at another `UNWIND_INFO` for the parent function, so follow the chain.
- **An epilogue in progress** means the unwind codes do not apply: pop the return address and stop.

**What WIE does here.** `virtual_unwind` is a pure function that reads guest memory. The register shape is an `UnwindContext` with RIP, RSP, GPR[0..15] and XMM[0..15], and no RFLAGS or segment registers. It returns an `UnwindResult` carrying the handler RVA, the handler data and the exception data VA, so the dispatcher can match a handler or keep unwinding. Leaf functions and chained info are handled. **Epilogue detection is not implemented**: the UWOP interpretation assumes RIP is in the prologue region.

## 7. Layer 3: the dispatcher

`RtlDispatchException` implements the two-pass model. WIE reimplements both passes host-side with its own symbols, `dispatch_exception`, `search_and_plan` and `continue_pending`, and never calls the guest's `RtlDispatchException`. The pseudocode below is the canonical Windows flow:

```text
RtlDispatchException(record, ctx):
    // Pass 1: find a handler
    frame_ctx = *ctx
    while true:
        entry = RtlLookupFunctionEntry(frame_ctx.Rip)
        if entry == null:
            unwind_leaf(&frame_ctx)
            if frame_ctx.Rsp == 0:
                goto no_handler
            continue
        info = read_unwind_info(entry.UnwindData)
        if info.Flags & UNW_FLAG_EHANDLER:
            disposition = call_handler(info.handler, &record, info.image_base,
                                      &frame_ctx, info.handler_data)
            if disposition == HANDLER_FOUND:
                goto pass_2(record, ctx, &frame_ctx)
        RtlVirtualUnwind(&frame_ctx, entry)

    no_handler:
        RtlRaiseStatus(STATUS_FATAL_APP_EXIT)

pass_2(record, ctx, target_ctx):
    // Pass 2: unwind toward it, running destructors
    unwind_ctx = *ctx
    while unwind_ctx.Rip != target_ctx.Rip:
        entry = RtlLookupFunctionEntry(unwind_ctx.Rip)
        info = read_unwind_info(entry.UnwindData)
        if info.Flags & (UNW_FLAG_EHANDLER | UNW_FLAG_UHANDLER):
            call_handler(info.handler, &record, info.image_base,
                         &unwind_ctx, info.handler_data, ACTION_TERMINATE)
        RtlVirtualUnwind(&unwind_ctx, entry)

    RtlRestoreContext(&target_ctx)   // never returns
```

`RtlRestoreContext` writes the context's registers into the CPU and jumps to `target_ctx.Rip`. In WIE that means writing the register file and RIP back into the `CpuEngine`.

**What WIE does here.**

*Entry points.* `KERNEL32!RaiseException` reaches `handle_raise_exception`, which calls `seh::dispatch_exception` and recovers a `ThrowPayload` from the register arguments or from an `EXCEPTION_RECORD*` in RCX. MSVC's `_CxxThrowException` arrives through the same path, with a payload carrying the exception object and the `ThrowInfo`. Guest hardware faults, an access violation or a divide by zero, reach `seh::dispatch_hardware_fault` from the runtime pump.

*Search and plan.* `dispatch_exception_with_payload` snapshots the `ThreadContext`, reads the throw site from the guest stack, and calls `search_and_plan`. That walks frames with `unwind_one`, which pairs `lookup_function_entry` with `virtual_unwind` and pops leaf frames, and resolves a catch with `resolve_landing_pad`: MSVC `FuncInfo` through `msvc_eh::find_msvc_catch`, or the Itanium LSDA through `find_landing_pad_ex`.

Instead of returning a disposition, pass 1 **plans** pass 2 as a `Vec<SehStep>` with three step kinds: `Action` for an MSVC `UnwindMap` destructor RVA, `MsvcCatch` for a funclet call, and `Jump` for a Mingw landing pad.

*Step execution.* `begin_or_finish` stores the steps in `state.kernel.seh_pending[tid]` and `run_next_step` executes the front one. When guest code returns through the trampoline, the runtime pump or the MT worker calls `seh::continue_pending`, which pops the next step. For a returned MSVC catch funclet it treats RAX as the continuation IP and resumes the catching function.

*Register restore.* The terminal `SehStep::Jump` or `SehStep::MsvcCatch` restores the catch frame's GPRs, XMMs, RSP and RIP through `engine.restore_thread_context` plus `write_rip`, `write_rsp`, `write_rax` and `write_rdx`. There is no `RtlRestoreContext` symbol.

*`RtlUnwindEx`.* `handle_rtl_unwind_ex` calls `seh::forced_unwind_to`. When a Mingw cleanup landing pad left `expect_cleanup_resume` set, this drains the next planned step through `continue_pending`. Otherwise it walks frames with `unwind_one` until `target_frame_rsp` or `target_ip` and restores the resulting context.

*The handler bridge.* The host never calls the guest language-specific handler, so there is no disposition to read back from RAX. The only guest-returned value WIE consumes is the MSVC catch funclet's continuation IP.

## 8. Layer 4: the C++ runtime

Layer 4 runs inside the guest, and WIE only bridges into it.

### `FuncInfo` (MSVC)

Each function with try/catch has a `FuncInfo` table that the handler data in `.xdata` points at:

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

Mingw and other Itanium [ABI](https://en.wikipedia.org/wiki/Application_binary_interface) targets describe the same information in a language-specific data area:

```c
struct LSDA {
    uint8_t  lpStartEncoding;      // DWARF encoding for landing pad base
    uint8_t  ttypeEncoding;        // DWARF encoding for type info table
    uint8_t  call_site_encoding;   // DWARF encoding for call site entries
    // call-site table: [start_offset, length, landing_pad, action_index]
    // action table:    [type_index, next_action]; type 0 is catch-all, negative is cleanup
    // type table:      [typeinfo pointers], used with ttype_encoding for RTTI matching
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

Steps 3 and 4 above are that algorithm seen from the guest side: read the handler table, find the entry covering the throw site, compare its catch types against the thrown typeinfo, then either land in the matching catch or run the cleanup handler and continue unwinding.

### What WIE does here

The split from section 3 applies unchanged here: the personality and frame handlers are never invoked, and only the guest code they would have run executes, as three step kinds.

- `SehStep::Action`: MSVC `UnwindMap` destructor RVAs collected by `msvc_eh::collect_unwind_actions`, entered through `setup_guest_call` with RDX as the establisher frame and RA as `seh_continue_trampoline_va`.
- `SehStep::MsvcCatch`: the matched MSVC catch funclet, called with the catch object placed at the `HandlerType.dispCatchObj` slot by `place_msvc_catch_object`. On return, RAX holds the continuation IP.
- `SehStep::Jump`: a Mingw or Itanium landing pad, entered by restoring the catch frame's registers. Intermediate cleanup pads end in `_Unwind_Resume`, which reaches `RtlUnwindEx` and then `forced_unwind_to`, continuing with the next pending step.

Type matching is host-side. MSVC compares `ThrowInfo` `CatchableType` RVAs against `HandlerType.typeRva` through `msvc_eh::handler_matches`. Mingw compares the thrown typeinfo pointer against the LSDA type table through `match_action`. Catch-all `...` matches without a type table.

## 9. Register contexts: no `CONTEXT64`

WIE does not maintain the full 1232-byte OS `CONTEXT64`. Exception handling uses two smaller shapes, both indexed by GPR number with RAX at 0 through R15 at 15:

```rust
// thread-switch snapshot, also the dispatch entry and exit shape
pub struct ThreadContext {
    pub gpr: [u64; 16],      // RAX..R15
    pub xmm: [u128; 16],     // XMM0..XMM15
    pub rip: u64,
    pub rflags: Rflags,
}

// what the unwinder walks
pub struct UnwindContext {
    pub rip: u64,
    pub rsp: u64,
    pub gpr: [u64; 16],
    pub xmm: [u128; 16],     // only indices 6..=15 are restored
}
```

`RtlCaptureContext` writes a **partial** `CONTEXT64` subset into the guest buffer, so filter expressions that read the context see a plausible shape: ContextFlags at +0x30, Rflags at +0x44, RAX through R15 at +0x78 through +0xF8, RIP at +0xF8, and XMM0 through XMM15 at +0x100, 16 bytes each. This is a compatibility subset, and WIE never parses a full `CONTEXT64` back.

### Why the smaller shape is enough

The unwinder only ever restores non-volatile registers: RBX, RBP, RDI, RSI, R12 through R15 and XMM6 through XMM15. The UWOP codes only ever name registers the function saved, and those are exactly the non-volatiles. Volatile registers can hold anything, because no caller may assume otherwise. No `RegFile` to `CONTEXT64` conversion exists, because nothing needs one.

## 10. JIT integration

Cranelift-compiled blocks would need unwind metadata only if `lookup_function_entry` could see a JIT block address. Three approaches exist: emit `.pdata` and `.xdata` per block from Cranelift itself, register a synthetic-entry callback through `RtlInstallFunctionTableCallback`, or let a JIT address with no entry fall through to the iced interpreter. None is used. `unwind_info` stays `false`, so compiled blocks register no metadata and no callback exists. It is also not needed: the dispatcher unwinds guest stack frames whose RIPs are all guest VAs, so `lookup_function_entry` never sees a JIT block address.

## 11. Where the code lives

Paths below are relative to `crates/`.

| Concern | Path |
| --- | --- |
| `RuntimeFunction`, `UnwindInfo`, `UnwindCode`, `UnwindContext`, `parse_pdata`, `lookup_function_entry` | `wie-winapi/src/exception/mod.rs` |
| `virtual_unwind`, `unwind_one`, `find_landing_pad_ex`, `match_action` | `wie-winapi/src/exception/unwind.rs` |
| `DW_EH_PE` decoding | `wie-winapi/src/exception/dwarf.rs` |
| `FuncInfo` parsing, `find_msvc_catch`, `handler_matches`, `collect_unwind_actions`, `place_msvc_catch_object` | `wie-winapi/src/msvc_eh.rs` |
| `dispatch_exception`, `search_and_plan`, `run_next_step`, `continue_pending`, `forced_unwind_to`, `setup_guest_call`, the SEH continue trampoline | `wie-winapi/src/seh.rs` |
| `RaiseException`, `RtlUnwindEx`, `RtlCaptureContext` and `SetUnhandledExceptionFilter` stubs | `wie-winapi/src/kernel32/misc/mod.rs` |
| Function table registry, `SyncState.function_tables` | `wie-winapi/src/sync_obj.rs` |
| Table registration at session init | `wie-runtime/src/session/init.rs` |
| Pump boundaries that run guest continuations | `wie-runtime/src/session/pump.rs` |
| MT worker continuations | `wie-runtime/src/mt_runtime.rs` |
| `ThreadContext` | `wie-cpu/src/regs.rs` |
| Cranelift `unwind_info = false` | `wie-cpu/src/jit/engine.rs` |

## 12. What WIE does not implement

| Component | Handled by |
| --- | --- |
| Type info comparison (RTTI) | Host: `msvc_eh::handler_matches` for CatchableType RVAs, `match_action` for the typeinfo pointer |
| Destructor calls during unwind | Guest code, dispatched by the host: MSVC `UnwindMap` action RVAs and Mingw cleanup pads |
| Exception object construction and destruction | Guest CRT, heap-allocated by `__cxx_throw_exception` |
| Stack cookie (`/GS`) checks | Guest code, compiled into the binary |
| `SetUnhandledExceptionFilter` logic | Host stub ignores the filter and returns NULL |
| `longjmp` and `setjmp` | A separate mechanism, not exception-based |
| Vectored exception handlers | Nothing: `RtlAddVectoredExceptionHandler` is not implemented |
| Epilogue-region unwinding | Nothing: the UWOP interpretation assumes RIP is in the prologue |
| `.pdata` for loaded DLLs and JIT blocks | Nothing: only the main module registers a table |

## 13. References

- Microsoft PE/COFF specification section 5, x64 exception handling.
- `except_x64.c` in the Wine source, under `dlls/ntdll/unwind/`.
- The Rust `pelite` crate, as a reference for `.pdata` parsing.
- `_CxxThrowException` and `__CxxFrameHandler3` signatures from the MSVC CRT headers.
- Windows Internals Part 1, chapter 3, exception dispatching.
- Itanium C++ ABI section 6, personality function and LSDA layout, for Mingw-w64.
- `libstdc++-v3/libsupc++/eh_personality.cc`, the reference implementation of `__gxx_personality_v0`.

## Related pages

- [WinAPI handling](winapi-handling): the dispatch path that reaches `RaiseException` and `_CxxThrowException`.
- [CPU and memory](cpu-and-memory): the register file and guest memory the unwinder reads.
- [VM backend](vm): the engine whose frames this unwinder never has to see.
- [Architecture](Architecture): where `wie-winapi` and `wie-runtime` sit.
- [Testing model](testing-model): how the micro-exes that exercise these paths are run.
