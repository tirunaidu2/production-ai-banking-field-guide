# Chapter 31. The Refund Posted but the Card Network Filing Failed

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), one decision often needs effects in two systems: S1 Core banking ledger for the customer's credit and S2 Card processor and network interface for the chargeback or dispute filing. No transaction spans both. This chapter changes E2 so that a failure in the second system is handled by design. It applies from Stage 1 and builds on Chapters 24 and 25.

## 31.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The agent decides to credit a customer provisionally and to file a chargeback against the merchant. The credit posts. The filing call to the card processor is rejected because a field is malformed, and the orchestrator marks the case as failed. The customer holds a credit. The bank has filed nothing, so it cannot recover the money from the merchant. A week later, the filing window is closed.

| Item | Detail |
| --- | --- |
| Symptom | A multi-system action completed in one system and failed in the other, leaving the platform in a half-finished state |
| Expected behavior | Each partial state is a known state with a defined way forward or a defined way back |
| Observed behavior | The case failed with the credit in place and no filing, and nobody was alerted |
| Business exposure | Unrecoverable losses; an inconsistent customer position; missed filing windows |
| Urgency | High |
| Accountable executive | The head of payments operations, with the head of platform engineering |
| Components | E2, E8, S1, S2, C7; contracts K1, K3, K8 |

## 31.2 Diagnosis

Ask four questions.

1. **Position.** For this case, which effects happened in which system?
2. **Cause.** Why did the second step fail: bad data, a rule, an outage or a timeout?
3. **Options.** Can the second step be fixed and repeated, or must the first be undone?
4. **Clock.** What deadline applies to completing the second step, and how much is left?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| No compensation defined | The workflow has no step to undo the credit | E2 workflow definition |
| Failure marked terminal | The case is closed as failed with effects in place | E2 case states |
| Validation only at the second system | Bad data was found after the first effect | E8 call log |
| No alert on partial state | Nothing flagged the mismatch | Monitoring |
| Order of steps | The irreversible effect ran first | Workflow design |

The order of steps often decides the outcome. If the step that can fail runs before the step that is hard to undo, the problem never arises.

## 31.3 Prescriptive Solution

**Containment.** Find every case with a credit and no filing, repair the filing where the window is still open, and decide the rest by exception with a person. Alert on any case in a partial state.

**Durable fix.** Five parts.

1. **A saga with named states.** The workflow lists every combination of effects, such as credit posted and filing pending, and defines the next step for each.
2. **Compensating actions.** Each effect has a defined undo, such as reversal of a provisional credit, with its own limits and approvals. Some effects cannot be undone, and the workflow says so.
3. **Order for safety.** Validate everything, then run the step most likely to fail or hardest to reverse, then the easy-to-reverse step. Where possible, check the second system's rules before the first effect.
4. **Partial state is a first-class case state.** A case with effects in only one system is visible, has an owner, carries a deadline and appears on a dashboard.
5. **Reconciliation.** A scheduled comparison between S1, S2 and C7 finds partial states the workflow did not catch.

Worked example. At 4,800 money actions a day (A1 and A8), if 0.2% of them involve a second leg that fails, 4,800 x 0.002 is about 10 half-finished cases a day. If they are found only in a weekly review, each has waited an average of 3.5 days, and some will have passed a filing window. With partial states alerted at once, each has an owner within the hour.

**Trade-offs.** Defining every partial state and compensation takes design time and sometimes needs the processor to expose pre-validation. Reversing a provisional credit raises customer-treatment questions that compliance must settle in advance.

**Residual risk.** Some effects, such as a payment that has left the bank, cannot be reversed. The platform must say which, and route to people early.

**The leadership decision.** Approve the order of steps for each multi-system action. Approve which compensations the platform may run without a person. Set the alert time for partial states.

## 31.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Find and repair cases with a credit and no filing | Payments operations | List closed with decisions recorded |
| 2 | Document every multi-system action, its states and compensations | Platform with operations | State table approved by the owner |
| 3 | Reorder steps for safety and add pre-validation | Platform with processor liaison | Bad data caught before the first effect |
| 4 | Add partial states, owners and deadlines to the case model | Platform | Dashboard lists them |
| 5 | Build compensating actions with approvals | Platform with compliance | A seeded failure unwinds correctly |
| 6 | Schedule reconciliation between S1, S2 and C7 | Platform with finance | Differences reported within the agreed interval |

## 31.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| State coverage | Multi-system actions with every partial state defined | 100% |
| Seeded failure | Second-leg failures that ended in a defined state | 100% |
| Alerting | Partial states alerted within the agreed time | 100% |
| Compensation | Seeded unwinds that left both systems consistent | 100% |
| Reconciliation | Differences found and owned within the agreed interval | 100% |

Sign-off evidence: the state and compensation table, failure injection results for each second leg and a reconciliation report. After release, run failure injection on every release.

## 31.6 Regulatory Lens

- **The credit has its own rules (Cited).** Under US Regulation E, a provisional credit is given within ten business days if the investigation is not complete, and the investigation can run to 45 or 90 days (12 CFR 1005.11). The credit is a legal step with its own clock, so reversal is not a technical rollback. Checked 11 December 2026.
- **Network deadlines (not checked).** The filing window is set by card network rules this guide has not reviewed. Confirm the limits from the scheme documents your bank holds, and put them in K8.
- **What this means for design.** Any compensation that withdraws money from a customer needs a policy decision made in advance, with compliance and legal review.
- **What an examiner or auditor will ask for.** How partial states are detected, how fast they are resolved, and who approved the compensation rules.

This section is orientation, not legal advice. Chapters 2 and 4 hold the regional rules.

## 31.7 Leadership Directive

> **Directive: no multi-system action may end in a state that nobody owns.**
>
> **Owner:** Head of payments operations for the state table; head of platform engineering for the workflow and monitoring.
>
> **Deliver:**
>
> 1. Within 7 days: every partial case found and decided, and alerts live for new ones.
> 2. Within one quarter: the state and compensation table, safe step order and reconciliation.
> 3. Before any new multi-system action: its states and failure tests approved.
>
> **Escalate immediately if:** a case is found with effects in one system only for longer than the agreed time; a filing window is missed because of a partial state; or a compensation runs without its approval.


---

[Previous: Chapter 30](030-duplicate-and-out-of-order-events.md) | [Contents](README.md) | [Next: Chapter 32](032-cannot-tell-whether-agent-is-better.md)
