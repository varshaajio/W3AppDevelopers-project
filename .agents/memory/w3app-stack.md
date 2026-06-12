---
name: W3AppDevelopers CMS Stack
description: Tech stack, key conventions, and environment setup for the W3AppDevelopers CMS monorepo
---

## Stack
- Frontend: React 19 + Vite + Wouter (routing) + Tailwind CSS
- Backend: Express + Drizzle ORM + PostgreSQL
- Monorepo: pnpm workspace
- Primary color: `#FF6028` (orange) — do NOT change

## Key Conventions
- Frontend env vars use `VITE_` prefix
- Backend env vars: `SMTP_*`, `ADMIN_EMAIL`, `PRIMARY_EMAIL`, `SECONDARY_EMAIL`
- Generated files in `lib/api-zod/src/generated/` and `lib/api-client-react/src/generated/` — safe to edit manually

## DB Tables (all exist and migrated)
contacts, blogs, leads, clients, projects, quotes, activityLogs

**Why:** Prevents re-discovering the stack on every session.
