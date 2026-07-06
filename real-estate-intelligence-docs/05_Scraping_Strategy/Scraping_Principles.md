# Scraping Principles

The foundational rules for how REIP fetches data. These principles apply to **every** source and take precedence over convenience.

---

## The seven principles

1. **Be a good citizen.** Respect rate limits, terms, and server load. Ethics is non-negotiable. See [Robots and Ethics](Robots_and_Ethics.md).
2. **Least force necessary.** Use the lightest fetch method that works (`httpx`/HTML before Playwright). See [Playwright Strategy](Playwright_Strategy.md).
3. **Fail soft, alert loud.** One source failing must never crash the pipeline. See [Reliability Patterns](Reliability_Patterns.md), ADR-008.
4. **Isolate sources.** Each source is an independent, replaceable module with its own scraper/parser.
5. **Prefer structured data.** Extract embedded JSON (e.g., Otodom `__NEXT_DATA__`) over fragile DOM scraping.
6. **Cache aggressively.** Never re-fetch what you already have within a cycle; store raw for reprocessing.
7. **Make breakage visible.** Detect selector/schema drift via data-quality signals. See [Data Quality](../07_Data_Engineering/Data_Quality.md).

---

## Fetch decision tree

```mermaid
flowchart TD
    A[Need page] --> B{Structured JSON embedded?}
    B -->|Yes| C[Fetch and extract JSON]
    B -->|No| D{Content in static HTML?}
    D -->|Yes| E[httpx + HTML parse]
    D -->|No, JS-rendered| F[Playwright render]
    C --> G[Parse to RawListing]
    E --> G
    F --> G
```

Per-source choice is recorded in [04_Sources](../04_Sources/Otodom.md).

---

## Politeness controls

| Control | Purpose | Default |
|---------|---------|---------|
| Rate limit | Cap requests/sec per source | conservative, per-source |
| Jitter | Randomize delays to avoid lockstep | ± randomized |
| Concurrency cap | Limit parallel requests per host | low |
| Backoff | Exponential retry on transient errors | capped |
| Caching | Avoid duplicate fetches | per cycle |

These are config-driven (ADR-007) so they can be tuned without code changes.

---

## Separation of fetch, parse, normalize

```mermaid
flowchart LR
    F[Fetch: raw bytes] --> P[Parse: source fields]
    P --> N[Normalize: canonical model]
```

- **Fetch** knows nothing about listing structure.
- **Parse** is pure/deterministic — testable with saved fixtures.
- **Normalize** maps to the canonical [Listing Model](../03_Data_Model/Listing_Model.md).

This separation keeps each part independently testable and lets us re-parse stored raw pages without re-fetching.

---

## Incremental & idempotent

- Scrape incrementally; identify already-seen listings by stable `source_id`.
- Re-running a scrape must not create duplicates in storage (idempotent upserts, ADR-009). See [Database Schema](../03_Data_Model/Database_Schema.md).

---

## What we do NOT do

- ❌ Aggressive parallel hammering of a host.
- ❌ Ignoring robots/terms for convenience.
- ❌ Solving CAPTCHAs or circumventing hard access controls. See [Anti-Bot Strategies](Anti_Bot_Strategies.md).
- ❌ Storing personal data beyond what matching requires.

---

## Related documents

- [Robots and Ethics](Robots_and_Ethics.md)
- [Anti-Bot Strategies](Anti_Bot_Strategies.md)
- [Playwright Strategy](Playwright_Strategy.md)
- [Reliability Patterns](Reliability_Patterns.md)

> **TODO:** Publish the default per-source rate-limit table once measured against real portal behavior.
