# M3 summary: feed and stories

## What was built and why

| Built | Why |
|---|---|
| `Post` (text ≤ 2,000, ≤ 4 images, like and comment counters) with index `{author, createdAt, _id}` | the core content; the index serves the feed |
| Feed: my + friends' posts, newest first, `(createdAt, _id)` cursor | fan-out on read (ADR 0026); exact pagination even when timestamps collide |
| Profile posts with the M2 privacy rule; hidden posts answer 404 | one visibility rule everywhere |
| Multipart post creation with 0–4 images; rollback of uploaded images if any upload or the save fails | no half-created posts, no orphaned files |
| `Like` collection with unique `{post, user}` + counter; PUT/DELETE idempotent | double-taps and races count once |
| `Comment` collection, oldest first, counter; delete by comment author or post author | conversations under posts with moderation |
| `Story` (24 h, friends-only, viewers, caption), the tray (mine, unseen, seen), view tracking, viewers list | stories |
| Expiry: query filter + sweeper (claim-then-delete) + TTL 6 h later (ADR 0027) | exact expiry and no leaked Cloudinary images, safe with several instances |
| Account deletion removes posts, likes, comments, stories, images and fixes counters | no orphans, no wrong counts |
| `bench/feed-query-plan.mts`: `explain` shows `SORT_MERGE > IXSCAN`, 21 docs read for 21 returned | the index claim is checked, not assumed |
| CI images moved to the ECR mirror after Docker Hub 429s | reliable CI |
| 15 new endpoints (posts 9, stories 5, profile posts 1; the official count is generated in M7); 136 server tests; ADRs 0026–0027 | |

CI: green on `fea3b0c`.

```mermaid
flowchart LR
  F[GET /api/posts/feed] --> P[services/posts.ts]
  P -->|author $in me+friends| PI[(posts index author,createdAt,_id)]
  P -->|one $in query| L[(likes)]
  S[GET /api/stories] --> ST[services/stories.ts]
  ST -->|expiresAt > now| SD[(stories)]
  SW[sweeper every 10 min] -->|claim + delete| SD
  SW --> CL[Cloudinary destroy]
```

## Key decisions and trade-offs

1. **Fan-out on read** (ADR 0026): one indexed query per feed page; writes stay single. Cost
   grows with friend count, bounded at 1,000.
2. **Likes/comments as documents + counters**, not arrays: unbounded growth stays out of the post.
   Counter and document are two writes: can drift by one on a crash (accepted, documented).
3. **`_id` tiebreak in every time-ordered cursor**: correctness when timestamps collide.
4. **404 for invisible posts/stories, 403 for visible-but-forbidden actions** (deleting someone's
   comment you can see).
5. **Stories are friends-only regardless of profile privacy** (product decision).
6. **Story expiry in three layers** (filter, sweeper, delayed TTL): exactness, image cleanup,
   safety net. The sweeper claims each story atomically so multiple instances are safe.
7. **Caps for cost**: 4 images per post, 20 live stories, shared upload limit.
8. **Upload, then save, then roll back on failure**: the database never references missing images.

## How to run it

```bash
docker compose up -d --wait mongo redis
```

```bash
cp server/.env.example server/.env && npm run dev:server
```

Image posts and stories need the three `CLOUDINARY_*` values; text posts, likes and comments work
without them. Tests (136 server + 2 client):

```bash
npm test
```

Query-plan check:

```bash
npx tsx bench/feed-query-plan.mts
```

## 10 interview questions (with model answers)

**1. How is the feed built?**
On read: posts whose author is in [me + my friends], newest first, cursor-paginated. A compound
index on (author, createdAt, _id) lets MongoDB merge each author's sorted range without an
in-memory sort. I verified the plan with explain: SORT_MERGE over IXSCAN, 21 documents examined for
a 21-item page.

**2. Fan-out on read vs fan-out on write?**
On write, each new post is copied into every follower's feed: reads become a simple lookup, but one
post costs N writes and deletions touch N copies. On read, writes are cheap and reads do the merge.
With friends capped at 1,000 and an index-backed merge, on-read is simpler and enough. At huge
scale people mix them: on-write for normal accounts, on-read for celebrities.

**3. Why do you need `_id` in the cursor?**
Timestamps aren't unique. If seven posts share a millisecond and a page ends in the middle,
"older than T" skips the rest and "older or equal" repeats some. (createdAt, _id) is a total order,
so the cursor is an exact position. I have a test with seven identical timestamps.

**4. How do you stop a like from counting twice?**
Likes are documents with a unique (post, user) index. The service inserts first and only
increments likeCount if the insert succeeded; a duplicate-key error means "already liked" and
changes nothing. Unlike only decrements if deleteOne actually removed something. Five parallel
likes in a test give one document and a count of 1.

**5. Why store counters at all?**
Otherwise each post on a page needs a countDocuments for likes and for comments: 40 extra queries
for 20 posts. Counters make reads one query; the price is keeping them in step on writes, and a
possible off-by-one if the server dies between the two writes, which I accept for a display count.

**6. What is the N+1 problem and where did you avoid it?**
Loading a list, then doing one more query per item. For "did I like this post?" I do one query with
`$in` for the whole page and use a Set. Authors come via populate, which batches all ids into one query.

**7. How do stories expire?**
Every query filters expiresAt > now, so expiry is exact. A sweeper every 10 minutes deletes
expired stories and their Cloudinary images, and a TTL index set to 6 hours after expiry is a
safety net. A plain TTL index would delete documents silently and leak every image.

**8. Two server instances run the sweeper at once. What happens?**
Each story is claimed with findOneAndDelete filtered on expiresAt ≤ now. That's atomic, so only one
instance gets the document; the other gets null and skips. Only the claimer deletes the image. A
test runs two sweeps in parallel and checks each image is destroyed exactly once.

**9. A post has three images and the second upload fails. What happens?**
Uploads run in parallel with Promise.allSettled, so I know which succeeded. I delete those, return
502 UPLOAD_FAILED, and never create the post. If the database save fails after uploads, I also
delete the images. The database never points at missing images, and failed posts leave nothing behind.

**10. Why is "mark story as seen" a POST?**
GET must be safe, no side effects, because browsers and link previewers may send GETs on their own
(prefetching). A GET that marks stories seen could mark them for stories nobody watched.

## 5 teach-back questions for you (answer in chat)

1. The feed page ends at a post with createdAt T and id X. Write the exact filter for the next page,
   and explain what goes wrong if you drop the `_id` part.
2. Two phones of the same user tap "like" on the same post at the same instant. Walk through both
   requests in `like()`: which writes happen, which error is caught, and what `likeCount` ends at.
3. Why is `viewers` an array on Story but likes are a separate collection? State the general rule.
4. Explain the three layers of story expiry. For each, say what breaks if it alone is removed.
5. In `explain` output, what do `IXSCAN`, `SORT_MERGE`, `FETCH` and a missing `SORT` stage each tell
   you? Why does the plan check not prove the feed is "fast"?
