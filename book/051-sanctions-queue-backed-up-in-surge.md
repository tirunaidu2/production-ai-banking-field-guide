# Chapter 51. The Sanctions Screening Queue Backed Up During a Payments Surge

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), a credit, refund or payment instruction that the platform prepares cannot post until the bank's sanctions screening service has cleared the parties. That service sits behind E8 Tool Gateway, and it was sized for normal volume. About 40% of cases need a refund or credit decision, which is 4,800 a day (A8), and in a surge it is three times that. This chapter covers a control that must not be skipped, however long its queue. It applies from Stage 1 and changes E8, C2, E2 and the contract for K5 tools.

## 51.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

In a surge, credit instructions arrive at the screening service three times faster than it can answer. The queue grows by the hour. Calls from E8 begin to time out. A supervisor, worried about deadlines, proposes two shortcuts: to treat a timeout as a clear result for credits under a set value, and to skip screening for parties the bank has seen before. A developer, trying to help, has already set the timeout handler to retry and, after three retries, to proceed.

| Item | Detail |
| --- | --- |
| Symptom | A screening queue that grows during a surge, timeouts, and pressure to proceed without a result |
| Expected behavior | No instruction posts without a valid screening result. The queue is managed by capacity, reuse and priority, never by skipping |
| Observed behavior | A timeout handler that proceeded, and proposals to skip |
| Business exposure | Payments to or for a sanctioned party; regulatory penalties; loss of banking relationships; reputational harm |
| Urgency | Critical |
| Accountable executive | The head of sanctions compliance, with the head of platform engineering |
| Components | E8, C2, E2, E9, C7, S5; contracts K3, K5 |

## 51.2 Diagnosis

Ask four questions.

1. **Path.** Is a valid screening result a hard precondition for every instruction that moves money, or can any path proceed without one?
2. **Handler.** What does each tool do on a timeout: stop, retry, or proceed?
3. **Load.** How many screens are needed per case, how many parties repeat across cases, and how fast does the service answer at each load?
4. **Hits.** How many potential matches arrive, and who clears them?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Fail-open handler | Instructions posted with no result after a timeout | E8 code and C7 records |
| Screening only at the end | Screens requested when the instruction is ready, not when the case opens | E2 workflow |
| No reuse of results | The same party is screened again for every case | Screening logs |
| Fixed service capacity | Latency rises with load | Service metrics |
| Hit queue too small | Potential matches wait for analysts | Analyst queue |

A control that fails open under load is a control that works only when it is not needed. The design question is how to keep the control and still meet the deadline.

## 51.3 Prescriptive Solution

**Containment.** Make screening a hard precondition: any timeout or error stops the instruction and holds the case. Do not adopt any proposal to proceed without a result. Move deadline cases to the front of the screening queue.

**Durable fix.** Five parts.

1. **A hard gate.** The K5 contract for every money-moving tool requires a screening result in K3 with its list version and time. C2 refuses the call without it, and E8 cannot post on a timeout.
2. **Screen early.** The screening request is sent when the case opens and when parties are known, so that the answer is ready when the instruction is.
3. **Reuse within strict limits.** A clear result can be reused for the same party and details, against the same list version, for a short time set by the head of sanctions compliance. A change in the list or the party details forces a new screen.
4. **Capacity and priority.** The screening service has a surge plan, with capacity that can grow in hours, and its queue orders work by deadline slack ([Chapter 47](047-fraud-spike-threatens-deadline.md)).
5. **Hits are people's work.** Potential matches go to trained analysts with their own queue and capacity plan. The matching rules are not loosened to clear a queue.

Worked example. Credits needing a screen are 4,800 a day normally (A8), which over eight hours is 10 a minute, and the service handles 15 a minute. In a surge, they are 14,400 a day, which is 30 a minute, so the queue grows by 15 a minute, which is 900 an hour and 7,200 over a working day. Assume that, because many cases involve the same merchants and details, 70% of screens are repeats against the same list version inside the validity period. Only 4,320 a day need a new screen, which is 9 a minute, 60% of capacity. If 0.5% of screens produce a potential match, hits fall from 72 a day to about 22, and the analyst team can clear them. The queue no longer grows, and nothing posts without a result.

**Trade-offs.** Early screening spends capacity on cases that may not end in a credit. A short reuse period gives up some saving for safety. A hard gate will hold some customers' credits longer than they would like during a surge.

**Residual risk.** If the screening service is down, credits wait. The surge runbook ([Chapter 47](047-fraud-spike-threatens-deadline.md)) decides which remedies can still be given, and the compliance officer decides on any exception, not engineering.

**The leadership decision.** Approve the hard gate and the rule that no timeout counts as a clear. Fund surge capacity for the screening service and its analysts. Set the reuse period.

## 51.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Change all handlers to hold the case on timeout and error | Platform | No instruction posts without a result in a fault test |
| 2 | Put the screening result into the K5 contract and enforce it in C2 | Platform with sanctions compliance | Call refused without a result |
| 3 | Request screens at case open and when parties change | Platform | Results ready before instructions in a replay |
| 4 | Add result reuse keyed by party, details and list version | Platform with compliance | Reuse rules approved and tested |
| 5 | Add a surge plan for the service and its analysts | Sanctions compliance | Capacity reaches plan in a rehearsal |
| 6 | Order the screening queue by deadline slack | Platform | Deadline cases pass first in a three-times replay |

## 51.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Gate | Instructions posted without a valid result in fault tests | Zero |
| Timeouts | Timeouts treated as a clear | Zero |
| Reuse | Reused results with a changed list version or party detail | Zero |
| Capacity | Peak use of the screening service in a three-times replay | At or under the target, such as 80% |
| Hits | Potential matches waiting beyond the agreed time | Zero |

Sign-off evidence: fault tests for every money-moving tool, the reuse rules, the surge replay and the analyst queue report. After release, repeat the fault tests on every release.

## 51.6 Regulatory Lens

- **United States (Cited).** The sanctions authority's framework for compliance programs lists management commitment, risk assessment, internal controls, testing and auditing, and training as essential components (Office of Foreign Assets Control, n.d., Appendix A to 31 CFR Part 501). A control that fails open under load is an internal control failure. Checked 11 December 2026.
- **Other regimes (not checked).** The United Kingdom, the European Union, the United Nations and other countries each have lists and rules. Confirm each with counsel.
- **What this means for design.** The deadline clock and the sanctions control do not trade. The platform meets both, or it holds the case and uses the remedy rules for the deadline.
- **What an examiner or auditor will ask for.** The fault test results, the list version and time on every result, the reuse rules and the evidence that no timeout was treated as a clear.

This section is orientation, not legal advice.

## 51.7 Leadership Directive

> **Directive: no instruction posts without a valid screening result, and no timeout, deadline or queue length counts as one.**
>
> **Owner:** Head of sanctions compliance for rules, reuse and analysts; head of platform engineering for the gate.
>
> **Deliver:**
>
> 1. Within 24 hours: every handler holds the case on timeout and error.
> 2. Within one release cycle: the gate in K5, early screening, reuse rules and deadline ordering.
> 3. Within one quarter: a rehearsed surge plan for the service and analysts.
>
> **Escalate immediately if:** an instruction is found posted without a result; a timeout handler is found to proceed; or a reused result is found against a changed list version.


---

[Previous: Chapter 50](050-one-line-starved-the-rest.md) | [Contents](README.md) | [Next: Chapter 52](052-deadline-clock-ignored-holiday.md)
