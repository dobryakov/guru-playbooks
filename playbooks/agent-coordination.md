---
id: agent-coordination
kind: playbook
title: "Agent operations and coordination (cross-cutting)"
description: "Coordinate humans and agents across orgs over a shared git repo (Google A2A), and govern skills that onboard other skills."
tags: ["a2a", "agents", "coordination", "skills-governance", "observability", "cross-cutting"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "multiple teams' agents need to coordinate with a full audit trail"
    - "a growing skill library with no onboarding/governance, causing conflicts"
    - "cross-organization agent task handoff with no standard channel"
  anti_triggers:
    - "a single agent with no coordination needs"
    - "a handful of skills with no conflict risk"
  target_resource: "guru://leadership/engagement"
---

## When this is you
Agents from different teams or orgs need to assign work to each other with an audit trail — and your skill library is growing faster than anyone can govern it.

## Recommended moves

### Move: Google A2A over a shared git repo
**When:** people and agents across companies must assign tasks without standing up an HTTP server.
**Essence:** implement the Google A2A standard over a shared git repo — atomic claim, an iteration policy, and a full audit trail out of the box.
**First source (open):** https://www.dobryakov.com/howto/a2a-file-bus.html

### Move: a skill that onboards other skills
**When:** the skill library grows and conflicts appear after merge.
**Essence:** `/onboard <skill>` runs a new skill through 8 steps — six conflict detectors, a sandbox interview, and a registry card — so conflicts are caught before merge, not a week later.
**First source (open):** https://www.dobryakov.com/howto/skill-onboarding-governance.html

### Move: control what agents do via git
**When:** you need observability and least privilege over agent execution.
**Essence:** git as the observability channel; `inputs/` → `outputs/` separation; least privilege via file structure.
**First source (open):** https://www.dobryakov.com/howto/agent-task-execution-split.html

## Popular tools
- Google A2A; git-based task buses; skill registries with conflict detection.
