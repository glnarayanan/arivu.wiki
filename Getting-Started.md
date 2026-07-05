# Getting Started

## Requirements

Arivu requires Go 1.24 or newer.

## Run Locally

```bash
go run ./cmd/arivu serve -addr 127.0.0.1:8080 -db arivu.sqlite3
```

Open `http://127.0.0.1:8080/auth`, create an account, then start from
`/dashboard`.

## Build

```bash
go test ./...
go build -trimpath -ldflags="-s -w" -o arivu ./cmd/arivu
./arivu serve -addr 127.0.0.1:8080 -db arivu.sqlite3
```

## Production Environment

Run behind TLS and set at least:

```bash
SECRET_KEY=replace-with-at-least-32-random-bytes
APP_URL=https://arivu.example.com
COOKIE_SECURE=true
ADMIN_EMAILS=admin@example.com
SIGNUPS_ENABLED=false
```

Useful environment variables:

- `ARIVU_ADDR`: listen address, default `:8080`.
- `ARIVU_DB`: SQLite path, default `arivu.sqlite3`.
- `SECRET_KEY`: required outside development.
- `APP_URL`: public app URL used for emails and provider callbacks.
- `ADMIN_EMAILS`: comma-separated admin emails.
- `SIGNUPS_ENABLED`: defaults to `true`.
- `COOKIE_SECURE`: set `true` behind HTTPS.
- `ARIVU_FETCH_USER_AGENT`: outbound bookmark fetch user agent, default `Arivu/2.0`.
- `GEMINI_API_KEY`, `RESEND_API_KEY`, `RESEND_FROM_EMAIL`, `X_*`: optional provider integrations.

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

## CLI

```bash
./arivu login --email you@example.com --password 'replace-me'
./arivu save "https://go.dev"
./arivu list
./arivu search "SSRF mitigation"
```
