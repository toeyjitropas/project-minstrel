# Minstrel — Discovery Questions

> Fill in each **Answer:** field. Leave blank if unknown — we can discuss those items before planning begins.

---

## Business & Domain

**Q1.** What does "MSP" stand for here — "Minstrel Service Platform"?
**Answer:**
Minimum Shiftable Products
---

**Q2.** What does "fleet" mean in this insurance context? Is it a fleet of vehicles (motor/auto insurance)?
**Answer:**
Yes, it's means fleet of vehicle. We use "fleet" to refer multi-car policy.
---

**Q3.** What is PSC? ("Policy Issuing → to PSC") — an internal team, an external system, or a third-party platform?
**Answer:**
PSC is a team that issue policy manually. Meaning that, "send to PSC" mean send to someone in PSC team to issue policy.
---

**Q4.** What is "Q-six" on the whiteboard?
**Answer:**
QSIX is Quotation Slip Info Extractor. It's other service that use for extract context from file, image and email. It's like OCR but accept any template
---

**Q5.** What is "Transform file"?
**Answer:**
It's a logic that we use for transform original file from brokers/partners into uploadable template.
---

**Q6.** What is "AJ Car Inspection" — is "AJ" a vendor, a company, or a person's name?
**Answer:**
There is no AJ in picture. I think you can ignore it.
---

**Q7.** What does "Referral Case (Quote)" mean — who does the case get referred to, and what is a "quote" in this context?
**Answer:**
Referral Case is a quotation that agent/brokers or staff cannot create in our current systems (we have exiting one call iPrompt). So, they will send to this team to calculate price or facilitate to senoir underwriter. this process may need approval from underwriter manager. and Quote mean quotation which is I need a quoation stamp in our records.
---

**Q8.** What does "Adjust Renewal Notice" mean — is it modifying the content of a renewal letter before it goes out?
**Answer:**
It's adjust renewal notice before issue renewal policy
---

**Q9.** What is "Endorsement" — a policy endorsement/amendment requested by a customer?
**Answer:**
Yes.
---

**Q10.** What is the difference between "Cancellation" as a task type vs "Cancellation" in the Audit Trail — are these tracking the same thing from two angles?
**Answer:**
Cancellation will be the one of many task that I need this platform to support. and it's same as Audit Trail. but in Audit Trail, I need to track the cancellation rate
---

**Q11.** What is the difference between a "task" and a "job"? (Whiteboard says "SLA per task" AND "SLA per job/user" separately.)
**Answer:**
We design task as a thing that this team need to be done but job is a thing that user need to be done. for example, Task can be "Need quotation for Big Truck 10 vehicles" and jobs are "Get Information from agents", "Calculation Premium", "Send to UW to approve" and "Issue Quote"
---

## Users & Roles

**Q12.** Are Toey, P'A, and P'tan real named individuals or role archetypes representing seniority tiers?
**Answer:**
They are real name. But you can refer as a role here.
---

**Q13.** Are there roles beyond these three — e.g., a supervisor, team lead, or admin?
**Answer:**
For now, I cannot answer. I think about let it be in configuration. Admin can config it easily.
---

**Q14.** Who has admin/configuration access — is it a separate admin user, or one of the three above?
**Answer:**
Separated
---

**Q15.** What does "Authorizing" mean in the Configuration section — is this role-based access control (who can approve or action certain task types)?
**Answer:**
Yes
---

**Q16.** Can a task be reassigned from one fleet handler to another? What triggers that?
**Answer:**
Only higher level of user can appoint lower level, and of course, only same team.
---

**Q17.** Who is "Eva" in the flow diagram — a person, a system, or a step name?
**Answer:**
ignore her
---

## Task Workflow

**Q18.** What is the full task lifecycle — e.g., Created → Assigned → In Progress → Completed? Are there other states (Rejected, On Hold, Escalated)?
**Answer:**
This kind of step is under discussion. BUt I need you to design configuation that can make a change.
---

**Q19.** Who creates tasks — always a staff member entering it manually, or can tasks arrive from another source (email, external system)?
**Answer:**
ATM, user created. but I'd like to do email trigger and Chat trigger as well.
---

**Q20.** Is a task always assigned to one person, or can multiple people collaborate on one task?
**Answer:**
Multiple people in task but only one person in job.
---

**Q21.** What do "1st, 2nd, 3rd" priority levels mean — urgency tiers, or sequence/order within a staff member's queue?
**Answer:**
that's the order of task flow.
---

**Q22.** What triggers a task to be marked Completed — manual action by the staff member, or does an event in an external system trigger it?
**Answer:**
manually action for now. But I may need to get trigger from external systems.
---

**Q23.** Can a task type have sub-tasks or child tasks?
**Answer:**
Yes. and that's call a job. and job should be in order only.
---

**Q24.** What fields are captured per task type? Do different task types have different data fields? (e.g., Referral Case needs policy number + broker name, while Car Inspection needs vehicle plate + inspection date)
**Answer:**
Whatever you suggest.
---

## SLA

**Q25.** What are the SLA time targets for each task type? (e.g., Referral Case must be completed within 2 business hours)
**Answer:**
Yes. and SLA should be set to control jobs as well.
---

**Q26.** Is SLA measured in business hours (e.g., 9am–5pm) or calendar hours (24/7)?
**Answer:**
I'd like to do business hours. If not possible, calender hours is fine.
---

**Q27.** What happens when an SLA is breached — is there an escalation, an alert, an email, or just a red flag on the dashboard?
**Answer:**
email alert, show in dashboard, notice supervior
---

**Q28.** Who is notified of an SLA breach — the staff member, their supervisor, or just visible on the dashboard?
**Answer:**
Supervior and all superior. and this should be a config.
---

## Audit Trail

**Q29.** What specific information is captured in the audit trail — who created it, every status change, who touched it, timestamps?
**Answer:**
all of those above. Include the change.
---

**Q30.** Who can view the audit trail — all staff, or only admin/supervisor?
**Answer:**
It's should show in task's card. 
---

**Q31.** What does "Correctness" mean in the audit trail — is it a flag indicating whether the task was done correctly, or a type of audit check?
**Answer:**
People can do wrong. It's like recheck job result.
---

**Q32.** Does the audit trail track cancellations of tasks, or policy cancellations (the task type)?
**Answer:**
Track the tasks type
---

## Notifications

**Q33.** When a task is transferred to another agent, who receives the mail notification — the receiving agent, the original requester, or both?
**Answer:**
It should be fill in the task for notification email.
---

**Q34.** Are there other notification triggers besides agent transfer (e.g., SLA breach, task completed, task created)?
**Answer:**
No. This is like a reminder systems. because transfer agenet will task long time. user may forget.
---

**Q35.** Is notification purely email, or also in-app (bell icon/notification feed inside Minstrel)?
**Answer:**
email, in-app, ms team (if possible)
---

**Q36.** Which email service should be used — or is this left to be decided?
**Answer:**
TBD
---

## Tracking Dashboard

**Q37.** What time period does the dashboard show by default — today, this week, this month, or all time?
**Answer:**
Showing today by defualt but can filter the date and date range.
---

**Q38.** Are there filters on the dashboard — by task type, by staff member, by date range?
**Answer:**
Yes for now.
---

**Q39.** Is the dashboard per-user (each staff sees only their own tasks) or global (supervisors/admins see all)?
**Answer:**
Yes
---

**Q40.** The "100 tasks" on the whiteboard — is that a realistic daily volume, weekly volume, or just a sketch example?
**Answer:**
No, just give example.
---

**Q41.** Does the dashboard need charts/graphs, or just counts (Completed / In Progress / Not Started)?
**Answer:**
Yes.
---

**Q42.** The "1st 10, 2nd 5, 3rd 3" in the In Progress section — does this mean the top 10 highest-priority tasks are in "1st priority," next 5 in "2nd," etc.?
**Answer:**
No, It's a sequence of job in task.
---

## Configuration Panel

**Q43.** In "Task Creation" configuration — what specifically can be configured? (Which task types are active? Required fields? Routing rules?)
**Answer:**
STH like that.
---

**Q44.** In "SLA per job/task" configuration — can admins set and change the SLA thresholds through the UI?
**Answer:**
Yes
---

**Q45.** Is the fleet routing rule (≤30 / 31–500 / >500) configurable through the UI, or should it be hardcoded for the pilot?
**Answer:**
UI configurable.
---

## Technical & Integration

**Q46.** Does "Policy Issuing → PSC" require an actual API call to the PSC system, or does the staff member manually act in PSC and just log it in Minstrel?
**Answer:**
log and send email in Minstrel
---

**Q47.** Do any other task types require integration with an external system?
**Answer:**
Not At the Moment
---

**Q48.** Is there a document/file upload requirement — e.g., attaching a PDF or image to a task?
**Answer:**
TBD
---

**Q49.** Does the platform need to look up existing policy data (search by policy number, insured name, etc.), or is all data entered manually by staff?
**Answer:**
Manually Enter
---

**Q50.** Is there any need to import data from another system into Minstrel (bulk load of policies, accounts, etc.)?
**Answer:**
Yes
---

## Volume & Pilot Scale

**Q51.** How many total users are expected in the pilot?
**Answer:**
5
---

**Q52.** What is the expected daily task volume — roughly how many tasks created per day?
**Answer:**
100
---

**Q53.** How long is the pilot duration — 1 month, 3 months?
**Answer:**
3 months
---
