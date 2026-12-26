# Hi, I'm Samarth Taru 👋

**Founder at [BrandFlux](https://brandflux.bolt.host)** — building AI
behavioral intelligence for B2B teams, from Pune, India. Also founder of
Flash Trade International LLP (merchant export/import).

I'm building **Jarvis-style personal AI agents**: systems that can plan a
task, pick the right tools, remember context, and act — starting from a
hard constraint most agent demos ignore: **$0 running cost**. Free-tier
models, free-tier cloud, and safety guards that refuse to spend money.

## What I'm building

- 🤖 **Jarvis AI Agent** — a modular agent core I'm prototyping in the
  open: planner, tool registry, persistent JSON memory, and a zero-cost
  guard that blocks paid models before they can be called. Runs fully
  offline in demo mode, no API key needed.
- 🌐 **Zero-Cost Browser Agent** — a browser-controlling agent that runs
  only on free-tier models, caps its own steps, and stops instead of
  falling back to anything paid.
- 🛡️ **Oracle Always Free Guard** — a small shell guard that watches
  disk, memory, and outbound transfer on a free-tier VPS and stops the
  agent service before usage can cross free limits.
- 🧠 **Cognitive Bias Toolkit** — an open, searchable dataset and CLI of
  well-known cognitive biases and what each one means for marketing and
  product decisions. Born from the behavioral-intelligence work at
  BrandFlux.

## More open-source projects

- [jarvis-approval-gate](https://github.com/shriswamisamarth/jarvis-approval-gate) — human approval gate for AI assistants
- [free-llm-router](https://github.com/shriswamisamarth/free-llm-router) — multi-provider LLM router with honest fallback provenance
- [social-content-queue](https://github.com/shriswamisamarth/social-content-queue) — approval-gated social content draft queue
- [lead-dedupe-toolkit](https://github.com/shriswamisamarth/lead-dedupe-toolkit) — deduplicate sales leads by email, phone, and company
- [trade-document-checklist](https://github.com/shriswamisamarth/trade-document-checklist) — export shipment document checklist
- [export-costing-toolkit](https://github.com/shriswamisamarth/export-costing-toolkit) — deterministic export costing

Contributions welcome — look for good-first-issues.

## How I build

- **Zero-cost by design** — if it can't run on a free tier, it gets a
  guard, a cap, or a redesign. No surprise bills, ever.
- **Agents with brakes** — step caps, model allow-lists, and kill
  switches are features, not afterthoughts.
- **Small, readable, testable** — prototypes you can clone and run in a
  minute, with tests, before any grand architecture.

## Tech I work with

Python · Bash · Linux/systemd · Chromium automation · LLM APIs
(free tiers) · Oracle Cloud Always Free · JSON/RAG pipelines ·
behavioral science for B2B marketing

## Currently

- Prototyping the Jarvis agent core and its tool/memory layer
- Building BrandFlux: AI that helps B2B teams anticipate customer
  decisions and spot psychological barriers before campaign execution
- Exploring how far a genuinely useful personal agent can go on
  strictly $0 infrastructure

## Find me

- GitHub: [@shriswamisamarth](https://github.com/shriswamisamarth)
- BrandFlux: https://brandflux.bolt.host
