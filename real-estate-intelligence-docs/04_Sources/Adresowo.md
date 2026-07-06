# Source: Adresowo

> Status: ✅ Implemented · Fetch path: httpx/HTML · Priority: **Niche (no-agency / curated)**

Adresowo positions itself as a **no-agency, buyer-friendly** portal that aggregates offers and emphasizes direct/curated listings. High signal-to-noise for buyers who want to **avoid agencies**, but narrower coverage.

---

## Overview

| Attribute | Value |
|-----------|-------|
| Domain | `adresowo.pl` |
| Content type | Curated aggregator (no-agency focus) |
| Rendering | Server-rendered |
| Coverage | Major cities; curated subset |
| Data richness | Medium–high (clean) |
| Anti-bot | Low |

---

## Access strategy

```mermaid
flowchart LR
    S[City search URL] --> H[httpx fetch]
    H --> C[Parse listing cards]
    C --> D[Detail fetch]
    D --> P[Parse clean attributes]
    P --> RAW[RawListing]
```

- Clean server-rendered pages → `httpx` + selectors.
- Well-structured attributes reduce parsing effort.
- Search is typically city-scoped.

---

## Field mapping to canonical model

| Canonical field | Adresowo source | Notes |
|-----------------|-----------------|-------|
| `source_id` | listing id | Stable |
| `title` | title | |
| `price` | price element | |
| `area_m2` | attributes | |
| `rooms` | attributes | |
| `floor` | attributes | |
| `district` | location | Often precise district |
| `seller_type` | usually `private`/curated | Aligns with "no-agency" |
| `images` | gallery | |

See [Listing Model](../03_Data_Model/Listing_Model.md).

---

## Quirks & gotchas

- **Narrower coverage:** fewer listings, but higher relevance for agency-averse users.
- **Curation overlap:** some listings mirror originals elsewhere → still run through [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md).
- **Seller type alignment:** strong fit with `exclude_seller_types: [agency]` filters ([Filtering Model](../03_Data_Model/Filtering_Model.md)).
- City-scoped search means you must enumerate target cities explicitly.

---

## Reliability notes

- Cleanest source → lowest parse-failure risk. Good candidate for early automated tests. See [Testing Standards](../12_Developer_Guide/Testing_Standards.md).

---

## Ethics & compliance

Standard platform policy; respect the curated nature and rate limits. See [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md).

---

## Related documents

- [Filtering Model](../03_Data_Model/Filtering_Model.md)
- [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)
- [Scraping Principles](../05_Scraping_Strategy/Scraping_Principles.md)

> **TODO:** Confirm the full list of supported cities and wire them into source configuration.
