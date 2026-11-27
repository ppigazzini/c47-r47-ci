# CI and the Test Harness

Every lane is a **bash script under `scripts/test/` that is the source of
truth**; the workflow YAML is a thin caller that installs a toolchain and calls
it. The same script runs unchanged on a maintainer's machine, so a CI failure is
reproducible locally - with one exception, the coverage lane, documented below:

```bash
bash scripts/test/run-smoke.sh
# log: ${HARNESS_WORK:-${RUNNER_TEMP:-/tmp}/c43-test-harness}/logs/smoke.log
```

[scripts/test/README.md](https://github.com/ppigazzini/c47-r47-ci/blob/main/scripts/test/README.md) owns the per-script detail:
what each lane does, the lane contract for adding one, the tooling patches, and
the environment overrides. This page is the map and the rules.

## Which lane to run first

Keyed by what you just changed upstream, because that is what a reader knows
and a lane name is not. Run the first entry before the rest: it is the one most
likely to catch the class of bug that change introduces.

| you changed | run first | then |
|---|---|---|
| anything at all, as the floor | `make test` in the clone | the lane below |
| a maths, register or conversion path | `run-leakscan.sh` | `run-testmem.sh` |
| code that writes into a pool block (matrix, vector, string) | the pool canary **by hand** - [debugging.md](debugging.md) Section 5 | `run-leakscan.sh` |
| a parser, decoder, or anything reading a file or a program | `run-fuzz.sh` | `run-fuzz-equation.sh`, `run-fuzz-restore.sh` |
| the grapher, the fonts or the blitter | `make test` - `graphs_cov.txt` and `nested_cov.txt` are the only corpus files that assert pixels | `run-coverage.sh` |
| the keyboard, a softmenu or the display | `run-ui.sh` | a `t47` keyboard script by hand - `press` is scriptable headless, under `xvfb-run` like every front end |
| a numeric kernel's locals, or anything that recurses | `run-stackprof.sh` | `run-nestcheck.sh` - [memory.md](memory.md) says why the simulator will not show you the failure |
| anything sized against "how much memory is there" | `run-stackprof.sh` - it prints the limits matrix for every platform first | [memory.md](memory.md) Section 2; the simulator's pool is the **new** hardware's |
| a lane script or a workflow in this repo | `run-docs-lint.sh` | the lane you touched, twice - see the negative-control rule in [AGENTS.md](https://github.com/ppigazzini/c47-r47-ci/blob/main/AGENTS.md) |
| a tracked doc | `run-docs-lint.sh` | `uv run zensical build --strict` - the site build; no gate reads a sentence |
| nothing here, but a lane went red | pin `UPSTREAM_COMMIT` and re-run | bisect upstream with that lane |

Two detectors are **not lanes**: the pool canary (`tooling/poolguard/`) and the
state-file mutation sweep (`tooling/statesweep/`). Both need a built clone and
both are run by hand; [debugging.md](debugging.md) Sections 5 and 5.5 own
them. The canary is the only detector that sees an overrun inside the pool - the
class ASan and Valgrind are structurally blind to - so a green CI run says
nothing about that class. Nothing wires it into CI, and no reason is recorded.

## Workflow to script

There are two families, and one workflow outside both. The `test-*` workflows
call a harness script; the `c43-*` and `desktop-*` workflows drive upstream's
build directly - `make` in the CI and package workflows, `meson`/`ninja` for the
sanitizer build and `make both` for the Valgrind job in the two analysis
workflows. `docs.yml` builds this repo's `docs/` into the documentation site and
publishes it; it touches no upstream tree, and the one command it runs is the
one a maintainer runs.

| workflow | calls |
|---|---|
| `test-docs-lint.yml` | `run-docs-lint.sh` |
| `test-harness-smoke.yml` | `run-smoke.sh` |
| `test-leakscan.yml` | `run-leakscan.sh` |
| `test-testmem.yml` | `run-testmem.sh` |
| `test-coverage.yml` | `run-coverage.sh` |
| `test-valgrind.yml` | `run-valgrind.sh` |
| `test-warnings.yml` | `run-warnings.sh` |
| `test-staticanalysis.yml` | `run-staticanalysis.sh` |
| `test-fuzz.yml` | `run-fuzz.sh` |
| `test-fuzz-equation.yml` | `run-fuzz-equation.sh` |
| `test-fuzz-restore.yml` | `run-fuzz-restore.sh` |
| `test-ui.yml` | `run-ui.sh` |
| `test-framac.yml` | `run-framac.sh`, `run-framac-eva.sh`, `run-framac-regress.sh`, `run-framac-wp.sh`, `run-framac-nonterm.sh` |
| - (script only, no workflow yet) | `run-docs-citations.sh`, `run-upstream-contract.sh` |
| `test-nestcheck.yml` | `run-nestcheck.sh` |
| `test-stackprof.yml` | `run-stackprof.sh` |
| `docs.yml` | `uv sync --locked --only-group docs`, `uv run --no-sync zensical build --strict`, then the Pages deployment on `main` |
| `c43-gcc-ci.yml` | `make test`, `make docs`, `make dist_*` (GCC) |
| `c43-clang.yml` | `make test`, `make docs`, `make dist_*` (Clang 22) |
| `c43-gcc-analysis.yml` | ASan+UBSan and Valgrind lanes, GCC |
| `c43-clang-analysis.yml` | ASan+UBSan and Valgrind lanes, Clang 22 |
| `desktop-linux-package.yml` | Linux packaging |
| `desktop-macos-package.yml` | `make dist_macos` |
| `desktop-windows-package.yml` | `make dist_windows` |

Adding a lane means writing the script first. The workflow must contain no
logic that cannot be run locally.

## When a lane runs

Three triggers. Which one a lane gets follows from what can turn it red.

| trigger | lanes | why |
|---|---|---|
| every push and pull request | docs, docs site | they read this repo only and cost seconds - and their input is exactly the prose the path filter below drops. Only a push to `main` publishes the site |
| a push or pull request touching `scripts/test/**` or `.github/workflows/**` | smoke, leakscan, testmem, ui, warnings, static analysis, the three fuzz lanes, the five frama-c gates, nestcheck, stackprof, `c43-gcc-ci.yml`, `c43-clang.yml` | a lane reads its script, its baseline and its tooling patch, and nothing else in this repo reaches it |
| nightly, staggered, plus on demand | valgrind 02:00 UTC, `c43-clang-analysis.yml` 03:00, `c43-gcc-analysis.yml` 03:30, coverage 04:00 | the four heaviest. What turns them red is upstream drift, which arrives with no commit here |

The third row is the one to read twice. A lane that resolves upstream `master`
at runtime is not testing this repo's commit, so a push is a poor clock for it:
it fires when the harness changes and stays silent when the thing under test
changes. A nightly run inverts that. The cost is that a change of your own to
one of those four does not fire it, so dispatch it by hand:

```bash
gh workflow run test-valgrind.yml --ref main
```

Every lane keeps `workflow_dispatch` for that reason.

The path filter is an allowlist, not a `paths-ignore`. That is the stricter of
the two: a new top-level file fires nothing until it is added. Prefer it here
because the inputs are known and small - the scripts, the baselines and the
tooling patches all live under `scripts/test/`, so a doc commit reaching a lane
would be the surprise, not a missed trigger.

### Which image a lane runs on

Every job names a GitHub-hosted runner image in `runs-on`, never a `-latest`
alias, which GitHub moves on its own schedule. A lane's toolchain is the
image's - gcc, valgrind, cppcheck, `arm-none-eabi-gcc` - so moving to another
image changes what the toolchain-dependent baselines measure: the valgrind
sites, the warning and cppcheck lists, the stackprof frames, the coverage
floors. Naming the image puts that move in a commit here, so a lane that turns
red after it points at the commit that moved it, and the baselines are
re-derived from the new image's own runs.

Every `actions/cache` key names the image too. The step before each cache reads
the `ImageOS` variable the runner sets (`ubuntu26`, `macos26`) and refuses a
runner that sets none, so a build saved on one image - the xlsxio tools, the
opam switch - never restores on the next, and a move costs one cold build.

## The lanes

Each script syncs a fresh upstream c43 tree from GitLab on every run - nothing
is built from this repo's own sources. Two exceptions: the docs lane reads only
this repo and needs no clone and no toolchain, and `run-upstream-contract.sh`
reuses an existing `$UPSTREAM_DIR` that holds `AGENTS.md`.
`scripts/test/lib/common.sh` provides the preamble (resolve/sync upstream with
submodules, xlsxio build, ccache, logging), all environment-overridable
(`UPSTREAM_COMMIT`, `HARNESS_WORK`, `LOG_DIR`, ...).

| Lane | Script | Baseline | Gate |
|---|---|---|---|
| smoke | `run-smoke.sh` | - | build surface present |
| docs | `run-docs-lint.sh` | - | **hard** - links, paths, pinned counts, ASCII, `__DEV/` citations, audit stamps, every page in the site nav and `llms.txt` |
| docs site | `.github/workflows/docs.yml` (no script) | - | **hard** - `zensical build --strict` fails on a link to a page or an anchor that does not exist; `main` is published to <https://ppigazzini.github.io/c47-r47-ci/>, with `/llms.txt` and `/llms-full.txt` |
| leakscan | `run-leakscan.sh` | `leakscan-baseline.txt` (27) | **hard** |
| testmem | `run-testmem.sh` | `testmem-baseline.txt` (23) | **hard** |
| coverage | `run-coverage.sh` | `coverage-floors.txt` (5 sectors) | **hard in CI only** - see below |
| valgrind | `run-valgrind.sh` | `valgrind-baseline.txt` (1) | **hard** - `VALGRIND_GATE` defaults to **1** |
| fuzz decode | `run-fuzz.sh` | - | report-only (`FUZZ_GATE=1` to gate) |
| fuzz equation | `run-fuzz-equation.sh` | - | report-only (`FUZZ_GATE=1` to gate) |
| fuzz restore | `run-fuzz-restore.sh` | - | report-only (`FUZZ_GATE=1` to gate) |
| ui | `run-ui.sh` | - | **hard** - each `scripts/test/ui/*.t47` must exit 0 |
| docs citations | `run-docs-citations.sh` | - | report-only (`CITATIONS_GATE=1` to gate) - resolves every backticked `name.c:N` / `name.h:N` in `docs/` against a live clone, checking the number only where a symbol sits beside it; a bare `:N` and a citation into this repo's own files are not read |
| upstream contract | `run-upstream-contract.sh` | upstream `AGENTS.md` section 8.3 | **hard** on the text given - takes `--text FILE` or `--commits DIR RANGE`, reads the refused-word list from a live clone, and fails (exit 1) when given nothing to check |
| warnings | `run-warnings.sh` | `warnings-baseline.txt` (278) | report-only (`WARN_GATE`) |
| static analysis | `run-staticanalysis.sh` | `cppcheck-baseline.txt` (21) | report-only (`ANALYSIS_GATE`) |
| frama-c parse | `run-framac.sh` | `tooling/framac/targets.txt` (35) | **hard** if frama-c present, else **SKIP** (exit 127) |
| frama-c eva | `run-framac-eva.sh` | `tooling/framac/eva/ledger.txt` (5) | **hard** on an alarm-count regression if frama-c present, else **SKIP** |
| frama-c regress | `run-framac-regress.sh` | `tooling/framac/regress/manifest.txt` (16) | **hard** - each OOB kernel must fire buggy, prove fixed; else **SKIP** |
| frama-c wp | `run-framac-wp.sh` | `tooling/framac/wp/manifest.txt` (3) | **hard** - every ACSL goal must be proved by Z3; else **SKIP** (no frama-c/Z3) |
| frama-c nonterm | `run-framac-nonterm.sh` | `tooling/framac/m4/integrator_nesting.c` | **hard** - the nesting-guard fix must prove bounded; else **SKIP** |
| nestcheck | `run-nestcheck.sh` | `tooling/nestcheck/*.pgm` (6) | report-only (`NESTCHECK_GATE=1` to gate) - probes self-referential engine nesting; upstream master bounds four of the five and crashes on `selfsum` |
| stackprof | `run-stackprof.sh` | `stackprof-baseline.txt` | report-only per-level ceilings (`STACKPROF_GATE=1` to gate); an extraction **under**-report against `gcc -fstack-usage` is **hard** either way. Profiles every DM42 package, the DM42n and the host simulator; a package that does not fit in flash is reported, not fatal |

### SKIP is exit 127, and the workflow has to translate it

The five frama-c gates exit **127** when their optional toolchain is absent, and
[writing.md](writing.md)'s "state the limit" rule applies: **exit 127 means
the gate did not run**, which is not the same as passing.

`test-framac.yml` calls each gate through
[`scripts/test/lib/skip127.sh`](https://github.com/ppigazzini/c47-r47-ci/blob/main/scripts/test/lib/skip127.sh), which translates
127 to success and **only** 127: every other non-zero status passes through.
Called plainly, a documented skip surfaces as a red lane.

A skip is announced on stdout and as a GitHub annotation, on purpose. A gate that
skips forever is not a gate, and the checkmark alone cannot tell you which of the
two happened - read the annotations.

### A red lane does not say which half failed

127 is the only status here that carries a meaning beyond pass and fail, and it
covers exactly one cause: an optional toolchain is absent. **Every other failure
is a bare non-zero** - `harness_die` exits 1, and a command that fails under
`set -e`, such as a clone's `git fetch`, exits with its own status - so "the
product regressed" and "the lane never reached its comparison" are the same red
X. The second covers more than it sounds like: the
upstream clone failed, the build failed, a matcher's pattern has rotted and
matches nothing, a fixture is missing. Each of those produces a red lane that
reads as a finding.

So read the log rather than the status, and settle the two questions in order:
did the lane get as far as its comparison, and did upstream move? The second has
an instrument - pin `UPSTREAM_COMMIT` and re-run - and it is the first thing to
try when nothing in this repo changed.

There is a third cause, and it is the one that answers neither question because
the lane never started. A job that no hosted runner picks up fails with an
annotation and **an empty log**:

```
The job was not acquired by Runner of type hosted even after multiple attempts
```

That is GitHub's capacity, not this repo's code. It reads like a lane fault
because the whole fleet goes red at once, and the duration is the giveaway: a
job that failed this way burns its wait - one to two hours - where its green run
takes seconds. Check the annotation before reading anything into a red fleet,
and confirm with a dispatch of the docs lane, which needs no toolchain and no
clone:

```bash
gh run view <run-id>                          # annotation, not a log
gh workflow run test-docs-lint.yml --ref main # 3s green => runners are back
```

Nothing in this repo fixes that failure and nothing in this repo causes it. Wait
for capacity and re-run.

That is about whether a lane *ran*. What a lane's green run is *worth* is a
different question, and [testing.md](testing.md) Section 8 maps every
check here onto what it actually compares against. Two entries in the table
above are worth reading in that light: `run-docs-citations.sh` has no workflow,
so nothing runs it on a push, and the report-only lanes surface findings that
fail nothing. A check that no gate runs is worth zero however well it is
written.

Plus four upstream build/analysis lanes that use `make`, not the harness:
`c43-gcc-ci.yml`, `c43-clang.yml` (build, `make test`, `make docs`, packaging),
`c43-gcc-analysis.yml`, `c43-clang-analysis.yml` (ASan+UBSan simulator lane plus
a report-first Valgrind lane over `./c47 --writeexportall`).

### Gate state, and which of them is a decision

A lane sits in one of three states. Read this before "fixing" a report-only
lane into a gate: two of the three states are deliberate, and the third is not
documented as anything.

| state | lanes | what it means |
|---|---|---|
| **hard gate** | smoke, docs, docs site, leakscan, testmem, valgrind, ui | fails the build on a finding, from the bare script (the docs site from its one command) |
| **gated in CI only** | coverage | the script reports; `test-coverage.yml` supplies the gate |
| **report-only** | fuzz decode, fuzz equation, fuzz restore, warnings, static analysis, nestcheck, stackprof, docs citations | surfaces findings, never fails; a `*_GATE=1` knob turns each on |
| **hard, or SKIP (127) without the toolchain** | the five frama-c gates | fails on a finding when frama-c (and, for WP, Z3) is present; [`scripts/test/lib/skip127.sh`](https://github.com/ppigazzini/c47-r47-ci/blob/main/scripts/test/lib/skip127.sh) turns a skip green in CI |

The first two states are deliberate and their reasons are written down: the
valgrind default is on (`run-valgrind.sh:32`), and the coverage split is the
documented exception to "the script is the contract".

**For the five breadth lanes (the three fuzzers, warnings, static analysis), no
reason for report-only is recorded anywhere**; nestcheck and stackprof record
theirs in the script and workflow headers. The five scripts call themselves
"report-first" and stop there; neither they nor this page says
whether that is a permanent judgement (fuzz findings are nondeterministic, so a
gate would flap), a temporary one (the warning and cppcheck baselines describe
upstream code this repo cannot fix), or an oversight. Those are guesses, and
they are recorded here as guesses. Do not promote one to a rationale by writing
it down as fact - find out, then state it with the evidence. A report-only lane
whose reason nobody knows is a gap, not a design, and describing it as a design
is what would keep it alive.

### Running lanes locally

**One lane at a time, or give each its own `HARNESS_WORK`.** Every lane calls
`harness_sync_upstream`, which does `rm -rf "$UPSTREAM_DIR"`, and
`UPSTREAM_DIR` defaults to `$HARNESS_WORK/upstream` - one shared tree at
`${RUNNER_TEMP:-/tmp}/c43-test-harness` - `/tmp/...` locally, but
`$RUNNER_TEMP/...` on a GitHub runner, which sets it. Two lanes at once
therefore delete each other's source
mid-build; the symptom is an unrelated-looking build failure in whichever lane
was slower. A distinct `BUILD_DIR` does not help, because the tree underneath it
is what gets wiped.

```bash
HARNESS_WORK=/tmp/w-leak bash scripts/test/run-leakscan.sh &
HARNESS_WORK=/tmp/w-fuzz bash scripts/test/run-fuzz-equation.sh &
```

**Know what a lane costs before you wait on it.** The Valgrind lane is the
slowest, and its cost moves with upstream's corpus and engines by an order of
magnitude, so read it from `gh run list --workflow="Valgrind Memcheck"` rather
than from this page. It is the 02:00 entry in the nightly table above because it
is the one lane whose cost is large enough to decide a schedule. The docs lane
takes seconds; the leak, testmem and fuzz lanes take minutes.

**`UPSTREAM_COMMIT` makes any lane a bisect probe.** It pins the lane to a full
40-character upstream SHA, fetched `--depth 1`, so a lane can be the test in
`git bisect run` over upstream history - that is how a leak-gate finding is
attributed to the upstream commit that exposed or retired it.

### The one place the script default and CI disagree

`VALGRIND_GATE` is the **only** gate knob whose *script* default is on
(`run-valgrind.sh:32`, `"${VALGRIND_GATE:-1}"`). Every other knob -
`WARN_GATE`, `ANALYSIS_GATE`, `FUZZ_GATE`, `SECTOR_GATE`, `COVERAGE_MIN` -
defaults **off** in its script.

**The coverage lane is the exception to "the script is the contract".**
`run-coverage.sh` defaults `COVERAGE_MIN=0` and `SECTOR_GATE=0`, i.e. report
only, but `test-coverage.yml` sets `COVERAGE_MIN: "45"` and `SECTOR_GATE: "1"`
in its job environment. So:

```bash
bash scripts/test/run-coverage.sh                        # reports, never fails
COVERAGE_MIN=45 SECTOR_GATE=1 bash scripts/test/run-coverage.sh   # what CI runs
```

Running the bare script locally will **not** reproduce a CI coverage failure.
Either export those two variables, or read `test-coverage.yml` first. Every
other lane reproduces from the bare script, except that the fuzz workflows run a
120 s campaign (`FUZZ_TIME=120`) against the scripts' 60 s default.

Upstream's own `.gitlab-ci.yml` runs the corpus as `make test` (job
`testSuite`) and the code documentation as `make docs` (job `codeDocs`), both in
its `build` stage. It defines no ASan, Valgrind, fuzzing, static-analysis or
coverage job - every lane above exists only here.

**Baselines are keyed on identity, not magnitude** (`leakscan LEAK item=1202`,
`leakscan CRASH item=1197`, `eq_cov.txt|IN: FARG=0 RX=REAL:"0"`), so
counts drift without churning the gate. `UPDATE_BASELINE=1` **never overwrites**
- it writes `<baseline>.new` and returns 0. Copy it over by hand, after reading
it. The ratchet rule is in [debugging.md](debugging.md).

---
