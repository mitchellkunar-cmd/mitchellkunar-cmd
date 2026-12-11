## Mitch Kunar

I work as an AI Delivery Lead Consultant on ERP and supply chain implementations. I sit with the planners, buyers and accountants who use the system, find the work that's slowing them down, and build AI agents that take it over. Those agents run on the customer's live data in their own environment.

I usually take an agent from the first conversation all the way to production:

- **Find the problem in the field.** I read the error logs, the nightly data loads and the planning output to find where people are losing time.
- **Build against the real system.** The agents call Fusion's actual REST APIs and are tested on demo and customer environments before release.
- **Make it trustworthy.** Answers come from data the agent has actually read. A person approves anything the agent changes. Every path is tested before release, including bad input and prompt-injection attempts.
- **Hand it over.** The users and their team get documentation and test results they can maintain.

Most of my work runs on Oracle Fusion Cloud, but the patterns aren't Oracle-specific. They include a gateway that keeps sensitive data away from the model, writes that wait for human approval, and replay test suites that include prompt-injection attacks. Those carry over to any system of record.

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
