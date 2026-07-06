# Success Criteria

Concrete, measurable criteria that tell us whether the [Business Goals](Business_Goals.md) are being met. Each metric has a definition, a target, and a data source.

---

## North-star metric

> **Time saved per week** = (manual monitoring hours eliminated) − (time spent triaging notifications).

If REIP saves the user meaningful weekly effort while surfacing listings they would otherwise have missed, it succeeds. Everything below is a proxy for this.

---

## Key metrics

| # | Metric | Definition | Target | Source |
|---|--------|------------|--------|--------|
| M1 | **Coverage rate** | New relevant listings captured ÷ new relevant listings that existed | ≥ 95% | Sampled manual audit + [Data Quality](../07_Data_Engineering/Data_Quality.md) |
| M2 | **Dedup precision** | Correct merges ÷ total merges | ≥ 95% | Labeled sample |
| M3 | **Dedup recall** | Correct merges ÷ true duplicate pairs | ≥ 90% | Labeled sample |
| M4 | **Discovery latency** | Time from listing publication to notification | ≤ 15 min (p90) | Pipeline timestamps |
| M5 | **Notification precision** | Notified listings the user finds relevant ÷ all notified | ≥ 70% | User feedback |
| M6 | **Scrape success rate** | Successful source runs ÷ attempted runs | ≥ 98% | [Monitoring](../07_Data_Engineering/Monitoring.md) |
| M7 | **Data validity** | Records passing schema/validation ÷ total | ≥ 99% | [Data Quality](../07_Data_Engineering/Data_Quality.md) |
| M8 | **Uptime** | Pipeline availability over a rolling week | ≥ 99% | [Monitoring](../07_Data_Engineering/Monitoring.md) |

---

## Acceptance thresholds by phase

### Phase 1 (MVP) — "It works end to end"
- ✅ At least 3 of 5 sources scraping reliably.
- ✅ Canonical schema populated and stored.
- ✅ Basic scoring produces a ranked list.
- ✅ Notifications delivered for top listings.
- 🎯 M6 ≥ 90%, M7 ≥ 95%.

### Phase 2 — "It's trustworthy"
- All 5 sources live.
- Deduplication active (M2 ≥ 95%, M3 ≥ 90%).
- Observability dashboards in place.
- 🎯 M1 ≥ 95%, M4 ≤ 15 min.

### Phase 3 — "It's operable"
- Orchestrated (Airflow), deployed (Azure), self-healing.
- 🎯 M6 ≥ 98%, M8 ≥ 99%.

### Phase 4 — "It's intelligent"
- Price tracking + market analytics live.
- Recommendation/ML features improving M5.
- 🎯 M5 ≥ 80%.

---

## Leading vs. lagging indicators

```mermaid
flowchart LR
    subgraph Leading
        L1[Scrape success rate]
        L2[Data validity]
        L3[Discovery latency]
    end
    subgraph Lagging
        G1[Coverage]
        G2[Notification precision]
        G3[Time saved]
    end
    L1 --> G1
    L2 --> G1
    L3 --> G2
    G1 --> G3
    G2 --> G3
```

---

## Anti-metrics (watch for gaming)

- **High notification volume** is *not* success — it may signal poor scoring/filtering.
- **100% dedup recall** at the cost of precision (merging distinct flats) is a failure mode.
- **Perfect scrape counts** achieved by aggressive scraping violate [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md).

---

## Related documents

- [Business Goals](Business_Goals.md)
- [Monitoring](../07_Data_Engineering/Monitoring.md)
- [Data Quality](../07_Data_Engineering/Data_Quality.md)

> **TODO:** Instrument each metric with a concrete query/dashboard panel once storage and telemetry are finalized.
