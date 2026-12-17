# `client/src/App.test.tsx`: tests of the whole app

> Rewritten in M4. The M0 placeholder test (checking "API: up") was removed with the placeholder page.

## What this file is for
Renders the real app (real store, real router, real RTK Query) at a URL and drives it like a user.
Only the network is fake (MSW, see `test/server.ts`).

## Concepts first used here

### Testing Library's philosophy
Find elements the way a user (or screen reader) does: by **role and accessible name**
(`getByRole('button', { name: 'Log in' })`) or label (`getByLabelText('Email')`), not by CSS class.
If a test can't find the button by its name, a blind user can't either. Tests survive restyling.

### `getBy` vs `findBy` vs `queryBy`
- `getBy...`: must be there **now**, throws otherwise.
- `findBy...`: waits (polls, default 1 s) until it appears; returns a promise. Used after anything
  async (network, navigation).
- `queryBy...`: returns `null` instead of throwing (for "is NOT there" checks).

### user-event
`userEvent.setup()` then `await user.type(...)`, `await user.click(...)`: simulates real key presses
and pointer events (focus, keydown, input, keyup), closer to a real user than firing one synthetic
`change` event.

### `within`
Limits queries to one element: `within(post).getByRole('button', { name: /Like/ })` finds the like
button of that post, not another one.

### Holding a response with a promise ("gate")
```ts
let release!: () => void;
const gate = new Promise<void>((r) => (release = r));
http.put('*/api/posts/p1/like', async () => { await gate; return HttpResponse.json(...) });
```
The fake server doesn't answer until the test calls `release()`. That's how the test proves the UI
changed **before** the server answered (the optimistic update). `!` on `release` tells TypeScript
"assigned later, trust me".

## What is tested
| Test | Proves |
| --- | --- |
| visitor to `/friends` → `/login` → back to `/friends` after login | `RequireAuth` redirect and `state.from` |
| wrong credentials | server message shown in a `role="alert"` |
| `EMAIL_NOT_VERIFIED` | redirect to `/verify?email=...` with the field prefilled |
| logged-in reload | start-up refresh keeps you logged in; feed renders |
| like before server answers | optimistic update |
| like refused | rollback to 0 and not pressed |
| composer | disabled when empty, trims text, clears after posting, new post appears (tag invalidation refetches the feed) |
| dark mode | `<html class="dark">` and `localStorage` both change, and back |
| friend button | Accept sends the right request id; button becomes Unfriend |
| settings | only changed fields are sent; "Saved." appears (regression for the bug found in manual testing) |

## Bug this suite would have caught
The "Saved." message never appeared because the profile form remounted after saving. The settings
test now fails if that comes back.
