# Source: OLX

> Status: ✅ Implemented · Fetch path: httpx/HTML + selective Playwright · Priority: **High (private sellers)**

OLX is a general classifieds platform with a large real-estate section. Its value is **private-seller listings** often not present on dedicated portals — but data quality is noisier.

---

## Overview

| Attribute | Value |
|-----------|-------|
| Domain | `olx.pl` |
| Content type | General classifieds (heavy private) |
| Rendering | Mostly server-rendered; some JS |
| Coverage | Nationwide; strong private-seller share |
| Data richness | Medium (free-text heavy) |
| Anti-bot | Moderate |

---

## Access strategy

```mermaid
flowchart LR
    S[Search / category URL] --> H[httpx fetch list page]
    H --> LP[Parse listing cards]
    LP --> D[Fetch detail pages]
    D --> P[Parse detail]
    P --> RAW[RawListing]
```

- List pages are largely static → use lightweight `httpx` + HTML parsing.
- Some detail attributes require the detail page; a subset may need Playwright.
- Category + city + filter params in the URL narrow results early.

---

## Field mapping to canonical model

| Canonical field | OLX source | Notes |
|-----------------|-----------|-------|
| `source_id` | listing id in URL/data | Stable |
| `title` | card/detail title | |
| `price` | price block | Parse "do negocjacji" |
| `area_m2` | params table | Often free-text → parse |
| `rooms` | params table | Sometimes missing |
| `district` | location label | Coarse (city/district) |
| `seller_type` | `private`/`business` | Business ≈ agency |
| `images` | gallery | |
| `latitude`/`longitude` | rarely provided | Geocode from location → `geo_confidence` lower |

See [Listing Model](../03_Data_Model/Listing_Model.md).

---

## Quirks & gotchas

- **Free-text fields:** area/rooms often live in unstructured parameter tables → robust parsing needed.
- **Coarse location:** frequently only city/district → geocoding confidence is `district` or `city`; downweight geo in [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md).
- **Cross-posting:** many OLX listings are duplicated on Otodom/Morizon (same agency) → prime dedup targets.
- **Spam/noise:** more fake or mis-categorized listings → rely on quality filters ([Filtering Model](../03_Data_Model/Filtering_Model.md)).
- **Missing fields:** tolerate `None`; do not fabricate.

---

## Reliability notes

- Polite rate limiting; static path keeps load light. See [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md).
- Watch parse-null rates on area/rooms (highest-risk fields).

---

## Ethics & compliance

Private-seller data warrants extra care: collect only listing attributes needed for matching, avoid storing personal contact details beyond necessity. See [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md).

---

## Related documents

- [Scraping Principles](../05_Scraping_Strategy/Scraping_Principles.md)
- [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)
- [Data Quality](../07_Data_Engineering/Data_Quality.md)

> **TODO:** Build a resilient parameter-table parser and add fixtures covering missing-field cases.
