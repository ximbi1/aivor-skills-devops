---
name: disk_alert
description: "Investigate and resolve high disk usage on Linux — find what's filling the disk and clean safely"
triggers:
  - disk full
  - disk usage high
  - no space left
  - filesystem full
  - disk alert
  - storage 90%
tools:
  - run_command
  - notify
  - ask_user
---

# High Disk Usage Investigation

## Overview

Disk is filling up. Find what's consuming space, understand why, then clean safely. Do not delete blindly.

## Strategy

### Step 1 — Overview

```bash
df -h
```

Identify which filesystem is affected (`/`, `/var`, `/home`, a mounted volume).

### Step 2 — Find the big consumers

```bash
# Top directories at root level
du -sh /* 2>/dev/null | sort -rh | head -15

# Drill into the largest one (e.g. /var)
du -sh /var/* 2>/dev/null | sort -rh | head -10

# Keep drilling until you find the culprit files
du -sh /var/log/* 2>/dev/null | sort -rh | head -10
```

### Step 3 — Check for common culprits

**Logs:**
```bash
du -sh /var/log/* | sort -rh | head -10
ls -lh /var/log/*.log | sort -k5 -rh | head -10
```

**Docker:**
```bash
docker system df 2>/dev/null
du -sh /var/lib/docker/
```

**Journal:**
```bash
journalctl --disk-usage
```

**Large files anywhere:**
```bash
find / -xdev -type f -size +500M 2>/dev/null | sort -k1 -rh
```

**Core dumps:**
```bash
find / -xdev -name "core" -o -name "*.core" 2>/dev/null
ls -lh /var/lib/systemd/coredump/ 2>/dev/null
```

**Deleted files still open:**
```bash
lsof +L1 2>/dev/null | awk '{print $7, $9}' | sort -rh | head -10
```

### Step 4 — Clean safely

```bash
# Old logs (keeps last 7 days)
journalctl --vacuum-time=7d

# Limit journal size
journalctl --vacuum-size=500M

# Rotate and compress logs
logrotate -f /etc/logrotate.conf

# Docker cleanup (see docker_cleanup skill)
docker system prune -f

# APT cache (Debian/Ubuntu)
apt-get clean

# Remove old kernels (Ubuntu)
apt-get autoremove --purge
```

### Step 5 — Verify and monitor

```bash
df -h
du -sh /* 2>/dev/null | sort -rh | head -10
```

## Rules

- Never delete files you don't recognize — identify them first
- If a deleted file is still held open by a process, freeing it requires restarting that process
- Logs filling `/var/log` usually means a service is in a crash loop — fix the service, not just the logs
- Docker image accumulation is the #1 cause on CI/CD hosts — set up regular `docker image prune` cron

## Quick Reference

| What | Command |
|------|---------|
| Filesystem overview | `df -h` |
| Biggest dirs | `du -sh /* \| sort -rh \| head -15` |
| Biggest files | `find / -xdev -type f -size +100M 2>/dev/null` |
| Journal size | `journalctl --disk-usage` |
| Clean journal | `journalctl --vacuum-time=7d` |
| Docker usage | `docker system df` |
| Files deleted but open | `lsof +L1` |
