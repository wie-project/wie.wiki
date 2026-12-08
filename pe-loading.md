# PE loading (`wie-pe`)

**Where this fits.** First stage of the execution pipeline. A binary arrives as
bytes and no backend can run a byte, so a loader does what `ntdll` does: map the
image where its headers expect it, give every import a callable address, and set
each region's protection for the guest to query and fault on.

```
PE loading -> VM backend / CPU and memory -> Runtime -> WinAPI handling
```

`wie-pe` turns a 64-bit [PE](https://en.wikipedia.org/wiki/Portable_Executable)
file into a guest image: headers and sections in a `MEM_IMAGE` arena, every
[IAT](https://en.wikipedia.org/wiki/Portable_Executable#Import_table) slot
rewritten to a fake API VA, protections from the COFF section characteristics. It
never executes anything: it parses bytes and returns addresses.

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

Up to `I`, the image returns with its imports pointing at the emulator; from `J` on, the
guest's memory queries answer like Windows. Protections land only after the IAT patch is
written, since writing to a slot the plan calls read-only is a self-inflicted access
violation.

The bytes are parsed once and shared as `Arc<Vec<u8>>` for the session, so the
WinAPI state, `.pdata` and the resource walker read one buffer: a 140 KB exe costs
one read and one parse. `load_pe_direct_from_parsed` writes into the mapped arena
through a `mem_write` callback, and `rva_to_file_offset` resolves inside
`virtual_size.max(raw_size)`, the Windows rule that gives a BSS section
zero-filled pages rather than the next section's data.

## The fake import table

Guest code cannot call a Rust function, but it can call through its IAT, so every
slot is rewritten to a VA the emulator owns, all of them inside one 4 MiB window
running from `0x0000_7000_0000_0000` to `0x0000_7000_0040_0000`.
`resolve_import_fake_va` decides the encoding and `wie_winapi::fake_va` defines it: each
slot is 16 bytes, and the offset's low bits carry the identity.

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

Dispatch reads the address instead of looking anything up, and a **stop bitmap** over the
window holds one bit per slot, so "is this an API?" costs one bit test. A slot without its
bit set runs as x86-64 bytes: almost always an illegal instruction, occasionally a silent
wrong answer.

## Section protections

`PeMapPlan` carries one `final_protect` per section, from
`protect_from_section_characteristics`:

| COFF flags | Resulting protection |
| --- | --- |
| `IMAGE_SCN_MEM_EXECUTE` + `MEM_READ` | `PAGE_EXECUTE_READ` |
| `MEM_WRITE` + `MEM_EXECUTE` | `PAGE_EXECUTE_READWRITE` |
| `MEM_WRITE` alone | `PAGE_READWRITE` |
| `MEM_READ` alone | `PAGE_READONLY` |
| no read, write or execute bit | `PAGE_NOACCESS` |
| gap pages between sections | `PAGE_NOACCESS` |
| headers | `PAGE_READONLY` |

Execute-only is never emitted: it becomes `PAGE_EXECUTE_READ`, because emulated
code reads its own literals and would fault on the first pool load. The plan
holds the preferred base, so `apply_pe_section_protects` takes the base as an
argument: the main image loads at its preferred base, a guest DLL may not. Whole
image to `NOACCESS`, then headers, then sections, so `VirtualQuery` sees image
space even in the gaps.

## Resource parsing

After loading, the runtime reads resources through the section map:

| Resource | What it handles |
| --- | --- |
| `RT_DIALOG` | `DLGTEMPLATE` and `DLGTEMPLATEEX`, DLU to pixel conversion, ordinal class decoding (`0x80` Button, `0x81` Edit, `0x82` Static, `0x83` ListBox, `0x85` ComboBox, plus the `0xFFxx` encodings the PE spec allows) |
| `RT_MENU`, `RT_STRING`, `RT_ACCELERATOR` | `MENUHEADER`, `MENUITEM`, `MENUEX`, the 16-entry string table blocks, accelerator tables |
| `RT_VERSION` | `VS_VERSIONINFO` and `StringFileInfo` |

Format comes from the first two words: `dlgVer == 1` and `signature == 0xFFFF` mean the
extended form. Before that check every Notepad dialog rendered blank: modern compilers emit
`DLGTEMPLATEEX`, and the old walker read the version word as a style field (`e4f020a`).

## Invariants

- **No bottle knowledge.** `process_identity_from_host_path` defaults the guest
  `C:\` to the drive root; guest path mapping is `wie-winapi`'s job, not the loader's.
- **Import slots are patched inside `load_pe_direct_from_parsed`**, before any
  protection is applied. Skip the plan and the guest can rewrite its own IAT unseen.
- **Every address here is a guest VA**; the writer callback is the only way out.
- **Untrusted bytes stay untrusted.** The crate denies `unwrap_used`, `expect_used`,
  `panic`, `indexing_slicing` and `as_conversions`, so a bad file errors, not the host.

## Where the code lives

| Path | What it holds |
| --- | --- |
| `crates/wie-pe/src/lib.rs` | Parse, image and section writes, `protect_from_section_characteristics:380`, `rva_to_file_offset:787`, `PeIdentity` |
| `crates/wie-pe/src/resources/` | `dialog.rs`, `menu.rs`, `string.rs`, `accel.rs`, `version.rs` |
| `crates/wie-runtime/src/hooks.rs` | `resolve_import_fake_va:183`, which assigns the fake VA |
| `crates/wie-winapi/src/fake_va.rs` | The encoding both crates agree on |
| `crates/wie-winapi/src/dll_loader.rs` | `apply_pe_section_protects` |

## Next up

- [VM backend](vm) — how translated code reaches this address space.
- [CPU and memory](cpu-and-memory) — `GuestMemory`, the page map, the other backends.
- [Runtime](runtime) and [WinAPI handling](winapi-handling) — the API pump and handlers.
- [Architecture](Architecture) — the crate map and the translation layers.
