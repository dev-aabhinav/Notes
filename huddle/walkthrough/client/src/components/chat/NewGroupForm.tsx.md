# `client/src/components/chat/NewGroupForm.tsx`: create a group

A name (required, ≤ 60, same as the server) and checkboxes for friends (the friend list is the
paginated `useGetMyFriendsInfiniteQuery` with Load more). Submit is disabled until there is a name
and at least one friend. On success: close the form and navigate to the new chat. Other members
get it live through `chat:new`.

Concepts: a `fieldset` with a `legend` groups the checkboxes for screen readers; `picked` is an
array of ids updated immutably (`[...picked, id]` / `filter`).

What would break if removed: groups could only be created through the API.
