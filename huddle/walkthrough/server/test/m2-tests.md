# M2 tests: `users.test.ts`, `friends.test.ts`, `avatar.test.ts`, `unit.media.test.ts`

114 server tests total after M2 (65 from M0–M1, 49 new including 3 env tests), against a real MongoDB.

## Patterns first used here

### Testing through the real endpoints
`befriend(a, b)` sends and accepts through HTTP rather than writing to the database. It costs a few
milliseconds and makes sure the setup itself is realistic.

### Setting up an extreme state directly
The friend-limit test does `User.updateOne({ _id }, { friends: [1000 random ids] })` instead of
creating 1,000 real users: the code under test only looks at the array length.

### Proving race safety
`Promise.all([send, send, send])` fires three identical requests at once; assert exactly one 201
and one document. Same idea as the 20 parallel code guesses in M1.

### Per-test apps
`avatar.test.ts` creates a fresh `createTestApp()` per test, so each has its own `FakeMediaStore`
(clean `uploads`/`destroyed` arrays) and its own rate-limit counters.

### File uploads in Supertest
`.attach('avatar', buffer, 'name.png')`, or with `{ filename, contentType }` to lie about the type
on purpose (the 415 test).

## What each file covers
| File | Covers |
|---|---|
| `users.test.ts` | 401 without token; public vs friends-only profile; relationships self/friends/request_sent/request_received; 404 for unknown and unverified; PATCH (fields, trim, lowercase username, 409, 400s, mass assignment); search (surname prefix, username prefix, not self, not unverified, regex literal, 3-page pagination, bad cursor) |
| `friends.test.ts` | send/list/accept; auto-accept; duplicate/self/unknown/already friends; parallel sends; who may accept/reject/cancel; reject; bad id 400; friend limit; paginated list sorted; private list 403; unfriend both sides + idempotent; suggestions ranking and exclusions; fill for new users; account deletion cleanup (friends, requests, avatar) |
| `avatar.test.ts` | exact Cloudinary URL; replace deletes old; delete; fake PNG with HTML content → 415; 5 MB+1 → 413; no file → 400; media not configured → 503; upload rate limit → 429; 401 |
| `unit.media.test.ts` | magic bytes (4 formats, SVG/empty/truncated/WAV rejected); URL builder; cursor round trip and rejection; `toPage`; `escapeRegex`; `buildSearchTerms` |
| `env.test.ts` (added) | blank optional values count as unset; Cloudinary all-or-none; required in production |

## A bug the tests found
Copying `.env.example` to `.env` made the server refuse to start: lines like
`CLOUDINARY_API_KEY=` arrive as `""`, and `z.string().min(1).optional()` accepts `undefined` but
not `""`. Fix: `optionalValue = z.preprocess((v) => (v === '' ? undefined : v), ...)`, plus a test.
Lesson: test the config the way a person will actually use it.
