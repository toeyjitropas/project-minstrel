---
id: CARD-003
title: "Epic: Task Management"
type: Epic
priority: High
status: Backlog
epic: none
estimate: 13
---

## Description

Core task lifecycle: create, view, assign, reassign, and update status of service desk tasks. Supports all 5 pilot task types (Referral Case, Endorsement, Cancellation, Adjust Renewal Notice, Policy Issuing → PSC). Task states are configurable by Admin.

## Acceptance Criteria

- [ ] AC1 — Any logged-in user can create a task, selecting from active task types
- [ ] AC2 — Task form captures: task type, description, requester info, priority/order, and type-specific fields
- [ ] AC3 — Senior can assign a task to a Staff member on the same team
- [ ] AC4 — Task list shows all tasks visible to the user (own tasks for Staff; all for Senior/Admin)
- [ ] AC5 — Task card shows full detail: type, status, jobs, audit trail, SLA indicator
- [ ] AC6 — Task status can be updated (states defined by Admin config; default: New → In Progress → Completed)
- [ ] AC7 — "Send to PSC" action logs an activity entry and sends an email notification
- [ ] AC8 — Task can be reassigned (by Senior or above, within same team)

## Technical Notes

**API:**
- `GET /api/v1/tasks` — list (filtered by user role)
- `POST /api/v1/tasks` — create
- `GET /api/v1/tasks/:id` — detail
- `PATCH /api/v1/tasks/:id/status` — update status
- `PATCH /api/v1/tasks/:id/assign` — assign/reassign
- `POST /api/v1/tasks/:id/psc` — Send to PSC (logs + triggers email)

**DB:**
- `tasks` table: `id`, `type_id`, `title`, `description`, `status`, `assignee_id`, `created_by`, `team_id`, `priority_order`, `sla_due_at`, `created_at`, `updated_at`
- `task_types` table: `id`, `name`, `fields_schema` (JSONB), `is_active`, `default_job_sequence` (JSONB)

**Frontend:**
- `/tasks` — task list page (with filters)
- `/tasks/new` — create task form
- `/tasks/:id` — task detail / card page
- Components: `TaskCard`, `TaskStatusBadge`, `TaskForm`, `AssignmentDropdown`

**Edge cases / gotchas:**
- Task type fields are dynamic (JSONB schema); form must render fields from config
- "Send to PSC" email is fire-and-forget for pilot — log failure but don't block UI

## Dependencies

- Blocked by: CARD-001, CARD-002
- Blocks: CARD-004 (Jobs), CARD-005 (Audit Trail)

## Out of Scope for This Card

- Job sub-steps (tracked in CARD-004)
- SLA timer logic (tracked in CARD-006)
- Email notification system (tracked in CARD-007)
- Task creation via email or chat trigger

## QA / Verification Steps

1. Log in as Staff → create a Referral Case task → confirm it appears in list
2. Log in as Senior → assign the task to a Staff member
3. Open task card → update status → confirm change is reflected immediately
4. Click "Send to PSC" → confirm activity log entry appears on task card
5. Log in as Staff → confirm you only see tasks assigned to you
