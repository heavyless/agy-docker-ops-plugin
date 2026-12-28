---
name: dockerfile-hardener
description: Audit and refactor Dockerfiles for minimal image size, fast layer caching, and non-root container security.
---

# Dockerfile Hardening Checklist

1. **Multi-Stage Build**: Separate build-time toolchains from the minimal runtime stage (`distroless`, `alpine`, or `slim`).
2. **Layer Caching**: Copy lockfiles (`package-lock.json`, `Cargo.lock`, `pyproject.toml`) and install dependencies before copying source code.
3. **Non-Root User**: Create a dedicated UID/GID and set `USER` before `ENTRYPOINT`/`CMD`.
4. **Signals & Health**: Use JSON-array `EXEC` form for `CMD`/`ENTRYPOINT` so `SIGTERM` propagates cleanly; add `HEALTHCHECK` when appropriate.
5. **Context Hygiene**: Ensure `.dockerignore` excludes secrets, build artifacts, and VCS metadata.
