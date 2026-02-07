# Tutorial 5: Resource Routes - APIs without API folders

**Phase:** Intermediate (Week 2)
**Difficulty:** Intermediate
**Duration:** 2 hours
**Prerequisites:** Tutorials 1-4

## Learning Objectives

By the end of this tutorial, you will:

1. Understand what resource routes are and when to use them
2. Create JSON API endpoints without separate API folders
3. Generate PDFs, images, and other non-HTML responses
4. Build webhook endpoints
5. Know the difference between resource routes and regular routes

## What Are Resource Routes?

**Resource routes** are routes that:
- Have a loader and/or action
- Do NOT export a default component
- Return non-HTML responses (JSON, PDF, images, etc.)

They're Remix's answer to Next.js API routes, but better integrated.

## Next.js vs Remix: API Routes Comparison

### The Next.js Way

```typescript
// pages/api/posts/[id].ts (Next.js API Route)
import type { NextApiRequest, NextApiResponse } from 'next';

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  const { id } = req.query;

  if (req.method === 'GET') {
    const post = await getPost(id as string);
    if (!post) {
      return res.status(404).json({ error: 'Not found' });
    }
    return res.status(200).json(post);
  }

  if (req.method === 'DELETE') {
    await deletePost(id as string);
    return res.status(200).json({ success: true });
  }

  res.status(405).json({ error: 'Method not allowed' });
}
```

**Issues:**
- Separate `/api` folder structure
- Manual method checking
- Manual status codes
- No type inference

### The Remix Way

```typescript
// app/routes/api.posts.$id.ts (Remix Resource Route)
import { json, LoaderFunctionArgs, ActionFunctionArgs } from '@remix-run/node';

// GET requests
export async function loader({ params }: LoaderFunctionArgs) {
  const post = await getPost(params.id);

  if (!post) {
    throw new Response('Not found', { status: 404 });
  }

  return json(post);
}

// DELETE requests
export async function action({ params }: ActionFunctionArgs) {
  await deletePost(params.id);
  return json({ success: true });
}

// No default export = Resource Route
```

**Benefits:**
- Same folder as regular routes
- Method separation built-in (loader = GET, action = POST)
- Consistent error handling
- Type inference works

## Key Differences

| Aspect | Next.js API Routes | Remix Resource Routes |
|--------|-------------------|----------------------|
| **Location** | `/pages/api/` folder | Same `/routes` folder |
| **Method handling** | Manual `if (req.method)` | loader (GET), action (POST/PUT/DELETE) |
| **Return type** | `res.json()` or `res.send()` | Return `Response` or `json()` |
| **Type inference** | None | Full type inference |
| **Error handling** | Manual status codes | Throw responses |
| **Revalidation** | Manual | Automatic (if used with Form) |

## Creating Resource Routes

### Basic JSON API

```typescript
// app/routes/api.users.ts
import { json, LoaderFunctionArgs } from '@remix-run/node';

export async function loader({}: LoaderFunctionArgs) {
  const users = await getAllUsers();
  return json(users);
}

// GET /api/users → Returns JSON array of users
// No component exported, so this is a resource route
```

### Dynamic Route Parameters

```typescript
// app/routes/api.users.$userId.ts
import { json, LoaderFunctionArgs, ActionFunctionArgs } from '@remix-run/node';

// GET /api/users/123
export async function loader({ params }: LoaderFunctionArgs) {
  const user = await getUser(params.userId);

  if (!user) {
    throw new Response('User not found', { status: 404 });
  }

  return json(user);
}

// POST /api/users/123 (update)
// DELETE /api/users/123
export async function action({ request, params }: ActionFunctionArgs) {
  if (request.method === 'DELETE') {
    await deleteUser(params.userId);
    return json({ success: true });
  }

  if (request.method === 'POST') {
    const body = await request.json();
    const updated = await updateUser(params.userId, body);
    return json(updated);
  }

  throw new Response('Method not allowed', { status: 405 });
}
```

### Query Parameters

```typescript
// app/routes/api.search.ts
import { json, LoaderFunctionArgs } from '@remix-run/node';

// GET /api/search?q=remix&limit=10
export async function loader({ request }: LoaderFunctionArgs) {
  const url = new URL(request.url);
  const query = url.searchParams.get('q');
  const limit = parseInt(url.searchParams.get('limit') || '10');

  if (!query) {
    throw json({ error: 'Query parameter required' }, { status: 400 });
  }

  const results = await searchPosts(query, limit);
  return json({ results, query, limit });
}
```

## Non-JSON Responses

### PDF Generation

```typescript
// app/routes/invoices.$id.pdf.ts
import { LoaderFunctionArgs } from '@remix-run/node';
import { generatePDF } from '~/utils/pdf.server';

export async function loader({ params }: LoaderFunctionArgs) {
  const invoice = await getInvoice(params.id);

  if (!invoice) {
    throw new Response('Invoice not found', { status: 404 });
  }

  const pdf = await generatePDF(invoice);

  return new Response(pdf, {
    headers: {
      'Content-Type': 'application/pdf',
      'Content-Disposition': `attachment; filename="invoice-${params.id}.pdf"`,
    },
  });
}

// GET /invoices/123.pdf → Downloads PDF
```

### Image Generation

```typescript
// app/routes/og-image.$slug.png.ts
import { LoaderFunctionArgs } from '@remix-run/node';
import { generateOGImage } from '~/utils/images.server';

export async function loader({ params }: LoaderFunctionArgs) {
  const post = await getPost(params.slug);

  if (!post) {
    throw new Response('Not found', { status: 404 });
  }

  const image = await generateOGImage({
    title: post.title,
    author: post.author,
  });

  return new Response(image, {
    headers: {
      'Content-Type': 'image/png',
      'Cache-Control': 'public, max-age=31536000, immutable',
    },
  });
}

// GET /og-image/my-post.png → Returns PNG image
```

### CSV Export

```typescript
// app/routes/export.users.csv.ts
import { LoaderFunctionArgs } from '@remix-run/node';

export async function loader({}: LoaderFunctionArgs) {
  const users = await getAllUsers();

  // Generate CSV
  const csv = [
    'Name,Email,Created',
    ...users.map((u) => `${u.name},${u.email},${u.createdAt}`),
  ].join('\n');

  return new Response(csv, {
    headers: {
      'Content-Type': 'text/csv',
      'Content-Disposition': 'attachment; filename="users.csv"',
    },
  });
}

// GET /export/users.csv → Downloads CSV file
```

### RSS Feed

```typescript
// app/routes/blog.rss[.]xml.ts
import { LoaderFunctionArgs } from '@remix-run/node';

export async function loader({}: LoaderFunctionArgs) {
  const posts = await getRecentPosts(10);

  const rss = `<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0">
  <channel>
    <title>My Blog</title>
    <link>https://example.com</link>
    <description>Latest blog posts</description>
    ${posts
      .map(
        (post) => `
    <item>
      <title>${post.title}</title>
      <link>https://example.com/blog/${post.slug}</link>
      <description>${post.excerpt}</description>
      <pubDate>${new Date(post.publishedAt).toUTCString()}</pubDate>
    </item>`
      )
      .join('')}
  </channel>
</rss>`;

  return new Response(rss, {
    headers: {
      'Content-Type': 'application/xml',
      'Cache-Control': 'public, max-age=3600',
    },
  });
}

// GET /blog.rss.xml → Returns RSS feed
```

Note: The `[.]` in the filename is Remix's way of handling literal dots in route segments.

## Webhook Endpoints

### GitHub Webhook

```typescript
// app/routes/webhooks.github.ts
import { json, ActionFunctionArgs } from '@remix-run/node';
import crypto from 'crypto';

function verifySignature(payload: string, signature: string, secret: string) {
  const hmac = crypto.createHmac('sha256', secret);
  const digest = 'sha256=' + hmac.update(payload).digest('hex');
  return crypto.timingSafeEqual(Buffer.from(digest), Buffer.from(signature));
}

export async function action({ request }: ActionFunctionArgs) {
  // Verify webhook signature
  const signature = request.headers.get('x-hub-signature-256');
  const payload = await request.text();

  if (!signature || !verifySignature(payload, signature, process.env.GITHUB_WEBHOOK_SECRET!)) {
    throw new Response('Invalid signature', { status: 401 });
  }

  const event = JSON.parse(payload);

  // Handle different event types
  switch (request.headers.get('x-github-event')) {
    case 'push':
      await handlePushEvent(event);
      break;
    case 'pull_request':
      await handlePREvent(event);
      break;
    default:
      console.log('Unhandled event type');
  }

  return json({ received: true });
}
```

### Stripe Webhook

```typescript
// app/routes/webhooks.stripe.ts
import { json, ActionFunctionArgs } from '@remix-run/node';
import Stripe from 'stripe';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);

export async function action({ request }: ActionFunctionArgs) {
  const signature = request.headers.get('stripe-signature');
  const payload = await request.text();

  if (!signature) {
    throw new Response('No signature', { status: 400 });
  }

  try {
    const event = stripe.webhooks.constructEvent(
      payload,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    );

    switch (event.type) {
      case 'payment_intent.succeeded':
        await handlePaymentSuccess(event.data.object);
        break;
      case 'customer.subscription.deleted':
        await handleSubscriptionCanceled(event.data.object);
        break;
    }

    return json({ received: true });
  } catch (err) {
    throw new Response(`Webhook error: ${err.message}`, { status: 400 });
  }
}
```

## Advanced Patterns

### 1. CORS Headers for Public APIs

```typescript
// app/routes/api.public.ts
import { json, LoaderFunctionArgs } from '@remix-run/node';

export async function loader({ request }: LoaderFunctionArgs) {
  const data = await getPublicData();

  return json(data, {
    headers: {
      'Access-Control-Allow-Origin': '*',
      'Access-Control-Allow-Methods': 'GET, OPTIONS',
      'Access-Control-Allow-Headers': 'Content-Type',
    },
  });
}

// Handle preflight requests
export async function action({ request }: ActionFunctionArgs) {
  if (request.method === 'OPTIONS') {
    return new Response(null, {
      headers: {
        'Access-Control-Allow-Origin': '*',
        'Access-Control-Allow-Methods': 'GET, OPTIONS',
        'Access-Control-Allow-Headers': 'Content-Type',
      },
    });
  }

  throw new Response('Method not allowed', { status: 405 });
}
```

### 2. Rate Limiting

```typescript
// app/routes/api.limited.ts
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { rateLimit } from '~/utils/rate-limit.server';

export async function loader({ request }: LoaderFunctionArgs) {
  const ip = request.headers.get('x-forwarded-for') || 'unknown';

  const { success, limit, remaining, reset } = await rateLimit(ip);

  if (!success) {
    throw new Response('Rate limit exceeded', {
      status: 429,
      headers: {
        'X-RateLimit-Limit': limit.toString(),
        'X-RateLimit-Remaining': '0',
        'X-RateLimit-Reset': reset.toString(),
        'Retry-After': '60',
      },
    });
  }

  const data = await getSensitiveData();

  return json(data, {
    headers: {
      'X-RateLimit-Limit': limit.toString(),
      'X-RateLimit-Remaining': remaining.toString(),
      'X-RateLimit-Reset': reset.toString(),
    },
  });
}
```

### 3. Authenticated API Endpoints

```typescript
// app/routes/api.protected.ts
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { requireUser } from '~/utils/auth.server';

export async function loader({ request }: LoaderFunctionArgs) {
  // Throws if not authenticated
  const user = await requireUser(request);

  const data = await getUserData(user.id);
  return json(data);
}
```

## When to Use Resource Routes vs Actions

### Use Resource Routes when:
- Building a public JSON API
- Generating files (PDFs, images, CSV)
- Handling webhooks from external services
- Creating RSS feeds or sitemaps
- Need a specific URL structure for APIs

### Use Actions when:
- Form submissions from your own UI
- Data mutations that update page data
- Want automatic revalidation
- Building interactive features (not APIs)

## Practical Example: Complete API for Todo App

```typescript
// app/routes/api.todos.ts - List and create todos
import { json, LoaderFunctionArgs, ActionFunctionArgs } from '@remix-run/node';

// GET /api/todos
export async function loader({}: LoaderFunctionArgs) {
  const todos = await getTodos();
  return json({ todos });
}

// POST /api/todos
export async function action({ request }: ActionFunctionArgs) {
  if (request.method !== 'POST') {
    throw new Response('Method not allowed', { status: 405 });
  }

  const body = await request.json();

  if (!body.title) {
    throw json({ error: 'Title required' }, { status: 400 });
  }

  const todo = await createTodo({ title: body.title });
  return json({ todo }, { status: 201 });
}
```

```typescript
// app/routes/api.todos.$id.ts - Get, update, delete specific todo
import { json, LoaderFunctionArgs, ActionFunctionArgs } from '@remix-run/node';

// GET /api/todos/123
export async function loader({ params }: LoaderFunctionArgs) {
  const todo = await getTodo(params.id);

  if (!todo) {
    throw new Response('Todo not found', { status: 404 });
  }

  return json({ todo });
}

// PUT /api/todos/123 or DELETE /api/todos/123
export async function action({ request, params }: ActionFunctionArgs) {
  const id = params.id;

  if (request.method === 'PUT') {
    const body = await request.json();
    const updated = await updateTodo(id, body);
    return json({ todo: updated });
  }

  if (request.method === 'DELETE') {
    await deleteTodo(id);
    return json({ success: true });
  }

  throw new Response('Method not allowed', { status: 405 });
}
```

## Hands-On Exercise: Build a Weather API Resource Route

**Goal:** Create a resource route that fetches weather data and returns JSON.

### Requirements

Create a resource route at `app/routes/api.weather.$city.ts` that:

1. Fetches weather from OpenWeatherMap API (or similar free API)
2. Returns JSON with: city, temperature, description, humidity
3. Handles city not found (404)
4. Handles API errors (500)
5. Adds appropriate caching headers
6. No default component export (resource route)

### Acceptance Criteria

- [ ] Route file created at `app/routes/api.weather.$city.ts`
- [ ] Loader fetches weather data from external API
- [ ] Returns JSON response with weather data
- [ ] Throws 404 if city not found
- [ ] Throws 500 if API fails
- [ ] Includes Cache-Control headers
- [ ] No default component exported
- [ ] GET `/api/weather/London` returns weather JSON
- [ ] GET `/api/weather/InvalidCity` returns 404

### Starter Template

```typescript
// app/routes/api.weather.$city.ts
import { json, LoaderFunctionArgs } from '@remix-run/node';

interface WeatherData {
  city: string;
  temperature: number;
  description: string;
  humidity: number;
}

export async function loader({ params }: LoaderFunctionArgs) {
  // TODO: Get city from params
  // TODO: Fetch from weather API (use https://wttr.in/${city}?format=j1 for free weather)
  // TODO: Parse response
  // TODO: Handle errors (404, 500)
  // TODO: Return JSON with caching headers
}

// No default export - this is a resource route
```

### Solution (Try not to peek!)

<details>
<summary>Click to reveal solution</summary>

```typescript
// app/routes/api.weather.$city.ts
import { json, LoaderFunctionArgs } from '@remix-run/node';

interface WeatherData {
  city: string;
  temperature: number;
  description: string;
  humidity: number;
}

export async function loader({ params }: LoaderFunctionArgs) {
  const { city } = params;

  if (!city) {
    throw json({ error: 'City parameter required' }, { status: 400 });
  }

  try {
    // Using wttr.in free weather API
    const res = await fetch(`https://wttr.in/${encodeURIComponent(city)}?format=j1`);

    if (res.status === 404) {
      throw new Response(
        JSON.stringify({ error: 'City not found' }),
        { status: 404, headers: { 'Content-Type': 'application/json' } }
      );
    }

    if (!res.ok) {
      throw new Response(
        JSON.stringify({ error: 'Weather service error' }),
        { status: 500, headers: { 'Content-Type': 'application/json' } }
      );
    }

    const data = await res.json();
    const current = data.current_condition[0];

    const weatherData: WeatherData = {
      city,
      temperature: parseInt(current.temp_C),
      description: current.weatherDesc[0].value,
      humidity: parseInt(current.humidity),
    };

    return json(weatherData, {
      headers: {
        'Cache-Control': 'public, max-age=1800', // Cache for 30 minutes
      },
    });
  } catch (error) {
    // Re-throw Response errors
    if (error instanceof Response) {
      throw error;
    }

    // Network or parsing errors
    throw new Response(
      JSON.stringify({ error: 'Failed to fetch weather data' }),
      { status: 500, headers: { 'Content-Type': 'application/json' } }
    );
  }
}

// No default export = Resource Route
```

</details>

## Key Takeaways

1. **Resource routes = no default component export** - Just loader/action
2. **Same folder as regular routes** - No separate `/api` directory needed
3. **Return any Response type** - JSON, PDF, images, XML, etc.
4. **Perfect for webhooks** - Handle external service callbacks
5. **Use for file generation** - PDFs, images, exports
6. **Consistent error handling** - Throw responses like regular routes

## Common Questions

**Q: Can I have both a component and a resource route at the same path?**
A: No. If you export a default component, it's not a resource route anymore.

**Q: How do I test resource routes?**
A: Use `fetch()` or tools like curl, Postman, or your test framework:
```bash
curl http://localhost:3000/api/weather/London
```

**Q: Can resource routes trigger revalidation?**
A: Only if called via `<Form>` or `useFetcher`. Direct fetch calls won't trigger revalidation.

**Q: What about authentication in resource routes?**
A: Same as regular routes - check request headers, cookies, etc. in your loader/action.

## Next Steps

Move on to **Tutorial 6: Sessions & Authentication** to learn how Remix handles user sessions and auth.

## Additional Resources

- [Remix Docs: Resource Routes](https://remix.run/docs/en/main/guides/resource-routes)
- [Remix Docs: File Uploads](https://remix.run/docs/en/main/guides/file-uploads)
- [Video: Building APIs with Remix](https://www.youtube.com/watch?v=7T7xXNa5yTs)
