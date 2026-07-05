# Import, Export, And Migration

## Import

Settings can import browser, Pocket, Raindrop, Linkwarden, Arivu JSON, or one URL
per line.

Imported bookmarks create processing jobs and preserve source metadata where
available. Import jobs show fetched, AI-processed, failed, and completed counts.

## Export

Arivu exports:

- Full JSON backup.
- CSV.
- Browser HTML.
- Markdown.
- Obsidian ZIP vault output with bookmark and note folders plus explicit graph
  links as wikilinks.

CSV export neutralizes spreadsheet formula prefixes. Markdown and Obsidian
export sanitize generated filenames and link syntax.

## Legacy Arivu Migration

Dry-run discovery and validation:

```bash
go run ./cmd/arivu migrate --json-export ./legacy-export --out migration-manifest.json --dry-run
```

Apply a validated export into SQLite:

```bash
go run ./cmd/arivu migrate \
  --json-export ./legacy-export \
  --dry-run=false \
  --sqlite-db ./arivu.sqlite3 \
  --old-secret-key "$OLD_SECRET_KEY" \
  --new-secret-key "$SECRET_KEY" \
  --key-id migration-2026-06
```

The target database must be empty unless `--allow-existing` is passed. Use
`--allow-existing` only for controlled fixture merges; production migration
should start from an empty initialized SQLite database.

The importer preserves valid users, bookmarks, collections, summaries, X
connections, graph metadata, and access history. Legacy sessions are
intentionally dropped, so users must sign in again after cutover.
