# `api/internal/auth/auth_test.go`

| Test | Checks |
|---|---|
| `TestHashAndVerify` | PHC prefix with our parameters; right password true; wrong false. |
| `TestSamePasswordDifferentHashes` | Random salt: two hashes of one password differ. *If the salt were fixed, this fails.* |
| `TestVerifyMalformed` | Empty, plain text, bcrypt marker, wrong version, bad parameters, bad base64 salt, empty hash: all `ErrMalformedHash`. |
| `TestSessionToken` | 43 characters; returned hash equals `HashToken(token)`; two tokens differ. |
| `TestInviteCode` | 26 upper-case characters. |

Argon2id is deliberately slow, so this package's tests take ~1.5 s: the
cost of testing real security code with real parameters.
