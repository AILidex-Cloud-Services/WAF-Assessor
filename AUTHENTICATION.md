# Authentication & Authorization

WAF Assessor ships a lightweight local authentication layer suitable for a
single-operator or small-team deployment, behind an abstraction that is ready
for OIDC/enterprise SSO. It is intentionally **not** a large RBAC system.

## 1. Roles

| Role | Purpose |
|------|---------|
| `ADMIN` | configuration, GitHub connection, assessment execution, remediation management |
| `ASSESSOR` | assessment execution, reports, findings, remediation |
| `VIEWER` | read-only reports, findings, history |

Authorization is **capability-based**: each API route declares the capability it
requires, and middleware maps the caller's role to the allowed capability set.
This keeps the role→permission mapping in one place and makes adding an OIDC
role-mapping trivial later.

## 2. Local authentication

- **Password storage** — bcrypt (`golang.org/x/crypto/bcrypt`). Passwords are
  never stored plaintext, never logged, and never appear in reports or API
  responses.
- **Login** — `POST /api/login` with `{username, password}` returns a session.
- **Session** — an opaque token stored server-side and sent as an
  `HttpOnly` `waf_session` cookie. TTL is **8 hours**; expiry is enforced on
  each request.
- **Logout** — `POST /api/logout` revokes the session server-side and clears the
  cookie.
- **Bootstrap** — on first `serve`, an `admin` account is created. Its password
  is printed once to the console, or supplied via `WAF_ADMIN_PASSWORD`. It is
  not recoverable.

## 3. CSRF protection

State-changing (non-GET) API requests require the `X-WAF-CSRF` header to match
the session's CSRF token. Because the session cookie is `HttpOnly` and the CSRF
token is a separate value the SPA reads from a non-cookie channel, a cross-site
form post cannot forge a valid request.

## 4. Session handling

- Tokens are cryptographically random; the store keeps `user_id`, `role`,
  `created_at`, `expires_at`, and `csrf` per session.
- Expired sessions are rejected and lazily purged.
- Sessions are bound to the server-side store, so logout and role changes take
  effect immediately.

## 5. OIDC readiness

The authentication boundary is an interface, not a concrete mechanism:

```
Authenticator
  ├── LocalAuth      (bcrypt + session store)   ← Phase 4
  └── OIDCAuth       (future: Authorization-Code + PKCE)
```

A future OIDC provider would:

1. Redirect the user to the IdP's authorization endpoint (Authorization-Code
   flow with PKCE).
2. Validate the returned ID token (signature, `iss`, `aud`, `exp`, nonce).
3. Map IdP claims (e.g., `groups`, `roles`) to the local `ADMIN`/`ASSESSOR`/
   `VIEWER` roles via a configurable claim→role mapping.
4. Issue the same server-side session + CSRF token used today, so the rest of
   the API/GUI is unchanged.

Because authorization is capability-based and sessions are already server-side,
OIDC only replaces the *credential-verification* step — not the session,
authorization, or CSRF machinery.

## 6. Enterprise SSO (future)

SAML/OIDC enterprise SSO follows the same seam: an external identity provider
asserts identity and group membership; WAF Assessor maps groups to roles and
issues a local session. No customer source code or credentials ever leave the
deployment.

## 7. What is NOT logged

The audit log records *that* an action occurred, never secrets:

- passwords, bcrypt hashes
- session tokens, CSRF tokens
- GitHub App private keys, installation tokens
- repository source code

See `docs/SECURITY-HARDENING.md` for the audit schema and retention.
