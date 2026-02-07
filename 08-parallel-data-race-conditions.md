# Tutorial 8: Parallel Data & Race Conditions

**Phase:** Advanced (Week 3)
**Difficulty:** Advanced
**Duration:** 2-3 hours
**Prerequisites:** Tutorials 1-7

## Learning Objectives

By the end of this tutorial, you will:

1. Understand how Remix loads data in parallel
2. Handle slow and fast data sources effectively
3. Avoid race conditions in nested routes
4. Implement proper error boundaries for parallel loads
5. Use Promise.all() vs sequential loading strategically
6. Understand data dependencies and waterfall prevention

## How Remix Loads Data

When you navigate to a route, Remix:

1. **Identifies all loaders in the route tree**
2. **Calls them in parallel** (not sequential!)
3. **Waits for all to complete** before rendering
4. **Handles errors per route** with ErrorBoundary

```
Route Tree:
┌─────────────┐
│    root     │  loader() ──┐
└─────────────┘              │
       │                     ├─ All run in parallel
┌─────────────┐              │
│   posts     │  loader() ──┤
└─────────────┘              │
       │                     │
┌─────────────┐              │
│ posts.$id   │  loader() ──┘
└─────────────┘

Total load time = slowest loader, not sum of all
```

## Parallel Loading Example

### Sequential (Bad - Waterfall)

```typescript
// ❌ BAD: Sequential fetching (400ms total)
export async function loader({ params }: LoaderFunctionArgs) {
  const post = await getPost(params.id); // 100ms
  const author = await getUser(post.authorId); // 100ms
  const comments = await getComments(params.id); // 100ms
  const relatedPosts = await getRelated(post.categoryId); // 100ms

  return json({ post, author, comments, relatedPosts });
}
```

### Parallel (Good)

```typescript
// ✅ GOOD: Parallel fetching (100ms total)
export async function loader({ params }: LoaderFunctionArgs) {
  const [post, comments, relatedPosts] = await Promise.all([
    getPost(params.id), // 100ms
    getComments(params.id), // 100ms
    getRelated(params.categoryId), // 100ms
  ]);

  // Author depends on post, so fetch after
  const author = await getUser(post.authorId); // 100ms

  return json({ post, author, comments, relatedPosts });
  // Total: 200ms (100ms parallel + 100ms author)
}
```

### Fully Parallel (Best if possible)

```typescript
// ✅ BEST: Everything parallel (100ms total)
export async function loader({ params }: LoaderFunctionArgs) {
  const postPromise = getPost(params.id);

  const [post, comments, relatedPosts] = await Promise.all([
    postPromise,
    getComments(params.id),
    // Get author in parallel by fetching post's authorId immediately
    postPromise.then((p) => getUser(p.authorId)),
    postPromise.then((p) => getRelated(p.categoryId)),
  ]);

  const author = await postPromise.then((p) => getUser(p.authorId));

  return json({ post, author, comments, relatedPosts });
  // Total: 100ms (all parallel!)
}
```

## Race Conditions in Nested Routes

### The Problem

```typescript
// Parent route: app/routes/users.$userId.tsx
export async function loader({ params }: LoaderFunctionArgs) {
  // Slow query: 2 seconds
  const user = await getUser(params.userId);
  return json({ user });
}

// Child route: app/routes/users.$userId.posts.tsx
export async function loader({ params }: LoaderFunctionArgs) {
  // Fast query: 100ms
  const posts = await getUserPosts(params.userId);
  return json({ posts });
}
```

**Issue:** If you navigate quickly between users, race conditions can occur:

1. Navigate to `/users/1`
2. Parent loader starts (2s)
3. Child loader starts (100ms)
4. Navigate to `/users/2` before `/users/1` finishes
5. `/users/2` loaders start
6. `/users/2` child finishes first
7. `/users/1` parent finishes last
8. **UI shows user 1 data with user 2 posts!**

### Solution: Remix Handles This Automatically

**Remix automatically cancels in-flight requests when you navigate away.**

```typescript
// You don't need to do anything special!
// Remix cancels the previous loaders when navigating
export async function loader({ params }: LoaderFunctionArgs) {
  // If user navigates away, this request is cancelled
  const user = await getUser(params.userId);
  return json({ user });
}
```

**How it works:**
- Remix uses `AbortController` internally
- When navigation happens, previous loaders are aborted
- Only the latest navigation's data is rendered
- No race conditions!

### Manual Cancellation (Advanced)

If you need to cancel your own requests:

```typescript
export async function loader({ params, request }: LoaderFunctionArgs) {
  // Remix provides AbortSignal
  const signal = request.signal;

  const response = await fetch(`/api/user/${params.id}`, {
    signal, // Pass to fetch for automatic cancellation
  });

  // If aborted, fetch throws and this never runs
  const user = await response.json();
  return json({ user });
}
```

## Handling Slow Data Sources

### Strategy 1: Parallel Loaders in Nested Routes

```typescript
// Parent: app/routes/dashboard.tsx
export async function loader({}: LoaderFunctionArgs) {
  // Fast query: 50ms
  const stats = await getDashboardStats();
  return json({ stats });
}

// Child: app/routes/dashboard.activity.tsx
export async function loader({}: LoaderFunctionArgs) {
  // Slow query: 2s
  const activity = await getRecentActivity();
  return json({ activity });
}

// User sees stats immediately (50ms)
// Activity loads after (2s) without blocking stats
```

**Flow:**
1. Both loaders run in parallel
2. Fast loader (stats) completes first
3. Slow loader (activity) still running
4. Remix waits for both before rendering
5. Total wait = slowest loader (2s)

**Problem:** Still waiting for slow loader.

### Strategy 2: Defer Slow Data (Tutorial 9)

Coming in next tutorial - stream slow data after initial render.

### Strategy 3: Client-Side Loading with useFetcher

```typescript
// app/routes/dashboard.tsx
export async function loader({}: LoaderFunctionArgs) {
  // Only load fast data
  const stats = await getDashboardStats(); // 50ms
  return json({ stats });
}

export default function Dashboard() {
  const { stats } = useLoaderData<typeof loader>();
  const activityFetcher = useFetcher();

  useEffect(() => {
    // Load slow data after render
    activityFetcher.load('/api/activity');
  }, []);

  return (
    <div>
      <h1>Dashboard</h1>
      <Stats data={stats} />

      {activityFetcher.state === 'loading' && <p>Loading activity...</p>}
      {activityFetcher.data && <Activity data={activityFetcher.data} />}
    </div>
  );
}
```

**Benefits:**
- Fast initial render (50ms)
- Slow data loads in background
- Progressive enhancement

## Practical Patterns

### 1. Dashboard with Multiple Data Sources

```typescript
// app/routes/dashboard.tsx
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData } from '@remix-run/react';

export async function loader({}: LoaderFunctionArgs) {
  // Parallel loading of all dashboard data
  const [stats, users, revenue, notifications] = await Promise.all([
    getStats(), // 100ms
    getRecentUsers(), // 200ms
    getRevenueData(), // 150ms
    getNotifications(), // 50ms
  ]);

  return json({
    stats,
    users,
    revenue,
    notifications,
  });
  // Total: 200ms (slowest query) instead of 500ms (sequential)
}

export default function Dashboard() {
  const { stats, users, revenue, notifications } = useLoaderData<typeof loader>();

  return (
    <div>
      <h1>Dashboard</h1>
      <div style={{ display: 'grid', gridTemplateColumns: 'repeat(2, 1fr)', gap: '20px' }}>
        <StatsWidget data={stats} />
        <UsersWidget data={users} />
        <RevenueWidget data={revenue} />
        <NotificationsWidget data={notifications} />
      </div>
    </div>
  );
}
```

### 2. Data Dependencies

When data depends on other data, load smartly:

```typescript
export async function loader({ params }: LoaderFunctionArgs) {
  // Step 1: Load independent data in parallel
  const [post, currentUser] = await Promise.all([
    getPost(params.id),
    getCurrentUser(request),
  ]);

  // Step 2: Load dependent data in parallel
  const [author, comments, isLiked, category] = await Promise.all([
    getUser(post.authorId), // Depends on post
    getComments(params.id), // Independent
    checkIfLiked(currentUser.id, params.id), // Depends on currentUser
    getCategory(post.categoryId), // Depends on post
  ]);

  return json({
    post,
    author,
    comments,
    isLiked,
    category,
    currentUser,
  });
}
```

### 3. Timeout for Slow Queries

```typescript
function withTimeout<T>(promise: Promise<T>, ms: number): Promise<T> {
  return Promise.race([
    promise,
    new Promise<T>((_, reject) =>
      setTimeout(() => reject(new Error('Timeout')), ms)
    ),
  ]);
}

export async function loader({ params }: LoaderFunctionArgs) {
  try {
    // Fail fast if query takes > 5 seconds
    const data = await withTimeout(getSlowData(params.id), 5000);
    return json({ data });
  } catch (error) {
    if (error.message === 'Timeout') {
      throw new Response('Request timeout', { status: 504 });
    }
    throw error;
  }
}
```

### 4. Graceful Degradation

```typescript
export async function loader({ params }: LoaderFunctionArgs) {
  // Critical data
  const post = await getPost(params.id);

  if (!post) {
    throw new Response('Not found', { status: 404 });
  }

  // Optional data - don't fail if unavailable
  const [relatedPosts, recommendations] = await Promise.allSettled([
    getRelatedPosts(post.id),
    getRecommendations(post.categoryId),
  ]);

  return json({
    post,
    relatedPosts:
      relatedPosts.status === 'fulfilled' ? relatedPosts.value : [],
    recommendations:
      recommendations.status === 'fulfilled' ? recommendations.value : [],
  });
}
```

### 5. Nested Routes with Independent Data

```
/dashboard
  /dashboard/stats     ← Fast: 50ms
  /dashboard/activity  ← Slow: 2s
  /dashboard/users     ← Medium: 500ms
```

```typescript
// app/routes/dashboard.tsx
export async function loader({}: LoaderFunctionArgs) {
  // Layout data only
  const user = await getCurrentUser();
  return json({ user });
}

export default function Dashboard() {
  return (
    <div>
      <Sidebar />
      <main>
        <Outlet /> {/* Child routes load independently */}
      </main>
    </div>
  );
}

// app/routes/dashboard.stats.tsx
export async function loader({}: LoaderFunctionArgs) {
  const stats = await getStats(); // Fast: 50ms
  return json({ stats });
}

// app/routes/dashboard.activity.tsx
export async function loader({}: LoaderFunctionArgs) {
  const activity = await getActivity(); // Slow: 2s
  return json({ activity });
}

// Navigating between tabs doesn't reload parent
// Each tab loads independently
```

## Performance Monitoring

### Measure Loader Performance

```typescript
export async function loader({ params }: LoaderFunctionArgs) {
  const start = Date.now();

  const [post, comments] = await Promise.all([
    getPost(params.id),
    getComments(params.id),
  ]);

  const duration = Date.now() - start;

  // Log slow queries
  if (duration > 1000) {
    console.warn(`Slow loader: ${duration}ms for post ${params.id}`);
  }

  return json({ post, comments });
}
```

### Server Timing Header

```typescript
export async function loader({ params }: LoaderFunctionArgs) {
  const timings: Record<string, number> = {};

  const postStart = Date.now();
  const post = await getPost(params.id);
  timings.post = Date.now() - postStart;

  const commentsStart = Date.now();
  const comments = await getComments(params.id);
  timings.comments = Date.now() - commentsStart;

  return json(
    { post, comments },
    {
      headers: {
        'Server-Timing': `post;dur=${timings.post}, comments;dur=${timings.comments}`,
      },
    }
  );
}

// View in DevTools → Network → Timing tab
```

## Hands-On Exercise: Optimized Dashboard

**Goal:** Build a dashboard that loads multiple data sources efficiently.

### Requirements

1. Create dashboard with 4 widgets: Stats, Users, Activity, Revenue
2. Load all data in parallel
3. Show loading state
4. Handle individual widget errors gracefully
5. Log performance timing

### Acceptance Criteria

- [ ] Route at `app/routes/dashboard-parallel.tsx`
- [ ] Loader fetches 4 data sources in parallel
- [ ] Uses Promise.all() for parallel loading
- [ ] Simulates different response times (100ms, 300ms, 500ms, 200ms)
- [ ] Loading state shows while fetching
- [ ] Each widget handles its own errors (use Promise.allSettled)
- [ ] Console logs total load time
- [ ] Total load time = slowest query, not sum

### Starter Template

```typescript
// app/routes/dashboard-parallel.tsx
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData } from '@remix-run/react';

// Simulated API calls
async function getStats() {
  await new Promise((resolve) => setTimeout(resolve, 100));
  return { visitors: 1234, pageViews: 5678 };
}

async function getUsers() {
  await new Promise((resolve) => setTimeout(resolve, 300));
  return [
    { id: 1, name: 'Alice' },
    { id: 2, name: 'Bob' },
  ];
}

async function getActivity() {
  await new Promise((resolve) => setTimeout(resolve, 500));
  return [
    { id: 1, action: 'User logged in' },
    { id: 2, action: 'Post created' },
  ];
}

async function getRevenue() {
  await new Promise((resolve) => setTimeout(resolve, 200));
  return { total: 12345, monthly: 1234 };
}

export async function loader({}: LoaderFunctionArgs) {
  // TODO: Load all data in parallel
  // TODO: Use Promise.allSettled for graceful degradation
  // TODO: Log performance timing
}

export default function DashboardParallel() {
  // TODO: Render dashboard with all widgets
}
```

### Solution (Try not to peek!)

<details>
<summary>Click to reveal solution</summary>

```typescript
// app/routes/dashboard-parallel.tsx
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData } from '@remix-run/react';

async function getStats() {
  await new Promise((resolve) => setTimeout(resolve, 100));
  return { visitors: 1234, pageViews: 5678 };
}

async function getUsers() {
  await new Promise((resolve) => setTimeout(resolve, 300));
  return [
    { id: 1, name: 'Alice', email: 'alice@example.com' },
    { id: 2, name: 'Bob', email: 'bob@example.com' },
  ];
}

async function getActivity() {
  await new Promise((resolve) => setTimeout(resolve, 500));
  return [
    { id: 1, action: 'User logged in', timestamp: new Date().toISOString() },
    { id: 2, action: 'Post created', timestamp: new Date().toISOString() },
  ];
}

async function getRevenue() {
  await new Promise((resolve) => setTimeout(resolve, 200));
  return { total: 12345, monthly: 1234 };
}

export async function loader({}: LoaderFunctionArgs) {
  const start = Date.now();

  // Load all in parallel with graceful degradation
  const [statsResult, usersResult, activityResult, revenueResult] =
    await Promise.allSettled([
      getStats(),
      getUsers(),
      getActivity(),
      getRevenue(),
    ]);

  const duration = Date.now() - start;
  console.log(`Dashboard loaded in ${duration}ms`);

  return json({
    stats: statsResult.status === 'fulfilled' ? statsResult.value : null,
    users: usersResult.status === 'fulfilled' ? usersResult.value : null,
    activity: activityResult.status === 'fulfilled' ? activityResult.value : null,
    revenue: revenueResult.status === 'fulfilled' ? revenueResult.value : null,
    loadTime: duration,
  });
}

export default function DashboardParallel() {
  const { stats, users, activity, revenue, loadTime } =
    useLoaderData<typeof loader>();

  return (
    <div style={{ maxWidth: '1200px', margin: '0 auto', padding: '20px' }}>
      <h1>Dashboard (Parallel Loading)</h1>
      <p style={{ color: '#666' }}>Loaded in {loadTime}ms</p>

      <div
        style={{
          display: 'grid',
          gridTemplateColumns: 'repeat(2, 1fr)',
          gap: '20px',
          marginTop: '20px',
        }}
      >
        {/* Stats Widget */}
        <div style={{ border: '1px solid #ccc', padding: '20px' }}>
          <h2>Stats</h2>
          {stats ? (
            <div>
              <p>Visitors: {stats.visitors}</p>
              <p>Page Views: {stats.pageViews}</p>
            </div>
          ) : (
            <p style={{ color: 'red' }}>Failed to load stats</p>
          )}
        </div>

        {/* Users Widget */}
        <div style={{ border: '1px solid #ccc', padding: '20px' }}>
          <h2>Recent Users</h2>
          {users ? (
            <ul>
              {users.map((user) => (
                <li key={user.id}>
                  {user.name} - {user.email}
                </li>
              ))}
            </ul>
          ) : (
            <p style={{ color: 'red' }}>Failed to load users</p>
          )}
        </div>

        {/* Activity Widget */}
        <div style={{ border: '1px solid #ccc', padding: '20px' }}>
          <h2>Recent Activity</h2>
          {activity ? (
            <ul>
              {activity.map((item) => (
                <li key={item.id}>{item.action}</li>
              ))}
            </ul>
          ) : (
            <p style={{ color: 'red' }}>Failed to load activity</p>
          )}
        </div>

        {/* Revenue Widget */}
        <div style={{ border: '1px solid #ccc', padding: '20px' }}>
          <h2>Revenue</h2>
          {revenue ? (
            <div>
              <p>Total: ${revenue.total}</p>
              <p>This Month: ${revenue.monthly}</p>
            </div>
          ) : (
            <p style={{ color: 'red' }}>Failed to load revenue</p>
          )}
        </div>
      </div>

      <div style={{ marginTop: '40px', padding: '15px', background: '#f0f0f0' }}>
        <p>
          <strong>Performance Note:</strong>
        </p>
        <ul>
          <li>All 4 widgets loaded in parallel</li>
          <li>Total time = slowest query (500ms), not sum (1100ms)</li>
          <li>Each widget handles errors independently</li>
          <li>Check console for detailed timing</li>
        </ul>
      </div>
    </div>
  );
}
```

</details>

## Key Takeaways

1. **Remix loads data in parallel** - All loaders in route tree run simultaneously
2. **Use Promise.all() for independent data** - Avoid sequential waterfalls
3. **Race conditions handled automatically** - Remix cancels old requests
4. **Nest routes for independent loading** - Child routes don't block parents
5. **Promise.allSettled for graceful degradation** - Optional data doesn't break page
6. **Monitor performance** - Log timings, use Server-Timing header

## Common Questions

**Q: Do all loaders have to finish before rendering?**
A: Yes, by default. Use `defer()` (Tutorial 9) for streaming slow data.

**Q: What if one loader is much slower than others?**
A: Consider:
- Moving slow data to nested route (loads independently)
- Using defer() to stream data (Tutorial 9)
- Loading slow data client-side with useFetcher

**Q: How do I cancel long-running queries?**
A: Remix cancels automatically on navigation. For manual control, use the request's `signal` with fetch.

**Q: Can I load data sequentially if needed?**
A: Yes, just `await` each query instead of using Promise.all(). But prefer parallel when possible.

## Next Steps

Move on to **Tutorial 9: Streaming & Progressive Enhancement** to learn how to render before all data loads using defer().

## Additional Resources

- [Remix Docs: Concurrency](https://remix.run/docs/en/main/guides/data-loading#parallel-loading)
- [Remix Docs: Route Module](https://remix.run/docs/en/main/route/route-module)
- [Video: Parallel Data Loading in Remix](https://www.youtube.com/watch?v=95B8mnhzoCM)
