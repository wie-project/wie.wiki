# Testing model

This page is the explanation: what the three test tiers are, why the guest
fixtures are load-bearing, and what each lane is allowed to conclude. The
commands themselves, with the flags and the timeout values, are in
[Testing](TESTING). Read that page when you want to run something; read this one
when you want to know why the suite is shaped this way.

## The three tiers

| Tier | Command | What it covers | Where it runs |
| --- | --- | --- | --- |
| **Fast lane** | `cargo nextest run --profile fast` | the whole workspace suite minus the two slow groups (`gui` and `guest`, selected by the `micro_*`, `clock_stub` and `idle_park_wake` test binaries) | inner dev loop, every save |
| **Full gate** | `./scripts/check.sh` | ten steps in order: crate-dependency direction, the `winapi-port` boundary, `cargo fmt --all --check`, the Wine guest-DLL fetch, clippy (advisory except the `deny`-level entries), `make -C micro-exes`, the full `cargo nextest run --workspace` with the slow groups included, `scripts/run-micro-suite.sh`, the release binary's hypervisor entitlement, and the `long_loop` perf budget | the authoritative pre-PR gate: locally in full, in CI as the same functions split across named steps |
| **Nightly axes** | `./scripts/run-micro-suite.sh all --matrix`, plus the slow groups by hand | the same guests re-run under `WIE_JIT_MEM=slow`, `WIE_JIT_MEM=pin` and `WIE_CPU=iced`, the full roughly 70-exe data-driven sweep, and the 40 s fixed-window GUI harnesses | not on the push path: run before touching memory lowering, JIT chaining or CPU dispatch, and the target for a future scheduled job |

`scripts/check.sh` is the gate. Nothing in the fast lane short-circuits any of
it, and a green fast lane never substitutes for it. The nightly axes are not part
of the gate because they multiply the wall clock: the `--matrix` leg repeats a
whole category three times, and the `iced` leg is multi-minute. They are a
targeted tool for the subsystems that have alternate backends, not a blanket
check.

## Guest PEs are build artifacts, not source

About 40 tests in `crates/wie-runtime/tests/` do not test host code directly.
They load a real Windows PE64 and assert on what the emulator did with it. Those
binaries are produced by cross-compiling C with mingw-w64:

```sh
make -C micro-exes                             # all targets -> micro-exes/out/*.exe
make -C micro-exes gui_exes                    # one category
./scripts/run-micro-suite.sh console_tests     # build and run one category
```

`micro-exes/out/` is gitignored. 32 of the executables happen to be tracked
because they predate that rule; the rest, including every GUI/OpenGL fixture
(`gui_blit`, `gui_d3d9`, `gui_demo`, `gui_menu`, `gui_text`, `gui_control`,
`gui_edit`, `gui_dialog`, `gl_quad`), exist only after a local build. The
toolchain is Homebrew `mingw-w64` (`x86_64-w64-mingw32-gcc`,
`x86_64-w64-mingw32-g++`); CI installs it with `brew install mingw-w64` before
building the fixtures.

A full `make -C micro-exes` is about 30 s of wall clock on four cores, which is
why CI builds the fixtures rather than caching `out/`. A stale cache of guest
binaries is a worse failure mode than a minute of compile time.

## A missing guest PE is a failure

Because the fixtures are untracked, "fixture absent" is the default state of a
clean checkout. For a long time the tests resolved their PE with
`path.is_file().then_some(path)` and returned early when it was missing, so a
checkout with no `micro-exes/out/` reported a green suite while the frame-hash
and behaviour guards never executed. CI, which never built the fixtures, ran them
all as skips. The regression tests were load-bearing and invisible.

The rule now lives in `crates/wie-runtime/tests/common/mod.rs` and applies to
every test that consumes a guest binary:

- **`micro-exes/out/<name>` is required.** A missing fixture fails the test with
  the expected path and the `make -C micro-exes` command. There are 42 call
  sites across 32 distinct fixtures, so a fixture-less runner fails up to 42
  tests with the same message. That is exactly why CI probes for the cross
  compiler (`x86_64-w64-mingw32-gcc --version`, `...-g++ --version`) in a step of
  its own, before `make`: one clear failure there instead of 42 confusing ones in
  the test log. The probe is the guard; the panic is only the backstop.
- **`WIE_ALLOW_MISSING_GUESTS=1` is the documented escape hatch** for a developer
  without the mingw-w64 cross toolchain. It restores the old skip after printing
  a `SKIPPED:` notice, so the skip stays visible and is simply no longer the
  default. Never set it in CI.
- **`real_exes/<name>` is also required.** RNotepad and 7-Zip are gitignored and
  fetched on demand, but "fetched on demand" is not an excuse: a missing real
  guest fails the test with the expected path and the `./scripts/fetch.sh <app>`
  command. See below for why the skip was worse than the failure.

The consequence for contributors: any change that adds a guest-PE test must also
be runnable after `make -C micro-exes` and `./scripts/fetch.sh notepad`, and a
red "missing guest fixture" message means the toolchain or the build/fetch step,
not the emulator.

### Real guests: a skip that reported PASS

`real_exe()` was the same class of bug one level up, and it was missed. It
resolved `real_exes/notepad.exe` and, on a miss, printed a `SKIPPED:` notice on
stderr and returned `None`; every caller was shaped
`let Some(path) = real_exe("notepad.exe") else { return; };`. A test function
that returns `()` is recorded as a **PASS** by both libtest and nextest, and
nextest only surfaces a test's captured stderr when that test fails. The notice
was invisible in exactly the case it existed to report, and the module doc
claimed the opposite ("so it can never be mistaken for a pass").

Measured on `feat/dll-coverage` by renaming the fixture aside and restoring it:

| | 39 notepad-backed GUI tests | `micro_gui_window` group |
| --- | --- | --- |
| fixture absent (old code) | **PASS in 0.018-0.077 s each, 0 work done** | 41.2 s |
| fixture present | real work, 1.2-19.0 s each | 239.9 s, 52/52 pass, 0 skipped |

The workspace test count was 1827 either way. The 39 were always counted, just
vacuous. Any fresh clone, any CI runner and any contributor who had not run
`./scripts/fetch.sh notepad` by hand got 1827/1827 green with a third of the GUI
group doing nothing.

The fix is the rule above: `real_exe()` returns `PathBuf` and panics with an
actionable message naming the fetch target, and the `WIE_ALLOW_MISSING_GUESTS`
escape hatch deliberately does not apply to it, because honouring it there would
reopen the same hole. Rust's libtest has no runtime `Err(Skipped)`, so the
realistic alternatives were both rejected:

- **Filter the notepad tests out of the default nextest profile** so they are not
  counted. This makes the hole invisible rather than absent: the count silently
  drops and a green suite again means "whatever was configured to run". Bad
  trade, because the whole point of the loud failure is that the default
  configuration cannot under-report.
- **Gate them behind an opt-in cargo feature.** Same objection, worse ergonomics,
  and it is not a fix for a missing fixture, only a re-hiding of it: a developer
  with the feature on and the fixture missing gets the same vacuous pass.

The atomicity requirement is the load-bearing part. A loud failure with no CI
fetch would convert a false green into a broken build, so CI fetches notepad in a
dedicated step before `cargo nextest run` (`ci.yml`, "Fetch real guest
fixtures"). That is cheap: RNotepad is MIT-licensed and built from source by
`scripts/fetch.sh notepad` (git clone, cmake, and the mingw-w64 cross toolchain
CI already installs), not a large proprietary binary pulled into the push path.
The old note here claiming otherwise was the reason the gap went unfixed.

## What a loaded runner does

The first CI run of the GUI/OpenGL frame-hash group is the risky one: the
fixtures had never been built in CI, so those tests had always skipped, and a
GitHub `macos-latest` runner has about 3 cores against a development machine's 8.
Measured on an 8-core M3 with 24-32 burner processes (3-4x oversubscription),
back-to-back on the same host:

| | 8-way parallel | `gui` group, `max-threads = 1` |
| --- | --- | --- |
| worst single test (4x burners) | 64.9 s, `gui_blit` **failed** | 21.1 s, passed |
| worst single test (3x burners, load average > 100) | none measured | 100.6 s, passed |
| group wall clock | ~70 s | 122-172 s |
| `gui_blit` publish+present | 0-2 us (ceiling 10 ms) | unchanged |

Two distinct load sensitivities came out of that, and only one of them was the
one we expected.

**1. The frame observation, not the frame budget, was the flake.** The budget
assert (`publish_us + present_us < 10_000`) has about 1000x headroom over its
measured envelope and never came close on any run. What failed was the line above
it: `demo.rs` read the `FrameWatcher`'s channel with a single non-blocking
`try_recv` immediately after the guest loop, racing the sampler thread. The
presenter publishes on its own thread, so on a loaded host the one frame that
matters can land after `ExitProcess` has already returned the test to that line.
Traced under 3x oversubscription, the sampler recorded the correct frame at
t+85.7 s, 86.5 s and 87.3 s in three consecutive runs, and the test's read had
already returned `None` in all three: 3 runs, 3 failures, hash
`0x9fb37202941f08da` correct in hand one moment too late. `FrameWatcher::finish(grace)`
(`helpers.rs`) fixed it by waiting for the sampler instead of racing it. The same
3x load then passed 4 runs out of 4, and the whole 52-test group passed 52/52
(worst test 100.6 s). The assertion is unchanged and still has to match the same
hash on a genuinely published frame; the fix removes a race in the harness, it
does not widen what counts as a pass.

**2. The suite was never actually serialized.** `GUI_SUITE_LOCK` is an in-process
mutex, and nextest's default is process-per-test, so it excluded nothing: `pgrep`
during a run showed 8 concurrent `micro_gui_window-*` processes, each
JIT-compiling a guest window. The real serialization is now `test-group = "gui"`
plus `[test-groups.gui] max-threads = 1` in `.config/nextest.toml`, which nextest
applies across processes. [Testing](TESTING#the-gui-suite-runs-one-test-at-a-time)
has the config and the before/after numbers.

**3. Nothing could end a hung test.** `slow-timeout`'s `period` is a label;
`terminate-after` is the kill, and it was unset, so a hung test printed
`SLOW [> 60.000s]` every minute until something outside nextest stopped the run.
That is what the earlier "ran 2321 s, ended with SIGTERM" was. Every scope now
has a real ceiling (600 s profile-wide, 600 s for `gui`, 240 s for `guest`), and
the slowest legitimate test anywhere in the repository is 100.6 s.
[Testing](TESTING#timeouts-what-actually-kills-a-test) has the mechanism and the
table.

## What CI runs

`.github/workflows/ci.yml` has one job, `Checks`, on `macos-latest`. Its steps,
in order:

| Order | Step |
| --- | --- |
| 1 | checkout, install Rust and nextest, cache the cargo registry |
| 2 | install mingw-w64 and probe it (`x86_64-w64-mingw32-gcc --version`, `x86_64-w64-mingw32-g++ --version`) |
| 3 | cache `guest-dlls/wine`, then `./scripts/check.sh --only guest-dlls` |
| 4 | `cargo fmt --all --check` |
| 5 | `./scripts/check.sh --only dep-direction` |
| 6 | `./scripts/check.sh --only winapi-port` |
| 7 | `cargo clippy --workspace --all-targets` |
| 8 | `make -C micro-exes` |
| 9 | `./scripts/fetch.sh notepad` |
| 10 | `cargo nextest run --workspace` |
| 11 | `cargo build -p wie-cli --release` |
| 12 | `./scripts/check.sh --only entitlement` |
| 13 | `scripts/run-micro-suite.sh` for `console_tests`, `pthread_tests`, `cpp_exes`, `dll_tests` |

The `entitlement` step is the only thing CI can establish about the VM backend.
`macos-latest` is itself an arm64 VM and Apple's Virtualization.framework has no
nested virtualization, so no signed binary can open a Hypervisor.framework guest
there: `hv_vm_create` fails and everything above runs the JIT. What the step does
catch is the shipped artifact losing its signature. A `strip` or a linker
override after the link leaves a binary that passes every test here and cannot
open the default backend on a user's Mac. VM execution is gated by the
micro-suite on real hardware instead.

One gate step is absent from CI: `perf`, because a wall-clock budget is
meaningless on a shared runner. It remains a pre-PR obligation, and
[Testing](TESTING#the-full-gate) lists it among the ten steps.

The fixture build must precede the test step. With the rule above, a runner
without the fixtures fails dozens of tests instead of skipping them. The four
micro-suite categories are the cheap deterministic ones, 14 executables in total;
the `all` sweep, the `--matrix` legs and the fixed-window GUI harnesses stay off
the push path for the wall-clock reasons above.

`cargo nextest run --workspace` is the same invocation `scripts/check.sh` makes,
with no `--profile`, so CI and the local gate share one profile: the same two
overrides, the same `gui` test group, the same three timeouts. No timeout or
profile flag is passed by only one of the two. The one intentional difference is
the last step: `check.sh` runs the full data-driven micro-suite, CI runs four
categories.

Clippy in CI runs the same bare command as `scripts/check.sh`, with no
`-D warnings` in either, and the two invocations are kept identical on purpose.
That is not the same as "advisory". Since maintainability plan T1.2, the
`deny`-level entries in `[workspace.lints.clippy]` (`todo`, `unimplemented`,
`dbg_macro`, `print_stdout`) and the per-crate `#![cfg_attr(not(test), deny(...))]`
crate roots (`unwrap_used`, `expect_used`, `panic`, plus `indexing_slicing` in
`wie-pe`/`wie-cli` and `as_conversions` in `wie-pe`) fail the step with no flag
at all. Everything else clippy knows runs at its default level, so a newer clippy
can only add warnings, not red. A warning is a signal, and the workspace is at
zero.

That posture used to hide real noise. This section once recorded "the 14
`chunks_exact_to_as_chunks` warnings the 1.98 toolchain adds". There are none
now: on the pinned toolchain (`clippy 0.1.98`), `cargo clippy --workspace
--all-targets` exits 0 with zero warnings across a full rebuild, so a new warning
is a signal rather than business as usual. The real process risk is the pin
itself. `rust-toolchain.toml` says `channel = "stable"`, a floating pin, so a
gate's outcome depends on whatever Rust released last. Pin the toolchain, or pin
the clippy invocation's expectations, if a build's green or red should be a
function of the commit rather than of the release calendar.

## Known-dead fixtures

Not fixed here, listed so nobody mistakes them for a regression:

- `seh_exes`: the phony aliases `seh_access_violation` and `seh_div_zero` have no
  build rule and no C source. `micro-exes/seh/` holds only `cpp_exceptions/`, so
  those two executables can never exist
  (`make: *** No rule to make target 'out/seh_access_violation.exe'`). The
  category is deliberately not mapped in `run-micro-suite.sh`, so it fails in
  `make` exactly as it did before.
- `sib_copy`: listed in the Makefile's `.PHONY` but does not assemble at HEAD
  (pre-existing `%ah`/REX error). It is not in the `all` target's dependency
  list, so it does not break the build.

Reviving either one needs a new fixture or a compiler fix, not a test change.
