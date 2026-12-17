# `client/src/lib/errors.ts`: turning errors into one sentence

## What this file is for
RTK Query errors come in several shapes. These two helpers turn any of them into a code
(`errorCode`) or a sentence for the user (`errorMessage`).

## Concepts first used here

### RTK Query error shapes
- `FetchBaseQueryError` with a **number** `status` (400, 401...) and `data` = the JSON body.
- `FetchBaseQueryError` with a **string** status: `'FETCH_ERROR'` (no network / server down),
  `'PARSING_ERROR'`, `'TIMEOUT_ERROR'`.
- `SerializedError`: a JavaScript exception thrown inside the query code.

`'status' in error` tells the first two apart from the third.

### Type guard `data is ApiErrorBody`
`isApiErrorBody` returns a boolean, but the return type `data is ApiErrorBody` tells TypeScript
"if this returns true, treat `data` as that type" in the following code.

## Block by block
- `MESSAGES`: friendlier text for a few codes (rate limit, file too large, uploads not configured).
- Validation errors (`details`): show the first field problem, e.g. `password: Too small`.
- `FETCH_ERROR` → "Cannot reach the server."
- Fallback: a generic sentence, never a stack trace.
- `errorCode` is used for logic: e.g. the login page checks `EMAIL_NOT_VERIFIED` to redirect.

*Remove it and:* every page writes its own error parsing and some show `[object Object]`.
