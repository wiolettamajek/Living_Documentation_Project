# Azure Deployment

> Status: 📋 Planned · Backlog: T-01/T-11 in [Technical Backlog](../09_Product_Backlog/Technical_Backlog.md) · Addresses TD-01

Target cloud deployment on **Microsoft Azure**, moving REIP from a single local host to a managed, always-on, observable environment.

---

## Goals

- Always-on scheduled ingestion (no reliance on a personal machine).
- Managed PostgreSQL (retire SQLite, TD-01).
- Hosted dashboard ([Streamlit Dashboard](Streamlit_Dashboard.md)).
- Cloud-native logging/metrics ([Monitoring](../07_Data_Engineering/Monitoring.md)).
- Cost-efficient for a small-scale workload.

---

## Candidate architecture

```mermaid
flowchart TB
    subgraph Azure
        ACA[Container Apps / Jobs\npipeline workers]
        PG[(Azure Database for PostgreSQL)]
        ST[Streamlit on Container Apps]
        KV[Key Vault\nsecrets]
        LOG[Log Analytics / App Insights]
        SCHED[Scheduled triggers / Airflow]
    end
    SCHED --> ACA --> PG
    ST --> PG
    ACA --> KV
    ST --> KV
    ACA -.logs/metrics.-> LOG
    ST -.logs/metrics.-> LOG
```

| Concern | Azure service (candidate) |
|---------|---------------------------|
| Compute (pipeline) | Container Apps **Jobs** (scheduled) or Container Apps |
| Database | Azure Database for PostgreSQL (Flexible Server) |
| Secrets | Azure Key Vault (addresses TD-08) |
| Logs/metrics | Log Analytics + Application Insights |
| Orchestration | Container Apps Jobs cron, or Airflow ([Airflow Orchestration](Airflow_Orchestration.md)) |
| Dashboard | Container Apps (Streamlit) |
| Registry | Azure Container Registry |

---

## Migration path

```mermaid
flowchart LR
    L[Local + SQLite] --> D[Dockerize]
    D --> PG[Provision PostgreSQL + migrate schema]
    PG --> CI[CI/CD to Azure]
    CI --> RUN[Scheduled jobs in Azure]
    RUN --> DASH[Host dashboard]
```

1. **Dockerize** the pipeline ([Docker Strategy](../11_Operations/Docker_Strategy.md), T-11).
2. **Provision PostgreSQL**; run schema migration ([Database Schema](../03_Data_Model/Database_Schema.md), T-01/T-06).
3. **CI/CD** builds images and deploys ([CI/CD](../11_Operations/CI_CD.md), T-09).
4. **Scheduled jobs** replace local cron.
5. **Host dashboard** and wire observability.

---

## Cost considerations

- Prefer **scale-to-zero / scheduled jobs** so compute runs only during scrape cycles.
- Smallest viable PostgreSQL tier; scale later.
- Keep Playwright workloads short and resource-blocked ([Playwright Strategy](../05_Scraping_Strategy/Playwright_Strategy.md)) to limit compute cost.
- Watch egress and log-ingestion costs.

---

## Security & compliance

- Secrets in **Key Vault**, never in images/config (TD-08, [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md)).
- Least-privilege managed identities.
- Network restrictions on the database.
- Retention limits on logs/data ([Backup Strategy](../11_Operations/Backup_Strategy.md)).

---

## Reliability

- Jobs with retries; alert on failed/missed runs ([Monitoring](../07_Data_Engineering/Monitoring.md), [Incident Handling](../11_Operations/Incident_Handling.md)).
- Managed DB backups ([Backup Strategy](../11_Operations/Backup_Strategy.md)).

---

## Related documents

- [Docker Strategy](../11_Operations/Docker_Strategy.md)
- [CI/CD](../11_Operations/CI_CD.md)
- [Airflow Orchestration](Airflow_Orchestration.md)
- [Deployment](../11_Operations/Deployment.md)

> **TODO:** Confirm the exact Azure services and pricing tiers; produce an infra-as-code (Bicep/Terraform) skeleton.
