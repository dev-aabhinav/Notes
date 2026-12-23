# `tests/test_repo_rules.py`

## What this file is for
Makes the project's promises automatic: every alert has a runbook entry, every ADR has all its sections, and no secret file is committed. **Hostel:** an inspector checking that every bell has an instruction card beside it.

## Block by block

**`ROOT = Path(__file__).resolve().parent.parent`**: the repo folder, worked out from this file's location. Tests then work from any directory.

**`load_alerts()`**: reads each rules file and keeps entries with an `alert` key. Recording rules, which arrive in M2, use `record` instead and are skipped.
- `yaml.safe_load`, not `yaml.load`: the safe version only builds plain data. The other can be made to run code hidden in a file.

**`ALERTS = load_alerts()`** runs when the file is imported, because `parametrize` needs the list before tests start.

**`test_files_were_found`**: `parametrize` with an empty list **skips** the test rather than failing it. If someone moved the rules folder, everything would look fine while checking nothing. This test prevents that.

**`@pytest.mark.parametrize(...)`**: runs the same test once per alert, each with its own name in the output. A plain loop would stop at the first failure.

**`test_alert_is_actionable`**
- Severity must be one of three known values, so a typo such as `critcal` cannot break routing.
- The runbook link must be exactly right, and the heading must exist. GitHub turns `## TargetDown` into `#targetdown`, hence `.lower()`.
- Headings are compared as whole lines, so `## TargetDownExtra` would not count as `## TargetDown`.

**`test_adr_has_every_section`**: collects all missing headings, so one run shows everything to fix.

**`test_no_env_file_is_tracked`**: asks git which files it tracks. `<=` on sets means "is a subset of".
- *If removed:* `.gitignore` is the only protection, and `git add -f` walks past it.
- *Limit:* it looks at file names, not contents. A password pasted into another file is not caught.

## Added in M3
- **`test_alertmanager_names_only_alerts_that_exist`**: a misspelled name in an inhibition rule is not an error, it just never matches.
- **`test_pool_alert_matches_the_compose_file`**: the alert says 16 because the pool has 20 connections. If someone changes one number, the test asks for the other.
