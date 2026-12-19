# Assessment History

> Status: Phase 3 — implemented

## 1. Storage model

History lives in **SQLite** (`<data>/waf.db`, pure-Go `modernc.org/sqlite`).
Only **metadata** is stored; large evidence/report artifacts stay on the
filesystem. The generated HTML report remains the **authoritative** assessment
artifact — SQLite is an index, not the source of truth.

## 2. Schema

- `assessment_runs` — run_id, org, profile, started/finished, engine/rules
  versions, status, repo_count, error.
- `assessments` — assessment_id, run_id, org, repository, branch, commit_sha,
  profile, timestamp, engine/rules versions, score, coverage, grade,
  report_path, report_hash, assessment_hash, previous_hash,
  verification_status, finding_count.
- `remediation_status` — finding_key (PK), repository, rule_id, status,
  updated_at, updated_by, note.
- `github_connection` — singleton: instance_url, app_id, installation_id, org,
  connected_at, status. **No secrets** (the private key is a 0600 file).

## 3. Immutability & chaining

Each assessment writes a **new immutable report directory**
(`reports/<assessment-id>-<repo>/`). Old artifacts are never modified. The
Phase 2 chain is preserved: `AppendChain` records `previous_assessment_id` /
`previous_hash` in `.waf-chain/chain.jsonl`, and the assessment's
`previous_hash` links to the prior content hash.

## 4. Verification status

After rendering, `integrity.Verify` runs immediately and the result
(`VERIFIED`/`FAILED`) is stored on the history record. `waf-assessor verify`
can re-check any report dir later.

## 5. API / GUI

- `GET /api/assessments` → history list (latest first).
- `GET /api/assessments/{id}` → metadata + `report_url`.
- `GET /api/assessments/{id}/findings` → findings read back from the report's
  `assessment.json`.
- GUI: Assessments page lists history with an **Open Report** link; reports
  work even if the GUI is stopped (they are plain static files).

## 6. Comparison

`GET /api/compare?a=<id>&b=<id>` loads both `assessment.json` files and returns
a deterministic diff (new/resolved/unchanged/changed findings, score + pillar
deltas) — see [PHASE-3-ARCHITECTURE.md](PHASE-3-ARCHITECTURE.md) §9.

## 7. Remediation status

Stored separately from immutable findings keyed by
`repo:rule_id:correlation_key`. Statuses: OPEN, ACKNOWLEDGED,
REMEDIATION_PLANNED, RESOLVED, ACCEPTED_RISK. Updating status never touches the
historical report; the GUI shows current status alongside findings.
