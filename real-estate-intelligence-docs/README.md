# Real Estate Intelligence Platform — Documentation

> **Documentation-first knowledge base and single source of truth** for a multi-source apartment listing intelligence system.

This repository contains **only markdown documentation**. It is the canonical specification, architecture guide, business blueprint, roadmap, and AI-assisted development knowledge base for the Real Estate Intelligence Platform (REIP).

> 🧭 **Start here:** [00_MASTER_CONTEXT.md](00_MASTER_CONTEXT.md) — the single source of truth. Read that one document to understand the entire project and continue development without reading the whole repository. It is written for new developers and AI assistants (Copilot, ChatGPT, Claude, Cursor) alike.
>
> 🤖 **Then read:** [00_AI_WORKING_RULES.md](00_AI_WORKING_RULES.md) — the mandatory engineering working rules every AI assistant must follow **before** proposing changes, writing code, refactoring, or adding features.
>
> 📓 **History & memory:** [00_PROJECT_EVOLUTION_LOG.md](00_PROJECT_EVOLUTION_LOG.md) — the project evolution journal: decision history (ADRs), change log, business evolution, technical-debt registry, lessons learned, and long-term AI development memory.

---

## What is REIP?

REIP is a **production-grade data engineering system** that continuously scans apartment listings across the Polish real-estate market, normalizes them into a unified schema, deduplicates near-identical offers published across multiple portals, scores each listing against the user's preferences, and notifies the user about high-value opportunities in near real time.

The platform currently ingests data from five sources:

| Source | Type | Coverage |
|--------|------|----------|
| [Otodom](04_Sources/Otodom.md) | Portal | Primary + secondary market, nationwide |
| [OLX](04_Sources/OLX.md) | Classifieds | Private + agency, nationwide |
| [Morizon](04_Sources/Morizon.md) | Portal | Aggregated agency listings |
| [Gratka](04_Sources/Gratka.md) | Portal | Mixed private + agency |
| [Adresowo](04_Sources/Adresowo.md) | Portal | Curated, no-agency focus |

The processing pipeline performs: **scraping → parsing → normalization → filtering → deduplication → scoring → storage → notifications**.

---

## Pipeline at a Glance

```mermaid
flowchart LR
    subgraph Sources
        A1[Otodom]
        A2[OLX]
        A3[Morizon]
        A4[Gratka]
        A5[Adresowo]
    end

    A1 & A2 & A3 & A4 & A5 --> B[Scrapers]
    B --> C[Parsers]
    C --> D[Normalizer]
    D --> E[Filter]
    E --> F[Deduplicator]
    F --> G[Scorer]
    G --> H[(Storage)]
    H --> I[Notifier]
    I --> J[User]
```

---

## How to Read This Repository

Documentation is organized into twelve numbered domains. Read them roughly in order for onboarding, or jump directly to the domain relevant to your task.

| # | Domain | Purpose |
|---|--------|---------|
| 01 | [Project Vision](01_Project_Vision/Vision.md) | Why the platform exists, goals, success criteria |
| 02 | [Architecture](02_Architecture/System_Overview.md) | System design, data flow, decisions, debt |
| 03 | [Data Model](03_Data_Model/Listing_Model.md) | Canonical listing schema, storage, scoring & dedup models |
| 04 | [Sources](04_Sources/Otodom.md) | Per-portal scraping notes and quirks |
| 05 | [Scraping Strategy](05_Scraping_Strategy/Scraping_Principles.md) | Ethics, anti-bot, Playwright, reliability |
| 06 | [Scoring](06_Scoring/Current_Scoring.md) | Current & future scoring, explainability |
| 07 | [Data Engineering](07_Data_Engineering/ETL_Pipeline.md) | ETL, data quality, observability, logging, monitoring |
| 08 | [AI Prompts](08_AI_Prompts/Copilot_Prompts.md) | Prompt engineering knowledge base for AI-assisted dev |
| 09 | [Product Backlog](09_Product_Backlog/MVP.md) | MVP, sprints, future ideas, technical backlog |
| 10 | [Future Features](10_Future_Features/Streamlit_Dashboard.md) | Dashboards, cloud, orchestration, ML, analytics |
| 11 | [Operations](11_Operations/Deployment.md) | Deployment, Docker, CI/CD, backups, incidents |
| 12 | [Developer Guide](12_Developer_Guide/Local_Setup.md) | Setup, standards, testing, contribution |

---

## Core Principles

1. **Documentation-first.** Every non-trivial decision is captured here before or alongside implementation.
2. **Source of truth.** When code and docs disagree, docs describe the *intended* design; code is reconciled to it or the docs are updated with a rationale.
3. **AI-assisted by design.** The repository is structured so that AI coding agents (GitHub Copilot and others) can consume it as context and generate consistent, high-quality code. See [08_AI_Prompts](08_AI_Prompts/Copilot_Prompts.md).
4. **Ethics and compliance.** Scraping is done responsibly. See [Robots and Ethics](05_Scraping_Strategy/Robots_and_Ethics.md).
5. **Explainability.** Every score a user sees can be explained. See [Explainability](06_Scoring/Explainability.md).

---

## Technology Stack (Current & Target)

| Layer | Current | Target |
|-------|---------|--------|
| Language | Python 3.11+ | Python 3.11+ |
| Scraping | Playwright, httpx, BeautifulSoup | + adaptive fetch layer |
| Data | SQLite | PostgreSQL |
| Orchestration | Cron / manual | Airflow |
| Dashboard | — | Streamlit |
| Deployment | Local / Docker | Azure Container Apps |
| Notifications | Telegram / email | Multi-channel |

---

## Status Legend

Throughout the docs the following markers are used:

- ✅ **Implemented** — exists and is in use.
- 🚧 **In progress** — partially implemented.
- 📋 **Planned** — designed, not yet built.
- 💡 **Idea** — under consideration, not committed.

---

## Contributing to the Docs

This is a living document. See the [Contribution Guide](12_Developer_Guide/Contribution_Guide.md) and [Repository Standards](12_Developer_Guide/Repository_Standards.md) before making changes.

> **TODO:** Add a documentation linter (markdownlint) config and a link-checker to CI once the code repository is linked.
