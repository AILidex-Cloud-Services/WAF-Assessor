# GitHub GUI Configuration

Configure the GitHub App connection entirely from `Settings → GitHub`. No CLI or
config file editing is required.

## Prerequisites

A GitHub App with:

- **Repository permissions**: Contents (read), Metadata (read), and any
  additional read permissions your controls need (Actions, Administration,
  Code scanning alerts, etc.).
- The App **installed** on the target organization — note the **App ID** and
  **Installation ID** (visible in the App's install URL / org settings).
- The App's **private key** downloaded as a `.pem` file.

## Configure

1. Open `Settings → GitHub`.
2. Select the **GitHub provider** (GitHub.com or GitHub Enterprise Server).
3. For GHES, enter the **GitHub API URL** (e.g. `https://ghes.host/api/v3`).
   Leave blank for github.com.
4. Enter the **Organization**, **App ID**, and **Installation ID**.
5. Click the **App private key (.pem)** file picker and select the `.pem` file.
6. Click **Connect GitHub**.

The backend validates the PEM, mints a JWT, exchanges it for an installation
token, and verifies access before marking the connection `connected`.

## Private key handling

The private key is a critical secret. It is:

- Written to `<data>/secrets/github-app-key.pem` with mode `0600`.
- **Never** returned to the browser, displayed after upload, stored in
  `localStorage`/`sessionStorage`, returned by any API response, logged,
  included in reports, stored in SQLite as plaintext, or committed to Git.

After connecting, the panel shows `Private key: Configured ✓`. To rotate the key,
click **Replace configuration** and upload a new `.pem`.

## Test connection

Click **Test connection** to run a diagnostic sequence:

- `api_reachable` — the GitHub API is reachable.
- `app_authentication` — JWT mint + installation-token exchange succeeded.
- `installation` — the installation ID is valid.
- `organization` — the org is accessible (when configured).
- `repository_access` — repositories can be listed; reports the count.

Only safe diagnostics are returned — never the JWT, installation token, private
key, or Authorization header.

## Disconnect

Click **Disconnect** to remove the stored connection record and private key.
