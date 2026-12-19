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

### Public AI PM Labs (100% Synthetic Data)
*Every repo documents the user problem, architecture, model decisions, evals, and honest trade-offs.*

| Lab Repository | What It Proves | Status |
| :--- | :--- | :--- |
| **`sdd-api-uat-blueprint`** | Spec-Driven Development (`constitution` → `spec` → OpenAPI → Playwright HTML UAT) on a synthetic logistics API | `Building` |
| **`ai-eval-gate-starter`** | Golden dataset, error taxonomy & CI-gated LLM-as-a-Judge harness for a synthetic refund-triage agent | `Up Next` |
| **`mcp-agent-boundary-lab`** | Multi-tool MCP sandbox benchmarking tool-selection accuracy, context bloat & human-in-the-loop gates | `Planned` |
| **`ai-unit-economics-model`** | Interactive P50/P95 token COGS, model-cascading & hybrid vs. outcome pricing simulator | `Planned` |

### Core Stack & Protocols
- **Product & Specs:** Spec-Driven Development (Spec Kit, OpenSpec, BMAD), OpenAPI / Swagger, Mermaid Architecture
- **AI & Agents:** Model Context Protocol (MCP), Agent-to-Agent (A2A) patterns, RAG Context Hygiene, LLM-as-a-Judge Evals
- **Verification & Data:** Playwright API/UAT Automation, Python, SQL, REST/SOAP Contract Testing, CI/CD (GitHub Actions)

---
<sub><em>Disclaimer: All repositories and writings on this account are independent personal projects built on personal hardware outside working hours using 100% synthetic data. Views and artifacts are solely my own and do not represent any current or former employer.</em></sub>
