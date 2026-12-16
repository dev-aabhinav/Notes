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
