# Chapter 2: Schema Design

> **Time:** ~15 minutes
>
> **Concept:** `schema.ts`, validators (`v.string()`, `v.union()`, `v.literal()`, `v.id()`), and Convex's approach to type-safe schemas.

---

## Why This Matters

In a Prisma world, you write a `.prisma` schema, run migrations, and get generated types. Convex is different — your schema is **TypeScript**, your validators are **runtime-checked**, and there are **no migrations**. You change the schema, save the file, and `npx convex dev` handles the rest. The types flow from your schema through your queries and mutations all the way to your React components — with zero code generation step that you have to remember to run.

## The Schema File

Create `convex/schema.ts`. This is the single source of truth for your database structure:

**`convex/schema.ts`**

```ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  projects: defineTable({
    name: v.string(),
    description: v.string(),
    createdBy: v.string(), // Will become v.id("users") in Ch 05
  }),

  issues: defineTable({
    projectId: v.id("projects"),
    title: v.string(),
    description: v.string(),
    status: v.union(
      v.literal("backlog"),
      v.literal("todo"),
      v.literal("in_progress"),
      v.literal("done")
    ),
    priority: v.union(
      v.literal("low"),
      v.literal("medium"),
      v.literal("high"),
      v.literal("urgent")
    ),
    assignee: v.optional(v.string()), // Will become v.optional(v.id("users")) in Ch 05
    dueDate: v.optional(v.number()),  // Unix timestamp
    orderIndex: v.number(),           // For ordering within a status column
  }),
});
```

Save the file. If `npx convex dev` is running, you'll see it pick up the change and deploy the schema. Check the [Convex dashboard](https://dashboard.convex.dev) — you should see `projects` and `issues` tables.

## Understanding Validators

Convex validators (the `v.*` functions) serve double duty:

1. **Runtime validation** — every mutation argument and document field is checked at runtime
2. **Type inference** — TypeScript infers the exact types from validators, no separate type definitions needed

Here's a breakdown of the validators we used:

| Validator | TypeScript Type | Purpose |
|-----------|----------------|---------|
| `v.string()` | `string` | Text fields |
| `v.number()` | `number` | Numeric fields, timestamps |
| `v.boolean()` | `boolean` | Flags |
| `v.id("tableName")` | `Id<"tableName">` | Foreign key reference |
| `v.optional(v.X())` | `X \| undefined` | Nullable fields |
| `v.union(v.literal("a"), v.literal("b"))` | `"a" \| "b"` | Enum-like unions |
| `v.literal("value")` | `"value"` | Exact string match |

### The `v.id()` Validator

`v.id("projects")` is how Convex handles foreign keys. It validates that the value is a real document ID from the `projects` table. This gives you:
- **Type safety** — you can't accidentally pass a `projects` ID where an `issues` ID is expected
- **Runtime validation** — Convex rejects invalid IDs at the mutation level

### The `v.union()` + `v.literal()` Pattern

Instead of a string enum, Convex uses `v.union()` with `v.literal()` values:

```ts
status: v.union(
  v.literal("backlog"),
  v.literal("todo"),
  v.literal("in_progress"),
  v.literal("done")
),
```

This infers the TypeScript type `"backlog" | "todo" | "in_progress" | "done"` — a discriminated union that gives you exhaustive checking in `switch` statements and autocompletion in your editor.

### The `v.optional()` Wrapper

`v.optional(v.string())` means the field can be a string or `undefined`. This is how you represent nullable fields. Note: Convex distinguishes between `undefined` (field not present) and `null` — if you need `null`, use `v.union(v.string(), v.null())`.

## System Fields

Every Convex document automatically gets two system fields:
- `_id` — a globally unique document ID (type: `Id<"tableName">`)
- `_creationTime` — a Unix timestamp (milliseconds) of when the document was created

You don't declare these in your schema — they're always there. You'll use `_id` extensively for references between documents, and `_creationTime` for sorting.

## A Note on Schema Evolution

Notice that `createdBy` and `assignee` are currently plain strings. This is intentional — we haven't set up authentication yet (that's Chapter 5). When we add auth, we'll evolve these to `v.id("users")` references.

Convex handles schema changes gracefully:
- Adding a new optional field? Just add it — existing documents don't need updating.
- Adding a new required field? Existing documents will need backfilling, and Convex will tell you.
- Changing a field type? You'll need to migrate data, but there's no separate migration system to manage.

This "evolve as you go" approach is how real projects work. Don't try to design the perfect schema upfront.

## Extracting Reusable Validators

As your schema grows, you'll want to reuse validators across functions. A common pattern is to extract them:

**`convex/schema.ts`** (enhanced)

```ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

// Reusable validators for use in function arguments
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
  projects: defineTable({
    name: v.string(),
    description: v.string(),
    createdBy: v.string(),
  }),

  issues: defineTable({
    projectId: v.id("projects"),
    title: v.string(),
    description: v.string(),
    status: issueStatusValidator,
    priority: issuePriorityValidator,
    assignee: v.optional(v.string()),
    dueDate: v.optional(v.number()),
    orderIndex: v.number(),
  }),
});
```

Now you can import `issueStatusValidator` in your mutation files to validate arguments with the same type.

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/schema.ts` | Created |

## Checkpoint

You should see:
- `npx convex dev` picks up the schema change without errors
- The [Convex dashboard](https://dashboard.convex.dev) shows `projects` and `issues` tables (empty for now)
- Clicking on a table in the dashboard shows the schema fields

If `npx convex dev` shows any errors, check for typos in your validators — the error messages are usually quite descriptive.

---

**Next:** [Chapter 3: Queries + Real-Time](03-queries-realtime.md) — writing your first queries and experiencing the real-time magic.
