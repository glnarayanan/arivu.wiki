# Developer Architecture

## High-Level Codebase Layout

```
|-- cmd/arivu/                  # CLI and server entrypoint
|-- cmd/arivu-installer/        # Self-hosting server installer CLI
|-- internal/
|   |-- app/                    # HTTP handlers, routers, and embedded frontend (web/)
|   |-- auth/                   # Identity, tokens, and audience enforcement
|   |-- bookmarks/              # Analytics, imports, knowledge graph, and summaries
|   |-- config/                 # Typed environment configurations
|   |-- database/               # SQLite client, schema, migration pragmas
|   |-- ids/                    # Cryptographically secure random ID generators
|   |-- installer/              # Host preflight, install plans, and backup helpers
|   |-- jobs/                   # Durable SQLite background queue and worker loops
|   |-- migrate/                # Legacy Fernet-decryption and data ingesters
|   |-- providers/              # Direct API wrappers for model providers, Resend, and X
|   |-- runtimeconfig/          # Runtime provider settings from SQLite/env
|   |-- safefetch/              # SSRF-shielded outbound HTTP client
|   |-- sanitize/               # Restrictive HTML sanitizer
|   `-- secrets/                # Secret encryption helpers
|-- extension/                  # Companion browser extension (vanilla JS)
`-- deploy/                     # systemd unit, env template, bootstrap script
```

## HTTP Runtime & Web Server

The web tier is managed directly via `/internal/app/app.go` using only the standard library (`net/http`).

### Core Server Settings

As shown in `/cmd/arivu/main.go`, the listener configures strict timeouts to prevent resource exhaust patterns or slowloris vectors:

- `ReadHeaderTimeout`: `5 * time.Second`
- `ReadTimeout`: `30 * time.Second`
- `WriteTimeout`: `60 * time.Second`
- `IdleTimeout`: `120 * time.Second`
- `MaxHeaderBytes`: `16 KB` (16 << 10)

### Route Middleware Chain

Requests pass through structured, secure middlewares configured on the main app router:

1. **Request Size Limiting**: Rejects requests wrapping bodies exceeding a strict limit to prevent heap exhaustion.
2. **Panic Recovery**: Recovers from unexpected handler panics, logging traces and responding with a structured `500 Internal Server Error`.
3. **Request Logger**: Standardized tracking of method, path, response status, duration, and client details.
4. **Security Headers**: Injects fundamental defensive headers (e.g., `X-Content-Type-Options: nosniff`, strict CSP, etc.).

The additive knowledge reads are registered beside existing endpoints:

- `GET /api/library/items`: cursor-based unified user library.
- `GET /api/knowledge-graph/v2`: bounded typed graph with optional focus/depth.
- `GET /api/insights`: deterministic evidence-backed patterns.
- `POST /api/feedback`: retains existing result feedback and additionally
  accepts server-validated insight/relationship targets.

All are wrapped in the existing web-audience authentication. Feedback remains a
normal CSRF-protected mutation.

---


## SQLite Database Model

Arivu persists everything to a single SQLite 3 database file. The client engine logic sits in `/internal/database/database.go`.

### Database Optimization & Reliability Pragmas

To achieve high concurrent throughput and protect data integrity, the driver initializes connections with specific SQLite pragmas:

- `PRAGMA journal_mode = WAL;` (Write-Ahead-Logging permits multiple readers and one writer concurrently).
- `PRAGMA synchronous = NORMAL;` (Reduces disk sync frequency to safe boundaries when matched with WAL).
- `PRAGMA foreign_keys = ON;` (Strict parent-child association validation on runtime writes).
- `PRAGMA busy_timeout = 5000;` (Avoids database lock failures by retrying locked files for up to 5 seconds).

### Schema Definition

On open, `Migrate()` converges additive SQLite schemas in three phases: create
tables and unique indexes from `schema.sql`, apply `ensure*` column and
backfill helpers for existing installs, then create non-unique indexes. That
order keeps upgrades safe when new indexes reference columns that only exist
after `ALTER TABLE` ensures.

The full tables structure is declared in `/internal/database/schema.sql`. It models:
- **Core Entities**: `users`, `sessions`, `bookmarks`, `collections`, `collection_bookmarks` (join table).
- **Processing Outputs**: `ai_summaries` (from the configured model provider), `bookmark_entities`, and `bookmark_concepts`.
- **Evidence & Repair**: `bookmark_evidence` preserves versioned source
  contexts; `quality_reprocess_runs` and `quality_reprocess_items` track
  explicitly scoped, backup-verified repair batches.
- **Integrations**: `import_jobs`, `x_connections`, `oauth_states`.
- **Durable Controls**: `settings` (encrypted provider secrets plus plain runtime settings), `rate_limits`, `audit_events`, and `jobs`.
- **Knowledge Feedback**: `knowledge_feedback` stores user-scoped insight and
  relationship feedback. Library rows, graph nodes/edges, and insights are
  read-time projections rather than duplicate durable content tables.

User-visible aggregate commands keep required writes in short SQLite
transactions. Bookmark capture commits the bookmark, requested collection,
manual tags and annotation, initial state and summary, capture attempt, and
durable processing job together. Note creation/deletion, X-source ingestion and
repair, and administrative processing retry use the same ownership rule. HTTP
and provider adapters validate and translate requests but do not reproduce those
persistence invariants. Network fetches, browser capture, model calls, and email
remain outside database transactions.

Unified search is a derived projection. A rebuild computes replacement rows
before opening its write transaction, then replaces both `search_index` and
`search_fts` atomically when FTS5 is available; LIKE-only installations replace
the regular projection atomically. Rebuilds are serialized so an older snapshot
cannot publish after a newer one. A failed rebuild leaves the previous complete
projection available and is logged; mutation success does not depend on
rebuilding derived search state. Explicit item deletion removes its projection
inside the source transaction so failed best-effort rebuilding cannot expose
deleted private content.

The current knowledge redesign needs no blocking startup backfill. Existing
bookmarks, notes, daily notes, annotations, objects, entities, concepts, links,
and embeddings become visible through projections immediately. Missing
embeddings omit only semantic-similarity edges.

`internal/runtimeconfig` resolves provider settings with this precedence:
SQLite override, environment variable, then default. Admin API key updates write
to `settings`; model providers, Resend, and X read effective values at runtime.
Text generation uses `ai_provider`, encrypted `ai_api_key`, `ai_model`, and
`ai_base_url`. Legacy `GEMINI_API_KEY`, `GEMINI_MODEL`, `GEMINI_BASE_URL`, and
the older `gemini_*` SQLite keys remain fallbacks when the selected provider is
Gemini so current installs keep working. Remote model-provider endpoints must
use HTTPS; plain HTTP is accepted only for localhost development/test endpoints
such as LM Studio or Ollama. Provider changes validate and commit the provider,
model, key, and Base URL together. LM Studio, Ollama/local, and Custom may run
without an API key; other provider changes require a replacement key so a
credential is never silently reused across providers.

Embeddings have their own settings: `embedding_provider` (`same`, a preset id,
or `none`), encrypted `embedding_api_key`, `embedding_model`,
`embedding_base_url`, and `embedding_dimensions`, with `EMBEDDING_*`
environment fallbacks. `providers.ResolveEmbedding` turns them, plus the text
generation provider for `same`, into either a usable configuration or a reason
code (`text_provider_has_no_embeddings`, `missing_api_key`, and so on) that the
admin API and Settings explain. `providers.EmbeddingClient` speaks Gemini's
native `embedContent` and the OpenAI-compatible `POST {base}/embeddings`, with
each preset's dimension parameter, and records usage as the `embedding`
operation. Each vector is stored with its space, `provider/model@dimensions`, in
`bookmarks.embedding_model`; every similarity query reads only vectors in the
current space. The `embedding.reembed` job rebuilds missing and stale vectors in
bounded batches (see `openwiki/operations/deployment.md`, "Embedding model").

---


## Durable Background Jobs Engine

RSS polling is a durable `feed.poll` job. Due rows are materialized and their
cursor is closed before enqueue/update work, which keeps the single-connection
SQLite configuration safe from nested-query deadlocks. Polls use conditional
requests, bounded SSRF-safe fetches, capped entry batches, duplicate keys and
fingerprints, and exponential retry delay after transport failures.

Asynchronous workflows (e.g., crawling bookmarks, querying LLMs, syncing X timelines, and due reminder email notifications) are powered by a SQLite-backed task queue.

- **Queue Schema**: Scheduled items are tracked persistently in the `jobs` table.
- **Worker Pools**: Handled in `/internal/app/workers.go` and managed by `/internal/jobs/jobs.go`.
- **Properties**:
  - Keeps progress status (`queued`, `leased`, `completed`, `failed`).
  - Supports delayed jobs through `run_after`; reminder email jobs are scheduled
    for the reminder's current UTC due time.
  - Recovers expired leases after worker crashes, while completion and failure
    updates are fenced to the active `leased_until` value so stale workers cannot
    overwrite a newer lease.
  - Uses a four-minute worker lease, sized for the longest bounded bookmark
    path: up to 30 seconds for safe fetch, one shared 90-second summary budget
    including its validation retry, up to 30 seconds for embedding, and a
    90-second lease margin. Shorter reminder jobs share this queue lease.
  - Limits execution concurrency using bounded pools of Go workers.
  - Recovers on server restart by scanning non-completed entries.

Reminder email jobs are app-level jobs because they need runtime Resend
settings. A job is idempotent: it sends only when the payload reminder ID and
payload due time still match a pending reminder whose `last_notified_at` is
empty. Missing Resend configuration makes the job a no-op rather than failing
the core reminder workflow.

Quality reprocessing queues ordinary durable `bookmark.process` jobs in bounded
batches. Payloads carry the repair run, target versions, and selected-evidence
hash. Queueing never deletes active artifacts; validated replacements are the
processor's swap boundary.

Provider usage telemetry classifies failures into stable codes such as
`provider_timeout`, `provider_rate_limited`, and `provider_auth`. Admin APIs and
the embedded UI receive only the safe code and a bounded public message; raw
network errors, endpoint URLs, query parameters, and credentials are never
stored in process-local telemetry.


## Browser Smoke Checks

Frontend smoke checks stay outside the checked-in dependency tree. Use a running
Go binary and temporary SQLite database, create a user, and seed enough content
for explicit and derived relationships plus at least one deterministic insight.

Cover these canonical routes:

- `/today`, including Pulse, Focus, Review, and Board contexts
- `/library`, including filters, cursor continuation, Capture, Inbox, objects,
  and duplicate maintenance
- `/search` in Search and Ask modes
- `/graph` in recent and focused modes plus the accessible node list
- `/insights`, evidence navigation, next actions, and all feedback controls
- `/bookmark/:id`, `/notes/:id`, `/settings`, and `/admin` for an admin user

Also load `/dashboard`, `/knowledge-graph`, `/analytics`, `/inbox`, `/focus`,
`/review`, `/board`, `/assistant`, `/objects`, `/evolution`, `/duplicates`, and
`/imports`; confirm the canonical URL and incoming query values survive.

Run at desktop, tablet, and 390x844 mobile sizes with the Spaziobianco-derived
light-only palette. Emulate an OS dark preference and verify the UI remains
light. Check keyboard-only use, visible focus, route announcements, skip link,
dialog/menu focus management, graph SVG/list parity, the Graph zoom/reset
controls, ordinary browser/pinch zoom, reduced motion, offline capture, cached
reads, loading/empty/failure/long-text states, no viewport overflow, WCAG AA
contrast, and an empty completed-flow console.

Annotation changes additionally need the reader selection composer checked for
pointer and keyboard selection, quote-only save, Save failure retry,
Escape/Cancel, source jump, and the unchanged manual disclosure fallback. At
390x844, the composer must anchor above the bottom safe area. The first-party
`extension/background.test.mjs` covers the external capture request, opt-in
registration, permission-off state, source-page context-menu behavior, and
expired-token cleanup; browser smoke validates the visible page surfaces.

---

