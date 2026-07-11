<h1 align="center">Tom Fletcher</h1>
<p align="center"><em>Founder of <a href="https://pulsarai.co.uk">Pulsar</a>, an AI implementation agency for UK businesses.</em></p>

---

I founded Pulsar to help established UK businesses put AI to work properly. An engagement starts with education on what AI can genuinely do for your business, then a full audit of how the work runs today, then the quick wins you can implement immediately, and from there the agent systems that carry real workload. Digital redesign is part of the engagement when you want it.

The engineering behind that has one rule: **every number a customer relies on is computed by deterministic, tested code.** The AI drafts, interprets and orchestrates around that spine, and anything that posts, prices, pays or sends waits for a human yes. That is what makes these systems safe to run unattended.

---

## Selected work

The production systems below are proof of how I build. They live in private repositories alongside client work; a walkthrough is available on request.

### Quarry · autonomous equity research engine
Screens ~800 US equities every week through a four-factor scoring model (growth · quality · valuation · market signal), publishes a rank-tracked league table, and generates investment theses from SEC 10-K filings through a retrieval-augmented Claude pipeline.
**Python · SEC EDGAR · Claude · Next.js · Vercel**

### Agent Foundry · multi-agent build system
A gated team of specialised Claude agents (engineer, designer, critic, security, product tester) that takes work from spec to shipped against an explicit quality bar: code review, security audit and a real user-flow test before anything is called done.
**Claude Agent SDK · TypeScript · orchestration**

### Transfer Window · deterministic executive-move tracker
Watches eight free primary sources (SEC 8-K filings, regulatory feeds, trade press) for executive moves, runs the candidates through keyboard-first human triage, and composes a branded weekly digest. No AI in the detection path by design; built to do the job of a £3,000+/yr subscription product.
**TypeScript · Next.js · SEC full-text search · GDELT**

### a11ygent · EU accessibility-compliance platform
Automated WCAG / European Accessibility Act auditing: crawls a site, evaluates it against the standard, and produces a remediation report ahead of the EAA enforcement deadline.
**Python · crawler · compliance engine**

---

## How I build

Every system keeps a strict separation I call **Workflows · Agents · Tools**:

| Layer | Role | Built with |
|-------|------|-----------|
| **Workflows** | Versioned runbooks that define what must happen | Markdown SOPs |
| **Agents** | Reasoning, judgement, orchestration | Claude |
| **Tools** | Deterministic, testable execution | Python · TypeScript |

Reported figures are reproducible because code computes them; the model never does. Approval gates sit in front of every action with a blast radius.

---

## Stack

`Python` · `TypeScript` · `Next.js` · `Claude / Anthropic API` · `Claude Agent SDK` · `RAG` · `SEC EDGAR` · `Supabase` · `Vercel`

---

<p align="center"><em>Bringing UK businesses into the light with AI. Engagement enquiries via <a href="https://pulsarai.co.uk">pulsarai.co.uk</a>.</em></p>
