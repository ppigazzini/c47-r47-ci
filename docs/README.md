# c43 Developer Documentation

## Overview

This repository is the **CI and test harness for upstream c43**. The product it
builds is **C47**, a high-precision RPN scientific calculator for the
SwissMicros DM42 family, descended from WP43. The repository is named `c43`; the
application is called C47.

The product source is not here. It lives upstream on GitLab at
<https://gitlab.com/rpncalculators/c43>, and every lane that tests the product
resolves that upstream commit at runtime, clones it, and builds it. This documentation
therefore covers two things at once: **how C47 is built** so you can navigate
and debug it, and **how this harness drives it**.

The repository holds three things:

- **The lane scripts** - `scripts/test/` is the single source of truth for every
  test lane. A script runs unchanged on a maintainer's machine, so a CI failure
  is reproducible locally. One exception: the coverage lane's gates are set in
  its workflow, not its script - see [ci.md](ci.md).
- **The workflows** - `.github/workflows/` are thin callers that install a
  toolchain and invoke a script. Build and package lanes for Linux, macOS and
  Windows; analysis lanes for leaks, memory attribution, coverage, fuzzing,
  Valgrind, cppcheck, hardening warnings, Frama-C, the keyboard UI, nested-engine
  recursion and the per-platform stack profile; the docs gate; and the build
  that publishes this documentation.
- **This documentation**, published from `main` as the site at
  <https://ppigazzini.github.io/c47-r47-ci/>, with a page manifest at
  [`/llms.txt`](https://ppigazzini.github.io/c47-r47-ci/llms.txt) and every
  page's text in one file at
  [`/llms-full.txt`](https://ppigazzini.github.io/c47-r47-ci/llms-full.txt); its
  source is the Markdown in `docs/`, and the GitHub view of it reads the same.

## Documents

| Document | Audience | Description |
|---|---|---|
| [architecture.md](architecture.md) | All contributors | What C47 is: the god header, the item table, the HAL, the measured dependency graph, and the build's configuration axis - one tree, several calculators. Sections 1-9 are fact; 10-12 are assessment and an **unadopted** proposal |
| [codebase.md](codebase.md) | All contributors | The source tree: every module, the register file and memory model, the calculator's state, control flow from a key press to a screen |
| [modules.md](modules.md) | Anyone working on a subsystem | The high-level module inventory: the five language surfaces, the numeric/interaction/presentation/persistence machines, each named by its literature term |
| [build.md](build.md) | All contributors | The `make` targets, the Meson graph, the generators, cross-compilation, packaging and the upstream CI surface |
| [testing.md](testing.md) | All contributors | The behavioural corpus, the three drivers (testSuite, t47, the GTK front end), and the rules for writing a test that actually tests |
| [debugging.md](debugging.md) | Anyone chasing a bug | The detectors: pool and GMP leak scanning, the pool canary, coverage, fuzzing, Valgrind - and the false-pass catalogue |
| [memory.md](memory.md) | Anyone allocating, recursing or sizing a buffer | The machine under the pool, per platform: the limits matrix for both hardware targets and the simulator, the SRAM map, which stack a program actually runs on and what bounds it, what a nested engine level costs - and why a simulator run cannot answer a DM42 question |
| [ci.md](ci.md) | Harness contributors | The lane contract, the workflow-to-script mapping, baselines and how to add a lane |
| [references.md](references.md) | All developers | Upstream c43, GitHub Actions, Meson, make, Clang and shell references, plus the verification literature: what an oracle is and what each kind is worth |
| [glossary.md](glossary.md) | Anyone reading any of the above | Three tiers of vocabulary: the calculator's own terms, which upstream owns; the harness terms this repo invented; and the testing field's terms, which neither tree owns |
| [writing.md](writing.md) | Anyone writing a doc, a comment, a commit or an MR body | One set of rules for every artefact this repo writes, then what is specific to each: doc pages and hot vs cold, code comments, corpus comments, commit messages, MR text and the t47 rule, and what the docs gate does and does not check |

For the agent and contributor ground rules, see [AGENTS.md](https://github.com/ppigazzini/c47-r47-ci/blob/main/AGENTS.md). For
what each lane script does in detail, see
[scripts/test/README.md](https://github.com/ppigazzini/c47-r47-ci/blob/main/scripts/test/README.md), which owns that subject.

## By task

The table above is keyed by subject, which helps once you know what you are
looking for. This one is keyed by what brought you here.

| you want to | read |
|---|---|
| look up a term you do not recognise | [glossary.md](glossary.md) |
| find where something lives in the c43 tree | [codebase.md](codebase.md) |
| understand why the code is shaped the way it is, or argue it should change | [architecture.md](architecture.md) |
| build the simulator, or work out why a build is stale | [build.md](build.md) |
| work out which calculator a build directory actually contains | [architecture.md](architecture.md) - Section 7 |
| write a test, or drive the calculator headlessly | [testing.md](testing.md) |
| work out what a green run actually proves | [testing.md](testing.md) - Section 8 |
| chase a leak, a crash or an overrun | [debugging.md](debugging.md) |
| work out whether something fits in the firmware's memory, or why it crashed on hardware and not the simulator | [memory.md](memory.md) |
| find out what a platform's limits are, or whether the simulator can reproduce a hardware failure at all | [memory.md](memory.md) - Section 2 |
| work out which lane catches the change you just made | [ci.md](ci.md) - "Which lane to run first" |
| reproduce a CI failure locally | [ci.md](ci.md) - and note the coverage exception |
| understand why CI is red when nothing here changed | [ci.md](ci.md) - pin `UPSTREAM_COMMIT` |
| add a lane, or change one | [ci.md](ci.md), then [scripts/test/README.md](https://github.com/ppigazzini/c47-r47-ci/blob/main/scripts/test/README.md) |
| identify which high-level module you are in, and what to search for it | [modules.md](modules.md) |
| find an authoritative external reference | [references.md](references.md) |
| write a doc, a comment, a commit message or an MR body | [writing.md](writing.md) |

## Quick start

The harness clones upstream itself. To work on the product directly:

```bash
git clone https://gitlab.com/rpncalculators/c43.git
cd c43

make simc47 t47     # the GTK simulator (./c47) and the scripted one (./t47)
make test           # the behavioural corpus; passes clean
make docs           # the code documentation: doxygen + sphinx

./t47 --reset --exec 'nim 2; nim 3; xeq +; puts "X=[reg X]"'      # -> X=5
```

Run a CI lane the way CI runs it:

```bash
bash scripts/test/run-smoke.sh
# log: ${HARNESS_WORK:-${RUNNER_TEMP:-/tmp}/c43-test-harness}/logs/smoke.log
```

`make test` passes clean, so any failure is a regression rather than a baseline
to compare against. Read the summary the run prints; the count moves with
upstream, so do not trust one written down here.
[testing.md](testing.md) owns this.

## Technology

| Layer | Technology |
|---|---|
| Product language | C, one library plus per-target adapters |
| Product build | top-level `Makefile` wrapping Meson and Ninja |
| Decimal maths | vendored decNumber / decQuad (`dep/decNumberICU`) |
| Big integers | GMP - the system library on hosts, a Meson wrap when cross-compiling |
| Simulator UI | GTK 3, plus a Jim/Tcl DSL (`t47`) for scripted control |
| Firmware targets | DM42 (DMCP, Cortex-M4) and DM42n/DM32 (DMCP5, Cortex-M33), `arm-none-eabi-gcc` |
| Tests | a declarative `.txt` corpus run by `src/testSuite` |
| Harness | bash lane scripts and Python helpers under `scripts/test/`; every lane that clones upstream sources `lib/common.sh` |
| CI | GitHub Actions (this repo); upstream itself uses GitLab CI |
| Docs site | Zensical, built from `mkdocs.yml` with `uv run zensical build --strict` and published to GitHub Pages |

## Project layout

```
c47-r47-ci/
|-- AGENTS.md                 -- ground rules for agents and contributors
|-- CLAUDE.md                 -- one line: `@AGENTS.md` (Claude Code does not read AGENTS.md)
|-- docs/                    -- this documentation, the source of the site
|-- mkdocs.yml               -- the site's configuration and its page order
|-- scripts/
|   `-- test/
|       |-- lib/common.sh    -- upstream resolve/sync, xlsxio, ccache, logging
|       |-- lib/skip127.sh   -- turns a lane's SKIP (exit 127) green in CI
|       |-- run-*.sh         -- one script per lane; the contract CI calls
|       |-- *-baseline.txt   -- the accepted-findings baselines each lane gates on
|       `-- tooling/         -- not-yet-upstream patches, suppressions, analysis helpers
|-- .github/workflows/       -- thin callers: toolchain setup + invoke a script;
|                               docs.yml builds and publishes the site
|-- README.md                -- what the workflows implement, and licensing
`-- LICENSE                  -- Blue Oak 1.0.0 for the harness code
```

The product tree, cloned at runtime by every lane, is laid out separately and is
mapped in [codebase.md](codebase.md).

## Licensing

Two surfaces, deliberately separate.

- The harness code here - workflows, scripts, docs - is under the Blue Oak Model
  License 1.0.0 in [LICENSE](https://github.com/ppigazzini/c47-r47-ci/blob/main/LICENSE).
- Simulator artifacts produced by these workflows are copies of upstream c43
  program material and remain under the **GNU GPL v3** shipped by c43 in its
  root `COPYING`, not under this repo's licence. The package lanes copy upstream
  `COPYING` and write a `SOURCE` provenance manifest into every artifact.
