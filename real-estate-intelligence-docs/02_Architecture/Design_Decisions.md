# Design Decisions

Architecture Decision Records (ADRs) capturing significant choices, their context, and trade-offs. New decisions append here. Format: **Context → Decision → Consequences → Status**.

---

## ADR-001 — Pipeline architecture over monolith

- **Status:** ✅ Accepted
- **Context:** Multiple sources with different structures feed shared downstream logic. A tangled monolith would make one source's changes ripple everywhere.
- **Decision:** Adopt a staged pipeline with strict single-responsibility components communicating via the canonical model. See [Component Responsibilities](Component_Responsibilities.md).
- **Consequences:** (+) source isolation, testability, extensibility. (−) more boilerplate, more inter-stage plumbing.

## ADR-002 — Canonical listing model as the integration contract

- **Status:** ✅ Accepted
- **Context:** Each portal exposes different fields, units, and enums.
- **Decision:** Define one canonical `Listing` schema; all sources normalize into it before any shared logic runs. See [Listing Model](../03_Data_Model/Listing_Model.md).
- **Consequences:** (+) downstream code is source-agnostic. (−) normalization complexity concentrated in one place; schema changes are high-impact and must be versioned.

## ADR-003 — SQLite now, PostgreSQL later

- **Status:** ✅ Accepted (with planned migration)
- **Context:** Early stage, single host, moderate volume. Want zero-ops persistence to move fast.
- **Decision:** Start on SQLite; design the storage layer behind an abstraction so migration to PostgreSQL is low-risk. See [Database Schema](../03_Data_Model/Database_Schema.md).
- **Consequences:** (+) simple local dev, no server. (−) limited concurrency, weaker geo/JSON support; migration work deferred as [Technical Debt](Technical_Debt.md).

## ADR-004 — Playwright for JS-heavy sources, httpx for the rest

- **Status:** ✅ Accepted
- **Context:** Some portals render listings client-side or gate content behind JS/anti-bot; others serve static HTML or JSON.
- **Decision:** Use a lightweight `httpx`/HTML path by default and escalate to Playwright only when needed, per source. See [Playwright Strategy](../05_Scraping_Strategy/Playwright_Strategy.md).
- **Consequences:** (+) fast/cheap where possible, robust where required. (−) two fetch paths to maintain; Playwright adds runtime weight.

## ADR-005 — Precision-first deduplication

- **Status:** ✅ Accepted
- **Context:** Merging two *different* apartments (false positive) is worse than missing a duplicate (false negative) — it hides a real option.
- **Decision:** Tune the deduplicator to favor precision; use conservative thresholds and multi-signal agreement. See [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md).
- **Consequences:** (+) user trust preserved. (−) some duplicates slip through; accepted trade-off.

## ADR-006 — Explainable, rule-based scoring before ML

- **Status:** ✅ Accepted
- **Context:** Users must trust and tune the ranking; cold-start data is insufficient for ML.
- **Decision:** Implement transparent, weighted rule-based scoring first; treat ML as a later augmentation. See [Current Scoring](../06_Scoring/Current_Scoring.md), [Machine Learning](../10_Future_Features/Machine_Learning.md).
- **Consequences:** (+) explainable, tunable, no training data needed. (−) manual weight tuning; less adaptive than learned models.

## ADR-007 — Config-driven behavior

- **Status:** ✅ Accepted
- **Context:** Thresholds, weights, sources, and preferences change frequently.
- **Decision:** Externalize all such behavior into configuration; no magic constants in code.
- **Consequences:** (+) tune without redeploying logic; testable. (−) config surface must be validated and documented.

## ADR-008 — Fail-soft per source, fail-loud per pipeline

- **Status:** ✅ Accepted
- **Context:** One flaky portal should not sink an entire run, but silent data loss is unacceptable.
- **Decision:** Isolate source failures (skip + alert); escalate systemic failures (storage, config). See [Reliability Patterns](../05_Scraping_Strategy/Reliability_Patterns.md).
- **Consequences:** (+) resilience + visibility. (−) requires disciplined error typing and alerting.

## ADR-009 — Incremental ingestion with change detection

- **Status:** ✅ Accepted
- **Context:** Freshness matters more than reprocessing everything each run.
- **Decision:** Upsert by stable source ID; detect and record material changes (price/status). See [Data Flow](Data_Flow.md).
- **Consequences:** (+) efficient, enables price history. (−) depends on stable source IDs, which some portals rotate.

## ADR-010 — Documentation-first repository

- **Status:** ✅ Accepted
- **Context:** AI-assisted development benefits enormously from authoritative context.
- **Decision:** Maintain this docs repo as the source of truth; write specs before/with code. See [README](../README.md), [08_AI_Prompts](../08_AI_Prompts/Copilot_Prompts.md).
- **Consequences:** (+) consistent AI output, faster onboarding. (−) docs must be maintained or they rot.

---

## Decision log summary

```mermaid
flowchart LR
    A001[Pipeline] --> A002[Canonical model]
    A002 --> A003[SQLite→Postgres]
    A002 --> A005[Precision dedup]
    A002 --> A006[Rule scoring]
    A007[Config-driven] --> A008[Fail-soft]
    A009[Incremental] --> A003
    A010[Docs-first] -.governs.-> A001
```

---

## Related documents

- [Component Responsibilities](Component_Responsibilities.md)
- [Technical Debt](Technical_Debt.md)

> **TODO:** Add ADR-011+ for choice of notification channel abstraction and geocoding provider once decided.
