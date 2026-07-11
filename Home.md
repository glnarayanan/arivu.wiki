# Arivu Wiki

Self-hosted second brain for connected knowledge and evidence-backed learning.

Arivu turns links, notes, quotes, files, and highlights into a private knowledge
network. Its core loop is **Capture -> Connect -> Discover -> Learn**: save
without setup, add explicit links, explore a bounded graph, and recognize
patterns that cite the source material behind them. It runs on your own
infrastructure with a Go application, SQLite persistence, embedded browser UI,
browser extension, CLI, and optional AI provider integrations.

## What Arivu Does

- Start from Home for a daily note, active threads, useful memories, and
  contextual Focus and Review views.
- Browse bookmarks, notes, daily notes, annotations, objects, entities, and
  concepts in one filtered Library.
- Capture a link, note, quote, or file globally without choosing taxonomy or an
  AI provider first.
- Create explicit links and backlinks, then inspect typed derived relationships
  with provenance and confidence in the bounded Graph.
- Use deterministic Insights to find emerging themes, recurring connections,
  forgotten value, knowledge gaps, and serendipitous connections, each linked
  to owned evidence.
- Search saved content or ask cited questions against your own material.
- Triage and act on tasks/reminders when they support the knowledge at hand.
- Import from common bookmark tools and export JSON, CSV, browser HTML,
  Markdown, and Obsidian-ready ZIP archives.

The primary browser destinations are Home (`/today`), Library (`/library`),
Notes (`/notes`), Graph (`/graph`), and Insights (`/insights`), with Search / Ask at `/search`.
Existing product deep links remain compatibility routes.

## Start Here

- [Getting Started](Getting-Started): install, run locally, and configure production.
- [Using Arivu](Using-Arivu): capture, triage, focus, review, notes, reminders, search, and assistant workflow.
- [Import Export and Migration](Import-Export-and-Migration): supported imports, exports, Obsidian output, and legacy migration.
- [Security](Security): sessions, CSRF, SSRF protection, sanitization, exports, and operational limits.
- [Developer Architecture](Developer-Architecture): codebase layout, runtime, frontend, and testing notes.

## Self-Hosting Shape

Arivu runs as a Go application with embedded frontend assets and SQLite persistence. The same binary serves the browser UI, API, workers, CLI commands, and migration tooling.

Repository: https://github.com/glnarayanan/arivu
