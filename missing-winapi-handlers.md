# Missing WinAPI handlers

Every handler that is not there yet, grouped by DLL. The list comes from the
dispatch table and the module layout in `crates/wie-winapi/`, and it mixes three
kinds of entry on purpose: functions that are missing outright, functions that
exist but only stub their input, and functions that are deliberately absent
because a Wine PE DLL implements them inside the guest.

Use it to answer one question about the API a guest just stopped on: is it worth
implementing, and which module would own it.

For the Wine 11.0 [PE](https://en.wikipedia.org/wiki/Portable_Executable) DLLs currently shipped to run inside the guest, see [`guest-dlls/wine/`](https://github.com/wie-project/wie/tree/main/guest-dlls/wine) in the WIE repository. For the full upstream source of Wine's DLL implementations, see the [Wine repository](https://gitlab.winehq.org/wine/wine) and its [`dlls/`](https://gitlab.winehq.org/wine/wine/-/tree/master/dlls) directory.

## Coverage by DLL

| DLL | State | Section |
| --- | --- | --- |
| KERNEL32.dll | ~90%, the closest to complete | [KERNEL32](#kernel32dll) |
| USER32.dll | ~80%, windows are painted for real | [USER32](#user32dll) |
| GDI32.dll | 38+ exports with real text, print and blit | [GDI32](#gdi32dll) |
| GDI32.dll, specialty surface | fonts, palettes, text state, GL interop | [GDI32 gaps](#gdi32dll-additional-specialty-gaps) |
| ADVAPI32.dll | ~50%, the registry is minimal | [ADVAPI32](#advapi32dll) |
| COMCTL32.dll | Wine's PE DLL, no host handlers | [COMCTL32](#comctl32dll) |
| WINMM.dll | timers, waveOut and driver stubs | [WINMM](#winmmdll) |
| UCRT / MSVC runtimes | Wine's PE DLLs (33 runtime DLLs), no host handlers | [UCRT](#ucrtdll) |
| D3D9.dll | 61 of 119 `IDirect3DDevice9` methods | [D3D9](#d3d9dll) |
| SHELL32.dll | Wine's PE DLL, no host handlers | [SHELL32](#shell32dll) |
| OLE32.dll | Wine's PE DLL, no host handlers | [OLE32](#ole32dll) |
| OLEAUT32.dll | Wine's PE DLL, no host handlers | [OLEAUT32](#oleaut32dll) |
| comdlg32.dll | Wine's PE DLL, plus the boundary it still needs | [Common dialogs](#common-dialogs) |
| Remaining host DLLs and all 96 Wine guest PE DLLs | host handlers, hybrid fallbacks, and Wine 11.0 guest PE DLLs | [Other DLLs and Wine guest DLLs](#other-dlls-and-wine-guest-dlls) |

## How to close one gap

1. **Confirm the guest actually calls it.** `wie inspect --winapi-map <exe>`
   flags imports that resolve to nothing, and a run stops with
   `bail!("unsupported WinAPI call: {library}!{name}")` when it reaches one. A
   name listed here that no guest reaches is not worth implementing yet.
2. **Find the module that owns the export.** [WinAPI handling](winapi-handling)
   describes the fake-VA dispatch, the dense `WinApiId` table declared once
   through `winapi_ids!`, and the soft/string path where a
   `soft_exports!` module declares its census and its dispatch in the same row.
   For a single-source DLL, adding a soft API is one row plus one function.
3. **Write the handler against host state.** Handlers return
   `WinApiHandlerResult { return_address, return_value }` and never write
   registers; guest structs are read through the typed zero-copy views, because
   a wrong offset is a guest crash.
4. **Test at the narrowest scope that can fail.**
   `cargo nextest run -p wie-winapi -E 'test(<module>)'` for the handler, or a
   micro guest under `micro-exes/` when the call only appears end to end.
   [Runbook](RUNBOOK#the-inner-loop-test-what-you-touched) has the per-diff
   verification table, and [Testing](TESTING) has the fixture prerequisites.
5. **Order by what a real guest needs.** [Status](status) and [Next](next) say
   which gaps are blocking a target application; an alphabetical sweep of this
   page is not the same work.

Absence is not automatically a bug. Several gaps are deliberate, and
[Runbook](RUNBOOK#symptoms-and-fixes) names them by symptom: IME is a non-goal,
DirectInput exposes exactly one keyboard and one mouse, and the stencil,
framebuffer-object and multisample paths are accepted no-ops.

When you implement a handler, remove it from the missing list here. Git history tracks when it landed.

## How to read the entries

| Term | Means |
| --- | --- |
| **Implemented** | implemented over host state (individual functions are not enumerated here) |
| **Stub** | accepts the input, returns success, does nothing, or returns a fake handle or value |
| **Missing** | no handler at all; the call stops the guest and names itself |
| **Wine's PE DLL** | implemented by Wine 11.0's binary running in the VM; only its OS-boundary imports are host handlers |
| **By design** | the absence is the correct behaviour, and a guest that depends on it needs a different approach |

---

## KERNEL32.dll

~90% coverage, the closest to complete of the five.

**Missing / stub:**
- `DeviceIoControl` — returns FALSE, `ERROR_INVALID_FUNCTION` (comment: "unsupported")
- `FindFirstStreamW` / `FindNextStreamW` — extra dispatch, basic (always `ERROR_HANDLE_EOF`)
- `GetDiskFreeSpaceA` / `GetDiskFreeSpaceExA` (W forms landed)
- `ReadFileScatter` / `WriteFileGather`
- `SetTempPathA`
- `GetSystemWindowsDirectoryA/W`
- `GetUserNameExA/W`
- `SetInformationJobObject` / `QueryInformationJobObject`
- `CreateNamedPipeA/W`, `ConnectNamedPipe`, `DisconnectNamedPipe`, `CallNamedPipe`, `WaitNamedPipe`
- `CreateFileMappingA` (W landed), `FlushViewOfFile`
- `GetThreadTimes`, `GetSystemTimes`
- `GetProcessIoCounters`
- `SetThreadIdealProcessor`
- `SetProcessPriorityBoost` / `GetProcessPriorityBoost`
- `SetThreadPriorityBoost` / `GetThreadPriorityBoost`
- `CreateSemaphoreExA/W` (base CreateSemaphoreA/W landed)
- `SHGetFolderPath` equivalents — may rely on SHELL32 (SHGetFolderPathW is implemented there)

## USER32.dll

Implemented (~80% coverage; windows, message pump, menus, dialogs, controls, timers, clipboard and RawInput work).

**Partial / stub:**
- `ScrollWindowEx` / `ScrollDC` — return 1, no actual pixel scroll
- `DefWindowProcA/W` — returns 0 for unhandled messages
- `TrackMouseEvent` — returns 0
- `SetWindowsHookExW` — installs hook record, hooks never invoked
- `CallNextHookEx` — returns 0
- `LoadImageA/W` — returns fake handles, no image data loaded
- `SetWindowLongA/W` / `GetWindowLongA/W` — manages window data but may miss `GWL_*` IDs
- `SetClassLongA/W` / `GetClassLongA/W` — partial
- `AdjustWindowRect` / `AdjustWindowRectEx` — partial
- `BringWindowToTop` — stub
- `SetParent` / `GetParent` — no real reparenting behavior
- `ShowWindow` / `ShowWindowAsync` — manages `SW_*` flags, no real visibility
- `GetWindowDC` — returns fake HDC for the whole window
- `BeginDeferWindowPos` / `DeferWindowPos` / `EndDeferWindowPos` — z-order tracking only, no real reposition
- `MessageBoxA/W` — logs to stderr via tracing
- `GetSystemMetrics` — returns synthetic values (800x600 screen, etc.)

**Missing:**
- `CreateAcceleratorTableA/W` (runtime-built tables)
- `MapDialogRect`
- `CheckDlgButton`, `CheckRadioButton`, `IsDlgButtonChecked`
- `GetUpdateRect`, `GetUpdateRgn`, `ExcludeUpdateRgn`
- `SetWindowRgn`, `GetWindowRgn`
- `ArrangeIconicWindows`
- `SetSysColors`, `SetSysColorsTemp`
- `DrawTextExA/W`, `TabbedTextOutA/W`
- `DrawEdge`, `DrawFrameControl`, `DrawCaption`
- `FrameRect`, `InvertRect`
- `WindowFromPoint`, `ChildWindowFromPoint`, `ChildWindowFromPointEx`
- `FindWindowExA/W`
- `EnumThreadWindows`
- `FlashWindow`, `FlashWindowEx`
- `OpenIcon`, `CloseWindow`
- `LockWindowUpdate`
- `SetCursorPos`, `ShowCursor`, `LoadCursorFromFileA/W`
- `CascadeWindows`, `TileWindows`

## GDI32.dll

Implemented (core text rasterization, printing, blits, DIBs, regions, font enumeration and GDI objects/state).

**Partial / stub:**
- `GetDeviceCaps` — partial (~30 screen indices + print-DC geometry, unknown → 0)
- `GetGlyphOutlineW/A` — `GGO_BITMAP` implemented; `GGO_NATIVE` returns `GDI_ERROR`
- `StretchBlt` — returns 1, no scaling
- `GetPixel` — returns `FAKE_PIXEL_COLOR` (0)
- `SetPixel` — no-op returning `TRUE`

**Missing:**
- `SetDIBitsToDevice`, `StretchDIBits`
- `FrameRgn`, `FillRgn`, `InvertRgn`, `PaintRgn`
- `GetRandomRgn`, `GetRegionData`
- `SetWorldTransform`, `GetWorldTransform`, `ModifyWorldTransform`
- `GetMapMode`, `SetGraphicsMode`, `GetGraphicsMode`
- `CreateEnhMetaFile`, `CloseEnhMetaFile`, `PlayEnhMetaFile`, `DeleteEnhMetaFile`
- `CreateHalftonePalette`, `CreatePalette`, `RealizePalette`, `SelectPalette`

## GDI32.dll: additional specialty gaps

Missing specialty surface:
- `GetCharABCWidthsA/W`, `GetCharWidthA/W`, `GetCharWidth32A/W`
- `GetOutlineTextMetricsA/W`
- `GetKerningPairsA/W`
- `CreateScalableFontResourceA/W`
- `AddFontMemResourceEx`
- `GetFontLanguageInfo`, `GetFontUnicodeRanges`
- `GetGlyphIndicesA/W`
- `GetRasterizerCaps`
- `GetSystemPaletteEntries`, `GetSystemPaletteUse`, `SetSystemPaletteUse`
- `AnimatePalette`
- `ResizePalette`
- `SetTextAlign`, `SetTextCharacterExtra`, `SetTextJustification`
- `GetBkColor`, `GetBkMode`, `GetTextColor`, `GetTextAlign`, `GetTextCharacterExtra`
- `SetArcDirection`, `GetArcDirection`
- `SetMiterLimit`, `GetMiterLimit`
- `SetPolyFillMode`, `GetPolyFillMode`
- `SetROP2`, `GetROP2`
- `SetStretchBltMode`, `GetStretchBltMode`
- `SetBrushOrgEx`, `GetBrushOrgEx`
- `SetPixelFormat`, `DescribePixelFormat`, `ChoosePixelFormat`, `GetPixelFormat`, `SwapBuffers` (OpenGL interop)

## ADVAPI32.dll

Implemented (~50% coverage; per-bottle registry read/write/enumeration/deletion, CryptoAPI hashing/entropy and basic security descriptors).

**Registry missing:**
- `RegLoadKeyA` / `RegLoadKeyW`
- `RegUnLoadKeyA` / `RegUnLoadKeyW`
- `RegConnectRegistryA` / `RegConnectRegistryW`
- `RegSaveKeyA` / `RegSaveKeyW` — documented no-op success (host per-bottle persistence covers it)
- `RegReplaceKeyA` / `RegReplaceKeyW`
- `RegSetKeySecurity` / `RegGetKeySecurity`
- `RegGetKeyName`
- `RegCopyTree`
- `RegDeleteTree`
- `RegDisablePredefinedCache`

**Security missing:**
- `AccessCheck`
- `AllocateAndInitializeSid`
- `CheckTokenMembership`
- `CreatePrivateObjectSecurity`
- `DestroyPrivateObjectSecurity`
- `DuplicateToken` / `DuplicateTokenEx`
- `GetNamedSecurityInfoA` / `GetNamedSecurityInfoW`
- `SetNamedSecurityInfoA` / `SetNamedSecurityInfoW`
- `GetSecurityInfo` / `SetSecurityInfo`
- `ImpersonateSelf` / `RevertToSelf`
- `ImpersonateLoggedOnUser` / `RevertToSelf`
- `IsValidSid` / `EqualSid` / `CopySid` / `GetLengthSid`
- `LookupAccountNameA/W`, `LookupAccountSidA/W`
- `OpenThreadToken`

## COMCTL32.dll

Implemented via Wine 11.0's guest PE DLL (`DllLoadPolicy::NativeOnly`); no host handlers.

## WINMM.dll

Implemented for timers, `waveOut` playback-sink stubs (no host audio) and driver stubs.

**Missing:**
- `waveIn*` (real capture), `mixer*`, `midi*` (real output), `aux*`, `joy*`, `PlaySound`, `mciSendString`, `timeGetSystemTime`

## UCRT.dll

Implemented via Wine 11.0's guest PE DLLs (33 C, C++, Concurrency, OpenMP and ATL runtime DLLs; `api-ms-win-crt-*` and `ucrtbased.dll` resolve to `ucrtbase.dll`); no host handlers.

## D3D9.dll

Implemented for 61 of 119 `IDirect3DDevice9` methods (core device, drawing, buffers, textures, render targets, VS/PS 2.0 shaders and state) on the software rasterizer and opt-in `safe-metal` GPU path.

**Remaining gaps:**
- Cube/volume textures: `CreateCubeTexture`, `CreateVolumeTexture`
- Surfaces: `CreateOffscreenPlainSurface`, `GetBackBuffer`, `GetFrontBufferData`,
  `GetSurfaceFromRenderTarget`, `UpdateSurface`, `UpdateTexture`, `StretchRect`,
  `ColorFill`
- Shader lifecycle: `DeleteVertexShader`, `DeletePixelShader`
- Materials/lighting: `SetMaterial`/`GetMaterial`, `SetLight`/`GetLight`, `LightEnable`
- Clipping: `SetClipPlane`/`GetClipPlane`, `SetClipStatus`/`GetClipStatus`
- Queries: `CreateQuery`, `Issue`, `GetData`
- Swap chain / device lifecycle: `CreateAdditionalSwapChain`, `Reset`,
  `TestCooperativeLevel`, `DrawRectPatch`/`DrawTriPatch`
- Most remaining `Get*` state queries

## SHELL32.dll

Implemented via Wine 11.0's guest PE DLL (`DllLoadPolicy::NativeOnly`); no host handlers.

**Open gaps:**
- **Nested pidl walk:** nested paths below a drive root and `SHGetFileInfoW(SHGFI_ATTRIBUTES)` recurse forever in Wine's pidl walk.
- **`SHAddToRecentDocs`:** reaches `ntdll!NtCreateKey`, which is not yet implemented on the host.
- **Drag & drop queries:** Wine's `DragQueryFile*`/`DragQueryPoint`/`DragFinish` read Wine's own `HDROP`, not the host's `FAKE_HDROP` posted with `WM_DROPFILES`.

## OLE32.dll

Implemented via Wine 11.0's guest PE DLL alongside `combase.dll`, `coml2.dll` and `rpcrt4.dll`. Classic USER32 clipboard is implemented host-side (guest-only; macOS `NSPasteboard` bridging is not yet implemented).

## OLEAUT32.dll

Implemented via Wine 11.0's guest PE DLL; no host handlers.

## Common dialogs

`comdlg32.dll` is implemented via Wine 11.0's guest PE DLL, with native macOS Open/Save panels routed through the host-export seam (see [GUI](gui)).

**Remaining OS-boundary gaps:**
- `user32`: `DlgDirListW`, `DlgDirListComboBoxW`, `MapDialogRect`, `SetParent`, `DrawEdge`, `DrawFocusRect`, `InsertMenuItemW`, `SetMenuInfo`, `BeginDeferWindowPos`/`DeferWindowPos`/`EndDeferWindowPos`, `GetClassInfoW`
- `gdi32`: `CreateICA`/`CreateICW`, `LineTo`, `MoveToEx`, `Polygon`, `SelectClipRgn`, `CreateRectRgnIndirect`, `GetNearestColor`, `GdiConvertToDevmodeW`

## Other DLLs and Wine guest DLLs

WIE runs standard user-mode DLLs from [Wine](https://gitlab.winehq.org/wine/wine) 11.0 directly inside the guest VM rather than reimplementing every high-level Windows library in Rust immediately. Browse [`guest-dlls/wine/`](https://github.com/wie-project/wie/tree/main/guest-dlls/wine) in the WIE repository for the exact Wine DLLs WIE ships today and plans to implement natively in the future, or Wine's upstream [`dlls/`](https://gitlab.winehq.org/wine/wine/-/tree/master/dlls) tree for their source.

### Currently backed by Wine guest PE DLLs (96 DLLs)

All 96 binaries are committed in [`guest-dlls/wine/`](https://github.com/wie-project/wie/tree/main/guest-dlls/wine) and pinned in `crates/wie-winapi/src/vfs/guest_dlls.rs` (`wie dlls list`). `api-ms-win-crt-*` and `ucrtbased.dll` resolve to `ucrtbase.dll`.

- **C, C++, Concurrency, OpenMP and ATL runtimes (33):** `ucrtbase.dll`, `msvcrt.dll`, `vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll`, `msvcp140_1.dll`, `msvcp140_2.dll`, `msvcp140_atomic_wait.dll`, `msvcp140_codecvt_ids.dll`, `concrt140.dll`, `msvcp60.dll`, `msvcr71.dll`, `msvcp71.dll`, `msvcr80.dll`, `msvcp80.dll`, `msvcr90.dll`, `msvcp90.dll`, `msvcr100.dll`, `msvcp100.dll`, `msvcr110.dll`, `msvcp110.dll`, `msvcr120.dll`, `msvcp120.dll`, `vcomp.dll`, `vcomp100.dll`, `vcomp110.dll`, `vcomp120.dll`, `vcomp140.dll`, `atl.dll`, `atl80.dll`, `atl90.dll`, `atl100.dll`, `atl110.dll`.
- **COM, OLE and RPC (10):** `rpcrt4.dll`, `coml2.dll`, `combase.dll`, `propsys.dll`, `ole32.dll`, `oleaut32.dll`, `oleacc.dll`, `oledlg.dll`, `olepro32.dll`, `hlink.dll`.
- **Shell, common controls, dialogs and visual styles (8):** `shell32.dll`, `shcore.dll`, `shlwapi.dll` (hybrid), `comctl32.dll`, `comdlg32.dll` (Open/Save panels intercepted host-side), `uxtheme.dll`, `dwmapi.dll`, `urlmon.dll`.
- **2D imaging, text and rich edit (8):** `gdiplus.dll`, `windowscodecs.dll`, `msimg32.dll` (hybrid), `usp10.dll`, `riched20.dll`, `msftedit.dll`, `mlang.dll`, `t2embed.dll`.
- **Cryptography and trust (8):** `bcrypt.dll`, `bcryptprimitives.dll`, `ncrypt.dll`, `crypt32.dll`, `rsaenh.dll`, `wintrust.dll`, `cryptnet.dll`, `cryptui.dll`.
- **XML and scripting (6):** `xmllite.dll`, `msxml3.dll`, `msxml6.dll`, `scrrun.dll`, `jscript.dll`, `vbscript.dll`.
- **System, diagnostics and utilities (16):** `version.dll` (hybrid), `setupapi.dll` (hybrid), `dbghelp.dll`, `imagehlp.dll`, `psapi.dll`, `userenv.dll`, `wtsapi32.dll`, `powrprof.dll`, `rstrtmgr.dll`, `mpr.dll`, `pdh.dll`, `wevtapi.dll`, `credui.dll`, `normaliz.dll`, `cabinet.dll`, `lz32.dll`.
- **Input and multimedia (7):** `hid.dll`, `xinput1_3.dll`, `xinput1_4.dll`, `xinput9_1_0.dll`, `msacm32.dll`, `msvfw32.dll`, `avifil32.dll`.

Open boundary gaps on Wine's `urlmon.dll`: `shlwapi` URL helpers `UrlCanonicalizeW`, `PathCreateFromUrlW`, and `UrlGetPartW` are not yet implemented (`CreateUri` works without them).

### Currently implemented on the host

Beyond the core `KERNEL32`, `USER32`, `GDI32`, `ADVAPI32`, `WINMM` and `D3D9` sections above:

- **`kernelbase.dll`:** implemented (forwarded to `kernel32`, `advapi32`, `version`, `shlwapi` and `ntdll`).
- **`ntdll.dll`:** implemented (core `Nt*` and `Rtl*` surface; non-CRT `api-ms-win-core-*` sets remain a gap).
- **`WS2_32.dll`:** implemented (TCP loopback sockets over host `std::net`).
- **`WININET.dll`:** implemented (HTTP/1.1 client over host `std::net`; no TLS).
- **`WINHTTP.dll`:** stubbed (fake-handle probe surface that fails cleanly offline).
- **`opengl32.dll`:** implemented (GL 1.1 fixed-function, GL 1.5 VBOs, display lists, Gouraud lighting and GLSL ES 1.00; stencil, FBOs, multisample, mipmaps, dynamic loop bounds and custom attribute names remain stubbed or unsupported).
- **`dinput8.dll`:** implemented (keyboard and mouse DirectInput8 COM shim).
- **`IMM32.dll`:** stubbed (benign no-ops; IME is a non-goal).
- **`CFGMGR32.dll`:** stubbed (empty device enumeration).
- **Hybrid host fallbacks (`NativeThenBuiltin`):** `shlwapi.dll`, `version.dll`, `msimg32.dll`, `setupapi.dll`, `libwinpthread-1.dll` and `libstdc++-6.dll` (Wine/native PE preferred when present, host implementation as fallback).
- **Guest-DLL host-export seams:** `comdlg32.dll` (native macOS Open/Save panels) and `sdl2.dll` (host-accelerated pixel movers).
