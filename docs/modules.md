# The High-Level Modules

Audit basis: upstream `902dd5f741f7ccecc7a52d073980601f4bf300e9`, 2026-11-27.

C47's directory names describe files, not systems, and that hides what the
program actually contains. This page is the inventory of the **high-level
modules** - each named by its canonical domain term, with the structure a
maintainer needs before opening the files - so that when a module needs work,
the right references and patterns can be found instead of reinvented. The
curated links live in [references.md](references.md); the layering and
dependency evidence in [architecture.md](architecture.md) Section 2; the
file-by-file map and the key-to-screen control flow in
[codebase.md](codebase.md). This page does not restate those - where a
fact lives there, it is cited, not copied.

The headline that is easy to miss: **C47 embeds several complete language
surfaces, not one**, plus numeric, interaction, presentation and persistence
machines. Every one of them runs against the embedded constraints of a
96 KiB-RAM, small-stack STM32 target - one shared memory pool, only the file,
allocator and scheduler services DMCP provides,
recursion reachable from user input - so "best practice" for each module means
its embedded-world form, not the desktop form.

## 1. The language surfaces

Five distinct input languages, each with its own scanner or parser:

| surface | what it is, technically | components | literature term |
|---|---|---|---|
| the keystroke program language | a byte-code programming language: variable-length encoding (1-2 byte opcodes, high bit marks the second byte; typed operands - register, indirect, label/name string, type-tagged literals) | `items.h`, `defines.h:1525-1581` | bytecode / VM instruction-set design |
| - its interactive assembler | PEM records keystrokes as byte-code steps instead of running them; stepwise insert/delete | `programming/manage.c`, `items.c:716` | keystroke programming (HP-41/42 model) |
| - its disassembler | byte-code back to listing text for the editor and browser | `programming/decode.c` | disassembly / listing generation |
| - its virtual machine | fetch-decode-execute loop with a program counter (`currentStep`), GTO/XEQ/RTN, predicate-skip conditionals, and pool-allocated **activation records** | `programming/lblGtoXeq.c:984`, `nextStep.c` | interpreter main loops; activation records / call frames |
| - its symbol tables | global/local label scan (`labelList`, `programList`), named variables | `programming/manage.c:120` | symbol table management |
| the EQN formula language | infix expression entry, parsed and evaluated against the register model; feeds the solver, grapher and integrator; edited in EIM, stored in `allFormulae` | `solver/equation.c` | expression parsing and evaluation |
| the number-entry lexer | NIM tokenizes keystrokes into typed literals - integer bases, exponents, fractions, complex parts, angles - sharing one buffer with alpha entry | `bufferize.c:482` | lexing / tokenization |
| the automation DSL | the test binary embeds a **Jim Tcl interpreter**; calculator-specific commands (`readp`, `xeq`, `press`, `reg`, `snap`...) drive the machine headlessly | `dep/jimtcl`, `src/t47/dsl.c` | embedded extension languages (the Tcl model) |
| the serialization formats | line-oriented text containers for programs (`.p47`), registers and full state, with a screening pass before a program file is loaded; the full-state restore has none (Section 5.1) | `saveRestorePrograms.c`, `saveRestoreBackup.c`, `saveRestoreCalcState.c` | serialization; parse-before-commit file screening |

A sixth, smaller surface: **programmable menus** - a running program can define
the softmenu the user sees. Its record is `programmableMenu_t`
(`typeDefinitions.h:672-676`): 18 item names and 21 item parameters where the
**MSB set means XEQ and MSB clear means GTO** - the menu is literally a jump
table into the user's program.

### 1.1 Structure: the program machinery

**The store.** Programs are one contiguous byte stream in the pool, programs
separated by `END`, the whole area terminated by the two-byte `.END.`;
[codebase.md](codebase.md) Section 10 owns the byte-walk details. Every
edit or load re-derives the symbol tables by a single forward scan,
`scanLabelsAndPrograms()` (`manage.c:120`): `labelList_t` records
`{program, step, labelPointer, instructionPointer}` where **`step < 0` marks a
local label and `step > 0` a global one** (`typeDefinitions.h:683-688`), and
`programList_t` records each program's first step. The scan stops at the first
step it cannot decode - so does the step walker (`nextStep.c:151`) - which means
a corrupt byte silently truncates the visible program list rather than
erroring.

**The assembler.** PEM is not a text editor: each keystroke resolves to an
item, and in PEM the dispatcher records the item as byte-code instead of
running it (`items.c:716`, the `calcMode == CM_PEM` branch). Insert and delete
shift the byte stream and re-scan.

**The virtual machine.** `runProgram` (`lblGtoXeq.c:984`) is the
fetch-decode-execute loop: fetch at `currentStep`, widen two-byte opcodes,
execute through the same `reallyRunFunction` dispatch the keyboard uses
([architecture.md](architecture.md) Section 4), then advance by the
step's decoded length. Subroutine state is a **doubly-linked list of
pool-allocated activation records**, `subroutineLevelHeader_t`
(`typeDefinitions.h:482`): return program + step, counts of local flags and
registers (whose storage is appended directly behind the header,
`lblGtoXeq.c:170`), and next/previous level pointers. Two invariants a
maintainer needs:

- `returnProgramNumber` is signed: **negative means the return address is in
  FLASH, positive in RAM** (`typeDefinitions.h:483`).
- every `fnExecute` from a running program pushes one level
  (`lblGtoXeq.c:166`), and only the program's own RTN/END pops it, or a
  `FINISH` step, which unwinds every level and stops the run (`fnFinish`,
  `lblGtoXeq.c:321`). **An aborted nested run leaves its pushed levels
  allocated** (measured at upstream `50f4b6508`; up to the audit basis
  `fnExecute` changes only in an error call's argument list, and `fnReturn` only
  in a refresh call and in its not-in-a-subroutine branch, where no level is
  freed) - the return entries then reference the halted programs, and
  they dangle once program memory moves. A gap, not a design.

**The disassembler.** `decode.c` walks the same encoding backwards into
listing text, taking command names from the item table - so the listing is
correct exactly as far as `indexOfItems[]` is, and a parameter byte it does
not recognise ends the walk (the same truncation-on-corruption behaviour as
the scanner).

### 1.2 Structure: the EQN formula language

The parser (`equation.c`) is a **single-pass operator-precedence evaluator
with an explicit operator stack** - the shunting-yard family - reducing
through `_processOperator` (`equation.c:996`), with parenthesis and
absolute-value-bar matching and a hard operator-stack overflow check
(`equation.c:1132`). It has exactly two modes (`equation.h:14`):
`EQUATION_PARSER_MVAR` scans the formula only to build the variable menu, and
`EQUATION_PARSER_XEQ` evaluates it against the registers. Formulae live in the
pool as `formulaHeader_t` records - a block pointer and a size
(`typeDefinitions.h:525`). There is no compiled form: **every evaluation
re-parses the text**, once per solver sample or plot point.

### 1.3 Structure: the automation DSL

`t47` embeds Jim Tcl whole (`dep/jimtcl`) and registers the calculator
commands in one table (`dsl.c:1516`): state (`reg`, `var`, `flag`,
`loadst`/`savest`), programs (`readp`, `xportp`, `xeq`), input (`press`,
`nim`, `item`), capture (`snap`). Everything a script can do funnels into the
same dispatch and key paths as the keyboard - the DSL adds no second
semantics. Upstream's `res/SCRIPTS/cli_automation_examples.txt` is the usage
reference ([references.md](references.md)). One trap this repo has hit:
`var x` resolves single letters as *register* names before named variables,
so `[var x]` reads stack register X - do not use it as evidence about a named
variable `x`.

## 2. The numeric engines

| engine | what it is, technically | components | literature term |
|---|---|---|---|
| decimal arithmetic | 34-digit IEEE 754-2008 decimal floating point - the value type of the whole machine | `dep/decNumberICU` | General Decimal Arithmetic (Cowlishaw) |
| bignum integers | arbitrary-precision long integers | GMP through `longIntegerType.h` (type and accessors), `integers.c`, and `allocGmp` in `memory.c` | arbitrary-precision arithmetic |
| root finder | Brent's method with a Newton polish option | `solver/solve.c:524` | Brent's method / derivative-free root finding |
| quadrature | double-exponential (tanh-sinh) integration | `solver/integrate.c:304` | Takahasi-Mori double-exponential transformation |
| numeric differentiation | finite differences over a program or formula | `solver/differentiate.c`, `solver/finite_differences.h` | finite-difference stencils |
| summation/product | programmed series evaluation | `solver/sumprod.c`, `solver/isumprod.c` | - |
| financial solver | time-value-of-money equation solving | `solver/tvm.c` | TVM equations |
| linear algebra | real/complex matrix arithmetic, decompositions, eigenvalues (closed forms up to 3x3, then Hessenberg reduction and a shifted QR sweep, `eigenHessenbergQr`) | `mathematics/matrix.c` | numerical linear algebra |
| integer relation detection | LLL lattice reduction over exact GMP integers, behind `OPTION_ALGDEP`: `ALGDEP` finds a polynomial with integer coefficients satisfied by X, `LINDEP` an integer linear relation among the stack | `mathematics/algdep.c:530` `fnAlgdep`, `:584` `fnLindep` | LLL lattice basis reduction / integer relation algorithms |
| elementary and special functions | the scalar mathematics tree: Bessel, gamma, erf, AGM, EML (e^Y - ln X, behind `OPTION_EML`)... | `mathematics/`, `mathematics/eml.c` | special-function computation |
| extended precision | a fixed set of functions - trigonometry, logarithms, powers, roots, arithmetic - on a value held as a register triple r x r' + r'', to 1034 significant digits (the `XSDIGS` target, which `XSD` lowers) worked 37 digits wider (`xfn.c:210-216`); behind `OPTION_XFN_1000`, which no DM42 package carries | `mathematics/xfn.c` | multiple-precision floating-point arithmetic |
| statistics and fitting | accumulated sums, regression / curve fitting | `stats.c`, `curveFitting.c` | statistical computing |
| probability distributions | PDF/CDF/quantile per distribution | `distributions/` | statistical distribution algorithms |
| unit and angle conversion | conversion tables and angular-mode arithmetic | `conversionUnits.c`, `conversionAngles.c` | - |
| fractions, dates, times | exact fraction display, calendar arithmetic | `fractions.c`, `dateTime.c` | calendrical calculation |

### 2.1 Structure: the value model every engine shares

A register is a 32-bit descriptor, `registerHeader_t`
(`typeDefinitions.h:428`): a 16-bit pool block pointer, a 4-bit data type and
a 9-bit tag (angular mode, Polar bit and display exponent step, or integer base
or sign). The consequences:

- **the type system is 4 bits** - every engine dispatches on `dataType_t`
  through per-operation tables ([codebase.md](codebase.md) Section 6
  owns the data model);
- a matrix header packs rows and columns into **12 bits each**
  (`typeDefinitions.h:447`), so 4095 is the hard dimension limit;
- values are 34-digit decimal128 at rest, but the engines compute in wider
  working contexts (e.g. the solver's `ctxtSolver`, `solve.c:28`) and round once
  on store, by the user's rounding mode `RM`.

### 2.2 Structure: the re-entrant solver family

The solver-family engines take a **user program (or formula) as their
function argument** and evaluate it by re-entering the VM - programs are
first-class callables. The cycle, which is the single most bug-prone
structure in the machine:

```mermaid
flowchart LR
    S["solver() / integrate()\nsolver family engine"] -->|per sample| E["per-engine sample hook\n_executeSolver / _integratorIteration\nSTO trial value"]
    E -->|program| X["execProgram\npush activation record"]
    E -->|formula| Q["parseEquation\nre-parse and evaluate"]
    X --> V["runProgram\nfetch-decode-execute"]
    V -->|"program contains SOLVE / INT"| S
```

Because the loop closes, nesting is user input: upstream enables SOLVE(SOLVE)
and PLOT(SOLVE) where the cap allows them - the DM42n and the simulator; the
DM42's cap of 1 refuses every engine inside another. The engines share the
bookkeeping counter `currentSolverNestingDepth` and the FLAG_SOLVING/FLAG_INTING
flag dance on entry and exit (`integrate.c:1656-1657`, `solve.c:600-601`),
progress display runs only at depth 1 (`solve.c:435`), and one shared counter
caps PLOT, INT and SOLVE
together, stopping a self-referential nest from overflowing the C stack
(`defines.h`, `MAX_ENGINE_NESTING_DEPTH`; the escape analysis and the stack-budget
question live in [references.md](references.md), "Recursion guards on
an embedded C stack"). The grapher takes one engine level for the whole sweep
(`graph.c:2928`) and PLOT is refused at any nonzero depth (`graph.c:2756`), so
the per-pixel evaluation in `execute_rpn_function` (`graph.c:54`), which runs
the program through `execProgram` (`:82`), is inside the cap. **Sum/product is outside it**: `sumprod.c` and `isumprod.c` touch
neither the counter nor `engineNestingRefused`, so a program that sums itself
recurses until the C stack dies - a gap, not a design, and the one probe
`run-nestcheck.sh` reports as a crash.

## 3. The interaction machine

| module | what it is, technically | components |
|---|---|---|
| keyboard driver | the key buffer, key matrix to key code, shift planes (f/g), long-press and repeat timing | `hal/keys.h` (the DMCP key buffer API; the simulator's is `src/c47-gtk/hal/keys.c`), `c47.c:963` `mainLoop`, `keyboard.c`, `c47.c:456` `convertKeyCode`, `c47Extensions/keyboardTweak.c` |
| key assignment | user remapping of keys to items (ASN), with its browser; behind `OPTION_XFN_1000`, `XFNKEYS` copies the XFN keyset template into the user keys and sets USER (`config.c:2580-2590`) | `assign.c`, `browsers/asnBrowser.c` |
| operand entry | TAM - the state machine that collects an instruction's operand (register, digit, name, indirect) after the key | `ui/tam.c`, `bufferize.c`, `tamState_t` |
| the modal editors | AIM (alpha), NIM (number), MIM (matrix), EIM (equation), PEM (program) - five modal input surfaces over one buffer | `bufferize.c`, `ui/matrixEditor.c`, `programming/`, `calcMode.c` |
| program-user dialogue | INPUT (prompt for a variable mid-program), PAUSE, key polling | `programming/input.c`, `timer.c` |
| undo | pre-operation state snapshot and rollback | `stack.c`, `saveRestoreCalcState.c` |

### 3.1 Structure

**TAM** is an explicit state machine in one struct, `tamState_t`
(`typeDefinitions.h:702`): the pending `function`, digit accumulator
(`digitsSoFar`, `value`), the `[min, max]` range the operand is clamped to,
and mode bits for alpha, dot, colon and **indirection** (`value0` keeps the
pre-indirection value). The documented invariant: **`tam.mode` non-zero is
the definition of "TAM is active"** - test that, not `calcMode`.

**One buffer, five editors.** All modal entry shares `aimBuffer`
([architecture.md](architecture.md) Section 2.1 owns that fusion and
its cost); `addItemToBuffer` (`bufferize.c:482`) routes by mode. The key-to-
screen control flow, including where assignments and shift planes resolve, is
[codebase.md](codebase.md) Section 10 - user key assignments live in
the config as `kbd_usr[37]` (`typeDefinitions.h:344` block), one entry per
physical key.

**R/S and EXIT double as the computation interrupt**: `exitKeyWaiting()`
(`c47Extensions/addons.c:1003`) is polled inside the solver, integrator,
grapher and other long loops. State the limit: the abort is only as responsive
as the polling points, so an interrupt landing between two of them waits for the
next one.

## 4. The presentation machine

| module | what it is, technically | components |
|---|---|---|
| screen compositor | the LCD frame buffer, damage-driven refresh, the register lines | `screen.c:6403` `refreshScreen` |
| status bar | mode annunciators on a timer cadence | `statusBar.c` |
| number formatter | value to glyph string: FIX/SCI/ENG, grouping, fractions, bases, rounded by the display rounding mode (`displayRoundingMode`) | `display.c:340` |
| font and glyph engine | four bitmap fonts (standard, numeric, numeric bold, tiny), glyph lookup by codepoint, multi-byte strings | `fonts.c`, `charString.c`, `rasterFontsData.c` (generated by `ttf2RasterFonts`) |
| softmenu and catalog system | the menu stack, sorted catalogs of every item, dynamic menus | `softmenus.c`, `softmenuCatalogs.h` (generated by `generateCatalogs`) |
| browsers | full-screen viewers for registers, flags, fonts and assignments | `browsers/` |
| grapher rendering | function/stat plot rasterization into the same frame buffer | `solver/graph.c`, `plotstat.c`, `c47Extensions/graphs.c`, `c47Extensions/graphText.c` |

### 4.1 Structure

The screen is a fixed 400x240 frame buffer (`defines.h:1632-1633`), shared by the
register lines, the softmenus, the browsers and the grapher - there is no
layering or clipping system; whoever draws last owns the pixels, and
`refreshScreen` recomposes by redrawing regions. Text is drawn from four
`font_t` bitmap fonts (`c47.h:279`); glyph lookup is a binary search on
codepoint with **no id fallback, so a miss is always a miss**
(`fonts.c:40`) - the multi-byte string encoding it serves is owned by
`charString.c`.

Menus are two parallel structures (`typeDefinitions.h:546`, `:565`): static
`softmenu_t` entries - where **`menuItem` is always negative** and `numItems`
must be a multiple of 6, one softkey row - and a `softmenuStack_t` of open
menus recording the scroll position (`firstItem`) and the calc mode that
opened each level. The catalogs are generated at build time into
`softmenuCatalogs.h` in the build directory and must stay sorted; the testSuite checks
that ordering on startup.

CI asserts the screen in two ways. `graphs_cov.txt` and `nested_cov.txt` pin a
SHA-256 of each SNAP bitmap ([testing.md](testing.md)). The corpus also
pins the **text** the formatter, a stack line, the matrix editor and the printer
produce - the `DSX`, `DLX`, `DVX`-`DVT`, `MEC` and `PRX` out-checks in
`checkExpectedOutParameter` (`src/testSuite/testSuite.c`). No check reads pixels
outside the grapher: glyph rendering, the status bar, the softmenus and the
browsers are untested - a gap, not a design.

## 5. The persistence machine

| module | what it is, technically | components |
|---|---|---|
| full-state save/restore | the whole RAM image as a text file (`backup.cfg` and named state files) | `saveRestoreBackup.c`, `saveRestoreCalcState.c` |
| program files | export/import of single programs (`.p47`) | `saveRestorePrograms.c` |
| register and flag import/export | registers, named variables and global, local and system flags to `.d47` text files (`EXPreg`, `EXPFLn`, `IMPORTr`; upstream format note AN0025) | `saveRestoreCalcState.c` |
| text output | stack and register rows as TSV, the clipboard | `c47Extensions/textfiles.c` |
| printing | HP 82240-style IR printer byte stream; on the GTK simulator `src/c47-gtk/hal/printerWindow.c` decodes it into a print-out window | `printing/`, `src/c47-gtk/hal/printerWindow.c` |

### 5.1 Structure

The formats are line-oriented text: a keyword line, a value line, then
payload (one byte per line for programs). The program loader is the model
citizen: it **screens the whole file before reserving a single block**
(`_programFileRefused`, `saveRestorePrograms.c:185`, applied at `:798`), so a
refusal needs no rollback - the LangSec recognize-before-process shape
([references.md](references.md)). The full-state restore path is not:
`restoreCalc` reads the RAM image back unscreened
(`saveRestoreBackup.c:893`) and bounds only a few scalar settings
(`saveRestoreBackup.c:1096`, `:1165`, `:1361-1362`), trusting the file to be
well-formed - a gap, not a design, and the reason the harness fuzzes that path
([ci.md](ci.md)).

## 6. How to use this page

When a module needs a fix, a redesign, or a review, search its **literature
term** first - each of these is a decades-deep domain with settled embedded
patterns (dispatch techniques for the VM, screened two-pass loading for the
serializers, single-stack recursion budgets for the re-entrant engines,
damage-tracking for the compositor). [references.md](references.md)
carries the vetted starting points: the embedded-world pattern references
(coding standards, MCU-budget language VMs, LangSec input screening,
event-driven state machines, GUI draw pipelines, key debouncing, real-time
allocators), interpreters and embedded scripting, calculator-heritage
behavioural references, decimal/bignum arithmetic, and the
numerical-algorithms canon. What it does not yet carry, add there - one
owner per fact: this page names the modules, 08 holds the links.
