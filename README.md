# HealthCore Platform

**The internal platform of HealthCore Digital: one codebase for the APIs, internal tools, data pipelines and AI agents that connect a two-country outpatient clinic network.**

![Status](https://img.shields.io/badge/status-early%20development-orange)
![Python](https://img.shields.io/badge/python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![Compliance](https://img.shields.io/badge/compliance-HIPAA%20%7C%20UK%20GDPR-blue)

---

## About HealthCore

HealthCore is an outpatient healthcare provider founded in 2011 in Austin, Texas. It runs **12 clinics**: 9 in the United States (Texas, Florida and Georgia) and 3 in the United Kingdom (London and Manchester). It offers primary care, specialist consultations, chronic disease management and preventive health programmes, with around **200 employees** and **$28M** in annual revenue.

The clinical work is strong. The systems underneath it have not kept pace with growth:

| Area | Today | Impact |
|---|---|---|
| **Patient access** | Phone bookings in the US, front-desk diaries in the UK | **22% no-show rate**, about $1.8M a year in lost appointment slots |
| **Revenue cycle** | Manual claims with inconsistent coding | **14% claims denial rate**, more than double the industry average |
| **Clinical documentation** | Two EHR platforms that do not talk to each other | **35 minutes a day** per clinician on administrative tasks |
| **Workforce** | Manual onboarding, CME hours tracked in a spreadsheet | **47 days** on average to fill a clinical role |
| **Technology** | Legacy systems with no shared data layer, telemetry or central logging | Failures are reported by clinics, not detected by monitoring |
| **Leadership** | Weekly department reports in different formats | No real-time answer to "what is our no-show rate this week?" |

**HealthCore Digital** was created to fix this: to build the systems, workflows and intelligent tools that let HealthCore operate as a modern, safe and patient-centred provider. This repository is where that work lives.

---

## What we are building

The platform is delivered incrementally, one service at a time, each owned by a business stakeholder.

| Domain | Stakeholder | Capabilities | Status |
|---|---|---|---|
| **Operations backoffice** | James Osei, CTO | Medical supply inventory with stock alerts, centralised supplier directory | 🟡 Planned |
| **Patient experience** | Priya Nair | Patient incident analysis, unified online booking, smart reminders, no-show prediction | 🟡 Planned |
| **Compliance** | Claire Whitfield | Vendor BAA/DPA tracking, consolidated audit trails, patient data request automation | 🟡 Planned |
| **Revenue cycle** | Tom Callahan | AI-assisted claims review, coding suggestions, unified US/UK billing view | ⚪ Backlog |
| **People** | Diane Foster | HR portal, clinical onboarding flow, CME expiry alerts, HR assistant | ⚪ Backlog |
| **Clinical operations** | Dr. Marcus Reid | Unified patient record API, AI-assisted documentation, operations dashboard | ⚪ Backlog |
| **Platform** | James Osei, CTO | Central API, telemetry and health checks, data pipelines, semantic search over documentation | ⚪ Backlog |
| **Executive** | Dr. Sandra Okonkwo | Real-time KPI dashboard, Monday 7am weekly report, natural-language assistant | ⚪ Backlog |

Status legend: 🟢 live · 🔵 in progress · 🟡 planned · ⚪ backlog. This table is updated as each service ships.

---

## Data protection principles

HealthCore handles **protected health information (PHI)** under two legal frameworks: **HIPAA** in the US and **UK GDPR** in the UK. These rules apply to every line of code in this repository, with no exceptions:

1. **PHI never leaves its boundary.** Patient identifiers are never written to logs, error messages, API responses that do not need them, exports or commit history.
2. **No PHI is sent to external AI services.** Any model that processes patient data must run inside an approved boundary. Development uses synthetic data only.
3. **Real patient data is never committed.** Files containing PHI live only in ignored locations (see [`.gitignore`](.gitignore)).
4. **Vendors are suspended, not deleted.** Records that may be needed in an audit are never physically removed.
5. **Every vendor that touches patient data needs a signed agreement**: a BAA in the US, a DPA in the UK.
6. **Secrets live in environment variables.** `.env` files are never committed; each service documents its variables in a `.env.example`.

---

## Repository structure

This is a monorepo: one repository, many deployable parts, each with a single responsibility.

```text
healthcore/
├── CONTEXT.md        Company context: domain facts, field names and constraints
├── services/         Backend APIs and background workers
├── uis/              User interfaces (backoffice, patient-facing apps, dashboards)
├── agents/           AI agents and their tools
├── skills/           Reusable agent capabilities
├── mcps/             MCP servers that expose HealthCore tools to agents
├── data/             Datasets, pipelines and evaluation sets (synthetic only)
├── workflows/        Cross-system automations
├── packages/         Shared libraries and types
├── shared/           Shared schemas, templates and assets
├── infra/            Docker, deployment and environment configuration
├── scripts/          Developer and maintenance scripts
├── internal/         Internal command-line tools
└── docs/             Architecture, decisions (ADRs) and conventions
```

**Rule of thumb:** if it has a UI, it goes in `uis/`. If it exposes an API or runs in the background, `services/`. If it moves or transforms data, `data/`. If an AI model does the work, `agents/`. Every new component gets its own folder and its own README.

---

## Technology

| Layer | Choice |
|---|---|
| Backend | Python 3.11+, FastAPI, Pydantic v2 |
| Tooling | [uv](https://docs.astral.sh/uv/) for environments and dependencies |
| Storage | TinyDB for early prototypes, then PostgreSQL |
| Frontend | React / Next.js |
| AI | LLM APIs compatible with the OpenAI interface (Groq in development), local models via Ollama |
| Infrastructure | Docker and Docker Compose |

Stack decisions are recorded as Architecture Decision Records in [`docs/`](docs/).

---

## Getting started

### Prerequisites

- Python 3.11+ and [uv](https://docs.astral.sh/uv/getting-started/installation/)
- Node.js 22+ (for the user interfaces)
- Git

### Running a component

Each service, UI and agent is self-contained and documents its own setup in its README. The general pattern for a Python service is:

```bash
cd services/<service-name>
cp .env.example .env        # then fill in the values
uv sync
uv run uvicorn <module>:app --reload
```

API documentation is generated automatically and served at `/docs` while a service is running.

---

## Working conventions

- **Branches:** one branch per piece of work: `feature/<name>`, `fix/<name>`, `docs/<name>`.
- **Pull requests:** every change reaches `main` through a reviewed pull request.
- **Commits:** small and descriptive, explaining *why* as well as *what*.
- **Documentation:** a component without a README is not finished.
- **Decisions:** significant technical decisions are written down as ADRs in `docs/`.

---

## Stakeholders

| Name | Role |
|---|---|
| Dr. Sandra Okonkwo | Founder and CEO |
| James Osei | Chief Technology Officer |
| Dr. Marcus Reid | Director of Clinical Operations |
| Priya Nair | Head of Patient Experience (London) |
| Tom Callahan | Revenue Cycle and Billing |
| Claire Whitfield | Chief Compliance Officer |
| Diane Foster | VP of People |

---

<sub>HealthCore is a fictional company used as a realistic engineering case study. All data in this repository is synthetic: it contains no real patient information.</sub>
