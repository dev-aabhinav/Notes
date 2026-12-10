# `web/components/studio/VideoDetailsForm.tsx`

## What this file is for (plain English first)
The form to change a film's title and description on its poster.

## Concepts introduced here
- **Controlled inputs**: React state holds the values; the inputs show it.
- **Dirty check** (`changed`): Save is disabled until something differs
  from what was loaded.
- **Client checks mirror server checks** (`required`, `maxLength=100/5000`)
  for quick feedback; the server is still the authority (it trims and
  counts characters).

## Block by block
- `save()`: `PATCH /videos/{id}` with both fields; on success takes the
  server's title (trimmed), shows "Saved", calls `onSaved` so the page
  header updates; on failure shows the API's message.
- Typing clears "Saved" or the error.

## What would break if removed
Videos would keep their filename-derived titles forever.
