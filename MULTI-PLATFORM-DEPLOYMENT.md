# Multi-Platform Deployment

WAF Assessor ships as a single backend binary with the GUI embedded — no separate
frontend server, no runtime dependencies. The same binary serves the API and the
browser GUI.

## Build artifacts

| Platform | Artifact | Status |
|---|---|---|
| Linux amd64 | `waf-assessor` | ✅ built & tested |
| Linux arm64 | `waf-assessor` | ✅ built |
| Windows amd64 | `waf-assessor.exe` | ✅ built · GUI workflow NOT_TESTED (no Windows host) |
| macOS amd64 | `waf-assessor` | ✅ compiles · developer/admin platform, not formally validated |
| Docker | `waf-assessor` image | ✅ built & tested |

Build commands:

```bash
GOOS=linux   GOARCH=amd64 go build -o waf-assessor-linux-amd64   ./cmd/waf-assessor
GOOS=linux   GOARCH=arm64 go build -o waf-assessor-linux-arm64   ./cmd/waf-assessor
GOOS=windows GOARCH=amd64 go build -o waf-assessor-windows-amd64.exe ./cmd/waf-assessor
GOOS=darwin  GOARCH=amd64 go build -o waf-assessor-darwin-amd64  ./cmd/waf-assessor
```

## Linux

```bash
./waf-assessor serve --addr 127.0.0.1:8080 --data /var/lib/waf-assessor
# open http://127.0.0.1:8080/
```

Verified: binary → serve → browser → login → GitHub config → discover → assess →
report → verify.

## Docker

```bash
docker build -t waf-assessor .
docker run -d -p 8080:8080 -v waf-data:/data \
  -e WAF_ADMIN_PASSWORD=changeme waf-assessor
# open http://localhost:8080/
```

The `/data` volume holds the SQLite store, reports, and the GitHub App private
key. Verified: data (including the admin account and connection) survives
container restart and recreation on the same volume. The private key is written
to the volume at configure-time — it is **not** baked into the image.

## Windows

`waf-assessor.exe serve --addr 127.0.0.1:8080 --data C:\waf-data` then open
`http://127.0.0.1:8080/`. The binary compiles for windows/amd64; the full GUI
workflow is **NOT_TESTED** on a Windows host in this phase.

## macOS

Compiles for darwin/amd64. Treated as a developer/admin platform — not a formal
release target and not production-validated.
