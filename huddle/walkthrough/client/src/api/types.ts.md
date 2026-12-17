# `client/src/api/types.ts`: shapes of the API's JSON

## What this file is for
TypeScript interfaces for every response body the client uses, mirroring `docs/API.md`. Endpoints
use them as generics (`build.query<ProfileResponse, string>`), so components get autocomplete and
type errors when they read a field that doesn't exist.

## Concepts first used here

### Types vanish at runtime
These interfaces are erased when TypeScript compiles. They're a **promise** about the server, not a
check. If the server changes a field, the client compiles fine and breaks at runtime. That's why
they're in one file (one place to update), and why the server side validates with Zod.
(A further step would be sharing one Zod schema package between server and client; not worth it
yet for this size.)

### Generics: `Page<T>`
`Page<Post>` and `Page<UserSummary>` are the same `{ items, nextCursor }` shape with different
items. Write the shape once.

### Optional vs `null`
`Profile.bio?: string` is **absent** when the profile is private (the server leaves the field out,
SECURITY.md). `avatar: AvatarUrls | null` is always present but may be `null`. Two different
meanings, two different types.

## Notable shapes
- `Account` (you) vs `UserSummary` (anyone else): email and privacy only exist on your own account.
- `Relationship` is a union of strings, so `FriendButton` can `switch` on it and TypeScript checks
  every case is handled.
- `Story.image: string | null`: null when Cloudinary is not configured on the server (tests).
- `ApiErrorBody`: every error is `{ error: { code, message, details? } }` (server `errors.ts`).

## Updated in M5
New types mirroring the server's views: `ChatMember`, `Chat`, `Message`, `NotificationType`,
`AppNotification` (named so it doesn't clash with the browser's built-in `Notification`).

## Updated in M6

`NotificationType` gains `call_missed`. New: `CallKind`, `CallStatus`, `CallEndReason`,
`CallRecord` (the server's `CallView`), `SignalData` (its candidate typed as the browser's
`RTCIceCandidateInit`) and `IceServersResponse`.
