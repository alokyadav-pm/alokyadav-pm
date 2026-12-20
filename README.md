# Alok Kumar Yadav

### Enterprise AI, Financial Infrastructure & API Platform Product Manager
**Building reliable, measurable, and commercially viable AI & banking products for high-stakes enterprise workflows** *(8+ years across banking, fintech, and enterprise software).*

---

### How I Approach AI & Financial Product Decisions

| Product Question | My Approach | Verified Public Evidence |
| :--- | :--- | :--- |
| **Should we use AI?** | Feasibility, deterministic baseline comparison & ROI | `docs/ADR-001` & `docs/CASE_STUDY.md` |
| **Can we trust the output?** | 250-case dev + held-out evals & `pass^3` stability | [`ai-eval-gate-starter`](https://github.com/alokyadav-pm/ai-eval-gate-starter) (`v2.0.0`) |
| **What can the agent execute?** | Role permissions, action previews & Tier-3 approvals | [`mcp-agent-boundary-lab`](https://github.com/alokyadav-pm/mcp-agent-boundary-lab) (`v2.0.0`) |
| **How does money move safely?** | ACID fleet locks, Visa TAP/VTS, multi-bank cascading & `camt.053` | [`agentic-payment-orchestration-control-plane`](https://github.com/alokyadav-pm/agentic-payment-orchestration-control-plane) (`v1.0.0`) |
| **How do we defend banking rails?** | FAPI 2.0/OWASP gates, mule-graph & RBI 2026 / EU DORA SOC | [`banking-cyber-defence-control-centre`](https://github.com/alokyadav-pm/banking-cyber-defence-control-centre) (`v1.0.0`) |
| **Can we afford to scale?** | Quality-adjusted unit economics (retries + human escalations) | [`ai-unit-economics-model`](https://github.com/alokyadav-pm/ai-unit-economics-model) (`v2.0.0`) |
| **How do we validate delivery?** | Requirements → OpenAPI 3.1 → Automated UAT CI gate | [`sdd-api-uat-blueprint`](https://github.com/alokyadav-pm/sdd-api-uat-blueprint) (`v2.0.0`) |

---

### Featured 6/6 CI-Verified Portfolio (100% Synthetic Reference Labs)

| # | Repository | Live Interactive Demo | CI Status |
| :---: | :--- | :---: | :---: |
| **1** | [**agentic-payment-orchestration-control-plane**](https://github.com/alokyadav-pm/agentic-payment-orchestration-control-plane) (`v1.0.0`) — ACID FastAPI payment control plane, 8-thread concurrency test, Visa TAP/VTS + Juspay cascading, ISO 20022 `pacs.002` + `camt.053` | [Launch Simulator ↗](https://alokyadav-pm.github.io/agentic-payment-orchestration-control-plane/) | ![CI](https://github.com/alokyadav-pm/agentic-payment-orchestration-control-plane/actions/workflows/payment-ci.yml/badge.svg) |
| **2** | [**banking-cyber-defence-control-centre**](https://github.com/alokyadav-pm/banking-cyber-defence-control-centre) (`v1.0.0`) — FAPI 2.0/OWASP API gate, UPI/SEPA mule-account graph, APP scam cooling-off & RBI 2026 / EU DORA SOC | [Launch Simulator ↗](https://alokyadav-pm.github.io/banking-cyber-defence-control-centre/) | ![CI](https://github.com/alokyadav-pm/banking-cyber-defence-control-centre/actions/workflows/cyber-ci.yml/badge.svg) |
| **3** | [**ai-unit-economics-model**](https://github.com/alokyadav-pm/ai-unit-economics-model) (`v2.0.0`) — **AI Unit Economics Studio**: P50/P95 token COGS, retries, human escalation costs, break-even pricing & scenario planning | [Launch Studio ↗](https://alokyadav-pm.github.io/ai-unit-economics-model/) | ![CI](https://github.com/alokyadav-pm/ai-unit-economics-model/actions/workflows/economics-ci.yml/badge.svg) |
| **4** | [**ai-eval-gate-starter**](https://github.com/alokyadav-pm/ai-eval-gate-starter) (`v2.0.0`) — 250-case dev + held-out benchmark (15 categories), `pass^3` reliability & Go/No-Go release logs | [Launch Scorecard ↗](https://alokyadav-pm.github.io/ai-eval-gate-starter/) | ![CI](https://github.com/alokyadav-pm/ai-eval-gate-starter/actions/workflows/eval-gate.yml/badge.svg) |
| **5** | [**mcp-agent-boundary-lab**](https://github.com/alokyadav-pm/mcp-agent-boundary-lab) (`v2.0.0`) — Runnable FastAPI MCP Tool Server & interactive 8-action financial permissions simulator | [Launch Simulator ↗](https://alokyadav-pm.github.io/mcp-agent-boundary-lab/) | ![CI](https://github.com/alokyadav-pm/mcp-agent-boundary-lab/actions/workflows/mcp-gate.yml/badge.svg) |
| **6** | [**sdd-api-uat-blueprint**](https://github.com/alokyadav-pm/sdd-api-uat-blueprint) (`v2.0.0`) — Executable specs connecting business requirements, OpenAPI 3.1 contracts & automated UAT CI gates | — | ![CI](https://github.com/alokyadav-pm/sdd-api-uat-blueprint/actions/workflows/uat-gate.yml/badge.svg) |

---

### End-to-End AI Product Operating System

```mermaid
flowchart TD
    A["Customer discovery and business problem"] --> B["AI feasibility and ROI"]
    B --> C["Product strategy and success metrics"]
    C --> D["Behavioral specifications"]
    D --> E["Architecture and model selection"]
    E --> F["Prototype and agent workflows"]
    F --> G["Evaluation and failure analysis"]
    G --> H["Governance and human oversight"]
    H --> I["Unit economics and pricing"]
    I --> J{"Release criteria met?"}
    J -->|Yes| K["Deployment and adoption"]
    J -->|No| D
    K --> L["Monitoring and user feedback"]
    L --> A
```

**Professional Background:** Senior Product Manager at Wolters Kluwer. Previously at Bajaj Finserv, NEC, Welspun, Infiniti Research, and HDFC Bank.

Connect: [LinkedIn](https://www.linkedin.com/in/akybu007/)

*Disclaimer: All repositories here are independent personal reference projects built on personal hardware using 100% synthetic data. Regulatory mappings are control-mapping demonstrators only and do not represent formal certification or any current/former employer.*
