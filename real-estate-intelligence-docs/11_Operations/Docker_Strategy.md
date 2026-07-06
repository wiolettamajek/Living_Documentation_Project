# Docker Strategy

> Status: 🚧 In progress · Backlog: T-11 in [Technical Backlog](../09_Product_Backlog/Technical_Backlog.md)

Containerization makes REIP reproducible across local, CI, and cloud, and is a prerequisite for [Azure Deployment](../10_Future_Features/Azure_Deployment.md) and [Airflow Orchestration](../10_Future_Features/Airflow_Orchestration.md).

---

## Goals

- **Reproducibility:** identical runtime everywhere (fixes "works on my machine").
- **Playwright-ready:** browsers preinstalled and functional in-container ([Playwright Strategy](../05_Scraping_Strategy/Playwright_Strategy.md)).
- **Small & secure:** minimal image, no secrets baked in.
- **CI/cloud portability:** the same image runs in CI and production.

---

## Images

| Image | Contains | Used by |
|-------|----------|---------|
| `reip-pipeline` | app + Playwright browsers | scraping/ETL runs, Airflow workers |
| `reip-dashboard` | app + Streamlit | dashboard ([Streamlit Dashboard](../10_Future_Features/Streamlit_Dashboard.md)) |

Both share a common base to reduce duplication.

---

## Playwright in containers

The trickiest part: Playwright needs specific OS dependencies and browser binaries.

- Use the official Playwright base image **or** install browsers + system deps explicitly.
- Install only the browser(s) actually used (e.g., Chromium) to shrink the image.
- Verify headless launch during image build/smoke test.

```mermaid
flowchart LR
    B[Base image] --> D[System deps]
    D --> PW[Install Playwright + Chromium]
    PW --> APP[Copy app + install Python deps]
    APP --> IMG[reip-pipeline image]
```

---

## Build practices

- **Multi-stage builds:** separate build deps from runtime to keep images lean.
- **Layer caching:** copy dependency manifests first, install, then copy source.
- **Pin versions:** pin base image and Python deps for reproducibility.
- **Non-root user:** run as an unprivileged user.
- **No secrets in image:** inject at runtime via env/Key Vault (TD-08, [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md)).

---

## Local orchestration (compose)

For local multi-service runs (pipeline + PostgreSQL + dashboard):

```mermaid
flowchart TB
    subgraph docker-compose
        PIPE[reip-pipeline]
        DBc[(PostgreSQL)]
        DASHc[reip-dashboard]
    end
    PIPE --> DBc
    DASHc --> DBc
```

Useful for testing the PostgreSQL migration (T-01) before cloud.

---

## Image size & cost

Playwright images are large. Mitigations:

- Single browser engine only.
- Multi-stage + slim runtime.
- Prune caches/apt lists.
- Matters for cloud pull time and cost ([Azure Deployment](../10_Future_Features/Azure_Deployment.md)).

---

## Security

- Scan images for vulnerabilities in CI ([CI/CD](CI_CD.md)).
- Minimal base, non-root, no secrets, pinned deps.
- Regular base-image updates.

---

## Related documents

- [Deployment](Deployment.md)
- [CI/CD](CI_CD.md)
- [Playwright Strategy](../05_Scraping_Strategy/Playwright_Strategy.md)
- [Azure Deployment](../10_Future_Features/Azure_Deployment.md)

> **TODO:** Author the Dockerfile(s) and a docker-compose for local pipeline + PostgreSQL + dashboard.
