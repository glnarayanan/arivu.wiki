# Arivu Wiki

Arivu is a self-hosted second-brain app for saving web pages, notes, tasks, and
reminders in one local SQLite-backed workspace.

It ships as one Go binary with an embedded dependency-free browser UI, SQLite
persistence, durable background jobs, a companion browser extension, a small
CLI, and migration tooling for legacy Arivu exports.

## Start Here

- [Getting Started](Getting-Started): install, run locally, and configure production.
- [Using Arivu](Using-Arivu): capture, triage, focus, review, notes, reminders, search, and assistant workflow.
- [Import Export and Migration](Import-Export-and-Migration): supported imports, exports, Obsidian output, and legacy migration.
- [Security](Security): sessions, CSRF, SSRF protection, sanitization, exports, and operational limits.
- [Developer Architecture](Developer-Architecture): codebase layout, runtime, frontend, and testing notes.

## What Ships

- One Go binary for the web app, API, workers, CLI commands, and migration tooling.
- Embedded dependency-free frontend assets served from the binary.
- SQLite with WAL, foreign keys, optional FTS5, and a supported LIKE search fallback.
- Web, CLI, and extension sessions with audience isolation and CSRF protection for web mutations.
- Server-side safe fetching, backend-owned HTML sanitization, and direct HTTP clients for Gemini, Resend, and X.
- Second-brain workflow surfaces for Inbox triage, Focus tasks/reminders, Review, standalone notes, explicit links, annotations, cited answers, and Obsidian-ready exports.

Repository: https://github.com/glnarayanan/arivu
