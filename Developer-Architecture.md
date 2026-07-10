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
`-- deploy/                     # Docker Compose, systemd, and env templates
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

The full tables structure is declared in `/internal/database/schema.sql`. It models:
- **Core Entities**: `users`, `sessions`, `bookmarks`, `collections`, `collection_bookmarks` (join table).
- **Processing Outputs**: `ai_summaries` (from the configured model provider), `bookmark_entities`, and `bookmark_concepts`.
- **Integrations**: `import_jobs`, `x_connections`, `oauth_states`.
- **Durable Controls**: `settings` (encrypted provider secrets plus plain runtime settings), `rate_limits`, `audit_events`, and `jobs`.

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

---


## Durable Background Jobs Engine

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
  - Limits execution concurrency using bounded pools of Go workers.
  - Recovers on server restart by scanning non-completed entries.

Reminder email jobs are app-level jobs because they need runtime Resend
settings. A job is idempotent: it sends only when the payload reminder ID and
payload due time still match a pending reminder whose `last_notified_at` is
empty. Missing Resend configuration makes the job a no-op rather than failing
the core reminder workflow.

## Embedded Web Console

The UI assets are located in `/internal/app/web/` and are embedded directly into the Go server runtime binary using standard Go virtual filesystem constructs (`go:embed`).

### Assets
- `index.html`: The main console markup. Offers an accessible, clean document tree.
- `app.js`: Vanilla browser JavaScript modules implementing reactive client routing, form submissions, settings orchestration, and API connection.
- `styles.css`: Hardened stylesheet implementing structural layouts with support for theme scaling.
- `favicon.svg`: Icon asset.
- `manifest.webmanifest`: PWA metadata plus a GET share target for mobile/browser capture into the dashboard.
- `sw.js`: app-shell cache for offline startup; `/api/*` is network-only.

### Product Routes

- `/today`: default signed-in cockpit with the dated daily note, Inbox count,
  due/open work loops, Review items, recent notes, memory jogger, and links into
  the deeper Capture, Inbox, Focus, Review, Notes, and Assistant routes.
- `/dashboard`: capture-first cockpit for URL saves, quick notes, manual tags,
  PWA share-target prefill, visible processing status, saved-page search,
  voice dictation into the quick note, collapsible filters, and collapsible
  saved-search management.
- `/inbox`: capture triage for bookmarks and notes, with per-item stage,
  priority, next action controls, inline action items, bulk selection, and
  keyboard triage for stage changes.
- `/focus`: daily work surface combining action items and reminders with links
  back to their source items plus quick reminder completion, snooze, and delete
  actions. Views include pending, overdue, today, upcoming, and completed.
- `/assistant`: guided planner for inert assistant drafts plus pending
  proposals for allowlisted actions, with payload/result inspection and
  explicit execute/reject controls. Draft cards expose the source item and JSON
  payload before they can be queued as proposals.
- `/bookmark/:id`: sanitized reader-first workspace with summaries, read
  state, tags, a compact next-step workflow panel, a non-modal selection
  composer for saved quotes and optional notes, and collapsed workbench
  groups for annotations, linked notes, explicit note links/backlinks, action
  items, reminders, related items, and review actions. Reminder controls include
  timezone-aware due times, recurrence, in-app/email channel selection, inline
  edits, snooze, completion, and deletion. Link selectors use slim
  `/api/link-targets` reads rather than full archive rows.
- Command palette: the global Actions button and `Cmd/Ctrl+K` expose route
  jumps, capture, note creation, search/cited answer, and current-item task,
  reminder, and link creation through existing APIs.
- `/notes`: compact standalone-note list. `/notes/:id` is the full note
  workspace for editing, action items, reminders, explicit links, backlinks,
  note-to-note links, and note-to-bookmark links. Reminder controls match
  bookmark reminder controls. Note link selectors also use `/api/link-targets`.
  `/notes?note=<id>` redirects to `/notes/:id` for compatibility.
- `/review`: daily review queue with complete and snooze actions, "why this
  came back" reason labels, priority metadata, and inline task/reminder
  controls. Review and cited-answer cards expose recall feedback controls that
  persist through `/api/feedback`.
- `/duplicates`: duplicate groups and merge workflow.
- `/knowledge-graph`: entity and concept overview from local extraction and optional provider embeddings.
- `/analytics`: summary counts, topics, and actionable insight signals.

### Asset Caching Performance
As detailed in `/internal/app/app.go`, static asset handlers set content ETags:
- `index.html` and SPA fallbacks use `Cache-Control: no-cache` so deploys can refresh the shell.
- JavaScript, CSS, SVG, and favicon responses use `Cache-Control: public, max-age=0, must-revalidate` so repeat visits can revalidate and receive `304 Not Modified`.

---


## Browser Smoke Checks

Frontend smoke checks stay outside the checked-in dependency tree. Use the
running Go binary plus a temporary SQLite database, then cover the flows listed
in `../architecture/frontend-runtime.md`. For second-brain route changes, capture
desktop and mobile screenshots for `/dashboard`, `/inbox`, `/focus`, `/review`,
`/assistant`, `/notes`, `/notes/:id`, `/bookmark/:id`, `/settings`, and
`/analytics`, and keep console errors empty. Theme checks should include
primary buttons, cards, form controls, nav active state, and reader content.

Annotation changes additionally need the reader selection composer checked for
pointer and keyboard selection, quote-only save, Save failure retry,
Escape/Cancel, source jump, and the unchanged manual disclosure fallback. At
390x844, the composer must anchor above the bottom safe area. The first-party
`extension/background.test.mjs` covers the external capture request, opt-in
registration, permission-off state, source-page context-menu behavior, and
expired-token cleanup; browser smoke validates the visible page surfaces.

---

