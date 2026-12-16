# `server/src/lib/errors.ts`: expected errors

## What this file is for

`AppError` is an error **we meant to throw**: it carries an HTTP status and a stable code. The error
handler sends `{ error: { code, message } }` with that status. Any *other* error is a bug → 500.

**Hostel analogy.** The office has pre-printed rejection slips ("Room already taken: 409", "Wrong ID
card: 401"). Clerks hand those out freely. If something unexpected happens, the student just hears
"Something went wrong" while the incident goes in the internal book.

## Concepts first used here

- `class AppError extends Error`: **inheritance**. An AppError *is an* Error (has `message`,
  `stack`), plus `status` and `code`. `super(message)` runs the parent constructor.
- `this.name = 'AppError'` makes logs show `AppError: ...` instead of `Error: ...`.
- `instanceof AppError` (in the error handler) checks if an error was created by this class.

## Why `code` as well as `message`?

Messages are for humans and may be reworded; codes (`EMAIL_TAKEN`) are a contract the frontend
can `switch` on, e.g. to show the error next to the email field.

## Helpers

`badRequest` 400, `unauthorized` 401, `forbidden` 403, `notFoundError` 404, `conflict` 409. They
*return* an error; the caller writes `throw conflict(...)`, which keeps `throw` visible at the call site.

Status code meanings used: **400** bad input; **401** not authenticated (no/invalid credentials); **403**
authenticated or identified but not allowed; **409** conflicts with existing data; **429** too many
requests; **502** an upstream service (email provider) failed.
