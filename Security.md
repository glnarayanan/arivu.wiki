# Security

## Sessions And CSRF

Arivu issues opaque, random session tokens with explicit audiences:

- `web`: browser session for the embedded console.
- `cli`: terminal client session.
- `extension`: companion browser extension session.

Session tokens are stored only as SHA-256 digests in SQLite. Web sessions use
HTTP-only cookies, and cookie-authenticated mutations require an `X-CSRF-Token`
header matching the CSRF cookie.

Passwords use Argon2id for new hashes. Legacy bcrypt hashes are accepted and
upgraded on successful login.

## Fetching Saved Pages

Saving URLs is an SSRF-sensitive feature. Arivu fetches pages through a hardened
server-side fetcher that:

- Disables proxy environment use.
- Resolves DNS before connecting.
- Blocks loopback, private, link-local, multicast, and unspecified IP ranges.
- Revalidates redirects.
- Enforces content-type and size limits.

## Archived HTML

Archived page HTML is sanitized on the backend before persistence. Scriptable
elements, event handlers, unsafe URL schemes, and unsupported tags are removed.

## Secrets And Integrations

Provider secrets are encrypted in SQLite using key material derived from
`SECRET_KEY`. Plain runtime settings, such as redirect URI and feature flags,
are stored separately.

Gemini, Resend, and X integrations are optional. Without provider keys, the core
bookmarking, notes, search, review, reminders, imports, and exports still work.

## Import And Export Safety

Import URLs go through the same safe fetch boundary. Export routes only emit
authenticated user-owned content. CSV export neutralizes formula-prefixed cells,
and Obsidian ZIP export sanitizes generated filenames.

## Operational Limits

The HTTP server has explicit read, write, idle, and header timeouts. Request
bodies are bounded. High-risk authenticated write routes use SQLite-backed
mutation quotas separated by audience and user.
