# Database Schema

Persistence layer for the canonical [Listing Model](Listing_Model.md). Current implementation uses **SQLite**; the target is **PostgreSQL** (ADR-003 in [Design Decisions](../02_Architecture/Design_Decisions.md)). The schema is designed to be portable between them.

---

## Entity-relationship diagram

```mermaid
erDiagram
    LISTINGS ||--o{ PRICE_HISTORY : has
    LISTINGS ||--o{ LISTING_IMAGES : has
    LISTINGS ||--o{ LISTING_FEATURES : has
    CANONICAL ||--o{ LISTINGS : groups
    RUNS ||--o{ LISTINGS : produced_in
    LISTINGS ||--o{ NOTIFICATIONS : triggers

    CANONICAL {
        uuid canonical_id PK
        float best_score
        datetime first_seen_at
        datetime last_seen_at
        string status
    }
    LISTINGS {
        uuid id PK
        uuid canonical_id FK
        string source
        string source_id
        string url
        string title
        int price
        string offer_type
        float area_m2
        float price_per_m2
        int rooms
        int floor
        string city
        string district
        float latitude
        float longitude
        string seller_type
        string condition
        string market
        float score
        json score_breakdown
        string status
        datetime first_seen_at
        datetime last_seen_at
    }
    PRICE_HISTORY {
        uuid id PK
        uuid listing_id FK
        int price
        datetime observed_at
    }
    LISTING_IMAGES {
        uuid id PK
        uuid listing_id FK
        string url
        string phash
    }
    LISTING_FEATURES {
        uuid id PK
        uuid listing_id FK
        string feature
    }
    RUNS {
        uuid run_id PK
        string source
        datetime started_at
        datetime finished_at
        int listings_seen
        int listings_new
        string status
    }
    NOTIFICATIONS {
        uuid id PK
        uuid canonical_id FK
        string channel
        datetime sent_at
        float score_at_send
    }
```

---

## Tables

### `listings`
Primary table; one row per source listing. Upserted by `(source, source_id)` or by URL when `source_id` is unstable.

Indexes:
- `idx_listings_canonical` on `canonical_id`
- `idx_listings_source` on `(source, source_id)` — unique
- `idx_listings_city_price` on `(city, offer_type, price)`
- `idx_listings_geo` on `(latitude, longitude)` (PostgreSQL: GiST/`earthdistance` or PostGIS)

### `canonical`
One row per real apartment (post-dedup). Aggregates the best representative and score across grouped listings. See [Deduplication Strategy](Deduplication_Strategy.md).

### `price_history`
Append-only. A new row is added whenever a listing's price changes. Powers [Price Tracking](../10_Future_Features/Price_Tracking.md).

### `listing_images`
Image URLs plus optional perceptual hash (`phash`) used by dedup.

### `listing_features`
Normalized amenity tags (one row per feature) for flexible querying.

### `runs`
Operational metadata per scrape run — feeds [Monitoring](../07_Data_Engineering/Monitoring.md) and metrics M6/M8 in [Success Criteria](../01_Project_Vision/Success_Criteria.md).

### `notifications`
Ledger of sent alerts; enables alert-deduplication (TD-07 in [Technical Debt](../02_Architecture/Technical_Debt.md)).

---

## Upsert strategy

```mermaid
flowchart TD
    IN[Scored listing] --> K{source_id known?}
    K -->|Yes| U[Upsert on source,source_id]
    K -->|No| URLK[Upsert on url]
    U --> C{Price changed?}
    URLK --> C
    C -->|Yes| PH[Insert price_history + update]
    C -->|No| T[Update last_seen_at, score]
```

- Upserts are **idempotent** (ADR-009).
- `first_seen_at` is set once; `last_seen_at` updates every sighting.

---

## SQLite → PostgreSQL migration notes

| Concern | SQLite | PostgreSQL target |
|---------|--------|-------------------|
| Types | dynamic typing | strict types, `NUMERIC`, `TIMESTAMPTZ` |
| JSON | `TEXT` | `JSONB` |
| Geo | manual haversine | `earthdistance`/PostGIS |
| Concurrency | single writer | MVCC, pooled writers |
| Migrations | ad hoc | Alembic |

Keep all access behind a storage abstraction so the swap touches one layer. See TD-01 in [Technical Debt](../02_Architecture/Technical_Debt.md).

---

## Retention & archival

- `listings` marked `inactive` after N missed cycles; `archived` after M.
- `price_history` retained indefinitely (small, valuable).
- Raw scraped pages (if stored) retained short-term for reprocessing. See [Backup Strategy](../11_Operations/Backup_Strategy.md).

---

## Related documents

- [Listing Model](Listing_Model.md)
- [Deduplication Strategy](Deduplication_Strategy.md)
- [ETL Pipeline](../07_Data_Engineering/ETL_Pipeline.md)

> **TODO:** Author the initial Alembic migration and commit the DDL alongside the code repo.
