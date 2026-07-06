# Coding Standards

Code-level conventions for REIP. The goal: readable, testable, consistent Python that honors the architecture and is easy for both humans and AI agents to extend ([Copilot Prompts](../08_AI_Prompts/Copilot_Prompts.md)).

---

## Language & style

- **Python 3.11+**, type hints on public functions.
- Format with **`black`/`ruff format`**; lint with **`ruff`** ([CI/CD](../11_Operations/CI_CD.md)).
- Follow **PEP 8** naming ([Repository Standards](Repository_Standards.md)).
- Prefer **pure functions** where possible (especially parsers).

---

## Core principles

1. **Single responsibility.** Each module/function does one thing (mirrors [Component Responsibilities](../02_Architecture/Component_Responsibilities.md)).
2. **Explicit contracts.** Type the inputs/outputs; use the canonical [Listing Model](../03_Data_Model/Listing_Model.md) at boundaries.
3. **Config over constants.** No magic numbers (ADR-007); inject config.
4. **Fail-soft/fail-loud.** Typed exceptions; isolate source failures (ADR-008, [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md)).
5. **No secrets in code.** Env/secret manager only (TD-08).
6. **Testability first.** Design so units can be tested without network/browser.

---

## Type & data modeling

- Use validated models (e.g., Pydantic) for the canonical `Listing` ([Listing Model](../03_Data_Model/Listing_Model.md)).
- Validate at boundaries (normalizer); raise on invalid → quarantine ([Data Quality](../07_Data_Engineering/Data_Quality.md)).
- Prefer enums over free strings for controlled vocabularies (condition, seller_type, source).

---

## Function design

```python
# Good: pure, typed, single responsibility
def compute_price_per_m2(price: int, area_m2: float) -> float:
    if area_m2 <= 0:
        raise ValueError("area_m2 must be positive")
    return price / area_m2
```

- Keep functions small; extract by responsibility.
- No hidden I/O in "compute" functions.
- Raise specific exceptions, not bare `Exception`.

---

## Error handling

| Situation | Handling |
|-----------|----------|
| Transient fetch error | retry + backoff ([Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md)) |
| Source failure | isolate, log WARNING, skip (ADR-008) |
| Invalid record | raise ValidationError → quarantine |
| Systemic failure | raise, fail loud, alert |

Never swallow exceptions silently. Never `except: pass`.

---

## Logging

- Use structured logging with `run_id`/`source`/`stage` context ([Logging](../07_Data_Engineering/Logging.md)).
- Correct levels; no secrets/PII in logs.
- Log events, not prose.

---

## Configuration

- Read config via a typed settings object; validate on load.
- Weights, thresholds, rate limits, sources → all config ([Filtering Model](../03_Data_Model/Filtering_Model.md), [Current Scoring](../06_Scoring/Current_Scoring.md)).

---

## Comments & docstrings

- Docstrings on public functions/classes explaining **why**, and referencing the relevant doc where useful.
- Don't over-comment obvious code; comment intent and non-obvious decisions.
- Keep docstrings accurate — stale docs are worse than none.

---

## Dependencies

- Pin versions; keep the dependency surface small.
- Prefer the lighter option (httpx before Playwright, [Scraping Principles](../05_Scraping_Strategy/Scraping_Principles.md)).
- Vet new dependencies for security/maintenance.

---

## Security

- Validate/sanitize external input (scraped data is untrusted).
- Parameterized DB queries only — never string-concatenate SQL.
- No secrets in code/images/logs.
- Be wary of untrusted content in scraped fields.

---

## Anti-patterns

- ❌ Hardcoded weights/thresholds/tokens.
- ❌ Network I/O inside parsers.
- ❌ Bare excepts / silent failures.
- ❌ Source-specific fields leaking past the normalizer.
- ❌ Direct DB access bypassing the storage abstraction.

---

## Related documents

- [Repository Standards](Repository_Standards.md)
- [Testing Standards](Testing_Standards.md)
- [Component Responsibilities](../02_Architecture/Component_Responsibilities.md)
- [Refactoring Prompts](../08_AI_Prompts/Refactoring_Prompts.md)

> **TODO:** Commit `ruff`/`black`/`mypy` configuration and reference the exact rule set here.
