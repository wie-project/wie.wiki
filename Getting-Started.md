# Getting started

This page takes you from a clone to four Windows programs running on your Mac: a console app, a GUI app, a terminal game, and real Windows Notepad. Nothing here assumes you have used an emulator before.

WIE runs 64-bit Windows programs on Apple Silicon without Windows, Wine or a guest OS image. If you want to know why that works before you install anything, read [How WIE works](How-WIE-Works) first. It is the longer read and it makes the rest of this page obvious.

## Prerequisites

| Requirement | Why you need it |
| --- | --- |
| Apple Silicon Mac (M1 or later) | The default engine is a Hypervisor.framework virtual machine. That framework exists only on Apple silicon. |
| macOS with Xcode Command Line Tools | The build links through [`scripts/cc-sign.sh`](https://github.com/wie-project/wie/blob/main/scripts/cc-sign.sh), which calls `cc` and `codesign`. |
| Rust 1.97 or newer | The workspace sets `rust-version = "1.97"` and edition 2024. |
| Homebrew, for the prebuilt install | Optional. The source build needs only Rust and the Command Line Tools. |
| Homebrew `mingw-w64`, for test fixtures | Optional. The GUI and game sample programs are cross-compiled with mingw. |

Install the Command Line Tools and check your toolchain:

```bash
xcode-select --install
rustc --version    # rustc 1.97.0 or newer
uname -m           # arm64
```

If `uname -m` prints `x86_64`, you are on an Intel Mac. WIE does not run there: the VM backend needs Apple silicon, and the fallback CPU engines are the developer path, not a supported target.

## Two ways to install

### Install the prebuilt binary with Homebrew

```bash
brew tap wie-project/wie
brew install wie-project/wie/wie
wie --version
```

### Build from source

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

Two things about the release binary are worth knowing now:

- Every macOS build goes through `scripts/cc-sign.sh` because Cargo has no post-build hook. That script signs `wie` with the `com.apple.security.hypervisor` entitlement. Without it, `hv_vm_create` returns `HV_DENIED (0xfae94007)` and the default VM backend cannot start.
- The same script strips release binaries as it links them. Do not strip or re-sign `target/release/wie` afterwards, or you lose the entitlement and the build stops being runnable even though it compiles.

The commands below use `./target/release/wie`. Substitute `./target/debug/wie` if you built the debug profile.

## The Wine runtime DLLs

Windows programs compiled with mingw import the Microsoft C and C++ runtimes (`msvcrt.dll`, `ucrtbase.dll`, `vcruntime140.dll`, `msvcp140.dll` and friends). WIE runs Wine's PE builds of those DLLs inside the guest, so their code is ordinary x86-64 that the VM executes.

You do not have to fetch them by hand. The first run that needs a DLL downloads it, printing one progress line per file, and caches it:

```text
~/Library/Caches/WIE/guest-dlls/<release>
```

If you would rather get that out of the way first, or you are about to run offline:

```bash
wie dlls fetch                    # every pinned DLL
wie dlls fetch msvcp140.dll       # one, plus its dependencies
wie dlls list                     # what is pinned, what is cached
```

Downloads go through the system `curl`. If you already have a copy of these DLLs, `WIE_GUEST_DLLS=<dir>` points the emulator at that directory instead of the cache. The `guest-dlls/wine` directory in a checkout is the test path: `./scripts/fetch.sh wine` fills it, and `.cargo/config.toml` points Cargo-spawned processes at it so the test suite never touches the network.

## Run your first four programs

The sample Windows programs live in `micro-exes/`. `micro-exes/out/crt_hello.exe` is committed to the repository. Most of the rest, including the two GUI and game fixtures used below, are build products, so build them once:

```bash
brew install mingw-w64
make -C micro-exes gui_exes interactive_exes
```

`make -C micro-exes` builds the default set, and `make -C micro-exes cpp_exes dll_tests game_exes` adds the C++, DLL and game fixtures. The full set is about ninety programs; the test sweep runs whatever is present in `micro-exes/out`.

### 1. A Windows console program

```bash
./target/release/wie run micro-exes/out/crt_hello.exe
```

Expected output:

```text
hello from crt
```

This is a normal Win64 program: mingw CRT, `main`, `fwrite`, `fflush`, exit code 0. Nothing about it was written for an emulator. When the guest returns from `main`, the CRT calls `ExitProcess`, and the run ends there.

### 2. A Windows GUI program

```bash
./target/release/wie run --gui micro-exes/out/gui_demo.exe
```

A macOS window opens with an edit field, a combo box, a list box, buttons, static labels and a `File > Exit` menu that appears in the macOS menu bar. Type in the field and press Apply, or press Dialog to open a modal dialog. Quit with `q`, the Exit menu, or the close button.

`--gui` needs macOS. On any other host the flag is rejected with an explanation rather than silently doing nothing.

### 3. A terminal game

```bash
./target/release/wie run --console micro-exes/out/snake.exe
```

`--console` puts your terminal in raw mode, so every keystroke reaches the guest immediately with no Enter. The terminal is restored when the game exits. Quit the game rather than killing the emulator mid-run; a terminal left in raw mode is fixed with `reset`.

### 4. Real Windows Notepad

```bash
./scripts/fetch.sh notepad
./target/release/wie run --gui real_exes/notepad.exe
```

The fetch clones and cross-builds `katahiromz/RNotepad` into `real_exes/notepad.exe`, which takes a minute and needs `git`, `cmake` and `mingw-w64` from Homebrew. `./scripts/fetch.sh --list` shows the other real applications the script can fetch (7-Zip, 2048, DOOM Retro).

Type, select, use Find and Replace, use Go To, insert the time and date, save the file, print it. This is the demo that shows the whole stack at once: Win32 window management, menus, dialogs, GDI text with real macOS fonts, the file system, and the macOS print panel.

## How your files are handled

Guest `C:\` is not your hard drive. It maps into a bottle, a per-user directory created on demand:

```text
~/Library/Application Support/WIE/bottle/
└── drive_c/          <- this is C:\
```

Two consequences follow, and they matter more than they look:

- A program that writes to `C:\foo.txt` writes to `drive_c/foo.txt` inside the bottle. Delete the bottle and the program's world is gone; nothing else on your Mac is touched.
- `--root <dir>` (or `WIE_ROOT`) points `C:\` somewhere else entirely. Use it to keep a scratch root per experiment.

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

### The native file panels

The native Open and Save panels are the boundary between the bottle and the rest of your Mac. A file you pick there is mounted at a unique `Z:\pickN\...` path and read and written in place, so opening `~/Documents/notes.txt` in Notepad edits the real file. Everything outside that boundary fails closed: an unmapped drive or a symlink escape does not resolve.

## Common first-run problems

| What you see | What is happening | Fix |
| --- | --- | --- |
| `HV_DENIED` / `0xfae94007`, or the VM cannot open | `wie` lost the `com.apple.security.hypervisor` entitlement | Rebuild through the normal link path (`cargo build -p wie-cli`). Do not strip or re-sign the binary afterwards. |
| `unsupported WinAPI call: <dll>!<name>` | The guest called an API nobody has implemented | Expected for many programs. See [Missing WinAPI handlers](missing-winapi-handlers). |
| A test fails with `missing guest fixture: ...micro-exes/out/*.exe` | The fixture is a build product and you have not built it | `brew install mingw-w64 && make -C micro-exes` |
| A test fails with `missing real guest fixture: ...real_exes/notepad.exe` | The real application is gitignored | `./scripts/fetch.sh notepad` |
| Guest menus and dialogs appear in a language you did not choose | WIE mirrors your macOS UI language into guest resource selection | Pin it: `WIE_UI_LANGID=en-US ./target/release/wie run --gui real_exes/notepad.exe` |
| Every file in a guest listing shows the same date | The bottle reports a fixed timestamp (`2024-01-01T00:00:00Z`) for every file, by design, and the guest time zone is UTC | Not a bug. `WIE_FIXED_CLOCK=1` freezes the wall clock the same way. |
| A run stops with a `--root`/`--app-dir`/`--stdin` error | Those flags are micro-mode only | Use `--bottle` with `--console` or `--persistent`. |
| A guest exits early with no message | Host API stops are capped | Raise the cap: `--max-api 5000`. The default is 2,000 for micro runs and 5,000,000 for `--persistent`. |

When a program misbehaves and you want to see what it did:

```bash
RUST_LOG=info ./target/release/wie run --gui real_exes/notepad.exe
WIE_RUNTIME_PROFILE=1 ./target/release/wie run micro-exes/out/long_loop.exe
```

The full knob list and the symptom-to-fix table are in the [Runbook](RUNBOOK).

## Where to go next

| If you want to | Open |
| --- | --- |
| Understand what you just ran | [How WIE works](How-WIE-Works) |
| Work on the code | [Contributing guide](Contributing-Guide), then [Architecture](Architecture) |
| Know what is supported before you try a program | [Status](status), then [Next](next) |
| Debug a specific failure | [Runbook](RUNBOOK), [Where time goes](where-time-goes) |
| Run and extend the test suites | [Testing](TESTING), [Testing model](testing-model) |
