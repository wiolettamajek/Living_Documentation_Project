# Monitoring

Monitoring turns metrics and logs into **alerts and dashboards** so problems surface fast. It operationalizes the SLOs from [Success Criteria](../01_Project_Vision/Success_Criteria.md) and builds on [Observability](Observability.md) and [Logging](Logging.md).

---

## What we monitor

```mermaid
flowchart TD
    subgraph Pipeline health
        H1[Scrape success rate]
        H2[Run duration]
        H3[Listings new/updated]
    end
    subgraph Data health
        D1[Validity rate]
        D2[Field-null rates]
        D3[Volume per source]
    end
    subgraph Delivery health
        N1[Discovery latency]
        N2[Notifications sent]
        N3[Notify precision - feedback]
    end
    H1 & H2 & H3 & D1 & D2 & D3 & N1 & N2 & N3 --> DASH[Dashboards]
    DASH --> AL[Alerts]
```

---

## Key metrics & targets

| Metric | Target | Alert when | Ref |
|--------|--------|-----------|-----|
| Scrape success rate | ≥ 98% (M6) | < 90% | [Success Criteria](../01_Project_Vision/Success_Criteria.md) |
| Data validity | ≥ 99% (M7) | < 95% | [Data Quality](Data_Quality.md) |
| Discovery latency | ≤ 15 min p90 (M4) | > 30 min | [Data Flow](../02_Architecture/Data_Flow.md) |
| Uptime | ≥ 99% (M8) | any missed run | — |
| Per-source volume | stable | abnormal drop | [Anti-Bot Strategies](../05_Scraping_Strategy/Anti_Bot_Strategies.md) |
| Field-null rate | stable | spike | [Data Quality](Data_Quality.md) |
| Notifications/run | reasonable | sudden spike/zero | — |

---

## Alert severity & routing

| Severity | Meaning | Examples | Action |
|----------|---------|----------|--------|
| **Critical** | System broken / data at risk | all sources failed, DB down, config invalid | page immediately |
| **Warning** | Degraded / early signal | one source skipped, null spike, elevated retries | review same day |
| **Info** | Notable, non-urgent | new source deployed, threshold change | log/digest |

Routing and escalation details live in [Incident Handling](../11_Operations/Incident_Handling.md).

---

## Dashboards (target)

1. **Pipeline overview** — last run status, per-source success, run duration trend.
2. **Data quality** — validity rate, quarantine rate, field-coverage heatmap.
3. **Delivery** — notifications over time, latency distribution, feedback-based precision.
4. **Sources** — per-source volume, error rate, block signals.

Planned as part of the [Streamlit Dashboard](../10_Future_Features/Streamlit_Dashboard.md) and/or a metrics UI.

---

## Detecting silent failures

The highest-value alerts catch scrapers that "succeed" but return nothing useful:

```mermaid
flowchart LR
    V[Per-source volume] --> C1{Drop > threshold?}
    C1 -->|Yes| A1[WARN: possible block/markup change]
    NR[Field-null rate] --> C2{Spike?}
    C2 -->|Yes| A2[WARN: possible parser break]
```

These pair with the drift checks in [Data Quality](Data_Quality.md) and reliability defenses in [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md).

---

## Synthetic checks

- **Heartbeat:** each scheduled run should report completion; a missing heartbeat = uptime alert.
- **Smoke scrape:** occasional tiny, polite scrape validates each source end-to-end.

---

## From metrics to action

| Alert | Likely cause | First step |
|-------|--------------|------------|
| Volume drop (one source) | block or markup change | inspect logs by run_id/source |
| Null-rate spike | parser break (TD-03) | check selectors, reprocess raw |
| Validity drop | upstream data change | see [Data Quality](Data_Quality.md) |
| Missed run | scheduler/infra | [Incident Handling](../11_Operations/Incident_Handling.md) |
| Storage errors | DB/infra | escalate |

---

## Current state

Monitoring is minimal today (TD-10, [Technical Debt](../02_Architecture/Technical_Debt.md)); metrics are largely log-derived. Building this out is a priority for the "operable" phase in [Success Criteria](../01_Project_Vision/Success_Criteria.md).

---

## Related documents

- [Observability](Observability.md)
- [Logging](Logging.md)
- [Data Quality](Data_Quality.md)
- [Incident Handling](../11_Operations/Incident_Handling.md)

> **TODO:** Choose the metrics backend and codify alert thresholds/routes as versioned config.
