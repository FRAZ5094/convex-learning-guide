# Convex Cheatsheet

Quick reference for Convex concepts, function types, hooks, and common patterns.

---

## Function Types

| Type | Import | Client Callable | DB Access | Side Effects |
|------|--------|-----------------|-----------|--------------|
| `query` | `"./_generated/server"` | Yes (`useQuery`) | Read only | No |
| `mutation` | `"./_generated/server"` | Yes (`useMutation`) | Read + Write | No (except scheduler) |
| `action` | `"./_generated/server"` | Yes (`useAction`) | Via `runQuery`/`runMutation` | Yes (fetch, etc.) |
| `internalQuery` | `"./_generated/server"` | No | Read only | No |
| `internalMutation` | `"./_generated/server"` | No | Read + Write | No (except scheduler) |
| `internalAction` | `"./_generated/server"` | No | Via `runQuery`/`runMutation` | Yes |
| `httpAction` | `"./_generated/server"` | Via HTTP | Via `runQuery`/`runMutation` | Yes |

## React Hooks

```tsx
import { useQuery, useMutation, useAction, usePaginatedQuery } from "convex/react";
import { api } from "../convex/_generated/api";

// Queries (real-time subscription)
const data = useQuery(api.module.queryName, { arg: "value" });
const data = useQuery(api.module.queryName, condition ? { arg } : "skip");

// Mutations
const mutate = useMutation(api.module.mutationName);
await mutate({ arg: "value" });

// Mutations with optimistic updates
const mutate = useMutation(api.module.mutationName)
  .withOptimisticUpdate((localStore, args) => {
    const current = localStore.getQuery(api.module.queryName, { queryArg });
    if (current === undefined) return;
    localStore.setQuery(api.module.queryName, { queryArg }, modifiedData);
  });

// Paginated queries
const { results, status, loadMore } = usePaginatedQuery(
  api.module.paginatedQuery,
  { arg: "value" },
  { initialNumItems: 20 }
);
// status: "LoadingFirstPage" | "CanLoadMore" | "LoadingMore" | "Exhausted"
// loadMore(numItems) — loads next page
```

## Auth Components

```tsx
import { Authenticated, Unauthenticated, AuthLoading } from "convex/react";
import { useAuthActions } from "@convex-dev/auth/react";

<Authenticated>  {/* Renders when logged in */}
<Unauthenticated>  {/* Renders when logged out */}
<AuthLoading>  {/* Renders while checking auth status */}

const { signIn, signOut } = useAuthActions();
await signIn("password", { email, password, flow: "signIn" });
await signIn("password", { email, password, name, flow: "signUp" });
await signOut();
```

## Validators (`v.*`)

```ts
import { v } from "convex/values";

v.string()                          // string
v.number()                          // number
v.boolean()                         // boolean
v.null()                            // null
v.id("tableName")                   // Id<"tableName">
v.bytes()                           // ArrayBuffer
v.any()                             // any

v.optional(v.string())              // string | undefined
v.union(v.string(), v.number())     // string | number
v.literal("exact")                  // "exact"
v.array(v.string())                 // string[]
v.object({ key: v.string() })       // { key: string }
```

## Database Operations

```ts
// Read
const doc = await ctx.db.get(id);                         // Get by ID
const docs = await ctx.db.query("table").collect();       // Get all
const doc = await ctx.db.query("table").first();          // Get first
const doc = await ctx.db.query("table")
  .filter((q) => q.eq(q.field("name"), "value"))
  .unique();                                               // Get exactly one

// Write
const id = await ctx.db.insert("table", { ...fields });  // Insert
await ctx.db.patch(id, { field: "new" });                 // Partial update
await ctx.db.replace(id, { ...allFields });               // Full replace
await ctx.db.delete(id);                                  // Delete

// Order and limit
await ctx.db.query("table").order("desc").take(10);       // Newest 10
await ctx.db.query("table").order("asc").first();         // Oldest 1
```

## Indexes

```ts
// Schema definition
defineTable({ ... })
  .index("index_name", ["field1", "field2"])

// Query with index
ctx.db.query("table")
  .withIndex("index_name", (q) =>
    q.eq("field1", value1)
     .eq("field2", value2)         // Must follow field order
     .gt("field3", minValue)       // Range: gt, gte, lt, lte
  )
```

## Search Indexes

```ts
// Schema definition
defineTable({ ... })
  .searchIndex("search_name", {
    searchField: "textField",
    filterFields: ["field1", "field2"],
  })

// Query with search
ctx.db.query("table")
  .withSearchIndex("search_name", (q) =>
    q.search("textField", "search terms")
     .eq("field1", filterValue)
  )
```

## Pagination

```ts
import { paginationOptsValidator } from "convex/server";

// In query definition
export const list = query({
  args: { paginationOpts: paginationOptsValidator },
  handler: async (ctx, args) => {
    return await ctx.db.query("table").paginate(args.paginationOpts);
  },
});
```

## File Storage

```ts
// Generate upload URL (in a mutation)
const uploadUrl = await ctx.storage.generateUploadUrl();

// Client-side upload
const response = await fetch(uploadUrl, {
  method: "POST",
  headers: { "Content-Type": file.type },
  body: file,
});
const { storageId } = await response.json();

// Get file URL (in a query or mutation)
const url = await ctx.storage.getUrl(storageId);

// Delete file (in a mutation)
await ctx.storage.delete(storageId);
```

## Scheduled Functions

```ts
// Schedule (in a mutation)
const id = await ctx.scheduler.runAfter(delayMs, internal.module.fn, { args });
const id = await ctx.scheduler.runAt(timestamp, internal.module.fn, { args });
await ctx.scheduler.cancel(scheduledId);
```

## Cron Jobs

```ts
// convex/crons.ts
import { cronJobs } from "convex/server";
import { internal } from "./_generated/api";

const crons = cronJobs();
crons.interval("name", { minutes: 5 }, internal.module.fn);
crons.cron("name", "0 9 * * *", internal.module.fn);   // cron syntax
export default crons;
```

## HTTP Actions

```ts
// convex/http.ts
import { httpRouter } from "convex/server";
import { httpAction } from "./_generated/server";

const http = httpRouter();

http.route({
  path: "/endpoint",
  method: "POST",
  handler: httpAction(async (ctx, request) => {
    const body = await request.json();
    const result = await ctx.runMutation(internal.module.fn, body);
    return new Response(JSON.stringify(result), {
      status: 200,
      headers: { "Content-Type": "application/json" },
    });
  }),
});

export default http;
```

## Auth Guard Pattern

```ts
export const protectedMutation = mutation({
  args: { ... },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");
    // ... rest of handler
  },
});
```

## CLI Commands

```bash
npx convex dev              # Start dev server (watches + deploys)
npx convex deploy            # Deploy to production
npx convex run module:fn     # Run a function from CLI
npx convex env set KEY val   # Set environment variable
npx convex env set KEY val --prod  # Set production env var
npx convex logs              # Stream function logs
npx convex import             # Import data
npx convex export             # Export data
```

## API References

```ts
// Client-callable functions
import { api } from "./_generated/api";
// api.moduleName.functionName

// Internal (server-only) functions
import { internal } from "./_generated/api";
// internal.moduleName.functionName
```
