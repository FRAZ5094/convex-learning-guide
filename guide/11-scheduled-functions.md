# Chapter 11: Scheduled Functions

> **Time:** ~15 minutes
>
> **Concept:** `ctx.scheduler.runAfter()`, `ctx.scheduler.runAt()`, `ctx.scheduler.cancel()`, and building a due date reminder system.

---

## Why This Matters

Background jobs are essential for any real app — sending emails, processing images, firing reminders. In a traditional stack, you reach for BullMQ + Redis, or a separate cron service, or an AWS Lambda triggered by SQS. Each option means another service to configure, monitor, and keep running.

Convex scheduled functions run in the same environment as your mutations and queries. You schedule them from within a mutation, they execute at the specified time, and they have full access to your database. No Redis, no SQS, no separate deployment — just `ctx.scheduler.runAfter()`.

## Step 1: Add the Notifications Table

**`convex/schema.ts`** (add `notifications` table):

Add this to your schema definition alongside the other tables:

```ts
  notifications: defineTable({
    userId: v.id("users"),
    issueId: v.id("issues"),
    type: v.union(
      v.literal("due_date_reminder"),
      v.literal("overdue"),
      v.literal("mentioned")
    ),
    message: v.string(),
    read: v.boolean(),
  })
    .index("by_user", ["userId"])
    .index("by_user_read", ["userId", "read"]),
```

## Step 2: Create Notification Functions

**`convex/notifications.ts`**

```ts
import { query, mutation, internalMutation } from "./_generated/server";
import { v } from "convex/values";

export const listForUser = query({
  args: {},
  handler: async (ctx) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) return [];

    const user = await ctx.db
      .query("users")
      .filter((q) => q.eq(q.field("tokenIdentifier"), identity.tokenIdentifier))
      .unique();

    if (!user) return [];

    return await ctx.db
      .query("notifications")
      .withIndex("by_user", (q) => q.eq("userId", user._id))
      .collect();
  },
});

export const markAsRead = mutation({
  args: {
    id: v.id("notifications"),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) throw new Error("Not authenticated");

    await ctx.db.patch(args.id, { read: true });
  },
});

// Internal mutation — can only be called from other Convex functions, not from the client
export const createReminder = internalMutation({
  args: {
    userId: v.id("users"),
    issueId: v.id("issues"),
    message: v.string(),
  },
  handler: async (ctx, args) => {
    // Verify the issue still exists and still has the same due date
    const issue = await ctx.db.get(args.issueId);
    if (!issue) return; // Issue was deleted — don't create notification

    await ctx.db.insert("notifications", {
      userId: args.userId,
      issueId: args.issueId,
      type: "due_date_reminder",
      message: args.message,
      read: false,
    });
  },
});
```

> **Note:** We use `internalMutation` for `createReminder` because it should only be called by the scheduler, not by clients. We'll cover internal functions in depth in Chapter 13.

## Step 3: Schedule Reminders When Due Dates Are Set

Update the issue `update` mutation to schedule a reminder when a due date is set:

**`convex/issues.ts`** (updated `update` mutation):

```ts
import { query, mutation } from "./_generated/server";
import { v } from "convex/values";
import { internal } from "./_generated/api";
import { issueStatusValidator, issuePriorityValidator } from "./schema";

// ... other functions ...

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

    // If a due date is being set, schedule a reminder
    if (args.dueDate !== undefined) {
      const issue = await ctx.db.get(id);
      if (!issue) throw new Error("Issue not found");

      const user = await ctx.db
        .query("users")
        .filter((q) =>
          q.eq(q.field("tokenIdentifier"), identity.tokenIdentifier)
        )
        .unique();

      if (user) {
        // Schedule reminder 24 hours before due date
        const reminderTime = args.dueDate - 24 * 60 * 60 * 1000;
        const now = Date.now();

        if (reminderTime > now) {
          // Schedule for the future
          await ctx.scheduler.runAt(
            reminderTime,
            internal.notifications.createReminder,
            {
              userId: issue.assignee ?? user._id,
              issueId: id,
              message: `Reminder: "${issue.title}" is due tomorrow`,
            }
          );
        }
      }
    }

    await ctx.db.patch(id, cleanUpdates);
  },
});
```

### The Scheduler API

Convex provides three scheduler methods:

| Method | Description | Example |
|--------|-------------|---------|
| `ctx.scheduler.runAfter(delayMs, fn, args)` | Run after a delay | `runAfter(60000, fn, args)` — run in 1 minute |
| `ctx.scheduler.runAt(timestamp, fn, args)` | Run at a specific time | `runAt(dueDate - 86400000, fn, args)` — run 24h before due date |
| `ctx.scheduler.cancel(scheduledId)` | Cancel a scheduled function | `cancel(savedScheduledId)` |

### Key Points

1. **`runAfter(delayMs, functionRef, args)`** — schedules a function to run after `delayMs` milliseconds from now. Great for "in 5 minutes" or "in 1 hour" patterns.

2. **`runAt(timestamp, functionRef, args)`** — schedules a function to run at an absolute Unix timestamp (milliseconds). Great for "at 9am tomorrow" or "24 hours before the due date."

3. **`cancel(scheduledId)`** — cancels a previously scheduled function. The `runAfter` and `runAt` methods return a `scheduledId` that you can store and use later for cancellation.

4. **Scheduled functions are durable** — they survive server restarts and deployments. Once scheduled, they will run even if you deploy new code (they run the latest version of the function).

5. **They run in the same context** — scheduled functions have full access to `ctx.db`, `ctx.storage`, etc. They're just regular mutations that run at a later time.

## Step 4: Build the Notification Bell

**`src/components/notification-bell.tsx`**

```tsx
"use client";

import { useQuery, useMutation } from "convex/react";
import { api } from "../../convex/_generated/api";
import { Button } from "@/components/ui/button";
import {
  DropdownMenu,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuTrigger,
} from "@/components/ui/dropdown-menu";

export function NotificationBell() {
  const notifications = useQuery(api.notifications.listForUser);
  const markAsRead = useMutation(api.notifications.markAsRead);

  const unreadCount =
    notifications?.filter((n) => !n.read).length ?? 0;

  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="ghost" size="sm" className="relative">
          Notifications
          {unreadCount > 0 && (
            <span className="absolute -top-1 -right-1 bg-red-500 text-white text-xs rounded-full h-5 w-5 flex items-center justify-center">
              {unreadCount}
            </span>
          )}
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end" className="w-80">
        {notifications === undefined ? (
          <DropdownMenuItem disabled>Loading...</DropdownMenuItem>
        ) : notifications.length === 0 ? (
          <DropdownMenuItem disabled>No notifications</DropdownMenuItem>
        ) : (
          notifications.map((notification) => (
            <DropdownMenuItem
              key={notification._id}
              onClick={() => {
                if (!notification.read) {
                  markAsRead({ id: notification._id });
                }
              }}
              className={notification.read ? "opacity-50" : "font-medium"}
            >
              <div>
                <p className="text-sm">{notification.message}</p>
                <p className="text-xs text-muted-foreground">
                  {new Date(notification._creationTime).toLocaleString()}
                </p>
              </div>
            </DropdownMenuItem>
          ))
        )}
      </DropdownMenuContent>
    </DropdownMenu>
  );
}
```

Add the `NotificationBell` to your app header alongside the `UserMenu`.

## Canceling Scheduled Functions

If a user changes the due date, you'd want to cancel the old reminder and schedule a new one. To do this, store the `scheduledId` returned by `runAt`:

```ts
// Store the scheduled function ID
const scheduledId = await ctx.scheduler.runAt(
  reminderTime,
  internal.notifications.createReminder,
  { userId, issueId, message }
);

// Save it so we can cancel later
await ctx.db.patch(issueId, {
  reminderScheduledId: scheduledId, // You'd add this field to the schema
});

// Later, when due date changes:
const issue = await ctx.db.get(issueId);
if (issue.reminderScheduledId) {
  await ctx.scheduler.cancel(issue.reminderScheduledId);
}
```

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/schema.ts` | Modified (added `notifications` table) |
| `convex/notifications.ts` | Created |
| `convex/issues.ts` | Modified (added scheduler calls) |
| `src/components/notification-bell.tsx` | Created |

## Checkpoint

You should see:
- Setting a due date on an issue creates a scheduled function
- The Convex dashboard → **Schedules** tab shows the pending scheduled function
- When the scheduled time arrives, a notification appears in the notification bell
- Notifications can be marked as read
- The notification count updates in real-time

For testing, you can set a due date just 2 minutes from now (instead of 24 hours) so the reminder fires quickly. Or use `ctx.scheduler.runAfter(10000, ...)` (10 seconds) for immediate testing.

---

**Next:** [Chapter 12: Cron Jobs](12-cron-jobs.md) — automated overdue issue detection.
