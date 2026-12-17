# `client/src/features/theme/themeSlice.ts`: dark mode state

## What this file is for
Keeps `'light' | 'dark'`, decides the starting value, and applies it to the page.

## Concepts first used here

### Class-based dark mode
Tailwind's `dark:` classes apply when `<html>` has the class `dark` (configured in `index.css`).
So switching theme = toggling one class.

### `prefers-color-scheme`
`matchMedia('(prefers-color-scheme: dark)')` reads the OS setting. Used only when the user hasn't
chosen yet.

### Lazy initial state
`initialState: () => (...)` is a function, so `localStorage` is read when the store is created, not
when the module is imported (matters for tests, which clear `localStorage` between runs).

## Block by block
- `initialTheme`: saved choice → OS preference → light. `try/catch` because `localStorage` can throw
  in some privacy modes.
- `themeToggled`: flips the value (pure).
- `applyTheme`: the side effect (class + save), called by the store listener and once in `main.tsx`.
- `index.html` repeats `initialTheme`'s logic in an inline script so the page is already dark
  before React downloads; this file keeps React in sync with it.

*Remove the inline script and:* dark-mode users see a white flash on every load.
