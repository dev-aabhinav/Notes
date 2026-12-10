# `api/internal/httpapi/auth_handlers.go`

## What this file is for
Signup, login, logout and "who am I", plus the session-cookie helpers.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as handleLogin
    participant R as Redis
    participant P as Postgres
    B->>A: POST /api/auth/login
    A->>R: allow(login:ip:<ip>)
    A->>R: allow(login:email:<email>)
    A->>P: UserByEmail
    alt no such user
        A->>A: BurnPasswordTime (dummy argon2id)
        A-->>B: 401 invalid_credentials
    else user found
        A->>A: VerifyPassword (argon2id)
        alt wrong password
            A-->>B: 401 invalid_credentials
        else correct
            A->>P: CreateSession(hash, user, expiry)
            A-->>B: 200 + Set-Cookie sf_session
        end
    end
```

## `handleSignup`
1. Rate limit per IP **before** reading the body (cheapest rejection first).
2. `decodeJSON` into `signupRequest`.
3. Normalise: lower-case email and handle; channel name defaults to handle.
4. Validate with a `switch` with no expression (`switch { case cond: ... }`):
   **Go concept: tagless switch**, a tidy chain of if/else-if; the first true
   case runs and there is no fall-through.
5. Hash the password (argon2id, ~50 ms).
6. `CreateUserWithChannel` (one transaction). `ErrEmailTaken`/`ErrHandleTaken`
   → 409 with distinct codes.
   - Note: "email taken" does reveal that an email is registered. That is
     unavoidable on signup (the user must be told) and is mitigated by the
     signup rate limit; login, which attackers would use to probe at scale,
     reveals nothing.
7. `startSession` and `201 Created` with user + channel.

## `handleLogin`
- Two rate limits: per IP, then per email.
- `fail := func() { ... }`: a local closure so every failure path sends the
  identical response.
- Unknown email → `BurnPasswordTime` → same 401 as a wrong password. Same
  body, same status, similar time: no **user enumeration**.
  `TestLoginFailuresLookTheSame` compares the two responses.
- `VerifyPassword` error (malformed stored hash) → 500, not 401: it is data
  corruption, and pretending it is a wrong password would hide the bug.

## `handleLogout`
Deletes the session row (so a copied token is dead too) and clears the cookie.
Always 204: logging out when not logged in still ends in "logged out".

## `handleMe`
Reads the user from the context (set by `requireUser`) and adds their channel.
Every user has a channel (created in the same transaction), so a missing
channel is a 500.

## `startSession`: the cookie
```go
http.SetCookie(w, &http.Cookie{
	Name: "sf_session", Value: token, Path: "/",
	Expires: expires, MaxAge: int(ttl.Seconds()),
	HttpOnly: true, Secure: s.opts.CookieSecure, SameSite: http.SameSiteLaxMode,
})
```
| Attribute | Why |
|---|---|
| `HttpOnly` | JavaScript (including an injected XSS script) cannot read it. |
| `Secure` | Only sent over HTTPS. Off locally (http://localhost), on in production via `COOKIE_SECURE=true`. |
| `SameSite=Lax` | Not sent on cross-site POSTs (CSRF), still sent when you click a link to the site. `Strict` would log you out when arriving from another site's link. |
| `Path=/` | Sent for every path on the site. |
| `MaxAge` + `Expires` | MaxAge is the modern attribute; Expires is for very old browsers. Both match the server-side expiry. |

`clearSessionCookie` sends the same cookie with `MaxAge: -1`, which tells the
browser to delete it now.
