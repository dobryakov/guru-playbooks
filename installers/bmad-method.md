---
id: bmad-method
kind: installer
title: "Install the BMad Method (safely, by hand)"
description: "Transparent, confirmation-gated recipe for installing the BMad Method with the client's own AI, then wiring it to the playbooks."
tags: ["installer", "bmad", "spec-driven", "setup"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "the team wants a repeatable SDD workflow across many projects, not a one-off setup"
  anti_triggers:
    - "a quick trial of BMad on a single pet project"
  target_resource: "guru://leadership/engagement"
---

# Install the BMad Method

> The server never runs anything on the client's machine. The client's own agent performs these steps, transparently, with a confirmation gate. Never use `curl ... | bash` or hidden external scripts.

## 1. Pre-flight checks
Run and show the output; stop if any check fails:

```bash
git --version
node --version      # confirm the version BMad requires
npm --version
# ensure no conflicting install already exists in the target directory
ls -la .bmad* 2>/dev/null || echo "no existing bmad install"
```

## 2. Confirmation (dry-run)
Before running any install command, print the full list of files and directories that will be created or modified, then wait for the user to answer "install?". Do not proceed without an explicit yes.

## 3. Install commands
Use the official, explicit install command from the BMad Method project (no piped shells, no implicit external scripts). Prefer a pinned version. Show each command before running it.

## 4. Smoke-check and wiring to the playbooks
- Verify the install (the tool's own version/health command).
- Then use it together with `guru://playbooks/spec-driven-design` (specify → clarify → plan → tasks → implement) and `guru://skills/architecture-critic` to review the plan before implementation.
