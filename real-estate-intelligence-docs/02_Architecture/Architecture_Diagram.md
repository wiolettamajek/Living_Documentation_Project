# Architecture Diagram

Visual reference for REIP. Complements the narrative in [System Overview](System_Overview.md).

---

## C4 — Level 1: System Context

```mermaid
flowchart TB
    U([User / Buyer])
    subgraph REIP[Real Estate Intelligence Platform]
        core[Ingestion & Intelligence Pipeline]
    end
    O[Otodom]
    OL[OLX]
    M[Morizon]
    G[Gratka]
    A[Adresowo]
    NCh[Notification channels\nTelegram / Email]

    O --> core
    OL --> core
    M --> core
    G --> core
    A --> core
    core --> NCh
    NCh --> U
    U -. preferences .-> core
```

---

## C4 — Level 2: Container view

```mermaid
flowchart TB
    subgraph Ingestion
        SCH[Scheduler / Orchestrator]
        SCR[Scraper workers]
    end
    subgraph Processing
        PAR[Parsers]
        NRM[Normalizer]
        FLT[Filter]
        DED[Deduplicator]
        SCO[Scorer]
    end
    subgraph Persistence
        DB[(Database)]
        CACHE[(Cache / seen-set)]
    end
    subgraph Delivery
        NOT[Notifier]
        DASH[Dashboard - planned]
    end
    OBS[Observability]

    SCH --> SCR --> PAR --> NRM --> FLT --> DED --> SCO --> DB
    DED <--> CACHE
    DB --> NOT
    DB --> DASH
    SCR -.metrics.-> OBS
    PAR -.metrics.-> OBS
    SCO -.metrics.-> OBS
    DB -.metrics.-> OBS
```

---

## C4 — Level 3: Scraper component detail

```mermaid
flowchart LR
    subgraph Scraper
        URLB[URL builder]
        FET[Fetch layer\nhttpx / Playwright]
        RET[Retry + backoff]
        RATE[Rate limiter]
        RAW[Raw page store]
    end
    URLB --> RATE --> FET --> RET --> RAW
    FET -->|blocked| ANTI[Anti-bot handler]
    ANTI --> FET
```

See [Anti-Bot Strategies](../05_Scraping_Strategy/Anti_Bot_Strategies.md) and [Playwright Strategy](../05_Scraping_Strategy/Playwright_Strategy.md).

---

## Deduplication component detail

```mermaid
flowchart TD
    IN[Incoming listing] --> BK[Blocking key\ncity + rooms + area bucket]
    BK --> CAND[Candidate set]
    CAND --> SIM[Similarity scoring\nprice, area, geo, text, images]
    SIM -->|above threshold| MERGE[Merge into canonical]
    SIM -->|below threshold| NEW[New canonical listing]
```

See [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md).

---

## Data lifecycle (state machine)

```mermaid
stateDiagram-v2
    [*] --> Scraped
    Scraped --> Parsed
    Parsed --> Normalized
    Normalized --> Filtered: in scope
    Normalized --> Discarded: out of scope
    Filtered --> Unique: no duplicate
    Filtered --> Merged: duplicate found
    Unique --> Scored
    Merged --> Scored
    Scored --> Stored
    Stored --> Notified: score >= threshold
    Stored --> Archived
    Notified --> [*]
    Discarded --> [*]
    Archived --> [*]
```

---

## Related documents

- [System Overview](System_Overview.md)
- [Data Flow](Data_Flow.md)
- [Component Responsibilities](Component_Responsibilities.md)

> **TODO:** Export these diagrams to SVG for inclusion in external presentations once the layout stabilizes.
