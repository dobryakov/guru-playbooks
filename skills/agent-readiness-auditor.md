---
id: agent-readiness-auditor
kind: skill
title: "Agent-readiness auditor"
description: "Audit a public origin for AI-agent discoverability (llms.txt, well-known catalogs, MCP card, Markdown/search, Content Signals) and propose a minimal fix plan. Use when making a site agent-ready or interpreting an isitagentready score."
tags: ["agent-ready", "geo", "audit", "llms-txt", "mcp", "discovery"]
requires_capabilities: ["prompts"]
escalation:
  trigger_signals:
    - "the org needs a coherent agent surface across many public products, with ownership and governance unclear"
    - "fake or conflicting discovery metadata is already in production and damaging trust"
  anti_triggers:
    - "a private app with no public hostname"
    - "a one-file static page with no product for agents"
  target_resource: "guru://leadership/engagement"
---

# Agent-readiness auditor (directive)

When asked to improve or audit how AI agents discover a **public** site, follow `guru://playbooks/agent-ready-website`. Work as a clarify-gate, not a feature dump.

1. **Baseline** — Prefer a live scan via [isitagentready.com](https://isitagentready.com/) (or its MCP). If unreachable, probe: `/robots.txt`, `/llms.txt`, `/.well-known/mcp/server-card.json`, `/.well-known/ai-catalog.json`, `/.well-known/api-catalog`, `/.well-known/agent-skills/index.json`, `/.well-known/search?q=test`, `Accept: text/markdown` on `/`, `/auth.md`.
2. **Classify the product** — Content site vs tool/API/MCP. Pick the minimum stack from the playbook’s suggested order; do not chase commerce protocols unless the business sells to agents.
3. **Honesty check** — Fail the audit if OAuth/OIDC metadata is published without a real issuer, or if an MCP card points at a dead endpoint, or if Agent Skills index mirrors a volatile catalog instead of a stable “how to use this product” skill.
4. **Output** — A short table: check → pass/fail → one concrete next action with a **primary public URL** (scanner skill, Cloudflare docs, RFC, or github.com/ilang-ai/agent-ready-geo). Do not invent proprietary tools. Do not implement vendor APIs yourself in this skill — only prescribe.
5. **Stop** — Ready when the user can re-scan and the chosen MVP checks pass; further protocols are optional backlog.
