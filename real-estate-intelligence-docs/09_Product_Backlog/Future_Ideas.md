# Future Ideas

A parking lot for **product-level ideas** beyond the MVP. These are not committed; they are captured so nothing is lost. Engineering/infra debt lives separately in [Technical Backlog](Technical_Backlog.md); large capabilities are detailed in [Future Features](../10_Future_Features/Streamlit_Dashboard.md).

---

## Idea backlog

| ID | Idea | Value | Effort | Status |
|----|------|-------|--------|--------|
| F-01 | Streamlit dashboard to browse/rank listings | High | M | 📋 [detail](../10_Future_Features/Streamlit_Dashboard.md) |
| F-02 | Price tracking + drop alerts | High | M | 📋 [detail](../10_Future_Features/Price_Tracking.md) |
| F-03 | Market analytics (district trends) | High | M–L | 💡 [detail](../10_Future_Features/Market_Analytics.md) |
| F-04 | Recommendation engine from feedback | High | L | 💡 [detail](../10_Future_Features/Recommendation_Engine.md) |
| F-05 | AI property assistant (NL queries) | Medium | L | 💡 [detail](../10_Future_Features/AI_Property_Assistant.md) |
| F-06 | ML valuation / deal detection | High | L | 💡 [detail](../10_Future_Features/Machine_Learning.md) |
| F-07 | Multiple preference profiles | Medium | S–M | 💡 [scoring](../06_Scoring/Future_Scoring_Improvements.md) |
| F-08 | Multi-channel notifications (email, push) | Medium | S | 💡 |
| F-09 | Commute-time (isochrone) location scoring | Medium | M | 💡 [location](../06_Scoring/Location_Scoring.md) |
| F-10 | Saved searches / watchlists | Medium | S | 💡 |
| F-11 | Image quality/room detection from photos | Low–Med | L | 💡 |
| F-12 | Fraud/scam detection heuristics | Medium | M | 💡 [data quality](../07_Data_Engineering/Data_Quality.md) |
| F-13 | Additional sources (new portals) | Medium | M | 💡 |
| F-14 | Mobile-friendly notification actions (save/dismiss) | Medium | M | 💡 feeds [feedback loop](../06_Scoring/Future_Scoring_Improvements.md) |

---

## Value vs. effort map

```mermaid
quadrantChart
    title Product idea prioritization
    x-axis Low effort --> High effort
    y-axis Low value --> High value
    quadrant-1 Big bets
    quadrant-2 Quick wins
    quadrant-3 Deprioritize
    quadrant-4 Fill-ins
    F-01: [0.45, 0.8]
    F-02: [0.45, 0.85]
    F-08: [0.2, 0.6]
    F-10: [0.25, 0.6]
    F-03: [0.7, 0.8]
    F-04: [0.8, 0.85]
    F-06: [0.8, 0.82]
    F-05: [0.75, 0.6]
    F-09: [0.5, 0.6]
```

---

## Promotion criteria (idea → roadmap)

An idea graduates to a sprint when:
1. MVP is complete and stable ([Success Criteria](../01_Project_Vision/Success_Criteria.md) Phase 1).
2. It advances a [Business Goal](../01_Project_Vision/Business_Goals.md).
3. Its prerequisites exist (e.g., F-04 needs the feedback event schema).
4. Effort/value justify it over alternatives.

```mermaid
flowchart LR
    I[Idea] --> P{MVP stable + prereqs met?}
    P -->|No| PARK[Stay parked]
    P -->|Yes| PR[Prioritize vs alternatives]
    PR --> SPR[Add to a sprint]
```

---

## Dependencies between ideas

- F-04 (recommendations), F-06 (ML), F-07 (profiles) all depend on the **feedback event schema** (see [Future Scoring Improvements](../06_Scoring/Future_Scoring_Improvements.md)).
- F-03 (analytics) and F-06 depend on **historical data** from F-02 (price tracking).
- F-01 (dashboard) is an enabler that makes many others visible/usable.

---

## Related documents

- [MVP](MVP.md)
- [Technical Backlog](Technical_Backlog.md)
- [Future Features](../10_Future_Features/Streamlit_Dashboard.md)

> **TODO:** Re-rank this list after MVP with real usage data; retire ideas that don't survive contact with reality.
