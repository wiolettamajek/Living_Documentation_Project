# Repository Standards

Conventions for structure, naming, and organization across the REIP code and documentation repositories. Consistency lowers cognitive load and improves AI-assisted development ([08_AI_Prompts](../08_AI_Prompts/Copilot_Prompts.md)).

---

## Repository layout (code)

Mirrors the pipeline stages ([System Overview](../02_Architecture/System_Overview.md)):

```
reip/
  sources/         # per-portal config + source registry
  scrapers/        # fetch logic (httpx / Playwright)
  parsers/         # pure source-specific extraction
  normalize/       # RawListing -> canonical Listing
  filter/          # hard-constraint filtering
  dedup/           # duplicate detection
  scoring/         # scoring engine + sub-scores
  storage/         # persistence abstraction
  notify/          # notification channels
  observability/   # logging, metrics
  config/          # settings, weights, filters
tests/
  fixtures/        # saved source responses per portal
  ...
docs/              # this documentation repository
```

Package structure should match [Component Responsibilities](../02_Architecture/Component_Responsibilities.md).

---

## Naming conventions

| Thing | Convention | Example |
|-------|-----------|---------|
| Modules/packages | `snake_case` | `dedup`, `price_scoring` |
| Classes | `PascalCase` | `Listing`, `OtodomParser` |
| Functions/vars | `snake_case` | `normalize_listing` |
| Constants | `UPPER_SNAKE` | `DEFAULT_WEIGHTS` |
| Source modules | portal name | `otodom.py`, `olx.py` |
| Fixtures | `<source>_<case>.<ext>` | `otodom_listing.json` |
| Tests | `test_<unit>.py` | `test_normalizer.py` |

---

## Documentation repository standards

This repo (docs) follows strict conventions so it stays a reliable source of truth:

- **Numbered domains** (`01_`…`12_`) for stable ordering.
- Every page has: intro, body (with tables/diagrams), **Related documents**, and a **TODO** section.
- **Status legend** (✅ 🚧 📋 💡) used honestly.
- **Cross-links** are relative and must resolve.
- **Mermaid** for diagrams; keep node names aligned with [Component Responsibilities](../02_Architecture/Component_Responsibilities.md) terminology.
- **Link, don't duplicate** — reference other pages instead of repeating.

See [Documentation Prompts](../08_AI_Prompts/Documentation_Prompts.md).

---

## File & module rules

- One primary responsibility per module (mirrors component boundaries).
- Parsers are **pure** (no I/O) so they're fixture-testable.
- Storage access only through the storage abstraction (enables PostgreSQL migration, ADR-003).
- Config, not constants (ADR-007).

---

## Git conventions

| Aspect | Convention |
|--------|-----------|
| Branches | `feature/<slug>`, `fix/<slug>`, `docs/<slug>` |
| Commits | imperative, concise (e.g., "add OLX parser fixtures") |
| PRs | small, focused, reference the backlog/debt item |
| Main | protected; CI gates ([CI/CD](../11_Operations/CI_CD.md)) |

Details in [Contribution Guide](Contribution_Guide.md).

---

## Configuration & secrets

- Config files versioned; environment-specific values separated ([Deployment](../11_Operations/Deployment.md)).
- Secrets never committed — `.env`/secret manager only (TD-08, [Local Setup](Local_Setup.md)).

---

## Definition of "done" (repo-wide)

- [ ] Code follows [Coding Standards](Coding_Standards.md).
- [ ] Tests added/updated ([Testing Standards](Testing_Standards.md)).
- [ ] Docs updated (contracts/ADRs/debt).
- [ ] No secrets committed.
- [ ] CI green.

---

## Related documents

- [Coding Standards](Coding_Standards.md)
- [Testing Standards](Testing_Standards.md)
- [Contribution Guide](Contribution_Guide.md)
- [Component Responsibilities](../02_Architecture/Component_Responsibilities.md)

> **TODO:** Reconcile this layout with the real code repository and adjust once it exists.
