# Price Scoring

Price is a top-weight feature (~0.30). It rewards listings that are **good value relative to the market**, not merely cheap. Cheapness alone can indicate a problem; value means price low *for what you get*.

---

## Core idea

Compare the listing's `price_per_m2` (sale) or total rent to a **market baseline** for comparable properties, and score the discount/premium.

$$
s_{price} = f\!\left(\frac{\text{baseline} - \text{listing}}{\text{baseline}}\right)
$$

- Below baseline (a discount) → higher score.
- Above baseline (a premium) → lower score.
- Extreme discounts are **capped/flagged** (may signal an issue or scam).

---

## Baselines

Baselines are medians of `price_per_m2` computed from ingested data, segmented to keep comparisons fair:

| Segment dimension | Example |
|-------------------|---------|
| City | Warszawa vs. Kraków |
| District | Mokotów vs. Praga |
| Market | primary vs. secondary |
| Condition (future) | new vs. to-renovate |
| Building age (future) | pre-1990 vs. new |

Baselines are **reference data** refreshed periodically and versioned so scores are reproducible ([Scoring Model](../03_Data_Model/Scoring_Model.md)).

```mermaid
flowchart LR
    ING[(Ingested listings)] --> AGG[Compute medians per segment]
    AGG --> BL[(Price baselines)]
    BL --> SC[Price sub-score]
    L[Listing price/m2] --> SC
```

---

## Scoring curve

A smooth curve maps discount→score with saturation at both ends:

```
discount = (baseline - listing) / baseline
s_price  = sigmoid_like(discount)  # capped in [0,1]
```

- 0% discount → mid score (~0.5).
- ~10–15% discount → high score.
- Very large discount → capped and **flagged for scrutiny** (possible data error/scam) rather than blindly maximized.
- Premium → decays toward 0.

```mermaid
xychart-beta
    title "Price sub-score vs discount"
    x-axis "Discount %" -20 --> 30
    y-axis "Sub-score" 0 --> 1
    line [0.1, 0.2, 0.35, 0.5, 0.7, 0.85, 0.92, 0.9]
```

---

## Rent vs. sale

- **Sale:** score on `price_per_m2` vs. baseline.
- **Rent:** score on total monthly cost, ideally including `rent_extra` (fees/utilities) for a fair comparison. Normalize what's included (see [Listing Model](../03_Data_Model/Listing_Model.md)).

---

## Guardrails against manipulation

- **Anchor/clickbait prices** (e.g., "1 zł") are caught by quality filters ([Filtering Model](../03_Data_Model/Filtering_Model.md)) before scoring.
- Implausible `price_per_m2` (far outside segment distribution) is flagged in [Data Quality](../07_Data_Engineering/Data_Quality.md).
- Cap extreme-discount rewards so a data error can't dominate the ranking.

---

## Explainability

The price sub-score always reports the comparison in human terms, e.g.:

> "12% below the Mokotów secondary-market median (16,800 vs 19,100 PLN/m²)."

See [Explainability](Explainability.md).

---

## Future improvements

- Replace median baselines with a **learned valuation model** (predict fair price from features), scoring residuals. See [Machine Learning](../10_Future_Features/Machine_Learning.md), [Future Scoring Improvements](Future_Scoring_Improvements.md).
- Incorporate **price history/momentum** (recent drops) from [Price Tracking](../10_Future_Features/Price_Tracking.md).

---

## Related documents

- [Current Scoring](Current_Scoring.md)
- [Scoring Model](../03_Data_Model/Scoring_Model.md)
- [Explainability](Explainability.md)
- [Price Tracking](../10_Future_Features/Price_Tracking.md)

> **TODO:** Decide baseline refresh cadence and minimum sample size per segment to avoid noisy medians.
