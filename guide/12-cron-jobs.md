# Chapter 12: Cron Jobs

> **Time:** ~10 minutes
>
> **Concept:** `cronJobs()`, `crons.interval()`, `crons.cron()`, and the `convex/crons.ts` file.

---

## Why This Matters

Scheduled functions (Chapter 11) are great for one-off delayed tasks: "run this in 5 minutes" or "run this at 3pm tomorrow." But some tasks need to run **repeatedly** — checking for overdue issues every 5 minutes, sending daily digest emails, cleaning up expired sessions.

In a traditional stack, you'd use `node-cron`, a systemd timer, AWS EventBridge, or a separate cron service. Convex has cron jobs built in — you define them in `convex/crons.ts`, and they run automatically in the cloud. No separate service, no infrastructure to manage.

## Step 1: Create the Cron Job

**`convex/crons.ts`**

```ts
import { cronJobs } from "convex/server";
import { internal } from "./_generated/api";

const crons = cronJobs();

// Check for overdue issues every 5 minutes
crons.interval(
  "check overdue issues",
  { minutes: 5 },
  internal.issues.checkOverdue
);

export default crons;
```

That's the entire file. The cron job definition is:
- **Name:** `"check overdue issues"` — a human-readable label shown in the dashboard
- **Interval:** `{ minutes: 5 }` — runs every 5 minutes
- **Function:** `internal.issues.checkOverdue` — the function to call on each tick

## Step 2: Create the Overdue Check Function

Add the `checkOverdue` internal mutation to `convex/issues.ts`:

```ts
import { query, mutation, internalMutation } from "./_generated/server";
import { v } from "convex/values";
import { internal } from "./_generated/api";
import { issueStatusValidator, issuePriorityValidator } from "./schema";

// ... existing functions ...

export const checkOverdue = internalMutation({
  args: {},
  handler: async (ctx) => {
    const now = Date.now();

    // Find all issues with a due date in the past that aren't done
    const allIssues = await ctx.db.query("issues").collect();

    const overdueIssues = allIssues.filter(
      (issue) =>
        issue.dueDate !== undefined &&
        issue.dueDate < now &&
        issue.status !== "done"
    );

    for (const issue of overdueIssues) {
      // Find who to notify (assignee, or the project creator as fallback)
      let userId = issue.assignee;

      if (!userId) {
        const project = await ctx.db.get(issue.projectId);
        if (project) {
          userId = project.createdBy;
        }
      }

      if (!userId) continue;

      // Check if we already sent an overdue notification for this issue
      const existingNotification = await ctx.db
        .query("notifications")
        .filter((q) =>
          q.and(
            q.eq(q.field("issueId"), issue._id),
            q.eq(q.field("type"), "overdue")
          )
        )
        .first();

      if (existingNotification) continue; // Already notified

      // Create the overdue notification
      await ctx.db.insert("notifications", {
        userId,
        issueId: issue._id,
        type: "overdue",
        message: `"${issue.title}" is overdue`,
        read: false,
      });
    }
  },
});
```

### Important: Idempotency

Notice that we check for existing notifications before creating a new one:

```ts
const existingNotification = await ctx.db
  .query("notifications")
  .filter((q) =>
    q.and(
      q.eq(q.field("issueId"), issue._id),
      q.eq(q.field("type"), "overdue")
    )
  )
  .first();

if (existingNotification) continue;
```

This is crucial for cron jobs. Since this function runs every 5 minutes, without this check, you'd create a new "overdue" notification every 5 minutes for the same issue. Cron handlers should always be **idempotent** — running them multiple times should produce the same result as running them once.

## Cron Schedule Options

Convex supports two scheduling methods:

### `crons.interval()`

Run at fixed intervals:

```ts
crons.interval("job name", { minutes: 5 }, fn);     // Every 5 minutes
crons.interval("job name", { hours: 1 }, fn);        // Every hour
crons.interval("job name", { seconds: 30 }, fn);     // Every 30 seconds
```

### `crons.cron()`

Run on a cron schedule (same syntax as Unix cron):

```ts
crons.cron("daily digest", "0 9 * * *", fn);         // Every day at 9am UTC
crons.cron("weekly cleanup", "0 0 * * 0", fn);       // Every Sunday at midnight UTC
crons.cron("hourly check", "0 * * * *", fn);         // Every hour on the hour
```

The cron syntax is: `minute hour day-of-month month day-of-week`.

## Differences from Scheduled Functions

| | Scheduled Functions | Cron Jobs |
|---|---|---|
| **When** | One-time, at a specific time or delay | Recurring, on a schedule |
| **How to create** | `ctx.scheduler.runAfter()` / `runAt()` in a mutation | `crons.interval()` / `crons.cron()` in `convex/crons.ts` |
| **Can cancel?** | Yes, with `ctx.scheduler.cancel()` | Remove from `crons.ts` and redeploy |
| **Arguments** | Passed when scheduling | None (the function takes `{}` args) |
| **Use case** | "Remind me in 24 hours" | "Check for overdue issues every 5 minutes" |

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/crons.ts` | Created |
| `convex/issues.ts` | Modified (added `checkOverdue` internal mutation) |

## Checkpoint

You should see:
- `npx convex dev` deploys the cron job without errors
- The Convex dashboard → **Schedules** tab shows "check overdue issues" with its next run time
- Setting an issue's due date to the past (or waiting for one to pass) triggers the overdue notification
- The notification appears in the notification bell component
- Each overdue issue only generates one notification (idempotency check works)

You can test this quickly by:
1. Creating an issue with a due date in the past
2. Waiting for the cron to fire (check the Schedules tab for the next run)
3. Checking the notification bell for the overdue alert

---

**Next:** [Chapter 13: Internal Functions + Activity Feed](13-internal-functions.md) — building an audit trail with internal functions.
