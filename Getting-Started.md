# Getting started

This page takes you from a clone to four Windows programs running on your Mac: a console app, a GUI app, a terminal game, and real Windows Notepad. WIE runs 64-bit Windows programs on Apple Silicon without Windows, Wine or a guest OS image; if you want to know why that works before installing anything, read [How WIE works](How-WIE-Works) first.

## Prerequisites

| Requirement | Why you need it |
| --- | --- |
| Apple Silicon Mac, M1 or later | The default engine is a Hypervisor.framework virtual machine, and that framework exists only on Apple silicon. |
| macOS with Xcode Command Line Tools | The build links through [`scripts/cc-sign.sh`](https://github.com/wie-project/wie/blob/main/scripts/cc-sign.sh), which calls `cc` and `codesign`. |
| Rust 1.97 or newer | The workspace sets `rust-version = "1.97"` and edition 2024. |
| Homebrew `mingw-w64` | Optional, to cross-compile the GUI and game test fixtures. |

```bash
xcode-select --install
rustc --version    # rustc 1.97.0 or newer
uname -m           # arm64
```

If `uname -m` prints `x86_64` you are on an Intel Mac. WIE does not run there: the VM backend needs Apple silicon, and the fallback CPU engines are the developer path, not a supported target.

## Install

### Prebuilt binary

Download the Apple Silicon tarball from [GitHub Releases](https://github.com/wie-project/wie/releases), extract `wie`, and run `./wie --version`.

### From source

```bash
git clone https://github.com/wie-project/wie
cd wie
cargo build -p wie-cli --release
./target/release/wie --version
```

The release profile uses fat LTO and one codegen unit, so that first build takes several minutes. For day-to-day work build the debug binary instead:

```bash
cargo build -p wie-cli
./target/debug/wie run micro-exes/out/crt_hello.exe
```

Every macOS build goes through `scripts/cc-sign.sh`, because Cargo has no post-build hook. The script signs `wie` with the `com.apple.security.hypervisor` entitlement and strips release binaries as it links them. Without that entitlement `hv_vm_create` returns `HV_DENIED 0xfae94007` and the VM cannot start, so do not strip or re-sign `target/release/wie` afterwards: you lose the entitlement and the build stops being runnable even though it compiles. The commands below use `./target/release/wie`; substitute `./target/debug/wie` if you built the debug profile.

## The Wine runtime DLLs

Windows programs import standard user-mode DLLs beyond the OS boundary: the Microsoft C, C++, Concurrency, OpenMP and ATL runtimes (`ucrtbase.dll`, `msvcrt.dll`, `vcruntime140.dll`, `msvcp140.dll` and legacy MSVC versions), COM/OLE, the shell and common controls/dialogs, 2D imaging and text, cryptography, XML/scripting, system utilities, and input/multimedia. WIE ships 96 unmodified [Wine](https://gitlab.winehq.org/wine/wine) 11.0 [PE](https://en.wikipedia.org/wiki/Portable_Executable) builds of those DLLs (see [Status](status#2-supported-dlls) for the full list) and runs them as guest code inside the VM, so only their OS-boundary imports become host handlers. The first run that needs a DLL downloads it, one progress line per file, into `~/Library/Caches/WIE/guest-dlls/<release>`. To get that out of the way first, or to run offline:

```bash
wie dlls fetch                    # every pinned DLL
wie dlls fetch msvcp140.dll       # one, plus its dependencies
wie dlls list                     # what is pinned, what is cached
```

Downloads go through the system `curl`. If you already have the DLLs, `WIE_GUEST_DLLS=<dir>` points the emulator at that directory instead of the cache. In a checkout, `./scripts/fetch.sh wine` fills `guest-dlls/wine`, and `.cargo/config.toml` points Cargo-spawned processes at it so the test suite never touches the network.

## Run your first four programs

The sample programs live in `micro-exes/`, and `micro-exes/out/crt_hello.exe` is committed. Most of the rest, including the GUI and game fixtures below, are build products:

```bash
brew install mingw-w64
make -C micro-exes gui_exes interactive_exes
```

`make -C micro-exes` builds the default set, and `make -C micro-exes cpp_exes dll_tests game_exes` adds the C++, DLL and game fixtures. The full set is about ninety programs, and the test sweep runs whatever is present in `micro-exes/out`.

```bash
./target/release/wie run micro-exes/out/crt_hello.exe               # prints: hello from crt
./target/release/wie run --gui micro-exes/out/gui_demo.exe          # opens a macOS window
./target/release/wie run --console micro-exes/out/snake.exe         # plays in your terminal
```

The console program prints `hello from crt` and nothing about it was written for an emulator: mingw [CRT](https://en.wikipedia.org/wiki/C_standard_library), `main`, `fwrite`, `fflush`, exit code 0. When the guest returns from `main`, the CRT calls `ExitProcess` and the run ends there.

The GUI program opens a window with an edit field, a combo box, a list box, buttons, static labels and a `File > Exit` menu in the macOS menu bar. Type in the field and press Apply, or press Dialog for a modal dialog; quit with `q`, the Exit menu, or the close button. `--gui` needs macOS, and on any other host the flag is rejected with an explanation rather than silently doing nothing.

The terminal game runs under `--console`, which puts your terminal in raw mode so every keystroke reaches the guest with no Enter, and restores it when the game exits. Quit the game rather than killing the emulator mid-run; a terminal left in raw mode is fixed with `reset`.

The fourth program is real Windows Notepad. The fetch clones and cross-builds `katahiromz/RNotepad` into `real_exes/notepad.exe`, which takes a minute and needs `git`, `cmake` and `mingw-w64` from Homebrew:

```bash
./scripts/fetch.sh notepad
./target/release/wie run --gui real_exes/notepad.exe
```

`./scripts/fetch.sh --list` shows the other applications it can fetch: 7-Zip, 2048, DOOM Retro. In Notepad, type, select, use Find and Replace, use Go To, insert the time and date, save the file, print it. This demo exercises the whole stack at once: window management, menus, dialogs, GDI text with real macOS fonts, the file system, and the macOS print panel.

## How your files are handled

Guest `C:\` is not your hard drive. It is `drive_c/` inside a bottle, a per-user directory created on demand at `~/Library/Application Support/WIE/bottle/`. A program that writes `C:\foo.txt` writes `drive_c/foo.txt` inside the bottle. Delete the bottle and the program's world is gone; nothing else on your Mac is touched. `--root <dir>` or `WIE_ROOT` points `C:\` somewhere else entirely, which is how you keep a scratch root per experiment.

### Separate worlds with named bottles

Named bottles keep applications apart without repeating `--root`. They live under `~/Library/Application Support/WIE/bottles/<name>/`:

```bash
wie bottle create games
wie bottle add games ~/Downloads/DOOM2.WAD
wie bottle list
wie bottle path games          # the host path, for scripting
./target/release/wie run --gui --bottle games doomretro.exe
```

`--bottle` and `--root` are mutually exclusive, and `--bottle` is the only root form that `--console` and `--persistent` accept.

The native Open and Save panels are the boundary between the bottle and the rest of your Mac. A file you pick is mounted at a unique `Z:\pickN\...` path and read and written in place, so opening `~/Documents/notes.txt` in Notepad edits the real file. Everything outside that boundary fails closed: an unmapped drive or a symlink escape does not resolve.

## Common first-run problems

| What you see | What is happening | Fix |
| --- | --- | --- |
| `HV_DENIED` or `0xfae94007`, or the VM cannot open | `wie` lost the `com.apple.security.hypervisor` entitlement | Rebuild through the normal link path, `cargo build -p wie-cli`, and do not strip or re-sign the binary afterwards. |
| `unsupported WinAPI call: <dll>!<name>` | The guest called an API nobody has implemented | Expected for many programs. See [Missing WinAPI handlers](missing-winapi-handlers). |
| `missing guest fixture: ...micro-exes/out/*.exe` | The fixture is a build product and you have not built it | `brew install mingw-w64 && make -C micro-exes` |
| `missing real guest fixture: ...real_exes/notepad.exe` | The real application is gitignored | `./scripts/fetch.sh notepad` |
| Guest menus and dialogs appear in a language you did not choose | WIE mirrors your macOS UI language into guest resource selection | Pin it: `WIE_UI_LANGID=en-US ./target/release/wie run --gui real_exes/notepad.exe` |
| Every file in a guest listing shows the same date | The bottle reports a fixed timestamp of `2024-01-01T00:00:00Z` for every file, by design, and the guest time zone is UTC | Not a bug. `WIE_FIXED_CLOCK=1` freezes the wall clock the same way. |
| A run stops with a `--root`, `--app-dir` or `--stdin` error | Those flags are micro-mode only | Use `--bottle` with `--console` or `--persistent`. |
| A guest exits early with no message | Host API stops are capped | Raise the cap with `--max-api 5000`. The default is 2,000 for micro runs and 5,000,000 for `--persistent`. |

When a program misbehaves and you want to see what it did:

```bash
RUST_LOG=info ./target/release/wie run --gui real_exes/notepad.exe
WIE_RUNTIME_PROFILE=1 ./target/release/wie run micro-exes/out/long_loop.exe
```

The full knob list and the symptom-to-fix table are in the [Runbook](RUNBOOK).

## Where to go next

[How WIE works](How-WIE-Works) explains what you just ran. The [Contributing guide](Contributing-Guide) and [Architecture](Architecture) cover the code, [Status](status) and [Next](next) cover support, and [Testing](TESTING), [Testing model](testing-model), [Runbook](RUNBOOK) and [Where time goes](where-time-goes) cover debugging and measurement.
