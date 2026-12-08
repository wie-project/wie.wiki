# Status: what works today, performance, roadmap

The capability matrix, the benchmarks and the roadmap. This page is the long-form companion to the README.

## The short version

- The default engine is the Hypervisor.framework VM (`WIE_CPU=vm`). The Cranelift JIT (`WIE_CPU=jit`) and the iced-x86 interpreter (`WIE_CPU=iced`) remain selectable.
- Real Windows GUI apps run: Notepad with menus, dialogs and printing; 7-Zip on the console; DOOM Retro at ~50 fps in a window.
- D3D9 is the weak spot. 61 of 119 `IDirect3DDevice9` methods are implemented, about 51%.
- The next milestone is Qt-class apps. See [Next](next) for the CPU and verification work that comes first.
- 32-bit guests are out of scope, and so is full Windows compatibility.

## What works today

| Capability | Status | Proof |
| --- | --- | --- |
| Real-world GUI app | Yes | Windows Notepad (katahiromz/RNotepad): menus, Find/Replace, Go To, Time/Date, Save/Open, Print |
| Real-world PE | Yes | Windows 7-Zip console: create, list and extract `.7z` |
| Console apps | Yes | `crt_hello`, heap matrix, argv/stdin, file I/O |
| Terminal games | Yes | 2048, Snake (mingw-w64 builds) |
| C++ and SEH | Yes | MSVC-style exceptions, hardware-fault handlers |
| DLL loading | Yes | Import resolution, fake-VA hooking |
| Multithreading | Yes | 1:1 threads, critical sections, events, semaphores, Interlocked, TLS |
| GUI windows | Yes | Real macOS windows, WM_SIZE/PAINT/COMMAND, focus, capture |
| Controls | Yes | BUTTON, STATIC, EDIT (caret, selection, row-level repaints), LISTBOX, COMBOBOX, status bar |
| Dialogs | Yes | RT_DIALOG parsing. The Find/Font/Color/Print/Page Setup dialogs are Wine's `comdlg32.dll` running in the guest; Open/Save panels and confirmations are native macOS panels |
| Menus | Yes | Guest menu bars mirrored into the macOS top bar |
| Printing | Yes | File then Print ends in the macOS print panel (printer or Save as PDF) |
| File access | Yes | Global app-data bottle by default. Open/Save dialogs read and write anywhere on your Mac |
| Text | Yes | Real macOS system fonts (Unicode, proportional, bold/italic) |
| Graphics (D3D9) | Partial | Software renderer: Clear, triangles, textures with full mip chains, alpha blend, depth, VS 2.0 and PS 2.0 (flow control, predication, relative addressing), point and line primitives, near-plane clipping. 61 of 119 `IDirect3DDevice9` methods landed (~51%). An opt-in Metal path (`WIE_D3D9=gpu`) runs the same draws through `safe-metal` |
| Present | Yes | One Core Animation layer per window, fed by `IOSurface`. CPU frames are copied into a rotated surface; a D3D9 GPU frame is handed over with no copy |

The WinAPI surface is intentionally incomplete. Many handlers are stubs that are enough for the micro-suite and engine bring-up. The gap list is in [Missing WinAPI handlers](missing-winapi-handlers).

### App identity: the guest's own name and icon

Under `wie run --gui` the app presents itself as its binary describes it.

- The window title is `FileDescription`, then `ProductName`, then the exe stem, prefixed onto the guest caption.
- The Dock tile comes from the first `RT_GROUP_ICON`: 1/4/8/24/32-bpp DIBs decoded to RGBA8, 256 px PNG payloads handed to AppKit's decoder, set with `-[NSApplication setApplicationIconImage:]`.
- The code lives in `crates/wie-pe/src/identity.rs`, `crates/wie-pe/src/resources/icon.rs`, `crates/wie-cli/src/gui/identity.rs` and `crates/wie-cli/src/gui/app.rs`. The record is in `docs/architecture/continuation.md` §1(b).
- The menu-bar application name is not controllable for an unbundled CLI. AppKit takes it from `CFBundleName` or the process name, and `NSProcessInfo` has no setter.

### The remaining gap: a title set after the window exists

A guest `SetWindowTextW` or `WM_SETTEXT` after the window exists never reaches the macOS title bar. `crates/wie-winapi/src/user32/window/text.rs` writes the guest's `window.title` and requests a paint, but `PresentState`'s `windows_rev` does not move, so the host's `reconcile_windows` never re-reads it and the title keeps the caption the window was created with.

Two shapes would close it:

- Host-only polling. `crates/wie-cli/src/gui/app.rs` takes a per-frame or throttled `GuestHandle::guest_top_level_windows()` snapshot, keeps the last caption per `hwnd`, and calls `Window::set_title` when one changes. It touches `app.rs` alone, but pays a state lock and a `Vec<(u64, String, i32, i32)>` allocation on the present path.
- A revision hook. A caption revision is bumped by `SetWindowText` and the `WM_SETTEXT` dispatch arm in `crates/wie-winapi/src/user32/window/text.rs`, published through the present state and surfaced on `GuestHandle` in `crates/wie-runtime/src/session/window/mod.rs` (with `crates/wie-runtime/src/session/mod.rs`), so `app.rs` reacts only when the revision moves. Cheaper per frame, but it edits `wie-winapi` and `wie-runtime`, which the app-identity lane does not own.

## Performance

Headline numbers on Apple Silicon release builds. Re-measure with `WIE_RUNTIME_PROFILE=1`.

| Workload | Wall time | Notes |
| --- | ---: | --- |
| `long_loop` (100M) | ~0.11 s | VM, default. `check.sh --only perf` budget: 0.55 s |
| Micro guests (`crt_hello`, …) | 8–13 ms | VM start-up included |
| `7za h -scrcsha256`, 32 MiB | 0.13 s | JIT: 1.5 s |
| `7za a -mx1`, 36 MiB, threaded | 2.3 s | JIT: 58–67 s |
| DOOM Retro (`-iwad freedoom2.wad`) | ~50 fps | VM, default; see [DOOM Retro performance](perf-doom) |

Measured 2026-11-29 on an Apple M3, release build. For where the time actually goes inside a guest, read [Where time goes](where-time-goes).

## Roadmap

The destination is Qt-class desktop apps, games, and anything linking the wider system-DLL surface. Each pillar lists what it takes, why real apps need it, and the current state: Yes for landed, Partial, No for missing. The per-DLL gap inventory lives in [Missing WinAPI handlers](missing-winapi-handlers).

### 1. CPU and ABI fidelity

Everything else sits on this.

| Feature | Why apps need it | State |
| --- | --- | --- |
| SIMD breadth (SSE4.1/4.2, AVX, AVX2, BMI1/2, FMA, POPCNT, CRC32, RDRAND, AES-NI, SHA) | Modern Qt builds and game engines compile with `/arch:AVX2` and dispatch on CPUID feature bits | Partial: VM translates SSE through AVX/AVX2/FMA, AES-NI, PCLMULQDQ, SHA-256 and x87 transcendentals; SHA-1, BCD and x87 env saves remain missing |
| CPUID fidelity | Binaries branch on reported features, so lying breaks the chosen code path | Partial |
| RDTSC / RDTSCP semantics, QPC/QPF coherence | Frame pacing, profilers, game timers | Yes: QPC and GetTickCount landed |
| x87 / MMX for older binaries | Legacy 32-bit-era PE32 payloads. 32-bit apps are a non-goal, but DLL payloads appear | Partial: iced covers them, the JIT is limited |
| JIT unwind metadata (`unwind_info = false` today) | C++ exceptions thrown through JIT-compiled frames need .pdata-equivalent info | No: deliberate gap, JIT only |

### 2. Win32 surface: DLLs with zero coverage

| DLL | What real apps use it for | State |
| --- | --- | --- |
| `WS2_32` | QtNetwork, game multiplayer, updaters, any TCP or UDP | Yes: real loopback TCP (Tier-1 wave) |
| `WININET` | HTTP, update checks, web content | Yes: host HTTP (Tier-3 wave) |
| `URLMON` | URL parsing, downloads | Yes: Wine's PE DLL (`CreateUri`, `URLDownloadToFile`) |
| `CRYPT32` | Certificates, code signing, hash APIs | Yes: Wine 11.0 PE DLL (native, `NativeOnly`). The CryptoAPI CSP calls (`CryptAcquireContext`, `CryptGenRandom`, hashing) are `advapi32` host exports with real SHA-1/SHA-256 and urandom |
| `MSIMG32` | AlphaBlend, TransparentBlt (GDI-era UI polish) | Yes (Tier-1 wave) |
| `IMM32` | IME text input for CJK apps and Qt text fields | Yes: benign no-ops, IME is a non-goal |
| `SETUPAPI` / `CFGMGR32` | Installers, device queries | Yes: empty device enumeration (Tier-1 wave) |
| `UXTHEME` | Visual styles; Qt apps call `SetWindowTheme` | Yes: Wine 11.0 PE DLL (native, `NativeOnly`) |
| `SHELL32` | CSIDL and known folders, `SHGetDesktopFolder`, `SHParseDisplayName`, `SHGetFileInfo`, `ShellExecute`, `CommandLineToArgvW` | Yes: Wine 11.0 PE DLL (native, `NativeOnly`). CSIDL answers come out of the seeded `User Shell Folders` hive, so `SHGetFolderPathW` and `SHGetSpecialFolderPathW` work. The pidl walk still spins on a nested path or `SHGFI_ATTRIBUTES` |
| `MSVCR71` / `MSVCP71`, `MSVCR100/110/120/140` | Legacy CRT binaries | Yes: forwarded into ucrt and the `_s` family (Tier-1 and Tier-3 waves) |
| `DBGHELP` / `IMAGEHLP` | Crash handlers, stack walking | Yes: Wine 11.0 PE DLLs (native, `NativeOnly`). `SymInitializeW(..., fInvadeProcess=TRUE)` walks the guest PEB and module list |
| `ntdll` | The Nt* and Rtl* surface modern toolchains link | Yes: Nt* and Rtl* dispatch plus api-set check (Tier-3 wave) |
| `opengl32` | Qt GL contexts (WGL), legacy gl* | Yes: real GL 1.1 fixed-function software renderer, GL 1.5 buffer objects, display lists, Gouraud lighting. Matrices, immediate mode, client arrays, VBOs, display lists, depth and blend, GL_RGBA textures; swap publishes the rendered frame, `wglGetProcAddress` resolves dispatch exports. GLSL, stencil and FBO stubs remain |

### 3. Qt-class apps (Qt5, Qt6, Electron-class)

| Feature | State | Detail |
| --- | --- | --- |
| OpenGL (WGL, `opengl32`) | Yes | Qt Quick and the Qt OpenGL backend render through it, which makes it the biggest single blocker for real Qt apps. Real GL 1.1 fixed-function renderer, GL 1.5 buffer objects, display lists, Gouraud lighting, and GLSL ES 1.00 shaders from a hand-written lexer, parser and interpreter: attribute/varying/uniform, constructors, swizzles, ternary, constant-bounded `for`, user functions, the built-ins `gl_Position`/`gl_FragColor`/`gl_FragCoord`/`texture2D`/`gl_ModelViewProjectionMatrix`, per-pixel varying interpolation, and `glGetUniformLocation`/`glUniform*`/`glUniformMatrix4fv`. `gl_quad` renders a red quad, a checkerboard texture, client-array and VBO triangles, a lit quad, a display list, a `v_uv` gradient shader quad and a `texture2D` shader quad, all self-verified through `glReadPixels`. Still stubbed: stencil, FBOs and multisample, mipmaps, dynamic loop bounds (link error), custom attribute names (link error) |
| API-set forwarding (`api-ms-win-*`) | Yes | Modern Qt6 links these names. Forwarding exists at 7 sites, and `tests/api_sets.rs` asserts the crt-* families classify |
| OLE clipboard and drag-drop (`IDropTarget`, OLE formats) | Partial | Qt's clipboard and DnD are OLE-based, not CF_*-based. Guest side landed: `OleSet`/`OleGetClipboard`, `IDataObject`, the classic clipboard family. Missing: the NSPasteboard host bridge, real DnD |
| COM registration lookup | No | `CoCreateInstance` returns `REGDB_E_CLASSNOTREG`. Qt ActiveX/QAxWidget and many frameworks need real COM servers |
| Registry breadth | Partial | QSettings reads and writes the hive, and per-bottle persistence exists. The `RegDelete*` and security family are missing |
| Fonts | Partial | `EnumFontFamiliesExW/A`, `EnumFonts` and `AddFontResource`/`RemoveFontResource` landed with real fontdb enumeration and a full-iteration callback bridge, plus `GetGlyphOutline` `GGO_BITMAP`. Font linking is missing |
| `ReadDirectoryChangesW` | Yes | `QFileSystemWatcher` works through notify/kqueue in the sync form, with the `FindFirstChangeNotification` family |
| `CreateProcess` | Yes | `QProcess` works through an in-process child session: `CreateProcessW/A`, `GetExitCodeProcess`, `OpenProcess`, `WaitForSingleObject` on process handles. The `spawn_child` micro verifies exit code 42 |
| Locales | No | `CompareString`, `LCMapString`, `GetLocaleInfo` for collation and string mapping |
| Console APIs | Partial | `ReadConsoleInput` and friends for interactive CLIs |

### 4. Games

| Feature | State | Detail |
| --- | --- | --- |
| D3D9 completion | Partial | 61 of 119 device methods. Missing: cube and volume textures, materials and lighting, clip planes, queries, swap chains, `Reset`, `TestCooperativeLevel`, VS 3.0 and PS 3.0 |
| D3D11 and DXGI | No | Modern titles |
| GPU offload | No | Move rasterization to Metal compute while the software renderer stays the correctness oracle. Decision open, gated on measured frame-budget headroom |
| Audio | Partial | XAudio2 and DirectSound are absent. `waveOut`/winmm has a bounded playback sink, timed `WOM_DONE` delivery and window/event callback routing, but no host audio output |
| Input | Partial | Keyboard and mouse are covered by the DirectInput8 shim and RawInput, both landed (see [input shims](#input-shims)). XInput for controllers is missing |
| Fullscreen | Partial | Exclusive mode, `ChangeDisplaySettings`, monitor enumeration |
| Timing and perf | Partial | QPC is present. SIMD JIT quality and frame pacing are the perf levers |

### 5. Process model and inter-process plumbing

| Feature | State | Detail |
| --- | --- | --- |
| Child processes | No | Creation and exit codes work through the in-process child session (see pillar 3). Stdio pipes and console inheritance are missing |
| Named pipes and mailslots | No | IPC between a parent and its children |
| Job objects | Partial | Create and assign landed; `Set/QueryInformationJobObject` is incomplete |
| Thread pools and fibers | Partial | `QueueUserWorkItem`, `SwitchToFiber` |

### 6. User-facing completeness

| Feature | State | Detail |
| --- | --- | --- |
| Clipboard | Partial | EDIT cut/copy/paste landed. All formats including OLE are missing |
| IME (IMM32) | No | CJK input |
| Fonts | Partial | Enumeration, `AddFontResource`, `GetGlyphOutline` (see pillar 3) |
| Time zones and DST | Partial | `GetTimeZoneInformation` correctness |

### 7. Ecosystem and tooling

| Feature | State | Detail |
| --- | --- | --- |
| Installers (Inno Setup, NSIS) | Partial | Needs registry, shell links, `ShellExecuteEx`, COM |
| Manifests and SxS activation contexts | Partial | Modern apps ship manifests, and resolution may matter |
| `version.dll` | Yes | Landed as an RNotepad dependency |
| DirectInput8 (`dinput8.dll`) | Partial | Keyboard and mouse shim, landed 2026-09-26 (see [input shims](#input-shims)) |
| RawInput | Yes | Real API surface plus `WM_INPUT` delivery, landed 2026-09-26 (see [input shims](#input-shims)) |

#### Input shims

Both landed on 2026-09-26.

**DirectInput8** is a keyboard and mouse compatibility shim over the existing input state: two devices, real guest COM vtables (an 11-slot `IDirectInput8`, a 32-slot `IDirectInputDevice8`), and `GetDeviceState` honouring the offsets the guest declared in its own `DIDATAFORMAT`. Joysticks, force feedback, HID, action maps and buffered event calls fail with a specific `HRESULT`.

Mouse buttons and the wheel are real, from one source of truth. `GetDeviceState` reports `rgbButtons[0..4]` from the host's live `MK_*` mask and `lZ` from accumulated wheel notches (120 per notch, consumed on read like `lX`/`lY`), carried by the presenter-side window mirror. That is the same lock-free seam as `set_key_state`/`set_cursor_pos`, so no input event takes the big guest lock. `GetKeyState`, `GetAsyncKeyState` and `GetKeyboardState` project the five mouse rows from that same mask at read time rather than reading `KeyboardState`, which the host never wrote for mouse VKs and could therefore only ever be a permanently wrong second source. The VK-to-MK mapping lives in exactly one place (`state::MOUSE_BUTTON_SLOTS`: VK code, `MK_*` bit, `rgbButtons` index), because Win32 has two spellings of "is the left button down" and they must not drift. `DIDEVCAPS::dwAxes` reports 3 for the mouse, since the wheel is a real third relative axis. Buttons are level state, the wheel is relative, and button state is reported regardless of `SetCapture`, matching Windows: capture routes messages, not device state. `SDL_DIRECTINPUT_ENABLED=0` stays.

**RawInput** is a real API surface plus `WM_INPUT` delivery, replacing four fake stubs. Two views of one buffered input: a fake-`HRAWINPUT` map that is never consumed, and a FIFO that `GetRawInputBuffer` drains, so a drain cannot invalidate an `lParam` a guest still holds. Payloads are synthesized, because macOS exposes no raw HID stream, and `GetRawInputBuffer` is process-wide rather than per-thread. Both deviations are documented at the module.

### The next milestone

Qt-class apps. OpenGL, `CreateProcess`, winsock and the OLE clipboard and drag-drop stack unlock real Qt5 GUI apps; audio, D3D9 completion and GPU offload then unlock games.

## Run modes

`wie run <exe>` has two shapes, chosen by the flags and never by the host. Micro is the default and covers everything else; console is `--console`; `--persistent`, `--gui` and `--screenshot` are their own entries.

- **micro**: one shot, bounded by a fixed budget of host API stops. That bound keeps a hung micro test from hanging the suite, and CI relies on it (`run-micro-suite.sh` passes no `--max-api`). Hitting the budget now says so, naming the budget, that it is a CI wall, and the two ways to move it, instead of the old "did not reach ExitProcess", which read as a crash printed over a board the guest had just drawn. Micro stays the default on a terminal as well: a run that decided its mode from `isatty` made `WIE_RUNTIME_PROFILE=1 wie run long_loop.exe` take the interactive entry, which never exits and prints no report, so profiling a micro from a terminal stopped working. Explicit flag, explicit mode.
- **console** (`--console`): raw mode restored on every exit path, live host stdin, the runtime re-entered per quantum until the guest calls `ExitProcess`. This is the mode that plays a game reading the keyboard.

**Open trap, console only:** a pty whose input has closed leaves the guest polling forever, because the live-stdin path reports "no input" rather than EOF. A human's terminal never reaches EOF, so this only bites scripted pty runs. The fix is an EOF stop in the live-stdin read path, next to the existing Ctrl+C stop. Not done yet.

## History

Early work targeted an alternate way to run FuSoYa's Lunar Magic and used the Unicorn Engine. After full init sequences proved feasible, the Unicorn-specific paths were removed in favour of iced-x86 and Cranelift.

The 2026 roadmap then landed the memory backend (mmap-only, soft translate), the JIT fast paths (multi sticky, region pins, super path, SIMD, bulk strings), the GUI program (windows, controls, dialogs, menus, fonts, then present), the D3D9 software renderer, the Hypervisor.framework backend, and a type-system-driven architecture cleanup.

The 2026-08 wave added native macOS dialogs, real printing, the global-bottle policy (no setup: apps just work, exes install to `C:\Program Files\{name}\`, the Windows folder skeleton is seeded), a zero-copy struct-read layer, VS 2.0 and PS 2.0 shader execution with flow control, and the pull-based repaint system.

This project uses code generated by artificial intelligence for implementation, tests and architecture drafts, reviewed and steered by the author.
