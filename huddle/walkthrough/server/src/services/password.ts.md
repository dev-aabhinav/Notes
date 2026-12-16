# `server/src/services/password.ts`: hashing passwords

**Hostel analogy.** The office never writes your password in the register. It writes a
"fingerprint" made by a deliberately slow, memory-hungry machine. To check a password, it runs the
attempt through the same machine and compares fingerprints. A thief with the register would need
that slow machine for every single guess.

## Concepts first used here

- **Hash vs encryption:** encryption can be reversed with a key; a hash cannot be reversed at all.
  We never need the password back, only to check it, so hashing is correct.
- **Salt:** random bytes mixed in per password, so two users with the same password get different
  hashes, and precomputed "rainbow tables" are useless. argon2 generates and stores it automatically.
- **Memory-hard (argon2id):** each hash needs 64 MiB of RAM. GPUs have thousands of cores but little
  memory per core, so they can't run many guesses in parallel. bcrypt is only CPU-hard.
- **libuv thread pool:** `argon2.hash` runs in a background thread (default pool of 4), so the
  event loop stays free. A synchronous hash would freeze every other request for tens of ms.

## Functions

- `hashPassword(password)` → `$argon2id$v=19$m=65536,t=3,p=4$<salt>$<hash>`: algorithm, version,
  memory (KiB), iterations, parallelism, salt and hash all in one string. If we raise the cost later,
  old hashes still verify because their parameters are stored with them.
- `verifyPassword(hash, password)`: re-hashes with the stored salt/params and compares (the library
  compares in constant time).
- `getDummyHash()`: computes a throwaway hash once (`??=` = "assign only if currently null/undefined")
  and caches the **promise**. Used when login is attempted for an email that doesn't exist: we
  still run one argon2 verify so the response takes about as long as a wrong password. Otherwise the
  response time would reveal which emails are registered (a **timing side channel**).

## What would break if we…

| Change | Effect |
|---|---|
| used SHA-256 for passwords | a leaked DB could be cracked at billions of guesses per second |
| removed the dummy verify | attackers could list registered emails by timing login responses |
| called a sync hashing function | the whole server freezes during each hash |
