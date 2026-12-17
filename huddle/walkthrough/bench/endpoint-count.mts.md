# `bench/endpoint-count.mts`: counting REST endpoints from the code

## What this file is for
Prints every `METHOD /path` the API serves and the total, which is 57. The README quotes this
number, so it must be generated, never counted by hand.

## Concepts first used here

### Express's router tree
Each `app.use('/api/chats', router)` adds a **layer** to the app's stack. A layer either:
- holds a **route** (`router.get('/:id', ...)`), which is an endpoint with methods, or
- holds a whole **router** with its own stack, which the script walks into.

### The Express 5 snag, and monkey-patching
Express 5 no longer stores the mount path string (`'/api/chats'`) on the layer, so walking the
tree alone gives `/:id`, not `/api/chats/:id`. The script temporarily **monkey-patches**
`Router.prototype.use`: it wraps the original function so that each call also notes its path on
the layers it creates. Then it calls the real `buildApp()` and restores the original.

Monkey-patching means replacing a function at runtime. It is fine in a measuring script, and
avoided in app code.

### Cross-check
`grep -cE "router\.(get|post|put|patch|delete)\(" server/src/routes/*.ts` also gives 57. Two
independent methods agree.

## What would break if removed
- The patch: paths without their `/api/...` prefix, and grouping by area would be wrong.
- Restoring the original `use`: harmless here, since the script exits, but it is good hygiene.
