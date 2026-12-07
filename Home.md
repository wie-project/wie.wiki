# WIE wiki

WIE emulates 64-bit Windows user-mode PE binaries on macOS Apple Silicon. Code and build instructions live in the [repository](https://github.com/wie-project/wie).

## Project

| Page | Topic |
| --- | --- |
| [Status](status) | Capability matrix, performance, roadmap |
| [Next](next) | What is missing next |
| [Missing handlers](missing-winapi-handlers) | WinAPI surface gaps |
| [Runbook](RUNBOOK) | Debugging playbook + all environment knobs |

## Testing

| Page | Topic |
| --- | --- |
| [Testing](TESTING) | How to run the suites, prerequisites, timeouts |
| [Testing model](testing-model) | The three test tiers and which lane runs what |

## Performance

| Page | Topic |
| --- | --- |
| [Where time goes](where-time-goes) | Notepad and DOOM Retro cost breakdown (VM backend) |
| [Perf backlog](perf-backlog) | Open and landed performance work |
| [Perf: DOOM](perf-doom) | DOOM Retro frame-rate push |

## Architecture

[Architecture overview](Architecture): crate-by-crate deep dive.

| Page | Topic |
| --- | --- |
| [PE Loading](pe-loading) | PE64 parsing, resource extraction, IAT fake virtual addresses |
| [CPU & Memory](cpu-and-memory) | Cranelift JIT, memory mapping, TLB, software permissions |
| [WinAPI Handling](winapi-handling) | API handlers, guest heap, bottle VFS, SEH emulation |
| [GUI](gui) | winit/wgpu host, native dialogs, window procedure forwarding |
| [D3D9](d3d9) | Software renderer, shader pipeline, state tracking |
| [VM backend](vm) | Translation inside Hypervisor.framework |
| [Runtime](runtime) | RuntimeSession, PE loading, API hooks, run loop, threading |
| [C++ Exceptions](cpp-exceptions) | Exception handling across the translation boundary |

## Architecture decision records

- [0001 Aligned pooled frame](0001-aligned-pooled-frame)
- [0002 Direct register ABI](0002-direct-register-abi)
- [0003 Present channel](0003-present-channel)
- [0004 Per-engine guest heap layout](0004-per-engine-guest-heap-layout)
- [0005 Capability traits](0005-capability-traits)
- [0006 WinAPI port module](0006-winapi-port-module)
- [0007 Opclass table](0007-opclass-table)
- [0008 Control trait](0008-control-trait)
- [0009 Census derivation](0009-census-derivation)
- [0010 Direct register ABI](0010-direct-register-abi)

The in-repo copy of the runbook is `RUNBOOK.md` at the repository root; `crates/wie-runtime/tests/runbook_knobs.rs` checks its knob table against the code, so edit that copy first.
