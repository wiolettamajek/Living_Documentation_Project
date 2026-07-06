# Current Scoring

The scoring engine ranks canonical listings by fit to the user's preferences. It is **rule-based, weighted, and fully explainable** (ADR-006 in [Design Decisions](../02_Architecture/Design_Decisions.md)). Data-model view: [Scoring Model](../03_Data_Model/Scoring_Model.md).

---

## Formula

$$
\text{score} = \frac{\sum_{f} w_f \cdot s_f}{\sum_{f} w_f}, \quad s_f \in [0,1],\ \text{score} \in [0,1]
$$

Each feature contributes a sub-score $s_f$ times its weight $w_f$. The result is normalized to `[0,1]`.

---

## Features and default weights

| Feature | Weight | Sub-score basis | Detail |
|---------|--------|-----------------|--------|
| Price | 0.30 | value vs. market baseline | [Price Scoring](Price_Scoring.md) |
| Location | 0.30 | proximity to POIs, district | [Location Scoring](Location_Scoring.md) |
| Size | 0.15 | area/rooms vs. target | below |
| Condition | 0.10 | condition + year built | below |
| Floor | 0.05 | floor preference | below |
| Seller | 0.05 | private > agency | below |
| Features | 0.05 | desired amenities present | below |

Weights are **config**, not code (ADR-007). Users can retune without redeploying.

---

## Sub-score definitions

### Size
Preference for a target area with tolerance; too small penalized more than slightly larger.

```
s_size = clamp(1 - |area - target_area| / spread, 0, 1)
```

### Condition
`new`/`developer_state` = 1.0, `good` = 0.8, `to_renovate` = 0.4; adjusted by `year_built` recency.

### Floor
Encodes preferences like "not ground floor, not top floor"; middle floors score highest; ground/top penalized per config.

### Seller
`private` = 1.0, `developer` = 0.7, `agency` = 0.5 (configurable) — reflects preference to avoid agency margins.

### Features
Fraction of desired amenities present, with must-haves already enforced as hard filters ([Filtering Model](../03_Data_Model/Filtering_Model.md)).

---

## Pipeline position

```mermaid
flowchart LR
    D[Deduplicated listing] --> FE[Feature extraction]
    FE --> SS[Sub-scores]
    W[[Weights config]] --> AG[Weighted aggregate]
    SS --> AG
    AG --> OUT[score + breakdown]
    OUT --> ST[(Storage)]
    OUT --> NT{score >= threshold?}
    NT -->|Yes| N[Notify]
```

Scoring runs **after** filtering and deduplication, so only in-scope, unique listings are scored. See [Data Flow](../02_Architecture/Data_Flow.md).

---

## Worked example

Target: 2-room, ~45 m², Mokotów, private, ≤ 800k.

| Feature | Sub-score | Weight | Contribution |
|---------|-----------|--------|--------------|
| Price (12% below median) | 0.90 | 0.30 | 0.270 |
| Location (400 m to park, metro) | 0.85 | 0.30 | 0.255 |
| Size (44.5 m² vs 45) | 0.98 | 0.15 | 0.147 |
| Condition (good, 2015) | 0.80 | 0.10 | 0.080 |
| Floor (3 of 7) | 0.90 | 0.05 | 0.045 |
| Seller (private) | 1.00 | 0.05 | 0.050 |
| Features (balcony, elevator) | 0.75 | 0.05 | 0.038 |
| **Total** | | **1.00** | **0.885** |

Score ≈ **0.89** → strong match → notify. The breakdown is stored and shown; see [Explainability](Explainability.md).

---

## Thresholds

- **Notify threshold:** configurable (e.g., ≥ 0.75).
- **Highlight threshold:** for dashboard emphasis (future — see [Streamlit Dashboard](../10_Future_Features/Streamlit_Dashboard.md)).

---

## Limitations (current)

- Manual weight tuning; no learning from user feedback yet.
- Baselines must be maintained. See [Scoring Model](../03_Data_Model/Scoring_Model.md).
- No interaction effects between features (e.g., cheap *because* bad location).

Addressed in [Future Scoring Improvements](Future_Scoring_Improvements.md).

---

## Related documents

- [Scoring Model](../03_Data_Model/Scoring_Model.md)
- [Price Scoring](Price_Scoring.md)
- [Location Scoring](Location_Scoring.md)
- [Explainability](Explainability.md)
- [Future Scoring Improvements](Future_Scoring_Improvements.md)

> **TODO:** Externalize the full default weight/threshold config file and reference it here.
