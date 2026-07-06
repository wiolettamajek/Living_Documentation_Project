# 00 — Master Context

> **The single source of truth for the Real Estate Intelligence Platform (REIP).**
> Read this one document and you can understand the project and continue development without reading the entire repository.

**Audience:** new developers, and AI coding assistants (GitHub Copilot, ChatGPT, Claude, Cursor, and any future agent).
**Status:** Living document — evolves with the project. Last updated: 2026-07-05.
**How to use:** Skim top-to-bottom once. Then jump to the linked deep-dive docs only when you need detail. When code and this document disagree, this document describes the *intended* design — reconcile code to it or update this document with a rationale.

---

## Table of contents

1. [Executive Summary](#executive-summary)
2. [Project Vision](#project-vision)
3. [Current State](#current-state)
4. [User Persona](#user-persona)
5. [Business Requirements](#business-requirements)
6. [Architecture Overview](#architecture-overview)
7. [Data Model](#data-model)
8. [Data Pipeline](#data-pipeline)
9. [Scoring System](#scoring-system)
10. [Data Quality Rules](#data-quality-rules)
11. [Reliability Strategy](#reliability-strategy)
12. [Future Roadmap](#future-roadmap)
13. [Planned Features](#planned-features)
14. [Architecture Principles](#architecture-principles)
15. [Known Limitations](#known-limitations)
16. [Technical Debt](#technical-debt)
17. [AI Development Instructions](#ai-development-instructions)
18. [Definition of Success](#definition-of-success)

> **Deep-dive index:** [README](README.md) · [Vision](01_Project_Vision/Vision.md) · [Architecture](02_Architecture/System_Overview.md) · [Data Model](03_Data_Model/Listing_Model.md) · [Sources](04_Sources/Otodom.md) · [Scraping](05_Scraping_Strategy/Scraping_Principles.md) · [Scoring](06_Scoring/Current_Scoring.md) · [Data Engineering](07_Data_Engineering/ETL_Pipeline.md) · [AI Prompts](08_AI_Prompts/Copilot_Prompts.md) · [Backlog](09_Product_Backlog/MVP.md) · [Future Features](10_Future_Features/Streamlit_Dashboard.md) · [Operations](11_Operations/Deployment.md) · [Developer Guide](12_Developer_Guide/Local_Setup.md)

---

## Executive Summary

REIP is a **production-grade data engineering platform** that continuously scans the Polish apartment market — with an initial focus on **Warsaw** — and turns a noisy, fragmented set of listing portals into a single, ranked, explainable stream of **attractive purchase opportunities**.

**The business problem:** Finding a good apartment in Warsaw requires monitoring several competing portals at once (Otodom, OLX, Morizon, Gratka, Adresowo). Each has its own search UI, inconsistent filters, and its own copy of what is frequently the *same* physical apartment. Strong listings vanish within hours; agencies re-list to appear "fresh"; prices are hard to normalize; and no portal ranks listings by *fit to one specific buyer*. The result is hours of daily manual effort and missed opportunities. See [Problem Statement](01_Project_Vision/Problem_Statement.md).

**What REIP does:** It scrapes all target sources, normalizes every listing into one canonical schema, **deduplicates** the same apartment across portals, **scores** each listing against the buyer's preferences with a fully explainable breakdown, stores it with price history, and **notifies** the buyer within minutes of a strong match appearing.

**Why it matters:** The hard, valuable work is not scraping one site — it is reliably **merging duplicates across sites** and producing a **trustworthy, explainable ranking**. That is where REIP concentrates its value. See [Business Goals](01_Project_Vision/Business_Goals.md).

Pipeline in one line: **Source → Scraping → Parsing → Normalization → Filtering → Deduplication → Scoring → Storage → Notifications.**

---

## Project Vision

> **This is not a simple scraper.** It is a **Real Estate Intelligence Platform** whose goal is to identify *attractive apartment purchase opportunities in Warsaw* and, over time, across Poland.

A scraper fetches pages. REIP builds **intelligence**: it understands that different listings are often the same flat, it knows what "good value" means relative to the local market, it explains its reasoning, and it learns. The long-term vision is a system that:

- Ingests **all major Polish real-estate sources** with resilient, ethical scrapers.
- Produces a **single canonical listing record** regardless of source.
- **Deduplicates** cross-portal duplicates with high precision (the platform's moat).
- **Scores** every listing transparently against configurable preferences.
- **Notifies** within minutes of a listing appearing.
- Is **observable, extensible, and operable** — a serious data product, not a script.
- Eventually offers **market analytics**, **price-drop tracking**, **ML valuation**, and an **AI property assistant** for natural-language market queries.

The guiding beliefs (see [Vision](01_Project_Vision/Vision.md)):

1. **The data model is the product** — a clean canonical schema outlives any feature.
2. **Deduplication is the moat** — anyone can scrape one site; merging the same flat across five is the valuable part.
3. **Explainable beats clever** — a slightly worse score the user trusts beats a perfect score they don't.
4. **Scrape like a good citizen** — respect rate limits and terms; degrade gracefully.
5. **Automate the boring, surface the important** — the system watches; the human decides.

**Warsaw first.** The initial market is Warsaw, where velocity and duplication are highest and the value of automation is greatest. The architecture is city-agnostic, so expansion to other Polish cities is configuration, not redesign.

```mermaid
timeline
    title REIP Evolution
    Phase 1 : Reliable multi-source scraping : Canonical schema : Basic scoring : Notifications
    Phase 2 : PostgreSQL : Deduplication at scale : Streamlit dashboard : Observability
    Phase 3 : Airflow orchestration : Azure deployment : Price tracking
    Phase 4 : Market analytics : Recommendation engine : ML valuation : AI property assistant
```

---

## Current State

What is **already implemented** (✅) forms a working end-to-end intelligence pipeline. Statuses use the legend: ✅ implemented · 🚧 in progress · 📋 planned.

| Capability | Status | Notes | Deep dive |
|-----------|--------|-------|-----------|
| **Multi-source data collection** | ✅ | Five Polish portals ingested | [04_Sources](04_Sources/Otodom.md) |
| — Otodom | ✅ | Primary source; JS-rendered, JSON extraction (Playwright) | [Otodom](04_Sources/Otodom.md) |
| — OLX | ✅ | Strong private-seller coverage; httpx + selective Playwright | [OLX](04_Sources/OLX.md) |
| — Morizon | ✅ | Agency-heavy; server-rendered; httpx | [Morizon](04_Sources/Morizon.md) |
| — Gratka | ✅ | Mixed private + agency; httpx | [Gratka](04_Sources/Gratka.md) |
| — Adresowo | ✅ | Curated, no-agency focus; cleanest data | [Adresowo](04_Sources/Adresowo.md) |
| **Parsing** | ✅ | Pure, per-source parsers → `RawListing` | [Component Responsibilities](02_Architecture/Component_Responsibilities.md) |
| **Normalization** | ✅ | Map to canonical `Listing`; units, enums, geocoding | [Listing Model](03_Data_Model/Listing_Model.md) |
| **Filtering** | ✅ | Hard-constraint, config-driven scope filtering | [Filtering Model](03_Data_Model/Filtering_Model.md) |
| **Deduplication** | ✅ | Blocking + multi-signal similarity, precision-first | [Deduplication Strategy](03_Data_Model/Deduplication_Strategy.md) |
| **Scoring** | ✅ | Rule-based, weighted, explainable | [Current Scoring](06_Scoring/Current_Scoring.md) |
| **SQLite storage** | ✅ | Listings, price history, run metadata; behind an abstraction | [Database Schema](03_Data_Model/Database_Schema.md) |
| **Notifications** | ✅ | Alerts on high-scoring listings with a "why" | [Data Flow](02_Architecture/Data_Flow.md) |
| **Scheduling** | ✅ (cron/manual) | Time-based triggering; Airflow planned | [ETL Pipeline](07_Data_Engineering/ETL_Pipeline.md) |
| **Tests** | ✅ (partial) | Parser fixtures + unit tests; coverage expanding | [Testing Standards](12_Developer_Guide/Testing_Standards.md) |

**In short:** the vertical slice works — data flows from five sources through parsing, normalization, filtering, deduplication, and scoring into SQLite, with notifications and scheduled runs, backed by a growing test suite. The next phase hardens reliability, adds observability, and migrates toward PostgreSQL + orchestration + cloud.

---

## User Persona

REIP is built for one primary persona wearing three overlapping hats. The current build targets a **serious buyer operating in Warsaw**.

### Primary persona — the data-driven apartment buyer

| Hat | Description | What they need from REIP |
|-----|-------------|--------------------------|
| **Apartment buyer** | Actively looking to purchase a flat to live in. Time-poor, decision-serious. | One ranked, deduplicated list; fast alerts on strong matches; clear reasons. |
| **Private investor** | Buys flats as investments; hunts for underpriced opportunities. | Value detection (price vs. market), price-drop signals, market context. |
| **Data-driven decision maker** | Trusts evidence over gut feel; wants transparency. | Explainable scores, historical data, no black boxes. |

**Behavioral traits:**
- Checks multiple portals daily today; wants that replaced by a single high-signal stream.
- Distrusts unexplained rankings — demands to know *why* a listing scored highly.
- Values **speed** (good listings vanish fast) and **precision** (no duplicate noise, no false merges).
- Comfortable configuring preferences (budget, districts, must-haves) but not writing code.

**Jobs to be done:**
1. "Tell me the moment a great-value flat matching my criteria appears."
2. "Don't show me the same apartment five times."
3. "Explain why you think this is a good buy."
4. "Warn me when a price drops."

See [Problem Statement](01_Project_Vision/Problem_Statement.md) and [Business Goals](01_Project_Vision/Business_Goals.md).

---

## Business Requirements

Concrete requirements that drive filtering ([Filtering Model](03_Data_Model/Filtering_Model.md)) and scoring ([Current Scoring](06_Scoring/Current_Scoring.md)). All values are **configuration**, not hardcoded (see [Architecture Principles](#architecture-principles)); the numbers below are representative defaults for the Warsaw buyer persona.

### Hard constraints (filters — a listing must satisfy these)

| Requirement | Representative default | Type |
|-------------|------------------------|------|
| **Maximum budget** | ≤ 800,000 PLN (total purchase price) | hard filter |
| Minimum budget | ≥ 300,000 PLN (excludes implausible/scam) | hard filter |
| City | Warszawa | hard filter |
| Offer type | Sale | hard filter |
| Minimum area | ≥ 38 m² | hard filter |
| Minimum rooms | ≥ 2 | hard filter |
| Exclude ground floor | floor ≥ 1 | hard filter (or soft penalty) |

### Preferred characteristics (soft preferences — improve the score)

| Preference | Why it matters | Scoring input |
|-----------|----------------|---------------|
| **Transport accessibility** | Proximity to metro/tram/bus is commute-critical for Warsaw | [Location Scoring](06_Scoring/Location_Scoring.md) — transit POIs weighted high |
| **Balcony** | Strongly desired amenity | `features[]` contains `balcony` |
| **Basement / storage (komórka lokatorska)** | Valued storage space | `features[]` contains `basement` |
| **Parking place** | Scarce and valuable in Warsaw | `features[]` contains `parking` |
| Good value (price vs. market) | Core to "attractive opportunity" | [Price Scoring](06_Scoring/Price_Scoring.md) |
| Preferred districts | Quality-of-life and commute fit | district preference in [Location Scoring](06_Scoring/Location_Scoring.md) |
| Middle floor (not ground/top) | Comfort/preference | floor sub-score |
| Private seller over agency | Cleaner, often cheaper | seller sub-score |

**Guidance:** use **hard filters only for true dealbreakers** (e.g., budget ceiling, city). Express everything else — transport, balcony, basement, parking — as **soft score contributions** so near-misses aren't discarded. This preserves recall (metric M1, [Success Criteria](01_Project_Vision/Success_Criteria.md)).

Example configuration shape:

```yaml
filters:
  city: Warszawa
  offer_type: sale
  price_min: 300000
  price_max: 800000
  area_min: 38
  rooms_min: 2
  floor_min: 1
preferences:
  desired_features: [balcony, basement, parking]
  transport_weight: high
  preferred_districts: [Mokotów, Wola, Żoliborz]
  weights: { price: 0.30, location: 0.30, size: 0.15, condition: 0.10, floor: 0.05, seller: 0.05, features: 0.05 }
```

---

## Architecture Overview

REIP is a **modular, pipeline-oriented data engineering system** (ETL/ELT shape). Each stage has a single responsibility and communicates through the **canonical `Listing` model**, never source-specific structures. See [System Overview](02_Architecture/System_Overview.md) and [Component Responsibilities](02_Architecture/Component_Responsibilities.md).

```mermaid
flowchart TD
    S[Scheduler] --> SC[Scrapers]
    SC --> P[Parsers]
    P --> N[Normalizer]
    N --> F[Filter]
    F --> D[Deduplicator]
    D --> SCORE[Scorer]
    SCORE --> ST[(Storage)]
    ST --> NO[Notifier]
    ST --> OB[Observability]
    NO --> U[User]
```

### Component responsibilities

| Component | Owns | Does NOT own |
|-----------|------|--------------|
| **Scheduler** | When runs happen (cron now, Airflow later) | How pages are fetched |
| **Scrapers** | Polite fetching (httpx / Playwright), retries, anti-bot resilience | Understanding page structure |
| **Parsers** | Extracting fields from one source → `RawListing` (pure, no I/O) | Cross-source semantics |
| **Normalizer** | Mapping to canonical `Listing`; units, enums, geocoding, validation | Filtering / scoring |
| **Filter** | Hard-constraint scope decisions (keep/drop) | Ranking |
| **Deduplicator** | Identity resolution across sources; assign `canonical_id` | Scoring |
| **Scorer** | Explainable ranking by preference fit | Persistence |
| **Storage** | Durable listings, price history, run metadata (idempotent upserts) | Business logic |
| **Notifier** | Delivering alerts with a "why"; alert-dedup | Choosing thresholds (reads config) |
| **Observability** | Metrics, structured logs, health | Business decisions |

### Intended package layout (code repo)

```
reip/
  sources/     scrapers/    parsers/     normalize/
  filter/      dedup/       scoring/     storage/
  notify/      observability/            config/
tests/fixtures/
```

### Deployment topology

- **Current:** single Python process, cron/manual trigger, SQLite.
- **Target:** containerized workers orchestrated by Airflow, PostgreSQL, Streamlit dashboard, Azure. See [Azure Deployment](10_Future_Features/Azure_Deployment.md), [Airflow Orchestration](10_Future_Features/Airflow_Orchestration.md).

Cross-cutting concerns: config-driven behavior, per-source error isolation, structured logging, secrets via environment/secret manager. See [Design Decisions](02_Architecture/Design_Decisions.md) (10 ADRs).

---

## Data Model

The canonical **`Listing`** is the integration contract of the entire platform (ADR-002). Every source normalizes into it before any shared logic runs. Full reference: [Listing Model](03_Data_Model/Listing_Model.md).

### Key fields

| Group | Field | Type | Notes |
|-------|-------|------|-------|
| **Identity** | `id` | UUID | internal row id |
| | `canonical_id` | UUID | shared across duplicates of the same apartment |
| | `source` | enum | `otodom`/`olx`/`morizon`/`gratka`/`adresowo` |
| | `source_id` | string | stable id within the source |
| | `url` | string | canonical listing URL |
| **Core** | `title`, `description` | string/text | description used for dedup text similarity |
| | `price` | int (PLN) | total asking price |
| | `offer_type` | enum | `sale`/`rent` |
| | `area_m2` | float | usable area |
| | `price_per_m2` | float | derived `price / area_m2` |
| | `rooms` | int? | |
| | `floor` / `floors_total` | int? | 0 = ground floor |
| | `year_built` | int? | |
| | `condition` | enum? | `new`/`good`/`to_renovate`/`developer_state` |
| | `market` | enum? | `primary`/`secondary` |
| **Location** | `city`, `district`, `street` | string(?) | normalized |
| | `latitude`, `longitude` | float? | geocoded |
| | `geo_confidence` | enum? | `exact`/`street`/`district`/`city` |
| **Seller** | `seller_type` | enum? | `private`/`agency`/`developer` |
| **Media/extras** | `images` | string[] | used for perceptual-hash dedup |
| | `features` | string[] | normalized amenities (balcony, basement, parking, elevator, metro_nearby…) |
| **Lifecycle/scoring** | `status` | enum | `active`/`inactive`/`archived` |
| | `first_seen_at` / `last_seen_at` | datetime | |
| | `score` | float? | latest score |
| | `score_breakdown` | json? | per-feature contributions + reasons (explainability) |

Supporting tables: `price_history` (append-only), `listing_images` (with `phash`), `listing_features`, `runs` (operational metadata), `notifications` (alert-dedup ledger). See [Database Schema](03_Data_Model/Database_Schema.md).

---

## Data Pipeline

The complete flow from source to notification. Structural detail: [System Overview](02_Architecture/System_Overview.md); runtime detail: [Data Flow](02_Architecture/Data_Flow.md); orchestration: [ETL Pipeline](07_Data_Engineering/ETL_Pipeline.md).

**Source → Scraping → Parsing → Normalization → Filtering → Deduplication → Scoring → Storage → Notifications**

```mermaid
flowchart LR
    subgraph Sources
        A1[Otodom]
        A2[OLX]
        A3[Morizon]
        A4[Gratka]
        A5[Adresowo]
    end
    A1 & A2 & A3 & A4 & A5 --> SCR[Scraping\nhttpx / Playwright]
    SCR --> PAR[Parsing\nsource-specific, pure]
    PAR --> NRM[Normalization\ncanonical Listing]
    NRM --> FLT[Filtering\nhard constraints]
    FLT --> DED[Deduplication\nblocking + similarity]
    DED --> SCO[Scoring\nweighted + explainable]
    SCO --> STO[(Storage\nSQLite + price history)]
    STO --> NOT[Notifications\nwith why]
    NOT --> U([Buyer])
    STO --> OBS[Observability]
```

### Stage transformations

| Stage | In | Out | Key operations |
|-------|----|----|----------------|
| Scraping | search URL | raw page | pagination, rate limit, retry, anti-bot |
| Parsing | raw page | `RawListing` | CSS/XPath/JSON extraction |
| Normalization | `RawListing` | `Listing` | unit conversion, enum mapping, geocoding, validation |
| Filtering | `Listing` | `Listing` or ∅ | hard-constraint checks |
| Deduplication | `Listing` | `Listing` + `canonical_id` | blocking key + multi-signal similarity |
| Scoring | `Listing` | `ScoredListing` | weighted feature scoring + breakdown |
| Storage | `ScoredListing` | DB rows | idempotent upsert, price-history append |
| Notifications | `ScoredListing` | alert | threshold check, template, alert-dedup, send |

### Incremental & change detection

Runs are incremental: known `source_id`s are recognized; only new/changed listings do downstream work. Price changes append to `price_history`; listings absent for N cycles are archived. See [Data Flow](02_Architecture/Data_Flow.md).

---

## Scoring System

Scoring ranks canonical listings by fit to the buyer's preferences. It is **rule-based, weighted, and fully explainable** (ADR-006). Deep dives: [Current Scoring](06_Scoring/Current_Scoring.md), [Scoring Model](03_Data_Model/Scoring_Model.md), [Explainability](06_Scoring/Explainability.md).

### Current scoring

$$
\text{score} = \frac{\sum_{f} w_f \cdot s_f}{\sum_{f} w_f}, \quad s_f \in [0,1],\ \text{score} \in [0,1]
$$

| Feature | Default weight | Basis | Detail |
|---------|----------------|-------|--------|
| Price | 0.30 | value vs. market baseline (€/m²) | [Price Scoring](06_Scoring/Price_Scoring.md) |
| Location | 0.30 | transport + POIs + district | [Location Scoring](06_Scoring/Location_Scoring.md) |
| Size | 0.15 | area/rooms vs. target | — |
| Condition | 0.10 | condition + year built | — |
| Floor | 0.05 | not ground/top preference | — |
| Seller | 0.05 | private > developer > agency | — |
| Features | 0.05 | balcony/basement/parking present | — |

Every score carries a `score_breakdown` (weights, sub-scores, contributions, human-readable reasons) so it is auditable and shown to the user. Notifications include a concise "why."

### Future improvements

- **Feedback loop:** capture opened/saved/dismissed to learn preferences ([Future Scoring Improvements](06_Scoring/Future_Scoring_Improvements.md)).
- **Adaptive weights** from feedback.
- **ML valuation** for fair-price prediction and deal detection ([Machine Learning](10_Future_Features/Machine_Learning.md)).
- **Learning-to-rank** with SHAP attributions — explainability preserved.
- **Commute-time (isochrone) location scoring** to key destinations.

**Guardrail:** explainability is mandatory at every stage — no black-box score reaches the user without a rationale.

---

## Data Quality Rules

Data quality (DQ) is what makes REIP trustworthy. Scraped data is messy; DQ catches problems before they corrupt scoring, dedup, or notifications. Deep dive: [Data Quality](07_Data_Engineering/Data_Quality.md).

### Validation
- Records validated at the **normalizer boundary** (Pydantic-style). Invalid records are **quarantined** with their raw payload and error — never silently dropped.
- Required fields: `source`, `url`, `price`, `area_m2`, `city`, `offer_type`.
- Type/enum conformance for controlled vocabularies.

### Normalization
- **Price:** strip currency/spaces → integer PLN; flag "do negocjacji" as negotiable.
- **Area:** parse comma/point decimals → float m².
- **Enums:** map each source's raw strings to canonical enums via lookup tables (condition, seller_type, rooms).
- **Features:** map free-text amenities to a controlled vocabulary (balcony, basement, parking…).
- **Location:** normalize city/district/diacritics; geocode to lat/lon with a `geo_confidence`.

### Duplicate handling
- **Precision-first** deduplication (ADR-005): a false merge hides a real option and is worse than a missed merge.
- Two-phase: **blocking** (`city + rooms + area_bucket`) then **multi-signal similarity** (area, price, geo, rooms, text, image pHash).
- The "same building, different flat" trap (developer units with identical photos) is mitigated by requiring agreement on distinguishing attributes. See [Deduplication Strategy](03_Data_Model/Deduplication_Strategy.md).

### Missing-data strategy
- Tolerate missing **optional** fields — store `None`, never fabricate.
- Missing **required** fields → quarantine.
- Missing geo → store address, mark `geo_confidence` low, downweight geo in scoring/dedup.

### Drift detection (critical)
- **Field-null-rate spikes** → likely parser break (markup drift). Alert.
- **Volume drops** per source → possible block or markup change. Alert.

### Plausibility ranges (examples)
`area_m2` 10–300 · `rooms` 1–10 · `floor` -1–60 · `year_built` 1850–now+2 · `price_per_m2` within segment distribution.

---

## Reliability Strategy

Core stance: **fail soft per source, fail loud per pipeline** (ADR-008). One flaky portal must never sink a run; silent data loss is unacceptable. Deep dive: [Reliability Patterns](05_Scraping_Strategy/Reliability_Patterns.md).

### Retry
- Transient errors (timeouts, 429, 5xx) get **bounded retries with exponential backoff + jitter**.
- Permanent errors (404, CAPTCHA gate) are not retried endlessly — skip + alert.
- **Circuit breaker** per source: after an error threshold, stop hitting it for a cool-down, then probe.

### Rate limiting
- Polite, **per-source rate limits** with jitter and low per-host concurrency.
- Prefer off-peak scheduling; cache aggressively to avoid re-fetching.
- Ethics is non-negotiable — no CAPTCHA-solving or auth bypass. See [Robots and Ethics](05_Scraping_Strategy/Robots_and_Ethics.md), [Anti-Bot Strategies](05_Scraping_Strategy/Anti_Bot_Strategies.md).

### Logging
- **Structured logs** (JSON) with `run_id`, `source`, `stage`, `event` on every entry — queryable, correlatable.
- Correct levels (DEBUG/INFO/WARNING/ERROR/CRITICAL); **no secrets or PII** in logs. See [Logging](07_Data_Engineering/Logging.md).

### Error handling
- Per-source **error boundaries**: log + skip on failure, run continues with partial data.
- Systemic failures (storage, config) escalate and stop the run.
- Invalid records **quarantined**, not dropped.
- **Idempotent upserts** + persisted raw pages enable safe re-runs and re-processing without re-fetching.

```mermaid
flowchart LR
    T[Try fetch] --> R{Success?}
    R -->|Yes| OK[Parse]
    R -->|Transient| BO[Backoff + retry]
    BO --> T
    R -->|Permanent/CAPTCHA| SK[Skip + alert]
    T -. error rate high .-> CB[Open circuit breaker]
```

Monitoring ties it together with heartbeats, volume/null-rate alerts, and severity-based routing. See [Monitoring](07_Data_Engineering/Monitoring.md), [Incident Handling](11_Operations/Incident_Handling.md).

---

## Future Roadmap

Full backlog: [MVP](09_Product_Backlog/MVP.md), [Sprints](09_Product_Backlog/Sprint_1.md), [Future Ideas](09_Product_Backlog/Future_Ideas.md), [Technical Backlog](09_Product_Backlog/Technical_Backlog.md).

### Short term — "trustworthy"
- Harden reliability (retries, backoff, circuit breakers) and alert-dedup.
- Add **observability** (metrics, dashboards) — currently sparse (TD-10).
- Expand **parser fixture tests** across all sources (guards against silent drift, TD-03).
- Standardize **geocoding** with caching (TD-05) — improves both scoring and dedup.
- Data-quality drift alerts (null-rate, volume).

### Medium term — "operable"
- Migrate **SQLite → PostgreSQL** (TD-01) behind the storage abstraction.
- Introduce **Airflow orchestration** (TD-02) — dependency-aware, retryable, backfillable.
- **Docker** packaging + **CI/CD** (lint, test, build, deploy).
- **Streamlit dashboard** to browse/rank listings and tune preferences.
- **Price-drop tracking** and alerts.

### Long term — "intelligent"
- **Azure deployment** (Container Apps Jobs, managed PostgreSQL, Key Vault).
- **Market analytics** (district price trends, over/under-priced detection).
- **Recommendation engine** learning from feedback.
- **ML valuation** and **learning-to-rank** with explainability.
- **AI property assistant** for natural-language market queries.
- Expand beyond Warsaw to other Polish cities (config-driven).

```mermaid
flowchart LR
    ST[Short term\ntrustworthy] --> MT[Medium term\noperable]
    MT --> LT[Long term\nintelligent]
```

---

## Planned Features

Detailed designs live in [10_Future_Features](10_Future_Features/Streamlit_Dashboard.md) and [11_Operations](11_Operations/Deployment.md).

| Feature | Status | Purpose | Doc |
|---------|--------|---------|-----|
| **Streamlit dashboard** | 📋 | Browse/filter/rank listings; visualize score breakdowns; tune preferences live | [Streamlit Dashboard](10_Future_Features/Streamlit_Dashboard.md) |
| **Price history tracking** | 📋 | Detect price drops (buy signal); power analytics/valuation | [Price Tracking](10_Future_Features/Price_Tracking.md) |
| **Market analytics** | 💡 | District price trends, days-on-market, over/under-pricing | [Market Analytics](10_Future_Features/Market_Analytics.md) |
| **Recommendation engine** | 💡 | Learn preferences implicitly from feedback | [Recommendation Engine](10_Future_Features/Recommendation_Engine.md) |
| **ML models** | 💡 | Fair-price valuation, deal detection, learning-to-rank, dedup classifier | [Machine Learning](10_Future_Features/Machine_Learning.md) |
| **Azure deployment** | 📋 | Always-on managed cloud, managed PostgreSQL, Key Vault | [Azure Deployment](10_Future_Features/Azure_Deployment.md) |
| **Airflow orchestration** | 📋 | DAG-based scheduling, retries, backfills, SLAs | [Airflow Orchestration](10_Future_Features/Airflow_Orchestration.md) |
| **CI/CD** | 📋 | Automated lint/test/build/deploy + docs checks | [CI/CD](11_Operations/CI_CD.md) |
| **Docker** | 🚧 | Reproducible containers (incl. Playwright), portable to cloud | [Docker Strategy](11_Operations/Docker_Strategy.md) |

Dependencies to note: recommendations/ML/profiles need the **feedback event schema** (T-15); analytics/valuation need **historical data** from price tracking; Airflow/PostgreSQL/cloud build on Docker + CI/CD.

---

## Architecture Principles

The engineering principles that govern all development. Full rationale in [Design Decisions](02_Architecture/Design_Decisions.md).

1. **Pipeline over monolith.** Staged, single-responsibility components (ADR-001).
2. **Canonical model as the contract.** All sources normalize into one `Listing` schema; downstream code is source-agnostic (ADR-002).
3. **Source isolation.** Each source is an independent, replaceable module; one broken source can't break the pipeline.
4. **Configuration over code.** Weights, thresholds, filters, rate limits, sources — all config, no magic constants (ADR-007).
5. **Precision-first deduplication.** Never merge two different apartments; accept some missed duplicates (ADR-005).
6. **Explainable before clever.** Rule-based, transparent scoring first; ML only as an explainable augmentation (ADR-006).
7. **Fail-soft per source, fail-loud per pipeline.** Isolate source failures; escalate systemic ones (ADR-008).
8. **Idempotency.** Re-running any stage is safe; upserts keyed by stable IDs (ADR-009).
9. **Incremental ingestion.** Freshness over reprocessing; detect and record material changes.
10. **Ethics by design.** Polite, compliant scraping; minimal data collection.
11. **Testability first.** Pure parsers, injected config, fixture-based tests.
12. **Documentation-first.** This repo is the source of truth; docs are part of "done" (ADR-010).

---

## Known Limitations

Honest current limitations (the system works, but with caveats):

- **SQLite** limits concurrency and lacks strong geo/JSON support (single-writer) — TD-01.
- **Scheduling is cron/manual** — no dependency management, retries, or backfills — TD-02.
- **Brittle selectors** can break silently when portals change markup — TD-03.
- **Test coverage is partial** — regressions can slip through — TD-04.
- **Geocoding is inconsistent** — weakens location scoring and dedup — TD-05.
- **Sparse observability** — hard to diagnose failures quickly — TD-10.
- **Deduplication is imperfect** — some duplicates slip through (by design, precision-first); the "same building" trap needs ongoing tuning.
- **Scoring weights are hand-tuned** — no learning from user feedback yet.
- **Warsaw-focused** — other cities need config + baseline data, not yet validated.
- **Single-user, personal use** — no multi-tenant auth/billing (an intentional non-goal for now).
- **No CI/CD, no cloud deployment** — runs on local/modest infrastructure.
- **PLN only** — no multi-currency.

See [Technical Debt](02_Architecture/Technical_Debt.md) for the full register with impact/effort/priority.

---

## Technical Debt

Prioritized areas to improve (IDs match [Technical Debt](02_Architecture/Technical_Debt.md) and [Technical Backlog](09_Product_Backlog/Technical_Backlog.md)).

| ID | Item | Priority | Remediation |
|----|------|----------|-------------|
| TD-01 | SQLite as primary store | High | Migrate to PostgreSQL behind storage abstraction |
| TD-02 | No orchestration (cron/manual) | High | Adopt Airflow |
| TD-03 | Brittle CSS/XPath selectors | High | Parser fixture tests + field-coverage DQ alerts |
| TD-04 | Limited automated tests | High | Expand unit + golden-file parser tests |
| TD-10 | Sparse observability | High | Structured metrics + dashboards |
| TD-05 | Geocoding inconsistency | Medium | Standardize provider + caching |
| TD-06 | No schema versioning | Medium | Version canonical model + migrations |
| TD-07 | Basic alert dedup | Medium | Per-canonical notification ledger |
| TD-08 | Ad-hoc secrets handling | Medium | Centralize on env/secret manager |
| TD-09 | No CI/CD | Medium | Add CI (lint/test) and CD |

**Policy:** each sprint burns down at least one High-priority item; no new debt without an entry and rationale.

---

## AI Development Instructions

**Read this before generating or changing code.** These are explicit, non-negotiable instructions for any AI assistant (Copilot, ChatGPT, Claude, Cursor, future agents) working on REIP. See also [08_AI_Prompts](08_AI_Prompts/Copilot_Prompts.md).

### Ground yourself first
- Always ground your work in this document and the relevant deep-dive docs **before** generating code.
- Use the canonical [Listing Model](03_Data_Model/Listing_Model.md) and the component contracts in [Component Responsibilities](02_Architecture/Component_Responsibilities.md) as the source of truth.
- Never invent schema fields, enums, or sources not defined here.

### Preserve the architecture and its qualities
1. **Preserve modular architecture.** Respect stage boundaries and single responsibility. Communicate between stages only via the canonical model. Do not create components that bypass it.
2. **Preserve testability.** Keep parsers **pure** (no network/DB I/O). Inject configuration and dependencies. Every non-trivial change ships with tests.
3. **Avoid hardcoded configuration.** No magic numbers, weights, thresholds, rate limits, URLs, or secrets in code. Everything tunable is config (ADR-007).
4. **Prefer configuration-driven development.** New behavior should be expressible via config where reasonable, not new branches in code.
5. **Maintain documentation.** Updating the relevant docs (contracts, ADRs, this master context, technical debt) is part of "done." Keep cross-links valid; don't duplicate — link.
6. **Keep parsers isolated.** One parser per source; a change to one source must not affect others. Add fixture tests so markup drift fails loudly (TD-03).
7. **Prioritize data quality and reliability.** Validate at boundaries, quarantine invalid records (never fabricate), tolerate missing optional fields, and honor fail-soft/fail-loud (ADR-008). Respect scraping ethics and rate limits ([Robots and Ethics](05_Scraping_Strategy/Robots_and_Ethics.md)).

### Additional rules
- **Deduplication is precision-first** — never write logic that risks merging distinct apartments for the sake of recall (ADR-005).
- **Scoring must stay explainable** — every score produces a breakdown/reasons; no black-box output reaches the user (ADR-006).
- **Security:** parameterized SQL only; validate untrusted scraped input; never log or commit secrets.
- **Small, reversible changes** with meaningful tests over large speculative refactors.
- When code and docs disagree, **stop and flag it** — decide whether the doc is the intended design (fix code) or stale (fix doc with rationale).

### Definition of done (for AI-generated changes)
- [ ] Matches the component contract and canonical model.
- [ ] Config-driven; no hardcoded constants or secrets.
- [ ] Parsers pure and isolated.
- [ ] Tests added/updated (incl. fixtures / dedup negative cases).
- [ ] Docs updated (this file / ADRs / technical debt as relevant).
- [ ] Data quality and reliability preserved.

---

## Definition of Success

A **fully mature** REIP looks like this:

### Product
- The Warsaw buyer receives a **single, ranked, deduplicated stream** of attractive purchase opportunities and can trust it.
- Strong matches trigger **notifications within minutes**, each with a clear, honest **explanation** of why it's a good buy.
- **Price drops** are detected and surfaced automatically.
- A **dashboard** lets the user explore the market, compare options, and tune preferences live.
- An **AI assistant** answers natural-language questions grounded in real data.
- The system generalizes beyond Warsaw to other Polish cities via configuration.

### Engineering
- **All five sources** (and new ones) scrape reliably and ethically.
- **Deduplication:** ≥ 95% precision, ≥ 90% recall (M2/M3).
- **Coverage:** ≥ 95% of relevant new listings captured (M1).
- **Discovery latency:** ≤ 15 min p90 (M4).
- **Scrape success:** ≥ 98% (M6); **data validity:** ≥ 99% (M7); **uptime:** ≥ 99% (M8).
- Runs are **orchestrated (Airflow)**, **containerized (Docker)**, **deployed (Azure)** on **PostgreSQL**, with **CI/CD** and full **observability**.
- **Explainable ML** augments scoring and valuation without sacrificing transparency.
- The platform is **self-healing** (fail-soft, retries, circuit breakers) and **observable** (metrics, alerts, dashboards).

### North star
> The buyer saves meaningful weekly effort and catches genuinely strong listings they would otherwise have missed — because a trustworthy, explainable, always-on intelligence platform is doing the watching. See [Success Criteria](01_Project_Vision/Success_Criteria.md).

---

## Living document

This is a **living document**. It evolves with the project. When architecture, scope, data model, or priorities change:

1. Update this file **and** the affected deep-dive docs.
2. Record significant decisions as ADRs in [Design Decisions](02_Architecture/Design_Decisions.md).
3. Keep the [Current State](#current-state), [Known Limitations](#known-limitations), and [Technical Debt](#technical-debt) sections honest and current.
4. Update the "Last updated" date at the top.

> **TODO:** Once the code repository is linked, reconcile the intended package layout and CLI commands here with reality, and add a link-checker to CI so cross-references never rot.
