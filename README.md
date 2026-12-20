# Alok Kumar Yadav

### Enterprise AI, Financial Infrastructure & API Platform Product Manager
**Building reliable, measurable, and commercially viable AI and banking products for high-stakes enterprise workflows.**

---

### How I Approach AI & Financial Product Decisions

| Product Question | My Approach | Project Evidence |
| :--- | :--- | :--- |
| **Should we use AI?** | Feasibility, deterministic baseline comparison & ROI | [ADR-001](https://github.com/alokyadav-pm/agentic-payment-orchestration-control-plane/blob/main/docs/ADR-001-acid-routing-and-tap.md) · [Case Study](https://github.com/alokyadav-pm/agentic-payment-orchestration-control-plane/blob/main/docs/CASE_STUDY.md) |
| **Can we trust the output?** | 250-case dev + held-out evals & `pass^3` stability | [`ai-eval-gate-starter`](https://github.com/alokyadav-pm/ai-eval-gate-starter) (`v2.0.0`) |
| **What can the agent execute?** | Role permissions, action previews & Tier-3 approvals | [`mcp-agent-boundary-lab`](https://github.com/alokyadav-pm/mcp-agent-boundary-lab) (`v2.0.0`) |
| **How does money move safely?** | Approval controls, duplicate prevention, routing & reconciliation | [`agentic-payment-orchestration-control-plane`](https://github.com/alokyadav-pm/agentic-payment-orchestration-control-plane) (`v1.0.0`) |
| **How do we defend banking rails?** | Fraud prevention, API governance & customer protection | [`banking-cyber-defence-control-centre`](https://github.com/alokyadav-pm/banking-cyber-defence-control-centre) (`v1.0.0`) |
| **Can we afford to scale?** | Quality-adjusted unit economics (retries + human review) | [`ai-unit-economics-model`](https://github.com/alokyadav-pm/ai-unit-economics-model) (`v2.0.0`) |
| **How do we validate delivery?** | Business requirements → OpenAPI 3.1 → Automated UAT | [`sdd-api-uat-blueprint`](https://github.com/alokyadav-pm/sdd-api-uat-blueprint) (`v2.0.0`) |

---

### Featured 6/6 CI-Verified Portfolio (100% Synthetic Reference Labs)

| # | Project | Live Interactive Demo | CI Status |
| :---: | :--- | :---: | :---: |
| **1** | [**RailPilot - Agentic Payment Orchestration**](https://github.com/alokyadav-pm/agentic-payment-orchestration-control-plane) (`v1.0.0`) - Simulates how AI agents coordinate financial transactions with approval controls, duplicate-payment prevention, reconciliation, and multi-bank routing | [Launch Simulator ↗](https://alokyadav-pm.github.io/agentic-payment-orchestration-control-plane/) | ![CI](https://github.com/alokyadav-pm/agentic-payment-orchestration-control-plane/actions/workflows/payment-ci.yml/badge.svg) |
| **2** | [**AI Evaluation & Release Gate**](https://github.com/alokyadav-pm/ai-eval-gate-starter) (`v2.0.0`) - 250-case dev + held-out benchmark (15 categories), `pass^3` reliability, local Ollama inference mode & Go/No-Go release logs | [Launch Scorecard ↗](https://alokyadav-pm.github.io/ai-eval-gate-starter/) | ![CI](https://github.com/alokyadav-pm/ai-eval-gate-starter/actions/workflows/eval-gate.yml/badge.svg) |
| **3** | [**AI Unit Economics Studio**](https://github.com/alokyadav-pm/ai-unit-economics-model) (`v2.0.0`) - Interactive pricing & margin simulator with retry/escalation costs, scenario stress-testing & downloadable executive decision memo | [Launch Studio ↗](https://alokyadav-pm.github.io/ai-unit-economics-model/) | ![CI](https://github.com/alokyadav-pm/ai-unit-economics-model/actions/workflows/economics-ci.yml/badge.svg) |
| **4** | [**MCP Agent Governance Lab**](https://github.com/alokyadav-pm/mcp-agent-boundary-lab) (`v2.0.0`) - Runnable FastAPI governance server & interactive 8-action financial permissions simulator | [Launch Simulator ↗](https://alokyadav-pm.github.io/mcp-agent-boundary-lab/) | ![CI](https://github.com/alokyadav-pm/mcp-agent-boundary-lab/actions/workflows/mcp-gate.yml/badge.svg) |
| **5** | [**Banking Cyber Defence Control Centre**](https://github.com/alokyadav-pm/banking-cyber-defence-control-centre) (`v1.0.0`) - Interactive banking risk simulator exploring fraud prevention, customer protection, API governance & SOC escalation | [Launch Simulator ↗](https://alokyadav-pm.github.io/banking-cyber-defence-control-centre/) | ![CI](https://github.com/alokyadav-pm/banking-cyber-defence-control-centre/actions/workflows/cyber-ci.yml/badge.svg) |
| **6** | [**SDD API & Automated UAT Blueprint**](https://github.com/alokyadav-pm/sdd-api-uat-blueprint) (`v2.0.0`) - Executable product specs connecting business requirements, OpenAPI 3.1 contracts & automated acceptance testing | [Launch UAT Report ↗](https://alokyadav-pm.github.io/sdd-api-uat-blueprint/) | ![CI](https://github.com/alokyadav-pm/sdd-api-uat-blueprint/actions/workflows/uat-gate.yml/badge.svg) |

---

### Compact AI Product Operating System

```mermaid
flowchart LR
    A["Discovery & ROI"] --> B["Specs & Prototype"]
    B --> C["Evals & Governance"]
    C --> D["Unit Economics"]
    D --> E{"Release Ready?"}
    E -->|No| B
    E -->|Yes| F["Deploy & Monitor"]
    F --> A
```

**Background:** Senior Product Manager at Wolters Kluwer. Previously at Bajaj Finserv, NEC, Welspun, Infiniti Research, and HDFC Bank. · [LinkedIn](https://www.linkedin.com/in/akybu007/)

*Disclaimer: All repositories here are independent personal reference projects built on personal hardware using 100% synthetic data. Regulatory mappings are control-mapping demonstrators only and do not represent formal certification or any current/former employer.*
