---
id: CARD-007
title: "Epic: Notifications"
type: Epic
priority: Medium
status: Backlog
epic: none
estimate: 5
---

## Description

Minstrel sends notifications when: (1) a task is transferred/assigned to someone (reminder — transfers take a long time and people forget), and (2) an SLA is breached. Channels: email (primary) and in-app notification feed. MS Teams is a stretch goal. Notification email recipients are configured on the task itself.

## Acceptance Criteria

- [ ] AC1 — When a task is assigned/transferred, the receiving agent gets an email notification
- [ ] AC2 — Notification email recipient list is configurable per task (a field on the task form)
- [ ] AC3 — On SLA breach, supervisor and all superiors receive an email alert
- [ ] AC4 — In-app notification bell shows unread count; clicking opens a notification feed
- [ ] AC5 — Notifications in the feed show: action description, task link, timestamp, read/unread state
- [ ] AC6 — Marking a notification as read clears it from the unread count
- [ ] AC7 — Email template is clean and includes: task type, task title, assignee, and a direct link to the task

## Technical Notes

**API:**
- `GET /api/v1/notifications` — list for current user (unread first)
- `PATCH /api/v1/notifications/:id/read` — mark as read
- `POST /api/v1/notifications/mark-all-read`
- Email sending: triggered server-side (no direct API endpoint)

**DB:**
- `notifications` table: `id`, `user_id`, `task_id`, `type` (enum: `task_assigned`, `sla_breach`), `message`, `is_read`, `created_at`
- `tasks.notification_emails` — array of email addresses (JSONB)

**Frontend:**
- Bell icon in top navigation with unread badge count
- Notification dropdown/panel: `NotificationFeed` component
- Each item links to `/tasks/:id`

**Email service:**
- TBD — use Supabase transactional email or Nodemailer + SMTP for pilot
- Email sending is fire-and-forget (log failures, don't block user action)

**Edge cases / gotchas:**
- Self-assignment should not send a notification to self
- SLA breach email: if supervisor has no email, log error and skip (don't crash)
- Rate-limit breach emails: send at most 1 per task per hour (avoid email storms)

## Dependencies

- Blocked by: CARD-002, CARD-003, CARD-006
- Blocks: none

## Out of Scope for This Card

- MS Teams notification (stretch goal — separate card if pursued)
- SMS notifications
- Notification preferences per user (all on for pilot)

## QA / Verification Steps

1. Assign task to Staff → Staff receives email; in-app notification appears
2. Open notification feed → unread count decrements on read
3. Force SLA breach → supervisor receives breach email within 5 minutes
4. Self-assign a task → no email sent to self
5. Check email template renders correctly with task link
