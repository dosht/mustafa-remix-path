# Tutorial 6: Sessions & Authentication

**Phase:** Intermediate (Week 2)
**Difficulty:** Intermediate
**Duration:** 3 hours
**Prerequisites:** Tutorials 1-5

## Learning Objectives

By the end of this tutorial, you will:

1. Understand Remix's built-in session management
2. Use createCookieSessionStorage and alternatives
3. Implement login/logout flow
4. Protect routes with authentication
5. Handle session expiration and refresh
6. Compare with Next.js auth solutions (NextAuth)

## Next.js vs Remix: Authentication Comparison

### The Next.js Way (with NextAuth)

```typescript
// pages/api/auth/[...nextauth].ts
import NextAuth from 'next-auth';
import CredentialsProvider from 'next-auth/providers/credentials';

export default NextAuth({
  providers: [
    CredentialsProvider({
      name: 'Credentials',
      credentials: {
        email: { label: 'Email', type: 'text' },
        password: { label: 'Password', type: 'password' },
      },
      async authorize(credentials) {
        const user = await verifyCredentials(credentials);
        return user || null;
      },
    }),
  ],
  pages: {
    signIn: '/login',
  },
});
```

```typescript
// pages/dashboard.tsx
import { getSession } from 'next-auth/react';
import { GetServerSideProps } from 'next';

export const getServerSideProps: GetServerSideProps = async (context) => {
  const session = await getSession(context);

  if (!session) {
    return {
      redirect: {
        destination: '/login',
        permanent: false,
      },
    };
  }

  return {
    props: { user: session.user },
  };
};

export default function Dashboard({ user }) {
  return <h1>Welcome {user.name}</h1>;
}
```

**Issues:**
- External dependency (NextAuth)
- Configuration in separate API route
- Session shape is prescribed
- +50kb bundle size

### The Remix Way (Built-in Sessions)

```typescript
// app/utils/session.server.ts
import { createCookieSessionStorage, redirect } from '@remix-run/node';

const sessionStorage = createCookieSessionStorage({
  cookie: {
    name: '__session',
    httpOnly: true,
    maxAge: 60 * 60 * 24 * 7, // 7 days
    path: '/',
    sameSite: 'lax',
    secrets: [process.env.SESSION_SECRET],
    secure: process.env.NODE_ENV === 'production',
  },
});

export async function createUserSession(userId: string, redirectTo: string) {
  const session = await sessionStorage.getSession();
  session.set('userId', userId);

  return redirect(redirectTo, {
    headers: {
      'Set-Cookie': await sessionStorage.commitSession(session),
    },
  });
}

export async function getUserId(request: Request) {
  const session = await sessionStorage.getSession(request.headers.get('Cookie'));
  return session.get('userId');
}

export async function requireUserId(request: Request) {
  const userId = await getUserId(request);
  if (!userId) {
    throw redirect('/login');
  }
  return userId;
}

export async function logout(request: Request) {
  const session = await sessionStorage.getSession(request.headers.get('Cookie'));
  return redirect('/login', {
    headers: {
      'Set-Cookie': await sessionStorage.destroySession(session),
    },
  });
}
```

```typescript
// app/routes/dashboard.tsx
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData } from '@remix-run/react';
import { requireUserId } from '~/utils/session.server';

export async function loader({ request }: LoaderFunctionArgs) {
  const userId = await requireUserId(request);
  const user = await getUser(userId);
  return json({ user });
}

export default function Dashboard() {
  const { user } = useLoaderData<typeof loader>();
  return <h1>Welcome {user.name}</h1>;
}
```

**Benefits:**
- Zero external dependencies (built-in)
- Full control over session shape and lifetime
- Type-safe utilities you define
- No bundle size impact

## Session Storage Options

Remix provides multiple session storage adapters:

### 1. Cookie Sessions (Recommended for Simple Cases)

```typescript
import { createCookieSessionStorage } from '@remix-run/node';

const { getSession, commitSession, destroySession } = createCookieSessionStorage({
  cookie: {
    name: '__session',
    secrets: [process.env.SESSION_SECRET],
    sameSite: 'lax',
  },
});
```

**Pros:**
- No database needed
- Fast (no I/O)
- Works on serverless

**Cons:**
- 4KB size limit
- Can't invalidate sessions server-side

### 2. Memory Sessions (Development Only)

```typescript
import { createMemorySessionStorage } from '@remix-run/node';

const { getSession, commitSession, destroySession } = createMemorySessionStorage();
```

**Pros:**
- Simple for development
- No setup needed

**Cons:**
- Cleared on server restart
- Not suitable for production

### 3. Database Sessions (Production Recommended)

```typescript
import { createSessionStorage } from '@remix-run/node';
import { db } from './db.server';

const sessionStorage = createSessionStorage({
  cookie: {
    name: '__session',
    secrets: [process.env.SESSION_SECRET],
    sameSite: 'lax',
  },
  async createData(data, expires) {
    const session = await db.session.create({
      data: {
        data: JSON.stringify(data),
        expires,
      },
    });
    return session.id;
  },
  async readData(id) {
    const session = await db.session.findUnique({ where: { id } });
    return session ? JSON.parse(session.data) : null;
  },
  async updateData(id, data, expires) {
    await db.session.update({
      where: { id },
      data: {
        data: JSON.stringify(data),
        expires,
      },
    });
  },
  async deleteData(id) {
    await db.session.delete({ where: { id } });
  },
});
```

**Pros:**
- No size limit
- Can invalidate server-side
- Persist across deployments

**Cons:**
- Requires database
- Slightly slower (I/O)

## Complete Authentication Implementation

Let's build a full auth system from scratch.

### Step 1: Password Hashing Utility

```typescript
// app/utils/password.server.ts
import bcrypt from 'bcryptjs';

export async function hashPassword(password: string) {
  return bcrypt.hash(password, 10);
}

export async function verifyPassword(password: string, hash: string) {
  return bcrypt.compare(password, hash);
}
```

### Step 2: Session Management

```typescript
// app/utils/session.server.ts
import { createCookieSessionStorage, redirect } from '@remix-run/node';

type SessionData = {
  userId: string;
};

const sessionStorage = createCookieSessionStorage<SessionData>({
  cookie: {
    name: '__session',
    httpOnly: true,
    maxAge: 60 * 60 * 24 * 7, // 7 days
    path: '/',
    sameSite: 'lax',
    secrets: [process.env.SESSION_SECRET!],
    secure: process.env.NODE_ENV === 'production',
  },
});

export async function createUserSession(userId: string, redirectTo: string) {
  const session = await sessionStorage.getSession();
  session.set('userId', userId);

  return redirect(redirectTo, {
    headers: {
      'Set-Cookie': await sessionStorage.commitSession(session),
    },
  });
}

export async function getUserId(request: Request): Promise<string | undefined> {
  const session = await sessionStorage.getSession(request.headers.get('Cookie'));
  return session.get('userId');
}

export async function requireUserId(
  request: Request,
  redirectTo: string = new URL(request.url).pathname
): Promise<string> {
  const userId = await getUserId(request);
  if (!userId) {
    const searchParams = new URLSearchParams([['redirectTo', redirectTo]]);
    throw redirect(`/login?${searchParams}`);
  }
  return userId;
}

export async function getUser(request: Request) {
  const userId = await getUserId(request);
  if (!userId) return null;
  return getUserById(userId);
}

export async function requireUser(request: Request) {
  const userId = await requireUserId(request);
  return getUserById(userId);
}

export async function logout(request: Request) {
  const session = await sessionStorage.getSession(request.headers.get('Cookie'));
  return redirect('/login', {
    headers: {
      'Set-Cookie': await sessionStorage.destroySession(session),
    },
  });
}
```

### Step 3: Login Route

```typescript
// app/routes/login.tsx
import { json, ActionFunctionArgs, LoaderFunctionArgs } from '@remix-run/node';
import { Form, useActionData, useSearchParams } from '@remix-run/react';
import { createUserSession, getUserId } from '~/utils/session.server';
import { verifyPassword } from '~/utils/password.server';

// If already logged in, redirect to dashboard
export async function loader({ request }: LoaderFunctionArgs) {
  const userId = await getUserId(request);
  if (userId) {
    return redirect('/dashboard');
  }
  return json({});
}

export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const email = formData.get('email') as string;
  const password = formData.get('password') as string;
  const redirectTo = formData.get('redirectTo') as string || '/dashboard';

  // Validation
  const errors: { email?: string; password?: string } = {};

  if (!email) {
    errors.email = 'Email is required';
  }
  if (!password) {
    errors.password = 'Password is required';
  }

  if (Object.keys(errors).length > 0) {
    return json({ errors }, { status: 400 });
  }

  // Find user
  const user = await getUserByEmail(email);
  if (!user) {
    return json(
      { errors: { email: 'Invalid email or password' } },
      { status: 400 }
    );
  }

  // Verify password
  const isValid = await verifyPassword(password, user.passwordHash);
  if (!isValid) {
    return json(
      { errors: { email: 'Invalid email or password' } },
      { status: 400 }
    );
  }

  // Create session and redirect
  return createUserSession(user.id, redirectTo);
}

export default function Login() {
  const actionData = useActionData<typeof action>();
  const [searchParams] = useSearchParams();

  return (
    <div style={{ maxWidth: '400px', margin: '0 auto', padding: '20px' }}>
      <h1>Login</h1>

      <Form method="post">
        <input
          type="hidden"
          name="redirectTo"
          value={searchParams.get('redirectTo') || undefined}
        />

        <div style={{ marginBottom: '15px' }}>
          <label htmlFor="email">Email</label>
          <input
            id="email"
            name="email"
            type="email"
            required
            style={{ width: '100%', padding: '8px' }}
          />
          {actionData?.errors?.email && (
            <p style={{ color: 'red' }}>{actionData.errors.email}</p>
          )}
        </div>

        <div style={{ marginBottom: '15px' }}>
          <label htmlFor="password">Password</label>
          <input
            id="password"
            name="password"
            type="password"
            required
            style={{ width: '100%', padding: '8px' }}
          />
          {actionData?.errors?.password && (
            <p style={{ color: 'red' }}>{actionData.errors.password}</p>
          )}
        </div>

        <button type="submit" style={{ padding: '10px 20px' }}>
          Log In
        </button>
      </Form>
    </div>
  );
}
```

### Step 4: Register Route

```typescript
// app/routes/register.tsx
import { json, ActionFunctionArgs, LoaderFunctionArgs } from '@remix-run/node';
import { Form, useActionData } from '@remix-run/react';
import { createUserSession, getUserId } from '~/utils/session.server';
import { hashPassword } from '~/utils/password.server';

export async function loader({ request }: LoaderFunctionArgs) {
  const userId = await getUserId(request);
  if (userId) {
    return redirect('/dashboard');
  }
  return json({});
}

export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const email = formData.get('email') as string;
  const password = formData.get('password') as string;
  const name = formData.get('name') as string;

  // Validation
  const errors: Record<string, string> = {};

  if (!email || !email.includes('@')) {
    errors.email = 'Valid email is required';
  }
  if (!password || password.length < 8) {
    errors.password = 'Password must be at least 8 characters';
  }
  if (!name) {
    errors.name = 'Name is required';
  }

  if (Object.keys(errors).length > 0) {
    return json({ errors }, { status: 400 });
  }

  // Check if user exists
  const existingUser = await getUserByEmail(email);
  if (existingUser) {
    return json(
      { errors: { email: 'Email already exists' } },
      { status: 400 }
    );
  }

  // Create user
  const passwordHash = await hashPassword(password);
  const user = await createUser({ email, passwordHash, name });

  // Log them in
  return createUserSession(user.id, '/dashboard');
}

export default function Register() {
  const actionData = useActionData<typeof action>();

  return (
    <div style={{ maxWidth: '400px', margin: '0 auto', padding: '20px' }}>
      <h1>Register</h1>

      <Form method="post">
        <div style={{ marginBottom: '15px' }}>
          <label htmlFor="name">Name</label>
          <input
            id="name"
            name="name"
            type="text"
            required
            style={{ width: '100%', padding: '8px' }}
          />
          {actionData?.errors?.name && (
            <p style={{ color: 'red' }}>{actionData.errors.name}</p>
          )}
        </div>

        <div style={{ marginBottom: '15px' }}>
          <label htmlFor="email">Email</label>
          <input
            id="email"
            name="email"
            type="email"
            required
            style={{ width: '100%', padding: '8px' }}
          />
          {actionData?.errors?.email && (
            <p style={{ color: 'red' }}>{actionData.errors.email}</p>
          )}
        </div>

        <div style={{ marginBottom: '15px' }}>
          <label htmlFor="password">Password</label>
          <input
            id="password"
            name="password"
            type="password"
            required
            style={{ width: '100%', padding: '8px' }}
          />
          {actionData?.errors?.password && (
            <p style={{ color: 'red' }}>{actionData.errors.password}</p>
          )}
        </div>

        <button type="submit" style={{ padding: '10px 20px' }}>
          Register
        </button>
      </Form>
    </div>
  );
}
```

### Step 5: Protected Dashboard

```typescript
// app/routes/dashboard.tsx
import { json, LoaderFunctionArgs } from '@remix-run/node';
import { useLoaderData, Form } from '@remix-run/react';
import { requireUser } from '~/utils/session.server';

export async function loader({ request }: LoaderFunctionArgs) {
  const user = await requireUser(request);
  return json({ user });
}

export default function Dashboard() {
  const { user } = useLoaderData<typeof loader>();

  return (
    <div style={{ maxWidth: '800px', margin: '0 auto', padding: '20px' }}>
      <h1>Dashboard</h1>
      <p>Welcome back, {user.name}!</p>
      <p>Email: {user.email}</p>

      <Form method="post" action="/logout" style={{ marginTop: '20px' }}>
        <button type="submit" style={{ padding: '10px 20px' }}>
          Log Out
        </button>
      </Form>
    </div>
  );
}
```

### Step 6: Logout Route

```typescript
// app/routes/logout.tsx
import { ActionFunctionArgs } from '@remix-run/node';
import { logout } from '~/utils/session.server';

export async function action({ request }: ActionFunctionArgs) {
  return logout(request);
}

export async function loader() {
  return redirect('/');
}
```

## Advanced Patterns

### 1. Remember Me (Extended Session)

```typescript
export async function action({ request }: ActionFunctionArgs) {
  const formData = await request.formData();
  const rememberMe = formData.get('rememberMe') === 'on';

  const session = await sessionStorage.getSession();
  session.set('userId', user.id);

  const maxAge = rememberMe
    ? 60 * 60 * 24 * 30 // 30 days
    : 60 * 60 * 24; // 1 day

  return redirect('/dashboard', {
    headers: {
      'Set-Cookie': await sessionStorage.commitSession(session, {
        maxAge,
      }),
    },
  });
}
```

### 2. Flash Messages

```typescript
// app/utils/session.server.ts
export async function createUserSession(userId: string, redirectTo: string, flashMessage?: string) {
  const session = await sessionStorage.getSession();
  session.set('userId', userId);
  if (flashMessage) {
    session.flash('message', flashMessage);
  }

  return redirect(redirectTo, {
    headers: {
      'Set-Cookie': await sessionStorage.commitSession(session),
    },
  });
}

// In loader
export async function loader({ request }: LoaderFunctionArgs) {
  const session = await sessionStorage.getSession(request.headers.get('Cookie'));
  const message = session.get('message');

  return json(
    { message },
    {
      headers: {
        'Set-Cookie': await sessionStorage.commitSession(session),
      },
    }
  );
}
```

### 3. Role-Based Access Control

```typescript
export async function requireRole(request: Request, role: string) {
  const user = await requireUser(request);

  if (user.role !== role) {
    throw new Response('Forbidden', { status: 403 });
  }

  return user;
}

// In route
export async function loader({ request }: LoaderFunctionArgs) {
  const user = await requireRole(request, 'admin');
  // Only admins get here
}
```

## Hands-On Exercise: Build Complete Auth System

**Goal:** Implement a complete authentication system with register, login, logout, and protected routes.

### Requirements

1. Create session utility with cookie-based storage
2. Create register route with validation
3. Create login route with redirectTo support
4. Create logout route
5. Create protected profile route
6. Password must be hashed (use bcryptjs)
7. Session expires in 7 days

### Acceptance Criteria

- [ ] `app/utils/session.server.ts` created with all utilities
- [ ] `app/routes/register.tsx` with validation
- [ ] `app/routes/login.tsx` with redirectTo
- [ ] `app/routes/logout.tsx`
- [ ] `app/routes/profile.tsx` (protected)
- [ ] Passwords hashed with bcrypt
- [ ] Sessions stored in httpOnly cookies
- [ ] Register → auto-login → redirect
- [ ] Login redirects to originally requested page
- [ ] Logout clears session and redirects to login

### Test Flow

1. Try to access `/profile` without login → redirects to `/login?redirectTo=/profile`
2. Register a new account → auto-logged in → redirected to profile
3. Logout → redirected to login
4. Login → redirected back to profile
5. Close browser and reopen → still logged in (cookie persists)

## Key Takeaways

1. **Remix has built-in session management** - No external library needed
2. **Cookie sessions for simple cases** - Database sessions for production
3. **Type-safe session data** - Define your own session shape
4. **Progressive enhancement** - Forms work without JS
5. **Throw redirects for auth failures** - Clean flow control
6. **Flash messages for UX** - One-time notifications

## Common Questions

**Q: Is cookie session storage secure?**
A: Yes, if configured correctly:
- Use `httpOnly: true` (prevents JS access)
- Use `secure: true` in production (HTTPS only)
- Sign cookies with `secrets` (prevents tampering)
- Set `sameSite: 'lax'` (CSRF protection)

**Q: When should I use database sessions?**
A: Use database sessions when you need:
- Session invalidation from admin panel
- Large session data (>4KB)
- Session analytics
- Device management

**Q: How do I implement OAuth (Google, GitHub)?**
A: Use a library like Remix Auth or manually implement OAuth flow using session storage.

**Q: Can I use JWT instead of sessions?**
A: Yes, but sessions are recommended for server-rendered apps. JWTs are better for APIs consumed by mobile/SPA clients.

## Next Steps

Move on to **Tutorial 7: Optimistic UI with useFetcher** to learn advanced form handling patterns.

## Additional Resources

- [Remix Docs: Sessions](https://remix.run/docs/en/main/utils/sessions)
- [Remix Docs: Cookies](https://remix.run/docs/en/main/utils/cookies)
- [Remix Auth Library](https://github.com/sergiodxa/remix-auth)
- [Video: Authentication in Remix](https://www.youtube.com/watch?v=X8QKdVwkx-c)
