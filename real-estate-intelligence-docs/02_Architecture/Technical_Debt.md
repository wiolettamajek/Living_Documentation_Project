# Technical Debt

A living register of known shortcuts, deferred work, and risks. Each item: **description, impact, effort, and proposed remediation**. Reviewed each sprint (see [Technical Backlog](../09_Product_Backlog/Technical_Backlog.md)).

---

## Debt register

| ID | Item | Impact | Effort | Priority |
|----|------|--------|--------|----------|
| TD-01 | SQLite as primary store | Limits concurrency, geo/JSON queries | M | High |
| TD-02 | No orchestration (cron/manual) | Fragile scheduling, no retries/backfill | M | High |
| TD-03 | Brittle CSS/XPath selectors | Breaks silently when portals change markup | S–M | High |
| TD-04 | Limited automated tests | Regressions slip through | M | High |
| TD-05 | Geocoding inconsistency | Weakens location scoring & dedup | M | Medium |
| TD-06 | No schema versioning | Canonical model changes are risky | S | Medium |
| TD-07 | Alert dedup is basic | Risk of duplicate notifications | S | Medium |
| TD-08 | Secrets handling ad hoc | Security/ops risk | S | Medium |
| TD-09 | No CI/CD pipeline | Manual, error-prone releases | M | Medium |
| TD-10 | Sparse observability | Hard to diagnose failures | M | High |

---

## Details

### TD-01 — SQLite as primary store
- **Symptom:** single-writer locking, weak spatial/JSON support.
- **Remediation:** migrate to PostgreSQL behind the storage abstraction (ADR-003 in [Design Decisions](Design_Decisions.md)). See [Database Schema](../03_Data_Model/Database_Schema.md), [Azure Deployment](../10_Future_Features/Azure_Deployment.md).

### TD-02 — No orchestration
- **Symptom:** runs depend on cron/manual; no dependency management, retries, or backfills.
- **Remediation:** adopt Airflow. See [Airflow Orchestration](../10_Future_Features/Airflow_Orchestration.md).

### TD-03 — Brittle selectors
- **Symptom:** parser breaks when a portal changes HTML; may fail silently to empty fields.
- **Remediation:** add parser contract tests with saved HTML fixtures; add "field coverage" data-quality checks that alert on sudden null spikes. See [Data Quality](../07_Data_Engineering/Data_Quality.md), [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md).

### TD-04 — Limited tests
- **Remediation:** establish unit tests for normalizer/scorer/dedup and golden-file parser tests. See [Testing Standards](../12_Developer_Guide/Testing_Standards.md).

### TD-05 — Geocoding inconsistency
- **Symptom:** addresses resolve to varying precision; some fail.
- **Remediation:** standardize on one geocoding provider with caching; store lat/lon + confidence. Feeds [Location Scoring](../06_Scoring/Location_Scoring.md).

### TD-06 — No schema versioning
- **Remediation:** version the canonical model; add migrations. See [Listing Model](../03_Data_Model/Listing_Model.md).

### TD-07 — Basic alert dedup
- **Remediation:** persist a per-canonical notification ledger. See [Data Flow](Data_Flow.md).

### TD-08 — Secrets handling
- **Remediation:** centralize on env/secret manager; document in [Local Setup](../12_Developer_Guide/Local_Setup.md).

### TD-09 — No CI/CD
- **Remediation:** add CI (lint, test) and CD. See [CI/CD](../11_Operations/CI_CD.md).

### TD-10 — Sparse observability
- **Remediation:** structured logging + metrics + dashboards. See [Observability](../07_Data_Engineering/Observability.md), [Monitoring](../07_Data_Engineering/Monitoring.md).

---

## Debt vs. value quadrant

```mermaid
quadrantChart
    title Remediation prioritization
    x-axis Low effort --> High effort
    y-axis Low impact --> High impact
    quadrant-1 Plan
    quadrant-2 Do now
    quadrant-3 Later
    quadrant-4 Delegate/automate
    TD-03: [0.35, 0.85]
    TD-10: [0.5, 0.8]
    TD-01: [0.7, 0.85]
    TD-02: [0.6, 0.75]
    TD-04: [0.55, 0.7]
    TD-06: [0.3, 0.5]
    TD-07: [0.25, 0.45]
    TD-08: [0.3, 0.55]
```

---

## Policy

- No new debt is added without an entry here and a rationale.
- Each sprint allocates capacity to burn down at least one High-priority item.
- Debt that blocks a roadmap milestone is escalated.

---

## Related documents

- [Design Decisions](Design_Decisions.md)
- [Technical Backlog](../09_Product_Backlog/Technical_Backlog.md)

> **TODO:** Link each TD item to a tracked issue once the code repo/issue tracker exists.
