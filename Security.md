# Security


## Auth

- Web, CLI, and extension clients receive opaque tokens with explicit audiences.
- Session tokens are stored only as one-way SHA-256 hashes in SQLite; raw bearer tokens are returned once and compared by hash on later requests.
- Web sessions use HTTP-only access/refresh cookies.
- Cookie-authenticated mutations require an `X-CSRF-Token` header matching the CSRF cookie.
- Password reset and password change revoke affected sessions.
- Login, forgot-password, and reset-password endpoints use SQLite-backed
  throttles with hashed rate-limit keys.
- Legacy bcrypt hashes are accepted and upgraded to Argon2id on successful login.
- User-initiated and admin-initiated password resets store new hashes as Argon2id
  and revoke affected sessions.
- Runtime provider secrets are encrypted with AES-256-GCM using HKDF-derived key material from `SECRET_KEY`; non-secret runtime settings stay in plain settings rows.
- Provider setting updates are restricted to known provider/runtime keys, and
  audit metadata is redacted before storage so secret-like values are not
  persisted in `audit_events`.
- Successful admin user mutations, provider setting updates, password changes,
  and password resets write `audit_events` rows.
- Admins can inspect recent audit events through a bounded newest-first
  `/api/admin/audit-events` route and the Admin page. The route is admin-only
  and returns changed provider setting names rather than secret values.
- Second-brain routes use the same web-audience boundary as bookmarks. Notes,
  annotations, tags, saved searches, review actions, and job status are all
  scoped by `user_id`.
- Action items validate bookmark/note ownership before creation and restore.
  Completes and deletes require `WHERE id=? AND user_id=?`; deleting a bookmark
  or note also deletes its polymorphic action-item rows.
- Assistant actions are proposal records, not generic tool calls. The server
  allowlists action types, stores bounded JSON payloads, requires explicit
  approval, atomically claims pending rows before execution, and revalidates
  ownership at approval time.
- Collection membership writes verify both the collection and bookmark belong
  to the authenticated user before inserting relationship rows.
- Extension and CLI tokens cannot call web-audience second-brain routes.

## Fetching And Archived Content

- Server-side fetches use a custom HTTP transport with no proxy environment use.
- The dialer resolves and blocks private, loopback, link-local, multicast, and unspecified IP targets.
- Redirects are revalidated and capped.
- Response size and content type are capped before archived content is processed.
- Archived HTML is sanitized server-side with strict tag, attribute, and URL allowlists.
- CodeQL may classify the final outbound fetch as user-controlled because Arivu intentionally fetches user-submitted bookmark URLs; the mitigation boundary is `internal/safefetch` URL validation plus per-dial DNS/IP validation.

## Legacy Migration Cryptography

- Legacy exports used Python Fernet with a key derived as `base64url(SHA-256(SECRET_KEY))`.
- The migration importer reproduces that derivation only to decrypt existing legacy runtime secrets and X tokens, then immediately re-encrypts secrets with the new HKDF/AES-256-GCM format. Plain runtime settings stay plain.

## Browser Controls

- CSP is delivered as an HTTP response header.
- The frontend avoids third-party scripts, external fonts, and npm packages.
- Provider secrets never enter browser-delivered code.
- User-authored note, tag, annotation, and saved-search strings are escaped by
  the frontend before DOM insertion. Archived page HTML is the only direct HTML
  render path and remains backend-sanitized.

## Import And Export

- Import URLs are validated through `internal/safefetch` before persistence or
  background fetch scheduling.
- Import source hints are recorded as per-user bookmark metadata only after the
  bookmark insert succeeds.
- CSV export cells are trimmed and formula-prefixed values are neutralized so
  spreadsheet imports do not execute user-controlled formulas.
- Markdown export escapes bracket text and closing parentheses in URLs.
- Obsidian ZIP export uses Go's standard `archive/zip`, sanitizes generated file
  names, and emits only user-owned Markdown content from the authenticated
  export route.

## Operational Limits

- The HTTP server has explicit read, write, idle, and header timeouts.
- Request bodies are globally bounded.
- High-risk authenticated write routes use SQLite mutation quotas keyed by
  hashed namespace, audience, user ID, and quota name. Web, CLI, and extension
  buckets are separated so one client cannot drain another client's quota.
- Background work is leased through SQLite jobs with retry state.
- Reminder create, update, and snooze routes are authenticated web mutations
  behind CSRF and mutation quota checks. Reminder email jobs re-check the owning
  user, exact due timestamp, pending status, email notification channel, and
  empty `last_notified_at` before sending through Resend.
- Assistant suggestions are ephemeral and do not insert into `assistant_actions`.
  Suggestions and proposal creation both validate allowlisted action payloads
  against current user-owned items; approval revalidates again before executing.
- Inbox bulk triage validates every `bookmark:<id>` and `note:<id>` target
  against the authenticated user. Valid owned rows can update while stale or
  cross-user entries are returned as per-item failures.

## SSRF Prevention (`safefetch`)

One of Arivu's core features is crawling user-saved URLs to index them. This presents a major Server-Side Request Forgery (SSRF) risk. Arivu safeguards outbound requests using a hardened fetch engine in `/internal/safefetch/safefetch.go`.

### Hardened Dialer Protections

1. **Host & DNS Resolution Validation**: The custom dialer resolves DNS names and analyzes the destination IP addresses *before* making the physical handshake.
2. **Special-Use Address Boundary Filtering**: Rejects any address falling into
   local, private, shared, documentation, benchmark, transition, multicast,
   unspecified, reserved, or otherwise non-public ranges:
   - Loopback: `127.0.0.0/8`, `::1/128`
   - Private subnets (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
   - Link-local: `169.254.0.0/16`, `fe80::/10`
   - IPv4-mapped, NAT64, 6to4, documentation, benchmark, multicast, and
     reserved ranges.
3. **Environmental Proxy Erasure**: Forces a nil proxy configuration to prevent outgoing requests from bypassing checks through environment-scoped variables or local loopbacks.
4. **Redirect Validation**: Evaluates target redirects sequentially. Every hop must resolve to a valid, public IP address or the request immediately aborts.
5. **Content-Type & Size Limits**: Strict checks verify return payload types (rejecting large, binary files or non-HTML documents) and enforce a concrete reading limit (e.g., max 10MB) to prevent decompression bombs or disk fatigue.

Runtime X OAuth redirect URI settings are validated whether they come from the
Admin settings table or env/config fallback. Invalid schemes, relative URLs,
whitespace/control values, and malformed URLs fail closed before an OAuth URL is
generated.

---

