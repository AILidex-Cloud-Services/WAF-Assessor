# Evidence Explorer

The Evidence Explorer lets an assessor navigate bidirectionally between
findings and the evidence that produced them, supporting audit and triage.

## 1. Navigation

- **Finding → Evidence** — from a finding, list the evidence records it cites
  (its `EvidenceRefs`, with role primary/supporting).
- **Evidence → Findings** — from an evidence record, list every finding that
  references it.

## 2. Displayed fields

For each evidence record the explorer shows:

- evidence ID
- provider (e.g., `github-api`, `repository-filesystem`, `workflow-analyzer`)
- provider version
- repository
- commit SHA
- path (when the evidence is located)
- line range (when applicable)
- collection time
- content hash (SHA-256 of the record)
- raw evidence reference

## 3. API

- `GET /api/assessments/{id}/evidence` — evidence for an assessment.
- `GET /api/evidence/{evidence_id}` — a single evidence record plus the findings
  that reference it.
- `GET /api/findings/{finding_id}` — a finding plus its evidence refs.

(Exact route names follow the API surface in `internal/api`; the GUI pages call
these endpoints.)

## 4. GUI

The Evidence Explorer page provides:

- a searchable evidence list (filter by provider, type, path),
- a detail pane showing the fields above,
- a "referenced by" list linking back to findings,
- a "for finding" view listing a finding's evidence.

## 5. Security

- Evidence records contain **metadata and attributes**, not credentials. The
  explorer never renders GitHub App private keys, installation tokens, session
  tokens, or passwords.
- Repository-controlled strings in evidence (paths, workflow names) are escaped
  in the GUI and reports — no repository content can execute JavaScript.
- Evidence content hashes let an assessor confirm a record is unchanged since
  collection (ties into the integrity manifest).
