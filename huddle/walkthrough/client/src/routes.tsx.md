# `client/src/routes.tsx`: the route table

## What this file is for
Every URL in the app and which guard and layout wraps it. Exported as data, so tests mount it in a
memory router and `main.tsx` in a browser router.

## Concepts first used here

### Data router and nested routes (React Router v8)
A route without a `path` but with an `element` is a **layout route**: it renders something (a guard,
a header) and an `<Outlet />` where the matched child appears. Nesting composes them:

```mermaid
flowchart TB
    R[routes] --> G["GuestOnly (logged in → /)"] --> AL1[AuthLayout] --> L["/login /signup /forgot-password"]
    R --> AL2["AuthLayout (any state)"] --> V["/verify /reset-password"]
    R --> RA["RequireAuth (anonymous → /login)"] --> LY["Layout (header)"] --> P["/ /friends /search /u/:username /posts/:id /settings *"]
```

### Route params
`/u/:username` matches `/u/asha`; the page reads it with `useParams()`.

### Catch-all `*`
Placed **inside** `RequireAuth` + `Layout`, so an unknown URL shows "Page not found" with the normal
header for logged-in users (anonymous users are sent to `/login` first).

## Why `/verify` and `/reset-password` are outside `GuestOnly`
A code from an email can be typed in any state; a logged-in user resetting a password on a shared
computer shouldn't be bounced away.

## Why this file is separate from `App.tsx`
The `react-refresh/only-export-components` lint rule: a file exporting components *and* data
breaks Vite's hot reload for that file. `routes` is data.

## Updated in M5
New protected routes inside the logged-in layout: `/chats`, `/chats/:id` (both `ChatsPage`) and
`/notifications`.

## Updated in M6

New logged-in route `/calls` → `CallsPage`.
