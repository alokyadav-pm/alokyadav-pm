# Alok Kumar Yadav

### Senior Product Manager | Enterprise AI, API Platforms & Financial Infrastructure
**Global Banking · Payments Orchestration · Agentic AI · AI Evals · Cybersecurity · Unit Economics**

I build and evaluate enterprise products at the intersection of **financial infrastructure, API platforms, cybersecurity, and applied AI** (8+ years across banking, fintech, and enterprise software).

My independent reference labs explore five production questions:
- **Payment & Financial Integrity:** How do we prevent concurrent agent fleet overspend, retry double-spends, and settlement breaks (`pacs.002` + `camt.053`)?
- **Banking Cybersecurity:** How do we enforce FAPI 2.0/OWASP API gates, detect UPI/SEPA mule networks, and correlate RBI 2026 / EU DORA SOC incidents?
- **AI Reliability (`pass^3`):** How do we evaluate agents across 250+ dev & held-out scenarios before approving a production release?
- **Controlled Autonomy (MCP):** Which financial actions can an agent execute autonomously vs. confirm, escalate, or block?
- **Quality-Adjusted AI Economics:** When does a "cheaper" LLM actually make your product *more expensive* once retries and human escalations are priced in?

---

### Featured 6/6 CI-Verified Flagship Portfolio (100% Synthetic Reference Labs)

| # | Repository | Domain & Verified Proof | Live Demo | CI Status |
| :---: | :--- | :--- | :---: | :---: |
| **1** | [**agentic-payment-orchestration-control-plane**](https://github.com/alokyadav-pm/agentic-payment-orchestration-control-plane) (`v1.0.0`) | **Payments + AI:** ACID FastAPI control plane (8-thread concurrency proof), Visa TAP/VTS + Juspay cascading, ISO 20022 `pacs.002` + `camt.053`, STRIDE threat model (`14/14` tests) | [Live Simulator ↗](https://alokyadav-pm.github.io/agentic-payment-orchestration-control-plane/) | ![CI](https://github.com/alokyadav-pm/agentic-payment-orchestration-control-plane/actions/workflows/payment-ci.yml/badge.svg) |
| **2** | [**banking-cyber-defence-control-centre**](https://github.com/alokyadav-pm/banking-cyber-defence-control-centre) (`v1.0.0`) | **Banking + Cybersecurity:** FAPI 2.0 / OWASP API posture gate, UPI/SEPA directed-graph mule & ring detector, APP scam cooling-off engine, RBI 2026 & EU DORA SOC (`12/12` tests) | [Live Simulator ↗](https://alokyadav-pm.github.io/banking-cyber-defence-control-centre/) | ![CI](https://github.com/alokyadav-pm/banking-cyber-defence-control-centre/actions/workflows/cyber-ci.yml/badge.svg) |
| **3** | [**ai-eval-gate-starter**](https://github.com/alokyadav-pm/ai-eval-gate-starter) (`v2.0.0`) | **AI Evals & Release Decisions:** 250-case synthetic benchmark (200 dev + 50 held-out unseen across 15 failure categories), `pass^3` consistency, cost-per-successful-task & Go/No-Go release logs | [Live Scorecard ↗](https://alokyadav-pm.github.io/ai-eval-gate-starter/) | ![CI](https://github.com/alokyadav-pm/ai-eval-gate-starter/actions/workflows/eval-gate.yml/badge.svg) |
| **4** | [**ai-unit-economics-model**](https://github.com/alokyadav-pm/ai-unit-economics-model) (`v2.0.0`) | **Quality-Adjusted AI Economics:** Interactive P50/P95 simulator modeling retries, human escalation costs, cost-per-successful-task & break-even pricing + research study | [Live Simulator ↗](https://alokyadav-pm.github.io/ai-unit-economics-model/) | ![CI](https://github.com/alokyadav-pm/ai-unit-economics-model/actions/workflows/economics-ci.yml/badge.svg) |
| **5** | [**mcp-agent-boundary-lab**](https://github.com/alokyadav-pm/mcp-agent-boundary-lab) (`v2.0.0`) | **Enterprise Agent Governance:** Runnable FastAPI MCP Tool Server enforcing 8-action financial permissions (`ALLOW/CONFIRM/ESCALATE/BLOCK`), action previews, idempotency & SHA-256 audit chain | [Live Lab ↗](https://alokyadav-pm.github.io/mcp-agent-boundary-lab/) | ![CI](https://github.com/alokyadav-pm/mcp-agent-boundary-lab/actions/workflows/mcp-gate.yml/badge.svg) |
| **6** | [**sdd-api-uat-blueprint**](https://github.com/alokyadav-pm/sdd-api-uat-blueprint) (`v2.0.0`) | **API Platforms & SDD:** End-to-end Requirements → OpenAPI 3.1 → Automated UAT Traceability Matrix & HTML CI contract gate (`5/5` tests) | — | ![CI](https://github.com/alokyadav-pm/sdd-api-uat-blueprint/actions/workflows/uat-gate.yml/badge.svg) |

### How I Build
**Customer discovery → Executable specifications → Working prototype → Held-out `pass^3` evaluation → Deterministic governance → Quality-adjusted unit economics.**

**Professional Background:** Senior Product Manager at Wolters Kluwer. Previously at Bajaj Finserv, NEC, Welspun, Infiniti Research, and HDFC Bank.

Connect: [LinkedIn](https://www.linkedin.com/in/akybu007/)

*Disclaimer: All repositories here are independent personal reference experiments built on personal hardware using 100% synthetic data. Regulatory mappings are control-mapping demonstrators only and do not represent formal certification or any current/former employer.*
