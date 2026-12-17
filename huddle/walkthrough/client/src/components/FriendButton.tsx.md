# `client/src/components/FriendButton.tsx`: the right action for each relationship

## What it does
On a profile, shows the button(s) that match `relationship` from `GET /api/users/:username`:

| relationship | shows | calls |
| --- | --- | --- |
| `self` | nothing | |
| `none` | Add friend | `POST /friends/requests {username}` |
| `request_sent` | Cancel request | `DELETE /friends/requests/:id` |
| `request_received` | Accept, Decline | `POST .../:id/accept`, `.../:id/reject` |
| `friends` | Friends ✓ · Unfriend (with confirm) | `DELETE /friends/:userId` |

## Concepts first used here

### Server decides, client displays
The client never works out the relationship itself; the server sends it. One source of truth, and
the client can't show "Accept" for a request that doesn't exist.

### Exhaustive `switch` over a union
`relationship` is a union type. If the server adds a new value and `types.ts` is updated, TypeScript
points at places that don't handle it.

### Combining mutation states
Five mutation hooks; `busy` = any is loading (disables all buttons, so no double clicks), `error` =
the first one with an error.

## After a click
No manual state change here: each mutation invalidates `FRIENDSHIP_TAGS`, including `Profile`, so
the profile refetches and the new `relationship` re-renders the right button. Tested: Accept →
"Unfriend" appears and the request id sent was `r1`.

`requestId!`: present whenever relationship is `request_sent`/`request_received` (API contract).

*Remove `disabled={busy}` and:* a double click sends two requests (the second gets a 409/404 and
shows a confusing error).
