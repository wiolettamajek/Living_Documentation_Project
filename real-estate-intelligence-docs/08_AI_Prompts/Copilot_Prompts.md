# Copilot Prompts

This is the **prompt engineering knowledge base** for AI-assisted development of REIP (ADR-010, docs-first). It teaches AI coding agents how to produce code consistent with this repository's architecture and standards.

> **Golden rule:** Always ground the AI in this documentation. Point it at the relevant docs (e.g., [Listing Model](../03_Data_Model/Listing_Model.md), [Component Responsibilities](../02_Architecture/Component_Responsibilities.md)) before asking for code.

---

## How to prompt effectively for REIP

1. **Provide context first.** Reference the canonical model, the relevant ADRs, and the component contract.
2. **State the contract.** Inputs, outputs, and invariants (e.g., "normalizer returns a schema-valid `Listing` or raises").
3. **Constrain the design.** Cite the [Design Decisions](../02_Architecture/Design_Decisions.md) that apply (e.g., "precision-first dedup").
4. **Demand tests.** Ask for fixture-based tests per [Testing Standards](../12_Developer_Guide/Testing_Standards.md).
5. **Enforce standards.** Reference [Coding Standards](../12_Developer_Guide/Coding_Standards.md).

---

## Prompt template (reusable)

```
Context:
- Project: Real Estate Intelligence Platform (see README).
- Canonical model: docs 03_Data_Model/Listing_Model.md.
- Component contract: docs 02_Architecture/Component_Responsibilities.md (<component>).
- Relevant decisions: <ADR ids>.

Task:
- Implement <component/function> that <does X>.

Contract:
- Input: <type>
- Output: <type>
- Invariants: <rules>

Constraints:
- Follow Coding Standards (12_Developer_Guide).
- Fail-soft per source / fail-loud per pipeline (ADR-008).
- No secrets in code; config-driven (ADR-007).

Deliverables:
- Implementation + unit tests with fixtures.
- Docstring referencing the relevant doc.
```

---

## Example prompts

### Add a new source scraper
```
Using docs 04_Sources/<Source>.md, 05_Scraping_Strategy/*, and the parser contract in
02_Architecture/Component_Responsibilities.md, implement a scraper + parser for <Source>.
- Prefer httpx unless the source is JS-gated (then Playwright per Playwright_Strategy.md).
- Parser must be pure and covered by fixture tests.
- Map fields to the canonical Listing model exactly per Listing_Model.md.
- Respect rate limits per Robots_and_Ethics.md.
```

### Implement a normalizer mapping
```
Implement Normalizer.map_<source>(raw) -> Listing per Listing_Model.md.
- Convert units (area float m², price int PLN).
- Map source enums to canonical enums via lookup tables.
- On invalid data, raise ValidationError (record is quarantined per Data_Quality.md).
- Include tests for missing/None fields and enum edge cases.
```

### Add a scoring feature
```
Add a <feature> sub-score to the scorer per Current_Scoring.md and Scoring_Model.md.
- Output in [0,1] plus a reason string per Explainability.md.
- Weight comes from config (ADR-007), not hardcoded.
- Add unit tests including boundary values.
```

---

## Grounding checklist for any prompt

- [ ] Referenced the canonical [Listing Model](../03_Data_Model/Listing_Model.md)?
- [ ] Cited the component contract from [Component Responsibilities](../02_Architecture/Component_Responsibilities.md)?
- [ ] Named the applicable [Design Decisions](../02_Architecture/Design_Decisions.md)?
- [ ] Required tests per [Testing Standards](../12_Developer_Guide/Testing_Standards.md)?
- [ ] Reminded about ethics/limits where scraping is involved?

---

## Anti-patterns when prompting

- ❌ "Write a scraper for Otodom" with no context → generic, non-conforming code.
- ❌ Accepting code that hardcodes weights/secrets (violates ADR-007).
- ❌ Accepting scrapers without fixture tests (invites TD-03 breakage).
- ❌ Letting the AI invent schema fields not in [Listing Model](../03_Data_Model/Listing_Model.md).

---

## Related documents

- [Refactoring Prompts](Refactoring_Prompts.md)
- [Architecture Prompts](Architecture_Prompts.md)
- [Testing Prompts](Testing_Prompts.md)
- [Documentation Prompts](Documentation_Prompts.md)

> **TODO:** Convert the most-used templates into `.prompt.md` files in the code repo once it exists.
