# Assessment Coverage

WAF Assessor reports **coverage transparency**: exactly which of the 62-control
catalog were assessed, which could not be, and why. Unimplemented controls are
never represented as PASS.

## 1. Catalog statistics

The catalog (`rules/controls/catalog.yaml`) defines 62 controls across five
pillars (productivity, collaboration, application-security, governance,
architecture). For each control the catalog records:

- `automation`: `AUTOMATABLE` | `PARTIALLY_AUTOMATABLE` | `HUMAN_REVIEW_REQUIRED`
- `assessment_method`: code-analysis | github-config | repository-analysis |
  workflow-ci-analysis | dependency-analysis | iac-analysis | human-review
- `scope`: repository | organization

The coverage summary reports:

- **total controls** (62)
- **implemented** — a rule exists in `rules/pillars/**`
- **unimplemented** — cataloged but no rule yet (→ `NOT_ASSESSED`/`UNIMPLEMENTED_RULE`)
- **automatable / partially automatable / human review** — by `automation` class
- **assessed** — produced a scored verdict this run
- **NOT_ASSESSED** — produced no verdict, with reason

## 2. Where coverage is shown

- **API** — `GET /api/coverage` returns the catalog stats and per-control status.
- **GUI** — the Coverage page renders the summary and a per-pillar breakdown.
- **Report** — a Coverage Summary section lists Pillar → Control → Result →
  evidence status.

## 3. Coverage Summary format

```
Application Security — 17 controls
  WAF-AS-01  PASS           evidence: api.repo.*, codeql.alert
  WAF-AS-07  PASS           evidence: api.repo.secret-scanning
  WAF-AS-14  PASS           evidence: actions.workflow
  WAF-AS-17  NOT_ASSESSED   reason: HUMAN_REVIEW_REQUIRED
  ...
```

Every `NOT_ASSESSED` row is explainable via its reason code (see §4).

## 4. NOT_ASSESSED reason codes

Controlled vocabulary (see `internal/model`):

| Code | Meaning |
|------|---------|
| `UNIMPLEMENTED_RULE` | cataloged control with no shipped rule |
| `MISSING_EVIDENCE` | required evidence absent though provider ran |
| `PROVIDER_UNAVAILABLE` | the evidence provider could not run |
| `INSUFFICIENT_GITHUB_PERMISSION` | App lacks a required permission |
| `CODEQL_UNAVAILABLE` | CodeQL toolchain not present |
| `UNSUPPORTED_LANGUAGE` | repo language has no analyzer |
| `UNSUPPORTED_PLATFORM` | feature absent on this platform/GHES version |
| `HUMAN_REVIEW_REQUIRED` | control is human-review by design |
| `ASSESSMENT_ERROR` | rule evaluation errored |

The report displays the reason code and detail for each NOT_ASSESSED finding.

## 5. Honesty invariants

- A control with no rule → `NOT_ASSESSED`/`UNIMPLEMENTED_RULE`, never PASS.
- A control whose required evidence is missing → `NOT_ASSESSED`, never PASS.
- A `PARTIALLY_AUTOMATABLE` control is never forced into a deterministic
  PASS/FAIL it cannot support; ambiguous cases yield `PARTIAL`.
- `HUMAN_REVIEW_REQUIRED` controls always produce `NOT_ASSESSED` with the
  collected evidence attached as supporting material.
