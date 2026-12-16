# `server/src/schemas/users.ts`: validation for users and friends routes

## What this file is for

Zod schemas for query strings, URL parameters and bodies of `/api/users` and `/api/friends`.

**Hostel analogy.** The form-checking desk: it checks the form is filled in correctly before the
clerk touches the records.

## Block by block

### `objectIdField`
`/^[0-9a-f]{24}$/i`: a MongoDB id is 12 bytes = 24 hex characters. Checked up front because
`FriendRequest.findOne({ _id: 'abc' })` makes Mongoose throw a `CastError`, which would become a
500. Now it's a clean `400 VALIDATION_FAILED` (tested: `/requests/not-an-id/accept` → 400).

### `paginationQuery`
```ts
limit: z.coerce.number().int().min(1).max(50).default(20),
cursor: z.string().max(500).optional(),
```
- Query string values are always strings; `z.coerce.number()` turns `"20"` into `20`.
- Max 50 stops `?limit=1000000`, which would load a million rows.
- Cursor length capped so nobody sends a 1 MB cursor.

### `searchQuery = paginationQuery.extend({ q })`
`.extend` = same fields plus more. `q` is trimmed, lowercased (to match the lowercase
`searchTerms`), 1–30 characters.

### `usernameParams`, `idParams`, `userIdParams`
Reuse `usernameField` from `schemas/auth.ts`, so the rules match sign-up exactly.

### `updateProfileSchema`
```ts
z.object({ name, username, bio, privacy }).partial().refine((b) => Object.keys(b).length > 0, ...)
```
- `.partial()` makes every field optional: PATCH = "change only what I send".
- `.refine` rejects `{}`: sending nothing is a client bug.
- Unknown keys (`email`, `friends`, `emailVerified`) are **stripped** by Zod's default
  behaviour. That's the mass-assignment defence (tested: sending `email` and `friends` changes
  neither).

### `UpdateProfileInput = z.infer<...>`
The TypeScript type derived from the schema, so the service's parameter type can't drift from the
validation.
