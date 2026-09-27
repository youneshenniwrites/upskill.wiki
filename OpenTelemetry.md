# OpenTelemetry — essentials

[← Upskill home](Home) · [Checkout walkthrough](OTel-Checkout-Walkthrough) · [Collection and instrumentation](OTel-Collection-and-Instrumentation)

**OpenTelemetry (OTel)** is a vendor-neutral toolkit for generating, collecting and exporting telemetry. Your observability backend stores and queries it and provides dashboards and alerts. OTel is not itself that backend. [Official introduction](https://opentelemetry.io/docs/what-is-opentelemetry/).

## Three foundational terms

- **Telemetry:** data emitted about a system’s behavior, such as logs, metrics and traces.
- **Instrumentation:** code or tooling that produces that telemetry.
- **Observability:** the ability to understand what is happening inside a system by examining its outputs. Having data is useful only if it helps answer questions about behavior.

**Remember:** instrumentation produces telemetry; telemetry supports observability. [Observability primer](https://opentelemetry.io/docs/concepts/observability-primer/).

## Memorize this shortlist

| Term | Meaning | Question it helps answer |
| --- | --- | --- |
| Application Performance Monitoring (APM) | Monitoring application latency, errors, transactions and dependencies | Which application operation is unhealthy? |
| Real User Monitoring (RUM) | Measurements from actual users’ browsers or devices | What are real users experiencing? |
| Core Web Vitals | Browser experience metrics for loading, responsiveness and visual stability | Is the page pleasant to use? |
| p95 / p99 | The 95th / 99th percentile of a measurement distribution | How slow is the slower end of traffic? |
| Rate, Errors, Duration (RED) | Request volume, failures and latency | Is the service busy, failing or slow? |
| Trace | Related spans representing an instrumented operation across components | Where did this request spend its time? |
| Span | One timed operation, with context and attributes | Which operation was expensive or failed? |
| Logs | Individual event records | What was recorded at that moment? |
| Metrics | Numeric measurements, often aggregated into time series | How widespread is this, and how is it changing? |
| OpenTelemetry Collector | Receives, optionally processes, and exports telemetry | How does telemetry reach the backend? |
| OpenTelemetry Protocol (OTLP) | A standard for transporting telemetry | What format/protocol carries the data? |
| Metric cardinality | Number of distinct attribute combinations recorded for a metric | How many separate groups must be tracked? |
| Exporter | Sends telemetry from an application or Collector to a destination | Where does this data go next? |

APM and RUM describe monitoring capabilities. Traces, metrics and logs are telemetry signals. A vendor product may combine all of them. [OTel signals](https://opentelemetry.io/docs/concepts/signals/) · [OTel components](https://opentelemetry.io/docs/concepts/components/).

## Core Web Vitals

| Metric | Remember | Example | Good threshold |
| --- | --- | --- | --- |
| Largest Contentful Paint (LCP) | Loading | The main hero content is painted after 3.5 seconds | ≤ 2.5 seconds |
| Interaction to Next Paint (INP) | Responsiveness | A click takes 400 milliseconds to reach the next visual update | ≤ 200 milliseconds |
| Cumulative Layout Shift (CLS) | Visual stability | A late-loading image pushes the payment button down | ≤ 0.1 |

Assess these thresholds at the **75th percentile**, separating mobile and desktop. CLS is a unitless score, not a duration. INP summarizes qualifying interactions across a page visit; a single click delay is an illustration, not always the final INP value. INP measures responsiveness to the next paint, not the full completion time of a network operation. [Core Web Vitals](https://web.dev/articles/vitals) · [Threshold definitions](https://web.dev/articles/defining-core-web-vitals-thresholds).

**Quick recall:** LCP = load; INP = interact; CLS = unexpected movement.

## Percentiles without confusion

- **p95 = 800 ms:** approximately 95% of measured requests completed in 800 ms or less.
- **p99 = 2.2 s:** approximately 99% completed in 2.2 seconds or less; the slowest roughly 1% exceeded that boundary.
- Neither tells you the maximum latency or the average of the slowest requests.
- Always specify the route, time window, population and sample size. A low-traffic p99 can be noisy.
- Do not average instance-level p95 values to obtain a service-wide p95. Aggregate a compatible distribution, such as histogram buckets, then calculate the percentile.

## RED in one example

For checkout over the last five minutes:

| Measure | Example |
| --- | --- |
| Rate | 200 requests per second |
| Errors | 3% of requests fail under the chosen definition |
| Duration | p95 latency is 700 milliseconds |

Define “failure” deliberately. A rejected card can be a valid business outcome; a payment-provider timeout is a technical failure. Track business conversion alongside technical errors rather than silently treating them as identical.

## Two flows to remember

**Telemetry collection happens continuously:**

```text
Instrumented applications
→ exporters
→ Collector (optional)
→ observability backend
→ dashboards, alerts and investigation
```

**An investigation follows the symptom:**

```text
User report, alert or RUM signal
→ establish impact and affected cohort
→ inspect relevant metrics and browser timings
→ examine representative traces and spans
→ correlate logs and release changes
→ mitigate, then verify recovery
```

The Collector does not wait until you finish debugging to send telemetry. RUM does not automatically mean the frontend caused the problem, and not every browser signal necessarily goes through your Collector.

**Memory line:** Metrics show patterns. Traces show a connected journey. Spans isolate operations. Logs add event detail. RUM measures the user’s experience.

These are complementary clues, not guarantees of a root cause or a mandatory investigation order. In particular, poor INP does not imply a backend p95 spike: browser main-thread work can delay the next paint while API latency remains normal.

## Continue learning

- [Checkout walkthrough](OTel-Checkout-Walkthrough): connect the signals in one concrete incident.
- [Collection and instrumentation](OTel-Collection-and-Instrumentation): exporters, propagation, sampling and setup checks.
- [Elastic interview questions](Elastic-Interview-Prep): practise explaining the diagnosis aloud.

Based on the original Apple Notes, edited and expanded. Official references checked on 27 September 2026.
