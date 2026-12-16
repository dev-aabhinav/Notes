# `server/src/lib/cursor.ts`: cursor pagination helpers

## What this file is for

Three small functions that every paginated list uses: make a cursor, read a cursor back safely,
and cut a page out of the rows the database returned (ADR 0022).

**Hostel analogy.** The office is reading out the list of residents, 20 at a time. Instead of
saying "skip the first 40" (which goes wrong if someone moves in meanwhile), it hands you a slip:
"last name read: `meera_k`". Next time you hand the slip back and it continues *after* `meera_k`.

## Concepts first used here

### Offset vs cursor pagination
- **Offset** (`skip(40).limit(20)`): the database still walks past 40 rows each time (slow on page
  500), and if a row is inserted or deleted between requests, items repeat or get skipped.
- **Cursor** (`username > 'meera_k'`, `limit(20)`): the query starts right at the last-seen key
  using the index, so every page costs the same, and inserts don't shift anything.
- Cost: you can't jump to "page 37". Social apps use infinite scroll, so that's fine.

### base64url
An encoding of bytes into the characters `A–Z a–z 0–9 - _`, safe to put in a URL without escaping
(normal base64 uses `+` and `/`, which mean something in URLs).

### Opaque token
The client is told: don't read or build this, just send it back. We can change what's inside
(add an `_id` tiebreaker, say) without breaking any client.

## Block by block

### `encodeCursor(value)`
`JSON.stringify` → bytes → base64url. `{ u: "meera_k" }` becomes `eyJ1IjoibWVlcmFfayJ9`.

### `decodeCursor(cursor, schema)`
```ts
try { return schema.parse(JSON.parse(Buffer.from(cursor, 'base64url').toString('utf8'))); }
catch { throw badRequest('INVALID_CURSOR', 'Invalid pagination cursor'); }
```
The cursor came from the client, so it is **untrusted input**. Three things can fail: not
base64, not JSON, or JSON of the wrong shape (e.g. `{ "u": { "$gt": "" } }`, a NoSQL operator
smuggled in). The Zod schema rejects all of them; any failure becomes one clean `400`.

*Remove the schema check and:* a crafted cursor could put an object into the Mongo query (operator
injection), or a number where a string is expected would crash later with a 500.

### `toPage(rows, limit, cursorOf)`: the "limit + 1" trick
The caller asks the database for `limit + 1` rows. If it got more than `limit`, there is another
page: drop the extra row, and build the cursor from the last row **kept**. If not, `nextCursor` is
`null`. This avoids a second `countDocuments` query.

*Remove the +1 and:* you can't tell "exactly 20 left" from "more than 20 left", so the client
would request one empty page at the end.

## Tests (`unit.media.test.ts`, `users.test.ts`)
Round trip; wrong shape and garbage cursors throw; `toPage` with and without the extra row;
end-to-end: 5 users, `limit=2` gives exactly 3 pages with no repeats or gaps; a tampered cursor
gives `400 INVALID_CURSOR`.

## Interview angle
"Why not offset?" → cost grows with page number and results shift on inserts. "How do you know
there's a next page without counting?" → fetch limit+1.
