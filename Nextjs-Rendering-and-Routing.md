# Next.js — rendering and routing

[← Next.js refresher](Nextjs) · [Data and caching](Nextjs-Data-and-Caching)

## Server and Client Components

Pages and layouts in the App Router default to Server Components. They can access server-side data sources without sending their implementation to the browser. Use Client Components for state, effects, handlers and browser APIs.

`'use client'` establishes a module boundary: its imported dependencies enter the client module graph. Place it near interactive leaves rather than adding it to the whole page. Server-rendered content can be passed into a client wrapper through props such as `children`.

Client Components can be pre-rendered on the server for the initial page load, then hydrated in the browser. Their props crossing the server/client boundary must be serializable by React. Never pass secrets simply because they originated in a Server Component. [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components).

## Two different decisions

| Decision | Question |
| --- | --- |
| Server vs Client Component | Where does component logic run, and does it need browser interactivity? |
| Prerendered/cached vs request-time rendering | When is output computed, and what freshness or user context does it require? |

Stable public content can be prepared ahead of requests and reused. Personalized or fresh data may need request-time work. A page can combine reusable content with streamed dynamic sections; these are not necessarily whole-application choices. See [data and cache models](Nextjs-Data-and-Caching).

## App Router and Pages Router

| Router | Location | Core approach |
| --- | --- | --- |
| App Router | `app/` | Server Components, nested layouts and streaming conventions |
| Pages Router | `pages/` | Page-based routing, with data APIs such as `getStaticProps` and `getServerSideProps` |

The Pages Router remains supported. Recognize which router a codebase uses before suggesting APIs or migration work. [Pages Router documentation](https://nextjs.org/docs/pages).

## Route structure

```text
app/
  layout.tsx
  flights/
    layout.tsx
    loading.tsx
    error.tsx
    [id]/
      page.tsx
      not-found.tsx
  api/
    products/
      route.ts
```

`[id]` is a dynamic URL segment; this alone does not mean every visit must use request-time rendering. A layout wraps descendant routes and supports persistent shared UI during navigation. [Layouts and pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages).

In current App Router versions, route parameters are asynchronous:

```tsx
// app/flights/[id]/page.tsx
export default async function Page({
  params,
}: {
  params: Promise<{ id: string }>
}) {
  const { id } = await params;
  return <h1>Flight {id}</h1>;
}
```

Validate identifiers before using them for data access. [Dynamic route segments](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes).

## Loading and error boundaries

- `loading.tsx` provides a segment loading fallback through a Suspense boundary.
- A more focused `<Suspense>` boundary can let a slow section stream without delaying the entire page.
- `error.tsx` is a Client Component error boundary for its nested content. It does not catch errors thrown by the same segment’s layout; those need a boundary above it.
- `not-found.tsx` provides a not-found interface when the route calls `notFound()`.
- Model expected validation failures explicitly. A render error boundary does not replace error handling in event handlers or every asynchronous callback.

[Loading UI](https://nextjs.org/docs/app/api-reference/file-conventions/loading) · [Error handling](https://nextjs.org/docs/app/getting-started/error-handling).

## Hydration

Hydration lets React attach client behavior to matching server-rendered HTML. A mismatch means the initial browser render disagrees with that HTML.

Common triggers include `Date.now()`, `Math.random()`, invalid HTML nesting, locale differences, or branching on `window` during the initial render. Use a stable initial value shared between server and browser, or move genuinely browser-only reads to an effect after hydration. Disabling server rendering may suit a specific browser-only widget, but is not a default fix for mismatches. [Hydration mismatch guidance](https://nextjs.org/docs/messages/react-hydration-error).
