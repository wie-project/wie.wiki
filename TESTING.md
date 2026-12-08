# Testing

The how-to page: the command to run now, then what each lane expects. Why the
tiers exist, and why a missing fixture fails rather than skips, is in
[Testing model](testing-model).

## Pick a command

| You are | Run |
| --- | --- |
| iterating after an edit | `cargo nextest run --profile fast` |
| about to open a PR | `./scripts/check.sh`, the authoritative gate: fmt, clippy, the full suite, the micro-suite |
| touching memory lowering, [JIT](https://en.wikipedia.org/wiki/Just-in-time_compilation) chaining or CPU dispatch | `./scripts/check.sh`, then `./scripts/run-micro-suite.sh all --matrix` |
| measuring emulator performance | `cargo build -p wie-cli --release` first, never the dev profile |

`fast` is a convenience, not a second gate: the whole suite minus the two slow
groups ([below](#the-two-slow-groups)). A green fast lane still has to pass
`./scripts/check.sh`.

## Prerequisites: the guest fixtures

Both fixture trees are gitignored, so a fresh clone needs three commands:

```sh
make -C micro-exes            # micro guests  -> micro-exes/out/*.exe  (needs mingw-w64)
./scripts/fetch.sh notepad    # real guest    -> real_exes/notepad.exe (RNotepad)
./scripts/fetch.sh wine       # Wine CRT DLLs -> guest-dlls/wine/      (needs mingw-w64)
```

`./scripts/fetch.sh --list` prints every target: `7za`, `2048`, `notepad`,
`doomretro`, `freedoom`, `wine`. `./scripts/check.sh` fetches `wine` in its
`guest-dlls` step and exports `WIE_GUEST_DLLS=guest-dlls/wine`, so no guest
reaches the network mid-run.

A missing guest [PE](https://en.wikipedia.org/wiki/Portable_Executable) is a test
failure, not a skip, in both trees
(`crates/wie-runtime/tests/common/mod.rs`). A test that returns `()` is recorded
as a pass and nextest only prints stderr from failing tests, so a skip notice is
invisible in exactly the case it exists to report: 39 notepad-backed GUI tests
once passed in 0.02-0.08 s each having executed nothing
([Testing model](testing-model#real-guests-a-skip-that-reported-pass)).

`WIE_ALLOW_MISSING_GUESTS=1` restores the old skip for `micro-exes/out/` only,
for a developer without mingw-w64. It does not apply to `real_exes/`, and it must
never be set in CI, which runs the fixture steps itself: a red
`missing guest fixture` there means the toolchain or the fetch, not the emulator.

## The fast lane

```sh
cargo nextest run --profile fast                     # whole workspace minus the slow groups
cargo nextest run --profile fast -p wie-cpu          # one crate
cargo nextest run --profile fast -E 'test(/d3d9/)'   # one subset
```

`fast` lives in `.config/nextest.toml`: its `default-filter` excludes every test
binary named `micro_*`, `clock_stub` or `idle_park_wake`, both slow groups, and
`fail-fast = true` with `retries = 0` stops a red lane at the first failure
instead of grinding through 1700 tests. Do not add `--workspace`, which would
defeat a caller's `-p`. The filter takes exactly one predicate, so the exclusion
is spelled `not binary(/.../)`; set difference and `not group(...)` are rejected
as "predicate not allowed in `default-filter` expressions". There is no wrapper
script: set `WIE_JIT_CACHE=0` yourself for a cold JIT every run
([below](#persistent-jit-cache-and-tests)).

## The full gate

```sh
./scripts/check.sh
```

Ten steps, in order, stopping at the first failure:

| Step | What it does |
| --- | --- |
| `dep-direction` | internal crate edges match the documented layering (`check_deps()`) |
| `winapi-port` | `wie-runtime` reaches `wie-winapi` through the port accessors, with no state-struct literals (`check_winapi_port()`) |
| `fmt` | `cargo fmt --all --check` |
| `guest-dlls` | `./scripts/fetch.sh wine`, into `guest-dlls/wine` |
| `clippy` | `cargo clippy --workspace --all-targets`; advisory except the `deny`-level entries in `[workspace.lints.clippy]` and each crate root, `CONTRIBUTING.md` rule 4 |
| `micro-exes` | `make -C micro-exes` |
| `nextest` | the full `cargo nextest run --workspace`, slow groups included |
| `micro-suite` | `./scripts/run-micro-suite.sh`, the data-driven sweep |
| `entitlement` | the release binary still carries `com.apple.security.hypervisor` |
| `perf` | the `long_loop` wall-clock budget, see [Runbook](RUNBOOK#benchmarks-and-regression-gate) |

The two policy checks are functions in this script, their only home. `--only <step>` runs one and `--list` names them all, which is how bacon's per-keystroke
job and the separately named `ci.yml` steps run the very same functions.

The nextest call here is byte for byte the one in `.github/workflows/ci.yml`:
both use the `default` profile, so both get the same two overrides, `gui` test
group and three timeouts, with the policy in `.config/nextest.toml` rather than in
a flag one caller passes. The gates differ in one place on purpose: locally the
micro-suite is the full `all` sweep, in CI four cheap deterministic categories.
The `[profile.ci]` block in the same file is unused dead config; it has no
overrides, so wiring CI to it would lose the GUI serialization and both hard
timeouts.

## Run the slow groups on their own

```sh
cargo nextest run --profile default \
  -E 'package(wie-runtime) & binary(/^(micro_|clock_stub$|idle_park_wake$)/)'
```

That one filter selects both groups, because `micro_gui_window` starts with
`micro_`. For the GUI suite alone:

```sh
cargo nextest run --profile default \
  -E 'package(wie-runtime) & binary(micro_gui_window)'
```

`&` is intersection, `+` is UNION, `-` is difference, `,` is rejected outright,
established with `cargo nextest debug parse-filterset` and by counting `cargo nextest list` output. The two `overrides` blocks used to say
`package(wie-runtime) + binary(...)`, a union that matched all 180 tests in the
package instead of the 52 in the GUI binary, and because the first matching
override wins it also swallowed the `120s` block. Check cardinality first:

```sh
cargo nextest list --workspace -E '<expr>' | wc -l
```

nextest cannot name a group in config: an overrides block is selected by its
filter and `group(...)` only takes synthesized names no shell can address, so
`group(slow)` and `group(<the filter text>)` are both rejected. Refer to groups
by filter. The GUI group is the exception: `test-group = "gui"` gives it a name
for `cargo nextest show-config test-groups` and `-E 'group(gui)'`.

## Timeouts: what actually kills a test

nextest 0.9.143 has one setting with two jobs, only one of them a timeout
(`cargo nextest help repo-config`, "Timeout configuration"):

| Key | Meaning |
| --- | --- |
| `period` | label the test **SLOW** after this long; display only |
| `terminate-after` | periods after which the process is killed and the test fails; this is the timeout |
| `grace-period` | how long the process gets to exit after SIGTERM before it is force-killed; nextest defaults to 10 s, this repo sets 20 s |
| `on-timeout` | `"fail"` (default) or `"pass"`; never set it to `pass` here |

nextest's shipped default is 60 s with no termination: a hung test printed
`SLOW [> 60.000s]` every minute forever until something outside nextest killed
it. Current values in `.config/nextest.toml`:

| Scope | Setting | Label | Hard kill |
| --- | --- | --- | --- |
| whole profile | `slow-timeout` | 60 s | 600 s |
| `gui` group, 52 tests | override | 300 s | 600 s |
| `guest` group, 45 tests | override | 120 s | 240 s |

`terminate-after` is set on all three, so no test here can hang a run. The proof,
the same shape scaled down 12x with `period = "5s"` and `terminate-after = 3`:

```
Summary [  15.006s] 2 tests run: 0 passed, 1 failed, 1 timed out, 192 skipped
   TIMEOUT [  15.005s] (2/2) wie-cpu jit::tests::trip_tests::self_loop_reports_dynamic_retired_instructions
```

Headroom is not tight. The slowest legitimate test anywhere is 100.6 s,
`gui_blit` at 3x CPU oversubscription on a busy host; the slowest in the `guest`
group is 3.1 s. A ceiling only fires on a run that is already lost, turning a
silent hang into a red line naming the test. `global-timeout`, a whole-run
ceiling since 0.9.100, is deliberately unset: the full suite is about 50 s, so it
would add nothing and could cut a legitimately slow run short.

Profiles inherit what they do not define: `[profile.fast]` sets no
`slow-timeout` and picks up the one from `[profile.default]`, verified by
pointing a scratch config's default profile at 15 s and watching `--profile fast`
time out at exactly 15.007 s, so the 600 s ceiling protects the dev lane too. The
`[[profile.default.overrides]]` blocks are per-profile and not inherited, which
is harmless: `fast`'s `default-filter` excludes exactly the binaries they match.

## The GUI suite runs one test at a time

`crates/wie-runtime/tests/micro_gui_window` is 52 tests, all 52 executing. 39
drive RNotepad from `real_exes/notepad.exe`, which `./scripts/fetch.sh notepad`
produces and CI fetches; before that step those 39 skipped while reporting `PASS`.
All 52 are serialized by nextest, not by the test code:

```toml
[[profile.default.overrides]]
filter = 'package(wie-runtime) & binary(micro_gui_window)'
test-group = "gui"

[test-groups.gui]
max-threads = 1
```

`GUI_SUITE_LOCK` in `helpers.rs` cannot do this: nextest runs process-per-test,
so each of the 52 is its own process with its own copy of that mutex. Before the
group existed, `pgrep -f 'deps/micro_gui_window-'` showed 8 concurrent processes
on an 8-core host, each JIT-compiling a 1280x800 guest. The in-process lock stays
because it works under `cargo test`, which shares one process.

Serialization is also the biggest reliability win here. Back-to-back runs, same
host, same 32 burner processes, 4x CPU oversubscription on 8 cores:

| | worst GUI test | group wall | outcome |
| --- | --- | --- | --- |
| 8-way parallel (before) | 64.9 s, `gui_blit` | ~70 s | `gui_blit` **failed** |
| `max-threads = 1` (after) | 21.1 s | 122 s | passed |

The worst test got about 3x faster and stopped failing, for about 50 s of group
wall clock, a good trade on a 3-core CI runner where 8 concurrent JIT compiles is
2.7x oversubscription. Numbers move with ambient load: the same group at load
average above 100 had a 100.6 s worst test and 172 s wall, still 52/52 green.
Plan against the 600 s per-test ceiling, not these figures. Verify after any
config edit:

```sh
cargo nextest show-config test-groups          # group: gui (max threads = 1)
cargo nextest run -E 'binary(micro_gui_window)' &
for i in $(seq 1 8); do sleep 3; pgrep -cf 'deps/micro_gui_window-'; done
```

## What the gui_blit frame budget measures

`demo::gui_blit_comprehensive_regression` ends with

```rust
assert!(observed.publish_us + observed.present_us < 10_000, ...)
```

which looks like a latency SLO and is not one. `publish_us` is
`present_publish_ns_last()`, wall clock around the presenter's `publish()` body;
publish went zero-copy, an `Arc` move out of the surface, so this measures lock
wait and host scheduling, not copy volume. `present_us` is `take_frame()` wall
clock, a mutex acquisition plus an `Arc` clone, not a 4 MB copy, whatever an
older comment in `helpers.rs` claimed.

Over 8 runs on an 8-core M3, dev profile, 1280x800, including 3x and 4x CPU
oversubscription: `publish_us` 0-2 us, `present_us` 1-9 us, so the 10 ms ceiling
is about 1000x the observed envelope. It is a canary against a gross structural
stall, such as a full-surface copy reintroduced inside a lock. It does not detect
a single extra 4 MB copy, which costs about 400 us here, 25x under the ceiling.

Do not tighten the number: a ~100 us ceiling would catch one extra copy and fail
on a loaded runner. Do not move it off the push path either, since an assertion
CI does not run is the hole the missing-fixture rule exists to close. The
load-sensitive part was always the frame observation one line above it.

## The two slow groups

**`gui`**: `crates/wie-runtime/tests/micro_gui_window`, 52 tests, 13 without
RNotepad. Serialized by the `gui` group; each executed test JIT-compiles a real
guest window, `gui_blit` alone 11-17 s. The frame-hash assertions are real
regression guards for the present/paint/D3D9/GL paths. Do not `#[ignore]` them.

**`guest`**: the rest of the `wie-runtime` integration tests, 45 of them. They
spawn real guest PEs and run the JIT with no serialization requirement, slowest
3.1 s, far heavier than the unit tests.

## Why the dev profile is split

The workspace `Cargo.toml` used to define only `[profile.release]`, and `cargo nextest run` uses `dev`, so cargo's defaults applied across the graph: Cranelift,
iced-x86, naga, winit and all of our own emulation, JIT lowering and software
rasterization at `opt-level=0`. The suites spent their wall clock inside the
emulator machinery instead of the assertions under test.

```toml
[profile.dev]
# intentionally empty: keeps the workspace crates at the dev defaults
[profile.dev.package."*"]
opt-level = 2
```

`package."*"` matches non-workspace members only, because cargo's per-package
profile lookup skips ids the workspace considers a member. Third-party
dependencies build at `opt-level=2`; `wie-pe`, `wie-cpu`, `wie-winapi`,
`wie-runtime`, `wie-cli` and `safe-metal` keep `opt-level=0` with
`debug-assertions` and `overflow-checks` on. That asymmetry is the point: the
software page-permission checks in `wie-cpu` and the guest address arithmetic in
`wie-runtime` are where a debug assertion earns its keep. `2` rather than `3`
because LLVM's remaining wins are inlining-driven, `2` already inlines across
crates, and `3` roughly doubles dependency rebuild time. `[profile.release]` is
untouched: `CONTRIBUTING.md` pins the `long_loop` budget against that fat-LTO
build.

### Verify the profile

Cargo truncates rustc command lines in `-v` output, so intercept rustc and read
the flags each unit actually received:

```sh
cat > /tmp/rustc-spy <<'EOF'
#!/usr/bin/env bash
printf '%s\n' "$*" >> /tmp/rustc_argv.log   # $1 is the real rustc
exec "$@"
EOF
chmod +x /tmp/rustc-spy

RUSTC_WRAPPER=/tmp/rustc-spy CARGO_TARGET_DIR=/tmp/wie-spy \
  cargo build -p wie-pe --profile dev
grep -o 'opt-level=[0-9]' /tmp/rustc_argv.log | sort -u   # -> opt-level=2
grep -- '--crate-name wie_pe' /tmp/rustc_argv.log | grep -c 'opt-level'   # -> 0
```

`wie_pe` receiving no `opt-level` flag is the proof: rustc's own default is
`opt-level=0` with `debug-assertions=on` and `overflow-checks=on`.

## Persistent JIT cache and tests

`WIE_JIT_CACHE` controls the on-disk JIT ledger in
`crates/wie-cpu/src/jit/cache_persist/`, on by default at
`$WIE_CACHE_DIR`/`wie/jit` or the platform user-cache directory. It is off inside
test processes, and the check has to be runtime, not `cfg(test)`:

- `cfg!(test)` is true only for a crate's own `#[cfg(test)] mod tests`. An
  integration test under `crates/*/tests/` links `wie-cpu` as an ordinary
  external dependency, so it is false there.
- `cargo nextest` runs every test in its own process
  (`NEXTEST_EXECUTION_MODE=process-per-test`) and exports `NEXTEST=1`.

Without the second check those processes would concurrently read, rewrite and
rename the same `<pe-hash>.bin`: a last-writer-wins ledger plus torn-read
exposure, a flake source with nothing to do with the emulator being wrong. The
condition is `cfg!(test) || NEXTEST is set`, so the runner this project gates on
is covered with nothing to remember. An explicit `WIE_JIT_CACHE` always wins,
including in tests, so you can point a run at a scratch directory when debugging
the ledger.

Plain `cargo test` exports no distinguishing variable, only the same `CARGO_*`
set as `cargo run`, so an integration-test run under it still needs
`WIE_JIT_CACHE=0` by hand. `cargo test` is not part of the gate; both
`scripts/check.sh` and this page use nextest throughout.

## Nightly axes

The suite is not the only axis. When you touch the JIT, memory lowering or the
software rasterizer, vary the runtime knobs too; [Runbook](RUNBOOK) has the full
table.

```sh
WIE_CPU=iced cargo nextest run --workspace -E 'not test(/gui_window/)'
WIE_JIT_MEM=slow ./scripts/run-micro-suite.sh all --matrix
WIE_JIT_CHAIN=0 ./scripts/run-micro-suite.sh cpp_exes
WIE_STRING_BULK=0 ./scripts/run-micro-suite.sh console_tests
WIE_MPROTECT=0 ./scripts/run-micro-suite.sh all --matrix
```

The `not test(/gui_window/)` form is the escape hatch for when a knob breaks a
GUI test specifically and you want the rest of the suite to tell you whether
anything else moved.
