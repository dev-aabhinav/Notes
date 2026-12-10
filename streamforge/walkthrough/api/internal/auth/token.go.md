# `api/internal/auth/token.go`

## `NewSessionToken`
- 32 bytes from `crypto/rand` = 256 bits of randomness. Guessing a valid token
  is about as likely as guessing an AES-256 key.
- Encoded with `base64.RawURLEncoding` (characters `A-Z a-z 0-9 - _`, no `=`):
  safe in cookies and URLs. 32 bytes → 43 characters.
- Returns the token (goes in the cookie) **and** its SHA-256 hash (goes in the
  database).
- **Go concept: named return values** `(token string, hash []byte, err error)`
  document what each result is.

## Why SHA-256 is fine here but not for passwords
Slow hashes protect *guessable* secrets. A random 256-bit token cannot be
guessed, so the only job of the hash is "a database leak does not reveal the
cookie value", and a fast hash does that. It also keeps the lookup on every
request cheap.

## `HashToken`
`sha256.Sum256` returns a `[32]byte` **array** (fixed size, a value type);
`sum[:]` makes a **slice** (`[]byte`) view of it, which is what pgx expects for
`bytea`.

## `NewInviteCode`
`rand.Text()`: 26 characters of base32 (`A-Z`, `2-7`), ~128 bits. Upper-case
only and no `0/O`, `1/l` confusion, so codes can be read out loud or typed.
