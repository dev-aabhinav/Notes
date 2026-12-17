# `client/src/pages/CallsPage.tsx`: call history

## What this file is for
`/calls`: my calls, newest first, with arrows for direction (↗ outgoing, ↙ incoming), duration
for answered calls, "Missed video call" in red, the time, and call-back buttons.

## Concepts
- **`describe(call)`** turns status + direction into the text: `ended` → duration from
  `endedAt − answeredAt`; `missed`/`busy` → "no answer" for me as caller, "Missed … call" (red)
  for me as callee; `declined`; anything else → "in progress".
- **Infinite query** (`useGetCallsInfiniteQuery`) with a Load more button, same pattern as the
  feed and notifications. The list refreshes after each call because the call manager
  invalidates the `Calls` tag.
- **Deleted users**: `peer` is `null` → "Deleted user", no profile link and no call button.
- **`<time dateTime=...>`**: machine-readable time next to the human "5m ago".

## What would break if removed
- The `missed` styling: missed calls would look like any other row.
