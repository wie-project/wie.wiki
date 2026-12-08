# Testing

This page is the how-to. It gives you the command to run right now, then what
each lane expects to be true before you run it. The reasoning behind the tiers,
and why an absent guest fixture fails a test instead of skipping it, is in
[Testing model](testing-model).

## Pick a command

| You are | Run |
| --- | --- |
| iterating after an edit | `cargo nextest run --profile fast` |
| about to open a PR | `./scripts/check.sh` (authoritative: fmt, clippy, the full suite, the micro-suite) |
| touching memory lowering, JIT chaining or CPU dispatch | `./scripts/check.sh`, then `./scripts/run-micro-suite.sh all --matrix` |
| measuring emulator performance | `cargo build -p wie-cli --release` first, never the dev profile |

The `fast` profile is a convenience, not a second gate. It runs the whole
workspace suite minus two slow groups (see
[The two slow groups](#the-two-slow-groups)). If it is green,
`./scripts/check.sh` is still what you have to pass.

## Prerequisites: the guest fixtures

Both fixture trees are gitignored, so a fresh clone needs three commands before
`cargo nextest run` means anything:

```sh
make -C micro-exes            # micro guests  -> micro-exes/out/*.exe  (needs mingw-w64)
./scripts/fetch.sh notepad    # real guest    -> real_exes/notepad.exe (RNotepad)
./scripts/fetch.sh wine       # Wine CRT DLLs -> guest-dlls/wine/      (needs mingw-w64)
```

`./scripts/fetch.sh --list` prints every target: `7za`, `2048`, `notepad`,
`doomretro`, `freedoom`, `wine`. The `wine` target is what `./scripts/check.sh`
fetches in its `guest-dlls` step, and the gate exports `WIE_GUEST_DLLS` at
`guest-dlls/wine` so that no guest reaches the network mid-run. Running nextest
by hand without it still works, but every guest then falls back to the published
download cache.

A missing guest PE is a test failure, not a skip
(`crates/wie-runtime/tests/common/mod.rs`), in both trees. That is deliberate: a
test that quietly returns `()` is recorded as a pass, and nextest only prints a
failing test's captured stderr, so a skip notice is invisible in exactly the
case it exists to report. 39 notepad-backed GUI tests once passed in
0.02-0.08 s each having executed nothing; [Testing model](testing-model#real-guests-a-skip-that-reported-pass)
has that measurement.

The one documented escape hatch is `WIE_ALLOW_MISSING_GUESTS=1`. It restores the
old skip for `micro-exes/out/` only, for a developer without the mingw-w64
toolchain. It deliberately does not apply to `real_exes/`, and it must never be
set in CI. CI runs the fixture steps itself (`ci.yml`: "Build guest fixtures",
then "Fetch real guest fixtures"), so a red `missing guest fixture` message in CI
means the toolchain or the fetch step, not the emulator.

## The fast lane

```sh
cargo nextest run --profile fast                     # whole workspace minus the slow groups
cargo nextest run --profile fast -p wie-cpu          # one crate
cargo nextest run --profile fast -E 'test(/d3d9/)'   # one subset
```

`fast` is defined in `.config/nextest.toml`. Its `default-filter` excludes every
test binary named `micro_*`, `clock_stub` or `idle_park_wake`, which is both slow
groups. It sets `fail-fast = true` and `retries = 0`, so a red lane stops at the
first real failure instead of grinding through 1700 tests. Do not add
`--workspace`: nextest already defaults to every workspace member, and the flag
would defeat a `-p` that a caller supplied.

`default-filter` accepts exactly one predicate. Set difference and
`not group(...)` are rejected with "predicate not allowed in `default-filter`
expressions", so the exclusion is spelled `not binary(/.../)` rather than the
more readable `all() - (...)`. The two forms select the same tests.

There is no wrapper script for this lane; it is the nextest call above. Set
`WIE_JIT_CACHE=0` yourself (see
[Persistent JIT cache and tests](#persistent-jit-cache-and-tests)) when the code
under test compiles guest code and you want a cold JIT on every run.

## The full gate

```sh
./scripts/check.sh
```

It runs ten steps, in this order:

| Step | What it does |
| --- | --- |
| `dep-direction` | internal crate edges match the documented layering (`check_deps()` in the script) |
| `winapi-port` | `wie-runtime` reaches `wie-winapi` through the port accessors, with no state-struct literals (`check_winapi_port()`) |
| `fmt` | `cargo fmt --all --check` |
| `guest-dlls` | `./scripts/fetch.sh wine`, into `guest-dlls/wine` |
| `clippy` | `cargo clippy --workspace --all-targets`; advisory except the `deny`-level entries in `[workspace.lints.clippy]` and each crate root (`CONTRIBUTING.md` rule 4) |
| `micro-exes` | `make -C micro-exes` |
| `nextest` | the full `cargo nextest run --workspace`, slow groups included |
| `micro-suite` | `./scripts/run-micro-suite.sh`, the data-driven sweep |
| `entitlement` | the release binary still carries `com.apple.security.hypervisor` |
| `perf` | the `long_loop` wall-clock budget, see [Runbook](RUNBOOK#benchmarks-and-regression-gate) |

The two policy checks are functions in this script, which is their only home.
Nothing short-circuits any step, so the first failure ends the run.

Run a single step with `./scripts/check.sh --only <step>`, and list the names
with `--list`. That is how bacon's per-keystroke job and the separately named
`ci.yml` steps reuse these checks: a `--only` call runs the very same function
the full gate runs.

The fixture build sits before nextest on purpose. The integration tests under
`crates/wie-runtime/tests/micro_gui_window/` exec the guest PEs that
`micro-exes/out` produces, and a missing fixture is a test failure rather than a
skip.

The nextest invocation here is byte for byte the one in `.github/workflows/ci.yml`.
Both use the `default` profile, so both get the same two overrides, the same
`gui` test group and the same three timeouts. That is the point: the timeout and
serialization policy lives in `.config/nextest.toml`, not in a flag one of the
two callers passes. The two gates differ in exactly one place, on purpose: the
final micro-suite step. Locally it is the full data-driven `all` sweep, in CI it
is four cheap deterministic categories, and [Testing model](testing-model) says
why.

The `[profile.ci]` block in `.config/nextest.toml` is unused dead config. Do not
wire CI to it: it has no overrides and would silently lose the GUI
serialization and both hard timeouts.

## Run the slow groups on their own

```sh
cargo nextest run --profile default \
  -E 'package(wie-runtime) & binary(/^(micro_|clock_stub$|idle_park_wake$)/)'
```

That single filter selects both slow groups, because `micro_gui_window` starts
with `micro_`. To take only the GUI suite:

```sh
cargo nextest run --profile default \
  -E 'package(wie-runtime) & binary(micro_gui_window)'
```

Filter syntax matters here. `&` is intersection, `+` is UNION, `-` is
difference, and `,` is rejected outright. That was established with
`cargo nextest debug parse-filterset` and by counting `cargo nextest list`
output. The two `overrides` blocks in `.config/nextest.toml` used to be written
`package(wie-runtime) + binary(...)`, which is a union: it matched all 180 tests
in the package instead of the 52 in the GUI binary, and because the first
matching override wins it also swallowed the `120s` block. Check a filter's
cardinality before trusting it:

```sh
cargo nextest list --workspace -E '<expr>' | wc -l
```

nextest has no way to name a group in config. An `[[profile.default.overrides]]`
block is selected by its filter, and the implicit `group(...)` operator only
accepts synthesized names that are not addressable from a shell, so both
`group(slow)` and `group(<the filter text>)` are rejected by the parser. The two
`overrides` blocks are the source of truth for their filter expressions and
timeout values; refer to the groups by their filter, not by name. The GUI group
is the one exception, because `test-group = "gui"` gives it a real name you can
use with `cargo nextest show-config test-groups` and
`cargo nextest run -E 'group(gui)'`.

## Timeouts: what actually kills a test

nextest 0.9.143 has one setting with two jobs, and only one of them is a timeout
(`cargo nextest help repo-config`, "Timeout configuration"):

| Key | Meaning |
| --- | --- |
| `period` | label the test **SLOW** in the output after this long; display only |
| `terminate-after` | number of periods after which the test process is killed and the test fails; this is the timeout |
| `grace-period` | how long the process gets to exit after SIGTERM before it is force-killed (nextest default 10 s, this repo sets 20 s) |
| `on-timeout` | `"fail"` (default) or `"pass"`; never set it to `pass` here |

nextest's shipped default is 60 s with no termination on timeout. Before this was
configured, a hung test printed `SLOW [> 60.000s]` every minute forever and the
run only ended when something outside nextest killed it. Current values in
`.config/nextest.toml`:

| Scope | Setting | Label | Hard kill |
| --- | --- | --- | --- |
| whole profile | `slow-timeout` | 60 s | 600 s |
| `gui` group (52 tests) | override | 300 s | 600 s |
| `guest` group (45 tests) | override | 120 s | 240 s |

`terminate-after` is set on all three, so no test in this repository can hang a
run. Here is the proof, on the same shape scaled down 12x (`period = "5s"`,
`terminate-after = 3`) against a test that never returns:

```
Summary [  15.006s] 2 tests run: 0 passed, 1 failed, 1 timed out, 192 skipped
   TIMEOUT [  15.005s] (2/2) wie-cpu jit::tests::trip_tests::self_loop_reports_dynamic_retired_instructions
```

The headroom is not tight anywhere. The slowest legitimate test measured
anywhere in the repository is 100.6 s (`gui_blit` at 3x CPU oversubscription on
an already busy host), the slowest in the guest group is 3.1 s, and every other
test in the workspace finishes well under 60 s. A ceiling only fires on a run
that is already lost, and it converts a silent hang into a red line naming the
test.

`global-timeout`, a ceiling on the whole run since 0.9.100, is deliberately not
set. The full suite is about 50 s, so a global bound adds nothing the per-test
bounds do not already give, and it is the one setting that could cut a
legitimately slow run short.

Profiles inherit what they do not define. `[profile.fast]` sets no
`slow-timeout`, so it picks up the one from `[profile.default]`; that was
verified by pointing a scratch config's default profile at a 15 s ceiling and
watching `--profile fast` time out at exactly 15.007 s. The 600 s ceiling
therefore protects the dev lane too, which is what you want: a hang in the fast
lane dies with a red `TIMEOUT [600s]` line instead of sitting there until you
press Ctrl-C. The `[[profile.default.overrides]]` blocks are not inherited,
because they are per-profile. That is harmless: the `fast` profile's
`default-filter` excludes exactly the binaries they match.

## The GUI suite runs one test at a time

`crates/wie-runtime/tests/micro_gui_window` is 52 tests, and all 52 execute. 39
of them drive RNotepad from `real_exes/notepad.exe`, which
`./scripts/fetch.sh notepad` produces and CI fetches. Before that step existed,
those 39 skipped while reporting `PASS`; see
[Testing model](testing-model#real-guests-a-skip-that-reported-pass).

All 52 are serialized by nextest, not by the test code:

```toml
[[profile.default.overrides]]
filter = 'package(wie-runtime) & binary(micro_gui_window)'
test-group = "gui"

[test-groups.gui]
max-threads = 1
```

`GUI_SUITE_LOCK` in `helpers.rs` cannot do this. nextest's default is
process-per-test, so each of the 52 tests is its own OS process with its own copy
of that mutex. Before the group existed, `pgrep -f 'deps/micro_gui_window-'`
during a run showed 8 concurrent processes on an 8-core host, each JIT-compiling
a 1280x800 guest. The in-process lock is kept because it does work under
`cargo test`, which shares one process.

Serialization is not only about fairness; it is the biggest reliability win
available here. Back-to-back runs on the same host, same 32 burner processes (4x
CPU oversubscription on 8 cores):

| | worst GUI test | group wall | outcome |
| --- | --- | --- | --- |
| 8-way parallel (before) | 64.9 s (`gui_blit`) | ~70 s | `gui_blit` **failed** |
| `max-threads = 1` (after) | 21.1 s | 122 s | passed |

The worst individual test got about 3x faster and stopped failing, at the cost of
about 50 s of group wall clock. That is a good trade on a 3-core CI runner, where
8 concurrent JIT compiles is 2.7x oversubscription. The absolute numbers move a
lot with ambient load: the same serialized group measured later at load average
above 100 had a 100.6 s worst test and 172 s wall, still 52/52 green. Plan
against the 600 s per-test ceiling, not against these figures.

Verify the serialization still holds after any config edit:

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

which looks like a latency SLO and is not one. The two halves:

- `publish_us` is `present_publish_ns_last()`, wall clock around the presenter's
  `publish()` body. Since publish went zero-copy (an `Arc` move out of the
  surface) this measures lock wait and host scheduling, not copy volume.
- `present_us` is wall clock of the watcher's `take_frame()`, meaning a mutex
  acquisition plus an `Arc` clone, not a 4 MB copy, whatever an older comment in
  `helpers.rs` claimed.

Measured over 8 runs on an 8-core M3, dev profile, 1280x800, including 3x and 4x
CPU oversubscription: `publish_us` 0-2 us, `present_us` 1-9 us. The 10 ms
ceiling is therefore about 1000x the observed envelope. It is a canary against a
gross structural stall, such as a full-surface copy reintroduced inside a lock or
a present that serializes on the compositor. It explicitly does not detect a
single extra 4 MB copy, which costs about 400 us here, 25x under the ceiling.

Do not "fix" it by tightening the number. A ~100 us ceiling would catch one extra
copy and fail on a loaded runner. Do not move it off the push path either: an
assertion that CI does not run is the hole the missing-fixture rule exists to
close. The load-sensitive part of this test was never this assert, it was the
frame observation one line above it; see
[Testing model](testing-model#what-a-loaded-runner-does).

## The two slow groups

**`gui`**: `crates/wie-runtime/tests/micro_gui_window`, 52 tests, 13 of which run
without RNotepad. Serialized by the `gui` test group above; each executed test
JIT-compiles a real guest window (`gui_blit` alone is 11-17 s of that). The
frame-hash assertions here are real regression guards for the
present/paint/D3D9/GL paths. Do not `#[ignore]` them to make a run faster.

**`guest`**: the rest of the `wie-runtime` integration tests, 45 of them. They
spawn real guest PEs and run the JIT, with no serialization requirement. Cheaper
than `gui` (slowest 3.1 s), still far heavier than the unit tests.

## Why the dev profile is split

Before this profile existed, the workspace `Cargo.toml` defined only
`[profile.release]`. `cargo test` and `cargo nextest run` use the `dev` profile,
so cargo's defaults applied to every crate in the graph: Cranelift, iced-x86,
wgpu-core, naga, winit and all of our own guest emulation, JIT lowering and
software rasterization compiled at `opt-level=0`. The suites then spent their
wall clock inside the emulator machinery instead of inside the assertions under
test.

The fix splits the profile:

```toml
[profile.dev]
# intentionally empty: keeps the workspace crates at the dev defaults
[profile.dev.package."*"]
opt-level = 2
```

`package."*"` matches non-workspace members only, because cargo's per-package
profile lookup skips ids for which the workspace considers the crate a member.
So:

- third-party dependencies (Cranelift, wgpu, naga, winit and the rest) build at
  `opt-level=2`;
- `wie-pe`, `wie-cpu`, `wie-winapi`, `wie-runtime` and `wie-cli` keep
  `opt-level=0` with `debug-assertions` and `overflow-checks` on.

That asymmetry is the point. The software page-permission checks in `wie-cpu` and
the guest address arithmetic in `wie-runtime` are exactly where a debug assertion
earns its keep, and optimizing them would be optimizing the code you are trying
to debug. This is verified, not assumed; see below.

`opt-level = 2` rather than `3`: for a dependency tree this size the difference
is small, because LLVM's remaining large wins are mostly inlining-driven and
`opt-level=2` already inlines across crates, while `3` roughly doubles dependency
rebuild time. Dependency rebuild time is what every developer pays on each
`cargo build` that invalidates the graph.

`[profile.release]` is untouched: `CONTRIBUTING.md` pins the `long_loop`
regression budget against that fat-LTO build.

### Verify the profile

Cargo truncates rustc command lines in `-v` output, so the reliable check is to
intercept rustc with `RUSTC_WRAPPER` under a clean target directory and read the
flags each unit actually received:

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
`opt-level=0` with `debug-assertions=on` and `overflow-checks=on`, so the
workspace crate stayed fully instrumented while its dependencies got optimized.

## Persistent JIT cache and tests

`WIE_JIT_CACHE` controls the on-disk JIT ledger
(`crates/wie-cpu/src/jit/cache_persist/`). The default is on, pointing at
`$WIE_CACHE_DIR`/`wie/jit` or the platform user-cache directory.

It is off by default inside test processes, and the check has to be runtime, not
just `cfg(test)`:

- `cfg!(test)` is true only for a crate's own `#[cfg(test)] mod tests`. An
  integration test under `crates/*/tests/` links `wie-cpu` as an ordinary
  external dependency, so `cfg!(test)` is false there.
- `cargo nextest` runs every test in its own process
  (`NEXTEST_EXECUTION_MODE=process-per-test`) and exports `NEXTEST=1` into each
  one.

Without the second check, all those test processes would concurrently
read, rewrite and rename the same `<pe-hash>.bin`: a last-writer-wins ledger plus
torn-read exposure, a flake and corruption source that has nothing to do with the
emulator being wrong. The condition is therefore `cfg!(test) || NEXTEST is set`,
so `cargo nextest`, the runner this project gates on, is covered automatically
with nothing for a developer to remember.

An explicit `WIE_JIT_CACHE` always wins, including in tests, so you can point a
test run at a scratch directory when debugging the ledger itself.

Plain `cargo test` exports no distinguishing environment variable at all; it
exports the same `CARGO_*` set as `cargo run`, so an integration-test run under
`cargo test` still needs `WIE_JIT_CACHE=0` by hand. `cargo test` is not part of
this project's gate, and both `scripts/check.sh` and this page use nextest
throughout.

## Nightly axes

The test suite is not the only axis. When you touch the JIT, memory lowering or
the software rasterizer, vary the runtime knobs too ([Runbook](RUNBOOK) has the
full table):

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
