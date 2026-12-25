# `app/config.py`

Reads the settings once, at the start, from **environment variables**. That way, passwords are never in the code.

- **`required`** stops the program if a value is missing **or empty**. *Without the check for empty,* `WEBHOOK_SECRET=` would mean that an empty password is the right one.
- **Fail early:** an error at the start is seen at once. The same error in the first incident would be seen in the worst moment.
- **`or 15`**: Docker Compose passes an unset variable as empty text, and `int("")` would crash.
