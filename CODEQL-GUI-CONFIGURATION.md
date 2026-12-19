# CodeQL GUI Configuration

CodeQL is an optional, externally-licensed dependency. Assessor does **not**
bundle, download, or redistribute CodeQL, and makes no licensing claims. When
CodeQL is unavailable, dependent controls report `NOT_ASSESSED` — they are not
scored as pass.

## Status

`Settings → CodeQL` shows the current status:

- `✓ Ready · version X.Y.Z · /path/to/codeql` — CodeQL is available.
- `CodeQL unavailable` — no CLI found; a reason is shown (e.g. "codeql CLI not
  found on PATH or CODEQL_CLI_PATH").

## Configure a custom path

If `codeql` is not on `PATH`, set an explicit path:

1. Open `Settings → CodeQL`.
2. Enter the **CodeQL CLI path** (e.g. `/usr/local/bin/codeql`).
3. Click **Save path**.

The path is validated (must exist and pass `codeql version`) before being saved.
It is persisted to `<data>/codeql-path.txt` (0600) and takes precedence over
`PATH` and the `CODEQL_CLI_PATH` environment variable. To clear the override,
save an empty path.

## Test

Click **Test CodeQL** to run `codeql version` against the configured/detected
CLI and confirm it works.

## Detection order

The CLI is resolved in this order:

1. GUI-configured path (`<data>/codeql-path.txt`).
2. `CODEQL_CLI_PATH` environment variable.
3. `codeql` on `PATH`.

## Effect on assessments

CodeQL-dependent controls (e.g. injection, path-traversal, SSRF, deserialization,
weak-crypto checks) require a licensed CodeQL CLI. Without one they report
`NOT_ASSESSED` with reason `CODEQL_UNAVAILABLE`, which does not count as a pass
and does not inflate the score.
