# `client/src/pages/FeedPage.tsx`: home page

Story tray, composer, then posts from you and your friends, newest first, with "Load more".

- `useGetFeedInfiniteQuery()`: no argument (the server knows who you are from the token). All loaded
  pages are kept in one cache entry; flatten with `flatMap`.
- Four states handled separately: loading (spinner), error (alert), empty (a hint with a link to find
  friends), and the list. A blank page is never an acceptable state.
- `key={post.id}`: React uses keys to match list items between renders. A stable id means a new post
  at the top doesn't make React re-create every card below it (an array index as key would).
- The feed is built by the server on read (ADR 0026); the client only pages through it with
  `nextCursor`.
