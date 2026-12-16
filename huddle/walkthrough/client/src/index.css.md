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
