# Documentation Prompts

Prompts for keeping this **documentation-first** repository accurate, consistent, and useful (ADR-010). Docs are the source of truth; AI should treat updating them as part of "done."

---

## Principles

1. **Docs are part of the definition of done.** Code changes that alter behavior/architecture must update docs.
2. **Consistency of voice and structure.** Follow the existing section patterns and [Repository Standards](../12_Developer_Guide/Repository_Standards.md).
3. **Link, don't duplicate.** Cross-reference other docs rather than repeating content.
4. **Diagrams where they help.** Use Mermaid for flows, ER, state, sequences.
5. **Honest status.** Use the status legend (✅/🚧/📋/💡) truthfully.

---

## Prompt templates

### Update docs after a code change
```
I changed <what>. Update the affected docs to match:
- Identify which of the 12 domains are impacted.
- Update contracts/diagrams/ADRs accordingly.
- Add or resolve items in Technical_Debt.md.
- Keep cross-links valid and follow Repository_Standards.md.
Show a concise summary of each doc edited and why.
```

### Write a new doc page
```
Write a new doc <path> following the style of the existing repo:
- Professional markdown, clear headings, tables where useful.
- At least one Mermaid diagram if a flow/structure is involved.
- Cross-links to related docs.
- A "Related documents" section and a "TODO" section.
- Status markers per the README legend.
```

### Generate/refresh a Mermaid diagram
```
Create a Mermaid <flowchart|sequence|erDiagram|stateDiagram> that shows <concept>,
consistent with existing diagrams in <doc>. Keep node names aligned with
Component_Responsibilities.md terminology.
```

### Onboarding summary
```
Produce a concise onboarding path through this repo for a new engineer, referencing the
README table of contents and the recommended reading order.
```

### Audit for drift
```
Review docs <list> against the described behavior and flag inconsistencies, dead links,
outdated status markers, or duplication. Propose fixes without changing intended design.
```

---

## Style checklist (ask the AI to comply)

- [ ] Headings and section order match sibling docs.
- [ ] Uses tables for structured comparisons.
- [ ] Includes ≥1 Mermaid diagram where a flow/structure exists.
- [ ] Cross-links use relative paths and exist.
- [ ] Has "Related documents" + "TODO" sections.
- [ ] Uses status legend correctly.
- [ ] No secrets, no invented schema fields.

---

## Doc maintenance workflow

```mermaid
flowchart LR
    C[Code/architecture change] --> I[Identify impacted docs]
    I --> U[Update docs + diagrams]
    U --> X[Fix cross-links]
    X --> R[Review for drift]
    R --> D[Done]
```

---

## Keeping the source of truth honest

- When code and docs disagree, decide: is the doc the **intended design** (fix code) or **stale** (fix doc, add rationale)? Record significant reconciliations as ADRs in [Design Decisions](../02_Architecture/Design_Decisions.md).
- Prefer updating existing files over creating new ones (see [Repository Standards](../12_Developer_Guide/Repository_Standards.md)).

---

## Anti-patterns

- ❌ Duplicating content across docs (link instead).
- ❌ Leaving stale status markers.
- ❌ Adding diagrams that contradict the text.
- ❌ Documenting features as done when they're planned.

---

## Related documents

- [Copilot Prompts](Copilot_Prompts.md)
- [Architecture Prompts](Architecture_Prompts.md)
- [Repository Standards](../12_Developer_Guide/Repository_Standards.md)
- [Contribution Guide](../12_Developer_Guide/Contribution_Guide.md)

> **TODO:** Add a markdownlint + link-checker step so doc quality is enforced in CI ([CI/CD](../11_Operations/CI_CD.md)).
