---
name: service_down
description: "Systematic investigation and recovery of a down Linux service — diagnose before restarting"
triggers:
  - service down
  - service not running
  - systemd failed
  - service crashed
  - unit failed
  - service unreachable
tools:
  - run_command
  - read_file
  - notify
  - ask_user
---

# Service Down Investigation

## Overview

A service is down. Do not restart blindly — find out why first, or it will crash again in 5 minutes.

## Strategy

### Step 1 — Confirm the failure

```bash
systemctl status <service>
```

Note: active state, exit code, PID, when it failed.

```bash
systemctl is-active <service>   # simple active/failed check
systemctl is-enabled <service>  # will it start on reboot?
```

### Step 2 — Read the logs

```bash
# Last 100 lines from this boot
journalctl -u <service> -n 100 --no-pager

# Since the last failure
journalctl -u <service> --since "1 hour ago" --no-pager

# Full logs from last boot (if it crashed early)
journalctl -u <service> -b -1 --no-pager | tail -50
```

Look for: exception stack traces, permission errors, port conflicts, missing files, config parse errors.

### Step 3 — Check dependencies

```bash
# What does this service depend on?
systemctl list-dependencies <service>

# Are those dependencies running?
systemctl status <dependency>
```

Common: database not ready, network not up, volume not mounted.

### Step 4 — Check resources

```bash
df -h                          # disk full?
free -h                        # OOM?
ss -tlnp | grep <port>         # port already in use?
ls -la /etc/<service>/         # config files exist and readable?
```

### Step 5 — Fix and restart

Only restart once the root cause is known and addressed:

```bash
systemctl restart <service>
systemctl status <service>

# Watch live to confirm it stays up
journalctl -u <service> -f
```

### Step 6 — Prevent recurrence

```bash
# Ensure it restarts automatically
systemctl enable <service>

# Check Restart= policy in unit file
systemctl cat <service> | grep -i restart
```

## Common Root Causes

| Symptom in logs | Cause | Fix |
|-----------------|-------|-----|
| `Permission denied` | Wrong file ownership | `chown`/`chmod` the file |
| `Address already in use` | Port conflict | Find and stop the conflicting process |
| `No such file or directory` | Missing config or binary | Restore file or fix path in unit |
| `Connection refused` (to DB) | Database not ready | Fix dependency order in unit file |
| `Out of memory` | OOM kill | Free memory or increase limits |
| Exit code 1 immediately | App crash on startup | Read app logs for exception |

## Rules

- Never restart without reading logs first — the cause will repeat
- If the service keeps crashing in a loop, check `StartLimitIntervalSec` in the unit file
- A service that was working yesterday and stopped today → check `journalctl` for the exact failure time and correlate with system events
- If you change the unit file, run `systemctl daemon-reload` before restart

## Quick Reference

| Task | Command |
|------|---------|
| Full status | `systemctl status <service>` |
| Recent logs | `journalctl -u <service> -n 100` |
| Live logs | `journalctl -u <service> -f` |
| Restart | `systemctl restart <service>` |
| Enable on boot | `systemctl enable <service>` |
| Reload unit file | `systemctl daemon-reload` |
