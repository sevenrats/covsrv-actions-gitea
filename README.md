# actions-gitea — Coverage Report & Upload

A reusable Gitea composite action that generates coverage reports from a
`.coverage` file and uploads them to [covsrv](https://coverage.crandall.codes).

## What it does

1. Takes a `.coverage` file produced by your test step
2. Generates **HTML**, **Cobertura XML**, **JSON**, and **LCOV** reports
3. Packages the HTML report into a tarball
4. Uploads the tarball to covsrv

## Prerequisites

- **`coverage`** (Python coverage.py) must be available on `$PATH` in the runner.
- **`curl`** must be available (present on most runners by default).

## Usage

```yaml
name: CI

on:
  push:
    branches: [main]

jobs:
  test-and-report:
    runs-on: debian-13
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Run tests with coverage
        run: |
          pytest --cov=. --cov-report= -sx
          # produces .coverage in the workspace root

      - name: Upload coverage
        uses: git.crandall.codes/covsrv/actions-gitea@main
        with:
          coverage-token: ${{ secrets.COV_TOKEN }}
          # coverage-file: ./.coverage          # default
          # reports-endpoint-url: https://coverage.crandall.codes/reports  # default
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `coverage-file` | no | `./.coverage` | Path to the `.coverage` data file |
| `coverage-token` | **yes** | — | Bearer token for covsrv authentication |
| `reports-endpoint-url` | no | `https://coverage.crandall.codes/reports` | covsrv reports endpoint URL |
| `artifact-dir` | no | `coverage_html` | Directory where generated reports are written |

## Secrets

Store your covsrv token as a **repository or organisation secret** named
`COV_TOKEN` (or any name you prefer), then pass it via:

```yaml
with:
  coverage-token: ${{ secrets.COV_TOKEN }}
```

## License

MIT
