# Chapter 5: Authentication

> **Time:** ~25 minutes
>
> **Concept:** Convex Auth with the Password provider, `ctx.auth.getUserIdentity()`, protecting functions, and evolving the schema.

---

## Why This Matters

In a traditional stack, authentication is a layer cake: NextAuth or Clerk on the frontend, JWT verification middleware on the backend, user tables that you maintain separately. Session state lives in one place, user data in another, and you're constantly passing tokens between services.

Convex Auth lives with your data. The auth provider, user tables, session management, and your application tables are all in the same database. When you call `ctx.auth.getUserIdentity()` in a mutation, you're reading from the same transactional context as your data queries — no separate auth service, no token forwarding.

## Step 1: Install Convex Auth

```bash
npm install @convex-dev/auth @auth/core
```

## Step 2: Configure Auth

Create the auth configuration file:

**`convex/auth.ts`**

```ts
import { convexAuth } from "@convex-dev/auth/server";
import { Password } from "@convex-dev/auth/providers/Password";

export const { auth, signIn, signOut, store } = convexAuth({
  providers: [Password],
});
```

This sets up email/password authentication. Convex Auth supports other providers (GitHub, Google, etc.), but Password is the simplest for learning.

## Step 3: Set Up Auth Environment

Generate the auth secret:

```bash
npx @convex-dev/auth
```

This adds `AUTH_SECRET` to your Convex environment variables automatically.

## Step 4: Create the Auth HTTP Routes

**`convex/http.ts`**

```ts
import { httpRouter } from "convex/server";
import { auth } from "./auth";

const http = httpRouter();

auth.addHttpRoutes(http);

export default http;
```

> We'll expand this file with custom HTTP endpoints in Chapter 14.

## Step 5: Update the Schema

Now we evolve the schema to include auth tables and proper user references:

**`convex/schema.ts`**

```ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";
import { authTables } from "@convex-dev/auth/server";

export const issueStatusValidator = v.union(
  v.literal("backlog"),
  v.literal("todo"),
  v.literal("in_progress"),
  v.literal("done")
);

export const issuePriorityValidator = v.union(
  v.literal("low"),
  v.literal("medium"),
  v.literal("high"),
  v.literal("urgent")
);

export default defineSchema({
  ...authTables,

  projects: defineTable({
    name: v.string(),
    description: v.string(),
    createdBy: v.id("users"),
  }),

  issues: defineTable({
    projectId: v.id("projects"),
    title: v.string(),
    description: v.string(),
    status: issueStatusValidator,
    priority: issuePriorityValidator,
    assignee: v.optional(v.id("users")),
    dueDate: v.optional(v.number()),
    orderIndex: v.number(),
  }),
});
```

Key changes:
- `...authTables` adds the `users`, `authAccounts`, `authSessions`, and `authRefreshTokens` tables
- `createdBy` changed from `v.string()` to `v.id("users")`
- `assignee` changed from `v.optional(v.string())` to `v.optional(v.id("users"))`

> **Note:** If you have seeded data from Chapter 3, you'll need to clear it since the `createdBy` field type changed. Go to the Convex dashboard → Data and delete the existing documents, or drop the tables.

## Step 6: Add Auth Guards to Functions

Now we protect our mutations so only authenticated users can modify data. Update the mutations:

**`convex/projects.ts`**

```ts
import { query, mutation } from "./_generated/server";
import { v } from "convex/values";

export const list = query({
  args: {},
  handler: async (ctx) => {
    return await ctx.db.query("projects").collect();
  },
});

export const create = mutation({
  args: {
    name: v.string(),
    description: v.string(),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Not authenticated");
    }

    // Get the user document from the users table
    const user = await ctx.db
      .query("users")
      .filter((q) => q.eq(q.field("tokenIdentifier"), identity.tokenIdentifier))
      .unique();

    if (!user) {
      throw new Error("User not found");
    }

    const projectId = await ctx.db.insert("projects", {
      name: args.name,
      description: args.description,
      createdBy: user._id,
    });
    return projectId;
  },
});
```

**`convex/issues.ts`** (updated with auth guards):

```ts
import { query, mutation } from "./_generated/server";
import { v } from "convex/values";
import { issueStatusValidator, issuePriorityValidator } from "./schema";

export const listByProject = query({
  args: {
    projectId: v.id("projects"),
  },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("issues")
      .filter((q) => q.eq(q.field("projectId"), args.projectId))
      .collect();
  },
});

export const create = mutation({
  args: {
    projectId: v.id("projects"),
    title: v.string(),
    description: v.string(),
    status: issueStatusValidator,
    priority: issuePriorityValidator,
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Not authenticated");
    }

    const existingIssues = await ctx.db
      .query("issues")
      .filter((q) =>
        q.and(
          q.eq(q.field("projectId"), args.projectId),
          q.eq(q.field("status"), args.status)
        )
      )
      .collect();

    const maxOrder = existingIssues.reduce(
      (max, issue) => Math.max(max, issue.orderIndex),
      -1
    );

    const issueId = await ctx.db.insert("issues", {
      projectId: args.projectId,
      title: args.title,
      description: args.description,
      status: args.status,
      priority: args.priority,
      orderIndex: maxOrder + 1,
    });

    return issueId;
  },
});

export const update = mutation({
  args: {
    id: v.id("issues"),
    title: v.optional(v.string()),
    description: v.optional(v.string()),
    status: v.optional(issueStatusValidator),
    priority: v.optional(issuePriorityValidator),
    assignee: v.optional(v.id("users")),
    dueDate: v.optional(v.number()),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Not authenticated");
    }

    const { id, ...updates } = args;
    const cleanUpdates = Object.fromEntries(
      Object.entries(updates).filter(([_, v]) => v !== undefined)
    );

    await ctx.db.patch(id, cleanUpdates);
  },
});

export const remove = mutation({
  args: {
    id: v.id("issues"),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Not authenticated");
    }

    await ctx.db.delete(args.id);
  },
});
```

The auth guard pattern is simple:
1. Call `ctx.auth.getUserIdentity()`
2. If it returns `null`, the user isn't authenticated — throw an error
3. Convex automatically rejects the mutation and the client sees the error

## Step 7: Update the Client Provider

Replace the basic `ConvexProvider` with `ConvexAuthProvider`:

**`src/components/convex-client-provider.tsx`**

```tsx
"use client";

import { ConvexReactClient } from "convex/react";
import { ConvexAuthProvider } from "@convex-dev/auth/react";
import { ReactNode } from "react";

const convex = new ConvexReactClient(process.env.NEXT_PUBLIC_CONVEX_URL!);

export function ConvexClientProvider({ children }: { children: ReactNode }) {
  return <ConvexAuthProvider client={convex}>{children}</ConvexAuthProvider>;
}
```

## Step 8: Build the Auth UI

### Sign In / Sign Up Form

**`src/components/auth-form.tsx`**

```tsx
"use client";

import { useAuthActions } from "@convex-dev/auth/react";
import { useState } from "react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

export function AuthForm() {
  const { signIn } = useAuthActions();
  const [flow, setFlow] = useState<"signIn" | "signUp">("signIn");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [name, setName] = useState("");
  const [error, setError] = useState("");

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setError("");

    try {
      await signIn("password", {
        email,
        password,
        name: flow === "signUp" ? name : undefined,
        flow,
      });
    } catch (err) {
      setError(
        flow === "signIn"
          ? "Invalid email or password"
          : "Could not create account"
      );
    }
  };

  return (
    <div className="flex min-h-screen items-center justify-center p-4">
      <Card className="w-full max-w-md">
        <CardHeader>
          <CardTitle>
            {flow === "signIn" ? "Sign In" : "Create Account"}
          </CardTitle>
        </CardHeader>
        <CardContent>
          <form onSubmit={handleSubmit} className="space-y-4">
            {flow === "signUp" && (
              <div>
                <Label htmlFor="name">Name</Label>
                <Input
                  id="name"
                  value={name}
                  onChange={(e) => setName(e.target.value)}
                  placeholder="Your name"
                  required
                />
              </div>
            )}
            <div>
              <Label htmlFor="email">Email</Label>
              <Input
                id="email"
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                placeholder="you@example.com"
                required
              />
            </div>
            <div>
              <Label htmlFor="password">Password</Label>
              <Input
                id="password"
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                placeholder="Password"
                required
                minLength={8}
              />
            </div>
            {error && <p className="text-sm text-destructive">{error}</p>}
            <Button type="submit" className="w-full">
              {flow === "signIn" ? "Sign In" : "Sign Up"}
            </Button>
          </form>
          <p className="mt-4 text-center text-sm text-muted-foreground">
            {flow === "signIn" ? (
              <>
                Don&apos;t have an account?{" "}
                <button
                  onClick={() => setFlow("signUp")}
                  className="text-primary hover:underline"
                >
                  Sign up
                </button>
              </>
            ) : (
              <>
                Already have an account?{" "}
                <button
                  onClick={() => setFlow("signIn")}
                  className="text-primary hover:underline"
                >
                  Sign in
                </button>
              </>
            )}
          </p>
        </CardContent>
      </Card>
    </div>
  );
}
```

### User Menu

**`src/components/user-menu.tsx`**

```tsx
"use client";

import { useAuthActions } from "@convex-dev/auth/react";
import { useQuery } from "convex/react";
import { api } from "../../convex/_generated/api";
import { Button } from "@/components/ui/button";
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu";
import { Avatar, AvatarFallback } from "@/components/ui/avatar";

export function UserMenu() {
  const { signOut } = useAuthActions();

  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="ghost" size="icon" className="rounded-full">
          <Avatar className="h-8 w-8">
            <AvatarFallback>U</AvatarFallback>
          </Avatar>
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end">
        <DropdownMenuItem onClick={() => signOut()}>Sign out</DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  );
}
```

## Step 9: Add Auth Gating to the App

Update the home page to gate on authentication:

**`src/app/page.tsx`**

```tsx
"use client";

import { Authenticated, Unauthenticated } from "convex/react";
import { useQuery } from "convex/react";
import { api } from "../../convex/_generated/api";
import Link from "next/link";
import {
  Card,
  CardHeader,
  CardTitle,
  CardDescription,
} from "@/components/ui/card";
import { CreateProjectDialog } from "@/components/create-project-dialog";
import { UserMenu } from "@/components/user-menu";
import { AuthForm } from "@/components/auth-form";

function ProjectList() {
  const projects = useQuery(api.projects.list);

  if (projects === undefined) {
    return <p className="text-muted-foreground">Loading...</p>;
  }

  return (
    <>
      {projects.length === 0 ? (
        <p className="text-muted-foreground">
          No projects yet. Create one to get started.
        </p>
      ) : (
        <div className="grid gap-4 md:grid-cols-2">
          {projects.map((project) => (
            <Link key={project._id} href={`/project/${project._id}`}>
              <Card className="hover:border-primary transition-colors cursor-pointer">
                <CardHeader>
                  <CardTitle>{project.name}</CardTitle>
                  <CardDescription>{project.description}</CardDescription>
                </CardHeader>
              </Card>
            </Link>
          ))}
        </div>
      )}
    </>
  );
}

export default function Home() {
  return (
    <>
      <Unauthenticated>
        <AuthForm />
      </Unauthenticated>
      <Authenticated>
        <main className="max-w-4xl mx-auto p-8">
          <div className="flex items-center justify-between mb-8">
            <h1 className="text-3xl font-bold">Projects</h1>
            <div className="flex items-center gap-4">
              <CreateProjectDialog />
              <UserMenu />
            </div>
          </div>
          <ProjectList />
        </main>
      </Authenticated>
    </>
  );
}
```

The `<Authenticated>` and `<Unauthenticated>` components from Convex React conditionally render based on auth state. No manual token checking, no loading state management for auth — it's handled by the provider.

## How Convex Auth Works Under the Hood

1. **Sign Up:** Client calls `signIn("password", { email, password, flow: "signUp" })` → Convex creates entries in `users`, `authAccounts`, and `authSessions` tables
2. **Sign In:** Client sends credentials → Convex verifies and creates a new session
3. **Authenticated Requests:** The `ConvexAuthProvider` automatically attaches the session token to every query and mutation
4. **Server-side:** `ctx.auth.getUserIdentity()` reads the session from the same database — no external auth service call

The key insight: auth state is stored in the same database as your application data. This means auth checks in your mutations are just regular database reads — same consistency guarantees, same transaction boundaries.

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/auth.ts` | Created |
| `convex/http.ts` | Created |
| `convex/schema.ts` | Modified (added `authTables`, updated field types) |
| `convex/projects.ts` | Modified (added auth guards) |
| `convex/issues.ts` | Modified (added auth guards) |
| `src/components/convex-client-provider.tsx` | Modified (switched to `ConvexAuthProvider`) |
| `src/components/auth-form.tsx` | Created |
| `src/components/user-menu.tsx` | Created |
| `src/app/page.tsx` | Modified (added auth gating) |

## Checkpoint

You should see:
- Visiting `http://localhost:3000` shows the sign-in form
- You can create an account and sign in
- After sign-in, you see the project list with a user menu in the top right
- Clicking "Sign out" returns you to the sign-in form
- Mutations work when authenticated and throw errors when not
- The Convex dashboard shows entries in the `users` and `authSessions` tables

---

**Next:** [Chapter 6: Optimistic Updates + Kanban Board](06-optimistic-updates.md) — making the UI feel instant with optimistic updates and drag-and-drop.
