# CodeQL Orchestration

> Status: Phase 3 — implemented (optional provider)
> Parent: [11-CODEQL-INTEGRATION.md](11-CODEQL-INTEGRATION.md)

## 1. Role

Phase 3 extends the Phase 2 CodeQL adapter from "consume supplied SARIF" to
full orchestration: detect languages → create a database → run queries →
produce SARIF → normalize → map to WAF controls. CodeQL remains **optional** —
its absence never fails an assessment.

## 2. Pipeline

1. **Detect languages** — scan the repo for CodeQL-supported extensions
   (go, python, javascript, java, ruby, csharp, cpp, swift), skipping
   `.git`/`node_modules`/`vendor`/`.waf`.
2. **Create database** — `codeql database create <db> --source-root <repo>
   --language <langs> --overwrite`.
3. **Run queries** — `codeql database analyze <db> --format sarif-latest
   --output <sarif> <lang>-security-and-quality.qls …` (or configured packs).
4. **Produce SARIF** — written to the run's work dir.
5. **Normalize** — the Phase 2 `codeql` provider reads the SARIF via
   `Context.SARIFPath` and emits `codeql.alert` records.
6. **Map to controls** — `rules/mappings/codeql-mapping.yaml` maps query IDs to
   WAF controls + issue classes.

## 3. Provenance preserved

- **CodeQL version** — `codeql version --format=terse`, recorded on the
  provider status and `codeql.dbmeta` record.
- **Query/pack info** — the suites run are recorded in the orchestration result.
- **Commit SHA** — carried through `Options.CommitSHA` into evidence records.

## 4. Unavailability semantics

`codeql.Check()` reports `{available, version, cli_path, reason}`. When the CLI
is absent (`PATH` or `CODEQL_CLI_PATH`):

- the assessment **does not fail**;
- CodeQL-dependent controls report **NOT_ASSESSED**;
- the provider status and dashboard clearly show CodeQL as unavailable.

## 5. Wiring

The orchestrator runs `codeql.Run` before `engine.Run` and passes the SARIF
path via `engine.Config.CodeQLSARIF` → `providers.Context.SARIFPath`, which the
provider checks before the in-repo fixture path. Live orchestration therefore
reuses the exact Phase 2 normalization/mapping path.

## 6. Licensing

WAF Assessor **invokes a customer-supplied `codeql` CLI**; it does not bundle
or redistribute CodeQL. The Phase 0 licensing questions (GitHub's CodeQL
license terms for third-party/commercial use) remain **unresolved** — no
licensing claims are made. Customers must supply a properly licensed CodeQL CLI.
