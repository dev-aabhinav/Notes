# `deploy/chat/receiver.py`

A pretend chat app of 25 lines. It prints each message, so you can try everything without an account.

It uses only Python's standard library. So the container needs no image of its own: the normal Python image and this one file are enough.

**`0.0.0.0`** means "listen to all networks of this container". That sounds open, but Docker Compose publishes no port for it, so only the agent can reach it.
