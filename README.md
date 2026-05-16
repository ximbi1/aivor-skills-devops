# aivor-skills-devops

Community skills for [Aivor](https://github.com/eugeniysoto/neurocode) — DevOps & infrastructure workflows.

## Skills included

| Skill | Triggers | What it does |
|-------|----------|--------------|
| `k8s_debug` | crashloopbackoff, pod crashing, oomkilled | Debug failing Kubernetes pods systematically |
| `docker_cleanup` | docker disk space, no space left docker | Safely reclaim Docker disk space with risk assessment |
| `service_down` | service down, systemd failed, unit failed | Investigate and recover a down Linux service |
| `disk_alert` | disk full, no space left, storage 90% | Find what's consuming disk space and clean safely |
| `ssl_cert_check` | ssl certificate, cert expiry, https not working | Check SSL cert validity, expiry, and chain |

## Install

```bash
# Install all skills
aivor skill install ximbi1/aivor-skills-devops

# Install a specific skill
aivor skill install ximbi1/aivor-skills-devops k8s_debug
```

Or from inside NeuroCode IDE:
```
/skill-install ximbi1/aivor-skills-devops
```

## How skills work

Skills are Markdown files with YAML frontmatter. When a trigger phrase appears in your message, Aivor automatically injects the skill's workflow into the session — no manual activation needed.

You can also activate manually: `/skill k8s_debug debug the api pod`

## Contributing

Skills follow the standard format:

```markdown
---
name: skill_name
description: "One sentence"
triggers:
  - trigger phrase
tools:
  - run_command
---

# Skill content here
```

PRs welcome.
