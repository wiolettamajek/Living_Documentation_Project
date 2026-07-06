# Logging

Structured, consistent logging is the backbone of debuggability. This doc defines **how** REIP logs. It complements [Observability](Observability.md) and [Monitoring](Monitoring.md).

---

## Principles

1. **Structured, not prose.** Log key-value/JSON events, not free-text sentences, so logs are queryable.
2. **Context-rich.** Every log carries `run_id`, `source`, and (where relevant) `listing_id`.
3. **Level-appropriate.** Use levels consistently (below).
4. **No secrets.** Never log tokens, credentials, or unnecessary personal data. See [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md).
5. **Actionable.** A log at WARN/ERROR should tell you what happened and what to check.

---

## Log levels

| Level | Use for | Example |
|-------|---------|---------|
| DEBUG | Detailed diagnostics | selector matched, payload size |
| INFO | Normal milestones | run started, source finished, N new listings |
| WARNING | Recoverable/isolated issues | source skipped, elevated null rate, retry |
| ERROR | Failures needing attention | parse failure batch, storage write error |
| CRITICAL | Systemic outages | all sources failed, DB unreachable |

---

## Standard fields

Every structured log includes:

```json
{
  "ts": "2026-07-05T08:12:00Z",
  "level": "INFO",
  "run_id": "abc123",
  "source": "otodom",
  "stage": "scraper",
  "event": "source_completed",
  "listings_seen": 240,
  "listings_new": 31,
  "duration_ms": 18450
}
```

Contextual fields (`listing_id`, `url`, `error_type`) are added where relevant.

---

## Event taxonomy

```mermaid
flowchart TD
    R[run_started] --> S[source_started]
    S --> F[fetch_completed / fetch_failed]
    F --> P[parse_completed / parse_failed]
    P --> V[validation_passed / quarantined]
    V --> D[dedup_merged / dedup_new]
    D --> SC[scored]
    SC --> ST[stored]
    ST --> N[notified / notify_suppressed]
    S --> SE[source_completed / source_skipped]
    SE --> RE[run_completed]
```

Consistent `event` names make logs aggregatable into metrics (feeds [Monitoring](Monitoring.md)).

---

## Correlation

- **`run_id`** ties every event in a run together (see [Observability](Observability.md)).
- **`listing_id`/`source_id`** traces a single listing across stages.
- Use these to reconstruct exactly what happened to any listing in any run.

---

## What to log at each stage

| Stage | INFO | WARNING | ERROR |
|-------|------|---------|-------|
| Scraper | source_completed, counts | retry, skip | fetch_failed (permanent) |
| Parser | parse_completed | field missing (unexpected) | parse_failed batch |
| Normalizer | validated counts | quarantined record | validation crash |
| Filter | drop summary | over-filtering suspected | — |
| Dedup | merge/new counts | borderline merge | dedup crash |
| Scorer | score summary | baseline missing | scoring crash |
| Storage | upsert counts | — | write failure |
| Notifier | sent counts | suppressed | send failure |

---

## What NOT to log

- ❌ Secrets/tokens/passwords.
- ❌ Full raw HTML at INFO (too noisy; DEBUG only, or store raw separately).
- ❌ Unnecessary personal data from listings.
- ❌ High-cardinality noise that drowns signal.

---

## Retention & storage

- Console + rotating file logs currently; centralized log store as target ([Observability](Observability.md)).
- Retain long enough to investigate incidents; apply retention limits ([Backup Strategy](../11_Operations/Backup_Strategy.md)).

---

## Implementation guidance

- Use Python's `logging` with a JSON formatter (e.g., `structlog` or a custom formatter).
- Inject `run_id`/`source` via context (log adapter or contextvars) so every call site includes them automatically.
- One logger per module named by stage.

---

## Related documents

- [Observability](Observability.md)
- [Monitoring](Monitoring.md)
- [Coding Standards](../12_Developer_Guide/Coding_Standards.md)

> **TODO:** Commit the JSON log formatter config and a logging setup module reference once the code repo exists.
