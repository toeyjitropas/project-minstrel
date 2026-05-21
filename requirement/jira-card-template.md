# Jira Card Template

> **How to use:** Copy this file to `cards/CARD-XXX-short-title.md`, fill in every section, and delete this instruction block before saving.
>
> Naming convention: `CARD-001-add-submission-lookup.md`

---

```
id: CARD-XXX
title: One-line description of the work
type: Story          # Story | Bug | Task | Epic
priority: Medium     # High | Medium | Low
status: Backlog      # Backlog | In Progress | In Review | Done
epic: CARD-XXX       # parent Epic ID, or "none"
estimate: 3          # story points: 1 | 2 | 3 | 5 | 8
```

---

## Description

<!--
What needs to be done and WHY. Write from the perspective of the value delivered.
Format: "As a [role], I want [capability] so that [benefit]."

Example:
As an underwriting service desk agent, I want to search policies by account name
so that I can quickly pull up details without switching between systems.
-->

## Acceptance Criteria

<!--
Each item must be testable. Claude will check these off as work is completed.
-->

- [ ] AC1 — _(e.g., Agent can search by policy number or account name)_
- [ ] AC2 — _(e.g., Results display within 1 second for standard queries)_
- [ ] AC3 — _(e.g., Empty state shown with helpful message when no match found)_

## Technical Notes

<!--
Implementation hints, constraints, API endpoints, DB schema changes, edge cases.
Fill in what is known at card creation; Claude will add more during implementation.
-->

**API:**
- `GET /api/v1/...`

**DB:**
- Table: `...`, new column / new table: `...`

**Frontend:**
- Component: `src/pages/...` or `src/components/...`

**Edge cases / gotchas:**
- _(e.g., Policy number format varies by line of business)_

## Dependencies

- Blocked by: _(CARD-XXX or "none")_
- Blocks: _(CARD-XXX or "none")_

## Out of Scope for This Card

<!--
Explicitly list things that are tempting to include but NOT part of this card.
This prevents scope creep during implementation.
-->

- _(e.g., Bulk policy export — tracked in CARD-XXX)_

## QA / Verification Steps

<!--
How to manually verify this card is complete. Steps a reviewer should follow.
-->

1. Log in as a service desk agent
2. Navigate to ...
3. Expect to see ...
