---
id: CARD-008
title: "Epic: Dashboard & Reporting"
type: Epic
priority: Medium
status: Backlog
epic: none
estimate: 8
---

## Description

A real-time tracking dashboard showing task counts, SLA status, and charts. Default view = today. Filterable by date range, task type, and staff member. Staff see their own tasks; Seniors/Admins see all tasks. Includes both count widgets and charts/graphs.

## Acceptance Criteria

- [ ] AC1 — Dashboard loads with today's data by default
- [ ] AC2 — User can filter by: date range (date picker), task type, and assigned staff member
- [ ] AC3 — Staff see only their own tasks on the dashboard
- [ ] AC4 — Senior/Admin see all tasks (team-wide)
- [ ] AC5 — Count widgets: Total tasks, Completed, In Progress, Not Started, SLA Breached
- [ ] AC6 — At least one chart: task completion trend over selected period (bar or line chart)
- [ ] AC7 — Cancellation rate is visible as a metric (for audit trail tracking requirement)
- [ ] AC8 — Breached SLA tasks are highlighted / have a distinct color in the list
- [ ] AC9 — Dashboard data refreshes without full page reload (polling or real-time)

## Technical Notes

**API:**
- `GET /api/v1/dashboard/summary?from=&to=&task_type=&assignee_id=` — returns counts + chart data
- `GET /api/v1/dashboard/tasks?...` — paginated task list for dashboard

**DB:**
- No new tables — queries aggregate from `tasks`, `jobs`, `audit_logs`
- Add DB indexes on `tasks.created_at`, `tasks.status`, `tasks.assignee_id` for query performance

**Frontend:**
- `/dashboard` — main page (default route after login)
- Components: `SummaryWidget`, `TaskStatusChart`, `DashboardTaskList`, `FilterBar`
- Use Recharts or Chart.js for charts
- Poll every 30 seconds for data refresh

**Edge cases / gotchas:**
- Large date ranges with 100 tasks/day × 90 days = ~9,000 rows — paginate and aggregate server-side
- Cancellation rate = (Cancellation tasks completed / total tasks completed) × 100 for the period

## Dependencies

- Blocked by: CARD-003, CARD-006
- Blocks: none

## Out of Scope for This Card

- Export to CSV / Excel (future)
- Per-user performance metrics / leaderboard
- Real-time WebSocket push (polling is sufficient for pilot)

## QA / Verification Steps

1. Log in as Staff → dashboard shows only own tasks for today
2. Log in as Senior → dashboard shows all team tasks
3. Apply date filter → counts and chart update correctly
4. Filter by task type "Cancellation" → only cancellation tasks shown
5. Force SLA breach → breached count widget increments; task highlighted in red
6. Wait 30 seconds without interaction → data refreshes automatically
