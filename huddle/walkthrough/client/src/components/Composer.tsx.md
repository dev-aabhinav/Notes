# `client/src/components/Composer.tsx`: write a post

## What it does
Textarea + up to 4 images with previews, a character counter, and a Post button.

## Concepts first used here

### Object URLs for previews
`URL.createObjectURL(file)` gives a `blob:` URL pointing at a file in memory, so `<img src>` can show
it before upload. Each URL keeps the file in memory until `URL.revokeObjectURL` is called.

### `useMemo` + `useEffect` cleanup
- `useMemo(() => images.map(createObjectURL), [images])`: recompute URLs only when the selection
  changes, not on every keystroke in the textarea.
- `useEffect(() => () => previews.forEach(revoke), [previews])`: the function returned from the
  effect runs when `previews` changes or the component unmounts, freeing the old URLs.
- Caveat: React may call a `useMemo` function twice in StrictMode (development), creating one extra
  URL that is never revoked. Harmless in practice (development only, freed on page unload).

### Client checks vs server checks
5 MB and 4 images are checked here for **instant feedback**; the server enforces them again
(multer limits, magic-byte check). Never trust the client: anyone can call the API directly.

### `.unwrap()`
Turns the mutation result into a promise that rejects on error, so `try { await ... } catch {}` reads
naturally. The error message itself is rendered from the hook's `error`.

## Block by block
- `onPick`: reject oversize files; keep at most 4 (`slice`); warn if more were picked.
- `e.target.value = ''`: lets the user pick the same file again after removing it (otherwise the
  input sees "no change" and fires nothing).
- `accept="image/jpeg,image/png,image/webp,image/gif"`: filters the file picker (a hint, not a check).
- Submit: `text.trim()`; on success clear text and images. The feed updates because `createPost`
  invalidates `Feed`.
- `empty` disables Post when there's neither text nor image (server would reply 400 anyway).
- Hidden `<label>` "Post text": the textarea's accessible name, used by tests.

*Remove the revoke cleanup and:* every picked photo stays in memory until the tab closes.
