# AILidex Sentinel WAF Assessor — End-User Guide

**Product:** AILidex Sentinel WAF Assessor  
**Version:** 0.2.2  
**Methodology:** GitHub Well-Architected Framework (`github-well-architected@main`)  
**Copyright:** © 2026 AILidex Cloud Services. All rights reserved.

---

## Table of Contents

1. [Overview](#1-overview)
2. [System Requirements](#2-system-requirements)
3. [Installation & Startup](#3-installation--startup)
   - [Windows Installer (`waf-assessor-setup.exe`)](#31-windows-installer-waf-assessor-setupexe)
   - [Linux Binary](#32-linux-binary)
   - [Docker Container](#33-docker-container)
   - [Kubernetes](#34-kubernetes)
4. [First-Run Sign-In & Admin Bootstrap](#4-first-run-sign-in--admin-bootstrap)
5. [User Roles & Permissions (RBAC)](#5-user-roles--permissions-rbac)
6. [Configuring Integrations (Settings)](#6-configuring-integrations-settings)
   - [Connecting a GitHub App](#61-connecting-a-github-app)
   - [Configuring CodeQL CLI (Optional)](#62-configuring-codeql-cli-optional)
7. [Web GUI Walkthrough](#7-web-gui-walkthrough)
   - [Dashboard](#71-dashboard)
   - [Repositories & Running Assessments](#72-repositories--running-assessments)
   - [Assessments, Comparison & Verification](#73-assessments-comparison--verification)
   - [Profiles](#74-profiles)
   - [Findings & Remediation Tracking](#75-findings--remediation-tracking)
   - [Coverage](#76-coverage)
   - [Evidence Explorer](#77-evidence-explorer)
   - [Admin (Users & Audit Log)](#78-admin-users--audit-log)
8. [Understanding Scores, Grades & Statuses](#8-understanding-scores-grades--statuses)
9. [Static HTML Reports & Integrity Verification](#9-static-html-reports--integrity-verification)
10. [Command-Line Interface (CLI) Reference](#10-command-line-interface-cli-reference)
11. [Data Directory Layout & Backup](#11-data-directory-layout--backup)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. Overview

**AILidex Sentinel WAF Assessor** is a customer-hosted assessment appliance that evaluates GitHub repositories and GitHub platform configuration against the **GitHub Well-Architected Framework** across five pillars:

1. **Productivity** — CI/CD efficiency, test automation, reusable workflows, dependency automation
2. **Collaboration** — PR workflows, code ownership (`CODEOWNERS`), templates, documentation
3. **Application Security** — SAST/CodeQL code scanning, secret scanning, workflow hardening, dependency pinning
4. **Governance** — Branch protection, rulesets, Actions token permissions, organization 2FA, licensing
5. **Architecture** — Infrastructure as Code (Terraform, Kubernetes, Dockerfile, Compose, Bicep) hygiene and repository structure

Key guarantees:
- **Customer-hosted & private:** Your source code, credentials, evidence, and reports never leave your environment.
- **Deterministic & evidence-backed:** Every `PASS`, `PARTIAL`, or `FAIL` finding links to concrete evidence records. Missing evidence always produces `NOT_ASSESSED` with a reason code—never a fabricated `PASS`.
- **Tamper-evident static reports:** Every assessment generates a self-contained offline HTML report with inline SVG charts, `assessment.json`, and a SHA-256 `manifest.json` that can be verified independently.

---

## 2. System Requirements

| Component | Requirement |
|-----------|-------------|
| **Operating System** | Windows 10/11 / Server (x64), Linux (x64), or Docker/Kubernetes |
| **Git** | `git` on `PATH` (required for cloning remote GitHub repositories and collecting git history signals) |
| **Memory** | 512 MiB minimum for standard assessments; **6 GiB+ RAM** recommended when running live CodeQL analysis |
| **Disk** | ~50 MB for binary + ruleset; additional space in the data directory for clones, SQLite DB, CodeQL caches, and HTML reports |
| **CodeQL CLI** *(Optional)* | Customer-licensed CodeQL CLI for deep application-security SAST controls. Without it, CodeQL controls degrade gracefully to `NOT_ASSESSED` (`CODEQL_UNAVAILABLE`). |
| **Browser** | Any modern desktop browser (Edge, Chrome, Firefox, Safari) |

---

## 3. Installation & Startup

> **Important:** The `rules/` directory (catalog, rules, mappings, and profiles) is read from disk at runtime. Always keep `rules/` next to the binary or in the working directory.

### 3.1 Windows Installer (`waf-assessor-setup.exe`)

1. Run `waf-assessor-setup.exe` (Administrator privileges required).
2. Follow the setup wizard. By default, the application installs to:
   - Program files: `C:\Program Files\AILidex Sentinel WAF Assessor\`
   - Data directory: `C:\ProgramData\AILidex Sentinel WAF Assessor\`
3. Launch **AILidex Sentinel WAF Assessor** from the Start Menu. This starts the local server on `http://127.0.0.1:8080/` and opens your default browser automatically.

To run manually from PowerShell or Command Prompt:
```powershell
.\waf-assessor-windows-amd64.exe serve --addr 127.0.0.1:8080 --data .\.waf-data
```

### 3.2 Linux Binary

1. Place `waf-assessor-linux-amd64` alongside the `rules/` directory.
2. Make it executable and start the server:
   ```bash
   chmod +x ./waf-assessor-linux-amd64
   ./waf-assessor-linux-amd64 serve --addr 0.0.0.0:8080 --data ./.waf-data
   ```
3. Open `http://<host>:8080/` in your browser.

### 3.3 Docker Container

The repository `Dockerfile` builds a non-root container (`uid 10001`) bundling the binary, `rules/`, `git`, `python3`, `nodejs`, and the CodeQL CLI bundle:

```bash
docker build -t ailidex-sentinel-waf-assessor .
docker run -d \
  --name waf-assessor \
  -p 8080:8080 \
  -v waf-data:/data \
  -e WAF_ADMIN_PASSWORD="YourStrongPassword!" \
  ailidex-sentinel-waf-assessor
```

### 3.4 Kubernetes

Manifests are provided under `deploy/k8s/` (single-replica `Recreate` Deployment with a persistent `/data` volume, Service, and NGINX Ingress). See `deploy/k8s/README.md` for cluster-specific setup.

---

## 4. First-Run Sign-In & Admin Bootstrap

On first startup, when no users exist in SQLite:

- **Option A — Environment variable:** Set `WAF_ADMIN_PASSWORD` before starting `serve`. The server creates an `admin` account with that password.
- **Option B — Auto-generated password:** If `WAF_ADMIN_PASSWORD` is not set, `serve` generates a random password for `admin` and prints it **once** to stderr (it is never stored in plaintext or written to logs).
- **Option C — Web UI bootstrap:** If no users exist yet, open `http://127.0.0.1:8080/`, enter a username and password (minimum 8 characters), and click **Create the admin account**. Once the first user exists, bootstrap is permanently closed.

Sessions use `HttpOnly`, `SameSite=Strict` cookies valid for **8 hours**, with per-session CSRF tokens (`X-WAF-CSRF`) protecting all state-changing requests.

---

## 5. User Roles & Permissions (RBAC)

| Role | Permissions |
|------|-------------|
| **VIEWER** | View Dashboard, Repositories list, Assessments history, Comparison, Profiles, Findings, Coverage, Evidence Explorer, and open/verify HTML reports. |
| **ASSESSOR** | All `VIEWER` capabilities **plus** running assessments (remote or local) and updating finding remediation statuses. |
| **ADMIN** | All `ASSESSOR` capabilities **plus** configuring GitHub App & CodeQL CLI, managing users (create/delete), and viewing the Audit Log. |

---

## 6. Configuring Integrations (Settings)

Navigate to **Settings** (requires `ADMIN` role to modify).

### 6.1 Connecting a GitHub App

Connecting a GitHub App enables organization repository discovery, pinned shallow cloning, and live GitHub API evidence collection.

1. In GitHub (or GitHub Enterprise Server), create a **GitHub App** with read-only permissions:
   - **Repository permissions:** Contents (Read), Metadata (Read), Administration (Read, for branch protection/rulesets), Actions (Read), Dependabot alerts / Vulnerability alerts (Read), Code scanning alerts (Read), Secret scanning alerts (Read).
   - **Organization permissions:** Administration or Members (Read, for org 2FA check).
2. Install the App on your target organization and note:
   - **App ID**
   - **Installation ID**
   - **Private key (`.pem`)** downloaded from GitHub
3. In **Settings → GitHub**:
   - Select **GitHub.com** or **GitHub Enterprise Server** (enter API URL e.g. `https://ghes.example.com/api/v3` for GHES).
   - Enter **Organization**, **App ID**, and **Installation ID**.
   - Upload the `.pem` private key file.
   - Click **Connect GitHub**.
4. Click **Test connection** to run a live step-by-step diagnostic (API reachability, App JWT authentication, installation resolution, organization access, and repository count).

> **Security:** The `.pem` key is written to `<data>/secrets/github-app-key.pem` with `0600` permissions. It is never stored in SQLite, never returned to the browser, and never written to reports or logs.

### 6.2 Configuring CodeQL CLI (Optional)

1. In **Settings → CodeQL**, enter either:
   - The full path to the `codeql` / `codeql.exe` executable, **or**
   - The folder containing it (e.g., `C:\Tools\codeql` or `/opt/codeql`).
2. Click **Save path** (persisted to `<data>/codeql-path.txt`).
3. Click **Test CodeQL** to verify the CLI executes `codeql version`.

CodeQL resolution order: GUI-configured path (`codeql-path.txt`) → `CODEQL_CLI_PATH` environment variable → system `PATH`.

---

## 7. Web GUI Walkthrough

### 7.1 Dashboard
Displays high-level counts (total Assessments, Runs, Findings, CodeQL status, GitHub connection status), a table of recent assessments with one-click **Open** (static report) and **Verify** (manifest integrity check), and a breakdown of remediation statuses (`OPEN`, `ACKNOWLEDGED`, `REMEDIATION_PLANNED`, `RESOLVED`, `ACCEPTED_RISK`).

### 7.2 Repositories & Running Assessments
- **Remote GitHub repositories:** When connected to GitHub, use the search box, **Select all / Clear**, choose an **Assessment profile**, and click **Run assessment**.
- **Local path assessment:** Even without a GitHub connection (offline mode), enter any local repository directory path under **Assess a local path**, choose a profile, and click **Assess local**.
- **Live progress & logs:** While an assessment runs, the UI polls `/api/assess/status` and displays a progress bar, per-repository stage (`waiting → fetch → evaluating → done`), and a live auto-scrolling backend log.
- Assessments run sequentially (one run at a time) to prevent CPU/RAM contention during CodeQL analysis; attempting a concurrent run returns HTTP `409`.

### 7.3 Assessments, Comparison & Verification
- **History table:** Lists every assessment with ID, repository, short commit SHA, profile, score, grade, finding count, verification status, **Open** link, and **Verify** action.
- **Compare A vs. B:** Select any two assessments and click **Compare** to view score delta (`Δ`), per-pillar score deltas, and findings categorized as **New**, **Resolved**, **Changed** (status or severity), and **Unchanged**.

### 7.4 Profiles
Lists the 6 bundled assessment profiles from `rules/profiles/`:
- `full-waf` — All 5 pillars (default)
- `security` — Application Security only
- `architecture` — Architecture only
- `governance` — Governance only
- `collaboration` — Collaboration only
- `productivity` — Productivity only

### 7.5 Findings & Remediation Tracking
Select any assessment to inspect all findings (Rule ID, Title, Pillar, Severity, Status, `NOT_ASSESSED` Reason Code). Users with `ASSESSOR` or `ADMIN` roles can update each finding's remediation status (`OPEN`, `ACKNOWLEDGED`, `REMEDIATION_PLANNED`, `RESOLVED`, `ACCEPTED_RISK`). Remediation status is stored in SQLite separately from immutable reports, and every change is recorded in the Audit Log.

### 7.6 Coverage
Shows catalog transparency across all **62 controls**: how many are implemented (**45 rules** currently), unimplemented (**17 controls**), and their automation class (`AUTOMATABLE`, `PARTIALLY_AUTOMATABLE`, `HUMAN_REVIEW_REQUIRED`), grouped by pillar.

### 7.7 Evidence Explorer
Select an assessment to browse every normalized `EvidenceRecord` (`ev-0001`, …) with provider, type, file path, line range, and referencing rules. Click any evidence ID to inspect its full JSON attributes, SHA-256 content hash, raw artifact reference, and reverse-linked findings.

### 7.8 Admin (Users & Audit Log)
Available to `ADMIN` users only:
- **Users:** View all local accounts, add new users (minimum 8-character password, assigned `VIEWER`, `ASSESSOR`, or `ADMIN`), and delete users (you cannot delete your own active account).
- **Audit Log:** View the most recent 500 security-relevant events (logins, failed logins, logouts, access denials, user creation/deletion, remediation changes).

---

## 8. Understanding Scores, Grades & Statuses

### Finding Statuses
| Status | Meaning | In Score? | In Coverage? |
|--------|---------|-----------|--------------|
| `PASS` | Control criteria satisfied (`v = 1.0`) | Yes | Yes |
| `PARTIAL` | Partially satisfied (`v = 0.5`) | Yes | Yes |
| `FAIL` | Control criteria failed (`v = 0.0`) | Yes | Yes |
| `NOT_ASSESSED` | Could not be evaluated (carries a reason code) | No | Denominator only |
| `NOT_APPLICABLE` | Out of scope for this repository | No | No |

### Severity Weights & Scoring Formula
- **Weights:** `critical = 16`, `high = 8`, `medium = 4`, `low = 2`, `informational = 1`
- **Score:** `100 × Σ(v · w) / Σ(w)` over scored findings
- **Coverage:** `100 × Σw(scored) / Σw(scored + NOT_ASSESSED)`

### Grade Bands
| Score | Grade |
|-------|-------|
| 90 – 100 | **A** |
| 80 – 89.99 | **B** |
| 70 – 79.99 | **C** |
| 60 – 69.99 | **D** |
| < 60 | **E** |

> **Low-Coverage Cap:** If coverage is below **70%**, the maximum possible grade is capped at **C** (an `A` or `B` score is automatically capped to `C`).

---

## 9. Static HTML Reports & Integrity Verification

Each assessment writes an immutable directory under `<data>/reports/<assessment-id>-<repo>/` containing:
- `index.html` & `executive/index.html` — Executive Summary with inline SVG score gauge, status & severity donuts, pillar score columns, and stacked control bars
- `pillars/` — Per-pillar scores, findings, and recommendations
- `repositories/` — Repository metadata and findings
- `findings/` — Filterable findings index and individual finding detail pages (with remediation steps, references, related correlated findings, and linked evidence)
- `evidence/` — Full evidence index and per-record detail pages
- `coverage/` — Control catalog coverage breakdown
- `limitations/` — Quality metrics, unavailable providers, and `NOT_ASSESSED` controls grouped by reason code
- `assessment.json` — Machine-readable assessment output
- `manifest.json` — SHA-256 hash manifest of every file in the report directory

You can zip and share a report folder directly—it opens offline in any browser with no server or internet connection. To verify a report hasn't been tampered with:
- **GUI:** Click **Verify** on any assessment row.
- **CLI:** `waf-assessor verify --report <report-dir>`

---

## 10. Command-Line Interface (CLI) Reference

```bash
# Show engine and methodology version
waf-assessor version

# Run a single local repository assessment and generate a static report
waf-assessor assess --repository <path> --output <dir> [--name <repo-name>] [--rules <dir>] [--catalog <file>]

# Verify a report directory against its manifest.json
waf-assessor verify --report <dir>

# Validate all YAML rules against the control catalog
waf-assessor rules validate [--rules <dir>] [--catalog <file>]

# Inspect a report's assessment.json summary in the terminal
waf-assessor report inspect --report <dir>

# Start the web GUI + API server
waf-assessor serve [--addr <host:port>] [--data <dir>]
```

---

## 11. Data Directory Layout & Backup

Everything persisted at runtime lives under `--data` (default `./.waf-data`, or `C:\ProgramData\AILidex Sentinel WAF Assessor` on Windows):

```
<data>/
├── waf.db                      # SQLite database (history, users, sessions, remediation, audit log)
├── codeql-path.txt             # Saved CodeQL CLI path override (if configured in GUI)
├── secrets/
│   └── github-app-key.pem      # GitHub App private key (0600 permissions)
├── clones/                     # Shallow-cloned repositories for assessment
├── codeql/                     # Temporary CodeQL databases, SARIF outputs, and error logs
├── artifacts/                  # Raw evidence artifacts (e.g., SARIF copies)
├── chain/
│   └── chain.jsonl             # Append-only assessment chain log
└── reports/                    # Immutable static HTML report directories
```

**Backup:** Stop the service (or back up during idle time) and archive the `<data>` directory. Exclude `clones/` if you want smaller backups.

---

## 12. Troubleshooting

- **"no assessment profiles available; check that the rules/profiles directory is present next to the binary"**  
  Ensure the `rules/` folder sits in your current working directory or directly beside the `waf-assessor` executable.
- **Controls show `NOT_ASSESSED` with `CODEQL_UNAVAILABLE`**  
  No CodeQL CLI was detected. Install a licensed CodeQL CLI and configure its path in **Settings → CodeQL** (or set `CODEQL_CLI_PATH`).
- **CodeQL analysis fails with Out-of-Memory (OOM)**  
  CodeQL's default JVM heap is raised to `4096` MiB via `--ram`. Override with `CODEQL_ANALYZE_RAM` (e.g., `2048` or `6144`) depending on host RAM. Full failure logs are saved under `<data>/codeql/<run>/codeql-*.log`.
- **Compiled languages (`go`, `cpp`, `swift`) skipped by CodeQL**  
  CodeQL automatically analyzes interpreted languages (`javascript`/`typescript`, `python`, `ruby`) and buildless compiled languages (`java`, `csharp` via `--build-mode none`). Languages requiring build tracing (`go`, `cpp`, `swift`) are skipped unless a build command is supplied.
- **GitHub discovery returns 0 repositories**  
  Run **Settings → GitHub → Test connection**. Check the `installations` step to confirm the GitHub App is installed on the target organization and granted access to the desired repositories.
- **HTTP `409` when starting an assessment**  
  Another assessment is currently in flight. Wait for it to finish before starting a new run.
- **Forgot admin password**  
  Stop the server, remove or reset the `users` table in `<data>/waf.db`, and restart with `WAF_ADMIN_PASSWORD` set (or use first-run bootstrap).
