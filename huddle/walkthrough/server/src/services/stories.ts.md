# `server/src/services/stories.ts`: stories, the tray, views, and the sweeper

## What this file is for
Create, list (the "tray"), mark seen, list viewers, delete; plus `sweepExpiredStories` and
`startStorySweeper`, which delete expired stories with their images (ADR 0027).

## Concepts first used here

### Claim-then-act (idempotent background jobs across instances)
In M7 there will be two server instances, each running the sweeper. Both might find the same
expired story. Each story is **claimed** with `findOneAndDelete({ _id, expiresAt <= now })`: an
atomic step that only one caller can win (the loser gets `null` and skips). Only the winner deletes
the image. Tested: two sweeps in parallel → every image destroyed exactly once.

Without the claim, two instances could both delete the image (harmless here) or, in jobs that
send emails or charge money, do the work twice (harmful). The pattern matters more than this use.

### `setInterval` + `unref()`
`setInterval` runs a function every N ms. `unref()` tells Node "this timer alone shouldn't keep
the process alive", so shutdown isn't blocked by it. `startStorySweeper` returns a stop function
that `server.ts` calls on SIGTERM.

### Batching (`SWEEP_BATCH = 100`)
Load 100 expired ids at a time, process them, repeat until a batch comes back short. Never loads
an unbounded list into memory.

### `for (;;)`
An infinite loop, left with `return` when the last batch was short.

### A `Map` to group
The tray query returns stories sorted oldest first; a `Map<authorId, group>` collects them per
person while keeping insertion order. Then sort groups: mine first, then those with something
unseen, then by latest story.

### Sorting with `||`
```ts
Number(b.key === myId) - Number(a.key === myId) || Number(a.allSeen) - Number(b.allSeen) || b.latest - a.latest
```
Each comparison returns 0 on a tie, and `||` moves to the next one. Booleans become 0/1 to subtract.

## Block by block
- **`canSeeStoriesOf`**: me or a friend. Stories ignore the profile's public/friends setting:
  they're friends-only always (like Instagram's close-friends default). A deliberate product choice.
- **`create`**: media required; at most 20 live stories (`409 STORY_LIMIT`, cost control);
  upload; `expiresAt = now + 24 h`.
- **`tray`**: live stories of me and friends; `seen` per story; `viewCount` only on mine (others
  can't see my view counts; spread of `{}` again).
- **`markSeen`**: `$addToSet` my id (idempotent); viewing my own story records nothing.
- **`viewers`**: author in the filter, so only the author can ask; anyone else → 404.
- **`remove`**: author in the filter; image best effort.

## What would break if removed
- `expiresAt: { $gt: new Date() }` in reads: expired stories would show for up to 10 minutes
  (sweeper interval) or 6 hours (TTL).
- The claim: parallel sweepers double-process.
