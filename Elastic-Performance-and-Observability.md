# Performance and observability

[← Interview questions](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Interview-Prep) · [Functional debugging](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Debugging-and-Safe-Releases)

## Signals to know

| Signal | Meaning | Useful question |
| --- | --- | --- |
| Largest Contentful Paint (LCP) | When the largest eligible visible content element is painted | Why is the main content appearing late? |
| Interaction to Next Paint (INP) | Responsiveness of user interactions | Is interaction handling delaying the next paint? |
| Cumulative Layout Shift (CLS) | Unexpected layout movement | Does content move as the user reads or clicks? |
| Real User Monitoring (RUM) | Telemetry from actual user sessions | Who is affected, and under what conditions? |
| Application Performance Monitoring (APM) | Application and service telemetry | Which service or operation is slow or failing? |
| p95 / p99 latency | The 95th / 99th percentile of measured latency | What do slower requests experience? |
| Error rate | Failed events divided by the relevant total | Is the journey failing more often? |

For example, 50 failed requests out of 1,000 is a 5% request error rate. Define the denominator: request failures, JavaScript errors and failed business journeys measure different things. Segment results by route, release, device, browser and geography. Check sample size and the comparison window.

## RUM vs APM

**Real User Monitoring (RUM)** measures what actual users experience in production browsers/devices. Examples include slow Largest Contentful Paint on Safari, poor Interaction to Next Paint on mobile, slower page loads in a region, or JavaScript errors after a release.

**Ask:** “What is the user actually experiencing?”

**Application Performance Monitoring (APM)** helps examine application/service behavior. Examples include a `/pricing` API with p95 latency of 900 milliseconds, a payment service with a 4% error rate, a database query taking 600 milliseconds, or a slow backend dependency. These numbers are illustrative, not universal thresholds.

**Ask:** “What is happening inside my application?”

**Memory line:** RUM = user/browser experience; APM = application/backend performance. Product terminology can overlap: an APM platform may also include RUM.

**Practical chain:** RUM shows affected users → browser timings and APM help explain why. A frontend rendering problem may occur with healthy backend timings, so do not assume every user-experience regression has a backend cause.

Return to [Question 6](Elastic-Interview-Prep#6-cicd-and-safe-release) or [rollout decision guidance](Elastic-Debugging-and-Safe-Releases#monitor-pause-or-roll-back).

## Browser waterfall

The Network tab shows when documents, scripts, styles, images, fonts and requests load, including their duration and overlap. Use it alongside the Performance panel:

- A large or late-discovered hero image can delay the main content.
- Blocking resources or long JavaScript tasks can delay rendering.
- Slow server responses can delay content even when browser code is efficient.

Poor Largest Contentful Paint does **not** establish that the frontend caused the problem. Network waiting time is a clue; traces and server metrics help explain it.

## Metrics, traces, spans and logs

**Metrics** reveal patterns. A **trace** follows one operation across instrumented systems. **Spans** describe individual operations in that trace. Correlated **logs** add details about what happened.

```text
Browser interaction → Next.js → API service → database
                       spans connected by propagated trace context
```

A trace identifier connects participating operations only when instrumentation and context propagation are configured. Missing spans or unsampled requests do not prove an operation was fast. Browser, service and database tracing provide complementary views.

## Example New Relic investigation

Names and available views vary with instrumentation and account setup.

1. Open browser monitoring for the affected application and route; compare real-user timings and errors around the release.
2. Segment by mobile/desktop, browser and geography; identify an affected session or request.
3. Inspect asynchronous request timings and response status, then JavaScript errors.
4. Follow a linked distributed trace where available; identify expensive service or database spans.
5. Use session traces or masked replay to recover interaction context, then inspect correlated logs and the deployment diff.
6. Mitigate substantial impact early; verify recovery in the affected cohort after a fix or rollback.

A 4.5-second API operation is evidence to investigate the backend. A fast API with slow resource loading or main-thread work points toward browser work. Both may contribute.

**Memory line:** “Confirm impact, segment users, inspect browser timings, follow slow traces, correlate logs, and compare releases.”
