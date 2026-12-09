# Walkthrough: `server/include/minidb_server/json.h` (M7)

**Library analogy.** A form-filling clerk: you say "start a list", "here is a name", "here is a number",
"end the list", and the clerk writes the punctuation (brackets, commas, quotes) for you, never forgetting
a comma and never letting a stray character spoil the form.

- The API only **writes** JSON. Requests carry SQL as plain text or query parameters (ADR 0034), so there is
  no JSON parser anywhere in the server.
- Usage example in the header comment (lines 8-13).
- `has_item_` (line 52): one boolean per open object/array: "has something been written in it yet?"
  That is all the writer needs to know where commas go. It is a `std::vector<bool>` used as a stack.
- `after_key_` (line 53): right after `Key("x")` the next value needs no comma.
- `Val(const Value&)` (line 44): a SQL value: `null`, a number, or a string.
- `JsonQuote` (line 57) is public because the SSE code and tests use it directly.

**Design choice.** A hand-written writer (170 lines) instead of a library (nlohmann/json, RapidJSON):
one less dependency, and every byte the API sends is code that can be explained. The cost: no
compile-time check that `BeginObject` and `EndObject` match; a mismatch produces invalid JSON, which the
tests would catch.
