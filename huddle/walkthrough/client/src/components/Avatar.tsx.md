# `client/src/components/Avatar.tsx`: picture or initials

## What it does
Shows the user's picture, or their initials on a coloured circle when there is none.

## Block by block
- `SIZES ... as const` + `size?: keyof typeof SIZES`: the prop only accepts `'sm' | 'md' | 'lg'`,
  derived from the object, so adding a size is one edit.
- Picture: `lg` uses the 320 px URL, `sm`/`md` the 96 px one. The server builds both from one
  Cloudinary id (ADR 0013), so a 32 px header avatar never downloads a large image.
- `alt=""`: decorative. The name is always shown next to the avatar or on the link's `aria-label`,
  so a screen reader saying "image" would only add noise.
- `loading="lazy"`: the browser delays off-screen images (long friend lists).
- Initials: first letters of up to two words; `'?'` for an empty name.
- Colour: sum of character codes `% 6` picks a hue. Deterministic: the same name always gets the same
  colour, on every device, with no stored setting. Not cryptographic, it doesn't need to be.
- `aria-hidden="true"` on the initials for the same reason as `alt=""`.
