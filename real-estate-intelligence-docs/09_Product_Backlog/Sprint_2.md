# Sprint 2 — More Sources, Dedup & Scoring

**Goal:** Broaden coverage and add the **intelligence layer** — deduplication and explainable scoring across multiple sources.

---

## Sprint goal

> At least 3 sources feed a unified, deduplicated dataset that is scored with an explainable breakdown and stored with price history.

---

## Backlog items

| ID | Story | Priority | Refs |
|----|-------|----------|------|
| S2-1 | Add OLX scraper + parser + fixture | High | [OLX](../04_Sources/OLX.md) |
| S2-2 | Add one more source (Morizon or Adresowo) | High | [Morizon](../04_Sources/Morizon.md), [Adresowo](../04_Sources/Adresowo.md) |
| S2-3 | Normalizers for new sources | High | [Listing Model](../03_Data_Model/Listing_Model.md) |
| S2-4 | Deduplication engine (blocking + similarity) | High | [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md) |
| S2-5 | Canonical table + representative selection | High | [Database Schema](../03_Data_Model/Database_Schema.md) |
| S2-6 | Rule-based scorer + breakdown | High | [Current Scoring](../06_Scoring/Current_Scoring.md), [Explainability](../06_Scoring/Explainability.md) |
| S2-7 | Price + location sub-scores | High | [Price Scoring](../06_Scoring/Price_Scoring.md), [Location Scoring](../06_Scoring/Location_Scoring.md) |
| S2-8 | Price history on change | Medium | [Data Flow](../02_Architecture/Data_Flow.md) |
| S2-9 | Geocoding integration | Medium | TD-05, [Location Scoring](../06_Scoring/Location_Scoring.md) |

---

## Definition of done

- [ ] ≥3 sources produce canonical listings.
- [ ] Cross-source duplicates merge with high precision (spot-checked).
- [ ] Every listing has a score + explainable breakdown.
- [ ] Price changes append to `price_history`.
- [ ] Dedup and scoring have unit tests (incl. the "same building" negative case).

---

## Intelligence layer added

```mermaid
flowchart LR
    M[3 sources normalized] --> F[Filter]
    F --> D[Dedup: blocking + similarity]
    D --> C[(Canonical)]
    C --> S[Score: price+location+...]
    S --> DB[(Storage + history)]
```

---

## Risks

| Risk | Mitigation |
|------|------------|
| False merges (same building) | precision-first thresholds, negative tests (ADR-005) |
| Geocoding gaps | downweight geo, use district fallback (TD-05) |
| Noisy OLX data | quality filters + tolerant parsing ([Data Quality](../07_Data_Engineering/Data_Quality.md)) |
| Baseline data sparse | minimum sample size per segment ([Price Scoring](../06_Scoring/Price_Scoring.md)) |

---

## Related documents

- [Sprint 1](Sprint_1.md) · [Sprint 3](Sprint_3.md)
- [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)
- [Current Scoring](../06_Scoring/Current_Scoring.md)

> **TODO:** Decide the 3rd source and lock the geocoding provider.
