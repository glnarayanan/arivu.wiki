# Arivu Wiki

Self-hosted second brain for connected knowledge and evidence-backed learning.

Arivu keeps links, notes, quotes, files, and highlights on your own server.
Capture, understand, remember, and reuse saved material without a task queue.
Read original sources, ask cited questions, and write notes. It runs on your own
infrastructure with a Go application, SQLite persistence, embedded browser UI,
browser extension, CLI, and optional AI provider integrations.

## What Arivu Does

- Start from Home for recent sources, notes, and material worth revisiting.
- Browse saved items in Library; explore derived concepts and entities separately.
- Capture a link, note, quote, or file globally without choosing taxonomy or an
  AI provider first.
- Create explicit links and backlinks, then inspect typed derived relationships
  with provenance and confidence in the bounded Graph.
- Search locally or preview original passages before asking an AI provider.
- Save cited answers as notes, or try an optional three-question source quiz.
- Revisit saved material through Review without a study schedule.
- Import from common bookmark tools and export JSON, CSV, browser HTML,
  Markdown, and Obsidian-ready ZIP archives.

The primary browser destinations are Home (`/today`), Library (`/library`),
Notes (`/notes`), and Search / Ask (`/search`). Conversations and quizzes live
at `/learn`; Review and Graph sit under More. Planning workflows are retired.
Existing writing becomes notes, and full backups keep exact legacy records.
See [PRODUCT.md](PRODUCT.md) and the
[learning contract](openwiki/plans/knowledge-learning.md) for scope and limits.

## Start Here

- [Getting Started](Getting-Started): install, run locally, and configure production.
- [Using Arivu](Using-Arivu): capture, triage, focus, review, notes, reminders, search, and assistant workflow.
- [Import Export and Migration](Import-Export-and-Migration): supported imports, exports, Obsidian output, and legacy migration.
- [Security](Security): sessions, CSRF, SSRF protection, sanitization, exports, and operational limits.
- [Developer Architecture](Developer-Architecture): codebase layout, runtime, frontend, and testing notes.

## Self-Hosting Shape

Arivu runs as a Go application with embedded frontend assets and SQLite persistence. The same binary serves the browser UI, API, workers, CLI commands, and migration tooling.

Repository: https://github.com/glnarayanan/arivu
