# Learn Convex by Building a Real-Time Project Tracker

A hands-on guide for experienced React/Next.js/TypeScript developers who want to learn [Convex](https://convex.dev) by building something real — a collaborative project tracker (think mini-Linear) with real-time sync, full-text search, file attachments, scheduled jobs, and more.

## Why This Guide?

If you've ever wired together **Next.js + Prisma + tRPC + Pusher + S3 + BullMQ** and thought "there has to be a better way," this guide is for you. Convex replaces all of those with a single, coherent backend that gives you:

- **Real-time by default** — every query is a live subscription
- **ACID transactions** — no race conditions, no distributed locks
- **Built-in file storage** — no S3 configuration
- **Scheduled functions** — no Redis/BullMQ
- **Full-text search** — no Elasticsearch
- **End-to-end type safety** — from database to React component

## What We're Building

A real-time collaborative project tracker with:

- Kanban board with drag-and-drop (optimistic updates)
- Paginated list view with full-text search
- File attachments on comments
- Due date reminders via scheduled functions
- Overdue issue detection via cron jobs
- Activity feed powered by internal functions
- Webhook endpoint for external integrations

## Prerequisites

- **Node.js 18+**
- **React / Next.js experience** (App Router basics)
- **TypeScript** (comfortable with generics and type inference)
- **A free Convex account** — sign up at [convex.dev](https://convex.dev)

No prior Convex experience required. That's the whole point.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js (App Router) + React |
| Styling | Tailwind CSS + shadcn/ui |
| Backend | Convex |
| Auth | Convex Auth (Password provider) |
| Drag & Drop | @hello-pangea/dnd |

## Table of Contents

### Foundation (~70 min)

| # | Chapter | Concept | Time |
|---|---------|---------|------|
| 00 | [Introduction](guide/00-introduction.md) | Why Convex, what we're building | ~5 min |
| 01 | [Project Setup](guide/01-project-setup.md) | Convex project structure, `convex/` directory | ~10 min |
| 02 | [Schema Design](guide/02-schema-design.md) | `schema.ts`, validators, type safety | ~15 min |
| 03 | [Queries + Real-Time](guide/03-queries-realtime.md) | `query()`, `useQuery()`, live subscriptions | ~20 min |
| 04 | [Mutations](guide/04-mutations.md) | `mutation()`, `useMutation()`, ACID transactions | ~20 min |

### Auth + UX (~50 min)

| # | Chapter | Concept | Time |
|---|---------|---------|------|
| 05 | [Authentication](guide/05-authentication.md) | Convex Auth, auth guards | ~25 min |
| 06 | [Optimistic Updates](guide/06-optimistic-updates.md) | Kanban board, drag-and-drop | ~25 min |

### Data Access Patterns (~50 min)

| # | Chapter | Concept | Time |
|---|---------|---------|------|
| 07 | [Database Indexes](guide/07-database-indexes.md) | `.index()`, `.withIndex()` | ~15 min |
| 08 | [Pagination](guide/08-pagination.md) | `.paginate()`, `usePaginatedQuery()` | ~20 min |
| 09 | [Full-Text Search](guide/09-full-text-search.md) | `.searchIndex()`, `.withSearchIndex()` | ~15 min |

### Rich Features (~45 min)

| # | Chapter | Concept | Time |
|---|---------|---------|------|
| 10 | [File Storage + Comments](guide/10-file-storage.md) | Upload URLs, `v.id("_storage")` | ~20 min |
| 11 | [Scheduled Functions](guide/11-scheduled-functions.md) | `ctx.scheduler.runAfter()` | ~15 min |
| 12 | [Cron Jobs](guide/12-cron-jobs.md) | `cronJobs()`, `crons.interval()` | ~10 min |

### Advanced (~40 min)

| # | Chapter | Concept | Time |
|---|---------|---------|------|
| 13 | [Internal Functions](guide/13-internal-functions.md) | `internalMutation`, activity feed | ~20 min |
| 14 | [HTTP Actions](guide/14-http-actions.md) | `httpRouter()`, webhook endpoint | ~15 min |
| 15 | [What's Next](guide/15-whats-next.md) | Deployment, further reading | ~5 min |

### Reference

- [Complete Schema](reference/schema-complete.md) — Final schema with all tables, indexes, and search indexes
- [Convex Cheatsheet](reference/convex-cheatsheet.md) — Quick reference for function types, hooks, and patterns

**Total estimated time: ~4.25 hours**

## How to Use This Guide

1. **Read sequentially** — each chapter builds on the previous one
2. **Code along** — every chapter has copy-paste ready code and a checkpoint
3. **Open two browser windows** — you'll want to see real-time sync in action
4. **Check the dashboard** — the Convex dashboard at [dashboard.convex.dev](https://dashboard.convex.dev) is your best friend for debugging

## Getting Started

Head to [Chapter 00: Introduction](guide/00-introduction.md) to begin.
