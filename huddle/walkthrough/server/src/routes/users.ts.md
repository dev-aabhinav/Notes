# `server/src/routes/users.ts`: `/api/users` routes

## What this file is for

Maps six HTTP requests to user-service calls: validate input with Zod, call the service, send JSON.
No business logic here (same rule as `routes/auth.ts`).

**Hostel analogy.** The counter window: takes your form, checks it's filled in (Zod), passes it to
the clerk (service), hands back the answer.

## Concepts first used here

### Route order matters
Express tries routes **in the order they're registered**. `/search` and `/me` are registered
before `/:username`. Otherwise `GET /api/users/search` would match `/:username` with
`username = "search"`. Note `search` is a valid username (3–20 of `a-z0-9_`), so a user called
`search` can't have their profile reached at `/api/users/search`. Accepted: it's one reserved word
(`me` is 2 letters, below the minimum, so it can't clash).

### Router-level auth (in `app.ts`, not here)
`app.use('/api/users', requireAuth(...), userLimits.api, router)`: every route in this file needs
a login without repeating it six times. Forgetting it on one new route is impossible.

### HTTP verbs used
- `PATCH /me`: partial update ("change these fields").
- `PUT /me/avatar`: replace the whole avatar; doing it twice leaves the same end state.
- `DELETE /me/avatar`: remove. Returns `200 { user }` (not 204) so the client gets the updated account in one round trip.

### `req.file!`
The `!` (non-null assertion) tells TypeScript "this isn't undefined". Safe here only because
`singleImage`'s `checkType` already threw if there was no file. Comment in the code says so.

## Routes
| Route | Middleware chain | Service |
|---|---|---|
| `GET /search` | `searchQuery.parse(req.query)` | `users.search` |
| `PATCH /me` | `updateProfileSchema.parse(req.body)` | `users.updateMe` |
| `PUT /me/avatar` | `limits.uploads` → multer → type check | `users.setAvatar` |
| `DELETE /me/avatar` | none | `users.removeAvatar` |
| `GET /:username` | `usernameParams` | `users.getProfile` |
| `GET /:username/friends` | `usernameParams`, `paginationQuery` | `friends.listOf` |

`authUserId(req)` (from `requireAuth.ts`) returns the id the access token proved.

---

## Updated in M3
`GET /:username/posts` (pagination) → `posts.listByUser`, same privacy rule as the friend list
(`403 PROFILE_PRIVATE`). The router now also receives the post service.
