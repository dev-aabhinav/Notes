# `web/app/layout.tsx`

## What it is for
The **root layout** of the Next.js App Router: the HTML shell (`<html>`,
`<body>`) that wraps every page. Pages render inside it as `children`. Later
the navigation bar and footer go here once, instead of on every page.

## React / Next.js concepts (first appearance)
- **App Router:** files inside `app/` define routes. `app/page.tsx` is `/`;
  `app/watch/[id]/page.tsx` (M6) will be `/watch/123`. `layout.tsx` wraps all
  pages under its folder.
- **Components** are functions that return JSX (HTML-like syntax compiled to
  JavaScript).
- **Server Components** are the default in `app/`: rendered on the server,
  they send HTML and no JavaScript for themselves. Interactive components opt
  in with `"use client"` (the player and uploader will).

## Block by block
```tsx
import type { Metadata } from "next";
import "./globals.css";
```
- `import type` imports only a TypeScript type; it disappears from the output.
- `import "./globals.css"` loads the global stylesheet for the whole app.

```tsx
export const metadata: Metadata = { title: "StreamForge", description: "..." };
```
Next.js reads this exported object and generates `<title>` and
`<meta name="description">`. Watch pages will export per-video metadata
(title, poster image) so shared links show a preview.

```tsx
export default function RootLayout({ children }: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en">
      <body className="min-h-screen antialiased">{children}</body>
    </html>
  );
}
```
- `export default`: Next.js requires the layout as the file's default export.
- `{ children }` destructures the props object. `React.ReactNode` is "anything
  React can render". `Readonly<...>` documents that props must not be mutated.
- `className` (not `class`, a reserved word in JavaScript). `min-h-screen`
  (at least the viewport height) and `antialiased` (smoother font rendering)
  are Tailwind classes.
- `lang="en"`: accessibility (screen readers pick the right pronunciation).

## M2 changes
A minimal site header on every page: "StreamForge" (home), "Upload"
(`/studio`), "Log in". It uses `<Link>` for client-side navigation. The full
navigation (search, channel, account menu) comes with the product pages in M6.
Because it lives in the root layout, it is rendered once and kept across
page changes.

## M6 changes
- The inline header was replaced by `<SiteHeader />`, and everything is
  wrapped in `<SessionProvider>` so the session is loaded once. The layout
  stays mounted while you move between pages, so the header never
  flickers.
- `export const viewport = { width: "device-width", initialScale: 1 }`:
  phones render at their real width instead of a zoomed-out desktop page.
