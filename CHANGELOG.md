# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/) and this project adheres to
[Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed
- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).
- Gatehouse triage gets `review_result` from the review job, so a pull request
  whose review died before posting anything is held instead of passing.
- The container release runs constitution v1.51.0's `container-release.yml`
  (was v1.46.0) and grants it `issues: write`, so a failed scheduled rebuild
  opens an issue instead of only warning. A `v*` promote now also refuses an
  image whose `version` label names a different release of this repo.

### Fixed

- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).

## [1.1.0] - 2026-11-18

### Added

- A release of this image now **dispatches a python-sdlc rebuild**
  (`.github/workflows/container.yml`). python-sdlc bakes this binary with
  `COPY --from=gourmand`, so without the dispatch a release here left 35 Python
  repos running the previous Gourmand locally while CI's reusable
  `gourmand.yml` pulled this one -- local and CI disagreeing on the same diff,
  which is the failure python-sdlc exists to remove. Constitution XII (v1.30.0)
  makes it a rule; the Container Image profile already required it of any image
  others build `FROM`. `crunchtools/constitution`'s `validate-cascade` check is
  what found the missing edge.
- `com.crunchtools.gourmand.upstream` image label naming the bundled upstream
  gourmand version; the version now lives in one `ARG UPSTREAM_VERSION` in the
  Containerfile.

### Changed

- Constitution is now a v1.18.0 manifest: it holds only what is specific to
  this repo; fleet and profile rules apply by reference.
- Constitution validation is pinned to the inherited release via
  `.github/workflows/constitution.yml`.
- Dependabot auto-merges GitHub Actions minor and patch updates.

### Fixed

- `pattern` on a `[[exceptions]]` entry is now honoured. Upstream v0.16.5 has
  no such field and serde dropped it silently, so an exception written for one
  finding suppressed every finding of that check in the file. The image now
  builds from the v0.16.5 tag plus `patches/0001-honour-exception-pattern.patch`:
  an entry with a `pattern` suppresses only findings whose item contains it
  as a literal substring (the message, for a finding with no item), and no
  longer skips the whole file. Entries without `pattern` keep their path-wide
  behaviour. The patch's tests run in the image build
  (`tests/build/patch-tests.sh`, which fails if they match nothing), and
  `tests/image/exception-pattern.sh` checks the built binary. Fleet repos whose `pattern` entries named the
  wrong text will report the findings those entries used to hide.

## [1.0.0] - 2026-09-19

First tagged release. Entries accrue from 2026-09-19 forward (RT #1484).

### Changed

- **BREAKING:** Upstream gourmand moved from rev `916a1317` (2026-03-09,
  self-reported `v0.1.0`) to the **v0.16.5** tag, ~4,000 commits ahead
  (RT #1482). Consumers must migrate; see below.
- The upstream CLI is now subcommand-based. `gourmand --full <path>` is gone
  in favour of **`gourmand check --full <path>`**.
- Check surface grew from **35 to 89** checks.

### Fixed

- Upstream no longer zeroes every threshold when a project has a
  `gourmand.toml` with no `[thresholds]` table. In `v0.1.0` that silently set
  every threshold to `0`; adopters worked around it by restating the built-in
  defaults verbatim. Those workaround blocks should now be **deleted** —
  `Thresholds::default()` returns the real defaults.

### Migration

This image is published as a pinned tag. `:latest` still serves the previous
build so adopters can cut over one repo at a time via gatehouse `v0.6.0`.

Per consuming repo:

1. Delete the `[thresholds]` block from `gourmand.toml`. Upstream **hard-errors**
   on the old field names (20 were renamed in v0.14.x).
2. Add a `classification` to every `[[exceptions]]` entry — one of
   `gourmand_bug`, `by_design`, `accepted_bad_taste`, `fix_planned`. Required
   at runtime.
3. Add a `[[check_overrides]]` entry, with `classification`, for every check
   disabled in `[checks]`.
4. Bump `uses: crunchtools/gatehouse/.github/workflows/gourmand.yml@v0.5.0`
   to `@v0.6.0`.

Bare check slugs (`random_scripts`) still resolve to compound IDs
(`CH009-random_scripts`) automatically — no edits needed to `check =` fields.

Note: `gourmand upgrade` and `gourmand migrate-check-names --apply` both
hard-stop on the `[thresholds]` error and instruct you to run the command you
just ran. Remove the block by hand first; `upgrade --apply` works after that
(and requires a clean git tree).

### Requirements

- Upstream requires **rustc >= 1.95**. `quay.io/hummingbird/rust:latest-builder`
  ships 1.98.1.
