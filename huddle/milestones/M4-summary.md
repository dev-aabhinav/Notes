# M4 summary: the web app (React + Redux Toolkit)

## What was built and why

| Built | Why |
|---|---|
| Redux store: `auth` slice (status, in-memory access token, user), `theme` slice, listener middleware for side effects | one place for session and UI state; reducers stay pure |
| RTK Query API layer: one `createApi`, endpoints injected per feature (auth, users, friends, posts, stories), tags for invalidation | caching, loading/error states and refetching without hand-written fetch code |
| `baseQueryWithReauth`: Bearer token from memory, on 401 one **shared** refresh then one retry; failed refresh → logged out | rotating refresh tokens must not be used twice (ADR 0028) |
| Start-up refresh (`SessionBootstrap`) + `'checking'` status + `RequireAuth`/`GuestOnly` guards | stay logged in across reloads without storing the token; no bounce to `/login` |
| Cursor-paginated lists as RTK Query infinite queries (feed, profile posts, friends, search, comments) | uses the server's `nextCursor` directly; all loaded pages cached together |
| Optimistic likes across every cached copy of a post, with rollback | the most frequent action feels instant |
| Pages: log in, sign up, verify code, forgot/reset password, feed (stories + composer + posts), post + comments, profile (privacy-aware, tabs), friends (requests, suggestions, sent, list), search, settings (avatar, profile, password, log out all, delete account), 404 | every M1–M3 feature usable from a browser |
| Story viewer: 5 s auto-advance, tap/keyboard navigation, seen rings, viewers for the owner | stories as people expect them |
| Dark mode: class on `<html>`, inline no-flash script, saved choice or OS preference | requested; no white flash |
| Responsive header (search drops to its own row on phones) | the first version broke on a phone-sized screen |
| Tests: 13 client tests with MSW (fake network) + Testing Library + user-event; strict "unhandled request = failure" | test the real store, router and refresh logic |
| Docs: ADR 0028, ARCHITECTURE v3 (web app diagram, refresh sequence), SECURITY v4, README, CREDITS | |

Checks: server 136 tests, client 13 tests, lint, format, typecheck, build. CI green on `1c24b64`.
No new endpoints; no new benchmark (nothing in M4 has a number worth claiming yet).

```mermaid
flowchart LR
  UI[Pages / components] -- hooks --> RTKQ[RTK Query cache]
  RTKQ --> BQ[baseQueryWithReauth]
  BQ -- "Bearer token" --> API[(API)]
  BQ -- "401 → one shared refresh" --> REF["POST /auth/refresh<br/>(httpOnly cookie)"]
  REF --> AUTH[auth slice]
  AUTH -. token .-> BQ
  M[mutation] -- "invalidates tags" --> RTKQ
  LIKE[setLike] -- "patch every cached copy, undo on error" --> RTKQ
```

## Key decisions and trade-offs

1. **Access token in memory + start-up refresh** (ADR 0011, 0028). Safer against XSS than
   `localStorage`. Cost: one request and a brief spinner on every page load, and one expected 401 in
   the console for anonymous visitors.
2. **Single-flight refresh.** A module-level promise acts as a mutex. Alternative (refresh per
   request) relies on the server's 10 s grace window. Alternative (timer before expiry) fails when
   tabs sleep.
3. **Tag invalidation by default, optimistic only for likes.** Invalidation is coarse (accepting a
   friend refetches up to six lists) but always correct. Optimistic updates are fast but each needs
   to know every cache holding the data.
4. **MSW over mocking hooks or `fetch`.** Exercises the real refresh, headers, retries and tag
   invalidation. Cost: handlers to maintain alongside the API.
5. **"Load more" buttons, not infinite scroll.** Simpler, keyboard-friendly, easy to test; infinite
   scroll can be layered on `fetchNextPage` later.
6. **Client-side guards are UX, not security.** Every rule is enforced by the server.

Bugs found and fixed in M4 (good interview material):
- Tailwind 4: `@apply btn` inside another class failed; reusable classes must be `@utility`
  (found by running the build, not by `tsc`).
- Settings "Saved." never appeared: a `key` on the form changed after saving and remounted it,
  discarding the mutation state. Fixed and covered by a test.
- Phone layout: search squeezed, logo hidden, "Log out" cut off. Fixed with `flex-wrap` and
  `order-last w-full`.
- MSW v3 renamed `onUnhandledRequest` to `onUnhandledFrame`; the old option was silently ignored.
  TypeScript caught it.
- An unused `VITE_API_BASE_URL` was left in `client/.env.example`; removed.

## How to run it

```bash
docker compose up -d --wait mongo redis
```
```bash
npm run dev:server
```
```bash
npm run dev:client
```
Open http://localhost:5173, sign up, and copy the 6-digit code from the API terminal (emails are
printed in development). Sign up a second user in a private window to try friend requests, likes and
stories. Image uploads need Cloudinary keys in `server/.env`; without them the API answers
"Image uploads are not set up on this server yet".

Tests and checks:
```bash
npm run lint && npm run format:check && npm run typecheck && npm test && npm run build
```

## 10 interview questions (with model answers)

1. **Where do you store the JWT in the browser, and how does the user stay logged in after a reload?**
   In memory only (a Redux slice). On load the app calls `POST /api/auth/refresh`; the httpOnly
   refresh cookie is sent automatically and the server returns a new access token. While that request
   is in flight the auth status is `'checking'` and protected routes show a spinner.

2. **Three requests get 401 at the same time. What happens?**
   Each calls `refreshSession()`. The first creates a promise and stores it in a module variable; the
   other two see it and await the same promise. One refresh request goes out; when it resolves, each
   original request retries once with the new token. A test asserts exactly one refresh call.

3. **Why does that matter with rotating refresh tokens?**
   Each refresh consumes the token and issues a new one. A second refresh with the same token looks
   like reuse; after 10 seconds the server revokes the whole session family. The mutex avoids relying
   on timing.

4. **How does RTK Query know to refresh the feed after you create a post?**
   `getFeed` provides the tag `Feed`; `createPost` invalidates `Feed`. RTK Query refetches every cached
   query holding an invalidated tag, including profile post lists tagged `Feed:user:<name>`.

5. **Walk me through your optimistic like.**
   In `onQueryStarted`, before awaiting the server, I patch every cached copy of the post (feed, each
   cached profile list via `selectCachedArgsForQuery`, the single-post cache) with Immer and keep the
   undo functions. On success I overwrite with the server's `{likeCount, likedByMe}`; on failure I
   run the undos. Tests hold the server response with a promise to prove the UI changed first, and
   check the rollback.

6. **How do you test a React app that talks to an API?**
   Render the real app (store, router, RTK Query) and fake only the network with Mock Service Worker.
   Tests find elements by role and label like a user would, and any request without a handler fails
   the test.

7. **Is `RequireAuth` a security feature?**
   No. Anyone can change client code. It only avoids rendering pages that would fail. Every API route
   checks the JWT, ownership and privacy on the server.

8. **How did you avoid the dark-mode flash?**
   A tiny inline script in `<head>` reads the saved theme (or the OS preference) and adds the `dark`
   class before the first paint; React loads later and keeps the store in sync. Trade-off: an inline
   script needs a hash if a strict Content-Security-Policy is added.

9. **Tell me about a bug you found in this milestone.**
   The settings page never showed "Saved.". I'd put a `key` built from the account fields on the form so
   it would reset when the account changed; saving changed the account, so React remounted the form and
   threw away the mutation's success state. I removed the key, set the form from the server's response,
   and added a regression test.

10. **What would you improve next on the frontend?**
    Real-time updates over Socket.IO instead of polling the friend-request badge (M5); a focus trap in
    the story dialog; alt text for post images; a fake-timer test for the story viewer; code-splitting
    routes once the bundle grows.

## 5 teach-back questions for you (answer in chat)

1. Explain, using the ID-card analogy, why the access token is in memory and what happens on a page
   reload step by step, including what the user sees.
2. Draw (or describe) what happens when the feed, suggestions and friend requests all get a 401
   together. Which line of code makes only one refresh happen, and why is no "real" lock needed?
3. What is the difference between invalidating a tag and calling `updateQueryData`? Give one place in
   Huddle where each is used and say why that choice was made there.
4. Why does the like test need a "gate" promise, and what would it prove if it used `getBy` immediately
   without holding the response?
5. The settings page bug: what does changing a component's `key` do to its state, and why did that hide
   the "Saved." message?
