# Contributing guide

This page is for people who want to land code. It maps the repository, shows the loop that keeps a change cheap to verify, walks through one real task end to end, and lists the invariants that a pull request has to leave intact.

The rules themselves live in [CONTRIBUTING.md](https://github.com/wie-project/wie/blob/main/CONTRIBUTING.md) in the repository: lint policy, `unsafe` policy, doc-comment style, and the expectation that any AI-generated code was reviewed by you before it reaches a pull request. Read that file once. This page is the practical companion.

## The codebase at a glance

Six crates, one direction of dependency, plus the fixtures and scripts around them:

| Path | Role | Open first |
| --- | --- | --- |
| `crates/wie-pe` | PE64 parsing and resource parsing: sections, imports, dialogs, menus, strings, icons | `src/lib.rs`, then `pe-loading` |
| `crates/wie-cpu` | The `CpuEngine` trait and its three backends, plus guest memory: mmap arenas, TLB, software page permissions. The ARM64 translator lives in `src/a64/`, the Hypervisor machine in `src/vm/` | `src/lib.rs`, then `src/vm/cpu_engine.rs` |
| `crates/wie-winapi` | The Windows API surface: KERNEL32, USER32, GDI32, D3D9, UCRT, plus guest heap, bottle VFS, sync, SEH and MSVC exception dispatch | `src/dispatch_table/decl.rs` |
| `crates/safe-metal` | Safe wrapper over `objc2-metal`: device, buffers, textures, pipelines, render targets. macOS only, and the only crate that names a Metal binding | `src/lib.rs` |
| `crates/wie-runtime` | `RuntimeSession`: PE load, fake-API hooks, guest stubs, the run loop, threading | `src/session/mod.rs` |
| `crates/wie-cli` | The `wie` binary: `inspect`, `run`, `trace`, `bottle`, `dlls`; the winit host, native dialogs, the layer presenter | `src/cli.rs` |

Around the crates:

| Path | What it is |
| --- | --- |
| `micro-exes/` | The Windows test programs and their `Makefile`. `micro-exes/out/*.exe` are build products, partly committed for reproducibility. Needs `mingw-w64`. |
| `real_exes/` | Gitignored third-party applications fetched by `scripts/fetch.sh` (Notepad, 7-Zip, DOOM Retro, 2048). |
| `guest-dlls/` | Gitignored Wine PE runtime DLLs, filled by `scripts/fetch.sh wine`. Cargo-spawned processes load from here so tests stay offline. |
| `scripts/` | `check.sh` (the gate), `run-micro-suite.sh` (the fixtures), `fetch.sh` (real apps and DLLs), `cc-sign.sh` (the linker that signs), `vm.sh`, `notepad-scenario.sh`, `real-guest-perf.sh`. |
| `tools/` | The `hv-probe` harness: a bare-metal guest, a probe, and the entitlement plist `cc-sign.sh` signs with. |
| `RUNBOOK.md` | The debugging playbook and every environment knob. Checked by a test, so the repository copy is the source of truth. |

Two reading paths work. If you want the design, follow the order in [Architecture](Architecture): PE loading, CPU and memory, VM backend, WinAPI handling, then the cross-cutting pages. If you want to fix something today, read [How WIE works](How-WIE-Works) once and then go straight to the module named in the error you are chasing.

## The inner loop

Build the debug binary. Always the debug binary:

```bash
cargo build -p wie-cli            # target/debug/wie
./target/debug/wie run micro-exes/out/crt_hello.exe
```

The release profile is fat LTO with one codegen unit. It exists to measure performance and to be shipped, not to be rebuilt every edit. The debug profile costs you emulation speed and saves you minutes per change, and because third-party dependencies are compiled at `opt-level = 2` while the workspace crates stay at `opt-level = 0`, the debug build is instrumented exactly where a debug assertion earns its keep: guest address arithmetic and the software page-permission checks.

Pick the narrowest command that can fail:

```bash
cargo check -p <crate> --all-targets                        # compile only, the refactor loop
cargo nextest run -p <crate> -E 'test(<module>)'            # the module you touched
cargo nextest run -p <crate> --release -E 'test(<module>)'  # only when codegen shape changed
```

Measured on a warm target directory, which is why the defaults are what they are:

| Command | Wall time | Note |
| --- | --- | --- |
| `cargo check -p wie-cpu --all-targets` | ~1.4 s | Compile feedback without linking a test binary |
| `nextest -p wie-cpu` (544 tests) | ~4.3 s | Filtering saves nothing, the suite is already cheap |
| `nextest -p wie-cpu --release` | +30-60 s | Rebuilds everything. Only for codegen-sensitive changes |
| `nextest -p wie-runtime` (whole package) | ~120 s | Builds 52 GUI and 45 micro test binaries, each linked against the runtime |
| `nextest -p wie-runtime --lib -E 'test(module)'` | ~20-30 s build, 0.03 s test | One lib binary instead of 97 |

The last two rows carry the lesson: the cost is linking test binaries, not running tests, so the target selector matters more than the filter. Read the test count before trusting a green filtered run, because a filter that matches nothing exits 4 today and would silently pass under a `--no-tests=pass` config.

For the Windows fixtures, run the parallel sweep rather than one exe at a time:

```bash
./scripts/run-micro-suite.sh all --debug -j 8
```

Each fixture runs concurrently in its own temporary bottle, which is both faster and better isolation than a serial run. Serial runs are for debugging one guest:

```bash
./scripts/run-micro-suite.sh exe gui_demo --debug
./scripts/run-micro-suite.sh exe mt_contention 4 512 ff --debug
```

Two things to know before you pipe it anywhere. `--matrix` repeats the category under alternate engines (`WIE_JIT_MEM=slow`, `WIE_JIT_MEM=pin`, `WIE_CPU=iced`) and is what you want when you touched memory lowering, chaining or CPU dispatch. And if you background it or pipe it, send `</dev/null`, because a console fixture reads inherited stdin and the suite will sit there looking hung.

What a commit has to prove, proportional to the diff:

| Change | Before committing |
| --- | --- |
| A comment, a doc, a locale string | Nothing. `cargo check` if a type is involved |
| One function in one module | `cargo check -p <crate> --all-targets` plus the test that names that behaviour |
| A lowering, encoder or emitter arm | The above, plus a dual-engine parity case, plus `--release` if codegen shape moved |
| A shared interface, or anything about to be pushed | `./scripts/check.sh` once |

## How to implement a missing WinAPI handler

This is the most common contribution, and it has a settled shape. The full gap inventory is in [Missing WinAPI handlers](missing-winapi-handlers); the mechanism is in [WinAPI handling](winapi-handling). The sequence:

### 1. Confirm a guest actually reaches it

Do not implement from the list alone. Get evidence:

```bash
./target/debug/wie inspect --winapi-map real_exes/someapp.exe
./target/debug/wie inspect --find heapalloc real_exes/someapp.exe
```

The first prints the WinAPI coverage map for the whole import set. The second filters the import address table rows by substring, which is how you answer "does this program import the call at all".

An unmet import shows up here. Alternatively just run the program: reaching a missing API stops the guest with `unsupported WinAPI call: <dll>!<name>`, which names exactly what to add. A name on the list that no guest reaches is not worth your afternoon.

If a single handler is missing but the program otherwise works, ask whether [Status](status) and [Next](next) already track it as blocking a target application. That ordering is the project's, and an alphabetical sweep of the gap list is not the same work.

### 2. Decide which kind of API it is

Four shapes, and picking the wrong one is the usual wasted hour.

| Shape | When | Where it goes |
| --- | --- | --- |
| Dense | A core API that belongs in the hot dispatch table, one `u16` id each | One row in `crates/wie-winapi/src/dispatch_table/decl.rs` plus one handler function |
| Soft | One of the eight DLLs where every export maps onto the same handler signature: `shlwapi`, `winmm`, `ws2_32`, `setupapi`, `winhttp`, `imm32`, `msimg32`, `dinput` | One row in `soft_exports!` in `crates/wie-winapi/src/soft_dispatch.rs`, which is both the dispatch table and the export census |
| Dynamic | Reachable only through `GetProcAddress` | `crates/wie-winapi/src/dynamic_apis.rs` |
| Not ours | A Wine PE DLL already implements it in the guest | Nothing. Only the OS-boundary imports get host handlers |

For the dense path, the row is one line, append-only, and the discriminant is fixed forever:

```rust
98 Kernel32Readfile "kernel32.dll" "readfile" => kernel32::handle_read_file(ctx);
```

The macro expands that single line into the enum variant, the dispatch arm and the name rows. A `const` block asserts the counts, so drift fails the build instead of the guest. Adding an API is the row plus the function; there is no registration step, because the fake-VA encoding derives from the id.

### 3. Write the handler against host state

Three conventions hold, and the type system enforces what it can:

- Take `ctx: &mut HandlerContext<'_>`. It carries the CPU engine, the `WinApiEnvironment` (image base, command line) and `&mut WinApiState`. Do not reach for globals; there are none to reach for.
- Return `WinApiHandlerResult { return_address, return_value }`. Never write registers. The runtime writes RAX and pops the guest's return address, so a handler that pushes onto the guest stack corrupts the return path.
- Read guest structures through the typed zero-copy views whose layouts are asserted against the mingw constants. A wrong offset is a guest crash at best: `WIN32_FIND_DATA` once sent 7-Zip into infinite recursion.

Strings are their own trap. The A path reads UTF-8 first and falls back to a strict CP1252 decode, and writes CP1252 with `?` for unmappable characters, because that is what Windows does. Anything that must round-trip belongs on the W path. The demo dialog's echo exists to exercise that contract.

### 4. Test at the narrowest scope that can fail

```bash
cargo nextest run -p wie-winapi -E 'test(<module>)'
```

If the call only appears end to end, add or reuse a micro-exe. A new `.exe` in `micro-exes/out` is picked up by the sweep automatically, because the `all` category is data-driven.

### 5. Record it

Remove the entry from [Missing WinAPI handlers](missing-winapi-handlers) and add a line to that DLL's landed note. A name deleted without a note is how the page loses its history.

## The pre-PR gate

```bash
./scripts/check.sh
```

That is the whole gate, and it is meant to be slow. Steps run in this order, stopping at the first failure:

| Step | What it proves |
| --- | --- |
| `dep-direction` | The internal crate edges match `EXPECTED_EDGES` |
| `winapi-port` | `wie-runtime` reaches `wie-winapi` only through `wie_winapi::port` |
| `fmt` | Formatting |
| `guest-dlls` | The Wine DLLs the tests need are present |
| `clippy` | No denied lint fired |
| `micro-exes` | The fixtures are built |
| `nextest` | The test suite |
| `micro-suite` | The end-to-end Windows programs |
| `entitlement` | The release binary carries `com.apple.security.hypervisor` |
| `perf` | `long_loop` stays under its budget (0.55 s; the pin is about 0.11 s on the VM) |

Use `--list` to see the step names and `--only <step>` to run one:

```bash
./scripts/check.sh --list
./scripts/check.sh --only dep-direction
./scripts/check.sh --only fmt --only clippy
```

The policy steps cost about a second and need no build, which is why they run first: `--only dep-direction` is the cheap answer to "did I just break the architecture".

If the performance step fails, do not assume a regression before you re-measure on a quiet host. Interference only ever adds time, so compare best-of-N rather than a single run, and read [Where time goes](where-time-goes) before optimising anything.

## Invariants a pull request has to keep

These are machine-checked, and each one is a one-line edit to accept a deliberate change. That is the point: the edit is the review.

**Crate edges.** `EXPECTED_EDGES` in `scripts/check.sh` lists every internal dependency. A new one fails the gate. Two rules sit behind it: the layering runs `wie-pe`, `wie-cpu`, `wie-winapi`, `wie-runtime`, `wie-cli`, and `wie-cli` has no `wie-winapi` edge at all. Host code reaches guest services through `wie_runtime::host`, the session's published surface, never through the emulator's crate (ADR-0006, decision 3), because going around `RuntimeSession` bypasses its lock and its in-guest-callback invariants.

**The port boundary.** `wie-runtime` may not name a gated `wie-winapi` module (`user32`, `gdi32`, `present`, `winmm`, `kernel32`, `dll_loader`, `pthread`, `seh`, `sync_obj`), poke a `WinApiState` field the port has an accessor for, or build one of the state structs by literal. A real exception is one line in `ALLOWED_DEEP`, which is empty today and should stay that way. Background in [ADRs](ADRs).

**The runbook knob table.** `crates/wie-runtime/tests/runbook_knobs.rs` asserts that the table in `RUNBOOK.md` and the set of knobs the code actually reads are the same set, in both directions. A row for a knob nothing reads fails, and so does a knob with no row, because a dead row is indistinguishable from a broken switch to whoever is bisecting a regression. Adding a knob is therefore two steps: read it through one of the getters in `crates/wie-runtime/src/knobs.rs`, and add the row. The wiki page [Runbook](RUNBOOK) mirrors the repository copy, so edit the repository file first.

**The entitlement.** Release binaries are signed by `scripts/cc-sign.sh` as they link. Nothing may strip or re-sign afterwards: the gate builds `target/release/wie`, reads the signature back and fails if `com.apple.security.hypervisor` is gone. This check exists because a binary without it builds, passes every test, and then cannot run the default backend on a user's Mac.

**`unsafe`.** `unsafe_code = "deny"` at the workspace level, so the permission is restated where the code is: a per-file fence in the `wie-cpu` files that need it, or an item-level `#[expect(unsafe_code)]`. Every `unsafe` block carries a `// SAFETY:` comment naming the invariants the caller must uphold. That one is checked by review, not by a lint.

**Clippy.** `todo`, `unimplemented`, `dbg_macro` and `print_stdout` are denied workspace-wide, and `deny` rather than `warn` means the compiler enforces them however clippy is invoked. The panic family (`unwrap_used`, `expect_used`, `panic`) is denied per crate, in `wie-pe`, `wie-winapi`, `wie-runtime` and `wie-cli`; `wie-cpu` is the exception while `src/jit/**` is rewritten, and `safe-metal` carries none yet. Everything else clippy knows is advisory: prefer fixing the code over silencing the lint, keep `#[allow]` for tests, and use `#[expect(..., reason = "...")]` in production so the exception fails the build once it stops firing.

**Docs.** Every file gets a `//!` module doc of one to three sentences saying what the module is and why it exists separately, with no "extracted from" boilerplate. Every `pub` item gets a `///` doc. Pick one verb style per file and stay in it. Backtick identifiers in prose, and call guest virtual addresses "guest VA", which is the canonical term here.

**File size.** Aim for 1000 lines per file. There is no hard cap and no machine check; a file that outgrows its seam becomes a module directory.

## Where to go next

| Topic | Page |
| --- | --- |
| Run and extend the test suites, fixture prerequisites | [Testing](TESTING) |
| Why the suites are shaped the way they are | [Testing model](testing-model) |
| Debug a regression, every environment knob | [Runbook](RUNBOOK) |
| The design decisions and what was rejected | [ADRs](ADRs) |
| What is missing and what blocks a target app | [Missing WinAPI handlers](missing-winapi-handlers), [Next](next) |
| Performance work and how it is measured | [Where time goes](where-time-goes), [Perf backlog](perf-backlog) |
