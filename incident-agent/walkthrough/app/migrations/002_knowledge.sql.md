# `app/migrations/002_knowledge.sql`

- **`CREATE EXTENSION vector`** switches on pgvector, which adds the column type `vector`.
- **`documents`**: one row for each runbook or note, with its full text. `kind` may only have two values, and the database checks that.
- **`file_hash`** is empty for documents that did not come from a file.
- **`chunks`**: the pieces that are searched. `vector(384)`: the length belongs to the model. With another model, this column and all vectors must be made again.
- **`words ... GENERATED ALWAYS AS`**: PostgreSQL calculates the word stems itself whenever the text changes. *Without it*, our code would have to remember, and one day it would forget.
- **`PRIMARY KEY (document_id, section)`**: a section exists once in each document.
- **No index**, on purpose. See `search.py.md`.
- **`found_documents`** copies the text instead of pointing to it. If someone improves a runbook next week, today's diagnosis must still show what it was based on. A hospital keeps a copy of the letter as well, not a note saying "see letter".
- **`search_question`** is stored so that a strange result can be explained later.
