# `pkg/store/channels.go`

The `Channel` type (a user's public page `/c/{handle}`) and three queries,
built the same way as users (column list + `scanChannel`).

- `ChannelByHandle`: for the public channel page.
- `ChannelByOwner`: for `/api/me`.
- `UpdateChannel(ownerID, name, description)`:
  ```sql
  UPDATE channels AS c SET name = $2, description = $3 WHERE c.owner_id = $1 RETURNING ...
  ```
  The row is chosen by `owner_id`, which the handler takes from the session.
  There is no way to pass a channel ID, so **a user can only ever edit their
  own channel**: authorization built into the query's shape. *If it took a
  channel ID from the request,* every update would need an extra ownership
  check, and forgetting it once would be an "insecure direct object reference"
  vulnerability.

Tests: `TestChannels` in `store_test.go`.
