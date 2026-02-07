# Tutorial 9: Streaming & Progressive Enhancement

**Phase:** Advanced (Week 3)
**Difficulty:** Advanced
**Duration:** 3 hours
**Prerequisites:** Tutorials 1-8

## Learning Objectives

By the end of this tutorial, you will:

1. Understand Remix's defer() for streaming responses
2. Use `<Await>` and `<Suspense>` for progressive rendering
3. Implement skeleton screens and loading states
4. Handle fast and slow data sources efficiently
5. Understand when to defer vs when to wait
6. Compare with Next.js streaming (no equivalent!)

## The Problem: Slow Data Blocking Render

```typescript
// ❌ Problem: Page waits 5 seconds before showing anything
export async function loader({}: LoaderFunctionArgs) {
  const fastData = await getFastData(); // 100ms
  const slowData = await getSlowData(); // 5 seconds!

  return json({ fastData, slowData });
}

// User sees nothing for 5 seconds, then everything appears
```

**Issues:**
- User stares at blank page for 5 seconds
- Fast data is ready but not shown
- Poor perceived performance

## The Solution: defer() for Streaming

```typescript
// ✅ Solution: Show fast data immediately, stream slow data
import { defer } from '@remix-run/node';
import { Await, useLoaderData } from '@remix-run/react';
import { Suspense } from 'react';

export async function loader({}: LoaderFunctionArgs) {
  const fastData = await getFastData(); // Wait for this (100ms)
  const slowDataPromise = getSlowData(); // Don't await! (5 seconds)

  return defer({
    fastData, // Resolved data
    slowData: slowDataPromise, // Unresolved promise
  });
}

export default function Component() {
  const { fastData, slowData } = useLoaderData<typeof loader>();

  return (
    <div>
      {/* Shows immediately (100ms) */}
      <h1>{fastData.title}</h1>

      {/* Shows loading, then resolves (5 seconds) */}
      <Suspense fallback={<p>Loading slow data...</p>}>
        <Await resolve={slowData}>
          {(data) => <SlowDataComponent data={data} />}
        </Await>
      </Suspense>
    </div>
  );
}
```

**Flow:**
1. Fast data loads (100ms)
2. Page renders with fast data + loading fallback
3. Slow data streams in (5 seconds)
4. `<Await>` resolves, replaces fallback with data

## defer() API

### Basic Syntax

```typescript
import { defer } from '@remix-run/node';

export async function loader() {
  // Wait for critical data
  const criticalData = await fetchCritical();

  // Don't wait for optional data
  const optionalDataPromise = fetchOptional();

  return defer({
    critical: criticalData, // Resolved value
    optional: optionalDataPromise, // Unresolved promise
  });
}
```

### Rules for defer()

1. **Await critical data** - Data needed for initial render
2. **Don't await optional data** - Data that can load progressively
3. **Return promises directly** - Don't wrap in Promise.resolve()
4. **Use Suspense + Await** - To render deferred data

## `<Await>` Component

The `<Await>` component handles promise resolution in the UI.

### Basic Usage

```typescript
import { Await } from '@remix-run/react';
import { Suspense } from 'react';

<Suspense fallback={<Skeleton />}>
  <Await resolve={promiseFromLoader}>
    {(resolvedData) => <Component data={resolvedData} />}
  </Await>
</Suspense>
```

### Error Handling

```typescript
<Suspense fallback={<Skeleton />}>
  <Await resolve={promiseFromLoader} errorElement={<ErrorMessage />}>
    {(data) => <Component data={data} />}
  </Await>
</Suspense>
```

### Multiple Deferred Values

```typescript
export async function loader() {
  return defer({
    fast: await getFast(),
    slow1: getSlow1(), // Promise
    slow2: getSlow2(), // Promise
  });
}

export default function Component() {
  const { fast, slow1, slow2 } = useLoaderData<typeof loader>();

  return (
    <div>
      <h1>{fast.title}</h1>

      {/* Each resolves independently */}
      <Suspense fallback={<Skeleton />}>
        <Await resolve={slow1}>
          {(data) => <Component1 data={data} />}
        </Await>
      </Suspense>

      <Suspense fallback={<Skeleton />}>
        <Await resolve={slow2}>
          {(data) => <Component2 data={data} />}
        </Await>
      </Suspense>
    </div>
  );
}
```

## Practical Example: E-commerce Product Page

```typescript
// app/routes/products.$id.tsx
import { defer, LoaderFunctionArgs } from '@remix-run/node';
import { Await, useLoaderData } from '@remix-run/react';
import { Suspense } from 'react';

interface Product {
  id: string;
  title: string;
  price: number;
  image: string;
}

interface Review {
  id: string;
  author: string;
  rating: number;
  comment: string;
}

// Simulate API calls
async function getProduct(id: string): Promise<Product> {
  await new Promise((resolve) => setTimeout(resolve, 100)); // Fast: 100ms
  return {
    id,
    title: 'Awesome Product',
    price: 99.99,
    image: '/product.jpg',
  };
}

async function getReviews(id: string): Promise<Review[]> {
  await new Promise((resolve) => setTimeout(resolve, 3000)); // Slow: 3s
  return [
    { id: '1', author: 'Alice', rating: 5, comment: 'Great!' },
    { id: '2', author: 'Bob', rating: 4, comment: 'Good value' },
  ];
}

async function getRecommendations(id: string): Promise<Product[]> {
  await new Promise((resolve) => setTimeout(resolve, 2000)); // Slow: 2s
  return [
    { id: '2', title: 'Related Product 1', price: 79.99, image: '/p2.jpg' },
    { id: '3', title: 'Related Product 2', price: 89.99, image: '/p3.jpg' },
  ];
}

export async function loader({ params }: LoaderFunctionArgs) {
  const productId = params.id!;

  // Wait for critical data (product info)
  const product = await getProduct(productId);

  // Don't wait for optional data (reviews, recommendations)
  const reviewsPromise = getReviews(productId);
  const recommendationsPromise = getRecommendations(productId);

  return defer({
    product, // Critical: renders immediately
    reviews: reviewsPromise, // Streams in after 3s
    recommendations: recommendationsPromise, // Streams in after 2s
  });
}

export default function ProductPage() {
  const { product, reviews, recommendations } = useLoaderData<typeof loader>();

  return (
    <div style={{ maxWidth: '1200px', margin: '0 auto', padding: '20px' }}>
      {/* Critical data - renders immediately */}
      <div style={{ display: 'flex', gap: '20px', marginBottom: '40px' }}>
        <img
          src={product.image}
          alt={product.title}
          style={{ width: '300px', height: '300px', objectFit: 'cover' }}
        />
        <div>
          <h1>{product.title}</h1>
          <p style={{ fontSize: '24px', color: 'green' }}>
            ${product.price}
          </p>
          <button
            style={{
              padding: '15px 30px',
              fontSize: '18px',
              background: 'blue',
              color: 'white',
              border: 'none',
              cursor: 'pointer',
            }}
          >
            Add to Cart
          </button>
        </div>
      </div>

      {/* Reviews - streams in after 3s */}
      <div style={{ marginBottom: '40px' }}>
        <h2>Reviews</h2>
        <Suspense fallback={<ReviewsSkeleton />}>
          <Await
            resolve={reviews}
            errorElement={<p>Failed to load reviews</p>}
          >
            {(reviewsData) => (
              <div>
                {reviewsData.map((review) => (
                  <div
                    key={review.id}
                    style={{
                      border: '1px solid #ccc',
                      padding: '15px',
                      marginBottom: '10px',
                    }}
                  >
                    <div>
                      <strong>{review.author}</strong> - {review.rating}⭐
                    </div>
                    <p>{review.comment}</p>
                  </div>
                ))}
              </div>
            )}
          </Await>
        </Suspense>
      </div>

      {/* Recommendations - streams in after 2s */}
      <div>
        <h2>You May Also Like</h2>
        <Suspense fallback={<RecommendationsSkeleton />}>
          <Await
            resolve={recommendations}
            errorElement={<p>Failed to load recommendations</p>}
          >
            {(recsData) => (
              <div style={{ display: 'flex', gap: '20px' }}>
                {recsData.map((rec) => (
                  <div
                    key={rec.id}
                    style={{ border: '1px solid #ccc', padding: '10px' }}
                  >
                    <img
                      src={rec.image}
                      alt={rec.title}
                      style={{ width: '150px' }}
                    />
                    <h3>{rec.title}</h3>
                    <p>${rec.price}</p>
                  </div>
                ))}
              </div>
            )}
          </Await>
        </Suspense>
      </div>
    </div>
  );
}

// Loading skeletons
function ReviewsSkeleton() {
  return (
    <div>
      {[1, 2, 3].map((i) => (
        <div
          key={i}
          style={{
            border: '1px solid #ccc',
            padding: '15px',
            marginBottom: '10px',
            animation: 'pulse 1.5s infinite',
          }}
        >
          <div
            style={{
              height: '20px',
              background: '#e0e0e0',
              marginBottom: '10px',
              width: '30%',
            }}
          />
          <div style={{ height: '40px', background: '#e0e0e0' }} />
        </div>
      ))}
    </div>
  );
}

function RecommendationsSkeleton() {
  return (
    <div style={{ display: 'flex', gap: '20px' }}>
      {[1, 2, 3].map((i) => (
        <div
          key={i}
          style={{
            border: '1px solid #ccc',
            padding: '10px',
            width: '150px',
          }}
        >
          <div
            style={{
              width: '150px',
              height: '150px',
              background: '#e0e0e0',
              marginBottom: '10px',
            }}
          />
          <div
            style={{ height: '20px', background: '#e0e0e0', marginBottom: '5px' }}
          />
          <div style={{ height: '20px', background: '#e0e0e0', width: '50%' }} />
        </div>
      ))}
    </div>
  );
}
```

**User Experience:**
1. Navigate to product page
2. **Immediately see** product info and "Add to Cart" (100ms)
3. See loading skeletons for reviews and recommendations
4. **After 2s:** Recommendations appear
5. **After 3s:** Reviews appear

Total perceived wait: **100ms** (not 3 seconds!)

## When to Use defer()

### Use defer() when:
- Data is optional (not critical for initial render)
- Data is slow to fetch (>500ms)
- You want progressive enhancement
- Multiple independent slow queries

### Don't use defer() when:
- Data is critical for layout
- Data is fast (<200ms)
- SEO requires the data in initial HTML
- Error in data should block render

## Comparison with Next.js

Next.js 13+ has similar functionality with React Server Components and Suspense, but it's more complex:

**Next.js (App Router):**
```typescript
// app/product/[id]/page.tsx
async function getProduct(id: string) {
  const res = await fetch(`/api/product/${id}`);
  return res.json();
}

export default async function ProductPage({ params }) {
  const product = await getProduct(params.id);

  return (
    <div>
      <h1>{product.title}</h1>
      <Suspense fallback={<ReviewsSkeleton />}>
        <Reviews productId={params.id} />
      </Suspense>
    </div>
  );
}

// Separate component for reviews
async function Reviews({ productId }: { productId: string }) {
  const reviews = await getReviews(productId);
  return <div>{/* render reviews */}</div>;
}
```

**Remix (Simpler):**
```typescript
export async function loader({ params }: LoaderFunctionArgs) {
  const product = await getProduct(params.id);
  return defer({
    product,
    reviews: getReviews(params.id), // Don't await
  });
}

export default function ProductPage() {
  const { product, reviews } = useLoaderData<typeof loader>();
  return (
    <div>
      <h1>{product.title}</h1>
      <Suspense fallback={<ReviewsSkeleton />}>
        <Await resolve={reviews}>
          {(data) => <div>{/* render reviews */}</div>}
        </Await>
      </Suspense>
    </div>
  );
}
```

**Remix advantages:**
- Single file (loader + component)
- Clear data flow (loader returns all data)
- Better type inference
- Works with Forms and actions

## Advanced Patterns

### 1. Nested Deferred Data

```typescript
export async function loader() {
  return defer({
    user: await getUser(),
    posts: defer({
      recent: getRecentPosts(),
      popular: getPopularPosts(),
    }),
  });
}

<Suspense fallback={<p>Loading posts...</p>}>
  <Await resolve={data.posts}>
    {(posts) => (
      <>
        <Suspense fallback={<p>Loading recent...</p>}>
          <Await resolve={posts.recent}>
            {(recent) => <RecentPosts posts={recent} />}
          </Await>
        </Suspense>

        <Suspense fallback={<p>Loading popular...</p>}>
          <Await resolve={posts.popular}>
            {(popular) => <PopularPosts posts={popular} />}
          </Await>
        </Suspense>
      </>
    )}
  </Await>
</Suspense>
```

### 2. Conditional Deferring

```typescript
export async function loader({ request }: LoaderFunctionArgs) {
  const userAgent = request.headers.get('user-agent');
  const isMobile = userAgent?.includes('Mobile');

  const product = await getProduct();

  // Defer reviews on mobile (slower connection), wait on desktop
  const reviews = isMobile
    ? getReviews() // Promise (deferred)
    : await getReviews(); // Resolved

  return defer({
    product,
    reviews,
  });
}
```

### 3. Timeout for Deferred Data

```typescript
export async function loader() {
  const product = await getProduct();

  const reviewsWithTimeout = Promise.race([
    getReviews(),
    new Promise((_, reject) =>
      setTimeout(() => reject(new Error('Timeout')), 5000)
    ),
  ]);

  return defer({
    product,
    reviews: reviewsWithTimeout,
  });
}
```

## Hands-On Exercise: Blog Post with Streaming Comments

**Goal:** Create a blog post page that renders immediately, then streams comments.

### Requirements

1. Show post title and content immediately
2. Stream comments after 2 seconds
3. Show skeleton loader for comments
4. Handle comment loading errors
5. Use defer() and `<Await>`

### Acceptance Criteria

- [ ] Route at `app/routes/posts.$slug.streaming.tsx`
- [ ] Loader awaits post data (fast)
- [ ] Loader defers comments data (slow - 2s delay)
- [ ] Post renders immediately
- [ ] Comments section shows skeleton while loading
- [ ] Comments render after 2 seconds
- [ ] Error boundary for failed comment loading
- [ ] TypeScript types work correctly

### Starter Template

```typescript
// app/routes/posts.$slug.streaming.tsx
import { defer, LoaderFunctionArgs } from '@remix-run/node';
import { Await, useLoaderData } from '@remix-run/react';
import { Suspense } from 'react';

interface Post {
  slug: string;
  title: string;
  content: string;
  author: string;
}

interface Comment {
  id: string;
  author: string;
  text: string;
}

async function getPost(slug: string): Promise<Post> {
  await new Promise((resolve) => setTimeout(resolve, 100)); // Fast
  return {
    slug,
    title: 'Understanding Remix Streaming',
    content: 'This is a blog post about streaming data in Remix...',
    author: 'Jane Doe',
  };
}

async function getComments(slug: string): Promise<Comment[]> {
  await new Promise((resolve) => setTimeout(resolve, 2000)); // Slow
  return [
    { id: '1', author: 'Alice', text: 'Great post!' },
    { id: '2', author: 'Bob', text: 'Very helpful, thanks!' },
    { id: '3', author: 'Charlie', text: 'Looking forward to more content!' },
  ];
}

export async function loader({ params }: LoaderFunctionArgs) {
  // TODO: Await post, defer comments
}

export default function BlogPost() {
  // TODO: Render post immediately
  // TODO: Stream comments with Suspense + Await
}

function CommentsSkeleton() {
  // TODO: Loading skeleton
}
```

### Solution (Try not to peek!)

<details>
<summary>Click to reveal solution</summary>

```typescript
// app/routes/posts.$slug.streaming.tsx
import { defer, LoaderFunctionArgs } from '@remix-run/node';
import { Await, useLoaderData } from '@remix-run/react';
import { Suspense } from 'react';

interface Post {
  slug: string;
  title: string;
  content: string;
  author: string;
}

interface Comment {
  id: string;
  author: string;
  text: string;
}

async function getPost(slug: string): Promise<Post> {
  await new Promise((resolve) => setTimeout(resolve, 100));
  return {
    slug,
    title: 'Understanding Remix Streaming',
    content:
      'This is a blog post about streaming data in Remix. Streaming allows you to show content progressively, improving perceived performance. Instead of waiting for all data to load, you can show critical content immediately and stream in optional data as it becomes available.',
    author: 'Jane Doe',
  };
}

async function getComments(slug: string): Promise<Comment[]> {
  await new Promise((resolve) => setTimeout(resolve, 2000));
  return [
    { id: '1', author: 'Alice', text: 'Great post! Very informative.' },
    { id: '2', author: 'Bob', text: 'Very helpful, thanks for sharing!' },
    {
      id: '3',
      author: 'Charlie',
      text: 'Looking forward to more content like this!',
    },
  ];
}

export async function loader({ params }: LoaderFunctionArgs) {
  const slug = params.slug!;

  // Wait for critical post data
  const post = await getPost(slug);

  // Don't wait for comments
  const commentsPromise = getComments(slug);

  return defer({
    post, // Resolved
    comments: commentsPromise, // Promise
  });
}

export default function BlogPost() {
  const { post, comments } = useLoaderData<typeof loader>();

  return (
    <div style={{ maxWidth: '800px', margin: '0 auto', padding: '20px' }}>
      {/* Critical content - renders immediately */}
      <article>
        <h1>{post.title}</h1>
        <p style={{ color: '#666', marginBottom: '20px' }}>By {post.author}</p>
        <div style={{ lineHeight: '1.6' }}>{post.content}</div>
      </article>

      {/* Comments - streams in after 2 seconds */}
      <div style={{ marginTop: '40px' }}>
        <h2>Comments</h2>
        <Suspense fallback={<CommentsSkeleton />}>
          <Await
            resolve={comments}
            errorElement={
              <p style={{ color: 'red' }}>
                Failed to load comments. Please try again later.
              </p>
            }
          >
            {(commentsData) => (
              <div>
                {commentsData.map((comment) => (
                  <div
                    key={comment.id}
                    style={{
                      border: '1px solid #ccc',
                      padding: '15px',
                      marginBottom: '15px',
                      borderRadius: '5px',
                    }}
                  >
                    <p style={{ fontWeight: 'bold', marginBottom: '5px' }}>
                      {comment.author}
                    </p>
                    <p>{comment.text}</p>
                  </div>
                ))}
              </div>
            )}
          </Await>
        </Suspense>
      </div>

      <div
        style={{
          marginTop: '40px',
          padding: '15px',
          background: '#f0f0f0',
          borderRadius: '5px',
        }}
      >
        <p>
          <strong>Try this:</strong>
        </p>
        <ul>
          <li>Notice the post content appears immediately (~100ms)</li>
          <li>Comments section shows loading skeleton</li>
          <li>After 2 seconds, comments appear</li>
          <li>Total perceived wait: 100ms (not 2.1 seconds!)</li>
        </ul>
      </div>
    </div>
  );
}

function CommentsSkeleton() {
  return (
    <div>
      {[1, 2, 3].map((i) => (
        <div
          key={i}
          style={{
            border: '1px solid #ccc',
            padding: '15px',
            marginBottom: '15px',
            borderRadius: '5px',
          }}
        >
          <div
            style={{
              height: '20px',
              background: '#e0e0e0',
              marginBottom: '10px',
              width: '30%',
              borderRadius: '3px',
            }}
          />
          <div
            style={{
              height: '40px',
              background: '#e0e0e0',
              borderRadius: '3px',
            }}
          />
        </div>
      ))}
    </div>
  );
}
```

</details>

## Key Takeaways

1. **defer() for progressive rendering** - Show fast data immediately
2. **Don't await slow promises** - Return promises directly in defer()
3. **Use Suspense + Await** - To render deferred data in UI
4. **Skeleton screens improve UX** - Show loading states, not blank space
5. **Defer optional data only** - Critical data should be awaited
6. **Simpler than Next.js** - Single file, clear data flow

## Common Questions

**Q: Does defer() work without JavaScript?**
A: Partially. The initial HTML includes fast data. Slow data requires JS to stream in. Without JS, users see skeleton loaders indefinitely.

**Q: Can I defer all data?**
A: Technically yes, but you should await at least some critical data for initial render and SEO.

**Q: What about SEO?**
A: Deferred data isn't in initial HTML, so search engines won't see it. Await data that's important for SEO.

**Q: How is this different from client-side loading with useFetcher?**
A: defer() starts loading on server immediately. useFetcher starts after client renders. defer() is faster.

## Next Steps

Move on to **Tutorial 10: Headers & Cache Control** to learn how to optimize performance with caching.

## Additional Resources

- [Remix Docs: Streaming](https://remix.run/docs/en/main/guides/streaming)
- [Remix Docs: defer](https://remix.run/docs/en/main/utils/defer)
- [Remix Docs: Await Component](https://remix.run/docs/en/main/components/await)
- [Video: Streaming Data in Remix](https://www.youtube.com/watch?v=95B8mnhzoCM)
