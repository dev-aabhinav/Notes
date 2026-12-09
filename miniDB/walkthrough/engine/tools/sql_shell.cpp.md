# Walkthrough: `engine/tools/sql_shell.cpp` (M6)

`minidb_sql <prefix>`: opens the database (recovery runs), one `Session`. With `-c "..."` runs a script;
otherwise reads lines until one ends with `;`, then runs what was collected. `isatty` decides whether to
print prompts (interactive) or not (piped script). Prints `QueryResult::Format()` and the time.
