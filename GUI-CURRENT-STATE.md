# GUI — Current State Audit

Audit of the actual shipped GUI (`internal/gui/static/` — vanilla-JS SPA embedded
via `embed.FS`, served by `gui.Handler()` at `/`). Verified against
`internal/gui/static/app.js` and `internal/api/api.go`, not documentation.

## Architecture

```
Browser (SPA, hash-routed) → REST API (/api/*) → Orchestrator → Providers/Rules/Reports
```

The GUI holds no assessment logic — all computation is server-side. Auth is a
cookie session + per-session CSRF token (`X-WAF-CSRF`) for mutations. All
repo-controlled strings pass through `esc()` before rendering.

## Feature matrix

| Feature | Current implementation | Backend API | GUI status | Missing / required work |
|---|---|---|---|---|
| Login | `viewLogin` — local account sign-in | `POST /api/auth/login` | DONE | — |
| First-run bootstrap | "Create the admin account" link on login | `POST /api/auth/bootstrap` | DONE | could add guided wizard |
| Logout | user-badge logout link | `POST /api/auth/logout` | DONE | — |
| Dashboard | `viewDashboard` — cards + recent + remediation | `GET /api/dashboard` | DONE | — |
| Repositories | `viewRepositories` — checkbox table + profile + run | `GET /api/github/repos`, `POST /api/assess` | PARTIAL | no search/filter/select-all/clear/refresh |
| Local-path assess | `localAssessForm` — path + profile + run | `POST /api/assess` | DONE | — |
| Assessments | `viewAssessments` — table + compare A/B | `GET /api/assessments`, `GET /api/compare` | DONE | — |
| Compare | `renderCompare` — new/resolved/changed/unchanged + pillar deltas | `GET /api/compare` | DONE | — |
| Profiles | `viewProfiles` — table | `GET /api/profiles` | DONE | — |
| Findings | `viewFindings` — latest assessment + remediation dropdowns | `GET /api/assessments/{id}/findings`, `POST /api/remediation` | PARTIAL | only latest assessment; no per-assessment picker |
| Coverage | `viewCoverage` — cards + per-pillar tables | `GET /api/coverage` | DONE | — |
| Evidence explorer | `viewEvidence` — list + detail + referenced-by | `GET /api/evidence` | DONE | — |
| Admin | `viewAdmin` — users + audit log | `GET/POST/DELETE /api/admin/users`, `GET /api/admin/audit` | DONE | — |
| Settings→GitHub | `viewSettings` — connect form (instance/org/app_id/installation_id/PEM **textarea**) + disconnect | `POST /api/github/connect`, `POST /api/github/disconnect`, `GET /api/github/status` | PARTIAL | PEM via textarea not .pem upload; no "Configured ✓" mask; no test-connection |
| Settings→CodeQL | status line only | `GET /api/status` (codeql field) | PARTIAL | no path config / detect / test |
| Settings→Versions | engine + rules version | `GET /api/status` | DONE | — |
| Reports | report "Open" link in assessments table | `GET /reports/...` (static) | PARTIAL | no dedicated reports view / verify action |
| Connection test | — | — | MISSING | need `/api/github/test` + button |
| Assessment wizard | — | — | MISSING | single-page select+run today |
| Assessment progress | "Running assessment…" then redirect | `POST /api/assess` (synchronous) | MISSING | no per-repo stage progress |
| CodeQL config | — | — | MISSING | need `/api/codeql/*` + screen |

## Gap summary (Phase 9 work)

1. **Private key** — replace PEM textarea with `.pem` file upload; show
   `Configured ✓` + `[Replace]` instead of the key (backend already stores 0600,
   never returns it).
2. **Connection test** — add `POST /api/github/test` running the diagnostic
   sequence (API→App auth→installation→org→repo access) returning safe
   diagnostics; add `[Test Connection]` button.
3. **Repository discovery** — add search, filter, select-all, clear, refresh.
4. **Assessment wizard** — multi-step repos→profile→options→review→run→results.
5. **Assessment progress** — per-repo stage status (needs async assess + status
   endpoint, or staged client feedback).
6. **CodeQL config** — `/api/codeql/*` (status/configure/detect/test) + screen.
7. **Reports view** — dedicated list with view/offline/verify/compare actions.
8. **Findings picker** — select assessment, not just latest.
9. **Settings organization** — sections (General/GitHub/CodeQL/About).
10. **Docs** — GUI-USER-GUIDE, GITHUB-GUI-CONFIGURATION, CODEQL-GUI-CONFIGURATION,
    MULTI-PLATFORM-DEPLOYMENT, GUI-SECURITY.

## Already correct (no work needed)

- Backend-authoritative: GUI calls REST API, no business logic in frontend.
- Secrets: PEM stored 0600 server-side, never returned by API, redacted in errors.
- XSS: `esc()` applied to all repo-controlled strings.
- CSRF: per-session token on mutations; SameSite=Strict cookie.
- Offline reports: static HTML served under `/reports/`, authoritative.
