# Glossary

Audit basis: upstream `902dd5f741f7ccecc7a52d073980601f4bf300e9`, 2026-11-27.

The words the rest of this set uses without stopping to define them, in tiers
that must not be confused:

- **Section 1 is the calculator's vocabulary.** Upstream owns it. If a
  definition here disagrees with the c43 source, the source wins and this page
  is the bug.
- **Section 2 is this repository's vocabulary.** We invented it. None of it
  appears in the product, and upstream is not obliged to agree with any of it.
- **Section 4 is the testing field's vocabulary.** Neither tree owns it; it is
  defined by published literature, which is exactly what makes it worth using.
  A term there is searchable outside both repositories, and a lane name is not.

A reader who cannot tell which tier a word is in will look for `lane` in the c43
source and not find it. That is the failure this split exists to prevent.

**These tiers are for this repository's own pages.** Text sent to upstream c43 -
a code comment, a corpus comment, a commit message on a c43 branch, a merge
request body - takes upstream's vocabulary instead, and upstream `AGENTS.md`
section 8.3 refuses a list of words outright and gives the replacement for each.
Several words below are on that list, `oracle` among them, where upstream writes
`independent computation`. Words here are not wrong; they are this repository's,
and they stop at its edge. `scripts/test/run-upstream-contract.sh` checks a
draft against the list.

Every entry names the file that defines it. **No entry carries a count**, even
where the source has one: an item-space bound or a flag count is a number
upstream moves, and [architecture.md](architecture.md) already owns the
measured figures with the method for re-deriving them.

**What this page does not cover.** It defines terms; it does not explain
subsystems. For what the item table costs, see
[architecture.md](architecture.md); for where a symbol lives, see
[codebase.md](codebase.md); for what a detector does, see
[debugging.md](debugging.md).

## 1. The calculator's terms

Line numbers are at the audit basis above and rot faster than the definitions
do; grep the symbol if a citation misses.

| term | what it is |
|---|---|
| **item** | one addressable calculator function or menu entry: a row of `item_t` carrying a function pointer, a param, catalog and softmenu names, TAM bounds and a status word (`src/c47/typeDefinitions.h:623`) |
| **the item table** | the single flat array `indexOfItems[]`, indexed by item ID, placed in QSPI flash on hardware (`src/c47/items.c:1920`) |
| **`LAST_ITEM`** | the upper bound of the item ID space (`src/c47/items.h:3665`). Also the `INVALID_MENU` sentinel - see the collisions below |
| **softmenu** | a six-column menu descriptor: an ID, a count and a pointer to its items (`src/c47/typeDefinitions.h:543`) |
| **TAM** | the mode that collects an item's argument after its key is pressed - a register number, a digit count. `tam.mode` non-zero means the calculator is in it (`src/c47/typeDefinitions.h:703`), run by `src/c47/ui/tam.c`. The C source never expands the acronym; upstream's manual calls it "transient alpha mode" (`docs/manual/tex/16-programming.tex:883`) |
| **nim** | Numeric Input Mode: `calcMode == CM_NIM`, the state while digits are being typed into X (`src/c47/defines.h:1846`) |
| **AIM, PEM, EIM, MIM** | the other input modes - Alpha, Program Entry, Equation Input, Matrix Input - all `calcMode` values alongside `CM_NIM`; the comment on each `#define` spells the mode out (`src/c47/defines.h:1845-1857`) |
| **`calcMode`** | one byte holding which top-level UI mode the calculator is in (`src/c47/c47.h:430`, values at `src/c47/defines.h:1844`) |
| **reg X, the stack** | `REGISTER_X` to `REGISTER_T`, the first four of the lettered registers (`src/c47/defines.h:1394`) |
| **lettered registers** | the fixed block that holds the stack, `L`, and `I`/`J` (`src/c47/defines.h:1393`). **Not** the same as named variables |
| **named variables** | a separate, user-named ID space well above the lettered block (`src/c47/defines.h:1452`) |
| **`I` and `J`** | the matrix index registers, inside the lettered block (`src/c47/defines.h:1403`) |
| **flags** | two disjoint sets with separate APIs: user flags via `getFlag` and system flags via `getSystemFlag` (`src/c47/flags.h:29`). A number is meaningless without knowing which set it indexes |
| **`real34` / `complex34` / longint** | the numeric payloads: `decQuad` (34 digits), a pair of those, and GMP's `mpz_t` (`src/c47/realType.h:13`, `src/c47/longIntegerType.h:23`). Their type tags are `dtReal34`, `dtComplex34`, `dtLongInteger` (`src/c47/typeDefinitions.h:212`) |
| **HAL** | hardware abstraction layer: the adapters between the calculator core and a platform. [architecture.md](architecture.md) Section 5 owns what it does and does not cover |
| **DMCP, DMCP5** | SwissMicros' firmware platforms - DMCP for the DM42, DMCP5 for the newer board, selected by the `DMCPVERSION` Meson option (read at `meson.build:46` in the clone) |
| **QSPI, `TO_QSPI`** | the DM42's external flash, and the attribute that places a const table there rather than in scarce internal memory (`src/c47/items.c:1920`) |
| **the arena** | the firmware allocator's own heap, which every C47 `malloc` comes out of - including the one that creates the pool. A DMCP term by behaviour, not by name: nothing in c43 calls it this. [memory.md](memory.md) has its bounds per target |
| **`DMCP_PACKAGE`, a package** | one of four DM42 builds that trade functions for internal flash, selected by the Meson option of that name (`src/c47/defines.h:162`; the selection block runs to `:166`). Same memory model, different code built - so "the DM42's largest frame" is a per-package answer |
| **`OLD_HW` / `NEW_HW`** | the macros that pick the hardware memory model (`src/c47-dmcp/meson.build`, `src/c47-dmcp5/meson.build`). A **host build defines neither**, and takes the `NEW_HW` values for the pool - which is why a simulator run cannot reproduce a DM42 memory limit |
| **`.p47`, `.s47`, `.d47`** | the keystroke-program, saved-state and data file extensions (`src/c47/hal/io.h:20`, `:12`, `:15`) |
| **`SNAP`** | the item that captures the LCD to a bitmap (`src/c47/items.h:1449`), run by `fnSNAP` (`src/c47/screen.c:6646`), which the testSuite build compiles with a frozen clock. The empty `fnSNAP` at `src/c47/items.c:1533` belongs to the catalog and testPgms generators only. A `SNAP` step that never runs writes no bitmap, which is why the corpus removes the target before each capture |
| **SHOI, ShoI** | short integer: `dtShortInteger` (`src/c47/typeDefinitions.h:220`), the fixed-width type base mode shows; upstream's d47 format note AN0025 spells it out. `displayStackSHOIDISP` (`src/c47/c47.h:434`) is a separate setting: how many stack lines a short integer in X repeats across in base mode |

### c47, r47 and t47 are not three of the same thing

The set names them in one breath, and the source does not treat them alike:

- **`c47` and `r47` are runtime keyboard models**, chosen from `calcModel`
  (`src/c47/c47.h:239`); the R47 family is tested with `isR47FAM`
  (`src/c47/defines.h:806`).
- **`t47` is a build**, not a model: a compile-time `T47` define that strips the
  debug options (`src/c47/defines.h:576`) plus a Jim/Tcl front end
  (`src/t47/dsl.c`).

That asymmetry is why `make t47` alone gives you the R47-based binary - the
target picks a *model* you did not ask for. [build.md](build.md) owns the
fix (`make simc47 t47`).

## 2. This repository's terms

None of these appear in the c43 source. Where a script owns the definition, the
script wins.

| term | what it is |
|---|---|
| **lane** | one CI job: a `scripts/test/run-*.sh` script that runs unchanged locally, with the workflow as a thin caller. [ci.md](ci.md) owns the catalogue |
| **the corpus** | the regression `.txt` files the testSuite replays, plus the `*_cov.txt` extensions. **The fuzz lanes reuse the word** for a libFuzzer seed corpus, which is a different thing |
| **driver** | one of the three ways to express a test - a testSuite `.txt` file, a `t47` DSL script, or an in-C `*Cov` function. [testing.md](testing.md) owns the ranking |
| **baseline** | a checked-in file of accepted findings a lane diffs against: a new finding fails, a vanished one is reported as a likely fix (`scripts/test/run-leakscan.sh`) |
| **ratchet** | a floor that rises with what it measures and is lowered only with the accepted regression written beside it. The coverage floors are one (`scripts/test/coverage-floors.txt`); the leak scanner's high-water bound is an unrelated second |
| **high-water bound** | the leak scanner's running extreme - the least free memory and the most GMP ever seen - so only growth past the previous extreme is reported (`scripts/test/tooling/leakscan.patch`). Assigning it unconditionally is what invented the `toReal` finding; [writing.md](writing.md) tells that story |
| **gate vs report-only** | whether a lane fails CI on a finding or merely publishes it. [ci.md](ci.md) owns which lanes are which, and says plainly that the reason for the report-only five is not recorded |
| **sector** | a named group of source files coverage is aggregated over, so a floor can be set per subsystem (`scripts/test/coverage-floors.txt`). Sector percentages and the global floor use **different denominators** |
| **false pass** | a run that produced *fewer* findings because it died early, so the baseline diff passes. Guarded by completion sentinels in the lane scripts. [debugging.md](debugging.md) owns the catalogue |
| **negative control** | a run against the **unfixed** tree that must show the bug, proving the check can fail at all. A gate that has never fired is not a gate. **No script enforces this** - it is a discipline, stated in [AGENTS.md](https://github.com/ppigazzini/c47-r47-ci/blob/main/AGENTS.md) |
| **the pool** | this set's name for the calculator's own heap. **It is not a c43 term**: the source calls it the free list and free memory regions, and allocates from it with `allocC47Blocks` (`src/c47/memory.c:76`). Do not grep the product for "pool" and conclude it is absent |
| **the canary, `POOL_GUARD`** | a by-hand patch that writes a position-dependent value around each allocated block to catch an overrun *inside* the pool - the class ASan and Valgrind are structurally blind to. Not a lane. [debugging.md](debugging.md) Section 5 owns it |
| **the MSP band** | this set's name for the gap between a DMCP target's initial MSP and the top of the firmware data below it. It is the **handler and boot** stack, not a program's: SVCall and PendSV write PSP, so thread mode runs on a task stack. Naming it "the C stack" is the mistake [memory.md](memory.md) Section 3 exists to prevent |
| **task stack** | the stack a program actually runs on: `malloc`'d by the scheduler out of the firmware arena, so it competes with C47's pool and with every GMP long integer. Its size is not in the firmware image and is **not measured** - only its ceiling is |
| **level** | one nested engine evaluation, and the unit stack cost is quoted in: the frames between re-entering `execProgram` and reaching the kernel. Multiply by the runtime nesting cap (`MAX_ENGINE_NESTING_DEPTH`, `src/c47/defines.h`, which bounds PLOT, INT and SOLVE together and differs per target), compare against the task-stack ceiling (`scripts/test/stackprof-baseline.txt`) |
| **tail-call aware** | of a chain sum: a member whose only edge onward is a branch has run its epilogue first, so its frame is gone before the callee's exists and must not be charged. Charging it reads 24-32 B high per level on an optimised build, and nothing at all on the `-O0` simulator |
| **cut** | a call-graph edge deliberately dropped so a recursive engine yields a per-level number. A declared input that the profiler prints - unlike a walk that prunes back edges silently and reports a finite bound for something unbounded |
| **sweep** | driving one operation across every item, or every stack type, to find the case that breaks. Not a garbage-collection term |
| **tooling overlay** | a not-yet-upstream patch under `scripts/test/tooling/` applied onto the freshly synced clone, because this repo may not carry product code |
| **`HARNESS_WORK`** | the single scratch root every lane derives its paths from. Two lanes sharing one destroy each other's clone (`scripts/test/lib/common.sh`) |
| **`UPSTREAM_COMMIT`** | a full 40-character SHA pinning the product clone; empty means resolve `UPSTREAM_REF`. It is what turns any lane into a bisect probe (`scripts/test/lib/common.sh`) |

## 3. Words that mean two things

Each of these has cost someone time. The entry is the disambiguation, not the
definition.

| word | meaning A | meaning B |
|---|---|---|
| **`LAST_ITEM`** | one past the last real item ID | the `INVALID_MENU` sentinel (`src/c47/items.h:3674`) |
| **softmenu** | the descriptor struct, and the global array | the bottom row on screen. A third type, `softmenuStack_t`, is the display stack (`src/c47/typeDefinitions.h:565`) |
| **TAM** | the argument-entry mode | a bezel state, and a display line (`src/c47/defines.h:1618`) |
| **tag** | the `dataType` enum in a register header (`src/c47/typeDefinitions.h:435`) | the adjacent 9-bit `tag` field in the same word: a short integer's base or a long integer's sign in its low bits, a real or complex value's angular mode in bits 0-3 and the Polar flag in bit 4, and the expFixed exponent step in bits 5-8 (`src/c47/typeDefinitions.h:436`) |
| **`I`** | the matrix index register | `FLAG_I`, at the same numeric index in a different space (`src/c47/defines.h:1022`) |
| **`calcMode`** | the global UI mode | a member of `softmenuStack_t` holding the parent mode (`src/c47/typeDefinitions.h:572`) |
| **nim** | Numeric Input Mode | the `const char *nim` argument of `displayNim` (`src/c47/screen.h:259`) |
| **register** | a lettered register, including the stack | a named variable, in a wholly separate ID space |
| **corpus** | the testSuite regression files | a libFuzzer seed corpus |
| **ratchet** | the coverage floors | the leak scanner's high-water bound |
| **high-water** | the leak scanner's pool and GMP extremes, in this repo | the stack depth upstream's `tools/hwtest/stack-watermark` reads back off a painted marker, on the calculator ([memory.md](memory.md) Section 8.1). Different tree, different resource, and one of them is not a lane |
| **driver** | one of the three ways to write a test | `--keyscan`, the state-machine driver |
| **guard** | the `POOL_GUARD` canary | the `build.guard` build directory, and ordinary "guarded by" prose |

## 4. The testing field's terms

No file in either tree defines these; the literature in
[references.md](references.md) does, and
[testing.md](testing.md) Section 8 says which check here is which. They
are worth learning as names rather than descriptions: each one is the handle for
a known failure mode, and two of them describe checks that are worse than
absent.

| term | what it means | what it is here |
|---|---|---|
| **oracle** | whatever decides that an observed result is correct | the `Out:` value, the mpmath vector, the round trip, or nothing at all |
| **specified oracle** | correctness read off a specification | a case whose expected value comes from the decimal-arithmetic spec or from exact mathematics |
| **derived oracle** | correctness read off another artifact | `numeric_diff_cov.txt`, whose vectors come from mpmath |
| **implicit oracle** | needs no reference: some outcomes are wrong on their face | a crash, a sanitizer report, the end-of-run GMP balance |
| **differential testing** | drive two implementations with one input and diff | rule 6.7 |
| **metamorphic relation** | a property relating two runs, rather than a pinned value | `fnStateRoundtrip`: save, load, registers survive |
| **characterization test** | pins *current* behaviour; explicitly not a correctness claim | every `*-baseline.txt`, and the bitmap hash in `graphs_cov.txt` |
| **mutation testing** | inject a defect, require the check to go red | the negative-control rule (rule 7.7) |
| **lost test** | a test that exists and is in no suite the build runs | a corpus file named in no `testSuiteList.txt` entry |
| **preprocessing seam** | a compile-time switch that makes the code under test differ from the code that ships | `TESTSUITE_BUILD`, and the 159-digit solver options the host defines and the firmware does not |
| **fake** | a double with a working implementation and a shortcut; the test then measures the double | the simulator, whose memory model is not the DM42's ([memory.md](memory.md)) |
