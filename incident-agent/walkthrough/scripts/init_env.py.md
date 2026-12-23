# `scripts/init_env.py`

Creates `.env` with random passwords, so nobody runs the demo with a password that is public on GitHub.

- **Only the standard library**: you can run it before installing anything.
- **`GENERATED`**: the passwords we may invent. `LLM_API_KEY` is not in the list, because a random value would only produce confusing errors later.
- **`secrets.token_hex(16)`**: 128 random bits as 32 characters. `secrets` is made for security, `random` is not.
- **`fill` takes text and returns text**: easy to test without touching files.
- **It refuses to overwrite `.env`**: the database already stores the old password. *If it overwrote the file,* Keycloak could no longer log in to its own database.
- **`chmod(0o600)`**: only you can read the file.
