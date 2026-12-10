# `web/next.config.ts`

Next.js build configuration, written in TypeScript (`NextConfig` type gives
autocomplete and catches typos).

```ts
turbopack: {
  rules: {
    "*.css": { loaders: ["@tailwindcss/turbopack"], as: "*.css" },
  },
},
```
- **Turbopack** is Next.js's bundler (the tool that turns our many source files
  into the few optimised files a browser downloads).
- The rule sends every `.css` file through the Tailwind loader first. Tailwind
  scans our components for class names like `text-4xl` and generates only the
  CSS for classes actually used. `as: "*.css"` says the output is still CSS.
- *If removed:* `@import "tailwindcss"` in `globals.css` would not be processed
  and every utility class would do nothing.

The scaffold also enabled two newer Next.js options (`cacheComponents`,
`partialPrefetching`). I removed them in M0: they change how data is cached and
pre-fetched, and we will only turn on features we can explain when a page
needs them (M6).
