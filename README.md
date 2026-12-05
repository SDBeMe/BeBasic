# BeBasic
64-bit BASIC compiler

BeBasic — A Simple 64-Bit Subset of PowerBASIC
==============================================

BeBasic is a small, statically typed programming language for Windows x64 and a
compiler that turns it into native 64-bit executables. It deliberately implements
only a simple subset of PowerBASIC: enough of the language to write clear console
programs, GUI applications, and graphics without carrying the full legacy surface
of PowerBASIC.

The compiler translates BeBasic source to C++17 and builds it with the MSYS2
MinGW-w64 UCRT64 G++ toolchain. Generated diagnostics are mapped back to the
original .bb source, so errors point at the BeBasic line, not the intermediate
C++ file.

Simplicity is the primary goal. The language is explicit and predictable:

  - All variables must be declared; there are no default types and no sigils
    (A$ is invalid).
  - Fixed-width numeric types replace PowerBASIC's names:
    F32, F64, I8, I16, I32, I64, U8, U16, U32, U64.
  - Dynamic strings replace PowerBASIC's String and WString:
    S8 is an 8-bit string and S16 a 16-bit string, both one-based indexed.
  - Main() As I64 is the entry point. Only declarations may appear at top level;
    all executable code lives inside procedures.

Notable features
----------------

Procedure overloading
  Procedures may share a name and be selected by parameter types and count.
  Calls try an exact match first, then compatible numeric/string conversions;
  ambiguous calls are compile errors. UDT operand types can also define their
  own operators with Operator ... End Operator.

UDTs with dynamic members
  User-defined types may contain dynamic strings (S8/S16), dynamic arrays, and
  arrays of UDTs. UDT arrays and UDT fields are fully supported by the array and
  string commands.

PowerBASIC-style arrays
  Arrays follow PowerBASIC bounds rules (default lower bound 0, Option Base is
  supported), with ReDim, ReDim Preserve, LBound/UBound, and the Arr* helpers for
  add, insert, delete, sort, reverse, and search. Array dimensions and indexes
  are I64.

Explicit control flow
  If, For/Next (including multiple counters), While/Wend, Do/Loop, Select Case
  (values, ranges, Is comparisons, Case CI, and Select Case AS/AS CONST forms),
  targeted and multi-level Exit, Iterate, GoTo, On Goto, labels, and
  Try/Catch/Finally structured error handling.

GUI, graphics, and I/O
  A thin Gui* Win32 wrapper for windows, dialogs, controls, menus, timers,
  DPI-aware layout, and common controls; a compact Gr* GDI+ canvas API for
  drawing, text, images, and input; console and file I/O (text, binary, random,
  whole-file helpers); directory listing, path helpers, and clipboard text.
  Pointers, heap blocks, string builders, and a simulated-3D include library
  (G3*) are also available.

Native extensions
  C++ DLLs built with G++ can extend the language without changing the
  compiler. Declare Function ... Lib "file.dll" links a DLL/import library
  directly (extern "C" prototypes are generated), and #Link adds extra native
  libraries. Scalars, S8/S16 raw pointers, typed pointers, arrays, ByRef
  parameters, and ALIAS are supported. Optional DLLs can be loaded at run time
  with BLoadLibrary/BGetProcAddress/BFreeLibrary and CallUsing. See
  examples\Extensions\ and BeBasic_AI.md section 7.
