---
name: docker_cleanup
description: "Safely reclaim Docker disk space: images, containers, volumes, and build cache — with risk assessment before acting"
triggers:
  - docker disk space
  - docker cleanup
  - docker prune
  - clean docker
  - docker storage full
  - no space left docker
tools:
  - run_command
  - ask_user
  - notify
---

# Docker Disk Cleanup

## Overview

Reclaim disk space from Docker without deleting anything that's still needed. Always assess first, act second.

## Strategy

### Step 1 — Assess the situation

```bash
docker system df
```

Output shows: images, containers, volumes, build cache — with size and reclaimable amounts.

```bash
df -h /var/lib/docker
```

Check actual disk usage of the Docker data directory.

### Step 2 — Identify what's safe to remove

**Stopped containers** (safe to remove if not needed):
```bash
docker ps -a --filter status=exited --format "table {{.Names}}\t{{.Status}}\t{{.Size}}"
```

**Dangling images** (untagged layers — always safe):
```bash
docker images -f dangling=true
```

**Unused images** (no running container uses them — verify before removing):
```bash
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}\t{{.CreatedSince}}"
```

**Unused volumes** (check before removing — may contain data):
```bash
docker volume ls -f dangling=true
```

### Step 3 — Remove in order of safety

```bash
# 1. Dangling images (safest — no tag, no container uses them)
docker image prune -f

# 2. Stopped containers
docker container prune -f

# 3. Build cache (safe — will just slow next build)
docker builder prune -f

# 4. Unused volumes (caution — confirm no data needed)
docker volume prune -f

# 5. Full system prune (everything unused — confirm with user first)
docker system prune -a --volumes -f
```

### Step 4 — Verify

```bash
docker system df
df -h /var/lib/docker
```

## Rules

- **Never run `system prune -a --volumes` without asking the user first** — it removes all unused images including ones for services that are temporarily stopped
- Dangling images and stopped containers are always safe to remove
- Volumes may contain database data — always confirm before pruning volumes
- Build cache removal just means slower next build — safe
- If disk is at >90%, prioritize build cache and dangling images first — fastest wins

## Quick Reference

| What to remove | Command | Risk |
|----------------|---------|------|
| Dangling images | `docker image prune -f` | None |
| Stopped containers | `docker container prune -f` | Low |
| Build cache | `docker builder prune -f` | Low (slower builds) |
| Unused volumes | `docker volume prune -f` | Medium (check for data) |
| Everything unused | `docker system prune -a --volumes` | High (confirm first) |
