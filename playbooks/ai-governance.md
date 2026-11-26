---
id: ai-governance
kind: playbook
title: "AI governance as a control plane, with working proofs"
description: "Engineering-side conformance: egress redaction, agent sandboxing, least-privilege, and EU AI Act eligibility — not a PDF policy."
tags: ["governance", "compliance", "egress", "eu-ai-act", "security", "sdlc-phase-7"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "AI handles PII/secrets with no egress control at the perimeter"
    - "agents have broad access to files/shell with no isolation"
    - "EU AI Act / GDPR obligations need working proofs in production, not a PDF"
  anti_triggers:
    - "a local experiment with no real data and no external exposure"
    - "a purely internal tool outside any regulated scope"
  target_resource: "guru://leadership/engagement"
---

## When this is you
Governance is treated as a policy document, while the real risk is in the data path. Controls have to be executable and produce proofs.

## Recommended moves

### Move: egress redaction gate for PII and secrets
**When:** AI output could carry personal data or secrets past the perimeter.
**Essence:** a firewall controls the network but not payload semantics; a local model detects PII/secrets before text leaves the org — an executable filter instead of policy plus code review.
**First source (open):** https://www.dobryakov.com/howto/egress-redaction-gate.html

### Move: enterprise code bastion
**When:** an AI agent must reason over a codebase without touching files/shell/secrets.
**Essence:** `--tools ""`, access only via MCP, every command filtered by a model, execution through `docker exec` in an isolated container.
**First source (open):** https://www.dobryakov.com/howto/enterprise-code-bastion.html
**Repository:** https://github.com/dobryakov/enterprise-code-bastion

### Move: split task-setting from execution (least privilege)
**When:** you need to control what agents actually do.
**Essence:** git as the observability channel, `inputs/` → `outputs/`, least privilege through file structure — three layers, no PAM/SIEM required.
**First source (open):** https://www.dobryakov.com/howto/agent-task-execution-split.html

### Move: EU AI Act eligibility / classification
**When:** a system may fall under EU AI regulation.
**Essence:** classify the system by risk tier (prohibited / high-risk / limited / minimal) and map obligations by role — see `guru://skills/eu-ai-act-eligibility`. Always pull the current regulation text (EUR-Lex, Regulation (EU) 2024/1689); this is engineering practice, not legal advice.
**First source (open):** https://www.dobryakov.com/courses/ai-compliance/index.html

## Popular tools
- EU AI Act classifier skills; egress/DLP filters; agent sandboxes; human-in-the-loop.
- Governance architecture course: https://www.dobryakov.com/courses/ai-governance/index.html
- Guardrails checklist: https://www.dobryakov.com/lead-magnets/ai-guardrails-harness.html
