# Chapter 50. One Line of Business Starved the Rest

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), several lines of business share the model gateway, the workers and the approvers. [Chapter 45](045-one-line-read-another-lines-cases.md) separated their data. This chapter separates their capacity, so that one line's heavy work cannot starve another line's deadline work. It applies from Stage 1 and changes C3, E2, C8 and C6 using the line label (K7).

## 50.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The commercial payments line starts a month-end re-review of 40,000 old cases, and it submits them all at once. The jobs enter the same queue and use the same model quota as the consumer cards line. Within an hour, consumer disputes with 24-hour deadlines are waiting behind commercial re-review jobs that have no deadline. The cards team asks why its agents are slow, and the platform team finds that one line used 80% of the quota.

| Item | Detail |
| --- | --- |
| Symptom | One line's batch work slowed deadline work in other lines |
| Expected behavior | Each line has a guaranteed share for its own deadline work, can borrow spare capacity and cannot take what another line needs |
| Observed behavior | One shared queue and quota, no per-line limits and no view of consumption by line |
| Business exposure | Missed deadlines in an unrelated line; customer harm; disputes between line heads; loss of trust in the platform |
| Urgency | High |
| Accountable executive | The head of platform engineering, with the heads of the lines |
| Components | C3, E2, E3, E9, C6, C8; contracts K7, K8 |

## 50.2 Diagnosis

Ask four questions.

1. **Consumption.** What share of model quota, workers and approvers did each line use, hour by hour?
2. **Priority.** Did work with a deadline and work without one share a queue?
3. **Limits.** Does any rule cap one line's use?
4. **Visibility.** Could line heads see their own use and the use of others?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| No per-line quota | One line's use rises while others fall | C6 by line label |
| Single shared queue | Batch jobs ahead of deadline jobs | E2 queue |
| Batch submitted at once | Large submission at one moment | E1 and E2 logs |
| No priority by deadline | Slack is not considered across lines | E2 ordering |
| No spend or use reporting | Line heads cannot see use | C6 reports |

This is the same noisy neighbour problem that shared platforms meet everywhere. The lines are neighbours on one platform, so the platform has to enforce fair use.

## 50.3 Prescriptive Solution

**Containment.** Pause the batch. Set a temporary cap on the line that submitted it. Release the batch in small groups, outside peak hours.

**Durable fix.** Five parts.

1. **A floor for each line.** C3 and E2 reserve a share of quota, workers and approvers for each line, sized to its planned deadline work. No other line can use a floor.
2. **A shared pool with ceilings.** Capacity above the floors forms a pool. A line can borrow from it up to a ceiling, and it gives it back when others need it.
3. **Batch and deadline lanes.** Work with no deadline goes to a lane that runs in spare capacity or in agreed windows. Work with a deadline keeps its floor.
4. **Fair queuing across lines.** Within the pool, the line that has used the least recently goes first, and slack ([Chapter 47](047-fraud-spike-threatens-deadline.md)) breaks ties.
5. **Visible use and agreed change.** Each line sees its own use and the pool. Large batches are announced on a change calendar, with a size and a window.

Worked example. Assume four lines and a shared limit of 1,500,000 input tokens a minute. At peak, the cards line needs 600,000, commercial payments 250,000, deposits 150,000 and merchant services 150,000, which is 1,150,000 in all, 77% of the limit. The batch adds 1,200,000, so demand is 2,350,000. With one shared queue, each line gets about 64% of its demand, and cards gets about 383,000 against its 600,000 need. Set floors of 650,000, 250,000, 150,000 and 150,000, which is 1,200,000, with 300,000 left in the pool. Cards is now guaranteed more than it needs, and while the other lines are busy the batch can use at most its floor and the pool. The batch is 40,000 cases at nine steps and 5,000 tokens, which is 1.8 billion tokens. At night, when the other lines use about 115,000 between them, the batch can run at about 1,200,000 a minute and finish in about 25 hours, over a weekend, with no effect on deadline work.

**Trade-offs.** Floors hold back capacity that sits idle when a line is quiet, so pool borrowing and the right size of floors matter. Floors need regular review as the lines change.

**Residual risk.** A line can still use its own floor badly. Within a line, [Chapter 47](047-fraud-spike-threatens-deadline.md) sets the order.

**The leadership decision.** Approve the floors and ceilings and the way they are reviewed. Approve the change calendar for large batches. Name an owner for each line's share.

## 50.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Pause the batch, cap the line temporarily and release in groups | Platform with the line head | Deadline work back to normal speed |
| 2 | Tag all usage with the line label | Platform | Every call, worker and approval has a line |
| 3 | Build floors, pool and ceilings in C3 and E2 | Platform | A three-times batch replay leaves other lines at their floors |
| 4 | Add batch and deadline lanes | Platform | Batch work waits for spare capacity |
| 5 | Publish use dashboards by line | Platform | Each line head sees use and the pool |
| 6 | Start the change calendar for large batches | Operations | Large submissions need a booked window |

## 50.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Floors | Time a line's use of its floor was blocked by another line | Zero |
| Deadline work | Deadline steps delayed beyond slack in a batch replay | Zero |
| Attribution | Calls with a line label | 100% |
| Batches | Large batches booked on the calendar | 100% |
| Pool | Pool use above ceilings | Zero |

Sign-off evidence: the floor and ceiling design, a replay with a large batch, the dashboards and the calendar record. After release, review floors every quarter and before known peaks.

## 50.6 Regulatory Lens

- **No rule fixes the shares.** The bank sets its own quotas. What a regulator will test is whether critical operations stay within tolerance when load moves.
- **Critical operations (Cited).** In Australia, an entity must keep critical operations within tolerance levels through disruptions (Prudential Standard CPS 230). A deadline-bound dispute process is a candidate for that list. Checked 11 December 2026.
- **Fair treatment of customers (not checked).** Rules on fair treatment differ by country and line of business. Confirm each with counsel.
- **What this means for design.** A customer in one line should not lose a legal right because of a batch in another. Capacity protects that.
- **What an examiner or auditor will ask for.** The floors, the load tests, the line dashboards and the record of deadlines met under a mixed load.

This section is orientation, not legal advice.

## 50.7 Leadership Directive

> **Directive: every line has a guaranteed share for its deadline work, and no line's batch can take it.**
>
> **Owner:** Head of platform engineering for the shares; each line head for its use and batches.
>
> **Deliver:**
>
> 1. Within 24 hours: the batch paused, capped and released in groups.
> 2. Within one release cycle: line tags, floors, ceilings and lanes.
> 3. Within one quarter: dashboards, the change calendar and a mixed-load replay.
>
> **Escalate immediately if:** a line's deadline work is delayed by another line's use; a large batch is found running with no booked window; or a call is found with no line label.


---

[Previous: Chapter 49](049-token-limits-cap-throughput.md) | [Contents](README.md) | [Next: Chapter 51](051-sanctions-queue-backed-up-in-surge.md)
