# Getting Started

## Quick Start

Requires Go 1.24 or newer.

```bash
go run ./cmd/arivu serve -addr 127.0.0.1:8080 -db arivu.sqlite3
```

Open `http://127.0.0.1:8080/auth`.

For production, run behind TLS and set at least:

```bash
SECRET_KEY=replace-with-at-least-32-random-bytes
APP_URL=https://arivu.example.com
COOKIE_SECURE=true
ADMIN_EMAILS=admin@example.com
SIGNUPS_ENABLED=false
```

## Build

```bash
go test ./...
go build -trimpath -ldflags="-s -w" -o arivu ./cmd/arivu
./arivu serve -addr 127.0.0.1:8080 -db arivu.sqlite3
```


## Environment

- `ARIVU_ADDR`: listen address, default `:8080`.
- `ARIVU_DB`: SQLite path, default `arivu.sqlite3`.
- `SECRET_KEY`: required outside development.
- `APP_URL`: public app URL used for emails and provider callbacks.
- `ADMIN_EMAILS`: comma-separated admin emails.
- `SIGNUPS_ENABLED`: defaults to `true`.
- `COOKIE_SECURE`: set `true` behind HTTPS.
- `ARIVU_FETCH_USER_AGENT`: outbound bookmark fetch user agent, default `Arivu/2.0`; forks may set a project-specific value.
- `GEMINI_API_KEY`, `RESEND_API_KEY`, `RESEND_FROM_EMAIL`, `X_*`: optional provider integrations.
- `X_API_BASE_URL` and `X_AUTHORIZE_URL`: optional X endpoint overrides for tests or controlled environments; production should use defaults.


## Production Notes

- Run behind TLS and set `COOKIE_SECURE=true`.
- Back up the SQLite database and WAL files together.
- Keep `ARIVU_ADDR` bound to loopback unless your firewall and proxy topology require otherwise.
- FTS5 is preferred but optional; the app supports the built-in `LIKE` search fallback.
- Keep the legacy deployment available until migration validation passes.


## Docker

```bash
docker build -t arivu:local .
docker run --rm \
  -p 127.0.0.1:8080:8080 \
  -v arivu-data:/data \
  -e ARIVU_DB=/data/arivu.sqlite3 \
  -e SECRET_KEY=replace-with-at-least-32-random-bytes \
  -e APP_URL=https://arivu.example.com \
  -e COOKIE_SECURE=true \
  arivu:local
```

A Compose sample is available at `deploy/compose.yaml`.

