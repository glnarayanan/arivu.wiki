# Arivu Wiki

Self-hosted AI second brain for web research, notes, tasks, and review.

Arivu helps you save web pages, turn them into useful knowledge, search by
meaning, and bring important material back before it disappears into the
archive. It runs on your own infrastructure with a Go application, SQLite
persistence, embedded browser UI, browser extension, CLI, and optional AI
provider integrations.

## What Arivu Does

- Capture pages from the dashboard, browser extension, PWA share target, or
  `arivu save`.
- Triage saved pages and notes through Inbox, Working, Kept, and Archived.
- Work from Focus when an item carries a task or reminder.
- Use Review to resurface older, due, high-priority, or still-actionable items.
- Write standalone notes, link notes to saved pages, and keep backlinks.
- Search saved content by title, URL, tags, filters, archived text, and meaning
  when semantic features are available.
- Ask cited questions against your own saved content and approve assistant
  drafts before they change anything.
- Import from common bookmark tools and export JSON, CSV, browser HTML,
  Markdown, and Obsidian-ready ZIP archives.

## Start Here

- [Getting Started](Getting-Started): install, run locally, and configure production.
- [Using Arivu](Using-Arivu): capture, triage, focus, review, notes, reminders, search, and assistant workflow.
- [Import Export and Migration](Import-Export-and-Migration): supported imports, exports, Obsidian output, and legacy migration.
- [Security](Security): sessions, CSRF, SSRF protection, sanitization, exports, and operational limits.
- [Developer Architecture](Developer-Architecture): codebase layout, runtime, frontend, and testing notes.

## Self-Hosting Shape

Arivu runs as a Go application with embedded frontend assets and SQLite persistence. The same binary serves the browser UI, API, workers, CLI commands, and migration tooling.

Repository: https://github.com/glnarayanan/arivu
