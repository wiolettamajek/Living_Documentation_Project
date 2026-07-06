# Source: Morizon

> Status: ✅ Implemented · Fetch path: httpx/HTML · Priority: **Medium (agency aggregation)**

Morizon aggregates listings largely from agencies and developers. Good structured data; heavy overlap with Otodom/Gratka, making it a **strong deduplication input** rather than a unique-coverage source.

---

## Overview

| Attribute | Value |
|-----------|-------|
| Domain | `morizon.pl` |
| Content type | Portal (agency-heavy) |
| Rendering | Mostly server-rendered HTML |
| Coverage | Nationwide; agency/developer skew |
| Data richness | Medium–high |
| Anti-bot | Low–moderate |

---

## Access strategy

```mermaid
flowchart LR
    S[Search URL] --> H[httpx fetch]
    H --> C[Parse result cards]
    C --> D[Detail page fetch]
    D --> P[Parse structured params]
    P --> RAW[RawListing]
```

- Server-rendered → `httpx` + HTML selectors are sufficient in most cases.
- Structured parameter tables provide area, rooms, floor, year.
- Paginate via URL page parameter.

---

## Field mapping to canonical model

| Canonical field | Morizon source | Notes |
|-----------------|----------------|-------|
| `source_id` | offer id | Stable |
| `title` | offer title | |
| `price` | price element | Integer PLN |
| `price_per_m2` | provided or derived | Prefer source value, verify |
| `area_m2` | params | |
| `rooms` | params | |
| `floor` / `floors_total` | params | |
| `year_built` | params | Often present |
| `district` | location breadcrumb | |
| `seller_type` | usually `agency` | |
| `images` | gallery | |

See [Listing Model](../03_Data_Model/Listing_Model.md).

---

## Quirks & gotchas

- **High duplication with other portals:** same agency feeds Morizon + Gratka + Otodom → central to [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md).
- **Agency skew:** if the user excludes agencies, Morizon's contribution shrinks (see filter `exclude_seller_types` in [Filtering Model](../03_Data_Model/Filtering_Model.md)).
- **`price_per_m2` mismatch:** occasionally inconsistent with `price/area` → recompute and prefer derived when they disagree.
- Location granularity varies; geocode to fill lat/lon.

---

## Reliability notes

- Lightweight fetch path → low failure rate expected. See [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md).
- Monitor for markup changes in the parameter table.

---

## Ethics & compliance

Standard policy applies. Agency-sourced data is commercial listing data; still respect rate limits and caching. See [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md).

---

## Related documents

- [Gratka](Gratka.md) (overlapping agency feeds)
- [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)
- [Scraping Principles](../05_Scraping_Strategy/Scraping_Principles.md)

> **TODO:** Quantify Morizon's unique-listing contribution vs. pure overlap to decide its long-term priority.
