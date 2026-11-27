# Writing

Audit basis: upstream `902dd5f741f7ccecc7a52d073980601f4bf300e9`, 2026-11-27.

The rules for everything this repo writes for a reader: the **doc pages**, the
**code comments**, the **corpus comments**, the **commit messages** and the
**merge request text**. One set of rules, because all of them fail the same way;
then what is specific to each.

Read it before writing any of them.

Three of them leave this repo. A code comment, a corpus comment and an MR body
land in upstream c43 and are read there, so those three are not this repo's
preference to set: they are conditions a change meets before it merges, written
in upstream's own `AGENTS.md` - section 8 for what a comment states, its layout
and the refused words, sections 6 and 10 for what an MR must show, section 11
for what is rejected unread, section 12 for how an MR's commits move during
review. Read that file, not a summary of it - `scripts/test/run-upstream-contract.sh` checks a draft against
its section 8.3, and [../AGENTS.md](https://github.com/ppigazzini/c47-r47-ci/blob/main/AGENTS.md) states which file governs
what. A commit message on a c43 branch is bound by it too.

What follows is this repo's own pages, plus the part of each artefact upstream
does not settle.

## The rules

These hold for a page, a comment, and a commit body alike. Each one is here
because breaking it cost this project real time.

**A plausible explanation is not evidence.** The `--testmem` baseline carried an
entry for `toReal` with the rationale *"the SHOI->real conversion caches a
scratch real in the pool"*. That sentence is fluent, technical, and invented.
There was no leak: the scanner's high-water bound was assigned unconditionally,
so a case that *released* memory moved the bar and the next case was measured
against a level no case reached. The invented rationale is what let the artefact
survive two rebaselines - it read like someone had checked. If you cannot name
the evidence, write "unexplained" and leave it visible.

**Never rebless a finding you have not root-caused.** A baseline is a list of
claims. `ci(test): regenerate the lane baselines` is not a reason for an entry to
exist; it is the absence of one. When the leak gate changed in both directions at
once, each direction needed its own answer: the removed entries were tied to the
upstream commit that fixed them (`3bd0f13ea`, confirmed by pinning
`UPSTREAM_COMMIT` either side of it), and the added ones were bisected to the
commit that exposed them. Regenerating without that is laundering.

**Never copy a fact a file already states. Cite the file, or gate the copy.**
`docs/ci.md` copied the leakscan baseline's entry count into a table. A
rebaseline changed the file and not the copy, in the same session. A copy of
machine-readable state is a claim with a shelf life measured in commits: quote
the file, or make a gate own the number. Check 3 of `run-docs-lint.sh` owns that
one now.

**Never pin a number the repo computes.** Baseline counts, pass counts, coverage
percentages, warning counts. `debugging.md` pinned five coverage percentages
to prove a driver fix worked; `run-coverage.sh` computes them and upstream moves
them. Quote the command and let the reader run it.

**Name the owner and the invariant, not just the mechanism.** Say which file and
symbol owns the behaviour and what must stay true about it. "`dynamicMenuItem`
selects a dynamic menu item" is accurate and useless. The fact a reader needs is
that **-1 means nothing is selected**, that `c47.c` documents it beside the
declaration, and that every reader that indexes with it (`fnSolveVar`,
`fnIntVar`, `dynmenuGetLabelWithDup`) tests it `< 0` first - the test a refactor
must keep. Write the
sentence a reader needs before they delete your line.

**Every word names the operation it performs.** A word taken from the domain the
code sits near, rather than from what the code does, reads as precise and is not:
*collate* for a function that ranks a code point having no glyph. Use the verb
the code performs. This reaches identifiers, comments, commit subjects and MR
titles, and stops at the **branch name** - the branch is the MR's address and the
reviewer pushes to it, so a rename orphans the review. A badly-named branch stays
badly named.

**Describe a gap as a gap, never as a design.** "The corpus tests computation"
sounds like a scope decision. The fact is that **only `graphs_cov.txt` and
`nested_cov.txt` assert pixels, and only for plots**, so a regression in glyph
placement, the status bar or the softmenus passes CI. Framing a
hole as a choice is what keeps it alive: nobody fixes a design. If something is
missing, say missing, say how far the exception reaches, and say what it costs.

**Never rationalise a defect into a convention.** When you find yourself
explaining why the odd thing is fine, check whether it is. Written down as
behaviour, the mask becomes the spec and the bug underneath it is permanent.

**State the limit.** Anything that omits its own boundary invites over-trust:

- "the script is the contract" holds for every lane **except coverage**, whose
  gates live in the workflow (`COVERAGE_MIN`, `SECTOR_GATE`), so the bare script
  cannot reproduce a CI coverage failure
- `UPDATE_BASELINE=1` does **not** update the baseline; it writes `.new` and
  returns 0
- the lanes share one upstream tree, so two at once corrupt each other whatever
  their `BUILD_DIR` says

Say what the thing does *not* cover.

**Verify the claim against the tree; run the command when it is behavioural.**
Not "read it carefully" - run it. This set shipped a `build.cov` that exists
nowhere; the real directory is `build.coverage`, and one `grep` said so. The
lanes are the instrument: every one takes `UPSTREAM_COMMIT`, so a claim about
upstream can be pinned to a commit and re-run.

**Separate upstream fact from local decision.** "Upstream `make test` fails 6
tests" is checkable against a pinned sha. "This lane gates hard because X" is a
choice someone must be able to revisit. Blur them and a reader cannot tell which
they are allowed to change.

**No history outside the commit.** "Used to be X", "fixed in Y", "previously a
stub" is out of date the day after and tells a reader nothing about what is in
front of them. The before and after belongs in the commit message - that, plus
the code, is the durable record.

**One example beats three paragraphs**, and **pair every prohibition with an
alternative**. "Don't hand-edit `leakscan.patch`" leaves a reader stuck; "don't
hand-edit it - hunk headers count lines, so apply it to a clean tree, edit there,
and `git diff` back" does not.

**Cut anything that does not help implement or verify.** Length is not
thoroughness; it is where rot hides. A page is as long as its claims and no
longer: no filler section, no summary that repeats the section above it, no
preamble restating the title. That holds for a commit body and an MR too - a
paragraph that carries no fact a reader can act on is a paragraph someone has
to read before finding the one that does.

## Doc pages

`README.md` is the index - GitHub renders it for the folder, and the site serves
it as the home page, so it is what a reader lands on either way. The rest sit
flat beside it, each named for its subject (`testing.md`, never `04-testing.md`),
so a link between two pages is the bare file name on GitHub and on the site
alike. **Reading order lives in the `nav` of `../mkdocs.yml`**, not in a file
name: a contributor works down from the architecture into a subsystem, out
through the build into testing, debugging, memory and the lanes. A new page gets
a `nav` entry, an `llmstxt` entry and a row in the index table in the same
commit: the site publishes `/llms.txt`, a manifest of every page with its
one-line description, and `/llms-full.txt`, every page's text in one file, and a
page `mkdocs.yml` does not name is in neither.

**The site is built from these files, not beside them.** `.github/workflows/docs.yml`
builds `docs/` with Zensical under `--strict` on every push and publishes `main`
to <https://ppigazzini.github.io/c47-r47-ci/>. The site serves nothing above
`docs/`, so a page links to a file outside it by its GitHub address,
`https://github.com/ppigazzini/c47-r47-ci/blob/main/<path>`; a `../` link works on
GitHub and is a dead link on the site.

Each page owns one subject, names its **audience** in the index table, and opens
with its contract: the shortest accurate statement of what it covers. A page
describes **what is true here** - what C47 does, or what this harness does. It is
not a calculator tutorial and not an RPN primer. Anything a reader could get from
upstream's wiki or a vendor manual belongs in
[references.md](references.md) as a link.

Two repositories are in scope and they are not the same thing. Upstream c43 on
GitLab is the product; this repo is the harness that builds it. Say which one a
sentence is about. A reader who cannot tell will look for `run-leakscan.sh` in
the product tree and not find it.

`../AGENTS.md` is the committed agent contract and the short form of all of it.
It carries the commands, the traps, how to work here and the definition of done,
and it points here rather than restating. Keep the duplication at zero: a rule
lives in exactly one of the two.

### Hot and cold

These pages do not age alike, and treating them the same is why they rot. A page
is **hot** when it describes something that moves - it is a running claim about a
tree someone is changing today. It is **cold** when what it describes barely
moves.

**Change hot code, re-read its page in the same commit.** Not "later": a doc is
wrong from the moment the change lands, and nobody knows which claim broke better
than the person who broke it. The one stale number this set has carried got there
exactly that way, in the session that changed it.

| page | owns | temperature |
|---|---|---|
| [architecture.md](architecture.md) | what C47 is: the god header, the item table, the HAL, the dependency graph | hot - tracks upstream |
| [codebase.md](codebase.md) | the c43 source tree, the register file, the memory model, control flow | hot - tracks upstream |
| [modules.md](modules.md) | the high-level module inventory and its literature terms | hot - tracks upstream |
| [build.md](build.md) | upstream's `make` targets, the Meson graph, the generators, packaging | hot - tracks upstream |
| [testing.md](testing.md) | the corpus, the three drivers, how to write a test | hot - tracks upstream |
| [debugging.md](debugging.md) | the detectors and the false-pass catalogue | hot - tracks this repo, and upstream for its citations |
| [memory.md](memory.md) | the per-target memory map, which stack is which, what a nested engine level costs | hot - tracks upstream **and the shipped firmware** |
| [ci.md](ci.md) | the lane contract, the workflow-to-script map, the baselines | hot - tracks this repo |
| [references.md](references.md) | external links, and the verification literature the oracle map argues from | cold |
| [glossary.md](glossary.md) | what the words mean: product, harness, and the testing field | mixed - see below |
| [writing.md](writing.md) | the rules | hot - tracks upstream |

The hot rows split by what they track, and the distinction matters: the rows
marked "tracks upstream" describe a tree **this repo does not control**, so they rot when upstream moves
and nothing here changed. That is the failure the leak gate hit - upstream moved
`a361b6797` to `87c70c77a` and three lanes broke without a commit here. Pages
that track upstream need re-reading on an upstream sync, not only on a local
change.

`memory.md` tracks a **second** tree nobody here controls: the DMCP firmware
image. Its map moves when SwissMicros ships an OS, on no schedule this repo can
see and with no lane that would go red. Re-derive it with
`scripts/test/tooling/dmcp-stackband.py` against the new image, which is why
that page names the image and its hash beside every constant.

Cold does not mean unowned. It means the claim outlives a release, so when it
*is* wrong it has usually been wrong for a long time.

**A page can be both, and the glossary is the one that is.** What a word means
barely moves; the `file:line` beside it moves every time upstream edits that
file. Splitting a page's temperature by *column* rather than by page is the
honest reading, and the page says so where a reader will hit it: grep the symbol
when a citation misses, rather than assuming the definition went with it.

### The audit basis

Because those pages rot without a commit here, each one states, on its own line
directly under the title, the commit it was last read against:

```
Audit basis: upstream `<40-character sha>`, YYYY-MM-DD.
```

The SHA is full-length because that is what `UPSTREAM_COMMIT` accepts, so a
reader can paste it straight back into a lane and re-derive the page's claims.

When a page has never been checked, the line reads `Audit basis: none
recorded.` and the page says so in prose. **That is the honest value, not a
loophole.** An unchecked page with no line looks exactly like a checked one; an
unchecked page that says "none recorded" tells a reader how much to trust it and
tells a maintainer what to do next.

**State the limit, because this one is easily overread.** Check 7 verifies that
a stamp exists and parses. It cannot verify that anyone read the page at that
commit - a stamp is prose, with the same shelf life as the prose under it.
Upstream here is deliberately unpinned; every lane resolves `master` at runtime,
so there is no file in this repo to diff a stamp against. It dates a claim. It
does not check one.

## Code comments

This repo's own code is bash and Python; the product it drives is C. The rules above hold,
plus these. Volume is what upstream review rejects hardest.

**A comment lives two lives.** As you code and debug it is a **breadcrumb** - the
history, the hypothesis, the value that surprised you all earn their place. Once
the change merges it is a **fact**, and none of that survives. Write the
breadcrumbs freely, then compact every one to the form below in the same pass as
the commit; they always come out too long. A comment reaches the diff only if it
is still necessary once the code reads plainly - if the line speaks for itself,
say nothing.

**Upstream settles what a comment states and how it is laid out**, in `AGENTS.md`
sections 8.1 and 8.2. Those are conditions, not preferences; read them there.
The rest of this section is what upstream leaves open.

**State the invariant the code keeps, never the bug that motivated it.** "uvw to
keep ll positive", not "xyz because ll went negative". The failure is history;
the standing guarantee is the fact. Where the guarantee alone leaves a reader
guessing, name **what the code prevents** - the standing condition, never the
incident - and only there. The lane scripts do this well:

```sh
# Tolerate an all-comment baseline (every finding fixed): grep -v then matches nothing and exits 1, which pipefail+set -e would turn into a spurious abort.
```

That comment survives a refactor. "Filter the comments" does not.

**No meta.** Not "the following block does". Why your change is right is the
commit's job, and noise the moment it merges. Upstream section 8.1 bars the
history alongside it.

**Say why code is absent when the absence is deliberate.** The reader cannot see
a check that is not there - `run-docs-lint.sh` says why it does not hold a bare
filename, so nobody "fixes" it into a false-positive machine.

**Delete the commented-out code your change replaces.** A disabled block left
sitting above the live version is a copy that nothing updates and no test
covers, and the next reader has to work out which of the two is real. If it was
disabled for a reason, that reason belongs in the commit that re-enables it -
and re-enabling it means answering the reason, not restoring the block and
leaving the old one there as a second stale answer.

**Cite upstream as `file:line` when mirroring it.** `src/c47/c47.c:275` at
`902dd5f74`, the `dynamicMenuItem = -1` declaration, is checkable against a sha; "upstream does this too" is not.

**Never explain an oddity into a convention.** If a sentence makes a strange
thing sound intended, stop and check whether it is a bug - that sentence is
load-bearing for the next reader who might otherwise have fixed it.

**Terse.** Keep to the fact and cut every word that is not it. The wrap is
upstream's, in section 8.2.

## Corpus comments

A corpus file is `src/testSuite/tests/*.txt` in upstream c43, and `;` starts a
comment. [testing.md](testing.md) owns the case grammar; this owns the
prose between the cases.

**Open with the banner box, 62 columns.** It states what the file covers, not how
it works. Not every file agrees, so measure rather than copy the neighbour:

```sh
git show <sha>:src/testSuite/tests/bits_cov.txt | grep -m1 '^;\*' | awk '{print length($0)}'
```

**A corpus comment says what the case pins**: the symbol under test, the register
number, the gate covering the accepted path. Stop there.

**It does not argue for the fix.** Its reader is someone whose case just failed,
not the reviewer deciding whether to merge. A sentence explaining why the case is
right belongs in the MR body, read once, rather than in a test file, where it
rots against a case nobody re-reads. Write the reasoning once, in the MR.

## Commit messages

The commit is the durable record of *why*, and the only place history belongs.

- Conventional subject, imperative, <= 72 chars: `type(scope): summary`. The
  scope is a **single token**: `fix(matrixEditor)`, never `fix(matrix editor)`.
- Blank line, then a body wrapped at **80 columns** with real newlines.
- The body carries the **evidence**: the command that ran, its output and its
  exit code, not "should work". A rebaseline body names the upstream SHA and
  root-causes each direction of the change.
- Say what changed and why. The what-it-replaced belongs here, never in a doc or
  a comment.
- **Never reference a `__DEV/` path** - that tree is gitignored, so the reference
  is dead for every reader but its author.
- A commit that changes a number a doc pins changes the doc too, in the same
  commit.

## Merge request text

An MR body goes to upstream c43 and is read by someone who did not write the fix.

**The title is the commit subject**, and carries the naming rule above: a title
that admits a second reading starts the review from the wrong one.

**One defect per MR.** A finding turned up while fixing something else is
flagged, not folded in. Flagging costs a paragraph; folding costs the review.

**Carry a recipe the reviewer can run, and run it yourself first.** A defect
report is read by someone who wants to see the fault before they read the patch,
and a reviewer who cannot reach it will say so - *"too many words and too little
fact"* is the standing form of that rejection. Give the shortest sequence that
shows it, as a `t47` script or as keys on the simulator, and run it before you
post it: a recipe assembled from plausible-looking steps costs the reviewer the
time it takes to find out it never could have run. The step that cannot exist is
the usual failure - a local label where `xeq` needs a global one, a name that is
not a command ([testing.md](testing.md) Sections 3 and 4). Prefer the
shortest driver that reaches the path: one `--exec` line beats a program.
Upstream `AGENTS.md` section 10 sets what the body itself must state: what
changed, where, what proves it, and which claims are measured and which are
reasoned.

**When the fault is invisible, say that, and say what makes it visible.** Some
real defects have no user-visible symptom: an index corrected inside a loop that
the display geometry never enters, an out-of-bounds read a sanitizer sees and a
screenshot does not. Claiming a symptom you cannot produce is what burns the
review - the honest report is that the code is reached (with the backtrace or
the sanitizer trace that shows it), that the fix changes output at one call site
only, and that the site is unreachable at the shipped geometry. That is a
mergeable finding. An invented reproducer is not.

**State the landing order when two MRs touch the same code**: which lands first,
why, and what the corpus reads with both applied.

**The branch is shared, and upstream `AGENTS.md` section 12 sets how it moves.**
Read it before the first push: it splits a draft, which its author may fold and
force-push with `--force-with-lease`, from an MR under review, where each
correction is a commit of the kind its table names (`--fixup`, `--fixup=amend:`,
`--fixup=reword:`, or an ordinary commit), the MR carries the draft mark while
any of them is unfolded, the branch is neither force-pushed nor merged with its
target, and the fold-in waits for the reviewer's approval. What section 12 leaves
to this page: upstream review here answers an MR by **pushing commits to a branch
of the same name in the upstream project**, not by leaving a change request, so
the reviewed branch and yours diverge without a notification you will
necessarily read. Fetch and read `git branch -r` and the MR's commit list before
every push, build on their commits rather than over them, and when their version
supersedes yours, say so in the MR. A conflict resolved by hand can drop a line
and fail nothing: a corpus file that loses its `testSuiteList.txt` line still
ships, and its gate stops running silently ([testing.md](testing.md)
Section 1), so read the list after every resolution.

**Give a line number only beside the commit it was read at.** These citations rot
faster than anything else here, so lead with the symbol or the quoted source
line.

### The t47 rule: the named command, always

**Never write `item <n>` in a script that reaches a reader** - not in an MR body,
a corpus file, a doc page or a commit message. A bare number is unreadable to
anyone without the item table in their head, and these scripts end up public.
Upstream rejects a hard-coded item number without review (`AGENTS.md` section
11, item 8), and its `res/SCRIPTS/cli_automation_examples.txt` says:

> The legal and only accepted way to control, is to use commands, not item
> numbers. [...] `item <n>` is the fallback ONLY, not the first choice, for a
> name that cannot be typed.

The fallback is narrow, and a name that is merely hard to find does not qualify:

- Bare commands are registered lowercase (`m.dim 00`, `42dim#`, `scatr`); `xeq`
  takes the catalog's own case (`xeq SCATR`).
- A constant is not an untypable name - reach it with `cnst <n>`.
- A name carrying a glyph no keyboard types is copied from the list that exists
  for this: `./t47 --dslcommands` writes `t47-op-commands.txt`, carrying the item
  number, the command name and the catalog name.
- A name with a gap is not that case. One plain space matches a built-in name's
  narrow gap, and the name is quoted: `xeq "PLT f" x` or `xeq {PLT f} x`.
  Unquoted, Jim splits it in two, and single quotes are not Jim quoting and fail
  the same way.

## The gates

`bash scripts/test/run-docs-lint.sh` (CI lane: Docs Lint) fails on:

1. a dead internal link, resolved relative to the linking file's own directory,
   or a `https://github.com/ppigazzini/c47-r47-ci/blob/main/...` link whose path
   is not in this repo,
2. a backticked `scripts/...` or `.github/...` path named in prose that does not
   exist - a bare filename like `run-smoke.sh` is **not** checked; write the path
   if you want the gate to hold it,
3. a baseline entry count quoted as `` `<name>-baseline.txt` (N) `` that
   disagrees with the file,
   - 3b. a cross-page section reference - a link to a page (`testing.md`, or
     `docs/testing.md` from the repo root) followed by `Section N` or `sN` -
     whose target page has no such heading,
4. a non-ASCII byte in a tracked doc,
5. a tracked doc citing a path under `__DEV/`,
6. a missing `AGENTS.md` or `CLAUDE.md`, or a `CLAUDE.md` whose `@AGENTS.md`
   import is backticked, fenced or gone - Claude Code reads `CLAUDE.md`, never
   `AGENTS.md`, so that one line carries the whole contract,
7. a page the table in [Hot and cold](#hot-and-cold) marks "tracks upstream"
   with no **audit basis**, or one whose basis does not parse; the gate reads
   that column,
8. a page in `docs/` with no `nav` entry or no `llmstxt` entry in
   `../mkdocs.yml`, or an entry there naming a page that does not exist.

It needs no upstream clone and no toolchain, so it runs in seconds on every push.
The Docs Site lane (`.github/workflows/docs.yml`) adds what only a rendered build
sees: `zensical build --strict` fails on a link to a page or an anchor that does
not exist, the anchor half that check 1 does not read. No lane gates a commit
message. `scripts/test/run-upstream-contract.sh --commits
DIR RANGE` checks a c43 branch's commit messages against upstream section 8.3
when run by hand.

**No gate can tell you a sentence is false.** The invented `toReal` rationale
parsed, linked, named no dead path, and pinned no number - and was fiction for
three weeks. No grep finds that; only reading does. The gate buys the mechanical
half so review can spend its attention on the half that needs a reader.

That is the failure mode to write against: prose here is accurate when written
and rots where the thing under it moves - especially upstream, which moves
without asking. Every sentence is a claim with a shelf life, so prefer the claim
that stays true: name the owner and the invariant, cite the file, and point at
the command for the number.
