# Tutorial 10: Headers & Cache Control

**Phase:** Advanced (Week 3)
**Difficulty:** Advanced
**Duration:** 2-3 hours
**Prerequisites:** Tutorials 1-9

## Learning Objectives

By the end of this tutorial, you will:

1. Understand HTTP caching and Cache-Control headers
2. Use the headers() export function in routes
3. Implement cache strategies for different content types
4. Handle header merging in nested routes
5. Set CDN caching policies
6. Optimize performance with proper caching

## Why Headers Matter

**Headers control:**
- **Caching** - How long browsers/CDNs cache responses
- **Security** - CSP, CORS, HSTS, etc.
- **Performance** - Compression, early hints, etc.
- **Metadata** - Content-Type, ETags, etc.

**Good caching = Faster app + Lower server costs**

## Cache-Control Header Basics

### Common Directives

```
Cache-Control: max-age=3600                    # Cache for 1 hour
Cache-Control: max-age=3600, must-revalidate   # Revalidate after 1 hour
Cache-Control: max-age=3600, s-maxage=86400    # Browser 1hr, CDN 24hr
Cache-Control: no-cache                        # Always revalidate
Cache-Control: no-store                        # Never cache
Cache-Control: public                          # Can be cached by anyone
Cache-Control: private                         # Only browser can cache
```

### What They Mean

| Directive | Meaning | Use Case |
|-----------|---------|----------|
| `max-age=N` | Cache for N seconds | Static assets, API responses |
| `s-maxage=N` | CDN cache time (overrides max-age) | Public content |
| `must-revalidate` | Must check server after max-age | Ensure freshness |
| `no-cache` | Revalidate on every request | Dynamic content |
| `no-store` | Never cache | Sensitive data |
| `public` | Cacheable by proxies/CDNs | Public content |
| `private` | Only browser caches | User-specific data |
| `immutable` | Never changes (with hash in URL) | Hashed assets |

## Setting Headers in Remix

### Method 1: In Loader/Action Response

```typescript
export async function loader({}: LoaderFunctionArgs) {
  const data = await getData();

  return json(data, {
    headers: {
      'Cache-Control': 'public, max-age=3600', // Cache 1 hour
    },
  });
}
```

### Method 2: With headers() Function

```typescript
import { type HeadersFunction } from '@remix-run/node';

export const headers: HeadersFunction = ({ loaderHeaders }) => {
  return {
    'Cache-Control': loaderHeaders.get('Cache-Control') || 'no-cache',
  };
};

export async function loader() {
  return json(data, {
    headers: {
      'Cache-Control': 'public, max-age=3600',
    },
  });
}
```

## Header Merging in Nested Routes

**Problem:** When routes are nested, which headers win?

```
Route Tree:
┌─────────────┐
│    root     │  headers()
└─────────────┘
       │
┌─────────────┐
│    posts    │  headers()
└─────────────┘
       │
┌─────────────┐
│ posts.$id   │  headers()  ← Which headers are used?
└─────────────┘
```

**Answer:** By default, **only the leaf route's headers** are used.

### Default Behavior (Leaf Only)

```typescript
// app/root.tsx
export const headers: HeadersFunction = () => ({
  'Cache-Control': 'public, max-age=3600',
});

// app/routes/posts.$id.tsx
export const headers: HeadersFunction = () => ({
  'Cache-Control': 'public, max-age=60',
});

// Result: Only posts.$id headers are used (max-age=60)
```

### Custom Merging

```typescript
// app/routes/posts.$id.tsx
export const headers: HeadersFunction = ({
  loaderHeaders,
  parentHeaders,
  actionHeaders,
}) => {
  return {
    // Prefer loader, fallback to parent
    'Cache-Control':
      loaderHeaders.get('Cache-Control') ||
      parentHeaders.get('Cache-Control') ||
      'no-cache',
    // Merge custom headers
    'X-Custom-Header': parentHeaders.get('X-Custom-Header'),
  };
};
```

## Caching Strategies

### 1. Static Content (Long Cache)

```typescript
// Public images, fonts, static data
export async function loader({}: LoaderFunctionArgs) {
  const staticData = getStaticData();

  return json(staticData, {
    headers: {
      'Cache-Control': 'public, max-age=31536000, immutable',
      // 1 year cache, never changes
    },
  });
}
```

**Use for:**
- Static images
- Fonts
- Hashed assets (e.g., `bundle.abc123.js`)
- Data that never changes

### 2. Semi-Static Content (Medium Cache)

```typescript
// Blog posts, product listings
export async function loader({ params }: LoaderFunctionArgs) {
  const post = await getPost(params.slug);

  return json(post, {
    headers: {
      'Cache-Control': 'public, max-age=3600, s-maxage=86400',
      // Browser: 1 hour, CDN: 24 hours
    },
  });
}
```

**Use for:**
- Blog posts
- Product pages
- News articles
- Content that updates occasionally

### 3. Dynamic Content (Short Cache)

```typescript
// User dashboards, personalized content
export async function loader({ request }: LoaderFunctionArgs) {
  const user = await getUser(request);
  const dashboard = await getDashboard(user.id);

  return json(dashboard, {
    headers: {
      'Cache-Control': 'private, max-age=60',
      // Only user's browser caches, 1 minute
    },
  });
}
```

**Use for:**
- User profiles
- Dashboards
- Shopping carts
- Personalized content

### 4. Always Fresh (No Cache)

```typescript
// Admin panels, payment forms
export async function loader({}: LoaderFunctionArgs) {
  const sensitiveData = await getSensitiveData();

  return json(sensitiveData, {
    headers: {
      'Cache-Control': 'no-store, no-cache, must-revalidate',
      // Never cache, always fetch fresh
    },
  });
}
```

**Use for:**
- Admin panels
- Payment forms
- Real-time data
- Sensitive information

### 5. Stale-While-Revalidate

```typescript
// Show stale content instantly, update in background
export async function loader({}: LoaderFunctionArgs) {
  const news = await getLatestNews();

  return json(news, {
    headers: {
      'Cache-Control': 'public, max-age=60, stale-while-revalidate=3600',
      // Fresh for 1 min, serve stale for 1 hour while revalidating
    },
  });
}
```

**Use for:**
- News feeds
- Social media timelines
- Frequently updated content
- When stale data is acceptable temporarily

## Practical Example: Blog with Optimal Caching

```typescript
// app/routes/blog._index.tsx - Blog list
export const headers: HeadersFunction = () => ({
  'Cache-Control': 'public, max-age=300, s-maxage=3600',
  // Browser: 5 min, CDN: 1 hour
});

export async function loader() {
  const posts = await getRecentPosts();
  return json({ posts });
}

export default function BlogIndex() {
  const { posts } = useLoaderData<typeof loader>();
  return (
    <div>
      <h1>Blog Posts</h1>
      {posts.map((post) => (
        <article key={post.slug}>
          <h2>{post.title}</h2>
          <Link to={`/blog/${post.slug}`}>Read more</Link>
        </article>
      ))}
    </div>
  );
}
```

```typescript
// app/routes/blog.$slug.tsx - Individual post
export const headers: HeadersFunction = ({ loaderHeaders }) => {
  // Respect loader's cache headers
  return {
    'Cache-Control': loaderHeaders.get('Cache-Control')!,
  };
};

export async function loader({ params }: LoaderFunctionArgs) {
  const post = await getPost(params.slug);

  if (!post) {
    throw new Response('Not found', { status: 404 });
  }

  return json(
    { post },
    {
      headers: {
        'Cache-Control': 'public, max-age=3600, s-maxage=86400',
        // Browser: 1 hour, CDN: 24 hours
        ETag: post.updatedAt, // For conditional requests
      },
    }
  );
}

export default function BlogPost() {
  const { post } = useLoaderData<typeof loader>();
  return (
    <article>
      <h1>{post.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: post.content }} />
    </article>
  );
}
```

## ETags and Conditional Requests

ETags allow browsers to make conditional requests.

### Setting ETags

```typescript
export async function loader({ params, request }: LoaderFunctionArgs) {
  const post = await getPost(params.slug);

  const etag = `"${post.updatedAt}"`;
  const ifNoneMatch = request.headers.get('If-None-Match');

  // If content hasn't changed, return 304 Not Modified
  if (ifNoneMatch === etag) {
    return new Response(null, {
      status: 304,
      headers: {
        ETag: etag,
        'Cache-Control': 'public, max-age=3600',
      },
    });
  }

  // Content changed, return full response
  return json(
    { post },
    {
      headers: {
        ETag: etag,
        'Cache-Control': 'public, max-age=3600',
      },
    }
  );
}
```

**Benefits:**
- Reduces bandwidth (304 response has no body)
- Faster response times
- Still validates freshness

## Vary Header

The `Vary` header tells caches which request headers affect the response.

```typescript
export async function loader({ request }: LoaderFunctionArgs) {
  const acceptLanguage = request.headers.get('Accept-Language');
  const content = await getLocalizedContent(acceptLanguage);

  return json(content, {
    headers: {
      'Cache-Control': 'public, max-age=3600',
      Vary: 'Accept-Language',
      // Cache separately for each language
    },
  });
}
```

**Common Vary values:**
- `Accept-Language` - Different languages
- `Accept-Encoding` - Compressed vs uncompressed
- `User-Agent` - Mobile vs desktop
- `Cookie` - Logged in vs logged out (use with caution!)

## CDN Integration

### Cloudflare

```typescript
export async function loader() {
  return json(data, {
    headers: {
      'Cache-Control': 'public, max-age=3600',
      'CDN-Cache-Control': 'max-age=86400', // Cloudflare-specific
    },
  });
}
```

### Vercel

```typescript
export async function loader() {
  return json(data, {
    headers: {
      'Cache-Control': 'public, max-age=3600, s-maxage=86400',
      'Vercel-CDN-Cache-Control': 'max-age=31536000', // Vercel-specific
    },
  });
}
```

## Security Headers

While not caching-related, security headers are important.

```typescript
// app/root.tsx
export const headers: HeadersFunction = () => ({
  'X-Frame-Options': 'DENY',
  'X-Content-Type-Options': 'nosniff',
  'Referrer-Policy': 'strict-origin-when-cross-origin',
  'Permissions-Policy': 'camera=(), microphone=(), geolocation=()',
  'Content-Security-Policy': "default-src 'self'",
});
```

## Hands-On Exercise: Implement Caching Strategy

**Goal:** Add appropriate caching headers to a blog application.

### Requirements

1. Blog index: 5 min browser cache, 1 hour CDN cache
2. Blog posts: 1 hour browser cache, 24 hour CDN cache
3. User profile: 1 min private cache (no CDN)
4. API endpoint: No cache
5. Use headers() function for custom merging

### Acceptance Criteria

- [ ] `app/routes/blog._index.tsx` with public caching
- [ ] `app/routes/blog.$slug.tsx` with longer CDN cache
- [ ] `app/routes/profile.tsx` with private cache
- [ ] `app/routes/api.data.ts` with no-store
- [ ] headers() functions handle parent/child merging
- [ ] Test with browser DevTools Network tab
- [ ] Cache-Control headers visible in responses

### Starter Template

```typescript
// app/routes/blog._index.tsx
import { json, LoaderFunctionArgs, type HeadersFunction } from '@remix-run/node';
import { useLoaderData, Link } from '@remix-run/react';

export const headers: HeadersFunction = () => ({
  // TODO: Set cache headers
});

export async function loader() {
  const posts = [
    { slug: 'post-1', title: 'First Post' },
    { slug: 'post-2', title: 'Second Post' },
  ];

  return json({ posts });
}

export default function BlogIndex() {
  const { posts } = useLoaderData<typeof loader>();
  return (
    <div>
      <h1>Blog</h1>
      {posts.map((post) => (
        <div key={post.slug}>
          <Link to={`/blog/${post.slug}`}>{post.title}</Link>
        </div>
      ))}
    </div>
  );
}
```

### Solution (Try not to peek!)

<details>
<summary>Click to reveal solution</summary>

```typescript
// app/routes/blog._index.tsx
import { json, LoaderFunctionArgs, type HeadersFunction } from '@remix-run/node';
import { useLoaderData, Link } from '@remix-run/react';

export const headers: HeadersFunction = () => ({
  'Cache-Control': 'public, max-age=300, s-maxage=3600',
  // Browser: 5 minutes, CDN: 1 hour
});

export async function loader() {
  const posts = [
    { slug: 'post-1', title: 'Understanding HTTP Caching' },
    { slug: 'post-2', title: 'Remix Performance Tips' },
    { slug: 'post-3', title: 'CDN Best Practices' },
  ];

  return json({ posts });
}

export default function BlogIndex() {
  const { posts } = useLoaderData<typeof loader>();
  return (
    <div style={{ maxWidth: '800px', margin: '0 auto', padding: '20px' }}>
      <h1>Blog</h1>
      <p style={{ color: '#666', marginBottom: '20px' }}>
        Cache-Control: public, max-age=300, s-maxage=3600
      </p>
      {posts.map((post) => (
        <div
          key={post.slug}
          style={{
            padding: '15px',
            border: '1px solid #ccc',
            marginBottom: '10px',
          }}
        >
          <Link to={`/blog/${post.slug}`}>{post.title}</Link>
        </div>
      ))}
    </div>
  );
}
```

```typescript
// app/routes/blog.$slug.tsx
import { json, LoaderFunctionArgs, type HeadersFunction } from '@remix-run/node';
import { useLoaderData, Link } from '@remix-run/react';

export const headers: HeadersFunction = ({ loaderHeaders, parentHeaders }) => {
  // Merge with parent headers
  return {
    'Cache-Control':
      loaderHeaders.get('Cache-Control') ||
      parentHeaders.get('Cache-Control') ||
      'no-cache',
  };
};

export async function loader({ params }: LoaderFunctionArgs) {
  const posts = {
    'post-1': {
      title: 'Understanding HTTP Caching',
      content: 'HTTP caching is crucial for web performance...',
    },
    'post-2': {
      title: 'Remix Performance Tips',
      content: 'Remix provides excellent performance out of the box...',
    },
    'post-3': {
      title: 'CDN Best Practices',
      content: 'Content Delivery Networks accelerate your site...',
    },
  };

  const post = posts[params.slug as keyof typeof posts];

  if (!post) {
    throw new Response('Not found', { status: 404 });
  }

  return json(
    { post },
    {
      headers: {
        'Cache-Control': 'public, max-age=3600, s-maxage=86400',
        // Browser: 1 hour, CDN: 24 hours
      },
    }
  );
}

export default function BlogPost() {
  const { post } = useLoaderData<typeof loader>();
  return (
    <div style={{ maxWidth: '800px', margin: '0 auto', padding: '20px' }}>
      <Link to="/blog">← Back to Blog</Link>
      <h1>{post.title}</h1>
      <p style={{ color: '#666', marginBottom: '20px' }}>
        Cache-Control: public, max-age=3600, s-maxage=86400
      </p>
      <article>{post.content}</article>
    </div>
  );
}
```

```typescript
// app/routes/profile.tsx
import { json, LoaderFunctionArgs, type HeadersFunction } from '@remix-run/node';
import { useLoaderData } from '@remix-run/react';

export const headers: HeadersFunction = () => ({
  'Cache-Control': 'private, max-age=60',
  // Private cache (no CDN), 1 minute
});

export async function loader({ request }: LoaderFunctionArgs) {
  // Simulate getting user from session
  const user = {
    name: 'John Doe',
    email: 'john@example.com',
    preferences: { theme: 'dark' },
  };

  return json({ user });
}

export default function Profile() {
  const { user } = useLoaderData<typeof loader>();
  return (
    <div style={{ maxWidth: '800px', margin: '0 auto', padding: '20px' }}>
      <h1>Profile</h1>
      <p style={{ color: '#666', marginBottom: '20px' }}>
        Cache-Control: private, max-age=60
      </p>
      <p>Name: {user.name}</p>
      <p>Email: {user.email}</p>
      <p>Theme: {user.preferences.theme}</p>
    </div>
  );
}
```

```typescript
// app/routes/api.data.ts (Resource Route)
import { json, LoaderFunctionArgs } from '@remix-run/node';

export async function loader({}: LoaderFunctionArgs) {
  const data = {
    timestamp: Date.now(),
    value: Math.random(),
  };

  return json(data, {
    headers: {
      'Cache-Control': 'no-store, no-cache, must-revalidate',
      // Never cache - always fresh
    },
  });
}

// No default export = Resource Route
```

</details>

## Testing Cache Headers

### Browser DevTools

1. Open DevTools → Network tab
2. Navigate to route
3. Click request
4. Check "Response Headers" section
5. Look for `Cache-Control`

### curl Command

```bash
curl -I http://localhost:3000/blog/post-1

# Output:
# HTTP/1.1 200 OK
# Content-Type: application/json
# Cache-Control: public, max-age=3600, s-maxage=86400
```

### Cache Behavior

```bash
# First request: Cache MISS
curl -I http://localhost:3000/blog
# X-Cache: MISS

# Second request (within max-age): Cache HIT
curl -I http://localhost:3000/blog
# X-Cache: HIT
```

## Key Takeaways

1. **Headers control caching behavior** - Optimize for your content type
2. **Use headers() function** - For custom merging in nested routes
3. **Different strategies for different content** - Static, dynamic, private
4. **CDN-specific headers** - `s-maxage` for CDN cache
5. **ETags for conditional requests** - Reduce bandwidth
6. **Security headers matter** - Protect against common attacks

## Common Questions

**Q: What's the difference between max-age and s-maxage?**
A: `max-age` is for browsers, `s-maxage` is for shared caches (CDNs). If both are present, CDNs use `s-maxage`.

**Q: When should I use `no-cache` vs `no-store`?**
A: `no-cache` = always revalidate (can use cached version if server says OK). `no-store` = never cache at all.

**Q: How do I invalidate cached content?**
A: Change the URL (versioning/hashing) or use short max-age with must-revalidate.

**Q: Can I cache authenticated requests?**
A: Use `private` instead of `public` - only the user's browser caches, not CDN.

## Congratulations!

You've completed all 10 tutorials in the Remix learning path!

### What You've Learned

**Foundation (Week 1):**
- ✅ Tutorial 1: Loaders for data fetching
- ✅ Tutorial 2: Actions for mutations
- ✅ Tutorial 3: Automatic revalidation

**Intermediate (Week 2):**
- ✅ Tutorial 4: Error handling with ErrorBoundary
- ✅ Tutorial 5: Resource routes for APIs
- ✅ Tutorial 6: Sessions & authentication

**Advanced (Week 3):**
- ✅ Tutorial 7: Optimistic UI with useFetcher
- ✅ Tutorial 8: Parallel data loading & race conditions
- ✅ Tutorial 9: Streaming with defer()
- ✅ Tutorial 10: Headers & cache control

### Next Steps

1. **Build the capstone project** - Apply everything you've learned
2. **Review tutorials** - Revisit concepts that were challenging
3. **Read Remix docs** - Dive deeper into specific topics
4. **Build your own app** - Practice is key!

## Additional Resources

- [Remix Docs: Headers](https://remix.run/docs/en/main/route/headers)
- [MDN: Cache-Control](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control)
- [Web.dev: HTTP Caching](https://web.dev/http-cache/)
- [Cloudflare: Cache Control](https://developers.cloudflare.com/cache/about/cache-control/)
