# Recommendation Engine

> Status: 💡 Idea · Value: High · Effort: Large · Backlog: F-04 in [Future Ideas](../09_Product_Backlog/Future_Ideas.md)

Learn the user's preferences **implicitly** from behavior and improve ranking beyond hand-tuned weights ([Current Scoring](../06_Scoring/Current_Scoring.md)), while preserving explainability.

---

## Why

Hand-tuned weights are a good start but static. Users reveal preferences through actions (opening, saving, dismissing). A recommendation layer adapts ranking to what the user actually likes — improving notification precision (metric M5, [Success Criteria](../01_Project_Vision/Success_Criteria.md)).

---

## Prerequisite: feedback signal

Depends entirely on the **feedback event schema** (T-15, [Technical Backlog](../09_Product_Backlog/Technical_Backlog.md)):

| Signal | Type | Meaning |
|--------|------|---------|
| notification_opened | implicit | mild interest |
| listing_clicked | implicit | interest |
| saved / shortlisted | explicit-ish | strong positive |
| dismissed / not_interested | explicit | negative (with reason if given) |
| contacted | implicit | very strong positive |

See [Future Scoring Improvements](../06_Scoring/Future_Scoring_Improvements.md).

---

## Approach (staged)

```mermaid
flowchart LR
    R[Rule-based scoring] --> A[Adaptive weights\nfrom feedback]
    A --> H[Hybrid re-rank\nrules + learned]
    H --> CF[Content-based / LTR model]
```

1. **Adaptive weights:** nudge feature weights based on aggregate feedback (e.g., user keeps saving cheaper flats → raise price weight).
2. **Content-based filtering:** build a preference vector from liked listings' features; rank by similarity.
3. **Learning-to-rank:** train on feedback-derived labels using rule sub-scores as features.

Start simple; escalate only with enough data (cold-start safety).

---

## Content-based model sketch

```mermaid
flowchart LR
    LIKED[Liked listings] --> PV[Preference vector\nfeature averages]
    NEW[Candidate listing] --> SIM[Similarity to preference vector]
    PV --> SIM
    SIM --> RANK[Personalized boost]
    RANK --> SCORE[Blend with rule score]
```

Blend the personalized signal with the transparent rule score rather than replacing it — keeps a stable, explainable floor.

---

## Explainability requirement

Recommendations must still answer "**why this listing?**" (ADR-006). Use:

- Feature attributions (which features drove the boost).
- Human phrasing reusing the reason vocabulary ([Explainability](../06_Scoring/Explainability.md)), e.g., "similar to flats you saved: private seller, near a park."

---

## Cold-start & fallbacks

- New user / sparse feedback → fall back to rule-based scoring.
- Guard against feedback loops that narrow results too aggressively (maintain some exploration).

---

## Risks

| Risk | Mitigation |
|------|------------|
| Overfitting to few signals | blend with rules; regularize |
| Filter bubble | inject exploration/diversity |
| Opaque recommendations | mandatory attributions |
| Sparse data | staged rollout, cold-start fallback |

---

## Prerequisites

- Feedback schema + capture (T-15).
- Dashboard/notification feedback controls (F-14, [Future Ideas](../09_Product_Backlog/Future_Ideas.md)).
- Sufficient interaction history.

---

## Related documents

- [Future Scoring Improvements](../06_Scoring/Future_Scoring_Improvements.md)
- [Explainability](../06_Scoring/Explainability.md)
- [Machine Learning](Machine_Learning.md)
- [AI Property Assistant](AI_Property_Assistant.md)

> **TODO:** Specify the feedback event schema first — it blocks this and all learned-scoring work.
