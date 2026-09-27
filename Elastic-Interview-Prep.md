# Elastic interview preparation

[← Upskill home](https://github.com/youneshenniwrites/upskill/wiki/Home)

Six mock interview questions with concise, polished answers. These are practice scenarios, not official Elastic interview questions.

## Questions

1. [Prioritization: launch with a performance regression?](#1-prioritization)
2. [Caching: speed up a high-traffic page](#2-caching)
3. [Incident diagnosis: intermittent slow page loads](#3-incident-diagnosis)
4. [Debugging: a button fails for some users](#4-debugging)
5. [Architecture: performance and fresh pricing](#5-architecture)
6. [CI/CD: safely release a major redesign](#6-cicd-and-safe-release)

## 1. Prioritization

**Question:** A marketing launch is 30 minutes away. The landing page works, conversion tracking works, and there is no outage, but Largest Contentful Paint (LCP) has regressed from 1.8 to 4.2 seconds. Delaying the campaign has a business cost. What do you check, when would you launch or delay, and how would you communicate the trade-off?

**Answer:**

> First I’d establish whether the 4.2-second result comes from real users or a synthetic test, then segment the impact by device, browser and region. I’d compare the previous release and inspect the browser waterfall for a slow hero image, blocking JavaScript, fonts or an Application Programming Interface (API) dependency.
>
> If the impact is limited and we can contain it, I’d propose a controlled rollout with a feature flag, an owner monitoring the launch, and agreed rollback thresholds for performance, errors and conversion. If the regression affects most users, especially mobile users, or materially harms conversion, I’d delay or launch the known-good version. I’d communicate the evidence, uncertainty, business cost, mitigation and decision clearly to stakeholders.

**Remember:** Confirm impact, weigh the business trade-off, and make the rollout reversible.

**Reference:** [Performance and observability](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Performance-and-Observability) · [Safe releases](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Debugging-and-Safe-Releases)

## 2. Caching

**Question:** A high-traffic public page uses API content that changes a few times per day. Where would you cache it, how would you choose expiry and invalidation, and what happens if stale data is served or the cache fails?

**Answer:**

> I’d start with Content Delivery Network (CDN) edge caching for public, shareable responses. If expensive backend work also needs a shared cache, I’d consider Redis as another layer. I’d choose Time To Live (TTL) from the acceptable staleness, rather than choosing an arbitrary duration.
>
> When content changes, I’d explicitly invalidate or revalidate the affected entries, with TTL as a safety net. Where stale content is acceptable, stale-while-revalidate can keep responses fast while the cache refreshes. For correctness-sensitive data, I’d use stricter freshness rules.
>
> If a cache fails, I’d use a bounded fallback to the origin, with timeouts and protection against a surge of requests. I’d monitor hit rate, latency, errors, stale-data correctness and origin load to verify the cache is helping.

**Remember:** Freshness determines the policy; cache failure must not overwhelm the origin.

**Reference:** [Caching fundamentals](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Caching-Fundamentals) · [Next.js revalidation](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Nextjs-Revalidation)

## 3. Incident diagnosis

**Question:** After a deployment, the pricing page sometimes takes 5–6 seconds to load. There is no full outage. How would you confirm the issue, isolate frontend versus backend, use observability and browser tools, and test whether the release caused it?

**Answer:**

> I’d confirm the regression through Real User Monitoring (RUM), identify affected browsers, devices and regions, and compare the timing with the deployment. I’d reproduce an affected journey and inspect the Network waterfall and Performance panel in browser developer tools.
>
> Slow images, fonts or main-thread work would point toward browser-side work. A long server-response wait would lead me to investigate the request path, rather than assuming the frontend is responsible. I’d check 95th- and 99th-percentile latency (p95/p99), error rates and backend saturation, inspect representative slow traces and spans, then use correlated logs for detail.
>
> I’d compare the release diff and a known-good version. If user impact is significant and the release is the likely cause, I’d roll back or disable the feature while investigating, then verify that the affected user journeys and telemetry recover.

**Remember:** Poor loading performance can originate in either the browser or the backend.

**Reference:** [Performance and observability](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Performance-and-Observability)

## 4. Debugging

**Question:** After a React release, clicking “Start free trial” on the pricing page does nothing for some users. Backend health checks are green. How would you reproduce and isolate the problem, choose diagnostic signals, and decide whether to roll back?

**Answer:**

> I’d use Real User Monitoring (RUM) to identify affected browser, device, account and feature-flag combinations, then reproduce the journey. I’d inspect the Console and Network tabs while clicking the button. The first branch is whether the expected navigation or network request happens.
>
> If nothing is triggered, I’d check JavaScript errors, event handlers, disabled state, overlays, feature flags and hydration. If a request fails, I’d inspect its status, payload and browser errors, then follow any available trace into the relevant service. If the request succeeds but the interface does nothing, I’d inspect response handling and client state. Green health checks do not prove this particular flow works.
>
> I’d compare errors and trial-start success before and after the release, using source maps and appropriately masked session replay where available. If the impact is meaningful and there is no quick, low-risk fix, I’d disable the feature or restore the previous release and verify recovery.

**Remember:** Start with the failed interaction; loading metrics are secondary for a broken button.

**Reference:** [Debugging and safe releases](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Debugging-and-Safe-Releases)

## 5. Architecture

**Question:** A React and Next.js product page receives heavy global traffic. Most content changes a few times daily, but pricing and availability change more often. How would you divide server/client rendering, caching and freshness, and what would you monitor?

**Answer:**

> I’d keep most of the page in Server Components and use Client Components for interactive boundaries that need browser state or event handlers. Client Components can still be pre-rendered; their JavaScript is then hydrated in the browser.
>
> I’d cache public, slow-changing content at the Content Delivery Network (CDN) edge, with server-side data caching where it avoids repeated work. Pricing and availability would have separate freshness policies and cache keys covering relevant variants such as region and currency. Depending on business requirements, I’d use a short Time To Live (TTL) or fetch fresh data, isolating that work so it does not delay the whole page. I’d confirm authoritative price and stock when the user commits a transaction.
>
> A Content Management System (CMS) update would trigger explicit revalidation, with TTL as a fallback. After release, I’d monitor Real User Monitoring (RUM), Core Web Vitals, Application Performance Monitoring (APM), tail latency, errors, cache hit rate, origin traffic and stale-data correctness.

**Remember:** Separate data by freshness requirement, and choose revalidation semantics deliberately.

**Reference:** [Caching fundamentals](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Caching-Fundamentals) · [Next.js revalidation](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Nextjs-Revalidation)

## 6. CI/CD and safe release

**Question:** You’re shipping a major redesign of a high-traffic page on elastic.co. Automated tests and staging checks have passed, but it affects a critical conversion journey. How would you minimize production risk? Cover deployment strategy, feature flags, canary or gradual rollout, monitoring, rollback criteria, and what you would do if metrics degraded slightly without an outage.

**Answer:**

> Because this affects a critical conversion journey, I’d separate deployment from release using a feature flag.
>
> I’d deploy the code safely but initially expose it to a very small percentage of production traffic, for example 1–5%, then increase gradually if the metrics remain healthy.
>
> Before rollout I’d define success and rollback thresholds. I’d monitor Real User Monitoring (RUM), Core Web Vitals, 95th- and 99th-percentile latency (p95/p99), JavaScript and backend error rates, but also business metrics such as conversion and signup completion. Application Performance Monitoring (APM) would help investigate service and dependency behavior.
>
> If those remain within expected thresholds, I’d progressively increase exposure. If there’s a significant regression, I’d disable the feature flag immediately.
>
> If performance degrades slightly but there’s no outage, I’d pause the rollout at the current percentage, investigate the affected browser/device/region and traces, and only continue once I understand the regression and the agreed checks support proceeding.

**Remember:** Deploy puts code into production; release exposes functionality. A flag controls exposure, a canary reduces production risk, and an A/B test compares product outcomes. Define thresholds before launch; pause a mildly degraded rollout rather than automatically continuing.

**Extras:** [Deploy vs release and rollout decisions](Elastic-Debugging-and-Safe-Releases#deploy-vs-release) · [RUM vs APM with examples](Elastic-Performance-and-Observability#rum-vs-apm)

## Extras and revision

- [Performance and observability](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Performance-and-Observability): metrics, browser waterfall, tracing and a New Relic workflow.
- [Caching fundamentals](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Caching-Fundamentals): browser, edge and server caches; expiry, invalidation and failure.
- [Debugging and safe releases](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Debugging-and-Safe-Releases): source maps, replay, feature flags and rollback.
- [Next.js revalidation](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Nextjs-Revalidation): tag/path examples and freshness semantics.
- [Practice feedback](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Practice-Feedback): original coaching takeaways and scores.
