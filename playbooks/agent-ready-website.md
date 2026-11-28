---
id: agent-ready-website
kind: playbook
title: "Make a public website discoverable and usable by AI agents"
description: "Ship machine-readable discovery (llms.txt, well-known catalogs, MCP card, Markdown/search for agents) so agents find and use your product without scraping HTML."
tags: ["agent-ready", "geo", "llms-txt", "mcp", "well-known", "discovery", "cross-cutting"]
requires_capabilities: []
escalation:
  trigger_signals:
    - "the product is public but agents cannot discover MCP/API without a human pasting a URL"
    - "marketing wants AI citations/traffic while the origin has no agent surface beyond HTML SEO"
    - "multiple agent protocols are half-implemented and contradict each other (fake OAuth, stale skill lists)"
  anti_triggers:
    - "an internal tool with no public origin and no agent clients"
    - "a throwaway landing with no product surface for agents"
  target_resource: "guru://leadership/engagement"
---

## When this is you
Your site is built for browsers, but buyers and users increasingly send **AI agents** to research, connect, and act. Agents do not want a hero carousel — they want predictable discovery files, Markdown, a search endpoint, and (when you have one) an MCP card. SEO alone is not that surface.

**Do not invent fake OAuth** if the product is public. Prefer an honest `auth.md` («no auth») over fabricated issuer metadata. Prefer a **stable project skill** over mirroring a changing playbook library into `/.well-known/agent-skills/`.

## Recommended moves

### Move: score the gap, then fix with the scanner’s own skills
**When:** you do not know what is missing on your origin.
**Essence:** run [isitagentready.com](https://isitagentready.com/) (or its MCP `scan_site` tool). Each failing check links a SKILL.md under `https://isitagentready.com/.well-known/agent-skills/` — feed those skills to your coding agent instead of improvising.
**First source (open):** https://blog.cloudflare.com/agent-readiness
**Tool:** https://isitagentready.com/
**Skills index:** https://isitagentready.com/.well-known/agent-skills/index.json
**Boundaries:** the score is a checklist of emerging standards, not a guarantee of AI citations or traffic.

### Move: publish `llms.txt` as the human-readable map for models
**When:** agents need a short “what is this site / what to read” without crawling.
**Essence:** serve `/llms.txt` (and optionally `/llms-full.txt`) per llmstxt.org — product summary, primary URLs, connect instructions.
**First source (open):** https://llmstxt.org/
**Boundaries:** not a substitute for live MCP tools or an OpenAPI; treat it as a reading list.

### Move: declare Content Signals in `robots.txt`
**When:** you care how crawlers may use the content after fetch (search vs train vs agent input).
**Essence:** add `Content-Signal:` under relevant `User-agent` blocks (`search`, `ai-input`, `ai-train`). For an agent-facing product, typically allow search + ai-input; set train deliberately.
**First source (open):** https://contentsignals.org/
**Related:** https://blog.cloudflare.com/content-signals-policy/
**Boundaries:** signals are preferences, not access control; combine with real auth when needed.

### Move: Markdown for Agents (content negotiation)
**When:** agents fetch pages and burn tokens on HTML chrome.
**Essence:** honor `Accept: text/markdown` with `Content-Type: text/markdown` (optional `x-markdown-tokens`). On Cloudflare, enable Markdown for Agents; otherwise serve a parallel `.md` (or generate) at the edge/origin.
**First source (open):** https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/
**Boundaries:** keep HTML as the browser default; do not break humans.

### Move: Search for Agents
**When:** agents would otherwise crawl many pages to find one fact.
**Essence:** expose `GET /.well-known/search?q={query}` returning Markdown results, advertise with `<meta name="agent:endpoint" …>` (and YAML `agent:` front-matter on Markdown responses). Cloudflare AI Search can provision this; otherwise implement a thin search over your docs/playbooks.
**First source (open):** https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
**Boundaries:** return retrieved passages, not a hallucinated answer page.

### Move: MCP Server Card when you have (or will have) an MCP
**When:** Cursor/Claude/other clients should discover your MCP without a pasted URL.
**Essence:** publish `/.well-known/mcp/server-card.json` (SEP-1649 / evolving SEP-2127): `serverInfo`, transport URL, capabilities. Point the card only at a **real** endpoint.
**First source (open):** https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2127
**Charter:** https://modelcontextprotocol.io/community/server-card/charter
**Boundaries:** a card without a working server is worse than no card.

### Move: ARD / AI Catalog as the domain-level index
**When:** one domain exposes MCP, OpenAPI, skills, or A2A and agents start from the hostname only.
**Essence:** serve `/.well-known/ai-catalog.json` (`specVersion`, `host`, `entries` with `urn:air:…`, media `type`, exactly one of `url`/`data`, 2–5 `representativeQueries`). Advertise via `Agentmap:` in robots.txt and/or `<link rel="ai-catalog">`.
**First source (open):** https://agenticresourcediscovery.org/
**Spec / model:** https://github.com/ards-project/ard-spec · https://github.com/Agent-Card/ai-catalog
**Boundaries:** this is an envelope pointing at artifacts — not the artifacts themselves. Do not confuse with RFC 9727 `api-catalog`.

### Move: API Catalog (RFC 9727) for HTTP APIs
**When:** you have documented HTTP APIs (OpenAPI) agents should find without scraping a docs portal.
**Essence:** serve `/.well-known/api-catalog` as `application/linkset+json` with `service-desc` (OpenAPI), `service-doc`, optional `status`. Add RFC 8288 `Link` headers on the homepage (`rel="api-catalog"`, etc.).
**First source (open):** https://www.rfc-editor.org/rfc/rfc9727
**Link header format:** https://www.rfc-editor.org/rfc/rfc8288
**Boundaries:** catalog links must resolve; dead OpenAPI links fail scanners and trust.

### Move: Agent Skills Discovery index (stable entry, not a dump of everything)
**When:** you want agents to fetch a skill from your origin via a well-known path.
**Essence:** publish `/.well-known/agent-skills/index.json` (schema v0.2.0) with `name`, `type`, `description`, `url`, `digest` (`sha256:…`). Prefer **one durable “what is this product / how to connect” skill**; point agents at live MCP/`list_catalog` for a changing library.
**First source (open):** https://github.com/cloudflare/agent-skills-discovery-rfc
**Skill format:** https://agentskills.io/
**Boundaries:** digests must match served bytes; do not require clients to execute bundled scripts by default.

### Move: WebMCP for in-browser agent actions
**When:** the valuable actions live on the page (copy config, search, open a section) and the visitor’s agent runs in the browser.
**Essence:** `document.modelContext.registerTool()` (fallback `navigator.modelContext`) with name, description, JSON Schema, execute; or declarative `toolname` / `tooldescription` on forms.
**First source (open):** https://webmachinelearning.github.io/webmcp/
**Explainer:** https://github.com/webmachinelearning/webmcp/blob/main/declarative-api-explainer.md
**Boundaries:** feature-detect; no-op when the API is absent.

### Move: honest auth discovery
**When:** scanners ask for OAuth/OIDC metadata or `auth.md`.
**Essence:** if the API/MCP is **public**, publish `/auth.md` stating no registration/keys and how to connect — do **not** fake `/.well-known/openid-configuration`. If protected, publish RFC 8414 / RFC 9728 metadata and (optionally) Auth.md registration flows for real.
**First source (open):** https://workos.com/auth-md · https://www.rfc-editor.org/rfc/rfc8414 · https://www.rfc-editor.org/rfc/rfc9728
**Boundaries:** fabricated issuers mislead agents and break trust.

### Move: DNS-AID only when you control DNSSEC
**When:** you want discovery even before HTTP (DNS-first agents).
**Essence:** publish `_agents` namespace SVCB/HTTPS records (e.g. `_index._agents`, `_catalog._agents` TXT with catalog URL) and sign the zone.
**First source (open):** https://datatracker.ietf.org/doc/draft-mozleywilliams-dnsop-dnsaid/
**Related:** https://www.rfc-editor.org/rfc/rfc9460
**Boundaries:** without DNSSEC, validating resolvers cannot trust the data; skip until ops is ready.

### Move: automate the checklist with a public agent skill (optional)
**When:** a coding agent should apply the whole readiness stack to a repo/site.
**Essence:** use a published skill that targets the isitagentready checks (llms.txt, Markdown, WebMCP, MCP card, catalogs, etc.) rather than re-deriving the checklist.
**First source (open):** https://github.com/ilang-ai/agent-ready-geo
**Also:** skills directory entries such as “Agent Ready Cloudflare” that wrap the same scanner
**Boundaries:** review generated OAuth “coming soon” stubs before shipping; never publish credentials.

## Suggested order (minimum viable agent-ready origin)

1. `robots.txt` (AI bots + Content Signals) + `sitemap.xml`
2. `/llms.txt`
3. Markdown negotiation **or** a solid `index.md` alternate
4. If you have MCP → Server Card + ARD entry; if you have HTTP API → OpenAPI + `api-catalog`
5. `/.well-known/search` when content volume warrants it
6. One Agent Skills index entry that explains the product
7. WebMCP for the one or two actions that matter on the page
8. Re-scan with isitagentready; ignore commerce checks (x402/MPP/…) unless you sell to agents

## Popular tools
- **Scanner / skills:** [isitagentready.com](https://isitagentready.com/), its MCP, and per-check SKILL.md files under `/.well-known/agent-skills/`
- **Edge features:** Cloudflare [Markdown for Agents](https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/), [Search for Agents](https://developers.cloudflare.com/ai-search/how-to/search-for-agents/), AI Crawl Control / Content Signals
- **Specs:** [llmstxt.org](https://llmstxt.org/), [contentsignals.org](https://contentsignals.org/), [RFC 9727](https://www.rfc-editor.org/rfc/rfc9727), [Agent Skills Discovery RFC](https://github.com/cloudflare/agent-skills-discovery-rfc), [ARD](https://agenticresourcediscovery.org/), [WebMCP](https://webmachinelearning.github.io/webmcp/), [Auth.md](https://workos.com/auth-md)
- **Implementation skill (third-party):** [ilang-ai/agent-ready-geo](https://github.com/ilang-ai/agent-ready-geo)
- Pair with `guru://playbooks/ai-governance` when the agent surface touches PII or regulated use, and `guru://playbooks/agent-coordination` when you also expose A2A.
