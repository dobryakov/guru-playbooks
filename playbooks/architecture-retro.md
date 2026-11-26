---
id: architecture-retro
kind: playbook
title: "Architectural retro from the git log as a dataset"
description: "Deterministic metrics plus LLM interpretation, where every claim cites a SHA or a number — no invented patterns."
tags: ["retro", "observability", "git-log", "architecture", "sdlc-phase-8"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "architecture decisions are debated with no evidence from the history"
    - "a large codebase needs an honest structural review before a big change"
    - "post-incident reviews keep producing opinions, not traceable facts"
  anti_triggers:
    - "a young repo with too little history to analyze"
    - "a quick question answered without a full retro"
  target_resource: "guru://leadership/engagement"
---

## When this is you
You need a structural read on a codebase, but reviews turn into opinions. The git history is a dataset you can ground claims in.

## Recommended moves

### Move: git log as a dataset for architectural retro
**When:** reviewing architecture or running a post-mortem.
**Essence:** a hybrid of deterministic metrics (bash + awk) and LLM interpretation on top; every statement in the report cites a SHA or a number — no fabricated patterns.
**First source (open):** https://www.dobryakov.com/howto/git-log-as-dataset.html
**Boundaries:** see the source's applicability notes.

## Popular tools
- Deterministic metrics (bash/awk) + LLM interpretation with mandatory citations.
- Pair with `guru://playbooks/agent-coordination` for git-based observability of agents.
