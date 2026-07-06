# Problem Statement

## The problem in one paragraph

Finding a good apartment in Poland means monitoring several competing portals simultaneously, each with its own search UI, inconsistent filters, and its own copy of what is often the *same* underlying listing. Strong offers are gone within hours. Buyers waste significant daily effort refreshing tabs, mentally deduplicating listings, and comparing prices that are hard to normalize. There is no single, trustworthy, ranked view of the market.

---

## Who has this problem

| Persona | Pain |
|---------|------|
| **Serious buyer / renter** | Must check 5+ sites multiple times a day; misses fast listings; can't tell duplicates apart. |
| **Investor** | Needs to spot underpriced flats quickly and compare across neighborhoods; lacks normalized data. |
| **Relocator** | Unfamiliar with local portals and neighborhoods; overwhelmed by fragmented information. |

The primary persona for the current build is the **serious buyer/renter** operating in a specific set of cities.

---

## Root causes

```mermaid
mindmap
  root((Hard to find the right flat))
    Fragmentation
      5+ portals
      Different filters
      Different data fields
    Duplication
      Same flat on many sites
      Agency re-listing
      Slightly altered descriptions
    Speed
      Good listings vanish in hours
      Manual refreshing is slow
    Normalization
      Price includes/excludes fees
      Area definitions vary
      Location granularity differs
    Noise
      Spam and fake listings
      Clickbait pricing
      Outdated offers
```

---

## Concrete pain points

1. **Multi-tab fatigue.** No unified search across Otodom, OLX, Morizon, Gratka, Adresowo.
2. **Cross-portal duplicates.** The same apartment appears 2–5 times; the user re-evaluates the same flat repeatedly.
3. **Latency to discovery.** By the time a human notices a great listing, it may be gone.
4. **Inconsistent normalization.** "1 500 000 zł" on one site vs. "cena do negocjacji" on another; area with/without balcony; rent with/without utilities.
5. **Shallow filtering.** Portal filters can't express "quiet street, near a park, under X per m², not ground floor, not agency."
6. **No ranking.** Portals sort by date or price, never by *fit to this specific person*.
7. **No memory.** Nothing tracks whether a price dropped, or whether this listing was seen before.

---

## Why existing solutions fall short

- **Individual portals**: single-source, shallow filters, no dedup, no personal ranking.
- **Generic aggregators**: often incomplete coverage, stale data, ad-driven ranking, no personalization or explainability.
- **Manual spreadsheets**: don't scale, no automation, no real-time alerts.

---

## The opportunity

A system that **unifies, deduplicates, scores, and alerts** turns hours of daily manual work into a passive, high-signal notification stream. The technical challenge (resilient scraping + robust deduplication + explainable scoring) is exactly where the value concentrates.

---

## Constraints shaping the solution

- Sources are **third-party, adversarial to bots**, and change their markup. See [Anti-Bot Strategies](../05_Scraping_Strategy/Anti_Bot_Strategies.md).
- Must operate **ethically and within reasonable rate limits**. See [Robots and Ethics](../05_Scraping_Strategy/Robots_and_Ethics.md).
- Runs initially on **modest personal infrastructure** (local machine / small cloud).
- Data volume is moderate but **velocity matters** (freshness > completeness).

---

## Related documents

- [Vision](Vision.md)
- [Business Goals](Business_Goals.md)
- [Success Criteria](Success_Criteria.md)

> **TODO:** Quantify the problem with real numbers (avg. listing lifetime, duplicate rate per city) once telemetry exists — feeds directly into [Data Quality](../07_Data_Engineering/Data_Quality.md).
