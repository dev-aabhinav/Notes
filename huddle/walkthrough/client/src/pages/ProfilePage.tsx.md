# `client/src/pages/ProfilePage.tsx`: someone's profile

## What it does
Header (big avatar, name, @username, bio, friend count, join date), the relationship button or "Edit
profile", and Posts/Friends tabs, all limited by the profile's privacy.

## Block by block
- `useGetProfileQuery(username)`: cached per username (tag `Profile:<username>`).
- `USER_NOT_FOUND` → "No user called @x"; other errors → alert.
- `detailsVisible`: computed **by the server** (public profile, friend, or yourself). When false, the
  server has already left out bio/friend count (fields absent, not empty). The client shows "visible to
  friends only" and no tabs; even if someone forced the tabs to show, the posts and friends endpoints
  answer 403 `PROFILE_PRIVATE`.
- Join date: `toLocaleDateString(undefined, { month: 'long', year: 'numeric' })` uses the browser's
  language ("December 2026").
- Tabs: `role="tablist"`, `role="tab"`, `aria-selected`, so assistive tech announces them as tabs.
  (A full ARIA tabs pattern also has arrow-key navigation and `tabpanel`s; this is the simple
  version.)
- `UserPosts` and `UserFriends` are separate components so their queries only run when their tab is
  shown (hooks run when the component renders).

## Known small issue
Going from one profile to another via a link reuses the same component, so the selected tab carries
over (you stay on "Friends"). Harmless; fix would be `key={username}` on the page or resetting on change.

## Updated in M5: Message button
For friends, a **💬 Message** button next to the friend button. It calls `openDirectChat(username)`
(creates the chat the first time, returns the existing one afterwards) and navigates to
`/chats/<id>`. Shown only when `relationship === 'friends'`, matching the server's friends-only rule.
