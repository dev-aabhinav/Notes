# `server/src/models/User.ts`: the user record

**Hostel analogy.** The register page for each student, kept in the records room. Some columns
(password fingerprint) are in a locked drawer and never photocopied for anyone.

## Concepts first used here

### Mongoose schema and model
A **schema** describes a document's fields, types, defaults and validation. `model('User', schema)`
creates a **model**, a class with query methods (`User.findOne`, `User.create`) bound to the
`users` collection (Mongoose lowercases and pluralises the name).

### Index
A sorted lookup structure, like the index at the back of a book. Without one, finding a user by
email means scanning every document (a **collection scan**, O(n)); with one it's a B-tree lookup
(O(log n)). **Unique** indexes also *enforce* that no two documents share the value.

### TTL index
An index with `expireAfterSeconds`; a MongoDB background task (about every 60 s) deletes documents
whose date field is in the past. Documents without the field are never touched.

## Fields

| Field | Notes |
|---|---|
| `name` | trimmed, max 50 |
| `username` | `unique`, `lowercase`: "Alice" and "alice" collide |
| `email` | `unique`, `lowercase`, trimmed |
| `passwordHash` | `select: false`: excluded from every query unless `.select('+passwordHash')` |
| `emailVerified` | default `false` |
| `passwordChangedAt` | audit field, set on reset/change |
| `unverifiedExpiresAt` | only while unverified; drives the TTL index |
| `createdAt`/`updatedAt` | added by `{ timestamps: true }` |

`userSchema.index({ unverifiedExpiresAt: 1 }, { expireAfterSeconds: 0 })`: unverified accounts vanish
24 h after sign-up, freeing the email/username. Verified accounts have the field removed, so they
are never deleted by it.

## Types

- `InferSchemaType<typeof userSchema>`: derives the TS type from the schema (fields written once).
- `HydratedDocument<...>`: a full Mongoose document (with `.save()`, `._id`, etc.), what queries return.

## `toPublicUser(user)`

Builds the response object **field by field**. Safer than returning the document and hiding fields:
if someone adds a sensitive field to the schema later, it does not leak automatically. `_id`
(an ObjectId) becomes a string `id`; dates become ISO strings, which is what JSON sends anyway.

## What would break if we removed…

| Part | Effect |
|---|---|
| `unique: true` on email | parallel sign-ups could create two accounts with one email |
| `lowercase: true` | `Alice@x.com` and `alice@x.com` would be different accounts |
| `select: false` | a careless `res.json(user)` would leak the password hash |
| the TTL index | abandoned sign-ups would hold usernames forever |

---

## Updated in M2: profile, privacy, friends, search

### New fields
| Field | Why |
|---|---|
| `bio` (≤ 160, default `''`) | short profile text; trimmed |
| `avatarPublicId` (default `null`) | the Cloudinary id, **not a URL**: URLs are built per size when sending (see `services/media`) |
| `privacy` (`public` \| `friends`) | who sees bio, friend count and friend list |
| `friends: ObjectId[]` | ids of friends, stored on **both** users (ADR 0025), capped by `MAX_FRIENDS = 1000` |
| `searchTerms: string[]` (`select: false`) | lowercase name words + username, for prefix search |

### Why cap friends at 1,000?
A MongoDB document can be at most 16 MB. In BSON each array element costs ~17 bytes (type byte,
the index as a string key like `"523"`, 12-byte ObjectId), so 1,000 friends ≈ 17 kB. Loading the
user stays cheap, and the array can be used directly in `{ author: { $in: friends } }` for the feed (M3).

### Multikey indexes
An index on an **array** field indexes every element separately. So `{ searchTerms: 1 }` lets
`{ searchTerms: /^zel/ }` find a user whose name is "Asha Zelinski" through the word "zelinski",
and `{ friends: 1 }` answers "who has X as a friend?".

### Why an anchored regex can use the index
`/^zel/` means "starts with zel": all matches sit next to each other in the sorted index (from
`zel` up to `zem`), so MongoDB scans just that range. `/zel/` (no `^`) could be anywhere in the
string and forces a scan of every entry. Case-insensitive regex (`/i`) also can't use the index
well, which is why terms are stored **lowercase** and the query is lowercased.

### `buildSearchTerms(name, username)`
Lowercase, split on whitespace, drop empty strings, add username, de-duplicate with a `Set`.
`"  Asha  Verma "`, `"asha"` → `["asha", "verma"]`.

### The `pre('save')` hook
Mongoose middleware that runs before every `.save()`. It recomputes `searchTerms` only when `name`
or `username` changed (`isModified`). `function () {}` (not an arrow) because Mongoose sets `this`
to the document. Catch: `updateOne()` does **not** run save hooks, so name/username must only be
changed through `.save()`, which `users.updateMe` does.

*Remove the hook and:* renamed users are not findable by their new name.

### `toPublicUser(user, images)` and `toUserSummary(user, images)`
- `PublicUser` is **my own account** (includes email, privacy).
- `UserSummary` is what **anyone** may see: id, name, username, avatar.
Both are built field by field (an allow-list), so a field added later never leaks by accident.
`images` is passed in to turn `avatarPublicId` into URLs. `toUserSummary` accepts lean objects
(plain JS objects from `.lean()`) as well as full documents.

### `SUMMARY_FIELDS = 'name username avatarPublicId'`
Used with `.select()` so list queries don't load the whole `friends` array of every user.

## Updated in M5: `lastSeenAt`
A `Date` (default `null`) set when the user's **last** open connection closes. Friends see it as
"last seen 5 minutes ago" when the user is offline. It is written once per going-offline, not on
every request, so it costs almost nothing. `null` means "never connected since M5". Live
online/offline state is NOT stored here: it lives in the presence store (memory now, Redis in M7),
because a crash would leave a stored "online: true" wrong forever.

What would break if removed: offline friends would show no "last seen".
