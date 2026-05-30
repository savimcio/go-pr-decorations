# Go PR Decorations

A reusable GitHub Actions workflow for Go projects that decorates pull requests with:

- **Inline golangci-lint issues** — `golangci/golangci-lint-action@v8` emits native,
  line-attached annotations that appear directly on the PR diff.
- **Codecov coverage gutters** — coverage is uploaded to Codecov, which renders
  per-line coverage annotations ("gutters") on the diff.

## Setup

1. **Install the Codecov GitHub App** on the organization or repository
   (<https://github.com/apps/codecov>).
2. **Add the repository secret `CODECOV_TOKEN`** (Settings → Secrets and variables →
   Actions). Required for private repos; recommended for public repos.
3. **Ensure `.golangci.yml` and `codecov.yml` live at the repository root** so the
   linter and Codecov pick up the intended configuration.

## Calling from this repository

The example `ci.yml` references the reusable workflow by local path:

```yaml
jobs:
  go:
    uses: ./.github/workflows/go-pr-decorations.yml
    secrets: inherit
    with:
      go-version: stable
```

## Calling from another repository

Reference the workflow by `OWNER/REPO/...@ref` and pass any inputs you need:

```yaml
jobs:
  go:
    uses: OWNER/REPO/.github/workflows/go-pr-decorations.yml@v1
    secrets: inherit
    with:
      go-version: stable
      working-directory: .
      golangci-lint-version: v2.1
      upload-coverage: true
```

## Inputs

| Input                   | Type    | Default    | Description                                            |
| ----------------------- | ------- | ---------- | ------------------------------------------------------ |
| `go-version`            | string  | `stable`   | Go version passed to `actions/setup-go`.               |
| `working-directory`     | string  | `.`        | Directory containing the Go module.                    |
| `golangci-lint-version` | string  | `v2.1`     | golangci-lint version (must be v2.x for action v8).    |
| `upload-coverage`       | boolean | `true`     | Whether to upload coverage to Codecov.                 |

### Secrets

| Secret          | Required | Description                          |
| --------------- | -------- | ------------------------------------ |
| `CODECOV_TOKEN` | No       | Token for uploading coverage to Codecov. |

> **Note:** `golangci/golangci-lint-action@v8` requires **golangci-lint v2.x**.
> The bundled `.golangci.yml` uses the v2 schema (`version: "2"`).
