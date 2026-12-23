# `simulator/people.py`

## What this file is for
Invents 200 users.

- **`random.Random(42)`**: a private generator with a fixed seed. The same people appear every time, so after a restart user001 still has the same IP address.
- **IP addresses** come from three ranges reserved for documentation (RFC 5737). They belong to nobody.
- **`.test`** is reserved too, so no email could ever reach a real person.
- **`uses_browser`**: about 70% use the web app, the rest the mobile app.
- **`# noqa: S311`**: ruff warns that `random` is unsafe for secrets. This is fake data, so we switch that warning off for one line and say why.

Some users share an address. That is realistic: a whole hostel can sit behind one IP. It matters later, because "many failures from one IP" is not always one attacker.
