# WIE

WIE runs 64-bit Windows [PE](https://en.wikipedia.org/wiki/Portable_Executable) binaries on Apple Silicon macOS without a Windows installation, a Wine server, or a guest operating system. Guest x86-64 code translates to ARM64 inside a Hypervisor.framework VM, Win32 calls run in Rust on the host, and standard user-mode DLLs run directly in the guest using Wine 11.0 PE64 binaries.

Windows Notepad runs in a real macOS window, with working menus, Find/Replace, Go To and printing. 7-Zip compresses and extracts. DOOM Retro runs at ~50 fps. A guest's files are ordinary files on your Mac.

## How it works

Three translations carry the design, and each one removes a dependency on Windows:

| Layer | What it does |
| --- | --- |
| Loader | Parses the PE64 image into guest memory and rewrites every import to a fake address, so no real DLL is needed |
| CPU | Lowers x86-64 to ARM64 inside a Hypervisor.framework VM, with a Cranelift [JIT](https://en.wikipedia.org/wiki/Just-in-time_compilation) and an iced-x86 interpreter as alternates |
| WinAPI | Catches a call into a fake address, decodes the API id, runs the Rust handler, then returns to guest code |

Guest addresses are never host addresses. Every guest access soft-translates through region tables, and on the VM the machine's page tables do that work instead.

```mermaid
flowchart TD
    PE["Windows PE64 binary<br/>x86-64 code and imports"]
    subgraph translate["Translation layers"]
        T1["wie-pe<br/>image to MEM_IMAGE arena,<br/>imports to fake VAs"]
        T2["wie-cpu<br/>x86-64 to ARM64 inside<br/>a Hypervisor.framework VM"]
        T3["wie-winapi<br/>fake VA hit to dense id,<br/>then a Rust handler"]
    end
    subgraph host["Host side"]
        MEM["Guest memory<br/>mmap arenas, soft translation,<br/>software page permissions"]
        WIN["winit window, AppKit dialogs,<br/>macOS menu bar and print panel"]
        GPU["safe-metal<br/>Metal device and render<br/>targets for D3D9 GPU draws"]
    end
    PE --> T1
    T1 --> T2
    T2 --> T3
    T1 --> MEM
    T2 --> MEM
    T3 --> WIN
    T3 --> GPU
    GPU --> WIN
```

## Start here

| If you want to | Open |
| --- | --- |
| Install WIE and run your first Windows app | [Getting started](Getting-Started) |
| Follow a Windows `.exe` from launch to pixels | [How WIE works](How-WIE-Works) |
| See what runs today and what does not | [Status](status), then [Next](next) |
| Dive into each subsystem crate | [Architecture](Architecture), then the subsystem pages it orders |
| Contribute code or implement a missing Win32 API | [Contributing guide](Contributing-Guide), [Missing WinAPI handlers](missing-winapi-handlers) |
| Run tests or debug a regression | [Testing](TESTING), [Testing model](testing-model), [Runbook](RUNBOOK) |
| Follow performance work | [Where time goes](where-time-goes), [Perf backlog](perf-backlog), [DOOM Retro performance](perf-doom) |
| Look up terms or design decisions | [Glossary](Glossary), [ADRs](ADRs) |

## Source and builds

Code, build instructions and release binaries live in the [repository](https://github.com/wie-project/wie). The runbook is maintained in-repo as `RUNBOOK.md` at the repository root, because `crates/wie-runtime/tests/runbook_knobs.rs` checks its knob table against the code: edit that copy first, and the wiki page mirrors it.
