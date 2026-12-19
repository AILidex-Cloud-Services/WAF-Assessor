# GitHub App Permissions — WAF Assessor

> Status: Phase 3 — final permission matrix
> Resolves Phase 0 open questions on App permissions, GHES, org/repo access.

## 1. Principle

Request the **minimum read-only permissions** needed to discover repositories,
read metadata, and clone for assessment. No write permissions are requested.
Assessment never mutates the customer's GitHub state.

## 2. Permission matrix

| Permission | Access | Why required |
|---|---|---|
| **Contents** | Read | Clone/fetch repository source for assessment; read files for evidence. |
| **Metadata** | Read | List repositories, default branch, language, visibility, archived (mandatory baseline). |
| **Administration → Branch protections** | Read | Evaluate branch-protection controls (WAF-GV-001/002). |
| **Actions** | Read | Read workflow runs/permissions for CI controls (WAF-PR-001/004, WAF-AS-012). |
| **Organization → Administration** | Read | Org-level settings: 2FA enforcement, allowed-actions policy (WAF-GV-006/012). |
| **Code scanning alerts** | Read | Optional: read existing CodeQL/code-scanning alerts (WAF-AS-001 corroboration). |
| **Secrets / Dependabot alerts** | Read | Optional: secret-scanning alert corroboration (WAF-AS-006). |

**Not requested**: Contents:write, Issues, Pull requests:write, Workflows:write,
Members:write, Webhooks, or any admin/write scope. The App is read-only.

## 3. Access model

- **Installation scope**: install the App on the organization (org-level) or on
  selected repositories (repo-level). Org-level install is recommended for
  discovery across all repos; repo-level install limits discovery to granted
  repos (the API returns only accessible repos either way).
- **Token type**: installation access token (short-lived, ~1 h), minted from a
  GitHub App JWT (RS256) signed with the App private key. No OAuth user tokens,
  no PATs, no long-lived credentials.

## 4. GitHub.com vs GHES

- **github.com**: supported. `instance_url` defaults to `https://api.github.com`.
- **GHES**: architecture-ready — set `instance_url` to `https://<ghes-host>/api/v3`.
  **Not claimed compatible until tested** against a real GHES instance; endpoint
  paths and permission names may differ by GHES version.

## 5. Credential handling

| Item | Storage | Exposure |
|---|---|---|
| App private key (PEM) | `<data>/secrets/github-app-key.pem`, mode 0600 | Never in DB, reports, logs, findings, or API responses. |
| Installation token | In-memory only, refreshed on expiry | Used for API + git transport; redacted from all errors. |
| App ID / Installation ID / Org | SQLite `github_connection` (metadata) | Non-secret; shown in Settings. |

`RedactToken` scrubs any token that might appear in an error body before it is
surfaced. The connect endpoint validates the key parses and the token exchange
succeeds before persisting connection metadata.

## 6. Connect / disconnect

- **Connect**: user supplies instance URL, App ID, Installation ID, private key
  PEM, and org. The key is written to a 0600 file; a live token exchange
  validates the connection before it is marked connected.
- **Disconnect**: removes connection metadata; the key file can be deleted
  separately. No remote state is changed.
- **Status**: reports connected/disconnected, org, instance, app ID — never the
  key or token.

## 7. Least-privilege checklist

- [x] Read-only permissions only
- [x] No write/admin scopes
- [x] Short-lived installation tokens
- [x] Private key in 0600 file, not in DB
- [x] Tokens redacted from logs/errors
- [x] No credentials in reports/findings/API responses
