# `server/src/routes/friends.ts`: `/api/friends` routes

## What this file is for

Nine routes for the friend system, each: parse → service → respond. Login and the per-user rate
limit are applied to the whole router in `app.ts`.

## Concepts first used here

### Choosing status codes
- `201 Created` when `POST /requests` created a request; `200 OK` when it instead made you friends
  immediately (nothing was created). The body's `status: 'pending' | 'friends'` says which.
- `204 No Content` for reject, cancel and unfriend: success, nothing useful to return.
- `404` (not `403`) for someone else's request: we don't confirm it exists.

### Resource-style URLs
Requests are a resource: `POST /requests` creates, `DELETE /requests/:id` cancels,
`POST /requests/:id/accept` and `/reject` are actions on it (verbs that don't map to plain CRUD are
commonly modelled as sub-resource POSTs). Unfriend is `DELETE /friends/:userId`: removing a friend
from my list.

## Routes
| Route | Validation | Service | Success |
|---|---|---|---|
| `GET /` | `paginationQuery` | `listMine` | 200 page |
| `GET /suggestions` | | `suggestions` | 200 |
| `GET /requests/incoming` | | `incoming` | 200 |
| `GET /requests/outgoing` | | `outgoing` | 200 |
| `POST /requests` | `sendRequestSchema` (username) | `send` | 201 / 200 |
| `POST /requests/:id/accept` | `idParams` | `accept` | 200 |
| `POST /requests/:id/reject` | `idParams` | `reject` | 204 |
| `DELETE /requests/:id` | `idParams` | `cancel` | 204 |
| `DELETE /:userId` | `userIdParams` | `unfriend` | 204 |

Order: `/suggestions` and `/requests/...` come before `DELETE /:userId`; they don't clash anyway
because methods differ or the path has more segments, but keeping fixed paths first is the habit.

Why send a request by **username** and not id? The UI has the username from search or a profile
URL; ids appear only after a request exists.
