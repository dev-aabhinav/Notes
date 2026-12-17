# `client/src/components/UserRow.tsx`: one user in a list

Avatar + name + @username linking to the profile, an optional `extra` text ("3 mutual friends") and
optional `actions` (Accept/Decline buttons) on the right. Used by friends, requests, suggestions,
search and the story viewers list.

- Props as `React.ReactNode` ("slots"): the row doesn't know about friendships; callers pass in
  whatever buttons they need. One layout, many uses.
- `min-w-0` + `truncate`: inside flexbox, children don't shrink below their content by default;
  `min-w-0` allows it so long names end in "…" instead of pushing the buttons off screen.
- Actions sit **outside** the `<Link>`: a button inside a link is invalid HTML and clicking it would
  also navigate.
