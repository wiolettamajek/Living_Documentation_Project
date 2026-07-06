# Location Scoring

Location is one of the two heaviest scoring features (weight ~0.30, tied with price). It rewards proximity to what the user cares about and preferred districts. Depends on reliable geocoding (TD-05 in [Technical Debt](../02_Architecture/Technical_Debt.md)).

---

## Inputs

| Input | Source | Notes |
|-------|--------|-------|
| `latitude`, `longitude` | geocoded listing | precision varies by source |
| `geo_confidence` | normalizer | `exact`/`street`/`district`/`city` |
| `district` | canonical listing | fallback when geo is coarse |
| POI dataset | reference data | parks, transit, schools, groceries |
| User preferences | config | preferred districts, key destinations, POI weights |

---

## Sub-score composition

$$
s_{loc} = \sum_{p} \omega_p \cdot \text{prox}_p + \omega_{dist} \cdot \text{district\_pref}
$$

where $\text{prox}_p$ is a proximity score to POI category $p$, $\omega_p$ its user weight, and $\text{district\_pref}$ a preference multiplier for the district.

### Proximity function
Distance decays smoothly: near = 1, beyond a max distance = 0.

```
prox = clamp(1 - distance / max_distance, 0, 1)
```

Distances computed via haversine from listing lat/lon to nearest POI of each category.

```mermaid
flowchart LR
    L[Listing lat/lon] --> D[Distance to nearest POI]
    P[(POI dataset)] --> D
    D --> PR[Proximity per category]
    W[[POI weights]] --> AGG[Weighted sum]
    PR --> AGG
    DP[District preference] --> AGG
    AGG --> SLOC[Location sub-score]
```

---

## POI categories (configurable)

| Category | Example weight | Rationale |
|----------|----------------|-----------|
| Public transit | high | commute-critical |
| Parks/green | medium | quality of life |
| Groceries | medium | daily convenience |
| Schools | conditional | families only |
| City center | low–medium | preference-dependent |

---

## Handling coarse geocoding

When `geo_confidence` is only `district`/`city`, exact proximity is unreliable. Strategy:

- Downweight proximity terms; lean on **district preference**.
- Use the district centroid as an approximate location, flagged as low-confidence.
- Never present a precise "X meters to park" claim when confidence is low (explainability honesty — [Explainability](Explainability.md)).

---

## District preferences

Users can mark districts as preferred/neutral/blocked. Blocked districts are usually a **hard filter** ([Filtering Model](../03_Data_Model/Filtering_Model.md)); preferred districts add a soft bonus here.

---

## Future: commute-time (isochrone) scoring

Replace straight-line distance with **travel time** to the user's key destinations (work, family) via a routing service. See [Future Scoring Improvements](Future_Scoring_Improvements.md).

```mermaid
flowchart LR
    L[Listing] --> R[Routing service]
    KD[Key destinations] --> R
    R --> T[Travel times]
    T --> SC[Commute sub-score]
```

---

## Dependency on deduplication

Good geo also strengthens [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md) (geo is a strong dedup signal). Improving geocoding benefits both scoring and dedup — high leverage.

---

## Related documents

- [Current Scoring](Current_Scoring.md)
- [Scoring Model](../03_Data_Model/Scoring_Model.md)
- [Deduplication Strategy](../03_Data_Model/Deduplication_Strategy.md)
- [Explainability](Explainability.md)

> **TODO:** Choose a geocoding provider + POI dataset; define the max-distance and decay parameters per category.
