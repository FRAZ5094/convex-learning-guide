# Chapter 0: Introduction

> **Reading time:** ~5 minutes
>
> **Concept:** Why Convex exists and what makes it different from the traditional backend stack.

---

## The Problem with the Traditional Stack

You know this stack. You've built it. Maybe you're maintaining it right now:

```
Next.js → tRPC → Prisma → PostgreSQL   (queries + mutations)
       → Pusher / Socket.io             (real-time)
       → AWS S3                          (file uploads)
       → BullMQ + Redis                  (background jobs)
       → Elasticsearch                   (search)
       → NextAuth                        (authentication)
```

Six services. Six sets of credentials. Six failure modes. And every time you need real-time updates, you're writing the same dance: mutate the database, then broadcast the change through a separate channel, then hope the client state stays in sync.

It works. But it's exhausting.

## What Convex Replaces

Convex is a single backend platform that replaces all of the above:

| Traditional Stack | Convex Equivalent |
|---|---|
| Prisma + PostgreSQL | `schema.ts` + `query()` / `mutation()` |
| tRPC | Auto-generated typed API from your functions |
| Pusher / Socket.io | Every `useQuery()` is a live subscription — built in |
| AWS S3 | `ctx.storage` — built-in file storage |
| BullMQ + Redis | `ctx.scheduler.runAfter()` — scheduled functions |
| Elasticsearch | `.searchIndex()` — built-in full-text search |
| NextAuth | `@convex-dev/auth` — auth that lives with your data |

One platform. One set of types. One deployment.

## Why Real-Time Changes Everything

Here's the thing that clicks once you use Convex: **every query is a live subscription**.

In a traditional stack, when User A creates an issue, User B doesn't see it until they refresh. To fix that, you need WebSockets, event broadcasting, cache invalidation — a whole layer of infrastructure.

In Convex, you write this:

```tsx
const issues = useQuery(api.issues.listByProject, { projectId });
```

That's it. When anyone — User A, User B, a cron job, a webhook — modifies the data that this query depends on, every client subscribed to it re-renders automatically. No WebSocket setup. No cache invalidation. No "did I forget to broadcast this event?"

## What We're Building

We're building a **real-time collaborative project tracker** — think a simplified Linear or Jira. By the end of this guide, you'll have:

- **Real-time Kanban board** — drag issues between columns, changes sync instantly across all connected clients
- **Paginated list view** — with full-text search across issue titles
- **File attachments** — upload files to comments using Convex's built-in storage
- **Due date reminders** — scheduled functions that fire notifications before deadlines
- **Overdue detection** — cron jobs that scan for overdue issues
- **Activity feed** — powered by internal functions that log every action
- **Webhook endpoint** — create issues from external services via HTTP

Each of these features would require a separate service in a traditional stack. In Convex, they're all built-in.

## How This Guide Works

Each chapter introduces **one Convex concept** while building towards the complete app. The schema evolves incrementally — we start simple and add complexity as we learn new features.

The chapters are designed to be read in order. Each one includes:

- A **concept banner** explaining what you'll learn
- A **"Why This Matters"** section connecting to real-world pain points
- **Complete, copy-paste ready code** — no fragments
- A **checkpoint** describing what you should see working

## Prerequisites

Before starting, make sure you have:

- **Node.js 18+** installed
- **Experience with React and Next.js** (App Router basics)
- **TypeScript comfort** (you don't need to be an expert, but you should know generics)
- **A free Convex account** — sign up at [convex.dev](https://convex.dev)

No backend experience required beyond what you'd get from Next.js API routes. Convex handles the infrastructure — you just write TypeScript functions.

## A Note on Schema Evolution

One design choice worth calling out: the schema in this guide **evolves across chapters**. In Chapter 2, user fields are simple strings. In Chapter 5, they become proper user ID references when we add authentication.

This is intentional. Real projects evolve their schemas over time, and Convex makes this painless. Don't worry about getting the schema "perfect" in Chapter 2 — it's meant to change.

---

**Ready?** Let's set up the project in [Chapter 1: Project Setup](01-project-setup.md).
