---
id: CARD-006
title: "Epic: SLA Management"
type: Epic
priority: High
status: Backlog
epic: none
estimate: 8
---

## Description

Each task type and each job type has a configurable SLA (target completion time in business hours). When SLA is breached, the system alerts by email and dashboard highlight. Supervisor and all superiors are notified. SLA thresholds are set by Admin via the Config UI.

## Acceptance Criteria

- [ ] AC1 — SLA due time is calculated at task creation (based on task type SLA config + business hours)
- [ ] AC2 — Job SLA due time is calculated when the job becomes active
- [ ] AC3 — SLA indicator on task card and task list shows: On Track (green) / At Risk (amber) / Breached (red)
- [ ] AC4 — On SLA breach, supervisor and all superiors receive an email alert
- [ ] AC5 — Breached tasks are flagged on the dashboard
- [ ] AC6 — Admin can set SLA thresholds (hours) per task type and per job type in the Config UI
- [ ] AC7 — SLA uses business hours (Mon–Fri, configurable working hours); calendar hours as fallback if business-hours calc is not ready

## Technical Notes

**API:**
- `GET /api/v1/tasks/:id` — includes `sla_due_at`, `sla_status` fields
- SLA breach detection runs via a scheduled job (cron) every 5 minutes server-side

**DB:**
- `tasks.sla_due_at` — calculated at creation
- `jobs.sla_due_at` — calculated when job becomes active
- `business_hours_config` table: `id`, `day_of_week`, `start_time`, `end_time`, `is_working_day`
- `sla_config` table: `id`, `entity_type` (`task_type` | `job_type`), `entity_id`, `sla_hours`

**Frontend:**
- `SLABadge` component: green / amber / red pill with time remaining
- Task list shows SLA badge per row
- Dashboard: "Breached SLA" count widget

**Edge cases / gotchas:**
- Business hours calc must account for weekends and holidays (holidays configurable)
- If SLA hours = 0 or null in config, SLA is disabled for that type (no badge shown)
- Amber threshold = 80% of SLA elapsed (configurable)

## Dependencies

- Blocked by: CARD-003, CARD-004
- Blocks: CARD-007 (Notifications — breach trigger), CARD-008 (Dashboard — breach widget)

## Out of Scope for This Card

- Holiday calendar management (use fixed weekend-only rule for pilot)
- SLA pause/resume (e.g., waiting on external party)

## QA / Verification Steps

1. Create a task with a 2-hour SLA → `sla_due_at` = now + 2 business hours
2. Wait (or manually set `sla_due_at` to past) → task shows red SLA badge
3. Confirm breach email sent to supervisor
4. Admin changes SLA from 2h to 4h → next task created uses new threshold
5. Weekend: create task on Friday at 4pm with 2h SLA → `sla_due_at` = Monday 10am
