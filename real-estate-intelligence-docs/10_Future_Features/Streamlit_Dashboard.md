# Streamlit Dashboard

> Status: 📋 Planned · Value: High · Effort: Medium · Backlog: F-01 in [Future Ideas](../09_Product_Backlog/Future_Ideas.md)

A **Streamlit** web dashboard to browse, filter, and understand the ranked listings that the pipeline produces — turning the database into an interactive decision-support surface.

---

## Why

Notifications are great for "act now," but a dashboard is where the user **explores the market**, compares options, tunes preferences, and inspects why listings scored as they did ([Explainability](../06_Scoring/Explainability.md)).

---

## Core screens

| Screen | Purpose |
|--------|---------|
| **Listings table** | Ranked, filterable list with score + key attributes |
| **Listing detail** | Full info, photos, price history, score breakdown |
| **Map view** | Geospatial view of listings ([Location Scoring](../06_Scoring/Location_Scoring.md)) |
| **Preferences** | Edit filters/weights live ([Filtering Model](../03_Data_Model/Filtering_Model.md), [Current Scoring](../06_Scoring/Current_Scoring.md)) |
| **Analytics** | District trends ([Market Analytics](Market_Analytics.md)) |
| **Ops** | Run health, DQ ([Monitoring](../07_Data_Engineering/Monitoring.md)) |

---

## Architecture

```mermaid
flowchart LR
    DB[(Storage)] --> API[Query layer]
    API --> ST[Streamlit app]
    ST --> U[User]
    U -. edits prefs .-> CFG[(Config)]
    CFG --> P[Pipeline re-score]
    P --> DB
```

- Read-mostly: the dashboard queries the same storage the pipeline writes.
- Preference edits update config and trigger a re-score ([Scoring Model](../03_Data_Model/Scoring_Model.md)).

---

## Key features

- **Score breakdown visualization** — contribution bars per listing ([Explainability](../06_Scoring/Explainability.md)).
- **Live preference tuning** — adjust weights/filters and see ranking change.
- **Price history charts** — from [Price Tracking](Price_Tracking.md).
- **Duplicate view** — show grouped listings under a canonical ([Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)).
- **Feedback controls** — save/dismiss to feed the [Recommendation Engine](Recommendation_Engine.md).

---

## Design considerations

| Concern | Approach |
|---------|----------|
| Performance | paginate/query efficiently; cache reads |
| Concurrency | dashboard is read-mostly; writes go through config, not direct DB edits |
| Auth | single-user initially; add auth if multi-user (a current non-goal, [Vision](../01_Project_Vision/Vision.md)) |
| Coupling | query behind an abstraction so a PostgreSQL swap is transparent (ADR-003) |

---

## Prerequisites

- Stable storage schema ([Database Schema](../03_Data_Model/Database_Schema.md)).
- Score breakdown persisted ([Scoring Model](../03_Data_Model/Scoring_Model.md)).
- Ideally PostgreSQL for concurrent reads (T-01, [Technical Backlog](../09_Product_Backlog/Technical_Backlog.md)).

---

## Deployment

- Local first; then containerized alongside the pipeline ([Docker Strategy](../11_Operations/Docker_Strategy.md)) and hosted ([Azure Deployment](Azure_Deployment.md)).

---

## Related documents

- [Explainability](../06_Scoring/Explainability.md)
- [Market Analytics](Market_Analytics.md)
- [Price Tracking](Price_Tracking.md)
- [Azure Deployment](Azure_Deployment.md)

> **TODO:** Define the query layer interface and the minimum screens for a v1 dashboard.
