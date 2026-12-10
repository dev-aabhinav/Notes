# `api/internal/httpapi/validate.go`

Input rules, mirroring the database CHECK constraints: the API gives friendly
messages, the database is the last line of defence.

- `handleRe = regexp.MustCompile(...)`: compiled once at startup.
  `MustCompile` panics on an invalid pattern, which is right for a constant
  pattern: the bug shows immediately when the program starts.
- `normalizeEmail`: trim + lower-case; ≤ 254 characters; parse with
  `net/mail.ParseAddress` and require the parsed address to equal the input.
  `ParseAddress` accepts `Alice <a@b.com>`; the equality check rejects that.
  We do not try to fully validate emails with a regex (the real grammar is
  huge); without email verification, "looks like a plain address" is enough.
- `validPassword`: 10 to 128 **characters**. `utf8.RuneCountInString` counts
  characters; `len()` counts bytes (`"é"` is 2 bytes, 1 character). Minimum
  length beats composition rules (NIST guidance). The maximum stops someone
  making us argon2-hash a megabyte.
- **Go concept: strings are bytes.** A Go `string` is a sequence of bytes,
  usually UTF-8; a `rune` is one Unicode character.
