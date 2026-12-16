# `server/src/middleware/rateLimits.ts`: slowing down guessing and email floods

**Hostel analogy.** The office lets each visitor (IP address) submit only so many forms of each
kind per 15 minutes. Try the password counter 11 times and you're told to come back later.

## Concepts first used here

- **Fixed window counter** (express-rate-limit's default memory store): count requests per key
  (client IP) in a 15-minute window; over the limit → 429.
- **429 Too Many Requests** + standard headers `RateLimit` and `RateLimit-Policy` (`draft-8` of the IETF
  RateLimit header spec) tell clients how much is left and when the window resets.
- **Why `trust proxy` matters (app.ts):** the key is `req.ip`. Behind Render's proxy, without
  `trust proxy` every user would have the proxy's IP and share one budget.

## Groups and limits (per IP per 15 min)

| Group | Limit | Endpoints | Protects against |
|---|---|---|---|
| `login` | 10 | login, change-password, delete account | password guessing |
| `emailSend` | 5 | signup, resend-verification, forgot-password | using us to spam inboxes; cost |
| `codeCheck` | 10 | verify-email, reset-password | code guessing (on top of 5 attempts per code) |
| `general` | 100 | refresh, logout, logout-all, me | general abuse |

Separate limiters mean using up one budget doesn't block the others (tested).

`createAuthRateLimiters(config)` takes the numbers as input; `app.ts` merges
`DEFAULT_RATE_LIMITS` with overrides from tests (`createTestApp` sets 1000 so normal tests never
trip them; `rateLimit.test.ts` sets 2–3 to test blocking).

## Limitations (also in SECURITY.md)

- In-memory: each server instance counts separately and counts reset on restart. M7 moves the
  store to Redis.
- Per IP: users behind one campus NAT share a budget; an attacker with many IPs is limited by argon2
  cost and per-code attempt limits instead. Per-*account* lockout was rejected because anyone could
  lock a victim out by guessing badly on purpose.

---

## Updated in M2: per-user limits

New config: `api: 600` (all users/friends routes, per 15 min) and `uploads: 20`.

```ts
export function createUserRateLimiters(config) {
  const byUser = (req: Request) => `user:${req.userId}`;
  return { api: limiter(config.windowMs, config.api, byUser), uploads: limiter(config.windowMs, config.uploads, byUser) };
}
```

### `keyGenerator`
express-rate-limit counts requests per **key**. The default key is the client IP. For logged-in
routes we use the user id instead:
- Fairer: a whole hostel or campus behind one IP (NAT) doesn't share one budget.
- Harder to dodge: switching IP doesn't reset an account's count.
- The `user:` prefix keeps these keys from ever colliding with IP keys if both share a store (M7, Redis).

It only works **after** `requireAuth` (see `app.ts`). Login/signup limits stay per IP because
there is no user yet.

**Why limit uploads separately (20 / 15 min)?** Each upload costs Cloudinary credits and 5 MB of
memory while it's processed; reading profiles costs almost nothing.
