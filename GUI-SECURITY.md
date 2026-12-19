# GUI Security

The GUI is a thin client over the REST API. The backend is authoritative for all
business logic, state, and secrets. This document describes the security posture.

## Authentication & sessions

- Local username/password auth with bcrypt hashing.
- HttpOnly, SameSite=Strict session cookie; `Secure` is set automatically when
  the request is HTTPS.
- Sessions expire after 8 hours and are rate-limited on login.
- Roles: `ADMIN`, `ASSESSOR`, `VIEWER` with capability-based authorization on
  every endpoint (`CapRead`, `CapAssess`, `CapRemediate`, `CapConfigure`,
  `CapAdmin`).

## CSRF

Mutating endpoints require the `X-WAF-CSRF` header matching the session's CSRF
token (returned by `/api/auth/login` and `/api/auth/me`). SameSite=Strict plus
the custom-header check prevents cross-site request forgery.

## XSS

All server-supplied values are rendered through `esc()` (HTML-escaping) before
insertion into the DOM. No `innerHTML` is built from raw API strings without
escaping. Malicious repository names, finding titles, or evidence values are
rendered as inert text.

## Secrets

The GitHub App private key and tokens are:

- Stored server-side only (`<data>/secrets/github-app-key.pem`, mode 0600).
- Never returned by any API response, never rendered in the GUI, never written
  to `localStorage`/`sessionStorage`, never logged, never included in reports,
  never stored in SQLite as plaintext, never committed to Git.
- Connection test returns only safe diagnostics — never the JWT, installation
  token, private key, or Authorization header.

Evidence content is redacted server-side before display.

## Input handling

- JSON bodies are capped at 4 MiB.
- Report file serving is confined to the reports directory (path traversal is
  rejected by the static file server).
- Repository selection, local paths, and CodeQL paths are validated server-side;
  the GUI does not construct filesystem paths or shell commands.

## Authorization enforcement

The GUI hides controls the role cannot use, but the backend independently
enforces capabilities — a VIEWER cannot call `/api/assess` or
`/api/github/connect` even by crafting a request.

## Transport

Serve behind TLS in production (reverse proxy or `--tls` if configured). The
session cookie is marked `Secure` on HTTPS requests.
