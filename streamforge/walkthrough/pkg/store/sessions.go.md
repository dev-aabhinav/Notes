# `pkg/store/sessions.go`

Four small queries on `sessions`.

- **`CreateSession(tokenHash, userID, expiresAt)`**: stores the SHA-256 hash of
  a new token. The raw token exists only in the cookie.
- **`UserBySession(tokenHash)`**:
  ```sql
  SELECT u.* FROM sessions s JOIN users u ON u.id = s.user_id
  WHERE s.token_hash = $1 AND s.expires_at > now()
  ```
  - **SQL concept: JOIN.** Combines rows from two tables where the `ON`
    condition matches: each session row with its user row.
  - Runs on **every authenticated request**, so it must be cheap: a primary-key
    lookup on `sessions`, then a primary-key lookup on `users`.
  - `expires_at > now()` is checked **in the query**, so an expired session is
    rejected even if the cleanup job has not deleted it yet. *If we only relied
    on cleanup:* sessions would live up to an hour past their expiry.
- **`DeleteSession`**: logout. Deleting a missing row is not an error: logging
  out twice should succeed (**idempotent**).
- **`DeleteExpiredSessions`**: housekeeping, called hourly by `api/main.go`,
  returns how many rows went.

Tests: `TestSessions` (live, expired, cleanup count, delete twice).
