# Data Quality

Data quality (DQ) is what makes REIP **trustworthy** (business goal G5, [Business Goals](../01_Project_Vision/Business_Goals.md)). Scraped data is inherently messy; DQ checks catch problems before they corrupt scoring, dedup, or notifications.

---

## Dimensions of quality

| Dimension | Question | Example check |
|-----------|----------|---------------|
| **Validity** | Does data match the schema/types? | price is a positive integer |
| **Completeness** | Are required fields present? | area and price non-null |
| **Consistency** | Do derived values agree? | `price_per_m2 ≈ price/area` |
| **Plausibility** | Is the value realistic? | area between 10–300 m² |
| **Uniqueness** | Are duplicates handled? | dedup precision/recall |
| **Freshness** | Is data current? | last_seen within cycle |

---

## Validation at the boundary

Validation happens at the **normalizer** boundary. Records that fail are **quarantined** (with raw payload + error), never silently dropped.

```mermaid
flowchart LR
    R[RawListing] --> N[Normalize]
    N --> V{Valid + plausible?}
    V -->|Yes| OK[Listing -> pipeline]
    V -->|No| Q[(Quarantine)]
    Q --> RPT[DQ report + alert]
```

See [Listing Model](../03_Data_Model/Listing_Model.md), [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md).

---

## Check catalog

### Schema/validity
- Types and enums conform (Pydantic-style validation).
- Required fields present: `source`, `url`, `price`, `area_m2`, `city`, `offer_type`.

### Plausibility ranges
| Field | Plausible range |
|-------|-----------------|
| `area_m2` | 10 – 300 |
| `price` (sale) | segment-dependent bounds |
| `price_per_m2` | within segment distribution |
| `rooms` | 1 – 10 |
| `floor` | -1 – 60 |
| `year_built` | 1850 – current+2 |

### Consistency
- `price_per_m2` recomputed and compared to source-provided value.
- `rooms` vs. `area` sanity (very small area with many rooms → flag).

### Drift detection (the critical one)
- **Field-null-rate spikes:** if a normally-populated field's null rate jumps, a parser likely broke (TD-03). Alert.
- **Volume drops:** if a source's listing count falls abnormally, suspect a block or markup change. See [Anti-Bot Strategies](../05_Scraping_Strategy/Anti_Bot_Strategies.md).

```mermaid
flowchart LR
    RUN[Run stats] --> B{Null rate spike?}
    B -->|Yes| A1[Alert: possible parser break]
    RUN --> C{Volume drop?}
    C -->|Yes| A2[Alert: possible block/markup change]
```

---

## Quarantine & remediation

- Quarantined records retain raw payload + failure reason.
- A DQ report summarizes counts by source and failure type.
- After a parser fix, quarantined raw data can be **reprocessed** (raw is persisted). See [ETL Pipeline](ETL_Pipeline.md).

---

## DQ metrics (feed Success Criteria)

| Metric | Definition | Target | Ref |
|--------|------------|--------|-----|
| Validity rate | valid ÷ total | ≥ 99% (M7) | [Success Criteria](../01_Project_Vision/Success_Criteria.md) |
| Field coverage | non-null ÷ expected-non-null | source-specific | — |
| Quarantine rate | quarantined ÷ total | low, stable | — |
| Consistency pass | consistent ÷ total | high | — |

---

## Governance

- Every DQ rule is documented and versioned.
- Thresholds are config-driven (ADR-007).
- DQ failures route to [Monitoring](Monitoring.md) and [Logging](Logging.md).

---

## Relationship to other components

- **Scoring** trusts DQ-passed data (bad prices would poison [Price Scoring](../06_Scoring/Price_Scoring.md)).
- **Dedup** relies on field coverage (missing geo/area weakens matching, [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)).
- **Notifications** must never fire on invalid data.

---

## Related documents

- [Listing Model](../03_Data_Model/Listing_Model.md)
- [ETL Pipeline](ETL_Pipeline.md)
- [Monitoring](Monitoring.md)
- [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md)

> **TODO:** Encode the plausibility ranges and drift thresholds into a versioned DQ config; consider a framework (e.g., Great Expectations) at scale.
