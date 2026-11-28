---
id: frontend-design
kind: installer
title: "Install Anthropic Frontend Design skill (safely, by hand)"
description: "Transparent, confirmation-gated recipe for installing Anthropic's frontend-design skill so agents avoid generic AI aesthetics on web UI work."
tags: ["installer", "frontend", "design", "ui", "anti-slop", "anthropic", "skills"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "the team ships many AI-built UIs that look interchangeable and brand is eroding"
    - "frontend quality standards live only in chat prompts, not as a versioned skill"
  anti_triggers:
    - "backend-only or non-visual work"
    - "a one-off single-file artifact with no design bar"
  target_resource: "guru://leadership/engagement"
---

# Install Anthropic Frontend Design skill

> The server never runs anything on the client's machine. The client's own agent performs these steps, transparently, with a confirmation gate. Never use `curl ... | bash` or hidden external scripts.
>
> **Pointer, not copy:** do not paste or paraphrase the upstream `SKILL.md` into this repo. Open the first sources below when the skill is needed.

## What this is
Anthropic's **frontend-design** agent skill steers coding agents away from generic “AI slop” UI (templated layouts, default palettes/type) toward deliberate visual choices for production web UI — typically React + Tailwind. Catalog entry and install UX: [agenticskills.io/skills/frontend-design](https://agenticskills.io/skills/frontend-design). Canonical skill text: [anthropics/skills …/frontend-design/SKILL.md](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md).

**When:** building or restyling production pages, landing pages, dashboards, or React/HTML/CSS layouts where distinctive design quality matters.
**When not:** backend / non-visual logic; prefer other artifact skills for simple multi-component stateful demos when the catalog says so.
**Boundaries:** Apache-2.0 upstream skill; design decisions stay with the brief — install the skill, then follow its live `SKILL.md`, not a cached summary here.

## 1. Pre-flight checks
Run and show the output; stop if any check fails:

```bash
git --version
node --version
npm --version
npx --version
# detect an existing install (Claude Code path and/or project skills)
ls -la ~/.claude/skills/frontend-design 2>/dev/null || echo "no ~/.claude/skills/frontend-design"
ls -la .claude/skills/frontend-design skills/frontend-design 2>/dev/null || echo "no project-local frontend-design"
```

If Node/npm/`npx` is missing, stop and tell the user to install them — do not install a Node version manager silently.

## 2. Confirmation (dry-run)
Before running any install command, print:
- the exact command;
- that it pulls from `anthropics/skills` (`frontend-design`);
- every directory it will create or modify (tool-specific skills folder — typically under `~/.claude/skills/frontend-design` for Claude Code, or the path the CLI prints);
- that it runs with the coding tool's permissions;
- links the agent must open after install: https://agenticskills.io/skills/frontend-design and https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md

Then wait for the user to answer "install?". Do not proceed without an explicit yes.

## 3. Install commands
Preferred (official skills CLI path advertised by the catalog):

```bash
npx skills add anthropics/skills@frontend-design
```

Show the command before running it. Never use `curl ... | bash` or hidden external scripts.

If the CLI is unavailable or the user wants a manual Claude Code layout, use the transparent sparse clone from the catalog page — show it verbatim, then wait for "install?" again:

```bash
rm -rf /tmp/agenticskills-frontend-design &&
git clone --depth 1 --filter=blob:none --sparse -b main https://github.com/anthropics/skills.git /tmp/agenticskills-frontend-design &&
git -C /tmp/agenticskills-frontend-design sparse-checkout set skills/frontend-design &&
mkdir -p ~/.claude/skills/frontend-design &&
cp -R /tmp/agenticskills-frontend-design/skills/frontend-design/. ~/.claude/skills/frontend-design/
```

For Cursor / other hosts, place the same `SKILL.md` (and sibling files) where that host loads agent skills — do not invent a second skill body.

## 4. Smoke-check and wiring
- Confirm `SKILL.md` exists in the install path and matches upstream (open the GitHub URL; do not re-author the skill).
- On the next visual frontend task, load/follow that skill and keep conventions versioned in-repo via `guru://playbooks/ai-assisted-coding` (rules/skills as toolchain guardrails).
- Pair with `guru://skills/architecture-critic` only when the change is structural (IA, performance, durability) — not for palette/type critique covered by frontend-design itself.
