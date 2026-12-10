# `api/internal/httpapi/cursor.go`

## What this file is for (plain English first)
The bookmark slip for paged lists. When a cinema listing has more films
than fit on one page, the box office hands you a slip that says "you
stopped at this film". You hand it back to get the next page. You are not
meant to read or write on the slip, only to return it.

```mermaid
flowchart LR
    C[last card: published_at, id] --> E["encodeCursor: base64url('2026-12-01T12:00:00Z|uuid')"]
    E --> B[browser: ?cursor=...]
    B --> D[decodeCursor]
    D -->|valid| S[store.Cursor → SQL]
    D -->|garbage| X[400 invalid_cursor]
```

## Concepts introduced here
- **Opaque cursor**: the client treats it as a token. We can change what is
  inside (add a field, change the sort) without breaking any client, as
  long as old cursors still decode or fail cleanly.
- **base64url** (`RawURLEncoding`): base64 using `-` and `_` instead of
  `+` and `/`, without `=` padding, so it can sit in a URL unescaped.
- **Opaque is not secret**: anyone can base64-decode it. It contains
  nothing private (a publish time and a public video id), so that is fine.
  It is not signed either; a forged cursor can only ask "videos older than
  X", which anyone may ask.
- **Validate before SQL**: the id must match a UUID regex before it is used
  as a query parameter. Parameters already prevent SQL injection; the regex
  makes a bad cursor a clean **400** instead of a Postgres cast error
  (which would have become a 500).
- **limit+1 trick**: ask for one more row than the page size. If it comes
  back, there is a next page. No COUNT query.

## Block by block
- `uuidRE`: lowercase canonical UUID (that is how Postgres prints them).
- `encodeCursor`: `RFC3339Nano` keeps the full microsecond precision of
  Postgres timestamps. With plain seconds two videos in the same second
  would compare wrongly and the cursor could skip one.
- `decodeCursor`: `""` → `nil` (first page). Then base64-decode, split at
  the first `|` (`strings.Cut`), check the UUID, parse the time. Any
  failure → `errBadCursor`, which handlers map to `400 invalid_cursor`.
- `nextCursor(cards, limit)`: if `len(cards) <= limit` this is the last page
  (`""`); otherwise drop the extra card and build the cursor from the
  page's last card.

## Tests
In `feed_handlers_test.go`: following `nextCursor` through two pages, and
three bad cursors: `!!!` (not base64), `bm90LWEtY3Vyc29y` (valid base64 of
"not-a-cursor", no `|`) and a base64 cursor with an SQL-injection-looking
id. All must be 400.

(Why not `%%%`? Go's URL parser drops a query parameter that is not valid
percent-encoding, so the server saw no cursor at all and returned page 1.
Found while writing the test.)

## What would break if removed
- Nanosecond precision: occasional skipped videos at page boundaries.
- The UUID check: bad cursors would be 500s (and logged as server errors).
- limit+1: every list would need a second query, or show a "Load more"
  button that sometimes loads nothing.
