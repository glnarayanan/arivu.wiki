# Using Arivu

## Core Workflow

1. Capture a URL from `/dashboard`, the browser extension, the PWA share target,
   or `arivu save`.
2. Triage new saves and notes in `/inbox` by setting stage, priority, and next
   action.
3. Work from `/focus` when a save has a task or reminder.
4. Review older, due, high-priority, or still-actionable items in `/review`.

The UI labels item stages as Inbox, Working, Kept, and Archived. The stored API
values are `inbox`, `processing`, `processed`, and `archived`.

## Capture And Reading

Dashboard captures a URL with optional quick note and tags. Arivu archives the
page through the server, sanitizes readable HTML, creates a visible processing
job, and opens the saved bookmark.

Bookmark pages are reader-first. The top surface is for reading, tags,
summary/enrichment state, and source controls. The next-step panel captures the
one thing the item should become. Annotations, linked notes, explicit links,
tasks, reminders, and related items stay in collapsed workbench groups until
needed.

## Inbox

Inbox is where captured bookmarks and notes are processed. Use it to decide why
an item matters, whether it should move to Working, and what the next action is.
Bulk triage can update many bookmark or note items at once.

## Notes, Links, Tasks, And Reminders

Use `/notes` for standalone thoughts that do not start from a URL. `/notes/:id`
is the full note workspace for editing, tasks, reminders, note links, backlinks,
and note-to-bookmark links.

Tasks are undated checklist items. Reminders have due times, timezone metadata,
optional recurrence, and in-app due state. Email reminders are sent only when
Resend is configured.

## Focus

Focus combines action items and reminders. Views include pending, overdue,
today, upcoming, and completed.

## Review

Review brings back older, due, high-priority, or still-actionable saved material.
Cards explain why each item came back and expose complete, snooze, open, task,
and reminder controls.

## Search And Assistant

Dashboard search finds saved pages and supports filters for tags, domain,
source, read status, and saved date. Cited answers use only saved Arivu content.

The Assistant page creates reviewable drafts for allowlisted actions: item state
updates, links, reminders, and action items. Drafts do not execute until a user
queues and runs the proposal.
