# Robots and Ethics

REIP scrapes **responsibly**. This document defines the ethical and compliance boundaries that constrain all scraping behavior. When in doubt, choose the more conservative option.

---

## Guiding stance

> Scrape only publicly available listing data, at a polite rate, for personal decision-support — never to overload, resell, or harm.

Ethics here is both a **value** (be a good citizen) and a **risk control** (avoid bans and legal exposure).

---

## Rules

### 1. Respect `robots.txt` and terms
- Check and honor each site's `robots.txt` directives for the paths we access.
- Where terms clearly prohibit an activity, do not perform it. Document any source-specific constraints in [04_Sources](../04_Sources/Otodom.md).

### 2. Rate limiting & load
- Keep request rates well below anything that could degrade the site.
- Use jitter and low concurrency per host. See [Scraping Principles](Scraping_Principles.md).
- Prefer off-peak scheduling where feasible. See [ETL Pipeline](../07_Data_Engineering/ETL_Pipeline.md).

### 3. Identify honestly (within reason)
- Use a reasonable, non-deceptive User-Agent.
- Do **not** impersonate specific real users or forge credentials.

### 4. Minimize data collection
- Collect only fields needed for matching, dedup, and scoring ([Listing Model](../03_Data_Model/Listing_Model.md)).
- Avoid storing seller **personal contact details** unless strictly necessary; treat any such data as sensitive.

### 5. No circumvention of hard controls
- Do **not** break CAPTCHAs, defeat authentication, or bypass paywalls. See [Anti-Bot Strategies](Anti_Bot_Strategies.md) — our anti-bot handling is about *resilience and politeness*, not circumvention.

### 6. Personal, non-commercial use
- REIP is a personal decision-support tool. **Do not resell or republish** scraped data. This aligns with the non-goals in [Vision](../01_Project_Vision/Vision.md).

### 7. Caching over re-fetching
- Cache raw responses; never re-request unchanged content within a cycle.

---

## Decision framework

```mermaid
flowchart TD
    A[Proposed scraping action] --> B{Publicly accessible without auth?}
    B -->|No| STOP1[Do not proceed]
    B -->|Yes| C{Respects robots + terms?}
    C -->|No| STOP2[Do not proceed]
    C -->|Yes| D{Polite rate + minimal data?}
    D -->|No| ADJ[Adjust rate / fields]
    D -->|Yes| E{Personal, non-commercial use?}
    E -->|No| STOP3[Reassess purpose]
    E -->|Yes| GO[Proceed]
    ADJ --> D
```

---

## Data handling & privacy

- Store listing attributes, not personal profiles.
- If contact info is captured incidentally, restrict access and avoid propagating it to notifications beyond what the user needs to act.
- Apply retention limits to raw data. See [Backup Strategy](../11_Operations/Backup_Strategy.md).

---

## GDPR awareness

Listings may contain personal data (e.g., a private seller's name/phone). Treat such data under data-minimization and purpose-limitation principles: collect the minimum, use it only for the user's search, retain briefly.

> **Note:** This is guidance, not legal advice. Consult a professional for a compliance review before any expansion beyond personal use.

---

## Red lines (never do)

- ❌ DDoS-like request volumes.
- ❌ Defeating CAPTCHAs or auth.
- ❌ Reselling/redistributing scraped data.
- ❌ Harvesting personal data beyond listing necessity.
- ❌ Misrepresenting identity to gain access.

---

## Related documents

- [Scraping Principles](Scraping_Principles.md)
- [Anti-Bot Strategies](Anti_Bot_Strategies.md)
- [Vision (non-goals)](../01_Project_Vision/Vision.md)

> **TODO:** Record each source's specific robots/terms findings in its page under [04_Sources](../04_Sources/Otodom.md).
