# `web/components/StateMessage.tsx`

## What this file is for (plain English first)
The "no films showing" and "projector broken" signs: one look for empty
and error states everywhere, so no page is ever just blank.

## Concepts introduced here
- **Empty / error / loading states** as part of design, not an afterthought:
  a blank area makes users think the site is broken.
- **`role="alert"`** on errors so assistive tech announces them.

## Block by block
- `StateMessage({title, children, tone})`: a dashed box with a title and an
  optional explanation; red border for errors.
- `errorText(err)`: `ApiError` 404 → "Not found."; other API errors → the
  server's message (they are written for users); anything else (network)
  → "Could not reach the server...". Honest and short.

## What would break if removed
Each page would invent its own wording, or show nothing.
