# Source: Otodom

> Status: ✅ Implemented · Fetch path: Playwright (JS-rendered) · Priority: **Primary source**

Otodom is Poland's largest dedicated real-estate portal and REIP's most important source: broad coverage, structured data, and both primary and secondary markets.

---

## Overview

| Attribute | Value |
|-----------|-------|
| Domain | `otodom.pl` |
| Content type | Portal (agency + private) |
| Rendering | Heavily JS-rendered; Next.js data payloads |
| Coverage | Nationwide, sale + rent |
| Data richness | High (structured fields, geo, media) |
| Anti-bot | Moderate–high |

---

## Access strategy

Otodom embeds structured listing data in a Next.js `__NEXT_DATA__` / JSON payload within the page. Prefer extracting that JSON over scraping rendered DOM — it is more stable and complete.

```mermaid
flowchart LR
    U[Search URL] --> PW[Playwright fetch]
    PW --> J[Extract __NEXT_DATA__ JSON]
    J --> P[Parse listing objects]
    P --> RAW[RawListing]
```

- Use **Playwright** to obtain the fully-formed HTML including the JSON payload. See [Playwright Strategy](../05_Scraping_Strategy/Playwright_Strategy.md).
- Fall back to DOM selectors only if the JSON schema shifts.
- Paginate via the search URL's `page` param; stop when a page yields no new listings.

---

## Field mapping to canonical model

| Canonical field | Otodom source | Notes |
|-----------------|---------------|-------|
| `source_id` | listing `id` from JSON | Stable |
| `title` | `title` | |
| `price` | `price.value` | Integer PLN |
| `area_m2` | `areaInSquareMeters` | Float |
| `rooms` | `roomsNumber` | Enum→int mapping |
| `floor` | `floorNumber` | `ground_floor`→0 |
| `market` | `market` | `PRIMARY`/`SECONDARY` |
| `district` | `location.address.district` | |
| `latitude`/`longitude` | `location.coordinates` | Often exact |
| `seller_type` | `advertiserType` | `PRIVATE`/`AGENCY`/`DEVELOPER` |
| `images` | `images[].large` | |
| `condition` | from `features`/description | Heuristic mapping |

Full canonical schema: [Listing Model](../03_Data_Model/Listing_Model.md).

---

## Quirks & gotchas

- **Rooms as enums:** values like `ONE`/`TWO` must map to integers.
- **Coordinates precision:** sometimes offset for privacy → set `geo_confidence` accordingly.
- **Duplicate agency listings:** the same flat may appear under multiple agencies here alone → handled by [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md).
- **Promoted/featured listings** repeat across pages → dedup by `source_id`.
- Markup/JSON keys change occasionally → guard with parser contract tests (TD-03, [Technical Debt](../02_Architecture/Technical_Debt.md)).

---

## Reliability notes

- Respect rate limits; randomize delays. See [Anti-Bot Strategies](../05_Scraping_Strategy/Anti_Bot_Strategies.md).
- Monitor field-null rates; a spike signals a schema change. See [Data Quality](../07_Data_Engineering/Data_Quality.md).

---

## Ethics & compliance

Follow the platform-wide policy in [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md): honor rate limits, identify politely, cache to avoid re-fetching, and avoid personal data beyond what is needed.

---

## Related documents

- [Scraping Principles](../05_Scraping_Strategy/Scraping_Principles.md)
- [Playwright Strategy](../05_Scraping_Strategy/Playwright_Strategy.md)
- [Listing Model](../03_Data_Model/Listing_Model.md)

> **TODO:** Pin the exact JSON path for each field and add a fixture-based parser test.
