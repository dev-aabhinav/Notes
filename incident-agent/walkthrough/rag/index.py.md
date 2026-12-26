# `rag/index.py`

Keeps the database in step with the files.

**`to_sql`** writes a vector as text, `[0.1,0.2]`, which pgvector understands. This saves us another package.

**`save_document`** is the **only** way into the search index. That is important for a promise in this project: evaluation incidents never get in. One door is easier to guard than many.

- **`asyncio.to_thread`**: calculating is work for the CPU. In the main thread, it would stop everything else, including the webhook. (*Waiting* does not block in async code; *calculating* does.)
- **Delete, then insert, in one transaction.** *Without the transaction*, a search in between would find no runbook or half of one. `ON DELETE CASCADE` in the table removes the old chunks together with the document.
- **`zip(..., strict=True)`** raises an error if there are more chunks than vectors. Without `strict`, the rest would silently be missing.

**`load_files`** runs at every start.
- It compares the hash of each file with the stored one. Same hash: nothing to do. So a restart is quick.
- `stored.pop(...)` takes each file off the list. What remains at the end no longer exists as a file and is deleted.
- **`WHERE file_hash IS NOT NULL`**: documents without a hash did not come from files. These will be the real incidents that people resolve in M7. *Without this condition*, every restart would delete them.
- If somebody edits a runbook in the web UI, the text in the database changes and the file does not. The hash stays the same, so the edit survives a restart. If the file changes later, the file wins. That is a decision, not a law of nature.

## `edit_document` (M7)
Saves a new text for a runbook and keeps the *old* hash of the file. At the next start, `load_files` compares this hash with the file, sees no change and leaves your edit alone. *With no hash*, the document would look new, and the file would overwrite your edit. A test restarts the service to check this.
