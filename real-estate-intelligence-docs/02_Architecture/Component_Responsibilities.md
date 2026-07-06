# Component Responsibilities

Defines the single responsibility, inputs, outputs, and contracts of each component. This is the authoritative boundary definition; keep code aligned to it.

---

## Responsibility matrix

| Component | Owns | Does NOT own |
|-----------|------|--------------|
| Scheduler | When runs happen | How pages are fetched |
| Scraper | Fetching raw content politely | Understanding page structure |
| Parser | Extracting fields from one source | Cross-source semantics |
| Normalizer | Canonical mapping & units | Filtering / scoring logic |
| Filter | Scope decisions (hard constraints) | Ranking / preferences |
| Deduplicator | Identity resolution across sources | Scoring |
| Scorer | Ranking by preference fit | Persistence |
| Storage | Durable state & history | Business logic |
| Notifier | Delivering alerts | Deciding score thresholds (reads config) |
| Observability | Metrics, logs, health | Business decisions |

---

## Scheduler
- **Responsibility:** trigger pipeline runs per source on a cadence; enforce concurrency limits.
- **Input:** schedule/config.
- **Output:** run events with `(source, search_params, run_id)`.
- **Contract:** never runs two overlapping jobs for the same source unless explicitly allowed.
- **Current:** cron/manual. **Target:** Airflow DAGs. See [Airflow Orchestration](../10_Future_Features/Airflow_Orchestration.md).

## Scraper
- **Responsibility:** fetch list and detail pages within rate/ethics limits; handle retries, backoff, and anti-bot measures.
- **Input:** URLs / search params.
- **Output:** raw pages (HTML/JSON) + fetch metadata (status, timing).
- **Contract:** respects [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md); a fetch failure raises a typed error, never returns partial garbage silently.
- See [Scraping Principles](../05_Scraping_Strategy/Scraping_Principles.md), [Playwright Strategy](../05_Scraping_Strategy/Playwright_Strategy.md).

## Parser
- **Responsibility:** convert one source's raw page into a `RawListing` with source-native fields.
- **Input:** raw page.
- **Output:** `RawListing` (may include missing/None fields).
- **Contract:** pure and deterministic given input; no network calls; one parser per source module. See per-source notes in [04_Sources](../04_Sources/Otodom.md).

## Normalizer
- **Responsibility:** map `RawListing` → canonical `Listing`; convert units, standardize enums, parse prices/areas, geocode where needed.
- **Input:** `RawListing`.
- **Output:** validated `Listing`.
- **Contract:** produces schema-valid records or raises a validation error routed to [Data Quality](../07_Data_Engineering/Data_Quality.md). See [Listing Model](../03_Data_Model/Listing_Model.md).

## Filter
- **Responsibility:** apply hard constraints (city, price ceiling, min area, exclude agencies, etc.) to remove out-of-scope listings early.
- **Input:** `Listing`.
- **Output:** in-scope `Listing` or discard.
- **Contract:** filtering is binary and config-driven; it never ranks. See [Filtering Model](../03_Data_Model/Filtering_Model.md).

## Deduplicator
- **Responsibility:** decide whether a listing is a new apartment or a duplicate of a known one; assign `canonical_id`.
- **Input:** `Listing`.
- **Output:** `Listing` with resolved identity (new or merged).
- **Contract:** optimize precision first, then recall; merges are explainable. See [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md).

## Scorer
- **Responsibility:** compute an explainable score from weighted features (price, location, size, condition, etc.).
- **Input:** canonical `Listing`.
- **Output:** `ScoredListing` with a score and a breakdown.
- **Contract:** every score is reproducible and explainable. See [Scoring](../06_Scoring/Current_Scoring.md), [Explainability](../06_Scoring/Explainability.md).

## Storage
- **Responsibility:** persist canonical listings, price history, run metadata; support upserts and queries.
- **Input:** `ScoredListing`.
- **Output:** durable rows.
- **Contract:** idempotent upserts keyed by `canonical_id`/`source_id`. See [Database Schema](../03_Data_Model/Database_Schema.md).

## Notifier
- **Responsibility:** render and deliver alerts to configured channels, deduplicating alerts per canonical listing.
- **Input:** `ScoredListing` above threshold.
- **Output:** delivered message.
- **Contract:** at-least-once delivery with alert-dedup; never spams the same listing twice.

## Observability
- **Responsibility:** collect metrics, structured logs, and health signals across all stages.
- See [Observability](../07_Data_Engineering/Observability.md), [Logging](../07_Data_Engineering/Logging.md), [Monitoring](../07_Data_Engineering/Monitoring.md).

---

## Interaction rules

1. Components communicate only via defined data contracts, never by reaching into each other's internals.
2. A component may fail loudly (typed exception) but must not corrupt shared state.
3. All configuration is injected, not read globally, to keep components testable.

---

## Related documents

- [System Overview](System_Overview.md)
- [Data Flow](Data_Flow.md)
- [Design Decisions](Design_Decisions.md)

> **TODO:** Add explicit type signatures for each contract once the code interfaces are frozen.
