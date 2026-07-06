# Testing Standards

Testing strategy for REIP. The overriding concern is catching **silent scraper/parsing breakage** (TD-03) and protecting the correctness of **dedup, scoring, and normalization**. Prompt templates: [Testing Prompts](../08_AI_Prompts/Testing_Prompts.md).

---

## Test pyramid

```mermaid
flowchart TD
    U[Unit tests\nmany, fast] --> C[Component tests\nparser fixtures, storage]
    C --> I[Integration tests\npipeline slices]
    I --> S[Smoke tests\nfew, live, polite]
```

| Layer | Scope | Speed | Volume |
|-------|-------|-------|--------|
| Unit | pure functions (normalize, score, dedup logic) | fast | many |
| Component | parsers vs fixtures, storage upserts | fast | medium |
| Integration | multi-stage slices | medium | few |
| Smoke | live source reachability | slow | very few |

---

## Highest-value tests (do these first)

1. **Parser fixture tests** — saved HTML/JSON per source; assert every canonical field; include missing-field cases. These are the **early-warning system** for markup drift (TD-03).
2. **Normalizer edge cases** — price/area parsing, enum mapping, invalid→ValidationError.
3. **Scoring correctness** — sub-scores in `[0,1]`, aggregate matches worked example, boundaries ([Current Scoring](../06_Scoring/Current_Scoring.md)).
4. **Dedup precision/recall** — positive merges, and the **"same building, different flat"** negative case ([Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)).
5. **Filter boundaries** — inclusive/exclusive constraint edges ([Filtering Model](../03_Data_Model/Filtering_Model.md)).

---

## Fixtures

- Store sanitized real responses under `tests/fixtures/<source>_<case>.<ext>`.
- Parsers must be **pure** so no browser/network is needed ([Playwright Strategy](../05_Scraping_Strategy/Playwright_Strategy.md)).
- Refresh a fixture only when the portal legitimately changes; a failing fixture test signals drift to investigate first.

```mermaid
flowchart LR
    FX[Saved fixture] --> PARSE[Parser]
    PARSE --> ASSERT[Assert canonical fields]
    ASSERT -->|fail| DRIFT[Investigate: drift or bug]
```

---

## What good tests assert

- **Values, not just "no exception."** Check parsed values/types against expectations.
- **Edge cases:** missing fields, odd formats ("44,5", "do negocjacji"), enum variants.
- **Negative cases:** especially for dedup (must NOT merge distinct flats).
- **Determinism:** pure functions produce stable outputs.

---

## Coverage guidance

| Area | Target |
|------|--------|
| Parsers | every canonical field + missing-field case |
| Normalizer | all conversions + invalid input |
| Scorer | each sub-score + aggregate example + boundaries |
| Dedup | positive + negative (same-building) + blocking |
| Filter | every constraint boundary |
| Storage | idempotent upsert, price-history append |

Enforce a coverage threshold in CI ([CI/CD](../11_Operations/CI_CD.md)) — but value **meaningful** assertions over raw percentage.

---

## What NOT to do

- ❌ Tests that hit the live network in unit/CI runs (flaky + impolite, [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md)).
- ❌ Assert-nothing "smoke" tests masquerading as coverage.
- ❌ Over-broad snapshot tests that never catch real drift.
- ❌ Skipping the dedup negative case.

---

## Test tooling

- **pytest** as the runner.
- Fixtures via `tests/fixtures/` + pytest fixtures.
- Optional: property-based tests (Hypothesis) for parsers/normalizers.
- Coverage via `pytest --cov`.

---

## CI integration

All tests run on every PR; parser fixture + dedup + scoring tests are **required gates** ([CI/CD](../11_Operations/CI_CD.md)). Smoke tests run rarely and politely, outside the fast PR loop.

---

## Related documents

- [Testing Prompts](../08_AI_Prompts/Testing_Prompts.md)
- [Coding Standards](Coding_Standards.md)
- [Data Quality](../07_Data_Engineering/Data_Quality.md)
- [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)

> **TODO:** Establish `tests/fixtures/` and commit one fixture + parser test per source as templates.
