# Incident Handling

How REIP detects, responds to, and learns from incidents. Builds on [Monitoring](../07_Data_Engineering/Monitoring.md) and [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md).

---

## Incident lifecycle

```mermaid
flowchart LR
    D[Detect] --> T[Triage/severity]
    T --> M[Mitigate]
    M --> R[Resolve]
    R --> P[Postmortem]
    P --> I[Improve]
```

---

## Severity levels

| Severity | Definition | Examples | Response |
|----------|-----------|----------|----------|
| **SEV-1** | Data loss risk / total outage | DB down, all sources failing, corruption | immediate |
| **SEV-2** | Major degradation | one source persistently blocked, notifications not sending | same day |
| **SEV-3** | Minor/isolated | elevated null rate, single flaky run | next working session |

Severity maps to alert routing in [Monitoring](../07_Data_Engineering/Monitoring.md).

---

## Common incidents & runbooks

### 1. Scraper returns empty / volume drop
- **Signal:** per-source volume drop or null-rate spike ([Data Quality](../07_Data_Engineering/Data_Quality.md)).
- **Likely cause:** markup/schema change (TD-03) or block ([Anti-Bot Strategies](../05_Scraping_Strategy/Anti_Bot_Strategies.md)).
- **Steps:** inspect logs by `run_id`/source → fetch a sample page → compare to fixture → fix selectors/JSON path → reprocess persisted raw → refresh fixture.

### 2. Source blocked / rate-limited
- **Signal:** spike in 429/challenge responses.
- **Steps:** back off / reduce rate → confirm circuit breaker opened → wait cool-down → probe → if persistent, deprioritize source (record in [04_Sources](../04_Sources/Otodom.md)).

### 3. Storage failure
- **Signal:** write errors (SEV-1).
- **Steps:** halt writes → check DB health/connectivity → restore if corrupt ([Backup Strategy](Backup_Strategy.md)) → replay from persisted raw if needed.

### 4. Notification flood
- **Signal:** abnormal notifications/run.
- **Likely cause:** alert-dedup gap (TD-07) or scoring/threshold regression.
- **Steps:** pause notifier → inspect scores/threshold → fix dedup ledger/threshold → resume.

### 5. Data corruption from a bad run
- **Signal:** DQ anomalies, implausible values.
- **Steps:** identify the bad `run_id` → point-in-time restore before it ([Backup Strategy](Backup_Strategy.md)) → fix bug → reprocess.

### 6. Missed scheduled run
- **Signal:** heartbeat missing ([Monitoring](../07_Data_Engineering/Monitoring.md)).
- **Steps:** check scheduler/infra → trigger manual run/backfill → address root cause (Airflow reduces this class, [Airflow Orchestration](../10_Future_Features/Airflow_Orchestration.md)).

---

## Triage decision tree

```mermaid
flowchart TD
    A[Alert] --> B{Data at risk / total outage?}
    B -->|Yes| S1[SEV-1: mitigate now]
    B -->|No| C{Major function broken?}
    C -->|Yes| S2[SEV-2: same day]
    C -->|No| S3[SEV-3: schedule fix]
    S1 --> M[Mitigate + communicate]
    S2 --> M
    S3 --> M
```

---

## Mitigate-first principle

Stop the bleeding before root-causing:
- Pause the affected component (notifier/source) rather than let it do harm.
- Prefer safe degradation ([Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md)) — partial data beats corrupt data.

---

## Postmortem template

For SEV-1/SEV-2:

1. **Summary** — what happened, impact, duration.
2. **Timeline** — detection → mitigation → resolution.
3. **Root cause** — the actual cause (5-whys).
4. **What worked / didn't.**
5. **Action items** — concrete fixes → add to [Technical Backlog](../09_Product_Backlog/Technical_Backlog.md) / [Technical Debt](../02_Architecture/Technical_Debt.md).

Blameless: focus on system/process, not individuals.

---

## Prevention feedback loop

```mermaid
flowchart LR
    INC[Incident] --> PM[Postmortem]
    PM --> AI[Action items]
    AI --> BL[Backlog/debt]
    BL --> FIX[Fixes: tests, alerts, guards]
    FIX --> FEWER[Fewer incidents]
```

Recurring incidents should convert into **automated checks** (DQ rules, alerts, fixture tests) so the same failure can't silently recur.

---

## Related documents

- [Monitoring](../07_Data_Engineering/Monitoring.md)
- [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md)
- [Backup Strategy](Backup_Strategy.md)
- [Data Quality](../07_Data_Engineering/Data_Quality.md)

> **TODO:** Turn each runbook into a checklist and define on-call/notification routing once the system runs continuously.
