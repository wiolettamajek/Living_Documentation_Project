# Anti-Bot Strategies

Portals deploy anti-bot measures. REIP's approach is **resilience and politeness, not circumvention** — we adapt to avoid friction while strictly respecting the boundaries in [Robots and Ethics](Robots_and_Ethics.md). We do **not** defeat CAPTCHAs or authentication.

---

## Threat model (what portals do)

| Mechanism | Effect | Our response |
|-----------|--------|--------------|
| Rate/volume detection | Throttle/block by IP | Polite rate limits, jitter, backoff |
| User-Agent / header checks | Block obvious bots | Realistic, honest headers |
| JS challenges | Content hidden without JS | Playwright rendering |
| Bot fingerprinting | Detect headless automation | Standard, non-deceptive browser context |
| CAPTCHA | Hard human gate | **Stop** — do not bypass |
| IP reputation | Block datacenter IPs | Reduce rate; do not abuse proxies |

---

## Principles

1. **Blend in by being polite, not by deceiving.** The best anti-block strategy is a request pattern that doesn't look abusive in the first place.
2. **Escalate methods, not aggression.** Move `httpx → Playwright` for JS, not toward higher volume.
3. **Respect hard walls.** A CAPTCHA or login gate is a stop sign. See [Robots and Ethics](Robots_and_Ethics.md).
4. **Fail soft.** If blocked, back off and skip; alert. See [Reliability Patterns](Reliability_Patterns.md).

---

## Tactics we use

- **Rate limiting + jitter:** randomized delays, low per-host concurrency.
- **Exponential backoff:** on 429/503, back off and retry a bounded number of times.
- **Realistic headers:** honest, consistent User-Agent and standard headers.
- **Session reuse:** reuse cookies/session within a run to reduce challenge frequency.
- **Playwright for JS gates:** render pages that require JS. See [Playwright Strategy](Playwright_Strategy.md).
- **Off-peak scheduling:** spread load over time.
- **Caching:** avoid repeat requests.

```mermaid
flowchart TD
    R[Request] --> S{Status}
    S -->|200| OK[Parse]
    S -->|429/503| BO[Backoff + retry]
    S -->|JS challenge| PW[Escalate to Playwright]
    S -->|CAPTCHA/auth| STOP[Stop: skip + alert]
    BO --> R
    PW --> R
```

---

## Tactics we explicitly avoid

- ❌ CAPTCHA-solving services.
- ❌ Large rotating proxy pools to evade bans.
- ❌ Spoofing to defeat fingerprinting maliciously.
- ❌ Credential stuffing / auth bypass.

These cross the ethical line and typically signal that we're scraping too hard or somewhere we shouldn't.

---

## Detecting that we've been blocked

Signals to monitor (feed [Monitoring](../07_Data_Engineering/Monitoring.md)):

- Sudden spike in non-200 responses per source.
- Empty result pages where results are expected.
- Field-null spikes (content withheld). See [Data Quality](../07_Data_Engineering/Data_Quality.md).
- Challenge pages returned instead of listings.

On detection: back off, reduce rate, alert, and skip the source for the cycle rather than escalating.

---

## Graceful degradation

If a source becomes consistently hostile:

1. Reduce frequency/scope.
2. Switch to the lightest viable fetch path.
3. If still blocked ethically, **deprioritize the source** rather than fight it. Record in [04_Sources](../04_Sources/Otodom.md) and [Technical Debt](../02_Architecture/Technical_Debt.md).

---

## Related documents

- [Robots and Ethics](Robots_and_Ethics.md)
- [Playwright Strategy](Playwright_Strategy.md)
- [Reliability Patterns](Reliability_Patterns.md)
- [Monitoring](../07_Data_Engineering/Monitoring.md)

> **TODO:** Define per-source block-detection thresholds and the automatic back-off schedule.
