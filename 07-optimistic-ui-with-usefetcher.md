# Tutorial 7: Optimistic UI with useFetcher

**Phase:** Advanced (Week 3)
**Difficulty:** Advanced
**Duration:** 3 hours
**Prerequisites:** Tutorials 1-6

## Learning Objectives

By the end of this tutorial, you will:

1. Understand useFetcher and when to use it vs Form
2. Implement optimistic UI updates for instant feedback
3. Handle multiple concurrent requests
4. Build non-navigational mutations (like, favorite, delete)
5. Create loading skeletons and pending states
6. Compare with React Query's optimistic updates

## What is useFetcher?

**useFetcher** is a hook for:
- Calling loaders/actions **without navigation**
- Making multiple requests in parallel
- Implementing optimistic UI
- Building interactions like "like", "bookmark", "delete"

**Use Form when:**
- Navigating to a different page
- Full page mutations
- Traditional form submissions

**Use useFetcher when:**
- Staying on the same page
- Multiple independent actions
- Optimistic UI needed
- Loading data in background

## useFetcher vs Form Comparison

### Regular Form (with Navigation)

```typescript
// Submitting navigates and triggers page revalidation
<Form method="post" action="/posts/123">
  <button name="intent" value="delete">Delete</button>
</Form>
// After submit: navigates away, loaders rerun
```

### useFetcher (No Navigation)

```typescript
// Submitting stays on page, action runs in background
const fetcher = useFetcher();

<fetcher.Form method="post" action="/posts/123">
  <button name="intent" value="delete">Delete</button>
</fetcher.Form>
// After submit: stays on page, loaders rerun, instant feedback
```

## Basic useFetcher Usage

### Simple Like Button

```typescript
// app/routes/posts.$id.tsx
import { json, ActionFunctionArgs, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData, useFetcher } from '@remix-run/react';

export async function loader({ params }: LoaderFunctionArgs) {
  const post = await getPost(params.id);
  return json({ post });
}

export async function action({ request, params }: ActionFunctionArgs) {
  const formData = await request.formData();
  const intent = formData.get('intent');

  if (intent === 'like') {
    await toggleLike(params.id);
    const post = await getPost(params.id);
    return json({ post });
  }

  return json({ success: true });
}

export default function Post() {
  const { post } = useLoaderData<typeof loader>();
  const fetcher = useFetcher();

  // Check if currently submitting
  const isLiking =
    fetcher.state === 'submitting' &&
    fetcher.formData?.get('intent') === 'like';

  return (
    <div>
      <h1>{post.title}</h1>
      <p>{post.content}</p>

      <fetcher.Form method="post">
        <button name="intent" value="like" disabled={isLiking}>
          {isLiking ? 'Liking...' : `❤️ Like (${post.likes})`}
        </button>
      </fetcher.Form>
    </div>
  );
}
```

**What happens:**
1. User clicks like button
2. fetcher submits action without navigation
3. Action runs, updates likes count
4. Loader reruns automatically
5. Component re-renders with new count
6. User stays on the same page

## Optimistic UI

**Optimistic UI** = Update UI immediately, then sync with server.

### Basic Optimistic Update

```typescript
export default function Post() {
  const { post } = useLoaderData<typeof loader>();
  const fetcher = useFetcher();

  // Optimistic likes count
  const optimisticLikes =
    fetcher.formData?.get('intent') === 'like'
      ? post.likes + 1 // Assume like will succeed
      : post.likes; // Use server data

  return (
    <div>
      <h1>{post.title}</h1>

      <fetcher.Form method="post">
        <button name="intent" value="like">
          ❤️ Like ({optimisticLikes})
        </button>
      </fetcher.Form>
    </div>
  );
}
```

**Flow:**
1. User clicks like → `optimisticLikes` = `post.likes + 1` (instant!)
2. Server processes → action completes
3. Loader reruns → `post.likes` updated from server
4. `fetcher.formData` clears → now shows server data

### Advanced Optimistic Update (Toggle)

```typescript
export default function Post() {
  const { post } = useLoaderData<typeof loader>();
  const fetcher = useFetcher();

  // Determine optimistic state
  let isLiked = post.isLiked;
  let likes = post.likes;

  if (fetcher.formData?.get('intent') === 'like') {
    // Optimistically toggle
    isLiked = !post.isLiked;
    likes = post.isLiked ? post.likes - 1 : post.likes + 1;
  }

  return (
    <div>
      <h1>{post.title}</h1>

      <fetcher.Form method="post">
        <button name="intent" value="like">
          {isLiked ? '❤️ Liked' : '🤍 Like'} ({likes})
        </button>
      </fetcher.Form>
    </div>
  );
}
```

## fetcher States

### Understanding fetcher.state

```typescript
const fetcher = useFetcher();

// idle: Not doing anything
// submitting: Sending request (formData available)
// loading: Waiting for revalidation after action
```

### Complete State Example

```typescript
export default function TodoItem({ todo }) {
  const fetcher = useFetcher();

  const isDeleting =
    fetcher.state !== 'idle' &&
    fetcher.formData?.get('todoId') === todo.id;

  return (
    <div style={{ opacity: isDeleting ? 0.5 : 1 }}>
      <span>{todo.title}</span>

      <fetcher.Form method="post" action="/todos/delete">
        <input type="hidden" name="todoId" value={todo.id} />
        <button disabled={isDeleting}>
          {isDeleting ? 'Deleting...' : 'Delete'}
        </button>
      </fetcher.Form>

      {fetcher.state === 'submitting' && <span>Sending...</span>}
      {fetcher.state === 'loading' && <span>Updating...</span>}
    </div>
  );
}
```

## fetcher.load() - Loading Data

Use `fetcher.load()` to load data from a loader without navigation.

### Search Suggestions Example

```typescript
// app/routes/api.search.ts (Resource Route)
import { json, LoaderFunctionArgs } from '@remix-run/node';

export async function loader({ request }: LoaderFunctionArgs) {
  const url = new URL(request.url);
  const q = url.searchParams.get('q');

  if (!q) return json({ results: [] });

  const results = await searchPosts(q);
  return json({ results });
}
```

```typescript
// app/routes/posts.tsx
import { useFetcher } from '@remix-run/react';
import { useEffect, useState } from 'react';

export default function Posts() {
  const fetcher = useFetcher<typeof loader>();
  const [query, setQuery] = useState('');

  useEffect(() => {
    if (query.length > 2) {
      fetcher.load(`/api/search?q=${encodeURIComponent(query)}`);
    }
  }, [query]);

  return (
    <div>
      <input
        type="text"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search posts..."
      />

      {fetcher.state === 'loading' && <p>Searching...</p>}

      {fetcher.data?.results && (
        <ul>
          {fetcher.data.results.map((post) => (
            <li key={post.id}>{post.title}</li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

## Multiple Concurrent Fetchers

You can have multiple fetchers running simultaneously.

### Todo List with Multiple Actions

```typescript
export default function TodoList() {
  const { todos } = useLoaderData<typeof loader>();

  return (
    <ul>
      {todos.map((todo) => (
        <TodoItem key={todo.id} todo={todo} />
      ))}
    </ul>
  );
}

function TodoItem({ todo }) {
  const toggleFetcher = useFetcher();
  const deleteFetcher = useFetcher();

  // Optimistic toggle
  let completed = todo.completed;
  if (toggleFetcher.formData) {
    completed = !todo.completed;
  }

  const isDeleting = deleteFetcher.state !== 'idle';

  return (
    <li style={{ opacity: isDeleting ? 0.5 : 1 }}>
      {/* Toggle checkbox */}
      <toggleFetcher.Form method="post" action="/todos/toggle">
        <input type="hidden" name="id" value={todo.id} />
        <input
          type="checkbox"
          checked={completed}
          onChange={(e) => e.currentTarget.form?.requestSubmit()}
        />
      </toggleFetcher.Form>

      <span style={{ textDecoration: completed ? 'line-through' : 'none' }}>
        {todo.title}
      </span>

      {/* Delete button */}
      <deleteFetcher.Form method="post" action="/todos/delete">
        <input type="hidden" name="id" value={todo.id} />
        <button disabled={isDeleting}>
          {isDeleting ? 'Deleting...' : 'Delete'}
        </button>
      </deleteFetcher.Form>
    </li>
  );
}
```

**Benefits:**
- Each todo has independent fetchers
- Multiple todos can be toggled/deleted simultaneously
- No state conflicts
- Automatic revalidation after all complete

## Practical Patterns

### 1. Infinite Scroll

```typescript
import { useFetcher } from '@remix-run/react';
import { useEffect, useRef } from 'react';

export default function PostsList() {
  const { posts, page, hasMore } = useLoaderData<typeof loader>();
  const fetcher = useFetcher();
  const loadMoreRef = useRef<HTMLDivElement>(null);

  // All posts: initial + fetched
  const allPosts = [
    ...posts,
    ...(fetcher.data?.posts || []),
  ];

  useEffect(() => {
    if (!loadMoreRef.current || !hasMore) return;

    const observer = new IntersectionObserver((entries) => {
      if (entries[0].isIntersecting && fetcher.state === 'idle') {
        fetcher.load(`/api/posts?page=${page + 1}`);
      }
    });

    observer.observe(loadMoreRef.current);
    return () => observer.disconnect();
  }, [page, hasMore, fetcher]);

  return (
    <div>
      {allPosts.map((post) => (
        <div key={post.id}>
          <h2>{post.title}</h2>
        </div>
      ))}

      {hasMore && (
        <div ref={loadMoreRef}>
          {fetcher.state === 'loading' ? 'Loading more...' : 'Load more'}
        </div>
      )}
    </div>
  );
}
```

### 2. Inline Editing

```typescript
function EditableTitle({ post }) {
  const fetcher = useFetcher();
  const [isEditing, setIsEditing] = useState(false);

  // Optimistic title
  const title = fetcher.formData?.get('title') || post.title;

  if (!isEditing) {
    return (
      <h1 onClick={() => setIsEditing(true)}>
        {title}
      </h1>
    );
  }

  return (
    <fetcher.Form
      method="post"
      action="/posts/update-title"
      onSubmit={() => setIsEditing(false)}
    >
      <input type="hidden" name="postId" value={post.id} />
      <input
        name="title"
        defaultValue={post.title}
        autoFocus
        onBlur={(e) => e.currentTarget.form?.requestSubmit()}
      />
    </fetcher.Form>
  );
}
```

### 3. Newsletter Signup (Non-blocking)

```typescript
export default function NewsletterSignup() {
  const fetcher = useFetcher();

  const isSubscribing = fetcher.state === 'submitting';
  const isSubscribed = fetcher.data?.success;

  if (isSubscribed) {
    return <p>✅ Thanks for subscribing!</p>;
  }

  return (
    <fetcher.Form method="post" action="/api/newsletter">
      <input
        name="email"
        type="email"
        placeholder="your@email.com"
        required
        disabled={isSubscribing}
      />
      <button disabled={isSubscribing}>
        {isSubscribing ? 'Subscribing...' : 'Subscribe'}
      </button>

      {fetcher.data?.error && (
        <p style={{ color: 'red' }}>{fetcher.data.error}</p>
      )}
    </fetcher.Form>
  );
}
```

### 4. Auto-save Draft

```typescript
import { useEffect } from 'react';
import { useFetcher, useLoaderData } from '@remix-run/react';
import { useDebounce } from '~/hooks/useDebounce';

export default function PostEditor() {
  const { post } = useLoaderData<typeof loader>();
  const fetcher = useFetcher();
  const [content, setContent] = useState(post.content);

  // Debounce auto-save
  const debouncedContent = useDebounce(content, 1000);

  useEffect(() => {
    if (debouncedContent !== post.content) {
      fetcher.submit(
        { content: debouncedContent, postId: post.id },
        { method: 'post', action: '/posts/auto-save' }
      );
    }
  }, [debouncedContent]);

  return (
    <div>
      <textarea
        value={content}
        onChange={(e) => setContent(e.target.value)}
        rows={20}
      />

      {fetcher.state === 'submitting' && <span>Saving...</span>}
      {fetcher.state === 'idle' && fetcher.data && <span>✅ Saved</span>}
    </div>
  );
}
```

## Comparison with React Query

### React Query Optimistic Update

```typescript
// React Query version (client-only)
const mutation = useMutation({
  mutationFn: (id) => fetch(`/api/like/${id}`, { method: 'POST' }),
  onMutate: async (id) => {
    await queryClient.cancelQueries(['post', id]);
    const previous = queryClient.getQueryData(['post', id]);

    // Optimistic update
    queryClient.setQueryData(['post', id], (old) => ({
      ...old,
      likes: old.likes + 1,
    }));

    return { previous };
  },
  onError: (err, id, context) => {
    // Rollback
    queryClient.setQueryData(['post', id], context.previous);
  },
  onSettled: (id) => {
    queryClient.invalidateQueries(['post', id]);
  },
});

// Usage
<button onClick={() => mutation.mutate(post.id)}>
  Like ({post.likes})
</button>
```

### Remix useFetcher Version

```typescript
// Remix version (progressively enhanced)
const fetcher = useFetcher();

const optimisticLikes = fetcher.formData
  ? post.likes + 1
  : post.likes;

<fetcher.Form method="post">
  <button name="intent" value="like">
    Like ({optimisticLikes})
  </button>
</fetcher.Form>
```

**Remix advantages:**
- Works without JavaScript (progressive enhancement)
- No manual cache management
- Automatic revalidation
- Server-side validation still runs
- Simpler code

## Hands-On Exercise: Build an Optimistic Todo App

**Goal:** Create a todo app with optimistic UI for instant feedback.

### Requirements

1. List todos with toggle and delete actions
2. Add new todo with optimistic insert
3. Toggle checkbox with optimistic state
4. Delete with fade-out animation
5. All mutations use useFetcher
6. Show loading states appropriately

### Acceptance Criteria

- [ ] Route at `app/routes/todos-optimistic.tsx`
- [ ] Loader returns todos from in-memory array
- [ ] Action handles: create, toggle, delete
- [ ] Create form uses fetcher with optimistic insert
- [ ] Toggle uses fetcher with optimistic state flip
- [ ] Delete uses fetcher with fade-out effect
- [ ] Each todo has independent fetchers (no conflicts)
- [ ] Form resets after successful create
- [ ] Loading states shown during mutations

### Starter Template

```typescript
// app/routes/todos-optimistic.tsx
import { json, ActionFunctionArgs, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData, useFetcher } from '@remix-run/react';

interface Todo {
  id: string;
  title: string;
  completed: boolean;
}

let todos: Todo[] = [
  { id: '1', title: 'Learn useFetcher', completed: false },
];

export async function loader({}: LoaderFunctionArgs) {
  // TODO: Return todos
}

export async function action({ request }: ActionFunctionArgs) {
  // TODO: Handle create, toggle, delete intents
}

export default function TodosOptimistic() {
  // TODO: Get loader data
  // TODO: Create fetcher for new todo form

  return (
    <div>
      <h1>Optimistic Todos</h1>
      {/* TODO: Create form with fetcher */}
      {/* TODO: Render todo list */}
    </div>
  );
}

function TodoItem({ todo }: { todo: Todo }) {
  // TODO: Create fetchers for toggle and delete
  // TODO: Calculate optimistic states
  // TODO: Render with optimistic UI
}
```

### Solution (Try not to peek!)

<details>
<summary>Click to reveal solution</summary>

```typescript
// app/routes/todos-optimistic.tsx
import { json, ActionFunctionArgs, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData, useFetcher } from '@remix-run/react';
import { useEffect, useRef } from 'react';

interface Todo {
  id: string;
  title: string;
  completed: boolean;
}

let todos: Todo[] = [
  { id: '1', title: 'Learn useFetcher', completed: false },
  { id: '2', title: 'Build optimistic UI', completed: false },
];

export async function loader({}: LoaderFunctionArgs) {
  return json({ todos });
}

export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const intent = formData.get('intent');

  switch (intent) {
    case 'create': {
      const title = formData.get('title') as string;
      if (!title.trim()) {
        return json({ error: 'Title required' }, { status: 400 });
      }
      todos.push({
        id: Date.now().toString(),
        title,
        completed: false,
      });
      return json({ success: true });
    }

    case 'toggle': {
      const id = formData.get('id') as string;
      const todo = todos.find((t) => t.id === id);
      if (todo) {
        todo.completed = !todo.completed;
      }
      return json({ success: true });
    }

    case 'delete': {
      const id = formData.get('id') as string;
      todos = todos.filter((t) => t.id !== id);
      return json({ success: true });
    }

    default:
      return json({ error: 'Invalid intent' }, { status: 400 });
  }
}

export default function TodosOptimistic() {
  const { todos } = useLoaderData<typeof loader>();
  const createFetcher = useFetcher();
  const formRef = useRef<HTMLFormElement>(null);

  // Reset form after successful create
  useEffect(() => {
    if (createFetcher.state === 'idle' && createFetcher.data?.success) {
      formRef.current?.reset();
    }
  }, [createFetcher.state, createFetcher.data]);

  // Optimistic new todo
  const optimisticTitle = createFetcher.formData?.get('title') as string;
  const displayTodos = optimisticTitle
    ? [
        ...todos,
        {
          id: 'temp',
          title: optimisticTitle,
          completed: false,
        },
      ]
    : todos;

  return (
    <div style={{ maxWidth: '600px', margin: '0 auto', padding: '20px' }}>
      <h1>Optimistic Todos</h1>

      {/* Create form */}
      <createFetcher.Form method="post" ref={formRef} style={{ marginBottom: '20px' }}>
        <input type="hidden" name="intent" value="create" />
        <input
          name="title"
          placeholder="What needs to be done?"
          style={{ padding: '10px', width: '70%' }}
          required
        />
        <button
          style={{ padding: '10px', marginLeft: '10px' }}
          disabled={createFetcher.state === 'submitting'}
        >
          {createFetcher.state === 'submitting' ? 'Adding...' : 'Add'}
        </button>
      </createFetcher.Form>

      {/* Todo list */}
      <ul style={{ listStyle: 'none', padding: 0 }}>
        {displayTodos.map((todo) => (
          <TodoItem key={todo.id} todo={todo} />
        ))}
      </ul>
    </div>
  );
}

function TodoItem({ todo }: { todo: Todo }) {
  const toggleFetcher = useFetcher();
  const deleteFetcher = useFetcher();

  // Optimistic completed state
  let completed = todo.completed;
  if (toggleFetcher.formData?.get('id') === todo.id) {
    completed = !todo.completed;
  }

  // Deleting state
  const isDeleting = deleteFetcher.state !== 'idle';

  return (
    <li
      style={{
        padding: '10px',
        border: '1px solid #ccc',
        marginBottom: '10px',
        display: 'flex',
        alignItems: 'center',
        opacity: isDeleting ? 0.3 : 1,
        transition: 'opacity 0.3s',
      }}
    >
      {/* Toggle */}
      <toggleFetcher.Form method="post" style={{ marginRight: '10px' }}>
        <input type="hidden" name="intent" value="toggle" />
        <input type="hidden" name="id" value={todo.id} />
        <input
          type="checkbox"
          checked={completed}
          onChange={(e) => e.currentTarget.form?.requestSubmit()}
          disabled={toggleFetcher.state === 'submitting'}
        />
      </toggleFetcher.Form>

      <span
        style={{
          flex: 1,
          textDecoration: completed ? 'line-through' : 'none',
          color: completed ? '#999' : 'inherit',
        }}
      >
        {todo.title}
      </span>

      {/* Delete */}
      <deleteFetcher.Form method="post">
        <input type="hidden" name="intent" value="delete" />
        <input type="hidden" name="id" value={todo.id} />
        <button
          style={{ color: 'red' }}
          disabled={isDeleting}
        >
          {isDeleting ? 'Deleting...' : 'Delete'}
        </button>
      </deleteFetcher.Form>
    </li>
  );
}
```

</details>

## Key Takeaways

1. **useFetcher for non-navigational mutations** - Stay on the same page
2. **fetcher.Form vs Form** - fetcher for local actions, Form for navigation
3. **Optimistic UI with formData** - Instant feedback before server responds
4. **Multiple fetchers can run concurrently** - Each is independent
5. **fetcher.load() for background data** - Load without navigation
6. **Progressive enhancement maintained** - Works without JavaScript

## Common Questions

**Q: When should I use optimistic UI?**
A: Use optimistic UI for:
- High-confidence mutations (like, bookmark)
- Actions with visible state changes
- Improving perceived performance
Don't use for critical actions (payments, deletions with consequences).

**Q: What if optimistic update fails?**
A: Remix automatically reverts to server data when the loader reruns. You can also check `fetcher.data` for errors and show a message.

**Q: Can I use fetcher without a form?**
A: Yes! Use `fetcher.submit()`:
```typescript
fetcher.submit({ intent: 'like' }, { method: 'post' });
```

**Q: How many fetchers can I have?**
A: As many as you need. Each is independent and lightweight.

## Next Steps

Move on to **Tutorial 8: Parallel Data & Race Conditions** to learn advanced data loading patterns.

## Additional Resources

- [Remix Docs: useFetcher](https://remix.run/docs/en/main/hooks/use-fetcher)
- [Remix Docs: Optimistic UI](https://remix.run/docs/en/main/guides/optimistic-ui)
- [Video: useFetcher Deep Dive](https://www.youtube.com/watch?v=jd_bin5HPrw)
