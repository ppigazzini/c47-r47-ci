# C47 Architecture

Audit basis: upstream `902dd5f741f7ccecc7a52d073980601f4bf300e9`, 2026-11-27.

A measured architecture analysis of the upstream C47 calculator application:
what shape the code is in, why, and what that costs anyone changing it.

Read this before proposing any structural change. Read
[codebase.md](codebase.md) instead if you only need to find your way around
the tree.

## What this page does not cover

This page and [codebase.md](codebase.md) both describe the god header, the
item table and the HAL, and they are not saying the same thing about them: this
page owns what those structures **cost**, 01 owns what they **are** and where
they live. The build divides the same way: 03 owns how to run it, s7 owns what
its configuration axis costs. Anything below is someone else's, and is not
re-derived here.

| subject | owner |
|---|---|
| where a thing lives, the register file, the memory model, control flow | [codebase.md](codebase.md) |
| the `make` targets, the Meson graph, the generators, packaging | [build.md](build.md) |
| the corpus, the drivers, how to write a test | [testing.md](testing.md) |
| the detectors and the false-pass catalogue | [debugging.md](debugging.md) |
| the lanes, the baselines, what CI gates | [ci.md](ci.md) |
| what a term means | [glossary.md](glossary.md) |

Subject: `https://gitlab.com/rpncalculators/c43.git` (the repository keeps the
older `c43` name; the application it builds is C47). The audit basis above is
the commit behind every figure measured from git
objects. The `nm` link-graph metrics come from a full object build of that same
commit (`make simc47`, then `tooling/linkgraph.py`), so s9.2's headline and
s12's before-column are one measurement. The method for each figure is stated with it, and every
load-bearing claim is indexed in Annex C. Line counts are blob lines, not SLOC:
an upper bound, used for relative scale only.

## Read this before quoting a number

**Sections 1 to 9 and Annex A are measured fact.** Sections 10, 11 and 12 are
**assessment and an unadopted proposal** - see the warning before Section 10.

**The structural conclusions hold; the fine-grained counts drift with upstream.**
Measured at the audit basis:

| figure | value |
|---|---|
| `c47.h` lines / `#include`s | 684 / 134 |
| `.c` files including `c47.h` | 232 of 233 |
| `LAST_ITEM` | 3536 |
| `extern` declarations in `c47.h` | 365 |
| `DMCP_BUILD` uses / files | 277 / 32 |
| `EXTRA_INFO_ON_CALC_ERROR` uses / files | 1864 / 177 |
| headers in `src/c47` | 248 |
| `PC_BUILD` uses | 696 |
| `#if`/`#ifdef`/`#ifndef`/`#elif` | 2923 |
| `src` `.c`/`.h` files / lines | 536 / 208791 |
| DMCP / DMCP5 hal adapters | 4 each |
| commits | 16752 |
| `OPTION_*` names in `defines.h` / sites elsewhere | 67 / 1168 in 113 files |
| `OPTION_*` defined: sim, DM42 pkg 1-4, DM42n | 65, 50/41/36/28, 64 |
| `savedspace()` lines / `case` labels | 290 / 220 |

The conclusions do not move - one god header, one large single cycle, a
preprocessor-based portability layer, one feature profile per shipped
configuration - but **re-measure before quoting any specific count**; that is
what the counts are for. Annex A gives the method for
each. The quick ones:

```bash
cd <c43-clone>
grep -c '^\s*#include' src/c47/c47.h
grep -rl '#include "c47.h"' src/c47 --include=*.c | wc -l
grep -rho '\bPC_BUILD\b' src/c47 --include=*.c --include=*.h | wc -l
```

The `nm` link-graph metrics in Section 9 and Annex A need a full object build.
The edge count, the SCC size and CCD/ACD/NCCD are re-derived at the audit basis
with [`tooling/linkgraph.py`](https://github.com/ppigazzini/c47-r47-ci/blob/main/scripts/test/tooling/linkgraph.py). The per-file
degree tables in s9.3 are not, and are older: they count function edges only,
where `linkgraph.py` counts every symbol edge including a read of a global, so
the two are not the same graph and the tool does not reproduce them. Re-run the
Annex A method against a fresh build before quoting any of these: they move with
any change to who calls whom.

This document describes the upstream product. It is not a plan of record for it.

## 1. The product

A high-precision RPN scientific calculator descended from WP43, targeting the
SwissMicros DM42 family. One library, several targets.

Repository: 16752 commits since 2018-12-23, 44 contributors (`git shortlog -sn`),
of whom the top five account for 13175 -- a small-core project with a long tail.

| target | what it is |
|---|---|
| `c47`, `r47` | GTK 3 desktop simulator (two keyboard layouts) |
| `C47.elf`, `C47_pre.elf`, `R47.elf`, `R47_pre.elf` | DM42 (DMCP) firmware |
| `generateConstants`, `generateCatalogs`, `generateTestPgms`, `ttf2RasterFonts`, `forcecrc32` | build-time generators |

Plus two harnesses: `src/testSuite` (the behavioural corpus runner) and `src/t47`
(a Jim/Tcl scripting DSL).

meson is the build; the 62-target `Makefile` wraps `meson setup` / `ninja`. 15
`meson.build` files. Dependencies are explicit: `dep/decNumberICU` vendored,
`dep/jimtcl` + `dep/DMCP_SDK` + `dep/DMCP5_SDK` as submodules, GMP via
`subprojects/gmp-6.2.1.wrap`, GTK 3 and FreeType from the system.

## 2. Repository map

```
  961 src        328 res       787 docs       38 dep
  168 tools        5 subprojects
```

`src` .c/.h only: 536 files / 208791 lines.

```
  area                             files    lines
  src/c47/(root)                      81    79145   <- 44% of the library
  src/c47/mathematics                263    52026
  src/c47/solver                      18    11590
  src/c47-gtk                         12     9959
  src/c47/c47Extensions               19     9864
  src/testSuite                        8     9283
  src/c47/programming                 17     7689
  src/c47/distributions               33     6824
  src/generateTestPgms                 1     4245
  src/t47                             14     4129
  src/c47/ui                           6     4097
  src/c47/printing                     4     3463
  src/generateConstants                1     1195
  src/c47/logicalOps                  23     1080
  src/c47/browsers                     9     1048
  src/c47-dmcp5                        8      706
  src/c47-dmcp                         8      688
  src/c47/hal                          6      677
  src/ttf2RasterFonts                  2      541
  src/c47/core                         2      396
  src/generateCatalogs                 1      146
```

The library `src/c47` is 481 files / 177899 lines, of which 233 are `.c` (232
compiled).

425 of the 961 `src` files are not `.c`/`.h`: 382 `.txt` (mostly the corpus), 14
`.xlsx`, 11 `meson.build`, 4 `.py`, and assorted `.rc`/`.md`/`.ld`/`.in`.

Three directory names do not describe their contents:

- **`core/` is 396 lines**: `freeList.c` (330) + `freeList.h` (66). An allocator,
  not a core.
- **`ui/` is 6 files**: `matrixEditor.c` (2459), `tam.c` (1412), `tone.c` (30) and
  headers. The user interface -- `screen.c` (7232), `display.c` (4453),
  `keyboard.c` (4827), `softmenus.c` (4714), `statusBar.c` (1159) -- is in the
  root.
- **`hal/` is 6 headers and zero `.c`**. That one is deliberate (s5).

`mathematics/`, `solver/`, `distributions/`, `logicalOps/`, `programming/`,
`browsers/` and `printing/` are cohesive. The remaining 44% of the library lives
in an 81-file flat root with no subdirectory for display, input, persistence or
state, though each exists as a concept and each has several files.

```
  7232 screen.c        2773 defines.h       1590 stringFuncs.c
  5550 items.c         2683 registers.c     1506 assign.c
  4827 keyboard.c      2645 config.c        1426 curveFitting.c
  4714 softmenus.c     2644 registerValueConversions.c
  4453 display.c       2188 plotstat.c      1347 c47.c
  3725 items.h         1686 saveRestoreBackup.c
  3620 saveRestoreCalcState.c              1335 charString.c
  3253 bufferize.c
```

`src/index spreadsheet/` (16 files, a space in the directory name) holds the
design source of truth for keyboard layouts, CONFIG defaults, unit conversions and
item indices as binary `.xlsx`. Two of the filenames carry their own staleness
warning: `items4_108.13.04 (way out of date).xlsx`, `HOME Menu_(doubtful to be
accurate but keep it).xlsx`.

A spreadsheet is also a build input, but not one of these: CI clones and builds
`xlsxio` from source to convert `res/fonts/sortingOrder.xlsx` to CSV
(`.gitlab-ci.yml:140-141`). The files under `src/index spreadsheet/` are design
source consumed by hand, which is why `items.c:1922` records that the item table
was "generated (manually)".

## 2.1 The logical components

The directories do not name the components, so this table does. Levels are what
the dependency evidence supports, not a plan: a component calls downward freely,
and every upward call is one of the violations catalogued in Section 8.3.

| L | component | owns | entry point |
|---|---|---|---|
| 0 | platform | nothing; six headers | `hal/io.h`, `hal/lcd.h`, `hal/keys.h` |
| 1 | block allocator | `ram`, `freeMemoryRegions[]` | `memory.c:76` `allocC47Blocks` |
| 2 | primitives | glyphs, string and real helpers | `charString.c`, `realType.c`, `fonts.c`, `sort.c` |
| 3 | error signalling | `lastErrorCode`, `errorMessageRegisterLine` | `error.c:291` `displayCalcErrorMessage` |
| 4 | register and variable store | `globalRegister[]`, `allNamedVariables` | `registers.c:252` `getRegisterDataPointer` |
| 4 | stack and undo | undo snapshot, lift semantics | `stack.c:21` `liftStack` |
| 5 | types and conversions | `shortIntegerMask`, `denMax` | `registerValueConversions.c` |
| 6 | mathematics | the four type-dispatch tables | `mathematics/addition.c:10` |
| 7 | derived numerics | statistical sums, unit tables | `stats.c`, `conversionUnits.c` |
| 8 | program store | program memory, `labelList`, `programList` | `programming/manage.c:120` `scanLabelsAndPrograms` |
| 9 | value formatting | `displayFormat*`, grouping | `display.c:340` `real34ToDisplayString` |
| 10 | screen rendering | `lcd_buffer`, cursor, status bar | `screen.c:6403` `refreshScreen` |
| 11 | dispatch and input | `indexOfItems[]`, `calcMode`, `tam` | `items.c:239` `reallyRunFunction` |
| 11 | program execution | subroutine frames, local flags | `lblGtoXeq.c:801` `executeOneStep` |
| 11 | solvers and equations | `currentSolver*`, `allFormulae` | `solver/solve.c:70` `fnSolve` |
| 12 | application | file formats, config | `saveRestoreBackup.c:246` `saveCalc` |

Levels 9 to 11 are one block in practice, not three. `display.c` and `screen.c`
are mutually recursive (`display.c:4396` against `screen.c:2236`), as are
`screen.c` and `softmenus.c`, and `screen.c` and `items.c`. They are listed
apart because that is the shape a split would take, not because the split exists.

**Three components are fused in the source, and each fusion is a finding.**

- **Number entry and alpha entry are one component.** They share a buffer, and
  `c47.c:127` says so: `char *aimBuffer; // aimBuffer is also used for NIM`.
  `addItemToBuffer` routes AIM, TAM, NIM and MIM from one if/else chain
  (`bufferize.c:482`).
- **The matrix type and the matrix editor are one component.**
  `mathematics/matrix.h:230-232` declares `showMatrixEditor`, `mimEnter` and
  `mimAddNumber`, all implemented in `ui/matrixEditor.c`. A maths header exports
  a user interface.
- **Statistics and plotting have no seam.** `plotstat.c` reads the statistics
  matrix, computes screen coordinates and draws the regression line in the same
  file.

**Why the components have to be inferred rather than read off.** `src/c47/c47.c`
defines **four** functions - `convertKeyCode` (`c47.c:456`) and `program_main`
(`c47.c:635`, the DMCP entry), compiled for DMCP only, and `processKeyCode`
(`c47.c:830`) and `mainLoop` (`c47.c:963`), the key loop the DMCP firmware and
the GTK simulator both run - and everything else in its 1347 lines is global
variable definitions for every component in the system, declared through the
365 `extern`s in `c47.h`. There is almost no file-private
state anywhere, so a component owns its globals by convention only - nothing
enforces it. That is the root cause of the coupling this page measures, and it
is why "which module owns this variable" is a question the compiler cannot
answer.

## 2.2 What the layers add up to

Section 2.1 layers the code; this paragraph names what the layers *are*,
because the directory names hide it. **C47 is not a fixed-function calculator:
it is a programmable machine in the HP-41/42 lineage that embeds several
complete language surfaces - a byte-code program language with its own
assembler, disassembler and virtual machine; an infix formula language; a
number-entry lexer; an embedded Tcl automation DSL; and text serialization
formats - alongside a portfolio of numeric engines**, all sharing a 96 KiB-RAM
embedded target. The full module inventory, with each engine named by its
canonical domain term and mapped to the literature that studies it, is
[modules.md](modules.md); the curated references themselves live in
[references.md](references.md).

Two consequences belong here, with the dependency evidence:

- **The VM is re-entrant by design and by feature.** A solved program may
  itself contain SOLVE; an integrand may contain INT. `engineNestingDepth` caps
  the total at `MAX_ENGINE_NESTING_DEPTH` (`defines.h`: 1 on `OLD_HW`, 3 on
  `NEW_HW`, 4 on a host build), and `PLOT_NESTING_ALLOWED` refuses any engine
  inside a plot on `OLD_HW`. Recursion through the engines is therefore *user
  input*, and the C-stack discipline in
  [references.md](references.md) ("Recursion guards on an embedded C
  stack") is load-bearing, not theoretical.
- **Every engine shares one arena.** Programs, registers, matrices, subroutine
  frames and menus all live in the single `ram` pool of Section 3's global
  state, which is why an overrun in any one engine can surface as corruption
  in another (the pool-overrun blindness catalogued in
  [debugging.md](debugging.md)).

## 3. The god header and the global state

- `src/c47/c47.h`: **684 lines, 134 `#include` directives.**
- **Every compiled library file includes it**: 232 of the 233 `.c` under
  `src/c47`; the one that does not, `reservedRegisterLookupGenerator.c`, is not in
  `src/c47/meson.build`. The real figure is 232 of 232.
- For most of those files it is the only project header they include:

```
  232 c47.h        3 version.h        1 softmenuCatalogs.h        1 reservedRegisterLookup.h
```

- `c47.h` carries **365 `extern` declarations; 32 are `const`** - the four
  arithmetic dispatch tables `addition`, `subtraction`, `multiplication` and
  `division`, `indexOfItems`, the fonts, the keyboard maps and other fixed data -
  and **333 are mutable globals**. The counts are declaration lines; a few lines
  declare more than one name.

The library has exactly one module boundary and it encloses the whole library.
Every translation unit sees every declaration. Consequences:

1. **No encapsulation exists to violate.** Any function in any file may read or
   write any of the 333 globals. Who mutates `calcMode`, `lastFunc` or
   `systemFlags` is answerable only by repository-wide grep.
2. **Every header edit rebuilds the library.** `defines.h` takes 291 commits a
   year (s8); each invalidates all 232 TUs.
3. **Unit-test isolation is impossible by construction.** A leaf function's header
   drags in `c47.h`, which links the world. The end-to-end test strategy (s8) is a
   rational response to this, not an oversight.
4. **No layering is compiler-checkable.** `mathematics/` may call `screen.c` and
   nothing stops it. It does (s9.3).

`c47.h` is not a public API header. It is a bundle: 134 includes so nobody has to
decide which one they need. That is a real ergonomic benefit purchased with the
entire dependency structure of the project.

## 4. Dispatch: the item table

`item_t` (`typeDefinitions.h:623-635`):

```c
  typedef struct {
    void     (*func)(uint16_t);  ///< Function called to execute the item
    uint16_t param;
    char     itemCatalogName [16];
    char     itemSoftmenuName[16];
    uint16_t tamMinMax;
    uint16_t status;             ///< Catalog, stack lift status and undo status
  } item_t;
```

`indexOfItems[]` (`items.c:1920-5550`) is indexed by item number. `LAST_ITEM` is
3536 (`items.h:3665`), so the table has **3537 slots**. 3241 rows are
brace-initialised at source level; 3537 carry an index comment, `/* N */` or, on
two rows, `/* N-*/`.

Every command is a row: a function pointer, a parameter, catalogue and menu names,
a TAM argument range, status bits. Keys, menus, catalogues, programs and the
corpus all address commands by item number.

**This is a good architecture.** One table is the single source of truth for the
command set; adding a command is a row plus a function; `softmenus.c` never names
a maths function, it names item numbers.

Three costs follow:

- It is why `items.c`, `softmenus.c` and `defines.h` are the three hottest files
  and `items.h` is in the top six (s8): item numbers are `#define`s, so every
  new command touches `items.c`, `items.h` and `defines.h`. Merge contention
  there is structural.
`tamMinMax` is two fields in one `uint16_t`: the minimum in the top 2 bits, the
maximum in the low 14 (`TAM_MAX_BITS` and `TAM_MAX_MASK`, `defines.h:1219-1220`).
The invariant it states is that **a command runs only with a parameter inside
that range**, and the range is a property of the item, not of whoever supplies
the parameter. Four suppliers read it, and they are not the same code:
keyboard entry, where `tamEnterMode` loads the range (`tam.c:1154-1155`) and
`_tamProcessInput` holds the typed number to it (`tam.c:262-263`), the two
indirect paths `_executeOp` reaches through `indirectAddressing`
(`lblGtoXeq.c:356`, `:372`), and the t47 DSL (`value.c:233`). The fifth
supplier - the parameter byte in a program step - is read by `_executeOp`'s own
`PARAM_NUMBER_8` arm (`lblGtoXeq.c:454`), which at this page's audit basis
enforces the maximum only. That is a **gap, not a design**: a step reaching a
command below its declared minimum is exactly what an imported `.p47` can carry,
because the loader's screening pass checks opcodes and label names and no
parameter range (see [codebase.md](codebase.md) Section 7). 24 rows
declare a minimum above zero; `KEY` is the one whose handler indexes an array
with it.

- `item_t` carries four concerns: execution (`func`, `param`), presentation (two
  16-byte names), input validation (`tamMinMax`) and semantics (`status` packs
  catalogue + stack-lift + undo). The cleaner shape survives as a comment above it
  (`//uint16_t tamMin; //uint8_t stackLiftStatus; ...`); the fields are packed to
  save DM42 flash. The packing is undocumented at the type and spread across
  `CAT_*`, `SLS_*`, `US_*`, `EIM_*`, `PTP_*`, `HG_*` in `defines.h`.
- **`func` is a function pointer, so linking the table links the calculator.** This
  is the dominant structural fact of the codebase (s9).

### 4.1 The 946 stubs

`items.c` is 5550 lines:

```
  3631  the table literal    (65%)
   951  generator stubs      (17%)
   968  actual code          (17%)
```

`items.c:778-1728`:

```c
  #if defined(GENERATE_CATALOGS) || defined(GENERATE_TESTPGMS)
      void fnAsnViewer  (uint16_t unusedButMandatoryParameter) {}
      void fnLnBeta     (uint16_t unusedButMandatoryParameter) {}
      ... x946
  #endif
```

`src/generateCatalogs/meson.build:4` passes `-DGENERATE_CATALOGS`.

The generators need only the table's DATA -- names, params, status -- to emit
catalogues. Because `item_t` holds a function pointer, linking the data drags in
every command implementation, which drags in the calculator. With no component
boundary there is no way to link the table alone, so every command is defined as
an empty stub. **951 dead lines, 17% of the hottest file in the repository, exist
to satisfy a linker.**

## 5. The HAL

`src/c47/hal/` is 6 headers and no implementation:

```
  audio.h 119  gui.h 26  io.h 226  keys.h 122  lcd.h 154  print_ir.h 30      (677 lines)
```

Four adapter sets implement them:

```
  src/c47-gtk/hal/    audio.c gui.c io.c keys.c lcd.c print_ir.c printerWindow.c
  src/testSuite/hal/  audio.c gui.c io.c keys.c lcd.c print_ir.c
  src/c47-dmcp/hal/   audio.c console.c io.c print_ir.c
  src/c47-dmcp5/hal/  audio.c console.c io.c print_ir.c
```

`printerWindow.c` implements no HAL header: it is the GTK `print_ir.c` adapter's
HP 82240B paper window.

The library calls the contract rather than the platform: `saveRestoreCalcState.c`,
`saveRestorePrograms.c` and `saveRestoreBackup.c` call `ioFileOpen`, defined only
in the four adapters. The key loop does the same: `mainLoop` (`c47.c:963`) waits
in `sys_sleep`, pops keys with `key_pop` and arms `sys_timer_start`, the DMCP calls
`hal/keys.h` declares, so the firmware and the simulator run one loop.

**This is the best-designed part of the codebase and it is what makes the project
testable.** `src/testSuite` runs the whole calculator with no window, no GTK main
loop and no hardware: its `hal/gui.c` is four empty stubs, its `hal/lcd.c`
renders to a buffer, and its `hal/keys.c` is a key buffer that is always empty.

**The key-press-to-screen path runs through the HAL on both ends.** On the
simulator the calculator runs on a thread of its own (`src/c47-gtk/hal/gui.c:36`)
and GTK on the main thread. A click or a PC key is pushed into the key buffer
`src/c47-gtk/hal/keys.c` keeps; `mainLoop` pops it and `processKeyCode`
(`c47.c:830`) hands it to `btnPressed` / `btnReleased` in `keyboard.c`, which
reach `runFunction`. A PC key, or a click that picks a shift, travels as a host
event: a key code from `KEY_HOST_EVENT_FIRST` (100) up, which `processKeyCode`
hands to `keyDispatchHostEvent`. On the way out the library draws into
`lcd_buffer`, and the adapter's `lcd_refresh` writes each dirty line through
`LCD_write_line`, which queues the repaint on the GTK thread
(`src/c47-gtk/hal/lcd.c:100`), where `drawScreen` (`src/c47-gtk/hal/lcd.c:105`)
paints it. The t47 DSL runs no main loop: it pushes a key and calls
`keyDispatchNow`, which drains the buffer through `processKeyCode`.

Four qualifications:

**5.1 The contract is the DM42 vendor's API.** `hal/lcd.h:20-22`:

```c
  // lcd_fill_rect from dmcp.h
  // lcd_refresh   from dmcp.h
  // LCD_write_line from dmcp.h
```

`hal/keys.h` is the same contract for input: its header points at the DMCP
interface specification, and it declares DMCP's own `key_push`, `key_pop`,
`sys_sleep`, `sys_timer_*` and `calc_state` bits for every target but DMCP. On
DMCP the SDK provides all of these, so no `lcd` or `keys` adapter exists there
(hence 4 adapter files, against the 6 HAL adapters on GTK and on testSuite). On
GTK and testSuite an adapter emulates the DM42. The dependency is inverted from
the textbook shape: rather than the library defining a neutral port each
platform implements, the library uses SwissMicros' API as its port, and every
non-DMCP target pays to emulate it.
Porting to a new device means implementing `dmcp.h`.

**5.2 Three of six headers are preprocessor forks, not interfaces.**
`grep -c DMCP_BUILD`: `gui.h` 3, `keys.h` 3, `lcd.h` 5, others 0. `hal/lcd.h`
declares the three pixel primitives as functions on DMCP, defined once in
`screen.c` (`screen.c:72-84`), and as `static inline` wrappers everywhere else.
`hal/keys.h` declares the key buffer everywhere but DMCP, and on DMCP only three
inline shims over the SDK (`keyPopForMainLoop`, `keyIsHostEvent`,
`keyDispatchHostEvent`). `hal/gui.h` compiles the contract away on DMCP:

```c
  #if defined(DMCP_BUILD) || (SIMULATOR_ON_SCREEN_KEYBOARD == 0)
    #define calcModeNormalGui()
  #else
    void calcModeNormalGui (void);
  #endif
```

An interface whose shape changes per target is a compile-time fork. The adapter
cannot be swapped or mocked without recompiling the library.

**5.3 The HAL leaks GDK into the library.** `hal/keys.h:115` declares
`void keyPushPcEvent(const GdkEventKey *event, bool_t press)` in the branch every
non-DMCP target compiles. Three library files name a GTK or GDK type
(`git grep -lE 'gboolean|gpointer|G[dt]k[A-Z]|cairo_t|gtk/gtk\.h|gdk/gdk\.h' -- src/c47`
lists a fourth, `timer.c`, whose one match is a commented-out line,
`timer.c:286`):

```
  c47.h               #include <gtk/gtk.h> and <gdk/gdk.h> at 4 sites (c47.h:40,139,170,190)
                      extern GtkWidget *screen, *frmCalc;            (c47.h:224-225)
  typeDefinitions.h   GtkWidget *keyImage[4];                        (typeDefinitions.h:866)
  hal/keys.h          const GdkEventKey *event                       (hal/keys.h:115)
```

All three are declarations. What a library object calls is glib alone: `nm -u`
over the simulator's 232 `.._c47_*.o` objects finds `g_get_real_time` in
`timer.c` (`timer.c:253`) and `g_get_monotonic_time` in
`c47Extensions/graphText.c`, and nothing from GTK, GDK or cairo. The GTK
callbacks live in `src/c47-gtk/`: `drawScreen` in `src/c47-gtk/hal/lcd.c:105`,
while `refreshLcd` (`screen.c:570`) and `refreshTimer` (`timer.c:82`) are plain
`void` functions `mainLoop` calls, on the firmware and the simulator alike. The
HAL covers file I/O, audio, printing, the LCD primitives, and the key buffer,
sleep and timers; the event loop is the library's own `mainLoop` and the drawing
surface is the adapter's. The library is nonetheless a preprocessor-multiplexed
superset of all platforms that also has a HAL (s6), and a GTK header is part of
its compile.

**5.4 The testSuite is display-less, and GTK-less only at link time.**
`src/testSuite/meson.build:15` lists `gtk_dep`, and the harness needs GTK's
headers to compile: `c47.h` includes `<gtk/gtk.h>` on every `PC_BUILD`, and
`hal/keys.h` names `GdkEventKey`. It does not link GTK: the link line passes
`libgtk-3.so` under `-Wl,--as-needed`, no testSuite object references a GTK,
GDK or cairo symbol, and `readelf -d` on the built `testSuite` lists `libglib-2.0`,
`libgmp`, `libm` and `libc` as its only `NEEDED` libraries. `testSuite.c:51`
defines `GtkWidget *screen;`, which no library object of that build
references. The rent 5.3 charges is a compile dependency on GTK headers and a
link dependency on glib, paid by the one target whose purpose is not to have a
GUI.

## 6. Portability is `#if`, not the HAL

Measured over `src/c47`:

```
  #if / #ifdef / #ifndef / #elif directives        2923      (~1 per 61 lines)
  PC_BUILD                     696 uses in  56 files
  DMCP_BUILD                   277 uses in  32 files
    -> union 63 distinct files; 25 contain BOTH
  EXTRA_INFO_ON_CALC_ERROR    1864 uses in 177 files   (37% of the library)
  TESTSUITE_BUILD               47 uses in  15 files
  SIMULATOR_ON_SCREEN_KEYBOARD  10 uses in   2 files
  HARDWARE_MODEL                18 uses in   4 files
```

`PC_BUILD` + `DMCP_BUILD` = 973 conditionals across 63 files, against a 677-line
HAL. That is the real portability layer. The 25 dual-branch files are where a
reader must hold two targets at once.

`EXTRA_INFO_ON_CALC_ERROR` is a different mechanism: it gates verbose error
strings so the DM42 firmware fits in flash. It is a flash-budget switch expressed
as preprocessor noise in 37% of the source files.

Only one branch is compiled at a time, so the other is never type-checked by that
build. CI compiling every target (s8) is the correct mitigation and is
load-bearing.

## 7. The build system: one tree, several calculators

[build.md](build.md) owns the targets and how to run them, and
[codebase.md](codebase.md) Section 4 owns the generator DAG. What is here
is what the build's shape costs: **the tree does not build one program**, the
switch choosing which program it builds is nested inside the switch choosing the
platform, and the generated code is shared across both.

### 7.1 Three switches choose the calculator

| switch | values | where |
|---|---|---|
| `CALCMODEL` | `USER_C47`, `USER_R47` | `defines.h:35`; read at 42 sites in 10 files |
| the platform | `PC_BUILD`; `DMCP_BUILD`; `DMCP_BUILD` + `NEW_HW` | `meson.build:12,44` |
| `DMCP_PACKAGE` | 1 to 4 | `Makefile:24`, `meson.build:46-49`, ladder at `defines.h:162-169` |

The third changes the calculator most. `defines.h` declares **67 `OPTION_*`
names**, read at 1168 further sites in 113 files, and each package `#define`s and
`#undef`s a subset. 51 are declared in the block at its top; the other 16 are
one gate per distribution file, `OPTION_DIST_NORML` to `OPTION_DIST_UNFM`,
defined below the package blocks from the four group switches and taken back out
by the dependency rules that follow them. Measured at the audit basis:

| configuration | `OPTION_*` defined |
|---|---|
| simulator (`PC_BUILD`), and `TESTSUITE_BUILD` | 65, identical to each other |
| DM42 package 1 / 2 / 3 / 4 | 50 / 41 / 36 / 28 |
| DM42n, DM32 (`NEW_HW`) | 64 |

```bash
echo '#include "defines.h"' | gcc -E -dM -Isrc/c47 -DPC_BUILD -DLINUX -DOS64BIT -x c - | grep -c '^#define OPTION_'
echo '#include "defines.h"' | gcc -E -dM -Isrc/c47 -DDMCP_BUILD -DOS32BIT -DDMCP_PACKAGE=1 -x c - | grep -c '^#define OPTION_'
```

Two readings of that table. **The reductions belong to the old DM42 alone**: the
DMCP5 targets take the full profile less `OPTION_SAMPLEPGMS`, so "DM42" and
"DM42n" are not one configuration and a package number does not describe either
of them. And **the corpus's option set is the simulator's**, macro for macro -
the seam [testing.md](testing.md) Section 8 scores as negative evidence
for the DM42.

### 7.2 The feature profile is nested inside the platform

The package ladder sits inside `#if defined(TWO_FILE_PGM)` (`defines.h:155`)
inside `#if defined(DMCP_BUILD)` (`:92`), and meson adds `-DDMCP_PACKAGE` only
when `DMCPVERSION` is `dmcp` (`meson.build:46-49`). Both gates are the platform,
so **the profile is unreachable from a host build**: handing one the flag
changes exactly one macro, `DMCP_PACKAGE` itself, and no `OPTION_*`.

```bash
diff <(echo '#include "defines.h"' | gcc -E -dM -Isrc/c47 -DPC_BUILD -DLINUX -DOS64BIT              -x c - | grep '^#define OPTION_' | sort) \
     <(echo '#include "defines.h"' | gcc -E -dM -Isrc/c47 -DPC_BUILD -DLINUX -DOS64BIT -DDMCP_PACKAGE=1 -x c - | grep '^#define OPTION_' | sort)
```

Run the same comparison across two DMCP packages and it reports differences, so
it can see one.

Every binary this harness can run - `c47`, `r47`, `t47`, the testSuite, every
lane in [ci.md](ci.md) - therefore carries the profile with the most code
in it, and no shipping DM42 profile has a behavioural test. Upstream's
`tools/pgemu` runs a built `.pgm` (DM42) or `.pg5` (DMCP5) image under an
emulated Cortex-M on the host, so a package image can execute off the
calculator; no upstream CI job and no lane here runs it, so the gap stands. That
is a **gap, not a scope decision**, and it does not stop at which functions exist: four switches
change what a function that does exist computes.

| switch | sim | pkg 1 | pkg 2 | pkg 3 | pkg 4 | what it changes |
|---|---|---|---|---|---|---|
| `OPTION_CUBIC_159` | yes | no | no | no | no | `mathematics/slvc.c` works at 159 digits, not 75 |
| `OPTION_EIGEN_159` | yes | no | no | no | no | the same for `matrix.c`, `slvq.c`, `squareRoot.c`, `cubeRoot.c` |
| `OPTION_TVM_FORMULAS` | yes | no | no | yes | no | `solver/tvm.c` uses the analytical formula rather than the solver |
| `OPTION_TVM_NEWTON` | yes | no | no | yes | no | `solver/tvm.c` adds Newton-Raphson to the Brent solver |

A case carrying one `Out:` value cannot be right for both columns. Testing a
package is therefore **not a subset of the corpus**; it is the same inputs with
a second expected value, and the corpus format has nowhere to put one.

**The ladder has no default arm.** A `DMCP_PACKAGE` outside 1 to 4 - or absent,
which is what a bare `meson setup` gives, the meson option defaulting to the
empty string - reaches none of the four blocks and compiles the common
`TWO_FILE_PGM` reductions alone: a fifth configuration nobody ships, 58
`OPTION_*` at the audit basis. `Makefile:24` is the only thing that supplies the
number.

### 7.3 What an option removes, and what survives it

Three places have to agree before a feature disappears, and all three are
maintained by hand:

1. the profile in `defines.h` decides the macro;
2. an `#if` in the owning file compiles the **body** away - `elec.c:155-177`
   wraps the body of `fnDeltaToStar`, not its definition;
3. `savedspace()` (`softmenus.c:2882`, 290 lines, 220 `case` labels under 28
   option names) strikes the items out of the menus and catalogues
   (`softmenus.c:3199`, `:3211`).

The invariant that follows is that **the item number always survives**: no
conditional sits inside `indexOfItems[]`, so every package numbers its commands
alike. What a row points at does not always survive. For `OPTION_ALGDEP`,
`OPTION_XFN_1000`, `OPTION_INFSUMS`, `OPTION_EML`, `OPTION_ATEXT`,
`OPTION_ATEXT_FONTS`, `OPTION_DRG_CFG` and `OPTION_LP_DP_TIMING`, `items.c` picks the row's function and catalogue bit
through a macro: off, the row runs `itemToBeCoded`, is `CAT_NONE`, is struck out
by the `func == itemToBeCoded` test beside `savedspace()`, and `runFunction`
reports `ERROR_ITEM_TO_BE_CODED`. Where the owning file wraps only the body
(`elec.c:155-177`), dispatch still reaches the symbol and runs an empty body -
nothing computed, nothing reported - and `savedspace()` is the only thing
hiding it. Presence in the item table is not evidence that a feature is compiled
in, and nothing checks the lists against each other.

### 7.4 The generated code is shared across configurations

Every generator is `native: true`, so the host compiler builds it even in a
cross build, and `add_project_arguments` hands `-DPC_BUILD` to native targets
(`meson.build:12`) and `-DDMCP_BUILD` / `-DDMCP_PACKAGE` to the cross ones
(`:44`, `:48`). In a package build directory the generator, and the `items.c` it
links, get neither:

```bash
meson setup build.dmcp.p1 --cross-file=src/c47-dmcp/cross_arm_gcc.build -DDMCPVERSION=dmcp -DDMCP_PACKAGE=1
python3 -c 'import json
for e in json.load(open("build.dmcp.p1/compile_commands.json")):
  if e["file"].endswith("generateCatalogs/generateCatalogs.c"):
    print(e["command"].split()[0], sorted(f for f in e["command"].split() if f.startswith("-D")))'
```

At the audit basis that prints `cc`, with `-DGENERATE_CATALOGS -DLINUX
-DOS64BIT -DPC_BUILD` among its `-D`s. Run it for `src/c47/items.c` instead and
the firmware entry beside it is `arm-none-eabi-gcc` with `-DDMCP_BUILD
-DDMCP_PACKAGE=1 -DOLD_HW -DOS32BIT`: two compilers, two option sets, in one
build directory.
**`softmenuCatalogs.h` is generated from the full option set whichever package
includes it**, which is why `savedspace()` has to exist at all: the strike-out
is applied to a catalogue that was never reduced.

The source tree is not a second sharing edge. `c47_inc` is
`include_directories('.')` (`src/c47/meson.build:249`), so `src/generated` is on
no compile line, and a library TU finds `softmenuCatalogs.h` and
`constantPointers.h` only through `-Isrc/generateCatalogs` and
`-Isrc/generateConstants`, the build directories its own generators write. `make
sim` installs the simulator's copies into `src/generated` (`Makefile:121-125`),
for tools outside the meson build; no meson compile reads them. Print the `-I` order from the same `compile_commands.json` to see it:

```bash
python3 -c 'import json
for e in json.load(open("build.dmcp.p1/compile_commands.json")):
  if e["file"].endswith("src/c47/items.c") and "arm" in e["command"].split()[0]:
    print([f for f in e["command"].split() if f.startswith("-I")]); break'
```

## 8. Tests, CI and change

**The corpus is data-driven and this is a genuine strength.** `src/testSuite` is
389 files: **379 `.txt`** (the corpus and `testSuiteList.txt`), 7 `.c`, a `.py`,
a header, a `meson.build`; [testing.md](testing.md) owns the count. Tests
are declarative:

```
  In: FL_SPCRES=0 FL_CPXRES=0 SD=0 RMODE=0 IM=2compl SS=4 WS=64
  Func: fnLnBeta
```

The runner is small; the corpus is data; adding coverage costs a text file and is
readable by domain experts who are not C programmers. For a calculator -- where
the specification is "given this state and this key, produce this value" -- this is
the right shape.

**CI builds almost every target.** `.gitlab-ci.yml` (419 lines): stages
build/test/upload/release; jobs for macOS, Linux, Windows (msys2), dmcp, dmcp5,
dmcp5r47, `testSuite:` (`make test`), `codeDocs:` and the `docs-*` jobs that
build and release the manual and the application notes. Every target but
`dist_dmcpr47`, and not every configuration: the `dmcp` job runs `make
dist_dmcp`, which is `DMCP_PACKAGE=4` (s7.1). Upstream CI builds packages 1 to 3
in no job; this repo's stackprof lane builds them to profile stacks
([ci.md](ci.md)), and nothing runs a behavioural test against any of
them.

**The corpus asserts pixels in two files and display text in nine.**
`graphs_cov.txt` and `nested_cov.txt` render plots through `SNAP` and pin a
SHA-256 of each bitmap (`fnHashBmpCov`), which covers the grapher, the fonts and
the blitter. The runner's `DSX`, `DLX`, `DLA`, `DVX`-`DVT`, `MEC`, `XFNS`, `TSX`
and `PRX` keys compare the text the X line, a stack line, a string append, the
matrix editor's last cell, the SHOW string, a TSV row and the printer stream
carry; `grep -lE '^Out:.*\b(DSX|DLX|DLA|MEC|DV[XYZT]|XFNS|TSX|PRX)='
src/testSuite/tests/*.txt` lists the files. Text is not pixels: glyph placement,
the status bar, the softmenus and every other path through `screen.c` /
`display.c` / `statusBar.c` / `softmenus.c` -- 17558 lines, all hot -- have no
assertion, and a regression there passes CI.

**Churn** (12-month window to the audit basis; `git log --no-merges
--name-only` of the commits touching `src/c47`; the 481 `src/c47` `.c`/`.h`
files at the audit basis as the denominator; five mass-sweep commits over 100
files excluded: a 176-file "Error: drop the unused register argument", two
"White space changes" of 185 and 163, a 121-file "import master", a 102-file
"Save bytes in flash"):

```
  commits touching src/c47      2050   (5 sweeps)
  file-touches, sweeps excluded  6090
  cold (0 non-sweep commits)  107 of 481 = 22%
    hottest  5% of files (24) = 49% of churn
    hottest  8% of files (38) = 58% of churn
    hottest 20% of files (96) = 79% of churn

  328 items.c        165 items.h                 118 config.c
  304 softmenus.c    133 saveRestoreCalcState.c  105 display.c
  291 defines.h      130 mathematics/matrix.c    104 keyboard.c
  261 screen.c
```

The threshold is not load-bearing: moving the sweep cut-off from 100 to no
exclusion moves the cold files from 107 to 104 (22% either way) and the hot 8%
from 58% to 55%; the shape holds either way. Read it as: roughly a fifth cold,
hot 8% carries well over half.

Churn concentrates in the catalogue of what the calculator can do and its
presentation. The mathematics (263 files, 52026 lines) is comparatively stable;
only `matrix.c` reaches the top ten.

**A caution on the "92% cold" figure** sometimes quoted for this codebase. The
8%-hot half is confirmed above. The 92%-cold half does not survive a 12-month
window: 78% of files saw at least one non-sweep commit. Both may be true of
different windows; the original method was not reproduced here, so do not rely
on "92% cold" without one.

## 9. Physical structure

### 9.1 The header graph is not levelizable

Over all 248 headers in `src/c47` (248 edges), one strongly-connected component of
size > 1:

```
  c47.h:119,164  ->  solver/solver.h:12  ->  solver/finite_differences.h:5  ->  c47.h
```

The cycle runs through the god header and compiles only because include guards mask
it. Guards suppress the symptom, not the cycle. One cycle of three is small in
count and total in effect: nothing below it can be compiled, tested or reasoned
about in isolation, because the bottom of the graph includes the top.

### 9.2 The link graph: 98% of the library is one cycle

C47 has **no object partition**: meson emits one `.o` per `.c`. The `c47` target
links `build.sim/src/c47-gtk/c47.p/` = 252 objects, of which **232 are from
`src/c47`** -- one per compiled source. **For C47 the file graph IS the link
graph**; there is no coarser structure to analyse.

`nm` over those 232 objects (undefined symbols resolved against the object that
defines them) gives whole-program truth:

```
  link units                            232
  edges                                2607
  files trapped in cycles         228 = 98%      one SCC
  CCD                                 52903
  ACD                                 228.0      (98% of the library)
  NCCD                                32.88
  globals defined by >1 object       0 of 3348
```

**C47 is one cycle of 228 files.** ACD 228.0 means the average file transitively
depends on 228 of 232. NCCD 32.88 is thirty-three times a balanced binary tree of
the same size -- the signature of one dominant cycle, not of untidiness.

The symbol space is clean: 3348 globals, none defined twice. C47's problem is not
ambiguity about who owns what; it is that everyone can reach everyone.

The four files outside the cycle are the proof rather than the exception. Three
have no edge out: `printing/martelFonts.c` and `printing/printerFont8.c` (font
data) and `c47Extensions/inlineTest.c`. The fourth, `saveRestoreBackup.c`, has no
edge in: out-degree 18, in-degree 0, because `saveCalc` is called only by the
front ends (`src/c47-gtk/c47-gtk.c:78`, `src/t47/dsl.c:67`,
`src/testSuite/testSuite.c`). **Every file with an edge each way is in the
cycle, the decimal primitives included.** `realType.c` (the `real_t` helpers over
decNumber), `fonts.c` and `mathematics/pcg_basic.c` (a vendored PRNG) each have
one edge out, to a global defined in `c47.c` (`ctxtReal34`, `glyphNotFound`,
`pcg32_global`), and `c47.c` is not a sink: the key loop it defines,
`mainLoop` and `processKeyCode`, gives it 10 edges out - to `keyboard.c`,
`screen.c`, `timer.c`, `items.c` and six more - against 206 in.

This inverts the obvious reading of s3. With a mutual-recursion knot of this size,
per-component headers are not merely neglected -- they are unwritable: any
component header would need the declarations of the components that call back into
it. **`c47.h` is not the disease. It is what makes the disease survivable.**

### 9.3 What closes the cycle

**`item_t.func` is the dominant edge.** `items.c` has an edge to **215 of the other
231 link units**, and the table's `func` pointers alone resolve to 209 of them.
The table touches 90% of the library, and every command calls back into
`items.c`, `registers.c`, `flags.c` and `error.c`.

**A base component is in a cycle with a text utility.** Shortest cycle through
`mathematics/addition.c`, measured at the audit basis - it is two edges, not
three:

```
  mathematics/addition.c  --trimLeadingSpace()-->  stringFuncs.c
  stringFuncs.c           --addition()-->          mathematics/addition.c
```

The broader claim needs no illustration: `addition.c` and every high-level
feature file are in the same 228-file SCC, so each reaches the other by
definition. Re-derive against a current build (Annex A) before quoting any
specific edge: a refactor moves them without changing the SCC.

**The compute level already exists by content.** Measured against the true UI
surface (`lcd_fill_rect`, `showString`/`showGlyph`, `showSoftmenu`,
`drawScreen`/`refreshLcd`, `GtkWidget`, `cairo_`, `btnPressed`):

```
  distributions/   0/16   files touch UI    CLEAN
  logicalOps/      0/11   files touch UI    CLEAN
  core/            0/1    files touch UI    CLEAN
  mathematics/     6/131  files touch UI    95.4% CLEAN
  ---------------------------------------------------
  solver/ 7/8    programming/ 5/8    browsers/ 4/4    ui/ 2/3
```

**153 of the 159 `.c` files in mathematics/distributions/logicalOps/core never
touch the UI** (of the 56401 `.c` lines in those four directories; blob lines,
`.c` only). Probe with the full render surface: a set that omits
`refreshScreen`, `refreshRegisterLine` and `popSoftmenu` reports three files
rather than six. `int.c` (`fnCheckInteger`) is outside the probe: it calls the
DMCP primitive `lcd_refresh()` (`mathematics/int.c:21`), which `hal/lcd.h`
mirrors, not the library's renderer. The six:

```
  mathematics/matrix.c:1665   showSoftmenu(-MNU_SIMQ); // matrix maths opens a menu
  mathematics/matrix.c:1666   showSoftmenu(-MNU_TAM);
  mathematics/prime.c:824     refreshScreen(253);      // factorising reports progress
  mathematics/rdp.c:118       refreshRegisterLine(REGISTER_X);
  mathematics/round.c:175     refreshRegisterLine(REGISTER_X);
  mathematics/rsd.c:151       refreshRegisterLine(REGISTER_X);
  mathematics/xfn.c:201       showSoftmenu(-MNU_XXFCNS); // XSHOW opens the XFN menu
```

These six are upward edges, but "misfiled" is the wrong word for them. Each has
a product reason to reach the screen: `prime.c` runs long enough that it must
show progress or the user concludes the calculator has died - that is what the
hourglass exists for; `rdp.c`, `round.c` and `rsd.c` round X **in place**, so
the X line must repaint; and opening a menu **is** what `matrix.c`'s SIMQ and
`xfn.c`'s XSHOW (`fnXShow`) do. Moving the files does not remove the
requirement, it relocates it. Cutting these edges means giving compute a way to
report progress and a changed register without calling the renderer, which is a
larger design change than a file move.

Note what is NOT UI: `displayCalcErrorMessage` / `moreInfoOnError` (the library's
error channel) and the `charString` helpers (text utilities). Counting those as UI
classifies the allocator as a user-interface component.

**The edge 151 files ride: `error.c` is two modules in one file.**
`displayCalcErrorMessage` renders nothing. Its success path is three assignments
-- `lastErrorCode`, `errorMessageRegisterLine`, `screenUpdatingMode`
(`error.c:304-306`) -- and the message is painted much later by
`_refreshRegisterLine` (`screen.c:3611`), which is why the name misleads. But the
same translation unit holds `displayBugScreen` (`error.c:422`), a real renderer:
it writes `calcMode`, calls `hideCursor`, `lcd_fill_rect` (`error.c:435`) and
`showString` (`error.c:438`). The two validation-failure paths of
`displayCalcErrorMessage` call it.

So every file that merely wants to *signal* an error links, through one file, to
the renderer, the fonts and a `calcMode` write. That is the mass of the cycle,
and the two halves share nothing but `errorMessage`. Splitting the file is the
cheapest structural cut available.

**The cycle is not only calls.** `temporaryInformation` is a return channel made
of a global: 56 files write it and 15 compare it - `display.c`, `keyboard.c`,
`screen.c` and others deciding what to draw. `lastErrorCode` works the same way -- error
flag, control-flow gate and render input on one `uint8_t`. No call goes upward;
a value does. A call-graph tool cannot see this, which is why "98% is one SCC"
has never come with an explanation.

What this buys the reader: the numeric core is cleaner than the SCC suggests.
`calcMode` appears **zero** times in `mathematics/`, `distributions/`,
`logicalOps/`, `registers.c` and `memory.c`. The maths does not know what mode
the calculator is in.

```mermaid
flowchart TD
  subgraph ENG["dispatch, input, execution"]
    keyboard["keyboard.c"]
    items["items.c indexOfItems"]
    buf["bufferize.c + ui/tam.c"]
    prog["programming/ + solver/"]
  end
  subgraph PRES["presentation"]
    screen["screen.c"]
    display["display.c"]
    softmenus["softmenus.c"]
  end
  subgraph COMP["compute"]
    maths["mathematics/ distributions/ logicalOps/"]
    convu["conversionUnits.c"]
  end
  subgraph VAL["value store"]
    registers["registers.c"]
    flags["flags.c"]
  end
  subgraph BASE["base"]
    memory["memory.c + core/freeList.c"]
    charstring["charString.c"]
    error["error.c"]
  end
  hal["hal/ headers"]
  tempinfo(["global temporaryInformation"])

  keyboard --> items
  keyboard --> screen
  items --> maths
  items --> buf
  items --> prog
  prog --> items
  maths --> registers
  maths --> error
  registers --> memory
  screen --> display
  screen --> softmenus
  screen --> hal

  buf -.-> items
  convu -.-> items
  maths -.-> softmenus
  maths -.-> screen
  display -.-> screen
  registers -.-> display
  flags -.-> screen
  error -.-> screen
  charstring -.-> error

  display -. writes .-> tempinfo
  tempinfo -. read by .-> keyboard
  tempinfo -. read by .-> charstring
```

Solid arrows run down the level order. Dashed arrows are the upward edges that
close the cycle, and the rounded node is a global that carries a value across
levels with no call at all - the thing a call-graph tool cannot see. Note what
leaves `maths`: two downward edges, and two upward ones.

| edge | proof |
|---|---|
| keyboard -> items | `keyboard.c:2129` `runFunction(item)` |
| items -> the command | `items.c:396` `indexOfItems[func].func(param)` |
| items -> buf | `items.c:694` `tamEnterMode(func)` |
| prog -> items | `programming/lblGtoXeq.c:398` `reallyRunFunction` |
| maths -> registers | `mathematics/addition.c:68` |
| maths -> error | `mathematics/addition.c:47` |
| registers -> memory | `registers.c:650` `allocC47Blocks` |
| screen -> display | `screen.c:2236` `real34ToDisplayString` |
| buf -.-> items | `ui/tam.c:219` `reallyRunFunction` |
| convu -.-> items | `conversionUnits.c:801` `runFunction` |
| maths -.-> softmenus | `mathematics/matrix.c:1665` |
| maths -.-> screen | `mathematics/prime.c:824` |
| display -.-> screen | `display.c:4396` |
| registers -.-> display | `registers.c:1836` |
| error -.-> screen | `error.c:438` `showString` |
| charstring -.-> error | `charString.c:311` `displayBugScreen` |
| temporaryInformation | written `display.c:3526`, read `charString.c:242` |

**What a cut would cost.** The upward edges are not evenly spread; they fall into
a few classes, and one of them carries most of the weight:

| class | edges | where |
|---|---|---|
| the error TU | 1 structural cut, 6 sites | `error.c:422-469` - splits the state-setter from the bug screen, and 151 files stop reaching the renderer |
| compute reaching the screen | 6 files | `matrix.c`, `prime.c`, `rdp.c`, `round.c`, `rsd.c`, `xfn.c` - each has a product reason (progress, in-place round, menu); needs a reporting channel, not a file move |
| conversion re-enters dispatch | 3 | `conversionUnits.c:801,825,828` call `runFunction` rather than the conversion directly |
| store reaches formatting | 1 | `registers.c:1836` calls `shortIntegerToDisplayString` |
| primitives reach up | 3 | `charString.c:311` - a string helper calling the bug screen; `charString.c:242` and `:258` call `checkHPMode` in `screen.c` and `:1260-1261` call `getGapChar1Radix` in `display.c`, both reached through a `defines.h` macro (`checkHP`, `RADIX34_MARK_STRING`). `charString.c:242` also reads `temporaryInformation`: the data channel reaching the very bottom of the graph |
| flags, timer, store reach up | 6 | `flags.c:361`, `store.c:180`, `timer.c:130` and neighbours |
| the data channel | 56 writers | `temporaryInformation` - not cuttable by moving files; the writers must return a status instead |

The first six classes are about 40 call sites. The seventh is the hard one, and
it is why moving files alone will not dissolve the cycle.

**Base services are trapped by single edges.** Degrees inside the cycle:

```
  file                          in   out
  registers.c                   65    23
  registerValueConversions.c    70    14
  error.c                       72     8
  flags.c                       68     9
  charString.c                  41     1
  screen.c                      39    33
```

**`findGlyph` returns an index on a hit and a not-found *code* on a miss, and the
two share a return type.** `findGlyphExact` (`fonts.c:40`) is the binary-search
core and answers -1 for any miss; the `findGlyph` wrapper (`fonts.c:67`) maps a
miss onto a code chosen by the font's `id`. The invariant a caller must keep is
that **a miss code is not a glyph index** - indexing `font->glyphs[]` with the
raw result reads outside the table. `sort.c:202` and its three neighbours do
exactly that at this page's audit basis, which is the shape to check for in any
new caller.

`charString.c` calls into four files: `displayBugScreen()` in `error.c`,
`findGlyph()`/`generateNotFoundGlyph()` in `fonts.c`, and - through the `checkHP`
and `RADIX34_MARK_STRING` macros, which expand to function calls - `checkHPMode()`
in `screen.c` and `getGapChar1Radix()` in `display.c`. All four enter the cycle;
`fonts.c` is in it only through its one edge, to `glyphNotFound` in `c47.c`. The
`error.c` edge is a 2-cycle at the bottom of the graph: the string utility calls
the error reporter to report a bug; the error reporter calls the string utility
to format its message. The other two make the string-width calculation (`_calculateStringWidth`)
and `stripTrailingRadix` depend on the screen and display code that call them.

`flags.c` (68 dependents) calls up into the UI on every flag change:

```
  flags.c -> fnRefreshState()        in c47Extensions/radioButtonCatalog.c  x6
          -> leaveTamModeIfEnabled() in ui/tam.c                            x3
          -> showAlphaModeonGui()    in c47Extensions/keyboardTweak.c       x2
          -> reallyClearStatusBar()  in screen.c                            x1
          -> calcModeNormal/Aim()    in calcMode.c                          x3
  error.c -> showString()            in screen.c                            x2
          -> printTrace()            in printing/print.c                    x1
```

These are one defect: **"state changed -> tell the UI", written as a
downward-to-upward call.**

---

> **Everything from here to Annex A is assessment and proposal, not fact, and
> not a plan of record.**
>
> Sections 1 to 9 measure what the code *is*. Sections 10 to 12 judge it against
> external practice and sketch what changing it would cost. That analysis was
> produced as an audit input for a separate port project, **not** in agreement
> with the upstream c43 maintainers.
>
> **Nothing in Section 12 is scheduled, accepted, or endorsed by upstream.** Do
> not start splitting `item_t` because a document in a CI repository lists it as
> step 1. Any structural change to c43 goes through upstream review as a merge
> request, on its own merits.
>
> Read Sections 10 to 12 for one thing only: if you are about to touch this
> architecture, they tell you which edges are load-bearing and roughly what a
> cut would cost. That is useful. It is not a mandate.

## 10. Measured against 2026 best practice

References in Annex B. This is a judgement against external criteria, not a
measurement of c43.

| practice | asks | C47 | verdict |
|---|---|---|---|
| Levelizable physical design (Lakos) | dependency graph acyclic | 228 of 232 in one SCC; NCCD 32.88 | **FAIL** |
| Component = `.h`/`.c` with a narrow header | headers declare their own | one 684-line bundle in 232/232 files | **FAIL** |
| Information hiding (Parnas) | modules hide their data | 333 mutable globals, all public | **FAIL** |
| HAL as function-pointer struct, link-time substitution | swap the adapter without recompiling | `#if DMCP_BUILD` forks inside `hal/gui.h`, `hal/keys.h`, `hal/lcd.h` | **FAIL** |
| Dependency inversion | the app defines the port | the port IS `dmcp.h`; other targets emulate the DM42 | **FAIL** |
| Application layer hardware-agnostic | no toolkit types above the HAL | `GtkWidget *` in `c47.h` and `typeDefinitions.h`, `GdkEventKey *` in `hal/keys.h`, glib calls in `timer.c` and `graphText.c` | **FAIL** |
| Features not switched at compile time | runtime flags / plugins | 2923 conditionals; but see below - this one is the product, not a defect | **N/A** |
| Feature profile independent of the platform | pick the feature set and the target separately | the package ladder is nested inside `#if defined(DMCP_BUILD)`, so no host build carries one (s7.2) | **FAIL** |
| Every shipped configuration built, and tested | each one has a lane | `dist_dmcp` builds `DMCP_PACKAGE=4` only, and the corpus runs the simulator's profile (s7.1) | **FAIL** |
| Build-input provenance diffable | text sources | keyboard layout + CONFIG defaults in binary `.xlsx` | **FAIL** |
| Table-driven dispatch | data, not switch forests | `indexOfItems[]`, 3537 slots | **PASS**, exemplary |
| Tests as data | corpus over code | 378 corpus `.txt` vs 7 `.c` runner | **PASS**, exemplary |
| Every target built in CI | no untested branch | macOS/Linux/Windows/dmcp/dmcp5/dmcp5r47/testSuite; not `dist_dmcpr47` | **PASS** |
| Generated artefacts reproducible | one source of truth | generators are targets, but outputs are also checked in and nothing diffs them; some inputs are `.xlsx` | **WEAK** |

**The compile-time switching is the product, and scoring it FAIL is a category
error.** C47 ships *different calculators* from one tree. `Makefile:24` sets
`DMCP_PACKAGE = 4`; the ladder at `defines.h:162-169` turns that number into
`DMCP_PACKAGE1` to `DMCP_PACKAGE4_NOOPT`, each selecting one block of the 51
`OPTION_*` switches declared above it (`defines.h:38-89`), from which the 16
per-distribution gates below it follow, and each switch is
commented with the *user-visible functions* it adds or removes - `OPTION_FACTOR`
is "FACTORS, M.FACT, EULPHI, SIGMA, NumTh menu". `BUILD.md:53-56` exposes it:
`make DMCP_PACKAGE=1 dist_dmcp`.

A runtime flag cannot do this job. On a DM42 the code must not be *linked*, not
merely not executed - the flash is the constraint, which is also what
`EXTRA_INFO_ON_CALC_ERROR` in 177 files is buying. Removing a feature is not
deleting code either: `savedspace()` strikes the item out of the menus and
catalogues so the user never finds a softkey that does nothing, while the row
and the symbol stay (s7.3).

What the two configuration FAIL rows score is not the switching. It is that the switch is
reachable from one platform and the test corpus from the other.

9 fail, 3 pass, 1 weak, 1 not applicable. The three passes are what most projects get wrong and C47
gets right. Every failure but the last two traces to one root.

## 11. Verdict

**C47's physical architecture is a single 228-file cycle, and the edge that closes
it is the function pointer inside its best design decision.** The item table is
simultaneously what the project got most right -- one table, data-driven dispatch
-- and the mechanism by which every file became reachable from every other. That is
the ordinary way a good logical idea, with no physical discipline to bound it,
consumes a codebase.

The team's structural thinking is real and visible in the table and the corpus. The
physical structure was never enforced, so it decayed into a knot, and the god
header is what makes a knot survivable. Every other complaint here -- no unit
tests, no isolation, `#if` portability, a taxonomy that misleads -- is a
consequence of 228 files that cannot be compiled apart.

The ledger is better than that sounds: the chokepoints are six files, the cheapest
cut is one line, and the fix does not touch the good idea. The table stays one
table. Dispatch stays data-driven. `func` moves to a parallel array.

## 12. What a fix would cost (proposal, not a plan)

**Unadopted.** No upstream maintainer has agreed to any of this. It is recorded
because the measurements behind it are useful when weighing a change, and
because knowing which single edge closes the cycle is worth knowing even if
nobody ever cuts it.

Each step is independently shippable and independently valuable, which is the only
way a project of this size moves. Order is forced by dependency, not by cost.

```
  1. SPLIT item_t INTO items_data + items_bind.
       items_data.c  { param, itemCatalogName, itemSoftmenuName, tamMinMax, status }
                     pure data, no pointers. A LEAF. The generators link it ALONE
                     and the 946 stubs (951 lines) delete themselves.
       items_bind.c  void (*itemFunc[LAST_ITEM+1])(uint16_t), parallel-indexed.
                     The only component holding dispatch edges.
       Measured effect: 228 -> 127 files trapped; ACD 228.0 -> 126.4;
       NCCD 32.88 -> 18.22.
       Everything below is second-order to this.

  2. INVERT the plot-from-compute edge (fnEqSolvGraph): the caller replots,
       compute does not. Re-identify the exact edge against a current build: at
       the audit basis fnEqSolvGraph is called from graphs.c and keyboard.c, not
       from stack.c.

  3. ESCALATE the six compute->UI files: matrix.c, prime.c, rdp.c, round.c,
       rsd.c, xfn.c.
       Buys a 52026-line level that can be compiled and tested alone.

  4. CUT the base traps: debug->registers and sort->charString, one edge
       each, and charString's three upward edges (error, display, screen).
       Worth three files, but they make a base layer writable. Cheap; not a
       headline.

  5. INVERT the base services' UI notifications (flags.c, error.c): the service
       raises, the app subscribes.

  6. RE-MEASURE with `nm` over build.sim/ (Annex A). Then decompose the residual
       mesh with sustained escalation. No shortcut exists.

  7. ONLY THEN directories. Every step above is compiler- or linker-enforceable;
       this one is merely tidy, and doing it first produces an honest-looking tree
       with a god header still underneath.
```

Target structure, once the graph permits it -- `#include` points DOWN only:

```
  src/
    c47/
      port/     L0  lcd.h io.h audio.h print_ir.h gui.h + vtable types.
                    INTERFACES ONLY. No #if. No glib.
      base/     L1  typeDefinitions defines charString sort freeList memory
                    error realType fonts
      value/    L2  registers registerValueConversions dataTypes flags stack
                    longInteger real34
      compute/  L3  mathematics/ distributions/ logicalOps/ curveFitting stats
                    conversionUnits dateTime            <- 153/159 already clean
      engine/   L4  items_data items_bind dispatch programming/ solver/
                    saveRestore*
      present/  L5  screen display softmenus statusBar bufferize plotstat printing
      app/      L6  c47.c config keyboard timer assign ui/ browsers/
    targets/
      gtk/          main + port adapters + the GtkWidget declarations that today
                    live in src/c47/c47.h and typeDefinitions.h -- moving them
                    is what takes the GTK headers out of the library
      dmcp/ dmcp5/  main + port adapters
      testsuite/    main + port adapters + the corpus runner
    tools/          generateConstants generateCatalogs generateTestPgms
                    ttf2RasterFonts        (unchanged: already correct)
  tests/            the .txt corpus (data, not source; testing owns the count)
  design/           the spreadsheets, converted to CSV/TSV so provenance is
                    diffable and CI stops building xlsxio
```

Two changes to the HAL, in order: define the port in C47's own terms so the DMCP
adapter becomes the thin one (5.1); then make a port a struct of function pointers
selected at startup, so the adapter is substitutable and `GdkEventKey` in a
platform-neutral header becomes unwritable (5.2, 5.3). Route
`EXTRA_INFO_ON_CALC_ERROR` through one reporting component whose implementation is
chosen per target -- a full one for PC/testSuite, a `(void)` stub for DMCP. 1800
`#if` sites become one component and a link choice, and the flash saving is kept.

Deliberately NOT proposed: the item table stays one table; `items.c`/`screen.c`/
`softmenus.c` stay whole files (they are the hot set, s8 -- splitting them buys
nothing and costs every future merge); the corpus stays `.txt`; the generators stay
build targets; meson stays.

---

## ANNEX A: Metrics and tools

## A.1 The metrics

| metric | definition | C47 today | healthy |
|---|---|---|---|
| **Files trapped in cycles** | vertices in any strongly-connected component of size > 1, over the link graph | **228 of 232 = 98%** | 0 |
| **CCD** (cumulative component dependency) | sum over components of CD(v), where CD(v) = components reachable from v including v | **52903** | ~N log2 N |
| **ACD** (average component dependency) | CCD / N. "the average file depends, directly or transitively, on ACD others" | **228.0** (98% of N) | ~log2(N) = ~8 |
| **NCCD** (normalised CCD) | CCD / CCD(balanced binary tree of N nodes). The scale-free comparator | **32.88** | ~1.0; < 2 acceptable |
| **Levelizable** | is the `#include` graph acyclic (Lakos) | **NO** -- one 3-header cycle through `c47.h` | YES |
| **Churn concentration** | share of file-touches in the hottest k% of files, 12mo, sweep commits excluded | hot 8% = 58% | informational; drives which files may be idiomatised |
| **Cold share** | files with zero non-sweep commits in 12mo | 22% | informational |

Two rules for reading them:

- **NCCD is the number to quote.** ACD scales with N, so it cannot be compared
  across projects or across a refactor that changes file count. NCCD can.
- **A single large cycle dominates every one of them.** ACD 228 is not "lots of
  small coupling"; it is the size of the SCC. Fixing coupling in a cyclic codebase
  means breaking the cycle, not reducing edges.

## A.2 Tools to use

| tool | for | invocation |
|---|---|---|
| **`nm`** | **THE link graph. Exact, whole-program, no inference. The primary instrument.** | `nm --defined-only <obj>` -- keep only globals (`T`/`D`/`B`/`R`/`W`); `nm -u <obj>` for undefined. Edge A->B iff A undefines a symbol B defines. |
| **the meson build dir** | the authoritative object list -- never guess it | the target's `.p` directory, `build.sim/src/c47-gtk/c47.p/`. **Do not glob it with `*.o`:** meson names a library object after its relative path, so all 232 from `src/c47` begin `.._c47_` and a shell glob skips them as dotfiles - `*.o` matches 12 of 252. Use `find <dir> -name '*.o'`. |
| **clang analyzer** | AST call graph per TU; validates one file precisely | `clang -Xclang -analyze -Xclang -analyzer-checker=debug.DumpCallGraph -Isrc/c47 -Isrc/c47/hal -Idep/decNumberICU -Isrc/generated $(pkg-config --cflags gtk+-3.0) -DPC_BUILD=1 -DLINUX=1 -DOS64BIT=1 <file.c>` |
| **Tarjan SCC** | cycles in any graph above | ~30 lines; it is the whole diagnosis |
| [`tooling/linkgraph.py`](https://github.com/ppigazzini/c47-r47-ci/blob/main/scripts/test/tooling/linkgraph.py) | all of the above in one run: edges, SCCs, CCD/ACD/NCCD, the files outside the cycle, and s12's dispatch-split effect | `make simc47` first, then `python3 scripts/test/tooling/linkgraph.py <clone>/build.sim/src/c47-gtk/c47.p`. It encodes both traps: the dotfile glob, and the `.._c47_` vertex set |
| **`gcc -E -dM`** | **the option set a configuration actually compiles. The only honest way to compare two packages** | `echo '#include "defines.h"' \| gcc -E -dM -Isrc/c47 -DPC_BUILD -DLINUX -DOS64BIT -x c -`, then `grep '^#define OPTION_' \| sort`. Swap in `-DDMCP_BUILD -DOS32BIT -DDMCP_PACKAGE=<n>` for a package, add `-DNEW_HW` for DMCP5 |
| **`compile_commands.json`** | which compiler and which `-D`s a translation unit really got, and the `-I` order | meson writes it into every build dir; a `native: true` generator and the cross TU beside it appear as separate entries (s7.4) |
| **`git log --since --name-only`** | churn | exclude sweep commits (>100 files) |
| `objdump`, `readelf` | relocations, sections | when `nm` is not enough |
| `include-what-you-use` | header hygiene | would flag `c47.h`'s 134-include bundle directly |
| `cflow`, `doxygen`+graphviz, CodeQL | call graphs without a build | only when no build dir exists |

Off-the-shelf products computing these same metrics: **Sonargraph** (implements
Lakos CCD/ACD/NCCD by name, cycle groups, a cycle break-up computer),
**Structure101** (a "tangle" is an SCC), **Lattix** (dependency structure matrix),
**CppDepend**, **CodeScene** (churn x complexity hotspots), and the `lakos` package
(Dart) for a small readable implementation. Nothing in this document required
inventing a metric. The gap is that no one runs them.

## A.3 Tools and methods NOT to use

| do not | why | measured consequence |
|---|---|---|
| **A regex call-graph extractor** | it cannot see calls through function pointers, and C47 dispatches its whole command set through `indexOfItems[].func` | reports 42% of files in cycles, where the `nm` graph of the same tree put 97% in one |
| **A regex definition extractor that does not exclude the stub block** | `items.c`'s 946 `void fnX(uint16_t ...) {}` lines are definitions AND match a call pattern | 815 of 825 command symbols silently dropped as ambiguous; `items.c` then appears to call 211 files |
| **A glob over a build directory to find objects** | it picks up test artefacts and stale entries | wrong N, therefore wrong ACD and NCCD |
| **A filename test to infer obligation** | a split sub-file has no same-named `.c` yet inherits every edge | "71% of the cycle is not upstream's" -- false |
| **`nm --defined-only` counting all symbols** | local symbols dominate and are not the object's surface | a 38-line owner appears to define 3084 symbols |
| **The `#include` graph alone** | include guards mask cycles; the graph looks nearly acyclic | 1 header cycle visible; the 228-file link cycle invisible |
| **Counting `OPTION_*` switches by reading `defines.h`** | a name is written several times - declared, then `#define`d or `#undef`ed again in each package block - and the count a build sees is the preprocessor's, not the file's | 225 `#define`/`#undef` lines over 67 distinct names; expand with `gcc -E -dM` (A.2) |
| **Assuming a cross build cross-compiles everything in it** | the generators are `native: true`, so a package build dir holds two compilers and two option sets | `softmenuCatalogs.h` inside `build.dmcp.p1` is built by `cc -DPC_BUILD` (s7.4) |
| **Churn without excluding sweep commits** | a 185-file "White space changes" touches everything | at the audit basis the cold files move from 107 to 104 and the hot 8% from 58% to 55%; the shape holds, but only with the sweeps named |
| **File size as a signal** | the megafiles are the hot files; size is upstream's shape, not the defect | `screen.c` at 7232 lines is not the problem; the cycle is |
| **ACD across differently-sized codebases** | it scales with N | use NCCD |

**Rule: ask the build first.** Every wrong number produced while preparing this
document came from reconstructing something the build had already computed.

## ANNEX B: References

- **John Lakos, _Large-Scale C++ Software Design_** (Addison-Wesley, 1996) and
  **_Large-Scale C++ Volume I: Process and Architecture_** (2019). Physical
  design; components; levelization; the acyclic-`#include` criterion; escalation
  and demotion for breaking cycles; CCD / ACD / NCCD.
  <https://www.pearson.com/en-us/subject-catalog/p/Lakos-Large-Scale-C-Volume-I-Process-and-Architecture/P200000009513/9780201717068>
- **David L. Parnas, "On the Criteria To Be Used in Decomposing Systems into
  Modules"** (CACM 15(12), 1972). Information hiding. C47's 333 public mutable
  globals are the direct negation.
- **Embedded firmware layering** (HAL / device / interface / application) with
  dependency inversion, and the function-pointer-struct HAL for link-time
  substitution and mocking.
  <https://www.embeddedsoft.net/hardware-abstraction-layer-design-for-embedded-systems/>
  <https://bugprove.com/firmware-architecture/>
- **Compile-time feature switching considered harmful**; prefer runtime flags or
  link-time selection. <https://cor3ntin.github.io/posts/undef_preprocessor/>
- **Pruijt et al., "The accuracy of dependency analysis in static architecture
  compliance checking"** (Softw. Pract. Exper., 2017). Why the instrument matters.
  <https://onlinelibrary.wiley.com/doi/full/10.1002/spe.2421>
- Tooling: **Sonargraph** <https://www.hello2morrow.com/products/sonargraph/architect>
  (CCD/ACD/NCCD explained: <https://blog.hello2morrow.com/2014/12/assess-and-control-component-coupling-with-sonargraph-explorer/>);
  **Structure101** <https://www.sonarsource.com/structure101/>;
  **CppDepend** <https://www.cppdepend.com/documentation/code-metrics>;
  **clang::CallGraph** <https://clang.llvm.org/doxygen/classclang_1_1CallGraph.html>;
  **GNU cflow** <http://www.gnu.org/s/cflow/manual/cflow.html>;
  **lakos (Dart)** <https://pub.dev/packages/lakos>.

## ANNEX C: Evidence index

| claim | evidence |
|---|---|
| god header | `src/c47/c47.h` 684 lines, 134 includes; 232 of 233 `.c` include it; the 233rd is not in `src/c47/meson.build` |
| 333 globals | `grep -E '^\s*extern ' src/c47/c47.h` = 365, minus the 32 `const` declarations = 333 |
| `core/` is an allocator | `src/c47/core/freeList.{c,h}` = 396 lines |
| hal contract | `src/c47/hal/{audio,gui,io,keys,lcd,print_ir}.h` = 677 lines, no `.c` |
| hal adapters | `src/testSuite/hal/*.c` (6); `src/c47-gtk/hal/*.c` (7, `printerWindow.c` behind `print_ir.c`); `src/c47-dmcp{,5}/hal/*.c` (4 each) |
| hal is the DMCP API | `src/c47/hal/lcd.h:20-22` |
| GDK in the hal | `src/c47/hal/keys.h:115` `void keyPushPcEvent(const GdkEventKey *event, bool_t press);` |
| gtk inside the library | 3 files name a GTK or GDK type: `c47.h:40,139,170,190` (includes), `c47.h:224-225`, `typeDefinitions.h:866`, `hal/keys.h:115`; `nm -u` over the 232 `.._c47_*.o`: `g_get_real_time` (`timer.c`), `g_get_monotonic_time` (`graphText.c`), no GTK, GDK or cairo; `drawScreen` at `src/c47-gtk/hal/lcd.c:105` |
| testSuite compiles against gtk | `src/testSuite/meson.build:15` `dependencies: [gtk_dep, gmp_dep, m_dep]`; `readelf -d` on the built `testSuite`: `NEEDED` glib, gmp, m, c only; `testSuite.c:51` `GtkWidget *screen;` |
| conditionals | `grep -rhoE '^\s*#\s*(if\|ifdef\|ifndef\|elif)' src/c47 --include=*.c --include=*.h` = 2923; PC_BUILD/DMCP_BUILD union = 63 files, 25 both |
| item_t | `typeDefinitions.h:623-635`; `func` at `:624`; `LAST_ITEM 3536` at `items.h:3665` = 3537 slots; table `items.c:1920-5550` |
| the 946 stubs | `items.c:778-1728`, 951 lines; guard `#if defined(GENERATE_CATALOGS) \|\| defined(GENERATE_TESTPGMS)`; `src/generateCatalogs/meson.build:4` passes `-DGENERATE_CATALOGS` |
| dispatch reach | the table's `func` symbols, read through the option macros' enabled arm, resolve to 209 of the other 231 files; `items.c` symbol out-degree 215 |
| header cycle | `c47.h:119,164` -> `solver/solver.h:12` -> `solver/finite_differences.h:5` -> `c47.h` |
| link graph | `nm` over `build.sim/src/c47-gtk/c47.p/` (252 objects, the 232 named `.._c47_*.o`): 2607 edges; 228/232 in one SCC; CCD 52903; ACD 228.0; NCCD 32.88; 3348 globals, 0 duplicated |
| no object partition | 232 objects for the 232 compiled `.c` -- one per compiled source |
| the maths cycle | `addition.c --trimLeadingSpace--> stringFuncs.c --addition--> addition.c` (two edges, at the audit basis) |
| compute is clean | 153 of 159 `.c` in mathematics/distributions/logicalOps/core touch no true-UI symbol; the six exceptions are `matrix.c`, `prime.c`, `rdp.c`, `round.c`, `rsd.c`, `xfn.c` |
| base traps | `linkgraph.py` symbol edges: `charString.c` in=49 out=6; `error.c` in=176 out=9; `flags.c` in=139 out=12 |
| the data channel | `git grep -lE 'temporaryInformation\s*=[^=]' -- src/c47` = 56 files write it; `git grep -lE 'temporaryInformation\s*(==\|!=)\|switch\s*\(\s*temporaryInformation' -- src/c47` = 15 compare it |
| split effect | removing the dispatch edges: 228 -> 127 trapped; ACD 228.0 -> 126.4; NCCD 32.88 -> 18.22 |
| churn | 12mo window, existing paths, 5 sweeps >100 files excluded; stable for thresholds 100-400 |
| corpus | `src/testSuite`: 379 `.txt` (378 corpus files and `testSuiteList.txt`), 7 `.c` |
| CI | `.gitlab-ci.yml` 419 lines; jobs macOS/Linux/Windows/dmcp/dmcp5/dmcp5r47/testSuite/codeDocs and the `docs-*` jobs |
| build | 15 `meson.build`; `Makefile` (62 targets) wraps `meson`/`ninja` |
| the three configuration switches | `CALCMODEL` `defines.h:35` (42 sites, 10 files); `-DPC_BUILD` / `-DDMCP_BUILD` `meson.build:12,44`; `DMCP_PACKAGE` `Makefile:24`, `meson.build:46-49`, ladder `defines.h:162-169` |
| the option sets | `gcc -E -dM` per configuration (A.2): sim and `TESTSUITE_BUILD` 65 and identical; DM42 packages 50/41/36/28; `NEW_HW` 64; an out-of-range or absent `DMCP_PACKAGE` 58 |
| the profile is platform-gated | ladder inside `defines.h:155` inside `:92`; `meson.build:46` gates on `DMCPVERSION`; `-DDMCP_PACKAGE=1` on a host build adds one macro and no `OPTION_*` |
| four switches change results, not presence | `OPTION_CUBIC_159`, `OPTION_EIGEN_159` (`slvc.c`, `slvq.c`, `matrix.c`, `squareRoot.c`, `cubeRoot.c`); `OPTION_TVM_FORMULAS`, `OPTION_TVM_NEWTON` (`solver/tvm.c`) |
| three lists remove a feature | `defines.h` profile; `#if` in the owning file, e.g. `elec.c:155-177` around the body of `fnDeltaToStar`; `savedspace()` `softmenus.c:2882` (290 lines, 220 `case`, 28 option names), called at `:3199`, `:3211`; `items.c` has 11 option conditionals, none inside `indexOfItems[]` |
| generators are native | `compile_commands.json` in `build.dmcp.p1`: `generateCatalogs.c` under `cc -DPC_BUILD`, `src/c47/items.c` under `arm-none-eabi-gcc -DDMCP_BUILD -DDMCP_PACKAGE=1` |
| the build reads its own generated headers | `src/c47/meson.build:249` `include_directories('.')`; the compile line carries `-Isrc/generateCatalogs` and `-Isrc/generateConstants` and no `src/generated`; `Makefile:121-125` installs the simulator's copies there for tools outside meson |
| xlsx build inputs | `.gitlab-ci.yml:140-141` builds `xlsxio` to convert `sortingOrder.xlsx`; `src/index spreadsheet/` (16 files, spaces in the name) |
| scale | `git rev-list --count` = 16752; `git shortlog -sn` = 44 authors; first commit 2018-12-23 |
