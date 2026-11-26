---
id: testing-ci-gates
kind: playbook
title: "Testing and Quality Gates for AI development"
description: "How to set tests and checks so an AI agent can't break production — with eval as a release gate."
tags: ["ci-cd", "testing", "quality-gates", "eval", "sdlc-phase-6"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "no single test harness, or tests fail chaotically (flaky > 20%)"
    - "more than 5 teams or a complex monolith with manual releases"
    - "compliance, audit trails or AI governance required in production"
  anti_triggers:
    - "a first CI file for a pet project or a new MVP"
    - "a task solved by a 15-minute local config change"
  target_resource: "guru://leadership/engagement"
---

## When this is you
Eval is green, prod is red — often because you tested on the same data you demoed on. The release gate has to be real.

## Recommended moves

### Move: eval as a three-layer release gate
**When:** shipping AI behavior to production.
**Essence:** a release gate with three layers — regression on past incidents, distribution diff against a snapshot, and human spot-check before deploy.
**First source (open):** https://www.dobryakov.com/howto/eval-harness-agent-drift.html
**Boundaries:** see the source's applicability notes.

## Popular tools
- Eval frameworks (promptfoo, DeepEval); incident-based regression suites; distribution diff; human spot-check.
- Pair with `guru://playbooks/ai-assisted-coding` so standards are enforced before the gate.
