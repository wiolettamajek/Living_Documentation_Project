# Future Scoring Improvements

The current scorer ([Current Scoring](Current_Scoring.md)) is rule-based and static. This document sketches the evolution toward adaptive, learned, and richer scoring — while preserving explainability.

---

## Roadmap

```mermaid
flowchart LR
    R[Rule-based\nstatic weights] --> A[Adaptive weights\nfrom feedback]
    A --> H[Hybrid\nrules + ML re-rank]
    H --> L[Learned ranker\nwith explanations]
```

| Stage | Description | Status |
|-------|-------------|--------|
| Rule-based | Current weighted formula | ✅ |
| Feedback capture | Log user actions (opened, saved, dismissed) | 📋 |
| Adaptive weights | Adjust weights from feedback | 💡 |
| ML re-rank | ML model re-ranks top-N candidates | 💡 |
| Learned ranker | Full learning-to-rank with SHAP explanations | 💡 |

---

## 1. Feedback loop

Capture implicit and explicit signals to learn preferences:

- **Implicit:** notification opened, listing clicked, saved, ignored, dismissed.
- **Explicit:** thumbs up/down, "not interested" reasons.

```mermaid
flowchart LR
    N[Notification] --> U[User action]
    U --> FB[(Feedback store)]
    FB --> T[Tune weights / train model]
    T --> S[Updated scorer]
    S --> N
```

Feeds metric M5 (notification precision) in [Success Criteria](../01_Project_Vision/Success_Criteria.md) and the [Recommendation Engine](../10_Future_Features/Recommendation_Engine.md).

---

## 2. Better price intelligence

- Replace static medians with a **valuation model** predicting fair price from features, then score by predicted under/over-pricing. See [Machine Learning](../10_Future_Features/Machine_Learning.md).
- Segment baselines by district, building age, condition. See [Price Scoring](Price_Scoring.md).

---

## 3. Richer location scoring

- Multi-POI aggregation (transit, parks, schools, groceries) with per-user weights.
- Isochrone/commute-time scoring to key destinations (work, family). See [Location Scoring](Location_Scoring.md).
- Noise/greenery/air-quality layers (data permitting).

---

## 4. Learning-to-rank (LTR)

- Use rule-based sub-scores as **features** into an LTR model (e.g., gradient-boosted trees).
- Train on feedback-derived relevance labels.
- **Preserve explainability** via SHAP/feature-attribution so every ranked listing still has a "why." See [Explainability](Explainability.md).

```mermaid
flowchart LR
    subgraph Features
        f1[Price sub-score]
        f2[Location sub-score]
        f3[Size]
        f4[Condition]
        f5[...]
    end
    Features --> M[LTR model]
    M --> RS[Ranked list]
    M --> EX[SHAP explanations]
```

---

## 5. Personalization & multiple profiles

- Support multiple preference profiles (e.g., "investment" vs. "live-in").
- Learn per-profile weightings.

---

## 6. Time-aware scoring

- Boost freshly-listed strong matches (speed matters — [Problem Statement](../01_Project_Vision/Problem_Statement.md)).
- Factor price-drop momentum from [Price Tracking](../10_Future_Features/Price_Tracking.md).

---

## Guardrails

- **Explainability is mandatory** at every stage (ADR-006). No black-box score reaches the user without a rationale.
- **Reproducibility:** versioned models + versioned baselines so any score can be recomputed.
- **Cold-start safety:** fall back to rule-based scoring when feedback/data is insufficient.

---

## Related documents

- [Current Scoring](Current_Scoring.md)
- [Explainability](Explainability.md)
- [Machine Learning](../10_Future_Features/Machine_Learning.md)
- [Recommendation Engine](../10_Future_Features/Recommendation_Engine.md)

> **TODO:** Design the feedback event schema; it's the prerequisite for every learned improvement here.
