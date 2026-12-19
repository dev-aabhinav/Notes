# `web/src/lib/api.ts`: the only code that talks to the API

## What it is for
**Analogy.** The messenger between the print room and the front desk. One messenger, so there is one place that knows the desk's address, its forms and what its replies mean.

**Technical.** Type aliases, request limits, the API base URL, an `ApiError` class, error mapping, and two calls: `checkAnswer` (POST /check) and `getCheck` (GET /checks/{id}).

## Block by block
- **Type aliases** (`export type CheckReport = Schemas["CheckReport"]`): short names for the generated types, so components never import the long generated file directly.
- **`LIMITS`**: the same numbers as `api/schemas.py`. They are checked in the browser only to give instant feedback; the API is still the authority (never trust the client).
- **`API_URL`**: from `NEXT_PUBLIC_API_URL`, falling back to localhost, with any trailing slash removed so `${API_URL}/check` never becomes `//check`.
- **`ApiError(kind, message, retryAfterSeconds)`**: one error type with a `kind` the UI can switch on: `validation | rate_limit | busy | not_found | network | server`. TypeScript's `public` constructor parameters declare and assign the fields in one line.
- **`detailText`**: FastAPI errors are `{"detail": "text"}` or, for validation, `{"detail": [{loc, msg}]}`. `loc` is like `["body","sources",0]`; the first element is dropped and the rest joined with arrows → "sources → 0: each source needs a url or a non-empty text".
- **`errorFromResponse`**:
  - reads the body defensively (a proxy may return HTML, so `try/catch` around `.json()`);
  - parses `Retry-After` only if it is digits;
  - maps status → kind, with messages written for people, not status codes.
- **`call<T>`**:
  - `fetch` rejects only on *network* failure (DNS, CORS, server down); an HTTP 500 still resolves, so `response.ok` is checked separately;
  - the network case becomes `ApiError("network", "Could not reach the API at …")`.
- **`checkAnswer(body, signal)`**: `signal` is an `AbortSignal`. The form's Cancel button aborts the request.
- **`getCheck(id)`**: `encodeURIComponent` keeps the id from being read as part of the URL path (a slash in it, for example).

## MERN comparison
Like an `axios` wrapper in a React app, written with the built-in `fetch`. A generic `call<T>` is like `axios.get<T>`.

## Tests (`api.test.ts`)
422 message formatting; Retry-After on 429 and 503; a non-JSON 502.


## M9 change: `resolveApiUrl` and the `unavailable` error

- `resolveApiUrl(value, nodeEnv)` is a pure function, so it can be tested without rebuilding:
  - a configured URL wins (trailing slash removed);
  - unset in `next dev` or tests → `http://localhost:8000`;
  - unset in a **production build** → `null`, meaning this deployment has no API.
- `NEXT_PUBLIC_*` and `NODE_ENV` are inlined at build time, so whether a deployment has an API is fixed per build. Vercel builds without the variable, which gives the $0 site.
- `call()` throws `ApiError("unavailable")` before any `fetch` when `API_URL` is null, so no request is ever sent to `null/check`.
- `REPO_URL` is the one place the repository link lives.
- **Tests:** three `resolveApiUrl` cases in `api.test.ts`.
