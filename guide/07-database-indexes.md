# Chapter 7: Database Indexes

> **Time:** ~15 minutes
>
> **Concept:** `.index()` in the schema, `.withIndex()` in queries, and why indexes matter for performance.

---

## Why This Matters

Up until now, our queries have used `.filter()` to find documents. This works, but it scans **every document** in the table and checks the condition — O(n) for every query. For a side project with 50 issues, this is fine. For a production app with 50,000 issues, it's a problem.

Database indexes are like a sorted phone book for your data. Instead of scanning every page (`.filter()`), you jump directly to the right section (`.withIndex()`). This turns O(n) scans into O(log n) lookups — the difference between 50,000 checks and ~16 checks.

## The Before: `.filter()` Queries

Here's what our current `listByProject` query looks like:

```ts
// ❌ O(n) — scans every issue in the table
export const listByProject = query({
  args: { projectId: v.id("projects") },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("issues")
      .filter((q) => q.eq(q.field("projectId"), args.projectId))
      .collect();
  },
});
```

Every time this runs, Convex reads every row in the `issues` table and checks if `projectId` matches. With 10 projects and 1,000 issues each, every query reads 10,000 documents to return 1,000.

## Step 1: Define Indexes in the Schema

Add indexes to the `issues` table in your schema:

**`convex/schema.ts`** (indexes added):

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
  })
    .index("by_project", ["projectId"])
    .index("by_project_status", ["projectId", "status"])
    .index("by_assignee", ["assignee"])
    .index("by_project_assignee", ["projectId", "assignee"]),
});
```

### How Indexes Work

An index declaration like `.index("by_project", ["projectId"])` tells Convex to maintain a sorted data structure keyed by `projectId`. When you query using this index, Convex jumps directly to the matching documents instead of scanning the entire table.

**Compound indexes** like `.index("by_project_status", ["projectId", "status"])` sort first by `projectId`, then by `status` within each project. This lets you efficiently query "all issues in project X with status Y."

### Index Field Order Matters

For a compound index `["projectId", "status"]`:
- You **can** query by `projectId` alone (uses the index, stops at the first field)
- You **can** query by `projectId` AND `status` (uses both fields)
- You **cannot** query by `status` alone (the index is sorted by `projectId` first)

Think of it like a phone book sorted by last name, then first name. You can look up all "Smiths," or "John Smith" specifically, but you can't efficiently look up all "Johns" across all last names.

## Step 2: Refactor Queries to Use Indexes

Now update the queries in `convex/issues.ts` to use indexes:

**`convex/issues.ts`** (updated queries):

```ts
export const listByProject = query({
  args: {
    projectId: v.id("projects"),
  },
  handler: async (ctx, args) => {
    // ✅ O(log n) — jumps directly to matching documents
    return await ctx.db
      .query("issues")
      .withIndex("by_project", (q) => q.eq("projectId", args.projectId))
      .collect();
  },
});
```

The `create` mutation also benefits. Update the existing issues lookup:

```ts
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

    // ✅ Uses the compound index for efficient lookup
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

    return issueId;
  },
});
```

## The `.withIndex()` API

The `.withIndex()` method takes two arguments:
1. The index name (must match what you declared in the schema)
2. A builder function that specifies the index conditions

```ts
.withIndex("by_project_status", (q) =>
  q.eq("projectId", args.projectId)     // Must match the first index field
   .eq("status", args.status)            // Can match the second index field
)
```

### What You Can Do with Index Conditions

| Method | Description | Example |
|--------|-------------|---------|
| `.eq("field", value)` | Exact match | `.eq("projectId", id)` |
| `.gt("field", value)` | Greater than | `.gt("orderIndex", 5)` |
| `.gte("field", value)` | Greater than or equal | `.gte("dueDate", now)` |
| `.lt("field", value)` | Less than | `.lt("dueDate", deadline)` |
| `.lte("field", value)` | Less than or equal | `.lte("orderIndex", 10)` |

You must use index fields **in order** — you can't skip a field. For the index `["projectId", "status"]`, you must specify `projectId` before `status`.

### Combining `.withIndex()` and `.filter()`

You can use both together. The index narrows the scan range, and `.filter()` does further client-side filtering:

```ts
// Use index for project, filter for priority (no index on priority in this combination)
const highPriorityIssues = await ctx.db
  .query("issues")
  .withIndex("by_project", (q) => q.eq("projectId", args.projectId))
  .filter((q) => q.eq(q.field("priority"), "high"))
  .collect();
```

This is much better than `.filter()` alone — the index narrows it to just the issues in this project, then `.filter()` only checks those documents for priority.

## When to Add an Index

Add an index when:
- A query filters by a field and the table has (or will have) many documents
- You're querying by a combination of fields frequently
- Dashboard logs show queries scanning many documents

Don't over-index:
- Each index adds a small amount of write overhead (the index must be updated on every insert/update/delete)
- Only index fields that are actually queried

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/schema.ts` | Modified (added indexes) |
| `convex/issues.ts` | Modified (refactored to use `.withIndex()`) |

## Checkpoint

You should see:
- The app behaves exactly the same as before (indexes don't change behavior, only performance)
- `npx convex dev` deploys the schema change without errors
- The Convex dashboard → Schema tab shows the new indexes
- Check the dashboard Logs — queries should show they're using indexes instead of full table scans

The beauty of this refactor: the UI code didn't change at all. The React components still call the same queries and get the same data. The improvement is entirely on the backend — faster reads, less compute, better scalability.

---

**Next:** [Chapter 8: Pagination](08-pagination.md) — handling large datasets with paginated queries.
