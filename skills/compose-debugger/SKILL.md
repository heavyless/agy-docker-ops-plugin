---
name: compose-debugger
description: Diagnose Docker Compose startup failures, networking DNS issues, port conflicts, and volume permission errors.
---

# Docker Compose Debugger

1. Inspect container states: `docker compose ps -a`.
2. Tail failing service logs: `docker compose logs --tail=100 <service>`.
3. Check dependency readiness: verify `depends_on` uses `condition: service_healthy` where needed.
4. Check networking: confirm services share a network and connect via service name (not `localhost`).
5. Check bind-mount permissions against the container's runtime UID/GID.
