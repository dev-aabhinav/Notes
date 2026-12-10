# `web/components/SiteHeader.tsx`

## What this file is for (plain English first)
The sign over the cinema door, on every page: the logo (the way home), a
Studio link, and either "Log in / Sign up" or "@yourhandle · Log out".

## Concepts introduced here
- **Reading shared state** with `useSession()` (see `lib/session.tsx.md`).
- **`usePathname`** to highlight the current section, with
  `aria-current="page"` so screen readers announce it too.
- **Sticky header** (`sticky top-0`) with a translucent blurred background.
- **Responsive hiding** (`hidden sm:inline`): the Home link is hidden on
  phones, where the logo already goes home, so the bar fits on one line.

## Block by block
- `nav(href, label, extra)`: a link that is bold when active. `/` is
  active only on exactly `/`; others by prefix (`/studio/videos/...` keeps
  Studio active).
- Right side: a small skeleton while `me === undefined` (no flash of the
  wrong buttons), the logged-out links, or the handle (truncated) and a Log
  out button that calls `logout()` then goes home.

## Problems hit
On an iPhone 13 the bar first wrapped to two lines. Hiding "Home" below
the `sm` breakpoint fixed it (57 px tall). On a 320 px iPhone SE it still
wraps (89 px) without sideways scrolling: accepted.

## What would break if removed
No navigation, no visible login state, no way to log out.

## M8 changes
- A "System" link in the navigation (public, shown to everyone), marked
  current on `/system`.
