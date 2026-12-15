# Chapter 48. The Approval Queue Holds Eight Hundred Credits

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E9 Approval Service puts a person in front of decisions the policy does not allow an agent to make alone. Roughly 18% of new cases need approval (A3), and the team that can approve a credit is smaller than the team that can approve other things. [Chapter 29](029-approval-arrived-after-case-changed.md) covered approvals that arrive after a case has changed and [Chapter 34](034-reviewers-approve-without-reading.md) covered reviewers who approve without reading. This chapter covers the queue between them. It applies from Stage 1 and changes E9, C2 and C8.

## 48.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

During a surge, a dashboard shows 800 credits waiting for approval. Most need a person with authority to approve a credit of that size, and the six people with that authority are all in one time zone, where it is the middle of the night. A supervisor, under pressure to clear the queue, asks the approvers to approve in bulk. Some approvals are given within seconds of opening a case, and several are for cases that have changed since the agent prepared them.

| Item | Detail |
| --- | --- |
| Symptom | A queue of credits waiting for a scarce level of authority, growing during a surge, with pressure to approve faster |
| Expected behavior | Approval capacity matches demand by level and by time zone, the queue is ordered by deadline, and speed never replaces the review |
| Observed behavior | One small pool of approvers, no deputies, no ordering by deadline and bulk approvals that skipped the review |
| Business exposure | Missed credit deadlines; approvals that did not review the case; errors and fraud passed by a rushed control |
| Urgency | High |
| Accountable executive | The head of payments operations, with the head of risk |
| Components | E9, C2, C8, C7, E2; contracts K6, K8 |

## 48.2 Diagnosis

Ask four questions.

1. **Level.** Which authority level does each waiting credit need, and how many people hold it?
2. **Time.** When is each approver available, and how many hours a day is that level staffed in each region?
3. **Order.** Does the queue order by deadline, value or arrival?
4. **Quality.** How long did approvers spend on each approval, and how many were given on a changed case?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Scarce authority level | A few people can approve most of the waiting items | C8 entitlements |
| No coverage across time zones | Queue age grows overnight | E9 queue metrics |
| Everything routed to a person | Low-risk credits wait with high-risk ones | C2 approval rules |
| Queue order by arrival | Cases near their deadline wait behind others | E9 ordering |
| Pressure to clear | Approval times collapse when the queue is long | C7 approval records |

The queue is a symptom of a design that sends too many decisions to too few people. The fix is to send the right decisions to the right people, not to approve faster.

## 48.3 Prescriptive Solution

**Containment.** Order the queue by deadline. Call in trained deputies with the right authority. Forbid bulk approval and require the case view to open before any approval can be recorded.

**Durable fix.** Five parts.

1. **Right-size the tiers.** C2 reviews which credits need the scarce level. Low-risk, low-value credits with a clean profile move to a lower level with sampled review ([Chapter 46](046-fraud-rings-probed-agent.md)), and the scarce level keeps the credits that need it.
2. **Coverage by time and region.** Each authority level has a roster with named deputies across time zones, so that the level is available whenever credits arrive.
3. **Order by deadline.** E9 orders the queue by remaining time to deadline, with high-risk items flagged but not allowed to jump an item that will breach.
4. **Expiry escalates.** An approval that waits past a limit goes to the next level or a deputy, and it is never approved by default.
5. **Review that is real.** Approval requires the evidence view, a minimum read time and a re-check that the case has not changed since it was prepared ([Chapter 29](029-approval-arrived-after-case-changed.md)). Time to approve is monitored for signs of rubber-stamping ([Chapter 34](034-reviewers-approve-without-reading.md)).

Worked example. Of the 2,160 cases a day that need approval (A3), assume 15% need the scarce credit level, which is 324 a day. Six approvers each handle 55 a day, which is 330, so the margin is thin. In a surge of 36,000 cases a day (A2), 18% need approval, which is 6,480, and 15% of them need the scarce level, which is 972 a day. The gap is 642 a day, so 800 credits are waiting in about 1.25 days. Adding six trained deputies doubles capacity to 660, which is still 312 short. Moving 40% of the scarce-level credits to a lower level, which is about 389, leaves 583 for the scarce level, below the 660 capacity. The queue clears, and the lower-level credits are sampled for review.

**Trade-offs.** Moving credits to a lower level accepts a little more risk on small, clean cases in return for time on large or doubtful ones. Deputies need training and authority that is real and recorded.

**Residual risk.** A surge larger than the plan still outruns the people. The surge runbook ([Chapter 47](047-fraud-spike-threatens-deadline.md)) sets when to change the tiers or to apply the remedy valve.

**The leadership decision.** Approve the tier changes and sampling, the roster with deputies and the rule that no queue length justifies approval without review.

## 48.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Order the queue by deadline, forbid bulk approval and require the case view | Platform | Approval cannot be recorded without a view |
| 2 | Name and train deputies at each level | Operations | Roster covers all hours in each region |
| 3 | Re-tier low-risk credits with sampled review | Risk with platform | New rules live, sample running |
| 4 | Add escalation on expiry | Platform | Expired items go to the next level and none auto-approve |
| 5 | Re-check the case at approval time | Platform | Changed cases force a refresh before approval |
| 6 | Monitor approval time and rubber-stamping signals | Quality | Alerts live |

## 48.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Coverage | Hours each level is staffed in each region | All hours that credits arrive |
| Queue age | Credits waiting beyond the age limit | Zero in a three-times replay |
| Ordering | Items released out of deadline order | Zero outside stated exceptions |
| Expiry | Approvals recorded by default after a wait | Zero |
| Review | Approvals on a changed case or under the minimum read time | Zero |

Sign-off evidence: the roster, the tier change analysis, a three-times replay of the queue, the approval time distribution and the sampled review results. After release, review the roster and tiers every quarter.

## 48.6 Regulatory Lens

- **Credit deadlines (Cited).** In the United States, a provisional credit for an electronic fund transfer error is due within 10 business days if the investigation is not complete (12 CFR 1005.11). In the United Kingdom, an unauthorised payment is generally refunded by the end of the next business day (Payment Services Regulations 2017, regulation 76). Checked 11 December 2026.
- **Controls must work as designed.** Rules on approval authority and review are internal control matters. An examiner will test whether people approved what they were authorised to approve, and whether the review was real.
- **What this means for design.** A queue that clears by approving without review has traded a deadline problem for a control failure. Capacity must come from tiers, coverage and deputies.
- **What an examiner or auditor will ask for.** Approval authority records, the roster, approval times and the sample of review results.

This section is orientation, not legal advice.

## 48.7 Leadership Directive

> **Directive: queue length never justifies approval without review, and every approval level has coverage and a deputy in every hour that credits arrive.**
>
> **Owner:** Head of payments operations for the roster; head of risk for the tiers and sampling.
>
> **Deliver:**
>
> 1. Within 24 hours: deadline ordering, the case view requirement and no bulk approval.
> 2. Within one release cycle: named deputies, escalation on expiry and the changed-case check.
> 3. Within one quarter: re-tiered credits with sampled review and a rehearsed three-times queue.
>
> **Escalate immediately if:** an approval is found recorded without the case view or on a changed case; an item is found auto-approved after waiting; or a credit approval level has an hour with no coverage.


---

[Previous: Chapter 47](047-fraud-spike-threatens-deadline.md) | [Contents](README.md) | [Next: Chapter 49](049-token-limits-cap-throughput.md)
