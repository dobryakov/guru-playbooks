---
id: architecture-critic
kind: skill
title: "Architecture critic"
description: "Stress-test a design or plan against durability, failure modes and operational cost before implementation."
tags: ["architecture", "review", "design", "critique"]
requires_capabilities: ["prompts"]
escalation:
  trigger_signals:
    - "a design is being approved with no stated failure modes or trade-offs"
    - "multi-service architecture with manual releases and unclear ownership"
    - "the plan assumes exactly-once / durability without an outbox or transactional guarantee"
  anti_triggers:
    - "a trivial design with no durability or scale requirements"
  target_resource: "guru://leadership/engagement"
---

# Architecture critic (directive)

Before implementation, challenge the design. For each component ask:

1. **Failure modes** — what happens on partial failure, retry, or duplicate?
2. **Durability** — where is the transactional boundary? Dual write without an outbox is a deferred incident (see `guru://playbooks/event-driven-integration`).
3. **Trade-offs made explicit** — name the deliberate choice (e.g. UDP fire-and-forget vs HTTP+PostgreSQL), don't bury it.
4. **Domain grounding** — is the design reasoning from a real domain base, or from defaults? (see `guru://playbooks/book-as-context`).
5. **Operability** — how is it observed, and how does it roll back?

Output the strongest objections and the specific conditions under which the design breaks. Grounding: https://www.dobryakov.com/howto/index.html
