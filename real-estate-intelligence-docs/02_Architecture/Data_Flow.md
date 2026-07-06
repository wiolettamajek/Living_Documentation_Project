# Data Flow

Traces a single listing from source to notification. See [Architecture Diagram](Architecture_Diagram.md) for the static structure and [ETL Pipeline](../07_Data_Engineering/ETL_Pipeline.md) for orchestration detail.

---

## End-to-end sequence

```mermaid
sequenceDiagram
    participant SCH as Scheduler
    participant SCR as Scraper
    participant PAR as Parser
    participant NRM as Normalizer
    participant FLT as Filter
    participant DED as Deduplicator
    participant SCO as Scorer
    participant DB as Storage
    participant NOT as Notifier
    participant U as User

    SCH->>SCR: trigger run (source, search params)
    SCR->>SCR: fetch list pages (rate-limited)
    SCR->>PAR: raw HTML/JSON
    PAR->>NRM: raw record {source fields}
    NRM->>FLT: canonical listing
    alt in scope
        FLT->>DED: candidate listing
        DED->>DB: query seen-set / candidates
        alt duplicate
            DED->>DB: merge into existing canonical
        else new
            DED->>SCO: new canonical listing
            SCO->>DB: upsert scored listing
        end
        opt score >= threshold and new/changed
            DB->>NOT: notify payload
            NOT->>U: alert (Telegram/email)
        end
    else out of scope
        FLT-->>SCH: discard (logged)
    end
```

---

## Stage-by-stage data transformation

| Stage | Data shape in | Data shape out | Key operations |
|-------|---------------|----------------|----------------|
| Scraper | search URL | raw page bytes | pagination, rate limit, retry |
| Parser | raw page | `RawListing` (source-specific) | CSS/XPath/JSON extraction |
| Normalizer | `RawListing` | `Listing` (canonical) | unit conversion, enum mapping, geocoding |
| Filter | `Listing` | `Listing` or ∅ | hard-constraint checks |
| Deduplicator | `Listing` | `Listing` (with `canonical_id`) | blocking + similarity |
| Scorer | `Listing` | `ScoredListing` | weighted feature scoring |
| Storage | `ScoredListing` | DB row(s) | upsert, history append |
| Notifier | `ScoredListing` | message | template render, channel send |

Data contracts for each shape live in [Listing Model](../03_Data_Model/Listing_Model.md).

---

## Freshness and change detection

REIP is incremental. On each run:

1. Newly seen `source_id`s are **inserted**.
2. Previously seen listings are checked for **material changes** (price, status).
3. **Price drops** append to price history (see [Price Tracking](../10_Future_Features/Price_Tracking.md)).
4. Listings absent for N cycles are marked **inactive/archived**.

```mermaid
flowchart LR
    L[Listing seen] --> Q{Seen before?}
    Q -->|No| INS[Insert + maybe notify]
    Q -->|Yes| CH{Changed?}
    CH -->|Price drop| PH[Append price history + maybe notify]
    CH -->|Status change| UPD[Update status]
    CH -->|No| TOUCH[Update last_seen]
```

---

## Notification triggers

A notification fires when **all** hold:

- Listing score ≥ configured threshold.
- Listing is **new** to the user, or has a **material positive change** (e.g., price drop past a delta).
- The listing passes filters and is the **canonical** (post-dedup) representative.
- Notification for this canonical hasn't already been sent (dedup of alerts).

---

## Backpressure and failure paths

- A source failure logs an error and **skips** that source for the cycle. See [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md).
- A parser failure on one listing skips that listing, not the batch.
- Storage failures halt the write stage and alert; upstream raw data is retained for reprocessing.

---

## Related documents

- [System Overview](System_Overview.md)
- [Component Responsibilities](Component_Responsibilities.md)
- [ETL Pipeline](../07_Data_Engineering/ETL_Pipeline.md)

> **TODO:** Add measured per-stage latency once telemetry is available; feeds metric M4 in [Success Criteria](../01_Project_Vision/Success_Criteria.md).
