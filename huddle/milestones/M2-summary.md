# M2 summary: profiles, friends and media

## What was built and why

| Built | Why |
|---|---|
| Profile fields: `bio`, `avatarPublicId`, `privacy` (`public`/`friends`), `friends[]`, `searchTerms[]` | the data every later feature (feed, chat, calls) builds on |
| `GET /api/users/:username` with `detailsVisible` and `relationship` | one call gives the profile page everything: what to show and which button (Add / Pending / Accept / Friends) |
| `PATCH /api/users/me` | edit name, username, bio, privacy; unknown fields stripped |
| Prefix user search over a multikey index, cursor-paginated | "find people" that stays fast as users grow; regex input escaped |
| Avatar upload: multer (memory, 5 MB) → magic-byte check → Cloudinary → URLs with transforms | safe uploads; one stored image served at many sizes |
| `FriendRequest` model (pending-only), send/accept/reject/cancel/unfriend, auto-accept on crossing requests | the friend system; unique index stops duplicates under races |
| Friend lists (mine and others', privacy-checked), incoming/outgoing lists | profile and requests pages |
| Suggestions: aggregation over friends-of-friends ranked by mutual count, then newest users | "people you may know", computed inside MongoDB |
| Per-user rate limits (600 API / 15 min, 20 uploads / 15 min) | fair on shared campus IPs; uploads cost money |
| Account deletion now cleans friends, requests and avatar | no dangling references |
| Blank `.env` values treated as unset (bug found while documenting) | copying `.env.example` now works |
| 15 new endpoints (6 users, 9 friends; the official count is generated from the router in M7); 114 server tests; ADR 0025 | |

CI: green on `7835653` (code) and pushed docs fix `1365d03`.

```mermaid
flowchart LR
  R[routes/users.ts, routes/friends.ts] --> S1[services/users.ts]
  R --> S2[services/friends.ts]
  S2 --> S1
  S1 --> M[(User, FriendRequest)]
  S2 --> M
  S1 --> MS[MediaStore: Cloudinary or fake]
  S1 --> U[media/urls.ts: transforms]
```

## Key decisions and trade-offs

1. **Friends as id arrays on both users, capped at 1,000 (ADR 0025).** "Is friend?" is free once
   the user is loaded, and the M3 feed is `author: { $in: friends }`. Cost: two writes per change.
2. **No transaction for those two writes.** `$addToSet`/`$pull` are idempotent, so a crash between
   them leaves a one-sided friendship that a retry repairs. Transactions would need a replica set.
3. **Requests exist only while pending.** No history to clean up; the unique `{from, to}` index
   doesn't block re-sending after a rejection.
4. **404, not 403, for other people's requests.** Doesn't reveal that an id exists.
5. **Privacy hides bio, friend count and friend list, not name/username/avatar.** People must be
   able to find each other; hidden fields are omitted from JSON, not nulled.
6. **Prefix search, not "contains" or full-text.** Anchored regex uses the index; "contains"
   can't. Enough for a people-search box. Stored lowercase so no `/i` flag is needed.
7. **Uploads go through the API (ADR 0013).** Limits and type checks are our tested code; cost is
   our server's bandwidth and memory (bounded by 5 MB and the upload rate limit).
8. **Store Cloudinary `public_id`, build URLs per size.** One upload, many sizes, changeable later.
9. **Per-user rate limits after login, per-IP before login.**
10. **`media: null` mode.** The API runs without Cloudinary (uploads say 503), so development and
    CI need no account.

## How to run it

```bash
docker compose up -d --wait mongo redis
```

```bash
cp server/.env.example server/.env && npm run dev:server
```

Without Cloudinary values, avatar uploads answer 503. For real uploads, create a free Cloudinary
account and fill in the three `CLOUDINARY_*` values in `server/.env`.

Tests (114 server + 2 client):

```bash
npm test
```

## 10 interview questions (with model answers)

**1. How did you model friendships in MongoDB, and why?**
Each user has a `friends` array of ids, updated on both sides with `$addToSet`/`$pull` in one
`bulkWrite`. Friend checks need no extra query, the feed query is `author in friends`, and
suggestions run as an aggregation over those arrays. I capped it at 1,000 to keep documents small
(about 17 kB of ids). A separate friendships collection would scale to huge counts but costs a
join on every permission check.

**2. Adding a friend writes two documents. What if the server crashes in between?**
The friendship would be one-sided. Both operations are idempotent, so repeating accept or
unfriending repairs it, and a one-sided entry grants nothing dangerous. I chose not to use a
transaction because it needs a replica set and adds latency for a harmless edge case. For
payments I'd use one.

**3. Two identical friend requests arrive at the same millisecond. What happens?**
Both pass the "already exists?" logic, but the unique index on `{from, to}` lets only one insert
succeed; the other gets duplicate-key error 11000, which I return as `409 REQUEST_EXISTS`. A test
fires three in parallel and checks there's exactly one document. The rule: checks in code are for
nice errors, the index is the guarantee.

**4. How does user search work, and why is it fast?**
Each user stores `searchTerms`: lowercase words of the name plus the username, with a multikey
index. The query is an anchored regex `^q` on that field. Because all strings starting with `q`
sit together in the sorted index, MongoDB scans only that range. I escape the input so `.*` or a
ReDoS pattern is treated literally, and paginate with a username cursor.

**5. Why cursor pagination instead of skip/limit?**
Skip still walks every skipped row, so page 500 is slow, and inserts between requests shift
results so you see duplicates or miss items. A cursor says "continue after username X" and uses the
index directly. I fetch limit+1 rows to know if there's another page without counting. The cursor
is opaque base64url JSON, validated with Zod because the client can tamper with it.

**6. How do you make image uploads safe?**
multer with in-memory storage and hard limits: 5 MB, one file, few parts; it stops reading at the
limit. Then I check magic bytes (the first bytes of the file) and accept only JPEG, PNG, WebP, never
SVG, because filename and Content-Type are client-controlled. Uploads are rate-limited per user,
Cloudinary re-checks the format, and only Cloudinary's re-encoded output is ever served.

**7. Why store the Cloudinary public id and not the URL?**
URLs carry the transformation: 96 px face-cropped for lists, 320 px for profiles, 1080 px for the
feed, with `f_auto`/`q_auto` picking format and compression. One stored id produces every size,
and I can change sizes later without a data migration. The payload saving will be measured in M7;
I don't quote a number until then.

**8. How do privacy settings work?**
One function, `canSeeDetails`: you see details if it's you, the profile is public, or you're in
their friend list. Profile and friend-list endpoints both use it. Hidden fields are left out of the
JSON entirely, and `detailsVisible: false` tells the UI. Name, username and avatar stay visible so
people can find and add each other.

**9. How does "people you may know" work?**
An aggregation pipeline: start from my friends' documents, `$unwind` their friend arrays, drop me,
my friends and pending requests, `$group` by person to count mutual friends, sort by count, limit
10. It all runs in MongoDB; only ten ids come back. If there are fewer than ten, I fill with the
newest users so a new account isn't empty.

**10. Why rate-limit per user here but per IP on login?**
Before login there is no user, so IP is all we have. After login, per-user is fairer (a whole
campus can share one IP) and switching IPs doesn't reset it. The limiter runs after `requireAuth`
so the user id is known, with keys prefixed `user:` so they never collide with IP keys.

## 5 teach-back questions for you (answer in chat)

1. B already sent A a request. A now searches B and taps "Add friend". Walk through `send()` step by
   step: which queries run, what gets written and deleted, and what status code A receives.
2. Explain why `/^zel/` on `searchTerms` can use the index but `/zel/` can't. Why are terms stored
   lowercase instead of searching with the `i` flag?
3. Someone uploads `cat.png` that's really an HTML file containing a script. List every check it
   meets, in order, and say which one stops it and with what status code.
4. Draw the suggestions pipeline for: my friends F1, F2; F1's friends: me, X, Y; F2's friends: me,
   X, Z; I have a pending request to Z. What does each stage output?
5. In `setAvatar`, why do we save the new id **before** destroying the old image? What goes wrong
   with the opposite order, and what's the worst case with ours?
