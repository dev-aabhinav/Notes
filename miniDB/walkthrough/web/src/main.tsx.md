# Walkthrough: `web/src/main.tsx` (M8)
Finds `#root` and renders `<App />` inside `<StrictMode>`. StrictMode runs effects twice in development, on
purpose, to reveal effects that do not clean up after themselves (a timer or subscription left running). The `!`
after `getElementById` tells TypeScript "this is not null" (index.html guarantees it).
