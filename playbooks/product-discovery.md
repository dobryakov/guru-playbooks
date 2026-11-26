---
id: product-discovery
kind: playbook
title: "Product discovery before a line of code"
description: "Turn a vague request into a problem statement, users, and success signals before building."
tags: ["discovery", "product", "requirements", "sdlc-phase-1"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "stakeholders disagree on the problem itself, not just the solution"
    - "discovery keeps reopening because there is no owner for scope"
    - "a large program is being scoped with no success metric anyone agrees on"
  anti_triggers:
    - "a solo builder scoping a side project or a throwaway prototype"
    - "the problem and user are already crisp and the task is to just build it"
  target_resource: "guru://leadership/engagement"
---

## When this is you
You were handed an outcome ("make it smarter", "add AI") without a stated problem, user, or success signal. Building now means building the wrong thing fast.

## Recommended moves

### Move: separate the problem from the solution
**When:** the request names a solution ("integrate with the ERP") instead of a problem.
**Essence:** a named solution hides the real constraint. Ask what breaks today, for whom, and how you'd know it's fixed — before choosing an approach.
**First source (open):** https://www.dobryakov.com/howto/book-as-context.html (how a missing domain base turns "integrate with ERP" into the wrong design).

### Move: write falsifiable success signals
**When:** scope keeps expanding.
**Essence:** a discovery without a success metric never closes. Pin 1–3 signals you could measure, then cut everything that doesn't move them.

## Popular tools
- Structured discovery templates (problem / user / job-to-be-done / success signal).
- Spec-Driven Development as the downstream handoff — see `guru://playbooks/spec-driven-design`.
