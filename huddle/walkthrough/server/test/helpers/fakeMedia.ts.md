# `server/test/helpers/fakeMedia.ts`: a pretend Cloudinary for tests

## What this file is for

`FakeMediaStore` implements the same `MediaStore` interface as `CloudinaryMediaStore` but just
records calls in arrays. `fakePng(size)` makes a buffer that starts with the PNG signature.

**Hostel analogy.** A practice photo studio that writes "received photo #1" in a notebook instead
of printing anything, so you can check later exactly what was sent and thrown away.

## Concepts first used here

### Test double (fake)
An object that stands in for a real dependency. A **fake** has a working, simplified
implementation (here: arrays). Because `createApp` takes `media` as a parameter (dependency
injection), tests pass the fake; no network, no account, deterministic ids (`huddle/avatars/fake-1`, `-2`, ...).

### Why `fakePng` is enough
Our server only checks the first 8 bytes, and the fake never decodes the image. `size` lets the
413 test build a buffer of exactly 5 MB + 1 byte.

## How tests use it
`expect(media.uploads).toHaveLength(1)`, `expect(media.destroyed).toEqual([oldId])`: assert on
side effects that, in production, happen at Cloudinary.

## What it can't catch
Real Cloudinary errors, credentials, actual transforms. Those are checked once by hand when the
owner creates the Cloudinary account (M8 deployment checklist).
