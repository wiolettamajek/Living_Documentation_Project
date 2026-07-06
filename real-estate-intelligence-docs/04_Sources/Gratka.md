# Source: Gratka

> Status: ✅ Implemented · Fetch path: httpx/HTML · Priority: **Medium (mixed private + agency)**

Gratka is a general classifieds/real-estate portal with a **mix of private and agency** listings. Moderate coverage; overlaps with Morizon and Otodom but contributes some unique private listings.

---

## Overview

| Attribute | Value |
|-----------|-------|
| Domain | `gratka.pl` |
| Content type | Portal (mixed) |
| Rendering | Mostly server-rendered |
| Coverage | Nationwide; mixed sellers |
| Data richness | Medium |
| Anti-bot | Low–moderate |

---

## Access strategy

```mermaid
flowchart LR
    S[Search URL] --> H[httpx fetch list]
    H --> C[Parse cards]
    C --> D[Detail fetch]
    D --> P[Parse attributes]
    P --> RAW[RawListing]
```

- Server-rendered HTML → `httpx` + selectors.
- Attributes in a labeled specification list on detail pages.
- Paginate by URL.

---

## Field mapping to canonical model

| Canonical field | Gratka source | Notes |
|-----------------|---------------|-------|
| `source_id` | listing id | Stable |
| `title` | title | |
| `price` | price element | Parse formats/negotiable |
| `area_m2` | attribute list | |
| `rooms` | attribute list | Sometimes missing |
| `floor` | attribute list | |
| `district` | location | Coarse–medium |
| `seller_type` | private/agency | |
| `images` | gallery | |

See [Listing Model](../03_Data_Model/Listing_Model.md).

---

## Quirks & gotchas

- **Inconsistent attribute labels:** the spec list keys vary → map defensively.
- **Mixed data quality:** private listings can be sparse → tolerate missing fields.
- **Overlap:** agency listings duplicate Morizon/Otodom → feeds [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md).
- Location often needs geocoding for lat/lon.

---

## Reliability notes

- Light fetch path; monitor attribute-parse coverage. See [Data Quality](../07_Data_Engineering/Data_Quality.md).
- Add fixtures for both private and agency detail layouts.

---

## Ethics & compliance

Standard platform policy. See [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md).

---

## Related documents

- [Morizon](Morizon.md)
- [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)
- [Scraping Principles](../05_Scraping_Strategy/Scraping_Principles.md)

> **TODO:** Normalize Gratka's variable attribute labels into a stable mapping table.
