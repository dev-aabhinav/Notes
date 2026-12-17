# `client/src/api/baseQuery.test.ts`: tests of the token refresh

## What this file is for
Tests `baseQueryWithReauth` and `refreshSession` directly through a store, without rendering React.

## How
`store.dispatch(postsApi.endpoints.getFeed.initiate())` starts a query outside any component and
returns a promise with `{ data, error }`. MSW handlers decide per request whether the token is
"expired": they answer 200 only when `Authorization` is `Bearer new`.

## Tests
1. **Refresh then retry with the new token.** The feed handler records each `Authorization` it sees:
   `['Bearer old', 'Bearer new']`, and the store now holds `new`.
2. **Three parallel 401s → one refresh.** Feed, suggestions and incoming requests start together
   with the old token; a counter in the refresh handler must end at **1**. This is the mutex test.
3. **Refresh fails → logged out.** The default refresh handler returns 401; the auth state ends as
   `{ status: 'anonymous', accessToken: null, user: null }`.

*Delete the mutex in `baseQuery.ts` and:* test 2 fails with 3 refresh calls.
