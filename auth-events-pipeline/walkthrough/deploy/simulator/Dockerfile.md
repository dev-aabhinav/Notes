# `deploy/simulator/Dockerfile` and `.dockerignore`

## Dockerfile
A **Dockerfile** is the recipe for an image; each instruction adds a layer.

```dockerfile
FROM python:3.12-slim
```
Start from the official slim Python image (Debian with Python, few extras).
3.12 matches ADR 0004.

```dockerfile
ENV PYTHONUNBUFFERED=1
```
Python buffers output when it isn't writing to a terminal; in a container that
means log lines appear late or are lost on a crash. This makes `print` output
appear immediately in `docker compose logs`.

```dockerfile
WORKDIR /app
COPY simulator/ simulator/
```
Work in `/app` and copy only the simulator package. No `pip install`: the
simulator uses only the standard library (ADR 0016), so the image builds with
no network access beyond pulling the base image.

```dockerfile
USER nobody
```
Run as an unprivileged user. If the process were compromised, it couldn't write
system files in the container. *Remove it:* runs as root; nothing visibly
breaks, but the blast radius grows.

```dockerfile
ENTRYPOINT ["python", "-m", "simulator"]
CMD ["forever"]
```
`ENTRYPOINT` is the fixed program; `CMD` is the default argument, replaced by
whatever you pass: `docker compose run --rm simulator run --mode spike`
runs `python -m simulator run --mode spike`. The JSON-array ("exec") form runs
Python directly (no shell), so `docker stop` signals reach Python.

## .dockerignore
Like `.gitignore`, but for the **build context** (the files sent to Docker
when building). Listing `.env`, `secrets/` and `.git/` means a careless
`COPY . .` in any future Dockerfile can never bake secrets or history into an
image that might be pushed to a registry. It also keeps the context small
(`.venv` alone is large).
