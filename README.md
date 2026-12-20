## Alok Kumar Yadav - AI-Native & API Platform Product Manager

**10+ years** building enterprise API platforms, fintech/banking integrations, and AI-enabled product workflows.  
This personal GitHub documents how I design, evaluate, and ship **probabilistic AI products**—focusing on **Spec-Driven Development (SDD), AI Evals, MCP/Agentic architecture, and inference unit economics** rather than toy demos.

<a href="https://www.linkedin.com/in/akybu007/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://www.youtube.com/@AILearnLift"><img src="https://img.shields.io/badge/YouTube-AILearnLift-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="YouTube" /></a>

### My AI-Native Product Operating System

```mermaid
flowchart LR
    A["1. Problem & Refusal Boundaries"] --> B["2. Spec-Driven Design (SDD)"]
    B --> C["3. MCP & Model Routing"]
    C --> D["4. Golden Evals & P95 Cost"]
    D --> E["5. Automated UAT & Release"]
    E -.->|"Live Failure Signals"| A
```

### How I Think About AI Products
| Discipline | Traditional PM Default | My AI-Native Standard |
| :--- | :--- | :--- |
| **Specification** | Deterministic user stories | Refusal boundaries, confidence UX & reversibility gates |
| **Quality Assurance** | Manual UAT pass/fail | Golden datasets, failure taxonomies & CI-gated LLM judges |
| **Economics** | Seat-based margin assumptions | P50/P95 token COGS, model cascading & hybrid pricing |
| **Delivery** | Static PRDs handed over the wall | Versioned specs, OpenAPI contracts & automated HTML UAT |

### Public AI PM Labs (100% Synthetic Data · CI-Verified)
*Every repo documents the user problem, architecture, model decisions, evals, and honest trade-offs.*

| Lab Repository | What It Proves | Live CI Gate |
| --- | --- | --- |
| <a href="https://github.com/alokyadav-pm/sdd-api-uat-blueprint"><b>sdd-api-uat-blueprint</b></a> | Spec-Driven Development (`constitution` → `spec` → OpenAPI 3.1 → automated HTML UAT) on a synthetic logistics API | <a href="https://github.com/alokyadav-pm/sdd-api-uat-blueprint/actions/workflows/uat-ci.yml"><img src="https://github.com/alokyadav-pm/sdd-api-uat-blueprint/actions/workflows/uat-ci.yml/badge.svg" alt="UAT CI" /></a> |
| <a href="https://github.com/alokyadav-pm/ai-eval-gate-starter"><b>ai-eval-gate-starter</b></a> | 12-case golden dataset, failure taxonomy & CI release gate (v1 baseline `58.3%` blocked vs. v2 guardrailed `100%` passing) | <a href="https://github.com/alokyadav-pm/ai-eval-gate-starter/actions/workflows/eval-ci.yml"><img src="https://github.com/alokyadav-pm/ai-eval-gate-starter/actions/workflows/eval-ci.yml/badge.svg" alt="Eval CI" /></a> |
| <a href="https://github.com/alokyadav-pm/mcp-agent-boundary-lab"><b>mcp-agent-boundary-lab</b></a> | A2A Agent Card, MCP tool-bloat benchmark & 3-tier irreversibility policy gate (`7/7` safety checks passing) | <a href="https://github.com/alokyadav-pm/mcp-agent-boundary-lab/actions/workflows/mcp-gate.yml"><img src="https://github.com/alokyadav-pm/mcp-agent-boundary-lab/actions/workflows/mcp-gate.yml/badge.svg" alt="MCP Gate" /></a> |
| <a href="https://github.com/alokyadav-pm/ai-unit-economics-model"><b>ai-unit-economics-model</b></a> | P50/P95 token COGS, 80/20 model cascading (\$0.0405 → \$0.0103/task) & hybrid pricing (`70.2%` P95 gross margin) | <a href="https://github.com/alokyadav-pm/ai-unit-economics-model/actions/workflows/economics-ci.yml"><img src="https://github.com/alokyadav-pm/ai-unit-economics-model/actions/workflows/economics-ci.yml/badge.svg" alt="Margin CI" /></a> |


### Core Stack & Protocols
- **Product & Specs:** Spec-Driven Development (Spec Kit, OpenSpec, BMAD), OpenAPI / Swagger, Mermaid Architecture
- **AI & Agents:** Model Context Protocol (MCP), Agent-to-Agent (A2A) patterns, RAG Context Hygiene, LLM-as-a-Judge Evals
- **Verification & Data:** Playwright API/UAT Automation, Python, SQL, REST/SOAP Contract Testing, CI/CD (GitHub Actions)

---
<sub><em>Disclaimer: All repositories and writings on this account are independent personal projects built on personal hardware outside working hours using 100% synthetic data. Views and artifacts are solely my own and do not represent any current or former employer.</em></sub>
