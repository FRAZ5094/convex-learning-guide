# Chapter 4: Mutations

> **Time:** ~20 minutes
>
> **Concept:** `mutation()`, `useMutation()`, and ACID transactions — how Convex guarantees data consistency without distributed locks.

---

## Why This Matters

In traditional backends, concurrent modifications are a constant source of bugs. Two users updating the same issue, a race condition in order calculations, a partial write that leaves your database in an inconsistent state. You end up reaching for database transactions, optimistic locking, or distributed locks — and hoping you got it right.

Convex mutations are **serializable ACID transactions by default**. Every mutation runs in isolation — reads and writes within a mutation are guaranteed to be consistent, even under heavy concurrency. No locks, no retries, no `SELECT ... FOR UPDATE`. It just works.

## Creating Mutations

### Project CRUD

Add mutations to `convex/projects.ts`:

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
    const projectId = await ctx.db.insert("projects", {
      name: args.name,
      description: args.description,
      createdBy: "anonymous", // Will use auth identity in Ch 05
    });
    return projectId;
  },
});
```

### Issue CRUD

Expand `convex/issues.ts` with full CRUD:

**`convex/issues.ts`**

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
    // Calculate orderIndex — safe because mutations are serializable!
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
    assignee: v.optional(v.string()),
    dueDate: v.optional(v.number()),
  },
  handler: async (ctx, args) => {
    const { id, ...updates } = args;

    // Remove undefined values so we only update what was provided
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
    await ctx.db.delete(args.id);
  },
});
```

## ACID Transactions in Practice

Look at the `create` mutation above. It does two things:
1. Reads all existing issues to calculate `maxOrder`
2. Inserts a new issue with `orderIndex: maxOrder + 1`

In a traditional database, this is a classic race condition. If two users create issues simultaneously, they could both read the same `maxOrder` and write the same `orderIndex`.

In Convex, **this can't happen**. Mutations are serializable — they execute as if they ran one at a time, even under concurrent load. The database engine handles the serialization automatically. You write straightforward code, and Convex guarantees consistency.

### `db.patch` vs `db.replace`

Convex offers two ways to update a document:
- `db.patch(id, { field: newValue })` — merges the provided fields into the existing document (like a shallow merge)
- `db.replace(id, { ...allFields })` — replaces the entire document (you must provide all required fields)

Use `patch` for partial updates (most common), `replace` when you want to ensure a complete document.

## Building the UI

### Create Project Dialog

**`src/components/create-project-dialog.tsx`**

```tsx
"use client";

import { useState } from "react";
import { useMutation } from "convex/react";
import { api } from "../../convex/_generated/api";
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
  DialogTrigger,
} from "@/components/ui/dialog";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Textarea } from "@/components/ui/textarea";

export function CreateProjectDialog() {
  const [open, setOpen] = useState(false);
  const [name, setName] = useState("");
  const [description, setDescription] = useState("");

  const createProject = useMutation(api.projects.create);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    await createProject({ name, description });
    setName("");
    setDescription("");
    setOpen(false);
  };

  return (
    <Dialog open={open} onOpenChange={setOpen}>
      <DialogTrigger asChild>
        <Button>New Project</Button>
      </DialogTrigger>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>Create Project</DialogTitle>
        </DialogHeader>
        <form onSubmit={handleSubmit} className="space-y-4">
          <div>
            <Label htmlFor="name">Name</Label>
            <Input
              id="name"
              value={name}
              onChange={(e) => setName(e.target.value)}
              placeholder="My Project"
              required
            />
          </div>
          <div>
            <Label htmlFor="description">Description</Label>
            <Textarea
              id="description"
              value={description}
              onChange={(e) => setDescription(e.target.value)}
              placeholder="What is this project about?"
              required
            />
          </div>
          <Button type="submit" className="w-full">
            Create
          </Button>
        </form>
      </DialogContent>
    </Dialog>
  );
}
```

### Create Issue Form

**`src/components/create-issue-form.tsx`**

```tsx
"use client";

import { useState } from "react";
import { useMutation } from "convex/react";
import { api } from "../../convex/_generated/api";
import { Id } from "../../convex/_generated/dataModel";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import { Label } from "@/components/ui/label";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";

export function CreateIssueForm({ projectId }: { projectId: Id<"projects"> }) {
  const [title, setTitle] = useState("");
  const [description, setDescription] = useState("");
  const [status, setStatus] = useState<
    "backlog" | "todo" | "in_progress" | "done"
  >("todo");
  const [priority, setPriority] = useState<
    "low" | "medium" | "high" | "urgent"
  >("medium");

  const createIssue = useMutation(api.issues.create);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    await createIssue({ projectId, title, description, status, priority });
    setTitle("");
    setDescription("");
  };

  return (
    <form onSubmit={handleSubmit} className="space-y-4 p-4 border rounded-lg">
      <h3 className="font-semibold">Create Issue</h3>
      <div>
        <Label htmlFor="title">Title</Label>
        <Input
          id="title"
          value={title}
          onChange={(e) => setTitle(e.target.value)}
          placeholder="Issue title"
          required
        />
      </div>
      <div>
        <Label htmlFor="desc">Description</Label>
        <Textarea
          id="desc"
          value={description}
          onChange={(e) => setDescription(e.target.value)}
          placeholder="Describe the issue"
          required
        />
      </div>
      <div className="flex gap-4">
        <div className="flex-1">
          <Label>Status</Label>
          <Select
            value={status}
            onValueChange={(v) =>
              setStatus(v as "backlog" | "todo" | "in_progress" | "done")
            }
          >
            <SelectTrigger>
              <SelectValue />
            </SelectTrigger>
            <SelectContent>
              <SelectItem value="backlog">Backlog</SelectItem>
              <SelectItem value="todo">Todo</SelectItem>
              <SelectItem value="in_progress">In Progress</SelectItem>
              <SelectItem value="done">Done</SelectItem>
            </SelectContent>
          </Select>
        </div>
        <div className="flex-1">
          <Label>Priority</Label>
          <Select
            value={priority}
            onValueChange={(v) =>
              setPriority(v as "low" | "medium" | "high" | "urgent")
            }
          >
            <SelectTrigger>
              <SelectValue />
            </SelectTrigger>
            <SelectContent>
              <SelectItem value="low">Low</SelectItem>
              <SelectItem value="medium">Medium</SelectItem>
              <SelectItem value="high">High</SelectItem>
              <SelectItem value="urgent">Urgent</SelectItem>
            </SelectContent>
          </Select>
        </div>
      </div>
      <Button type="submit" className="w-full">
        Create Issue
      </Button>
    </form>
  );
}
```

### Status Update Buttons

Add a component to update issue status inline:

**`src/components/issue-status-select.tsx`**

```tsx
"use client";

import { useMutation } from "convex/react";
import { api } from "../../convex/_generated/api";
import { Id } from "../../convex/_generated/dataModel";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";

export function IssueStatusSelect({
  issueId,
  currentStatus,
}: {
  issueId: Id<"issues">;
  currentStatus: string;
}) {
  const updateIssue = useMutation(api.issues.update);

  return (
    <Select
      value={currentStatus}
      onValueChange={(status) =>
        updateIssue({
          id: issueId,
          status: status as "backlog" | "todo" | "in_progress" | "done",
        })
      }
    >
      <SelectTrigger className="w-[140px]">
        <SelectValue />
      </SelectTrigger>
      <SelectContent>
        <SelectItem value="backlog">Backlog</SelectItem>
        <SelectItem value="todo">Todo</SelectItem>
        <SelectItem value="in_progress">In Progress</SelectItem>
        <SelectItem value="done">Done</SelectItem>
      </SelectContent>
    </Select>
  );
}
```

### Updated Pages

Update the home page to include the Create Project dialog:

**`src/app/page.tsx`**

```tsx
"use client";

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
      <div className="flex items-center justify-between mb-8">
        <h1 className="text-3xl font-bold">Projects</h1>
        <CreateProjectDialog />
      </div>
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
    </main>
  );
}
```

Update the project detail page to include create issue form and status selects:

**`src/app/project/[projectId]/page.tsx`**

```tsx
"use client";

import { useQuery, useMutation } from "convex/react";
import { api } from "../../../../convex/_generated/api";
import { Id } from "../../../../convex/_generated/dataModel";
import { useParams } from "next/navigation";
import Link from "next/link";
import { Badge } from "@/components/ui/badge";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { CreateIssueForm } from "@/components/create-issue-form";
import { IssueStatusSelect } from "@/components/issue-status-select";

const priorityColors: Record<string, string> = {
  low: "bg-slate-100 text-slate-700",
  medium: "bg-orange-100 text-orange-700",
  high: "bg-red-100 text-red-700",
  urgent: "bg-red-200 text-red-900",
};

export default function ProjectPage() {
  const params = useParams();
  const projectId = params.projectId as Id<"projects">;

  const projects = useQuery(api.projects.list);
  const issues = useQuery(api.issues.listByProject, { projectId });
  const removeIssue = useMutation(api.issues.remove);

  const currentProject = projects?.find((p) => p._id === projectId);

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

      <div className="grid gap-8 lg:grid-cols-[1fr,300px]">
        <div>
          <h2 className="text-xl font-semibold mb-4">
            Issues ({issues.length})
          </h2>

          {issues.length === 0 ? (
            <p className="text-muted-foreground">
              No issues yet. Create one using the form.
            </p>
          ) : (
            <div className="space-y-3">
              {issues.map((issue) => (
                <Card key={issue._id}>
                  <CardContent className="flex items-center justify-between py-4">
                    <div className="flex-1 min-w-0 mr-4">
                      <p className="font-medium">{issue.title}</p>
                      <p className="text-sm text-muted-foreground truncate">
                        {issue.description}
                      </p>
                    </div>
                    <div className="flex items-center gap-2">
                      <Badge className={priorityColors[issue.priority]}>
                        {issue.priority}
                      </Badge>
                      <IssueStatusSelect
                        issueId={issue._id}
                        currentStatus={issue.status}
                      />
                      <Button
                        variant="ghost"
                        size="sm"
                        onClick={() => removeIssue({ id: issue._id })}
                        className="text-destructive hover:text-destructive"
                      >
                        Delete
                      </Button>
                    </div>
                  </CardContent>
                </Card>
              ))}
            </div>
          )}
        </div>

        <div>
          <CreateIssueForm projectId={projectId} />
        </div>
      </div>
    </main>
  );
}
```

## Understanding `useMutation`

```tsx
const createProject = useMutation(api.projects.create);

// Later:
await createProject({ name, description });
```

Key things about `useMutation`:
1. **Returns a function** — you call it when you're ready to execute
2. **Returns a promise** — you can `await` it to know when it's done
3. **Type-safe arguments** — TypeScript enforces the exact argument types from your validator
4. **Triggers re-renders** — after the mutation completes, any `useQuery` hooks that depend on the changed data re-render automatically
5. **No cache invalidation** — you never need to manually invalidate queries. Convex knows which queries are affected by a mutation and updates them.

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/projects.ts` | Modified (added `create` mutation) |
| `convex/issues.ts` | Modified (added `create`, `update`, `remove` mutations) |
| `src/components/create-project-dialog.tsx` | Created |
| `src/components/create-issue-form.tsx` | Created |
| `src/components/issue-status-select.tsx` | Created |
| `src/app/page.tsx` | Modified |
| `src/app/project/[projectId]/page.tsx` | Modified |

## Checkpoint

You should see:
- "New Project" button on the home page that opens a dialog
- Creating a project adds it to the list immediately
- Project detail page has a "Create Issue" form
- Issues can be created with status and priority
- Status can be changed via dropdown
- Issues can be deleted
- **Critical test:** Open two browser tabs. Create an issue in one tab — it appears in the other tab instantly. Change a status in one tab — the other tab updates.

---

**Next:** [Chapter 5: Authentication](05-authentication.md) — securing your app with Convex Auth.
