# Contribution Guide

How to contribute to REIP — code and documentation. Keeps changes safe, consistent, and aligned with the documentation-first philosophy (ADR-010).

---

## Before you start

1. Read the [README](../README.md) and skim the [System Overview](../02_Architecture/System_Overview.md).
2. Understand the canonical [Listing Model](../03_Data_Model/Listing_Model.md) and [Component Responsibilities](../02_Architecture/Component_Responsibilities.md).
3. Check the [Product Backlog](../09_Product_Backlog/MVP.md) / [Technical Backlog](../09_Product_Backlog/Technical_Backlog.md) for context.
4. Follow [Repository Standards](Repository_Standards.md), [Coding Standards](Coding_Standards.md), [Testing Standards](Testing_Standards.md).

---

## Contribution workflow

```mermaid
flowchart LR
    ISSUE[Pick/create issue] --> BR[Branch]
    BR --> DEV[Implement + tests]
    DEV --> DOCS[Update docs]
    DOCS --> PR[Open PR]
    PR --> CI[CI gates]
    CI --> RV[Review]
    RV --> MERGE[Merge]
```

1. **Branch:** `feature/<slug>` / `fix/<slug>` / `docs/<slug>`.
2. **Implement** with tests ([Testing Standards](Testing_Standards.md)).
3. **Update docs** — part of "done" (contracts, ADRs, debt).
4. **Open a focused PR** referencing the backlog/debt item.
5. **Pass CI** ([CI/CD](../11_Operations/CI_CD.md)).
6. **Address review**, then merge.

---

## Definition of done

- [ ] Change matches its component contract ([Component Responsibilities](../02_Architecture/Component_Responsibilities.md)).
- [ ] Tests added/updated and passing.
- [ ] Docs updated (including diagrams/ADRs/debt where relevant).
- [ ] No secrets committed.
- [ ] Lint/format/type checks pass.
- [ ] CI green; PR reviewed.

---

## Adding a new source (worked example)

A common contribution. Steps:

```mermaid
flowchart TD
    A[Create docs 04_Sources/<Source>.md] --> B[Add source config]
    B --> C[Implement scraper - httpx or Playwright]
    C --> D[Implement pure parser]
    D --> E[Add fixture + parser tests]
    E --> F[Implement normalizer mapping]
    F --> G[Verify dedup + scoring behavior]
    G --> H[Update docs + backlog/debt]
```

Reference: [Scraping Principles](../05_Scraping_Strategy/Scraping_Principles.md), [Copilot Prompts](../08_AI_Prompts/Copilot_Prompts.md).

---

## Documentation contributions

- Follow the page structure and conventions in [Repository Standards](Repository_Standards.md) and [Documentation Prompts](../08_AI_Prompts/Documentation_Prompts.md).
- Prefer updating existing pages over creating new ones.
- Keep cross-links valid; use the status legend honestly.
- Link, don't duplicate.

---

## AI-assisted contributions

REIP embraces AI-assisted development, but with discipline:

- **Ground the AI** in the relevant docs before generating ([Copilot Prompts](../08_AI_Prompts/Copilot_Prompts.md)).
- **Review AI output** as rigorously as human code — especially for security, secrets, and schema conformance.
- **Require tests** for AI-generated code.
- **Watch for**: invented schema fields, hardcoded config/secrets, missing fixture tests, network I/O in parsers.

---

## Code review checklist

- [ ] Single responsibility respected.
- [ ] Canonical model used at boundaries.
- [ ] Config-driven (no magic constants/secrets).
- [ ] Errors handled (fail-soft/fail-loud correctly).
- [ ] Tests meaningful (values + edge + negative cases).
- [ ] Docs updated.
- [ ] Ethics respected for scraping changes ([Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md)).

---

## Communication

- Reference backlog/debt IDs in PRs.
- For architectural changes, propose an ADR ([Design Decisions](../02_Architecture/Design_Decisions.md), [Architecture Prompts](../08_AI_Prompts/Architecture_Prompts.md)).
- For incidents, follow [Incident Handling](../11_Operations/Incident_Handling.md).

---

## Related documents

- [Repository Standards](Repository_Standards.md)
- [Coding Standards](Coding_Standards.md)
- [Testing Standards](Testing_Standards.md)
- [Local Setup](Local_Setup.md)

> **TODO:** Add a PR template and CODEOWNERS once the code repo exists.
