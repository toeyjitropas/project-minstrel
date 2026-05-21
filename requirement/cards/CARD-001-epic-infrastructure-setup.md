---
id: CARD-001
title: "Epic: Infrastructure & Project Setup"
type: Epic
priority: High
status: Backlog
epic: none
estimate: 8
---

## Description

Set up the foundational project structure: scaffold the React frontend and Express backend, configure Supabase (DB schema + Auth), and establish local development workflow. Everything else depends on this.

## Acceptance Criteria

- [ ] AC1 — Frontend (React + Vite) runs on `localhost:5173` with `npm run dev`
- [ ] AC2 — Backend (Express) runs on `localhost:3001` with `npm run dev`
- [ ] AC3 — Supabase project created; connection verified from backend
- [ ] AC4 — `.env.example` files exist for both frontend and backend with all required keys documented
- [ ] AC5 — `GET /api/v1/health` returns `200 OK` with `{ status: "ok" }`
- [ ] AC6 — ESLint passes on both projects

## Technical Notes

**API:**
- `GET /api/v1/health` — health check endpoint

**DB:**
- Initial Supabase project setup
- Core tables: `users`, `roles`, `tasks`, `jobs`, `audit_logs`, `notifications`

**Frontend:**
- Vite + React 18, React Router, Tailwind CSS (or chosen UI lib)
- Axios for API calls
- Auth context (token storage, protected routes)

**Edge cases / gotchas:**
- Supabase free tier has cold-start latency; add retry logic on first DB call
- CORS must allow `localhost:5173` in Express for local dev

## Dependencies

- Blocked by: none
- Blocks: ALL other cards

## Out of Scope for This Card

- Actual business logic or UI screens
- Production deployment

## QA / Verification Steps

1. Clone repo, run `npm install` in both `/frontend` and `/backend`
2. Copy `.env.example` to `.env` (both), fill in Supabase keys
3. Start both servers — confirm no startup errors
4. `curl http://localhost:3001/api/v1/health` → `{ status: "ok" }`
5. Open `http://localhost:5173` — React app loads without console errors
