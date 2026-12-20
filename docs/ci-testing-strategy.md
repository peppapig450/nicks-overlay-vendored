# CI Testing Strategy

A right-sized testing strategy for `nicks-overlay-vendored`, proportionate to a ~2,600-line, single-maintainer repository vendoring ~12 packages for a personal Gentoo overlay.

## Goals

- Catch regressions from script edits, workflow edits, and Dependabot dependency bumps before merge.
- Exercise the real Python and Bash entry points with controlled, offline inputs.
- Protect against high-impact failures (accidental deletion of vendored releases, malformed matrices, broken Go/Rust archives) without building a test harness larger than the production codebase.

## Conventions

- **Single test runner**: Use `pytest` in the existing `scripts/` `uv` project. Retire `tests/build-matrix.bats` once its coverage is ported.
- **No Bash static analysis**: Test Bash scripts through execution, stdout/stderr, exit status, and side effects. Do not add ShellCheck or Bash formatting checks; pass `-shellcheck=` to `actionlint`.
- **Safe isolation**: Run subprocesses in temporary directories with isolated `HOME`, stripped `GITHUB_TOKEN`/credentials, and a fake `gh` CLI that rejects unexpected calls and never touches real GitHub releases or tags.
- **Offline by default**: All CI tests run without network access after tool/dependency installation.

---

## Phase 1 — CI Workflow, Static Checks, and Pytest Setup

**Scope**: Fast feedback on every PR and push to `main` (especially Dependabot PRs).

- [ ] Add `pytest` to the `dev` dependency group in `scripts/pyproject.toml` and update `scripts/uv.lock`.
- [ ] Port the existing scenario in `tests/build-matrix.bats` to `pytest` and remove `tests/build-matrix.bats`.
- [ ] Add `.github/workflows/ci.yml` triggered on `pull_request`, pushes to `main`, and `workflow_dispatch`:
  - Read-only `permissions` (`contents: read`), `persist-credentials: false`, `submodules: recursive`.
  - Concurrency group separate from production workflows (`cancel-in-progress: true`).
- [ ] Wire fast validation checks into CI:
  - `ruff check` and `ruff format --check` on `scripts/` and `tests/`.
  - `mypy` on `scripts/` (fix any strict-mode typing gaps in `scripts/generate_ebuild_index.py` rather than weakening `scripts/mypy.ini`).
  - `uv lock --check` in `scripts/`.
  - `actionlint -shellcheck=` on `.github/workflows/`.
  - Validate `config/vendor_manifest.json` structure and field types (`name`, `repo`, `vcs` required strings; optional `subdir` string, nonnegative int `preemptive_count`, boolean `build_crates`) against both the production manifest and a few valid/invalid fixtures.

### Done when

- `.github/workflows/ci.yml` passes on a clean checkout with submodules initialized and cannot perform authenticated GitHub operations.

---

## Phase 2 — Deterministic Integration Tests (Discovery, Release, and Pruning)

**Scope**: Cover the highest-logic-density and highest-blast-radius scripts with zero network dependencies.

### Shared test helpers (`tests/`)

- [ ] Subprocess helper running commands in disposable temp directories with captured stdout/stderr/exit code, timeouts, scrubbed tokens, and automatic cleanup.
- [ ] Fake `gh` CLI stub on `PATH` serving fixture GraphQL/release responses, recording invocations and release notes, and failing on unexpected subcommands.

### Discovery (`scripts/generate_ebuild_index.py` → `ci/build-matrix.sh`)

- [ ] Build a miniature overlay fixture (Go and Rust ebuilds, multiple versions, Gentoo revisions, `9999` live ebuilds, unrelated eclasses) and run `generate_ebuild_index.py` via `uv run --project scripts --group generate-ebuild-index --frozen --no-dev`.
- [ ] Feed the generated index, a fixture manifest, a released-tags file, and stubbed `gh api graphql` output into `ci/build-matrix.sh` and assert the parsed JSON matrix covers:
  - Multiple eligible vendored versions (each emitted once with `build_type: "vendored"`).
  - Already-released tags excluded.
  - `9999` live ebuilds and unknown repos with `preemptive_count: 0` excluded.
  - `preemptive_count` zero vs positive limit.
  - Invalid upstream tags skipped without dropping valid tags.
  - Omitted `subdir` (defaults to `.`) and nested `subdir` preserved.
  - `build_crates` defaulting to `true` when omitted, and `false` when explicitly disabled.
  - Empty result producing valid `[]` JSON with no log contamination on stdout.
- [ ] Update `README.md` to clarify that `subdir` should be omitted (rather than set to `""`) when vendoring from the repository root.

### Release & pruning (`ci/create-release.sh`, `ci/prune-old-releases.sh`)

- [ ] Run `ci/create-release.sh` against fixture tarball files and the fake `gh` CLI. Verify release tag, title, vendored vs preemptive notes, independently computed SHA256/SHA512/BLAKE2b checksums, and optional crates tarball inclusion.
- [ ] Run `ci/prune-old-releases.sh` against controlled release inventories and assert the exact recorded deletion requests:
  - All vendored releases preserved (including when `preemptive_count` is `0`).
  - Preemptive releases within limit preserved; excess older preemptive releases deleted.
  - Version ordering handles `1.9` vs `1.10` regardless of publication order.
  - Multiple packages with different limits handled independently; invalid/unrelated release tags untouched.
- [ ] Reconcile the `dry_run` and `package_filter` inputs in `.github/workflows/prune-old-releases.yml` with actual workflow behavior.

### Done when

- Discovery, release, and pruning integration tests pass locally and in `.github/workflows/ci.yml` without network access or real GitHub credentials.

---

## Phase 3 — Go & Rust Vendoring Smoke Tests

**Scope**: Prove that real toolchains produce valid, offline-buildable dependency archives for both languages.

### Go (`ci/build-go-deps.sh`)

- [ ] Create a minimal local tagged Git repository (root module + nested subdir module) with one tiny local dependency served via `GOPROXY=file://...` and isolated `GOMODCACHE` / `GOCACHE`.
- [ ] Pipe production-shaped JSON to `ci/build-go-deps.sh`, verify exit status and single-line tarball path output, check `-deps.tar.xz` compression and `go-mod/` layout, and compile the tagged fixture offline using only the extracted module cache.

### Rust (`ci/build-rust-deps.sh` and `scripts/vendor_crates.py`)

- [ ] Create a minimal local tagged Git repository (workspace with a nested member) with one tiny local/cached crate dependency.
- [ ] Pipe production-shaped JSON to `ci/build-rust-deps.sh`, verify two-line stdout (`-vendor.tar.xz` path + usable `base_dir`), check `cargo_home/gentoo/` layout and `.cargo-checksum.json`, and run `cargo build --offline` in a fresh directory using only the extracted archive.
- [ ] Run `scripts/vendor_crates.py` (via `uv run --project scripts --group vendor-crates --frozen --no-dev`) against the returned workspace member directory with a pre-populated `distdir` (so verification and repacking run offline without proxying `crates.io`). Verify `-crates.tar.xz` layout, `.cargo-checksum.json`, and offline `cargo build --offline`.
- [ ] Optionally add a small focused unit test for `fetch_crates_using_aiohttp` retry/error handling against a local HTTP server if desired.

### Documentation

- [ ] Add a concise "Testing" section to `README.md` listing local commands and prerequisites (Bash 4+, GNU `tar`, `git`, `jq`, `xz`, `uv`, Go, Rust).

### Done when

- Both Go and Rust smoke tests pass in CI and prove offline compilation from the generated tarballs.

---

## Intentionally Out of Scope

These items were considered and excluded to keep maintenance proportional to the project:

- **Gentoo Portage container testing**: Maintaining a pinned Portage/Gentoo-tree/toolchain Docker image and test ebuilds is heavy and prone to bitrot. Offline `go build` (`GOMODCACHE`) and `cargo build --offline` plus archive prefix/checksum assertions already verify the stable eclass contracts (`go-mod/`, `cargo_home/gentoo/`).
- **Scheduled weekly upstream validation workflow**: `.github/workflows/build-dep-tarballs.yml` already runs daily against the real upstream repositories in `config/vendor_manifest.json`.
- **Separate end-to-end pipeline orchestrator in `tests/`**: Testing each script boundary with real outputs from the prior stage avoids duplicating GitHub Actions YAML orchestration logic in Python.
- **ShellCheck / Bash linting**: Excluded by design; Bash scripts are validated via runtime tests.
- **Standalone testing governance docs**: A short "Testing" section in `README.md` is sufficient for a single-maintainer repo.
