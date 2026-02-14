# Chapter 14: HTTP Actions

> **Time:** ~15 minutes
>
> **Concept:** `httpRouter()`, `httpAction()`, `convex/http.ts`, and building webhook endpoints for external integrations.

---

## Why This Matters

So far, all interaction with your Convex backend has been through the client SDK — `useQuery()`, `useMutation()`, and the WebSocket connection. But sometimes you need to accept requests from external services: a GitHub webhook when a PR is merged, a Stripe webhook for payments, a Slack bot command, or a health check from your monitoring system.

Convex HTTP actions give you standard HTTP endpoints. They handle regular HTTP requests (GET, POST, PUT, DELETE) and can read from the database, call mutations, and return custom responses. They're defined alongside your other functions in the `convex/` directory.

## Step 1: Expand the HTTP Router

We already created `convex/http.ts` in Chapter 5 for auth routes. Now let's add custom endpoints:

**`convex/http.ts`**

```ts
import { httpRouter } from "convex/server";
import { httpAction } from "./_generated/server";
import { auth } from "./auth";
import { api, internal } from "./_generated/api";

const http = httpRouter();

// Auth routes (from Chapter 5)
auth.addHttpRoutes(http);

// Health check endpoint
http.route({
  path: "/health",
  method: "GET",
  handler: httpAction(async () => {
    return new Response(
      JSON.stringify({
        status: "ok",
        timestamp: new Date().toISOString(),
      }),
      {
        status: 200,
        headers: { "Content-Type": "application/json" },
      }
    );
  }),
});

// Webhook endpoint: Create issues from external services
http.route({
  path: "/webhook/create-issue",
  method: "POST",
  handler: httpAction(async (ctx, request) => {
    // Verify webhook secret
    const webhookSecret = process.env.WEBHOOK_SECRET;
    const authHeader = request.headers.get("Authorization");

    if (webhookSecret && authHeader !== `Bearer ${webhookSecret}`) {
      return new Response(
        JSON.stringify({ error: "Unauthorized" }),
        {
          status: 401,
          headers: { "Content-Type": "application/json" },
        }
      );
    }

    // Parse the request body
    let body;
    try {
      body = await request.json();
    } catch {
      return new Response(
        JSON.stringify({ error: "Invalid JSON" }),
        {
          status: 400,
          headers: { "Content-Type": "application/json" },
        }
      );
    }

    // Validate required fields
    const { projectId, title, description, priority } = body;

    if (!projectId || !title) {
      return new Response(
        JSON.stringify({
          error: "Missing required fields: projectId, title",
        }),
        {
          status: 400,
          headers: { "Content-Type": "application/json" },
        }
      );
    }

    // Create the issue using an internal mutation
    try {
      const issueId = await ctx.runMutation(
        internal.issues.createFromWebhook,
        {
          projectId,
          title,
          description: description ?? "",
          priority: priority ?? "medium",
        }
      );

      return new Response(
        JSON.stringify({
          success: true,
          issueId,
        }),
        {
          status: 201,
          headers: { "Content-Type": "application/json" },
        }
      );
    } catch (error) {
      return new Response(
        JSON.stringify({
          error: "Failed to create issue",
          details: error instanceof Error ? error.message : "Unknown error",
        }),
        {
          status: 500,
          headers: { "Content-Type": "application/json" },
        }
      );
    }
  }),
});

export default http;
```

## Step 2: Add the Internal Mutation for Webhook Issue Creation

Add this to `convex/issues.ts`:

```ts
export const createFromWebhook = internalMutation({
  args: {
    projectId: v.id("projects"),
    title: v.string(),
    description: v.string(),
    priority: v.optional(issuePriorityValidator),
  },
  handler: async (ctx, args) => {
    // Verify the project exists
    const project = await ctx.db.get(args.projectId);
    if (!project) {
      throw new Error("Project not found");
    }

    const existingIssues = await ctx.db
      .query("issues")
      .withIndex("by_project_status", (q) =>
        q.eq("projectId", args.projectId).eq("status", "backlog")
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
      status: "backlog",
      priority: args.priority ?? "medium",
      orderIndex: maxOrder + 1,
    });

    // Log the activity
    await ctx.scheduler.runAfter(0, internal.activities.log, {
      projectId: args.projectId,
      issueId,
      userId: project.createdBy, // Attribute to project creator
      action: "created_issue",
      details: `created issue "${args.title}" via webhook`,
    });

    return issueId;
  },
});
```

We use an `internalMutation` here (not a regular `mutation`) because:
1. Webhooks don't have authenticated users — there's no `ctx.auth` identity
2. We verify the request using a webhook secret in the HTTP action instead
3. Internal mutations can't be called from the client, which is what we want

## Step 3: Understanding HTTP Actions

### The `httpAction` Context

HTTP actions have a different context from regular queries and mutations:

```ts
httpAction(async (ctx, request) => {
  // ctx.runQuery()    — run a query
  // ctx.runMutation() — run a mutation
  // ctx.runAction()   — run an action
  // ctx.storage       — access file storage

  // request — standard Web Request object
  // request.headers, request.json(), request.text(), etc.

  // Must return a Response object
  return new Response("OK", { status: 200 });
});
```

Key differences from regular mutations:
- **No `ctx.db` access** — you can't read/write the database directly. Use `ctx.runQuery()` and `ctx.runMutation()` instead.
- **No `ctx.auth`** — HTTP actions don't have the Convex auth context. You handle authentication yourself (API keys, webhook secrets, etc.).
- **Must return `Response`** — you construct standard Web API `Response` objects.
- **Receives `Request`** — the second argument is a standard Web API `Request` object.

### Routing

```ts
http.route({
  path: "/webhook/create-issue",  // URL path
  method: "POST",                 // HTTP method
  handler: httpAction(...),       // The handler
});
```

Routes are matched by path and method. You can have multiple routes with the same path but different methods.

The base URL for your HTTP endpoints is your Convex deployment URL:
```
https://<your-deployment>.convex.cloud/webhook/create-issue
```

You can find this URL in the Convex dashboard under Settings.

## Step 4: Test with curl

Find your deployment URL from the Convex dashboard (it's the same URL in your `.env.local`, minus the protocol change — use the one shown in the dashboard Settings page).

Test the health check:

```bash
curl https://your-deployment.convex.cloud/health
```

Expected response:
```json
{"status":"ok","timestamp":"2024-01-15T10:30:00.000Z"}
```

Test creating an issue via webhook:

```bash
curl -X POST https://your-deployment.convex.cloud/webhook/create-issue \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer your-webhook-secret" \
  -d '{
    "projectId": "your_project_id_here",
    "title": "Bug report from monitoring",
    "description": "Server response time exceeded threshold",
    "priority": "high"
  }'
```

Expected response:
```json
{"success":true,"issueId":"k57..."}
```

Now check your app — the new issue should appear on the Kanban board in the "Backlog" column, and the activity feed should show "created issue via webhook."

## Step 5: Set the Webhook Secret

Set the environment variable in the Convex dashboard:

1. Go to the [Convex dashboard](https://dashboard.convex.dev)
2. Select your project → Settings → Environment Variables
3. Add `WEBHOOK_SECRET` with a secure random value

Or via the CLI:

```bash
npx convex env set WEBHOOK_SECRET "your-secret-value-here"
```

## When to Use HTTP Actions vs Regular Mutations

| Use Case | Choose |
|----------|--------|
| Client app interaction | Regular mutations + `useMutation()` |
| Webhook from external service | HTTP action |
| Public API endpoint | HTTP action |
| Health check / status page | HTTP action |
| File download endpoint | HTTP action + `ctx.storage` |
| Anything needing custom HTTP headers | HTTP action |

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/http.ts` | Modified (added health check and webhook routes) |
| `convex/issues.ts` | Modified (added `createFromWebhook` internal mutation) |

## Checkpoint

You should see:
- `curl` to `/health` returns a JSON response with `"status": "ok"`
- `curl` POST to `/webhook/create-issue` creates an issue that appears in the app in real-time
- Unauthorized requests (wrong/missing bearer token) get a 401 response
- Invalid JSON gets a 400 response
- The created issue appears on the Kanban board and in the activity feed

---

**Next:** [Chapter 15: What's Next](15-whats-next.md) — deploying to production and exploring advanced features.
