# Explainability

Every score REIP shows must be **explainable**. A user should be able to see *why* a listing ranked highly and trust it (ADR-006 in [Design Decisions](../02_Architecture/Design_Decisions.md)). Explainability is a first-class requirement, not an afterthought.

---

## Why it matters

- **Trust:** users act on notifications only if they understand the reasoning (drives metric M5, [Success Criteria](../01_Project_Vision/Success_Criteria.md)).
- **Tunability:** clear breakdowns show which weights to adjust.
- **Debuggability:** wrong scores are diagnosable.
- **Future-proofing:** even ML rankers must expose attributions ([Future Scoring Improvements](Future_Scoring_Improvements.md)).

---

## The breakdown contract

Every scored listing carries a `score_breakdown` (see [Scoring Model](../03_Data_Model/Scoring_Model.md)) with:

- `weights` — the weight per feature.
- `subscores` — each feature's `[0,1]` score.
- `contributions` — `weight × subscore` per feature.
- `reasons` — human-readable strings.

```json
{
  "score": 0.89,
  "contributions": { "price": 0.27, "location": 0.255, "size": 0.147 },
  "reasons": [
    "12% below Mokotów median price/m²",
    "400 m to a park, 600 m to metro",
    "44.5 m² matches your ~45 m² target",
    "Private seller"
  ]
}
```

---

## From numbers to sentences

Each feature has a **reason template** turning its sub-score inputs into plain language.

| Feature | Template |
|---------|----------|
| Price | "{pct}% {below/above} {segment} median ({listing} vs {baseline} PLN/m²)" |
| Location | "{dist} m to {poi}" for top POIs |
| Size | "{area} m² {matches/near} your {target} m² target" |
| Condition | "{condition}, built {year}" |
| Seller | "{Private/Agency/Developer} seller" |

Honesty rule: **never overstate confidence** — if geo is coarse, say "in Mokotów" not "400 m to park." See [Location Scoring](Location_Scoring.md).

---

## Visualizing contributions

A simple contribution bar communicates the "why" at a glance (planned for the [Streamlit Dashboard](../10_Future_Features/Streamlit_Dashboard.md)):

```mermaid
flowchart LR
    P["Price +0.27"] --> T
    L["Location +0.255"] --> T
    S["Size +0.147"] --> T
    C["Condition +0.08"] --> T
    O["Other +0.14"] --> T
    T["Total 0.89"]
```

---

## Explainability across the roadmap

| Stage | How explanation is produced |
|-------|-----------------------------|
| Rule-based (now) | Direct: contributions + reason templates |
| Adaptive weights | Same, with updated weights shown |
| ML re-rank | SHAP/feature attributions mapped to the same reason vocabulary |
| Learned ranker | Attribution required before any score is surfaced |

The **reason vocabulary stays stable** so the UI and notifications don't change as the model evolves.

---

## In notifications

Notifications include a concise "why" so the user can act without opening the app:

> 🏠 **Mokotów, 2 rooms, 44.5 m² — 749,000 PLN** (score 0.89)
> 12% below area median · 400 m to metro · private seller

See [Data Flow](../02_Architecture/Data_Flow.md).

---

## Auditing & reproducibility

- Every score is reproducible from the listing + versioned weights + versioned baselines.
- Merge decisions ([Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)) are similarly logged with their signal breakdown — explainable dedup.

---

## Anti-patterns

- ❌ A bare number with no rationale.
- ❌ Explanations that don't match the actual computation.
- ❌ Overstated precision beyond `geo_confidence`.
- ❌ Black-box ML scores surfaced without attribution.

---

## Related documents

- [Current Scoring](Current_Scoring.md)
- [Scoring Model](../03_Data_Model/Scoring_Model.md)
- [Future Scoring Improvements](Future_Scoring_Improvements.md)

> **TODO:** Freeze the reason-template vocabulary so UI, notifications, and future ML explanations share one language.
