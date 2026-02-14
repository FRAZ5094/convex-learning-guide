# Chapter 1: Project Setup

> **Time:** ~10 minutes
>
> **Concept:** Convex project structure, the `convex/` directory, and the `npx convex dev` workflow.

---

## Why This Matters

With traditional backends, "project setup" means configuring a database, an ORM, API routes, environment variables, Docker for local dev, and maybe a migration tool. With Convex, you install one package, run one command, and you have a fully managed backend with a database, real-time subscriptions, and a dashboard — in under 5 minutes.

## Step 1: Create the Next.js App

```bash
npx create-next-app@latest project-tracker --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
cd project-tracker
```

## Step 2: Install Convex

```bash
npm install convex
```

This single package gives you:
- The Convex client library (React hooks, API client)
- The Convex CLI (`npx convex`)
- TypeScript code generation

## Step 3: Initialize Convex

```bash
npx convex dev
```

This command does several things the first time you run it:
1. Opens your browser to authenticate with your Convex account
2. Asks you to create a new project (name it `project-tracker`)
3. Creates a `convex/` directory in your project root
4. Generates a `.env.local` file with your `CONVEX_URL`
5. Starts watching for changes and syncing your functions to the cloud

> **Keep this running.** `npx convex dev` is your development server for the backend. It watches the `convex/` directory and hot-deploys changes. Open a second terminal for everything else.

## Step 4: Understand the Project Structure

After initialization, your project looks like this:

```
project-tracker/
├── convex/                    # ← Your backend lives here
│   ├── _generated/            # Auto-generated types & API (don't edit)
│   │   ├── api.d.ts
│   │   ├── dataModel.d.ts
│   │   └── server.d.ts
│   ├── tsconfig.json          # Convex-specific TS config
│   └── README.md
├── src/
│   └── app/                   # Next.js App Router
├── .env.local                 # Contains CONVEX_URL (auto-generated)
├── package.json
└── ...
```

The key insight: **the `convex/` directory is your entire backend**. Every file you put here becomes a deployed server-side function. The `_generated/` folder contains auto-generated TypeScript types that give you end-to-end type safety from database to React component.

## Step 5: Install shadcn/ui

We'll use shadcn/ui for polished UI components throughout the guide.

```bash
npx shadcn@latest init
```

Choose these options:
- Style: **Default**
- Base color: **Slate**
- CSS variables: **Yes**

Then install the components we'll use:

```bash
npx shadcn@latest add button card dialog input label select textarea badge tabs dropdown-menu avatar separator
```

## Step 6: Create the Convex Client Provider

Convex needs a client-side provider to manage the WebSocket connection and cache. Create this file:

**`src/components/convex-client-provider.tsx`**

```tsx
"use client";

import { ConvexProvider, ConvexReactClient } from "convex/react";
import { ReactNode } from "react";

const convex = new ConvexReactClient(process.env.NEXT_PUBLIC_CONVEX_URL!);

export function ConvexClientProvider({ children }: { children: ReactNode }) {
  return <ConvexProvider client={convex}>{children}</ConvexProvider>;
}
```

> **Note:** We use `ConvexProvider` (not `ConvexReactClient` directly) because we'll upgrade to `ConvexAuthProvider` in Chapter 5. Starting with the basic provider keeps things simple for now.

## Step 7: Wire Into the Root Layout

Update your root layout to wrap the app with the Convex provider:

**`src/app/layout.tsx`**

```tsx
import type { Metadata } from "next";
import { Inter } from "next/font/google";
import "./globals.css";
import { ConvexClientProvider } from "@/components/convex-client-provider";

const inter = Inter({ subsets: ["latin"] });

export const metadata: Metadata = {
  title: "Project Tracker",
  description: "A real-time collaborative project tracker built with Convex",
};

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body className={inter.className}>
        <ConvexClientProvider>{children}</ConvexClientProvider>
      </body>
    </html>
  );
}
```

## Step 8: Verify It Works

Create a simple test page to verify the Convex connection:

**`src/app/page.tsx`**

```tsx
"use client";

import { useQuery } from "convex/react";

export default function Home() {
  return (
    <main className="flex min-h-screen flex-col items-center justify-center p-24">
      <h1 className="text-4xl font-bold mb-4">Project Tracker</h1>
      <p className="text-muted-foreground">
        Convex is connected and ready to go.
      </p>
    </main>
  );
}
```

Start the Next.js dev server (in a second terminal — keep `npx convex dev` running):

```bash
npm run dev
```

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/` directory | Created by `npx convex dev` |
| `.env.local` | Created by `npx convex dev` |
| `src/components/convex-client-provider.tsx` | Created |
| `src/app/layout.tsx` | Modified |
| `src/app/page.tsx` | Modified |

## Checkpoint

You should see:
- `http://localhost:3000` shows "Project Tracker" heading
- No errors in the browser console
- `npx convex dev` terminal shows "Convex functions ready!" (or similar)
- The [Convex dashboard](https://dashboard.convex.dev) shows your `project-tracker` project with an empty database

If you see all of this, your Convex backend is connected and ready. Everything from here on is building features.

---

**Next:** [Chapter 2: Schema Design](02-schema-design.md) — defining your data model with type-safe validators.
