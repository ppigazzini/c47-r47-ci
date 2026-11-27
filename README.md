# c47-r47-ci

The CI and test harness for upstream c43, the C47 calculator. Its GitHub Actions
lanes run alongside upstream's GitLab CI and replace none of it.

The authoritative product source remains upstream c43 on GitLab:

- https://gitlab.com/rpncalculators/c43

This repository is not a fork of the product tree. The workflows here resolve
upstream `master` at runtime and then build and validate that upstream source
inside GitHub Actions.

## Start Here

- **Documentation site: <https://ppigazzini.github.io/c47-r47-ci/>** - the
	pages in [docs/](docs/README.md), rendered: the c43 architecture and
	codebase, the build surface, testing, debugging, memory, and the CI lanes.
	For tools and language models, [`llms.txt`](https://ppigazzini.github.io/c47-r47-ci/llms.txt)
	lists every page and [`llms-full.txt`](https://ppigazzini.github.io/c47-r47-ci/llms-full.txt)
	carries their full text.
- [AGENTS.md](AGENTS.md) - ground rules for agents and new contributors. Read
	this first.

## What Lives Here

- `AGENTS.md`, `docs/`, `mkdocs.yml`
	- the ground rules, the developer documentation, and the configuration
		Zensical builds the documentation site from
- `scripts/test/`
	- the lane scripts; each is the single source of truth for one lane and runs
		unchanged on a maintainer's machine
- `.github/workflows/`
	- GitHub Actions workflows that operate on the authoritative upstream c43
		commit

## Implemented Workflows

The `test-*.yml` workflows are thin callers of the lane scripts in
`scripts/test/`; [docs/ci.md](docs/ci.md) maps every workflow to its
script. The four `c43-*.yml` workflows build and test upstream directly, and
the two CI ones package it through the reusable `desktop-*-package.yml`
workflows; `docs.yml` builds and publishes the documentation site:

- `.github/workflows/c43-clang.yml`
	- resolves the authoritative upstream c43 commit
	- runs Linux simulator tests via `make test`
	- runs Linux docs generation via `make docs`
	- builds the Linux simulator package with Clang 22 via `make dist_linux`
	- builds the macOS Apple Silicon simulator package with Apple Clang via
		`make dist_macos`
	- builds the Windows simulator package with MSYS2 CLANG64 via
		`make dist_windows`
	- copies upstream `COPYING` and writes a `SOURCE` provenance manifest into
		each simulator package artifact
	- uploads Linux, macOS, and Windows package artifacts plus per-job logs
- `.github/workflows/c43-gcc-ci.yml`
	- resolves the authoritative upstream c43 commit
	- runs Linux simulator tests via `make test`
	- runs Linux docs generation via `make docs`
	- builds the Linux simulator package with Ubuntu's built-in GCC via
		`make dist_linux`
	- builds the Windows simulator package with MSYS2 UCRT64 GCC via
		`make dist_windows`
	- copies upstream `COPYING` and writes a `SOURCE` provenance manifest into
		each simulator package artifact
	- uploads Linux and Windows package artifacts plus per-job logs
- `.github/workflows/c43-clang-analysis.yml`
	- installs LLVM and Clang 22 on Linux
	- runs a Clang 22 ASan plus UBSan simulator lane against upstream c43
	- runs a Linux Valgrind lane against Clang 22-built simulators
	- uploads analysis logs
- `.github/workflows/c43-gcc-analysis.yml`
	- uses Ubuntu's built-in GCC on Linux
	- runs a GCC ASan plus UBSan simulator lane against upstream c43
	- runs a Linux Valgrind lane against GCC-built simulators
	- uploads analysis logs

- `.github/workflows/docs.yml`
	- builds `docs/` with Zensical under `--strict` on every push and pull
		request, so a link to a missing page or anchor fails the run
	- publishes `main` to GitHub Pages, with `llms.txt` and `llms-full.txt`

## Current Limits

- Release publishing is not implemented here.
- DMCP and DMCP5 packaging are not implemented here.
- The Clang 22 and GCC ASan plus UBSan lanes use direct Meson setup because
	the upstream top-level Makefile currently exposes ASan targets, but not a
	named UBSan target.
- GitHub-hosted secrets and release settings remain future integration work.

## Licensing

This repo has separate licensing surfaces.

- The local GitHub Actions workflow and CI implementation files are covered by
	the Blue Oak Model License 1.0.0 in `LICENSE`.
- Simulator artifacts produced by these workflows are copies of upstream c43
	program material. They remain governed by the upstream GNU General Public
	License Version 3 shipped by c43 in root `COPYING`, not by this repo's Blue
	Oak license.
- The simulator package artifacts assembled by `.github/workflows/c43-clang.yml`
	and `.github/workflows/c43-gcc-ci.yml` include a copy of upstream `COPYING`
	and a `SOURCE` manifest that records the upstream and xlsxio repository URLs
	and pinned commits used for the build.
