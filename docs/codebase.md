# The c43 Codebase

A map of the upstream c43 source tree: what the folders hold, what the modules
are, how a build is produced, and how the parts connect at run time. Read it
when you need to find something, or to understand what you found.

The product source is not in this repository. Clone it first:

```bash
git clone https://gitlab.com/rpncalculators/c43.git
```

Audit basis: upstream `902dd5f741f7ccecc7a52d073980601f4bf300e9`, 2026-11-27.

Every count on this page was measured at that commit with the method given
beside it; re-measure before relying on one. Line counts are blob lines, not
SLOC: an upper bound, useful for relative scale only.

## 1. What this page does not cover

Four other documents own their subjects. This page points to them rather than
restating them, so each fact has one source.

| subject | owner |
|---|---|
| Physical architecture, the link graph, dependency metrics | [architecture.md](architecture.md) |
| The build targets, Meson graph, packaging | [build.md](build.md) |
| Writing and running tests | [testing.md](testing.md) |
| Detectors and the false-pass catalogue | [debugging.md](debugging.md) |

Use [architecture.md](architecture.md) for anything about the dependency
graph, cycles, ACD/NCCD, the item table's structural cost, or the god header.
Those numbers are not re-derived here; that page owns them. Counts move with
upstream, so re-count against a live clone before quoting one rather than
trusting a figure written down here.

## 2. The product and its targets

C47 is a high-precision RPN scientific calculator for the SwissMicros DM42
family, descended from WP43. The repository is named `c43` and the application
it builds is C47; `README.md:9` records the chain WP43S -> WP43 -> WP43C -> C43
-> C47 and warns that prior names persist throughout the source.

The source directory is `src/c47`.

One library, several targets:

| target | what it is |
|---|---|
| `c47`, `r47` | GTK 3 desktop simulator, two keyboard layouts |
| `C47.pgm`, `C47_qspi.bin` | DM42 firmware (DMCP, Cortex-M4) |
| `C47.pg5`, `R47.pg5` | DM42n/DM32 firmware (DMCP5, Cortex-M33) |
| `testSuite` | corpus runner, no window, no hardware |
| `t47` | the simulator built with `-DT47` into `build.sim.t47`, driven by a Jim/Tcl DSL: `make simc47 t47` copies the C47 build, a bare `make t47` the R47 build (`Makefile:140`) |
| `generateConstants`, `generateCatalogs`, `generateTestPgms`, `ttf2RasterFonts`, `forcecrc32` | build-time generators |

`R47` is not a platform, and it is not a build either. `calcModel` is a runtime
`uint8_t` (`c47.h:239`) that the **user** changes from the settings menu
(`config.c:2563`, `calcModel = choice;`) and which persists across a restart.
`-DCALCMODEL` only picks the power-on default - and `USER_R47` is not even a
runtime value: `c47.c:39` rewrites it to `USER_R47f_g`. Ten models exist
(`c47.h:263-264`), four of them R47 variants that differ by where f, g and
backspace sit on the faceplate. That is the product's premise: C47 gives the
DM42's single shift key the two-shift behaviour WP43 needs, so a faceplate
overlay converts the hardware.

### 2.1 What differs between the targets

One library, four adapter sets, six shipped binaries. They differ by
preprocessor define, by which HAL adapter they link, and by how much of the
input stack they exercise:

| | GTK sim (`c47`/`r47`) | `t47` | `testSuite` | DMCP / DMCP5 firmware |
|---|---|---|---|---|
| define | `PC_BUILD` | `PC_BUILD` + `T47` | `PC_BUILD` + `TESTSUITE_BUILD` | `DMCP_BUILD` (+ `OLD_HW`/`NEW_HW`) |
| HAL adapter | `src/c47-gtk/hal/` (7 files: the six HAL implementations plus `printerWindow.c`) | same as GTK | `src/testSuite/hal/` (6 files) | `src/c47-dmcp{,5}/hal/` (4 files; the SDK supplies the LCD and the key buffer) |
| entry | `c47-gtk.c` | `c47-gtk.c` | `testSuite.c` | SDK `startup_pgm.s` |
| driven by | keys and menus | Jim/Tcl DSL (`readp`, `xeq`, `item`, `reg`, `press`) | a `.txt` corpus, calling functions directly | keys |
| keyboard/menu layer | yes | yes, headless included (`press`) | no | yes |
| pool size | 65534 blocks | 65534 | 65534 | 16384 (DM42) / 65534 (DM42n) |
| needs GTK | to build and run | to build and run | **headers only** - see below | no |

Three consequences worth knowing before choosing a harness:

- **The DMCP adapters are the small ones, and that is backwards.** The port is
  SwissMicros' own API, so on DM42 there is nothing to adapt - the SDK is the
  implementation. Every other target emulates the DM42 instead
  ([architecture.md](architecture.md) s5.1).
- **The testSuite needs GTK's headers even though it has no GUI.** Its
  `src/testSuite/meson.build:15` lists `gtk_dep`, because on every `PC_BUILD`
  the god header includes `<gtk/gtk.h>` (`c47.h:40`), shared headers name GTK
  types (`GtkWidget`, `c47.h:224`; `GdkEventKey`, `hal/keys.h:115`) and the
  library reads GLib's clock (`timer.c:253`). The GTK draw callback itself lives
  in the GTK adapter (`src/c47-gtk/hal/lcd.c:105`), not the library. The
  testSuite's `hal/gui.c` is stubs, its `hal/keys.c` keeps the key buffer empty
  and its `hal/lcd.c` renders to a buffer, and no object calls GTK, so
  `--as-needed` drops it: the built binary needs GLib, GMP, libm and libc only
  ([architecture.md](architecture.md) s5.4).
- **`t47` is the simulator binary, not a separate program.** `T47` is consumed at
  one place, `defines.h:576`, which `#undef`s the DM42/monitor/debug options. Its
  DSL lives in `src/t47/` and is linked into the simulator through `t47_dep`.
  `press` works in every front end, headless included; what still wants a
  display server is `gtk_init` (`c47-gtk.c:488`, called unconditionally), not
  the keypress ([testing.md](testing.md) s3).

Scale at the audit basis: 16752 commits; 536 `.c`/`.h` files under `src/`
totalling 208791 lines; 233 `.c` in the library; 15 `meson.build` files. The corpus count
is [testing.md](testing.md) s1.

## 3. Repository map

Top level:

```
  src/          the code
  res/          runtime resources shipped with the app
  dep/          vendored decNumber, SDK submodules, jimtcl, forcecrc32
  subprojects/  one meson wrap: gmp-6.2.1 (cross builds only)
  docs/         doxygen/sphinx config (code/), the appnote PDFs (appnotes/),
                the owner's manual LaTeX sources (manual/), the reference
                tables and their checkers (refdb47/), shared styles (styles/),
                the diff and redline scripts (tools/), one decimal-context
                analysis per function family (numerical-analysis/), the
                authoring rules (authoring.md), the docs release (Makefile,
                release.tsv)
  tools/        build helpers, plus pgemu/ (runs a built .pgm/.pg5 under an
                emulated Cortex-M), printer/ (HP 82240 UDP monitor), rejig/
                (patches for the rejig assembler and how to build it)
  LIBRARY/      C47.dat
  Makefile meson.build meson_options.txt .gitlab-ci.yml .gitlab/ci/ BUILD.md
  README.md AGENTS.md CLAUDE.md
```

`src` by area at the audit basis, `.c`/`.h` only. **Each row counts that directory
alone, not its subdirectories** - so `src/c47-gtk` excludes `src/c47-gtk/hal`,
which has its own row. [architecture.md](architecture.md) s2 counts recursively, which is
why its figures for those directories are larger; the facts agree, the method
differs.

```
  area                             files    lines
  src/c47/(root)                      81    79145   <- 44% of the library
  src/c47/mathematics                263    52026
  src/c47/solver                      18    11590
  src/c47/c47Extensions               19     9864
  src/testSuite                        2     8889
  src/c47-gtk                          4     7807
  src/c47/programming                 17     7689
  src/c47/distributions               33     6824
  src/generateTestPgms                 1     4245
  src/c47/ui                           6     4097
  src/c47/printing                     4     3463
  src/t47                              8     2893
  src/c47-gtk/hal                      7     2152
  src/t47/jimgen                       6     1236
  src/generateConstants                1     1195
  src/c47/logicalOps                  23     1080
  src/c47/browsers                     9     1048
  src/c47/hal                          6      677
  src/c47-dmcp/hal                     4      567
  src/c47-dmcp5/hal                    4      559
  src/ttf2RasterFonts                  2      541
  src/c47/core                         2      396
  src/testSuite/hal                    6      394
```

Three directory names do not describe their contents. This is called out in
[architecture.md](architecture.md) s2 and repeated here only because it
misleads navigation:

- `core/` is `freeList.c` + `freeList.h`. An allocator, not a core.
- `ui/` is `matrixEditor.c`, `tam.c`, `tone.c` and headers. The real user
  interface (`screen.c`, `display.c`, `keyboard.c`, `softmenus.c`,
  `statusBar.c`) is in the root.
- `hal/` is 6 headers and no `.c`. That one is deliberate (Section 8).

### 3.1 The flat root, module by module

39 `.c` files, 38 of them compiled, holding 44% of the library. There is no
subdirectory for display, input, persistence or state, though each exists as a
concept and each has several files. Grouped by the concept they belong to:

| module | lines | what it is |
|---|---|---|
| **dispatch** | | |
| `items.c` | 5550 | `indexOfItems[]`, `runFunction`, `reallyRunFunction`. The command set (Section 5) |
| `calcMode.c` | 266 | mode transitions only, not the modes themselves |
| **input** | | |
| `keyboard.c` | 4827 | key resolution, shift state, `processKeyAction`, `executeFunction`, `fnKeyExit` |
| `assign.c` | 1506 | `kbd_std_*[37]` layout tables per model, the `kbd_xfn_*` keyset templates, `kbd_usr[]`, ASSIGN mode |
| `bufferize.c` | 3253 | the NIM/AIM buffer and the number-entry state machine, `closeNim` |
| **display** | | |
| `screen.c` | 7232 | `refreshScreen`, the per-mode refreshers |
| `display.c` | 4453 | formatting a value into a register line |
| `softmenus.c` | 4714 | `softmenu[]`, the stack, static and dynamic menus |
| `statusBar.c` | 1159 | the status bar |
| `fonts.c` | 145 | glyph lookup; the raster data is generated |
| `fractions.c` | 629 | fraction display mode |
| **state** | | |
| `c47.c` | 1347 | the globals live here, plus start-up and `mainLoop`, the key loop the firmware and the GTK simulator both run (Section 10) |
| `config.c` | 2645 | boot, reset, CONFIG, the `ram` allocation and pool seeding |
| `registers.c` | 2683 | register accessors, `allReservedVariables[]`, local registers |
| `registerValueConversions.c` | 2644 | the only sanctioned bridge between representations |
| `realType.c` | 187 | `real_t` helpers over decNumber |
| `stack.c` | 429 | the RPN stack, `liftStack`, `_Drop`, `saveForUndo`, `undo` |
| `flags.c` | 857 | system and local flags |
| `memory.c` | 437 | pool accounting over `core/freeList.c`; GMP hooks |
| `error.c` | 483 | `displayCalcErrorMessage`, `errorMessageOf()` over the `ERROR_MESSAGE_LIST` pool |
| **values** | | |
| `store.c` | 729 | the STO family, STOEL/STOIJ |
| `recall.c` | 549 | the RCL family, RCLEL/RCLIJ |
| `constants.c` | 59 | pushes a generated constant |
| `integers.c` | 822 | short-integer operations |
| `charString.c` | 1335 | UTF-8 string helpers |
| `stringFuncs.c` | 1590 | user-facing string functions |
| `sort.c` | 265 | sorting helpers |
| `dateTime.c` | 1327 | date and time types |
| `conversionUnits.c` | 1319 | unit conversion |
| `conversionAngles.c` | 758 | angular conversion |
| **statistics** | | |
| `stats.c` | 1088 | the sigma sums |
| `curveFitting.c` | 1426 | regression |
| `plotstat.c` | 2188 | statistical plotting, `CM_PLOT_STAT`, `CM_LISTXY` |
| **persistence** | | |
| `saveRestoreCalcState.c` | 3620 | `.s47` state |
| `saveRestoreBackup.c` | 1686 | `backup.cfg`, simulator only |
| `saveRestorePrograms.c` | 859 | `.p47` programs |
| **other** | | |
| `timer.c` | 762 | the timer application, `CM_TIMER` |
| `debug.c` | 584 | debug helpers |
| `reservedRegisterLookupGenerator.c` | 85 | **not compiled** - absent from `src/c47/meson.build` |

The four hottest files in the repository - `items.c`, `softmenus.c`,
`defines.h`, `screen.c` - are all here, and the three `.c` among them are
dispatch or presentation. See [architecture.md](architecture.md) s8 for the churn measurement.

`src/index spreadsheet/` (note the space in the name) holds design sources,
mostly as binary `.xlsx`: keyboard layouts, CONFIG defaults, unit conversions, item
indices. Their relationship to the code differs per file and is worth knowing
before trusting either:

- `res/fonts/sortingOrder.xlsx` is a **real build input**. `ttf2RasterFonts`
  shells out to `xlsxio_xlsx2csv` to read it
  (`src/ttf2RasterFonts/ttf2RasterFonts.c:343`), which is why CI builds xlsxio
  from source.
- The item spreadsheet is **not** a build input. `items.c:1922` and `items.h:8`
  both say the table is "generated (**manually**)" from `items3.xlsx`, a file
  that is not in the tree; the nearest is `src/index spreadsheet/items4_108.13.04
  (way out of date).xlsx`. `items.c` is
  hand-maintained and is the source of truth;
  `tools/create items spreadsheet.py` runs the other way - it reads `items.c`
  and `items.h` and writes a TSV - and no build file references it.
- The keyboard layout tables carry "Do not change manually"
  (`src/c47/assign.c:6`) but no in-tree script converts the spreadsheet to
  `kbd_std_C47[]`.

So the spreadsheets are a mix of one automated input and several hand-transcribed
design sources. The transcribed ones have neither diffable provenance nor any
check that code and spreadsheet still agree.

## 4. How a build is produced

[build.md](build.md) owns the build and CI audit. This section
records only the mechanics needed to navigate the tree.

The `Makefile` is the user-visible contract; meson and ninja are the machinery.
The build directory is a variable, not a target property (`Makefile:18`, `:30`),
overridden per target:

| make target | build dir | produces |
|---|---|---|
| `sim` / `simc47` | `build.sim` | `./c47` |
| `simr47` | `build.sim` | `./r47` |
| `t47` | `build.sim.t47` | `./t47`, a copy of `./c47` (`make simc47 t47`) or of `./r47` (bare `make t47`) |
| `test` | `build.sim` | runs the corpus (cleans first) |
| `dist_linux` | `build.rel.debug` | `c47-linux.zip` |
| `dist_macos`, `dist_windows` | `build.rel` | `c47-macos.zip`, `c47-windows.zip` |
| `dist_dmcp` | `build.dmcp.p<N>` | `c47-dmcp-pkg<N>.zip` |
| `dist_dmcp5`, `dist_dmcp5r47` | `build.dmcp5` | `c47-dmcp5.zip`, `r47-dmcp5.zip` |

`make t47` alone resolves to `t47: simr47` (`Makefile:140`), so `./t47` is the
R47 build. `T47` is consumed only at `src/c47/defines.h:576`, which `#undef`s the
DM42/monitor/debug options: a quiet variant, not a separate program.

### The generator pipeline

Four generators run as meson `custom_target`s and feed the library. They are
`build_by_default: false` and run only because the sim, testSuite and firmware
targets list their outputs in `sources`:

```
  res/fonts/*.ttf ---> ttf2RasterFonts ---> rasterFontsData.c ---+
  sortingOrder.xlsx --^  (via the external xlsxio_xlsx2csv)      |
                                                                 |
                     rasterFontsData.c must exist first          |
                                  |                              |
                                  v                              |
                        generateCatalogs ---> softmenuCatalogs.h-+
                                                                 |
  generateConstants ---> constantPointers.{c,h}, ...2.c ---------+
                                                                 |
                                                                 v
                                                        the build dir ---> c47 / r47 / testSuite
                                                                 |
                          +--- make's install -C (NOT ninja) ----+
                          v
                  src/generated/   copies for tools outside the meson build;
                  (gitignored)     no build target reads them - see below

  generateTestPgms ---> testPgms.bin ---> res/testPgms/
  generateTests.py ---> src/testSuite/tests/conversions.txt  (into the SOURCE tree)
```

One edge bites: fonts must be rasterized before catalogs, because
`generateCatalogs` links `rasterFontsData.c`
(`src/generateCatalogs/meson.build:3`).

`ttf2RasterFonts` shells out to `xlsxio_xlsx2csv` on
`res/fonts/sortingOrder.xlsx` (`src/ttf2RasterFonts/ttf2RasterFonts.c:343`).
This is the only use of xlsxio in the tree and it is a runtime dependency on the
binary, not a meson `dependency()`. It is why CI clones and builds xlsxio from
source (`.gitlab-ci.yml:140-141`). A spreadsheet is a build input.

### src/generated is not what it looks like

`src/generated/` is gitignored: `.gitignore:56` ignores `/src/generated/*`,
`:57` re-admits `constantsVerification.txt`, and only that file and `README.md`
are tracked. The other files appear locally because `make sim` copies them out
of the build dir (`Makefile:121-125`):

```
  install -C build.sim/src/generateCatalogs/softmenuCatalogs.h   src/generated/
  install -C build.sim/src/generateConstants/constantPointers.h  src/generated/
  ...
```

The copies are for tools outside the meson build (`src/generated/README.md`),
and no build target reads them. `src/c47/meson.build:249` sets
`c47_inc = include_directories('.')`, so every target compiles the headers its
generators wrote into its own build directory, and a copy another branch left in
`src/generated/` cannot shadow one. `version.h` is generated the same way, from
`src/c47/version.h.in` (`src/c47/meson.build:257-261`).

## 5. The spine: one library, one header, one table

### 5.0 The words this page uses

C47 is an RPN calculator descended from the HP-42S by way of WP34S, WP43 and
C43. The rest of this page assumes the vocabulary below; the source assumes it
too.

| term | what it is |
|---|---|
| **stack** | the RPN working registers X Y Z T, or X..D when `FLAG_SSIZE8` is set (`defines.h:1067`). X is what you see and what commands consume. |
| **stack lift** | entering a number normally pushes the stack up first. `FLAG_ASLIFT` (`defines.h:1078`) says whether the *next* entry lifts; ENTER and CLx clear it so the next number replaces X instead of pushing. Every item declares its effect in `status & SLS_*`. |
| **LastX** | register `L`. Commands that consume X save it there first (`saveLastX`, called from 76 files), so the user can recover the operand. A new command that forgets this is a user-visible regression. |
| **f / g** | the two shift keys. The DM42 has one physical shift, so C47 cycles it - that single constraint is why this fork exists. |
| **USER mode** | `FLAG_USER` (`defines.h:1063`) swaps the factory keyboard `kbd_std` for the user's own assignments `kbd_usr`. ASSIGN is how entries get there, or `XFNKEYS`, which copies a whole keyset template (`config.c:2580`) where `OPTION_XFN_1000` is on. |
| **softmenu** | the six softkeys. f and g reveal two more rows, so 18 items are one page; the arrows page through. Menus stack (depth 8), and each entry remembers its page and its parent mode. |
| **catalog** | a browsable list of commands. `status & CAT_STATUS` (12 values) says which catalog a command appears in; `generateCatalogs` sorts each one by name at build time. |
| **item** | one row of `indexOfItems[]`: a thing the calculator can do. It carries the user-facing name in two widths, the function and its parameter, the argument it prompts for, which catalogs list it, and what it does to the stack and undo. Keys, menus, programs and the corpus all address commands by item number. |
| **NIM / AIM** | number and alpha entry. Both accumulate into `aimBuffer` as text; the value's *type* is decided when entry closes. |
| **TAM** | the prompt that collects a command's argument after you press it - `STO` then `05`. Not a `calcMode`; see Section 5's mode discussion. |
| **PEM / MIM / EIM** | program entry, matrix entry, equation entry. In PEM a command is *recorded* rather than run. |
| **programmable** | whether a command may appear in a program, and how its argument is stored there (`status & PTP_*`). Making an existing command programmable is a recurring unit of work. |
| **angular mode / tag** | a real can carry an angular unit (DEG, RAD, GRAD, DMS, multiples of pi) in its register `tag`; complex values additionally carry polar or rectangular. |
| **word size / base** | short integers have a user-set width and base, and a sign convention (2's complement, 1's complement, sign-magnitude, unsigned). |

Three facts explain most of the codebase's shape.

**`src/c47/c47.h` is a bundle, not an API.** 684 lines, 134 `#include`
directives, 365 `extern` declarations. 232 of the 233 `.c` files under `src/c47`
include it, and for most it is the only project header they include. Every
translation unit therefore sees every declaration. The consequences - no
encapsulation, no compiler-checkable layering, no unit-test isolation, and why
the god header is load-bearing rather than merely untidy - are measured in
[architecture.md](architecture.md) s3 and s9.

**`indexOfItems[]` is the command set.** `item_t` (`typeDefinitions.h:623-635`)
carries a function pointer, a parameter, a catalogue name, a softmenu name, a
TAM argument range and packed status bits. `LAST_ITEM` is 3536
(`items.h:3665`), so the table has 3537 slots. Keys, menus, catalogues, programs
and the corpus all address commands by item number: `softmenus.c` never names a
maths function, it names item numbers. This is the codebase's best structural
idea, and because `func` is a function pointer it is also the edge that makes
every file reachable from every other ([architecture.md](architecture.md) s4, s9.3).

The `status` field packs six independent concerns into one `uint16_t`
(`defines.h:1222-1278`): stack lift after execution (`SLS_*`), undo behaviour
(`US_*`), catalogue membership (`CAT_*`), Equation Input Mode legality
(`EIM_*`), the parameter type when programmed (`PTP_*`), and the hourglass
(`HG_*`). Reading a row means decoding all six.

`MNU_*` ids are item indices too. They live in the same flat numbering space as
`ITM_*` in `items.h`, and a menu's row in `indexOfItems[]` supplies its label
through `itemSoftmenuName` while its `func` is never called. The minus sign in
`showSoftmenu(-MNU_x)` is an API convention, not a property of the id.

**`items.c` is hand-maintained.** Its own header says the table is "generated
(manually)" from a spreadsheet. Do not look for a generator: the only related
tool reads `items.c` and exports a TSV. The catalogues, by contrast, are
genuinely build-generated by `generateCatalogs`, into `softmenuCatalogs.h` in
the build directory (`build.sim/src/generateCatalogs/` for `make sim`).

### 5.1 The functions

Every command is a row in the table and a function behind it. The convention is
uniform and worth internalising:

```c
  void fnSomething(uint16_t param);      // EVERY command has this signature
```

One `uint16_t` in, `void` out. Results go to the stack or a register; errors go
to the global `lastErrorCode`. There is no return value and no error return
anywhere in the command set. 973 distinct such functions are defined under
`src/c47` -- `git grep -hoE '^ *void +fn[A-Za-z0-9_]+ *\(uint16_t' -- 'src/c47/*.c'`
(the pathspec also matches subdirectories), deduplicated by name. The figure
moves with the method: about 850 of them are named in the `func` field of
`indexOfItems[]`, the rest being helpers and
not-yet-bound entry points.

The `param` is the second half of the mechanism. It comes from the table row -
`indexOfItems[func].param` - unless TAM supplied one (Section 10). That is how
one C function serves many items: `fnStore` is the function for `STO`, and the
row's `param` distinguishes `STO+`, `STO-`, `STOm`, and so on. It is also how
the 296 `UNIT_CONV(...)` rows work: they expand at `items.c:1917-1918` to a row
whose `func` is `fnUnitConvert` and whose `param` is `unit | invert`.

**The categories.** `status & CAT_STATUS` classifies each row
(`defines.h:1236-1248`), 4 bits, twelve defined values:

| category | meaning |
|---|---|
| `CAT_NONE` | none of the others |
| `CAT_FNCT` | a function - the bulk of the table |
| `CAT_MENU` | a menu; its row supplies the label, its `func` is never called |
| `CAT_CNST` | a constant |
| `CAT_FREE` | a reserved spare slot, `func` = `itemToBeCoded` |
| `CAT_REGS` | a register |
| `CAT_RVAR` | a reserved variable |
| `CAT_DUPL` | duplicate of another item - **defined but used zero times** |
| `CAT_SYFL` | a system flag |
| `CAT_AINT` / `CAT_aint` | upper- and lower-case alpha characters |
| `CAT_MNUH` | a hidden menu, reachable only via `XEQ OPENM` |

Do not try to count these with grep. `CAT_[A-Za-z]+` matches inside macro names
such as `ITM_M_CONCAT_OLD`, and 296 rows get their category from the
`UNIT_CONV` macro rather than the row text. As orders of magnitude only: about
a thousand rows are `CAT_FNCT`, about 850 `CAT_NONE` in the row text plus the
`UNIT_CONV` rows, about 700 `CAT_FREE`, about 150 `CAT_MENU`, and about a
hundred `CAT_SYFL`.

**Unimplemented items fail safely.** `itemToBeCoded()` (`items.c:6-8`) does one
thing: it clears `funcOK`, which makes `runFunction` raise
`ERROR_ITEM_TO_BE_CODED` instead of calling anything. The `CAT_FREE` spares,
every not-yet-written command, and every item whose `OPTION_*` macro is off in
the build point at it: the row stays so a stored step still decodes, and the
item shows struck through (upstream `AGENTS.md` section 6; `OPTION_INFSUMS` in
`items.c` is the pattern). `items.h:2986` records the rule:
"Increment LAST_ITEM only when the spares are exhausted."

**The generators stub every command.** Under `-DGENERATE_CATALOGS` or
`-DGENERATE_TESTPGMS`, `items.c` defines an empty body for essentially every
`fn*` in the calculator, so the generators can link the table's data without
linking the implementations. The block is a sixth of the hottest file in the
repository and exists purely to satisfy a linker.
[architecture.md](architecture.md) s4.1 owns the count and explains why the function
pointer in `item_t` makes it unavoidable.

**`calcMode` is the input state machine.** One global selects who owns the
keyboard (`defines.h:1844-1862`):

```
  CM_NORMAL 0   CM_AIM 1    CM_NIM 2      CM_PEM 3     CM_ASSIGN 4
  CM_REGISTER_BROWSER 5     CM_FLAG_BROWSER 6          CM_FONT_BROWSER 7
  CM_PLOT_STAT 8            CM_ERROR_MESSAGE 9         CM_BUG_ON_SCREEN 10
  CM_CONFIRMATION 11        CM_MIM 12    CM_EIM 13     CM_TIMER 14
  CM_GRAPH 15               CM_ASN_BROWSER 17          CM_LISTXY 18
```

Each mode has an owning file: NIM/AIM in `bufferize.c`, MIM in
`ui/matrixEditor.c`, PEM in `programming/`, the browsers in `browsers/`.
`calcMode.c` performs the transitions. Reading `calcMode` is how shared code
discovers who is in control.

```mermaid
stateDiagram-v2
  state Calculator {
    [*] --> NORMAL
    NORMAL --> NIM : digit / . / EEX
    NIM --> NORMAL : ENTER, SST, BST, or TAM entry
    NORMAL --> ENTRY : alpha, equation or matrix
    ENTRY --> NORMAL : EXIT
    NORMAL --> PEM : P/R
    PEM --> NORMAL : P/R
    NORMAL --> MODAL : previousCalcMode = calcMode
    ENTRY --> MODAL : previousCalcMode = calcMode
    PEM --> MODAL : previousCalcMode = calcMode
    MODAL --> NORMAL : calcMode = previousCalcMode
    --
    [*] --> TAM_OFF
    TAM_OFF --> TAM_ON : param in TM_VALUE..TM_CMP
    TAM_ON --> TAM_OFF : value complete, or cancel
  }
```

Two regions run at once: `calcMode` on the left, `tam.mode` on the right. You
are in `CM_NORMAL` *and* in TAM. `ENTRY` collapses AIM, EIM and MIM, which
behave alike at the dispatch level. `MODAL` collapses the browsers, the
confirmation prompt, ASSIGN, the bug screen and the graph views - all of which
save and restore through one slot.

**TAM is not one of these modes.** There is no `CM_TAM`. Parameter entry is a
second, parallel state machine held in `tamState_t tam` (`typeDefinitions.h:702`,
declared `c47.h:463`) and tested as `tam.mode`, whose values are the `TM_*`
constants 10001..10022 (`defines.h:1885-1906`) - a range chosen so it cannot
collide with a `calcMode`. Both are live at once: you are in `CM_NORMAL` *and*
in TAM. `determineItem` resolves an alpha context first (AIM, EIM, an open
catalog or `tam.alpha`), then `tam.mode` (`keyboard.c:1651`) through the
`primaryTam` column, ignoring shift, and only then the remaining `calcMode`
values.

**Eight of the modes are modal: they save the mode they interrupted and restore
it on exit.** The slot is `previousCalcMode`, written by `fnAssign`
(`assign.c:706`), the four browsers (`registerBrowser.c:172`, `flagBrowser.c:71`,
`fontBrowser.c:102`, `asnBrowser.c:144`), `setConfirmationMode`
(`config.c:1381`), `displayBugScreen` (`error.c:422`) and the graph entry
(`graphs.c:311,314`). Exit assigns `calcMode = previousCalcMode`.

It is **one slot, not a stack**, and no writer checks whether the mode it is
saving is itself a modal one. Open a browser from a confirmation prompt and the
prompt's own restore target is overwritten. The only patch for this is a
special case for the timer at `keyboard.c:3784`, and it covers the browsers
only. Treat "modal over modal" as unsupported rather than as a bug to work
around.

Two mode values are worth knowing for the wrong reasons. `CM_ERROR_MESSAGE` (9)
has **no writer anywhere** - errors set `lastErrorCode` instead (`error.c:304`) -
yet five `switch` arms handle it (four in `keyboard.c`, one in `screen.c`).
`CM_NO_UNDO` (16), which `complexSolver()` holds while it runs
(`solver/graph.c:2118`), is in no `determineItem` branch, so a key resolved in it
would reach the bug screen at `keyboard.c:1665`. None is resolved there: while a
command runs, a key waits in the key buffer, and a command that polls the buffer
takes only EXIT or R/S from it and drops the rest (`exitKeyWaiting`,
`addons.c:1003`; Section 10).

## 6. The data model

**Registers are numbered, and the number decides the kind.** The map is
documented at `defines.h:1367-1388` and defined in the enum below it:

```
  0    - 99     global numbered registers          user
  100  - 111    lettered X Y Z T A B C D L I J K   user
  112  - 117    stat parameters M N P Q R S        user, read by distributions
  118  - 125    spare E F G H O U V W              user, no indirect access
  126  - 134    SAVED_REGISTER_* (UNDO)            not user accessible
  135  - 136    TEMP_REGISTER_1, TEMP_REGISTER_2_SAVED_STATS   not user accessible
  137  - 248    unused
  256  - 1999   named variables
  2000 - 2047   reserved variables
  7000 - 7098   local registers (99, LocR)
```

The RPN stack is the first four or eight lettered registers:
`getStackTop()` is `SSIZE8 ? REGISTER_D : REGISTER_T` (`defines.h:2441`). In
4-level mode A-D are ordinary user registers; in 8-level mode they are stack.
Code that walks the stack must use `getStackTop()`, never `REGISTER_T`.

I, J and K are the matrix index registers as well as user registers. That dual
role is a real source of defects; [debugging.md](debugging.md) s3 records two bugs
found there and the sentinel battery that finds them.

**There are two register numberings, and they are not the same.** A program step
stores a register in **one byte**, so a second enum exists purely for the
keystroke encoding:

| | C (`enum REG_NUMBERS`, `defines.h:1390`) | keystroke (`enum REG_NUMBERS_IN_KS_CODE`, `defines.h:1525`) |
|---|---|---|
| global numbered | 0-99 | 0-99 |
| lettered X..K | 100-111 | 100-111 |
| local `.00`-`.98` | 7000-7098 | 112-210 |
| stat M-S, spare E-W | 112-125 | 211-224 |

The two agree only for 0-111. The bridge is branchless arithmetic:
`regKStoC()` (`defines.h:1602`) and `regCtoKS()` (`defines.h:1610`).
Anything that reads or writes a program byte must convert; anything that touches
`globalRegister[]` must not.

Byte values 249-255 are not registers at all but TAM sentinels
(`defines.h:1572-1581`): `LOCAL_LABEL_VARIABLE` 249, `SYSTEM_FLAG_NUMBER` 250,
`VALUE_0` 251, `VALUE_1` 252, `STRING_LABEL_VARIABLE` 253, `INDIRECT_REGISTER`
254, `INDIRECT_VARIABLE` 255. This is why the local-register block had to move
out of the 0-255 range in the C numbering: 99 locals plus 112 low registers plus
seven sentinels do not fit in a byte any other way.

**A register is 32 bits and holds no value.** `registerHeader_t`
(`typeDefinitions.h:431-440`) is a union over one `uint32_t`:

```c
  unsigned pointerToRegisterData : 16;  // a BLOCK NUMBER, not a pointer
  unsigned dataType              :  4;  // dtLongInteger, dtReal34, ...
  unsigned tag                   :  9;  // angle bits 0-3, Polar bit 4, expFixed step 5-8
  unsigned readOnly              :  1;
  unsigned notUsed               :  2;
```

The 16-bit block number is the origin of the whole memory design, and the 4-bit
type field caps the type space at 16 values (`typeDefinitions.h:228`, "4 bits
(NOT 5 BITS)"); 11 are defined, 0-9 and `dtNumbers` at 15. The 9-bit `tag` is overloaded
per type: a real or complex keeps its angular mode and Polar bit in bits 0-4 and
a display-only exponent step, `expFixed`, in bits 5-8 (`EXP_FIELD_SHIFT`,
`registers.h:288`), while
a short integer's base and a long integer's sign use the low bits only - a long
integer's sign lives there, not in its data.

**Memory is a block pool addressed by those 16-bit indices.** `ram` is a
`uint32_t *` (`c47.h:341`), allocated once (`config.c:1872`). A block is 4
bytes: `BPB` is 2, `BYTES_PER_BLOCK = 1 << BPB` (`defines.h:2446-2447`),
`TO_BLOCKS(n)` rounds up (`defines.h:2448`). `C47_NULL` is 65535
(`defines.h:2452`), so the pool must stay below 65535 blocks:
`RAM_SIZE_IN_BLOCKS` is 16384 on old hardware and 65534 on new
(`defines.h:2279-2286`). `allocC47Blocks` / `freeC47Blocks` (`memory.c:76`,
`memory.c:116`) are accounting shims over `src/c47/core/freeList.c`, a best-fit
free-region allocator with no compaction.

`ram` is one flat array with three tenants:

```
  block 0                                                RAM_SIZE_IN_BLOCKS-1
  |                                                                        |
  +----------------------+---------------------------+-------------------+
  | reserved-variable    | free-list pool            | program memory    |
  | static area, 0..67   | (grows up from block 68)  | (grows DOWNWARD)  |
  +----------------------+---------------------------+-------------------+
```

The reserved-variable area is not allocated: its block offsets are baked into
the `const` table `allReservedVariables[]` (`registers.c:61-109`), and the pool
base is computed from the last of them (`config.c:1883`). Program memory
starts at the last block (`config.c:1916`) and `resizeProgramMemory`
(`memory.c:180-227`) grows it downward by shrinking the topmost free region,
which works only because the region array is address-sorted.

A register's value therefore lives in a pool block, and `reallocateRegister`
resizes it when the type or size changes. Two consequences a maintainer must
know:

- **A data block's size is recoverable only by reading the block itself** -
  a string's or long integer's length is in its own first block, a matrix's
  dimensions in its own header (`getRegisterMaxDataLengthInBlocks`,
  `getRegisterFullSizeInBlocks`, `registers.c:1304`, `:1373`). Corrupt one and the
  next free passes a wrong size to the allocator.
- An over-long write inside the pool is invisible to ASan and valgrind, because
  the pool is one `malloc`. That is why [debugging.md](debugging.md) s5 exists.

**GMP does not use the pool.** `allocGmp` rounds to block size for accounting
and then calls libc `malloc`; the `freeListAlloc` call is commented out
(`memory.c:144-154`), hooked in via `mp_set_memory_functions` (`c47.c:643`).
GMP never checks what its allocator returns, so a failed `malloc` or `realloc`
does not return: `gmpAllocFailed` shows the bug screen and resets the DM42, or
exits 255 on a host build (`memory.c:130-142`).
`c47MemInBlocks` and `gmpMemInBytes` track two disjoint heaps, and
`getFreeRamMemory()` reports only the pool. Long integers therefore consume host
heap that the pool's own accounting cannot see.

**Types dispatch through 10x10 tables.**
`NUMBER_OF_DATA_TYPES_FOR_CALCULATIONS` is 10 (`defines.h:1759`). The four
arithmetic operations are matrices of function pointers indexed by the types of
X and Y, declared in `c47.h:287-290` and defined in
`mathematics/addition.c:10` and its siblings, marked `TO_QSPI` so they land in
DM42 flash. `addition[dtA][dtB]()` is the whole of operator dispatch: there is no
switch forest.

### 6.1 Ownership, and the ways it goes wrong

The pool stores no allocation header, so **the caller is the authority on size**:
`freeC47Blocks(ptr, sizeInBlocks)` trusts the size it is handed
(`memory.c:116`), and `freeRegisterData` recomputes that size from the register's
*current* header (`defines.h:2442`). Change a register's type, string length or
matrix dimensions before freeing it and the wrong number of blocks is returned.
The mismatch detector is compiled out on the DM42, so on hardware the free list
is corrupted silently.

`reallocC47Blocks` (`memory.c:91`) **always moves** - `freeListRealloc`
allocates, copies, frees (`freeList.c:92-94`); there is no in-place growth. Three consequences a newcomer
meets in this order:

- **A linked matrix dies when its register is resized.** `linkTo*MatrixRegister`
  points `matrixElements` straight into the register's pool block. Anything that
  calls `reallocateRegister` frees that block (`registers.c:2291`) and the
  best-fit allocator hands it to the next caller immediately. `matrix.h:305-307`
  warns about this for `redimMatrixRegister`, and `:329` for
  `appendRowAtMatrixRegister` -
  but it is true of every path through `reallocateRegister`, including
  `initMatrixRegister`, `copySourceRegisterToDestRegister` and `clearRegister`.
- **Owned and borrowed matrices look identical.** `realMatrixInit` allocates and
  the caller must free; `linkTo*MatrixRegister` borrows and the caller must not.
  Both produce a `real34Matrix_t`. `realMatrixFree` frees unconditionally
  (`matrix.c:2233`), so calling it on a linked matrix frees the register's
  payload out from under the register.
- **Adding a named variable moves the table.** `allNamedVariables` is itself
  pool-allocated and grown one entry at a time (`registers.c:1008`), so any
  pointer into it is stale afterwards. The same applies to `currentLocalRegisters`
  across `allocateLocalRegisters`, which is why that function re-derives its own
  pointers and re-links the frame.

The rule underneath all four: **never cache a pointer derived from a register
across an allocation.** Every `REGISTER_*` accessor re-resolves through the
header on each use, and that is the contract, not an inefficiency.

## 7. The calculator's state

There is no state object. The calculator's state is the mutable globals
declared in `c47.h` (365 `extern` declarations in total) and visible to all 232
translation units - see [architecture.md](architecture.md) s3 for what that costs. What
follows is where the state that matters actually lives.

### The value state

| what | global | declared |
|---|---|---|
| registers 0-136 | `globalRegister[NUMBER_OF_GLOBAL_REGISTERS]` | `c47.h:358` |
| named variables 256-1999 | `allNamedVariables` (pointer into the pool) | `c47.h:344` |
| local registers 7000-7098 | `currentLocalRegisters` (behind the subroutine header) | `c47.h:355` |
| reserved variables 2000-2047 | `allReservedVariables[]`, a `const` table + fixed pool blocks | `registers.c:61` |
| the pool | `ram`, `freeMemoryRegions[MAX_FREE_REGIONS]` (50 on the DM42, 200 on the DM42n and every host build) | `c47.h:341`, `:359` |
| the indexed matrix | `matrixIndex` (+ registers I/J as the cursor) | `c47.h:285` |
| statistical sums | `statisticalSumsPointer` (28 sums at 75 digits) | `c47.h:339` |

I and J are **ordinary user registers on loan**, not private cursor storage:
anything that walks a matrix writes them, so a program using I or J for its own
arithmetic loses them across `INDEX`, the matrix editor, `STOVEL`/`RCLVEL` and
the element ops. The contract that makes that survivable is
`saveMatrixIndexState()` / `restoreMatrixIndexState()` (`matrixEditor.h:113`,
`:120`): open a shadow index, and **route every exit through the restore** -
while the shadow is open, a read of I or J sees the walking index rather than the
user's. A walker that returns early on an error path without restoring leaves the
user's cursor destroyed, and the symptom is a wrong result later with nothing
wrong at the point of failure.

The RPN stack is not a separate structure: it is
`globalRegister[REGISTER_X .. getStackTop()]`. Stack operations move 32-bit
descriptors, not data - `liftStack` shifts headers and frees the one that falls
off the top.

### The engine state

| what | global | declared |
|---|---|---|
| system flags | `systemFlags0` (a 64-bit word; `systemFlags1` follows) | `c47.h:599` |
| local flags | `currentLocalFlags` (32 per subroutine level) | `c47.h:342` |
| undo | `thereIsSomethingToUndo` + `SAVED_REGISTER_*` (126-134) | `c47.c:57` |
| last function | `lastFunc`, `lastParam` | `c47.c:14-15` |
| error | `lastErrorCode`, `errorMessageRegisterLine` | `c47.h:445`, `:352` |
| transient display note | `temporaryInformation` | `c47.h:447` |
| solver | `currentSolverStatus` (a bitfield: formula vs program, ready flags) | `c47.h:556` |

`lastErrorCode` is the error channel: functions return `void` and set the
global. Two normal paths clear it, neither of them the caller: `processKeyAction`
on any key but EXIT and BACKSPACE (`keyboard.c:2246`), and `showFunctionName()`
in the block that also takes `temporaryInformation` down (`screen.c:2349-2355`).
The other writes of zero, over fifty, are special paths: mode exits, the
`ERROR_RAM_FULL` undo fallback (`items.c:305`, `bufferize.c:1834`),
the `FLAG_IGN1ER` branch in `reallyRunFunction`, at `items.c:575-579`, a config
reset, a state restore.

### The programming state

| what | global | declared |
|---|---|---|
| program memory | `beginOfProgramMemory`, `firstFreeProgramByte`, `freeProgramBytes` | `c47.h:456`, `:457`, `:539` |
| the label index | `labelList` (rebuilt by `scanLabelsAndPrograms`) | `c47.h:370` |
| the program index | `programList` | `c47.h:372` |
| the edit/run cursor | `currentStep`, `programListEnd`, `pemCursorIsZerothStep` | `c47.h:380`, `c47.c:59-60` |
| run state | `programRunStop` (`PGM_*`: stopped, running, waiting, paused, single step, `defines.h:2154-2158`) | `c47.h:450` |
| the return stack | `currentSubroutineLevelData` - a linked list in the pool | `c47.h:338` |

`labelList` and `programList` are **derived state**: they are rebuilt from the
program bytes by `scanLabelsAndPrograms()` after any edit, load or restore. The
program bytes are the source of truth; the indices are a cache.

#### How a step is encoded, and who owns the grammar

A step is an opcode and a tail. The opcode is one byte below 128 and two
otherwise, the high bit of the first marking the wide form and the remaining 15
bits carrying the item number; `0x7fff` is `.END.`. The tail's length is not in
the step - it is derived from the item's `PTP_*` parameter class in `status`, and
for a literal from the type byte that follows the opcode.

Two functions own that derivation for the whole product:

| function | owns | declared |
|---|---|---|
| `paramTailBytes` | a parameter tail: a fixed byte count, or a length-prefixed one | `nextStep.c:23` |
| `literalTailBytes` | a literal tail, keyed by the type byte after `ITM_LITERAL` | `nextStep.c:89` |

Both return a count, or one of three sentinels - `PARAM_TAIL_INVALID`,
`PARAM_TAIL_LENGTH_PREFIXED`, `PARAM_TAIL_BASE_LENGTH_PREFIXED`
(`nextStep.h:14-16`). Every walker goes through them: `countOpBytes`
(`nextStep.c:111`) and `countLiteralBytes` (`nextStep.c:131`) size one step,
`findKey2ndParam` (`nextStep.c:172`) steps over a `KEY`/`42KEY` first parameter,
and `findNextStep` (`nextStep.c:151`) is the walker everything else calls. The
`.p47` loader's screening pass reuses the same two functions
(`_screenFileStep`, `saveRestorePrograms.c:112`) rather than carrying a second
copy, so a grammar change cannot desynchronise the reader from the writer.

**The invariant that keeps a walk in bounds is `programBytesAvailable`**
(`nextStep.c:12`): a step's length comes from the step's own bytes, so corrupt or
imported program memory can push a walk past the region, and every result is
required to land at or before `firstFreeProgramByte` - equal being the valid end
position. A walker that cannot satisfy it returns `NULL`, and every caller must
treat `NULL` as "stop", not as "step zero".

**What the screening pass does not check.** `_programFileRefused`
(`saveRestorePrograms.c:185`) walks a program file before anything is reserved
and refuses two things: an opcode at or above `LAST_ITEM`, and a declared label
name longer than `MAX_LABEL_NAME_LENGTH` (`defines.h:1310`). It does **not**
check that a parameter byte lies inside its item's declared range - see
[architecture.md](architecture.md), `tamMinMax`. A file is therefore
trusted for parameter values in a way keyboard entry is not, which is the
asymmetry to keep in mind when reading any handler that indexes with its
parameter.

### The UI state

| what | global | declared |
|---|---|---|
| the mode | `calcMode` | `c47.h:430` |
| shift | `shiftF`, `shiftG` (+ `lastshiftF`/`lastshiftG` snapshots) | `c47.c:50-53` |
| the menu stack | `softmenuStack[SOFTMENU_STACK_SIZE]`, depth 8, no stack pointer | `c47.h:345` |
| pending argument | `tam` (a `tamState_t`; `tam.mode != 0` means TAM is active) | `c47.h:463` |
| the input buffer | `aimBuffer` - **NIM and AIM share it** | `c47.h:385` |
| user key layout | `kbd_usr[37]` (persisted); `kbd_std` is a `calcModel` macro over `const` tables | `c47.h:351` |
| the frame buffer | `lcd_buffer` (240 rows x 52 bytes) | `c47.h:241` |
| refresh budget | `screenUpdatingMode` (a suppression bitmask) | `c47.h:455` |

Two of these carry more weight than their size suggests. `calcMode` decides who
owns the keyboard, so almost every input path begins `switch(calcMode)`. And
`tam.mode` is the whole of "a command is waiting for its argument".

### What persists

`.s47` state carries the register file, program memory, flags and `kbd_usr`.
`.d47` data files can also carry flags by name in a
`NAMED_FLAGS` section, written by `EXPFLn`, `EXPLFLn` and `EXPSFL` and read by
`IMPORTr` (AN0025). `backup.cfg` is simulator-only and model-conditional
(`saveRestoreBackup.c:31`).

Notably **`.s47` state does not carry `calcMode`** - only `calcModel` (the
hardware/keymap model) - so loading one cannot resume inside the matrix editor
or PEM. The simulator's `backup.cfg` is the exception: it carries `calcMode`,
`matrixIndex` and the matrix the editor has open (`saveRestoreBackup.c:344`,
`:443-446`), and `restoreCalc` resumes the mode it finds
(`saveRestoreBackup.c:1633-1673`). The derived indices (`labelList`,
`programList`) are not persisted either; they are rebuilt on load.

## 8. The HAL and portability

`src/c47/hal/` is six headers and no implementation: `audio.h`, `gui.h`,
`io.h`, `keys.h`, `lcd.h`, `print_ir.h`, 677 lines. Four adapter sets implement them:

```
  src/c47-gtk/hal/    audio.c gui.c io.c keys.c lcd.c print_ir.c (+ printerWindow.c)
  src/testSuite/hal/  audio.c gui.c io.c keys.c lcd.c print_ir.c
  src/c47-dmcp/hal/   audio.c io.c print_ir.c (+ console.c)
  src/c47-dmcp5/hal/  audio.c io.c print_ir.c (+ console.c)
```

The library calls the contract, not the platform: the save/restore files call
`ioFileOpen`, which exists only in the adapters. This is what makes the testSuite
possible - it runs the whole calculator with no window and no hardware.
`printerWindow.c` implements no HAL header: it decodes the HP 82240 byte stream
that `print_ir.c` hands it (`src/c47-gtk/hal/print_ir.c:48`) into the simulator's Ctrl+P
print-out window.

`keys.h` is the DMCP key buffer, sleep and timer API - `key_push`/`key_pop`,
`wait_for_key_release`, `sys_sleep`, `sys_timer_*` and the `calc_state`
`STAT_*` bits - declared for the targets that have no SDK; on DMCP it adds only
three inline shims over `dmcp.h` (`hal/keys.h:13-29`). The GTK adapter
implements it with a mutex-guarded buffer (`src/c47-gtk/hal/keys.c`) and runs the
calculator code on a thread of its own: the GTK thread pushes each key, and the
calculator thread pops it in `mainLoop`, as the keyboard interrupt and the
firmware do on the DM42 (Section 10). A PC key, and a mouse click that selects a
shift, travel through the buffer as a host event, a key code from
`KEY_HOST_EVENT_FIRST` (100) up (`hal/keys.h:92`). The testSuite's `keys.c`
keeps the buffer empty.

**Pixel drawing funnels through one function.** The screen is 400x240
(`defines.h:1632-1633`), 1 bit per pixel, and every pixel primitive is a
wrapper over `bitblt24`: `static inline` in `hal/lcd.h` on the host builds, and
on DMCP declared there and defined once, out of line, in `screen.c:72-84` to
save flash. The host form:

```c
  static inline void setBlackPixel(uint32_t x, uint32_t y) { bitblt24(x, 1, y, 1, BLT_OR,   BLT_NONE); }
  static inline void setWhitePixel(uint32_t x, uint32_t y) { bitblt24(x, 1, y, 1, BLT_ANDN, BLT_NONE); }
  static inline void flipPixel    (uint32_t x, uint32_t y) { bitblt24(x, 1, y, 1, BLT_XOR,  BLT_NONE); }
```

The shared frame buffer is `lcd_buffer` (`c47.h:241`), laid out as the DM42
hardware lays it out: 240 rows of 52 bytes, being a dirty flag, a row number,
and 50 bytes = 400 bits. On DMCP it is bound to the SDK's own buffer
(`c47.c:651`); on GTK it is host memory and `LCD_write_line` expands 1bpp to a
32-bit RGB24 surface that cairo draws. `screenData` is `PC_BUILD`-only - the
32-bit surface is a simulator artefact, written by the calculator thread and
painted by the GTK thread under `screenMutex` (`src/c47-gtk/hal/lcd.c:42`). The exception is the temporary overlay:
`screen.c` copies a line out of `lcd_buffer`, draws on the copy and pushes it
with `LCD_write_line` (`lineLoad`/`lineFlush`, `screen.c:678`), so the function
name (`drawFuncName`, `:771`), the PEM step line and the softkey shading
(`underline_softkey`, `:718`) never pass through `bitblt24` or enter
`lcd_buffer`; a band refresh restores the screen.

Note the input lines overlay the register lines rather than having their own
space: `Y_POSITION_OF_NIM_LINE` equals `Y_POSITION_OF_REGISTER_X_LINE`, and
`Y_POSITION_OF_TAM_LINE` equals `Y_POSITION_OF_REGISTER_T_LINE`
(`defines.h:1625-1626`). Refresh is budgeted, not unconditional:
`screenUpdatingMode` is a bitmask that lets callers suppress regions, and
`_refreshNormalScreen` early-exits when `calcMode == CM_NORMAL`,
`screenUpdatingMode != SCRUPD_AUTO` and `temporaryInformation ==
TI_SHOWNOTHING` (`screen.c:6200`).

Two qualifications matter when reading the code, both measured in
[architecture.md](architecture.md) s5 and s6:

- The HAL contract is the DM42 vendor's API (`hal/lcd.h:20-22` names
  `lcd_fill_rect`, `lcd_refresh`, `LCD_write_line` "from dmcp.h"). On DMCP the
  SDK provides them and no adapter is needed; every other target emulates the
  DM42.
- The HAL is not the portability layer. `PC_BUILD` and `DMCP_BUILD` conditionals
  are, and there are far more of them than there is HAL. Only one branch is
  compiled at a time, which is why CI building every target is load-bearing.

## 9. Subsystem map

| directory | holds | reached from |
|---|---|---|
| `src/c47` (root) | display, input, state, persistence, dispatch | everywhere |
| `mathematics/` | arithmetic, transcendental, matrix, prime, high-precision `xfn` | the item table; the 10x10 type tables |
| `distributions/` | statistical distributions | item table; read stat registers M-S |
| `logicalOps/` | and/or/xor/not/masks/bit rotation on short integers | item table |
| `solver/` | `solve`, `integrate`, `differentiate`, `graph`, `tvm`, `sumprod`, `equation` | item table; calls user programs and equations |
| `programming/` | decode, label scan, GTO/XEQ, next step, PEM, programmable menus | keyboard, item table |
| `ui/` | matrix editor, TAM parameter entry, tone | keyboard, via `calcMode` |
| `browsers/` | register, flag, font and assignment browsers | keyboard, via `calcMode` |
| `printing/` | IR printer output and its fonts | item table |
| `core/` | `freeList` allocator | `memory.c` |
| `hal/` | six platform contracts | the library; implemented per target |
| `c47Extensions/` | C47 additions over the inherited WP43 core: `addons`, `graphs`, `graphText`, `jm`, `keyboardTweak`, `radioButtonCatalog`, `textfiles`, `xeqm`, `inlineTest` | item table, keyboard |

### 9.1 Inside the subsystems

`mathematics/` - 131 `.c` + 132 `.h`, more files than the rest of the library
put together, and comparatively cold. The layout is mostly one operation per
file, a WP43 inheritance rather than a C47 decision: the median `.c` is 139
lines and 54 of the 131 are under 120. But "one function per file" is not a rule
the directory keeps. Seven files hold nearly half of the `.c` lines:

```
  matrix.c    9775      elliptic.c  2033      slvc.c      1280
  wp34s.c     4207      division.c  1506
  prime.c     2392      addition.c  1320
```

`matrix.c` alone is about a fifth of the directory and is the only mathematics
file in the repository's top ten by churn. `xfn.c` (1264 lines) is the
extended-precision engine that owns six registers as two triples: it works at
1071 digits for the default `XSDIGS` target of 1034, and `XSD` lowers both
(`xfnTargetDigits`, `xfnWorkingDigits`, `xfn.c:210-216`). `wp34s.c` carries
routines inherited from the WP34S engine.

`distributions/` - 16 distributions, each a `.c`/`.h` pair:

```
  binomial  cauchy   chi2      exponential  f        geometric  gev     hyper
  logistic  negBinom normal    pareto       poisson  t          uniform weibull
```

They read their parameters from the stat registers M-S, which is why storing
your own data there silently feeds garbage to them (Section 6).

`logicalOps/` - 11 operations on short integers, one pair each: `and`, `or`,
`xor`, `nand`, `nor`, `xnor`, `not`, `mask`, `countBits`, `rotateBits`,
`setClearFlipBits`.

`solver/` - `solve` (Brent, optionally Newton), `integrate` (double-exponential
tanh-sinh, not Romberg), `differentiate` (finite-difference stencils), `graph`,
`tvm`, `sumprod`, `isumprod`, `equation`, plus `finite_differences.h`.

`programming/` - `decode`, `lblGtoXeq`, `manage`, `nextStep`, `input`, `clcvar`,
`programmableMenu`, `structured` (structured programming: IF/ELSE/ENDIF and
loops, behind `OPTION_STRUCTURED_PGM`).

`browsers/` - `registerBrowser`, `flagBrowser`, `fontBrowser`, `asnBrowser`.

`printing/` - `print` plus two font-data files (`martelFonts`, `printerFont8`).

`ui/` - `matrixEditor`, `tam`, `tone`. `core/` - `freeList`. `hal/` - six
headers, no `.c`.

`c47Extensions/` is where the fork's **new files** live - not the seam. The seam
is hand-marked with `//JM` comments, and of 812 lines carrying one across 53
files only **87 are inside `c47Extensions/`**; the other 725 are edits in the
inherited core, led by `items.c` (152), `keyboard.c` (111) and `screen.c` (80). Treat the
inherited core as forked, not pristine: that is what the marker convention exists
to record. `c47Extensions/` holds the additive layer; its header still reads
`Copyright The WP43 and C47 Authors` (`c47Extensions.h:2`). The split is visible
in the grapher: the rendering and plot-mode half is `c47Extensions/graphs.c`,
while the sampling and solver engine stayed in the inherited `solver/graph.c`.
It is 19 files and 9864 lines, and `addons.c` is among the hottest files in the
repository.

**How the solver family calls user code.** Values are passed in registers, not
arguments. `solve`, `integrate` and `differentiate` do the same four steps: put
the trial value in `REGISTER_X`, call `fnFillStack` so the callee sees it
throughout the stack, branch on `currentSolverStatus &
SOLVER_STATUS_USES_FORMULA` to either `parseEquation(...)` or
`execProgram(<label>)` (`programming/lblGtoXeq.h:33`), then read the result back
out of `REGISTER_X` with `lastErrorCode` as the error channel. The grapher's
sampler branches on `SOLVER_STATUS_RPN_GRAPHER` instead (`solver/graph.c:73`),
and `sumprod` and `isumprod` run a program only. There is no
general `execute_rpn_function`: the one function of that name is the grapher's
own sampler (`solver/graph.c:54`), private to that file.

## 10. Control flow: a key press to a screen

```
  GTK button / DMCP key / t47 press
        |
        v  key_push into the key buffer      GTK: keyPushKey, src/c47-gtk/hal/keys.c:102
  mainLoop, or keyDispatchNow for t47        c47.c:963, src/c47-gtk/hal/keys.c:275
        |  keyBuffer_pop -> processKeyCode(key code)                   c47.c:830
        v  btnPressed (codes 1-37; 38-43 go to btnFnPressed)           keyboard.c:1749
  determineItem(key)    resolve shift, pick a field of calcKey_t  keyboard.c:1507
        |                kbd_usr[] if FLAG_USER else kbd_std (a calcModel macro)
        |                AIM  -> primaryAim / fShiftedAim / gShiftedAim
        |                TAM  -> primaryTam            (no shift in TAM)
        |                else -> primary / fShifted / gShifted
        v
  item number
        |
        +--> processKeyAction(item)   mode-specific interception only  keyboard.c:2232
        |      calcMode owns it? -> bufferize.c (NIM/AIM) | ui/tam.c (TAM)
        |                           ui/matrixEditor.c (MIM) | programming/ (PEM)
        |
        v  (ON KEY RELEASE, code 0)  btnReleased -> runFunction  keyboard.c:1888, :2129
  runFunction(item)                                                 items.c:628
        |  param in TM_VALUE..TM_CMP ? -> tamEnterMode(); return    items.c:694
        |     ... later ... tamProcessInput() -> reallyRunFunction(op, value)
        |  calcMode == CM_PEM ? -> addStepInProgram(item)        items.c:716-754
        v
  reallyRunFunction(item, param)   saveForUndo, hourglass, lastFunc  items.c:239
        v
  indexOfItems[item].func(param)   THE indirect call                 items.c:396
        |
        v
  the command           registers.c / stack.c / mathematics/...
        |                operator dispatch: addition[typeX][typeY]()
        v
  refreshScreen(source) switch(calcMode) -> _refreshNormalScreen    screen.c:6403
        v
  setBlackPixel -> bitblt24(...)   the pixel choke point            hal/lcd.h:130
        v
  lcd_buffer -> hal/lcd.h -> the platform adapter
```

Three things surprise most readers:

- **Most items execute on key release, not press.** `processKeyAction` only
  intercepts mode-specific input; the general path is `btnReleased` ->
  `runFunction`, and a softkey goes `btnFnReleased` -> `btnFnClicked` ->
  `executeFunction` -> `runFunction`. Long-press works because of this.
- **An item "takes an argument" purely by its `param` field.** If
  `indexOfItems[func].param` falls in `TM_VALUE..TM_CMP` (`defines.h:1885-1906`),
  `runFunction` diverts to `tamEnterMode` and returns; the argument arrives via
  later keys resolved through `primaryTam`, and TAM finally calls
  `reallyRunFunction` directly, bypassing `runFunction` so it cannot re-enter
  TAM.
- **In PEM most items are recorded, not run.** `runFunction` calls
  `addStepInProgram(func)` instead of executing, subject to an exception list.

### 10.1 What the diagram cannot show

**The firmware and the interactive simulator share one key loop.** The DM42's
keyboard and, on the simulator, the GTK thread only push key codes into the key
buffer, a press as its key code and a release as 0. `mainLoop` pops them - on the
simulator on a calculator thread of its own (`calcThreadMain`,
`src/c47-gtk/c47-gtk.c:67`) - and hands each to `processKeyCode`. A key that
arrives while a command runs waits there, and a command that polls the buffer
takes only EXIT or R/S from it and drops the rest (`exitKeyWaiting`,
`addons.c:1003`). A script runs no
main loop, headless or not: `press` pushes the press and drains it with
`keyDispatchNow`, then does the same for the release (`clickKey`,
`dsl.c:911-916`; headless, a PC character goes in as a host event,
`scriptInjectKeyHeadless`, `src/c47-gtk/gtkGui.c:2163`).

**The item survives the press only in a global.** `showFunctionName` stores it -
`showFunctionNameItem = item` (`screen.c:2331`) - and `btnReleased` reads it back
(`keyboard.c:1965-1966`). Nothing else carries the item between the two halves of
a key press, so anything that clears that global mid-press cancels the command.

**Digits are the exception: they act on press.** `processKeyAction` consumes
`ITM_0`..`ITM_9`, `ITM_PERIOD` and `ITM_EXPONENT` immediately and sets
`keyActionProcessed` (`keyboard.c:2652-2666`), so they never reach the release path.
Every other item defers. Typing is therefore a different code path from
commanding, not a special case of it.

**The stack lifts when number entry opens, not when it closes.** `calcModeNim`
calls `liftStack()` and then zeroes X (`calcMode.c:253`), so the display already
shows a pushed stack while you are still typing. `closeNim` re-arms the *next*
lift with `setSystemFlag(FLAG_ASLIFT)` as its first statement
(`bufferize.c:2950`). That is why ENTER, which clears `FLAG_ASLIFT`, makes the
following digits overwrite X instead of pushing.

**Errors are polled, never returned.** No function in the dispatch chain returns
a status. `displayCalcErrorMessage` sets `lastErrorCode`, and each layer tests it
afterwards: `reallyRunFunction` restores the undo snapshot only when it took one
for this step (`undoSavedThisStep`, `items.c:576-586`) - it takes none while a
program runs unless `FLAG_IGN1ER` is set, so a failing program step leaves the
stack as the step left it - and `runProgram` breaks out of its loop without
advancing the step
(`lblGtoXeq.c:1036-1057`), which is why a stopped program rests on the offending
line.

**The next key press clears the error and executes.** Any item except EXIT and
BACKSPACE zeroes `lastErrorCode` on the way in (`keyboard.c:2246`), so dismissing
an error and acting on it are the same keystroke - there is no acknowledge step.

**`refreshScreen` is not a pure renderer and not idempotent.** It pushes
softmenus, can write `calcMode`, and on exit latches
`SCRUPD_MANUAL_STATUSBAR | SCRUPD_MANUAL_STACK | SCRUPD_MANUAL_MENU` at the end
of `_refreshNormalScreen`, at `screen.c:6375`, so an immediate second call is close to a no-op until
something clears those bits. Register lines are drawn T, Z, Y, X in that order
and the order is load-bearing.

The corpus enters below this: a `Func:` line calls the `fn*` function and an
`Item:` line calls `reallyRunFunction` (`testSuite.c:8227-8245`), so neither
reaches the keyboard, TAM or PEM layers. It asserts the text the display code
produces - the X line (`DSX`, `DLX`), a matrix editor cell (`MEC`), the printer
stream (`PRX`) - but no pixel outside the plot files. `t47` enters at
`reallyRunFunction` for `item` and `xeq`, and at the key buffer for `press`
(`clickKey`, `dsl.c:911`), headless included; [testing.md](testing.md)
s3 covers the keyboard drivers.

A user program enters at the same place. Programs are a raw byte array at the
top of `ram` (Section 6), encoded as item numbers: one byte below 128, otherwise
two, `(itm>>8)|0x80` then `itm&0xff`, capping the encodable item at 0x7fff.
`.END.` is the two-byte sequence `255,255`. Running a step decodes the item and
its stored parameter and calls `reallyRunFunction` (`lblGtoXeq.c:358` onwards),
so a program step joins a key press at `reallyRunFunction`, below the TAM and
PEM diversions in `runFunction`. `scanLabelsAndPrograms()`
(`programming/manage.c:120-238`) rebuilds the label index after any edit or
load.

The return stack is not fixed-depth: XEQ pushes a `subroutineLevelHeader_t` into
the block pool as a doubly-linked list (`typeDefinitions.h:480-490`), so nesting
is bounded by free RAM and exhaustion raises `ERROR_RAM_FULL`
(`lblGtoXeq.c:190-195`). `LocR` appends local flags and registers behind that
header in place (`allocateLocalRegisters`, `registers.c:711`), which is why local registers are numbered
7000-7098 rather than living in `globalRegister[]`.

## 11. How the parts connect

Two mechanisms carry almost all of the coupling.

**The item table.** Everything that can invoke a command addresses it by item
number and nothing else: `keyboard.c` for keys, `softmenus.c` for menus,
`programming/` for program steps, `ui/tam.c` when an argument completes, and the
testSuite corpus and the t47 DSL for tests. None of them names a function.
`items.c` then dispatches to most of the library's files;
[architecture.md](architecture.md) Annex C carries the measured count.

**The type tables.** `addition[][]` and its three siblings connect every
arithmetic entry point to every numeric type implementation, indexed by the data
types of X and Y. There is no switch forest.

Both are good design, and both are why the codebase is one knot. Because
`item_t.func` is a function pointer, linking the table links the calculator.
Every command calls back into `items.c`, `registers.c`, `flags.c` and `error.c`,
so the fan-out returns. And the base services call upward: `flags.c` and
`error.c` notify the UI directly, so the bottom of the graph reaches the top.

The resulting dependency graph - one strongly connected component holding almost
every link unit - is measured in [architecture.md](architecture.md) s9, which also
sets out which edges close the cycle and what each would cost to cut. Read it
before proposing any structural change - but note that its Sections 10 to 12 are
assessment and an unadopted proposal, not an upstream plan.

## 12. Runtime resources

`res/` ships with the application and several entries are load-bearing at run
time, not decoration:

- `res/c47_pre.css` - the GTK simulator calls `exit(1)` if it cannot open this,
  and the path is cwd-relative. The simulator must be run from the repository
  root.
- `res/PROGRAMS/` - the demonstration programs, three files each: the `.p47u`
  source, the `.p47` that `rejig` assembles from it, and the `.rtf` that `t47`
  exports after a `READP`. Its `Makefile` regenerates the last two and the
  `Example-programs.txt` index, and all three are committed.
- `res/STATE/`, `res/DATA/` - saved state and data files.
- `res/testPgms/testPgms.bin` - a tracked fixture the corpus needs; its absence,
  or a copy that lags the item table, fakes a dead program engine
  ([testing.md](testing.md) s5).
- `res/keymaps/`, `res/fonts/`, `res/offimg/`, `res/tone/`, `res/dmcp/`,
  `res/dmcp5/`, `res/combo/`.
- `res/SCRIPTS/` - the t47 DSL's own reference, `cli_automation_examples.txt`.
  Read it before writing a script ([testing.md](testing.md) Section 2).

File formats and paths are declared in one place, `src/c47/hal/io.h`: `.s47`
state in `STATE/` (`io.h:11-12`), `.d47` data in `DATA/` (`io.h:14-15`), `.p47`
programs in `PROGRAMS/` with `ALLPGMS/` for bulk export (`io.h:17-20`), `.txt`
and `.rtf` human-readable exports (`io.h:21-22`), `SAVFILES/C47.sav` (`R47.sav` on an R47 build, `io.h:24-31`),
`LIBRARY/C47.dat` (`io.h:33-34`). `.p47` is plain ASCII: one decimal byte per
line after a six-line header.

The I/O HAL allows **a single open file at a time** (`io.h:85-87`) - 15 abstract
paths (`io.h:51-67`) and one `ioFileOpen`/`Write`/`Read`/`Seek`/`Close` set
(`io.h:92-126`). `backup.cfg` is simulator-only and model-conditional
(`saveRestoreBackup.c:31`).

## 13. Risks and open points

- **The spreadsheet inputs.** Keyboard layout, CONFIG defaults, unit conversions
  and item indices have their design source of truth in binary `.xlsx` under
  `src/index spreadsheet/`. Provenance is not diffable, and CI builds xlsxio from
  source to read one of them. Two filenames carry their own staleness warnings.
- **One branch is compiled at a time.** `PC_BUILD` and `DMCP_BUILD` code is not
  type-checked by the other target's build. Only CI compiling every target
  catches that.
- **Presentation is asserted as text, not pixels, outside the plots.** Only
  `graphs_cov.txt` and `nested_cov.txt` assert pixels, by hashing a rendered
  bitmap. The corpus asserts the text `display.c` and `screen.c` produce for the
  X line, a stack line, a matrix editor cell and the printer stream; the status
  bar, the softmenus and every other pixel are verified by human inspection.
  [testing.md](testing.md) s1 owns this.
- **Not verified here.** This page was read against the tree at its audit
  basis. One build was run for it, `make simc47 t47`, to read the include paths
  out of its compile commands and to drive `press` headless; nothing else was
  executed. The subsystem responsibilities in Section 9 are from directory
  contents and call sites, not from an exhaustive read of all 233 library `.c`
  files.

## References checked

- Upstream c43 `master` at the audit basis: `README.md`, `BUILD.md`, `Makefile`, `meson.build`,
  `meson_options.txt`, `.gitignore`, `.gitlab-ci.yml`, `src/c47/c47.h`,
  `src/c47/c47.c`, `src/c47/defines.h`, `src/c47/typeDefinitions.h`,
  `src/c47/items.h`, `src/c47/memory.c`, `src/c47/config.c`,
  `src/c47/registers.c`, `src/c47/core/freeList.c`, `src/c47/hal/io.h`,
  `src/c47/hal/keys.h`, `src/c47-gtk/hal/keys.c`, `src/c47-gtk/c47-gtk.c`,
  `src/c47/keyboard.c`, `src/t47/dsl.c`, `src/generated/README.md`,
  `src/c47/saveRestoreBackup.c`, `src/c47/programming/manage.c`,
  `src/c47/programming/lblGtoXeq.c`, `src/c47/solver/graph.c`,
  `src/c47/c47Extensions/c47Extensions.h`, `src/c47/ui/matrixEditor.c`,
  `src/c47/mathematics/addition.c`, `src/c47/meson.build`,
  `src/c47-gtk/meson.build`, `src/c47-dmcp/meson.build`,
  `src/c47-dmcp5/meson.build`, `src/ttf2RasterFonts/ttf2RasterFonts.c`,
  `src/generateCatalogs/meson.build`, `src/testSuite/meson.build`,
  `src/t47/meson.build`, `dep/meson.build`, `subprojects/gmp-6.2.1.wrap`.
- [architecture.md](architecture.md), for the physical architecture, at
  its own audit basis.
- [build.md](build.md), [debugging.md](debugging.md).
- Upstream `docs/appnotes/sources/AN0025_d47_File_Format/` holds the
  first-party spec for the `.d47` record layout, the `NAMED_FLAGS` section
  included; its filenames carry dates, so list the directory rather than citing
  a file.
