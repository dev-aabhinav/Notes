# `server/src/schemas/auth.ts`: input validation rules

**Hostel analogy.** The form checker at the entrance: rejects forms with missing fields, a
malformed email, a too-short password, and crosses out any fields that aren't on the official form.

## Field rules

| Field | Rule | Why |
|---|---|---|
| `emailField` | `trim → toLowerCase → max 254 → pipe(z.email())` | Zod 4 runs `z.email().trim()` checks in order, so the email check would see the spaces; transforming first, then `pipe` into validation, accepts `" A@B.com "` as `a@b.com` (verified while building M1). 254 = max length of an email address |
| `passwordField` | 8–128 chars | NIST SP 800-63B minimum 8; no composition rules (NIST advises against them). 128 caps argon2 work per request |
| `usernameField` | `^[a-z0-9_]{3,20}$` after lowercasing | safe in URLs and mentions |
| `nameField` | 1–50 after trim | |
| `codeField` | exactly 6 digits | |

## Schemas

`signupSchema`, `verifyEmailSchema`, `emailOnlySchema`, `loginSchema`, `resetPasswordSchema`,
`changePasswordSchema`, `deleteAccountSchema`.

- **Login does not enforce password length rules**, only `min(1).max(128)`. Rules apply to *creating*
  passwords; checking them at login would leak the policy and reject old passwords if rules change.
- `z.object()` **strips unknown keys**: `{ ..., emailVerified: true }` never reaches the service
  (mass assignment test). Requiring strings also blocks **NoSQL operator injection**: a body like
  `{ "email": { "$ne": null } }` fails "expected string" before any query runs. Without validation,
  that object would be passed to `findOne({ email: { $ne: null } })` and match the first user.
- `z.infer<typeof signupSchema>` exports the TypeScript input types used by the service.
