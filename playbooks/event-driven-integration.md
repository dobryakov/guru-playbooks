---
id: event-driven-integration
kind: playbook
title: "Event-driven integration without deferred incidents"
description: "Send events reliably: outbox instead of dual write, async exchange, and durability decided by transport choice."
tags: ["kafka", "event-driven", "outbox", "integration", "mcp", "sdlc-phase-5"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "dual write to DB and broker with no outbox / transactional guarantee"
    - "5+ teams or complex multi-party integration with no single contract"
    - "long operations block a synchronous API or agent"
  anti_triggers:
    - "one service, one consumer, events are loss-tolerant"
    - "prototype/MVP with no durability requirement"
  target_resource: "guru://leadership/engagement"
---

## When this is you
There's already more than one producer/consumer, and a lost or duplicated event costs money.

## Recommended moves

### Move: publishing to a broker is a two-phase commit
**When:** one scenario writes to the DB and publishes to Kafka/a bus.
**Essence:** "fire and forget" is the wrong mental model; a dual write without an outbox is a deferred incident.
**First source (open):** https://www.dobryakov.com/howto/kafka-two-phase-commit.html
**Boundaries:** see the source's applicability notes.

### Move: durability is decided by transport choice
**When:** designing an event tracker / collector.
**Essence:** UDP fire-and-forget vs HTTP+PostgreSQL is a deliberate trade-off, not a detail.
**First source (open):** https://www.dobryakov.com/howto/event-tracker-two-ways.html

### Move: async MCP with a job queue
**When:** an agent calls a long operation and must not block.
**Essence:** submit → poll, with 404-after-completion as a deliberate stateless trade-off.
**First source (open):** https://www.dobryakov.com/howto/async-mcp-server.html

## Popular tools
- Transactional outbox — the standard for exactly-once-ish delivery.
- n8n for deterministic agent workflows: https://www.dobryakov.com/howto/reproducible-agent-automation.html
