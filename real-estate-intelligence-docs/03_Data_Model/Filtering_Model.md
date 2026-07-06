# Filtering Model

Filtering applies **hard constraints** to remove out-of-scope listings *before* deduplication and scoring. It is binary (keep/drop), config-driven, and never ranks. Ranking is the [Scorer](../06_Scoring/Current_Scoring.md)'s job.

---

## Filter vs. score

| | Filter | Score |
|---|--------|-------|
| Question | "Is this even a candidate?" | "How good is this candidate?" |
| Output | keep / drop | number in [0,1] |
| Basis | hard constraints | soft preferences |
| Example | "price ≤ 800k" | "cheaper is better" |

A listing must **pass all filters** to proceed. Failing any one drops it.

---

## Filter categories

### 1. Scope filters (always on)
- `offer_type` matches target (`sale` or `rent`).
- `city` ∈ target cities.
- Listing is `active`.
- Required fields present (price, area) — else routed to [Data Quality](../07_Data_Engineering/Data_Quality.md).

### 2. Constraint filters (user config)
| Constraint | Example |
|-----------|---------|
| `price_max` | ≤ 800 000 PLN |
| `price_min` | ≥ 300 000 PLN |
| `area_min` | ≥ 38 m² |
| `rooms_min` | ≥ 2 |
| `floor_min` / `floor_max` | not ground floor |
| `exclude_seller_types` | exclude `agency` |
| `districts_allow` / `districts_block` | only selected districts |
| `year_built_min` | ≥ 1995 |
| `required_features` | must have `balcony` |
| `excluded_features` | no `ground_floor` |

### 3. Quality/noise filters
- Drop suspected spam/fake (heuristics: implausible price/m², missing area, duplicate-title spam).
- Drop listings failing validation.

---

## Evaluation order

```mermaid
flowchart TD
    L[Listing] --> S{Scope OK?}
    S -->|No| D[Drop: out of scope]
    S -->|Yes| C{Constraints OK?}
    C -->|No| D2[Drop: constraint]
    C -->|Yes| Q{Quality OK?}
    Q -->|No| D3[Drop: noise/invalid]
    Q -->|Yes| K[Keep -> Dedup]
```

Evaluate **cheapest, most-selective filters first** (scope before geometry before feature checks) to minimize work.

---

## Configuration example

```yaml
filters:
  offer_type: sale
  cities: [Warszawa, Kraków]
  price_min: 300000
  price_max: 800000
  area_min: 38
  rooms_min: 2
  floor_min: 1            # exclude ground floor
  exclude_seller_types: [agency]
  districts_block: [Rembertów]
  required_features: []
  excluded_features: [ground_floor]
  year_built_min: 1995
```

Filters are **declarative config**, not code (ADR-007 in [Design Decisions](../02_Architecture/Design_Decisions.md)), so they can change without redeployment.

---

## Soft vs. hard boundaries

Some criteria feel "hard" but are better as **soft score penalties** to avoid discarding near-misses:

- Ground floor → often a hard filter, but "floor" can also be a soft penalty.
- Slightly over budget → could be a steep price penalty rather than a hard cut.

Guidance: use **hard filters only for true dealbreakers**; express preferences as scores. This preserves recall (metric M1, [Success Criteria](../01_Project_Vision/Success_Criteria.md)).

---

## Interaction with deduplication

Filtering runs **before** dedup so the deduplicator only reasons over in-scope listings, reducing candidate volume. However, a duplicate that is out of scope on one portal but in scope on another is handled by merging at the canonical level. See [Deduplication Strategy](Deduplication_Strategy.md).

---

## Observability

- Log **drop reasons** with counts per run → detects over-filtering.
- Alert if a filter suddenly drops an abnormal share of listings (possible upstream parsing bug). See [Monitoring](../07_Data_Engineering/Monitoring.md).

---

## Related documents

- [Scoring Model](Scoring_Model.md)
- [Deduplication Strategy](Deduplication_Strategy.md)
- [Listing Model](Listing_Model.md)

> **TODO:** Add a "why dropped" trace persisted per listing for debugging false negatives.
