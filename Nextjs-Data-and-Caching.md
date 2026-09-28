# Next.js — data fetching and caching

[← Next.js refresher](Nextjs) · [Rendering](Nextjs-Rendering-and-Routing) · [Mutations](Nextjs-Mutations-Security-and-Performance)

## Fetch close to the server-side data source

An async Server Component can call a server-side data function directly:

```tsx
// Illustrative: implement getProducts and ProductList in your application.
export default async function Page() {
  const products = await getProducts();
  return <ProductList products={products} />;
}
```

A client `useEffect` is not required for this initial server fetch. Direct database access is possible from server code, subject to authorization, connection handling and deployment constraints. Do not call your own HTTP endpoint from a Server Component when a shared server-side function serves the purpose more directly. [Fetching data](https://nextjs.org/docs/app/getting-started/fetching-data).

## Avoid unnecessary waterfalls

If two operations are independent:

```ts
const [user, products] = await Promise.all([
  getUser(),
  getProducts(),
]);
```

If products depend on the user’s authorization or identifier, that dependency may require sequencing. `Promise.all` also fails if one input rejects; decide whether the page requires both results or should isolate a section with its own error/loading behavior. Parallelism does not make either operation intrinsically faster—it removes avoidable waiting between them.

## Identify the cache model first

Record the **Next.js version**, **router**, **hosting setup** and **Cache Components setting**. **In the modern App Router, `fetch` responses are not cached by default; opt in deliberately.** Also distinguish cached data from cached route output and the browser’s navigation cache. [Fetching reference](https://nextjs.org/docs/app/getting-started/fetching-data).

| Model | What to recognize |
| --- | --- |
| Cache Components enabled | Opt in with `cacheComponents: true`; use `use cache`, `cacheLife` and tags where appropriate, with Suspense for request-time work |
| Cache Components disabled / earlier applications | Follow that version’s fetch and route caching APIs; explicit fetch caching and time-based revalidation are common patterns |

Do not combine configuration snippets from different models without checking support. [Cache Components upgrade guidance](https://nextjs.org/docs/app/guides/upgrading/version-16) · [use cache](https://nextjs.org/docs/app/api-reference/directives/use-cache) · [Previous cache model](https://nextjs.org/docs/app/guides/caching-without-cache-components).

## Explicit caching examples

These are server-side examples using a placeholder upstream API. Replace the URL with your real data source. A relative URL such as `/api/products` does not provide an origin to a server-side fetch; prefer direct server data access for your own application rather than a loopback HTTP request.

### Without Cache Components

Choose one policy:

```ts
// Explicit persistent data caching.
const response = await fetch('https://api.example.com/products', {
  cache: 'force-cache',
});
if (!response.ok) throw new Error('Could not load products');
const products = await response.json();
```

```ts
// Alternatively, opt into caching with timed revalidation.
const response = await fetch('https://api.example.com/products', {
  next: { revalidate: 3600 },
});
if (!response.ok) throw new Error('Could not load products');
const products = await response.json();
```

The second policy allows reuse with a one-hour revalidation interval; it is not a timer that guarantees a background refresh exactly every hour. [Server fetch reference](https://nextjs.org/docs/app/api-reference/functions/fetch).

An uncached fetch is also not a universal guarantee that every browser visit sees newly fetched data: prerendered output, client navigation caches or upstream caches may still matter. Check the route’s rendering behavior as well as its data cache. [Rendering and fetch distinction](https://nextjs.org/docs/15/app/getting-started/fetching-data).

### With Cache Components enabled

```ts
// next.config.ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = { cacheComponents: true };
export default nextConfig;
```

```ts
// app/lib/products.ts
import { cacheLife, cacheTag } from 'next/cache';

export async function getProducts() {
  'use cache';
  cacheLife('hours'); // Illustrative built-in profile; choose for your needs.
  cacheTag('products');

  const response = await fetch('https://api.example.com/products');
  if (!response.ok) throw new Error('Could not load products');
  return response.json();
}
```

This caches the function’s parsed result. Validate the upstream payload’s shape where appropriate. `cacheLife('hours')` selects a profile with multiple lifetime settings, not an exact one-hour hard-expiry promise. [cacheLife](https://nextjs.org/docs/app/api-reference/functions/cacheLife).

`use cache` can apply to functions, components or file exports. A page-level directive does not automatically cache every layout and all request-time work in the route; scope matters. [use cache](https://nextjs.org/docs/app/api-reference/directives/use-cache).

After an authorized write or verified webhook, `revalidateTag('products', 'max')` marks the associated data stale for background revalidation. Use the policy table below to choose between that behavior, immediate expiry and route invalidation.

## Freshness and invalidation

**Time To Live (TTL)** is a useful freshness concept, but framework revalidation may use stale-while-revalidate rather than a hard deletion at a deadline. Tie the policy to business tolerance.

| Need | Current API example | Behavior |
| --- | --- | --- |
| Shared data can refresh in the background | `revalidateTag('products', 'max')` | Marks tagged entries stale; a later visitor may receive stale data while refresh runs |
| Read your own completed write in a Server Action | `updateTag('products')` | Expires tagged data so the next read waits for fresh data |
| Revalidate a route | `revalidatePath('/products')` | Route-scoped invalidation; timing depends on where it is called |

The original single-argument `revalidateTag('products')` example is deprecated in current guidance. Explicit invalidation is not synonymous with immediately returning fresh data to every user. [revalidateTag](https://nextjs.org/docs/app/api-reference/functions/revalidateTag) · [updateTag](https://nextjs.org/docs/app/api-reference/functions/updateTag) · [revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidatePath).

For the existing code examples and webhook distinctions, see [Next.js revalidation reference](Elastic-Nextjs-Revalidation). For general edge/server/browser cache concepts, see [Caching fundamentals](Elastic-Caching-Fundamentals).

## Example: a product page

Cache public descriptions if their freshness requirement allows it. Give price and stock separate policies, including relevant region/currency variants. Isolate slow fresh sections instead of unnecessarily blocking all content. Never serve one user’s private response through a shared public cache, and recheck authoritative transaction values at checkout.

**Interview line:** “I choose caching from acceptable staleness and personalization, invalidate after successful updates, and verify the actual cache behavior in the deployed environment.”
