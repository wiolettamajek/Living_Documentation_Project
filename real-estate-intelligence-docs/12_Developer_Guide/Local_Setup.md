# Local Setup

How to get REIP running on a local machine for development. This is a **target/reference** setup consistent with the architecture; reconcile with the actual code repo when it exists.

---

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| Python | 3.11+ | project language |
| Git | latest | version control |
| Playwright browsers | via Playwright | for JS-rendered sources ([Playwright Strategy](../05_Scraping_Strategy/Playwright_Strategy.md)) |
| SQLite | bundled | current storage ([Database Schema](../03_Data_Model/Database_Schema.md)) |
| Docker (optional) | latest | for containerized runs ([Docker Strategy](../11_Operations/Docker_Strategy.md)) |

---

## Setup steps

```powershell
# 1. Clone
git clone <repo-url>
cd reip

# 2. Create and activate a virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Install dependencies
pip install -r requirements.txt   # or: pip install -e .[dev]

# 4. Install Playwright browsers (Chromium is enough for most sources)
python -m playwright install chromium

# 5. Configure environment
Copy-Item .env.example .env
# edit .env with local settings and secrets (never commit .env)

# 6. Initialize the database
python -m reip db init            # applies schema/migrations
```

---

## Configuration

All behavior is config-driven (ADR-007). Key config areas:

| Area | Where | Doc |
|------|-------|-----|
| Sources & search params | config file | [04_Sources](../04_Sources/Otodom.md) |
| Filters (hard constraints) | config file | [Filtering Model](../03_Data_Model/Filtering_Model.md) |
| Scoring weights/thresholds | config file | [Current Scoring](../06_Scoring/Current_Scoring.md) |
| Rate limits | config file | [Scraping Principles](../05_Scraping_Strategy/Scraping_Principles.md) |
| Secrets (tokens) | `.env` / env vars | never in code (TD-08) |

> ⚠️ **Never commit secrets.** Notification tokens, API keys, and DB credentials go in `.env` (git-ignored) or a secret manager ([Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md)).

---

## Running

```powershell
# Run a single source
python -m reip run --source otodom

# Run the full pipeline (all configured sources)
python -m reip run

# Run tests
pytest

# Lint / format
ruff check .
ruff format .
```

---

## First-run flow

```mermaid
flowchart LR
    ENV[.env + config] --> DBI[db init]
    DBI --> RUN[run --source otodom]
    RUN --> DBv[(SQLite populated)]
    DBv --> INSPECT[Inspect data / logs]
```

---

## Docker alternative

```powershell
# Build and run via compose (pipeline + PostgreSQL + dashboard)
docker compose up --build
```

See [Docker Strategy](../11_Operations/Docker_Strategy.md).

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| Playwright launch error | browsers not installed / missing deps | `playwright install chromium`; on Linux install deps |
| Empty results from a source | markup/schema drift or block | check logs, compare fixtures (TD-03), see [Incident Handling](../11_Operations/Incident_Handling.md) |
| Validation errors | source data changed | inspect quarantine ([Data Quality](../07_Data_Engineering/Data_Quality.md)) |
| No notifications | missing token/threshold | check `.env` + notify threshold |
| DB locked (SQLite) | concurrent access | single-writer limit (TD-01) |

---

## Related documents

- [Repository Standards](Repository_Standards.md)
- [Coding Standards](Coding_Standards.md)
- [Testing Standards](Testing_Standards.md)
- [Contribution Guide](Contribution_Guide.md)

> **TODO:** Replace placeholder commands with the real CLI/entrypoints once the code repo is created.
