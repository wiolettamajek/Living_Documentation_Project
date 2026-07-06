# Backup Strategy

> Status: 📋 Planned · Backlog: T-14 in [Technical Backlog](../09_Product_Backlog/Technical_Backlog.md)

Protect REIP's valuable, hard-to-recreate data — especially **price history** and the **canonical dataset** — against loss or corruption.

---

## What to back up (and why)

| Data | Value | Recreatable? | Priority |
|------|-------|--------------|----------|
| `price_history` | High — time-series can't be re-scraped | ❌ No | Critical |
| `canonical` + `listings` | High — current market state | Partially (re-scrape) | High |
| `notifications` ledger | Medium — alert-dedup state | ❌ No | Medium |
| Config (weights/filters) | Medium — reproducibility | Versioned in git | Medium |
| Raw scraped pages | Low–Med — reprocessing | Re-scrapable | Low |
| Logs | Low — diagnostics | ❌ No | Low |

**Key insight:** price history and past-state data are the crown jewels — once lost, they're gone forever. Prioritize them.

---

## Backup approach

### SQLite (current)
- Periodic file-level snapshots of the database file to a separate location.
- Copy while not mid-write (or use SQLite backup API) to avoid corruption.

### PostgreSQL (target)
- Managed automated backups + point-in-time recovery ([Azure Deployment](../10_Future_Features/Azure_Deployment.md)).
- Periodic logical dumps (`pg_dump`) to object storage for portability.

```mermaid
flowchart LR
    DB[(Database)] --> SNAP[Scheduled snapshot/dump]
    SNAP --> STORE[(Offsite/object storage)]
    STORE --> TEST[Periodic restore test]
```

---

## Retention

| Data | Retention |
|------|-----------|
| DB backups | rolling (e.g., daily x N, weekly x M) |
| `price_history` | indefinite (small, valuable) |
| Raw pages | short (days) — reprocessing window |
| Logs | bounded (privacy + cost) |

Retention respects privacy/data-minimization ([Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md)).

---

## Restore & verification

Backups are worthless if they don't restore. Therefore:

- **Test restores periodically** into a scratch environment.
- Verify row counts and spot-check `price_history` integrity.
- Document the restore runbook ([Incident Handling](Incident_Handling.md)).

```mermaid
flowchart LR
    B[Backup] --> R[Restore to scratch]
    R --> V{Counts + integrity OK?}
    V -->|Yes| PASS[Backup validated]
    V -->|No| FIX[Fix backup process]
```

---

## Corruption & bad-data protection

Backups protect against loss; they don't protect against **bad data written by a buggy run** (e.g., a parser corrupting fields). Defenses layer:

- Data quality gates prevent most bad writes ([Data Quality](../07_Data_Engineering/Data_Quality.md)).
- Idempotent, additive writes limit blast radius ([Database Schema](../03_Data_Model/Database_Schema.md)).
- Point-in-time recovery lets you roll back to before a bad run.

---

## Disaster recovery targets

| Metric | Target (initial) |
|--------|------------------|
| RPO (max data loss) | ≤ 24h |
| RTO (max downtime) | ≤ a few hours |

Refine as the platform matures.

---

## Related documents

- [Database Schema](../03_Data_Model/Database_Schema.md)
- [Azure Deployment](../10_Future_Features/Azure_Deployment.md)
- [Incident Handling](Incident_Handling.md)
- [Data Quality](../07_Data_Engineering/Data_Quality.md)

> **TODO:** Implement automated snapshots + a scheduled restore test; write the restore runbook.
