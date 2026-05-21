# Project Overview — Minstrel Underwriter Service Desk Platform (Pilot)

## Business Context

The underwriting service desk team handles a high volume of daily tasks (Referral Cases, Endorsements, Cancellations, Renewals, Car Inspections, Policy Issuing) across fragmented tools and manual processes. **Minstrel** consolidates these workflows into a single internal web app, replacing ad-hoc communication and spreadsheet-based tracking.

The current quotation system is **iPrompt**. Cases that cannot be processed in iPrompt are sent to this team as Referral Cases. Minstrel is NOT a replacement for iPrompt — it is a service desk layer on top of existing systems.

---

## Domain Glossary

| Term | Definition |
|------|------------|
| **Task** | A discrete work item assigned to the desk (e.g., "Get quotation for 10 Big Trucks"). A task has one or more Jobs. |
| **Job** | An ordered sub-step within a Task (e.g., "Get info from agent", "Calculate premium", "UW approval", "Issue quote"). One person per job. Jobs must be completed in sequence. |
| **Fleet** | A multi-car policy. Fleet size brackets (≤30 / 31–500 / >500) determine routing — configurable in the admin UI. |
| **Referral Case** | A quotation that cannot be processed in iPrompt. Sent to this team for manual pricing or senior UW approval. |
| **PSC** | Policy Service Center — a team that issues policies manually. "Send to PSC" = email + activity log in Minstrel (no API integration). |
| **QSIX** | Quotation Slip Info Extractor — an external service (OCR-like, any-template) used to extract data from files, images, and emails. |
| **Transform File** | Logic that converts raw broker/partner files into an uploadable template format. |
| **MSP** | Minimum Shiftable Products — the pilot delivery scope. |
| **Endorsement** | A policy amendment requested by a customer. |
| **Audit Trail** | A log of all task and job state changes, who made them, and when. Visible on the task card. |
| **Correctness Check** | A recheck/QA flag on a completed job — used when someone needs to verify that a job was done correctly. |

---

## Supported Task Types (Pilot)

1. Referral Case (Quote)
2. Endorsement
3. Cancellation
4. Adjust Renewal Notice
5. Policy Issuing → PSC

> Task types and their required fields are configurable by Admin.

---

## Goals (Pilot Scope)

- [x] Allow staff to create, assign, and track service desk tasks and their ordered jobs
- [x] Enforce SLA per task and per job (business hours); alert supervisor and superiors on breach
- [x] Provide a real-time dashboard for supervisors (task counts, status, filters, charts)
- [x] Capture a full audit trail on every task card (all state changes, who, when)
- [x] Notify relevant parties via email and in-app when tasks are transferred or SLA is breached
- [x] Allow admin to configure task types, job sequences, SLA thresholds, routing rules, and RBAC through the UI

---

## Out of Scope (Pilot)

- Replacement for iPrompt (existing quotation system)
- Customer/broker-facing portal
- Automated underwriting decisions / rules engine
- API integration with PSC or any external system (email + manual log only)
- QSIX integration (future)
- Email trigger / chat trigger for task creation (future — staff creates tasks manually for now)
- Document/file attachments (TBD)
- Bulk data import (TBD)
- Mobile app
- MS Teams notification (stretch goal only)

---

## Users & Roles

| Role | Description |
|------|-------------|
| **Staff** (Junior) | Handles assigned jobs. Cannot assign tasks. |
| **Senior / Supervisor** | Can assign and reassign tasks to lower-level staff on the same team. Receives SLA breach alerts. |
| **Admin** | Separate role. Configures task types, SLA, routing rules, and RBAC. Not a desk operator. |

> Role hierarchy and authorizations are fully configurable by Admin (RBAC). Higher-level users can appoint lower-level users within the same team only.

---

## Key Stakeholders

| Role | Name/Handle |
|------|------------|
| Product Owner / Domain Lead | Toey (toey.jitropas@gmail.com) |
| Senior UW reference | P'A |
| Staff reference | P'tan |

---

## Architecture Summary

```
Browser
  └─► React (Vite) — port 5173
        └─► REST API → Express (Node.js) — port 3001
                └─► Supabase (PostgreSQL + Auth)
```

- Frontend **never** talks to Supabase directly.
- All business logic lives in the Express backend.
- API routes prefixed `/api/v1/`.
- Auth: Supabase Auth (JWT validated server-side).

---

## Constraints

- **Supabase free tier**: 500 MB DB, 50k MAU — sufficient for pilot scale
- **Pilot users**: 5 internal staff
- **Daily task volume**: ~100 tasks/day
- **Pilot duration**: 3 months (starting ~2026-05-16)
- Must work on modern browsers (Chrome, Edge)
- No on-prem deployment for pilot
- Email service: TBD (Supabase email or third-party SMTP)

---

## Success Criteria

- [ ] Staff can create and track any of the 5 supported task types end-to-end
- [ ] SLA breach notifications reach supervisor within 5 minutes of breach
- [ ] Supervisor dashboard shows accurate real-time task counts with date filter
- [ ] Audit trail on every task card shows all state changes with actor and timestamp
- [ ] Zero critical bugs after 2-week soak

---

## Key Decisions Log

| Date | Decision | Reason |
|------|----------|--------|
| 2026-05-16 | Use Supabase for DB + Auth | Free tier, built-in auth, no infra setup |
| 2026-05-16 | Separate frontend/backend folders | Cleaner separation, independent deployability |
| 2026-05-16 | Pilot scope only | Validate usefulness before full investment |
| 2026-05-16 | Task lifecycle states are configurable | Team is still deciding exact states; config avoids hardcoding |
| 2026-05-16 | Fleet routing rules (≤30/31–500/>500) are UI-configurable | Thresholds may change; hardcoding would require a deploy |
| 2026-05-16 | PSC integration = email + log only | PSC has no API; no integration needed for pilot |
| 2026-05-16 | Jobs within a task are strictly sequential | Business requirement — jobs must complete in order |
| 2026-05-16 | SLA uses business hours; fallback to calendar hours if complex | Business hours preferred; calendar hours acceptable for pilot |
