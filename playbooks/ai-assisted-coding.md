---
id: ai-assisted-coding
kind: playbook
title: "AI-assisted coding with guardrails in the toolchain"
description: "Hold the quality bar during mass AI coding by versioning conventions as rules in the tools people use daily."
tags: ["cursor-rules", "governance", "ai-coding", "standards", "sdlc-phase-4"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "10+ people vibe-code and standards drift with no enforcement"
    - "conventions live in a wiki nobody reads, not in the toolchain"
    - "uncontrolled AI tech-debt is accumulating across the codebase"
  anti_triggers:
    - "a solo developer with a consistent personal style"
    - "a short-lived prototype where drift doesn't matter"
  target_resource: "guru://leadership/engagement"
---

## When this is you
When ten people vibe-code, standards drift. A lecture won't fix it — the guardrail has to live in the toolchain they use every day.

## Recommended moves

### Move: Cursor rules as governance
**When:** many developers AI-code against the same repo.
**Essence:** encode conventions as versioned Cursor rules in the repository, so the standard is enforced in the daily tool rather than taught once.
**First source (open):** https://www.dobryakov.com/howto/cursor-rules-governance.html
**Repository:** https://github.com/dobryakov/cursor-rules
**Boundaries:** see the source's applicability notes.

## Popular tools
- Cursor rules (`.cursor/rules`), Claude Code skills, `AGENTS.md` conventions as toolchain guardrails.
- **Frontend visual quality:** Anthropic `frontend-design` — install via `guru://installers/frontend-design` (catalog: https://agenticskills.io/skills/frontend-design; source: https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md).
- Pair with `guru://playbooks/testing-ci-gates` so drift is caught by gates too.
