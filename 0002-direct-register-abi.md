# ADR 0002: Direct block-to-block register hand-off + SSA rflags

Status: Accepted · 2026-08-26 — grill-with-docs Q8

> **Summary:** Keep guest GPRs in native callee-saved registers across a block
> chain so a chained successor skips the `JitCtx` load/store round-trip, and make
> rflags SSA booleans. The register half turned out to be inexpressible through
> Cranelift, and both env knobs were deleted in 2026-09; what ships is a nested
> C-ABI `call` with a monomorphic edge IC and a chain table.

## Context

After Q3/B (pooled JIT workers), the throughput limiter measured at
`jit-architecture-review.md:42` was the per-block `JitCtx` round-trip: every
compiled block loaded all live GPRs on entry and stored dirty ones on exit, even
when chained to a successor that changes one or two registers. 750 k transitions
at 364 M instructions cost ~15 ms of load/store traffic, stealing memory
bandwidth from the pooled surface blits (Q2/D) and capping `long_loop` at ~16 M
insn/s against the Q1/D target of 50 M.

## Decision

A fixed native ABI for chained execution:

1. Guest GPRs stay in native callee-saved registers across chains (`x19–x28` =
   `rax…r15` in fixed order, `x14` = rflags carrier).
2. `block → chain_lookup → successor` chains via `b`/`br` that keep live
   registers in place. Only the dispatcher fallback (miss, SMC invalidate,
   fake-VA host stop) spills and restores through `JitCtx`.
3. `rflags` become SSA `i1` booleans per ALU op (`PendingFlags` → `zf, sf, cf,
   of` SSA), so `test; je` consumes ZF directly without packed-bit pack/unpack.

The note at the end of this record, dated 2026-09-25, retires two of the knobs
named below. Read the dated notes before treating the decision text as current.

## Alternatives considered

- **Keep the `JitCtx` round-trip (A).** No risk, but it cannot reach Q1/D
  (50 M insn/s) while presenting.
- **Larger traces only (B).** Fewer boundaries, but it still copies at each one.
  Orthogonal, so it stays a follow-up (`WIE_JIT_TRACE`) behind the same flag.

## Consequences

- New codegen prologue/epilogue in `wie-cpu/src/jit/lower/*` and the `engine.rs`
  trampoline.
- Shadow stack and chain table are unchanged; only the spill sites change.
- Expected: `long_loop` 0.25 s → ≤0.10 s, ~10 ns per boundary saved plus
  store-forward stalls removed.

## Validation

`cargo nextest` plus a `criterion` `long_loop` against the `WIE_CPU=iced` oracle,
per-block transition counters from `run_until_stop`, and `gen_bumps` stability.
**Wave3 default on.** The harness is a 40 s `WIE_RUNTIME_PROFILE=1` capture with
`wake→present` P95 <16.6 ms and `long_loop` pooled. Opt out with
`WIE_JIT_DIRECT_REGS=0` for the matrix (it was `WIE_JIT_DIRECT_REGS=1` gated).

## Reversibility

Default **on**; opt out with `WIE_JIT_DIRECT_REGS=0`/`false`/`off` to restore the
existing `JitCtx` spill path. Wave3 flipped the gate, which had been opt-in.

## Implementation status (2026-09-05 feasibility pass)

**Feasibility pass complete; staged implementation begun.** Findings.

- **Spill-site enumeration** (the per-edge cost this ADR removes): dispatcher
  entry mass-copy (`pipeline.rs run_compiled`), block-entry live-GPR/rflags loads
  (`lower/mod.rs compile_block`), the per-chain-edge `writeback_gprs` plus
  successor reload (`lower/emit.rs emit_chain_or_exit`, executed on every block
  edge and the source of the 750 k-transitions tax), block-exit stores, and the
  dispatcher exit writeback. Full list in `docs/implementation-plan.md` Wave 3
  row 1.
- **Tail-call chaining: reverted to default-off, never landed.** Commit `f415d6b`
  switched chain hops to `return_call`/`return_call_indirect`
  (`WIE_JIT_TAILCHAIN`, default on), so the successor reuses the caller frame with
  no prologue/epilogue/ret per hop, and kept the `MAX_CHAIN_DEPTH` counter
  deliberately as the periodic dispatcher bounce. **Every block with a chain edge
  failed Cranelift verification on every platform**: only `CallConv::Tail`
  supports `return_call` in Cranelift 0.133, and the block signature must stay on
  the host default (`AppleAarch64`/`SystemV`) to remain callable from Rust as
  `extern "C"`, so the verifier rejected it with "calling convention `…` does not
  support tail calls". The gate went back to default-off (`WIE_JIT_TAILCHAIN=1`
  force-enables it for experiments) and the shipped hop is the nested-call plus
  `MAX_CHAIN_DEPTH` guard shape. Tail chaining stays viable only once the
  prologue stub below lets blocks adopt a tail-call-capable convention, or
  Cranelift lifts the restriction.
- **ABI constraint (the load-bearing finding).** Literal x19–x28 residency cannot
  be expressed through Cranelift under the standard aarch64 C ABI: a 17-result
  block signature does not fit the result register window, and no custom
  call-convention hook is available. The viable staged path is (1) tail-call
  chaining, blocked as above because Cranelift rejects `return_call` under every
  ABI convention the block signature can use, (2) a hand-written per-block
  prologue stub (the `trampolines.rs` pattern) that shuffles x19–x28/x14 against
  the C-ABI frame, with chaining linking the post-prologue body label, and (3)
  SSA rflags layered onto that stub boundary. `WIE_JIT_DIRECT_REGS` remains
  reserved for step 2. The SSA-rflags design is unchanged and ordered after the
  stub: pack/unpack deletion, `PendingFlags` → i1 booleans, `flag_cond` consuming
  ZF/SF/CF/OF directly.

## Status note (2026-09-25): inert surfaces removed

The Decision and 2026-09-05 sections above are the dated historical record and are
unchanged. Two of the knobs they name are no longer live.

- **`WIE_JIT_DIRECT_REGS` is gone from the code.** `JitConfig::direct_regs_enabled`
  and its `WIE_JIT_DIRECT_REGS` parse were deleted 2026-09-25 from
  `crates/wie-cpu/src/jit/config.rs`. It had **zero lowering call sites** (no
  x19–x28 handoff exists), so the "Default on … opt-out" reversibility claim above
  never described a real second code path. The direct-register ABI remains an
  **open** item: the plan is a per-block prologue stub (step 2) followed by SSA
  rflags at that boundary (step 3). When it lands it will need a genuine bisect
  switch, which this record must then re-advertise.
- **`WIE_JIT_TAILCHAIN` is gone too.** The tail-call emission (`return_call` /
  `return_call_indirect`) and its config gate were deleted 2026-09-25 from
  `crates/wie-cpu/src/jit/lower/emit.rs`, because the branch is dead code by
  construction: Cranelift 0.133's verifier rejects it under every calling
  convention the block signature can use. The **shipped** hop is the nested host C
  ABI `call`/`call_indirect` with the `MAX_CHAIN_DEPTH` guard, the monomorphic edge
  IC, the late-bound chain table and the dispatcher fallback, all unchanged. Tail
  chaining stays viable only once the prologue stub lets blocks adopt a
  tail-call-capable convention or Cranelift lifts the restriction; until then it is
  a blocked design, not a debug knob.

## Status note (2026-11-24): what the shipped hop does per edge

Still the nested host C ABI `call`/`call_indirect`, and the direct-register
hand-off remains **blocked** for the reasons above. What changed is only *how the
successor is found*, which used to be the largest controllable term in the per-hop
host cost (`emit_chain_or_exit`, `lower/emit.rs`):

1. **Tier 0: direct `call`** when the successor was compiled into the same module
   (`chain_refs` / `FuncRef`). Unchanged.
2. **Tier 1: edge IC as a branch cascade.** The four monomorphic `edge_ic_{va,fn}`
   slots are probed as four `brif`s that each jump straight to the shared transfer
   block with the fn pointer as a block parameter. The old shape computed a
   first-match-wins `select`/`bor` chain unconditionally, ~63 CLIF ops per hop, all
   of it paid on the hit path. A slot-0 hit is now 11.
3. **Tier 2: the chain table's first two probe slots, inline.** The target VA of a
   static edge is a compile-time constant, so `chain_slot_offset` does the
   `chain_hash` multiply/shift/mask on the compiling thread and the probe is
   `load chain_slots; iadd; 2 loads; 2 compares` (~14 CLIF ops). A dynamic edge
   (`ret`, `call r/m`, a string op) folds the same arithmetic into emitted code,
   ~4 more ops. Either way the probe compares the slot's full VA against the live
   RIP, so a wrong or stale offset can only *miss* to the resolver, never transfer
   to a wrong successor.
4. **Shared transfer block.** All tiers converge on one block holding the hop
   accounting, the `call_indirect`, the `chain_depth` restore and the trip flush,
   instead of three near-identical copies.
5. **Tier 3: `wie_jit_chain_lookup`, the Rust resolver.** Now the residual path:
   the rest of the linear probe plus the edge-IC install. `JitCtx::chain_helper_calls`
   counts it; on `micro-exes/chain_hops` it is 2 calls per 39 182 hops.

Invariant details that did **not** change, and must not: the
`inv_gen`/`inv_gen_baked` guard runs before any chain machinery (a stale
generation means dispatcher), `MAX_CHAIN_DEPTH` still bounds the host nesting, a
resolution miss still falls to the dispatcher with RIP advanced, and fault
semantics are untouched.

The per-hop GPR writeback is unchanged (`dirty || loaded`, plus `ALL_DIRTY` for
the micro-stub path). Narrowing it per successor needs the successor's
*transitively written* set, which a slot cannot carry. See
`docs/architecture/chain-hop-handoff.md` for the reasoning and the per-hop op
counts. The conservative path stays.

[Back to all ADRs](ADRs)
