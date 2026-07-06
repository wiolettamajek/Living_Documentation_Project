# Scoring Model

The data-model view of scoring: what inputs feed the score, what shape the output takes, and how it is stored. For the algorithm and weights see [Current Scoring](../06_Scoring/Current_Scoring.md); for user-facing rationale see [Explainability](../06_Scoring/Explainability.md).

---

## Score definition

A **score** is a single number in `[0, 1]` expressing how well a canonical listing matches the user's preferences. It is computed as a **weighted aggregation of feature sub-scores**, each also in `[0, 1]`.

$$
\text{score} = \frac{\sum_{f \in F} w_f \cdot s_f}{\sum_{f \in F} w_f}
$$

where $s_f$ is the sub-score for feature $f$ and $w_f$ its configured weight.

---

## Feature inputs

| Feature | Source fields | Sub-score doc |
|---------|---------------|---------------|
| Price | `price`, `price_per_m2`, market baseline | [Price Scoring](../06_Scoring/Price_Scoring.md) |
| Location | `latitude`, `longitude`, `district`, POIs | [Location Scoring](../06_Scoring/Location_Scoring.md) |
| Size | `area_m2`, `rooms` | [Current Scoring](../06_Scoring/Current_Scoring.md) |
| Condition | `condition`, `year_built` | [Current Scoring](../06_Scoring/Current_Scoring.md) |
| Floor | `floor`, `floors_total` | [Current Scoring](../06_Scoring/Current_Scoring.md) |
| Seller | `seller_type` | [Current Scoring](../06_Scoring/Current_Scoring.md) |
| Features | `features[]` | [Current Scoring](../06_Scoring/Current_Scoring.md) |

---

## Score output shape

Stored on the listing as `score` (float) plus a structured `score_breakdown`:

```json
{
  "score": 0.82,
  "weights": { "price": 0.30, "location": 0.30, "size": 0.15, "condition": 0.10, "floor": 0.05, "seller": 0.05, "features": 0.05 },
  "subscores": { "price": 0.90, "location": 0.85, "size": 0.70, "condition": 0.80, "floor": 0.60, "seller": 1.00, "features": 0.75 },
  "contributions": { "price": 0.27, "location": 0.255, "size": 0.105 },
  "reasons": ["12% below area median price/m²", "400 m from a park", "private seller"]
}
```

The `breakdown` is what makes scores explainable and auditable (metric M5, [Success Criteria](../01_Project_Vision/Success_Criteria.md)).

---

## Data flow into scoring

```mermaid
flowchart LR
    L[Canonical Listing] --> FE[Feature extraction]
    B[(Market baselines)] --> FE
    P[(POI dataset)] --> FE
    CFG[[Weights config]] --> AGG
    FE --> SUB[Per-feature sub-scores]
    SUB --> AGG[Weighted aggregation]
    AGG --> OUT[score + breakdown]
    OUT --> DB[(Storage)]
```

---

## Baselines and reference data

Scoring depends on reference datasets that must be maintained:

- **Price baselines** — median `price_per_m2` per city/district, refreshed periodically from ingested data.
- **POI dataset** — parks, transit, schools for [Location Scoring](../06_Scoring/Location_Scoring.md).
- **Preference profile** — the user's weights, targets, and hard constraints ([Filtering Model](Filtering_Model.md)).

These are **inputs**, versioned separately from listings, so a re-score is reproducible.

---

## Recomputation policy

- Scores recompute when: a listing changes materially, weights change, or baselines refresh.
- Recomputation is **idempotent** and writes a new `score_breakdown`.
- Historical scores are not overwritten destructively if analytics need them (future — see [Market Analytics](../10_Future_Features/Market_Analytics.md)).

---

## Relationship to ML (future)

The rule-based `subscores` become **features** for a future ML ranker. The output contract (`score` + `breakdown`) stays stable so downstream (notifier, dashboard) is unaffected. See [Machine Learning](../10_Future_Features/Machine_Learning.md) and [Future Scoring Improvements](../06_Scoring/Future_Scoring_Improvements.md).

---

## Related documents

- [Current Scoring](../06_Scoring/Current_Scoring.md)
- [Explainability](../06_Scoring/Explainability.md)
- [Listing Model](Listing_Model.md)
- [Filtering Model](Filtering_Model.md)

> **TODO:** Define the refresh cadence and storage location for price baselines and the POI dataset.
