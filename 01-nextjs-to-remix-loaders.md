# Tutorial 1: From Next.js getServerSideProps to Remix loader

**Phase:** Foundation (Week 1)
**Difficulty:** Beginner
**Duration:** 2-3 hours
**Prerequisites:** React, Next.js experience

## Learning Objectives

By the end of this tutorial, you will:

1. Understand how Remix loaders replace Next.js getServerSideProps
2. Know when and why to use loaders vs client-side fetching
3. Be able to type loaders with TypeScript
4. Use the useLoaderData() hook effectively
5. Understand Remix's server/client boundary

## Next.js vs Remix: Data Loading Comparison

### The Next.js Way

```typescript
// pages/products/[id].tsx (Next.js)
import { GetServerSideProps } from 'next';

interface Product {
  id: string;
  name: string;
  price: number;
}

export const getServerSideProps: GetServerSideProps = async (context) => {
  const { id } = context.params;

  // Runs on server on every request
  const res = await fetch(`https://api.example.com/products/${id}`);
  const product = await res.json();

  return {
    props: {
      product,
    },
  };
};

export default function ProductPage({ product }: { product: Product }) {
  return (
    <div>
      <h1>{product.name}</h1>
      <p>${product.price}</p>
    </div>
  );
}
```

### The Remix Way

```typescript
// app/routes/products.$id.tsx (Remix)
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData } from '@remix-run/react';

interface Product {
  id: string;
  name: string;
  price: number;
}

// Export a loader function
export async function loader({ params }: LoaderFunctionArgs) {
  const { id } = params;

  // Runs on server on every request
  const res = await fetch(`https://api.example.com/products/${id}`);
  const product = await res.json();

  // Return JSON data
  return json({ product });
}

// Component automatically gets type inference from loader
export default function ProductPage() {
  const { product } = useLoaderData<typeof loader>();

  return (
    <div>
      <h1>{product.name}</h1>
      <p>${product.price}</p>
    </div>
  );
}
```

## Key Differences

| Aspect | Next.js | Remix |
|--------|---------|-------|
| **Function name** | `getServerSideProps` | `loader` |
| **Export type** | Named export | Named export |
| **Return format** | `{ props: {...} }` | `json({...})` or `Response` |
| **Type inference** | Manual prop typing | Automatic via `typeof loader` |
| **Access data** | Component props | `useLoaderData()` hook |
| **Server/client split** | Implicit | Explicit (loader never runs on client) |

## Why Remix's Approach is Better

### 1. Automatic Type Safety

```typescript
// Next.js - Manual typing required
export default function Page({ product }: { product: Product }) {
  // If you change getServerSideProps return type, TypeScript won't catch it
}

// Remix - Automatic type inference
export default function Page() {
  // TypeScript knows exactly what loader returns
  const data = useLoaderData<typeof loader>();
  // data.product is fully typed automatically
}
```

### 2. No Props Drilling

```typescript
// Next.js - Props must be passed down
export default function Page({ product }: Props) {
  return <ProductDetails product={product} />;
}

function ProductDetails({ product }: { product: Product }) {
  return <ProductReviews product={product} />;
}

// Remix - Any component can access loader data
export default function Page() {
  return <ProductDetails />;
}

function ProductDetails() {
  const { product } = useLoaderData<typeof loader>();
  return <ProductReviews />;
}

function ProductReviews() {
  const { product } = useLoaderData<typeof loader>(); // Same data
}
```

### 3. Clearer Server/Client Boundary

```typescript
// Remix loaders NEVER run on client
// This code is tree-shaken from the client bundle
export async function loader() {
  const db = await connectToDatabase(); // Server-only code
  const secret = process.env.SECRET_KEY; // Safe - never sent to client

  return json({ data: await db.query() });
}

// Component code runs on both server (SSR) and client (hydration)
export default function Page() {
  const data = useLoaderData<typeof loader>();
  // This code runs on both server and client
}
```

## Common Patterns

### 1. Error Handling

```typescript
// Next.js
export const getServerSideProps: GetServerSideProps = async (context) => {
  try {
    const res = await fetch(`/api/product/${context.params.id}`);
    if (!res.ok) {
      return { notFound: true };
    }
    return { props: { product: await res.json() } };
  } catch (error) {
    return { notFound: true };
  }
};

// Remix - Throw responses (more on this in Tutorial 4)
export async function loader({ params }: LoaderFunctionArgs) {
  const res = await fetch(`/api/product/${params.id}`);

  if (!res.ok) {
    throw new Response('Product not found', { status: 404 });
  }

  return json({ product: await res.json() });
}
```

### 2. Redirects

```typescript
// Next.js
export const getServerSideProps: GetServerSideProps = async () => {
  return {
    redirect: {
      destination: '/login',
      permanent: false,
    },
  };
};

// Remix
import { redirect } from '@remix-run/node';

export async function loader() {
  const user = await getUser();

  if (!user) {
    throw redirect('/login');
  }

  return json({ user });
}
```

### 3. Request Headers & Cookies

```typescript
// Next.js
export const getServerSideProps: GetServerSideProps = async (context) => {
  const token = context.req.cookies.token;
  const userAgent = context.req.headers['user-agent'];
  // ...
};

// Remix
export async function loader({ request }: LoaderFunctionArgs) {
  const token = request.headers.get('Cookie');
  const userAgent = request.headers.get('User-Agent');
  // ...
}
```

## Practical Example: Building a Blog Post Page

Let's convert a Next.js blog post page to Remix.

### Next.js Version

```typescript
// pages/blog/[slug].tsx
import { GetServerSideProps } from 'next';
import { marked } from 'marked';

interface Post {
  title: string;
  content: string;
  author: string;
  publishedAt: string;
}

export const getServerSideProps: GetServerSideProps = async (context) => {
  const { slug } = context.params;

  const res = await fetch(`https://cms.example.com/posts/${slug}`);
  const post = await res.json();

  // Process markdown on server
  const htmlContent = marked(post.content);

  return {
    props: {
      post: {
        ...post,
        htmlContent,
      },
    },
  };
};

export default function BlogPost({ post }: { post: Post & { htmlContent: string } }) {
  return (
    <article>
      <h1>{post.title}</h1>
      <p>By {post.author} on {new Date(post.publishedAt).toLocaleDateString()}</p>
      <div dangerouslySetInnerHTML={{ __html: post.htmlContent }} />
    </article>
  );
}
```

### Remix Version

```typescript
// app/routes/blog.$slug.tsx
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData } from '@remix-run/react';
import { marked } from 'marked';

interface Post {
  title: string;
  content: string;
  author: string;
  publishedAt: string;
}

export async function loader({ params }: LoaderFunctionArgs) {
  const { slug } = params;

  const res = await fetch(`https://cms.example.com/posts/${slug}`);

  if (!res.ok) {
    throw new Response('Post not found', { status: 404 });
  }

  const post: Post = await res.json();

  // Process markdown on server
  const htmlContent = marked(post.content);

  return json({
    post: {
      ...post,
      htmlContent,
    },
  });
}

export default function BlogPost() {
  const { post } = useLoaderData<typeof loader>();

  return (
    <article>
      <h1>{post.title}</h1>
      <p>
        By {post.author} on {new Date(post.publishedAt).toLocaleDateString()}
      </p>
      <div dangerouslySetInnerHTML={{ __html: post.htmlContent }} />
    </article>
  );
}
```

## Hands-On Exercise: Convert Your First Route

**Goal:** Convert a Next.js page to a Remix route that fetches and displays data.

### Requirements

Create a Remix route at `app/routes/users.$userId.tsx` that:

1. Fetches user data from JSONPlaceholder API: `https://jsonplaceholder.typicode.com/users/{id}`
2. Displays the user's name, email, and company
3. Handles the case where the user is not found (id > 10)
4. Uses proper TypeScript typing with automatic inference

### Acceptance Criteria

- [ ] Route file created at `app/routes/users.$userId.tsx`
- [ ] Loader function exports and fetches data from API
- [ ] Loader throws 404 response for invalid user IDs
- [ ] Component uses `useLoaderData<typeof loader>()` with type inference
- [ ] Displays: name, email, company name
- [ ] TypeScript shows no errors
- [ ] Navigate to `/users/1` shows user data
- [ ] Navigate to `/users/99` shows 404 error

### Starter Template

```typescript
// app/routes/users.$userId.tsx
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData } from '@remix-run/react';

// TODO: Define User interface based on API response
interface User {
  // Add fields here
}

export async function loader({ params }: LoaderFunctionArgs) {
  // TODO: Extract userId from params
  // TODO: Fetch user from https://jsonplaceholder.typicode.com/users/{id}
  // TODO: Handle not found case (throw 404 response)
  // TODO: Return json with user data
}

export default function UserPage() {
  // TODO: Get data from loader
  // TODO: Display user information

  return (
    <div>
      {/* Your JSX here */}
    </div>
  );
}
```

### Solution (Try not to peek!)

<details>
<summary>Click to reveal solution</summary>

```typescript
// app/routes/users.$userId.tsx
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData } from '@remix-run/react';

interface User {
  id: number;
  name: string;
  email: string;
  company: {
    name: string;
  };
}

export async function loader({ params }: LoaderFunctionArgs) {
  const userId = params.userId;

  const res = await fetch(
    `https://jsonplaceholder.typicode.com/users/${userId}`
  );

  if (!res.ok) {
    throw new Response('User not found', { status: 404 });
  }

  const user: User = await res.json();

  return json({ user });
}

export default function UserPage() {
  const { user } = useLoaderData<typeof loader>();

  return (
    <div>
      <h1>{user.name}</h1>
      <p>Email: {user.email}</p>
      <p>Company: {user.company.name}</p>
    </div>
  );
}
```

</details>

## Key Takeaways

1. **Remix loaders replace getServerSideProps** - Same concept, better DX
2. **Use `json()` helper** - Returns properly formatted JSON responses
3. **Type inference is automatic** - `useLoaderData<typeof loader>()` gives you full type safety
4. **Loaders only run on server** - Your server code never ships to the client
5. **Any component can access loader data** - No props drilling needed
6. **Throw responses for errors** - More on this in Tutorial 4

## Common Questions

**Q: When should I use loaders vs client-side fetching?**
A: Use loaders for:
- Initial page data
- Data that needs to be SEO-friendly
- Data that requires authentication
- When you want faster perceived performance (no loading spinner)

Use client-side fetching for:
- Data that updates frequently while user is on page
- Optional data that can load after initial render
- Infinite scroll / pagination

**Q: Do loaders run on every navigation?**
A: Yes, but Remix is smart about it. When you click a Link, Remix fetches the loader data in parallel with starting the navigation. It's faster than Next.js page navigation.

**Q: Can I call loaders from client-side code?**
A: No, but you don't need to. Use `useFetcher()` to trigger loaders and actions from client code (covered in Tutorial 7).

**Q: How do I share code between loader and component?**
A: Just import it. The loader code is tree-shaken from the client bundle automatically.

## Next Steps

Once you've completed the hands-on exercise, move on to **Tutorial 2: From Next.js API routes to Remix actions** to learn how Remix handles form submissions and data mutations.

## Additional Resources

- [Remix Docs: Loaders](https://remix.run/docs/en/main/route/loader)
- [Remix Docs: Route Module API](https://remix.run/docs/en/main/route/route-module)
- [Video: Understanding Remix Loaders](https://www.youtube.com/watch?v=NXqEP_PsPNc)
