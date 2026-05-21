---
id: CARD-005
title: "Epic: Audit Trail"
type: Epic
priority: High
status: Backlog
epic: none
estimate: 5
---

## Description

Every task card shows a complete chronological history: who created the task, every status change, every job completion, every assignment change, every correctness flag, and timestamps. Read-only. Visible to all users who can see the task.

## Acceptance Criteria

- [ ] AC1 — Audit trail is visible on the task card, below the job stepper
- [ ] AC2 — Every state change (task status, job status, assignment, correctness flag) is recorded automatically
- [ ] AC3 — Each entry shows: actor name, action description, and timestamp
- [ ] AC4 — "Send to PSC" action is recorded as an audit entry
- [ ] AC5 — Audit trail is append-only (no entry can be edited or deleted)
- [ ] AC6 — Cancellation task type is identifiable in the audit trail for reporting (supports cancellation rate tracking)

## Technical Notes

**API:**
- `GET /api/v1/tasks/:id/audit` — list audit entries for a task (returned as part of task detail)

**DB:**
- `audit_logs` table: `id`, `task_id`, `job_id` (nullable), `actor_id`, `action_type` (enum), `old_value` (JSONB), `new_value` (JSONB), `created_at`
- `action_type` enum: `task_created`, `task_status_changed`, `task_assigned`, `job_completed`, `job_assigned`, `correctness_flagged`, `sent_to_psc`, `note_added`

**Frontend:**
- Component: `AuditTimeline` on `/tasks/:id`
- Sorted ascending by `created_at` (oldest first)
- Human-readable action descriptions (e.g., "Assigned to P'tan by Toey")

**Edge cases / gotchas:**
- Audit log writes must not fail silently — log to application logs if DB write fails
- Old/new value JSONB allows future diff views; only store the changed field(s), not the full record

## Dependencies

- Blocked by: CARD-003, CARD-004
- Blocks: none

## Out of Scope for This Card

- Full audit export / download (future)
- Policy-level cancellation audit (this tracks task-level events only)

## QA / Verification Steps

1. Create a task → audit trail shows "Task created by [user]"
2. Update task status → entry appears immediately
3. Assign task → entry shows who assigned to whom
4. Complete a job → job completion entry appears
5. Set correctness flag → flag entry appears
6. Try to delete an audit entry via API — expect `405 Method Not Allowed`
