# Next.js — mutations, security and performance

[← Next.js refresher](Nextjs) · [Data and caching](Nextjs-Data-and-Caching) · [Rendering](Nextjs-Rendering-and-Routing)

## Server Actions vs Route Handlers

| Tool | Typical use | Remember |
| --- | --- | --- |
| Server Action | Mutation invoked by the application’s forms or interactions | A server entry point, not an authorization shortcut |
| Route Handler | HTTP API, webhook or endpoint consumed by another client | Explicit methods, request handling and response contracts |

A Server Action can avoid a separate API route for an application mutation. A Route Handler is appropriate when you need an HTTP endpoint as a contract. Server Functions are asynchronous server-executed functions; “Server Action” commonly refers to their mutation/action use. [Updating data](https://nextjs.org/docs/app/getting-started/updating-data) · [Route Handlers](https://nextjs.org/docs/app/api-reference/file-conventions/route).

```ts
// app/api/products/route.ts — minimal endpoint example
export async function GET() {
  return Response.json({ products: [] });
}
```

A secure mutation follows this sequence:

```text
Authenticate caller
→ parse and validate input
→ authorize access to the specific resource
→ persist the change safely
→ invalidate relevant cache entries
→ return a useful result to the UI
```

Show pending state, prevent accidental repeated submission where appropriate, and handle retries/idempotency for operations where duplication matters. Return actionable expected errors rather than relying solely on an error boundary.

## Calling a Server Action from a form

The following sketch assumes application-specific validation, authentication and persistence helpers exist:

```ts
// app/actions.ts
'use server';

import { revalidatePath } from 'next/cache';
import { requireUser, parseBooking, saveAuthorizedBooking } from './lib/bookings';

export async function updateBooking(formData: FormData) {
  const user = await requireUser();
  const input = parseBooking(formData); // Runtime validation.
  await saveAuthorizedBooking(user, input); // Enforce ownership/permissions.
  revalidatePath('/bookings');
}
```

```tsx
// In a React component; bookingId is supplied by your application.
<form action={updateBooking}>
  <input type="hidden" name="bookingId" value={bookingId} />
  <input name="reference" required />
  <button type="submit">Save booking</button>
</form>
```

Import `updateBooking` from the action module in the component. Next.js handles the server request, but submitted values—including hidden fields—remain untrusted. Add pending and validation-error UI in the real form. [Form mutation walkthrough](https://nextjs.org/learn/dashboard-app/mutating-data).

**Memory line:** Server Action = React application → server mutation. Route Handler = HTTP client → endpoint.

Use Route Handlers for webhooks, mobile clients, third-party integrations or explicit HTTP contracts. If an existing backend already owns a mutation shared by several clients, keep that business logic there; an action may call it rather than duplicating it.

## Security essentials

Keep credentials in server-only code and prevent accidental imports into client modules. Anything returned to a browser can be inspected, including serialized props and action results.

Authenticate and authorize **each** sensitive Server Action and Route Handler. A layout check or hidden button alone does not protect direct calls. Validate untrusted input at runtime using a schema library such as Zod or equivalent checks; TypeScript is not a runtime validator. Check resource ownership as well as login status. [Authentication and authorization guidance](https://nextjs.org/docs/app/guides/authentication).

## State management

- Keep transient UI state close to the component that owns it.
- Use URL state for filters/navigation that should be shareable or survive a reload.
- Fetch server data on the server when suitable; use a client query library when client refetching, optimistic updates or query caching provides value.
- Introduce global client state, such as Redux Toolkit, for genuinely shared client concerns rather than copying every server response into it.

**Interview line:** “I separate server data, URL state and local interaction state before choosing a global state library.”

## Performance checklist

Start with evidence, then choose an optimization:

| Observation | Investigate |
| --- | --- |
| Main content appears late | Server response time, request waterfalls, critical images and fonts |
| Interactions feel slow | Main-thread work, client JavaScript, hydration and expensive rendering |
| Layout jumps | Image dimensions, reserved space and late-inserted content |
| Backend requests are slow | Queries, dependencies, caching and unnecessary sequential work |
| Too much JavaScript loads | Client boundaries, dependencies, bundle analysis and deferred noncritical widgets |

Use route splitting and lazy imports where they reduce meaningful initial work. Optimize images, but do not lazily load the critical hero image blindly. Measure before adding memoization or chasing rerenders.

Track Real User Monitoring (RUM), Core Web Vitals and Application Performance Monitoring (APM) together. Largest Contentful Paint (LCP) concerns loading, Interaction to Next Paint (INP) responsiveness, and Cumulative Layout Shift (CLS) visual stability. [Metrics and thresholds](OpenTelemetry#core-web-vitals) · [Diagnosis walkthrough](OTel-Checkout-Walkthrough).

**Interview line:** “Performance is more than bundle size. I look at network waterfalls, browser execution, hydration, backend latency and the experience of affected real users.”

## Practise on a small route

Build a product page with a server-fetched description and a small interactive selector. Add a deliberately slow independent section behind Suspense, a validated mutation and a cache refresh. Verify pending, validation, not-found and unexpected-error states. Compare browser requests and JavaScript before and after moving the interactive boundary.

For production exposure, use the existing [deploy vs release guidance](Elastic-Debugging-and-Safe-Releases#deploy-vs-release).
