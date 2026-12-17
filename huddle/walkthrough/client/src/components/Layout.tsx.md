# `client/src/components/Layout.tsx`: the header around every page

## What it does
`Layout` is the frame for logged-in pages: logo, search, nav (Feed, Friends with a badge, theme,
your avatar, settings, log out) and an `<Outlet />` for the page. `AuthLayout` is the centered card
for login/sign-up.

## Concepts first used here

### `NavLink`
Like `Link`, but gives `className` a function receiving `{ isActive }`, so the current page's link
is highlighted. `end` on `/` means "active only on exactly `/`", otherwise every URL would start with
`/` and Feed would always look active.

### Controlled input
`value={query}` + `onChange={(e) => setQuery(e.target.value)}`: React state is the single source of
truth for the input's text.

### Polling
`useGetIncomingRequestsQuery(undefined, { pollingInterval: 60_000 })` refetches every 60 seconds
while the header is mounted, so the red badge appears without reload. A stop-gap: in M5 the server
will **push** a notification over Socket.IO instead (the intercom instead of checking the office
noticeboard every minute).

### Responsive layout with Tailwind breakpoints
Classes without a prefix apply to phones; `sm:` applies from 640 px up (mobile-first).
- The header row is `flex-wrap`. The search form is `order-last w-full` on phones → it drops to its
  own full-width second row; `sm:order-none sm:flex-1` puts it back inline on wider screens.
- The "Huddle" word is `hidden sm:inline`; Settings is an icon with `aria-label`.
- This came from a real bug: on an iPhone-sized screen the first version squeezed the search box,
  hid the logo and cut off "Log out". Checked afterwards with a phone emulation: no horizontal scroll.

## Block by block
- `user!`: the `!` asserts non-null. Safe because `Layout` only renders inside `RequireAuth`, which
  requires `authenticated` (a user is always set with the token).
- `onSearch`: `preventDefault()` stops the browser's full-page form submit; trims; navigates to
  `/search?q=...` with `encodeURIComponent` so `&` or `#` in the query can't break the URL.
- `role="search"` + a visually hidden `<label>`: the input has a name for screen readers.
- Badge `aria-label="3 pending requests"`: "3" alone is meaningless when read out.
- Log out: `logout()` → the mutation clears the session and cache → `RequireAuth` redirects.

*Remove `end` from the Feed link and:* Feed is highlighted on every page.

## Updated in M5: live badges, Chats and Notifications
- **Polling removed.** M4 refetched incoming friend requests every 60 s. Now `friends:changed`,
  `notification:new` and `message:new` update or invalidate these caches the moment something
  happens, so the badges are instant and idle tabs send no requests.
- **New nav items**: Chats (badge = number of chats with unread messages among those loaded, i.e.
  the 20 most recent) and a bell for Notifications (badge = unread count from the server).
- **`Badge`** component: hidden at 0, "99+" above 99, and an `aria-label` like
  "3 unread notifications" so screen readers hear the meaning, not just "3".
- **Mobile**: under the `sm` breakpoint the nav shows emoji icons (🏠 💬 👥) instead of words to fit;
  each link has an `aria-label`, and the emoji are `aria-hidden`.

## Updated in M6

Renders `<CallOverlay />` after `<main>`, so an incoming call shows on every page.
