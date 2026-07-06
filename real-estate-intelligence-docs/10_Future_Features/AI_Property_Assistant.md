# AI Property Assistant

> Status: 💡 Idea · Value: Medium · Effort: Large · Backlog: F-05 in [Future Ideas](../09_Product_Backlog/Future_Ideas.md)

A natural-language interface to the REIP dataset — ask questions about the market and listings in plain language and get grounded, explainable answers.

---

## Vision

> "Show me quiet 2-room flats under 700k in Mokotów that dropped in price this month, and explain why they're good value."

An LLM-powered assistant translates such queries into filters/queries over REIP's structured data and returns ranked, explained results — combining the platform's [Scoring](../06_Scoring/Current_Scoring.md), [Deduplication](../03_Data_Model/Deduplication_Strategy.md), and [Price Tracking](Price_Tracking.md).

---

## Architecture (RAG over structured data)

```mermaid
flowchart LR
    Q[User NL query] --> NLU[LLM: parse intent -> structured query]
    NLU --> QE[Query engine over storage]
    DB[(Listings + history)] --> QE
    QE --> RES[Ranked results + breakdowns]
    RES --> GEN[LLM: grounded natural-language answer]
    GEN --> U[User]
```

- The LLM **translates** NL → structured filters/queries; it does **not** invent listing data.
- Answers are **grounded** in retrieved records and their score breakdowns ([Explainability](../06_Scoring/Explainability.md)).

---

## Capabilities

| Capability | Example |
|-----------|---------|
| NL filtering | "3 rooms, near metro, under 900k" → [Filtering Model](../03_Data_Model/Filtering_Model.md) params |
| Explanations | "Why is this a good deal?" → uses score breakdown |
| Comparisons | "Compare these two flats" |
| Market Q&A | "Are prices rising in Praga?" → [Market Analytics](Market_Analytics.md) |
| Summaries | "Summarize new strong matches today" |

---

## Grounding & anti-hallucination

Critical: the assistant must **never fabricate** listings, prices, or facts.

- Retrieve-then-generate: answers cite actual records.
- Numeric claims come from the database, not the model.
- Respect `geo_confidence` and data quality when phrasing ([Data Quality](../07_Data_Engineering/Data_Quality.md)).
- If data is missing, say so rather than guess.

```mermaid
flowchart TD
    G[Generate answer] --> C{Every claim backed by retrieved data?}
    C -->|No| FIX[Drop/soften unsupported claim]
    C -->|Yes| OUT[Return grounded answer]
```

---

## Privacy & ethics

- Operate only over already-collected, minimized data ([Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md)).
- Do not expose personal seller data beyond what the user needs to act.
- Keep secrets/keys server-side ([Azure Deployment](Azure_Deployment.md), TD-08).

---

## Relationship to other features

- Uses [Scoring](../06_Scoring/Current_Scoring.md) + [Explainability](../06_Scoring/Explainability.md) for "why."
- Uses [Price Tracking](Price_Tracking.md) + [Market Analytics](Market_Analytics.md) for trends.
- Complements the [Recommendation Engine](Recommendation_Engine.md) (assistant = pull; recommender = push).
- Surfaced via the [Streamlit Dashboard](Streamlit_Dashboard.md).

---

## Risks

| Risk | Mitigation |
|------|------------|
| Hallucinated facts | strict retrieve-then-generate grounding |
| Misparsed queries | confirm parsed filters; show them to user |
| Cost/latency | cache, limit context, use smaller models where possible |
| Over-trust | always show underlying listings + breakdowns |

---

## Related documents

- [Explainability](../06_Scoring/Explainability.md)
- [Market Analytics](Market_Analytics.md)
- [Recommendation Engine](Recommendation_Engine.md)
- [Machine Learning](Machine_Learning.md)

> **TODO:** Prototype the NL→structured-query translation and define the grounding/citation contract for answers.
