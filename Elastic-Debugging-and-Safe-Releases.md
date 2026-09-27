# Debugging and safe releases

[← Interview questions](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Interview-Prep) · [Observability reference](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Performance-and-Observability)

## Broken-button decision tree

Start with the affected user journey in the Console and Network tabs.

| Observation | Investigate |
| --- | --- |
| No expected request or navigation | Event wiring, JavaScript errors, disabled state, overlays, feature flags, hydration and browser compatibility |
| Request fails or is blocked | Status, payload, authentication, network conditions and browser policy errors; follow backend traces where available |
| Request succeeds but nothing changes | Response parsing, client state, rendering and navigation |

Check release, account state, browser, device and feature cohort. Green health checks do not establish that a specific endpoint or user journey works. Loading latency is secondary when the primary symptom is a failed interaction.

## Source maps

Source maps connect transformed or minified JavaScript to original source locations. With the matching release's maps, an error-monitoring service can turn an opaque stack frame into a useful React or TypeScript file and line. Keep release identifiers and uploaded maps aligned.

## Session replay

Replay tools can reconstruct clicks, navigation and page state, with errors and network metadata depending on configuration. They are not a complete recording of every application event. Mask sensitive fields and use appropriate collection controls.

## Rollback and controlled rollout

A feature flag can be the quickest mitigation when it fully disables the faulty path. Otherwise, redeploy the previous known-good immutable build. Confirm that the older application remains compatible with the current database and external contracts.

- **Canary rollout:** expose a small cohort first and compare success, errors and performance with the control.
- **Blue/green deployment:** keep old and new environments available, then switch traffic.
- **Backward-compatible migrations:** preserve compatibility during rollout and rollback.
- **Rollback thresholds:** agree on user-journey failures, error rates, performance regressions and business impact before release.

Rollback does not undo already-written data or external side effects. After mitigation, check the affected user journey and confirm telemetry returns to baseline; investigate the cause and add a targeted regression check.

**Interview line:** “I’d disable the faulty feature if the flag safely contains the impact; otherwise I’d redeploy the known-good artifact and verify recovery.”
