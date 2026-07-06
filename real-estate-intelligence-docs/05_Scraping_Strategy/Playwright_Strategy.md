# Playwright Strategy

Playwright is REIP's tool for **JS-rendered and challenge-gated** sources. It is used selectively — only when the lighter `httpx`/HTML path can't obtain the content (ADR-004 in [Design Decisions](../02_Architecture/Design_Decisions.md)).

---

## When to use Playwright

```mermaid
flowchart TD
    A[Source page] --> B{Content in static HTML/JSON?}
    B -->|Yes| C[Use httpx - cheaper/faster]
    B -->|No| D{Rendered by JS or JS-gated?}
    D -->|Yes| E[Use Playwright]
    D -->|No| C
```

| Source | Path | Reason |
|--------|------|--------|
| Otodom | Playwright | JS-rendered; extract `__NEXT_DATA__` |
| OLX | httpx (+ selective Playwright) | mostly static |
| Morizon | httpx | server-rendered |
| Gratka | httpx | server-rendered |
| Adresowo | httpx | server-rendered |

See per-source detail in [04_Sources](../04_Sources/Otodom.md).

---

## Best practices

1. **Extract data, don't screen-scrape pixels.** Prefer reading embedded JSON/state over brittle DOM selectors.
2. **Block unnecessary resources.** Abort images, fonts, media, analytics to cut bandwidth and speed up loads.
3. **Wait for the right signal.** Use `wait_for_selector`/network-idle for the specific content, not fixed sleeps.
4. **Reuse browser context** across pages within a run to amortize startup cost and keep sessions.
5. **Bound everything.** Timeouts on navigation and selectors; never hang indefinitely.
6. **Headless by default**, with a realistic viewport/User-Agent (honest, per [Anti-Bot Strategies](Anti_Bot_Strategies.md)).

---

## Resource blocking example (conceptual)

```python
# Illustrative — abort heavy resources to reduce load and latency
async def route_filter(route):
    if route.request.resource_type in {"image", "media", "font"}:
        await route.abort()
    else:
        await route.continue_()

await context.route("**/*", route_filter)
```

---

## Performance & cost considerations

Playwright is **heavier** than `httpx`: real browser, more CPU/RAM, slower per page. Mitigations:

- Use it **only** where required.
- Block resources aggressively.
- Reuse contexts; cap concurrency.
- Prefer list-page JSON extraction to avoid rendering every detail page.

```mermaid
flowchart LR
    subgraph Cost[Relative cost]
        H[httpx: low]
        P[Playwright: high]
    end
    H -->|escalate only if needed| P
```

---

## Reliability with Playwright

- Wrap navigation in retries with backoff (transient render failures are common). See [Reliability Patterns](Reliability_Patterns.md).
- Treat a challenge/CAPTCHA page as a **stop** condition, not a retry-forever loop. See [Anti-Bot Strategies](Anti_Bot_Strategies.md).
- Persist raw rendered HTML/JSON so parsing can be retried offline.

---

## Testing Playwright scrapers

- Save rendered HTML/JSON fixtures and test **parsers** against them (parsers are pure — no browser needed in unit tests). See [Testing Standards](../12_Developer_Guide/Testing_Standards.md).
- Keep a small set of **live smoke tests** run sparingly and politely.

---

## Operational notes

- In containers/CI, install Playwright browsers explicitly. See [Docker Strategy](../11_Operations/Docker_Strategy.md), [CI/CD](../11_Operations/CI_CD.md).
- Monitor render failure rates and average render time. See [Monitoring](../07_Data_Engineering/Monitoring.md).

---

## Related documents

- [Scraping Principles](Scraping_Principles.md)
- [Anti-Bot Strategies](Anti_Bot_Strategies.md)
- [Reliability Patterns](Reliability_Patterns.md)
- [Otodom](../04_Sources/Otodom.md)

> **TODO:** Benchmark render time per Playwright source and set concurrency caps accordingly.
