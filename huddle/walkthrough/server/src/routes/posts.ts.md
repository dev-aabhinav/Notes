# `server/src/routes/posts.ts`: `/api/posts`

| Route | Middleware | Service | Status |
|---|---|---|---|
| `GET /feed` | pagination | `feed` | 200 |
| `POST /` | `limits.uploads`, `optionalImages('images', 4, jpeg/png/webp/gif)` | `create` | 201 |
| `GET /:id` | id | `get` | 200 |
| `DELETE /:id` | id | `remove` | 204 |
| `PUT /:id/like` / `DELETE /:id/like` | id | `like` / `unlike` | 200 |
| `GET /:id/comments` | id, pagination | `comments` | 200 |
| `POST /:id/comments` | id, body | `addComment` | 201 |
| `DELETE /:id/comments/:commentId` | both ids | `removeComment` | 204 |

## Points worth knowing
- **`/feed` before `/:id`**: otherwise "feed" would be parsed as an id (and fail the ObjectId
  check with a 400).
- **One endpoint, two body formats.** `POST /` accepts JSON `{ text }` or multipart (text field +
  files). multer only acts on multipart, so JSON passes through untouched and `req.files` is empty.
- **`req.body ?? {}`**: Express 5 leaves `req.body` undefined when a request has no body at all.
  Without the fallback, Zod would answer a confusing "expected object" error; with it, an empty
  request gets the clear `400 POST_EMPTY`.
- **GIF allowed for posts, not avatars**: an animated avatar in every list is distracting; in a post it's content.
- **Posts share the upload limiter** (20 per 15 min) even when text-only: simpler, and 20 posts in
  15 minutes is already spam territory.
