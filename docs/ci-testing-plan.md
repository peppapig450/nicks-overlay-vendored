# CI testing and build system validation

The goal is to catch changes that prevent Gentoo packages from building with the dependency archives produced by this repository. Exercise the real Python and Bash scripts together, check the data they exchange, and prove the resulting archives work in an offline Gentoo build.

Prioritize integration tests. Add a focused regression test when an edge case is difficult to reproduce through the full pipeline. There is no coverage percentage target.

## Progress tracker

| Part | Deliverable | Prerequisites | Status |
| --- | --- | --- | --- |
| 1 | [Testing infrastructure](#part-1--testing-infrastructure) | None | Pending |
| 2 | [Python, workflow and manifest validation](#part-2--python-workflow-and-manifest-validation) | 1 | Pending |
| 3 | [Build discovery](#part-3--build-discovery) | 1 | Pending |
| 4 | [Go vendoring](#part-4--go-vendoring) | 1 | Pending |
| 5 | [Rust vendoring](#part-5--rust-vendoring) | 1 | Pending |
| 6 | [Gentoo compatibility](#part-6--gentoo-compatibility) | 4, 5 | Pending |
| 7 | [Release lifecycle](#part-7--release-lifecycle) | 3, 4, 5 | Pending |
| 8 | [Complete pipeline](#part-8--complete-pipeline) | 3–7 | Pending |
| 9 | [Scheduled upstream validation](#part-9--scheduled-upstream-validation) | 8 | Pending |
| 10 | [CI enforcement and documentation](#part-10--ci-enforcement-and-documentation) | 1–9 | Pending |

## Instructions for the implementing agent

To assign one part, use this prompt, replacing N with its number.

> Read docs/ci-testing-plan.md and implement Part N only. Review the prerequisite results and implementation log first. Verify the changes, update the tracker and checklists, and append a handoff entry.

1. Read this plan and the applicable repository instructions. Check the working tree and protect unrelated changes.
2. Review the requested part, prerequisite reports and current source. If a prerequisite is incomplete, identify what is actually missing. Work on independent tasks within the assigned part and record any remaining blocker.
3. Outline a short implementation plan. Flag discrepancies between the plan and current behavior. Keep the work limited to the requested part.
4. Implement the tests and wire them into the appropriate local and CI commands as they become available. Avoid unrelated refactoring.
5. Run the new scenarios and the relevant existing suite. Record exact commands, results and any verification that could not run. Distinguish local results from hosted CI results.
6. Update this part's checkboxes and tracker. Use **Pending**, **In progress**, **Partial**, **Blocked** or **Complete**. Mark a part complete only after verifying its acceptance criteria.
7. Append an entry to the [implementation log](#implementation-log). Report changed files, tests added, results, defects, limitations and the recommended next part. Stop after the assigned part.

### Testing conventions

- Use the existing uv project in `scripts/` and its lockfile. Use pytest to drive the production command-line interfaces. Preserve existing Bats coverage until its replacement passes.
- Test Bash through execution, output, exit status and side effects. Exclude Bash static analysis and formatting checks, including checks of shell commands embedded in workflows.
- Use real Git repositories, language tools and archive formats. Substitute controlled inputs at external service boundaries. Avoid duplicating production logic in expected results.
- Keep routine fixture tests independent of live services after tool and dependency setup. Explicitly separate tests requiring a container or external network access.
- Run tests in disposable directories. Isolate caches, configuration and credentials. Clean up only resources owned by the test, including on failure.
- Never publish, modify or delete real releases or tags. Never use production credentials. Use read-only workflow permissions and simulated release operations.
- Give each test a clear failure message with the relevant stage, expected result and observed result. Do not print secrets or entire environments.

### Handling discovered defects

Reproduce the smallest failing scenario, check the intended behavior against the documented requirements and add a regression test. If a focused fix is within the assigned scope, verify the test fails before the fix and passes afterward. Run related tests and document the change. For ambiguous behavior or a broader production change, record the evidence and unresolved decision. Do not weaken assertions to make the suite pass.

## Part 1 — Testing infrastructure

**Priority** Critical · **Complexity** Medium · **Prerequisites** None

Establish one repeatable way to run the tests locally and in GitHub Actions. Inspect `.github/workflows/`, `.github/actions/`, `scripts/pyproject.toml`, `scripts/uv.lock`, `scripts/lib/`, `.gitmodules` and `tests/build-matrix.bats`.

### Tasks

- [ ] Add pytest to the existing development dependency group and update the uv lockfile. Configure discovery and register markers for routine integration, Gentoo and live upstream tests. Default runs must exclude live upstream work.
- [ ] Keep the existing Bats scenario running. Add a small pytest smoke test that exercises subprocess capture and isolation. Leave the full discovery suite for Part 3.
- [ ] Provide a documented local entry point for the same commands CI runs. List the required Bash version, GNU tar, Git, jq, xz, uv, Python and Bats requirements. Document Linux-specific requirements for contributors developing on macOS.
- [ ] Give subprocesses a temporary working directory, isolated home and controlled PATH. Capture stdout, stderr and exit status separately, enforce timeouts and clean up on failure.
- [ ] Remove inherited GitHub tokens and credentials from subprocesses. Isolate Git and GitHub CLI configuration. Block unexpected GitHub CLI operations in routine tests.
- [ ] Create `.github/workflows/ci.yml` for pull requests, default-branch pushes and manual dispatch. Use read-only permissions, disable persisted checkout credentials, initialize the logging submodule recursively and install locked dependencies.
- [ ] Cancel superseded CI runs using a concurrency group separate from production. Cache tool downloads where useful. Keep caches that could hide missing build dependencies out of offline tests.

Suggested layout as each part needs it. Create helpers only when they have a concrete use.

```text
tests/
├── conftest.py
├── helpers/
│   ├── commands.py
│   ├── repositories.py
│   └── archives.py
├── fixtures/
│   ├── ebuilds/
│   ├── manifests/
│   ├── go/
│   ├── rust/
│   └── releases/
├── integration/
│   ├── test_discovery.py
│   ├── test_go.py
│   ├── test_rust.py
│   └── test_releases.py
├── gentoo/
└── upstream/
```

### Acceptance criteria

- [ ] A clean checkout with submodules can run the smoke test and existing Bats scenario through the documented entry point.
- [ ] A controlled failing command reports its exit code and diagnostics. Test cleanup leaves no generated files in the checkout.
- [ ] CI uses the same commands and cannot perform authenticated release operations. Production workflows are unchanged.

## Part 2 — Python, workflow and manifest validation

**Priority** High · **Complexity** Low · **Prerequisites** Part 1

Catch Python and configuration errors before running expensive builds. Keep failures identifiable by check.

### Tasks

- [ ] Inspect `scripts/ruff.toml`, `scripts/mypy.ini` and the uv dependency groups. Run Ruff lint and format checks on repository-owned Python scripts and tests. Run mypy on applicable production scripts with their dependencies available.
- [ ] Check that `scripts/uv.lock` matches the project configuration without rewriting it during CI.
- [ ] Validate GitHub Actions workflow structure, expressions and job references with actionlint. Explicitly disable its embedded ShellCheck integration with `-shellcheck=` in both local and CI invocations. Check local action references where supported. Do not add shell lint, syntax or formatting jobs.
- [ ] Inspect the entire production manifest, README and consumers before defining a JSON Schema for `config/vendor_manifest.json`. Cover the supported language arrays and package fields below. Preserve valid existing configurations.
- [ ] Validate the production file and fixtures for minimal and extended entries, missing required fields, invalid types and negative counts. Include explicit false booleans and empty subdirectories.
- [ ] Expose Python, workflow and manifest validation as named checks with actionable diagnostics. Document any narrowly scoped exceptions.

| Field | Expected type |
| --- | --- |
| `name`, `repo`, `vcs` | Required strings |
| `subdir` | Optional string |
| `preemptive_count` | Optional nonnegative integer |
| `build_crates` | Optional boolean |

### Acceptance criteria

- [ ] The production manifest and valid fixtures pass. Each invalid fixture fails for its intended reason with a useful field location.
- [ ] The agreed Python and workflow checks pass without downloading upstream package sources.
- [ ] Running validation on a machine with ShellCheck installed still skips Bash analysis.

## Part 3 — Build discovery

**Priority** Critical · **Complexity** Medium · **Prerequisites** Part 1

Exercise `scripts/generate_ebuild_index.py` and `ci/build-matrix.sh` together. Inspect `scripts/lib/utils.lib.sh`, the production manifest, the existing Bats scenario and `.github/workflows/build-dep-tarballs.yml`.

### Tasks

- [ ] Create a miniature overlay with realistic Go and Rust ebuilds, multiple versions, Gentoo revisions, live versions, unrelated eclasses, incomplete metadata and packages sharing a repository.
- [ ] Run the index generator through its CLI with the production uv dependency group. Check names, categories, repository slugs, eclasses, languages, versions and ordering against hand-authored expectations.
- [ ] Provide a fixture manifest, a released-tags file and a controlled GitHub CLI response matching the actual upstream tag query. Do not replace the matrix selection logic.
- [ ] Pass the generated index file directly into the matrix script. Parse stdout as JSON and compare complete entries, including build reason, language, subdirectory and boolean types. Ignore insignificant JSON formatting.
- [ ] Cover every row below. Include a mixed case so field shifts, missing entries and unexpected duplicates are visible.
- [ ] Preserve the existing Bats test's multiple-version and release exclusion assertions. Retire redundant test infrastructure only after verifying equivalent coverage and checking for other users.

| Scenario | Expected result |
| --- | --- |
| Multiple eligible vendored versions | Each appears exactly once with a vendored build reason |
| Already released tag | Excluded even when otherwise eligible |
| Live version or unknown repository with preemptive builds disabled | No vendored build |
| Preemptive count zero or positive | No preemptive builds or the expected eligible tags up to the limit |
| Invalid upstream tag | Skipped without dropping valid tags |
| Omitted or empty `subdir` | Root project selected and subsequent fields preserved |
| Nested `subdir` | Exact directory retained |
| Omitted or disabled `build_crates` | Boolean true by default or explicit false |
| No eligible packages | Valid empty JSON array |

### Acceptance criteria

- [ ] Both scripts run together without live GitHub calls. A mismatched index field or wrong matrix value fails the suite.
- [ ] Matrix stdout is consumable by the production workflow. Logs do not contaminate the JSON.
- [ ] Explicit empty fields and false values survive the full pipeline. Investigate tab-separated parsing if they do not.

## Part 4 — Go vendoring

**Priority** High · **Complexity** Medium · **Prerequisites** Part 1

Inspect `ci/build-go-deps.sh`, `scripts/lib/build-common.lib.sh`, `scripts/lib/utils.lib.sh`, the language setup action and the production build workflow.

### Tasks

- [ ] Create temporary tagged Git repositories for a root module, nested module, malformed module and project without dependencies. Include a dependency actually imported by the successful fixtures.
- [ ] Supply a controlled local Go module proxy or equivalent deterministic source. Isolate the module and build caches. Prevent fallback to public registries in routine tests.
- [ ] Feed production-shaped JSON through stdin. Check tag selection, working directory, exit status and the single returned artifact path. Use distinct source revisions so a checkout of the wrong tag is detectable.
- [ ] Verify the `-deps.tar.xz` filename, compression, tar readability, `go-mod/` layout, required dependency files and absence of unrelated checkout files.
- [ ] Extract into a fresh environment. Disable network access and compile the tagged project using the generated module cache. Verify the output works.
- [ ] Exercise missing input fields, invalid repository, missing tag, invalid subdirectory, malformed module, unavailable dependency and empty dependency output. Assert the relevant failure and absence of a reported successful artifact.
- [ ] Build twice in independent directories. Compare archive contents and hashes. Document any differences before requiring byte-for-byte equality.

### Acceptance criteria

- [ ] Root and nested modules build from the expected tag and compile offline using only their generated dependencies.
- [ ] Failure cases produce actionable errors and cannot masquerade as successful builds.
- [ ] Reproducibility results and temporary directory cleanup are recorded.

## Part 5 — Rust vendoring

**Priority** High · **Complexity** High · **Prerequisites** Part 1

Inspect `ci/build-rust-deps.sh`, `scripts/vendor_crates.py`, the shared build library and both scheduled and manual build workflows.

### Tasks

- [ ] Create tagged fixtures for a standalone package with a registry dependency, a workspace with a nested member, a missing lockfile and an inconsistent lockfile.
- [ ] Trace dependency retrieval in Cargo, pycargoebuild and the Python downloader. Choose a controlled local source or prepared fixture cache for each path. Prevent live registry fallback without bypassing verification or repacking.
- [ ] Run the Rust build through stdin. Require exactly two stdout lines containing the vendor archive path and a usable project base directory. Keep that checkout alive until crates generation finishes.
- [ ] Inspect the `-vendor.tar.xz` archive for valid compression, the `cargo_home/gentoo/` prefix, expected sources and Cargo checksum metadata.
- [ ] Invoke `vendor_crates.py` through the production uv dependency group using the returned directory. Check the `-crates.tar.xz` contents, versions, prefix and checksum metadata. Exercise a workspace member and the diagnostic for a virtual workspace root.
- [ ] Compile each supported archive format independently in a fresh offline environment. Do not let one archive or an existing Cargo cache satisfy another format's dependencies.
- [ ] Exercise omitted, enabled and disabled `build_crates` settings at the workflow decision point. Verify which artifacts are produced. Reuse the production decision where possible.
- [ ] Cover missing manifests, missing or inconsistent lockfiles, invalid subdirectories, unavailable crates, corrupt archives and checksum mismatches. Verify these failures reach the caller.
- [ ] Clean up test-owned checkouts after the final consumer finishes, including when a later step fails.

### Acceptance criteria

- [ ] Both Rust archive paths run with controlled dependencies and support their intended offline builds.
- [ ] Workspace, nested project and optional artifact behavior is verified.
- [ ] Corrupt or incomplete dependencies cannot produce a reported successful build.

## Part 6 — Gentoo compatibility

**Priority** Critical · **Complexity** High · **Prerequisites** Parts 4 and 5

Prove that the artifacts work with the eclasses and Portage phases used by the consuming overlay.

### Tasks

- [ ] Inspect representative ebuilds in the associated overlay and the relevant Gentoo eclasses. Record the revisions examined, distfile names, directory layouts, variables, unpack behavior and required build phases.
- [ ] Prepare a reproducible Gentoo container with Portage, a recorded Gentoo repository snapshot, Go, Rust and required tools. Separate network-enabled preparation from offline validation and document how to refresh it.
- [ ] Create minimal test ebuilds for Go, Rust vendor and Rust crates archives. Include nested sources. Match the consuming ebuilds' configuration.
- [ ] Build fixture source archives and populate an isolated DISTDIR with those sources and the actual artifacts from Parts 4 and 5. Prepare manifests and any build prerequisites before cutting off network access.
- [ ] Disable networking, isolate caches and run the applicable Portage phases through compilation and installation into an isolated image directory. Check the installed output.
- [ ] Repeat with a required dependency removed, an incomplete archive and an incorrect layout. Ensure the failed phase demonstrates the intended problem. Refresh fixture manifests when necessary so an unrelated stale digest cannot mask a layout failure.
- [ ] Record container setup time, per-case runtime, disk use and diagnostics needed to reproduce failures.

### Acceptance criteria

- [ ] Representative Go and Rust ebuilds consume each supported format and produce working output without network access.
- [ ] Negative controls fail for the intended reason, demonstrating that undeclared caches cannot conceal missing dependencies.
- [ ] No production overlay files or releases are changed.

## Part 7 — Release lifecycle

**Priority** High · **Complexity** Medium · **Prerequisites** Parts 3, 4 and 5

Inspect `ci/create-release.sh`, `ci/prune-old-releases.sh`, `.github/workflows/prune-old-releases.yml` and both build workflows.

### Tasks

- [ ] Provide a fake GitHub CLI that serves fixture inventories, records arguments and asset paths, captures release notes before temporary files disappear and can simulate failures. Reject unexpected calls. Never delegate to a real GitHub CLI.
- [ ] Use real fixture artifacts. Verify release tags, titles, vendored and preemptive notes, uploaded filenames and optional crates inclusion. Independently compute the expected checksums from each artifact.
- [ ] Exercise missing artifacts, failed publication and existing-release handling at the stage that owns each decision.
- [ ] Run the real pruning script against controlled inventories. Compare the exact recorded deletion requests with a hand-authored expected set, including repository and tag cleanup arguments.
- [ ] Test preview behavior separately from scheduled pruning. Trace the manual dry-run and package-filter inputs through the workflow. Record discrepancies between advertised and actual behavior.
- [ ] Simulate list and delete failures. Verify diagnostics and record how errors reach the workflow.

| Inventory or mode | Expected outcome |
| --- | --- |
| Vendored versions | All preserved |
| Preemptive releases within limit | All preserved |
| More preemptive releases than allowed | Only excess older releases selected |
| Zero retention | All eligible preemptive releases selected, vendored releases preserved |
| Multiple packages with different limits | Independent decisions for each package |
| Invalid versions or unrelated releases | No unintended deletion |
| Empty inventory or preview mode | No deletion requests |

Include versions such as 1.9 and 1.10 and vary publication order to expose incorrect sorting.

### Acceptance criteria

- [ ] Metadata, assets and checksums match actual fixture builds.
- [ ] Each inventory produces exactly the intended operations. The preview issues no deletion requests.
- [ ] No real GitHub operations occur, including during simulated failures.

## Part 8 — Complete pipeline

**Priority** Critical · **Complexity** High · **Prerequisites** Parts 3–7

Connect the existing fixtures into a full run from discovery through simulated publication and pruning.

### Tasks

- [ ] Feed the generated index to the matrix builder. Use the resulting entries to invoke the Go and Rust builds, including optional crates generation.
- [ ] Pass the actual artifacts through archive validation and the Gentoo checks. Send only validated artifacts to the simulated publisher. Use the resulting simulated inventory for the next discovery and pruning run.
- [ ] Exercise Go-only, Rust-only, mixed-language and empty matrices. Run twice against the same simulated inventory to catch accidental republication.
- [ ] Inject a build failure and an artifact finalization failure. Verify the failed package cannot reach publication and independent packages can still complete.
- [ ] Check the actual shell exit status at each workflow boundary. Pay attention to process substitutions read by `mapfile` in the shared library and both build workflows. Include a failed producer that emits plausible output before exiting.
- [ ] Exercise the production orchestration wherever possible. If inline workflow logic prevents direct execution, identify the smallest shared entry point and document any remaining gap. Avoid a second implementation of production decisions in the test harness.
- [ ] Separate the routine fixture run from the container-dependent run so the fast suite remains usable locally. Identify clearly when Gentoo verification was skipped.

### Acceptance criteria

- [ ] A full run from overlay to simulated pruning succeeds for both languages, including the Gentoo stage.
- [ ] A second run skips released versions. An empty matrix causes no build or publication.
- [ ] Failed or invalid artifacts never reach simulated publication. An unrelated successful entry is unaffected.
- [ ] The results distinguish tested workflow behavior from any remaining simulation assumptions.

## Part 9 — Scheduled upstream validation

**Priority** Medium · **Complexity** Medium · **Prerequisites** Part 8

Detect changes in live upstream dependencies and tooling separately from deterministic pull request tests.

### Tasks

- [ ] Select packages from the current production manifest covering root and nested Go modules, standalone Rust, workspaces and crates generation both enabled and disabled. Document why each package was chosen and any gaps.
- [ ] Record known-good versions for repeatable comparisons. Add a separate mode for recent eligible versions to detect upstream changes. Log resolved tags and revisions.
- [ ] Create a dedicated weekly and manually triggered workflow with package selection, read-only permissions, independent matrix failures, explicit timeouts and useful diagnostics.
- [ ] Reuse artifact and Gentoo checks. Keep upstream fetching separate from offline compilation. Exclude production release creation and pruning entirely.
- [ ] Report the package, version, stage and evidence for each failure. Distinguish build regressions, upstream changes, registry or GitHub outages, Gentoo issues and runner failures. Mark uncertain causes as unresolved.
- [ ] Verify both modes and package filtering. Compare a failing recent version with its pinned counterpart before attributing a regression.

### Acceptance criteria

- [ ] Both modes exercise real upstream packages and produce per-package results without publishing artifacts as releases.
- [ ] A single failure does not cancel remaining packages. Network failures do not block routine pull request checks.
- [ ] Document how to refresh the representative package list and pinned versions.

## Part 10 — CI enforcement and documentation

**Priority** Medium · **Complexity** Low · **Prerequisites** Parts 1–9

Make the suite maintainable for contributors and identify reliable merge checks.

### Tasks

- [ ] Review the separation between validation, routine integration, Gentoo builds, live upstream checks and production releases. Compare actual triggers with the proposed policy below.
- [ ] Add job summaries with the failing package, stage, relevant logs and reproduction command. Retain useful failure artifacts for a documented period. Exclude credentials and unnecessary workspace contents.
- [ ] Review observed runtimes, flakiness, cache isolation and runner costs. Set Gentoo frequency using those observations.
- [ ] Write `docs/testing.md` covering prerequisites, setup, all local commands, individual categories, fixtures, regression tests, upstream updates, troubleshooting and CI results. Link it from the README.
- [ ] Reproduce the documented commands from a clean checkout and record any platform limitations.
- [ ] Recommend required and informational checks based on measured reliability. Leave branch protection and other repository settings unchanged unless separately authorized.
- [ ] Reconcile this plan, its checklists, actual workflow behavior and outstanding issues.

### Acceptance criteria

- [ ] A contributor can reproduce routine CI checks from the documentation and diagnose a representative failure.
- [ ] Required-check recommendations account for skipped jobs, runtime and external dependencies.
- [ ] The tracker and log identify verified outcomes and any outstanding work.

## Proposed execution policy

| Category | Pull request | Default branch | Scheduled | Manual |
| --- | --- | --- | --- | --- |
| Python, workflow and manifest validation | Yes | Yes | — | Yes |
| Discovery, Go and Rust fixture tests | Yes | Yes | — | Yes |
| Release simulation and fixture pipeline | Yes | Yes | — | Yes |
| Gentoo compatibility and full offline pipeline | Conditional | Yes | Yes | Yes |
| Pinned and recent upstream builds | — | — | Weekly | Yes |

Use measured costs and reliability to decide when Gentoo runs on pull requests. A skipped container test must be distinguishable from a successful full build.

## Definition of done

- [ ] Routine CI exercises real Python and Bash entry points and validates the data passed between them.
- [ ] Python checks, workflow validation and manifest validation catch invalid inputs.
- [ ] Both languages compile offline using generated dependencies, including the intended Gentoo ebuild consumers.
- [ ] Simulated publication and retention decisions are correct. Failed builds cannot be published.
- [ ] Scheduled upstream checks are operational and independent of routine pull request tests.
- [ ] Local commands and fixture maintenance are documented. Routine tests require no production credentials.

## Implementation log

Append one entry per implementation session. Preserve previous entries so a fresh agent can see what changed and which checks remain outstanding.

```markdown
### Part N — Short description

**Date** YYYY-MM-DD
**Status** Complete / Partial / Blocked / In progress

#### Changes and files

#### Tests added

#### Verification commands and results

#### Defects and resolutions

#### Deviations and outstanding work

#### Handoff and recommended next part
```
