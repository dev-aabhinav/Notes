# `server/src/routes/stories.ts`: `/api/stories`

| Route | Middleware | Service | Status |
|---|---|---|---|
| `GET /` | | `tray` | 200 |
| `POST /` | `limits.uploads`, `singleImage('image', jpeg/png/webp)` | `create` | 201 |
| `POST /:id/view` | id | `markSeen` | 204 |
| `GET /:id/viewers` | id | `viewers` | 200 |
| `DELETE /:id` | id | `remove` | 204 |

## Why "mark as seen" is POST, not GET
GET must be **safe**: it must not change anything, because browsers, link previewers and caches
may send GETs on their own (prefetching). If viewing were a GET, a prefetch would mark stories seen
that nobody looked at. Anything that changes state is POST/PUT/PATCH/DELETE.
