# AILidex Sentinel WAF Assessor

**AILidex Sentinel WAF Assessor** is a lightweight, customer-hosted assessment appliance that evaluates GitHub repositories and GitHub platform configuration against the **GitHub Well-Architected Framework**. It produces deterministic, evidence-backed findings and a fully static, offline-consumable HTML report — all without your source code, configuration, or evidence ever leaving your environment.

> WAF = **(GitHub) Well-Architected Framework**. This product is the automation and reporting layer *on top of* that methodology — it does not define a competing one.

---

## Why it exists

Organizations adopting GitHub at scale lack an automated, repeatable way to answer:

- Are our repositories and platform configuration aligned with GitHub Well-Architected guidance?
- Where is our application-security posture weak, per well-architected recommendations?
- Is our posture improving over time?

Existing approaches are manual (workshops, spreadsheets), SaaS-based (data leaves your environment), or tied to a single signal source. Security-sensitive customers — air-gapped networks, strict data-residency rules, GHES deployments — can't use SaaS assessment tools at all. WAF Assessor runs **inside your environment** and proves its results with cryptographically verifiable reports.

## Key features

- **Deterministic, evidence-backed findings** — every finding links to concrete, traceable evidence. No finding without evidence.
- **Five Well-Architected pillars** — Productivity, Collaboration, Application Security, Governance, Architecture.
- **Browser GUI** — a self-contained single-page app for connecting GitHub, discovering repositories, running assessments, and browsing findings/reports. No CLI required for normal operation.
- **CLI** — full assessment, verification, and rules-validation workflows for automation and CI.
- **Optional CodeQL integration** — deep application-security analysis when a licensed CodeQL CLI is present; controls degrade gracefully to `NOT_ASSESSED` when it isn't.
- **Immutable, tamper-evident reports** — each assessment is an immutable snapshot forming a hash chain; reports are static HTML you can open and share independently.
- **Offline-capable** — no CDN, external fonts, or external APIs at runtime.
- **Tiny footprint** — a single binary + SQLite + filesystem. No Kubernetes, external databases, or message brokers.
- **Role-based access** — `ADMIN`, `ASSESSOR`, `VIEWER` roles with capability-based authorization, bcrypt credentials, session cookies, and CSRF protection.

## Architecture at a glance

```
┌─────────────┐   ┌──────────────────────────────────────────────┐
│  Browser    │──▶│  WAF Assessor (single binary)                │
│  GUI (SPA)  │   │                                              │
└─────────────┘   │  ┌────────┐  ┌───────────┐  ┌─────────────┐  │
                  │  │  API   │─▶│Orchestrator│─▶│   Engine    │  │
                  │  │ /auth  │  │           │  │ rules+expr  │  │
                  │  └────────┘  └───────────┘  └─────────────┘  │
                  │       │            │               │         │
                  │       ▼            ▼               ▼         │
                  │   SQLite      Evidence         Report        │
                  │   store       providers        renderer      │
                  │               (git/fs/deps/    (static HTML) │
                  │               iac/codeql/                    │
                  │               github-api/                    │
                  │               workflow)                      │
                  └──────────────────────────────────────────────┘
```

- **Backend-authoritative** — all business logic and state live in the Go backend; the GUI is a thin client.
- **Pluggable evidence providers** — `git`, filesystem, dependencies, IaC, CodeQL, GitHub API, and workflow providers feed the deterministic rule engine.
- **Rules as data** — controls and rules are YAML under `rules/` (pillars, catalog, mappings, profiles), evaluated by a deterministic expression engine.

## Quick start

### Prerequisites

- **Go 1.26+** to build from source, **or** a prebuilt binary / Docker.
- **git** on PATH (for repository fetch/clone).
- **CodeQL CLI** *(optional)* — only needed for deep application-security analysis.

### Build & run (GUI)

```bash
go build -o waf-assessor ./cmd/waf-assessor

# Serve the GUI + API. On first run an admin account is created and its
# password printed once to stderr (or set WAF_ADMIN_PASSWORD to choose it).
./waf-assessor serve --addr 127.0.0.1:8080 --data ./.waf-data
```

Open `http://127.0.0.1:8080/` and sign in.

### CLI

```bash
waf-assessor version
waf-assessor assess --repository <path> --output <dir> [--rules <dir>] [--catalog <file>]
waf-assessor verify --report <dir>
waf-assessor rules validate [--rules <dir>] [--catalog <file>]
waf-assessor report inspect --report <dir>
waf-assessor serve [--addr <host:port>] [--data <dir>]
```

## Configuration

### GitHub App (optional, for repository discovery & API evidence)

Connect a GitHub App in **Settings → GitHub**. The App's private key (`.pem`) is uploaded through the GUI, stored at `<data>/secrets/github-app-key.pem` with restrictive permissions, and is never returned or logged. A **Test connection** action verifies credentials before you rely on them.

### CodeQL CLI (optional)

Point WAF Assessor at your CodeQL CLI in **Settings → CodeQL**. You can supply either the executable (`codeql` / `codeql.exe`) **or the folder containing it** — the path is resolved and validated with a live `codeql version` check. The configured path is persisted to `<data>/codeql-path.txt`. You can also set `CODEQL_CLI_PATH`.

### Assessment profiles

Profiles select which pillars/rules run. Bundled profiles live in `rules/profiles/`:

- `full-waf` — all pillars (default)
- `security`, `architecture`, `governance`, `collaboration`, `productivity` — single-pillar scopes

### Roles & capabilities

| Role      | Capabilities |
|-----------|--------------|
| `VIEWER`  | read findings, reports, status |
| `ASSESSOR`| `VIEWER` + run assessments, manage remediation |
| `ADMIN`   | `ASSESSOR` + configure GitHub/CodeQL, manage users, audit log |

## Reports & integrity

Each assessment renders a **fully static HTML report** under `<data>/reports/` that opens in any browser with no server. Assessments are appended to a **tamper-evident hash chain** (`<data>/chain/`) and can be independently verified with `waf-assessor verify --report <dir>` or the per-row **Verify** action in the GUI.

## Packaging & deployment

- **Linux / macOS** — `go build` produces a single static binary.
- **Windows** — `dist/installer.nsi` (NSIS) builds `waf-assessor-setup.exe`, which installs the binary **plus the `rules/` tree** and a Start-menu launcher.
- **Docker** — the root `Dockerfile` builds a minimal image that bundles `rules/` and persists data to a `/data` volume:

  ```bash
  docker build -t waf-assessor .
  docker run -p 8080:8080 -v waf-data:/data waf-assessor
  ```

> **Note:** the `rules/` directory is read from disk at runtime (not embedded in the binary). Packaged installs ship it beside the executable; `repoRoot()` locates it by searching up from the working directory and then from the executable's directory.

## Project layout

```
cmd/waf-assessor/     entrypoint
internal/
  api/                HTTP API + authz middleware
  auth/               sessions, bcrypt, roles/capabilities
  cli/                CLI commands (assess, serve, verify, ...)
  codeql/             CodeQL orchestration + CLI path resolution
  compare/            assessment comparison
  engine/             deterministic rule engine
  expr/               expression evaluator
  github/             GitHub App client + repo fetch
  gui/                embedded SPA (static/)
  integrity/          hash chain + report manifest/verify
  model/              core data model
  orchestrator/       multi-repo run coordination
  profiles/           assessment profiles
  providers/          evidence providers (git, fs, deps, iac, codeql, github-api, workflow)
  report/             static HTML report renderer
  rules/              rule + catalog loading/validation
  store/              SQLite persistence
rules/                pillars, catalog, mappings, profiles (YAML)
tests/                fixtures + validation tests
docs/                 architecture & product documentation (see below)
dist/                 packaging (installer.nsi, build outputs)
```

## Documentation

**[`docs/WAF-ASSESSOR-COMPLETE-GUIDE.md`](docs/WAF-ASSESSOR-COMPLETE-GUIDE.md) — WAF Assessor Complete Guide.** The single authoritative, customer-distributable document covering architecture, GitHub App integration, CodeQL, the GUI end-user manual, reports, integrity verification, security architecture, deployment (Linux/Docker/Windows), operations, troubleshooting, limitations, and FAQ. Start here.

The `docs/` directory also contains the full engineering design corpus — product requirements, architecture, security model, data/evidence/scoring models, CodeQL & GitHub integration, offline mode, audit integrity, testing strategy, and phase validation reports. Start with [`docs/00-PROJECT-VISION.md`](docs/00-PROJECT-VISION.md) for historical design detail.

Operational guides:

- [`docs/GUI-USER-GUIDE.md`](docs/GUI-USER-GUIDE.md)
- [`docs/GITHUB-GUI-CONFIGURATION.md`](docs/GITHUB-GUI-CONFIGURATION.md)
- [`docs/CODEQL-GUI-CONFIGURATION.md`](docs/CODEQL-GUI-CONFIGURATION.md)
- [`docs/MULTI-PLATFORM-DEPLOYMENT.md`](docs/MULTI-PLATFORM-DEPLOYMENT.md)
- [`docs/GUI-SECURITY.md`](docs/GUI-SECURITY.md)

## Development

```bash
go build ./...        # build all packages
go vet ./...          # lint
go test ./...         # run the test suite (fixtures under tests/)
```

## License

**Proprietary** — © 2026 AILidex Cloud Services. All rights reserved. AILidex Sentinel WAF Assessor and the AILidex logo are trademarks/proprietary assets of AILidex Cloud Services. See [`internal/gui/static/LICENSE.txt`](internal/gui/static/LICENSE.txt) and [`internal/gui/static/NOTICE.txt`](internal/gui/static/NOTICE.txt) for license terms and third-party attributions.
