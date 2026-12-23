# `simulator/__main__.py`, `Dockerfile` and `requirements.txt`

`python -m simulator` runs `__main__.py`.

- **`os.environ["DEMO_CLIENT_SECRET"]`** with square brackets: crash at once if it is missing. `.get(...)` with a default is used only where a default makes sense. A clear crash at the start is better than 401 errors for an hour.
- **`timeout=10`**: give up after ten seconds. *Without a limit,* visits would pile up without end when Keycloak hangs.
- **`max_connections=None`**: no limit on connections. *With the default of 100,* visits would start queueing inside the simulator during an outage, and traffic would drop.
- **`async with httpx.AsyncClient(...)`**: closes all connections at the end.
- **httpx's log level is set to WARNING**: otherwise it logs every single request.

## `Dockerfile`
- **`COPY requirements.txt` first, then the code**: Docker reuses finished steps. When only the code changes, the packages are not installed again.
- **`USER nobody`**: if someone took over this process, they would not be root in the container.
- **`python -u`**: write output immediately. *Without it,* log lines sit in a buffer and appear late or never.

`.dockerignore` keeps `.env` out of the build. *Without it,* the secrets would be sent to Docker with every build.
