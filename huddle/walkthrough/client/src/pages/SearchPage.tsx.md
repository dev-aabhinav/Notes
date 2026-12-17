# `client/src/pages/SearchPage.tsx`: people search results

## Concepts first used here

### URL as state (`useSearchParams`)
The query lives in the URL (`/search?q=asha`), not only in component state. So the results page can
be reloaded, bookmarked, shared, and the Back button returns to the previous search. The header's
search box just navigates to this URL.

### `skip`
`useSearchUsersInfiniteQuery(q, { skip: q.length === 0 })`: no request for an empty query (the server
requires 1–30 characters anyway).

### `isLoading` vs `isFetching`
- `isLoading`: first load of this cache entry, no data yet → spinner.
- `isFetching`: any request in flight, including refetches. "No one found" is shown only when not
  fetching, so it doesn't flash while results for a new query load.

Each search term is its own cache entry: going back to a previous query shows its results instantly.
