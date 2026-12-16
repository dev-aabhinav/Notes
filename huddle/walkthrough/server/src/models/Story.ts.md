# `server/src/models/Story.ts`: 24-hour stories

## What this file is for
`{ author, imagePublicId, caption (≤ 200), viewers[], expiresAt, createdAt }`.

**Hostel analogy.** A photo pinned on the board with "remove after 24 h" written on it. The warden
stops showing it at exactly 24 h (query filter), and on rounds every 10 minutes takes down expired
photos **and** throws away the print at the studio (sweeper). If the warden is away for six hours,
the cleaner removes old pins anyway, but can't call the studio (TTL safety net).

## Concepts first used here

### TTL with `expireAfterSeconds` > 0
`storySchema.index({ expiresAt: 1 }, { expireAfterSeconds: 21600 })`: MongoDB deletes a story
6 hours **after** `expiresAt`. In M1 TTL indexes used `0` (delete at that time). Here the delay is
deliberate: a TTL deletion is silent, and our code would never learn which Cloudinary images to
delete. So the sweeper (in `services/stories.ts`) deletes first, with the images, and the TTL is
only a backstop (ADR 0027).

### Why viewers is an array here (but likes aren't)
Only friends can see a story, and friends are capped at 1,000, and the story lives 24 hours. So the
array has a hard bound. Bounded → array is fine; unbounded → separate collection. That's the rule.

### `{ author: 1, expiresAt: 1 }`
The tray query: "stories by these authors with `expiresAt > now`". Equality on author, range on
expiresAt: equality fields first, range last, is the standard compound-index order (ESR rule:
Equality, Sort, Range).
