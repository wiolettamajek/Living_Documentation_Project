# Refactoring Prompts

Prompts and patterns for **safely refactoring** REIP code with AI assistance. Refactoring changes structure without changing behavior — so the emphasis is on **behavior preservation, tests, and small steps**.

---

## Golden rules for AI refactoring

1. **Tests first.** Never refactor code that lacks tests — ask the AI to add characterization tests first. See [Testing Standards](../12_Developer_Guide/Testing_Standards.md).
2. **Small, reversible steps.** One refactoring at a time; verify between steps.
3. **Preserve contracts.** Component contracts in [Component Responsibilities](../02_Architecture/Component_Responsibilities.md) must not change silently.
4. **No behavior change.** If behavior must change, that's a feature, not a refactor — separate it.
5. **Reduce debt.** Prefer refactors that burn down items in [Technical Debt](../02_Architecture/Technical_Debt.md).

---

## Refactoring workflow

```mermaid
flowchart LR
    A[Identify smell] --> B[Ensure tests exist]
    B --> C[Prompt AI for one refactor]
    C --> D[Run tests]
    D -->|Pass| E[Commit]
    D -->|Fail| F[Revert / fix]
    E --> G[Next step]
```

---

## Prompt templates

### Characterization tests before refactor
```
Before refactoring, write characterization tests that capture the CURRENT behavior of
<module/function>, including edge cases and current quirks. Do not change the code yet.
Reference Testing_Standards.md.
```

### Extract a component to honor a contract
```
Refactor <module> so <responsibility> lives in its own component matching the contract in
02_Architecture/Component_Responsibilities.md (<component>).
- Preserve behavior; keep all tests green.
- Communicate via the canonical Listing model only.
- Small steps; explain each.
```

### Remove hardcoded config (ADR-007)
```
Find hardcoded constants (weights, thresholds, rate limits) in <module> and move them into
config per ADR-007. Preserve defaults exactly. Add validation for the config. Keep tests green.
```

### Split fetch/parse/normalize
```
Refactor <source> scraper to cleanly separate fetch, parse, and normalize per
Scraping_Principles.md. Parser must become pure (no network) and fixture-testable. Preserve output.
```

---

## Common smells in REIP and their refactors

| Smell | Refactor | Related |
|-------|----------|---------|
| Parser does network I/O | Separate fetch from parse | [Scraping Principles](../05_Scraping_Strategy/Scraping_Principles.md) |
| Source logic leaks downstream | Normalize to canonical earlier | [Listing Model](../03_Data_Model/Listing_Model.md) |
| Hardcoded weights/thresholds | Move to config | ADR-007 |
| Brittle inline selectors | Centralize + fixture tests | TD-03 |
| Direct DB calls scattered | Storage abstraction | [Database Schema](../03_Data_Model/Database_Schema.md) |
| Giant function | Extract by responsibility | [Component Responsibilities](../02_Architecture/Component_Responsibilities.md) |

---

## Guardrails to give the AI

- "Do not change public function signatures without updating all call sites and tests."
- "Do not alter the canonical schema; if it seems necessary, stop and flag it."
- "Keep each diff small and explain the intent."
- "Run/describe the tests that prove behavior is unchanged."

---

## Verifying a refactor

- [ ] All existing tests pass unchanged.
- [ ] New characterization tests still pass.
- [ ] No contract in [Component Responsibilities](../02_Architecture/Component_Responsibilities.md) changed.
- [ ] Diff is small and reviewed.
- [ ] A [Technical Debt](../02_Architecture/Technical_Debt.md) item was reduced (ideally).

---

## Related documents

- [Copilot Prompts](Copilot_Prompts.md)
- [Testing Prompts](Testing_Prompts.md)
- [Coding Standards](../12_Developer_Guide/Coding_Standards.md)
- [Technical Debt](../02_Architecture/Technical_Debt.md)

> **TODO:** Capture a "before/after" refactor example from the real codebase as a teaching artifact.
