---
id: requirements-auditor
kind: skill
title: "Requirements auditor"
description: "Audit a draft ticket or spec for a missing goal, scope, acceptance criteria and testability before it enters development."
tags: ["requirements", "clarify-gate", "audit", "intake"]
requires_capabilities: ["prompts"]
escalation:
  trigger_signals:
    - "tickets repeatedly enter development without goal, scope or acceptance criteria"
    - "rework is driven by ambiguous requirements across many teams"
  anti_triggers:
    - "a one-line change with an obvious, testable outcome"
  target_resource: "guru://leadership/engagement"
---

# Requirements auditor (directive)

When reviewing a task or spec, act as a clarify-gate. Check, in order, and report what's missing:

1. **Goal** — the outcome in one sentence. If absent, stop and ask.
2. **Scope** — what's in and explicitly out.
3. **Acceptance criteria** — falsifiable, testable conditions.
4. **Context levels** — project context at L1/L2/L3 so the task is self-contained.
5. **Reproducibility** — the result should be a reviewable artifact, not a chat.

Do not start implementation while goal, scope or acceptance criteria are missing. Produce a short "ready / not ready" verdict with the exact gaps.

Method and a reference implementation (jira-clarify-bot): https://www.dobryakov.com/howto/jira-requirements-elicitation.html
