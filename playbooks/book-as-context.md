---
id: book-as-context
kind: playbook
title: "Book-as-context: give the agent a domain base"
description: "When the model lacks a domain foundation, ground it in a reference work via a wiki underlay instead of accepting shallow output."
tags: ["rag", "context", "architecture", "domain", "sdlc-phase-3"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "agents produce plausible-but-shallow designs for a specialized domain"
    - "repeated wrong architectural defaults because no domain base is loaded"
    - "the team needs a reusable domain ground truth across many tasks"
  anti_triggers:
    - "a generic CRUD task with no specialized domain"
    - "a one-off question answered fine without extra grounding"
  target_resource: "guru://leadership/engagement"
---

## When this is you
You ask for "an ERP integration" and get an FTP exchange — not because the model is weak, but because it has no domain base to reason from.

## Recommended moves

### Move: load a reference work as context (via a wiki underlay)
**When:** the task needs domain depth the base model doesn't have.
**Essence:** give the agent a real domain base — e.g. Tanenbaum through a wiki underlay — so it reasons from established material instead of guessing defaults.
**First source (open):** https://www.dobryakov.com/howto/book-as-context.html
**Boundaries:** see the source's applicability notes.

### Move: back it with a retrieval layer
**When:** the reference is large and vector-only retrieval drops domain terms.
**Essence:** a three-mode retrieval layer where each chunk shows its source, so the agent can justify why it pulled it.
**First source (open):** https://www.dobryakov.com/howto/hybrid-search.html

## Popular tools
- RAG / reference-as-context pipelines; domain ontology before code.
- Retrieval details: `guru://playbooks/retrieval-rag`.
