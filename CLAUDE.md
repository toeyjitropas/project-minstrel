# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project Overview

**Minstrel** is a pilot internal service desk platform for an **insurance underwriting team**. It is designed to handle everyday underwriter service desk tasks (policy lookups, submission processing, task tracking, etc.) efficiently. This is a pilot — scope is intentionally limited — but the code must be solid, maintainable, and production-safe.

## Tech Stack

| Layer    | Technology                          |
|----------|-------------------------------------|
| Frontend | React.js (Vite)                     |
| Backend  | Node.js + Express                   |
| Database | Supabase (free tier — PostgreSQL)   |
| Auth     | Supabase Auth (built-in, free)      |

**Why Supabase:** Provides free PostgreSQL, built-in auth, and a REST/realtime layer. No credit card required on the free tier.

---

## Repository Structure

```
minstrel-project/
├── CLAUDE.md                    ← this file
├── requirement/                 ← all requirements, Jira cards, and specs
│   ├── project-overview.md      ← business context, goals, scope, constraints
│   ├── jira-card-template.md    ← copy this to create a new card
│   └── cards/                   ← individual Jira cards (CARD-XXX-title.md)
├── frontend/                    ← React.js application (Vite)
└── backend/                     ← Node.js + Express API server
```

---

## Development Commands

> These will be populated once the apps are scaffolded.

### Frontend (`/frontend`)
```bash
npm install          # install deps
npm run dev          # start dev server (localhost:5173)
npm run build        # production build
npm run lint         # ESLint
```

### Backend (`/backend`)
```bash
npm install          # install deps
npm run dev          # start with nodemon (localhost:3001)
npm start            # production start
```

### Environment Variables
- Backend secrets live in `backend/.env` — never committed
- Frontend env vars use `frontend/.env.local` — never committed
- See `backend/.env.example` and `frontend/.env.example` for required keys

---

## Architecture

```
Browser
  └─► React (Vite) — port 5173
        └─► REST API calls → Express (Node.js) — port 3001
                                └─► Supabase (PostgreSQL)
                                └─► Supabase Auth
```

- Frontend and backend are **separate apps** in separate folders.
- The backend is the **single source of truth** for all business logic and DB access.
- Frontend never talks to Supabase directly (auth tokens are validated server-side).
- All API routes are prefixed `/api/v1/`.

---

## Requirement Folder Convention

Every feature or fix starts as a card in `requirement/cards/` before any code is written.

| File | Purpose |
|------|---------|
| `project-overview.md` | High-level goals, scope, non-goals, stakeholders |
| `jira-card-template.md` | Template — copy to create a new card |
| `cards/CARD-XXX-short-title.md` | Individual work items, named by ID |

**Card status lifecycle:** `Backlog → In Progress → In Review → Done`

When starting work on a card, update its `status` field first. When done, mark all acceptance criteria checked and set status to `Done`.
