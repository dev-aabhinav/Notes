# Walkthrough: `web/src/App.tsx` (M8)

**Library analogy.** The building's floor plan: a front desk (header), a corridor of rooms (tabs), and a notice
board visible from every room (the event feed).

- `TABS`: id, label and component per tab, declared `as const` so TypeScript knows the exact ids (`TabId`).
- **The current tab is the URL hash** (`#tree`): links to a tab work, and back/forward move between tabs.
  Clicking a tab sets the hash; a `hashchange` listener updates the state.
- **Lazy tabs** (`React.lazy` + `Suspense`): the console is in the main bundle; the other tabs (and the chart
  library, 431 KB) load when first opened. First load: 157 KB of JavaScript, 52 KB gzipped.
- `setOnNewSession`: the first session is expected; a later one means the old expired, and a dismissible notice
  says the visitor's tables are gone.
- ARIA roles `tablist` / `tab` / `tabpanel` and `aria-selected`: screen readers announce the tabs as tabs.

## React features first used here
- **Components** are functions returning JSX; **props** are their arguments.
- **`useState`** (a value that re-renders the component when set) and **`useEffect`** (run code after rendering,
  return a cleanup function; the cleanup removes the `hashchange` listener).
- **`lazy` / `Suspense`**: code splitting with a fallback while a tab's code downloads.
