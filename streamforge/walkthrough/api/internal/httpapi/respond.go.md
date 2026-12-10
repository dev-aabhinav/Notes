# `api/internal/httpapi/respond.go`

Helpers every handler uses to read requests and write responses consistently.

## Error shape
```json
{"error": {"code": "email_taken", "message": "an account with this email already exists"}}
```
`code` is a stable machine-readable string the frontend switches on; `message`
is for people and may be reworded. Nested structs `apiError`/`errorBody`
produce that JSON.

## `writeJSON` / `writeError`
Set `Content-Type`, then `WriteHeader(status)`, then encode. Order matters:
headers must be set before `WriteHeader`, which sends them.

## `internalError`
Logs the real error (with request ID) and returns a generic
`500 {"code":"internal"}`. *Why not send the error text?* It could contain SQL,
table names or hostnames: free reconnaissance for an attacker. The request ID
in the logs links the user's report to the details.

## `decodeJSON`: strict request parsing
```go
r.Body = http.MaxBytesReader(w, r.Body, maxBodyBytes)
dec := json.NewDecoder(r.Body)
dec.DisallowUnknownFields()
if err := dec.Decode(dst); err != nil { ... 413 or 400 ... }
if err := dec.Decode(&struct{}{}); !errors.Is(err, io.EOF) { ... 400 ... }
```
- `maxBodyBytes = 64 << 10`: `<<` is a bit shift; `64 << 10` = 64 × 1024 =
  64 KiB.
- `MaxBytesReader` stops reading after the limit and makes Decode fail with
  `*http.MaxBytesError` → `413 Payload Too Large`. *Without it:* a client could
  send a 2 GB body and the server would try to read it all into memory.
- `DisallowUnknownFields`: `{"pasword": "..."}` (typo) is an error rather than
  silently ignored, which would leave `Password` empty and produce a confusing
  "password too short".
- The second `Decode` must return `io.EOF` (end of input): rejects
  `{"a":1} {"b":2}`, which the first Decode alone would accept.
- Returns `bool` and writes the error itself, so handlers read:
  `if !decodeJSON(w, r, &req) { return }`.
