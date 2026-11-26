---
id: requirements-gathering
kind: playbook
title: "Requirements intake that produces a mature ticket"
description: "Clarify-gate a task to goal, scope and acceptance criteria before it enters development; agent-to-agent spec negotiation across orgs."
tags: ["requirements", "clarify-gate", "jira", "intake", "sdlc-phase-1"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "tickets enter development without goal, scope or acceptance criteria"
    - "repeated rework because requirements were ambiguous at intake"
    - "cross-organization contracts (APIs/SLAs) are agreed in chat with no single artifact"
  anti_triggers:
    - "a one-line bugfix with an obvious, testable outcome"
    - "a personal project where you are the only stakeholder"
  target_resource: "guru://leadership/engagement"
---

## When this is you
Work starts on tickets that have no goal, no scope, and no acceptance criteria — so it bounces back. Or two organizations are negotiating an API/SLA informally and nobody owns the contract.

## Recommended moves

### Move: a clarify-gate before "ready for dev"
**When:** tickets reach engineering half-specified.
**Essence:** a task does not move until Jira holds a goal, scope and acceptance criteria; project context at L1/L2/L3, human approve, reproducible artifact.
**First source (open):** https://www.dobryakov.com/howto/jira-requirements-elicitation.html
**Boundaries:** see the "risks and applicability" section in the source.

### Move: agents negotiate the spec across a firewall
**When:** two orgs must agree an OpenAPI contract and people keep re-explaining it.
**Essence:** two agents from different companies produce the OpenAPI spec themselves; humans stay out of the loop until there's something to approve.
**First source (open):** https://www.dobryakov.com/howto/bots-discuss-spec.html

## Popular tools
- Spec-Driven intake (specify → clarify → plan), see `guru://playbooks/spec-driven-design`.
- `guru://skills/requirements-auditor` — audit a draft ticket for missing goal/scope/AC.
