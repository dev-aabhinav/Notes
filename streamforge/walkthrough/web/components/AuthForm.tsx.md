# `web/components/AuthForm.tsx`

## What this file is for
One form component for both login and signup (`mode` prop); signup shows an
extra "Channel handle" field.

## React concepts introduced here
- **`"use client"`**: this component runs in the browser (it has state and
  event handlers). Without it, Next.js treats it as a Server Component and
  refuses hooks like `useState`.
- **Component**: a function that returns JSX (HTML-like syntax that compiles
  to JavaScript). `({ mode }: { mode: "login" | "signup" })` destructures the
  **props** and types them.
- **`useState`**: `const [email, setEmail] = useState("")` keeps a value
  between renders; calling `setEmail` re-renders the component.
- **Controlled inputs**: `value={email} onChange={(e) => setEmail(e.target.value)}`:
  React state is the single source of truth for the field.
- **`useRouter`** (`next/navigation`): programmatic navigation.

## `submit`, line by line
- `e.preventDefault()`: stop the browser's native form submit (a full page
  load to the same URL).
- `setBusy(true)` disables the button: no double submits.
- `api("/auth/" + mode, {method: "POST", body})`.
- Success: the API set the session cookie. `router.push("/studio")` then
  `router.refresh()` (re-fetch server-rendered parts with the new cookie).
- `ApiError` → show the server's message (e.g. "an account with this email
  already exists"); anything else → "Network error".
- `finally` re-enables the button whatever happened.

## HTML validation attributes
`type="email"`, `required`, `minLength={10}`, `pattern="[a-zA-Z0-9_]{3,30}"`:
the browser refuses to submit invalid values and explains why. Same rules as
the server (which re-checks). `role="alert"` makes screen readers announce
the error.

## M6 changes
After a successful login or signup it calls `await refresh()` from the
session context before navigating to `/studio`, so the header shows the
user immediately. (Before, `router.refresh()` re-rendered server
components, which did not help a client-side header.)
