# Status: what works today, performance, roadmap

The capability matrix, the benchmarks and the roadmap. This page is the long-form companion to the README.

## The short version

- The default engine is the Hypervisor.framework VM, `WIE_CPU=vm`. The Cranelift [JIT](https://en.wikipedia.org/wiki/Just-in-time_compilation) at `WIE_CPU=jit` and the iced-x86 interpreter at `WIE_CPU=iced` remain selectable.
- Real Windows GUI apps run: Notepad with menus, dialogs and printing; 7-Zip on the console; DOOM Retro at ~50 fps in a window.
- [D3D9](https://en.wikipedia.org/wiki/Direct3D) is the weak spot: 61 of 119 `IDirect3DDevice9` methods are implemented, about 51%.
- The next milestone is Qt-class apps; see [Next](next) for the CPU and verification work that comes first. 32-bit guests are out of scope, and so is full Windows compatibility.

## What works today

| Capability | Status | Proof |
| --- | --- | --- |
| Real-world GUI app | Yes | Windows Notepad, the katahiromz/RNotepad build: menus, Find/Replace, Go To, Time/Date, Save/Open, Print |
| Real-world PE | Yes | Windows 7-Zip console: create, list and extract `.7z` |
| Console apps | Yes | `crt_hello`, heap matrix, argv/stdin, file I/O |
| Terminal games | Yes | 2048 and Snake, mingw-w64 builds |
| C++ and SEH | Yes | MSVC-style exceptions, hardware-fault handlers |
| DLL loading | Yes | Import resolution, fake-VA hooking |
| Multithreading | Yes | 1:1 threads, critical sections, events, semaphores, Interlocked, TLS |
| GUI windows | Yes | Real macOS windows, WM_SIZE/PAINT/COMMAND, focus, capture |
| Controls | Yes | BUTTON, STATIC, EDIT with caret, selection and row-level repaints, LISTBOX, COMBOBOX, status bar |
| Dialogs | Yes | RT_DIALOG parsing. The Find, Font, Color, Print and Page Setup dialogs are Wine's `comdlg32.dll` running in the guest; Open/Save panels and confirmations are native macOS panels |
| Menus | Yes | Guest menu bars mirrored into the macOS top bar |
| Printing | Yes | File then Print ends in the macOS print panel, printer or Save as PDF |
| File access | Yes | Global app-data bottle by default. Open/Save dialogs read and write anywhere on your Mac |
| Text | Yes | Real macOS system fonts: Unicode, proportional, bold and italic |
| Graphics, D3D9 | Partial | Software renderer: Clear, triangles, textures with full mip chains, alpha blend, depth, VS 2.0 and PS 2.0 with flow control, predication and relative addressing, point and line primitives, near-plane clipping. 61 of 119 `IDirect3DDevice9` methods landed, about 51%. An opt-in Metal path at `WIE_D3D9=gpu` runs the same draws through `safe-metal` |
| Present | Yes | One Core Animation layer per window, fed by `IOSurface`. CPU frames are copied into a rotated surface; a D3D9 GPU frame is handed over with no copy |

The WinAPI surface is intentionally incomplete. Many handlers are stubs that are enough for the micro-suite and engine bring-up; the gap list is in [Missing WinAPI handlers](missing-winapi-handlers). App identity rules, and the one title gap left, are in [Architecture](Architecture) and [Next](next).

## Performance

Headline numbers on Apple Silicon release builds. Re-measure with `WIE_RUNTIME_PROFILE=1`.

| Workload | Wall time | Notes |
| --- | ---: | --- |
| `long_loop` (100M) | ~0.11 s | VM, default. `check.sh --only perf` budget: 0.55 s |
| Micro guests (`crt_hello`, …) | 8–13 ms | VM start-up included |
| `7za h -scrcsha256`, 32 MiB | 0.13 s | JIT: 1.5 s |
| `7za a -mx1`, 36 MiB, threaded | 2.3 s | JIT: 58–67 s |
| DOOM Retro (`-iwad freedoom2.wad`) | ~50 fps | VM, default; see [DOOM Retro performance](perf-doom) |

Measured on an Apple M3, release build; for where the time actually goes inside a guest, read [Where time goes](where-time-goes).

## Roadmap

The destination is Qt-class desktop apps, games, and anything linking the wider system-DLL surface. Each pillar lists what it takes, why real apps need it, and the state: Yes for landed, Partial, No for missing. The per-DLL gap inventory is in [Missing WinAPI handlers](missing-winapi-handlers). The milestone itself is Qt-class apps: OpenGL, `CreateProcess`, winsock and the OLE clipboard and drag-drop stack unlock real Qt5 GUI apps, after which audio, D3D9 completion and GPU offload unlock games.

### 1. CPU and [ABI](https://en.wikipedia.org/wiki/Application_binary_interface) fidelity

Everything else sits on this.

| Feature | Why apps need it | State |
| --- | --- | --- |
| [SIMD](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data) breadth: SSE4.1 and 4.2, AVX, AVX2, BMI1 and 2, FMA, POPCNT, CRC32, RDRAND, AES-NI, SHA | Modern Qt builds and game engines compile with `/arch:AVX2` and dispatch on CPUID feature bits | Partial: the VM translates SSE through AVX/AVX2/FMA, AES-NI, PCLMULQDQ, SHA-256 and x87 transcendentals; SHA-1, BCD and x87 env saves remain missing |
| CPUID fidelity | Binaries branch on reported features, so lying breaks the chosen code path | Partial |
| RDTSC and RDTSCP semantics, QPC/QPF coherence | Frame pacing, profilers, game timers | Yes: QPC and GetTickCount landed |
| x87 and MMX for older binaries | Legacy 32-bit-era PE32 payloads. 32-bit apps are a non-goal, but DLL payloads appear | Partial: iced covers them, the JIT is limited |
| JIT unwind metadata, `unwind_info = false` today | C++ exceptions thrown through JIT-compiled frames need .pdata-equivalent info | No: deliberate gap, JIT only |

### 2. Supported DLLs

WIE splits Windows DLLs across two layers: OS-boundary libraries implemented in Rust on the host, and 96 unmodified [Wine](https://gitlab.winehq.org/wine/wine) 11.0 PE64 system DLLs that run directly inside the guest VM. Four mid-tier DLLs (`shlwapi.dll`, `version.dll`, `msimg32.dll`, `setupapi.dll`) are hybrid (`NativeThenBuiltin`): Wine's PE build runs when present, with a host fallback otherwise. See [Missing WinAPI handlers](missing-winapi-handlers) for per-DLL export gaps.

#### Host-implemented DLLs

| DLL | State |
| --- | --- |
| `kernel32.dll` | Implemented (~90%) |
| `kernelbase.dll` | Implemented (forwarded to `kernel32`, `advapi32`, `version`, `shlwapi`, `ntdll`) |
| `ntdll.dll` | Implemented (partial) |
| `user32.dll` | Implemented (~80%) |
| `gdi32.dll` | Implemented (partial) |
| `advapi32.dll` | Implemented (~50%) |
| `d3d9.dll` | Implemented (partial: 61 of 119 `IDirect3DDevice9` methods) |
| `opengl32.dll` | Implemented (partial: GL 1.1/1.5 + GLSL ES 1.00; stencil, FBOs, multisample, mipmaps stubbed) |
| `winmm.dll` | Implemented (partial: timers, `waveOut` and driver stubs) |
| `dinput8.dll` | Implemented (partial: keyboard and mouse shim; see [input shims](#input-shims)) |
| `ws2_32.dll` | Implemented (TCP loopback) |
| `wininet.dll` | Implemented (HTTP/1.1, no TLS) |
| `winhttp.dll` | Stub |
| `imm32.dll` | Stub (benign no-ops; IME is a non-goal) |
| `cfgmgr32.dll` | Stub (empty device enumeration) |
| `shlwapi.dll`, `version.dll`, `msimg32.dll`, `setupapi.dll` | Implemented (hybrid: Wine 11.0 PE preferred, host fallback otherwise) |
| `libwinpthread-1.dll`, `libstdc++-6.dll` | Implemented (hybrid: native PE preferred, host fallback otherwise) |
| `comdlg32.dll`, `sdl2.dll` | Guest PE with host-export seams (native macOS Open/Save panels; SDL2 pixel-mover acceleration) |

#### Wine 11.0 guest PE DLLs (96 pinned DLLs)

All 96 binaries live in [`guest-dlls/wine/`](https://github.com/wie-project/wie/tree/main/guest-dlls/wine) and are pinned in `crates/wie-winapi/src/vfs/guest_dlls.rs` (`wie dlls list`). `api-ms-win-crt-*` and `ucrtbased.dll` resolve to `ucrtbase.dll`.

| Category | Count | DLLs |
| --- | ---: | --- |
| C, C++, Concurrency, OpenMP and ATL runtimes | 33 | `ucrtbase.dll`, `msvcrt.dll`, `vcruntime140.dll`, `vcruntime140_1.dll`, `msvcp140.dll`, `msvcp140_1.dll`, `msvcp140_2.dll`, `msvcp140_atomic_wait.dll`, `msvcp140_codecvt_ids.dll`, `concrt140.dll`, `msvcp60.dll`, `msvcr71.dll`, `msvcp71.dll`, `msvcr80.dll`, `msvcp80.dll`, `msvcr90.dll`, `msvcp90.dll`, `msvcr100.dll`, `msvcp100.dll`, `msvcr110.dll`, `msvcp110.dll`, `msvcr120.dll`, `msvcp120.dll`, `vcomp.dll`, `vcomp100.dll`, `vcomp110.dll`, `vcomp120.dll`, `vcomp140.dll`, `atl.dll`, `atl80.dll`, `atl90.dll`, `atl100.dll`, `atl110.dll` |
| COM, OLE and RPC | 10 | `rpcrt4.dll`, `coml2.dll`, `combase.dll`, `propsys.dll`, `ole32.dll`, `oleaut32.dll`, `oleacc.dll`, `oledlg.dll`, `olepro32.dll`, `hlink.dll` |
| Shell, common controls, dialogs and visual styles | 8 | `shell32.dll`, `shcore.dll`, `shlwapi.dll`, `comctl32.dll`, `comdlg32.dll`, `uxtheme.dll`, `dwmapi.dll`, `urlmon.dll` |
| 2D imaging, text and rich edit | 8 | `gdiplus.dll`, `windowscodecs.dll`, `msimg32.dll`, `usp10.dll`, `riched20.dll`, `msftedit.dll`, `mlang.dll`, `t2embed.dll` |
| Cryptography and trust | 8 | `bcrypt.dll`, `bcryptprimitives.dll`, `ncrypt.dll`, `crypt32.dll`, `rsaenh.dll`, `wintrust.dll`, `cryptnet.dll`, `cryptui.dll` |
| XML and scripting | 6 | `xmllite.dll`, `msxml3.dll`, `msxml6.dll`, `scrrun.dll`, `jscript.dll`, `vbscript.dll` |
| System, diagnostics and utilities | 16 | `version.dll`, `setupapi.dll`, `dbghelp.dll`, `imagehlp.dll`, `psapi.dll`, `userenv.dll`, `wtsapi32.dll`, `powrprof.dll`, `rstrtmgr.dll`, `mpr.dll`, `pdh.dll`, `wevtapi.dll`, `credui.dll`, `normaliz.dll`, `cabinet.dll`, `lz32.dll` |
| Input and multimedia | 7 | `hid.dll`, `xinput1_3.dll`, `xinput1_4.dll`, `xinput9_1_0.dll`, `msacm32.dll`, `msvfw32.dll`, `avifil32.dll` |

### 3. Qt-class apps: Qt5, Qt6, Electron-class
| Feature | State | Detail |
| --- | --- | --- |
| OpenGL, WGL and `opengl32` | Yes | Qt Quick and the Qt OpenGL backend render through it, which makes it the biggest single blocker for real Qt apps. Real GL 1.1 fixed-function renderer, GL 1.5 buffer objects, display lists, Gouraud lighting, and GLSL ES 1.00 shaders from a hand-written lexer, parser and interpreter: attribute/varying/uniform, constructors, swizzles, ternary, constant-bounded `for`, user functions, the built-ins `gl_Position`/`gl_FragColor`/`gl_FragCoord`/`texture2D`/`gl_ModelViewProjectionMatrix`, per-pixel varying interpolation, and `glGetUniformLocation`/`glUniform*`/`glUniformMatrix4fv`. `gl_quad` renders a red quad, a checkerboard texture, client-array and VBO triangles, a lit quad, a display list, a `v_uv` gradient shader quad and a `texture2D` shader quad, all self-verified through `glReadPixels`. Still stubbed: stencil, FBOs and multisample, mipmaps, dynamic loop bounds and custom attribute names, the last two as link errors |
| API-set forwarding, `api-ms-win-*` | Yes | Modern Qt6 links these names. Forwarding exists at 7 sites, and `tests/api_sets.rs` asserts the crt-* families classify |
| OLE clipboard and drag-drop, `IDropTarget` and OLE formats | Partial | Qt's clipboard and DnD are OLE-based, not CF_*-based. Guest side landed: `OleSet`/`OleGetClipboard`, `IDataObject`, the classic clipboard family. Missing: the NSPasteboard host bridge, real DnD |
| COM registration lookup | No | `CoCreateInstance` returns `REGDB_E_CLASSNOTREG`. Qt ActiveX/QAxWidget and many frameworks need real [COM](https://en.wikipedia.org/wiki/Component_Object_Model) servers |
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
| Input | Partial | Keyboard and mouse are covered by the DirectInput8 shim and RawInput, both landed; see [input shims](#input-shims). Wine's `xinput1_3.dll`, `xinput1_4.dll` and `xinput9_1_0.dll` load in the guest, but host gamepad passthrough is missing |
| Fullscreen | Partial | Exclusive mode, `ChangeDisplaySettings`, monitor enumeration |
| Timing and perf | Partial | QPC is present. SIMD JIT quality and frame pacing are the perf levers |

### 5. Process model and inter-process plumbing
| Feature | State | Detail |
| --- | --- | --- |
| Child processes | No | Creation and exit codes work through the in-process child session described in pillar 3. Stdio pipes and console inheritance are missing |
| Named pipes and mailslots | No | IPC between a parent and its children |
| Job objects | Partial | Create and assign landed; `Set/QueryInformationJobObject` is incomplete |
| Thread pools and fibers | Partial | `QueueUserWorkItem`, `SwitchToFiber` |

### 6. User-facing completeness
| Feature | State | Detail |
| --- | --- | --- |
| Clipboard | Partial | EDIT cut/copy/paste landed. All formats including OLE are missing |
| IME, IMM32 | No | CJK input |
| Time zones and DST | Partial | `GetTimeZoneInformation` correctness |

### 7. Ecosystem and tooling
| Feature | State | Detail |
| --- | --- | --- |
| Installers: Inno Setup, NSIS | Partial | Needs registry, shell links, `ShellExecuteEx`, COM |
| Manifests and SxS activation contexts | Partial | Modern apps ship manifests, and resolution may matter |
| `version.dll` | Yes | Wine 11.0 PE DLL (`NativeThenBuiltin`), with a host fallback |
| DirectInput8, `dinput8.dll` | Partial | Keyboard and mouse shim; see [input shims](#input-shims) |
| RawInput | Yes | Real API surface plus `WM_INPUT` delivery; see [input shims](#input-shims) |

#### Input shims

**DirectInput8** is a keyboard and mouse compatibility shim over the existing input state: two devices, real guest COM vtables with an 11-slot `IDirectInput8` and a 32-slot `IDirectInputDevice8`, and `GetDeviceState` honouring the offsets the guest declared in its own `DIDATAFORMAT`. Joysticks, force feedback, HID, action maps and buffered event calls fail with a specific `HRESULT`. Mouse buttons and the wheel are real, from one source of truth: `GetDeviceState` reports `rgbButtons[0..4]` from the host's live `MK_*` mask and `lZ` from accumulated wheel notches at 120 per notch, consumed on read like `lX`/`lY`, carried by the presenter-side window mirror. That is the same lock-free seam as `set_key_state`/`set_cursor_pos`, so no input event takes the big guest lock. `GetKeyState`, `GetAsyncKeyState` and `GetKeyboardState` project the five mouse rows from that same mask at read time rather than reading `KeyboardState`, which the host never wrote for mouse VKs and could therefore only ever be a permanently wrong second source. The VK-to-MK mapping lives in exactly one place, `state::MOUSE_BUTTON_SLOTS`, holding the VK code, the `MK_*` bit and the `rgbButtons` index, because Win32 has two spellings of "is the left button down" and they must not drift. `DIDEVCAPS::dwAxes` reports 3 for the mouse, since the wheel is a real third relative axis. Buttons are level state, the wheel is relative, and button state is reported regardless of `SetCapture`, matching Windows: capture routes messages, not device state. `SDL_DIRECTINPUT_ENABLED=0` stays.

**RawInput** is a real API surface plus `WM_INPUT` delivery, replacing four fake stubs. Two views of one buffered input: a fake-`HRAWINPUT` map that is never consumed, and a FIFO that `GetRawInputBuffer` drains, so a drain cannot invalidate an `lParam` a guest still holds. Payloads are synthesized, because macOS exposes no raw HID stream, and `GetRawInputBuffer` is process-wide rather than per-thread. Both deviations are documented at the module.

## Run modes

`wie run <exe>` has two shapes, chosen by the flags and never by the host. Micro is the default and covers everything else; console is `--console`; `--persistent`, `--gui` and `--screenshot` are their own entries. Console restores raw mode on every exit path, feeds live host stdin, and re-enters the runtime per quantum until the guest calls `ExitProcess`; this is the mode that plays a game reading the keyboard.

- **micro**: one shot, bounded by a fixed budget of host API stops, which keeps a hung micro test from hanging the suite and is what CI relies on, since `run-micro-suite.sh` passes no `--max-api`. Hitting the budget now says so, naming the budget, that it is a CI wall, and the two ways to move it, instead of the old "did not reach ExitProcess", which read as a crash printed over a board the guest had just drawn. Micro stays the default on a terminal as well: a run that decided its mode from `isatty` made `WIE_RUNTIME_PROFILE=1 wie run long_loop.exe` take the interactive entry, which never exits and prints no report, so profiling a micro from a terminal stopped working. Explicit flag, explicit mode.

**Open trap, console only:** a pty whose input has closed leaves the guest polling forever, because the live-stdin path reports "no input" rather than EOF. A human's terminal never reaches EOF, so this only bites scripted pty runs. The fix is an EOF stop in the live-stdin read path, next to the existing Ctrl+C stop. Not done yet.

## History

Early work targeted FuSoYa's Lunar Magic on top of the Unicorn Engine. Once full startup sequences worked, Unicorn was replaced by iced-x86 and Cranelift, followed by the mmap memory backend, the GUI and D3D9 subsystems, the Hypervisor.framework VM backend, native macOS dialogs and printing, and `safe-metal` presentation.

This project uses code generated by artificial intelligence for implementation, tests and architecture drafts, reviewed and steered by the author.
