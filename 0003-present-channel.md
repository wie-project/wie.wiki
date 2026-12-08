# ADR 0003: Present channel for lock-free host frame delivery

Status: Accepted · 2026-09-02 — architecture-review Wave 1a

> **Summary:** Move host-visible frame state into an `Arc<PresentChannel>` the
> presenter can reach without the process-wide WinAPI lock, so rendering overlaps
> guest work instead of queueing behind it. A publish-sequence gate decides when
> the presenter wakes.

## Context

Every publish, take and present-timing read ran under the process-wide
`WinApiState` mutex ("the big lock"). The host's per-frame `take_frame` took the
same lock the guest holds for entire WinAPI calls. A long paint handler, or a D3D9
Present under a heavy frame, therefore stalled the winit presenter, and the
presenter's lock hold delayed guest execution in return.

This is the root cause of the "JIT and rendering at the same time" ceiling:
rendering is serialized behind guest work instead of overlapping it. The review
that raised it is `architecture-review-games-and-apps.md`, painpoints C1 and A1.

## Decision

Extract the host-visible frame state into a `PresentChannel`
(`wie-winapi/src/present/mod.rs`), shared as an `Arc` with the runtime's
`GuestHandle`:

1. **Latest-wins slot per HWND** inside one `Mutex<ChannelInner>`, plus the
   presenter timing counters, the z-order/z-rev mirrors and `windows_rev`. The
   guest side takes big-lock → channel on publish; the presenter takes the channel
   only. A lock-order inversion is impossible because the presenter never
   acquires the big lock.
2. **Wake gate.** `published_seq` / `taken_seq` are `AtomicU64` pairs, and a
   publish wakes the presenter iff `prev == taken`, meaning the host had drained
   every earlier publish. Suppressed publishes are covered by the in-flight redraw
   taking the latest slot. `GuestHandle::pending_frames()` re-arms the redraw loop
   after each take (`RedrawRequested` in `wie-cli`) to close the
   publish-between-wake-and-take window. The gate is global rather than per-HWND,
   which is correct because the Frame handler requests redraws for all windows.
3. **Spare pool per HWND.** Displaced channel slots and hand-backs of presented
   buffers recycle as the next paint base. With the channel pinning a clone of
   every published frame, the old `Arc::try_unwrap` hand-back never fires, so the
   zero-alloc path is now the spare pool, at the cost of one clone on the very
   first cycle. `hand_back_clone` counts real clones only.

## Consequences

- `take_frame`, `record_present`, z-order reads and windows-revision reads no
  longer touch the big lock, so presenter-side lock-wait stats drop to zero
  (regression-tested in `session::window::tests`).
- The channel holds an `Arc` clone per published frame until displaced, so
  `published` stays guest-side and composite accumulation flows through spares.
- The publish path is unchanged for callers: `publish` mirrors the frame into the
  channel with a refcount bump and no pixel copy, then decides the wake.

## Validation

`cargo nextest` on the present module tests (wake gate, spare recycling, pointer
identity across the two-publish cycle) and the `wie-cli` upload tests (stride-aware
zero-copy/pack), plus the micro GUI suite (composite accumulation, resting-frame
hash). For performance, a `WIE_RUNTIME_PROFILE=1` capture: the `present_ns`
counters moved to the channel, and presenter waits on `shared_winapi` must stay at
zero.

## Reversibility

The channel is additive. `PresentState` keeps `published` and the big-lock paths,
so removing the channel restores the pre-Wave-1a presenter (`take_frame` under the
big lock) by reverting the `GuestHandle` field wiring.

[Back to all ADRs](ADRs)
