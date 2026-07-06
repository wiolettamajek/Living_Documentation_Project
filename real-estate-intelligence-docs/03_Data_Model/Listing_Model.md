# Listing Model

The **canonical `Listing`** is the integration contract of the whole platform (ADR-002 in [Design Decisions](../02_Architecture/Design_Decisions.md)). Every source normalizes into this schema before any shared logic runs.

---

## Design goals

- **Source-agnostic:** downstream stages never see source-specific fields.
- **Lossless where it matters:** preserve raw values needed for scoring/dedup.
- **Validated:** every field has a type and constraints.
- **Versioned:** schema changes are explicit (see TD-06 in [Technical Debt](../02_Architecture/Technical_Debt.md)).

---

## Field reference

### Identity
| Field | Type | Description |
|-------|------|-------------|
| `id` | UUID | Internal unique row id |
| `canonical_id` | UUID | Shared across duplicates of the same apartment ([Deduplication](Deduplication_Strategy.md)) |
| `source` | enum | `otodom` \| `olx` \| `morizon` \| `gratka` \| `adresowo` |
| `source_id` | string | Stable id within the source (if available) |
| `url` | string | Canonical listing URL |

### Core attributes
| Field | Type | Unit / Format | Notes |
|-------|------|---------------|-------|
| `title` | string | — | Original listing title |
| `description` | text | — | Full description (used for dedup text similarity) |
| `price` | integer | PLN | Total asking price (sale) or monthly rent |
| `price_currency` | enum | `PLN` | Reserved for future multi-currency |
| `offer_type` | enum | `sale` \| `rent` | |
| `rent_extra` | integer? | PLN | Additional monthly fees (rent only) |
| `area_m2` | float | m² | Usable area |
| `price_per_m2` | float | PLN/m² | Derived: `price / area_m2` (sale) |
| `rooms` | integer? | count | Number of rooms |
| `floor` | integer? | — | Floor number (0 = ground) |
| `floors_total` | integer? | — | Building floors |
| `year_built` | integer? | year | Construction year |
| `condition` | enum? | `new` \| `good` \| `to_renovate` \| `developer_state` | Normalized |
| `market` | enum? | `primary` \| `secondary` | |

### Location
| Field | Type | Notes |
|-------|------|-------|
| `city` | string | Normalized city name |
| `district` | string? | Normalized district/neighborhood |
| `street` | string? | If disclosed |
| `latitude` | float? | Geocoded |
| `longitude` | float? | Geocoded |
| `geo_confidence` | enum? | `exact` \| `street` \| `district` \| `city` |

### Seller
| Field | Type | Notes |
|-------|------|-------|
| `seller_type` | enum? | `private` \| `agency` \| `developer` |
| `seller_name` | string? | If disclosed |

### Media & extras
| Field | Type | Notes |
|-------|------|-------|
| `images` | string[] | Image URLs (used for perceptual-hash dedup) |
| `features` | string[] | Amenities (balcony, parking, elevator, …) normalized |

### Lifecycle & scoring
| Field | Type | Notes |
|-------|------|-------|
| `status` | enum | `active` \| `inactive` \| `archived` |
| `first_seen_at` | datetime | First ingestion time |
| `last_seen_at` | datetime | Most recent sighting |
| `score` | float? | Latest score ([Scoring](../06_Scoring/Current_Scoring.md)) |
| `score_breakdown` | json? | Per-feature contributions ([Explainability](../06_Scoring/Explainability.md)) |

---

## Example canonical record

```json
{
  "id": "6f2c...",
  "canonical_id": "9a11...",
  "source": "otodom",
  "source_id": "ID4gT7x",
  "url": "https://www.otodom.pl/pl/oferta/...",
  "title": "Jasne 2 pokoje, balkon, metro",
  "price": 749000,
  "price_currency": "PLN",
  "offer_type": "sale",
  "area_m2": 44.5,
  "price_per_m2": 16831.46,
  "rooms": 2,
  "floor": 3,
  "floors_total": 7,
  "year_built": 2015,
  "condition": "good",
  "market": "secondary",
  "city": "Warszawa",
  "district": "Mokotów",
  "latitude": 52.19,
  "longitude": 21.02,
  "geo_confidence": "street",
  "seller_type": "private",
  "images": ["https://.../1.jpg", "https://.../2.jpg"],
  "features": ["balcony", "elevator", "metro_nearby"],
  "status": "active",
  "first_seen_at": "2026-07-05T08:12:00Z",
  "last_seen_at": "2026-07-05T08:12:00Z",
  "score": 0.82,
  "score_breakdown": { "price": 0.9, "location": 0.85, "size": 0.7 }
}
```

---

## Normalization rules (highlights)

- **Price:** strip currency/spaces, parse to integer PLN; "do negocjacji" → keep price, flag negotiable.
- **Area:** parse decimal comma/point; store as float m².
- **Enums:** map each source's raw strings to canonical enums via lookup tables.
- **Features:** map free-text amenities to a controlled vocabulary.
- **City/District:** normalize spelling/diacritics; map to a canonical gazetteer.

Full per-source mapping lives in [04_Sources](../04_Sources/Otodom.md).

---

## Validation

Records are validated (e.g., Pydantic) at the normalizer boundary. Invalid records are quarantined and reported to [Data Quality](../07_Data_Engineering/Data_Quality.md), not silently dropped.

```mermaid
flowchart LR
    R[RawListing] --> N[Normalizer]
    N --> V{Schema valid?}
    V -->|Yes| L[Listing]
    V -->|No| Q[Quarantine + DQ alert]
```

---

## Related documents

- [Database Schema](Database_Schema.md)
- [Deduplication Strategy](Deduplication_Strategy.md)
- [Filtering Model](Filtering_Model.md)
- [Scoring Model](Scoring_Model.md)

> **TODO:** Freeze the enum vocabularies for `condition`, `features`, and `seller_type`; publish the lookup tables.
