# Observability

Observability lets us answer "**is the system healthy, and if not, why?**" without guessing. It rests on three pillars: **metrics, logs, and traces**. Detailed sub-docs: [Logging](Logging.md) and [Monitoring](Monitoring.md).

---

## The three pillars

```mermaid
flowchart LR
    M[Metrics\nnumbers over time] --> D[Dashboards & alerts]
    L[Logs\nstructured events] --> D
    T[Traces\nrequest/run journeys] --> D
    D --> H{Healthy?}
    H -->|No| I[Investigate root cause]
```

| Pillar | Answers | Doc |
|--------|---------|-----|
| Metrics | "How much / how fast / how often?" | [Monitoring](Monitoring.md) |
| Logs | "What exactly happened here?" | [Logging](Logging.md) |
| Traces | "Where did time/failure occur across stages?" | this doc |

---

## What we instrument

### Per stage
| Stage | Key signals |
|-------|-------------|
| Scraper | requests, success rate, latency, block signals, retries |
| Parser | parse success, field coverage |
| Normalizer | validation pass rate, quarantine rate |
| Filter | drop counts by reason |
| Deduplicator | merges, new canonicals, similarity distribution |
| Scorer | score distribution, notify-threshold crossings |
| Storage | upserts, price-history appends, errors |
| Notifier | notifications sent, dedup suppressions, failures |

### Per run
- Duration, listings seen/new/updated, per-source status → stored in `runs` ([Database Schema](../03_Data_Model/Database_Schema.md)).

---

## Traceability with `run_id`

Every run gets a `run_id` threaded through all logs and records, so a single run's journey is fully reconstructable.

```mermaid
sequenceDiagram
    participant S as Scraper
    participant N as Normalizer
    participant D as Dedup
    participant DB as Storage
    Note over S,DB: all carry run_id=abc123
    S->>N: listing (run_id)
    N->>D: listing (run_id)
    D->>DB: upsert (run_id)
```

---

## Health model

Define health as a small set of SLOs (see [Monitoring](Monitoring.md) for targets):

- Scrape success rate ≥ target (M6).
- Data validity ≥ target (M7).
- Discovery latency ≤ target (M4).
- Uptime ≥ target (M8).

A breach triggers an alert with enough context (run_id, source, metric) to act.

---

## Golden signals (adapted)

| Signal | REIP meaning |
|--------|--------------|
| Latency | time per stage / per run |
| Traffic | listings processed per run |
| Errors | failed fetches/parses/loads |
| Saturation | queue/backlog, resource use |

---

## Current vs. target tooling

| Aspect | Current | Target |
|--------|---------|--------|
| Metrics | log-derived / ad hoc | metrics backend + dashboard |
| Logs | structured to file/console | centralized log store |
| Traces | run_id in logs | run_id + timing spans |
| Dashboard | — | Streamlit / metrics UI |

Sparse observability today is tracked as TD-10 in [Technical Debt](../02_Architecture/Technical_Debt.md).

---

## Debugging workflow

```mermaid
flowchart TD
    A[Alert fires] --> B[Check dashboards: which metric/source?]
    B --> C[Filter logs by run_id + source]
    C --> D{Root cause?}
    D -->|Parser break| E[Fix selector + reprocess raw]
    D -->|Block| F[Back off, adjust rate]
    D -->|Storage| G[Escalate: infra]
    D -->|DQ| H[See Data Quality]
```

---

## Related documents

- [Logging](Logging.md)
- [Monitoring](Monitoring.md)
- [Data Quality](Data_Quality.md)
- [ETL Pipeline](ETL_Pipeline.md)

> **TODO:** Select the metrics/log stack (e.g., Prometheus/Grafana or cloud-native on Azure) and standardize the span model.
