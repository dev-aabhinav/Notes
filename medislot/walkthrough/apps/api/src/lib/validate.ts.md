# `apps/api/src/lib/validate.ts`

`parseInput(schema, input)`: validates untrusted input with a Zod schema.
Returns the parsed, typed (and normalised, e.g. lower-cased email) value, or
throws `HttpError(400, 'VALIDATION_FAILED', …, details)` where `details`
is `[{ path: 'password', message: '…' }, …]`, every problem at once, so a
form can mark each bad field.

`<S extends z.ZodType>(schema: S, …): z.infer<S>` is a **generic**: the
return type follows whichever schema you pass. `parseInput(loginRequestSchema, body)`
returns `{ email: string; password: string }`.

Always use the **returned** value, not `req.body`: only the returned value
is validated, normalised, and stripped of unknown fields (like `role`).
