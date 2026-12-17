# `client/src/api/api.ts`: the one RTK Query API object

## What this file is for
Creates the single `api` object that every feature file adds endpoints to. It says where requests
go (`baseQueryWithReauth`), where the cache lives in Redux (`reducerPath: 'api'`), and which **tag**
names exist.

## Concepts first used here

### RTK Query in one paragraph
Hostel analogy: the RTK Query cache is the **notice board outside the hostel office**. Instead of
every student walking to the office (REST API) to ask "what's on the mess menu?", one student asks,
pins the answer on the board, and everyone else reads the board. RTK Query does that for API
responses: the first component that needs `/posts/feed` triggers the request; every other component
that asks for the same data reads the cached copy. When nobody is looking at it for 60 seconds, the
notice is taken down (garbage collected).

It gives you, for free: loading/error flags, deduplication of identical requests, caching,
refetching, and generated React hooks (`useGetFeedInfiniteQuery`, `useSetLikeMutation`...).

### Queries vs mutations
- **query** = read (GET). Cached by its argument.
- **mutation** = write (POST/PUT/PATCH/DELETE). Not cached; it changes server state.

### Tags (cache invalidation)
A query **provides** tags ("this response contains Feed"). A mutation **invalidates** tags ("I just
changed Feed"). RTK Query then refetches every cached query that provided an invalidated tag.
Example: `createPost` invalidates `Feed` → the feed on screen reloads by itself, without the composer
knowing the feed exists.

```mermaid
flowchart LR
    Q1["getFeed<br/>provides Feed"] --- C[(cache)]
    Q2["getFriends<br/>provides Friends"] --- C
    M["createPost<br/>invalidates Feed"] -- "marks Feed stale" --> C
    C -- "refetch getFeed only" --> API[(API)]
```

### `injectEndpoints` (code splitting the API)
`endpoints: () => ({})` starts empty. `authApi.ts`, `usersApi.ts`... each call
`api.injectEndpoints(...)`. Same cache, same middleware, but each feature's endpoints live in its own
file.

## Block by block
- `reducerPath: 'api'`: the key in the Redux state (`state.api`). The store must mount
  `api.reducer` under that same key.
- `baseQuery: baseQueryWithReauth`: every endpoint's request goes through the wrapper that adds the
  token and refreshes on 401 (see `baseQuery.ts`).
- `tagTypes`: the allowed tag names; TypeScript rejects a typo like `'Feeds'`.

*Remove the tags and:* after posting, liking a friend request etc., lists on screen would stay stale
until a manual reload.

## Updated in M5
New tag types: `Chats` (the list), `Chat` (one chat by id), `Messages` (reserved; histories are
patched, not invalidated) and `Notifications` (list and unread count).

## Updated in M6

New tag type `Calls`, provided by the call history and invalidated by the call manager when a
call ends.
