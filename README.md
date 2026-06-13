<h1 align="center">Tom Fletcher</h1>
<p align="center"><em>AI-native systems engineer — I build autonomous software that reasons, decides, and ships on its own.</em></p>

---

I design **agentic systems** where deterministic code and large-language-model reasoning are cleanly separated: Python pipelines move and validate data, Claude handles judgement and orchestration, and the output lands somewhere that earns its keep. The result is software that runs unattended, recovers from bad input gracefully, and scales from one user to ten thousand on the same architecture.

My work spans the full stack of an AI-native operation — a fleet of specialised Claude agents that build, review, and harden production code overnight under a budget ledger; RAG pipelines grounded in primary-source filings; and conversion-focused Next.js front-ends with bespoke design systems. No templates, no AI-default look.

---

## Selected work

### [Quarry](https://github.com/fletchert131-sudo/quarry) — autonomous equity research engine
Screens ~800 US equities every week through a four-factor scoring model (growth · quality · valuation · market signal), publishes a live, rank-tracked league table, and generates on-demand investment theses straight from SEC 10-K filings via a retrieval-augmented Claude pipeline.
**Python · SEC EDGAR · yFinance · Claude · Next.js · Vercel**

### [Agent Foundry](https://github.com/fletchert131-sudo/agent-foundry) — multi-agent build system
A gated team of specialised Claude agents (engineer, designer, critic, security, product-tester) that take work from spec to shipped against an explicit quality bar — code review, security audit, and a real user-flow test before anything is called done.
**Claude Agent SDK · TypeScript · orchestration**

### [a11ygent](https://github.com/fletchert131-sudo/a11ygent) — EU accessibility-compliance platform
Automated WCAG / European Accessibility Act auditing — crawls a site, evaluates against the standard, and produces a remediation report ahead of the EAA enforcement deadline.
**Python · crawler · compliance engine**

### [Brand Intelligence Newsletter](https://github.com/fletchert131-sudo/brand-intelligence-newsletter) — AI news-monitoring digest
Monitors coverage of named brands, enriches each article with Claude (relevance scoring, signal extraction), and ships a formatted HTML digest on schedule.
**Python · Claude · Gmail SMTP**

---

## How I build

Every system follows a strict separation I call **Workflows · Agents · Tools**:

| Layer | Role | Built with |
|-------|------|-----------|
| **Workflows** | Markdown SOPs that define *what* must happen | Versioned runbooks |
| **Agents** | Reasoning, judgement, orchestration | Claude / Anthropic API |
| **Tools** | Deterministic, testable execution | Python · TypeScript |

Keeping reasoning out of the code path — and the code path out of the reasoning — is what makes these systems reliable enough to run in production without a human watching.

---

## Stack

`Python` · `TypeScript` · `Next.js` · `Claude / Anthropic API` · `Claude Agent SDK` · `RAG` · `SEC EDGAR` · `Supabase` · `Vercel`

---

<p align="center"><em>Building at the intersection of autonomous agents and real-world finance &amp; commercial intelligence. Open to consulting on AI-native systems.</em></p>
