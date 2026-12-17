# `.dockerignore`: what never goes into a Docker build

## What this file is for
When you run `docker build`, Docker first sends the "build context" (the folder) to the builder.
This file lists what to leave out:
- `node_modules` and `dist`: rebuilt inside the image, and the host's copies may hold binaries
  built for another OS;
- `.env` files, which hold secrets (`.env.example` is kept);
- `.git`, coverage reports, Playwright reports and `bench/tmp`.

## What would break if removed
- A slow build that uploads hundreds of MB.
- Worse: a `.env` with real secrets could be copied into an image layer, where anyone with the
  image can read it.
