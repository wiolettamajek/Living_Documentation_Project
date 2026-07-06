# Sprint 1 — Foundation & First Source

**Goal:** Establish the skeleton and get **one source flowing end-to-end** into storage. Prove the vertical slice.

---

## Sprint goal

> A single source (Otodom) is scraped, normalized to the canonical model, filtered, and stored in SQLite — with structured logging and a first parser fixture test.

---

## Backlog items

| ID | Story | Priority | Refs |
|----|-------|----------|------|
| S1-1 | Repo/project scaffolding, config loading | High | [Local Setup](../12_Developer_Guide/Local_Setup.md), ADR-007 |
| S1-2 | Define canonical `Listing` model + validation | High | [Listing Model](../03_Data_Model/Listing_Model.md) |
| S1-3 | Storage layer (SQLite) behind abstraction | High | [Database Schema](../03_Data_Model/Database_Schema.md), ADR-003 |
| S1-4 | Otodom scraper (Playwright, JSON extract) | High | [Otodom](../04_Sources/Otodom.md), [Playwright Strategy](../05_Scraping_Strategy/Playwright_Strategy.md) |
| S1-5 | Otodom parser (pure) + fixture test | High | [Testing Prompts](../08_AI_Prompts/Testing_Prompts.md) |
| S1-6 | Normalizer: Otodom → canonical | High | [Listing Model](../03_Data_Model/Listing_Model.md) |
| S1-7 | Basic hard filters | Medium | [Filtering Model](../03_Data_Model/Filtering_Model.md) |
| S1-8 | Structured logging with run_id | Medium | [Logging](../07_Data_Engineering/Logging.md) |
| S1-9 | Manual run entrypoint (CLI) | Medium | [ETL Pipeline](../07_Data_Engineering/ETL_Pipeline.md) |

---

## Definition of done

- [ ] `python -m reip run --source otodom` scrapes, normalizes, filters, stores.
- [ ] Canonical records validate; invalid ones quarantined.
- [ ] Parser fixture test passes and would fail on markup drift.
- [ ] Structured logs include run_id/source/stage.
- [ ] Config externalized (no hardcoded constants).

---

## Slice delivered

```mermaid
flowchart LR
    CLI[CLI run] --> OT[Otodom scraper]
    OT --> P[Parser + fixture test]
    P --> N[Normalize]
    N --> F[Filter]
    F --> DB[(SQLite)]
    OT -.logs.-> LG[Structured logs]
```

---

## Risks

| Risk | Mitigation |
|------|------------|
| Otodom JSON schema shifts | fixture test + field-null checks (TD-03) |
| Playwright setup friction | document in [Local Setup](../12_Developer_Guide/Local_Setup.md) |
| Over-engineering the schema | keep to fields in [Listing Model](../03_Data_Model/Listing_Model.md) |

---

## Related documents

- [MVP](MVP.md) · [Sprint 2](Sprint_2.md)
- [Coding Standards](../12_Developer_Guide/Coding_Standards.md)
- [Testing Standards](../12_Developer_Guide/Testing_Standards.md)

> **TODO:** Convert these stories into tracked issues once the code repo exists.
