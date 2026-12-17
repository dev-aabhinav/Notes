# `client/src/index.css`: Tailwind entry and dark mode

```css
@import 'tailwindcss';
@custom-variant dark (&:where(.dark, .dark *));
```

- `@import 'tailwindcss'` (Tailwind v4): pulls in Tailwind's base styles and utilities. v4 needs no
  `tailwind.config.js`; it scans source files automatically via the Vite plugin.
- Tailwind's default `dark:` variant follows the operating system setting (`prefers-color-scheme`).
  The `@custom-variant` line redefines it as "inside an element with class `dark`", so the app can
  offer a toggle (M4): add/remove `dark` on `<html>`, store the choice, default to the OS setting.
- `:where(...)` has zero CSS specificity, so dark styles don't accidentally outrank other utilities.

## Updated in M4: shared component classes with `@utility`
```css
@utility btn { @apply inline-flex items-center ... disabled:opacity-50; }
@utility btn-primary { @apply btn bg-indigo-600 text-white hover:bg-indigo-500; }
```
- `card`, `btn`, `btn-primary/secondary/danger/ghost`, `input`, `label`, `link`, `muted`: one name
  instead of a long class list repeated on every button.
- `@apply` copies Tailwind utilities into a class. `dark:` and `hover:` variants work inside.
- **Why `@utility` and not `@layer components { .btn {...} }`:** in Tailwind 4, plain CSS classes
  can't be used inside another `@apply`. `btn-primary` applies `btn`, which only works if `btn` is
  registered as a utility. The first version used `@layer components`; `vite build` failed with
  "Cannot apply unknown utility class `btn`". `tsc` didn't catch it (CSS isn't type-checked); running
  the app did. Lesson: run the build, not just the type check.
- Trade-off: hiding classes behind names goes a little against Tailwind's "utilities in markup" idea,
  but buttons and inputs appear on every page, so one definition is easier to keep consistent.
