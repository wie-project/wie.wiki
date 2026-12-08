# Architecture decision records

An ADR here records one decision that shaped WIE, the evidence behind it, and what
it costs. Most were written before implementation and then annotated afterwards
with what the tree actually did, so several carry dated follow-up notes where the
original premise did not survive contact with the code. Read the notes before
quoting a number from the Context section.

Each record follows the same shape: `Status`, a one-line summary, then context,
decision, alternatives, consequences, validation and reversibility. Where a later
decision supersedes part of an earlier one, both pages say so.

Status values:

| Status | Meaning |
| --- | --- |
| Accepted | Decided and implemented. Follow-up notes record deviations. |
| Proposed | Decided in principle, not built. |
| Blocked | Cannot be implemented until an external constraint moves. |

## Presentation and frames

| Number | Title | Status | Decision |
| --- | --- | --- | --- |
| 0001 | [Aligned pooled frame](0001-aligned-pooled-frame) | Accepted · 2026-08-26, partly superseded 2026-11 | Pool guest frames behind a per-HWND spare pool so steady-state publishes allocate nothing. The 64 px pitch padding was later retired. |
| 0003 | [Present channel](0003-present-channel) | Accepted · 2026-09-02 | Move host-visible frame state into a lock-free `PresentChannel` so the presenter never takes the WinAPI lock the guest holds. |

## CPU and JIT

| Number | Title | Status | Decision |
| --- | --- | --- | --- |
| 0002 | [Direct register ABI](0002-direct-register-abi) | Accepted · 2026-08-26, direct-register half still open | Keep guest GPRs in native callee-saved registers across a block chain. The ABI proved inexpressible through Cranelift; the shipped hop still crosses `JitCtx`. |
| 0004 | [Per-engine guest heap layout](0004-per-engine-guest-heap-layout) | Accepted · 2026-11-23, implemented 2026-10-03 | Move the JIT's UCRT heap layout off process-global statics onto `JitCtx` and `JitShared`, so two sessions cannot alias each other's heap. |
| 0007 | [Operation-class table](0007-opclass-table) | Accepted · 2026-11-23 | One `OpClass` table feeds both JIT admission and lowering, so an admitted-but-unlowerable instruction becomes a compile error instead of a silent `iconst 0`. |
| 0010 | [Direct register ABI, second pass](0010-direct-register-abi) | Blocked for the ABI · 2026-10-03, scoped partial win refuted | The full ABI is blocked by Cranelift's lack of fixed-register binding, not by the result window. The one partial win was tried, measured null, and reverted. |

## WinAPI and runtime architecture

| Number | Title | Status | Decision |
| --- | --- | --- | --- |
| 0005 | [Capability traits](0005-capability-traits) | Accepted · 2026-11-23 | Give state clusters named capability traits (`ConsoleAccess`, `PresentAccess`, `LastErrorAccess`, formerly `WindowDialogAccess`) so handlers narrow through a compiler-checked seam instead of a bare `&mut WinApiState`. |
| 0006 | [WinAPI port module](0006-winapi-port-module) | Accepted · 2026-11-23 | Publish `wie_winapi::port` as the crate's only surface for `wie-runtime`, enforce it with a CI gate, and drop `wie-cli`'s direct dependency on `wie-winapi`. |
| 0008 | [Control trait](0008-control-trait) | Proposed · 2026-10-01 | Put paint, dispatch, dirty-rect and invalidate behind one `Control` trait per control kind, unifying the two invalidation schemes first. |
| 0009 | [Census derivation](0009-census-derivation) | Accepted · 2026-11-23, 11 of 19 modules | Derive each soft-API export census from the dispatch rows it describes, so the two cannot drift, and keep a guard test for the modules where dispatch legitimately accepts more names than it advertises. |

## Reading the numbers

Two habits will keep you out of trouble with these pages.

- **A dated note beats the section above it.** Several Context sections are the
  measurements a decision was made on, kept as the record of why it was made.
  Where a later note says a figure did not reproduce, the note wins.
- **Superseded is not deleted.** ADR 0002 and ADR 0010 both describe the same
  direct-register hand-off; 0010 supersedes three of 0002's load-bearing claims
  and says which. Read them in that order.

Related pages: [Architecture](Architecture) for the crate-by-crate design,
[Where time goes](where-time-goes), [Perf backlog](perf-backlog) and
[DOOM Retro performance](perf-doom) for the measurements several of these
decisions were judged against.
