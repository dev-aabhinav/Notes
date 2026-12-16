# `server/src/lib/timeCursor.ts`: cursors for "newest first" lists

## What this file is for
Builds the MongoDB filter for "items after this cursor" when sorting by `(createdAt, _id)`, and
makes the cursor from the last item.

## Concepts first used here

### Why `createdAt` alone breaks
Seven posts created in the same millisecond. Page 1 ends at post #3 with time T. Next page asks
"createdAt < T", which skips posts #4–#7 because they also have time T. Asking "createdAt ≤ T"
instead repeats #1–#3. Adding `_id` as a tiebreak gives a unique position:

```
createdAt < T                     (strictly older)
OR (createdAt = T AND _id < lastId)   (same time, further along)
```
That's exactly `afterTimeCursor(cursor, 'desc')`. For oldest-first (comments) every `<` becomes `>`.

A test inserts 7 posts with an identical `createdAt` and pages through 3 at a time: 7 unique posts,
no gaps.

### Computed property names
`{ [op]: t }` makes an object whose key is the *value* of `op` (`$lt` or `$gt`).

### Cursor shape `{ t, id }`
Validated by `timeCursor` (Zod): `t` must be an ISO datetime and `id` a 24-hex id, so a tampered
cursor is a 400, never a broken query.

*Remove the `_id` tiebreak and:* items silently disappear between pages when timestamps collide,
a bug that only shows up under load.
