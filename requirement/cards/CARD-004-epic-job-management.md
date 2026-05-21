---
id: CARD-004
title: "Epic: Job Management (Sub-steps within Tasks)"
type: Epic
priority: High
status: Backlog
epic: none
estimate: 8
---

## Description

Jobs are the ordered sub-steps within a task. A task like "Referral Case" might have jobs: [1] Get info from agent → [2] Calculate premium → [3] Send to UW for approval → [4] Issue quote. Jobs must be completed in sequence. One person is assigned per job. Jobs have their own SLA.

## Acceptance Criteria

- [ ] AC1 — Jobs for a task are displayed on the task card in order
- [ ] AC2 — Only the current active job (lowest incomplete sequence number) can be acted on
- [ ] AC3 — Each job shows: name, assignee, status, SLA due time, and completion state
- [ ] AC4 — A job can be marked complete by its assignee (or Senior)
- [ ] AC5 — Completing a job activates the next job in sequence automatically
- [ ] AC6 — Job sequences for each task type are configurable by Admin
- [ ] AC7 — A job can have a "Correctness Check" flag set by a Senior (recheck indicator)
- [ ] AC8 — All task types come with a default job sequence defined in Admin config

## Technical Notes

**API:**
- `GET /api/v1/tasks/:id/jobs` — list jobs for a task
- `PATCH /api/v1/tasks/:id/jobs/:jobId/complete` — mark job complete
- `PATCH /api/v1/tasks/:id/jobs/:jobId/assign` — assign job to user
- `PATCH /api/v1/tasks/:id/jobs/:jobId/correctness` — set correctness-check flag

**DB:**
- `jobs` table: `id`, `task_id`, `job_type_id`, `sequence_order`, `assignee_id`, `status`, `sla_due_at`, `completed_at`, `correctness_flag`, `created_at`
- `job_types` table: `id`, `name`, `description`, `default_sla_hours`

**Frontend:**
- Jobs displayed as an ordered checklist/stepper on `/tasks/:id`
- Active job highlighted; future jobs greyed out
- Component: `JobStepper`, `JobRow`

**Edge cases / gotchas:**
- If a task is reassigned, in-progress jobs retain their assignee unless explicitly reassigned
- Correctness flag is informational — it does not block job progression for pilot
- Sequence gaps are not allowed; jobs must be contiguous integers starting at 1

## Dependencies

- Blocked by: CARD-003
- Blocks: CARD-006 (SLA — job-level), CARD-005 (Audit Trail)

## Out of Scope for This Card

- Parallel jobs (all jobs are strictly sequential)
- Job-level file attachments (TBD)

## QA / Verification Steps

1. Open a task card → jobs appear in numbered order
2. Try to complete job 2 before job 1 → action should be blocked
3. Complete job 1 → job 2 becomes active
4. As Senior, set correctness flag on a completed job → flag visible on card
5. Complete all jobs → task status auto-updates to reflect all jobs done
