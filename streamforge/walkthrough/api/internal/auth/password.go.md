# `api/internal/auth/password.go`

## What this file is for
Turning a password into something safe to store, and checking a login
attempt against it (ADR 0018). Pure functions: no database, no HTTP.

Analogy: the studio never keeps a copy of anyone's key. It keeps a
**plaster cast that is very slow to make**. To check a key, you make a new cast
and compare. A thief who steals the casts must spend ages making casts of every
possible key to find a match.

## Go feature: `internal/`
The package lives in `api/internal/auth`. Go forbids importing an `internal`
package from outside the tree it sits in, so only `api/...` can use it. The
worker cannot accidentally depend on auth code.

## Concepts (first appearance)
- **Hashing:** a one-way function: easy to compute, infeasible to reverse.
- **Salt:** random bytes mixed into each password's hash. Same password →
  different hashes, so one precomputed table ("rainbow table") cannot crack
  everyone, and identical passwords are not visible as identical hashes.
- **Why a *slow* hash:** SHA-256 runs billions of times per second on a GPU,
  so a stolen SHA-256 password table falls quickly. **argon2id** is designed to
  be slow and to need lots of **memory** per attempt; GPUs have little memory
  per core, so memory-hardness is what kills their advantage.

## Block by block

### Parameters
```go
argonMemoryKiB = 19 * 1024 // 19 MiB
argonTime      = 2         // passes over memory
argonThreads   = 1
argonKeyLen    = 32        // output bytes
saltLen        = 16
```
OWASP's first recommended argon2id setting. More memory is stronger but each
concurrent login holds that much RAM; on a 256 MB free-tier machine, 64 MiB per
login would allow only a handful of simultaneous logins. Trade-off documented.

### `HashPassword`
- `rand.Read(salt)`: `crypto/rand`, the operating system's secure random
  source. Never `math/rand` for security (predictable).
- `argon2.IDKey(password, salt, time, memory, threads, keyLen)` does the work.
- Output in **PHC string format**: `$argon2id$v=19$m=19456,t=2,p=1$<salt>$<hash>`.
  Everything needed to verify is in the string. *Why it matters:* if we raise
  the parameters next year, old hashes still verify with their own parameters
  (and can be re-hashed on next login).
- `base64.RawStdEncoding`: base64 without `=` padding, as the PHC format expects.

### `VerifyPassword`
- Splits on `$` → 6 parts (the first is empty because the string starts with `$`).
- `fmt.Sscanf(parts[3], "m=%d,t=%d,p=%d", &mem, &iters, &threads)`: parses the
  numbers (the opposite of `Sprintf`).
- Any parse failure → `ErrMalformedHash`, which the handler treats as a 500
  (corrupted data), never as "wrong password".
- Re-computes the hash with the stored salt and parameters and compares with
  **`subtle.ConstantTimeCompare`**. A normal `==` stops at the first different
  byte, so it returns slightly faster when the first byte is wrong; with enough
  measurements an attacker can learn the hash byte by byte (a **timing attack**).
  Constant-time comparison always looks at every byte.

### `dummyHash` and `BurnPasswordTime`
```go
var dummyHash = func() string { h, err := HashPassword(rand.Text()); ...; return h }()
func BurnPasswordTime(password string) { _, _ = VerifyPassword(password, dummyHash) }
```
- **Go concept: package-level initialisation with a function literal.** The
  `func(){...}()` runs once when the program starts.
- `rand.Text()` (Go 1.24+): a random 26-character string.
- **Why it exists — user enumeration via timing.** Login for an unknown email
  could return instantly (no hash to check), while a known email takes ~50 ms of
  argon2id. Timing alone would reveal which emails have accounts. Running one
  dummy verification makes both paths take the same time.
- `panic` in the initialiser: if the OS random source fails at startup,
  nothing about security can be trusted; crashing is the right response.

## Tests (`auth_test.go`)
Right/wrong password, format prefix, two hashes of the same password differ
(salt is random), and seven malformed inputs all return `ErrMalformedHash`.
