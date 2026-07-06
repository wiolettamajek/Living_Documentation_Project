# Airflow Orchestration

> Status: 📋 Planned · Backlog: T-02 in [Technical Backlog](../09_Product_Backlog/Technical_Backlog.md) · Addresses TD-02

Replace cron/manual scheduling with **Apache Airflow** for dependency-aware, retryable, observable orchestration of the ETL pipeline ([ETL Pipeline](../07_Data_Engineering/ETL_Pipeline.md)).

---

## Why Airflow

Cron can trigger a script, but it can't express dependencies, retries, backfills, SLAs, or per-task visibility. Airflow gives:

- **DAGs** modeling stage dependencies.
- **Retries & backoff** per task (complements [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md)).
- **Backfills** to reprocess historical windows.
- **SLAs & alerting** on late/failed tasks.
- **UI** for run history and debugging.

---

## Proposed DAG

```mermaid
flowchart TD
    START[start] --> E1[extract_otodom]
    START --> E2[extract_olx]
    START --> E3[extract_morizon]
    START --> E4[extract_gratka]
    START --> E5[extract_adresowo]
    E1 & E2 & E3 & E4 & E5 --> NRM[normalize]
    NRM --> FLT[filter]
    FLT --> DED[dedup]
    DED --> SCO[score]
    SCO --> LOAD[load]
    LOAD --> NOT[notify]
    LOAD --> DQ[data_quality_checks]
    DQ --> END[end]
```

- **Extract tasks run in parallel**, each isolated (fail-soft per source, ADR-008).
- Downstream transform/load runs once extracts complete (allowing partial success).

---

## Task granularity

| Option | Pros | Cons |
|--------|------|------|
| Per-source extract task | isolation, parallelism, clear retries | more tasks |
| Per-source **and** per-city | finer control, better backfill | many tasks, overhead |
| Single monolithic task | simple | no isolation/visibility |

**Recommendation:** per-source tasks (optionally per-city for large cities) to maximize isolation and observability.

---

## Scheduling

- Configurable per-source cadence via separate DAGs or dynamic tasks.
- Bias toward off-peak windows ([Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md)).
- Bounded concurrency per host to stay polite ([Anti-Bot Strategies](../05_Scraping_Strategy/Anti_Bot_Strategies.md)).

---

## Reliability integration

Airflow retries handle **transient orchestration failures**; the in-process circuit breaker / backoff in [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md) handles **within-scrape** flakiness. They layer, not conflict:

```mermaid
flowchart LR
    AF[Airflow task retry] --> WORK[Scraper run]
    WORK --> IR[Internal retry/backoff/breaker]
```

---

## Idempotency requirement

Airflow may re-run tasks; the pipeline's **idempotent upserts** (ADR-009, [Database Schema](../03_Data_Model/Database_Schema.md)) make this safe. Persisted raw pages enable transform-only backfills.

---

## Deployment

- Runs in the cloud environment ([Azure Deployment](Azure_Deployment.md)) or a managed Airflow.
- Workers are the same containers as the pipeline ([Docker Strategy](../11_Operations/Docker_Strategy.md)).
- Airflow alerting feeds [Monitoring](../07_Data_Engineering/Monitoring.md) and [Incident Handling](../11_Operations/Incident_Handling.md).

---

## Prerequisites

- Dockerized pipeline (T-11).
- PostgreSQL (T-01) — also Airflow's own metadata DB.
- CI/CD (T-09).

---

## Related documents

- [ETL Pipeline](../07_Data_Engineering/ETL_Pipeline.md)
- [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md)
- [Azure Deployment](Azure_Deployment.md)
- [Monitoring](../07_Data_Engineering/Monitoring.md)

> **TODO:** Decide managed vs. self-hosted Airflow and finalize task granularity (per-source vs. per-source-per-city).
