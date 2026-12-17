# `client/src/test/server.ts`: the fake API for tests (MSW)

## What this file is for
Default fake responses for the endpoints most pages call, plus test data (`me`, `session`,
`makePost`) and a `loggedIn()` helper.

## Concepts first used here

### Mock Service Worker (MSW)
MSW intercepts requests **at the network layer** (in Node it patches `fetch`/`http`). The app's real
code runs unchanged: RTK Query, `baseQueryWithReauth`, headers, retries. Only the server is fake.
Compare with mocking `fetch` or mocking the RTK hooks: those skip the very code we most want to test
(the refresh logic, tag invalidation).

Hostel analogy: instead of replacing the intercom in your room with a toy, you put a trained friend
in the office who answers the real intercom with scripted replies.

### Handlers
`http.get('*/api/posts/feed', () => HttpResponse.json(...))`. `*` matches any origin, so the same
handlers work whatever URL jsdom uses. A test overrides any handler with `server.use(...)`; the most
recently added handler wins, and `resetHandlers()` removes overrides after each test.

## Block by block
- `me`, `session`: one fixed user (Asha) and token.
- `makePost(overrides)`: a post by Ravi; tests change only what they need.
- Default handlers: refresh **401** (nobody logged in), a feed with one post, empty stories,
  requests, suggestions and friends; enough for the Layout and Feed page to render.
- `loggedIn()`: makes the start-up refresh return the session.

## Updated in M5
Default MSW handlers for `GET */api/chats` (empty list) and `GET */api/notifications/unread-count`
(`{ count: 0 }`), because the layout now loads both on every page. Without them every existing
page test would fail on "unhandled request" (`onUnhandledFrame: 'error'`).
