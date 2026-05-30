# Plan: Replace Codecov with native GITHUB_TOKEN coverage annotations

Started: 2026-05-30T00:00:00Z
Updated: 2026-05-30T01:00:00Z

## Goal
Drop the Codecov dependency entirely. Show per-line "not covered by tests" decorations on the
PR diff using only GitHub-native check annotations (`::warning::` workflow commands — no token,
no GitHub App, no third-party service). Keep total-coverage % visible via the job summary.

## Design
- `test` job: keep `go test -race -covermode=atomic -coverprofile=coverage.out` and the
  artifact upload. Remove the `codecov/codecov-action@v5` step.
- New step "Annotate uncovered lines on the PR diff" (runs only when `github.event_name ==
  'pull_request'` AND `inputs.coverage-annotations`):
  - Get module path: `go list -m` (run in working-directory).
  - Parse `coverage.out`: every block line `path:sL.sC,eL.eC stmts count` with `count == 0`
    is uncovered for lines sL..eL. Map profile path (full import path) → repo-relative by
    stripping the module prefix.
  - Compute PR-changed lines: `git diff --unified=0 <base.sha> HEAD -- '*.go'`, parse `@@`
    hunks for added-line ranges (new-file side).
  - Intersect uncovered ∩ changed per file; collapse contiguous lines into ranges; emit
    `::warning file=<rel>,line=<S>,endLine=<E>::Not covered by tests`.
  - Cap emitted annotations (e.g. 50) to respect GitHub's annotation display limit; if capped,
    `echo` a note to the step summary saying N more were omitted.
  - Implement as an inline Python3 heredoc (preinstalled on ubuntu-latest, no pip installs) so
    the reusable workflow stays self-contained.
  - Requires `fetch-depth: 0` on this job's `actions/checkout` so the base commit is available
    for `git diff`.
- New step "Coverage summary": `go tool cover -func=coverage.out | tail -1` total → append to
  `$GITHUB_STEP_SUMMARY` (replaces Codecov's %-report, no third party).
- Inputs/secrets: rename `upload-coverage` (boolean, default true) → `coverage-annotations`
  (boolean, default true). Remove the `CODECOV_TOKEN` secret block.
- Delete `codecov.yml`.
- `ci.yml`: no functional change needed (`secrets: inherit` still valid). Verify only.
- `CLAUDE.md`: rewrite all Codecov/gutter/octocov/`upload-coverage` references to the native
  annotations model, including the corrected "GitHub native primitive is line annotations"
  framing (annotations vs gutter-overlay distinction).

## Tasks
- [x] T1. Rework `go-pr-decorations.yml`: inputs rename, remove Codecov step + secret, add
      annotation step (inline Python) + coverage-summary step, set `fetch-depth: 0`.
- [x] T2. Delete `codecov.yml`; verify `ci.yml` still valid (it only passes `go-version` +
      `secrets: inherit`).
- [x] T3. Update `CLAUDE.md` — replace Codecov/gutter/octocov/`upload-coverage` references
      with the native-annotations model and corrected framing.
- [x] T4. Validate: `actionlint` exit 0, Python compiles, and end-to-end logic review (scratch
      module run) found no correctness bugs.
  - [x] T4.1 Independent logic review of the inline Python (path-strip, working-dir, hunks).

## Notes
- `::warning::` workflow commands are emitted to stdout — no `GITHUB_TOKEN` wiring required.
- Annotations only render inline on lines that are part of the PR diff; clipping to the diff
  also keeps the Checks tab clean and bounds the count.
- This repo has no `go.mod`, so the annotation path can't be exercised here end-to-end; it's
  validated via actionlint + logic review, exercised only in a consuming Go repo.
