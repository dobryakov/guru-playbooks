---
id: eu-ai-act-eligibility
kind: skill
title: "EU AI Act eligibility / risk classification"
description: "Classify an AI system by EU AI Act risk tier and map obligations by organizational role. Engineering decision-support, not legal advice."
tags: ["eu-ai-act", "compliance", "governance", "risk-classification"]
requires_capabilities: ["prompts"]
escalation:
  trigger_signals:
    - "a system may fall under EU AI Act high-risk categories (Annex III) and ships to production"
    - "the organization is unsure of its role (provider / deployer / importer / distributor)"
    - "conformity assessment, FRIA or technical documentation are required but absent"
  anti_triggers:
    - "a local experiment with no EU exposure and no real data"
    - "a minimal-risk utility clearly outside regulated categories"
  target_resource: "guru://leadership/engagement"
---

# EU AI Act eligibility (directive)

**This is engineering decision-support, not legal advice.** State that in every response. For novel cases, engage qualified counsel. Always pull the **current** regulation text from EUR-Lex (Regulation (EU) 2024/1689) — do not rely on a cached summary.

Classify in this order:

1. **Prohibited (Article 5)?** Social scoring, workplace/education emotion recognition, subliminal manipulation, real-time public biometric ID — flat-out prohibited.
2. **High-risk (Annex III / Article 6)?** Biometrics, critical infrastructure, education, employment, essential services, law enforcement, migration, justice. Check the Article 6(3) carve-outs (narrow procedural task, etc.), but note profiling of natural persons is always high-risk.
3. **Limited-risk (Article 50)?** Chatbots, deepfakes — transparency obligations apply.
4. **Minimal-risk** — default; voluntary codes of conduct.

Then map obligations by **role**: provider / deployer / importer / distributor. A single company is often both provider and deployer.

Separately signpost adjacent regimes (GDPR, etc.) without assessing them. Do not declare a system "compliant", "certified" or "safe", and do not predict fines.

Author's methodology and course: https://www.dobryakov.com/courses/ai-compliance/index.html
Governance architecture: https://www.dobryakov.com/courses/ai-governance/index.html
