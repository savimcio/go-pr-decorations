# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This repo currently hosts a **reusable GitHub Actions workflow** for decorating Go pull
requests — it does not (yet) contain a Go module of its own. The deliverable is the workflow
in `.github/workflows/go-pr-decorations.yml`, which other Go repositories call to get:

- **Inline static-analysis issues** on the PR diff via `golangci/golangci-lint-action@v8`
  (v8 emits native line-attached annotations — no extra service or token).
- **Per-line "not covered" decorations** on the PR diff via `go test -coverprofile`, with a
  step that emits GitHub-native check annotations (`::warning file=...,line=...` workflow
  commands) for uncovered lines — no token, no GitHub App, no third-party service. These
  ride on GitHub's native line-attached check-annotation primitive (the same mechanism
  `golangci-lint` uses), so they appear inline on the diff. Tradeoff: these are discrete
  per-line annotation markers, **not** the continuous colored "gutter" strip that the
  Codecov App overlay draws — that specific visual is the only thing that required an App.

## Architecture

The pieces are interdependent — changing one usually means touching another:

- `.github/workflows/go-pr-decorations.yml` — the reusable workflow (`on: workflow_call`).
  Two jobs: `lint` (golangci-lint) and `test` (race-enabled coverage → native per-line diff
  annotations for uncovered lines, plus a total coverage % written to the job summary via
  `go tool cover -func`). Inputs: `go-version` (default `stable`), `working-directory`
  (default `.`), `golangci-lint-version` (default `v2.1`), `coverage-annotations` (default
  `true`). No secrets required.
  The `working-directory` default lives in **per-job** `defaults.run`, not top-level — the
  `inputs` context is not available in a workflow's top-level `defaults`.
- `.github/workflows/ci.yml` — this repo's own CI / example caller. Because there is no Go
  module here, a `detect` job checks for `go.mod` and the `go` job (which calls the reusable
  workflow) is gated on `needs.detect.outputs.has-go == 'true'`. A `validate-workflows` job
  runs `actionlint` on every push/PR so CI is green even with no Go code present.
- `.golangci.yml` — **golangci-lint v2 schema** (`version: "2"`, `linters.default` +
  `enable`, plus `formatters`). Required by action v8, which needs golangci-lint v2.x. Do
  not revert this to the flat v1 layout.
- Coverage decorations need no separate config file — the `test` job parses the coverage
  profile and emits the `::warning` annotations (and the summary %) inline.

## Commands

```bash
# Lint the workflow YAML (this repo's primary check)
actionlint .github/workflows/go-pr-decorations.yml .github/workflows/ci.yml

# Verify the golangci-lint config (requires golangci-lint v2.x installed)
golangci-lint config verify
```

## Conventions

- **Validate workflow changes with `actionlint` before committing** — it catches
  context-availability errors (e.g. `inputs` used where it isn't allowed) that plain YAML
  parsing misses.
- Action versions are pinned to current majors: `checkout@v4`, `setup-go@v5`,
  `golangci-lint-action@v8`, `upload-artifact@v4`, `raven-actions/actionlint@v2`.
- Coverage decoration uses **GitHub-native check annotations** emitted as `::warning`
  workflow commands — token-free, no GitHub App, no third-party service. For context: the
  continuous *gutter-strip* visual (as opposed to discrete per-line annotations) is an
  App-rendered overlay with no native equivalent, but the chosen approach deliberately
  avoids any external service, so that visual is out of scope.
- Full end-to-end behavior (inline lint annotations + per-line coverage annotations) can
  only be observed in a consuming repo that has real Go code — not in this repo. No Codecov
  App or token is needed anymore.
