# Architecture Prompts

Prompts for using AI to **reason about, extend, and document architecture** — not just write code. Use these when adding capabilities, evaluating trade-offs, or keeping the docs and system aligned.

---

## When to use architecture prompts

- Adding a new source, stage, or feature that touches multiple components.
- Evaluating a design trade-off before committing (feeds [Design Decisions](../02_Architecture/Design_Decisions.md)).
- Migrating infrastructure (SQLite→PostgreSQL, cron→Airflow).
- Keeping [System Overview](../02_Architecture/System_Overview.md) and diagrams current.

---

## Grounding

Always anchor the AI in:
- [System Overview](../02_Architecture/System_Overview.md)
- [Component Responsibilities](../02_Architecture/Component_Responsibilities.md)
- [Design Decisions](../02_Architecture/Design_Decisions.md)
- [Technical Debt](../02_Architecture/Technical_Debt.md)

---

## Prompt templates

### Propose an ADR
```
Given docs 02_Architecture/Design_Decisions.md, draft a new ADR for <decision>.
Format: Context, Decision, Consequences (+/-), Status.
- Reference affected components and any debt created (add to Technical_Debt.md).
- Keep it consistent with existing ADRs (precision-first dedup, config-driven, fail-soft).
```

### Design a new stage/component
```
Design a <component> that fits the pipeline in System_Overview.md.
- Define its single responsibility, inputs, outputs, and invariants (match the style of
  Component_Responsibilities.md).
- Show where it sits in the Data_Flow.md sequence.
- Provide a Mermaid diagram.
- List trade-offs and any new technical debt.
```

### Evaluate a trade-off
```
Compare options A vs B for <problem> for REIP.
Criteria: separation of concerns, source isolation, reliability, cost, extensibility,
explainability. Recommend one and justify against our ADRs. Note consequences.
```

### Migration plan
```
Produce a migration plan from <current> to <target> (e.g., SQLite -> PostgreSQL) that
minimizes risk. Reference the storage abstraction (ADR-003) and Database_Schema.md.
Include steps, rollback, and validation. Keep behavior unchanged.
```

---

## Architecture review checklist (ask the AI to verify)

```mermaid
flowchart TD
    A[Proposed change] --> B{Single responsibility preserved?}
    B --> C{Sources still isolated?}
    C --> D{Communicates via canonical model?}
    D --> E{Fail-soft / fail-loud respected?}
    E --> F{Config-driven, no secrets?}
    F --> G{Explainability preserved?}
    G --> H{Debt documented?}
    H --> OK[Approve]
```

---

## Keeping docs in sync

```
After implementing <change>, update the affected docs:
- System_Overview.md / Architecture_Diagram.md diagrams
- Component_Responsibilities.md contract
- Design_Decisions.md (new ADR)
- Technical_Debt.md (added/removed debt)
Show a concise diff of doc changes.
```

Docs-first means the AI should treat documentation updates as part of "done" (ADR-010).

---

## Anti-patterns

- ❌ Asking for a big-bang redesign instead of incremental ADRs.
- ❌ Introducing a component that bypasses the canonical model.
- ❌ Accepting a design that hides scores/merges (violates explainability).
- ❌ Changes that add undocumented debt.

---

## Related documents

- [Copilot Prompts](Copilot_Prompts.md)
- [Design Decisions](../02_Architecture/Design_Decisions.md)
- [System Overview](../02_Architecture/System_Overview.md)
- [Documentation Prompts](Documentation_Prompts.md)

> **TODO:** Add a worked example: full ADR generated and refined via these prompts.
