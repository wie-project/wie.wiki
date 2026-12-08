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
| COMCTL32.dll | status bar, the ImageList family, a toolbar | [COMCTL32](#comctl32dll) |
| WINMM.dll | timers, waveOut stubs | [WINMM](#winmmdll) |
| UCRT.dll | ~80% | [UCRT](#ucrtdll) |
| D3D9.dll | 61 of 119 `IDirect3DDevice9` methods | [D3D9](#d3d9dll) |
| SHELL32.dll | Wine's PE DLL, no host handlers | [SHELL32](#shell32dll) |
| OLE32.dll | Wine's PE DLL, no host handlers | [OLE32](#ole32dll) |
| OLEAUT32.dll | Wine's PE DLL, no host handlers | [OLEAUT32](#oleaut32dll) |
| comdlg32.dll | Wine's PE DLL, plus the boundary it still needs | [Common dialogs](#common-dialogs) |
| WININET, URLMON, WS2_32, CRYPT32, MSIMG32, IMM32, UXTHEME, SETUPAPI, DBGHELP, opengl32, ntdll, legacy CRT | host handlers or Wine guest PE DLLs | [Other DLLs and Wine guest DLLs](#other-dlls-and-wine-guest-dlls) |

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
| **Implemented** | a real handler over host state; the module path follows where it helps |
| **Stub** | accepts the input, returns success, does nothing, or returns a fake handle or value |
| **Missing** | no handler at all; the call stops the guest and names itself |
| **Wine's PE DLL** | deliberately not ours: Wine 11.0's binary runs in the VM, and only its OS-boundary imports are host handlers |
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
- `OpenProcess`
- `SetInformationJobObject` / `QueryInformationJobObject`
- `CreateNamedPipeA/W`, `ConnectNamedPipe`, `DisconnectNamedPipe`, `CallNamedPipe`, `WaitNamedPipe`
- `CreateFileMappingA` (W landed), `FlushViewOfFile`
- `GetThreadTimes`, `GetSystemTimes`
- `GetProcessIoCounters`
- `GetProcessMemoryInfo` (PSAPI), `EnumProcessModules` (PSAPI)
- `SetThreadIdealProcessor`
- `SetProcessPriorityBoost` / `GetProcessPriorityBoost`
- `SetThreadPriorityBoost` / `GetThreadPriorityBoost`
- `CreateSemaphoreExA/W` (base CreateSemaphoreA/W landed)
- `SHGetFolderPath` equivalents — may rely on SHELL32 (SHGetFolderPathW is implemented there)

## USER32.dll

~80% coverage; windows are painted for real.

**Partial / stub implementations:**
- `BeginPaint` / `EndPaint` — PAINTSTRUCT + surface-backed HDC, repaint loop drives WM_PAINT
- `ScrollWindowEx` / `ScrollDC` — return 1, no actual pixel scroll
- `DefWindowProcA/W` — returns 0 for unhandled messages
- `TrackMouseEvent` — returns 0
- `SetWindowsHookExW` — installs hook record, hooks never invoked
- `CallNextHookEx` — returns 0
- `SetTimer` / `KillTimer` — real deadline-tracked timer records, WM_TIMER delivered via the synthetic-message pump
- `SendMessageA/W` — synchronous dispatch into the target WndProc (WM_ERASEBKGND / WM_MDICREATE handled host-side)
- `LoadImageA/W` — returns fake handles, no image data loaded
- `SetWindowLongA/W` / `GetWindowLongA/W` — manages window data but may miss GWL_\* IDs
- `SetClassLongA/W` / `GetClassLongA/W` — partial
- `AdjustWindowRect` / `AdjustWindowRectEx` — partial
- `ScreenToClient` / `ClientToScreen` — functional for fake window rects
- `BringWindowToTop` — stub
- `SetParent` / `GetParent` — functional but no reparenting behavior
- `ShowWindow` / `ShowWindowAsync` — manages SW_\* flags, no real visibility
- `IsWindowVisible` / `IsWindowEnabled` — returns state from flags
- `InvalidateRect` / `ValidateRect` — real dirty-rect accumulation; invalidations bump the content revision so the idle reconcile republishes the window surface
- `GetDC` / `ReleaseDC` — surface-backed HDCs (getdc paints to the window surface)
- `GetWindowDC` — returns fake HDC for the whole window
- `BeginDeferWindowPos` / `DeferWindowPos` / `EndDeferWindowPos` — window-z-order tracking, no real reposition
- `CreateWindowExA/W` — registers window in hash map with client rect, styles, parent/child links
- `DestroyWindow` — cleans up window hash map entry
- `GetAsyncKeyState` — functional, reads real keyboard
- `PeekMessageA/W` / `GetMessageA/W` / `TranslateMessage` / `DispatchMessageA/W` — message pump works
- `RegisterClassA/W` / `UnregisterClassA/W` — functional class registration
- `MessageBoxA/W` — prints to stderr via tracing
- `GetSystemMetrics` — returns synthetic values (800x600 screen, etc.)

**Missing entirely (superseded items — accelerators, dialogs, focus/capture, menu APIs,
window placement, clipboard, SetTimer/WM_TIMER, drag-drop, SetWindowText-family, the
find/replace + Go To + font dialogs, status-bar paint, the EDIT caret + EM_SETHANDLE,
EnumWindows/EnumChildWindows, FindWindowA/W, caret family, DrawIcon —
are landed):**
- `CreateAcceleratorTableA/W` (runtime-built tables; resource tables + TranslateAccelerator are landed)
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
  (`GetCursorPos`, `SetCursor`, `GetCursor`, `ClipCursor`, `GetClipCursor` landed)
- `CascadeWindows`, `TileWindows`

## GDI32.dll

38+ exports with real text, print and blit.

**Implemented (real, not stubs):**
- **Text**: `TextOutA/W`, `ExtTextOutW`, `DrawTextA/W` — real glyph rasterization
  with macOS system fonts (glyph-coverage blending, OPAQUE/TRANSPARENT modes,
  fake-bold double-draw, strikeout/underline) into the DC backing store
  (`gdi32/text.rs`); `GetTextExtentPoint32A/W`, `GetTextMetricsA/W` (font metrics)
- **Print**: `CreateDCW`, `StartDocW`, `StartPage`, `EndPage`, `EndDoc`, `AbortDoc` —
  real print-DC jobs at 300 DPI; completed pages are written as
  `page-{n}.bmp` under `WIE_PRINT_TO` (`gdi32/print.rs`)
- **Blits**: `BitBlt` (real 32-bpp SRCCOPY blit to window surfaces),
  `PatBlt` (fills with the DC's selected brush color), `FillRect`
  (`gdi32/blit.rs` — `FillRect` is dispatched from the `user32.dll` name rows)
- **DIB round-trips** (Tier 2, `gdi32/dib.rs`): `GetDIBits`/`SetDIBits` — resolve
  the HBITMAP to its DIB-section buffer, size-query mode fills a full
  BITMAPINFOHEADER, scan-line copies honor top-down/bottom-up orientation
- **Regions** (Tier 2, `gdi32/regions.rs`): `CreateRectRgn`/`CreateEllipticRgn`/
  `CreatePolygonRgn`, `CombineRgn` (rect-list AND/OR/DIFF/XOR/COPY with
  NULL/SIMPLE/COMPLEX classification), `SetRectRgn`, `GetRgnBox`
- **Objects/state**: `CreateSolidBrush`, `CreatePen`, `CreateFontA/W`,
  `CreateFontIndirectA/W`, `CreateCompatibleBitmap`, `CreateCompatibleDC`,
  `CreateDIBSection` (allocates a pixel buffer selectable into DCs),
  `SelectObject`, `GetObjectA`, `GetStockObject` (7 brushes + 3 pens +
  SYSTEM_FONT + DEFAULT_PALETTE; unknown → 0), `SetBkColor`/`SetBkMode`/
  `SetTextColor`, `SetMapMode`, `Rectangle`, `DeleteDC` (drops print jobs),
  `DeleteObject`
- `GetDeviceCaps` — partial: ~30 screen indices + print-DC geometry, unknown → 0

**Stubs (accept input, return success, do nothing):**
- `StretchBlt` — returns 1, no scaling
- `GetPixel` — returns `FAKE_PIXEL_COLOR` (0)
- `SetPixel` — TRUE no-op (Tier 2)

**Font enumeration (landed, Tier 3):**
- `EnumFontFamiliesExW/A`, `EnumFontFamiliesW/A`, `EnumFontsW/A` — REAL enumeration
  over the host fontdb database (gdi32/enumerate.rs). Each family is written as
  ENUMLOGFONTEXW + TEXTMETRIC and delivered through the full-iteration guest-callback
  bridge (new `EnumerationCallbackRequested` signal; EnumWindows one-shot behavior
  preserved). `font_enum` micro counts 395 families.
- `GetGlyphOutlineW/A` — GGO_BITMAP (real monochrome rasterization + GLYPHMETRICS);
  GGO_NATIVE returns GDI_ERROR with a documented TODO.
- `AddFontResourceW/A` / `RemoveFontResourceW/A` — bottle-resolved fontdb
  load/unload (added fonts are enumerated from a separate database; documented
  limitation).

**Missing entirely:**
- `SetDIBitsToDevice`, `StretchDIBits`
- `FrameRgn`, `FillRgn`, `InvertRgn`, `PaintRgn`
- `GetRandomRgn`, `GetRegionData`
- `SetWorldTransform`, `GetWorldTransform`, `ModifyWorldTransform`
- `GetMapMode`, `SetGraphicsMode`, `GetGraphicsMode`
- `CreateEnhMetaFile`, `CloseEnhMetaFile`, `PlayEnhMetaFile`, `DeleteEnhMetaFile`
- `CreateHalftonePalette`, `CreatePalette`, `RealizePalette`, `SelectPalette`

## GDI32.dll: additional specialty gaps

Beyond the implemented set above, this specialty surface is still missing.

Beyond the implemented set above (`TextOutA/W`, `ExtTextOutW`, `DrawTextA/W`,
`GetTextMetricsA/W`, `SetBkColor`/`SetBkMode`/`SetTextColor`, print path, `BitBlt`,
`PatBlt`, `FillRect`, object/state management):
- `GetDeviceCaps` — partial (only some indexes)
- `GetGlyphOutlineA/W` — GGO_BITMAP real (GGO_NATIVE TODO)
- `GetCharABCWidthsA/W`, `GetCharWidthA/W`, `GetCharWidth32A/W`
- `GetOutlineTextMetricsA/W`
- `GetKerningPairsA/W`
- `CreateScalableFontResourceA/W`
- `AddFontResourceA/W`, `AddFontMemResourceEx`, `RemoveFontResourceA/W` — the A/W
  file forms landed (fontdb load/unload); `AddFontMemResourceEx` missing
- `EnumFontsA/W`, `EnumFontFamiliesA/W`, `EnumFontFamiliesExA/W` — landed (real
  fontdb enumeration, see above)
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

~50% coverage; the registry is minimal.

**Registry missing (value/key storage landed — RegQueryValueExA/W, RegSetValueExA/W,
RegDeleteValueA/W, RegOpenKeyA/W, RegOpenKeyExA/W, RegCreateKeyExA/W, RegCloseKey +
per-bottle hive persistence; enumeration landed — RegEnumKeyExA/W, RegEnumValueA/W in
`dispatch_advapi32_extra`; key deletion + flush landed — RegDeleteKeyA/W, RegFlushKey
in `dispatch_advapi32_extra`):**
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
- `RegFlushKey`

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
- `OpenThreadToken` (`OpenProcessToken` landed — fake token handle)
- `OpenProcessToken`, `AdjustTokenPrivileges`, `LookupPrivilegeValueA/W` (have implementations)

**Landed security/file-security:** `InitializeSecurityDescriptor`,
`SetSecurityDescriptorDacl`, `GetFileSecurityA/W`, `SetFileSecurityA/W`.

## COMCTL32.dll

Status bar, the ImageList family and a toolbar.

**Implemented:**
- `DLLGetVersion`, `InitCommonControls` (ordinal 17), `InitCommonControlsEx`
- ImageList: `ImageList_Create`, `ImageList_AddMasked`, `ImageList_SetBkColor`, `ImageList_Destroy`,
  plus (Tier 2) `ImageList_Add`, `ImageList_GetImageCount`, `ImageList_GetIconSize`,
  `ImageList_SetIconSize`, `ImageList_Draw` (no-op), `ImageList_GetImageInfo` — a record
  table keeps the string-path and dense handlers in lockstep
- Status bar: `CreateStatusWindowA/W`, `STATUSCLASSNAMEW` class, `SB_SETPARTS`/`SB_SETTEXTW`/`SB_GETTEXTW`/`SB_GETTEXTLENGTHW`
- Toolbar: `CreateToolbarEx` (Tier 2 — creates a real `ToolbarWindow32` child window record)

**Missing:**
- Rest of the ImageList family: `ImageList_ReplaceIcon`, `ImageList_Remove`,
  `ImageList_SetImageCount`, `ImageList_GetIcon`, `ImageList_SetOverlayImage`, `ImageList_BeginDrag`,
  `ImageList_EndDrag`, `ImageList_DragEnter`, `ImageList_DragLeave`, `ImageList_DragMove`,
  `ImageList_GetDragImage`, `ImageList_SetDragCursorImage`
- Toolbar messages: `Toolbar_Set*` (TB_* handled host-side only for the created window)
- All listview APIs: `ListView_Set*`, `ListView_Get*`, `ListView_InsertColumn`, `ListView_InsertItem`
- All treeview APIs: `TreeView_InsertItem`, `TreeView_DeleteItem`, `TreeView_Expand`, `TreeView_SelectItem`
- All tab control APIs: `TabCtrl_InsertItem`, `TabCtrl_DeleteItem`, `TabCtrl_SetCurSel`, `TabCtrl_GetCurSel`
- All up-down control APIs: `CreateUpDownControl`, `UDM_SetRange`, `UDM_GetRange`, `UDM_SetPos`, `UDM_GetPos`
- All progress bar APIs: `PBM_SetRange`, `PBM_SetPos`, `PBM_DeltaPos`, `PBM_SetMarquee`
- All trackbar APIs: `TBM_SetRange`, `TBM_SetPos`, `TBM_GetPos`, `TBM_SetTic`, `TBM_SetLineSize`, `TBM_SetPageSize`
- All header APIs: `Header_SetItem`, `Header_GetItem`, `Header_InsertItem`, `Header_DeleteItem`
- All rebar APIs
- All property sheet APIs: `PropertySheet`, `CreatePropertySheetPage`, `DestroyPropertySheetPage`
- All task dialog APIs: `TaskDialog`, `TaskDialogIndirect`

## WINMM.dll

Timers and waveOut stubs.

**Implemented:**
- `timeGetTime` — dense row, ms-since-session-epoch (guest clock table slot 2)
- `timeSetEvent` / `timeKillEvent` (Tier 2) — timer handle table in `WinmmState`
  (DllId::Winmm); store-only, callbacks fire on a future host stop
- `waveOutOpen` / `waveOutClose` / `waveOutPrepareHeader` / `waveOutUnprepareHeader` /
  `waveOutWrite` / `waveOutGetNumDevs` (Tier 2) — stub family, no host audio;
  a fake wave-out device exists

**Missing:**
- All other multimedia APIs: waveIn*, mixer*, midi*, aux*, joy*, PlaySound, mciSendString,
  timeGetSystemTime, timeBeginPeriod/timeEndPeriod

## UCRT.dll

~80% coverage.

**Likely missing (would be called by larger apps):**
- `_findfirst`, `_findnext`, `_findclose` (may use Win32 FindFirstFile instead)
- `_stat`, `_fstat`, `_wstat`
- `_access`, `_waccess`
- `_chdir`, `_wchdir`, `_mkdir`, `_wmkdir`, `_rmdir`, `_wrmdir`
- `_unlink`, `_wunlink`, `_remove`, `_wremove`
- `_rename`, `_wrename`
- `_getcwd`, `_wgetcwd`, `_getdcwd`, `_wgetdcwd`
- `_fullpath`, `_wfullpath`
- `_splitpath`, `_wsplitpath`, `_makepath`, `_wmakepath`
- `_dupenv_s`, `_wdupenv_s`, `_environ`, `_wenviron`
- `_localtime64_s`, `_gmtime64_s`, `_mktime64`, `_difftime64` (`_time64`/`_localtime64` landed)
- `_strftime_l`, `_wcsftime_l`, `_date`, `_strdate`, `_time`, `_strtime`, `_tzset`
- `_beginthread`, `_endthread` (`_beginthreadex`/`_endthreadex` have implementation)
- `_execute_onexit_table`, `_initialize_onexit_table`, `_register_onexit_function`
- `_CrtDbgReport` (debug CRT)
- `_controlfp`, `_control87`, `_statusfp`, `_clearfp`
- `_fpieee_flt`
- `_set_thread_local_invalid_parameter_handler` (`_set_invalid_parameter_handler` landed)
- `_seh_filter_dll`, `_seh_filter_exe`
- `_set_se_translator`

## D3D9.dll

61 of 119 `IDirect3DDevice9` methods implemented.

**Implemented** (all backed by the `d3d9_render/` software rasterizer — triangle/
line/point rasterization, VS/PS programs, texture sampling, depth/blend state,
region-limited present; 51 `IDirect3DDevice9` methods + the `IDirect3D9` core
(6) + texture/surface/vertex-buffer/index-buffer/shader objects (23)):

- `Direct3DCreate9`; `IDirect3D9`: `GetAdapterCount`, `GetAdapterMonitor`,
  `GetDeviceCaps`, `GetAdapterDisplayMode`, `CreateDevice`, `Release`
- Drawing: `DrawPrimitive`, `DrawIndexedPrimitive`, `DrawPrimitiveUP`,
  `DrawIndexedPrimitiveUP`; `BeginScene`/`EndScene`/`Present`/`Clear`
- Vertex/index buffers: `CreateVertexBuffer`, `CreateIndexBuffer`, `SetStreamSource`/
  `GetStreamSource`, `SetIndices`/`GetIndices`; `IDirect3DVertexBuffer9`/`IndexBuffer9`:
  `QueryInterface`, `AddRef`, `Release`, `Lock`, `Unlock`, `GetDesc`
- Textures: `CreateTexture`, `SetTexture`/`GetTexture`; `IDirect3DTexture9`:
  `GetLevelCount`, `GetSurfaceLevel`, `LockRect`, `UnlockRect`, `Release`
- Render targets / depth stencil: `CreateRenderTarget`, `SetRenderTarget`/
  `GetRenderTarget`, `CreateDepthStencilSurface`, `SetDepthStencilSurface`/
  `GetDepthStencilSurface`; `IDirect3DSurface9`: `LockRect`, `UnlockRect`,
  `GetDesc`, `Release`
- Shaders: `CreateVertexShader`/`GetVertexShader`/`SetVertexShader`,
  `CreatePixelShader`/`GetPixelShader`/`SetPixelShader`, the full
  `Set/GetVertexShaderConstant{F,I,B}` + `Set/GetPixelShaderConstantF` set,
  `IDirect3DVertexShader9`/`PixelShader9` `Release`
- State: `SetRenderState`/`GetRenderState`, `SetTextureStageState`/
  `GetTextureStageState`, `SetSamplerState`/`GetSamplerState`, `SetFVF`,
  `SetTransform`/`GetTransform`/`MultiplyTransform`, `SetViewport`/`GetViewport`,
  `SetScissorRect`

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
- Most remaining `Get*` state queries not listed above

## SHELL32.dll

**Not implemented in WIE.** Wine 11.0's `shell32.dll` is seeded into the
bottle's `System32` and runs inside the VM (`DllLoadPolicy::NativeOnly`, the
same lane as `comctl32`, `uxtheme`, `urlmon`, `dbghelp`). WIE's builtin shell
module — `CommandLineToArgvW`, the CSIDL map, `SHGetFileInfo`, `ShellExecute`,
`ShellAboutW`, `DragAcceptFiles` — is gone; those are the PE DLL's own code
now, and `shell_folders` (micro-exes) plus a scratch probe run them end to end.

What the DLL needs from the host, all delivered as OS-boundary handlers:

- `kernel32!FindFirstFileW` / `GetFileAttributesW` / `GetPrivateProfileStringW`
  (`.ShellClassInfo` desktop.ini probes) and `Path*` from `shlwapi` — including
  `PathFindExtensionW`, added for `SHELL_FS_ProcessDisplayFilename`.
- `advapi32!RegQueryValueW` (legacy, default value, BYTES) for the explorer
  settings `shell32` reads next to the `RegQueryValueExW` it already had.
- `kernel32!GetVersion`: the packed DWORD's high bit marks the **Windows 9x**
  family, so it is clear now. Wine branches on it (`GetVersion() & 0x80000000`)
  in `shell32`'s display-name and `STRRET` code, and WIE was answering as
  Win9x on an NT profile.
- COM shell folders work without any `HKCR\CLSID\{…}\InprocServer32` seeding:
  `SHCoCreateInstance` resolves the builtin shell classes from an internal
  table, so `SHGetSpecialFolderPathW`, `SHGetFolderPathW` (out of the seeded
  `HKCU\…\Explorer\User Shell Folders`), `SHGetDesktopFolder`,
  `SHParseDisplayName` and `SHGetFileInfoW(SHGFI_DISPLAYNAME)` all work.
- `comctl32`'s delay-loaded MRU ordinals (`#151`–`#157`) now resolve: the PE
  export parser fills its ordinal map for **every** ordinal, not just the named
  ones, which is what `SHAddToRecentDocs` asks for.

**Open — the pidl walk recurses.** A *nested* path (`C:\Users\WIE\…\f.txt`,
i.e. anything below a drive root) and `SHGetFileInfoW(SHGFI_ATTRIBUTES)` never
return: `SHELL32_GetItemAttributes` / `SHELL32_GetDisplayNameOfChild` rebind the
desktop folder forever — the trace is `GetFileAttributesW(C:\Users\WIE\Desktop\)`
→ `GetPrivateProfileString(…\desktop.ini)` → `SHELL32_BindToChild` → repeat,
with the child folder inheriting its parent's `sPathTarget` because
`_ILSimpleGetTextW` returns no text for the item it was handed. `shell_folders`
therefore keeps its test file at the drive root and does not assert the
`SFGAO_*` half of the `SHFILEINFO` block.

**Open — `SHAddToRecentDocs`.** The MRU list persistence reaches
`ntdll!NtCreateKey` (comctl32 calls the native directly), which the host does
not serve yet; the call stops the session with that name.

**Open — drag & drop queries.** `DragQueryFileA/W`, `DragQueryPoint` and
`DragFinish` are Wine's exports now, so they read Wine's own `HDROP`, not the
host's `DragDropState`. The host still posts `WM_DROPFILES` with `FAKE_HDROP`,
which Wine cannot resolve. Serving those four from the host would need the
`host_exports` seam, with Wine's implementation as the fall-through.

## OLE32.dll

**Not implemented in WIE.** `ole32.dll` is Wine's guest PE code, run inside the
VM alongside `combase`/`coml2`/`rpcrt4`. COM class registration, `CoTaskMem*`,
the GUID string conversions and the OLE clipboard / drag-drop lane are all that
binary's own code.

The classic USER32 clipboard family (`RegisterClipboardFormatW/A`,
`Open/Close/EmptyClipboard`, `SetClipboardData/GetClipboardData`,
`EnumClipboardFormats`, `IsClipboardFormatAvailable`) stays WIE's own: it lives
in `crates/wie-winapi/src/clipboard.rs`, and its `ClipboardStore` is a field of
`ClipboardState`. Guest-side only — macOS NSPasteboard bridging is a documented
future lane.

## OLEAUT32.dll

**Not implemented in WIE.** `oleaut32.dll` is Wine's guest PE code: WIE seeds it
from the bottle's `System32` and runs it inside the VM, so the BSTR/Variant core,
the variant arithmetic family and every `SafeArray*` function come from that
binary rather than from a host export list.

## Common dialogs

`comdlg32.dll` is not a WIE module: Wine 11.0's PE build runs in the guest, so
`ChooseFont`, `ChooseColor`, `FindText`, `ReplaceText`, `PrintDlg` and `PageSetupDlg`
are guest code, and their dialogs come from Wine's own embedded resources, which needs
the resource boundary listed below. `GetOpenFileName`/`GetSaveFileName` are the two
exceptions: host handlers open native macOS panels (see [GUI](gui)).

What that boundary still wants, in the order a dialog hits it:

| OS-boundary piece | State |
| --- | --- |
| `kernel32!CreateActCtxW` / `ActivateActCtx` / `DeactivateActCtx` / `ReleaseActCtx` / `AddRefActCtx` / `GetCurrentActCtx` | implemented (`kernel32/actctx.rs`): one fake handle, cookie on activate |
| `ntdll!RtlCreateUnicodeStringFromAsciiz` / `RtlFreeUnicodeString` | implemented (`ntdll.rs`) |
| `kernel32!FindResource`/`LoadResource`/`LockResource`/`SizeofResource` | implemented from the module's own `.rsrc` tree (`kernel32/module.rs`, `wie-pe`'s `resources::find`), so `LockResource` hands back the real template bytes of the module that owns them |
| `user32!CreateDialogIndirectParamA/W`, `DialogBoxIndirectParamA/W` | implemented (`user32/dialog/`): the `lpTemplate` bytes are parsed with `wie_pe::resources::parse_dialog_template` (`DLGTEMPLATE` and `DLGTEMPLATEEX`) and fed to the same builder the id-based pair uses; `DialogBoxIndirectParamW` also runs the in-guest modal loop (`guest_stubs::DialogBoxParam`) |
| `user32!DlgDirListW`, `DlgDirListComboBoxW`, `MapDialogRect`, `SetParent`, `DrawEdge`, `DrawFocusRect`, `InsertMenuItemW`, `SetMenuInfo`, `BeginDeferWindowPos`/`DeferWindowPos`/`EndDeferWindowPos`, `CharLowerW`, `GetClassInfoW` | missing (small handlers). `CheckDlgButton`, `CheckRadioButton`, `IsDlgButtonChecked`, `SendDlgItemMessageA`, `GetWindowInfo` and `GetPropA`/`SetPropA`/`RemovePropA` have since landed (`user32/dialog/api.rs`, `user32/window/mod.rs`, `user32/stubs.rs`) |
| `gdi32!CreateICA`/`CreateICW`, `LineTo`, `MoveToEx`, `Polygon`, `SelectClipRgn`, `CreateRectRgnIndirect`, `GetNearestColor`, `GdiConvertToDevmodeW` | missing (small handlers) |
| `advapi32!RegGetValueW` | implemented (`advapi32/mod.rs`): `hkey`+sub-key resolve through the `RegOpenKeyEx` path, then the shared `RegQueryValueEx` body answers; the `RRF_RT_*` type filter is not enforced (the stored type is reported instead) |

## Other DLLs and Wine guest DLLs

WIE runs standard user-mode DLLs from [Wine](https://gitlab.winehq.org/wine/wine) 11.0 directly inside the guest VM rather than reimplementing every high-level Windows library in Rust immediately. Browse [`guest-dlls/wine/`](https://github.com/wie-project/wie/tree/main/guest-dlls/wine) in the WIE repository for the exact Wine DLLs WIE ships today and plans to implement natively in the future, or Wine's upstream [`dlls/`](https://gitlab.winehq.org/wine/wine/-/tree/master/dlls) tree for their source.

### Currently backed by Wine guest PE DLLs

- `urlmon.dll`, `crypt32.dll`, `uxtheme.dll`, `dbghelp.dll`, `imagehlp.dll`, `shell32.dll`, `ole32.dll`, `oleaut32.dll`, `comdlg32.dll`, and the Wine CRT/C++ runtime DLLs (`ucrtbase`, `msvcrt`, `vcruntime140`, `msvcp*`).
- Open boundary gaps on Wine's `urlmon.dll`: `shlwapi` URL helpers `UrlCanonicalizeW`, `PathCreateFromUrlW`, and `UrlGetPartW` are not yet implemented (`CreateUri` works without them).

### Currently implemented on the host

- **`WS2_32.dll`:** TCP loopback sockets over host `std::net`.
- **`WININET.dll`:** HTTP/1.1 client over host `std::net` (`https://` returns `ERROR_INTERNET_UNRECOGNIZED_SCHEME`).
- **`ntdll.dll`:** core `Nt*` and `Rtl*` memory, process, timing, synchronization, and unwind surface; `api-ms-win-core-*` non-CRT sets remain a gap.
- **`ADVAPI32.dll` (CryptoAPI):** SHA-1/SHA-256 hashing and `/dev/urandom` entropy.
- **`MSIMG32.dll`:** `AlphaBlend`, `TransparentBlt`, and `GradientFill`.
- **`opengl32.dll`:** GL 1.1 fixed-function software renderer, GL 1.5 buffer objects, display lists, Gouraud lighting, and a GLSL ES 1.00 interpreter (~130 exports). Stencil, FBOs, multisample, mipmaps, dynamic loop bounds, and custom attribute names remain stubbed or unsupported.
- **`IMM32.dll`:** benign no-ops (IME is a non-goal).
- **`SETUPAPI.dll` and `CFGMGR32.dll`:** empty device enumeration.
- **`MSVCR71/100/110/120/140.dll` and `MSVCP*`:** forwarded into the UCRT dispatch path plus `_s` secure-CRT helpers.
