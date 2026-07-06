# 00 — AI Working Rules

> **Official engineering guideline.** Mandatory working principles for all AI assistants (GitHub Copilot, ChatGPT, Claude, Cursor, and any future agent) contributing to the Real Estate Intelligence Platform (REIP).
>
> **Status:** Living document · Last updated: 2026-07-05
> **Companion documents:** [00_MASTER_CONTEXT.md](00_MASTER_CONTEXT.md) (single source of truth) · [README](README.md) · [Design Decisions / ADRs](02_Architecture/Design_Decisions.md) · [Coding Standards](12_Developer_Guide/Coding_Standards.md)

---

## Table of contents

1. [Purpose](#purpose)
2. [Project Mission](#project-mission)
3. [Core Engineering Principles](#core-engineering-principles)
4. [Architectural Rules](#architectural-rules)
5. [Configuration Rules](#configuration-rules)
6. [Scraping Rules](#scraping-rules)
7. [Parser Design Rules](#parser-design-rules)
8. [Data Quality Rules](#data-quality-rules)
9. [Scoring Rules](#scoring-rules)
10. [Storage Rules](#storage-rules)
11. [Testing Rules](#testing-rules)
12. [Documentation Rules](#documentation-rules)
13. [Logging and Observability](#logging-and-observability)
14. [AI Coding Standards](#ai-coding-standards)
15. [Future Architecture Direction](#future-architecture-direction)
16. [Anti-Patterns to Avoid](#anti-patterns-to-avoid)
17. [Definition of Good Contribution](#definition-of-good-contribution)
18. [Final Directive for Future AI Assistants](#final-directive-for-future-ai-assistants)

---

## Purpose

This document exists to guarantee the **consistency, maintainability, reliability, and long-term architectural integrity** of REIP as it evolves — especially when much of the development is performed by AI assistants that lack persistent memory of prior decisions.

An AI assistant is powerful but stateless. Without a firm set of rules, successive AI-driven changes tend to drift: they duplicate logic, hardcode values, blur module boundaries, and quietly accumulate technical debt. This guideline is the guardrail that prevents that drift.

**These rules are mandatory.** Every AI assistant **must read, understand, and follow** this document — together with [00_MASTER_CONTEXT.md](00_MASTER_CONTEXT.md) — **before**:

- proposing architectural changes,
- creating new code,
- refactoring existing modules, or
- adding new features.

If a requested change would violate a rule here, the assistant must **stop and flag the conflict** rather than proceed. When code and these rules disagree, these rules and the documented architecture win; reconcile the code, or update the documentation with an explicit rationale (a new ADR in [Design Decisions](02_Architecture/Design_Decisions.md)).

---

## Project Mission

> REIP is a **Real Estate Intelligence Platform** that collects apartment listings from multiple sources (Otodom, OLX, Morizon, Gratka, Adresowo) and helps identify **attractive buying opportunities** — initially in Warsaw — through automated **scoring, filtering, ranking, deduplication, and analytics**.

It is **not** a simple scraper. The value lies in turning a noisy, fragmented, duplicate-ridden market into a single, ranked, **explainable** stream of opportunities the user can trust. Every rule in this document serves that mission. See [00_MASTER_CONTEXT.md](00_MASTER_CONTEXT.md) and [Vision](01_Project_Vision/Vision.md).

---

## Core Engineering Principles

These seven principles are the lens for every decision. When principles conflict, resolve them in the order given by the [Final Directive](#final-directive-for-future-ai-assistants).

- **Simplicity.** Prefer the simplest solution that fully solves the problem. Fewer moving parts, less cleverness, no speculative abstraction. Simple code is easier to test, debug, and hand off to the next AI assistant.
- **Modularity.** Build small, focused components with a single responsibility and clear contracts. Modules communicate through well-defined interfaces (the canonical `Listing` model), never by reaching into each other's internals.
- **Maintainability.** Optimize for the reader, not the writer. Clear names, consistent structure, documented decisions. Code is read far more often than it is written.
- **Reliability.** The system must survive flaky networks, changing markup, and hostile portals without crashing or corrupting data. Fail soft per source, fail loud per pipeline.
- **Transparency.** No hidden behavior. Scores are explainable, merges are auditable, failures are visible. Users and developers can always understand *why* the system did what it did.
- **Testability.** Design so that logic can be tested in isolation without network or database. Pure functions, injected configuration, fixture-based tests.
- **Scalability.** Design so growth — more sources, more cities, more data — is additive and configuration-driven, not a rewrite. Scale linearly in effort and cost.

---

## Architectural Rules

The architecture is a **modular pipeline**: `Scraping → Parsing → Normalization → Filtering → Deduplication → Scoring → Storage → Notifications`. See [System Overview](02_Architecture/System_Overview.md) and [Component Responsibilities](02_Architecture/Component_Responsibilities.md). The following rules are **mandatory**.

- **Do not create large monolithic modules.** Each module has one responsibility. If a file grows to cover multiple concerns, split it.
- **Keep parsing logic separated by source.** One parser module per portal. A change to Otodom parsing must never touch OLX parsing.
- **Keep business logic isolated from scraping logic.** Fetching bytes and interpreting them are different concerns. Scrapers know nothing about scoring or filtering.
- **Keep storage logic separated from processing logic.** All persistence goes through the storage abstraction. Processing components never issue raw SQL or know the database engine.
- **Keep scoring logic independent from data collection.** The scorer operates on canonical `Listing` objects and configuration; it neither scrapes nor parses.
- **New features must integrate into the existing architecture.** Extend the pipeline through its defined boundaries; do not bolt on parallel structures that bypass the canonical model.
- **Prefer extension over rewriting.** Add a new source, sub-score, or filter by plugging into existing extension points. Rewrites require an ADR justifying why extension is insufficient.

**Boundary map (respect these seams):**

```mermaid
flowchart LR
    SCR[Scraping] --> PAR[Parsing]
    PAR --> NRM[Normalization]
    NRM --> FLT[Filtering]
    FLT --> DED[Deduplication]
    DED --> SCO[Scoring]
    SCO --> STO[Storage]
    STO --> NOT[Notifications]
    classDef seam stroke-dasharray: 5 5;
```

> ✅ **Good:** add `parsers/adresowo.py` implementing the shared parser contract.
> ❌ **Bad:** add scraping + parsing + scoring for a new source inside one 800-line file.

---

## Configuration Rules

REIP is **configuration-driven** (ADR-007). Behavior changes without code changes wherever reasonable. See [Filtering Model](03_Data_Model/Filtering_Model.md), [Current Scoring](06_Scoring/Current_Scoring.md).

- **No hardcoded values.** No magic numbers or literals embedded in logic.
- **All thresholds configurable.** Notify thresholds, dedup similarity cut-offs, plausibility ranges, retry counts — all live in config.
- **All URLs configurable.** Source base URLs and search parameters come from configuration, never string literals in code.
- **All scoring parameters configurable.** Feature weights, decay distances, baselines — externalized so the user can tune without a redeploy.
- **Environment-driven configuration.** Secrets and environment-specific values (tokens, DB credentials) come from environment variables / a secret manager, never from code or committed files.

> ✅ **Good:**
> ```python
> if score >= config.scoring.notify_threshold:
>     notifier.send(listing)
> ```
> ❌ **Bad:**
> ```python
> if score >= 0.75:   # magic number
>     notifier.send(listing)
> ```

**Never commit secrets.** Tokens and credentials belong in `.env` (git-ignored) or a secret manager. See [Local Setup](12_Developer_Guide/Local_Setup.md).

---

## Scraping Rules

Scraping must be **resilient and polite** — resilience, not circumvention. See [Scraping Principles](05_Scraping_Strategy/Scraping_Principles.md), [Robots and Ethics](05_Scraping_Strategy/Robots_and_Ethics.md), [Anti-Bot Strategies](05_Scraping_Strategy/Anti_Bot_Strategies.md), [Reliability Patterns](05_Scraping_Strategy/Reliability_Patterns.md).

**Required:**
- **Rate limiting.** Conservative per-source request rates with jitter and low per-host concurrency.
- **Retry mechanisms.** Bounded retries with exponential backoff on transient errors; circuit breaker per source.
- **Defensive programming.** Assume every response can be missing, malformed, or blocked. Never trust structure blindly.
- **robots.txt awareness.** Honor `robots.txt` and site terms for the paths accessed.
- **Polite scraping practices.** Honest User-Agent, caching to avoid re-fetching, off-peak bias, minimal data collection.

**Forbidden:**
- **Aggressive scraping.** No high-volume hammering that could degrade a site.
- **Unnecessary concurrent requests.** No parallelism beyond what politeness allows.
- **Brittle HTML selectors when stable alternatives exist.** Prefer embedded structured data (e.g., JSON payloads) over fragile deep CSS/XPath chains.
- **Circumventing hard controls.** No CAPTCHA-solving, no authentication/paywall bypass. A CAPTCHA is a stop sign.

> ✅ **Good:** extract Otodom listings from the embedded `__NEXT_DATA__` JSON.
> ❌ **Bad:** `soup.select("div > div > div:nth-child(4) > span")` when a stable data attribute or JSON field exists.

---

## Parser Design Rules

Parsers convert one source's raw page into a source-native `RawListing`. They are the most drift-prone part of the system, so discipline here is critical. See [Component Responsibilities](02_Architecture/Component_Responsibilities.md), [04_Sources](04_Sources/Otodom.md).

- **One parser per source.** Never share a parser across portals. Isolation prevents cross-source breakage.
- **Isolated source-specific logic.** All of a source's quirks (enum spellings, field locations, formats) stay inside its parser module.
- **Normalized output structure.** Parsers emit a consistent shape that the normalizer maps to the canonical `Listing`; downstream code never sees source-specific fields.
- **Robust error handling.** A malformed field yields `None` (for optional data) or a typed error (for required data) — never a crash of the whole batch and never a silent fabrication.
- **Pure and deterministic.** Parsers perform **no network or database I/O**, so they are fully testable against saved fixtures. This is a hard requirement — it enables the fixture tests that catch markup drift (TD-03).

> ✅ **Good:** `parse(raw_html) -> RawListing` with no side effects, covered by `tests/fixtures/otodom_listing.json`.
> ❌ **Bad:** a parser that fetches an extra page mid-parse, or one shared `parse_any(source, html)` mega-function.

---

## Data Quality Rules

**Data quality is more important than collecting more data.** A smaller, clean, trustworthy dataset beats a larger, noisy one — bad data poisons scoring, dedup, and notifications. See [Data Quality](07_Data_Engineering/Data_Quality.md).

- **Validation.** Validate every record at the normalizer boundary. Invalid records are **quarantined** with their raw payload and error — never silently dropped, never fabricated.
- **Normalization.** Standardize units (PLN integer, m² float), enums (via lookup tables), features (controlled vocabulary), and locations (geocoding with a confidence level).
- **Duplicate detection.** Run every listing through deduplication; assign a shared `canonical_id` to the same physical apartment. Deduplication is **precision-first** — never merge two different apartments to gain recall (ADR-005).
- **Missing-value handling.** Tolerate missing optional fields (store `None`); quarantine missing required fields; when geo is missing, degrade gracefully (store address, lower `geo_confidence`, downweight geo).

Also required: **drift detection** — alert on field-null-rate spikes (likely parser break) and per-source volume drops (likely block or markup change).

> **Principle:** *When choosing between "collect more listings" and "collect cleaner listings," always choose cleaner.*

---

## Scoring Rules

Scoring must be **explainable and transparent** (ADR-006). Users act on rankings only if they trust them. See [Current Scoring](06_Scoring/Current_Scoring.md), [Scoring Model](03_Data_Model/Scoring_Model.md), [Explainability](06_Scoring/Explainability.md).

**Required:**
- **Explainable scoring.** Every score produces a breakdown: weights, per-feature sub-scores, contributions, and human-readable reasons.
- **Transparent calculations.** The formula is a documented weighted aggregation; anyone can reproduce a score from the listing + versioned config.
- **Configurable weights.** All feature weights and scoring parameters come from configuration.

**Forbidden:**
- **Magic numbers.** No embedded weights, thresholds, or coefficients in scoring code.
- **Hidden scoring logic.** No opaque adjustments a user or developer can't see and explain. Even future ML must expose attributions (SHAP) mapped to the reason vocabulary.

> ✅ **Good:** `contribution = config.weights[feature] * subscore(listing, config)` with a stored reason like *"12% below Mokotów median price/m²."*
> ❌ **Bad:** `score += 0.13  # boost nice ones` — a magic number with hidden intent.

---

## Storage Rules

The storage layer must protect the platform's most valuable, hard-to-recreate asset: its accumulated data (especially price history). See [Database Schema](03_Data_Model/Database_Schema.md), [Backup Strategy](11_Operations/Backup_Strategy.md).

- **Schema evolution support.** The canonical model will change; the schema must evolve without data loss. Version it (TD-06).
- **Migrations.** All schema changes ship as reversible/additive migrations. No manual, undocumented DDL.
- **Unique identifiers.** Stable identity via `id`, `canonical_id`, and `(source, source_id)`; upserts are idempotent and keyed by these.
- **Auditability of data changes.** Preserve history — price changes append to `price_history`; `first_seen_at`/`last_seen_at` track lifecycle; run metadata records what each run did. Never destructively overwrite historical data that analytics may need.

All access goes **through the storage abstraction** so the planned SQLite → PostgreSQL migration (TD-01) touches one layer, not the whole codebase.

> ❌ **Bad:** a scoring module importing the DB driver and running `DELETE FROM listings ...`.
> ✅ **Good:** `storage.upsert(listing)` and `storage.append_price(listing_id, price)`.

---

## Testing Rules

Tests are the safety net that lets AI assistants change the system confidently. See [Testing Standards](12_Developer_Guide/Testing_Standards.md), [Testing Prompts](08_AI_Prompts/Testing_Prompts.md).

- **Tests for every parser.** Fixture-based tests per source assert every canonical field and a missing-field case. These are the early-warning system for markup drift (TD-03).
- **Tests for scoring changes.** Any change to scoring logic or weights requires tests: sub-scores in `[0,1]`, aggregate matches a worked example, boundary/edge cases, breakdown present.
- **Tests for critical business logic.** Deduplication (including the "same building, different flat" negative case), filtering boundaries, and normalization edge cases must be covered.

**Every code change must be evaluated for testing impact.** If a change touches logic, it either adds/updates tests or explicitly justifies why none are needed. "It works when I run it" is not sufficient.

- Unit/CI tests must **not** hit the live network (flaky and impolite). Parsers are pure; use fixtures.

---

## Documentation Rules

**Documentation is part of the implementation, not an afterthought** (ADR-010). A change is not "done" until the docs reflect it. See [Documentation Prompts](08_AI_Prompts/Documentation_Prompts.md), [Repository Standards](12_Developer_Guide/Repository_Standards.md).

Whenever the architecture changes, you **must**:

- **Update the [README](README.md)** if the high-level structure, capabilities, or navigation change.
- **Update [00_MASTER_CONTEXT.md](00_MASTER_CONTEXT.md)** — keep Current State, Known Limitations, Technical Debt, and any affected section accurate.
- **Update the architecture documents** in [02_Architecture](02_Architecture/System_Overview.md) — contracts, diagrams, and a new ADR in [Design Decisions](02_Architecture/Design_Decisions.md) for significant decisions.

Also: keep cross-links valid, use the status legend (✅ 🚧 📋 💡) honestly, and **link rather than duplicate**. If code and docs disagree, resolve it — don't leave drift.

---

## Logging and Observability

If a failure isn't visible, it will hurt the user silently. Observability is mandatory. See [Logging](07_Data_Engineering/Logging.md), [Observability](07_Data_Engineering/Observability.md), [Monitoring](07_Data_Engineering/Monitoring.md).

- **Structured logging.** Emit key-value/JSON events with `run_id`, `source`, `stage`, and `event` — queryable and correlatable, not free-text prose.
- **Meaningful error messages.** An error log must say what happened and what to check. Include context (which source, which listing, which run).
- **Traceable failures.** Thread `run_id` through every stage so any run — or any single listing — can be reconstructed end to end.

**Avoid silent failures.** Never `except: pass`. Never swallow an exception without logging and either recovering (fail-soft per source) or escalating (fail-loud per pipeline). No secrets or PII in logs.

> ❌ **Bad:** `try: parse(x) \n except: pass`
> ✅ **Good:** log a `WARNING` with `run_id`, `source`, `error_type`, then skip the listing and continue.

---

## AI Coding Standards

Before making **any** change, an AI assistant must follow this sequence:

1. **Understand the current architecture.** Read [00_MASTER_CONTEXT.md](00_MASTER_CONTEXT.md) and the relevant deep-dive docs. Know where the change belongs in the pipeline.
2. **Analyze existing modules.** Inspect the components you will touch and their contracts ([Component Responsibilities](02_Architecture/Component_Responsibilities.md)). Understand before editing.
3. **Reuse existing components whenever possible.** Use the canonical model, the storage abstraction, the config system, existing sub-score/filter/parser patterns. Don't reinvent what exists.
4. **Avoid duplicate functionality.** Search for existing helpers before writing new ones. Duplication is a primary source of long-term rot.
5. **Maintain backward compatibility if practical.** Don't break public contracts, schemas, or config keys without a migration and a documented reason.

Additional standards:
- Make **small, reversible changes** with meaningful tests over large speculative refactors.
- Keep changes within their pipeline boundary; don't blur seams.
- When unsure whether a change fits the architecture, **stop and flag it** rather than guessing.

---

## Future Architecture Direction

Design today's changes so they don't block tomorrow's direction. Long-term goals (see [10_Future_Features](10_Future_Features/Streamlit_Dashboard.md), [11_Operations](11_Operations/Deployment.md)):

- **Service-oriented design.** Evolve the modular pipeline toward independently deployable services where it adds value.
- **Dashboard integration.** A [Streamlit dashboard](10_Future_Features/Streamlit_Dashboard.md) to browse, rank, and tune preferences.
- **Analytics layer.** [Market analytics](10_Future_Features/Market_Analytics.md) — district trends, days-on-market, over/under-pricing.
- **Recommendation engine.** [Learn preferences](10_Future_Features/Recommendation_Engine.md) from user feedback.
- **Cloud deployment.** [Azure](10_Future_Features/Azure_Deployment.md) — managed compute, PostgreSQL, Key Vault.
- **CI/CD.** [Automated](11_Operations/CI_CD.md) lint, test, build, deploy, plus docs checks.
- **Docker.** [Reproducible containers](11_Operations/Docker_Strategy.md), including Playwright.
- **Airflow orchestration.** [DAG-based](10_Future_Features/Airflow_Orchestration.md) scheduling with retries and backfills.
- **Azure integration.** Cloud-native logging, metrics, secrets, and storage.

Every change should be compatible with these directions — e.g., always use the storage abstraction (enables PostgreSQL/Azure), keep parsers pure (enables containerized workers), and stay config-driven (enables orchestration).

---

## Anti-Patterns to Avoid

These are explicitly forbidden. If you find them, prefer fixing them (with tests) over extending them.

- **Giant utility files.** A `utils.py` / `helpers.py` grab-bag that accumulates unrelated logic. Put logic where it belongs.
- **Duplicated logic.** The same parsing, normalization, or scoring logic copied across modules. Extract and reuse.
- **Hardcoded business rules.** Budgets, weights, thresholds, or district lists embedded in code instead of config.
- **Direct database access from unrelated modules.** A parser or scorer importing the DB driver. Only the storage layer touches persistence.
- **Mixing scraping, parsing, scoring, and storage in one file.** The cardinal sin — it destroys modularity, testability, and source isolation.

> ❌ **Anti-pattern example:**
> ```python
> # otodom_everything.py
> def do_otodom():
>     html = requests.get("https://otodom.pl/...")   # scraping + hardcoded URL
>     price = int(html.split("price")[1][:6])          # brittle parsing
>     score = price * 0.0001 + 3                        # magic-number scoring
>     sqlite3.connect("db").execute("INSERT ...")       # direct DB access
> ```
> This violates architecture, configuration, scraping, parser, scoring, and storage rules simultaneously. Never write this.

---

## Definition of Good Contribution

A contribution is considered **successful** when it:

- **Solves a real problem** — addresses an actual need, bug, or roadmap item, not speculative gold-plating.
- **Improves reliability** — the system fails less, recovers better, or surfaces problems sooner.
- **Improves maintainability** — the code is clearer, better structured, or easier to change than before.
- **Preserves architectural consistency** — respects module boundaries, the canonical model, and the pipeline seams.
- **Includes documentation updates** — README / MASTER_CONTEXT / architecture docs reflect the change.
- **Does not increase technical debt** — and ideally reduces it (see [Technical Debt](02_Architecture/Technical_Debt.md)). Any unavoidable new debt is documented with a rationale.

**Contribution checklist:**

- [ ] Fits an existing pipeline boundary; no blurred seams.
- [ ] Config-driven; no hardcoded values or secrets.
- [ ] Parsers pure and source-isolated (if touched).
- [ ] Tests added/updated for parsers, scoring, or critical logic.
- [ ] Data quality and reliability preserved or improved.
- [ ] Structured logging; no silent failures.
- [ ] Docs updated (README / MASTER_CONTEXT / architecture / ADR).
- [ ] Reused existing components; no duplication.

---

## Final Directive for Future AI Assistants

When in doubt, **prioritize the following, in this exact order, over adding new features**:

1. **Data quality** — clean, validated, trustworthy data above all.
2. **Reliability** — the system must not crash or corrupt data.
3. **Maintainability** — leave the codebase clearer than you found it.
4. **Testability** — changes must be verifiable in isolation.
5. **Simplicity** — the simplest solution that works.

> A new feature that compromises data quality, reliability, maintainability, testability, or simplicity is **not** worth it. Decline or redesign it.
>
> When these five and a feature request conflict, **the five win.** Preserve the platform's integrity first; add capability second.

This is the guiding rule of REIP development. Follow it, and the platform stays healthy no matter how many different AI assistants contribute over its lifetime.

---

## Living document

This is a **living document**. Update it when engineering practices, principles, or architectural direction change — and record significant decisions as ADRs in [Design Decisions](02_Architecture/Design_Decisions.md). Keep it consistent with [00_MASTER_CONTEXT.md](00_MASTER_CONTEXT.md).

> **TODO:** Once the code repository is linked, add automated enforcement where possible (linters for hardcoded values/secrets, import-boundary checks between modules, coverage gates) so these rules are checked in CI, not just by convention.
