# Chapter 10: File Storage + Comments

> **Time:** ~20 minutes
>
> **Concept:** Convex file storage — `ctx.storage.generateUploadUrl()`, `ctx.storage.getUrl()`, `v.id("_storage")`, and building a comment system with file attachments.

---

## Why This Matters

File uploads in a traditional stack require:
1. **An S3 bucket** (or equivalent) with proper CORS configuration
2. **Pre-signed URL generation** on your backend
3. **A separate API endpoint** to receive upload confirmations
4. **URL storage** in your database (hoping S3 and your DB stay in sync)
5. **Cleanup logic** for orphaned files

Convex has built-in file storage. Files are stored alongside your data, in the same system, with the same consistency guarantees. No S3, no CORS, no orphaned files. You generate an upload URL, POST the file to it, get a storage ID, and reference it in your documents — all within the Convex transaction model.

## Step 1: Add the Comments Table

Update the schema with a `comments` table:

**`convex/schema.ts`** (add `comments` table):

```ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";
import { authTables } from "@convex-dev/auth/server";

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
  ...authTables,

  projects: defineTable({
    name: v.string(),
    description: v.string(),
    createdBy: v.id("users"),
  }),

  issues: defineTable({
    projectId: v.id("projects"),
    title: v.string(),
    description: v.string(),
    status: issueStatusValidator,
    priority: issuePriorityValidator,
    assignee: v.optional(v.id("users")),
    dueDate: v.optional(v.number()),
    orderIndex: v.number(),
  })
    .index("by_project", ["projectId"])
    .index("by_project_status", ["projectId", "status"])
    .index("by_assignee", ["assignee"])
    .index("by_project_assignee", ["projectId", "assignee"])
    .searchIndex("search_title", {
      searchField: "title",
      filterFields: ["projectId", "status"],
    }),

  comments: defineTable({
    issueId: v.id("issues"),
    authorId: v.id("users"),
    body: v.string(),
    attachmentId: v.optional(v.id("_storage")),
  })
    .index("by_issue", ["issueId"]),
});
```

Key things to notice:
- `attachmentId: v.optional(v.id("_storage"))` — the `_storage` table is a built-in Convex table for stored files. This ID is a reference to an uploaded file.
- The `by_issue` index lets us efficiently query comments for a specific issue.

## Step 2: Create Comment Functions

**`convex/comments.ts`**

```ts
import { query, mutation } from "./_generated/server";
import { v } from "convex/values";

export const listByIssue = query({
  args: {
    issueId: v.id("issues"),
  },
  handler: async (ctx, args) => {
    const comments = await ctx.db
      .query("comments")
      .withIndex("by_issue", (q) => q.eq("issueId", args.issueId))
      .collect();

    // Enrich comments with author names and attachment URLs
    return await Promise.all(
      comments.map(async (comment) => {
        const author = await ctx.db.get(comment.authorId);
        const attachmentUrl = comment.attachmentId
          ? await ctx.storage.getUrl(comment.attachmentId)
          : null;

        return {
          ...comment,
          authorName: author?.name ?? author?.email ?? "Unknown",
          attachmentUrl,
        };
      })
    );
  },
});

export const create = mutation({
  args: {
    issueId: v.id("issues"),
    body: v.string(),
    attachmentId: v.optional(v.id("_storage")),
  },
  handler: async (ctx, args) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Not authenticated");
    }

    const user = await ctx.db
      .query("users")
      .filter((q) => q.eq(q.field("tokenIdentifier"), identity.tokenIdentifier))
      .unique();

    if (!user) {
      throw new Error("User not found");
    }

    return await ctx.db.insert("comments", {
      issueId: args.issueId,
      authorId: user._id,
      body: args.body,
      attachmentId: args.attachmentId,
    });
  },
});

export const generateUploadUrl = mutation({
  args: {},
  handler: async (ctx) => {
    const identity = await ctx.auth.getUserIdentity();
    if (!identity) {
      throw new Error("Not authenticated");
    }

    return await ctx.storage.generateUploadUrl();
  },
});
```

### The File Upload Flow

The upload process has three steps:

1. **Generate upload URL** — `ctx.storage.generateUploadUrl()` returns a temporary URL that accepts file uploads
2. **Upload the file** — the client POSTs the file directly to this URL (Convex stores it)
3. **Save the reference** — the POST response includes a `storageId` that you save in your document

This is similar to pre-signed S3 URLs, but simpler — no CORS configuration, no bucket policies, no expiration management.

### Retrieving Files

To get a file's URL for rendering:
```ts
const url = await ctx.storage.getUrl(storageId);
```

This returns a temporary URL that can be used in `<img>` tags, download links, etc.

## Step 3: Build the Comment UI

### Issue Detail Panel

**`src/components/issue-detail.tsx`**

```tsx
"use client";

import { useState, useRef } from "react";
import { useQuery, useMutation } from "convex/react";
import { api } from "../../convex/_generated/api";
import { Id } from "../../convex/_generated/dataModel";
import { Button } from "@/components/ui/button";
import { Textarea } from "@/components/ui/textarea";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Separator } from "@/components/ui/separator";

export function IssueDetail({
  issueId,
  onClose,
}: {
  issueId: Id<"issues">;
  onClose: () => void;
}) {
  const [commentBody, setCommentBody] = useState("");
  const [selectedFile, setSelectedFile] = useState<File | null>(null);
  const [isUploading, setIsUploading] = useState(false);
  const fileInputRef = useRef<HTMLInputElement>(null);

  const comments = useQuery(api.comments.listByIssue, { issueId });
  const createComment = useMutation(api.comments.create);
  const generateUploadUrl = useMutation(api.comments.generateUploadUrl);

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!commentBody.trim() && !selectedFile) return;

    setIsUploading(true);

    try {
      let attachmentId: Id<"_storage"> | undefined;

      // Step 1 & 2: If there's a file, upload it
      if (selectedFile) {
        // Get the upload URL from Convex
        const uploadUrl = await generateUploadUrl();

        // POST the file to the upload URL
        const result = await fetch(uploadUrl, {
          method: "POST",
          headers: { "Content-Type": selectedFile.type },
          body: selectedFile,
        });

        const { storageId } = await result.json();
        attachmentId = storageId;
      }

      // Step 3: Save the comment with the storage reference
      await createComment({
        issueId,
        body: commentBody,
        attachmentId,
      });

      setCommentBody("");
      setSelectedFile(null);
      if (fileInputRef.current) {
        fileInputRef.current.value = "";
      }
    } finally {
      setIsUploading(false);
    }
  };

  return (
    <Card>
      <CardHeader className="flex flex-row items-center justify-between">
        <CardTitle className="text-lg">Comments</CardTitle>
        <Button variant="ghost" size="sm" onClick={onClose}>
          Close
        </Button>
      </CardHeader>
      <CardContent>
        {/* Comment list */}
        <div className="space-y-4 mb-6 max-h-96 overflow-y-auto">
          {comments === undefined ? (
            <p className="text-sm text-muted-foreground">Loading comments...</p>
          ) : comments.length === 0 ? (
            <p className="text-sm text-muted-foreground">
              No comments yet. Be the first!
            </p>
          ) : (
            comments.map((comment) => (
              <div key={comment._id} className="space-y-1">
                <div className="flex items-center gap-2">
                  <span className="text-sm font-medium">
                    {comment.authorName}
                  </span>
                  <span className="text-xs text-muted-foreground">
                    {new Date(comment._creationTime).toLocaleDateString()}
                  </span>
                </div>
                <p className="text-sm">{comment.body}</p>
                {comment.attachmentUrl && (
                  <div className="mt-2">
                    {comment.attachmentUrl.match(/\.(jpg|jpeg|png|gif|webp)/) ? (
                      <img
                        src={comment.attachmentUrl}
                        alt="Attachment"
                        className="max-w-xs rounded border"
                      />
                    ) : (
                      <a
                        href={comment.attachmentUrl}
                        target="_blank"
                        rel="noopener noreferrer"
                        className="text-sm text-primary hover:underline"
                      >
                        Download attachment
                      </a>
                    )}
                  </div>
                )}
                <Separator className="mt-3" />
              </div>
            ))
          )}
        </div>

        {/* Comment form */}
        <form onSubmit={handleSubmit} className="space-y-3">
          <Textarea
            placeholder="Add a comment..."
            value={commentBody}
            onChange={(e) => setCommentBody(e.target.value)}
            rows={3}
          />
          <div className="flex items-center justify-between">
            <div>
              <input
                ref={fileInputRef}
                type="file"
                onChange={(e) => setSelectedFile(e.target.files?.[0] ?? null)}
                className="text-sm"
              />
              {selectedFile && (
                <p className="text-xs text-muted-foreground mt-1">
                  {selectedFile.name} ({(selectedFile.size / 1024).toFixed(1)} KB)
                </p>
              )}
            </div>
            <Button type="submit" disabled={isUploading}>
              {isUploading ? "Uploading..." : "Comment"}
            </Button>
          </div>
        </form>
      </CardContent>
    </Card>
  );
}
```

### The Upload Flow in Detail

Here's what happens step by step when a user submits a comment with a file:

```tsx
// 1. Generate a temporary upload URL (Convex mutation)
const uploadUrl = await generateUploadUrl();
// uploadUrl = "https://your-deployment.convex.cloud/api/storage/upload?token=..."

// 2. POST the file directly to Convex storage (plain fetch)
const result = await fetch(uploadUrl, {
  method: "POST",
  headers: { "Content-Type": selectedFile.type },
  body: selectedFile,
});
const { storageId } = await result.json();
// storageId = "kg2d9a..." (a v.id("_storage") reference)

// 3. Save the storage ID in your document (Convex mutation)
await createComment({
  issueId,
  body: commentBody,
  attachmentId: storageId,
});
```

The file is stored in Convex's built-in storage. To retrieve it later:

```ts
// In a query or mutation:
const url = await ctx.storage.getUrl(attachmentId);
// url = "https://your-deployment.convex.cloud/api/storage/..."
```

## Step 4: Wire Into the Issue Cards

You'll want to add a way to open the issue detail panel. One approach is to add a click handler to issue cards in the Kanban board or list view. For simplicity, here's a standalone approach:

Add to the Kanban board's `IssueCard` component a click handler that sets a selected issue state, and render the `IssueDetail` component when an issue is selected. The exact integration depends on your preferred UI pattern (modal, sidebar, inline panel).

## Storage Limits and Best Practices

- **File size:** Convex supports files up to 20MB per upload
- **Content types:** Any content type is supported
- **Cleanup:** Files referenced by `v.id("_storage")` are not automatically deleted when the referencing document is deleted. If you delete a comment with an attachment, you should also call `ctx.storage.delete(attachmentId)` to clean up the file.
- **Security:** Upload URLs are temporary and expire after a short period. They're safe to use from the client.

## Files Created / Modified

| File | Action |
|------|--------|
| `convex/schema.ts` | Modified (added `comments` table) |
| `convex/comments.ts` | Created |
| `src/components/issue-detail.tsx` | Created |

## Checkpoint

You should see:
- Comments can be added to issues
- File attachments can be uploaded with comments
- Image attachments render inline; other files show as download links
- Comments appear in real-time for other connected users
- The Convex dashboard shows entries in the `_storage` table for uploaded files

---

**Next:** [Chapter 11: Scheduled Functions](11-scheduled-functions.md) — scheduling due date reminders.
