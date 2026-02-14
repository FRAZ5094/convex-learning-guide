# Chapter 3: Queries + Real-Time

> **Time:** ~20 minutes
>
> **Concept:** `query()`, `useQuery()`, and automatic real-time subscriptions — the core of what makes Convex different.

---

## Why This Matters

In a traditional stack, "real-time" is a feature you bolt on. You set up WebSockets, write event handlers, manage connection state, and implement cache invalidation. In Convex, real-time isn't a feature — it's the default. Every `useQuery()` hook establishes a live subscription. When the underlying data changes (from any source — another user, a cron job, a webhook), your component re-renders with fresh data automatically.

## Your First Query

Create a new file for project-related queries:

**`convex/projects.ts`**

```ts
import { query } from "./_generated/server";

export const list = query({
  args: {},
  handler: async (ctx) => {
    return await ctx.db.query("projects").collect();
  },
});
```

Let's break this down:
- `query()` defines a read-only function — it can read from the database but cannot modify anything
- `args: {}` means this query takes no arguments
- `ctx` is the context object — it gives you access to `ctx.db` (the database), `ctx.auth` (authentication), and more
- `ctx.db.query("projects")` starts a query on the `projects` table
- `.collect()` returns all matching documents as an array

### Type Safety

Notice there are no type annotations. Convex infers everything:
- `ctx.db.query("projects")` knows it returns documents matching your `projects` schema
- The return type is automatically `Doc<"projects">[]`
- Your React component will know the exact shape of the data

## Querying Issues by Project

**`convex/issues.ts`**

```ts
import { query } from "./_generated/server";
import { v } from "convex/values";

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
```

A few things to note:
- `args` uses the same validator system as the schema — `v.id("projects")` ensures the argument is a valid project ID
- `.filter()` uses a builder pattern with `q.eq()`, `q.field()`, etc.
- **This is intentionally using `.filter()` instead of `.withIndex()`** — we'll refactor to indexes in Chapter 7 to show the performance difference

> **Important:** `.filter()` scans every document in the table and checks the condition. This works fine for small datasets but doesn't scale. We'll fix this in Chapter 7 with database indexes.

## Seed Script

Before we build the UI, let's add some demo data. Convex doesn't have a traditional seed file, but you can create a mutation for it:

**`convex/seed.ts`**

```ts
import { mutation } from "./_generated/server";

export const seedData = mutation({
  args: {},
  handler: async (ctx) => {
    // Check if data already exists
    const existingProjects = await ctx.db.query("projects").collect();
    if (existingProjects.length > 0) {
      return "Data already seeded";
    }

    // Create projects
    const projectId = await ctx.db.insert("projects", {
      name: "Project Tracker",
      description: "The app we're building in this guide",
      createdBy: "system",
    });

    const projectId2 = await ctx.db.insert("projects", {
      name: "Marketing Site",
      description: "Company marketing website redesign",
      createdBy: "system",
    });

    // Create issues for Project Tracker
    const issues = [
      {
        projectId,
        title: "Set up authentication",
        description: "Add login and signup with Convex Auth",
        status: "todo" as const,
        priority: "high" as const,
        orderIndex: 0,
      },
      {
        projectId,
        title: "Build Kanban board",
        description: "Drag and drop interface for issue management",
        status: "in_progress" as const,
        priority: "high" as const,
        orderIndex: 1,
      },
      {
        projectId,
        title: "Add search functionality",
        description: "Full-text search across issue titles",
        status: "backlog" as const,
        priority: "medium" as const,
        orderIndex: 2,
      },
      {
        projectId,
        title: "Design database schema",
        description: "Define tables and relationships",
        status: "done" as const,
        priority: "high" as const,
        orderIndex: 0,
      },
      {
        projectId,
        title: "File upload for comments",
        description: "Allow attaching files to issue comments",
        status: "backlog" as const,
        priority: "low" as const,
        orderIndex: 3,
      },
    ];

    for (const issue of issues) {
      await ctx.db.insert("issues", issue);
    }

    // Create issues for Marketing Site
    await ctx.db.insert("issues", {
      projectId: projectId2,
      title: "Design homepage hero",
      description: "Create hero section with animation",
      status: "in_progress" as const,
      priority: "medium" as const,
      orderIndex: 0,
    });

    await ctx.db.insert("issues", {
      projectId: projectId2,
      title: "Write case studies",
      description: "Draft 3 customer case studies",
      status: "todo" as const,
      priority: "low" as const,
      orderIndex: 0,
    });

    return "Seeded successfully";
  },
});
```

Run the seed from the Convex dashboard:
1. Go to [dashboard.convex.dev](https://dashboard.convex.dev)
2. Select your project
3. Click **Functions** in the sidebar
4. Find `seed:seedData`
5. Click **Run** (no arguments needed)

Or run it from the CLI:

```bash
npx convex run seed:seedData
```

Check the **Data** tab — you should see projects and issues populated.

## Building the UI

### Project List Page

**`src/app/page.tsx`**

```tsx
"use client";

import { useQuery } from "convex/react";
import { api } from "../../convex/_generated/api";
import Link from "next/link";
import { Card, CardHeader, CardTitle, CardDescription } from "@/components/ui/card";

export default function Home() {
  const projects = useQuery(api.projects.list);

  if (projects === undefined) {
    return (
      <main className="max-w-4xl mx-auto p-8">
        <h1 className="text-3xl font-bold mb-8">Projects</h1>
        <p className="text-muted-foreground">Loading...</p>
      </main>
    );
  }

  return (
    <main className="max-w-4xl mx-auto p-8">
      <h1 className="text-3xl font-bold mb-8">Projects</h1>
      {projects.length === 0 ? (
        <p className="text-muted-foreground">
          No projects yet. Run the seed script to add demo data.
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
    </main>
  );
}
```

### Understanding `useQuery`

```tsx
const projects = useQuery(api.projects.list);
```

This single line does a lot:
1. **Calls your query function** on the Convex backend
2. **Returns `undefined`** while the initial data is loading
3. **Returns the data** once loaded
4. **Subscribes to changes** — if any mutation modifies the `projects` table, this component re-renders with the new data automatically
5. **Handles reconnection** — if the WebSocket drops, it reconnects and re-syncs

The `api.projects.list` reference is auto-generated from your `convex/projects.ts` file. It's fully typed — TypeScript knows the return type is `Doc<"projects">[]`.

### Project Detail Page

Create the project page with its issues:

**`src/app/project/[projectId]/page.tsx`**

```tsx
"use client";

import { useQuery } from "convex/react";
import { api } from "../../../../convex/_generated/api";
import { Id } from "../../../../convex/_generated/dataModel";
import { useParams } from "next/navigation";
import Link from "next/link";
import { Badge } from "@/components/ui/badge";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

const statusColors: Record<string, string> = {
  backlog: "bg-gray-100 text-gray-800",
  todo: "bg-blue-100 text-blue-800",
  in_progress: "bg-yellow-100 text-yellow-800",
  done: "bg-green-100 text-green-800",
};

const priorityColors: Record<string, string> = {
  low: "bg-slate-100 text-slate-700",
  medium: "bg-orange-100 text-orange-700",
  high: "bg-red-100 text-red-700",
  urgent: "bg-red-200 text-red-900",
};

export default function ProjectPage() {
  const params = useParams();
  const projectId = params.projectId as Id<"projects">;

  const project = useQuery(api.projects.list);
  const issues = useQuery(api.issues.listByProject, { projectId });

  const currentProject = project?.find((p) => p._id === projectId);

  if (issues === undefined) {
    return (
      <main className="max-w-4xl mx-auto p-8">
        <p className="text-muted-foreground">Loading...</p>
      </main>
    );
  }

  return (
    <main className="max-w-4xl mx-auto p-8">
      <Link
        href="/"
        className="text-sm text-muted-foreground hover:text-primary mb-4 block"
      >
        &larr; Back to projects
      </Link>

      <h1 className="text-3xl font-bold mb-2">
        {currentProject?.name ?? "Project"}
      </h1>
      <p className="text-muted-foreground mb-8">
        {currentProject?.description}
      </p>

      <h2 className="text-xl font-semibold mb-4">
        Issues ({issues.length})
      </h2>

      {issues.length === 0 ? (
        <p className="text-muted-foreground">No issues yet.</p>
      ) : (
        <div className="space-y-3">
          {issues.map((issue) => (
            <Card key={issue._id}>
              <CardContent className="flex items-center justify-between py-4">
                <div>
                  <p className="font-medium">{issue.title}</p>
                  <p className="text-sm text-muted-foreground">
                    {issue.description}
                  </p>
                </div>
                <div className="flex gap-2">
                  <Badge className={statusColors[issue.status]}>
                    {issue.status.replace("_", " ")}
                  </Badge>
                  <Badge className={priorityColors[issue.priority]}>
                    {issue.priority}
                  </Badge>
                </div>
              </CardContent>
            </Card>
          ))}
        </div>
      )}
    </main>
  );
}
```

## The Real-Time Experience

Here's where it gets fun. Try this:

1. Open `http://localhost:3000` in **two browser windows** side by side
2. Go to the Convex dashboard → Data → `issues` table
3. Edit an issue's title directly in the dashboard
4. **Watch both browser windows update instantly**

No refresh. No polling. No WebSocket code. The `useQuery()` hook is a live subscription — when the data changes, every connected client re-renders.

This is the fundamental "aha moment" of Convex. In a traditional stack, making this work would require:
- Setting up a WebSocket server
- Broadcasting change events from your mutation handler
- Subscribing to those events on the client
- Merging the new data into your client-side cache
- Handling reconnection and missed events

With Convex, you get all of this by writing `useQuery()`.

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/projects.ts` | Created |
| `convex/issues.ts` | Created |
| `convex/seed.ts` | Created |
| `src/app/page.tsx` | Modified |
| `src/app/project/[projectId]/page.tsx` | Created |

## Checkpoint

You should see:
- Project list page at `http://localhost:3000` showing seeded projects
- Clicking a project navigates to its detail page with issues
- Issues show status and priority badges
- **Critical test:** Open two browser windows, edit data in the Convex dashboard, and verify both windows update simultaneously

If only one window updates, check that both are connected (no console errors) and that `npx convex dev` is running.

---

**Next:** [Chapter 4: Mutations](04-mutations.md) — adding the ability to create, update, and delete data with ACID transactions.
