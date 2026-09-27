# Next.js revalidation

[← Interview questions](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Interview-Prep) · [Caching fundamentals](https://github.com/youneshenniwrites/upskill/wiki/Elastic-Caching-Fundamentals)

Dynamic invalidation means reacting to a known data change instead of relying solely on Time To Live (TTL). The precise refresh behavior depends on the API and cache policy.

## Tag-based refresh

Explicitly cache and tag a server-side fetch:

```ts
const response = await fetch('https://api.example.com/products', {
  cache: 'force-cache',
  next: { tags: ['products'] },
});
```

After an authenticated Content Management System (CMS) webhook confirms a publication, request background revalidation:

```ts
import { revalidateTag } from 'next/cache';

revalidateTag('products', 'max');
```

This marks matching entries stale. On a subsequent visit, stale content may be served while fresh data is fetched. It does **not** guarantee that the next visitor receives fresh data immediately. The old single-argument form is deprecated. [Official revalidateTag reference](https://nextjs.org/docs/app/api-reference/functions/revalidateTag).

## When immediate expiry is required

For a Server Action where the user must see their own completed write:

```ts
'use server';

import { updateTag } from 'next/cache';

export async function updateProduct() {
  // Authenticate, authorize, validate, and persist the change first.
  updateTag('products');
}
```

`updateTag` immediately expires tagged data so the next read waits for fresh data. It is limited to Server Actions; it is not the webhook Route Handler API. [Official updateTag reference](https://nextjs.org/docs/app/api-reference/functions/updateTag).

For a webhook requiring immediate expiry rather than background refresh, current Next.js also supports `revalidateTag('products', { expire: 0 })`. Authenticate the webhook and restrict which tags it can invalidate. [Official revalidateTag reference](https://nextjs.org/docs/app/api-reference/functions/revalidateTag).

## Path-based revalidation

```ts
import { revalidatePath } from 'next/cache';

revalidatePath('/products');
```

Use this to revalidate a specific route. From a Route Handler, regeneration happens on the next visit; it does not proactively rebuild the route at the instant the webhook arrives. Path revalidation is scoped differently from invalidating shared tagged data used across several routes. [Official revalidatePath reference](https://nextjs.org/docs/app/api-reference/functions/revalidatePath).

## Choose the intended behavior

| Need | Approach |
| --- | --- |
| Fast response; short-lived staleness allowed | `revalidateTag(tag, 'max')` |
| Read your own write in a Server Action | `updateTag(tag)` |
| Immediate tag expiry from a webhook | `revalidateTag(tag, { expire: 0 })` |
| Revalidate one route | `revalidatePath(path)` |
| Recover from missed update events | A suitable time-based revalidation policy |

These examples target the current App Router APIs checked on 27 September 2026. Match the implementation to the installed Next.js version and caching configuration. Next.js invalidation does not automatically purge every independent external cache.

**Interview line:** “I’d use time-based revalidation as a safety net and explicit invalidation on updates, choosing background refresh or immediate expiry according to freshness requirements.”
