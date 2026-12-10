# `web/app/studio/page.tsx`

## What this file is for
The `/studio` page decides what to show from who is logged in:

```mermaid
flowchart TD
    L[load /api/me] -->|401| A[Log in / sign up links]
    L -->|200, canUpload false| R[RedeemInvite]
    L -->|200, canUpload true| U[UploadStudio]
    L -->|other error / loading| W[Loading...]
```

## Details
- `"use client"`: it fetches `/api/me` from the browser, which sends the
  session cookie. (Fetching on the server would need forwarding the cookie;
  doing it client-side is simpler for a page that is interactive anyway.)
- State `me`: `null` = loading, `"anonymous"` = got 401, or the `Me` object.
  A union type with a sentinel string keeps the three cases explicit.
- **`useCallback(fn, [])`**: returns the same function object on every
  render. `load` is used both as the effect (`useEffect(load, [load])`) and as
  the `onRedeemed` callback; a stable identity stops the effect from
  re-running on every render.
- The account line shows email and channel handle so you always know which
  account you are uploading as.

## M6 changes
- Reads the user from `useSession()` instead of fetching `/api/me` itself;
  invite redemption calls `refresh()`.
- Two sections: "Upload a video" (the uploader, or invite redemption) and
  "Your videos" (`StudioVideoList`). An `uploads` counter is bumped by
  `onUploaded` and passed as `refreshKey`, so the list fetches again when an
  upload finishes.

## M7 changes
- Adds an **Analytics** link to `/studio/analytics`.
