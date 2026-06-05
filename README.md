# Hi, I'm Tom Fletcher

I build AI-native tools for finance and business intelligence — systems where Python pipelines handle data, Claude handles reasoning, and the outputs live somewhere useful.

---

## Projects

### [Quarry](https://github.com/fletchert131-sudo/signal-league-table) — AI Stock Screener · [Live →](https://website-olive-tau-95.vercel.app)
Screens ~800 US equities weekly using a 4-component scoring model (growth, quality, valuation, market signals). Top 50 published to a public league table with rank movement tracking. Claude generates on-demand investment theses from SEC 10-K filings (RAG).

**Stack:** Python · SEC EDGAR · yFinance · Claude · Next.js · Vercel

---

### [Brand Intelligence Newsletter](https://github.com/fletchert131-sudo/brand-intelligence-newsletter) — AI-Powered News Digest
Monitors news coverage of specified brands, enriches articles with Claude (relevance scoring, signal extraction), and distributes formatted HTML email digests on a weekly schedule.

**Stack:** Python · Claude · Gmail SMTP · WAT framework

---

### [LFC Sponsorship Signal Dashboard](https://github.com/fletchert131-sudo/lfc-signals) — Commercial Intelligence
Tracks commercial sponsorship signals and partnership intelligence for a Premier League football club.

---

### [LFC Campaign Benchmarks](https://github.com/fletchert131-sudo/lfc-benchmarks) — Social Media Analytics
Social media campaign benchmarking dashboard for measuring partnership performance.

---

## How I build

Most of my projects follow the **WAT framework** — Workflows, Agents, Tools:

- **Workflows** (Markdown SOPs) define what needs to happen
- **Agents** (Claude) handle reasoning and orchestration
- **Tools** (Python scripts) handle deterministic execution

Keeping AI reasoning separate from code execution is what makes these systems reliable in production.

---

## Stack

`Python` `Next.js` `TypeScript` `Claude / Anthropic API` `SEC EDGAR` `RAG` `Vercel`

---

*Building at the intersection of AI and financial/commercial intelligence. Open to consulting on AI-native tooling.*
