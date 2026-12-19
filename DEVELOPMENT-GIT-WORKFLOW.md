# Development — Git Workflow

This repository uses Git for a reviewable, auditable change history. Every phase
starts from a committed baseline and ends with a reviewable diff.

## Baseline

- **Initial commit:** `e5ece35` — "Phase 6 release candidate baseline".
- The baseline contains only project source: `internal/`, `cmd/`, `rules/`,
  `tests/`, `docs/`, `codeql/` (skeleton), `report-templates/`, `Dockerfile`,
  `go.mod`, `go.sum`, `.gitignore`.

## What is never committed

`.gitignore` excludes:

- **Secrets:** `*.pem`, `*.key`, `.env*`, `secrets/`, `github-app-key.pem`.
- **Runtime/generated data:** `.waf-data/`, `.waf-chain/`, `reports/`, `*.db*`.
- **Build artifacts:** `bin/`, `waf-assessor`, `*.exe`, `*.test`, `*.out`.
- **Vendored reference trees:** `codeql-main/` (upstream CodeQL source, not part
  of the module), `github-well-architected/` (upstream WAF knowledge repo).
- **OS/editor artifacts:** `.DS_Store`, `*:Zone.Identifier`, `.idea/`, `.vscode/`.

> If a secret is ever committed, rotate it immediately and rewrite history —
> do not rely on deletion in a later commit.

## Branches

- `master` — release-candidate line; always builds and passes tests.
- `phase-N-<short>` — one branch per phase's functional work, merged after the
  phase's verification sequence passes.
- `fix/<desc>` / `feat/<desc>` — scoped changes between phases.

## Commit expectations

- Small, focused commits; one logical change each.
- Commit message: imperative, references the area (e.g. `expr: handle []string
  in contains/in`).
- Never commit generated reports, runtime data, or secrets.
- Run `go build ./... && go vet ./... && go test ./...` before committing.

## Test requirements

- All existing tests must pass before merge.
- New rules/providers require positive + negative + missing-evidence fixtures.
- `tests/validation` (matrix, consistency, reproducibility) must stay green.
- A validation suite must fail on an unexpectedly empty fixture/rule population.

## Release tags

- Tag release candidates as `vX.Y.Z-rcN` and releases as `vX.Y.Z` on `master`
  once the phase's verification sequence is green.

## Generated-artifact policy

- Reports, manifests, chains, and SQLite are **outputs**, not source — never
  committed. They are reproduced by running the tool.
- Vendored reference trees (`codeql-main`, `github-well-architected`) are fetched
  out-of-band, not tracked.
