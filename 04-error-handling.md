# Tutorial 4: Error Handling the Remix Way

**Phase:** Intermediate (Week 2)
**Difficulty:** Intermediate
**Duration:** 2-3 hours
**Prerequisites:** Tutorials 1-3

## Learning Objectives

By the end of this tutorial, you will:

1. Understand Remix's ErrorBoundary pattern
2. Know how to throw responses from loaders and actions
3. Handle different error types (404, 500, custom)
4. Create nested error boundaries for granular error handling
5. Implement proper error UX
6. Understand the difference from Next.js error handling

## Next.js vs Remix: Error Handling Comparison

### The Next.js Way

```typescript
// pages/posts/[id].tsx (Next.js)
import { GetServerSideProps } from 'next';
import { useRouter } from 'next/router';

export const getServerSideProps: GetServerSideProps = async (context) => {
  try {
    const res = await fetch(`/api/posts/${context.params.id}`);

    if (res.status === 404) {
      return { notFound: true }; // Shows pages/404.tsx
    }

    if (!res.ok) {
      throw new Error('Failed to fetch');
    }

    return { props: { post: await res.json() } };
  } catch (error) {
    return {
      redirect: {
        destination: '/error',
        permanent: false,
      },
    };
  }
};

export default function PostPage({ post }) {
  const router = useRouter();
  const [error, setError] = useState(null);

  async function deletePost() {
    try {
      const res = await fetch(`/api/posts/${post.id}`, { method: 'DELETE' });
      if (!res.ok) throw new Error('Delete failed');
      router.push('/posts');
    } catch (err) {
      setError('Failed to delete post');
    }
  }

  if (error) {
    return <div>Error: {error}</div>;
  }

  return (
    <div>
      <h1>{post.title}</h1>
      <button onClick={deletePost}>Delete</button>
    </div>
  );
}
```

### The Remix Way

```typescript
// app/routes/posts.$id.tsx (Remix)
import { json, LoaderFunctionArgs, ActionFunctionArgs } from '@remix-run/node';
import { useLoaderData, useRouteError, isRouteErrorResponse } from '@remix-run/react';

export async function loader({ params }: LoaderFunctionArgs) {
  const post = await getPost(params.id);

  if (!post) {
    // Throw a Response - ErrorBoundary will catch it
    throw new Response('Post not found', { status: 404 });
  }

  return json({ post });
}

export async function action({ params }: ActionFunctionArgs) {
  const deleted = await deletePost(params.id);

  if (!deleted) {
    throw new Response('Failed to delete', { status: 500 });
  }

  return redirect('/posts');
}

// Normal component - only handles success case
export default function PostPage() {
  const { post } = useLoaderData<typeof loader>();

  return (
    <div>
      <h1>{post.title}</h1>
      <Form method="post">
        <button name="intent" value="delete">
          Delete
        </button>
      </Form>
    </div>
  );
}

// ErrorBoundary - handles all errors
export function ErrorBoundary() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    if (error.status === 404) {
      return (
        <div>
          <h1>404 - Post Not Found</h1>
          <p>The post you're looking for doesn't exist.</p>
          <Link to="/posts">Back to Posts</Link>
        </div>
      );
    }

    if (error.status === 500) {
      return <div>500 - Server Error: {error.data}</div>;
    }
  }

  return <div>Something went wrong!</div>;
}
```

## Key Differences

| Aspect | Next.js | Remix |
|--------|---------|-------|
| **Error location** | Try/catch in multiple places | Throw from loader/action |
| **Error UI** | Manual error state | ErrorBoundary export |
| **404 handling** | `notFound: true` → pages/404 | Throw 404 Response |
| **Error scope** | Global or per-component | Per-route with nesting |
| **Client errors** | useState + try/catch | Same ErrorBoundary catches all |
| **Type safety** | Manual | `useRouteError()` + type guards |

## Understanding ErrorBoundary

### What is ErrorBoundary?

- Export from route module (like loader, action, default)
- Catches errors from loader, action, and component
- Replaces the route's component when error occurs
- Can be nested for granular error handling

### ErrorBoundary Flow

```
User navigates to /posts/123
         │
         ▼
    loader runs
         │
    ┌────┴────┐
    │         │
Success      Error (throws Response)
    │         │
    ▼         ▼
Component   ErrorBoundary
renders     renders instead
```

### Basic ErrorBoundary

```typescript
export function ErrorBoundary() {
  const error = useRouteError();

  // Type check what kind of error
  if (isRouteErrorResponse(error)) {
    // Thrown Response (404, 500, etc.)
    return (
      <div>
        <h1>{error.status} {error.statusText}</h1>
        <p>{error.data}</p>
      </div>
    );
  }

  // Unexpected error (thrown Error object)
  return (
    <div>
      <h1>Unexpected Error</h1>
      <p>Something went wrong!</p>
    </div>
  );
}
```

## Throwing Responses

### Why Throw Responses?

```typescript
// ❌ Bad: Return error in data
export async function loader({ params }: LoaderFunctionArgs) {
  const post = await getPost(params.id);

  if (!post) {
    return json({ error: 'Not found' }); // Component must handle this
  }

  return json({ post });
}

export default function Component() {
  const data = useLoaderData<typeof loader>();

  // Component must check for errors
  if ('error' in data) {
    return <div>Error: {data.error}</div>;
  }

  // Type narrowing is messy
  return <div>{data.post.title}</div>;
}
```

```typescript
// ✅ Good: Throw response
export async function loader({ params }: LoaderFunctionArgs) {
  const post = await getPost(params.id);

  if (!post) {
    throw new Response('Not found', { status: 404 }); // ErrorBoundary handles
  }

  return json({ post }); // Type is always { post: Post }
}

export default function Component() {
  const { post } = useLoaderData<typeof loader>();
  // post is always defined - TypeScript knows this!
  return <div>{post.title}</div>;
}

export function ErrorBoundary() {
  // Centralized error handling
  const error = useRouteError();
  // Handle error here
}
```

**Benefits:**
- Cleaner type inference (no error union types)
- Separation of concerns (success vs error paths)
- Centralized error handling
- Component only handles happy path

### Common Response Patterns

```typescript
// 404 Not Found
throw new Response('Not Found', { status: 404 });

// 401 Unauthorized
throw new Response('Unauthorized', { status: 401 });

// 403 Forbidden
throw new Response('Forbidden', { status: 403 });

// 500 Server Error
throw new Response('Server Error', { status: 500 });

// Custom error with JSON data
throw json(
  { message: 'Invalid input', field: 'email' },
  { status: 400 }
);
```

## Nested Error Boundaries

### Route Hierarchy

```
app/
├── root.tsx                    ← Root ErrorBoundary (catch-all)
└── routes/
    ├── posts.tsx               ← Posts layout ErrorBoundary
    ├── posts.$id.tsx           ← Post detail ErrorBoundary
    └── posts.$id.comments.tsx  ← Comments ErrorBoundary
```

### How Nesting Works

```typescript
// app/root.tsx - Catches errors not caught by children
export function ErrorBoundary() {
  return (
    <html>
      <body>
        <h1>Application Error</h1>
        <p>Something went wrong at the root level.</p>
      </body>
    </html>
  );
}
```

```typescript
// app/routes/posts.tsx - Catches errors in posts section
export function ErrorBoundary() {
  const error = useRouteError();

  return (
    <div>
      <header>{/* Site header */}</header>
      <main>
        <h1>Posts Error</h1>
        {isRouteErrorResponse(error) && <p>{error.data}</p>}
        <Link to="/">Back Home</Link>
      </main>
      <footer>{/* Site footer */}</footer>
    </div>
  );
}
```

```typescript
// app/routes/posts.$id.tsx - Most specific error handling
export function ErrorBoundary() {
  const error = useRouteError();

  if (isRouteErrorResponse(error) && error.status === 404) {
    return (
      <div>
        <h2>Post Not Found</h2>
        <p>This post doesn't exist.</p>
        <Link to="/posts">View All Posts</Link>
      </div>
    );
  }

  // Other errors bubble to parent ErrorBoundary
  throw error;
}
```

**Error bubbling:**
- Error thrown in `posts.$id.tsx`
- Caught by `posts.$id.tsx` ErrorBoundary (if exists)
- If ErrorBoundary re-throws, bubbles to `posts.tsx` ErrorBoundary
- If that re-throws, bubbles to `root.tsx` ErrorBoundary

## Practical Patterns

### 1. Handling Different Status Codes

```typescript
export function ErrorBoundary() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    switch (error.status) {
      case 404:
        return (
          <div className="error-container">
            <h1>404 - Page Not Found</h1>
            <p>We couldn't find what you're looking for.</p>
            <Link to="/">Go Home</Link>
          </div>
        );

      case 401:
        return (
          <div className="error-container">
            <h1>401 - Unauthorized</h1>
            <p>You need to log in to view this page.</p>
            <Link to="/login">Log In</Link>
          </div>
        );

      case 403:
        return (
          <div className="error-container">
            <h1>403 - Forbidden</h1>
            <p>You don't have permission to access this resource.</p>
            <Link to="/">Go Home</Link>
          </div>
        );

      case 500:
        return (
          <div className="error-container">
            <h1>500 - Server Error</h1>
            <p>Something went wrong on our end.</p>
            <p>{error.data}</p>
          </div>
        );

      default:
        return (
          <div className="error-container">
            <h1>{error.status} - {error.statusText}</h1>
            <p>{error.data}</p>
          </div>
        );
    }
  }

  // Unexpected error (not a Response)
  if (error instanceof Error) {
    return (
      <div className="error-container">
        <h1>Unexpected Error</h1>
        <p>{error.message}</p>
        {process.env.NODE_ENV === 'development' && (
          <pre>{error.stack}</pre>
        )}
      </div>
    );
  }

  return <div>Unknown error occurred</div>;
}
```

### 2. Auth-Protected Routes

```typescript
// app/utils/auth.server.ts
export async function requireUser(request: Request) {
  const user = await getUser(request);

  if (!user) {
    throw redirect('/login');
  }

  return user;
}

// app/routes/dashboard.tsx
export async function loader({ request }: LoaderFunctionArgs) {
  const user = await requireUser(request);
  // If user is not logged in, they're redirected before this point

  const data = await getDashboardData(user.id);
  return json({ user, data });
}
```

### 3. Validation Errors

```typescript
export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const email = formData.get('email');
  const password = formData.get('password');

  // Validation
  if (!email || !email.includes('@')) {
    throw json(
      { message: 'Invalid email address', field: 'email' },
      { status: 400 }
    );
  }

  // Try to create user
  try {
    const user = await createUser({ email, password });
    return redirect('/dashboard');
  } catch (error) {
    if (error.code === 'DUPLICATE_EMAIL') {
      throw json(
        { message: 'Email already exists', field: 'email' },
        { status: 400 }
      );
    }
    throw error; // Re-throw unexpected errors
  }
}

export function ErrorBoundary() {
  const error = useRouteError();

  if (isRouteErrorResponse(error) && error.status === 400) {
    return (
      <div>
        <h1>Validation Error</h1>
        <p>{error.data.message}</p>
        <Link to="/register">Try Again</Link>
      </div>
    );
  }

  return <div>Unexpected error</div>;
}
```

### 4. External API Errors

```typescript
export async function loader({ params }: LoaderFunctionArgs) {
  try {
    const res = await fetch(`https://api.github.com/users/${params.username}`);

    if (res.status === 404) {
      throw new Response('GitHub user not found', { status: 404 });
    }

    if (res.status === 403) {
      throw new Response('GitHub API rate limit exceeded', { status: 429 });
    }

    if (!res.ok) {
      throw new Response('GitHub API error', { status: 502 });
    }

    const user = await res.json();
    return json({ user });
  } catch (error) {
    // Network error
    if (error instanceof TypeError) {
      throw new Response('Network error - cannot reach GitHub', { status: 503 });
    }
    throw error;
  }
}
```

## Practical Example: Blog with Nested Error Boundaries

```typescript
// app/root.tsx - Root error boundary
import { Links, Meta, Outlet, Scripts } from '@remix-run/react';
import { useRouteError, isRouteErrorResponse } from '@remix-run/react';

export function ErrorBoundary() {
  const error = useRouteError();

  return (
    <html lang="en">
      <head>
        <meta charSet="utf-8" />
        <meta name="viewport" content="width=device-width,initial-scale=1" />
        <Meta />
        <Links />
      </head>
      <body>
        <div style={{ padding: '20px', maxWidth: '600px', margin: '0 auto' }}>
          <h1>Application Error</h1>
          {isRouteErrorResponse(error) ? (
            <div>
              <h2>{error.status} - {error.statusText}</h2>
              <p>{error.data}</p>
            </div>
          ) : (
            <p>Something unexpected went wrong.</p>
          )}
          <a href="/">Go Home</a>
        </div>
        <Scripts />
      </body>
    </html>
  );
}

export default function App() {
  return (
    <html lang="en">
      <head>
        <meta charSet="utf-8" />
        <meta name="viewport" content="width=device-width,initial-scale=1" />
        <Meta />
        <Links />
      </head>
      <body>
        <Outlet />
        <Scripts />
      </body>
    </html>
  );
}
```

```typescript
// app/routes/blog.$slug.tsx - Post detail with specific error handling
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData, Link, useRouteError, isRouteErrorResponse } from '@remix-run/react';

interface Post {
  slug: string;
  title: string;
  content: string;
  author: string;
}

export async function loader({ params }: LoaderFunctionArgs) {
  const post = await getPost(params.slug);

  if (!post) {
    throw new Response(
      `Blog post with slug "${params.slug}" not found`,
      { status: 404 }
    );
  }

  // Check if post is published
  if (!post.published) {
    throw new Response('This post is not yet published', { status: 403 });
  }

  return json({ post });
}

export default function BlogPost() {
  const { post } = useLoaderData<typeof loader>();

  return (
    <article style={{ maxWidth: '800px', margin: '0 auto', padding: '20px' }}>
      <Link to="/blog">← Back to Blog</Link>
      <h1>{post.title}</h1>
      <p style={{ color: '#666' }}>By {post.author}</p>
      <div>{post.content}</div>
    </article>
  );
}

export function ErrorBoundary() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    if (error.status === 404) {
      return (
        <div style={{ maxWidth: '600px', margin: '0 auto', padding: '20px' }}>
          <h1>Post Not Found</h1>
          <p>{error.data}</p>
          <p>This post may have been deleted or the URL is incorrect.</p>
          <Link to="/blog">View All Posts</Link>
        </div>
      );
    }

    if (error.status === 403) {
      return (
        <div style={{ maxWidth: '600px', margin: '0 auto', padding: '20px' }}>
          <h1>Post Not Available</h1>
          <p>{error.data}</p>
          <Link to="/blog">View Other Posts</Link>
        </div>
      );
    }
  }

  // Unknown error - bubble up to root
  throw error;
}
```

## Hands-On Exercise: User Profile with Error Handling

**Goal:** Build a user profile page with comprehensive error handling.

### Requirements

Create a route at `app/routes/users.$username.tsx` that:

1. Fetches user from JSONPlaceholder API: `https://jsonplaceholder.typicode.com/users` (find by username)
2. Throws 404 if user not found
3. Displays user info: name, email, phone, website
4. Has an ErrorBoundary that handles 404 specifically
5. Has a catch-all for other errors
6. Error UI includes link back to home

### Acceptance Criteria

- [ ] Route file created at `app/routes/users.$username.tsx`
- [ ] Loader fetches all users and finds match by username
- [ ] Throws 404 Response if username not found
- [ ] Throws 500 Response if API call fails
- [ ] Component displays user information
- [ ] ErrorBoundary handles 404 with custom message
- [ ] ErrorBoundary handles 500 with custom message
- [ ] ErrorBoundary includes navigation back to home
- [ ] Navigate to `/users/Bret` works (real username)
- [ ] Navigate to `/users/InvalidName` shows 404 error

### Starter Template

```typescript
// app/routes/users.$username.tsx
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData, Link, useRouteError, isRouteErrorResponse } from '@remix-run/react';

interface User {
  id: number;
  name: string;
  username: string;
  email: string;
  phone: string;
  website: string;
}

export async function loader({ params }: LoaderFunctionArgs) {
  // TODO: Fetch users from API
  // TODO: Find user by username
  // TODO: Throw 404 if not found
  // TODO: Handle API errors with 500
}

export default function UserProfile() {
  // TODO: Get loader data
  // TODO: Display user information
}

export function ErrorBoundary() {
  // TODO: Get error
  // TODO: Handle 404 specifically
  // TODO: Handle 500 specifically
  // TODO: Catch-all for other errors
}
```

### Solution (Try not to peek!)

<details>
<summary>Click to reveal solution</summary>

```typescript
// app/routes/users.$username.tsx
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData, Link, useRouteError, isRouteErrorResponse } from '@remix-run/react';

interface User {
  id: number;
  name: string;
  username: string;
  email: string;
  phone: string;
  website: string;
}

export async function loader({ params }: LoaderFunctionArgs) {
  const { username } = params;

  try {
    const res = await fetch('https://jsonplaceholder.typicode.com/users');

    if (!res.ok) {
      throw new Response('Failed to fetch users', { status: 500 });
    }

    const users: User[] = await res.json();

    // Find user by username
    const user = users.find(
      (u) => u.username.toLowerCase() === username?.toLowerCase()
    );

    if (!user) {
      throw new Response(
        `User "${username}" not found`,
        { status: 404 }
      );
    }

    return json({ user });
  } catch (error) {
    // Network errors
    if (error instanceof TypeError) {
      throw new Response('Network error - cannot reach API', { status: 503 });
    }

    // Re-throw Response errors
    throw error;
  }
}

export default function UserProfile() {
  const { user } = useLoaderData<typeof loader>();

  return (
    <div style={{ maxWidth: '600px', margin: '0 auto', padding: '20px' }}>
      <Link to="/">← Back Home</Link>

      <h1>{user.name}</h1>
      <p style={{ color: '#666' }}>@{user.username}</p>

      <div style={{ marginTop: '20px' }}>
        <div style={{ marginBottom: '10px' }}>
          <strong>Email:</strong> {user.email}
        </div>
        <div style={{ marginBottom: '10px' }}>
          <strong>Phone:</strong> {user.phone}
        </div>
        <div style={{ marginBottom: '10px' }}>
          <strong>Website:</strong>{' '}
          <a href={`https://${user.website}`}>{user.website}</a>
        </div>
      </div>
    </div>
  );
}

export function ErrorBoundary() {
  const error = useRouteError();

  if (isRouteErrorResponse(error)) {
    if (error.status === 404) {
      return (
        <div style={{ maxWidth: '600px', margin: '0 auto', padding: '20px' }}>
          <h1>User Not Found</h1>
          <p>{error.data}</p>
          <p>The username you're looking for doesn't exist in our system.</p>
          <Link to="/">Go Home</Link>
        </div>
      );
    }

    if (error.status === 500 || error.status === 503) {
      return (
        <div style={{ maxWidth: '600px', margin: '0 auto', padding: '20px' }}>
          <h1>Server Error</h1>
          <p>{error.data}</p>
          <p>We're having trouble loading this user. Please try again later.</p>
          <Link to="/">Go Home</Link>
        </div>
      );
    }
  }

  // Unexpected error
  return (
    <div style={{ maxWidth: '600px', margin: '0 auto', padding: '20px' }}>
      <h1>Unexpected Error</h1>
      <p>Something went wrong. Please try again.</p>
      <Link to="/">Go Home</Link>
    </div>
  );
}
```

</details>

## Key Takeaways

1. **Throw responses from loaders/actions** - Don't return error data
2. **Export ErrorBoundary from route** - Catches all errors in that route
3. **Use `isRouteErrorResponse()` type guard** - Distinguish Response errors
4. **Nested boundaries for granular control** - Handle errors contextually
5. **Component only handles happy path** - ErrorBoundary handles failures
6. **Separation of concerns** - Success and error paths are separate

## Common Questions

**Q: What's the difference between throwing an Error vs a Response?**
A:
- `throw new Error()` → Unexpected errors (bugs, network issues)
- `throw new Response()` → Expected errors (404, 401, validation)
Use Response for errors you anticipate and want to handle specially.

**Q: Do I need ErrorBoundary on every route?**
A: No. Only add ErrorBoundary when you want custom error UI. Otherwise, errors bubble to parent routes.

**Q: Can I access loader data in ErrorBoundary?**
A: No. When ErrorBoundary renders, the loader didn't succeed. Use `useRouteError()` to get error details instead.

**Q: How do I test ErrorBoundaries?**
A: Throw test errors in your loader during development, or use error simulation tools.

## Next Steps

Move on to **Tutorial 5: Resource Routes - APIs without API folders** to learn how Remix handles API endpoints.

## Additional Resources

- [Remix Docs: Error Handling](https://remix.run/docs/en/main/guides/errors)
- [Remix Docs: ErrorBoundary](https://remix.run/docs/en/main/route/error-boundary)
- [Video: Error Boundaries in Remix](https://www.youtube.com/watch?v=VBZf4FgJl5k)
