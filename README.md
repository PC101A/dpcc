# DPCC – Digital Project Control Centre

A lightweight, single-user dashboard for tracking digital projects from planning to launch.

- **Front end:** `index.html` (single page, no build step) – hosted on IONOS Deploy Now from this repo.
- **Database & sign-in:** Supabase project **REACH**, tables prefixed `pc_` (owner-only row-level security).
- **Phase 1:** Control Centre, projects, stages, task board, milestones, notes, activity log / change history, archive & restore.
- **Next:** Phase 2 – alerts, dependencies, blockers, templates, reports, CSV/PDF export, search & filters.
