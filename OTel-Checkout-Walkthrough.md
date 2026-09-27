# OpenTelemetry — a checkout walkthrough

[← OpenTelemetry essentials](OpenTelemetry) · [Collection and instrumentation](OTel-Collection-and-Instrumentation)

All values below are illustrative. One request and a five-minute aggregate answer different questions.

## 1. Metrics establish the pattern

Imagine the checkout dashboard shows this change over five minutes:

| Signal | Before | After |
| --- | --- | --- |
| Request rate | 140 requests/second | 140 requests/second |
| Technical failure rate | 0.2% | 4.2% |
| p95 duration | 300 ms | 900 ms |
| p99 duration | 700 ms | 2.2 s |

Traffic is stable while latency and failures rise. That narrows the investigation but does not prove the cause. Compare release timing, affected regions, dependencies and infrastructure saturation.

These could be displayed in an Application Performance Monitoring (APM) product such as Elastic, New Relic or Coralogix, depending on its configuration. They are aggregate measurements, not a single trace.

## 2. A trace identifies an expensive operation

Open a representative slow request from the affected cohort. A simplified span tree might look like this:

```text
POST /checkout                         900 ms  [server span]
├─ validate basket                      20 ms  [internal span]
├─ call payment provider               780 ms  [client span]
└─ save order                           40 ms  [database client span]
```

The payment call dominates this request. Check more than one example before generalizing.

The parent already includes its children’s elapsed time. Do not add 900 + 20 + 780 + 40 to get total request time. The remaining time may include application work or uninstrumented gaps. Parallel child spans can overlap, so their durations are not necessarily additive either.

A trace is only as complete as its instrumentation, context propagation and retained data. If a third-party provider does not expose its internal trace, the outgoing call can still be timed, but its internals remain unknown.

## 3. Logs add specific context

A structured event recorded during a failed attempt might contain:

```json
{
  "severity": "ERROR",
  "service.name": "checkout-api",
  "message": "Payment provider request timed out",
  "dependency": "payment-provider",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7"
}
```

Use the trace and span identifiers to correlate this event with the operation that produced it. Actual log schemas vary. Correlation requires the logging integration to capture the active context; simply installing a Collector does not add identifiers to every log. [OTel logs](https://opentelemetry.io/docs/concepts/signals/logs/).

The timeout record is evidence of what happened, not yet why. Investigate provider latency, connection pools, retries and network conditions. Avoid logging payment details, tokens or unnecessary personal data.

## 4. RUM checks the user impact

Real User Monitoring (RUM) might show mobile users experiencing:

- Largest Contentful Paint (LCP): 3.4 seconds.
- Interaction to Next Paint (INP): 280 milliseconds.
- Cumulative Layout Shift (CLS): 0.18.

If these are cohort-level 75th-percentile values, all three fall in the “needs improvement” range. If they are individual measurements, they do not establish the whole cohort’s classification. [Thresholds](https://web.dev/articles/defining-core-web-vitals-thresholds).

These measurements concern loading, responsiveness and layout. Track **checkout completion and payment waiting time** separately. A promptly displayed spinner can yield responsive interaction while payment still takes several seconds.

## 5. Close the investigation

Check whether the release changed payment calls, retries or timeout settings. Mitigate significant user impact with a safe fix, rollback or feature control, then verify:

- Technical error rate and tail latency recover.
- Checkout completion improves for the affected cohort.
- The change does not create duplicate payments or excessive retries.
- Telemetry is still arriving; a silent dashboard is not automatically a healthy system.

**Interview answer:** “I’d quantify the affected journeys using metrics and real-user data, inspect representative slow traces, locate the expensive span and correlate logs. Then I’d compare dependencies and release changes, mitigate the impact, and verify recovery.”
