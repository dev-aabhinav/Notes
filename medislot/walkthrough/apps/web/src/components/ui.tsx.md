# `apps/web/src/components/ui.tsx`

## Purpose
Small shared building blocks so every page looks and behaves the same:
`Button`, `Field`, `Select`, `Alert`, `Spinner`, `EmptyState`, `AsyncView`,
`Card`, `PageHeader`, `Badge`.

## Notable details
- `cx(...)`: joins class names, dropping `false`/`undefined` (tiny `clsx`).
- `Button`: `type="button"` by default, so a button inside a form doesn't
  submit it by accident (HTML's default is `submit`). `busy` disables it, shows
  a spinner and sets `aria-busy`, which also stops double-clicks sending twice.
  Visible focus ring (`focus-visible:outline`) for keyboard users.
- `Field`: `<label htmlFor={id}>` + `<input id={id}>` are linked (click the
  label to focus; screen readers read them together). Errors set
  `aria-invalid` and `aria-describedby` pointing at the message.
- `Alert`: `role="alert"` for errors (announced immediately), `role="status"` for others (polite).
- `AsyncView`: one component for the four states: loading (spinner, only
  when there's no data yet, so a reload doesn't blank the page) → error (message
  + **Try again** = `reload`) → empty (custom content) → children(data).
  It's a "render prop": `children` is a function that receives the data.
- `Badge`: status colours (booked, cancelled, offered, …).

## Why not a component library (MUI, shadcn)?
About 200 lines cover what we need; every class is visible and explainable.
