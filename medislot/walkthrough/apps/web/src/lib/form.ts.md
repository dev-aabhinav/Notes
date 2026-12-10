# `apps/web/src/lib/form.ts`

## Purpose
Runs a form through the **same Zod schema the API uses** and turns failures
into `{ fieldName: message }` for the inputs.

## Functions
- `fieldErrors(zodError)`: joins each issue's `path` (`['blocks', 1]` →
  `'blocks.1'`), keeps the **first** message per field (`??=`).
- `validate(schema, value)`: `safeParse` (never throws) → `{ ok: true, data }`
  with the **parsed** data (trimmed, lower-cased email, defaults) or `{ ok: false, errors }`.

## Why validate twice (browser and server)?
Browser: instant feedback, no round trip. Server: the real guard, because
anyone can send requests without our page (curl, devtools). One schema in
`packages/shared` means the two can never disagree.

## Tests
`form.test.ts`: several bad fields, overlapping weekly blocks pointing at the right row, parsed output.
