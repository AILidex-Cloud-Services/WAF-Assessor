# Multi-Repository Assessment

> Status: Phase 3 — implemented

## 1. Model

An **assessment run** groups N independent repository assessments:

```
Assessment Run (run_id)
├── Repository Assessment A  (own commit, evidence, findings, scores, report)
├── Repository Assessment B
├── Repository Assessment C
└── Org-level rollup         (aggregate metadata only)
```

Each repository is assessed **independently**: its own clone, pinned commit,
evidence records, findings, scores, and immutable report directory. Evidence is
**never** collapsed into one dataset — `Assessment.Repositories` always holds a
single per-repo result, and every evidence record carries its own `repository`.

## 2. Flow

1. User selects repositories (from discovery) + a profile.
2. For each target: resolve branch → commit SHA (SHA is authoritative), fetch a
   shallow clone at that commit into `<data>/clones/<repo>`.
3. Run the Phase 2 engine per repo → render report → write manifest → append
   chain → record history (linked by `run_id`).
4. Aggregate an org rollup.

## 3. Org rollup

`computeRollup` aggregates metadata across the run's assessments:

- `repo_count`, `assessed`, `failed`
- `mean_score`, `mean_coverage`
- `total_findings`, `by_status` counts
- per-pillar `PillarRollup` (mean score, pass/partial/fail counts)

The rollup is a summary view; it contains no merged evidence and does not
re-score — per-repo scores remain authoritative.

## 4. Cross-repository correlation

Phase 1/2 correlation keys are repo-scoped (`{repository}:...`), so findings on
different repos do not spuriously merge. Cross-repo correlation is only
"justified" when the same logical issue is intentionally tracked org-wide; the
rollup surfaces counts rather than fabricating cross-repo finding links.

## 5. Provenance

Every repository assessment records `repository`, `branch`, `commit_sha`,
`org`, `profile`, `timestamp`. The run records `run_id`, `org`, `profile`,
start/finish, engine/rules versions, status, repo_count.

## 6. API

`POST /api/assess` with `{profile, org, targets:[{owner,name,branch,commit_sha,clone_url|local_path}]}`
returns `{run, assessments[], org_rollup}`. A target with `local_path` skips
cloning (used for fixtures/local checkouts); a `clone_url` triggers a pinned
fetch.
