# Developer Architecture

## Runtime

Arivu is a lean single-binary Go application. The web tier uses the standard
library `net/http`; SQLite stores application state; background work uses a
durable SQLite job queue.

Static frontend assets are embedded in the binary with `go:embed`.

## Codebase Layout

```text
cmd/arivu/                  CLI and server entrypoint
internal/app/               HTTP handlers, router, workers, embedded frontend
internal/auth/              Identity, tokens, and audience enforcement
internal/bookmarks/         Analytics, imports, knowledge graph, summaries
internal/config/            Typed environment configuration
internal/database/          SQLite client, schema, migration pragmas
internal/ids/               Cryptographically secure random IDs
internal/jobs/              Durable SQLite background queue
internal/migrate/           Legacy Fernet decryption and data ingestion
internal/providers/         Direct API wrappers for Gemini, Resend, and X
internal/runtimeconfig/     Runtime provider settings from SQLite/env
internal/safefetch/         SSRF-shielded outbound HTTP client
internal/sanitize/          Restrictive HTML sanitizer
internal/secrets/           Secret encryption helpers
extension/                  Companion browser extension
deploy/                     Docker Compose, systemd, and env templates
```

## Frontend

The embedded frontend is dependency-free browser JavaScript and CSS under
`internal/app/web`.

- `index.html`: root document.
- `app.js`: router, API client, auth flow, primary screens, and UI state.
- `styles.css`: design tokens, brutalist layout, responsive rules, and reduced
  motion handling.
- `manifest.webmanifest`: installable PWA metadata and share target.

The frontend avoids third-party scripts, external fonts, and npm packages.

## Storage

SQLite runs with WAL, foreign keys, and a busy timeout. FTS5 is preferred for
search, but Arivu supports a LIKE fallback when FTS5 is unavailable.

## Background Jobs

Jobs are persisted in SQLite, leased by workers, and recoverable after restart.
Bookmark processing, import work, X sync, and reminder email notifications use
the same durable job model.

## Verification

```bash
GOCACHE=/private/tmp/arivu-build-cache go test ./...
node --check internal/app/web/app.js
node --check extension/popup.js
node --check extension/background.js
node extension/content.test.mjs
node extension/url-utils.test.mjs
go mod verify
git diff --check
```

For route or layout changes, run browser smoke checks on desktop and mobile for
`/dashboard`, `/inbox`, `/focus`, `/review`, `/assistant`, `/notes`,
`/notes/:id`, `/bookmark/:id`, and `/settings`.
