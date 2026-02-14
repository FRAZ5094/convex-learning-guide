# Chapter 6: Optimistic Updates + Kanban Board

> **Time:** ~25 minutes
>
> **Concept:** Optimistic updates with Convex, and building a drag-and-drop Kanban board that feels instant.

---

## Why This Matters

Real-time sync is great, but there's still a round trip to the server. When a user drags an issue from "Todo" to "In Progress," they don't want to see the card snap back to its original position for 200ms before landing in the new column. Optimistic updates let you update the UI immediately — before the server confirms the change. If the mutation succeeds (which it almost always does), the user sees no delay. If it fails, the UI rolls back automatically.

In other frameworks, optimistic updates require manual cache manipulation (looking at you, React Query). In Convex, you provide a function that describes how to update the local query cache, and Convex handles the rest — including automatic rollback on failure.

## Step 1: Install Drag-and-Drop

```bash
npm install @hello-pangea/dnd
```

We use `@hello-pangea/dnd` — a maintained fork of `react-beautiful-dnd` that works with React 18+.

## Step 2: Add the Status Update Mutation

Add a dedicated mutation for status changes that includes `orderIndex` handling:

Add this to **`convex/issues.ts`**:

```ts
export const updateStatus = mutation({
  args: {
    id: v.id("issues"),
    status: issueStatusValidator,
    orderIndex: v.number(),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Not authenticated");
    }

    await ctx.db.patch(args.id, {
      status: args.status,
      orderIndex: args.orderIndex,
    });
  },
});
```

## Step 3: Build the Kanban Board

**`src/components/kanban-board.tsx`**

```tsx
"use client";

import {
  DragDropContext,
  Droppable,
  Draggable,
  type DropResult,
} from "@hello-pangea/dnd";
import { useMutation, useQuery } from "convex/react";
import { api } from "../../convex/_generated/api";
import { Id, Doc } from "../../convex/_generated/dataModel";
import { Badge } from "@/components/ui/badge";
import { Card, CardContent } from "@/components/ui/card";

const COLUMNS = [
  { id: "backlog", label: "Backlog", color: "bg-gray-50" },
  { id: "todo", label: "Todo", color: "bg-blue-50" },
  { id: "in_progress", label: "In Progress", color: "bg-yellow-50" },
  { id: "done", label: "Done", color: "bg-green-50" },
] as const;

type IssueStatus = "backlog" | "todo" | "in_progress" | "done";

const priorityColors: Record<string, string> = {
  low: "bg-slate-100 text-slate-700",
  medium: "bg-orange-100 text-orange-700",
  high: "bg-red-100 text-red-700",
  urgent: "bg-red-200 text-red-900",
};

function IssueCard({ issue }: { issue: Doc<"issues"> }) {
  return (
    <Card className="mb-2">
      <CardContent className="p-3">
        <p className="font-medium text-sm">{issue.title}</p>
        <p className="text-xs text-muted-foreground mt-1 line-clamp-2">
          {issue.description}
        </p>
        <div className="mt-2">
          <Badge className={`text-xs ${priorityColors[issue.priority]}`}>
            {issue.priority}
          </Badge>
        </div>
      </CardContent>
    </Card>
  );
}

export function KanbanBoard({ projectId }: { projectId: Id<"projects"> }) {
  const issues = useQuery(api.issues.listByProject, { projectId });
  const updateStatus = useMutation(api.issues.updateStatus);

  if (issues === undefined) {
    return <p className="text-muted-foreground">Loading board...</p>;
  }

  // Group issues by status and sort by orderIndex
  const columns: Record<IssueStatus, Doc<"issues">[]> = {
    backlog: [],
    todo: [],
    in_progress: [],
    done: [],
  };

  for (const issue of issues) {
    columns[issue.status].push(issue);
  }

  for (const status of Object.keys(columns) as IssueStatus[]) {
    columns[status].sort((a, b) => a.orderIndex - b.orderIndex);
  }

  const handleDragEnd = async (result: DropResult) => {
    if (!result.destination) return;

    const { draggableId, destination } = result;
    const newStatus = destination.droppableId as IssueStatus;
    const newIndex = destination.index;

    await updateStatus({
      id: draggableId as Id<"issues">,
      status: newStatus,
      orderIndex: newIndex,
    });
  };

  return (
    <DragDropContext onDragEnd={handleDragEnd}>
      <div className="grid grid-cols-4 gap-4">
        {COLUMNS.map((column) => (
          <div key={column.id} className={`rounded-lg p-3 ${column.color}`}>
            <h3 className="font-semibold text-sm mb-3 flex items-center justify-between">
              {column.label}
              <span className="text-xs text-muted-foreground font-normal">
                {columns[column.id].length}
              </span>
            </h3>
            <Droppable droppableId={column.id}>
              {(provided, snapshot) => (
                <div
                  ref={provided.innerRef}
                  {...provided.droppableProps}
                  className={`min-h-[200px] transition-colors rounded ${
                    snapshot.isDraggingOver ? "bg-primary/5" : ""
                  }`}
                >
                  {columns[column.id].map((issue, index) => (
                    <Draggable
                      key={issue._id}
                      draggableId={issue._id}
                      index={index}
                    >
                      {(provided) => (
                        <div
                          ref={provided.innerRef}
                          {...provided.draggableProps}
                          {...provided.dragHandleProps}
                        >
                          <IssueCard issue={issue} />
                        </div>
                      )}
                    </Draggable>
                  ))}
                  {provided.placeholder}
                </div>
              )}
            </Droppable>
          </div>
        ))}
      </div>
    </DragDropContext>
  );
}
```

## Step 4: Add Optimistic Updates

Now let's make the drag-and-drop feel instant. Without optimistic updates, there's a visible delay between dropping a card and seeing it move to the new column (the card snaps back, waits for the server, then moves).

Update the `useMutation` call to include an optimistic update:

**`src/components/kanban-board.tsx`** (updated mutation setup):

Replace the `useMutation` line with:

```tsx
const updateStatus = useMutation(
  api.issues.updateStatus
).withOptimisticUpdate((localStore, args) => {
  // Read the current query result from the local cache
  const currentIssues = localStore.getQuery(api.issues.listByProject, {
    projectId,
  });

  if (currentIssues === undefined) return;

  // Create the updated list with the issue moved to its new status
  const updatedIssues = currentIssues.map((issue) =>
    issue._id === args.id
      ? { ...issue, status: args.status, orderIndex: args.orderIndex }
      : issue
  );

  // Write the updated list back to the local cache
  localStore.setQuery(api.issues.listByProject, { projectId }, updatedIssues);
});
```

### How Optimistic Updates Work

1. **User drags a card** → `handleDragEnd` fires
2. **Optimistic update runs immediately** (synchronous, client-side):
   - Reads the current query cache via `localStore.getQuery()`
   - Modifies the data to reflect the expected outcome
   - Writes it back via `localStore.setQuery()`
   - The component re-renders instantly with the new data
3. **Mutation is sent to the server** (asynchronous)
4. **Server responds:**
   - **Success:** The real data replaces the optimistic data (usually identical, so no visible change)
   - **Failure:** The optimistic update is automatically rolled back, and the UI reverts to the last confirmed state

You never need to handle rollback manually. Convex tracks optimistic updates and removes them when the server responds.

### Key Points

- `localStore.getQuery(queryFunction, args)` reads from the local query cache — same function reference and arguments you'd pass to `useQuery()`
- `localStore.setQuery(queryFunction, args, newData)` writes to the local cache
- The optimistic update function must be **synchronous** — no `async/await`
- If `getQuery` returns `undefined` (data not loaded yet), bail out — there's nothing to optimistically update

## Step 5: Add Board View to the Project Page

Update the project page to show the Kanban board:

**`src/app/project/[projectId]/page.tsx`**

```tsx
"use client";

import { useQuery, useMutation } from "convex/react";
import { api } from "../../../../convex/_generated/api";
import { Id } from "../../../../convex/_generated/dataModel";
import { useParams } from "next/navigation";
import Link from "next/link";
import { KanbanBoard } from "@/components/kanban-board";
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
        <KanbanBoard projectId={projectId} />
        <CreateIssueForm projectId={projectId} />
      </div>
    </main>
  );
}
```

## When to Use Optimistic Updates

Optimistic updates are most valuable when:
- **The mutation is very likely to succeed** (e.g., updating a status, not a complex validation)
- **The visual feedback matters** (e.g., drag-and-drop, toggling, reordering)
- **The mutation is simple** (complex multi-step mutations are harder to optimistically predict)

For simple CRUD like creating or deleting, Convex's real-time subscriptions are fast enough that optimistic updates aren't usually necessary — the real data arrives within ~100ms.

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/issues.ts` | Modified (added `updateStatus` mutation) |
| `src/components/kanban-board.tsx` | Created |
| `src/app/project/[projectId]/page.tsx` | Modified |

## Checkpoint

You should see:
- Kanban board with 4 columns showing issues grouped by status
- Drag an issue from one column to another — the card moves instantly (no delay)
- Open two browser windows on the same project — drag in one, see the change in the other
- If you stop `npx convex dev`, the optimistic update still appears locally (it rolls back after the connection timeout)

The key test: drag a card and watch carefully. With optimistic updates, the card moves instantly into the new column. Without them (try commenting out `withOptimisticUpdate`), you'll see the card snap back to its original position briefly before the server confirms the move.

---

**Next:** [Chapter 7: Database Indexes](07-database-indexes.md) — making our queries fast with proper indexes.
