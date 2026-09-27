# OpenTelemetry — collection and instrumentation

[← OpenTelemetry essentials](OpenTelemetry) · [Checkout walkthrough](OTel-Checkout-Walkthrough)

## What runs where?

```mermaid
flowchart LR
    A[Instrumented backend service] --> B[SDK exporter]
    B -->|OTLP| C[Collector receiver]
    C --> D[Processors]
    D --> E[Collector exporter]
    E --> F[Observability backend]
    G[Instrumented browser] --> H[Browser-compatible ingestion endpoint]
    H --> F
```

The browser path depends on the chosen browser instrumentation and ingestion setup; it may feed a suitably configured Collector. A Collector is optional: an application can export directly to a compatible backend. [Export approaches](https://opentelemetry.io/docs/concepts/instrumentation/code-based/).

## Instrumentation produces the data

**Automatic instrumentation** captures supported framework and library operations, such as incoming requests, outgoing calls and database work. **Manual instrumentation** adds business-specific spans and measurements, such as `validate_basket`. Combine them where useful. An Application Programming Interface (API) provides the calls your code uses; a Software Development Kit (SDK) implements recording, processing and export behavior. [Instrumentation](https://opentelemetry.io/docs/concepts/instrumentation/).

Give services consistent names and include useful deployment/version context. Follow semantic conventions for common attributes. Keep metric dimensions bounded: route templates such as `/orders/{id}` are generally more useful than millions of unique order URLs.

## Cardinality: count combinations, not just values

A metric’s cardinality is the number of distinct attribute combinations it records. With 5 route templates, 3 methods and 4 status categories, there could be up to **5 × 3 × 4 = 60 combinations**, if all combinations occur. Adding a unique user identifier can multiply that dramatically.

Prefer bounded dimensions such as route templates and methods. A country code has relatively few values compared with a user identifier, but several bounded dimensions can still produce many combinations. More combinations require more aggregation state and can increase backend storage and query costs.

Keep per-request identifiers out of routine metric dimensions; use appropriately controlled traces or logs when that detail is needed. Trace sampling and metric cardinality solve different problems: sampling fewer traces does not fix a metric with unbounded attributes. [Official metrics reference](https://opentelemetry.io/docs/concepts/signals/metrics/).

## A custom span for a frontend action

For a hypothetical Point of Sale (POS) settings form, a useful trace could be:

```text
save_settings                  [custom browser span]
└─ POST /settings              [outgoing request span]
   └─ handle settings request  [server span]
      ├─ validate_payload     [custom internal span]
      └─ database operation   [instrumented database call]
```

Start the browser span when the save action begins and end it when that operation succeeds or fails, including asynchronous work. A click alone could instead be an event; do not assume automatic instrumentation creates a meaningful business span for every button. Supported libraries, initialization and context propagation determine what appears. [Instrumentation guidance](https://opentelemetry.io/docs/concepts/instrumentation/).

This illustrates the diagnostic improvement: move from a generic “save failed” message to locating an instrumented failing operation, correlating its logs and checking aggregate impact. The example does not establish that any particular employer’s system had this exact coverage.

## Collector pipeline

| Component | Role | Example |
| --- | --- | --- |
| Receiver | Accepts or gathers telemetry | Receive OpenTelemetry Protocol (OTLP) data |
| Processor | Transforms or handles telemetry | Batch, filter or redact selected attributes |
| Exporter | Sends telemetry onward | Send to a compatible backend ingestion endpoint |

Pipelines are configured per signal. Defining a component is not enough: it must be referenced in the relevant `service.pipelines` entry. Available components depend on the Collector distribution. A traces-only pipeline does not automatically forward metrics and logs. [Collector configuration](https://opentelemetry.io/docs/collector/configuration/).

An exporter is software; OTLP is the protocol it may use. Exporters exist both inside application SDKs and in the Collector. OTLP supports transports including HTTP and gRPC; match the destination’s supported protocol and endpoint. [OTLP specification](https://opentelemetry.io/docs/specs/otlp/).

## Context propagation joins the journey

An outgoing request carries trace context, commonly through the W3C `traceparent` header. An instrumented downstream service extracts it and creates a related span. The trace identifier connects the journey; each span has its own identifier. [Context propagation](https://opentelemetry.io/docs/concepts/context-propagation/).

Without propagation, services may produce separate traces for the same journey. Browser-to-service tracing also needs deliberate cross-origin configuration. Baggage carries extra context across boundaries; it is not a safe place for secrets or personal information. [JavaScript propagation](https://opentelemetry.io/docs/languages/js/propagation/) · [Baggage](https://opentelemetry.io/docs/concepts/signals/baggage/).

## Sampling controls trace volume

| Strategy | Decision point | Trade-off |
| --- | --- | --- |
| Head sampling | At the start of a trace | Lower collection cost, but cannot base the initial decision on a later failure |
| Tail sampling | After collecting enough of the trace | Can prioritize slow/error traces, but requires buffering, resources and routing related spans together |

Tail sampling cannot recover spans already dropped upstream. Biased trace samples should not be treated as the complete request population when calculating error rates or latency percentiles. Use suitably collected metrics for that purpose. [Sampling](https://opentelemetry.io/docs/concepts/sampling/).

## Browser telemetry needs its own setup

Server instrumentation does not automatically measure Core Web Vitals, render session replay or capture every client interaction. Choose and configure browser instrumentation explicitly; verify supported features rather than assuming full Real User Monitoring (RUM) functionality. [Browser getting started](https://opentelemetry.io/docs/languages/js/getting-started/browser/).

Keep backend ingestion secrets out of browser bundles. Use an appropriate browser-facing endpoint, transport security, origin controls and abuse protection. These concerns matter because browsers are untrusted clients.

## A practical first exercise

1. Instrument one small backend service and give it a clear service name.
2. Send a test request; confirm a server span appears in the backend.
3. Add an instrumented outgoing call; check that both operations share a trace.
4. Record a log during that operation and verify trace correlation.
5. Collect request counts and a duration distribution; build a Rate, Errors, Duration (RED) view.
6. Introduce a controlled delay or failure in a development environment and follow the walkthrough.
7. Check Collector/exporter failures and dropped data as well as application health.

No deployment is required to understand these notes. For a larger working example, explore the [official OpenTelemetry demo](https://opentelemetry.io/docs/demo/).

**Remember:** Instrumentation emits. Context connects. Exporters send. The Collector processes and routes. The backend stores and helps you investigate.
