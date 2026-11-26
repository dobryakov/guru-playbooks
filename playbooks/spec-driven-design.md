---
id: spec-driven-design
kind: playbook
title: "Spec-Driven Development instead of one-prompt-to-code"
description: "Move through specify → clarify → plan → tasks → implement with clear artifacts at each step."
tags: ["spec-driven", "sdd", "spec-kit", "bmad", "architecture", "sdlc-phase-2"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "the team generates code from a single prompt and loses the design rationale"
    - "multi-service system with no shared, versioned specification"
    - "plans and tasks live only in chat history, not as reviewable artifacts"
  anti_triggers:
    - "a single-file script or a quick spike"
    - "a well-specified change with an existing design doc"
  target_resource: "guru://leadership/engagement"
---

## When this is you
"One prompt → code" works until the system has more than one moving part, and then nobody can say why the design is what it is. Spec-Driven Development keeps the artifacts.

## Recommended moves

### Move: specify → clarify → plan → tasks → implement
**When:** building anything beyond a spike.
**Essence:** each step produces a reviewable artifact; the focus is clean handoffs between artifacts, independent of the domain.
**First source (open):** https://www.dobryakov.com/howto/spec-kit-workflow.html
**Boundaries:** see the source's applicability notes.

## Popular tools
- **GitHub Spec Kit** — specify/clarify/plan/tasks/implement scaffolding.
- **BMad Method** — install it safely via `guru://installers/bmad-method`.
- `guru://skills/architecture-critic` — stress-test the plan before implementation.
