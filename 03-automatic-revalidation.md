# Tutorial 3: Automatic Revalidation Magic

**Phase:** Foundation (Week 1)
**Difficulty:** Beginner
**Duration:** 2 hours
**Prerequisites:** Tutorial 1 (Loaders), Tutorial 2 (Actions)

## Learning Objectives

By the end of this tutorial, you will:

1. Understand Remix's automatic revalidation system
2. Know why you don't need React Query, SWR, or manual state management
3. Learn when and how loaders rerun automatically
4. Handle optimistic updates (preview of Tutorial 7)
5. Understand the difference between Remix and Next.js data synchronization

## The Problem Remix Solves

### The Next.js Way: Manual Synchronization

```typescript
// pages/todos.tsx (Next.js)
import { useState, useEffect } from 'react';
import useSWR from 'swr';

export default function TodosPage() {
  const { data: todos, mutate } = useSWR('/api/todos');
  const [optimisticTodos, setOptimisticTodos] = useState([]);

  async function addTodo(title: string) {
    // Optimistic update
    const tempId = Date.now();
    setOptimisticTodos([...optimisticTodos, { id: tempId, title, completed: false }]);

    try {
      // Make request
      const res = await fetch('/api/todos', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ title }),
      });

      // Revalidate manually
      await mutate();

      // Clear optimistic state
      setOptimisticTodos([]);
    } catch (error) {
      // Rollback optimistic update
      setOptimisticTodos([]);
      alert('Failed to add todo');
    }
  }

  async function deleteTodo(id: string) {
    // Optimistic update
    setOptimisticTodos(optimisticTodos.filter((t) => t.id !== id));

    try {
      await fetch(`/api/todos/${id}`, { method: 'DELETE' });
      await mutate(); // Manually revalidate
      setOptimisticTodos([]);
    } catch (error) {
      setOptimisticTodos([]);
      alert('Failed to delete');
    }
  }

  // Merge server data with optimistic updates
  const displayTodos = [...(todos || []), ...optimisticTodos];

  return (
    <div>
      {displayTodos.map((todo) => (
        <div key={todo.id}>
          <span>{todo.title}</span>
          <button onClick={() => deleteTodo(todo.id)}>Delete</button>
        </div>
      ))}
    </div>
  );
}
```

**Problems:**
- Manual `mutate()` calls
- Manual optimistic state management
- Manual error rollback
- Need external library (SWR/React Query)
- Easy to forget revalidation
- Race conditions if multiple mutations happen

### The Remix Way: Automatic Synchronization

```typescript
// app/routes/todos.tsx (Remix)
import { json, ActionFunctionArgs, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData, Form } from '@remix-run/react';

// Load data
export async function loader({}: LoaderFunctionArgs) {
  const todos = await getTodos();
  return json({ todos });
}

// Handle mutations
export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const intent = formData.get('intent');

  if (intent === 'create') {
    const title = formData.get('title') as string;
    await createTodo({ title });
  }

  if (intent === 'delete') {
    const id = formData.get('id') as string;
    await deleteTodo(id);
  }

  return json({ success: true });
  // When action returns, ALL loaders on page rerun automatically!
}

export default function TodosPage() {
  const { todos } = useLoaderData<typeof loader>();
  // This data is ALWAYS fresh after any action

  return (
    <div>
      {todos.map((todo) => (
        <div key={todo.id}>
          <span>{todo.title}</span>
          <Form method="post">
            <input type="hidden" name="intent" value="delete" />
            <input type="hidden" name="id" value={todo.id} />
            <button>Delete</button>
          </Form>
        </div>
      ))}
    </div>
  );
}
```

**Benefits:**
- Zero manual revalidation
- No external libraries needed
- No optimistic state management (for basic cases)
- No race conditions
- Always shows server truth

## How Automatic Revalidation Works

### The Flow

1. **User submits form** → Action runs on server
2. **Action completes** → Returns response
3. **Remix automatically calls ALL loaders** on the current page
4. **Loaders fetch fresh data** from server
5. **Components re-render** with new data

```
┌─────────────┐
│ User clicks │
│   submit    │
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   Action    │──┐
│   runs on   │  │ Mutation happens
│   server    │  │ (create/update/delete)
└──────┬──────┘  │
       │         │
       │◄────────┘
       ▼
┌─────────────┐
│  All page   │──┐
│   loaders   │  │ Fresh data fetched
│    rerun    │  │
└──────┬──────┘  │
       │         │
       │◄────────┘
       ▼
┌─────────────┐
│ Components  │
│  re-render  │
│  with fresh │
│    data     │
└─────────────┘
```

### Example: Blog with Comments

```typescript
// app/routes/posts.$postId.tsx
import { json, ActionFunctionArgs, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData, Form } from '@remix-run/react';

// Loader fetches post AND comments
export async function loader({ params }: LoaderFunctionArgs) {
  const [post, comments] = await Promise.all([
    getPost(params.postId),
    getComments(params.postId),
  ]);

  return json({ post, comments });
}

// Action adds a comment
export async function action({ request, params }: ActionFunctionArgs) {
  const formData = await request.formData();
  const content = formData.get('content') as string;

  await createComment({
    postId: params.postId,
    content,
  });

  // When this returns, the loader above reruns automatically
  // Fresh comments will be fetched
  return json({ success: true });
}

export default function PostPage() {
  const { post, comments } = useLoaderData<typeof loader>();
  // After adding a comment, this data refreshes automatically!

  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>

      <h2>Comments ({comments.length})</h2>
      {comments.map((comment) => (
        <div key={comment.id}>
          <p>{comment.content}</p>
        </div>
      ))}

      <h3>Add Comment</h3>
      <Form method="post">
        <textarea name="content" required />
        <button>Post Comment</button>
      </Form>
      {/* When submitted, comments refresh automatically! */}
    </article>
  );
}
```

**What happens:**
1. User types comment and clicks "Post Comment"
2. `action` runs, saves comment to database
3. Remix automatically calls `loader` again
4. Loader fetches fresh post and comments
5. Component re-renders with new comment visible

**You wrote ZERO synchronization code!**

## When Loaders Rerun

### Automatic Revalidation Triggers

| Trigger | Description | Example |
|---------|-------------|---------|
| **Action completion** | After any action on the route returns | Form submission |
| **Navigation** | When user navigates to the route | Clicking a Link |
| **URL search params change** | When ?search params change | Filtering/sorting |
| **Manual revalidation** | Using `useRevalidator()` hook | Polling for updates |

### What Gets Revalidated

```
Route Tree:
┌─────────────────┐
│  app/root.tsx   │  ← loader reruns
│   (layout)      │
└────────┬────────┘
         │
    ┌────▼────┐
    │ posts   │  ← loader reruns
    └────┬────┘
         │
    ┌────▼────────┐
    │ posts.$id   │  ← loader reruns + action ran here
    └─────────────┘

All loaders in the active route tree rerun!
```

## Comparing Remix vs Next.js + React Query

### Feature Comparison

| Feature | Next.js + React Query | Remix |
|---------|----------------------|-------|
| **Revalidation** | Manual `mutate()` calls | Automatic |
| **Cache management** | Configure cache keys, times | None needed |
| **Optimistic updates** | Manual with `onMutate` | useFetcher (Tutorial 7) |
| **Error handling** | Manual rollback logic | Automatic |
| **Loading states** | useIsMutating, etc. | useNavigation |
| **Bundle size** | +13kb (React Query) | 0kb (built-in) |

### Code Comparison: Todo Toggle

**Next.js + React Query:**

```typescript
// pages/todos.tsx
import { useMutation, useQueryClient } from '@tanstack/react-query';

function TodoItem({ todo }) {
  const queryClient = useQueryClient();

  const toggleMutation = useMutation({
    mutationFn: (id) =>
      fetch(`/api/todos/${id}/toggle`, { method: 'POST' }),

    // Optimistic update
    onMutate: async (id) => {
      await queryClient.cancelQueries(['todos']);
      const previousTodos = queryClient.getQueryData(['todos']);

      queryClient.setQueryData(['todos'], (old) =>
        old.map((t) =>
          t.id === id ? { ...t, completed: !t.completed } : t
        )
      );

      return { previousTodos };
    },

    // Rollback on error
    onError: (err, id, context) => {
      queryClient.setQueryData(['todos'], context.previousTodos);
    },

    // Refetch on success
    onSettled: () => {
      queryClient.invalidateQueries(['todos']);
    },
  });

  return (
    <div>
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={() => toggleMutation.mutate(todo.id)}
      />
      <span>{todo.title}</span>
    </div>
  );
}
```

**Remix:**

```typescript
// app/routes/todos.tsx
import { Form } from '@remix-run/react';

function TodoItem({ todo }) {
  return (
    <div>
      <Form method="post">
        <input type="hidden" name="intent" value="toggle" />
        <input type="hidden" name="id" value={todo.id} />
        <input
          type="checkbox"
          checked={todo.completed}
          onChange={(e) => e.currentTarget.form?.requestSubmit()}
        />
      </Form>
      <span>{todo.title}</span>
    </div>
  );
}

// Action handles it (in same file)
export async function action({ request }) {
  const formData = await request.formData();
  const id = formData.get('id');
  await toggleTodo(id);
  return json({ success: true });
  // Loader reruns automatically!
}
```

**Lines of code:**
- Next.js + React Query: ~30 lines
- Remix: ~15 lines

**Complexity:**
- Next.js: High (cache keys, optimistic updates, rollback)
- Remix: Low (just submit form)

## Advanced Patterns

### 1. Manual Revalidation with useRevalidator

Sometimes you want to refresh data without a mutation (e.g., polling).

```typescript
import { useRevalidator } from '@remix-run/react';
import { useEffect } from 'react';

export default function LiveScorePage() {
  const { revalidate } = useRevalidator();

  // Poll every 10 seconds
  useEffect(() => {
    const interval = setInterval(() => {
      revalidate();
    }, 10000);

    return () => clearInterval(interval);
  }, [revalidate]);

  const { score } = useLoaderData<typeof loader>();

  return <h1>Score: {score}</h1>;
}
```

### 2. Conditional Revalidation

```typescript
export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const intent = formData.get('intent');

  if (intent === 'draft') {
    // Save draft but don't trigger full revalidation
    await saveDraft(formData);
    return json({ success: true }, {
      headers: {
        'X-Remix-Revalidate': 'skip', // Skip automatic revalidation
      },
    });
  }

  // Publish triggers revalidation
  await publishPost(formData);
  return json({ success: true });
}
```

### 3. Invalidating Specific Routes

By default, all loaders in the route tree rerun. You can customize this:

```typescript
import { useRevalidator, useMatches } from '@remix-run/react';

function AdminPanel() {
  const revalidator = useRevalidator();

  function refreshAllData() {
    // Revalidates all loaders in current route tree
    revalidator.revalidate();
  }

  return <button onClick={refreshAllData}>Refresh</button>;
}
```

## Practical Example: Real-Time Todo App

Let's build a todo app that feels real-time without WebSockets.

```typescript
// app/routes/todos.tsx
import { json, ActionFunctionArgs, LoaderFunctionArgs } from '@remix-run/node';
import {
  useLoaderData,
  Form,
  useNavigation,
  useRevalidator,
} from '@remix-run/react';
import { useEffect } from 'react';

// In-memory store
let todos = [
  { id: '1', title: 'Learn Remix revalidation', completed: false },
];

export async function loader({}: LoaderFunctionArgs) {
  return json({
    todos,
    timestamp: Date.now(), // Shows when data was fetched
  });
}

export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const intent = formData.get('intent');

  switch (intent) {
    case 'create': {
      const title = formData.get('title') as string;
      todos.push({
        id: Date.now().toString(),
        title,
        completed: false,
      });
      break;
    }

    case 'toggle': {
      const id = formData.get('id') as string;
      const todo = todos.find((t) => t.id === id);
      if (todo) todo.completed = !todo.completed;
      break;
    }

    case 'delete': {
      const id = formData.get('id') as string;
      todos = todos.filter((t) => t.id !== id);
      break;
    }
  }

  // All actions trigger automatic revalidation!
  return json({ success: true });
}

export default function TodosPage() {
  const { todos, timestamp } = useLoaderData<typeof loader>();
  const navigation = useNavigation();
  const { revalidate } = useRevalidator();

  // Optional: Poll for updates every 30 seconds
  useEffect(() => {
    const interval = setInterval(() => {
      revalidate();
    }, 30000);

    return () => clearInterval(interval);
  }, [revalidate]);

  const isCreating =
    navigation.state === 'submitting' &&
    navigation.formData?.get('intent') === 'create';

  return (
    <div style={{ maxWidth: '600px', margin: '0 auto', padding: '20px' }}>
      <h1>Todos with Auto-Revalidation</h1>
      <p style={{ color: '#666', fontSize: '12px' }}>
        Last updated: {new Date(timestamp).toLocaleTimeString()}
      </p>

      {/* Create form */}
      <Form method="post" style={{ marginBottom: '20px' }}>
        <input type="hidden" name="intent" value="create" />
        <input
          name="title"
          placeholder="What needs to be done?"
          style={{ padding: '10px', width: '70%' }}
          required
        />
        <button
          style={{ padding: '10px', marginLeft: '10px' }}
          disabled={isCreating}
        >
          {isCreating ? 'Adding...' : 'Add'}
        </button>
      </Form>

      {/* Todo list */}
      <ul style={{ listStyle: 'none', padding: 0 }}>
        {todos.map((todo) => {
          const isDeleting =
            navigation.state === 'submitting' &&
            navigation.formData?.get('intent') === 'delete' &&
            navigation.formData?.get('id') === todo.id;

          return (
            <li
              key={todo.id}
              style={{
                padding: '10px',
                border: '1px solid #ccc',
                marginBottom: '10px',
                display: 'flex',
                alignItems: 'center',
                opacity: isDeleting ? 0.5 : 1,
              }}
            >
              {/* Toggle */}
              <Form method="post" style={{ marginRight: '10px' }}>
                <input type="hidden" name="intent" value="toggle" />
                <input type="hidden" name="id" value={todo.id} />
                <input
                  type="checkbox"
                  checked={todo.completed}
                  onChange={(e) => e.currentTarget.form?.requestSubmit()}
                />
              </Form>

              <span
                style={{
                  flex: 1,
                  textDecoration: todo.completed ? 'line-through' : 'none',
                }}
              >
                {todo.title}
              </span>

              {/* Delete */}
              <Form method="post">
                <input type="hidden" name="intent" value="delete" />
                <input type="hidden" name="id" value={todo.id} />
                <button style={{ color: 'red' }}>Delete</button>
              </Form>
            </li>
          );
        })}
      </ul>

      <p style={{ marginTop: '20px' }}>
        <strong>Try this:</strong>
        <br />
        1. Open this page in two browser windows
        <br />
        2. Add/delete/toggle todos in one window
        <br />
        3. The other window updates every 30 seconds (auto-revalidation)
      </p>
    </div>
  );
}
```

**What's happening:**
1. Every form submission triggers automatic revalidation
2. Optional polling with `useRevalidator()` refreshes every 30s
3. All windows see updated data automatically
4. Zero manual synchronization code

## Hands-On Exercise: Build a Counter with Multiple Actions

**Goal:** Build a counter app that demonstrates automatic revalidation across different operations.

### Requirements

Create a route at `app/routes/counter.tsx` that:

1. Displays a counter value
2. Has buttons to: increment, decrement, reset, add 10
3. Shows last updated timestamp
4. All actions automatically update the counter display
5. Has a "Refresh" button that manually revalidates

### Acceptance Criteria

- [ ] Route file created at `app/routes/counter.tsx`
- [ ] Loader returns counter value and timestamp
- [ ] Action handles: increment, decrement, reset, add10
- [ ] Four separate forms for each action
- [ ] Counter updates automatically after each action
- [ ] Displays last updated time
- [ ] Manual refresh button using useRevalidator
- [ ] No manual state management in component

### Starter Template

```typescript
// app/routes/counter.tsx
import { json, ActionFunctionArgs, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData, Form, useRevalidator } from '@remix-run/react';

// Server-side counter
let counter = 0;

export async function loader({}: LoaderFunctionArgs) {
  // TODO: Return counter and timestamp
}

export async function action({ request }: ActionFunctionArgs) {
  // TODO: Handle different intents
  // TODO: Update counter accordingly
  // TODO: Return success response
}

export default function CounterPage() {
  // TODO: Get loader data
  // TODO: Get revalidator

  return (
    <div>
      <h1>Counter: {/* display counter */}</h1>
      {/* Forms for increment, decrement, reset, add10 */}
      {/* Manual refresh button */}
    </div>
  );
}
```

### Solution (Try not to peek!)

<details>
<summary>Click to reveal solution</summary>

```typescript
// app/routes/counter.tsx
import { json, ActionFunctionArgs, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData, Form, useRevalidator } from '@remix-run/react';

// Server-side counter
let counter = 0;

export async function loader({}: LoaderFunctionArgs) {
  return json({
    counter,
    timestamp: Date.now(),
  });
}

export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const intent = formData.get('intent');

  switch (intent) {
    case 'increment':
      counter++;
      break;
    case 'decrement':
      counter--;
      break;
    case 'reset':
      counter = 0;
      break;
    case 'add10':
      counter += 10;
      break;
  }

  // Automatic revalidation happens when this returns!
  return json({ success: true });
}

export default function CounterPage() {
  const { counter, timestamp } = useLoaderData<typeof loader>();
  const { revalidate } = useRevalidator();

  return (
    <div style={{ maxWidth: '600px', margin: '0 auto', padding: '20px' }}>
      <h1>Counter: {counter}</h1>
      <p style={{ color: '#666', fontSize: '14px' }}>
        Last updated: {new Date(timestamp).toLocaleTimeString()}
      </p>

      <div style={{ display: 'flex', gap: '10px', marginTop: '20px' }}>
        <Form method="post">
          <input type="hidden" name="intent" value="increment" />
          <button style={{ padding: '10px 20px' }}>+1</button>
        </Form>

        <Form method="post">
          <input type="hidden" name="intent" value="decrement" />
          <button style={{ padding: '10px 20px' }}>-1</button>
        </Form>

        <Form method="post">
          <input type="hidden" name="intent" value="add10" />
          <button style={{ padding: '10px 20px' }}>+10</button>
        </Form>

        <Form method="post">
          <input type="hidden" name="intent" value="reset" />
          <button style={{ padding: '10px 20px' }}>Reset</button>
        </Form>
      </div>

      <div style={{ marginTop: '20px' }}>
        <button
          onClick={() => revalidate()}
          style={{ padding: '10px 20px', background: '#eee' }}
        >
          Manual Refresh
        </button>
      </div>

      <div style={{ marginTop: '40px', padding: '15px', background: '#f0f0f0' }}>
        <p><strong>Notice:</strong></p>
        <ul>
          <li>Every button click updates the counter automatically</li>
          <li>Timestamp shows when data was last fetched</li>
          <li>No useState or manual synchronization needed</li>
          <li>Try opening in two tabs - manual refresh syncs them</li>
        </ul>
      </div>
    </div>
  );
}
```

</details>

## Key Takeaways

1. **Actions trigger automatic revalidation** - All loaders in route tree rerun
2. **No React Query/SWR needed** - Remix handles synchronization built-in
3. **Zero manual cache management** - Server is source of truth
4. **Use `useRevalidator()` for polling** - Manual refresh when needed
5. **Simpler than Next.js + client libraries** - Less code, fewer bugs
6. **Progressive enhancement** - Works without JavaScript!

## Common Questions

**Q: What if I have 10 loaders in my route tree? Do all 10 rerun?**
A: Yes, but:
- They run in parallel
- They're typically fast (database queries)
- Users expect fresh data after mutations
- You can skip revalidation if needed (advanced)

**Q: Isn't automatic revalidation wasteful?**
A: No, because:
- Alternative is manual cache invalidation (complex, error-prone)
- Database queries are fast
- Prevents stale data bugs
- Simpler mental model

**Q: What about optimistic UI for instant feedback?**
A: That's covered in Tutorial 7 with `useFetcher()`. For most apps, the automatic revalidation is fast enough (<100ms).

**Q: Can I disable automatic revalidation?**
A: Yes, return a response with `X-Remix-Revalidate: skip` header, but this is rarely needed.

## Next Steps

You've now mastered the foundation of Remix:
- Tutorial 1: Loaders (data fetching)
- Tutorial 2: Actions (mutations)
- Tutorial 3: Automatic Revalidation (synchronization)

Move on to **Tutorial 4: Error Handling the Remix Way** to learn how Remix handles errors at the route level.

## Additional Resources

- [Remix Docs: Revalidation](https://remix.run/docs/en/main/guides/data-loading#revalidation)
- [Remix Docs: useRevalidator](https://remix.run/docs/en/main/hooks/use-revalidator)
- [Video: Understanding Remix Data Flow](https://www.youtube.com/watch?v=95B8mnhzoCM)
