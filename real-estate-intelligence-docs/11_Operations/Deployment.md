# Deployment

How REIP is deployed today and how it evolves toward a managed cloud deployment. Ties together [Docker Strategy](Docker_Strategy.md), [CI/CD](CI_CD.md), and [Azure Deployment](../10_Future_Features/Azure_Deployment.md).

---

## Deployment stages

```mermaid
flowchart LR
    L[Local dev\nvenv + SQLite] --> D[Dockerized\ncontainer + SQLite/PG]
    D --> C[Cloud\nAzure + PostgreSQL + Airflow]
```

| Stage | Compute | Storage | Schedule | Status |
|-------|---------|---------|----------|--------|
| Local | venv / Python process | SQLite | manual/cron | ✅ |
| Dockerized | container | SQLite or PostgreSQL | cron/compose | 🚧 |
| Cloud | Azure Container Apps Jobs | Azure PostgreSQL | Jobs cron / Airflow | 📋 |

---

## Current deployment (local)

- Python 3.11+ environment ([Local Setup](../12_Developer_Guide/Local_Setup.md)).
- Playwright browsers installed.
- SQLite database file.
- Triggered by cron or manual CLI run ([ETL Pipeline](../07_Data_Engineering/ETL_Pipeline.md)).
- Secrets via environment variables / `.env` (never committed).

---

## Target deployment (cloud)

See [Azure Deployment](../10_Future_Features/Azure_Deployment.md) for detail. Summary:

- Containerized workers run on a schedule (scale-to-zero between runs).
- Managed PostgreSQL.
- Secrets in Key Vault.
- Observability via cloud logs/metrics ([Monitoring](../07_Data_Engineering/Monitoring.md)).
- Optional Airflow orchestration ([Airflow Orchestration](../10_Future_Features/Airflow_Orchestration.md)).

---

## Environments

| Environment | Purpose | Data |
|-------------|---------|------|
| **dev** | local development/testing | disposable / small sample |
| **staging** (future) | pre-prod validation | representative sample |
| **prod** | live ingestion + notifications | full dataset |

Config differs per environment (ADR-007); never mix credentials across them.

---

## Release flow

```mermaid
flowchart LR
    COMMIT[Commit] --> CI[CI: lint + test]
    CI --> BUILD[Build image]
    BUILD --> REG[Push to registry]
    REG --> DEPLOY[Deploy to env]
    DEPLOY --> SMOKE[Smoke check]
    SMOKE -->|ok| DONE[Live]
    SMOKE -->|fail| RB[Rollback]
```

Details in [CI/CD](CI_CD.md).

---

## Rollback

- Images are versioned/tagged; roll back by redeploying the previous tag.
- DB migrations must be **backward-compatible** or paired with a down-migration ([Database Schema](../03_Data_Model/Database_Schema.md), T-06).
- A failed smoke check blocks promotion.

---

## Deployment checklist

- [ ] Config/secrets present for the target environment (not in image).
- [ ] DB migration applied and reversible.
- [ ] Playwright browsers available in image ([Docker Strategy](Docker_Strategy.md)).
- [ ] Health/smoke check passes.
- [ ] Monitoring/alerts active ([Monitoring](../07_Data_Engineering/Monitoring.md)).
- [ ] Rollback path verified.

---

## Related documents

- [Docker Strategy](Docker_Strategy.md)
- [CI/CD](CI_CD.md)
- [Azure Deployment](../10_Future_Features/Azure_Deployment.md)
- [Incident Handling](Incident_Handling.md)

> **TODO:** Stand up a staging environment before the first cloud production deploy.
