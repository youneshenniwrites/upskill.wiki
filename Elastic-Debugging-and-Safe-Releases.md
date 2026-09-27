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

## Deploy vs release

For the production rollout in [Question 6](Elastic-Interview-Prep#6-cicd-and-safe-release):

- **Deploy:** put the new code into production.
- **Release:** expose the new functionality to users.
- **Feature flag:** control who receives that functionality without necessarily redeploying.

Example: deploy the redesigned pricing page with its flag **OFF**, so users still see the old page. Turn the flag on for **5% of users** to begin releasing it. Deployment and release can happen at different times.

The flag must actually isolate the new behavior. Shared code, startup changes or database migrations can still affect users while a flag is off; test the old and new paths and the disable mechanism.

## Canary rollout vs A/B testing

| Approach | Primary purpose | Example |
| --- | --- | --- |
| Canary or gradual rollout | Limit production exposure while assessing safety | 1% → 5% → 20% → 50% → 100% of real production traffic |
| A/B test | Compare product/business outcomes between variants | Compare signup completion for old and new designs in assigned cohorts |
| Internal alpha or beta testing | Gather feedback from selected testers | Stakeholders try a preview before public exposure |

These practices can coexist, but the same percentage split does not make them interchangeable. A canary uses real production exposure; an A/B test needs an appropriate experiment design. The percentages above are examples, not mandatory stages.

## Monitor, pause or roll back

Before launch, agree on the baseline, success criteria, rollback thresholds, observation window and rollout owner. Compare exposed and unexposed cohorts where practical, accounting for sample size and traffic differences. Monitor both technical signals and business outcomes: conversion, signup completion and relevant abandonment measures.

| Observation | Action |
| --- | --- |
| Technical and business checks remain healthy with sufficient evidence | Increase exposure gradually |
| Slight degradation without an outage | Pause at the current percentage; investigate browsers, devices, regions, traces and release changes |
| Significant regression or an agreed rollback threshold is crossed | Disable the faulty feature promptly; use deployment rollback if the flag does not contain the problem |
| Evidence is too sparse or ambiguous | Hold exposure steady and gather enough evidence to decide |

Resume after a mild regression only when its cause and impact are understood and the agreed checks support continuing. Do not treat the absence of an outage as proof that conversion or usability is unaffected. Verify recovery after any mitigation.

See [Real User Monitoring vs Application Performance Monitoring](Elastic-Performance-and-Observability#rum-vs-apm) for concrete signals and examples.

## Rollback and controlled rollout

A feature flag can be the quickest mitigation when it fully disables the faulty path. Otherwise, redeploy the previous known-good immutable build. Confirm that the older application remains compatible with the current database and external contracts.

- **Canary rollout:** expose a small cohort first and compare success, errors and performance with the control.
- **Blue/green deployment:** keep old and new environments available, then switch traffic.
- **Backward-compatible migrations:** preserve compatibility during rollout and rollback.
- **Rollback thresholds:** agree on user-journey failures, error rates, performance regressions and business impact before release.

Rollback does not undo already-written data or external side effects. After mitigation, check the affected user journey and confirm telemetry returns to baseline; investigate the cause and add a targeted regression check.

**Interview line:** “I’d disable the faulty feature if the flag safely contains the impact; otherwise I’d redeploy the known-good artifact and verify recovery.”
