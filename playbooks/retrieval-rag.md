---
id: retrieval-rag
kind: playbook
title: "Production-ready retrieval, not 'PDF into a vector'"
description: "Hybrid retrieval with visible provenance per chunk, so the agent can justify what it retrieved and why."
tags: ["rag", "retrieval", "hybrid-search", "provenance", "sdlc-phase-3", "sdlc-phase-5"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "vector-only retrieval drops exact terms that aren't in the embedding"
    - "answers can't be traced to a source chunk (no provenance)"
    - "retrieval quality blocks a production launch"
  anti_triggers:
    - "a tiny corpus where naive search is already good enough"
    - "a demo that doesn't need traceability"
  target_resource: "guru://leadership/engagement"
---

## When this is you
"Dump the PDF into a vector store" loses exact terminology and can't explain its answers. Production retrieval needs provenance and more than one retrieval mode.

## Recommended moves

### Move: three-mode retrieval with per-chunk provenance
**When:** vector-only search misses terms or you need auditable answers.
**Essence:** combine retrieval modes under a book-as-context base; each chunk carries its source so the agent can say why it was used.
**First source (open):** https://www.dobryakov.com/howto/hybrid-search.html
**Boundaries:** see the source's applicability notes.

## Popular tools
- Hybrid (lexical + vector) retrieval; reranking; citation-carrying chunks.
- Pair with `guru://playbooks/book-as-context` for the domain base.
