# Getting Started

## Quick Start

On a Linux VPS, use the installer. It prepares the server, detects shared-host
proxy state, installs Arivu, creates the first admin, and leaves routine
settings in Admin > Settings. The bootstrap path verifies release checksums over
HTTPS before any downloaded binary is installed.

```bash
curl -fsSL https://install.arivu.app | sudo bash
```

For automation, pass the required values directly:

```bash
sudo arivu-installer install \
  --non-interactive \
  --domain arivu.example.com \
  --admin-email admin@example.com \
  --admin-password-file /root/arivu-admin-password \
  --proxy-mode auto
```

Use `arivu-installer plan --domain arivu.example.com --admin-email admin@example.com`
to review host changes before applying them.

To pin a release, run
`curl -fsSL https://install.arivu.app | sudo ARIVU_VERSION=v1.2.3 bash` or
pass `--version` to `arivu-installer install`/`upgrade`. `reconfigure` keeps
the installed binary unless a version or artifact override is explicit.

On an existing installation, the same one-line bootstrap refreshes the
installer and upgrades Arivu without rerunning the setup wizard. Future
upgrades can use `sudo arivu-installer upgrade`; that command verifies and
updates `arivu`, `arivu-installer`, and the enabled capture runtime from one
release, rewrites the managed `arivu.service` and `arivu-capture.service`
units (local changes belong in `*.service.d` drop-ins, which are kept), then
rolls them back together if activation does not become healthy.
Check installed versions with `arivu --version` and `arivu-installer --version`.

For local development, use the Go version declared in `go.mod`:

```bash
go run ./cmd/arivu serve -addr 127.0.0.1:8080 -db arivu.sqlite3
```

Open `http://127.0.0.1:8080/auth`.

## Build

```bash
go test ./...
go build -trimpath -ldflags="-s -w" -o arivu ./cmd/arivu
go build -trimpath -ldflags="-s -w" -o arivu-installer ./cmd/arivu-installer
./arivu serve -addr 127.0.0.1:8080 -db arivu.sqlite3
```




## Docker Compose / PaaS

The main self-hosting path is `arivu-installer`, which handles Linux VPS setup
and shared reverse proxies. For container hosts and self-hosted PaaS platforms
such as Dokploy, the root `compose.yaml` runs the app and the isolated capture
helper as two services, with the capture container kept off the network:

```bash
cp .env.example .env   # set APP_URL, ADMIN_EMAILS, SECRET_KEY
docker compose up -d --build
```

See the Compose / PaaS section of `openwiki/operations/deployment.md` for the
isolation model, settings, backups, moving an installer instance into the
stack, and what has been tested.

