# Chapter 9: Full-Text Search

> **Time:** ~15 minutes
>
> **Concept:** `.searchIndex()` in the schema, `.withSearchIndex()` in queries, and building a search-as-you-type experience.

---

## Why This Matters

You could implement search with `.filter()` and string matching, but that's a brute-force scan and only matches exact substrings. Production search needs **tokenization** (splitting text into words), **stemming** (matching "running" when you search "run"), and **ranking** (returning the best matches first).

In a traditional stack, this means Elasticsearch or Algolia — another service to configure, sync data to, and keep consistent. Convex has full-text search built in. You declare a search index in your schema, and your data is automatically indexed and searchable. No syncing, no consistency issues, and it works with real-time subscriptions.

## Step 1: Add a Search Index

Update the schema to add a search index on the `issues` table:

**`convex/schema.ts`** (search index added):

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
    .index("by_project_assignee", ["projectId", "assignee"])
    .searchIndex("search_title", {
      searchField: "title",
      filterFields: ["projectId", "status"],
    }),
});
```

### How Search Indexes Work

```ts
.searchIndex("search_title", {
  searchField: "title",           // The field to search (full-text)
  filterFields: ["projectId", "status"],  // Fields to filter on (exact match)
})
```

- **`searchField`** — the text field that gets full-text indexed. Convex tokenizes and stems this field for BM25 ranking.
- **`filterFields`** — fields you can filter on alongside the search. These use exact matching, not full-text search. This lets you scope search to a specific project or status.

Each search index can have **one search field** but **multiple filter fields**. If you need to search multiple text fields, you can create multiple search indexes or concatenate fields into a single searchable field.

## Step 2: Create the Search Query

Add a search query to `convex/issues.ts`:

```ts
export const search = query({
  args: {
    projectId: v.id("projects"),
    searchText: v.string(),
    status: v.optional(issueStatusValidator),
  },
  handler: async (ctx, args) => {
    let searchQuery = ctx.db
      .query("issues")
      .withSearchIndex("search_title", (q) => {
        let search = q.search("title", args.searchText);
        search = search.eq("projectId", args.projectId);
        if (args.status !== undefined) {
          search = search.eq("status", args.status);
        }
        return search;
      });

    return await searchQuery.collect();
  },
});
```

### The `.withSearchIndex()` API

```ts
.withSearchIndex("search_title", (q) => {
  return q
    .search("title", args.searchText)    // Full-text search on "title"
    .eq("projectId", args.projectId)     // Exact match on filter field
    .eq("status", "todo");               // Optional: filter by status
})
```

- `.search("field", text)` — performs full-text search. **Required** — must be called exactly once.
- `.eq("filterField", value)` — exact match on a filter field. Optional — can be chained.
- Results are returned ranked by **BM25 relevance** — the best matches come first.

### BM25 Ranking

Convex uses BM25 (Best Match 25) for ranking, the same algorithm used by Elasticsearch and Lucene. It considers:
- **Term frequency** — how often the search term appears in the document
- **Inverse document frequency** — rarer terms get higher weight
- **Document length** — shorter documents that match are ranked higher

This means searching for "authentication bug" will rank an issue titled "Fix authentication bug" higher than "Bug in the authentication system setup and configuration."

## Step 3: Build the Search Bar

**`src/components/search-bar.tsx`**

```tsx
"use client";

import { useState, useEffect } from "react";
import { useQuery } from "convex/react";
import { api } from "../../convex/_generated/api";
import { Id } from "../../convex/_generated/dataModel";
import { Input } from "@/components/ui/input";
import { Badge } from "@/components/ui/badge";
import { Card, CardContent } from "@/components/ui/card";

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

export function SearchBar({ projectId }: { projectId: Id<"projects"> }) {
  const [searchText, setSearchText] = useState("");
  const [debouncedText, setDebouncedText] = useState("");

  // Debounce the search input
  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedText(searchText);
    }, 300);
    return () => clearTimeout(timer);
  }, [searchText]);

  // Only run the search query when there's text to search for
  const searchResults = useQuery(
    api.issues.search,
    debouncedText.length > 0
      ? { projectId, searchText: debouncedText }
      : "skip"
  );

  return (
    <div className="relative">
      <Input
        placeholder="Search issues..."
        value={searchText}
        onChange={(e) => setSearchText(e.target.value)}
        className="w-full"
      />

      {debouncedText.length > 0 && (
        <div className="absolute top-full left-0 right-0 mt-2 z-10">
          <Card>
            <CardContent className="p-2">
              {searchResults === undefined ? (
                <p className="text-sm text-muted-foreground p-2">
                  Searching...
                </p>
              ) : searchResults.length === 0 ? (
                <p className="text-sm text-muted-foreground p-2">
                  No results found
                </p>
              ) : (
                <div className="space-y-1">
                  {searchResults.map((issue) => (
                    <div
                      key={issue._id}
                      className="flex items-center justify-between p-2 rounded hover:bg-muted"
                    >
                      <div>
                        <p className="text-sm font-medium">{issue.title}</p>
                        <p className="text-xs text-muted-foreground truncate max-w-xs">
                          {issue.description}
                        </p>
                      </div>
                      <div className="flex gap-1">
                        <Badge
                          className={`text-xs ${statusColors[issue.status]}`}
                        >
                          {issue.status.replace("_", " ")}
                        </Badge>
                        <Badge
                          className={`text-xs ${priorityColors[issue.priority]}`}
                        >
                          {issue.priority}
                        </Badge>
                      </div>
                    </div>
                  ))}
                </div>
              )}
            </CardContent>
          </Card>
        </div>
      )}
    </div>
  );
}
```

### The `"skip"` Pattern

Notice this line:

```tsx
const searchResults = useQuery(
  api.issues.search,
  debouncedText.length > 0
    ? { projectId, searchText: debouncedText }
    : "skip"
);
```

Passing `"skip"` as the arguments tells Convex to skip running the query entirely. This is useful when:
- The user hasn't typed anything yet (no point searching for an empty string)
- Required arguments aren't available yet
- You want to conditionally enable/disable a query

When skipped, `useQuery` returns `undefined`.

## Step 4: Add Search to the Project Page

Add the search bar above the tabs:

**`src/app/project/[projectId]/page.tsx`** (add this import and component):

```tsx
import { SearchBar } from "@/components/search-bar";

// In the JSX, add above the Tabs:
<div className="mb-6">
  <SearchBar projectId={projectId} />
</div>
```

The complete updated section looks like:

```tsx
<div className="grid gap-8 lg:grid-cols-[1fr,300px]">
  <div>
    <div className="mb-6">
      <SearchBar projectId={projectId} />
    </div>
    <Tabs defaultValue="board">
      <TabsList>
        <TabsTrigger value="board">Board</TabsTrigger>
        <TabsTrigger value="list">List</TabsTrigger>
      </TabsList>
      <TabsContent value="board" className="mt-4">
        <KanbanBoard projectId={projectId} />
      </TabsContent>
      <TabsContent value="list" className="mt-4">
        <IssueListView projectId={projectId} />
      </TabsContent>
    </Tabs>
  </div>

  <CreateIssueForm projectId={projectId} />
</div>
```

## Real-Time Search

Here's what makes Convex search special: **search results are live subscriptions**. If User A creates a new issue with a matching title while User B is searching, User B's search results update automatically. No polling, no cache invalidation.

In an Elasticsearch setup, you'd have:
1. Mutation writes to the database
2. A sync job (or webhook) copies the data to Elasticsearch
3. Elasticsearch indexes the new document (possible delay)
4. The search client either polls or waits for the next request

With Convex, step 1 is the only step. The search index is updated atomically with the write.

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/schema.ts` | Modified (added search index) |
| `convex/issues.ts` | Modified (added `search` query) |
| `src/components/search-bar.tsx` | Created |
| `src/app/project/[projectId]/page.tsx` | Modified (added search bar) |

## Checkpoint

You should see:
- Search bar at the top of the project page
- Typing in the search bar shows results after a 300ms debounce
- Results are ranked by relevance (exact title matches appear first)
- Searching for partial words works (e.g., "auth" matches "authentication")
- Creating a new issue that matches the search query makes it appear in results in real-time

Try this: open two windows, search for "kanban" in one, then create a new issue titled "Kanban improvements" in the other. The search results update live.

---

**Next:** [Chapter 10: File Storage + Comments](10-file-storage.md) — adding file uploads and a comment system.
