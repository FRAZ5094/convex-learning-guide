# Chapter 8: Pagination

> **Time:** ~20 minutes
>
> **Concept:** `paginationOptsValidator`, `.paginate()`, `usePaginatedQuery()`, and building a paginated list view.

---

## Why This Matters

Our Kanban board loads all issues with `.collect()`. This works when you have 20 issues — but what about 2,000? Loading everything into memory at once is wasteful and slow. Pagination lets you load data in chunks, showing a "Load More" button or implementing infinite scroll.

Traditional pagination (offset-based: `LIMIT 20 OFFSET 40`) has a well-known problem: if new items are inserted while you're paginating, you can see duplicates or miss items. Convex uses **cursor-based pagination**, which guarantees consistency — you'll always see every item exactly once, even as data changes in real-time.

## Step 1: Create a Paginated Query

Add a paginated query to `convex/issues.ts`:

```ts
import { query, mutation } from "./_generated/server";
import { v } from "convex/values";
import { paginationOptsValidator } from "convex/server";
import { issueStatusValidator, issuePriorityValidator } from "./schema";

// ... existing queries and mutations ...

export const listPaginated = query({
  args: {
    projectId: v.id("projects"),
    paginationOpts: paginationOptsValidator,
  },
  handler: async (ctx, args) => {
    return await ctx.db
      .query("issues")
      .withIndex("by_project", (q) => q.eq("projectId", args.projectId))
      .paginate(args.paginationOpts);
  },
});
```

Key differences from the non-paginated version:
- `paginationOptsValidator` is a built-in validator that accepts `{ numItems: number, cursor: string | null }`
- `.paginate()` replaces `.collect()` — instead of returning all documents, it returns a page of results plus a cursor for the next page
- The return type is `PaginationResult<Doc<"issues">>`, which includes `{ page: Doc<"issues">[], isDone: boolean, continueCursor: string }`

## Step 2: Build the List View

**`src/components/issue-list-view.tsx`**

```tsx
"use client";

import { usePaginatedQuery } from "convex/react";
import { api } from "../../convex/_generated/api";
import { Id } from "../../convex/_generated/dataModel";
import { Badge } from "@/components/ui/badge";
import { Button } from "@/components/ui/button";
import { IssueStatusSelect } from "@/components/issue-status-select";

const priorityColors: Record<string, string> = {
  low: "bg-slate-100 text-slate-700",
  medium: "bg-orange-100 text-orange-700",
  high: "bg-red-100 text-red-700",
  urgent: "bg-red-200 text-red-900",
};

const statusLabels: Record<string, string> = {
  backlog: "Backlog",
  todo: "Todo",
  in_progress: "In Progress",
  done: "Done",
};

export function IssueListView({ projectId }: { projectId: Id<"projects"> }) {
  const { results, status, loadMore } = usePaginatedQuery(
    api.issues.listPaginated,
    { projectId },
    { initialNumItems: 20 }
  );

  return (
    <div>
      <div className="border rounded-lg overflow-hidden">
        <table className="w-full">
          <thead>
            <tr className="border-b bg-muted/50">
              <th className="text-left p-3 text-sm font-medium">Title</th>
              <th className="text-left p-3 text-sm font-medium w-[140px]">
                Status
              </th>
              <th className="text-left p-3 text-sm font-medium w-[100px]">
                Priority
              </th>
            </tr>
          </thead>
          <tbody>
            {results.map((issue) => (
              <tr key={issue._id} className="border-b last:border-0">
                <td className="p-3">
                  <p className="font-medium text-sm">{issue.title}</p>
                  <p className="text-xs text-muted-foreground truncate max-w-md">
                    {issue.description}
                  </p>
                </td>
                <td className="p-3">
                  <IssueStatusSelect
                    issueId={issue._id}
                    currentStatus={issue.status}
                  />
                </td>
                <td className="p-3">
                  <Badge className={priorityColors[issue.priority]}>
                    {issue.priority}
                  </Badge>
                </td>
              </tr>
            ))}
          </tbody>
        </table>
      </div>

      <div className="mt-4 flex items-center justify-between">
        <p className="text-sm text-muted-foreground">
          Showing {results.length} issues
        </p>
        {status === "CanLoadMore" && (
          <Button variant="outline" onClick={() => loadMore(20)}>
            Load More
          </Button>
        )}
        {status === "LoadingMore" && (
          <Button variant="outline" disabled>
            Loading...
          </Button>
        )}
        {status === "Exhausted" && results.length > 20 && (
          <p className="text-sm text-muted-foreground">All issues loaded</p>
        )}
      </div>
    </div>
  );
}
```

## Understanding `usePaginatedQuery`

```tsx
const { results, status, loadMore } = usePaginatedQuery(
  api.issues.listPaginated,
  { projectId },
  { initialNumItems: 20 }
);
```

This hook returns three things:

| Property | Type | Description |
|----------|------|-------------|
| `results` | `Doc<"issues">[]` | All loaded items (accumulated across pages) |
| `status` | `"LoadingFirstPage" \| "CanLoadMore" \| "LoadingMore" \| "Exhausted"` | Current pagination state |
| `loadMore` | `(numItems: number) => void` | Function to load the next page |

### How It Works

1. On mount, it loads the first 20 items (`initialNumItems: 20`)
2. `status` becomes `"CanLoadMore"` if there are more items, or `"Exhausted"` if that's everything
3. When the user clicks "Load More," `loadMore(20)` fetches the next 20 items
4. `results` accumulates — it contains all loaded pages, not just the latest one
5. **Real-time updates still work** — if a new issue is created that matches the query, it appears in the loaded results automatically

### Cursor-Based Pagination

Unlike offset-based pagination (`LIMIT 20 OFFSET 40`), cursor-based pagination uses an opaque cursor string that marks your position in the result set. This means:

- **No duplicates** — even if new items are inserted before your current position
- **No skipped items** — even if items are deleted between page loads
- **Consistent ordering** — the cursor maintains your exact position

## Step 3: Add Tab Navigation

Update the project page to switch between Board and List views:

**`src/app/project/[projectId]/page.tsx`**

```tsx
"use client";

import { useQuery } from "convex/react";
import { api } from "../../../../convex/_generated/api";
import { Id } from "../../../../convex/_generated/dataModel";
import { useParams } from "next/navigation";
import Link from "next/link";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { KanbanBoard } from "@/components/kanban-board";
import { IssueListView } from "@/components/issue-list-view";
import { CreateIssueForm } from "@/components/create-issue-form";
import { UserMenu } from "@/components/user-menu";

export default function ProjectPage() {
  const params = useParams();
  const projectId = params.projectId as Id<"projects">;

  const projects = useQuery(api.projects.list);
  const currentProject = projects?.find((p) => p._id === projectId);

  return (
    <main className="max-w-7xl mx-auto p-8">
      <div className="flex items-center justify-between mb-6">
        <div>
          <Link
            href="/"
            className="text-sm text-muted-foreground hover:text-primary mb-2 block"
          >
            &larr; Back to projects
          </Link>
          <h1 className="text-3xl font-bold">
            {currentProject?.name ?? "Project"}
          </h1>
          <p className="text-muted-foreground">
            {currentProject?.description}
          </p>
        </div>
        <UserMenu />
      </div>

      <div className="grid gap-8 lg:grid-cols-[1fr,300px]">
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

        <CreateIssueForm projectId={projectId} />
      </div>
    </main>
  );
}
```

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/issues.ts` | Modified (added `listPaginated` query) |
| `src/components/issue-list-view.tsx` | Created |
| `src/app/project/[projectId]/page.tsx` | Modified (added tabs) |

## Checkpoint

You should see:
- Project page has "Board" and "List" tabs
- List view shows issues in a table format
- If you have more than 20 issues, "Load More" button appears
- Clicking "Load More" appends the next page of results
- Creating a new issue while on the List tab shows it in real-time
- Status dropdown in the list view still works (changes reflect in both views)

Try creating 25+ issues via the Create Issue form, then switch to the List view to test pagination. The first page loads 20 items, and "Load More" fetches the rest.

---

**Next:** [Chapter 9: Full-Text Search](09-full-text-search.md) — adding search functionality with Convex's built-in search indexes.
