# Business Goals

These goals translate the [Vision](Vision.md) into measurable outcomes. They are ordered by priority for the current phase.

---

## Primary goals

### G1 — Comprehensive coverage
Ingest listings from all five target sources reliably, with a target of **≥95% of new relevant listings captured within one scrape cycle**.

### G2 — High-precision deduplication
Collapse cross-portal duplicates so the user sees each real apartment **once**. Target: **≥90% duplicate recall at ≥95% precision**. See [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md).

### G3 — Personalized, explainable ranking
Every listing is scored against configurable preferences, and the score is **fully explainable**. See [Scoring](../06_Scoring/Current_Scoring.md) and [Explainability](../06_Scoring/Explainability.md).

### G4 — Fast, actionable notifications
Notify the user within **minutes** of a high-scoring listing appearing, with enough context to act. See [Notifications flow](../02_Architecture/Data_Flow.md).

### G5 — Trustworthy data
Maintain a canonical, validated dataset with monitored data-quality metrics. See [Data Quality](../07_Data_Engineering/Data_Quality.md).

---

## Secondary goals

| ID | Goal | Notes |
|----|------|-------|
| G6 | Low operational burden | System should run unattended for days; failures are self-healing or clearly alerted. |
| G7 | Cost efficiency | Run affordably on modest infra; scale cost linearly with sources. |
| G8 | Extensibility | Adding a new source or scoring signal is a documented, low-risk change. |
| G9 | Historical intelligence | Persist listing history to enable price tracking and analytics. See [Price Tracking](../10_Future_Features/Price_Tracking.md). |

---

## Strategic (longer-horizon) goals

- **Market analytics** — neighborhood price trends, over/under-priced detection. See [Market Analytics](../10_Future_Features/Market_Analytics.md).
- **Recommendation engine** — learn preferences implicitly from user feedback. See [Recommendation Engine](../10_Future_Features/Recommendation_Engine.md).
- **AI property assistant** — natural-language querying of the market. See [AI Property Assistant](../10_Future_Features/AI_Property_Assistant.md).
- **ML valuation** — predict fair price and flag deals. See [Machine Learning](../10_Future_Features/Machine_Learning.md).

---

## Goal-to-capability mapping

```mermaid
flowchart TD
    G1[G1 Coverage] --> C1[Resilient scrapers]
    G2[G2 Dedup] --> C2[Deduplication engine]
    G3[G3 Ranking] --> C3[Explainable scorer]
    G4[G4 Notifications] --> C4[Notifier]
    G5[G5 Data quality] --> C5[Validation + observability]
    G9[G9 History] --> C6[Time-series storage]
```

---

## What we explicitly deprioritize

- Public multi-tenant SaaS features (auth, billing, org management).
- Perfect coverage of niche/local sources.
- Real-time (sub-minute) latency — near-real-time is sufficient.

---

## Related documents

- [Success Criteria](Success_Criteria.md) — how we measure these goals.
- [Product Backlog / MVP](../09_Product_Backlog/MVP.md) — how we sequence toward them.

> **TODO:** Assign target dates/quarters to each goal once the team/capacity is defined.
