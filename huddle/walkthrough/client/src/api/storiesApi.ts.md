# `client/src/api/storiesApi.ts`: story tray and viewer

## What this file is for
Endpoints for `/api/stories/*`: the tray, posting, marking seen, the viewer list, deleting.

## Concepts first used here

### `updateQueryData` (editing the cache by hand)
`storiesApi.util.updateQueryData('getStoryTray', undefined, (draft) => {...})` edits the cached
tray with Immer, just like a reducer. No request is made.

## Block by block
- `createStory`: FormData with `caption` and `image` (single file, field `image`).
- `markStorySeen`: after the POST, set `story.seen = true` and recompute `group.allSeen` in the cache
  **instead of invalidating `Stories`**. Invalidating would refetch the tray while the viewer is
  open, the groups could re-sort (unseen first), and the viewer would jump to someone else.
  `.catch(() => undefined)`: marking seen is best effort; if it fails, we still mark locally.
- `getStoryViewers`: only the owner can call it (server returns 403 otherwise); not cached by tag.
- `deleteStory`: invalidates `Stories`.

*Invalidate instead of patching in `markStorySeen` and:* the tray reorders mid-viewing.
