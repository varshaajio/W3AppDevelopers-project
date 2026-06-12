---
name: Service Pages Pattern
description: How service detail pages are structured and which slugs exist
---

## Pattern
All services use `/services/:id` route → `ServiceDetail.tsx` → `serviceData` record keyed by slug.

## Existing Slugs (as of June 2026)
- web-development
- app-development
- digital-marketing
- graphic-design
- corporate-training
- pos-software
- ecommerce-development
- software-development
- ai-agent-development
- wordpress-development
- saas-development

## To add a new service
Add a new entry to the `serviceData` record in `ServiceDetail.tsx`, then update Navbar.tsx services array and Footer.tsx services list.

**Why:** The route is generic — data-driven approach means no new page files needed.
