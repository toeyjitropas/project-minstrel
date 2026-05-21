---
id: CARD-002
title: "Epic: User Authentication & Role Management"
type: Epic
priority: High
status: Backlog
epic: none
estimate: 8
---

## Description

Implement login/logout via Supabase Auth and enforce role-based access control (RBAC). Roles: Staff (junior), Senior/Supervisor, Admin. Role hierarchy is configurable by Admin. Higher-level users can assign lower-level users within the same team only.

## Acceptance Criteria

- [ ] AC1 — Users can log in with email + password via Supabase Auth
- [ ] AC2 — JWT is validated server-side on every protected API route
- [ ] AC3 — Three base roles exist: Staff, Senior, Admin
- [ ] AC4 — Admin can create users and assign roles via the Config UI
- [ ] AC5 — Senior can assign/reassign tasks only to staff on the same team
- [ ] AC6 — Unauthorized API calls return `401` or `403`
- [ ] AC7 — Logout clears session and redirects to login

## Technical Notes

**API:**
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/logout`
- `GET /api/v1/users` (Admin only)
- `POST /api/v1/users` (Admin only)
- `PATCH /api/v1/users/:id/role` (Admin only)

**DB:**
- `users` table: `id`, `email`, `role_id`, `team_id`, `created_at`
- `roles` table: `id`, `name`, `level` (numeric — higher = more authority), `permissions` (JSONB)
- `teams` table: `id`, `name`

**Frontend:**
- `/login` page
- Auth context + `useAuth()` hook
- Protected route wrapper component
- Admin: `/config/users` page

**Edge cases / gotchas:**
- Supabase Auth stores the user; our `users` table stores role/team — keep in sync via trigger or on first login
- Permission checks must happen on the backend; frontend gating is UX only

## Dependencies

- Blocked by: CARD-001
- Blocks: CARD-003, CARD-004, CARD-005, CARD-006, CARD-007, CARD-008

## Out of Scope for This Card

- Password reset flow (can use Supabase default email)
- SSO / OAuth providers
- MS Teams authentication

## QA / Verification Steps

1. Log in as Staff — can see task list, cannot access Config panel
2. Log in as Senior — can assign tasks, cannot access Config panel
3. Log in as Admin — can access Config panel, create/manage users
4. Call a protected endpoint without a token — expect `401`
5. Call an Admin endpoint as Staff — expect `403`
