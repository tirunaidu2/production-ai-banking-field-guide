# Chapter 47. A Fraud Spike Threatens the Investigation Deadline

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), every case carries a Deadline (K8) derived from the regime that governs it. The platform was sized for 12,000 new disputes a day (A1) and tested to 36,000 (A2). This chapter covers what happens when a fraud event, not a planning assumption, sets the arrival rate. It applies from Stage 1 and changes E1, E2, C2 and the clock service behind K8.

## 47.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A card-testing attack hits a group of merchants. Within hours, customers report unrecognised charges, and new disputes arrive at three times the normal rate. They keep arriving for three days. The platform accepts every case and works them in the order they arrived. On the fourth day the operations lead sees that the oldest cases are approaching their investigation deadline while newer cases, which have days of slack, are being worked first in some queues. The projected number of missed deadlines is in the thousands.

| Item | Detail |
| --- | --- |
| Symptom | Arrivals far above capacity, with cases worked in arrival order and deadlines approaching unseen |
| Expected behavior | Work is ordered by deadline and effort, related cases are handled together, and the bank sees a projected breach days before it happens |
| Observed behavior | First-in, first-out queues, one investigation per case, and no forward view of breaches |
| Business exposure | Missed investigation deadlines across thousands of customers; forced credits; regulatory findings; customer harm during the spike |
| Urgency | Critical |
| Accountable executive | The head of payments operations, with the head of fraud |
| Components | E1, E2, E3, C2, C6, C7, S4; contracts K1, K8 |

## 47.2 Diagnosis

Ask four questions.

1. **Arrival.** How many cases arrived per day, and how many share a common cause such as one merchant, one compromised card range or one attack?
2. **Order.** In what order does each queue release work, and does that order consider the deadline?
3. **Effort.** Is a case that belongs to a known fraud event investigated from scratch?
4. **Sight.** Can anyone see how many open cases will miss their deadline at the current rate?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| First-in, first-out ordering | Cases with little slack wait behind cases with a lot | E2 queue configuration |
| No grouping of related cases | Many cases cite the same merchant or card range | S4 alerts and K1 fields |
| Fixed capacity | Worker counts, model quota and approvers cannot grow in hours | Platform and staffing settings |
| Deadline held per case but not projected | No report of projected breaches | C6 dashboards |
| Surge work crowds out deadline work | Other case types consume the same capacity | E2 priorities |

Surges tend to come from one cause, and that is both the risk and the opportunity. Thousands of customers who lost money to one event are one problem with thousands of victims.

## 47.3 Prescriptive Solution

**Containment.** Switch every queue to order by remaining time to deadline. Pause low-urgency work such as backlog clean-up. Ask the head of fraud to name the event so that related cases can be grouped.

**Durable fix.** Five parts.

1. **Order by slack.** E2 releases work by the time left to the deadline minus the expected effort, so that the cases closest to breach are worked first.
2. **Group by cause.** When S4 or an analyst names a fraud event, cases linked to it are put in a group. The group is investigated once, the findings apply to every member and a sample of members is checked individually.
3. **Project breaches.** C6 shows, every hour, how many open cases will miss their deadline at the current throughput, by regime and by region.
4. **Elastic capacity.** Workers, model quota and trained staff can grow within hours on a pre-approved plan. A surge runbook sets the triggers (Chapters 49 and 50).
5. **A remedy valve.** For regimes that allow it, a provisional credit can be issued when a case cannot be decided in time. Fraud sets limits by value and risk so that the valve does not become the attack's second payday.

Worked example. Normal arrivals are 12,000 a day (A1) and the surge brings 36,000 a day for three days. Assume that capacity is 15,000 case-equivalents a day. Worked one by one, the backlog grows by 21,000 a day, which is 63,000 after three days. Spare capacity after the surge is 3,000 a day, so clearing takes 21 days, longer than the roughly 14 calendar days in ten business days. Now assume that 24,000 of the daily arrivals are linked to named events and that a grouped case costs 20% of the effort of a single one. Daily effort is 12,000 plus 4,800, which is 16,800, so the gap is 1,800 a day, a backlog of 5,400 after three days that clears in under two days. With 20% elastic capacity, which is 18,000, there is no backlog at all.

**Trade-offs.** Grouping risks a wrong group decision applying to a case that differs, so the sample check and an easy way to remove a case from a group matter. A provisional credit trades deadline risk for fraud risk.

**Residual risk.** A surge that mixes several causes, or that has no clear cause, grows faster than grouping can handle. The elastic plan and the valve carry that case.

**The leadership decision.** Approve ordering by slack for every queue. Approve the surge runbook, including pre-authorised extra capacity and provisional credit limits.

## 47.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Switch queues to order by slack and pause low-urgency work | Platform with operations | Ordering live, verified on a sample |
| 2 | Build event grouping from S4 and analyst input | Fraud with platform | Linked cases carry a group identifier |
| 3 | Add group investigation with sampled member checks | Platform | A group decision applies to members with an audit trail |
| 4 | Add the hourly breach projection | Platform | Projection matches a replayed surge |
| 5 | Write and rehearse the surge runbook with triggers | Operations | Rehearsal reaches full surge capacity in the agreed time |
| 6 | Set provisional credit limits by value and risk | Fraud with compliance | Limits approved and enforced in C2 |

## 47.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Ordering | Cases released out of slack order in a replay | Zero outside stated exceptions |
| Grouping | Cases in a named event that are grouped | At or above the target fraud sets |
| Projection | Error between projected and actual breaches in a replay | Within the agreed margin |
| Capacity | Time to reach surge capacity in a rehearsal | At or under the plan |
| Deadlines | Cases decided inside their deadline in a three-times replay | At or above the board's tolerance |

Sign-off evidence: a replay of a three-day surge at 36,000 cases a day, the grouping accuracy report, the projection report and the rehearsal record. After release, rehearse the runbook every six months.

## 47.6 Regulatory Lens

- **United States, Regulation E (Cited).** For electronic fund transfer errors, the institution generally must investigate within 10 business days, and if it cannot finish, it must provisionally credit the account within that period and may then take up to 45 days, or 90 days in some cases (12 CFR 1005.11). Billing errors on credit cards follow Regulation Z, section 1026.13, which has its own clocks. Checked 11 December 2026.
- **United Kingdom (Cited).** An unauthorised payment must generally be refunded by the end of the next business day unless there are reasonable grounds to suspect customer fraud (Payment Services Regulations 2017, regulation 76). For authorised push payment scams, the Payment Systems Regulator's Faster Payments rules set a five business day reimbursement clock with stop-the-clock provisions, a decision within 35 business days and a cap of 85,000 pounds. Checked 11 December 2026.
- **European Union (Cited).** Article 73 of the second Payment Services Directive sets a duty to refund unauthorised payments promptly. Checked 11 December 2026.
- **What this means for design.** A surge is the situation in which clocks matter most, and a platform that only meets them on an average day is not compliant. Design for the day the clocks are tested.
- **What an examiner or auditor will ask for.** The ordering rule, the projection reports, the surge rehearsal results, the provisional credit records and the list of cases decided late with reasons.

This section is orientation, not legal advice. Chapters 2 and 11 hold the regional rules.

## 47.7 Leadership Directive

> **Directive: in a surge, the nearest deadline decides what is worked next, and the bank knows days in advance which deadlines it will miss.**
>
> **Owner:** Head of payments operations for the runbook and capacity; head of fraud for grouping and credit limits.
>
> **Deliver:**
>
> 1. Within 24 hours: queues ordered by slack and low-urgency work paused.
> 2. Within one release cycle: event grouping, the breach projection and the provisional credit limits.
> 3. Within one quarter: the surge runbook rehearsed to full capacity.
>
> **Escalate immediately if:** the projection shows any case that will miss a regulatory deadline; a group decision is found applied to a case that differs from the group; or surge capacity cannot be reached inside the plan.


---

[Previous: Chapter 46](046-fraud-rings-probed-agent.md) | [Contents](README.md) | [Next: Chapter 48](048-approval-queue-eight-hundred-credits.md)
