# `web/src/app/layout.tsx` and `globals.css`

## What it is for
**Analogy.** The newspaper's masthead and footer: the same on every page, with the standing correction ("we check support, not truth") printed at the bottom of each one.

**Technical.** In the App Router, `app/layout.tsx` wraps every page. It renders `<html>` and `<body>`, the header nav (Check, Examples, Evaluation), `<main id="main">` for the page, and a footer with the disclaimer and the repo link.

## Concepts

### App Router: folders are routes
`app/page.tsx` is `/`; `app/examples/page.tsx` is `/examples`; `app/examples/[id]/page.tsx` is `/examples/anything`, with `id` passed in. In MERN terms this replaces React Router's `<Route path=...>` list. The file system *is* the route table.

### `metadata`
`export const metadata = { title: { default, template: "%s · GroundCheck" } }`. Next writes `<title>` and `<meta>` tags; child pages set `title: "Examples"` and get "Examples · GroundCheck".

### Accessibility basics here
- `lang="en"` on `<html>` (screen readers pick the right voice).
- A **skip link**: an invisible "Skip to content" link that appears on keyboard focus (`sr-only focus:not-sr-only`) and jumps past the nav.
- `<nav>`, `<main>` and `<footer>` landmarks, so assistive tech can jump between regions.

## `globals.css`
- `@import "tailwindcss";` is the whole Tailwind v4 setup.
- `color-scheme: light dark` lets the browser draw form controls and scrollbars in the matching theme.
- The system font stack (`system-ui, …`) loads no web fonts, so pages render faster.
- `body { @apply bg-zinc-50 … dark:bg-zinc-950 }`: `@apply` uses Tailwind classes inside CSS. Dark mode follows the operating-system setting (Tailwind's `dark:` uses `prefers-color-scheme` by default).
