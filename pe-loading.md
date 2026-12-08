# PE loading (`wie-pe`)

**Where this fits.** Loading is the first stage of the execution pipeline. A
Windows binary arrives as bytes on disk; the backend cannot run a byte. Between
them sits a loader that has to do what `ntdll` does on Windows: put the image
where its headers expect it, give every import a callable address, and mark each
region with the protection the guest will later query and fault on.

```
PE loading -> VM backend / CPU and memory -> Runtime -> WinAPI handling
```

`wie-pe` performs that loader's job. It turns a PE64 file into a guest memory
image: headers and sections mapped into a `MEM_IMAGE` arena, every import table
slot rewritten to a fake API VA, and software page protections derived from the
COFF section characteristics. It never executes anything. Everything it produces
is an address in the guest's address space, ready for whichever backend
[Runtime](runtime) opens.

The crate stays ignorant of the emulator around it. It parses bytes and returns
addresses. Whoever owns the arena does the writing.

## The load pipeline

```mermaid
flowchart TD
    A["PE bytes<br/>(Arc&lt;Vec&lt;u8&gt;&gt;, one parse)"] --> B["PE::parse<br/>(goblin)"]
    B --> C["PeIdentity<br/>image_base / entry_rva / size_of_image"]
    C --> D["engine.mem_map_image<br/>temporary RWX MEM_IMAGE arena"]
    D --> E["load_pe_direct_from_parsed<br/>headers, then sections, straight to guest memory"]
    E --> F["inspect_pe_imports_from_parsed<br/>IAT slots and names, same parse"]
    F --> G["resolve_import_fake_va<br/>library + name to dense fake VA"]
    G --> H["IAT slots patched in place"]
    H --> I["PeMapPlan returned<br/>final_protect per section"]
    I --> J["apply_pe_section_protects<br/>(runtime side): gaps NOACCESS,<br/>headers READONLY, sections COFF-derived"]
    J --> K["resources read later through the section map<br/>dialogs / menus / strings / accelerators / version"]
```

Read the diagram as two phases. Phase one, up to `I`, returns the image with its
imports already pointing at the emulator. Phase two, `J` and onward, is what
makes the guest's own memory queries answer like Windows: protections are applied
only after the IAT patch has been written, because writing to a slot the plan
calls read-only would be a self-inflicted access violation.

Three properties hold throughout:

- **One parse, shared bytes.** The image is parsed once and the byte buffer is
  shared through `Arc<Vec<u8>>` for the session's lifetime. The WinAPI state
  reads its own main-module bytes from the same buffer, and so does `.pdata` and
  the resource walker. A 140 KB exe costs one read and one parse.
- **Direct-to-guest write.** `load_pe_direct_from_parsed` writes headers and
  sections straight into the already-mapped arena through a `mem_write`
  callback. No intermediate flat image is built.
- **RVA to file offset uses the mapped span.** `rva_to_file_offset`
  (`lib.rs:787`) resolves an RVA inside `virtual_size.max(raw_size)`, which is
  the Windows loader's rule and the reason a BSS section (`raw_size = 0`,
  committed `virtual_size`) resolves to zero-filled guest pages rather than to
  the next section's data.

## The fake import table

Guest code cannot call a Rust function. What it can do is call through its IAT,
so every import slot gets rewritten to a virtual address the emulator owns, and
that address encodes which API it stands for. All of them live in a 4 MiB window:

```
0x0000_7000_0000_0000 .. 0x0000_7000_0040_0000
```

`resolve_import_fake_va` (`hooks.rs:183`) decides the encoding, and
`wie_winapi::fake_va` defines it. Each slot is 16 bytes, and the low bits of the
offset carry the identity:

```text
offset bits:
  [21:20] kind    (2 bits)
  [19:4]  payload (16 bits)
  [3:0]   zero    (alignment)
```

| kind | meaning | payload |
| --- | --- | --- |
| `0` Export | a `WinApiId` the emulator implements | the id as `u16` |
| `1` Com | a COM or D3D9 vtable method | `(iface << 8) \| method` |
| `2` Special | runtime trampolines (callback return, SEH continue, `DllMain` return) | special id |
| `3` Soft | alias of a `WinApiId`, or an unresolved import | below `0x8000`: alias; at or above: soft-table index |

That layout is what makes dispatch cheap. The runtime needs no table lookup to
learn what a stop means: it reads the address. A recognised export becomes
`encode_export(id)`, an unknown one becomes a soft-table entry, and the runtime
keeps a **stop bitmap** over the whole window, one bit per 16-byte slot, so a
backend can ask "is this address an API?" with one bit test.

> The stop bitmap is load-bearing. A fake VA whose bit is not set is executed as
> x86-64 bytes, which is almost always an illegal instruction and occasionally a
> silent wrong answer.

## Section protections

`PeMapPlan` carries one `final_protect` per section, derived from the COFF
characteristics by `protect_from_section_characteristics` (`lib.rs:380`):

| COFF flags | Resulting protection |
| --- | --- |
| `IMAGE_SCN_MEM_EXECUTE` + `MEM_READ` | `PAGE_EXECUTE_READ` |
| `MEM_WRITE` + `MEM_EXECUTE` | `PAGE_EXECUTE_READWRITE` |
| `MEM_WRITE` alone | `PAGE_READWRITE` |
| `MEM_READ` alone | `PAGE_READONLY` |
| no read, write or execute bit | `PAGE_NOACCESS` |
| gap pages between sections | `PAGE_NOACCESS` |
| headers | `PAGE_READONLY` |

Execute-only is never emitted. A section that asks for it becomes
`PAGE_EXECUTE_READ`, because emulated code has to read its own constants and a
guest that cannot read what it fetches would fault on the first literal pool
load.

The plan holds the *preferred* base, so `apply_pe_section_protects`
(`wie-winapi/src/dll_loader.rs`) takes the base as an argument: the main image
loads at its preferred base, a guest DLL may not. Whole image to `NOACCESS`
first, then headers, then each section. That order is why `VirtualQuery` sees
image space even in the gaps between sections, which is what a Windows loader
leaves behind.

## Resource parsing

Most of a Windows GUI is data, not code. After loading, the runtime asks
`wie-pe` for the guest's resources, using the section map the loader returned:

| Resource | Parser | What it handles |
| --- | --- | --- |
| `RT_DIALOG` | `resources/dialog.rs` | `DLGTEMPLATE` and `DLGTEMPLATEEX`, DLU to pixel conversion, ordinal class decoding (`0x80` Button, `0x81` Edit, `0x82` Static, `0x83` ListBox, `0x85` ComboBox, plus the `0xFFxx` encodings the PE spec allows) |
| `RT_MENU` | `resources/menu.rs` | `MENUHEADER`, `MENUITEM`, `MENUEX` |
| `RT_STRING` | `resources/string.rs` | the 16-entry string table blocks |
| `RT_ACCELERATOR` | `resources/accel.rs` | accelerator tables |
| `RT_VERSION` | `resources/version.rs` | `VS_VERSIONINFO` and `StringFileInfo` |

Template format is detected by its first two words: `dlgVer == 1` and
`signature == 0xFFFF` mean the extended form, and `parse_dialog_template_ex`
takes it from there. This one check is the whole dialog story. Until it existed,
every Notepad dialog parsed as an empty template and rendered blank, because
modern resource compilers emit `DLGTEMPLATEEX` and the standard walker read the
version word as a style field (`e4f020a`).

## Invariants

- **`wie-pe` has no bottle knowledge.** `process_identity_from_host_path`
  defaults the guest `C:\` to the drive root. Mapping a host path into a guest
  path is `wie-winapi`'s job, so the loader cannot disagree with the VFS about
  what a path means.
- **Import slots are patched inside `load_pe_direct_from_parsed`**, before any
  protection is applied. A caller that skips the returned plan leaves the image
  writable and the guest able to rewrite its own IAT without triggering
  anything.
- **Every address in this crate is a guest VA.** Nothing here dereferences a
  pointer into the image; the writer callback is the only way out.
- **Untrusted bytes are treated as untrusted.** The crate denies
  `unwrap_used`, `expect_used`, `panic`, `indexing_slicing` and `as_conversions`
  on its own code, so a malformed file returns an error instead of taking the
  host down with it.

## Next up

- [VM backend](vm) — the default backend. How translated code reaches the
  address this page just built.
- [CPU and memory](cpu-and-memory) — `GuestMemory`, the arenas, the page map,
  and the JIT and interpreter backends.
- [Runtime](runtime) — the session that calls the loader, plants the stop
  bitmap, and pumps the guest's API stops.
- [WinAPI handling](winapi-handling) — what happens once the guest branches to
  one of those fake VAs.
- [Architecture](Architecture) — the crate map and the three translation
  layers.
