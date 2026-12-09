# Walkthrough: `web/src/lib/api.ts` (M8)

**Library analogy.** The request desk's printed forms: one form per kind of request, each with the exact boxes
the clerk will fill in. The visitor's wristband number is written on every form that needs it; if the clerk says
"I don't know that wristband", a new one is fetched once and the form is handed in again.

```mermaid
sequenceDiagram
    participant C as component
    participant A as api.query(sql)
    participant S as server
    C->>A: query
    A->>A: token(): sessionStorage, or POST /api/session (once, shared)
    A->>S: POST /api/query + X-Visitor-Token
    S-->>A: 401 (expired / server restarted)
    A->>A: forget the token
    A->>S: retry with a new token
    S-->>A: 200 QueryResult
    A-->>C: typed result (or ApiError with the server's message)
```

- `API_BASE` from `VITE_API_URL` (build time); empty = same origin (dev proxy).
- **Types** for every response, field names exactly as `docs/API.md`. Compact arrays get **tuple types**
  (`Frame = [number, number, number, boolean, string]`), so `frame[3]` is known to be the dirty flag.
- `ApiError` carries the HTTP status and the server's `{"error": ...}` message.
- **Token** in `sessionStorage` (ADR 0036): per browser tab. `try/catch` around storage: it throws in some
  privacy modes; then each page load just gets a new session.
- `token()`: `pendingSession ??= createSession()`: if several requests need a token at the same moment (the
  console loads tables while the tree tab loads indexes), only **one** session is created; the others wait for it.
- `call(path, init, auth)`: adds the token, retries once on 401, turns errors into `ApiError`.
- `setOnNewSession`: lets the app tell the user their tables are gone after an expiry.

## TypeScript features first used here
- **Interfaces and type aliases** describe object shapes; **union literal types** (`"idle" | "running" | ...`)
  restrict a string to known values; **tuple types** fix each array position's type.
- **Generics**: `call<T>()` returns `Promise<T>`, so `api.tables()` is known to return `{ tables: TableInfo[] }`.
- **`async` / `await`**, `Promise`: asynchronous code written top to bottom.
- `??=` (assign if null or undefined), `?.` (call if defined), `as` (a type assertion: trust me, this is a `T`).
  `as` is where type safety ends: the server's JSON is trusted to match the types, so the types must be kept in
  step with `docs/API.md` (the end-to-end tests catch mismatches that matter).

## Edge cases
- Server down: `fetch` rejects; components show "The server could not be reached."
- Not JSON (a proxy's error page): `parseError` keeps the status line.
