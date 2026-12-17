# `client/src/pages/SettingsPage.tsx`: picture, profile, password, account

## What it does
Four independent cards, each its own small component with its own mutation state:
1. **AvatarSection**: upload or remove the picture.
2. **ProfileSection**: name, username, bio (160), privacy (public / friends only).
3. **PasswordSection**: change password.
4. **DangerSection**: log out everywhere; delete account (password + confirm).

## Concepts first used here

### PATCH sends only what changed
```ts
const changes = Object.fromEntries(
  Object.entries(form).filter(([key, value]) => value !== me[key]),
);
```
`Object.entries` → `[key, value]` pairs → keep the changed ones → back to an object. Why: PATCH
means "change these fields"; sending unchanged ones is noise, and the server rejects an empty body.
If nothing changed, no request. Tested: typing a bio sends exactly `{ bio: 'Builds things.' }`.

### Initial state from props, and the remount bug
`useState({ name: me.name, ... })` uses `me` only on the **first** render. Later changes to `me`
don't reset the form, which is what we want while the user types.

The first version put `key={me.name + me.username + ...}` on `ProfileSection`, so that the form would
reset when the account changed. But saving changes the account → the key changes → React throws away
the component and mounts a new one → the mutation's `isSuccess` is lost → **"Saved." never showed**.
Found during the manual browser walkthrough. Fix: no key; after a successful save, `setForm(...)` from
the user the server returned (which also shows the server's normalisation, e.g. lowercased username).
A regression test now checks for "Saved.".

Lesson: a `key` change means "this is a different component": all its state, including hook state
like mutation results, is discarded.

### `fieldset` + `legend` for radio groups
Groups the two radios under one question that screen readers read with each option.

### `role="status"`
"Saved." is announced politely (doesn't interrupt), unlike `role="alert"` for errors.

## Block by block
- Avatar: hidden file input inside a styled `<label>` (clicking the label opens the picker);
  `e.target.value = ''` allows choosing the same file again. `setAvatar` syncs the account into the
  auth slice, so the header avatar changes at once.
- Password: after success the server revoked every other session and returned a new one for this tab
  (`storeSession`), so you stay logged in here.
- Delete: `window.confirm` + password (the server re-checks it). Success → `loggedOut` + cache reset →
  redirect to login. All your posts, likes, comments, stories and images are removed server-side
  (`deleteUserContent`).
