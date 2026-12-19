# AILidex Sentinel WAF Assessor — Frequently Asked Questions (FAQ)

**Product:** AILidex Sentinel WAF Assessor (v0.2.2)  
**Copyright:** © 2026 AILidex Cloud Services. All rights reserved.

---

## General & Architecture

### 1. What is AILidex Sentinel WAF Assessor?
AILidex Sentinel WAF Assessor is a self-hosted, single-binary assessment appliance that evaluates GitHub repositories and GitHub platform configuration against the **GitHub Well-Architected Framework** (Productivity, Collaboration, Application Security, Governance, and Architecture). It produces deterministic, evidence-backed findings and offline static HTML reports.

### 2. Does any of our source code, credentials, or assessment data leave our environment?
**No.** Everything runs locally inside your own workstation, server, Docker container, or Kubernetes cluster. There is no SaaS backend, telemetry, external CDN, or external font/script loading. The only outbound network calls occur if *you* configure a GitHub App to connect to your GitHub.com or GitHub Enterprise Server (GHES) instance.

### 3. Does it require an external database, Kubernetes, or message broker?
**No.** It runs as a single static binary backed by an embedded pure-Go SQLite database (`waf.db`) and the local filesystem. Docker and Kubernetes manifests are provided as optional deployment targets.

### 4. Can I run assessments completely offline / air-gapped?
**Yes.** You can assess any local repository directory via the GUI (**Repositories → Assess a local path**) or CLI (`waf-assessor assess --repository <path> --output <dir>`). Controls that require live GitHub API data or CodeQL will cleanly report `NOT_ASSESSED` with an explicit reason code, while all filesystem, git, workflow, dependency, and IaC controls run fully offline.

---

## Controls, Rules & Scoring

### 5. How many controls and rules are included?
The control catalog (`rules/controls/catalog.yaml`) defines **62 controls** across the 5 Well-Architected pillars. **45 controls** currently have implemented automated or human-review YAML rules (`rules/pillars/**`):
- Application Security: 11 rules
- Governance: 10 rules
- Productivity: 9 rules
- Architecture: 8 rules
- Collaboration: 7 rules

The remaining 17 catalog controls are transparently surfaced in the **Coverage** view and report as `UNIMPLEMENTED_RULE`—never hidden or marked `PASS`.

### 6. Why did a control get marked `NOT_ASSESSED` instead of `FAIL` or `PASS`?
WAF Assessor enforces a strict honesty invariant: **no finding without evidence**. A control is marked `NOT_ASSESSED` with a specific reason code when:
- `CODEQL_UNAVAILABLE` — CodeQL CLI is not configured or failed to run
- `PROVIDER_UNAVAILABLE` — The required evidence provider (e.g., `github-api` or `git`) was unavailable
- `INSUFFICIENT_GITHUB_PERMISSION` — The GitHub App lacks a required permission (HTTP 403)
- `MISSING_EVIDENCE` — The provider ran, but required evidence was not present
- `HUMAN_REVIEW_REQUIRED` — The control requires human judgment by design (supporting evidence is attached for review)
- `UNIMPLEMENTED_RULE` — Cataloged control without an implemented rule yet
- `ASSESSMENT_ERROR` — A rule evaluation error occurred

### 7. Why is my grade capped at `C` even though my score is above 80%?
To prevent misleadingly high grades when large portions of the framework couldn't be evaluated, any score with **coverage below 70%** is automatically capped at grade **C**. Enabling the GitHub App and CodeQL CLI increases coverage so `A` and `B` grades can be earned.

### 8. How does severity weighting work?
Each scored finding (`PASS = 1.0`, `PARTIAL = 0.5`, `FAIL = 0.0`) is weighted by severity:
- `critical`: 16
- `high`: 8
- `medium`: 4
- `low`: 2
- `informational`: 1

`NOT_APPLICABLE` findings are excluded from both score and coverage. `NOT_ASSESSED` findings are excluded from score but included in the coverage denominator.

### 9. Can we run assessments for just one pillar (e.g., Security only)?
**Yes.** Select one of the 6 bundled profiles in the GUI (`full-waf`, `security`, `architecture`, `governance`, `collaboration`, `productivity`). You can also define custom profiles in `rules/profiles/` using the same YAML schema.

---

## GitHub App & CodeQL Integration

### 10. Why does WAF Assessor use a GitHub App instead of a Personal Access Token (PAT)?
GitHub Apps provide fine-grained, read-only, organization-scoped permissions, short-lived installation tokens (automatically refreshed in memory), and cleaner auditability without tying access to an individual user's account.

### 11. How is the GitHub App private key (`.pem`) protected?
When uploaded through **Settings → GitHub**, the `.pem` file is stored on disk at `<data>/secrets/github-app-key.pem` with `0600` file permissions. It is never stored in SQLite, never returned to the browser, and never written to reports or logs. Installation access tokens are held in memory only and redacted from error output.

### 12. Does WAF Assessor support GitHub Enterprise Server (GHES)?
**Yes.** In **Settings → GitHub**, choose **GitHub Enterprise Server** and enter your instance's API base URL (e.g., `https://ghes.company.com/api/v3`).

### 13. Is CodeQL required? Is CodeQL bundled?
**CodeQL is optional.** The standalone Windows/Linux binaries do **not** bundle CodeQL; you point **Settings → CodeQL** at your own customer-licensed CodeQL CLI (either the executable or its containing folder). When absent, CodeQL-dependent controls report `NOT_ASSESSED` (`CODEQL_UNAVAILABLE`). *(Note: the provided `Dockerfile` optionally downloads the official CodeQL bundle during image build for container deployments.)*

### 14. Which programming languages does live CodeQL analysis support automatically?
- **Analyzed automatically without a build step:** JavaScript / TypeScript, Python, Ruby, Java / Kotlin (`--build-mode none`), and C# (`--build-mode none`).
- **Requires a build command (skipped automatically if none is provided):** Go, C/C++, and Swift.

---

## Reports, Integrity & Remediation

### 15. Can I share an HTML report with someone who doesn't have WAF Assessor installed?
**Yes.** Every report under `<data>/reports/<assessment-id>-<repo>/` is a 100% static, self-contained HTML bundle (relative links, embedded CSS/JS, inline SVG charts). Zip the folder and send it; recipients simply open `index.html` in any browser.

### 16. How do I verify a report hasn't been altered?
Click **Verify** on any row in the **Assessments** or **Dashboard** table, or run:
```bash
waf-assessor verify --report <path-to-report-dir>
```
Verification recomputes the SHA-256 hash of every file in the directory against `manifest.json` and flags modified, missing, or injected files.

### 17. Does changing a finding's remediation status modify the historical report?
**No.** Reports are immutable. Remediation statuses (`OPEN`, `ACKNOWLEDGED`, `REMEDIATION_PLANNED`, `RESOLVED`, `ACCEPTED_RISK`) are stored separately in SQLite and audited in the Audit Log.

### 18. How do I track posture improvement over time?
Go to **Assessments**, select an older assessment as **Compare A** and a newer one as **Compare B**, and click **Compare**. You'll see the overall score delta, per-pillar deltas, and every finding classified as `new`, `resolved`, `changed`, or `unchanged`.

---

## Security, Operations & Licensing

### 19. How are user passwords and sessions stored?
Passwords are hashed with `bcrypt` (`DefaultCost`). Session tokens are random 256-bit values stored in SQLite only as **SHA-256 hashes**, delivered to the browser in `HttpOnly`, `SameSite=Strict` cookies (8-hour TTL), and paired with per-session CSRF tokens (`X-WAF-CSRF`).

### 20. Can multiple people run assessments at the same time?
Multiple users can browse the UI, reports, findings, and coverage concurrently. However, **assessment execution is serialized** (one active assessment run at a time) to prevent concurrent CodeQL JVM processes from starving CPU/RAM. A second concurrent `POST /api/assess` returns HTTP `409`.

### 21. What happens if the server restarts while an assessment is running?
On startup, the SQLite store automatically sweeps any stale `running` rows in `assessment_runs` and marks them `failed` (`interrupted: process restarted`) so the UI never displays stuck runs.

### 22. Where can I find license terms and third-party attributions?
See `internal/gui/static/LICENSE.txt` and `internal/gui/static/NOTICE.txt` (also linked from the GUI footer and **Settings → About**).
