# System Overview

High-level description of how the Real Estate Intelligence Platform (REIP) is structured. For the visual model see [Architecture Diagram](Architecture_Diagram.md); for the runtime path of a listing see [Data Flow](Data_Flow.md).

---

## Architectural style

REIP is a **modular, pipeline-oriented data engineering system**. It follows a classic **ETL/ELT** shape with clearly separated stages, each with a single responsibility and a well-defined input/output contract. Stages communicate through the **canonical listing model** ([Listing Model](../03_Data_Model/Listing_Model.md)) rather than source-specific structures.

Design priorities, in order:

1. **Separation of concerns** — each stage does one thing.
2. **Source isolation** — a broken source cannot break the pipeline.
3. **Idempotency** — re-running a stage produces consistent results.
4. **Observability** — every stage emits metrics and structured logs.
5. **Extensibility** — new sources/signals plug in without rewrites.

---

## The stages

```mermaid
flowchart TD
    S[Scheduler] --> SC[Scrapers]
    SC --> P[Parsers]
    P --> N[Normalizer]
    N --> F[Filter]
    F --> D[Deduplicator]
    D --> SCORE[Scorer]
    SCORE --> ST[(Storage)]
    ST --> NO[Notifier]
    ST --> OB[Observability]
    NO --> U[User]
```

| Stage | Responsibility | Input | Output | Docs |
|-------|----------------|-------|--------|------|
| **Scheduler** | Trigger runs per source on a cadence | — | run events | [ETL Pipeline](../07_Data_Engineering/ETL_Pipeline.md) |
| **Scrapers** | Fetch raw HTML/JSON per source | URLs | raw pages | [Scraping Principles](../05_Scraping_Strategy/Scraping_Principles.md) |
| **Parsers** | Extract source-specific fields | raw pages | raw records | [Component Responsibilities](Component_Responsibilities.md) |
| **Normalizer** | Map to canonical schema | raw records | canonical listings | [Listing Model](../03_Data_Model/Listing_Model.md) |
| **Filter** | Drop out-of-scope listings early | canonical listings | filtered listings | [Filtering Model](../03_Data_Model/Filtering_Model.md) |
| **Deduplicator** | Merge cross-portal duplicates | filtered listings | unique listings | [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md) |
| **Scorer** | Rank by fit to preferences | unique listings | scored listings | [Scoring](../06_Scoring/Current_Scoring.md) |
| **Storage** | Persist listings + history | scored listings | database rows | [Database Schema](../03_Data_Model/Database_Schema.md) |
| **Notifier** | Alert on high-value listings | scored listings | notifications | [Data Flow](Data_Flow.md) |
| **Observability** | Metrics, logs, health | all stages | dashboards/alerts | [Observability](../07_Data_Engineering/Observability.md) |

---

## Deployment topology (current vs. target)

```mermaid
flowchart LR
    subgraph Current[Current - single host]
        C1[Cron / manual trigger]
        C2[Python process]
        C3[(SQLite file)]
    end
    subgraph Target[Target - cloud]
        T1[Airflow scheduler]
        T2[Containerized workers]
        T3[(PostgreSQL)]
        T4[Streamlit dashboard]
    end
    Current -.evolves into.-> Target
```

- **Current:** a single Python application, triggered by cron or run manually, writing to a local SQLite database.
- **Target:** containerized workers orchestrated by Airflow, writing to PostgreSQL, with a Streamlit dashboard and cloud deployment. See [Azure Deployment](../10_Future_Features/Azure_Deployment.md) and [Airflow Orchestration](../10_Future_Features/Airflow_Orchestration.md).

---

## Key cross-cutting concerns

- **Configuration** — sources, preferences, thresholds are config-driven, not hardcoded.
- **Error isolation** — each source runs in its own try/scope; failures are logged and skipped, never fatal. See [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md).
- **Logging & metrics** — structured logging throughout. See [Logging](../07_Data_Engineering/Logging.md).
- **Secrets** — credentials/tokens via environment, never committed. See [Local Setup](../12_Developer_Guide/Local_Setup.md).

---

## Module boundaries

The intended package layout (in the code repository) mirrors these stages:

```
reip/
  sources/         # one module per portal
  scrapers/        # fetching logic
  parsers/         # source-specific extraction
  normalize/       # canonical mapping
  filter/          # scope filtering
  dedup/           # duplicate detection
  scoring/         # scoring engine
  storage/         # persistence layer
  notify/          # notification channels
  observability/   # logging, metrics
  config/          # settings, preferences
```

---

## Related documents

- [Architecture Diagram](Architecture_Diagram.md)
- [Data Flow](Data_Flow.md)
- [Component Responsibilities](Component_Responsibilities.md)
- [Design Decisions](Design_Decisions.md)
- [Technical Debt](Technical_Debt.md)

> **TODO:** Confirm the actual package layout against the code repo and reconcile any drift.
