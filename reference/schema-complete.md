# Complete Schema Reference

This is the final schema after all 15 chapters. It includes all 6 application tables (plus the auth tables), all indexes, and the search index.

## `convex/schema.ts`

```ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";
import { authTables } from "@convex-dev/auth/server";

// Reusable validators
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
  // Auth tables (users, authAccounts, authSessions, authRefreshTokens)
  ...authTables,

  // Projects — top-level containers for issues
  projects: defineTable({
    name: v.string(),
    description: v.string(),
    createdBy: v.id("users"),
  }),

  // Issues — the core work items
  issues: defineTable({
    projectId: v.id("projects"),
    title: v.string(),
    description: v.string(),
    status: issueStatusValidator,
    priority: issuePriorityValidator,
    assignee: v.optional(v.id("users")),
    dueDate: v.optional(v.number()),    // Unix timestamp (ms)
    orderIndex: v.number(),              // Position within status column
  })
    // Database indexes (Ch 07)
    .index("by_project", ["projectId"])
    .index("by_project_status", ["projectId", "status"])
    .index("by_assignee", ["assignee"])
    .index("by_project_assignee", ["projectId", "assignee"])
    // Full-text search index (Ch 09)
    .searchIndex("search_title", {
      searchField: "title",
      filterFields: ["projectId", "status"],
    }),

  // Comments — threaded on issues, with optional file attachments (Ch 10)
  comments: defineTable({
    issueId: v.id("issues"),
    authorId: v.id("users"),
    body: v.string(),
    attachmentId: v.optional(v.id("_storage")),
  })
    .index("by_issue", ["issueId"]),

  // Notifications — due date reminders, overdue alerts, mentions (Ch 11-12)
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

  // Activities — audit trail for all actions (Ch 13)
  activities: defineTable({
    projectId: v.id("projects"),
    issueId: v.optional(v.id("issues")),
    userId: v.id("users"),
    action: v.string(),
    details: v.string(),
  })
    .index("by_project", ["projectId"]),
});
```

## Table Summary

| Table | Fields | Indexes | Introduced |
|-------|--------|---------|------------|
| `projects` | name, description, createdBy | — | Ch 02 |
| `issues` | projectId, title, description, status, priority, assignee, dueDate, orderIndex | by_project, by_project_status, by_assignee, by_project_assignee, search_title | Ch 02 |
| `comments` | issueId, authorId, body, attachmentId | by_issue | Ch 10 |
| `notifications` | userId, issueId, type, message, read | by_user, by_user_read | Ch 11 |
| `activities` | projectId, issueId, userId, action, details | by_project | Ch 13 |
| `users` | (from authTables) | (from authTables) | Ch 05 |

## Schema Evolution Timeline

| Chapter | Change |
|---------|--------|
| Ch 02 | Initial `projects` and `issues` tables with `createdBy: v.string()` |
| Ch 05 | Added `authTables`, changed `createdBy` to `v.id("users")`, `assignee` to `v.optional(v.id("users"))` |
| Ch 07 | Added 4 database indexes to `issues` |
| Ch 09 | Added `search_title` search index to `issues` |
| Ch 10 | Added `comments` table with `by_issue` index |
| Ch 11 | Added `notifications` table with `by_user` and `by_user_read` indexes |
| Ch 13 | Added `activities` table with `by_project` index |
