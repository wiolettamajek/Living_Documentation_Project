# Reliability Patterns

Patterns that keep REIP running despite flaky networks, changing markup, and hostile portals. Core stance: **fail soft per source, fail loud per pipeline** (ADR-008 in [Design Decisions](../02_Architecture/Design_Decisions.md)).

---

## Failure isolation

Each source runs in its own error boundary. A failure in one source is logged, alerted, and skipped — it never aborts the run.

```mermaid
flowchart TD
    RUN[Pipeline run] --> S1[Otodom]
    RUN --> S2[OLX]
    RUN --> S3[Morizon]
    S1 -->|error| SK1[Log + skip Otodom]
    S2 -->|ok| OK2[Continue]
    S3 -->|ok| OK3[Continue]
    SK1 --> DONE[Run completes with partial data]
    OK2 --> DONE
    OK3 --> DONE
```

Contrast: **systemic** failures (storage down, invalid config) escalate and stop the run.

---

## Retry with exponential backoff

Transient errors (timeouts, 429/503) get bounded retries with increasing, jittered delays.

```mermaid
flowchart LR
    T[Try] --> R{Success?}
    R -->|Yes| D[Done]
    R -->|No, transient| W[Wait: base * 2^n + jitter]
    W --> T
    R -->|No, permanent| F[Fail: skip + alert]
    T -. max attempts .-> F
```

- **Transient:** network timeout, 429, 5xx → retry.
- **Permanent:** 404, parse impossibility, CAPTCHA gate → do not retry endlessly; skip + alert.

---

## Circuit breaker per source

If a source exceeds an error threshold, **open the breaker**: stop hitting it for a cool-down period, then probe.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: error rate too high
    Open --> HalfOpen: cooldown elapsed
    HalfOpen --> Closed: probe succeeds
    HalfOpen --> Open: probe fails
```

Protects both us (wasted work) and the portal (avoids hammering while it's unhappy). Aligns with [Anti-Bot Strategies](Anti_Bot_Strategies.md).

---

## Timeouts everywhere

- Navigation, selector waits, HTTP requests, and DB operations all have explicit, bounded timeouts.
- No unbounded waits — a hung request must fail and move on.

---

## Idempotency & safe re-runs

- Upserts keyed by stable IDs make re-runs safe (ADR-009). See [Database Schema](../03_Data_Model/Database_Schema.md).
- Persist **raw** fetched pages so parsing/normalization can be re-run without re-fetching.

---

## Graceful degradation

Partial data is better than none:

- Missing optional fields → store `None`, don't drop the listing.
- One source down → deliver results from the others.
- Geocoding unavailable → store address, mark `geo_confidence` low, continue.

---

## Detecting silent breakage

The most dangerous failure is a scraper that "succeeds" but returns empty/garbage due to markup drift (TD-03). Defenses:

- **Field-coverage checks:** alert if a normally-populated field's null rate spikes. See [Data Quality](../07_Data_Engineering/Data_Quality.md).
- **Volume checks:** alert if a source's listing count drops abnormally.
- **Schema/selector contract tests:** fixture-based parser tests catch drift in CI. See [Testing Standards](../12_Developer_Guide/Testing_Standards.md).

---

## Dead-letter / quarantine

Records that fail validation or parsing are **quarantined** (not dropped) with their raw payload and error, enabling later diagnosis and reprocessing. Feeds [Data Quality](../07_Data_Engineering/Data_Quality.md).

---

## Alerting

- **Warn:** a source skipped this cycle, elevated null rates.
- **Critical:** all sources failed, storage failure, config invalid.

Routing and thresholds: [Monitoring](../07_Data_Engineering/Monitoring.md).

---

## Reliability checklist (per source)

- [ ] Wrapped in an error boundary
- [ ] Retry + backoff on transient errors
- [ ] Circuit breaker configured
- [ ] Timeouts on all I/O
- [ ] Raw payload persisted
- [ ] Field-coverage + volume checks wired
- [ ] Parser fixture tests in CI

---

## Related documents

- [Scraping Principles](Scraping_Principles.md)
- [Anti-Bot Strategies](Anti_Bot_Strategies.md)
- [Data Quality](../07_Data_Engineering/Data_Quality.md)
- [Monitoring](../07_Data_Engineering/Monitoring.md)

> **TODO:** Set concrete retry counts, backoff bases, and circuit-breaker thresholds per source.
