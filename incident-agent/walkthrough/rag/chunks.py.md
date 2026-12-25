# `rag/chunks.py`

**Chunking** means cutting documents into pieces before searching.

**Why cut at all?** The search describes each text with a single list of numbers. For a whole runbook, that is an average of symptoms, fix and prevention, and an average is not close to anything in particular. A short piece about one thing has a clear meaning.

**Why at headings?** Many projects cut after a fixed number of characters, with some overlap. They must, because their documents have no structure. Ours have, and a cut at a heading never separates a sentence from its explanation. The longest piece has 119 tokens, and the models read up to 512, so nothing is cut off.

- **`Chunk.text` starts with the document's title.** *Without it*, "Restart the container" would look the same in three runbooks.
- **`slug`** makes "How to confirm" into `how-to-confirm`. Together with the document this is a readable ID: `database-down/how-to-confirm`.
- **`split`** refuses documents without a title, without sections or with two equal headings. *Without this check*, a typing error in a runbook would quietly remove it from the search. In M7, the web editor will show this error to the person who types.
- **`re.split(r"^## ", ..., flags=re.MULTILINE)`**: `^` means the start of any line, not only of the text.
