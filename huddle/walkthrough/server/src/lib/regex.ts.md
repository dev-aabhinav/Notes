# `server/src/lib/regex.ts`: escape user text before putting it in a regex

## What this file is for

One function, `escapeRegex(text)`, that puts a backslash before every character that has a
special meaning in a regular expression, so user input is matched literally.

**Hostel analogy.** You ask the office to find residents whose name "starts with `a*`". A clerk who
treats `*` as "anything" hands you everyone. The careful clerk reads `*` as just the character `*`.

## Concepts first used here

### Regular expression special characters
`. * + ? ^ $ { } ( ) | [ ] \` all mean something: `.` = any character, `*` = repeat, `^` = start, etc.

### ReDoS (regular-expression denial of service)
Some patterns, like `(a+)+$`, make a backtracking regex engine try an exponential number of ways to
match on a string like `aaaaaaaaaaaaaaaaaaaaaaaa!`. One request can pin a CPU for seconds or
minutes. If users can send patterns, they can do this on purpose.

## Block by block
```ts
return text.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
```
- `[ ... ]` a set of characters to find; `g` = all of them, not just the first.
- `'\\$&'`: `$&` means "the matched character"; `\\` is one literal backslash. So `.` → `\.`.

The search then builds `^` + escaped text, so it only ever means "starts with this exact text".

*Remove the escaping and:* searching `.*` returns every user (test checks it returns none), and a
crafted pattern could slow MongoDB's regex engine.

## Tests (`unit.media.test.ts`, `users.test.ts`)
`^a\.\*` doesn't match `abc` but matches `a.*x`; searching `.*` through the API returns nothing.
