## Mitch Kunar

AI Delivery Lead and Claude Certified Architect – Professional. I work the way a forward deployed engineer does: I embed with a customer's operations team, find the work that's costing them the most time, and ship AI agents into their live systems. That covers everything from the first discovery session through production and handover.

**Recent work**

- **4 production agents** on a vendor marketplace. The AP three-way match agent cut matching errors and processing time by 82.5%. The planning co-pilot cut calculation development from 3+ days to 2 minutes.
- **[Secure Agent Platform](https://github.com/mitchellkunar-cmd/secure-agent-platform):** a Go gateway that tokenizes sensitive data before it reaches the model, enforces OPA policy and logs every call for audit. It has 473 tests.
- **[AIAS Workflow Builder](https://github.com/mitchellkunar-cmd/aias-workflow-builder):** a Claude API app that generates ready-to-import agents, grounded in 77,000 real field names.

**Stack:** Python · Go · TypeScript/Next.js · SQL · Java · Claude API · MCP · RAG · FastAPI · REST · Docker · Kubernetes · Terraform · n8n

### How I work

- **Find the problem in the field.** I sit with companies to understand where their ERP or legacy systems are slowing them down. I take requirements and use purpose-built Claude skills to run gap analyses on their process/requirement and system capability to identify gaps where AI solutions may fit.
- **Prove it works before scaling it.** I build a working version against the customer's live APIs and their own data, so the team reacts to something real and not a slide. Their feedback goes straight back into the build until it handles the edge cases their business actually runs into.
- **Deploy it so people trust it.** Every answer traces back to a record the agent actually read. Nothing is written to the system of record without a person's approval. Before go-live I test bad input, missing data and prompt-injection attempts.
- **Measure the outcome and hand it over.** I measure results against the customer's own baseline. The team gets documentation and a test suite so they can run and extend it without me.

The systems change from one customer to the next, but the patterns hold. Keep sensitive data away from the model. Make every write wait for a person. Test every path, including attacks, before release.

### Agents on the Oracle Fusion AI Agent Marketplace

Four of my enterprise agents are listed on the Oracle Fusion AI Agent Marketplace and deployed to production environments across Oracle's US customer base:

| Agent | What it does |
|---|---|
| Supply Chain Planning Constraints Analyzer | Explains why a supply plan is late or short, across 10 constraint types |
| Lot Exposure Assistant | Traces a lot through its genealogy to affected customers and stock, and places holds after approval |
| AP Three-Way Match Agent | Matches invoices to purchase orders and receipts within tolerance, and routes mismatches to an approver. Reduced invoice matching errors and processing time by 82.5% |
| Planning Measure Expression Co-Pilot | Writes, fixes and explains planning calculation formulas from plain English. Cut calculation development from 3+ days to 2 minutes |

Their source, plus the test suites for the constraints analyzer and lot exposure assistant, is in [enterprise-ai-agents](https://github.com/mitchellkunar-cmd/enterprise-ai-agents).

### How I use Claude Code

Claude Code is my main engineering tool, and I build tooling for it as well as with it. **I am a Claude Certified Architect - Professional**.

- **Custom skills.** I write Claude Code skills that capture hard-won domain knowledge: diagnosing failed data loads from raw logs, planning data conversions, mapping screens for UI migrations, building reports and generating agent workflows. Each one is grounded in confirmed field names and documented rules, so it doesn't guess.
- **Agent development from start to finish.** I drive Oracle's AI Studio command-line tool through Claude Code to design workflows, write the code steps, run replay test suites and deploy to the customer environment. The agents in [enterprise-ai-agents](https://github.com/mitchellkunar-cmd/enterprise-ai-agents) were built this way.
- **Team enablement.** I packaged a repeatable Claude Code and AI Studio setup for my team, with a setup script, operating rules and a written guide, so other consultants can build the same way.
- **Apps on the Claude API.** I built the [AIAS Workflow Builder Platform](https://github.com/mitchellkunar-cmd/aias-workflow-builder) on the Claude API, backed by a curated knowledge base, to generate and debug agents from a plain-English description.

### Projects

| Project | What it is |
|---|---|
| [enterprise-ai-agents](https://github.com/mitchellkunar-cmd/enterprise-ai-agents) | Source for the four marketplace agents above, with test suites for two of them |
| [erp-agents-v1](https://github.com/mitchellkunar-cmd/erp-agents-v1) | My earlier agents, not on the marketplace: purchasing and inventory agents built in the web designer, plus the Claims Numbering Assistant, which keeps two invoice sources from issuing duplicate transaction numbers |
| [AIAS Workflow Builder Platform](https://github.com/mitchellkunar-cmd/aias-workflow-builder) | A Next.js product on the Claude API that generates ready-to-import agents from plain-English requests, grounded in 77,000 real field names |
| [fusion-ai-skills](https://github.com/mitchellkunar-cmd/fusion-ai-skills) | Claude Code skills for day-to-day Oracle work: reading error logs, data conversions, reports |
| [Secure Agent Platform](https://github.com/mitchellkunar-cmd/secure-agent-platform) | A secure gateway for AI on sensitive enterprise data: tokenizes sensitive values before they reach the model, enforces OPA policy and audit-logs every call. 473 tests |

### Certifications

- Claude Certified Architect – Professional (Anthropic, 2026)
- Oracle Fusion AI Agent Studio Developer Professional – Release 26-3 (Oracle, 2026)
- Oracle Fusion AI Agent Studio Certified Developer Professional – Release 25-1 (Oracle, 2025)
- Oracle Inventory Cloud 2026 Certified Implementation Professional (Oracle, 2026)
- Oracle Fusion AI Studio Foundations (Oracle, 2025)

---

Florida, US · [LinkedIn](https://www.linkedin.com/in/mitchell-kunar) · mitchkunar@gmail.com
