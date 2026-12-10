# `apps/api/src/lib/errors.ts`

`HttpError(status, code, message, details?)`: one class for every *expected*
failure. Routes `throw` it; `app.ts`'s error handler turns it into
`{ error: { code, message, details } }` with that status.

- **Class + `extends Error`**: keeps a stack trace and works with `instanceof`.
- Fields are assigned in the constructor body instead of the
  `constructor(readonly status: number)` shorthand, because that shorthand is
  TypeScript-only syntax that generates code, which Node's type stripping can't run.
- `code` is a stable machine-readable string (`EMAIL_TAKEN`) for the frontend;
  `message` is human-readable and may change.
- `unauthorized()` → 401 (who are you?), `forbidden()` → 403 (I know who you
  are; not allowed).
- Anything thrown that is **not** an HttpError is a bug → logged, generic 500.
