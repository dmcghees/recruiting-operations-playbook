# Recruiting Operations Dashboard

## Purpose

This dashboard provides a high level view of recruiting operations across open requisitions, candidate pipelines, interview coordination, feedback, offers, upcoming hires, and process risks.

The goal is to help Recruiting Operations identify bottlenecks and priorities without reviewing every candidate record individually.

## Weekly Recruiting Summary

| Area | Status | Key Update | Risk | Next Action |
| --- | --- | --- | --- | --- |
| Requisitions | On Track | 6 roles actively hiring | None | Continue monitoring |
| Scheduling | Attention Needed | Interview volume increased | Limited panel availability | Reserve interview blocks |
| Feedback | At Risk | Several scorecards overdue | Candidate delays | Follow up with interviewers |
| Offers | On Track | 2 offers in progress | None | Track responses |
| Handoffs | On Track | 3 upcoming starts | One badge request pending | Confirm readiness |

## Status Definitions

### On Track

Work is progressing within expected timelines.

### Attention Needed

Follow up is required, but the issue is not yet significantly affecting hiring.

### At Risk

A delay or dependency may affect candidates or hiring timelines.

### Critical

Immediate action is required because the hiring process is blocked or a significant candidate experience issue exists.

## Requisition Overview

| Metric | Current |
| --- | ---: |
| Open requisitions | [Number] |
| High priority requisitions | [Number] |
| Roles interviewing | [Number] |
| Roles at offer stage | [Number] |
| Roles above aging target | [Number] |

### Open Requisitions

| Role | Hiring Manager | Days Open | Pipeline | Status |
| --- | --- | ---: | ---: | --- |
| [Role] | [Manager] | [Days] | [Candidates] | On Track |
| [Role] | [Manager] | [Days] | [Candidates] | At Risk |

## Candidate Pipeline

| Stage | Candidate Count |
| --- | ---: |
| New Applications | [Number] |
| Recruiter Review | [Number] |
| Recruiter Screens | [Number] |
| Hiring Manager Review | [Number] |
| Interviewing | [Number] |
| Final Review | [Number] |
| Offer | [Number] |

## Pipeline Aging

| Stage | Target | Candidates Over Target |
| --- | ---: | ---: |
| Recruiter Review | 2 days | [Number] |
| Hiring Manager Review | 3 days | [Number] |
| Feedback Pending | 1 day | [Number] |
| Final Decision | 2 days | [Number] |
| Offer Approval | 3 days | [Number] |

## Interview Operations

| Metric | Current |
| --- | ---: |
| Interviews scheduled this week | [Number] |
| Interviews requiring reschedule | [Number] |
| Interviewer cancellations | [Number] |
| Average scheduling turnaround | [Days] |
| Upcoming onsite interviews | [Number] |

### Scheduling Issues

| Candidate | Role | Issue | Owner | Next Action |
| --- | --- | --- | --- | --- |
| Candidate A | [Role] | Panel availability | Coordinator | Find alternate time |
|  |  |  |  |  |

## Feedback Overview

| Metric | Current |
| --- | ---: |
| Feedback due | [Number] |
| Feedback complete | [Number] |
| Feedback overdue | [Number] |
| On time completion rate | [Percent] |

### Outstanding Feedback

| Candidate | Interviewer | Interview Date | Due Date | Days Overdue |
| --- | --- | --- | --- | ---: |
| Candidate A | [Name] | [Date] | [Date] | [Number] |
|  |  |  |  |  |

## Workflow Exceptions

Candidate stage counts show pipeline volume. Workflow exceptions show where action is required.

| Candidate | Role | Stage | Outstanding Action | Owner | Due | Days Overdue | Candidate Update Status |
| --- | --- | --- | --- | --- | --- | ---: | --- |
| Candidate A | [Role] | Interview Complete | Interviewer Feedback | [Owner] | [Date] | 2 | Update Due |
| Candidate B | [Role] | Interview Complete | Hiring Decision | [Owner] | [Date] | 1 | Updated |
| Candidate C | [Role] | Final Review | Candidate Communication | Recruiting | [Date] | 1 | Overdue |

### Exception Flags

The dashboard should identify candidates when:

* Interview completed but required feedback is missing
* Feedback completed but hiring decision is overdue
* Decision recorded but candidate communication is overdue
* Candidate remains in a stage beyond its target timeframe
* Next action has no assigned owner
* Next action has no due date

### Operational Reporting

Instead of reporting only:

**7 candidates are in Interview Complete**

A more actionable report would show:

**7 candidates completed interviews**

* 3 progressing normally
* 2 waiting on interviewer feedback
* 1 waiting on hiring manager decision
* 1 candidate update overdue

This allows Recruiting Operations to focus follow-up on the specific point of failure rather than simply reporting pipeline volume.

## Offer Pipeline

| Candidate | Role | Status | Next Action | Owner |
| --- | --- | --- | --- | --- |
| Candidate A | [Role] | Awaiting Approval | Compensation approval | HR |
| Candidate B | [Role] | Candidate Reviewing | Follow up | Recruiter |

### Offer Metrics

| Metric | Current |
| --- | ---: |
| Offers preparing | [Number] |
| Offers extended | [Number] |
| Offers accepted | [Number] |
| Offers declined | [Number] |
| Average approval time | [Days] |

## Upcoming Starts

| New Hire | Role | Start Date | Handoff | Onboarding Status | Risk |
| --- | --- | --- | --- | --- | --- |
| [Employee] | [Role] | [Date] | Complete | Ready | None |
| [Employee] | [Role] | [Date] | Complete | At Risk | Equipment |

## Hiring Manager Actions

| Hiring Manager | Action | Role | Due Date | Status |
| --- | --- | --- | --- | --- |
| [Name] | Review candidates | [Role] | [Date] | Pending |
| [Name] | Submit feedback | [Role] | [Date] | Overdue |

## Candidate Experience Risks

Potential risks may include:

* Excessive rescheduling
* Candidate waiting without an update
* Interview process longer than expected
* Interviewer no show
* Inconsistent interview instructions
* Delayed final decision
* Delayed offer approval

## Operational Risks

| Risk | Impact | Owner | Mitigation |
| --- | --- | --- | --- |
| Limited interviewer availability | Scheduling delays | Hiring Manager | Reserve interview blocks |
| Overdue feedback | Candidate delay | Recruiting | Daily follow up |
| Approval bottleneck | Offer delay | HR / Finance | Escalate aging approvals |

## Recruiting Operations KPIs

| KPI | Target | Current | Trend | Status |
| --- | ---: | ---: | --- | --- |
| Time to schedule | 2 days | [Result] | [Trend] | [Status] |
| Interview reschedule rate | <10% | [Result] | [Trend] | [Status] |
| Feedback within 24 hours | 90% | [Result] | [Trend] | [Status] |
| Offer approval time | 3 days | [Result] | [Trend] | [Status] |
| Handoff within 1 business day | 95% | [Result] | [Trend] | [Status] |

## Weekly Priorities

### Priority 1

**Issue:** [Enter]

**Impact:** [Enter]

**Owner:** [Enter]

**Next Action:** [Enter]

### Priority 2

**Issue:** [Enter]

**Impact:** [Enter]

**Owner:** [Enter]

**Next Action:** [Enter]

### Priority 3

**Issue:** [Enter]

**Impact:** [Enter]

**Owner:** [Enter]

**Next Action:** [Enter]

## Process Improvement Opportunities

| Process | Issue | Improvement | Status |
| --- | --- | --- | --- |
| Interview Feedback | Late submissions | Automated reminder process | Planned |
| Scheduling | Limited availability | Recurring interview blocks | In Progress |
| Handoff | Requests submitted late | Trigger at acceptance | Implemented |

## Weekly Review Checklist

- [ ] Review open requisitions
- [ ] Review stage aging
- [ ] Review interviews requiring scheduling
- [ ] Review upcoming interviews
- [ ] Review missing feedback
- [ ] Review candidates awaiting decisions
- [ ] Review offer approvals
- [ ] Review candidate communication needs
- [ ] Review upcoming start dates
- [ ] Identify blocked actions
- [ ] Escalate significant delays
- [ ] Update process risks

## Leadership Summary

### What's Moving Well

[Enter summary]

### What Needs Attention

[Enter summary]

### Decisions Needed

[Enter summary]

### Upcoming Hiring Milestones

[Enter summary]

## Key Takeaway

A recruiting operations dashboard turns individual hiring activities into one clear view of the recruiting system.

It helps identify bottlenecks earlier, maintain candidate momentum, and give recruiting and hiring leaders visibility into where operational support is needed.
