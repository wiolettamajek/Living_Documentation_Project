# Market Analytics

> Status: 💡 Idea · Value: High · Backlog: F-03 in [Future Ideas](../09_Product_Backlog/Future_Ideas.md)

Turn REIP's accumulated listing and price-history data into **market intelligence**: neighborhood price trends, over/under-pricing detection, and supply/demand signals.

---

## Why

Beyond finding one flat, the data reveals the *market*: where prices are rising, which districts offer value, how long flats sit before selling. This deepens decision-making and powers [Price Scoring](../06_Scoring/Price_Scoring.md) and [Machine Learning](Machine_Learning.md).

---

## Analytics catalog

| Analysis | Question | Data |
|----------|----------|------|
| Price trends | How is €/m² moving per district over time? | `price_history`, listings |
| Value map | Which districts are cheap relative to amenities? | listings + [Location Scoring](../06_Scoring/Location_Scoring.md) POIs |
| Days-on-market | How fast do flats sell by segment? | first/last seen, status |
| Discount patterns | How much do prices drop before delisting? | `price_history` |
| Supply | How many active listings per segment? | listings |
| Over/under-priced | Which listings deviate from segment norms? | baselines ([Price Scoring](../06_Scoring/Price_Scoring.md)) |

---

## Data pipeline

```mermaid
flowchart LR
    L[(Listings)] --> AGG[Aggregate by segment + time]
    PH[(Price history)] --> AGG
    AGG --> MET[(Analytics tables)]
    MET --> DASH[Dashboard analytics]
    MET --> BL[Refresh price baselines]
    BL --> SCORE[Scoring]
```

Analytics are computed as periodic aggregations (a natural Airflow DAG task, [Airflow Orchestration](Airflow_Orchestration.md)) into summary tables, then visualized in the [Streamlit Dashboard](Streamlit_Dashboard.md).

---

## Segmentation dimensions

- Geography: city → district.
- Property: rooms, area band, market (primary/secondary), condition.
- Time: weekly/monthly buckets.

Consistent segmentation keeps analytics aligned with scoring baselines ([Price Scoring](../06_Scoring/Price_Scoring.md)).

---

## Example visualizations

- Line chart: median €/m² per district over time.
- Heatmap: value score by district (price vs. amenities).
- Histogram: days-on-market distribution.
- Scatter: listing price vs. predicted fair price ([Machine Learning](Machine_Learning.md)).

---

## Data-quality dependency

Analytics amplify data problems — a parser bug skews trends. Robust [Data Quality](../07_Data_Engineering/Data_Quality.md) and [Deduplication](../03_Data_Model/Deduplication_Strategy.md) (to avoid double-counting) are prerequisites for trustworthy analytics.

```mermaid
flowchart LR
    DQ[Clean data] --> DED[Deduplicated]
    DED --> AN[Reliable analytics]
    AN --> DEC[Better decisions + baselines]
```

---

## Prerequisites

- Accumulated history ([Price Tracking](Price_Tracking.md)).
- PostgreSQL for efficient aggregation (T-01).
- Dashboard to surface results ([Streamlit Dashboard](Streamlit_Dashboard.md)).

---

## Related documents

- [Price Tracking](Price_Tracking.md)
- [Price Scoring](../06_Scoring/Price_Scoring.md)
- [Machine Learning](Machine_Learning.md)
- [Streamlit Dashboard](Streamlit_Dashboard.md)

> **TODO:** Define the analytics summary-table schema and refresh cadence; decide minimum sample sizes to avoid noisy segments.
