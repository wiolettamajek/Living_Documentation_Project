# Deduplication Strategy

Deduplication is REIP's **moat** (ADR-005 in [Design Decisions](../02_Architecture/Design_Decisions.md)). The same apartment is frequently posted across multiple portals — and sometimes multiple times on one portal by different agencies. The deduplicator resolves these into a single **canonical** apartment identity.

---

## Objective

Assign a shared `canonical_id` to all listings that represent the **same physical apartment**, while never merging two genuinely different apartments.

**Priority: precision first, then recall** — a false merge hides a real option from the user (worse) than a missed merge showing a duplicate (annoying). Targets: precision ≥ 95%, recall ≥ 90% (metrics M2/M3 in [Success Criteria](../01_Project_Vision/Success_Criteria.md)).

---

## Two-phase approach: blocking + matching

Comparing every listing to every other is O(n²) and wasteful. Instead:

```mermaid
flowchart TD
    IN[New listing] --> BK[Compute blocking key]
    BK --> CAND[Fetch candidates with same/adjacent key]
    CAND --> SIM[Pairwise similarity scoring]
    SIM --> DEC{Similarity >= threshold?}
    DEC -->|Yes| MERGE[Attach to existing canonical_id]
    DEC -->|Borderline| REVIEW[Flag for review / weak-merge]
    DEC -->|No| NEW[Create new canonical_id]
```

### Phase 1 — Blocking
Group candidates by a coarse key to shrink the comparison space:

`blocking_key = (city, rooms, area_bucket)`

where `area_bucket` rounds `area_m2` to the nearest ~2–3 m² band (with adjacent-bucket lookup to tolerate rounding differences between portals).

### Phase 2 — Similarity matching
Within a block, compute a weighted similarity over multiple signals.

---

## Similarity signals

| Signal | Method | Weight (indicative) | Notes |
|--------|--------|---------------------|-------|
| Area | closeness of `area_m2` | high | portals sometimes round differently |
| Price | closeness of `price` | medium | agencies alter price/margins |
| Geo | haversine distance of lat/lon | high | needs good geocoding (TD-05) |
| Rooms | exact match | medium | strong negative signal if different |
| Text | description similarity (token/embedding) | high | catches copied descriptions |
| Images | perceptual hash (pHash) overlap | very high | strongest single signal when present |
| Floor | match | low | supporting signal |

$$
\text{sim}(a,b) = \frac{\sum_i w_i \cdot \text{sim}_i(a,b)}{\sum_i w_i}
$$

Merge when `sim ≥ T_high`; create-new when `sim < T_low`; between the two, apply conservative tie-breakers (e.g., require image or strong geo+text agreement).

---

## Signal details

- **Image pHash:** compute perceptual hashes for listing images; a high count of near-identical hashes across two listings is near-conclusive evidence of the same flat. Stored in `listing_images.phash` ([Database Schema](Database_Schema.md)).
- **Text similarity:** normalize (lowercase, strip boilerplate), then compare via token-set ratio or sentence embeddings. Copied agency descriptions score very high.
- **Geo:** requires consistent geocoding; when `geo_confidence` is only `district`/`city`, downweight geo and lean on text/images.
- **Negative evidence:** clearly different `rooms` or `area` beyond tolerance vetoes a merge even if text is similar (e.g., a development with many identical units).

---

## The "same building, different flat" trap

New-development buildings list many near-identical units (same photos of the show flat, same description). This is the **primary false-positive risk**. Mitigations:

- Require **agreement on distinguishing attributes** (floor, exact area) before merging when `market = primary` or seller is a developer.
- Treat generic developer photos as **weak** image evidence.
- Prefer address/unit signals when available.

---

## Canonical selection

Once listings are grouped, pick a **representative** for display/notification:

1. Prefer the listing from a `private` seller over `agency` (cleaner, often cheaper).
2. Prefer the **lowest price** among equivalent listings.
3. Prefer the most complete/highest-quality record.

The `canonical` table stores the group and its best score ([Database Schema](Database_Schema.md)).

---

## Handling updates over time

- Re-list of the same flat with a new `source_id` should re-merge to the existing canonical.
- Price changes on any group member update the canonical's best price and may append to price history.
- If a member goes inactive, the canonical remains active while any member is active.

---

## Evaluation & tuning

- Maintain a **labeled dataset** of known duplicate/non-duplicate pairs.
- Track precision/recall each release; tune thresholds and weights against it.
- Log every merge decision with its similarity breakdown for auditability (explainable merges, ADR-005).

```mermaid
flowchart LR
    LAB[(Labeled pairs)] --> EVAL[Evaluate P/R]
    EVAL --> TUNE[Tune weights/thresholds]
    TUNE --> DEPLOY[Deploy]
    DEPLOY --> LOGS[Merge logs]
    LOGS --> LAB
```

---

## Related documents

- [Listing Model](Listing_Model.md)
- [Database Schema](Database_Schema.md)
- [Location Scoring](../06_Scoring/Location_Scoring.md)
- [Data Quality](../07_Data_Engineering/Data_Quality.md)

> **TODO:** Build the labeled duplicate dataset and an offline evaluation harness; select embedding model for text similarity.
