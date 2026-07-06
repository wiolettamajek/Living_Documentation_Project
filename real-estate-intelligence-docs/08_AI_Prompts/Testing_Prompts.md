# Testing Prompts

Prompts for generating **high-value tests** with AI. REIP's biggest risk is silent scraper/parsing breakage (TD-03), so testing focuses on **fixture-based parser tests, normalization edge cases, scoring/dedup correctness**. Standards: [Testing Standards](../12_Developer_Guide/Testing_Standards.md).

---

## Testing priorities

```mermaid
flowchart TD
    P1[Parser fixture tests\nhighest value] --> P2[Normalizer edge cases]
    P2 --> P3[Scoring correctness]
    P3 --> P4[Dedup precision/recall]
    P4 --> P5[Filter logic]
    P5 --> P6[Integration/pipeline]
```

---

## Grounding

Anchor tests in:
- [Listing Model](../03_Data_Model/Listing_Model.md) (expected fields/types)
- The relevant source doc in [04_Sources](../04_Sources/Otodom.md)
- [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md) and [Current Scoring](../06_Scoring/Current_Scoring.md)

---

## Prompt templates

### Parser fixture test (catches markup drift)
```
Write pytest tests for the <Source> parser using a saved HTML/JSON fixture.
- Load fixture from tests/fixtures/<source>_listing.html.
- Assert every canonical field parses to the expected value/type per Listing_Model.md.
- Include a case with a missing optional field (expect None, not error).
- These tests must fail loudly if selectors/keys drift (TD-03).
```

### Normalizer edge cases
```
Write tests for Normalizer.map_<source> covering:
- price parsing ("1 500 000 zł", "do negocjacji")
- area with comma decimal ("44,5")
- enum mapping (rooms "TWO" -> 2; condition strings -> canonical enums)
- invalid input raises ValidationError (quarantine path per Data_Quality.md)
```

### Scoring tests
```
Write tests for the scorer per Current_Scoring.md:
- Each sub-score returns value in [0,1].
- Weighted aggregate matches a hand-computed example (use the worked example table).
- Boundary cases (missing baseline, extreme discount capped per Price_Scoring.md).
- Breakdown/reasons present per Explainability.md.
```

### Deduplication tests
```
Write tests for the deduplicator per Deduplication_Strategy.md:
- Two listings of the same flat across sources -> merged (share canonical_id).
- Two different flats in the same building (same photos) -> NOT merged (precision).
- Blocking key groups candidates correctly.
Use small synthetic listings with controlled area/price/geo/text/images.
```

### Filter tests
```
Write tests for filters per Filtering_Model.md:
- Out-of-scope city/offer_type dropped.
- Constraint boundaries (price_max, area_min) inclusive/exclusive as specified.
- Drop reasons are recorded.
```

---

## Fixture strategy

- Store **real saved responses** (sanitized) per source under `tests/fixtures/`.
- Refresh fixtures when a portal legitimately changes; a failing fixture test is the early-warning system for drift.
- Keep parsers **pure** so no browser/network is needed in unit tests (see [Playwright Strategy](../05_Scraping_Strategy/Playwright_Strategy.md)).

---

## Coverage guidance

| Area | Target |
|------|--------|
| Parsers | every canonical field + missing-field case |
| Normalizer | all unit/enum conversions + invalid input |
| Scorer | every sub-score + aggregate example |
| Dedup | positive, negative, and the "same building" trap |
| Filter | every constraint boundary |

---

## Anti-patterns

- ❌ Tests that hit the live network (flaky, impolite).
- ❌ Asserting only "no exception" without checking values.
- ❌ Snapshot tests so broad they never catch real drift.
- ❌ Skipping the "same building" dedup negative case.

---

## Related documents

- [Testing Standards](../12_Developer_Guide/Testing_Standards.md)
- [Copilot Prompts](Copilot_Prompts.md)
- [Data Quality](../07_Data_Engineering/Data_Quality.md)

> **TODO:** Establish the `tests/fixtures/` layout and commit one fixture per source as templates.
