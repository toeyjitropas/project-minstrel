---
id: CARD-009
title: "Epic: Admin Configuration Panel"
type: Epic
priority: Medium
status: Backlog
epic: none
estimate: 8
---

## Description

Admin-only UI for configuring the platform without code changes: task types and their field schemas, job sequences per task type, SLA thresholds, task lifecycle states, fleet routing rules, and RBAC (role permissions). Everything that the team said "it should be configurable" lives here.

## Acceptance Criteria

- [ ] AC1 — Config panel is accessible only to Admin role (`/config`)
- [ ] AC2 — Admin can activate/deactivate task types
- [ ] AC3 — Admin can define the ordered job sequence for each task type (add, remove, reorder jobs)
- [ ] AC4 — Admin can set SLA hours per task type and per job type
- [ ] AC5 — Admin can define task lifecycle states (e.g., New, In Progress, Completed) and their transitions
- [ ] AC6 — Admin can configure fleet routing rules: set vehicle count brackets (≤N / N+1–M / >M) and the routing outcome for each bracket
- [ ] AC7 — Admin can manage users: create, deactivate, assign roles and teams
- [ ] AC8 — Admin can configure which roles receive SLA breach notifications
- [ ] AC9 — All config changes take effect immediately (no server restart required)

## Technical Notes

**API:**
- `GET/POST/PATCH/DELETE /api/v1/config/task-types`
- `GET/POST/PATCH/DELETE /api/v1/config/task-types/:id/jobs`
- `GET/PATCH /api/v1/config/sla`
- `GET/PATCH /api/v1/config/task-states`
- `GET/PATCH /api/v1/config/fleet-routing`
- `GET/PATCH /api/v1/config/notifications`

**DB:**
- `task_types` table: `id`, `name`, `is_active`, `fields_schema` (JSONB), `state_machine` (JSONB)
- `job_types` table: `id`, `name`, `default_sla_hours`
- `task_type_jobs` table: `task_type_id`, `job_type_id`, `sequence_order`
- `fleet_routing_rules` table: `id`, `min_vehicles`, `max_vehicles` (null = unlimited), `routing_action`
- `sla_config` table (see CARD-006)

**Frontend:**
- `/config` — config home with nav to sections
- `/config/task-types` — manage task types + job sequences
- `/config/sla` — SLA thresholds
- `/config/workflow` — lifecycle states
- `/config/fleet-routing` — fleet routing rules
- `/config/users` — user management
- `/config/notifications` — notification recipients

**Edge cases / gotchas:**
- Deactivating a task type should NOT delete existing tasks of that type
- Changing job sequence on an active task type only affects future tasks, not in-progress ones
- Fleet routing rules must be non-overlapping and exhaustive (validate on save)

## Dependencies

- Blocked by: CARD-002
- Blocks: none (other epics can use hardcoded defaults until this is built)

## Out of Scope for This Card

- Audit trail for config changes (future)
- Import/export of configuration (future)

## QA / Verification Steps

1. Log in as Admin → `/config` is accessible
2. Log in as Staff → `/config` returns 403
3. Deactivate a task type → it no longer appears in the "Create Task" form
4. Change fleet routing upper bracket from 500 to 300 → routing logic uses new value
5. Change SLA for "Referral Case" from 4h to 2h → next task created uses 2h SLA
6. Add a new job step to a task type → new tasks of that type include the new job
