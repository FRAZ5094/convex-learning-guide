# Chapter 15: What's Next

> **Time:** ~5 minutes
>
> **Concept:** Deploying to production, features we didn't cover, and ideas for extending the project.

---

## What You've Built

Over the course of this guide, you've built a real-time collaborative project tracker with:

| Feature | Convex Concept |
|---------|---------------|
| Real-time project and issue lists | `query()`, `useQuery()` |
| CRUD with ACID transactions | `mutation()`, `useMutation()` |
| Email/password authentication | `@convex-dev/auth`, `ctx.auth` |
| Instant Kanban drag-and-drop | `.withOptimisticUpdate()` |
| Efficient data access | `.index()`, `.withIndex()` |
| Paginated list view | `.paginate()`, `usePaginatedQuery()` |
| Search-as-you-type | `.searchIndex()`, `.withSearchIndex()` |
| File attachments on comments | `ctx.storage`, `v.id("_storage")` |
| Due date reminders | `ctx.scheduler.runAfter()`, `ctx.scheduler.runAt()` |
| Overdue issue detection | `cronJobs()`, `crons.interval()` |
| Activity feed audit trail | `internalMutation`, `internal` API |
| Webhook endpoint | `httpRouter()`, `httpAction()` |

All of this with **zero infrastructure management** — no database server, no WebSocket server, no S3 buckets, no Redis, no Elasticsearch, no cron service.

## Deploying to Production

### Step 1: Deploy the Convex Backend

```bash
npx convex deploy
```

This deploys your functions to Convex's production environment. Your dev deployment and production deployment are separate — different databases, different URLs.

### Step 2: Deploy the Frontend

With Vercel:

```bash
npm i -g vercel
vercel
```

Set the environment variable in Vercel:
- `NEXT_PUBLIC_CONVEX_URL` → your **production** Convex URL (shown after `npx convex deploy`)

Or connect your GitHub repo to Vercel for automatic deployments.

### Step 3: Set Production Environment Variables

```bash
npx convex env set WEBHOOK_SECRET "production-secret" --prod
```

The `--prod` flag targets your production deployment.

## Features Not Covered

This guide focused on core Convex concepts. Here's what we didn't cover but you might want to explore:

### Actions

`action()` functions can call external APIs, use Node.js libraries, and interact with third-party services. Unlike mutations, actions can have side effects (sending emails, calling APIs) but don't have direct database access — they use `ctx.runMutation()` and `ctx.runQuery()` instead.

```ts
import { action } from "./_generated/server";

export const sendEmail = action({
  args: { to: v.string(), subject: v.string(), body: v.string() },
  handler: async (ctx, args) => {
    // Call Resend, SendGrid, etc.
    await fetch("https://api.resend.com/emails", { ... });
  },
});
```

### Vector Search

Convex supports vector search for AI-powered similarity queries:

```ts
// In schema:
.vectorIndex("by_embedding", {
  vectorField: "embedding",
  dimensions: 1536,
  filterFields: ["projectId"],
})

// In a query:
const results = await ctx.db
  .query("issues")
  .withVectorIndex("by_embedding", {
    vector: embeddingVector,
    limit: 10,
  })
  .collect();
```

### Components

Convex Components are reusable backend modules you can install from npm:
- `@convex-dev/rate-limiter` — rate limiting for functions
- `@convex-dev/aggregate` — efficient aggregations (count, sum, avg)
- `@convex-dev/migrations` — data migrations
- And more on the [Convex Component Directory](https://convex.dev/components)

### Row-Level Security

For fine-grained access control beyond auth guards:

```ts
import { Rules } from "convex/server";

const rules: Rules = {
  issues: {
    read: async (ctx, doc) => {
      // Only allow reading issues in projects the user has access to
      return isProjectMember(ctx, doc.projectId);
    },
    write: async (ctx, doc) => {
      return isProjectMember(ctx, doc.projectId);
    },
  },
};
```

## Challenge Ideas

Want to keep building? Here are some features that would deepen your Convex knowledge:

### 1. Real-Time Presence
Show which users are currently viewing a project. Use a `presence` table with short TTLs and a cron job to clean up stale entries.

### 2. Labels and Tags
Add a `labels` table and a many-to-many relationship with issues. This is a good exercise in schema design with Convex (hint: use a junction table or an array field).

### 3. Email Notifications
Use Convex actions to send emails via Resend when someone is assigned to an issue or mentioned in a comment.

### 4. Issue History
Track every field change on an issue (not just status changes). Store diffs in a `history` table and build a timeline view.

### 5. Team Workspaces
Add multi-tenancy — users belong to teams, projects belong to teams, and data is scoped accordingly.

### 6. AI Issue Summarization
Use vector search and an LLM to summarize project progress, find duplicate issues, or suggest assignees based on past work.

## Resources

- **[Convex Documentation](https://docs.convex.dev)** — comprehensive API reference and guides
- **[Convex Discord](https://convex.dev/community)** — active community for questions and discussions
- **[Convex Stack](https://stack.convex.dev)** — blog with patterns, tutorials, and best practices
- **[Convex GitHub](https://github.com/get-convex)** — open-source examples and components
- **[Convex Dashboard](https://dashboard.convex.dev)** — your project dashboard, logs, and data explorer

## Final Thoughts

The biggest shift when learning Convex isn't technical — it's mental. After years of "how do I make this real-time?" and "how do I keep the cache in sync?" and "how do I schedule this job?", it takes time to internalize that these problems are just... solved.

Write a query. It's real-time. Write a mutation. It's transactional. Schedule a function. It runs. Upload a file. It's stored.

The infrastructure disappears, and you're left with just the product you're building.

---

**Congratulations!** You've completed the Convex Learning Guide. Go build something great.
