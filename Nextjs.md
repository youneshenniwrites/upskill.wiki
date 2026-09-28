# Next.js — senior-level refresher

[← Upskill home](Home) · [Rendering and routing](Nextjs-Rendering-and-Routing) · [Data and caching](Nextjs-Data-and-Caching) · [Mutations, security and performance](Nextjs-Mutations-Security-and-Performance)

A focused review based on the original Apple Notes. Start here before an interview; follow the extras when you need a concrete explanation or example.

## If you remember only five things

1. App Router pages and layouts are Server Components by default.
2. Add narrow Client Component boundaries for state, effects, event handlers and browser APIs.
3. Fetch on the server where appropriate, and parallelize independent work.
4. Choose caching and revalidation deliberately from freshness and personalization requirements.
5. Measure browser JavaScript, request waterfalls, backend latency and real-user experience together.

**Interview line:** “I start with the user experience and data requirements: can this be cached, does it need personalization, how fresh must it be, and does it require browser interaction? Then I keep server work on the server and introduce client boundaries where needed.”

## Quick revision map

| Topic | What to say | Extras |
| --- | --- | --- |
| Server vs Client Components | Keep the interactive boundary small; Client Components can still be pre-rendered | [Rendering](Nextjs-Rendering-and-Routing) |
| App vs Pages Router | App Router uses `app/`; Pages Router uses `pages/` and remains supported | [Routing](Nextjs-Rendering-and-Routing) |
| Data fetching | Async Server Components can fetch directly without a client effect | [Data](Nextjs-Data-and-Caching) |
| Waterfalls | Run independent requests concurrently; respect genuine dependencies | [Parallel fetching](Nextjs-Data-and-Caching#avoid-unnecessary-waterfalls) |
| Rendering strategy | Separate component placement from when rendering happens | [Rendering](Nextjs-Rendering-and-Routing) |
| Caching | State the version and cache model; server-side does not automatically mean cached | [Caching](Nextjs-Data-and-Caching) |
| Server Actions | Server-side mutation entry points still require validation and authorization | [Mutations](Nextjs-Mutations-Security-and-Performance) |
| Route Handlers | HTTP endpoints for APIs, webhooks and external clients | [Mutations](Nextjs-Mutations-Security-and-Performance) |
| Hydration | Initial server and browser output must agree | [Hydration](Nextjs-Rendering-and-Routing#hydration) |
| Loading and errors | Use segment boundaries and explicit expected-error handling | [Routing](Nextjs-Rendering-and-Routing) |
| State | Keep UI state local, share only what needs sharing, and distinguish server data from client state | [State](Nextjs-Mutations-Security-and-Performance#state-management) |
| Performance | Diagnose the slow part of the journey before optimizing | [Performance](Nextjs-Mutations-Security-and-Performance#performance-checklist) |

## Common traps

- “Client Components render only in the browser.” They can participate in the initial server-rendered output.
- “A Server Component runs afresh on every request.” It may participate in prerendered or cached output.
- “Every server fetch is cached.” Defaults and behavior depend on the version and cache configuration.
- “Revalidation always makes the next response fresh.” Background refresh can serve stale data first.
- “TypeScript validates incoming data.” Types do not replace runtime checks.
- “A hidden button protects the action.” Authorization belongs on the server too.

## A 45-minute revision session

| Time | Focus |
| --- | --- |
| 0–10 minutes | Explain server/client boundaries, hydration and the two routers |
| 10–25 minutes | Walk through fetching, parallel work, caching and invalidation |
| 25–35 minutes | Explain a secure mutation and loading/error behavior |
| 35–45 minutes | Diagnose a slow checkout and rehearse an experience example |

## Prepare your experience story

The source notes suggest a legacy-checkout migration as an example. Structure your own account around **context → your contribution → technical choice → verification → outcome**. Explain what you personally changed, how you checked performance and correctness, and how rollout risk was controlled. Use employer names, brand names and measured outcomes only when you can substantiate them; this page does not treat the source’s suggested wording or quiz scores as verified evidence.

Related: [Elastic interview prep](Elastic-Interview-Prep) · [Safe release extras](Elastic-Debugging-and-Safe-Releases#deploy-vs-release) · [OpenTelemetry](OpenTelemetry).

The guides focus on the modern App Router. Version-sensitive references were checked on 28 September 2026; check your installed version and whether Cache Components is enabled before applying a snippet.
