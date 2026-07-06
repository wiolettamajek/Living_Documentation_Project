# Sprint 3 — Reliability, Notifications & Hardening

**Goal:** Make the MVP **dependable and useful day-to-day** — notifications, reliability patterns, data-quality alerts, and polish. Completes the MVP.

---

## Sprint goal

> The system runs unattended on a schedule, delivers explainable notifications for strong matches, survives source failures, and alerts on silent breakage.

---

## Backlog items

| ID | Story | Priority | Refs |
|----|-------|----------|------|
| S3-1 | Notifier (Telegram) with "why" | High | [Explainability](../06_Scoring/Explainability.md), [Data Flow](../02_Architecture/Data_Flow.md) |
| S3-2 | Alert dedup ledger (no repeat alerts) | High | TD-07, [Database Schema](../03_Data_Model/Database_Schema.md) |
| S3-3 | Reliability: retries, backoff, circuit breaker | High | [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md) |
| S3-4 | Fail-soft per source, fail-loud pipeline | High | ADR-008 |
| S3-5 | DQ drift checks (null-rate, volume) | High | [Data Quality](../07_Data_Engineering/Data_Quality.md) |
| S3-6 | Scheduled runs (cron) | Medium | [ETL Pipeline](../07_Data_Engineering/ETL_Pipeline.md) |
| S3-7 | Run metadata + basic monitoring | Medium | [Monitoring](../07_Data_Engineering/Monitoring.md) |
| S3-8 | 4th/5th source (stretch) | Low | [Gratka](../04_Sources/Gratka.md), [Adresowo](../04_Sources/Adresowo.md) |
| S3-9 | End-to-end integration test | Medium | [Testing Standards](../12_Developer_Guide/Testing_Standards.md) |

---

## Definition of done (MVP complete)

- [ ] Runs unattended on schedule.
- [ ] Notifications delivered with explanation; no duplicate alerts.
- [ ] One source failing does not break the run; it's logged/alerted.
- [ ] Null-rate/volume drift raises warnings.
- [ ] MVP acceptance criteria in [MVP](MVP.md) all met.
- [ ] Phase 1 targets in [Success Criteria](../01_Project_Vision/Success_Criteria.md) met.

---

## Hardened pipeline

```mermaid
flowchart LR
    CR[Cron] --> R[Run w/ isolation]
    R --> RB[Retry+backoff+breaker]
    RB --> DQ[DQ drift checks]
    DQ --> DB[(Storage)]
    DB --> NT[Notify + alert-dedup]
    R -.metrics.-> MON[Monitoring]
```

---

## Risks

| Risk | Mitigation |
|------|------------|
| Notification spam | alert-dedup ledger, thresholds (TD-07) |
| Silent scraper breakage | DQ drift alerts (TD-03) |
| Cron fragility | heartbeat/missed-run alert; Airflow later ([Sprint→future]) |

---

## After MVP

Next comes the "trustworthy/operable" phases: PostgreSQL, Airflow, cloud, dashboard. See [Future Ideas](Future_Ideas.md) and [Future Features](../10_Future_Features/Streamlit_Dashboard.md).

---

## Related documents

- [MVP](MVP.md) · [Sprint 2](Sprint_2.md)
- [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md)
- [Monitoring](../07_Data_Engineering/Monitoring.md)

> **TODO:** Define the notify threshold and cron cadence before this sprint starts.
