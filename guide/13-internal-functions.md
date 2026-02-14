# Chapter 13: Internal Functions + Activity Feed

> **Time:** ~20 minutes
>
> **Concept:** `internalMutation`, `internalQuery`, the `internal` API object, and building a real-time activity feed.

---

## Why This Matters

You've already used `internalMutation` briefly in Chapter 11 for the notification reminder. Now let's explore the concept fully.

In any real app, you have functions that should be callable from the client (create an issue, add a comment) and functions that should only be callable from the server (log an activity, process a webhook, send a notification). In Express, you'd put server-only logic in functions that aren't exposed via routes. In Convex, you use **internal functions**.

Internal functions are invisible to the client — they don't appear in the generated `api` object. They can only be called from other Convex functions using the `internal` object. This gives you a clean separation between your public API and your implementation details.

## The Public vs Internal API

| | Public Functions | Internal Functions |
|---|---|---|
| **Declared with** | `query()`, `mutation()` | `internalQuery()`, `internalMutation()` |
| **Client access** | `api.moduleName.functionName` | Not accessible from client |
| **Server access** | Same as client | `internal.moduleName.functionName` |
| **Called via** | `useQuery()`, `useMutation()` | `ctx.runMutation()`, `ctx.scheduler.runAfter()` |
| **Use for** | Endpoints the client needs | Server-side logic, helpers, scheduled tasks |

## Step 1: Add the Activities Table

**`convex/schema.ts`** (add `activities` table):

Add this to your schema definition:

```ts
  activities: defineTable({
    projectId: v.id("projects"),
    issueId: v.optional(v.id("issues")),
    userId: v.id("users"),
    action: v.string(),   // e.g., "created_issue", "updated_status", "added_comment"
    details: v.string(),  // Human-readable description
  })
    .index("by_project", ["projectId"]),
```

## Step 2: Create the Activity Logger

**`convex/activities.ts`**

```ts
import { query, internalMutation } from "./_generated/server";
import { v } from "convex/values";

export const log = internalMutation({
  args: {
    projectId: v.id("projects"),
    issueId: v.optional(v.id("issues")),
    userId: v.id("users"),
    action: v.string(),
    details: v.string(),
  },
  handler: async (ctx, args) => {
    await ctx.db.insert("activities", {
      projectId: args.projectId,
      issueId: args.issueId,
      userId: args.userId,
      action: args.action,
      details: args.details,
    });
  },
});

export const listByProject = query({
  args: {
    projectId: v.id("projects"),
  },
  handler: async (ctx, args) => {
    const activities = await ctx.db
      .query("activities")
      .withIndex("by_project", (q) => q.eq("projectId", args.projectId))
      .order("desc")
      .take(50);

    // Enrich with user names
    return await Promise.all(
      activities.map(async (activity) => {
        const user = await ctx.db.get(activity.userId);
        return {
          ...activity,
          userName: user?.name ?? user?.email ?? "Unknown",
        };
      })
    );
  },
});
```

Key things:
- `log` is an `internalMutation` — clients can't call it directly
- `listByProject` is a regular `query` — clients subscribe to it for the live activity feed
- `.order("desc")` returns newest activities first
- `.take(50)` limits to the 50 most recent activities

## Step 3: Add Activity Logging to Mutations

Now we call `activities.log` from our existing mutations. Update `convex/issues.ts`:

```ts
import { query, mutation, internalMutation } from "./_generated/server";
import { v } from "convex/values";
import { internal } from "./_generated/api";
import { issueStatusValidator, issuePriorityValidator } from "./schema";

// Helper to get the current user
async function getCurrentUser(ctx: any) {
  const identity = await ctx.auth.getUserIdentity();
  if (!identity) throw new Error("Not authenticated");

  const user = await ctx.db
    .query("users")
    .filter((q: any) =>
      q.eq(q.field("tokenIdentifier"), identity.tokenIdentifier)
    )
    .unique();

  if (!user) throw new Error("User not found");
  return user;
}

// ... listByProject query stays the same ...

export const create = mutation({
  args: {
    projectId: v.id("projects"),
    title: v.string(),
    description: v.string(),
    status: issueStatusValidator,
    priority: issuePriorityValidator,
  },
  handler: async (ctx, args) => {
    const user = await getCurrentUser(ctx);

    const existingIssues = await ctx.db
      .query("issues")
      .withIndex("by_project_status", (q) =>
        q.eq("projectId", args.projectId).eq("status", args.status)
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

    // Log the activity
    await ctx.scheduler.runAfter(0, internal.activities.log, {
      projectId: args.projectId,
      issueId,
      userId: user._id,
      action: "created_issue",
      details: `created issue "${args.title}"`,
    });

    return issueId;
  },
});

export const updateStatus = mutation({
  args: {
    id: v.id("issues"),
    status: issueStatusValidator,
    orderIndex: v.number(),
  },
  handler: async (ctx, args) => {
    const user = await getCurrentUser(ctx);
    const issue = await ctx.db.get(args.id);
    if (!issue) throw new Error("Issue not found");

    const oldStatus = issue.status;

    await ctx.db.patch(args.id, {
      status: args.status,
      orderIndex: args.orderIndex,
    });

    // Log the status change
    if (oldStatus !== args.status) {
      await ctx.scheduler.runAfter(0, internal.activities.log, {
        projectId: issue.projectId,
        issueId: args.id,
        userId: user._id,
        action: "updated_status",
        details: `moved "${issue.title}" from ${oldStatus.replace("_", " ")} to ${args.status.replace("_", " ")}`,
      });
    }
  },
});

export const remove = mutation({
  args: {
    id: v.id("issues"),
  },
  handler: async (ctx, args) => {
    const user = await getCurrentUser(ctx);
    const issue = await ctx.db.get(args.id);
    if (!issue) throw new Error("Issue not found");

    await ctx.db.delete(args.id);

    // Log the deletion
    await ctx.scheduler.runAfter(0, internal.activities.log, {
      projectId: issue.projectId,
      issueId: args.id,
      userId: user._id,
      action: "deleted_issue",
      details: `deleted issue "${issue.title}"`,
    });
  },
});
```

### Why `ctx.scheduler.runAfter(0, ...)`?

You might wonder why we schedule the activity log with `runAfter(0, ...)` instead of calling the internal mutation directly. There are two approaches:

**Approach 1: Direct call** — The activity log runs in the same transaction as the mutation. If the activity insert fails, the whole mutation rolls back.

**Approach 2: `runAfter(0, ...)`** — The activity log runs in a separate transaction immediately after. The main mutation succeeds even if logging fails.

We use `runAfter(0, ...)` because activity logging is a side effect — we don't want a logging failure to prevent the actual business operation. Use direct calls when the side effect is essential to the operation's correctness.

## Step 4: Add Logging to Comments Too

Update `convex/comments.ts` to log comment creation:

```ts
import { query, mutation } from "./_generated/server";
import { v } from "convex/values";
import { internal } from "./_generated/api";

export const create = mutation({
  args: {
    issueId: v.id("issues"),
    body: v.string(),
    attachmentId: v.optional(v.id("_storage")),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Not authenticated");
    }

    const user = await ctx.db
      .query("users")
      .filter((q) => q.eq(q.field("tokenIdentifier"), identity.tokenIdentifier))
      .unique();

    if (!user) {
      throw new Error("User not found");
    }

    const commentId = await ctx.db.insert("comments", {
      issueId: args.issueId,
      authorId: user._id,
      body: args.body,
      attachmentId: args.attachmentId,
    });

    // Get the issue to find the project
    const issue = await ctx.db.get(args.issueId);
    if (issue) {
      await ctx.scheduler.runAfter(0, internal.activities.log, {
        projectId: issue.projectId,
        issueId: args.issueId,
        userId: user._id,
        action: "added_comment",
        details: `commented on "${issue.title}"`,
      });
    }

    return commentId;
  },
});

// ... listByIssue and generateUploadUrl stay the same ...
```

## Step 5: Build the Activity Feed Component

**`src/components/activity-feed.tsx`**

```tsx
"use client";

import { useQuery } from "convex/react";
import { api } from "../../convex/_generated/api";
import { Id } from "../../convex/_generated/dataModel";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";

const actionIcons: Record<string, string> = {
  created_issue: "+",
  updated_status: "~",
  deleted_issue: "-",
  added_comment: "#",
};

function timeAgo(timestamp: number): string {
  const seconds = Math.floor((Date.now() - timestamp) / 1000);
  if (seconds < 60) return "just now";
  const minutes = Math.floor(seconds / 60);
  if (minutes < 60) return `${minutes}m ago`;
  const hours = Math.floor(minutes / 60);
  if (hours < 24) return `${hours}h ago`;
  const days = Math.floor(hours / 24);
  return `${days}d ago`;
}

export function ActivityFeed({ projectId }: { projectId: Id<"projects"> }) {
  const activities = useQuery(api.activities.listByProject, { projectId });

  return (
    <Card>
      <CardHeader>
        <CardTitle className="text-lg">Activity</CardTitle>
      </CardHeader>
      <CardContent>
        {activities === undefined ? (
          <p className="text-sm text-muted-foreground">Loading...</p>
        ) : activities.length === 0 ? (
          <p className="text-sm text-muted-foreground">No activity yet</p>
        ) : (
          <div className="space-y-3">
            {activities.map((activity) => (
              <div key={activity._id} className="flex gap-3 text-sm">
                <span className="font-mono text-muted-foreground w-4 text-center">
                  {actionIcons[activity.action] ?? "?"}
                </span>
                <div className="flex-1 min-w-0">
                  <p>
                    <span className="font-medium">{activity.userName}</span>{" "}
                    {activity.details}
                  </p>
                  <p className="text-xs text-muted-foreground">
                    {timeAgo(activity._creationTime)}
                  </p>
                </div>
              </div>
            ))}
          </div>
        )}
      </CardContent>
    </Card>
  );
}
```

## Step 6: Add Activity Feed to the Project Page

Update the project page to include the activity feed sidebar:

```tsx
import { ActivityFeed } from "@/components/activity-feed";

// In the JSX, replace the CreateIssueForm column with:
<div className="space-y-6">
  <CreateIssueForm projectId={projectId} />
  <ActivityFeed projectId={projectId} />
</div>
```

## The `internal` vs `api` Pattern

```ts
import { api } from "./_generated/api";       // Public functions (client + server)
import { internal } from "./_generated/api";   // Internal functions (server only)

// From the client:
useQuery(api.activities.listByProject, { projectId });  // ✅ Works
useQuery(internal.activities.log, { ... });              // ❌ Type error — not exposed

// From the server:
await ctx.scheduler.runAfter(0, internal.activities.log, { ... });  // ✅ Works
```

This separation is enforced at the type level — you literally can't import `internal` functions in client code because they're not in the generated `api` type.

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/schema.ts` | Modified (added `activities` table) |
| `convex/activities.ts` | Created |
| `convex/issues.ts` | Modified (added activity logging) |
| `convex/comments.ts` | Modified (added activity logging) |
| `src/components/activity-feed.tsx` | Created |
| `src/app/project/[projectId]/page.tsx` | Modified (added activity feed) |

## Checkpoint

You should see:
- Activity feed on the project page showing recent actions
- Creating an issue logs "Alice created issue 'Fix login bug'"
- Dragging an issue to a new status logs "Alice moved 'Fix login bug' from todo to in progress"
- Adding a comment logs "Alice commented on 'Fix login bug'"
- The activity feed updates in real-time — open two windows and watch both feeds update when one user acts
- Internal functions don't appear in the generated `api` object (check with TypeScript autocomplete)

---

**Next:** [Chapter 14: HTTP Actions](14-http-actions.md) — creating webhook endpoints for external integrations.
