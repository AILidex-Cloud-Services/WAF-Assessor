# GUI User Guide

WAF Assessor is fully operable from a browser GUI. No CLI is required for normal
operation. This guide walks an administrator through the complete workflow.

## 1. Start the server

```bash
waf-assessor serve --addr 127.0.0.1:8080 --data /var/lib/waf-assessor
```

Open `http://127.0.0.1:8080/` in a browser.

## 2. First-run setup

On first launch the GUI shows a **bootstrap** screen to create the admin account
(or set `WAF_ADMIN_PASSWORD` before starting). After login you land on the
Dashboard.

## 3. Connect GitHub

`Settings → GitHub`:

- **GitHub provider** — GitHub.com or GitHub Enterprise Server.
- **GitHub API URL** — for GHES only (e.g. `https://ghes.host/api/v3`).
- **Organization** — the org to assess.
- **App ID** and **Installation ID** — from your GitHub App.
- **App private key (.pem)** — click the file picker and select the `.pem` file
  downloaded when you created the App. The key is stored locally (0600) and is
  **never** displayed again, returned by the API, or stored in the browser.

Click **Connect GitHub**. Once connected the panel shows `Configured ✓` with the
instance/org/app-id and a masked `Private key: Configured ✓` line.

**Test connection** runs a real diagnostic sequence (API reachable → App auth →
installation → org → repository access) and reports safe step results such as
`✓ repository_access — 8 repositories available`. It never returns tokens or keys.

## 4. Discover and select repositories

`Repositories` lists every repository the App can access with visibility,
default branch, language, and archived status. Use **Search** to filter,
**Select all** / **Clear** to manage the selection, and **Refresh** to re-fetch.
The selected count is shown above the table.

## 5. Run an assessment

Choose an **Assessment profile** (Full WAF, Security, Governance, Architecture,
Collaboration, Productivity) and click **Run assessment**. A progress view shows
each repository's stage (waiting → fetch → evaluating → done). On completion you
are taken to the Assessments list.

You can also **Assess a local path** for a repository already on disk.

## 6. Review results

- **Dashboard** — score, grade, finding counts, pillar rollup, remediation status.
- **Assessments** — history with score/grade/findings, per-row **Verify**
  (integrity check) and **Open** (report) actions, and an A-vs-B **Compare**.
- **Findings** — pick an assessment to see rule, title, pillar, severity, status,
  reason code, and remediation state. ASSESSOR+ can change remediation status.
- **Coverage** — control coverage and automatable/human-review breakdown.
- **Evidence** — inspect evidence records (provider, repo, commit, source, hash,
  content) with sensitive values redacted.

## 7. Reports

Each assessment produces a static, self-contained report under
`/reports/<id>/index.html` — open it in a browser or share the directory. Use
**Verify** to re-check report integrity (hash chain + file hashes).

## 8. CodeQL

`Settings → CodeQL` shows status (`✓ Ready · version · path` or `unavailable`).
Set a custom **CodeQL CLI path** and use **Test CodeQL** to verify. When CodeQL
is unavailable, dependent controls report `NOT_ASSESSED` — they are not scored
as pass. Assessor does not bundle or license CodeQL.

## 9. Roles

- **VIEWER** — read-only (dashboard, findings, reports, evidence).
- **ASSESSOR** — + run assessments, manage remediation.
- **ADMIN** — + GitHub/CodeQL configuration, user management, audit log.
