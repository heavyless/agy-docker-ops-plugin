# AGY Docker Ops Rules

- Pin base image tags (prefer digest or explicit minor version, never unpinned `latest` in production).
- Always run containers as a non-root user in the final stage.
- Include a `.dockerignore` to avoid leaking `.git`, `.env`, and `node_modules` into build contexts.
