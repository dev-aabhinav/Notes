# `deploy/vm/make_env.py`

## What this file is for
Writes `.env` from `.env.example`, replacing every `CHANGE_ME` with a new
random secret in the format that setting needs. It runs on the demo VM at
first boot, and you can use it on your laptop too.

**Plain English.** The new building needs keys for every door. Instead of
cutting them somewhere else and posting them over:
- the locksmith cuts them **inside the building**;
- they go in a drawer only the caretaker can open;
- if the drawer already has keys, the locksmith **never cuts new ones**,
  because the locks were already set to the old keys.

```mermaid
flowchart LR
    EX[.env.example] --> R[render: replace CHANGE_ME,<br/>apply KEY=VALUE overrides]
    R --> Q{.env exists?}
    Q -->|yes| K[leave it alone]
    Q -->|no| W[create .env, mode 600]
```

## Concepts
- **`secrets` module**: Python's source of cryptographically strong
  randomness (not `random`, which is predictable).
- **Fernet key**: Airflow encrypts stored connections with Fernet, which
  needs exactly 32 random bytes written as URL-safe base64.
- **File mode 600**: only the owner can read or write the file.
- **`O_EXCL`**: "create, and fail if it already exists". It also closes the
  gap between checking whether the file exists and creating it.

## Block by block
- **`ALPHABET`**: letters and digits only. Some passwords end up inside a
  URL (Airflow's database connection string), where `@`, `/` or `:` would
  need escaping and could break parsing.
- **`secret_for(key)`**: picks the format per setting:
  - the Fernet key for `AIRFLOW_FERNET_KEY`;
  - 64 hex characters for the HMAC and signing keys;
  - a 32-character password for everything else.
- **`render(example, overrides)`**: goes line by line.
  - Comments stay as they are.
  - A `KEY=VALUE` line takes its override if one is given, otherwise a new
    secret if its value is `CHANGE_ME`, otherwise it is unchanged.
  - **An override for a key that isn't in the file raises `ValueError`**:
    a typo like `GRAFANA_PUBLISH_ADRESS=0.0.0.0` must fail loudly, not
    leave Grafana private while you think it's public.
- **`main`**: if `.env` exists, it prints a note and returns 0, so a re-run
  of `setup.sh` is harmless. Otherwise it opens the file with
  `O_CREAT | O_EXCL` and mode `0o600`. The file is private from its first
  byte; there's no moment when it's readable by others before a chmod.

## Edge case met for real
While testing `setup.sh`, the first run used the same Compose project name
as the existing stack. It reused old database volumes, the new passwords
didn't match, and the migration failed with `password authentication failed
for user "pipeline"`. That is exactly why `main` never overwrites `.env`:
- PostgreSQL sets a password only when the data folder is first created;
- after that, `.env` and the database must keep agreeing.

## Tests (`tests/unit/test_make_env.py`)
- Every `CHANGE_ME` value is replaced, and comments and other settings are
  kept.
- Formats: the Fernet key decodes to 32 bytes, `IP_HASH_KEY` is 64 hex
  characters, and the Airflow DB password is letters and digits.
- All secrets differ from each other and between two runs.
- An override wins, and a misspelt key is refused.
- The file has mode 600, and a second `main` leaves it byte-for-byte
  unchanged.

## What breaks if you remove it
- You'd fill in 12 secrets by hand on the VM (or copy them in, which means
  they travel).
- A careless re-run that rewrote `.env` would lock the stack out of its own
  databases.
