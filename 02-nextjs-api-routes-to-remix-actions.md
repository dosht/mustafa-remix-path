# Tutorial 2: From Next.js API routes to Remix actions

**Phase:** Foundation (Week 1)
**Difficulty:** Beginner
**Duration:** 2-3 hours
**Prerequisites:** Tutorial 1 (Loaders)

## Learning Objectives

By the end of this tutorial, you will:

1. Understand how Remix actions replace Next.js API routes for mutations
2. Know when to use actions vs resource routes
3. Handle form submissions with progressive enhancement
4. Use the `<Form>` component effectively
5. Access form data and perform validations
6. Return data and errors from actions

## Next.js vs Remix: Form Handling Comparison

### The Next.js Way

```typescript
// pages/api/contact.ts (Next.js API Route)
import type { NextApiRequest, NextApiResponse } from 'next';

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  if (req.method !== 'POST') {
    return res.status(405).json({ error: 'Method not allowed' });
  }

  const { name, email, message } = req.body;

  // Validation
  if (!name || !email || !message) {
    return res.status(400).json({ error: 'All fields required' });
  }

  // Save to database
  await saveContact({ name, email, message });

  return res.status(200).json({ success: true });
}
```

```typescript
// pages/contact.tsx (Next.js Page)
import { useState } from 'react';

export default function ContactPage() {
  const [formData, setFormData] = useState({ name: '', email: '', message: '' });
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    setLoading(true);
    setError('');

    try {
      const res = await fetch('/api/contact', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(formData),
      });

      const data = await res.json();

      if (!res.ok) {
        setError(data.error);
      } else {
        alert('Message sent!');
        setFormData({ name: '', email: '', message: '' });
      }
    } catch (err) {
      setError('Something went wrong');
    } finally {
      setLoading(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      {error && <p>{error}</p>}
      <input
        value={formData.name}
        onChange={(e) => setFormData({ ...formData, name: e.target.value })}
        placeholder="Name"
      />
      <input
        value={formData.email}
        onChange={(e) => setFormData({ ...formData, email: e.target.value })}
        placeholder="Email"
      />
      <textarea
        value={formData.message}
        onChange={(e) => setFormData({ ...formData, message: e.target.value })}
        placeholder="Message"
      />
      <button disabled={loading}>
        {loading ? 'Sending...' : 'Send'}
      </button>
    </form>
  );
}
```

**Lines of code:** ~70
**Requires JavaScript:** Yes
**Client-side state:** useState for form data, error, loading

### The Remix Way

```typescript
// app/routes/contact.tsx (Remix - Loader, Action, and Component in ONE file)
import { json, ActionFunctionArgs } from '@remix-run/node';
import { Form, useActionData, useNavigation } from '@remix-run/react';

// Handle form submission
export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();

  const name = formData.get('name');
  const email = formData.get('email');
  const message = formData.get('message');

  // Validation
  if (!name || !email || !message) {
    return json(
      { error: 'All fields required' },
      { status: 400 }
    );
  }

  // Save to database
  await saveContact({ name, email, message });

  return json({ success: true });
}

export default function ContactPage() {
  const actionData = useActionData<typeof action>();
  const navigation = useNavigation();
  const isSubmitting = navigation.state === 'submitting';

  return (
    <Form method="post">
      {actionData?.error && <p>{actionData.error}</p>}
      {actionData?.success && <p>Message sent!</p>}

      <input name="name" placeholder="Name" required />
      <input name="email" type="email" placeholder="Email" required />
      <textarea name="message" placeholder="Message" required />

      <button disabled={isSubmitting}>
        {isSubmitting ? 'Sending...' : 'Send'}
      </button>
    </Form>
  );
}
```

**Lines of code:** ~35 (50% less!)
**Requires JavaScript:** No (progressive enhancement)
**Client-side state:** Zero - Remix manages it

## Key Differences

| Aspect | Next.js | Remix |
|--------|---------|-------|
| **API location** | Separate `/api` folder | Action in same route file |
| **Form component** | Regular `<form>` + manual fetch | `<Form>` with automatic submission |
| **Form state** | Manual useState management | Automatic via useActionData |
| **Loading state** | Manual useState | useNavigation hook |
| **Works without JS** | No | Yes (progressive enhancement) |
| **Form data access** | `req.body` (requires body parser) | `request.formData()` (Web API) |
| **Validation errors** | Manual JSON response + state | Return from action, access via useActionData |

## Why Remix's Approach is Better

### 1. No Separate API Routes Needed

```typescript
// Next.js - Two files
// pages/api/todo.ts
// pages/todos.tsx

// Remix - One file
// app/routes/todos.tsx - contains loader, action, and component
```

### 2. Progressive Enhancement (Works Without JavaScript)

```typescript
// This form works even if JavaScript fails to load!
<Form method="post">
  <input name="title" />
  <button>Add Todo</button>
</Form>

// When JS loads, Remix intercepts and submits via fetch
// When JS fails, it's a normal HTML form submission
```

### 3. No Manual State Management

```typescript
// Next.js - Manual state for everything
const [data, setData] = useState();
const [error, setError] = useState();
const [loading, setLoading] = useState(false);

// Remix - Hooks give you state automatically
const actionData = useActionData<typeof action>(); // Errors and success data
const navigation = useNavigation(); // Loading state
const isSubmitting = navigation.state === 'submitting';
```

### 4. Type Safety End-to-End

```typescript
export async function action({ request }: ActionFunctionArgs) {
  // ... action code
  return json({ error: 'Something went wrong', field: 'email' });
}

export default function Component() {
  // TypeScript knows the exact shape of actionData
  const actionData = useActionData<typeof action>();
  // actionData.error is typed
  // actionData.field is typed
}
```

## Understanding Actions

### When to Use Actions vs Resource Routes

**Use Actions when:**
- Form submission on a page
- Data mutation that relates to the current route
- You want to return validation errors to the form
- Progressive enhancement is desired

**Use Resource Routes when:** (Tutorial 5)
- Building a JSON API
- Webhook endpoints
- File downloads
- No UI component needed

### Action Flow

1. User submits `<Form method="post">`
2. Remix calls the `action` function
3. Action processes data and returns response
4. All loaders on the page rerun (automatic revalidation!)
5. Component re-renders with fresh loader data + action data

## Common Patterns

### 1. Form Validation

```typescript
import { json, ActionFunctionArgs } from '@remix-run/node';

interface ActionData {
  errors?: {
    email?: string;
    password?: string;
  };
  success?: boolean;
}

export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const email = formData.get('email');
  const password = formData.get('password');

  const errors: ActionData['errors'] = {};

  if (!email || typeof email !== 'string') {
    errors.email = 'Email is required';
  } else if (!email.includes('@')) {
    errors.email = 'Email is invalid';
  }

  if (!password || typeof password !== 'string') {
    errors.password = 'Password is required';
  } else if (password.length < 8) {
    errors.password = 'Password must be at least 8 characters';
  }

  if (Object.keys(errors).length > 0) {
    return json({ errors }, { status: 400 });
  }

  // Process valid data
  await registerUser({ email, password });

  return json({ success: true });
}

export default function RegisterPage() {
  const actionData = useActionData<typeof action>();

  return (
    <Form method="post">
      <div>
        <label htmlFor="email">Email</label>
        <input id="email" name="email" type="email" />
        {actionData?.errors?.email && (
          <p style={{ color: 'red' }}>{actionData.errors.email}</p>
        )}
      </div>

      <div>
        <label htmlFor="password">Password</label>
        <input id="password" name="password" type="password" />
        {actionData?.errors?.password && (
          <p style={{ color: 'red' }}>{actionData.errors.password}</p>
        )}
      </div>

      <button>Register</button>
    </Form>
  );
}
```

### 2. Multiple Actions in One Route

```typescript
export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const intent = formData.get('intent');

  switch (intent) {
    case 'create':
      return createTodo(formData);
    case 'update':
      return updateTodo(formData);
    case 'delete':
      return deleteTodo(formData);
    default:
      return json({ error: 'Invalid intent' }, { status: 400 });
  }
}

export default function TodosPage() {
  return (
    <div>
      {/* Create form */}
      <Form method="post">
        <input name="intent" value="create" type="hidden" />
        <input name="title" placeholder="New todo" />
        <button>Add</button>
      </Form>

      {/* Delete form */}
      <Form method="post">
        <input name="intent" value="delete" type="hidden" />
        <input name="id" value="123" type="hidden" />
        <button>Delete</button>
      </Form>
    </div>
  );
}
```

### 3. Redirecting After Success

```typescript
import { redirect } from '@remix-run/node';

export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const title = formData.get('title');

  const todo = await createTodo({ title });

  // Redirect to the new todo page
  return redirect(`/todos/${todo.id}`);
}
```

### 4. Preserving Form Values After Error

```typescript
export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const email = formData.get('email') as string;
  const name = formData.get('name') as string;

  if (!email.includes('@')) {
    return json({
      error: 'Invalid email',
      values: { email, name }, // Send back form values
    });
  }

  // ... process
}

export default function Component() {
  const actionData = useActionData<typeof action>();

  return (
    <Form method="post">
      <input
        name="email"
        defaultValue={actionData?.values?.email}
      />
      <input
        name="name"
        defaultValue={actionData?.values?.name}
      />
      {actionData?.error && <p>{actionData.error}</p>}
      <button>Submit</button>
    </Form>
  );
}
```

## Practical Example: Building a Todo App

Let's build a complete todo app with create, update, and delete functionality.

```typescript
// app/routes/todos.tsx
import { json, ActionFunctionArgs, LoaderFunctionArgs } from '@remix-run/node';
import { Form, useLoaderData, useActionData, useNavigation } from '@remix-run/react';

// Types
interface Todo {
  id: string;
  title: string;
  completed: boolean;
}

// In-memory store (use database in production)
let todos: Todo[] = [
  { id: '1', title: 'Learn Remix', completed: false },
  { id: '2', title: 'Build an app', completed: false },
];

// Load todos
export async function loader({}: LoaderFunctionArgs) {
  return json({ todos });
}

// Handle mutations
export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const intent = formData.get('intent');

  switch (intent) {
    case 'create': {
      const title = formData.get('title') as string;

      if (!title.trim()) {
        return json({ error: 'Title is required' }, { status: 400 });
      }

      const newTodo: Todo = {
        id: Date.now().toString(),
        title,
        completed: false,
      };

      todos.push(newTodo);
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

export default function TodosPage() {
  const { todos } = useLoaderData<typeof loader>();
  const actionData = useActionData<typeof action>();
  const navigation = useNavigation();

  const isCreating =
    navigation.state === 'submitting' &&
    navigation.formData?.get('intent') === 'create';

  return (
    <div style={{ maxWidth: '600px', margin: '0 auto', padding: '20px' }}>
      <h1>My Todos</h1>

      {/* Create form */}
      <Form method="post" style={{ marginBottom: '20px' }}>
        <input name="intent" value="create" type="hidden" />
        <input
          name="title"
          placeholder="What needs to be done?"
          style={{ padding: '10px', width: '70%' }}
          disabled={isCreating}
        />
        <button
          style={{ padding: '10px', marginLeft: '10px' }}
          disabled={isCreating}
        >
          {isCreating ? 'Adding...' : 'Add'}
        </button>
      </Form>

      {actionData?.error && (
        <p style={{ color: 'red' }}>{actionData.error}</p>
      )}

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
              {/* Toggle form */}
              <Form method="post" style={{ display: 'inline', marginRight: '10px' }}>
                <input name="intent" value="toggle" type="hidden" />
                <input name="id" value={todo.id} type="hidden" />
                <input
                  type="checkbox"
                  checked={todo.completed}
                  onChange={(e) => e.currentTarget.form?.requestSubmit()}
                  style={{ cursor: 'pointer' }}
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

              {/* Delete form */}
              <Form method="post" style={{ display: 'inline' }}>
                <input name="intent" value="delete" type="hidden" />
                <input name="id" value={todo.id} type="hidden" />
                <button
                  disabled={isDeleting}
                  style={{ cursor: 'pointer', color: 'red' }}
                >
                  {isDeleting ? 'Deleting...' : 'Delete'}
                </button>
              </Form>
            </li>
          );
        })}
      </ul>

      {todos.length === 0 && <p>No todos yet. Add one above!</p>}
    </div>
  );
}
```

**Try this:**
1. Create this file in your Remix app
2. Navigate to `/todos`
3. Add some todos
4. Disable JavaScript in DevTools
5. Notice the form still works!

## Hands-On Exercise: Build a Contact Form

**Goal:** Build a fully functional contact form with validation and success messages.

### Requirements

Create a route at `app/routes/contact.tsx` that:

1. Shows a contact form with fields: name, email, message
2. Validates that all fields are filled
3. Validates that email contains '@'
4. Shows field-specific error messages
5. Shows a success message after submission
6. Displays loading state during submission
7. Works without JavaScript

### Acceptance Criteria

- [ ] Route file created at `app/routes/contact.tsx`
- [ ] Form has name, email, message fields
- [ ] Action function handles POST requests
- [ ] Validates all required fields
- [ ] Validates email format
- [ ] Returns errors with 400 status code
- [ ] Shows field-specific error messages in UI
- [ ] Shows success message after valid submission
- [ ] Button shows loading state during submission
- [ ] Form works with JavaScript disabled

### Starter Template

```typescript
// app/routes/contact.tsx
import { json, ActionFunctionArgs } from '@remix-run/node';
import { Form, useActionData, useNavigation } from '@remix-run/react';

interface ActionData {
  errors?: {
    name?: string;
    email?: string;
    message?: string;
  };
  success?: boolean;
}

export async function action({ request }: ActionFunctionArgs) {
  // TODO: Get form data
  // TODO: Validate fields
  // TODO: Return errors if validation fails
  // TODO: "Save" data (console.log for now)
  // TODO: Return success response
}

export default function ContactPage() {
  // TODO: Get action data
  // TODO: Get navigation state
  // TODO: Render form with error messages
  // TODO: Show loading state

  return (
    <div>
      <h1>Contact Us</h1>
      {/* Your form here */}
    </div>
  );
}
```

### Solution (Try not to peek!)

<details>
<summary>Click to reveal solution</summary>

```typescript
// app/routes/contact.tsx
import { json, ActionFunctionArgs } from '@remix-run/node';
import { Form, useActionData, useNavigation } from '@remix-run/react';

interface ActionData {
  errors?: {
    name?: string;
    email?: string;
    message?: string;
  };
  success?: boolean;
}

export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();

  const name = formData.get('name');
  const email = formData.get('email');
  const message = formData.get('message');

  const errors: ActionData['errors'] = {};

  // Validation
  if (!name || typeof name !== 'string' || !name.trim()) {
    errors.name = 'Name is required';
  }

  if (!email || typeof email !== 'string') {
    errors.email = 'Email is required';
  } else if (!email.includes('@')) {
    errors.email = 'Email must be valid';
  }

  if (!message || typeof message !== 'string' || !message.trim()) {
    errors.message = 'Message is required';
  }

  if (Object.keys(errors).length > 0) {
    return json<ActionData>({ errors }, { status: 400 });
  }

  // "Save" the contact (in real app, save to database)
  console.log('Contact saved:', { name, email, message });

  return json<ActionData>({ success: true });
}

export default function ContactPage() {
  const actionData = useActionData<typeof action>();
  const navigation = useNavigation();
  const isSubmitting = navigation.state === 'submitting';

  return (
    <div style={{ maxWidth: '600px', margin: '0 auto', padding: '20px' }}>
      <h1>Contact Us</h1>

      {actionData?.success && (
        <div style={{ padding: '10px', background: '#d4edda', marginBottom: '20px' }}>
          Thank you! Your message has been sent.
        </div>
      )}

      <Form method="post">
        <div style={{ marginBottom: '15px' }}>
          <label htmlFor="name" style={{ display: 'block', marginBottom: '5px' }}>
            Name
          </label>
          <input
            id="name"
            name="name"
            type="text"
            style={{ width: '100%', padding: '8px' }}
            disabled={isSubmitting}
          />
          {actionData?.errors?.name && (
            <p style={{ color: 'red', margin: '5px 0 0' }}>
              {actionData.errors.name}
            </p>
          )}
        </div>

        <div style={{ marginBottom: '15px' }}>
          <label htmlFor="email" style={{ display: 'block', marginBottom: '5px' }}>
            Email
          </label>
          <input
            id="email"
            name="email"
            type="email"
            style={{ width: '100%', padding: '8px' }}
            disabled={isSubmitting}
          />
          {actionData?.errors?.email && (
            <p style={{ color: 'red', margin: '5px 0 0' }}>
              {actionData.errors.email}
            </p>
          )}
        </div>

        <div style={{ marginBottom: '15px' }}>
          <label htmlFor="message" style={{ display: 'block', marginBottom: '5px' }}>
            Message
          </label>
          <textarea
            id="message"
            name="message"
            rows={5}
            style={{ width: '100%', padding: '8px' }}
            disabled={isSubmitting}
          />
          {actionData?.errors?.message && (
            <p style={{ color: 'red', margin: '5px 0 0' }}>
              {actionData.errors.message}
            </p>
          )}
        </div>

        <button
          type="submit"
          style={{ padding: '10px 20px', cursor: 'pointer' }}
          disabled={isSubmitting}
        >
          {isSubmitting ? 'Sending...' : 'Send Message'}
        </button>
      </Form>
    </div>
  );
}
```

</details>

## Key Takeaways

1. **Actions replace API routes for mutations** - Colocated with your component
2. **Use `<Form>` instead of `<form>`** - Automatic handling + progressive enhancement
3. **`useActionData()` gives you response data** - Including validation errors
4. **`useNavigation()` tracks submission state** - No manual loading state
5. **Return validation errors with status codes** - Client gets them via useActionData
6. **Forms work without JavaScript** - True progressive enhancement
7. **Actions trigger loader revalidation** - Automatic data synchronization (more in Tutorial 3)

## Common Questions

**Q: Can I have multiple forms on one page?**
A: Yes! Use a hidden `intent` field to distinguish them in your action.

**Q: How do I upload files?**
A: The `request.formData()` API supports files. Access with `formData.get('file')` and you'll get a `File` object.

**Q: Should I use `<Form>` or `<form>`?**
A: Always use `<Form>` (capital F) from `@remix-run/react` for mutations. It enables Remix's automatic handling.

**Q: How do I submit a form programmatically?**
A: Use `useSubmit()` hook:
```typescript
const submit = useSubmit();
submit(formData, { method: 'post' });
```

**Q: Can I submit JSON instead of FormData?**
A: Yes, but you lose progressive enhancement. Better to use FormData and convert to JSON in action if needed.

## Next Steps

Once you've completed the hands-on exercise, move on to **Tutorial 3: Automatic Revalidation Magic** to understand how Remix keeps your UI in sync with server data automatically.

## Additional Resources

- [Remix Docs: Actions](https://remix.run/docs/en/main/route/action)
- [Remix Docs: Form](https://remix.run/docs/en/main/components/form)
- [Video: Understanding Remix Forms](https://www.youtube.com/watch?v=Iv25HAHaFDs)
