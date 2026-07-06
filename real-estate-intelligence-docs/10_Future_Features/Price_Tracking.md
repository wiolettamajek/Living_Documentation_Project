# Price Tracking

> Status: 📋 Planned · Value: High · Backlog: F-02 in [Future Ideas](../09_Product_Backlog/Future_Ideas.md)

Track how listing prices change over time to detect **price drops** (a strong buy signal) and to power **market analytics** and **valuation**.

---

## Why

A price drop often means a motivated seller. Catching it fast is directly valuable ([Problem Statement](../01_Project_Vision/Problem_Statement.md)). Historical prices also feed [Market Analytics](Market_Analytics.md), [Price Scoring](../06_Scoring/Price_Scoring.md), and [Machine Learning](Machine_Learning.md).

---

## Data foundation

Already designed into the schema: the append-only `price_history` table ([Database Schema](../03_Data_Model/Database_Schema.md)). Each time a listing's price changes, a row is appended.

```mermaid
flowchart LR
    L[Listing seen] --> C{Price changed?}
    C -->|Yes| A[Append price_history row]
    C -->|No| T[Update last_seen]
    A --> D{Drop past delta?}
    D -->|Yes| N[Price-drop notification]
```

---

## Capabilities

| Capability | Description |
|-----------|-------------|
| Price-drop alerts | Notify when price falls past a configured absolute/relative delta |
| Price history chart | Per-listing timeline (dashboard) |
| Momentum signal | Recent drop trend feeds scoring ([Future Scoring Improvements](../06_Scoring/Future_Scoring_Improvements.md)) |
| Days-on-market | Time since `first_seen_at`; long + dropping = negotiable |
| Relist detection | Same flat re-listed at new price (via [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)) |

---

## Price-drop notification

Fires when a canonical listing's price drops by ≥ a threshold and the listing still passes filters/scoring:

> 📉 **Mokotów, 44.5 m² — now 719,000 PLN** (was 749,000, −4%)
> Still 15% below area median · dropped after 21 days on market

Integrates with the notifier ([Data Flow](../02_Architecture/Data_Flow.md)) and alert-dedup (TD-07) so repeated tiny fluctuations don't spam.

---

## Handling relists

Sellers/agencies often delete and re-post to appear "fresh," sometimes at a different price. Correct tracking requires linking the relist to the same canonical apartment:

```mermaid
flowchart LR
    OLD[Old listing inactive] --> RE[New listing appears]
    RE --> DED[Dedup matches canonical]
    DED --> PH[Continue price history on canonical]
```

This makes **dedup a prerequisite** for accurate long-term price tracking.

---

## Analytics enabled

- District/city median price trends over time ([Market Analytics](Market_Analytics.md)).
- Distribution of days-on-market.
- Discount patterns (how much prices typically drop before selling).

---

## Considerations

| Concern | Approach |
|---------|----------|
| Noise (small fluctuations) | threshold + alert-dedup |
| Storage growth | `price_history` is small; retain indefinitely ([Backup Strategy](../11_Operations/Backup_Strategy.md)) |
| Attribution to canonical | rely on precision-first dedup (ADR-005) |
| Currency | PLN only for now ([Listing Model](../03_Data_Model/Listing_Model.md)) |

---

## Related documents

- [Database Schema](../03_Data_Model/Database_Schema.md)
- [Price Scoring](../06_Scoring/Price_Scoring.md)
- [Market Analytics](Market_Analytics.md)
- [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)

> **TODO:** Define drop thresholds (absolute + %) and the momentum feature specification for scoring.
