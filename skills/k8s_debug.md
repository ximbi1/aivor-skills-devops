---
name: k8s_debug
description: "Debug crashlooping, pending, or OOMKilled pods in Kubernetes with a systematic root-cause approach"
triggers:
  - crashloopbackoff
  - pod crashing
  - kubernetes debug
  - k8s pod failing
  - oomkilled
  - pod pending
  - pod not starting
tools:
  - run_command
  - read_file
  - notify
---

# Kubernetes Pod Debugging

## Overview

Systematic approach to diagnosing failing pods. Never assume the cause — always collect evidence first.

## Strategy

### Step 1 — Identify the scope

```bash
kubectl get pods -A | grep -v Running | grep -v Completed
```

Note: namespace, pod name, status (CrashLoopBackOff / Pending / OOMKilled / Error), restart count.

### Step 2 — Get pod details

```bash
kubectl describe pod <pod> -n <namespace>
```

Look for:
- `Events` section at the bottom — most crashes are explained here
- `Limits` / `Requests` — OOMKill happens when memory limit is hit
- `Image` — wrong tag or pull error
- `Liveness/Readiness probe` — failed probe causes restart loop

### Step 3 — Get logs

```bash
# Current logs
kubectl logs <pod> -n <namespace>

# Previous crash logs (most useful for CrashLoopBackOff)
kubectl logs <pod> -n <namespace> --previous

# If multi-container pod
kubectl logs <pod> -n <namespace> -c <container>
```

### Step 4 — Check node resources

```bash
kubectl describe node <node-name> | grep -A 10 "Allocated resources"
kubectl top nodes
kubectl top pods -n <namespace>
```

### Step 5 — Correlate with recent changes

```bash
kubectl rollout history deployment/<name> -n <namespace>
kubectl get events -n <namespace> --sort-by='.lastTimestamp' | tail -20
```

## Common Patterns

| Symptom | Most likely cause | Fix |
|---------|-------------------|-----|
| CrashLoopBackOff, exit code 1 | App error on startup | Check `--previous` logs for exception |
| CrashLoopBackOff, exit code 137 | OOMKilled | Increase memory limit or fix memory leak |
| Pending, no node | Resource exhaustion | `kubectl describe node` → check allocatable |
| Pending, no node | Taint/toleration mismatch | Check node taints vs pod tolerations |
| ImagePullBackOff | Wrong tag or private registry | Check image name and imagePullSecrets |
| Liveness probe failing | App slow to start | Increase `initialDelaySeconds` |

## Rules

- Always read `--previous` logs before the current ones for CrashLoopBackOff
- Never restart a pod without knowing why it crashed — the cause will repeat
- If exit code is 137, it's always OOM — check memory usage trend before raising limits
- Check events namespace-wide, not just for the pod — node pressure shows up there

## Quick Reference

| Situation | Command |
|-----------|---------|
| All failing pods | `kubectl get pods -A \| grep -v Running` |
| Why did it crash | `kubectl logs <pod> --previous` |
| What Kubernetes thinks | `kubectl describe pod <pod>` |
| Is the node full | `kubectl top nodes && kubectl describe node` |
| Recent changes | `kubectl rollout history deployment/<name>` |
