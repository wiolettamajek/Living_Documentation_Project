# MVP

The Minimum Viable Product: the smallest version of REIP that delivers real value — a ranked, deduplicated, notify-on-match stream from multiple sources. It validates the core hypothesis before investing in orchestration, cloud, and ML.

---

## MVP hypothesis

> If we can reliably scrape a few sources, unify + dedup them, score against preferences, and notify on strong matches, the user will save meaningful time and catch listings they'd otherwise miss.

Success is measured against Phase 1 in [Success Criteria](../01_Project_Vision/Success_Criteria.md).

---

## MVP scope

### In scope ✅
- Scrapers for **at least 3 of 5** sources (Otodom + 2 others). See [04_Sources](../04_Sources/Otodom.md).
- Canonical [Listing Model](../03_Data_Model/Listing_Model.md) + normalization.
- Hard-constraint [Filtering](../03_Data_Model/Filtering_Model.md).
- Basic [Deduplication](../03_Data_Model/Deduplication_Strategy.md) (precision-first).
- Rule-based [Scoring](../06_Scoring/Current_Scoring.md) with explainable breakdown.
- SQLite [Storage](../03_Data_Model/Database_Schema.md) + price history.
- Notifications (one channel, e.g., Telegram) with "why" ([Explainability](../06_Scoring/Explainability.md)).
- Structured [Logging](../07_Data_Engineering/Logging.md) + basic [Data Quality](../07_Data_Engineering/Data_Quality.md) checks.
- Cron/manual scheduling ([ETL Pipeline](../07_Data_Engineering/ETL_Pipeline.md)).

### Out of scope (later) ❌
- All 5 sources at full reliability.
- Airflow orchestration → [Sprint 3](Sprint_3.md), [Airflow Orchestration](../10_Future_Features/Airflow_Orchestration.md).
- PostgreSQL / cloud → [Azure Deployment](../10_Future_Features/Azure_Deployment.md).
- Dashboard → [Streamlit Dashboard](../10_Future_Features/Streamlit_Dashboard.md).
- ML / analytics → [Future Features](../10_Future_Features/Machine_Learning.md).

---

## MVP architecture (thin slice)

```mermaid
flowchart LR
    C[Cron] --> S[3 scrapers]
    S --> N[Normalize]
    N --> F[Filter]
    F --> D[Basic dedup]
    D --> SC[Rule scoring]
    SC --> DB[(SQLite)]
    DB --> T[Telegram notify]
```

---

## MVP acceptance criteria

- [ ] ≥3 sources scrape reliably (scrape success ≥ 90%, M6).
- [ ] Records validate at ≥ 95% (M7).
- [ ] Duplicates across the 3 sources are merged with high precision.
- [ ] Ranked list produced with explainable scores.
- [ ] Notifications delivered for top matches with a "why."
- [ ] End-to-end run completes unattended.

---

## MVP → sprint breakdown

```mermaid
flowchart LR
    S1[Sprint 1: foundation + first source] --> S2[Sprint 2: more sources + dedup + scoring]
    S2 --> S3[Sprint 3: reliability + notifications + hardening]
```

- [Sprint 1](Sprint_1.md) — foundation, schema, first source end to end.
- [Sprint 2](Sprint_2.md) — additional sources, dedup, scoring, storage.
- [Sprint 3](Sprint_3.md) — reliability, notifications, DQ, polish.

---

## Explicitly deferred (tracked)

Deferred work lives in [Future Ideas](Future_Ideas.md) and [Technical Backlog](Technical_Backlog.md); larger capabilities in [Future Features](../10_Future_Features/Streamlit_Dashboard.md).

---

## Related documents

- [Success Criteria](../01_Project_Vision/Success_Criteria.md)
- [Sprint 1](Sprint_1.md) · [Sprint 2](Sprint_2.md) · [Sprint 3](Sprint_3.md)
- [Technical Backlog](Technical_Backlog.md)

> **TODO:** Pick the exact 3 MVP sources and the single notification channel; record the decision.
