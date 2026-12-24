# `chaos/inject.py` and `chaos/__main__.py`

## `active`
Makes this possible:
```python
with active(fault):
    ...  # the fault is active here
# and here it is undone, whatever happened
```

- **`@contextmanager`**: turns a function with one `yield` into something for `with`. Everything before `yield` runs at the start, everything after it at the end.
- **`try ... finally`**: the `finally` part always runs, also after an error or Ctrl-C. *This is the most important part of the file.* A fault that stays active would spoil every later measurement, and nobody would notice.
- **`fault.inject()` is inside the `try`**: an injection can fail halfway, for example after changing 20 of 50 users. That must be undone too.
- **The label** holds the fault, the true cause, both times and the catalogue version. `ended` is taken *before* `revert`, because undoing can take half a minute.
- **`chaos/labels/`** is ignored by git and must never be read by the agent.

## `__main__.py`
Three commands: `list`, `run` and `reset`. `argparse` builds the help text and refuses unknown faults, because of `choices=FAULTS`.

`reset` is for the case that this program itself was killed and `finally` could not run.
