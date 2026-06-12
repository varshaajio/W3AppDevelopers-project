---
name: Blog Seeding
description: How static blogs are seeded into the database on API server startup
---

## Mechanism
`artifacts/api-server/src/lib/seedBlogs.ts` seeds 4 static blogs on startup.
Called from `index.ts` in the `app.listen` callback.

## Behavior
- Only runs if `blogsTable` is empty (count === 0)
- Inserts 4 blogs: web-programming, application-innovation, digital-advertising, digital-graphics
- All seeded with `status: "published"` so they appear in admin stats

## Why
Static blogs are shown on the public site from `staticBlogs.ts` (TypeScript data file), but the admin dashboard queries the DB. Seeding bridges this gap.

**How to apply:** If new static blogs are added to `staticBlogs.ts`, also add them to the `staticBlogsData` array in `seedBlogs.ts`. The seed is idempotent only on empty table — use upsert if re-seeding is needed.
