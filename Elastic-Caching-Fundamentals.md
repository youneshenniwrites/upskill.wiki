# Caching fundamentals

[← Interview questions](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Interview-Prep) · [Next.js examples](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Nextjs-Revalidation)

## Where caching happens

| Layer | Scope | Useful for |
| --- | --- | --- |
| TanStack Query / React Query | A client application's query cache, usually within one browser session | Reusing server data during navigation; controlling client refetching |
| Content Delivery Network (CDN) edge | Shared cache near users | Public pages, assets and cacheable API responses |
| Redis / server cache | Shared across backend requests | Avoiding repeated database queries or expensive computation |
| Origin | Authoritative service or data store | Producing fresh data on a miss |

A London user can receive cached content from a nearby edge location instead of contacting a distant origin. A possible request path is **edge → server cache → origin**; not every application needs every layer.

## Expiry versus invalidation

**Time To Live (TTL)** controls how long an entry is considered valid. On expiry, the cache policy determines whether to block for fresh data or serve stale content while refreshing.

**Explicit invalidation** responds to a known change. For example:

```text
Price update succeeds: £100 → £90
→ invalidate product:123 and affected variants
→ next cache miss reads the new price
→ fresh result is cached
```

Use invalidation for timely updates and TTL as a safety net if an update event is missed. Consider races between updates and cache fills; versioned keys or coordinated invalidation may be needed.

Choose durations from business tolerance, not how often data usually changes. A description might tolerate a longer delay; availability may need fresh reads. Include region, currency and other response variants in cache keys. Personalized data must not leak through a shared public cache.

## Stale data and failure

- **Stale-while-revalidate:** return an existing value quickly while a refresh runs, within the permitted stale window.
- **Correctness-sensitive data:** use stricter freshness and validate authoritative values at the point of transaction.
- **Cache failure:** fall back to the origin when safe, using timeouts, concurrency limits and request coalescing to avoid a traffic surge.
- **Origin failure:** an explicitly permitted stale response may be preferable to an error; otherwise fail clearly.

A React error boundary does not implement backend cache failover. Monitor cache hit rate, latency, errors, origin load and whether served values meet the freshness requirement.

**Memory line:** “Invalidate when data changes, with a Time To Live as a safety net.”
