# ETL Pipeline

The end-to-end Extract → Transform → Load pipeline that turns raw portal pages into scored, stored, notify-ready listings. This is the operational heart of REIP. Structural view: [System Overview](../02_Architecture/System_Overview.md); runtime path: [Data Flow](../02_Architecture/Data_Flow.md).

---

## Pipeline stages mapped to ETL

```mermaid
flowchart LR
    subgraph Extract
        SC[Scrapers]
        PA[Parsers]
    end
    subgraph Transform
        NO[Normalizer]
        FI[Filter]
        DE[Deduplicator]
        SR[Scorer]
    end
    subgraph Load
        ST[(Storage)]
        NT[Notifier]
    end
    SC --> PA --> NO --> FI --> DE --> SR --> ST --> NT
```

| ETL phase | Stages | Contract |
|-----------|--------|----------|
| Extract | Scrapers, Parsers | raw bytes → `RawListing` |
| Transform | Normalizer, Filter, Dedup, Scorer | `RawListing` → `ScoredListing` |
| Load | Storage, Notifier | persist + alert |

---

## Orchestration: current vs. target

### Current
- Triggered by **cron or manual** invocation.
- Single Python process runs all sources sequentially (with per-source isolation).
- Writes to SQLite.

### Target
- **Airflow DAGs** with per-source tasks, dependencies, retries, and backfill. See [Airflow Orchestration](../10_Future_Features/Airflow_Orchestration.md).
- Containerized workers ([Docker Strategy](../11_Operations/Docker_Strategy.md)), PostgreSQL storage.

```mermaid
flowchart TD
    subgraph AirflowDAG[Target: Airflow DAG]
        T1[extract_otodom] --> TR[transform]
        T2[extract_olx] --> TR
        T3[extract_morizon] --> TR
        T4[extract_gratka] --> TR
        T5[extract_adresowo] --> TR
        TR --> DD[dedup]
        DD --> SC2[score]
        SC2 --> LD[load]
        LD --> NF[notify]
    end
```

---

## Run lifecycle

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant W as Worker
    participant DB as Storage
    O->>DB: create run record (status=running)
    O->>W: extract per source (isolated)
    W->>W: transform (normalize/filter/dedup/score)
    W->>DB: upsert listings + price history
    W->>DB: update run (counts, status)
    O->>DB: finalize run (finished_at)
```

Run metadata (counts, status, timings) is stored in `runs` ([Database Schema](../03_Data_Model/Database_Schema.md)) and feeds [Monitoring](Monitoring.md).

---

## Incremental processing

- Extract is **incremental**: known `source_id`s are recognized; only new/changed listings do downstream work (ADR-009).
- Change detection appends to `price_history` on price change. See [Data Flow](../02_Architecture/Data_Flow.md), [Price Tracking](../10_Future_Features/Price_Tracking.md).

---

## Idempotency & reprocessing

- All loads are **idempotent upserts** — safe to re-run.
- Raw pages persisted enable **re-transform without re-extract** (e.g., after a parser fix). See [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md).

---

## Scheduling considerations

| Factor | Guidance |
|--------|----------|
| Frequency | Frequent enough for freshness (metric M4), gentle enough for ethics |
| Per-source cadence | Configurable; higher for primary sources (Otodom) |
| Off-peak bias | Prefer lower-traffic hours. See [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md) |
| Concurrency | Bounded per host |

---

## Error handling in the pipeline

- Source-level failures are isolated (fail-soft, ADR-008).
- Systemic failures (storage/config) halt and alert.
- Invalid records quarantined for [Data Quality](Data_Quality.md), not dropped.

---

## Observability hooks

Every stage emits metrics and structured logs:

- Extract: fetch success rate, latency, block signals.
- Transform: validation pass rate, filter drop reasons, dedup merges, score distribution.
- Load: upsert counts, notification counts.

See [Observability](Observability.md), [Logging](Logging.md), [Monitoring](Monitoring.md).

---

## Related documents

- [System Overview](../02_Architecture/System_Overview.md)
- [Data Flow](../02_Architecture/Data_Flow.md)
- [Airflow Orchestration](../10_Future_Features/Airflow_Orchestration.md)
- [Data Quality](Data_Quality.md)

> **TODO:** Define the DAG structure, task granularity (per-source vs. per-city), and SLA per task for the Airflow migration.
