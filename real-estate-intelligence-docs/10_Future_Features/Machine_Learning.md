# Machine Learning

> Status: 💡 Idea · Value: High · Effort: Large · Backlog: F-06 in [Future Ideas](../09_Product_Backlog/Future_Ideas.md)

Introduce ML where it clearly beats rules: **price valuation** (fair-price prediction / deal detection) and **learning-to-rank**. ML augments — never replaces — the explainable core (ADR-006).

---

## Where ML helps

| Use case | Model type | Replaces/augments |
|----------|-----------|-------------------|
| Fair-price valuation | regression (gradient-boosted trees) | augments [Price Scoring](../06_Scoring/Price_Scoring.md) baselines |
| Deal detection | valuation residuals | flags under-priced listings |
| Learning-to-rank | LTR (e.g., LambdaMART) | augments [Current Scoring](../06_Scoring/Current_Scoring.md) |
| Duplicate matching | classifier on pair features | strengthens [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md) |
| Image understanding | CNN | condition/room detection (F-11) |

---

## 1. Price valuation model

Predict a listing's fair price from its features; score by how far the actual price sits below the prediction.

```mermaid
flowchart LR
    F[Features: area, rooms, district, floor, year, condition, location scores] --> M[Valuation model]
    M --> P[Predicted fair price]
    P --> R[Residual = predicted - actual]
    R --> S[Deal score: bigger positive residual = better deal]
```

- Training data: accumulated listings + eventual sale/withdrawal signals ([Price Tracking](Price_Tracking.md), [Market Analytics](Market_Analytics.md)).
- Replaces static median baselines with a learned, feature-aware estimate.

---

## 2. Learning-to-rank

Use the rule-based sub-scores as **features** into an LTR model trained on feedback-derived relevance ([Recommendation Engine](Recommendation_Engine.md)).

```mermaid
flowchart LR
    SUB[Rule sub-scores + raw features] --> LTR[LTR model]
    FB[(Feedback labels)] --> LTR
    LTR --> RANK[Ranked list]
    LTR --> SHAP[SHAP attributions]
    SHAP --> EX[Explanations]
```

Explainability preserved via SHAP/attribution mapped to the reason vocabulary ([Explainability](../06_Scoring/Explainability.md)).

---

## 3. Dedup classifier

Turn the hand-weighted similarity ([Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)) into a learned classifier trained on the labeled duplicate dataset (T-12):

- Features: area/price/geo deltas, text similarity, image-hash overlap.
- Output: duplicate probability → calibrated threshold (precision-first, ADR-005).

---

## ML lifecycle & governance

```mermaid
flowchart LR
    D[Data prep] --> T[Train]
    T --> E[Evaluate offline]
    E --> V{Beats current?}
    V -->|No| ITER[Iterate]
    V -->|Yes| REG[Register versioned model]
    REG --> DEP[Deploy behind stable score contract]
    DEP --> MON[Monitor drift]
    MON --> D
```

- **Versioned models + versioned baselines** → reproducible scores ([Scoring Model](../03_Data_Model/Scoring_Model.md)).
- **Stable output contract** (`score` + `breakdown`) so downstream is unaffected.
- **Drift monitoring** on inputs and performance ([Monitoring](../07_Data_Engineering/Monitoring.md)).

---

## Guardrails

- **Explainability mandatory** — no black-box score reaches the user without attribution (ADR-006).
- **Cold-start fallback** to rule-based scoring when data/model is insufficient.
- **Precision-first** for dedup classifier (never trade user-visible correctness for recall).
- **Data quality first** — ML magnifies bad data ([Data Quality](../07_Data_Engineering/Data_Quality.md)).

---

## Prerequisites

- Historical data ([Price Tracking](Price_Tracking.md)).
- Feedback schema (T-15) for ranking.
- Labeled dedup dataset (T-12).
- PostgreSQL + compute ([Azure Deployment](Azure_Deployment.md)).

---

## Related documents

- [Future Scoring Improvements](../06_Scoring/Future_Scoring_Improvements.md)
- [Price Scoring](../06_Scoring/Price_Scoring.md)
- [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)
- [Recommendation Engine](Recommendation_Engine.md)

> **TODO:** Choose the ML stack and experiment-tracking approach; define offline evaluation metrics before any model ships.
