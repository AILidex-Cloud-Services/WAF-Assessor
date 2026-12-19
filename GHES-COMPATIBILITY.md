# GHES Compatibility

**Status: GHES is NOT yet claimed as supported.** This document records what is
tested, expected, unknown, and unsupported so that compatibility claims are
honest. `UNKNOWN` is never reported as `SUPPORTED`.

## 1. Endpoint abstraction

The GitHub client (`internal/github`) is built around a configurable
`InstanceURL` (API base). It defaults to `https://api.github.com` and accepts a
GHES base such as `https://ghes.example.com/api/v3`. All REST paths are relative
to that base, so the same code path serves github.com and GHES.

| Surface | github.com | GHES |
|---------|-----------|------|
| REST base | `https://api.github.com` | `https://<host>/api/v3` |
| App JWT → installation token | `POST /app/installations/{id}/access_tokens` | same path |
| Repo discovery | `GET /installation/repositories`, `GET /orgs/{o}/repos` | same paths |
| Commit resolution | `GET /repos/{o}/{r}/commits/{ref}` | same path |
| Branch listing | `GET /repos/{o}/{r}/branches` | same path |
| API version header | `X-GitHub-Api-Version: 2022-11-28` | sent; GHES may ignore |

## 2. Authentication assumptions

- **GitHub App** model is assumed on both platforms: App JWT → installation
  access token → API calls. GHES supports GitHub Apps, but the App must be
  registered *on the GHES instance* (a github.com App cannot authenticate to
  GHES).
- The App private key and installation ID are deployment-specific.
- `GITHUB_TOKEN`/`GITHUB_API_URL` env vars drive the `github-api` provider's
  live mode; in this build live collection is stubbed and the provider reports
  unavailable rather than fabricating config (→ `NOT_ASSESSED` /
  `PROVIDER_UNAVAILABLE`).

## 3. Compatibility matrix

| Capability | Status | Notes |
|------------|--------|-------|
| App JWT minting | TESTED | RS256 JWT verified by mock harness |
| Installation token exchange | TESTED (mock) | path identical on GHES |
| Org/repo discovery (paginated) | TESTED (mock) | pagination contract assumed identical |
| Commit/branch resolution | TESTED (mock) | same REST shape |
| Private repo clone via token | EXPECTED | token used as git transport credential |
| GHES-specific API version drift | UNKNOWN | GHES versions lag github.com; some fields may be absent |
| Secret scanning / push protection on GHES | UNKNOWN | feature availability depends on GHES version + license |
| Repository rulesets on GHES | UNKNOWN | rulesets require a recent GHES; absent on older versions |
| CodeQL default setup on GHES | UNKNOWN | GHES uses its own CodeQL packaging |
| GHES self-signed TLS | UNKNOWN | custom CA handling not yet exercised |

## 4. Known API assumptions

- Responses decode into the documented REST shapes; missing fields degrade to
  zero-values. A control whose evidence field is absent on an older GHES
  version yields `NOT_ASSESSED`/`MISSING_EVIDENCE`, not a wrong verdict.
- Rate limits and pagination headers are assumed to match github.com
  semantics; this is `EXPECTED`, not yet verified against a live GHES.

## 5. Version compatibility strategy

1. Pin the `X-GitHub-Api-Version` header and tolerate absent fields.
2. Treat "feature not present on this GHES version" as `NOT_ASSESSED` with
   `UNSUPPORTED_PLATFORM` or `INSUFFICIENT_GITHUB_PERMISSION`, never as FAIL.
3. Validate against a real GHES instance before claiming support; record the
   tested GHES version in the completion report.

## 6. What would change the status

- A live GHES test org + App installation exercising discovery, commit
  resolution, and a private-repo assessment.
- Confirmation of which `api.repo.*` evidence fields exist on the target GHES
  version, so dependent controls can be marked TESTED vs UNSUPPORTED.
