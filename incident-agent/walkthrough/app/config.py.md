# `app/config.py`

Reads the settings once, at the start, from **environment variables**. That way, passwords are never in the code.

- **`required`** stops the program if a value is missing **or empty**. *Without the check for empty,* `WEBHOOK_SECRET=` would mean that an empty password is the right one.
- **Fail early:** an error at the start is seen at once. The same error in the first incident would be seen in the worst moment.
- **`PUBLIC_URL`** (M7): the service does not know under which address *you* reach it, but the link in the message needs it.
- **The two budgets** (M6) have safe defaults: 5 cents for each incident and 1 dollar for each day.
- **`or 15`**: Docker Compose passes an unset variable as empty text, and `int("")` would crash.
