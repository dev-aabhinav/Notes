# `packages/shared/src/auth.ts`

Zod schemas for auth requests and the public user, shared by API and web (M6 forms).

- `emailSchema = z.string().trim().toLowerCase().pipe(z.email().max(254))`:
  normalise **first**, then validate. `.pipe` passes the cleaned string to the
  email check. 254 = maximum email length.
- `passwordSchema`: 8–128 characters. 8 is NIST's minimum; length beats
  complexity rules. 128 max stops a 10 MB "password" from burning scrypt CPU.
- `loginRequestSchema.password`: just non-empty (max 128). Login shouldn't
  advertise the password rules.
- `signupRequestSchema` has **no role field**. Zod objects drop unknown keys by
  default, so a client can't sign up as admin (tested: "ignores a role field").
- `publicUserSchema` / `PublicUser`: what the API returns about a user. No
  `passwordHash` field exists in the type, so it can't be sent by mistake.
- `ROLES = [...] as const` → `z.enum(ROLES)`: one list of roles for runtime and types.

Tests: `packages/shared/src/auth.test.ts` (normalisation, 4 rejection cases,
role ignored, lenient login).
