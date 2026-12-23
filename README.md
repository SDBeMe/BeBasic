# BeBasic

**A small, strict, AI-friendly BASIC that compiles to native 64-bit Windows executables.**

`Version 0.3.0` · `Windows x64` · `Public domain`

**BeBasic** is a small, strict, statically typed BASIC for 64-bit Windows. A UTF-8 `.bb` program compiles to a single native x64 `.exe`: the compiler type-checks the whole program, lowers it to C++17, and links it with a header-only runtime. There is no VM, no interpreter, and no runtime to install — built programs link statically and import only Windows system DLLs.

The language is deliberately tiny: **34 keywords**, uniform `End X` blocks, one way to do each thing. The standard library is deliberately not: **968 built-ins** cover Unicode 15.1 text, regular expressions, JSON/CSV/INI/URL, hashing and encodings, gzip and ZIP, SQLite, HTTP, worker threads, native Win32 GUI, a vector/raster Canvas, software 3D, and digital audio.

BeBasic is **AI-friendly by design**. The complete language reference is eight flat Markdown files, `bbasic ai-index` exposes the compiler's own registry as JSON, and the rules are regular enough to hold in context — and strict enough that type and naming mistakes are compile errors rather than silent conversions.

Everything — compiler and tools, runtime, manual, examples, and tests — is in this one archive. Extract it and open `Installation.html` to begin; the searchable manual is `Doc\index.html` and the example catalogue starts at `examples\README.md`.

## What is in the archive

Extract the archive to a folder such as `C:\BeBasic` and keep its structure intact.

| Path | Contents |
|---|---|
| `bin\` | Ready-to-run Windows tools: `bbasic.exe` (the compiler), `BeStudio.exe` (IDE), `BeForm.exe` (form designer), `InstallGPP.exe` (toolchain installer), `BeSetup.exe` (environment check), `BeInspect.exe` (program inspector), their `guide.html` resource folders, and `ReadMe.txt`. |
| `Installation.html`, `Doc\` | The simple installation page and the complete offline HTML manual (`Doc\index.html`, 139 pages with search). |
| `examples\` | 339 runnable `.bb` examples in 14 collections, 140 rendered PNGs under `examples\gallery\`, and the showcase verifier. |
| `runtime\` | Header-only runtime linked into every generated program: `bb_runtime.hpp`, `bb_unicode.hpp`, `bb_d128.hpp`, `bb_f256.hpp`. |
| `src\`, `build.bat` | Compiler sources in C++17 and the script that rebuilds `bin\bbasic.exe`. |
| `tests\` | 2,700+ `.bb` test files in `tests\cases\` plus `run_tests.py` and the integration checks. |
| `AI_START.md`, `Language.md`, `Flow.md`, `Arrays.md`, `IO.md`, `GUI.md`, `Graphics.md`, `Audio.md` | The complete language reference. |
| `AIAssistance\` | 14 topic-by-topic AI prompt scripts, an offline browser/combiner (`index.html`), and `FrontierAI.md`. |
| `ide\`, `formbuilder\`, `installgpp\`, `besetup\`, `beinspect\` | Sources, guides, and tests for the five desktop tools. |
| `internal\`, `auto\`, `tools\` | Maintainer documentation, automation scripts, and shared helper code. |
| `LICENSE.txt`, `THIRD_PARTY_NOTICES.txt` | Release terms and third-party notices. |

If `bin\` is missing or empty, the archive is a source-only copy: see **Building from source** below to create `bin\bbasic.exe` first.

## Quick start

1. **Extract the archive** to `C:\BeBasic` (any other folder such as `D:\Tools\BeBasic` works too). No installer is needed, and nothing is written to the registry — just keep the folder together.
2. **Install G++.** Double-click `bin\InstallGPP.exe` and click **Install / Repair**, then approve the Windows administrator prompt. It installs MSYS2 UCRT64 G++ (GCC 15 or newer), `windres`, the static C++ libraries, and zlib — normally into `C:\msys64` — adds `C:\msys64\ucrt64\bin` to your user `PATH`, and verifies the result with a test compile.
3. **Add `C:\BeBasic\bin` to your `PATH`.** Open **Edit environment variables for your account** from the Start menu, select `Path`, choose **Edit > New**, and add your `BeBasic\bin` folder.
4. **Verify.** Open a new terminal and run `C:\BeBasic\bin\BeSetup.exe`. A verdict of `READY TO BUILD` (or `READY WITH WARNINGS` — read the warnings) means the installation is done; `ACTION REQUIRED` lists what to fix.

`Installation.html` has the full walkthrough, including `BeSetup.exe` and `BeInspect.exe`. Python 3 is optional — it is needed only for the test runner and the showcase verifier.

### Hello, BeBasic

Create `hello.bb`:

```basic
Function Main() As I64
    BPrintLn("Hello, BeBasic!")
    Return 0
End Function
```

```bat
:: type-check only; no C++ is generated
bbasic check hello.bb

:: build a temporary executable and run it
bbasic run hello.bb

:: write hello.exe next to hello.bb
bbasic build hello.bb

:: windowed-subsystem build (no console window), with default icon and manifest
bbasic build hello.bb --gui
```

If `bin\` is not on `PATH`, call `bin\bbasic.exe` instead of `bbasic`. Exit codes: `0` success, `1` compile error or failed test run, `2` uncaught runtime error.

The first example in the archive is `examples\00_basics\hello.bb` — run it with `bbasic run examples\00_basics\hello.bb`.

## The language

The whole language rests on five nouns — **values**, **text** (`S8`), **lists** (`T()`), **records** (`Type`), and **procedures** (`Function`) — and ten laws that never bend.

### The ten laws

1. **Declarations only at top level.** A program is `Import`, `Const`, `Type`, `Form`, and `Function` declarations. All executable code lives in `Function`s; execution starts at `Function Main() As I64`.
2. **Every variable is declared.** `Dim name As Type` sits at the top level of a Function body, never inside a block. Locals default to `0`, `""`, or `False`.
3. **One statement per line.** No semicolons, no line continuations, no labels. Comments start with `'` and run to the end of the line.
4. **Case-insensitive, never ambiguous.** Keywords, built-ins, and identifiers ignore case, while the declared spelling is preserved. Names that differ only by case collide (`E2002`); strings and file contents stay case-sensitive.
5. **Uniform block closers.** `If`/`End If`, `For`/`End For`, `While`/`End While`, `Do`/`End Do`, `Select Case`/`End Select`, `Try`/`End Try`, `Type`/`End Type`, `Form`/`End Form`, `Function`/`End Function`. There is no `Then`, `Next`, `Wend`, `Loop`, `Sub`, `GoTo`, or single-line `If`.
6. **Strict types, no implicit conversions.** Conditions require `Bool`; arithmetic operands must have the same type; only untyped literals adapt. Conversions are written out: `I64(x)`, `F64(x)`, `D128(x)`, `BStr(x)`, `BVal(s)`.
7. **Zero-based everywhere.** Array and string indices are `I64`. Writing past an array's end grows it and fills gaps with zero/empty defaults; reading out of range raises runtime error `2`.
8. **Namespace law.** Only the 34 keywords, the fixed type names, and exact built-in names are reserved. Everything else is free for variables, parameters, fields, `Type`s, `Function`s, and `Const`s.
9. **No globals, pointers, or manual memory.** Values — including strings, arrays, containers, and records — are self-contained and deep-copied. `ByRef` is explicit.
10. **One way to do each thing.** No aliases, overloading, optional arguments, operator overloading, macros, methods, inheritance, or `null`.

**Deliberately absent:** truthiness, bitwise operators, `Until` loops, user generics, closures/callbacks, FFI, and theme-aware GUI. Before assuming a feature exists, read the non-features list in `AI_START.md` — if a feature is not documented in the root reference files, it is not part of the language.

### The compiler explains itself

```text
hello.bb:4:8: error E2003: If condition must be Bool, found I64 (use a comparison such as 'x <> 0')
hello.bb:4:14: error E1002: BeBasic 'If' has no 'Then'; end the line after the condition
hello.bb:5:9: error E2006: Dim is only allowed at the top level of a Function body (not inside a block)
```

Diagnostics are `file:line:col: error E####: message`, reported for the first error in the owning file (including imported modules). Runtime failures raise numeric codes `1`–`101`, catchable with `Try`/`Catch e As I64`, and `BErrorText(e)` returns the standard text.

### A native window

A `Form` is a record: declared fields (`Saved As I64`) plus controls with position, size, and anchors. Event handlers are ordinary Functions wired by name — no handles, no message loop:

```basic
Form MainForm
    Title = "Note"
    Width = 420
    Height = 260
    Resizable = True
    Saved As I64
    TextBox NoteText = "hello" At 16, 16 Size 388, 28 Anchor = "LTR"
    Button Save = "Save" At 310, 200 Size 94, 30 Anchor = "RB"
End Form

Function Save_Click(ByRef f As MainForm)
    f.Saved = f.Saved + 1
    BPrintLn(f.NoteText.Text)
    BGuiClose(f)
End Function

Function Main() As I64
    Dim f As MainForm
    BGuiRun(f)
    BPrintLn("saved=" + BStr(f.Saved))
    Return 0
End Function
```

The 14 controls are `Label`, `TextBox`, `Button`, `CheckBox`, `ListBox`, `ComboBox`, `ProgressBar`, `Table`, `Tabs`, `Tree`, `Canvas`, `Panel`, `Splitter`, and `RichText` — with anchors, `Dock` layout, scrolling, per-monitor DPI V2, fonts, menus, `Timer`, modal dialogs, and the declarative `BDialog*` builder.

### Exact decimals and real JSON

Text-format helpers are stateless functions over `S8`, so they compose with strict typing and exact arithmetic without handle types:

```basic
' Sum exact decimal prices stored in a JSON document.
Function Main() As I64
    Dim doc As S8
    Dim i As I64
    Dim total As D128
    doc = "{\"prices\":[\"12.50\",\"4.25\",\"8.00\"]}"
    For i = 0 To BJsonCount(doc, "/prices") - 1
        total = total + BVal128(BJsonString(doc, "/prices/" + BStr(i)))
    End For
    BPrintLn("total = " + BDecimalFormat(total, 2))   ' total = 24.75
    Return 0
End Function
```

`D128` is a base-10 decimal with 34 significant digits, so the prices add exactly. JSON support is strict RFC 8259 with JSON Pointer queries — plus writers, JSON Patch, Merge Patch, structural equality, diff, flatten/unflatten, and key sorting. Most library families work on plain values like this — no handles and no hidden state, which also makes the stateless helpers safe to call from worker threads.

## Standard library

Every built-in starts with `B` and is listed in the reference with an exact signature and a stable `file#anchor` pointer. Here is how the 968 built-ins are distributed across the reference files:

| Area and reference file | Count | What you get |
|---|---:|---|
| **Core, text, math, time, threads** — `Language.md` | 199 | `Bool`; integers `I8`–`I64` and `U8`–`U64`; floats `F32`, `F64`, and software `F256`; exact decimal `D128`; UTF-8 `S8`. Unicode 15.1 case mapping, folding, normalization, grapheme clusters, and display width; ECMAScript regex, glob, XML/HTML escaping; `BBit*` operations, deterministic SplitMix64 random, dates/times/durations and ISO 8601 weeks; compile-time-checked worker threads. |
| **Control flow and errors** — `Flow.md` | 3 | `If`, counted `For`, `For Each`, `While`, `Do`, `Select Case`, `Exit`/`Iterate`/`Return`, `Try`/`Catch`/`Finally`; runtime error codes `1`–`101`, `BErrorText`, `BAssert`. |
| **Arrays, containers, sorting** — `Arrays.md` | 30 | Zero-based, auto-growing `T()`; `BDeque`, `BMap`, `BTree`, `BSet`; slicing and conversions; `BSort`, `BIndexOf`, `BBinarySearch`, and `BInsertPos` with custom comparators; set algebra and map merge. |
| **I/O, data formats, web, database** — `IO.md` | 125 | Console, files, paths, environment, clipboard; CSV, strict JSON (Pointer, Patch, Merge Patch, diff, flatten), INI, URL parsing and query editing; `BSave`/`BLoad` persistence with schema evolution; Base64/32/58/85/45, hex, RLE, CRC32/Adler32, MD5/SHA-1/SHA-2/SHA-3, HMAC, PBKDF2; gzip, ZIP, WinHTTP, SQLite. |
| **GUI, dialogs, Canvas, RichText** — `GUI.md` | 493 | `Form` declarations and 14 native controls; anchors, `Dock`, scrolling, per-monitor DPI V2, fonts, menus, `Timer`; modal dialogs and the declarative `BDialog*` builder with validation rules, conditions, live handlers, and field restructuring; `Canvas` with anti-aliased paths, gradients, resampling, and 100+ pixel filters; `RichText`; spell check and text-to-speech. |
| **Graphics and simulated 3D** — `Graphics.md` | 59 | `BGr*` software canvas: primitives, alpha, clipping, text and fonts, PNG/BMP read/write and scaled draws, game/window helpers; `BG3*` wireframe and flat-shaded 3D primitives with a movable camera. |
| **Audio** — `Audio.md` | 59 | `BAudio*` MML music, tones, four synthesis waveforms, MCI playback; WAV inspection, mixing, trimming, resampling, filters, chorus/flanger, compressor/expander/limiter, comb and Schroeder reverb, and generators. |
| **Total** | **968** | |

## Tooling

One compiler and five desktop tools, all native, statically linked Windows executables. Every tool has its own F1 guide in `bin\<Tool>\guide.html`.

| `bbasic` command | What it does |
|---|---|
| `bbasic check file.bb` | Load `Import` files, lex, parse, and type-check. Prints `file.bb: OK`; generates no C++. |
| `bbasic build file.bb [-o out.exe] [--emit-cpp gen.cpp] [--gui]` | Build the native executable (`file.exe` by default). `--emit-cpp` also saves the generated C++; `--gui` links as a windowed app. |
| `bbasic run file.bb [--emit-cpp gen.cpp]` | Build a temporary executable, run it, and return its exit code. |
| `bbasic test file.bb [-o out.exe]` | Run every zero-parameter, no-return `Function Test_*()` in source order, with `PASS`/`FAIL` lines and a summary. |
| `bbasic form new\|add\|set\|remove\|list\|gen\|apply\|edit ...` | Build, generate, apply, or visually design `.bfl` form layouts. |
| `bbasic ai-index` | Print the machine-readable JSON registry: conventions, keywords, types, all 968 built-ins with signatures and doc pointers, and diagnostics. |
| `bbasic version` | Print the compiler version (`bbasic 0.3.0`). |

| Desktop tool | What it does | Source folder |
|---|---|---|
| **BeStudio** | The IDE: compiler-driven syntax colouring, completion (`Ctrl+Space`), call tips, built-in reference (`Ctrl+F1`), clickable diagnostics, Check (`F6`), Build (`F4`), Build & Run (`F5`), Test (`F7`), BeForm hand-off (`F8`), App Layout support, and canonical Reformat Code (`Ctrl+Shift+F`). | `ide\` |
| **BeForm** | Visual designer for `.bfl` form layouts: all 14 controls, live layout preview, six templates, snapping and guides, multi-select, undo/redo, property inspector, and handler editor with stubs — driving the real compiler for check, preview, generate, and apply. | `formbuilder\` |
| **InstallGPP** | Checks for and installs or repairs the MSYS2 UCRT64 G++ toolchain (GCC 15+, `windres`, static libraries, zlib) and adds it to the user `PATH`. | `installgpp\` |
| **BeSetup** | Read-only 17-step environment check: installation files, C++ toolchain, static libraries, real console and `--gui` test builds, `PATH` health, and optional components. | `besetup\` |
| **BeInspect** | PE inspector and stand-alone check for any Windows `.exe`: headers, sections, imports/exports, resources, manifest, mitigations, signatures, hashes, capabilities, DLL dependencies, and a clean-room launch test. | `beinspect\` |

BeStudio understands the release-first App Layout: open any file under `<App>\src\`, and Check/Build/Run target `src\main.bb`, write `<App>\<App>.exe`, and run from the app root — delete `src\` and the rest is the release.

## Documentation and AI

The entire language reference is eight flat Markdown files in the root of the archive — no build history, no phase plans, stable anchors:

| File | Owns |
|---|---|
| `AI_START.md` | Entry point: reading order, the ten laws, deliberate non-features, quick cards. |
| `Language.md` | Lexical rules and grammar, `Import`, keywords, types, declarations, expressions and operators, conversions, Text, Math, Bit operations, Date and Time, Threads, diagnostics, core limits. |
| `Flow.md` | `If`, `For`, `For Each`, `While`, `Do`, `Select Case`, `Exit`, `Iterate`, `Return`, `Try`/`Catch`/`Finally`, runtime error codes. |
| `Arrays.md` | `T()` arrays, `BDeque`, `BMap`, `BTree`, `BSet`, value semantics, slicing, conversions, sorting and searching. |
| `IO.md` | Console, files and paths, CSV, JSON, INI, URL, `BSave`/`BLoad`, environment, clipboard, web, gzip, ZIP, SQLite. |
| `GUI.md` | `Form` declarations, 14 controls, layout and docking, events, menus, `Timer`, resources, `Canvas`, `RichText`, dialogs, the `BDialog*` builder, limits. |
| `Graphics.md` | `BGr*` software canvas, drawing, images, clipping, fonts, game/window helpers, `BG3*` simulated 3D, limits. |
| `Audio.md` | `BAudio*`, MML, tones, waveforms, WAV utilities and transforms, playback, limits. |

- **`bbasic ai-index`** prints the compiler's own registry as JSON: conventions, the 34 keywords, the fixed types, all 968 built-ins (`name`, exact `signature`, `doc` pointer, `description`), and diagnostic codes. BeStudio reads it at startup for highlighting, completion, call tips, and the built-in reference; the test suite compares it against this reference so the docs and compiler never drift.
- **AI prompt scripts.** `AIAssistance\` provides 14 self-contained topic scripts — core language, text/Unicode, regex, encodings, dates, arrays/records, data formats, web/ZIP/SQLite, GUI forms, dialogs, Canvas, graphics/3D, audio, algorithms — with 133 compile-verified complete examples. Paste one into any AI chat, or open `AIAssistance\index.html` in a browser to browse, combine topics, and clean pasted code offline. Frontier-level models should read the design contract in `AIAssistance\FrontierAI.md` first.
- **Offline manual.** Open `Doc\index.html` in any browser for the searchable 139-page HTML manual: installation, getting started, porting maps, the S8 string playbook, every built-in A–Z, runtime errors, limits, and cookbooks. `Installation.html` in the archive root is the quick-start page.

## Building from source

Only needed when `bin\` is missing or empty, or when you want to rebuild. Requirements: 64-bit Windows 10 or later, and the MSYS2 MinGW-w64 UCRT64 toolchain (`g++` 15+, `windres`, static `zlib`) with `C:\msys64\ucrt64\bin` on `PATH`. InstallGPP sets that up; the equivalent manual packages come from MSYS2 (https://www.msys2.org/).

```bat
:: compiler → bin\bbasic.exe
build.bat

:: optional desktop tools → bin\BeStudio.exe, bin\BeForm.exe, ...
ide\build.bat
formbuilder\build.bat
installgpp\build.bat
besetup\build.bat
beinspect\build.bat
```

`build.bat` compiles the C++17 compiler with `g++` alone.

### Tests and verification

Test cases are ordinary `.bb` programs with expectations embedded as comments (`MODE:`, `EXPECT:`, `EXPECT_EXIT:`, `EXPECT_STDERR_CONTAINS:`, `STDIN:`, `ENV:`). GUI and dialog tests drive real windows through deterministic hooks and safety-close timers, and audio tests can run silently, so the whole suite runs unattended.

```bat
:: full test gate: .bb cases, persistence, form-builder, resources, web/ZIP, docs/registry
python tests\run_tests.py

:: development shortcuts
python tests\run_tests.py --affected
python tests\run_tests.py --only canvas,json --jobs 8

:: docs/registry check only
python auto\check_docs.py

:: showcase verifier: build and run the examples, check output and gallery renders
python auto\verify_examples.py --all --jobs 6
```

Environment overrides: `BB_GXX` (C++ compiler command), `BB_WINDRES` (resource compiler command), and `BB_RUNTIME` (runtime header folder). `internal\Toolchain.md` documents the full build and test workflow.

## License

BeBasic is released into the **public domain — use at your own risk**. Forks and extensions should give credit where credit is due. See `LICENSE.txt`.

Third-party components are covered in `THIRD_PARTY_NOTICES.txt`:

- **zlib** — linked statically from the MinGW-w64 toolchain; used by the gzip and ZIP built-ins.
- **Unicode Character Database 15.1.0** — generated tables in `runtime\bb_unicode.hpp` (Unicode License V3).
- **SQLite** — loaded at runtime from the Windows-supplied `winsqlite3.dll`; no SQLite code is distributed with BeBasic.
- **MinGW-w64 GCC runtime libraries** — linked statically into built programs; the GCC Runtime Library Exception permits compiled programs to be distributed under any license.
- **Windows system components** — Win32, Common Controls, RichEdit, GDI+, WinHTTP, and `winsqlite3.dll`.

BeBasic was built with extensive help from **DeepSeek AI**.

---

BeBasic 0.3.0 · Public domain · Start with `Installation.html` · Manual: `Doc\index.html` · Examples: `examples\README.md`
