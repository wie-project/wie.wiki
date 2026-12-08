# The GUI subsystem

WIE's GUI is a two-world system, and the split explains most of its design.

**Guest side**: the USER32 and GDI32 handlers in `wie-winapi` model windows, controls, messages and dialogs as real host objects, painted into a shared top-level framebuffer. They have to behave like USER32. `GetMessage` returns `WM_PAINT` at idle, `InvalidateRect` is a promise rather than a draw, and a control's window proc is called in the guest's thread.

**Host side**: `wie-cli` owns the winit event loop, the Core Animation layer that shows a frame, the macOS menu bar, and the native dialogs. It draws nothing itself.

The two worlds meet at the presentation pipeline: a pull-based repaint system built around content revisions. The rest of this page follows one mutation from a guest API call to a pixel on your display.

## Where the code lives

Paths are relative to `crates/`.

| Concern | Path |
| --- | --- |
| Window, message, dialog and control model | `wie-winapi/src/user32/` |
| Control procs, painting and per-kind state | `wie-winapi/src/user32/controls/` |
| `DLGTEMPLATEEX` parsing and `resolve_template` | `wie-pe/src/resources/dialog.rs`, `wie-winapi/src/user32/dialog/template.rs` |
| GDI32 handlers | `wie-winapi/src/gdi32/` |
| `WindowRecord` and window state | `wie-winapi/src/state/window.rs` |
| Presentation state, publish queue, wake callback | `wie-winapi/src/present/` |
| winit app loop, menu bar, Open/Save and print panels | `wie-cli/src/gui/` |
| 0RGB frame to `IOSurface` | `wie-cli/src/gui/present_layer.rs` |

## The window and control model

`WindowRecord` is the single model for everything: handle, parent, style, `visible`, `invalidated`, `control_kind`, `window_proc`/`dialog_proc`, client rect, text, and flags.

- `control_kind` marks the built-in controls: BUTTON `0x80`, EDIT `0x81`, STATIC `0x82`, LISTBOX `0x83`, COMBOBOX `0x85`. Plain windows such as dialogs and top-levels carry `None` and route through their window or dialog proc instead of `dispatch_control_proc`.
- Invalidation seeding differs by kind on purpose. A built-in control starts `invalidated = true`, so its first empty `GetMessage` synthesizes a `WM_PAINT`; a dialog or top-level starts clean and must be invalidated explicitly. That is why a modeless dialog that never gets an `InvalidateRect` never paints. A control has to appear as soon as its parent shows it, while a dialog's first paint belongs to the code that created it.
- Control state is per kind: `EditState` holds the caret, selection, `first_visible_line`, the `invalid_rows` band and an undo buffer; `LabelInvalidation` is `Full`, a narrow rect, or `Clean`.

## The presentation pipeline

Six seams connect a guest mutation to pixels. Seams 1 to 5 are guest-side and decide what changed; seam 6 is host-side and decides when it reaches the screen.

```mermaid
flowchart LR
    A["1. mutation<br/>SetWindowText / button press /<br/>caret move / scroll / show-hide"] --> B["2. invalidation<br/>window.invalidated = true<br/>+ request_paint (rev bump)"]
    B --> C["3. idle synthesis<br/>synthesize_wm_paint →<br/>WM_ERASEBKGND + WM_PAINT"]
    C --> D["4. paint → publish_deferred<br/>fills into top-level surface<br/>(row bands / z-clip)"]
    D --> E["5. drain + reconcile<br/>one frame per cycle<br/>+ stale-rev republish"]
    E --> F["wake callback"]
    F --> G["6. host present<br/>wake → Frame event → redraw<br/>→ layer contents"]
```

**Seams 1 and 2: mutation to invalidation.** Every visible-state mutation calls `invalidate_control_rect`, `edit_invalidate_rows` or `edit_invalidate_full`, which sets the window's flag and bumps the top-level's content revision through `request_paint`. The two are separate on purpose: plain `invalidate` only sets the flag, and the revision bump is what makes the pull-based republish fire. A caller that sets the flag without bumping the rev gets a paint at the next idle boundary only if some other paint defers a publish.

**Seam 3: idle synthesis.** At the `WaitingForMessage` boundary, `synthesize_wm_paint` picks the first invalidated window and queues its erase and paint. Erasing fills the class brush clipped around visible children, the WS_CLIPCHILDREN decomposition, and calls `reset_edit_bands_in_subtree`, forcing every EDIT in the subtree to a full repaint, because a band-limited repaint after an erase would leave blank rows.

**Seam 4: paint.** `paint_control` dispatches per kind. STATIC's face fill lives in the shared `paint_control` arm, not in `paint_label`, which renders text only. EDIT paints only its dirty row band, `EditInvalidation::Band`, and a mutation that crosses a line boundary resets to `Full`. All fills are z-order clipped through `above_window_rects`, so a z-lower sibling painting full-width bands cannot wipe a window composited above it; the find-dialog white-background bug was exactly that. Hidden windows are gated at `paint_control`: the synthesizer queues them and the visibility check skips them, so a shown window still gets its first paint. Every paint calls `publish_deferred` for its top-level ancestor.

**Seam 5: drain and reconcile.** `drain_pending_publishes` publishes each deduplicated top-level once per idle boundary, which is one frame per repaint cycle over the union of its dirty region. `reconcile_and_publish` then diffs `content_rev` against `last_published_rev` and republishes stale top-levels. That second step is the pull half: it guarantees a mutation-bumped window reaches the screen even when no paint deferred a publish.

**Seam 6: host present.** The publish fires a stored wake callback, which the winit loop turns into `WieEvent::Frame` and a `request_redraw`. `take_frame` reads the current published slot, and `LayerPresenter` puts it on screen. A `NotDrawn` present asks for another redraw when the skip was transient, meaning occluded, out of date or surface lost, and `RetryBudget` limits that to one re-request per presentable frame, so a persistently failing present cannot spin the event loop.

```mermaid
sequenceDiagram
    participant G as guest (mutation)
    participant W as window model
    participant S as synthesizer
    participant P as PresentState
    participant A as app loop (winit)
    participant L as layer presenter

    G->>W: mutation (e.g. SetWindowText)
    W->>W: invalidated = true; request_paint → rev++
    W->>P: wake callback
    P-->>A: WieEvent::Frame
    A->>L: request_redraw
    Note over S,P: idle boundary
    S->>S: synthesize_wm_paint (first invalidated, visible-gated)
    S->>W: WM_PAINT → paint_control → publish_deferred
    P->>P: drain_pending_publishes (one frame)
    P->>P: reconcile_and_publish (stale revs)
    L-->>L: take_frame → publish (current slot)
```

### The repaint latch

`ContentRev` is a monotonic fingerprint per top-level. `request_paint(state, hwnd)` resolves the top-level ancestor of `hwnd` and bumps *its* revision, not the child's, because controls composite into the top-level surface. A button click inside a dialog therefore advances the owner's revision. The latch is belt and braces: most paint paths already defer publishes that the drain covers, and the latch guarantees the mutation-only path still reaches the screen.

## Dialogs

`CreateDialogParamA/W` resolves the template through `resolve_template`, builds the dialog window and its children, and seeds the subtree invalidated. `paint_dialog` fills `DIALOG_BG` at `0xF0F0F0` clipped around direct children and strokes a 1 px border.

`EndDialog` writes the result into a guest memory slot, posts `WM_QUIT` for the in-guest `DialogBoxParam` stub loop that reads that slot, removes the subtree, and invalidates the owner with `ERASE_BACKGROUND` so the next cycle erases the dialog region.

Most **common dialogs** are not host-side. `comdlg32.dll` is Wine's [PE](https://en.wikipedia.org/wiki/Portable_Executable) build, so `ChooseFont`, `ChooseColor`, `FindText`/`ReplaceText` and `PrintDlg` run as guest code that builds its dialogs through `CreateDialogIndirectParam*` and paints them through the same machinery as every other dialog.

`GetOpenFileNameA/W` and `GetSaveFileNameA/W` are the exception. They go through the guest-DLL host-export seam in `host_exports`: the module is still mapped from disk and every other export still resolves to Wine's code, but those four names plus `CommDlgExtendedError` resolve to host handlers that open a native `NSOpenPanel`/`NSSavePanel` and write the pick back into the guest's `OPENFILENAME`.

## Native bridges

- **rfd**, the Open and Save panels: bridged through `ParentWindowSlots`, a shared map the guest thread fills before the winit window exists and the host loop completes. The guest thread blocks in the bridge, so the result returns synchronously and no async machinery is needed. The panel parents to the focused or primary winit window and opens in the guest's initial directory mapped through the bottle; a pick outside `C:` or `D:` is mounted as a single-file host mount under `Z:\pick<N>\`.
- **MessageBox**: our own `NSAlert`, never rfd's message dialog, because rfd takes the legacy `CFUserNotificationDisplayAlert` path whenever it has no parent, which is exactly the case of a window being torn down.
- **muda**: the guest menu tree mirrors into the macOS menu bar; menu events decode back to guest item ids and post `WM_COMMAND`.
- **Font, Print and Page Setup**: native panels through the same slot bridge, feeding the font and print state handlers.

## Host stack roles

| Component | Role |
| --- | --- |
| **winit** | Event loop and windows; input becomes guest messages |
| **Core Animation** | Present: a `CALayer` whose `contents` is an `IOSurface`, rotated across three surfaces, `kCAGravityResize` with nearest filtering so each guest pixel is an exact N×N block |
| **muda** | macOS menu bar mirror |
| **rfd** | Native Open/Save panels |

There is no Metal device on the GDI path. `present_layer.rs` copies a 0RGB frame into an `IOSurface` and hands that to the window server. The surfaces exist because Core Animation reads a layer's `contents` asynchronously, and writing the next frame into the surface still on screen would tear. A frame produced by a GPU renderer arrives as an `IOSurface` already, through `SurfaceFrame::gpu`, so it is published as it stands with no copy.

## Gotchas

- The `background_color` invariant: a surface carries its class-brush color so resize seams read as the brush and never as black; an unpainted frame falls back to white, `COLOR_WINDOW`.
- Guest pixels are 0RGB, so the alpha byte is always 0, and an `IOSurface` handed to Core Animation with alpha 0 composites as a fully transparent window. The presenter ORs `0xFF000000` into every word, and the GPU render target forces alpha the same way.
- `Arc::try_unwrap` zero-copy hand-back can fail even at refcount 1, because the host's keep-alive holds an `Arc`. The clone fallback is a full-frame memcpy under the WinAPI mutex.
- A frame's `region` is a hint, not a correctness dependency: the pixel buffer always carries the whole frame, and a region upload is only applied over the surface generation it was computed against. A generation gap widens it to a full write.
- `resolve_window_ancestor` walks to the first NULL-or-self parent, so a partially registered parent chain resolves early. That is correct for the legacy fake window and surprising everywhere else.
- `paint_label` never fills its own face; the STATIC renderer is text-only.

## Related pages

- [WinAPI handling](winapi-handling): the dispatch path that reaches these USER32 and GDI32 handlers.
- [D3D9](d3d9): the renderer whose frames the GPU half of this pipeline publishes.
- [Runtime](runtime): the pump and idle boundaries that seam 3 depends on.
- [Architecture](Architecture): where `wie-cli` and `wie-winapi` sit, and why the CLI never links the emulator crate.
