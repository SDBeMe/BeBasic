# BeBasic — Take 115

**A small, statically typed, 64-bit subset of PowerBASIC for Windows x64.**

BeBasic compiles `.bb` source to C++17 and builds it with the MSYS2 MinGW-w64 UCRT64 G++
toolchain to produce native 64-bit Windows executables. It keeps the parts of PowerBASIC that
make small Windows programs pleasant — one-based dynamic strings, PowerBASIC-style arrays,
UDTs, `Select Case`, `Try`/`Catch`/`Finally`, a thin Win32 GUI layer, and a compact GDI+ canvas —
while removing the legacy surface that complicates a modern 64-bit compiler.

| | |
|---|---|
| **Release** | Take 115 |
| **Date** | 2026-12-12 |
| **Platform** | Windows x64 |
| **Toolchain** | MSYS2 MinGW-w64 UCRT64 G++ 15.x |
| **Output** | Native 64-bit `.exe` (no interpreter, no BeBasic runtime DLL) |
| **Entry point** | `Main() As I64` |
| **Compiler** | `bin\bebasic.exe` |
| **Resource builder** | `bin\bres.exe` |
| **Tools** | `bin\ebuild.exe`, `bin\bebuild.exe`, `bin\InstallGPP.exe` |
| **Verification** | 93 positive test programs / 116 negative tests — all passing |

---

## Highlights

- **64-bit only.** Every program is compiled to native x64 code; there is no 32-bit mode.
- **Fixed-width types.** `F32`, `F64`, `I8`, `I16`, `I32`, `I64`, `U8`, `U16`, `U32`, `U64`,
  plus `S8`/`S16` dynamic strings and user-defined `TYPE`s. PowerBASIC type names are rejected
  with a hint naming the BeBasic replacement.
- **Explicit by design.** No default types, no undeclared variables, and no sigils: `A$` is not a
  valid name. Every variable and parameter is declared with `As <Type>`.
- **One-based strings.** `S8` is a dynamic 8-bit string and `S16` a dynamic 16-bit string; both
  use PowerBASIC's one-based indexing. Text functions mix widths and promote automatically.
- **PowerBASIC-style arrays.** `Dim a(10)`, `Dim a(1 To 10)`, dynamic `Dim a()`, `ReDim` and
  `ReDim Preserve`, `Option Base`, `LBound`/`UBound`, the `Arr*` add/insert/delete/sort/
  reverse/search helpers, and deep `ArrClone source(), destination()`. Dimensions and indexes
  are `I64`; up to four dimensions.
- **UDTs with modern members.** Dynamic strings, fixed and dynamic array fields, arrays of UDTs,
  pointer fields, recursive relationships through dynamic array fields (`Kids() As Node`),
  operator overloading, and direct UDT return values.
- **Persistent `Static` locals.** Procedure-level `Static` scalars, `S8`/`S16` strings, UDTs,
  fixed arrays, and dynamic arrays survive calls and honor a one-time initializer.
- **Familiar control flow.** `If`, `For`/`Next` (including `Next j, i`), `While`/`Wend`,
  `Do`/`Loop`, `Select Case` with values/ranges/`Is`/`Case CI`/`AS <type>`, targeted and
  multi-level `Exit`, `Iterate`, `GoTo`, `On Goto`, labels, `Return`, and `End`.
- **Structured errors.** `Try`/`Catch`/`Finally`, `Exit Try`, `Error`, `Err`, and
  `BErrorText`; no `ON ERROR`/`RESUME` state machine.
- **GUI without DDT.** A compact `Gui*` Win32 wrapper for windows, dialogs, controls, menus,
  timers, common controls, DPI awareness, themes, drag-and-drop, callbacks, anchors/docking,
  split containers, fullscreen, and XInput gamepad polling.
- **Graphics built in.** The `Gr*` GDI+ canvas API covers anti-aliased shapes, alpha, gradients,
  clipping, rounded boxes, arcs/pies, rich text, paths, image transforms, PNG/JPEG/BMP I/O,
  pixel buffers, mouse/keyboard input, game helpers, and a 2D camera.
- **Simulated 3D.** The `G3*` include library draws shaded prisms and balls with perspective,
  fog, a ground grid, labels, and painter sorting.
- **I/O and system services.** Console I/O, text/binary/random files, whole-file helpers,
  directory listing and recursion, path helpers, clipboard text, environment, clock, process
  commands, HTTP (`BWeb*`), ZIP archives (`BZip*`), and optional SQLite (`SQLite*`).
- **Audio.** `BAudio*` MCI channels for WAV/MP3/MIDI and RCDATA resources, synthesized tones,
  software volume, and MML music through `BPlay`.
- **Native extensions.** `Declare Function ... Lib "file.dll"` links a G++-built DLL directly;
  `#Link` adds native libraries; `BLoadLibrary`/`BGetProcAddress`/`BFreeLibrary` plus `CallUsing`
  support optional run-time-loaded DLLs.
- **Form builder.** BeBuild M1–M11: `.bfl` forms and projects, generated BeBasic source,
  canvas/image resources, and a full visual editor (`bin\bebuild.exe`).
- **Source-mapped diagnostics.** Generated C++ carries `#line` directives back to the `.bb`
  file, so G++ errors point at BeBasic source lines.

---

## What is new in Take 115

Take 115 adds a deep whole-array copy and a toolchain installer. There are no syntax changes.

- **`ArrClone source(), destination()`** replaces the destination's rank, bounds, and elements
  with a deep copy of the source. Numeric, `S8`/`S16`, UDT, fixed/dynamic array-field, and
  recursive dynamic-array values copy by value. Arrays of pointers and UDTs containing pointer
  fields are compile errors, because the copy would alias rather than own. Whole-array
  assignment remains unsupported; use `ArrClone`.
- **`bin\InstallGPP.exe`** is a GUI checker/installer for the MSYS2 UCRT64 G++ toolchain. It
  detects 64-bit G++ 15.x, installs MSYS2 and `mingw-w64-ucrt-x86_64-gcc` when needed, adds
  `C:\msys64\ucrt64\bin` to the user PATH, and reports the final status. For automation,
  `bin\InstallGPP.exe --report status.txt` writes a key=value report and exits `0` only when
  the toolchain is ready; installs also write `bin\InstallGPP.log`.
- **Tests:** added `tests\t94_arr_clone.bb` and negatives `e116_arr_clone_pointer`,
  `e117_arr_clone_udt_pointer`, and `e118_arr_clone_type`.
- Rebuilt `bin\bebasic.exe`, `bin\bres.exe`, `bin\ebuild.exe`, `bin\bebuild.exe`, and
  `bin\InstallGPP.exe`; all tests pass.

### Also in this build (Takes 112–114)

- **Take 114:** recursive UDT relationships through dynamic array fields (`Kids() As Node`,
  mutual `A.Bs() As B` / `B.As_() As A`), deep `ReDim` field targets, and recursive
  `ArrToS8`/`S8ToArr` round-trips for finite trees. Direct and fixed-size by-value cycles
  remain compile errors.
- **Take 113:** project relocation from `C:\BeBasic261202` to `C:\BeBasic`; every absolute path
  in the sources, docs, examples, tests, and BeEd was updated and the toolchain was rebuilt.
- **Take 112:** persistent `Static` locals for scalars, `S8`/`S16` strings, UDTs, fixed arrays,
  and dynamic arrays, with a one-time initializer.

---

## Quick start

Build the compiler and tools:

```bat
build.bat
```

Compile and run the Hello World sample:

```bat
bin\bebasic.exe examples\GettingStarted\HelloWorld.bb -r
```

A minimal program:

```basic
Function Main() As I64
    BPrint "Hello, BeBasic!"
    Main = 0
End Function
```

Compiler options:

```text
-o <file>       output executable
-r              run after a successful build
-k              keep the generated C++ file
-v              verbose output
--check         validate only (no G++ call, no output files)
--gui           force the Windows subsystem
--static        link the C++ runtime statically
--icon <file>   use a custom .ico
--manifest <f>  use a custom manifest
--res <file>    use an existing .res / COFF resource object
--no-res        skip icon and manifest resources
--ask-res       ask before a GUI build embeds resources
```

GUI builds automatically receive an icon and manifest from `bin\bres.exe`. The defaults are a
generated "lake, blue sky, sun, green hills" icon and a manifest that enables ComCtl32 v6 visual
styles, per-monitor DPI, and the supported-OS list.

For a headless toolchain check:

```bat
bin\InstallGPP.exe --report "%TEMP%\bebasic-toolchain.txt"
```

---

## Tooling

- `bin\bebasic.exe <program.bb> [...]` — the compiler described above.
- `bin\ebuild.exe <form.bfl|project.bfl> [--out <dir>] [--check] [--rewrite <out.bfl>]` —
  BeBuild CLI/generator. `--app` also writes `Program.bb`; `--ext bi|bb` chooses the generated
  include extension (default `.bi`).
- `bin\bebuild.exe [form.bfl]` — the BeBuild editor: layout spacing, grid/snap/zoom, undo/redo,
  multi-select, align/distribute, guides, copy/paste, z-order, menu editor, tab pages, split
  panes, templates, tab-strip/split-bar editing, wheel zoom, Canvas/GDI+ properties, image
  assets with fit/preview, app icon/manifest fields, and generated build scripts.
- `bin\InstallGPP.exe` — toolchain checker/installer.
- `bin\bres.exe` — icon/manifest resource object builder.

Generated include files are regular BeBasic source; `.Draw` hooks and image resources are
supported; leading `.bfl` comments are preserved.

---

## Language at a glance

```basic
' UDTs are declared outside procedures
Type Person
    Name As S8
    Scores() As I64
End Type

Function Main() As I64
    ' Explicit types only
    Dim count As I64
    Dim ratio As F64
    Dim name As S8
    Dim wide As S16

    ' One-based dynamic strings
    name = "BeBasic"
    BPrint Mid(name, 3, 3)          ' "Bas"

    ' PowerBASIC-style arrays
    Dim values(1 To 3) As I64
    values(1) = 10
    values(2) = 20
    values(3) = 30
    ArrAdd values(), 40             ' append at UBound + 1

    ' Deep whole-array copy (destination adopts rank and bounds)
    Dim copy() As I64
    ArrClone values(), copy()

    ' UDT with dynamic members
    Dim p As Person
    p.Name = "Ada"
    ReDim p.Scores(2)
    p.Scores(1) = 99

    ' Control flow
    For count = 1 To 3
        Select Case values(count)
        Case 10
            BPrint "ten"
        Case 20 To 30
            BPrint "twenty through thirty"
        Case Else
            BPrint "other"
        End Select
    Next count

    ' Structured errors
    Try
        Error 151
    Catch
        BPrint "caught: " & BErrorText(Err)
    Finally
        BPrint "cleanup"
    End Try

    Main = 0
End Function
```

---

## Documentation map

| File | Purpose |
|---|---|
| `Doc\BeBasic.html` | Complete human guide: toolchain, language, flow, procedures, arrays, strings, UDTs, pointers, I/O, errors, GUI, graphics, 3D, internals, PowerBASIC migration, and index. |
| `Doc\GUI.html` | Detailed GUI and layout guide: coordinates/DPI, anchors, docking, splitters, containers, callbacks, recipes, pitfalls, API, and samples. |
| `Doc\Array.html` | Focused array guide: declarations, bounds, `ReDim`, the `Arr*` helpers, sorting/searching, UDT/string arrays, performance, and internals. |
| `Doc\String.html` | Focused string guide: `S8`/`S16`, one-based indexing, every string function, Unicode rules, builders, and internals. |
| `Doc\Audio.html` | Focused audio guide: MCI channels, tones, MML reference, looping, volume, cookbook, and troubleshooting. |
| `Doc\SQLite.html` | Focused SQLite guide: setup, handles, cursor API, error rules, transactions, and cookbook. |
| `Doc\Zip.html` | Focused ZIP guide: create stored archives, read stored/deflate entries, extract, limits, and cheat sheet. |
| `Doc\BeBuild.html` | Form-builder tutorial/reference: setup, Greeter tutorial, editor map, `.bfl` format, generated files, events, projects, and build/share. |
| `Doc\Difference.html` | PowerBASIC DDT vs BeBasic GUI: differences, mappings, migration recipes, and roadmap. |
| `Doc\Extending.html` | Native C/C++ extension guide: ABI, linking, run-time loading, popular libraries, pitfalls. `Doc\Extending.txt` is a one-page summary. |
| `Doc\Description.txt` | Brief plain-text project overview. |
| `AI_START.md` | AI entry point: invariants, build/test commands, ordered routing table (#0–#8), change workflow. |
| `BeBasic_AI.md` | Authoritative AI-oriented language and compiler reference. |
| `Flow_AI.md` | AI-only control-flow reference: `If`, loops, `For`/`Next`, `Select Case`, exits, labels; §9 error handling. |
| `Array_AI.md` | AI-only array reference: bounds, `ReDim`, `Arr*`, `ArrClone`, serialization, UDT arrays. |
| `IO_AI.md` | AI-only I/O reference: console, files, directory listing, path helpers, web, ZIP; §11 SQLite. |
| `GUI_AI.md` | AI-only GUI reference: `Gui*`, callbacks, menus, controls, DPI, themes. |
| `Graphic_AI.md` | AI-only graphics reference: `Gr*` canvases, GDI+, images, input; §9 simulated 3D. |
| `Audio_AI.md` | AI-only audio reference: `BAudio*` MCI channels, tones, MML. |
| `BeBuild_AI.md` | AI-only form-builder reference: `.bfl` format, generator, editor, tests. |
| `examples\README.md` | Index of all 158 example programs, grouped by chapter. |
| `GitHub.txt` | This release description. |

---

## Building from source

Requirements:

- Windows x64.
- **MSYS2 MinGW-w64 UCRT64 G++ 15.x or newer** with C++17 support. A 32-bit toolchain will not
  work.
- `g++.exe` and `windres.exe` must be on `PATH`. `bres.exe` uses `windres.exe` for resources.

Install the toolchain from [msys2.org](https://www.msys2.org/docs/installer/), open the
**MSYS2 UCRT64** shell, and run:

```bat
pacman -Syu
pacman -S --needed mingw-w64-ucrt-x86_64-gcc
```

Verify:

```bat
g++ --version
g++ -dumpmachine
```

Expected: GCC 15.2.0 (or newer) and `x86_64-w64-mingw32`.

Build:

```bat
build.bat
```

`build.bat` produces `bin\bebasic.exe`, `bin\bres.exe`, `bin\ebuild.exe`, `bin\bebuild.exe`, and
`bin\InstallGPP.exe`. Even when using a prebuilt compiler, G++ is still required to compile each
BeBasic program.

---

## Release contents

```text
build.bat                       build the compiler, tools, and installer
bin\bebasic.exe                 BeBasic compiler
bin\bres.exe                    icon/manifest resource builder
bin\ebuild.exe                  BeBuild CLI/generator
bin\bebuild.exe                 BeBuild editor
bin\InstallGPP.exe              toolchain checker/installer
src\bebasic.cpp                 compiler source (preprocessor -> parser -> C++ codegen)
include\bebasic_runtime.hpp     header-only runtime (S8, S16, arrays, GUI, graphics, files)
include\g3.bbi                  simulated-3D G3* include library
tools\                          BeBuild core/editor, bres, InstallGPP, test scripts
examples\                       158 samples grouped by documentation chapter
tests\                          93 positive and 116 negative regression programs
tests\audit4\                   Take 4 edge-case audit suite and expected-failure runners
Doc\                            HTML and text guides
*.md / GitHub.txt               AI references, README, release notes
```

Build every sample (GUI programs are compiled but not run):

```bat
examples\build_all_examples.bat
```

Run the regression suite:

```bat
cd tests
run_tests.bat
```

Run the Take 4 audit suite:

```bat
cd tests\audit4
run_audit.bat
powershell -NoProfile -ExecutionPolicy Bypass -File run_neg_audit.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File run_expect.ps1
```

---

## Verification

This release was rebuilt and tested with MSYS2 MinGW-w64 UCRT64 G++:

- `build.bat` — clean build of `bin\bebasic.exe`, `bin\bres.exe`, `bin\ebuild.exe`,
  `bin\bebuild.exe`, and `bin\InstallGPP.exe`.
- Full suite — **93 positive programs** (79 run + 14 GUI build-only) and **116 negative
  tests**; every program compiles and runs.
- Take 4 audit suite — **13 positive edge-case programs**, **68 compile-negative cases**, and
  **9 expected fatal/exit checks**; all pass.
- BeBuild headless tests and the editor smoke test pass.
- Resource checks verify `bres` output, automatic GUI resources, `--no-res`, and
  `bres --defaults-dir`.
- Final result: **ALL TESTS COMPLETED**.

---

## Deliberately not supported

BeBasic is intentionally a subset. The following are **not** implemented:

- `FIELD` statements and fixed-length strings, including:
  - `FIELD # filenum, nSize AS fieldvar, [FROM] nStart TO nEnd AS fieldvar [, ...]`
  - `FIELD DynamicStr, nSize AS fieldvar, [FROM] nStart TO nEnd AS fieldvar [, ...]`
  - `FIELD RESET fieldvar [, ...]`
  - `FIELD STRING fieldvar [, ...]`
- Fixed-length strings (`Dim s As S8 * 10`) and `LSET`/`RSET`. Use dynamic strings and `Mid`
  assignment.
- PowerBASIC type names such as `LONG`, `STRING`, `WSTRING`, `SINGLE`, `VARIANT`, and
  `CURRENCY` (they are rejected with a hint naming the BeBasic replacement).
- Default/undeclared variables and type sigils/prefixes such as `A$`.
- COM, SLL, unions, and fixed-length string buffers.
- `ON ERROR` / `RESUME` (use `Try`/`Catch`/`Finally`).
- `GOSUB` / `ON GOSUB`, `FOR EACH`, and `SELECT CASE` on UDT values.
- PowerBASIC `IIF`/`IIF&`/`IIF$` conditional expressions; use `If`, `Select Case`, or
  `StrComp(a, b, 1) = 0`.
- PowerBASIC DDT syntax (BeBasic GUI is a small explicit `Gui*` wrapper; see
  `Doc\Difference.html`).
- Language-level threading. BeBasic is single-threaded by design; runtime `Err` state, handle
  registries, and GUI/graphics/audio state are not synchronized for concurrent access.
- Arrays with more than four dimensions, arrays of dynamic arrays, and `ArrClone` of pointer
  arrays or UDTs containing pointer fields.
- Optional/default parameters and `ParamArray`; overloads distinguished only by return type.

`Static` locals, fixed-size array fields (acyclic), pointer fields, and recursive UDTs through
dynamic array fields **are** supported; the old Take 73 restrictions no longer apply.

Common PowerBASIC type mappings:

| PowerBASIC | BeBasic |
|---|---|
| `LONG` / `INTEGER` | `I32` / `I16` |
| `QUAD` / `DWORD` | `I64` / `U32` |
| `BYTE` / `WORD` | `U8` / `U16` |
| `SINGLE` / `DOUBLE` / `EXT` | `F32` / `F64` |
| `STRING` | `S8` |
| `WSTRING` | `S16` |

---

## Notes for this release

- Take 115 adds `ArrClone` and `InstallGPP.exe`; Take 114 adds recursive UDT dynamic-array
  fields; Take 113 relocates the project to `C:\BeBasic`; Take 112 adds persistent `Static`
  locals.
- **`--check`** is the fast feedback loop: it runs the preprocessor, parser, and
  semantic/codegen checks and exits without calling G++ or writing files.
- A few command-like names have `B` or `BB` prefixes to avoid collisions with user variables
  (for example `BPrint`, `BWrite`, `BInput`, `BFile*`). Many also work unprefixed where the name
  cannot be confused with a variable.
- Tab navigation is handled by `GuiRun` itself (not only `IsDialogMessage`), because BeBasic
  windows are not Win32 dialog templates. Set `GuiSetDialogKeys h, 0` to opt out.
- `GuiSetDefaultButton hWin, id` is both logical (`DM_GETDEFID`) and visual
  (`BS_DEFPUSHBUTTON`); `id = 0` clears it.
- Generated C++ is temporary (`<output>.bb.cpp`); pass `-k` to keep it for inspection.
- The generated executable is self-contained with respect to BeBasic: there is no BeBasic
  runtime DLL to ship. The standard MinGW C++ runtime is used unless `--static` is passed.
- `sqlite3.dll` is loaded at run time from `UserDLLs` or the executable folder; no import
  library or link flag is needed.
