# `web/lib/hooks/useNow.ts`

## What this file is for (plain English first)
A clock on the wall that every "5 minutes ago" label reads, refreshed once
a minute.

## Concepts introduced here
- **Render must be pure**: React may render a component more than once and
  expects the same result. `Date.now()` during render gives a different
  answer each time (and lint flags it). Keeping time in state, updated by
  a timer, makes render pure and the labels still update.
- **Interval cleanup**: `clearInterval` on unmount, or timers leak.

## Block by block
`useState(() => Date.now())` (lazy initial value), an effect that sets a
new time every `everyMs` (default 60 s), returns the number.

## What would break if removed
Labels would either never update or be computed impurely during render.
