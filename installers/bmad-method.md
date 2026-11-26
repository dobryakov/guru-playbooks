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
node --version      # BMad 6.12 requires Node >= 20.12.0
npm --version
npx --version
# ensure no conflicting install already exists in the target directory
ls -la .bmad* _bmad* 2>/dev/null || echo "no existing bmad install"
```

If Node is older than 20.12.0, stop and tell the user to upgrade — do not install a Node version manager silently.

## 2. Confirmation (dry-run)
Before running any install command, print:
- the exact command, including the pinned version;
- every file and directory it will create or modify (BMad writes `_bmad/` and a tool-specific skills folder; the official installer prints its own plan — show it verbatim);
- that it runs with the coding tool's permissions.

Then wait for the user to answer "install?". Do not proceed without an explicit yes.

## 3. Install commands
The official stable install (v6.12.x), pinned so the recipe stays reproducible:

```bash
npx --yes bmad-method@6.12.4 install
```

Show the command before running it. Never use `curl ... | bash` or hidden external scripts. If the user explicitly wants the newest v7 workflow instead, the official docs describe a different path (`npx skills add bmad-code-org/BMAD-METHOD/skills/core-tools --skill '*'` plus `bmad setup`) — point them to https://docs.bmad-method.org/start/install-bmad/ rather than improvising it here.

## 4. Smoke-check and wiring to the playbooks
- Verify the install: `npx --yes bmad-method@6.12.4 status` (or the installer's own version/health command), and confirm `_bmad/` exists in the project.
- Then use it together with `guru://playbooks/spec-driven-design` (specify → clarify → plan → tasks → implement) and `guru://skills/architecture-critic` to review the plan before implementation.
