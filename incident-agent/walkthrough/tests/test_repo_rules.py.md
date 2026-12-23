# `tests/test_repo_rules.py`

Tests about the repository itself. They protect rules that people forget: no secrets, complete ADRs, working links.

## Constants
- **`ROOT`**: `__file__` is this file, `.resolve()` gives its full path, and `.parent.parent` goes up from `tests/` to the repo. *Why:* the tests then work from any directory.
- **`ADRS`**: every file in `docs/adr/` whose name starts with a digit, sorted.
- **`ADR_SECTIONS`**: the headings each ADR must have.
- **`SECRET_NAME`**: names ending in `PASSWORD`, `SECRET`, `TOKEN` or `API_KEY`. The `$` means "at the end".
- **`MARKDOWN_LINK`**: matches `](target)`. The brackets in the pattern capture only the target.

## `tracked_files()`
Asks git for the list of files.
- `--cached`: files git already tracks.
- `--others --exclude-standard`: new files that are not ignored. *If left out,* a new page with a broken link would pass until after you had committed it.
- `check=True`: raise an error if git fails. *If removed,* a failure would give an empty list, and the tests would pass without checking anything.

*Why not search the folders directly?* That would also find `.venv/` and your real `.env`, which are allowed to exist on your machine.

## The tests
- **`test_no_env_file_is_tracked`**: the only file starting with `.env` may be `.env.example`. `.gitignore` can be bypassed with `git add -f`; this test still notices.
- **`test_example_secrets_are_empty`**: `line.partition("=")` splits at the first `=`. For a comment line without `=`, `separator` is empty and the line is skipped. The test collects names only, so a leaked value is not printed in the public CI log by our own code.
- **`test_adr_numbers_have_no_gaps`**: the first four characters of each name must be 1, 2, 3 and so on. It catches a missing number in the middle and a number used twice. It cannot notice that the *last* ADR was deleted.
- **`test_adr_has_every_section`**: `parametrize` runs the test once per ADR, so a failure names the file. `ids` makes that name readable. It compares whole lines, so a heading mentioned inside a sentence does not count.
- **`test_relative_links_point_to_real_files`**: skips web links and links within a page, removes any `#section`, and checks that the file exists. It gathers all broken links before failing, so you can fix them in one go.

Comparing with an empty list, as in `assert broken == []`, makes pytest print what was in the list. `assert not broken` tells you the same thing less clearly.

## What these tests do not prove
A passing ADR test means the headings exist, not that the reasoning is good. The secret test knows four name endings; it is not a full secret scanner.
