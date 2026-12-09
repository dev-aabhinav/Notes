# Walkthrough: `server/src/json.cpp` (M7)

## `Utf8Length` (line 12): is this valid UTF-8?
JSON must be valid Unicode text, but a VARCHAR holds any bytes (a visitor can insert anything). So every
string is checked, one character at a time.

| First byte | Length | Payload bits in the first byte |
|---|---|---|
| `0xxxxxxx` | 1 | 7 |
| `110xxxxx` | 2 | 5 |
| `1110xxxx` | 3 | 4 |
| `11110xxx` | 4 | 3 |
| `10xxxxxx` or `11111xxx` | invalid start | |

Each following byte must be `10xxxxxx` and adds 6 bits (line 33). Then three more rules (lines 36-37):
- **Overlong encodings** are invalid: `/` (0x2F) written as 2 bytes `C0 AF`. Real-world filters were
  bypassed this way, which is why the standard forbids them.
- **Surrogates** U+D800..U+DFFF are reserved for UTF-16 and invalid in UTF-8.
- Nothing above **U+10FFFF**.

## `JsonQuote` (line 44)
- `"`, `\`, newline, CR, tab get their short escapes (lines 49-53).
- Other control characters (< 0x20) become `\u00XX` (line 56): JSON forbids them raw.
- Valid UTF-8 sequences are copied as they are (no `\u` escaping of é: it is valid in JSON).
- An invalid byte becomes U+FFFD "�" (3 bytes `EF BF BD`, line 65), and the scan moves on by **one** byte,
  so one bad byte costs one replacement character and the next valid character is kept.

## The writer
- `Separate` (line 76): after a key, no comma; otherwise a comma if the container already has an item;
  then mark it as having one. Every value-writing method calls it first.
- `Double` (line 131): `%.3f`, three decimals (milliseconds with microsecond precision). NaN and infinity
  are not valid JSON numbers, so they become `null`.
- `Val` (line 152): an INTEGER beyond ±2^53 is sent as a **string**. JavaScript stores every number as a
  64-bit double, which has a 53-bit mantissa: 9007199254740993 (2^53 + 1) would arrive as ...992.

## C++ features first used here
- **`std::snprintf`** (`<cstdio>`): formatted printing into a fixed buffer, never writing more than its
  size (unlike `sprintf`, which can overflow the buffer).

## Edge cases
- A huge double (1e300) would not fit the 32-byte buffer; `snprintf` truncates it, giving a wrong but valid
  number. The API's doubles are durations and rates, never near that.
- Truncated UTF-8 at the end of a string (`i + n > s.size()`, line 29) is invalid, so replaced.

## Test
`JsonWriterTest.ProducesValidEscapedJson`: escapes, a control character, an invalid byte replaced, a valid
é kept, 2^53 + 1 as a string, nested array with null/true/string, commas in the right places.

## What breaks if removed
- Without UTF-8 checking: one visitor inserting byte 0xFF makes every response containing that row invalid
  JSON. The browser's `JSON.parse` throws and the console shows nothing at all.
- Without the 2^53 rule: large integers would silently show the wrong value in the browser.
