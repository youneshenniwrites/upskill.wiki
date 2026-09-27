# Practice feedback

[← Interview questions](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Interview-Prep)

This page preserves the coaching notes separately from the polished answers. Scores are subjective assessments from the mock session, not predictions of an interview outcome.

## Review format

After each spoken answer, use:

1. What went well.
2. What was weak or missing.
3. A stronger interview answer.
4. One takeaway to remember.
5. A score or rating.

Keep feedback concise. Introduce abbreviations with the full term first.

## Session takeaways

| Question | What went well | Main improvement | Original assessment |
| --- | --- | --- | --- |
| 1. Prioritization | Considered observability and business impact; made a decision | Diagnose the affected cohort and add a controlled rollout with rollback thresholds | Reasonable instinct; needed deeper diagnosis and rollout planning |
| 2. Caching | Distinguished client and server caching; considered expiry and failure | Start with edge caching for public content; tie expiry to freshness; implement backend fallback | Directionally right; needed more precision |
| 3. Incident diagnosis | Used browser tools and tried to separate frontend/backend | Confirm scope, compare releases, connect metrics to traces and logs | Initially 7/10, then revised to 5.5/10 in the discussion |
| 4. Debugging | Segmented users and used browser evidence | Treat the symptom as a functional failure; first check what the click triggers | 6/10 |
| 5. Architecture | Chose Server Components and separate freshness policies | Avoid absolute claims about pricing; include explicit invalidation and correctness monitoring | 7.5/10 |

## Question 6 follow-up

**What went well:** chose a feature flag, gradual exposure and production telemetry.

**Tighten:** distinguish a production canary from internal alpha/beta testing and A/B experiments; agree rollback thresholds before launch; monitor conversion and signup completion; pause a slightly degraded rollout. No numerical score was supplied for this answer.

[Polished answer](Elastic-Interview-Prep#6-cicd-and-safe-release) · [Release extras](Elastic-Debugging-and-Safe-Releases#deploy-vs-release)

## Common corrections

- Bad Largest Contentful Paint (LCP) does not prove that the browser caused the delay.
- Healthy backend checks do not prove that one feature or endpoint works.
- Client Components can be pre-rendered; interactive browser code is hydrated later.
- React Query does not replace a shared server or edge cache.
- A React error boundary does not implement Redis failure recovery.
- Price caching is a business freshness trade-off, not an automatic prohibition.
- Explicit revalidation does not always mean the next response is immediately fresh.

## Next practice session

The notes suggested revisiting debugging and domain-specific knowledge before questions 4 and 5 were completed. Use the next session to repeat those answers aloud, then do a rapid-fire review of all six. Focus on choosing signals for the actual symptom and stating the conditions that would change a decision.

OpenTelemetry Protocol (OTLP) appeared only as an abbreviation example in the source notes; a detailed OpenTelemetry lesson was not part of this session.
