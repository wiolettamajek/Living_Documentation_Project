# 00 — Project Evolution Log

> **Official project evolution journal and decision history** for the Real Estate Intelligence Platform (REIP).
>
> This is the project's long-term memory: architectural decisions, major changes, business-requirement evolution, and lessons learned — preserved so that any human or AI assistant can understand *how* and *why* the project arrived at its current state.
>
> **Status:** Living document · Maintained continuously · Last updated: 2026-07-05
> **Companion documents:** [00_MASTER_CONTEXT.md](00_MASTER_CONTEXT.md) (single source of truth) · [00_AI_WORKING_RULES.md](00_AI_WORKING_RULES.md) (working rules) · [README](README.md) · [Design Decisions / ADRs](02_Architecture/Design_Decisions.md) · [Technical Debt](02_Architecture/Technical_Debt.md)

---

## Table of contents

1. [Purpose](#purpose)
2. [How To Use This Document](#how-to-use-this-document)
3. [Project Timeline](#project-timeline)
4. [Architecture Decision Records (ADR)](#architecture-decision-records-adr)
5. [Change Log](#change-log)
6. [Business Evolution](#business-evolution)
7. [Technical Debt Registry](#technical-debt-registry)
8. [Lessons Learned](#lessons-learned)
9. [Future Milestones](#future-milestones)
10. [AI Development Memory](#ai-development-memory)
11. [Definition Of Good Evolution](#definition-of-good-evolution)

---

## Purpose

This evolution log exists to preserve the **history and reasoning** of the project. Code shows *what* the system does today; this document explains *why* it became that way. Without it, hard-won context is lost every time a developer moves on or an AI assistant starts a fresh, stateless session.

Specifically, this log:

- **Preserves project history** — the chronological story of how REIP grew from a manual chore into an intelligence platform.
- **Records architectural decisions** — the trade-offs behind each major choice, so they are not silently re-litigated or accidentally reversed.
- **Tracks business-requirement evolution** — how the scope expanded from "search apartments" toward analytics and recommendations.
- **Captures lessons learned** — mistakes and insights, so the same errors are not repeated.

**Why architectural decisions must be documented and preserved:**

- **Decisions have context that expires from memory.** A choice that looks odd today often made perfect sense given past constraints. The recorded context prevents misguided "fixes."
- **AI assistants are stateless.** Each session starts blank. This log is how an AI reconstructs institutional memory before acting (per [00_AI_WORKING_RULES.md](00_AI_WORKING_RULES.md)).
- **It prevents thrashing.** Documented alternatives stop the team from re-evaluating the same rejected options repeatedly.
- **It enables safe change.** You can only responsibly reverse a decision if you understand why it was made. Recorded consequences and next steps make reversal deliberate, not accidental.

> **Principle:** *A decision that isn't written down didn't really happen — it will be forgotten, misunderstood, or undone.*

---

## How To Use This Document

This is a **living document**. Developers and AI assistants are expected to **append to it as the project evolves** — it grows for the entire lifetime of REIP. It is append-mostly: correct errors, but do not erase history. Superseded decisions are marked `Superseded`, not deleted.

### How to update the log

1. **Add, don't overwrite.** New information becomes a new ADR, a new changelog row, or a new lessons-learned entry. History is preserved.
2. **Add an ADR** for any significant or hard-to-reverse decision. Use the [ADR template](#adr-template) and take the next sequential ADR number. Keep it consistent with [Design Decisions](02_Architecture/Design_Decisions.md).
3. **Add a Change Log row** for any notable change (feature, schema, config, dependency, doc-structure change).
4. **Update the Technical Debt Registry** when debt is introduced (with rationale), reprioritized, or resolved.
5. **Record a Lesson Learned** whenever something breaks, surprises you, or teaches something reusable.
6. **Update the [AI Development Memory](#ai-development-memory)** with durable decisions, assumptions, and constraints future AI sessions must know.
7. **Keep it consistent** with [00_MASTER_CONTEXT.md](00_MASTER_CONTEXT.md) — if this log records a change, MASTER_CONTEXT's Current State / Technical Debt should reflect it too.

### When to add a new entry

Add an entry whenever a **material change** happens. Examples:

- **New source integration** (e.g., adding a portal) → ADR + changelog + lesson.
- **Architecture change** (new pipeline stage, changed module boundary) → ADR + changelog + MASTER_CONTEXT update.
- **Database schema change** (new table/column, migration) → ADR (if significant) + changelog + schema-doc update.
- **New scoring model** (weights change, new sub-score, ML introduction) → ADR + changelog + lesson.
- **Dashboard implementation** (Streamlit UI) → changelog + business-evolution note.
- **Cloud migration** (Azure, PostgreSQL, containerization, orchestration) → ADR + changelog + milestone update.

> **Rule of thumb:** if a future developer or AI would ask *"why is it like this?"*, write the answer here **now**.

---

## Project Timeline

An expandable chronological record of the project's phases. New phases are appended as the project evolves.

### Phase 0 – Idea

**Status:** ✅ Complete (origin)

**Original motivation.** Searching for an apartment in Warsaw manually was **time-consuming, repetitive, and error-prone**. The same listings appear across multiple portals (Otodom, OLX, Morizon, Gratka, Adresowo), often duplicated, with inconsistent details. A buyer had to visit several sites daily, mentally deduplicate, and judge value by gut feel — and good listings disappeared within hours.

**The insight.** This is a data problem, not a browsing problem. Discovery and ranking can be automated.

**Goal:** **automate apartment discovery and ranking** — collect listings from all relevant sources, remove duplicates, and surface the most attractive opportunities automatically, so the human spends time only on genuinely promising apartments.

---

### Phase 1 – Initial Scraper

**Status:** ✅ Complete

**What was built.**
- **First scraping solution** — a single script that fetched listings from **one source** and extracted core fields (price, area, rooms, location, URL).
- **Single source** — deliberately narrow, to prove the concept before generalizing.
- **Basic filtering** — simple hard filters (max price, min rooms, target districts) to cut obvious noise.

**Why start here.** Prove that reliable extraction was feasible and that automated filtering saved real time, before investing in multi-source complexity.

**Early lessons.** HTML structure is fragile; a small markup change broke extraction. Even one source produced duplicates and messy data — foreshadowing the need for normalization and deduplication.

---

### Phase 2 – Multi-Source Platform

**Status:** ✅ Complete

**What was built.** Extended collection to **five Polish portals**, each with its own parser:

- **Otodom** — largest inventory; JS-heavy, best handled with a browser engine (Playwright) and its embedded structured data.
- **OLX** — high volume, many private sellers; lighter HTML/JSON, but noisier data and more duplicates.
- **Morizon** — solid agency inventory; conventional HTML parsing.
- **Gratka** — additional coverage and overlap useful for cross-source dedup.
- **Adresowo** — Warsaw-relevant coverage complementing the majors.

To keep sources from interfering, the pipeline standardized on a **canonical `Listing` model** and **one parser per source**.

**Key lessons learned.**
- **Sources differ profoundly.** Each has unique field names, enums, formats, and anti-bot behavior; shared parsing was infeasible → **one isolated parser per source**.
- **Duplication is inherent and cross-source.** The same flat appears on several portals → deduplication became a first-class pipeline stage.
- **A canonical contract is essential.** Without one shared model, every downstream component would need per-source logic. The canonical `Listing` decoupled sources from processing.
- **Reliability must be per-source.** One portal blocking or breaking must not stop the others → **fail-soft per source, fail-loud per pipeline**.

---

### Phase 3 – Intelligence Layer

**Status:** ✅ Complete

**What was built.** The layer that turns raw listings into ranked opportunities:

- **Scoring** — a transparent, configurable weighted formula rating each listing on price, location, size, condition, floor, seller, and features.
- **Ranking** — ordering opportunities by score so the best rise to the top; notifications fire above a configurable threshold.
- **Data quality** — validation, normalization (units, enums, features, geocoding), and quarantining of invalid records at the normalizer boundary.
- **Deduplication** — precision-first merging via a blocking key plus multi-signal similarity (area, price, geo, rooms, text, image pHash), assigning a shared `canonical_id`.

**Why this matters.** This phase realizes the mission: REIP stops being "a scraper" and becomes an **intelligence platform** that produces a clean, ranked, explainable stream of opportunities.

**Key lessons.** Explainability builds trust — users act on scores only when they see *why*. Precision beats recall in dedup — wrongly merging two different flats is worse than missing one duplicate.

---

### Future Phases

Placeholders for evolution to come (see [Future Milestones](#future-milestones)):

- **Phase 4 – Productization & Access** *(planned)* — Streamlit dashboard, price-history tracking, richer notifications.
- **Phase 5 – Scale & Cloud** *(planned)* — PostgreSQL migration, Docker, Airflow orchestration, Azure deployment, CI/CD.
- **Phase 6 – Advanced Intelligence** *(planned)* — market analytics, recommendation engine, ML-assisted scoring.
- **Phase 7 – ?** *(to be defined)* — record the next phase here when it emerges.

> **TODO:** Promote a future phase to a numbered section above once work begins, and add the corresponding ADR(s) and changelog entries.

---

## Architecture Decision Records (ADR)

ADRs capture significant, hard-to-reverse decisions with their context and consequences. This mirrors [Design Decisions](02_Architecture/Design_Decisions.md); keep the two in sync. New decisions take the next sequential number and are **never deleted** — only marked `Superseded` when replaced.

### ADR template

```markdown
## ADR-XXX — <short title>
Date:                  <YYYY-MM-DD>
Status:                Proposed | Accepted | Superseded by ADR-YYY | Deprecated
Decision:              <what was decided, in one or two sentences>
Context:               <the situation and forces that made a decision necessary>
Alternatives Considered: <options evaluated and why they were rejected>
Consequences:          <resulting trade-offs, both positive and negative>
Next Steps:            <follow-up actions, migrations, or debt created>
```

---

### ADR-001 — SQLite chosen as storage
- **Date:** 2025 (Phase 1)
- **Status:** Accepted (revisit at scale — see [ADR-003 in Design Decisions](02_Architecture/Design_Decisions.md))
- **Decision:** Use SQLite as the initial persistence layer, behind a storage abstraction.
- **Context:** A single-developer, single-machine project needed durable, queryable storage with zero operational overhead. Data volumes are modest early on.
- **Alternatives Considered:** PostgreSQL (more capable but adds a server to run/maintain — premature); flat files/CSV/JSON (no querying, no integrity); a cloud database (cost and setup unjustified at this stage).
- **Consequences:** ➕ Zero setup, single-file DB, easy backups, fully local. ➖ Weak concurrency, no native types for some fields, will not scale to heavy analytics → recorded as **TD-01**.
- **Next Steps:** Keep all access behind the storage abstraction so the eventual PostgreSQL migration touches one layer. See [Future Milestones](#future-milestones).

### ADR-002 — Modular parser architecture (one parser per source)
- **Date:** 2025 (Phase 2)
- **Status:** Accepted
- **Decision:** Implement a separate, isolated parser module per source, emitting a normalized structure.
- **Context:** Each portal has unique markup, field names, enums, and quirks. Early attempts at shared parsing were fragile and coupled unrelated sources.
- **Alternatives Considered:** A single generic parser with per-source branches (became an unmaintainable tangle); config-only extraction rules (insufficient for JS-heavy, structurally different sites).
- **Consequences:** ➕ Source isolation — a change or breakage in one parser never affects others; parsers are pure and independently testable. ➖ Some boilerplate repeated per source. Ongoing selector maintenance → **TD-03**.
- **Next Steps:** Maintain fixture-based tests per parser as the drift early-warning system.

### ADR-003 — Configuration-first design
- **Date:** 2025 (Phase 2)
- **Status:** Accepted
- **Decision:** Externalize all thresholds, URLs, scoring parameters, and environment values into configuration; no hardcoded business values.
- **Context:** Preferences (budget, districts, weights) and source URLs change often; recompiling/redeploying for each tweak is wasteful and error-prone.
- **Alternatives Considered:** Hardcoded constants (fast but rigid, requires code changes for tuning); a database-backed settings store (over-engineered for current scale).
- **Consequences:** ➕ Behavior changes without code changes; safer, faster tuning; testable with injected config. ➖ Requires config validation and sensible defaults; misconfiguration is a new failure mode.
- **Next Steps:** Add config schema validation on startup. Enforce via lint checks for magic numbers (see [00_AI_WORKING_RULES.md](00_AI_WORKING_RULES.md)).

### ADR-004 — Separate scoring engine
- **Date:** 2025 (Phase 3)
- **Status:** Accepted
- **Decision:** Implement scoring as an independent component operating on canonical `Listing` objects plus configuration, decoupled from collection.
- **Context:** Scoring logic evolves independently of scraping/parsing and must be testable and explainable in isolation.
- **Alternatives Considered:** Scoring inline during parsing (couples unrelated concerns, untestable, breaks source isolation); a black-box ML model first (no explainability, no training data yet).
- **Consequences:** ➕ Scoring can change without touching collection; fully unit-testable; produces an explainable breakdown. ➖ Requires a stable canonical model as its input contract.
- **Next Steps:** Keep weights in config; preserve `score_breakdown`; design so ML can slot in later behind the same interface with attributions.

### ADR-005 — Retry strategy (bounded backoff)
- **Date:** 2025 (Phase 2)
- **Status:** Accepted
- **Decision:** Wrap network operations in bounded retries with exponential backoff and jitter, plus a per-source circuit breaker.
- **Context:** Portals return transient errors (timeouts, 5xx, throttling). A single failure must not abort a run.
- **Alternatives Considered:** No retries (fragile — runs fail on transient blips); unbounded/aggressive retries (impolite, risks IP bans, can hammer a struggling site).
- **Consequences:** ➕ Resilient to transient failures; polite. ➖ Slower failure detection when a source is truly down; needs careful backoff tuning.
- **Next Steps:** Feed retry exhaustion into observability/alerting; make retry counts configurable.

### ADR-006 — Rate limiting strategy
- **Date:** 2025 (Phase 2)
- **Status:** Accepted
- **Decision:** Apply conservative per-source rate limiting with jitter and low per-host concurrency.
- **Context:** Polite scraping is both an ethical and a practical necessity — aggressive request rates risk bans and harm the target sites.
- **Alternatives Considered:** Maximum-speed concurrent scraping (fast but abusive and ban-prone); fixed global rate ignoring per-source tolerance (either too slow overall or too fast for sensitive sources).
- **Consequences:** ➕ Sustainable, low-ban-risk collection; good citizenship. ➖ Longer full-refresh times; requires per-source tuning.
- **Next Steps:** Make per-source rates configurable; monitor block rates and adjust.

### ADR-007 — Scheduler implementation
- **Date:** 2025 (Phase 2→3)
- **Status:** Accepted (interim — see [Future Milestones](#future-milestones))
- **Decision:** Use a lightweight in-app scheduler to run the pipeline on an interval; make runs incremental and idempotent.
- **Context:** Listings appear and vanish quickly; periodic automated runs are required, but full orchestration (Airflow) is premature.
- **Alternatives Considered:** Manual runs (defeats the automation goal); Airflow/managed orchestration now (heavy for a single-node project — deferred as **TD-02**).
- **Consequences:** ➕ Simple, dependency-light automation. ➖ No DAG-level retries, backfills, or distributed scheduling → **TD-02**.
- **Next Steps:** Migrate to Airflow when scale/complexity justifies it (Phase 5).

### ADR-008 — Multi-source architecture via canonical model
- **Date:** 2025 (Phase 2)
- **Status:** Accepted
- **Decision:** Standardize the entire pipeline on a canonical `Listing` model; all components communicate only through it.
- **Context:** Five heterogeneous sources feed shared downstream logic (filter, dedup, score, store). Without a common contract, every stage would need per-source code.
- **Alternatives Considered:** Passing source-specific dicts downstream (couples all stages to every source); a shared superset schema without normalization (leaks source quirks into logic).
- **Consequences:** ➕ Sources are decoupled from processing; adding a source is additive (new parser + normalizer mapping). ➖ The canonical model is a critical contract; changes ripple and need schema versioning → **TD-06**.
- **Next Steps:** Introduce schema versioning for the canonical model and DB.

### ADR-009 — Notification system
- **Date:** 2025 (Phase 3)
- **Status:** Accepted
- **Decision:** Send notifications for listings scoring above a configurable threshold, with alert deduplication to avoid repeats.
- **Context:** The user needs to be told about strong opportunities quickly, without being spammed by re-notifications for already-seen listings.
- **Alternatives Considered:** No notifications (user must poll the dashboard — misses fast-moving listings); notify on every new listing (noisy, erodes trust).
- **Consequences:** ➕ Timely, high-signal alerts. ➖ Basic alert dedup can still misfire on edge cases → **TD-07**; threshold needs tuning.
- **Next Steps:** Strengthen alert dedup keyed on `canonical_id`; support multiple channels.

### ADR-010 — Documentation-first approach
- **Date:** 2025 (ongoing)
- **Status:** Accepted
- **Decision:** Treat documentation as part of the implementation; maintain a markdown knowledge base (this repository) alongside the code.
- **Context:** Much development is AI-assisted and stateless. Durable, structured docs are the only reliable long-term memory across sessions and contributors.
- **Alternatives Considered:** Code-only with sparse comments (context evaporates between sessions); external wiki (drifts from the repo, easily neglected).
- **Consequences:** ➕ New humans and AI assistants onboard fast; decisions are preserved (this very log). ➖ Docs must be kept in sync or they mislead — a maintenance discipline enforced by [00_AI_WORKING_RULES.md](00_AI_WORKING_RULES.md).
- **Next Steps:** Add a docs link-checker/lint in CI once the code repo exists.

> **TODO:** Add ADR-011+ as new significant decisions are made (e.g., PostgreSQL migration, ML scoring, containerization). Never renumber existing ADRs.

---

## Change Log

A structured, reverse-chronological record of notable changes. Add a row for every material change. Use [semantic versioning](https://semver.org/) once the code repo is released; documentation-only milestones use a `docs-vX.Y` tag.

| Date | Version | Author | Description | Impact |
|------|---------|--------|-------------|--------|
| 2026-07-05 | docs-v1.2 | Evolution Log | Added this Project Evolution Log (`00_PROJECT_EVOLUTION_LOG.md`). | Establishes decision history and AI long-term memory. |
| 2026-07-05 | docs-v1.1 | Working Rules | Added `00_AI_WORKING_RULES.md`; linked from README. | Mandatory engineering rules for AI-assisted development. |
| 2026-07-05 | docs-v1.0 | Master Context | Added `00_MASTER_CONTEXT.md` as single source of truth; README updated to point to it. | Canonical onboarding entry point for humans and AI. |
| 2025 | 0.3.0 | Core | Phase 3 — intelligence layer: scoring, ranking, data quality, deduplication. | Platform produces ranked, explainable opportunities. |
| 2025 | 0.2.0 | Core | Phase 2 — multi-source (Otodom, OLX, Morizon, Gratka, Adresowo) on canonical model. | 5-source coverage; per-source parsers; dedup introduced. |
| 2025 | 0.1.0 | Core | Phase 1 — single-source scraper with basic filtering. | First automated discovery; proved feasibility. |

**Row template:**

```markdown
| <YYYY-MM-DD> | <version> | <author> | <what changed and why> | <effect on users / architecture / debt> |
```

> **TODO:** Switch to code semantic versions (e.g., 1.0.0) once the code repository is created and released.

---

## Business Evolution

How the project's scope and requirements have grown over time. The mission stayed constant (help buy well in Warsaw); the ambition expanded from *finding* listings to *understanding the market*.

**Originally:**
- **Apartment search only** — collect listings, apply hard filters (budget, rooms, districts), and present matches. Success = "don't miss a good Warsaw listing."

**Then (current):**
- **Ranked opportunity discovery** — not just matching but **scoring and ranking** to surface the *best* value, with explainable reasons.
- **Data quality and deduplication** — a single clean view across five portals, so the user judges each real apartment once.
- **Warsaw-focused buying criteria** — refined requirements: max budget (≤ 800,000 PLN), transport accessibility, balcony, basement, parking place (see [00_MASTER_CONTEXT.md](00_MASTER_CONTEXT.md)).

**Later (planned):**
- **Investment analysis** — evaluate listings as investments (price/m² vs. district median, rental-yield potential, days-on-market).
- **Market analytics** — district-level trends, over/under-pricing detection, historical price movement.
- **Recommendation engine** — learn the user's revealed preferences from feedback and proactively suggest matches.
- **Machine-learning valuation** — data-driven price prediction to sharpen the "attractiveness" signal, while preserving explainability.

> **Trajectory:** *search tool → intelligence platform → decision-support system.* Each expansion must respect the engineering rules in [00_AI_WORKING_RULES.md](00_AI_WORKING_RULES.md) — new ambition must not erode data quality, reliability, or simplicity.

---

## Technical Debt Registry

Known, accepted debt tracked for deliberate repayment. Mirrors [Technical Debt](02_Architecture/Technical_Debt.md); keep in sync. **Priority** = how soon to address; **Risk** = impact if ignored.

| ID | Description | Priority | Risk | Planned Resolution |
|----|-------------|----------|------|--------------------|
| TD-01 | SQLite as storage — limited concurrency and analytics capacity. | Medium | Medium — becomes a bottleneck as data/analytics grow. | Migrate to PostgreSQL behind the existing storage abstraction (Phase 5). |
| TD-02 | No real orchestration — lightweight in-app scheduler only. | Medium | Medium — no DAG retries, backfills, or distributed runs. | Adopt Airflow orchestration (Phase 5). |
| TD-03 | Brittle HTML selectors — parsers break on markup changes. | High | High — silent data loss / stale results if undetected. | Prefer embedded structured data; expand fixture tests; add drift alerts. |
| TD-04 | Limited automated test coverage. | High | High — refactors and AI changes risk regressions. | Add parser fixture tests, scoring tests, dedup tests; gate in CI. |
| TD-05 | Geocoding gaps / inconsistent location resolution. | Medium | Medium — weakens location scoring and dedup geo signal. | Robust geocoding with confidence; cache results; graceful degradation. |
| TD-06 | No schema versioning for canonical model / DB. | Medium | High — schema changes risk data loss / breakage. | Introduce versioning + reversible migrations. |
| TD-07 | Basic notification deduplication. | Low | Medium — occasional duplicate/near-duplicate alerts. | Key alert dedup on `canonical_id`; track notification history. |
| TD-08 | Secrets handling not centralized. | Medium | High — risk of leaking tokens/credentials. | Move all secrets to env/secret manager; add secret-scan in CI. |
| TD-09 | No CI/CD pipeline. | Medium | Medium — manual, inconsistent quality gates. | GitHub Actions: lint, test, build, docs check (Phase 5). |
| TD-10 | Sparse observability — limited metrics/tracing. | Medium | Medium — failures hard to detect and diagnose. | Structured logging everywhere; per-run metrics; drift dashboards. |

**Registry entry template:**

```markdown
| TD-XX | <what and why it's debt> | <High|Medium|Low> | <impact if ignored> | <plan + target phase> |
```

> Record **when** debt is introduced (with rationale) and **when** it is resolved (link the changelog row). Resolved items move to a "Resolved" section rather than being deleted.

---

## Lessons Learned

Durable engineering and project lessons. Add to this whenever something breaks, surprises you, or proves a principle. Each entry: what happened → what we learned → what we changed.

### Scraping challenges
- **Portals actively resist scraping.** Rate limiting, retries with backoff, honest UA, and off-peak runs are non-negotiable. **Lesson:** design for politeness and resilience from day one; treat a CAPTCHA as a stop sign, never a puzzle to solve (ADR-005, ADR-006).
- **One source down must not stop the run.** Early failures cascaded. **Lesson:** fail-soft per source, fail-loud per pipeline.

### Parser maintenance
- **Selectors are the most fragile part of the system.** A minor markup tweak silently broke extraction (TD-03). **Lesson:** prefer embedded structured data (e.g., JSON payloads) over deep CSS/XPath; keep parsers pure and cover them with fixture tests so drift is caught immediately, not weeks later.
- **Sources cannot share a parser.** Attempts to generalize created tangled, brittle code. **Lesson:** one isolated parser per source (ADR-002).

### Data quality issues
- **More data is not better; cleaner data is.** Noisy inputs poisoned scoring and dedup. **Lesson:** validate and normalize at the boundary; quarantine invalid records rather than dropping or fabricating them. Data quality > data quantity.
- **Duplicates are everywhere and cross-source.** **Lesson:** deduplication must be a first-class stage, and it must be **precision-first** — wrongly merging two different flats is worse than missing a duplicate (ADR-005 dedup).

### Scoring limitations
- **Opaque scores are not trusted or actionable.** **Lesson:** every score needs an explainable breakdown with human-readable reasons (ADR-004). Users act only when they see *why*.
- **Rule-based scoring is a deliberate first step.** It is transparent and needs no training data, but can miss nuance. **Lesson:** start explainable; introduce ML only when data exists and only if attributions preserve explainability.

### Architecture improvements
- **A canonical model is the backbone.** Standardizing on `Listing` decoupled sources from processing and made every later feature additive (ADR-008). **Lesson:** invest early in a strong internal contract.
- **Configuration-first pays off continuously.** Externalizing thresholds/URLs/weights made tuning safe and fast (ADR-003). **Lesson:** no hardcoded business values, ever.
- **Documentation is real infrastructure.** In AI-assisted, stateless development, this knowledge base *is* the memory (ADR-010). **Lesson:** keep docs in sync with code or they mislead.

> **How to add a lesson:** append under the relevant heading (or add a new heading) with the what/learned/changed pattern. Link the triggering ADR, TD item, or changelog row.

---

## Future Milestones

Planned evolution, grouped by horizon. See [10_Future_Features](10_Future_Features/Streamlit_Dashboard.md) and [11_Operations](11_Operations/Deployment.md) for detail. Promote items to the [Project Timeline](#future-phases) as they begin.

### Short Term
- **Docker** — reproducible containers (including Playwright) for consistent local/prod runs. → [Docker Strategy](11_Operations/Docker_Strategy.md)
- **GitHub Actions (CI/CD)** — automated lint, tests, build, and docs checks on every change. → [CI/CD](11_Operations/CI_CD.md)
- **Streamlit dashboard** — browse, rank, and tune preferences interactively. → [Streamlit Dashboard](10_Future_Features/Streamlit_Dashboard.md)
- **Price-history tracking** — persist price changes over time for trend and drop detection. → [Price Tracking](10_Future_Features/Price_Tracking.md)

### Medium Term
- **PostgreSQL migration** — replace SQLite for concurrency and analytics (resolves TD-01). → [Azure Deployment](10_Future_Features/Azure_Deployment.md)
- **Azure deployment** — managed compute, database, and Key Vault for secrets. → [Azure Deployment](10_Future_Features/Azure_Deployment.md)
- **Airflow orchestration** — DAG-based scheduling with retries and backfills (resolves TD-02). → [Airflow Orchestration](10_Future_Features/Airflow_Orchestration.md)
- **Market analytics** — district trends, days-on-market, over/under-pricing. → [Market Analytics](10_Future_Features/Market_Analytics.md)

### Long Term
- **Recommendation engine** — learn user preferences from feedback and suggest proactively. → [Recommendation Engine](10_Future_Features/Recommendation_Engine.md)
- **Machine-learning models** — data-driven valuation/attractiveness prediction with preserved explainability. → [Machine Learning](10_Future_Features/Machine_Learning.md)
- **AI property assistant** — natural-language querying and guidance over the dataset. → [AI Property Assistant](10_Future_Features/AI_Property_Assistant.md)

> **TODO:** When a milestone starts, add an ADR (if it involves a significant decision), a changelog row, and — on completion — a new Timeline phase and a Lessons Learned entry.

---

## AI Development Memory

> **This section is long-term memory for AI-assisted development.** Future AI assistants should **read it before acting** and **append to it** when they make or learn something durable. Record important decisions, assumptions, constraints, and architectural changes here so the next stateless session starts informed. Keep entries concise and dated.

### Durable project decisions (do not silently reverse)
- The pipeline is **modular** (`Scraping → Parsing → Normalization → Filtering → Deduplication → Scoring → Storage → Notifications`); components communicate **only** via the canonical `Listing` model. (ADR-008)
- **One parser per source**, pure (no I/O), fixture-tested. (ADR-002)
- **Configuration-first** — no hardcoded thresholds/URLs/weights/secrets. (ADR-003)
- **Scoring is separate, rule-based, explainable**, config-weighted; ML deferred until data exists and only with attributions. (ADR-004)
- **Deduplication is precision-first**; never merge two different apartments to gain recall. (dedup ADR)
- **SQLite now, PostgreSQL later**, always behind the storage abstraction. (ADR-001, TD-01)
- **Documentation is part of the implementation.** (ADR-010)

### Current assumptions
- **Warsaw-first** market; single primary user (data-driven buyer/investor). Budget guide: ≤ 800,000 PLN. See [00_MASTER_CONTEXT.md](00_MASTER_CONTEXT.md).
- Single-developer, single-node scale today; volumes are modest.
- The five sources (Otodom, OLX, Morizon, Gratka, Adresowo) are the current coverage.
- The code repository is not yet linked to these docs; many docs contain "TODO: once the code repo exists."

### Active constraints
- **Be polite:** rate-limit, back off, honor robots.txt; never bypass CAPTCHA/auth. (ADR-005, ADR-006)
- **No secrets in code or git**; use env/secret manager. (TD-08)
- **No silent failures**; structured logging with `run_id`, `source`, `stage`. (TD-10)
- Follow the priority order in the [Definition of Good Evolution](#definition-of-good-evolution) and [00_AI_WORKING_RULES.md](00_AI_WORKING_RULES.md).

### AI memory log (append new dated entries below)

```markdown
### <YYYY-MM-DD> — <AI assistant / model> — <short title>
Decision/Change:  <what was decided or changed>
Rationale:        <why>
Assumptions:      <what was assumed>
Constraints:      <any new or affected constraints>
Follow-ups:       <ADR added? changelog row? tests? docs updated?>
```

- **2026-07-05 — Documentation setup** — Established the three root documents: `00_MASTER_CONTEXT.md` (source of truth), `00_AI_WORKING_RULES.md` (working rules), and this `00_PROJECT_EVOLUTION_LOG.md` (history + memory). Assumption: docs precede the code repo. Follow-ups: linked from README; changelog rows added above.

> **Instruction to future AI assistants:** before proposing changes, read this memory + [00_MASTER_CONTEXT.md](00_MASTER_CONTEXT.md) + [00_AI_WORKING_RULES.md](00_AI_WORKING_RULES.md). After making a durable change, append a dated entry above and, if significant, a new ADR and changelog row. Never delete history — mark it superseded.

---

## Definition Of Good Evolution

Project evolution is **successful** when each change moves the platform along these axes **without sacrificing simplicity**:

- **More reliable** — fails less, recovers better, surfaces problems sooner.
- **More maintainable** — clearer structure, less duplication, easier for the next contributor (human or AI) to change safely.
- **More testable** — more logic verifiable in isolation; coverage grows with the codebase.
- **More scalable** — growth (more sources, cities, data) is additive and config-driven, not a rewrite.
- **More observable** — every run and failure is visible, traceable, and explainable.

…all while staying **simple**. Complexity must be *earned* by real need, never added speculatively. A change that improves one axis by badly harming another — especially simplicity — is **not** good evolution.

**Good evolution looks like:** a new source added by dropping in one pure parser + config; a scoring tweak shipped as a config change plus a test; a storage migration invisible to every other component because it went through the abstraction.

**Bad evolution looks like:** a feature that hardcodes rules, blurs module boundaries, skips tests, hides failures, or piles on undocumented technical debt.

> **Litmus test:** *After this change, is the system more reliable, maintainable, testable, scalable, and observable — and no less simple? If yes, it's good evolution. If not, redesign it.*

---

### Living document

This log is maintained for the **multi-year lifetime** of REIP, by both humans and AI assistants. Keep it current, keep it honest, and never erase history. Consistency contract: whenever this log records a change, ensure [00_MASTER_CONTEXT.md](00_MASTER_CONTEXT.md), [Design Decisions](02_Architecture/Design_Decisions.md), and [Technical Debt](02_Architecture/Technical_Debt.md) stay aligned.
