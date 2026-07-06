# Vision

## One-line vision

> **Never miss the right apartment again.** REIP turns the noisy, fragmented Polish real-estate market into a single, ranked, explainable stream of opportunities tailored to one person's needs.

---

## The long view

The Polish apartment market is fast, fragmented, and adversarial to buyers and renters. Good listings disappear within hours. The same flat is posted on five portals with slightly different prices, photos, and descriptions. Agencies re-list to appear "fresh." Filters on each portal are shallow and inconsistent. A serious buyer ends up manually refreshing five tabs several times a day.

REIP exists to **collapse that entire manual process into an automated, intelligent pipeline**. It watches every relevant source continuously, understands that "different listings" are often "the same apartment," ranks everything against a personal definition of "good," and alerts the user the moment a genuinely strong match appears — with a clear explanation of *why* it scored highly.

The platform is built as a **serious data engineering system**, not a throwaway script. It treats listings as a data product: with a schema, quality guarantees, observability, lineage, and a roadmap toward market analytics and machine learning.

---

## What "good" looks like

A mature REIP:

- Ingests **all major Polish real-estate sources** with resilient scrapers.
- Produces a **single canonical listing record** regardless of source.
- **Deduplicates** cross-portal duplicates with high precision.
- **Scores** every listing transparently against configurable preferences.
- **Notifies** within minutes of a listing appearing.
- Is **observable**: every run's health, coverage, and data quality is measurable.
- Is **extensible**: adding a new source or scoring signal is a well-documented, low-risk operation.
- Eventually offers **market analytics** (price trends, neighborhood comparisons) and **ML-driven recommendations**.

---

## Guiding beliefs

1. **The data model is the product.** A clean canonical schema is worth more than any single feature. See [Listing Model](../03_Data_Model/Listing_Model.md).
2. **Deduplication is the moat.** Anyone can scrape one site. Reliably merging the same flat across five sites is the hard, valuable part. See [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md).
3. **Explainable beats clever.** A slightly worse score the user understands beats a perfect score they distrust. See [Explainability](../06_Scoring/Explainability.md).
4. **Scrape like a good citizen.** Respect rate limits and terms; degrade gracefully. See [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md).
5. **Automate the boring, surface the important.** The system does the watching; the human makes the decision.

---

## Non-goals (for now)

- ❌ Being a public multi-tenant SaaS. REIP starts as a personal / small-scale tool.
- ❌ Buying, negotiating, or transacting on behalf of the user.
- ❌ Guaranteeing 100% source coverage or zero false duplicates — we optimize, not perfect.
- ❌ Replacing human judgment on the final decision.

---

## Where this is heading

```mermaid
timeline
    title REIP Evolution
    Phase 1 : Reliable multi-source scraping : Canonical schema : Basic scoring : Notifications
    Phase 2 : PostgreSQL : Deduplication at scale : Streamlit dashboard : Observability
    Phase 3 : Airflow orchestration : Azure deployment : Price tracking
    Phase 4 : Market analytics : Recommendation engine : ML valuation : AI property assistant
```

See the full [Product Backlog](../09_Product_Backlog/MVP.md) and [Future Features](../10_Future_Features/Machine_Learning.md).

---

## Related documents

- [Problem Statement](Problem_Statement.md)
- [Business Goals](Business_Goals.md)
- [Success Criteria](Success_Criteria.md)

> **TODO:** Revisit non-goals once the platform is stable; multi-user support may graduate from non-goal to roadmap item.
