# Chapter 30. Duplicate and Out-of-Order Events Created Duplicate Cases

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E1 Event Ingress receives claims, alerts and updates from channels and from S2 Card processor and network interface, and hands them to E2 Workflow Orchestrator. Most delivery systems promise at-least-once delivery, which means a message can arrive twice and in a different order from the one in which it was sent. This chapter changes E1. It applies from Stage 1.

## 30.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A customer reports a card dispute in the app, then phones, then sends an email. Three cases open. Separately, the card processor re-sends an event after a timeout, and a reversal notice arrives before the original transaction event. The platform opens two cases for the same dispute, and processes the reversal against a transaction it does not yet know. Two agents then each decide a refund on the same loss.

| Item | Detail |
| --- | --- |
| Symptom | One real-world event produced several cases, or arrived in an order the platform could not process |
| Expected behavior | Each real-world event creates one case, and events are applied in a defined order regardless of arrival order |
| Observed behavior | Duplicates created parallel cases, and an early reversal was dropped |
| Business exposure | Double refunds; wasted capacity; clocks started from the wrong time; unmatched reversals |
| Urgency | High |
| Accountable executive | The head of platform engineering, with the head of payments operations |
| Components | E1, E2, S2, S7, C7; contracts K1, K8 |

## 30.2 Diagnosis

Ask four questions.

1. **Identity.** What makes two incoming messages the same event: an identifier, a combination of fields, or a guess?
2. **Delivery.** Does the source deliver at least once, at most once or exactly once, and does it retry?
3. **Order.** What guarantees exist about order, and what does the platform do when an event arrives early?
4. **Clock.** Which time starts the case clock: first notice, case creation or last update?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| No event identifier used | Same event content appears as separate cases | E1 intake logs |
| Multiple channels, no link | One customer, one loss, several cases | S7 channel records |
| Retry duplicates | Identical payloads seconds apart | S2 delivery logs |
| Out-of-order arrival | A reversal before its original | E1 sequence |
| Clock from creation time | Case clock starts later than the first notice | K8 source field |

The last cause is easy to miss. A deadline that runs from the customer's first notice is shortened by every minute the platform spends deciding that two messages are one case.

## 30.3 Prescriptive Solution

**Containment.** Merge duplicate open cases by confirmed link ([Chapter 15](015-customers-merged-and-split.md)), keeping the earliest receipt time as the clock start. Hold any second refund on a loss that already has one.

**Durable fix.** Five parts.

1. **Deduplicate on identifiers.** E1 stores the identifier of every processed event and ignores a repeat, so delivery at least once becomes processing once.
2. **One case per loss.** Claims from different channels link to one case through the resolution rules of [Chapter 15](015-customers-merged-and-split.md), using the transaction reference, and a person confirms uncertain links.
3. **Sequence and buffer.** Events carry a sequence or timestamp from the source. An event that arrives before its predecessor is held for a short period and applied in order, and then escalated if the gap does not close.
4. **Clock from first notice.** K8 starts from the earliest receipt time across all channels and all duplicates.
5. **Idempotent handlers.** Each handler is safe to run twice, using the keys of [Chapter 24](024-timeout-after-payment-posted.md).

Worked example. Suppose 1% of 12,000 daily events arrive twice, which is 120 duplicates. Without deduplication, 120 extra cases a day compete for capacity, and each can produce a second refund decision. With identifier-based deduplication, they never become cases. Add the cross-channel duplicates: if 3% of customers use a second channel, that is 360 claims a day that must link to an existing case and carry its earlier clock start.

**Trade-offs.** Buffering out-of-order events adds delay. Linking across channels needs the resolution service of [Chapter 15](015-customers-merged-and-split.md) and review capacity for uncertain links.

**Residual risk.** A source with no stable identifiers forces fuzzy matching, which makes mistakes in both directions. Push the source for identifiers and treat fuzzy matches as candidates.

**The leadership decision.** Approve the rule that the clock starts at first notice. Require event identifiers from every source. Set the buffering limit for early events.

## 30.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Merge duplicate open cases and hold second refunds | Payments operations | No open case pair for one loss |
| 2 | Store processed event identifiers and ignore repeats | Platform | A replayed event creates nothing |
| 3 | Link claims across channels by transaction reference | Platform with customer data | Cross-channel test passes |
| 4 | Add sequencing, buffering and escalation for early events | Platform | A seeded early reversal is applied in order |
| 5 | Start K8 from the earliest receipt time | Platform | Clock equals first notice in tests |
| 6 | Make handlers safe to repeat | Platform | Replay produces no second effect |

## 30.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Deduplication | Replayed events that created a case or an effect | Zero |
| Cross-channel | Seeded multi-channel claims that became one case | 100% |
| Ordering | Seeded early events applied in the correct order | 100% |
| Clock | Cases with a clock start equal to first notice | 100% |
| Second refund | Losses with more than one refund | Zero |

Sign-off evidence: the event identifier policy by source, a replay test, a cross-channel test, an out-of-order test and a clock audit. After release, track the duplicate rate by source every week.

## 30.6 Regulatory Lens

- **Clocks run from notice (Cited).** The US Regulation E timeline for investigating an error runs from the institution's receipt of notice of the error (12 CFR 1005.11). Checked 11 December 2026.
- **Attempts count too (Cited).** The FATF standard covers reporting of attempted transactions as well as completed ones (Financial Action Task Force, n.d., Recommendation 20). Duplicate suppression must not discard a distinct attempt. Checked 11 December 2026.
- **What this means for design.** Deduplication is a control with two failure modes: merging two real events and splitting one. Both need evidence.
- **What an examiner or auditor will ask for.** How the clock start is set, how duplicates are identified, and sample cases with several channels.

This section is orientation, not legal advice.

## 30.7 Leadership Directive

> **Directive: one real-world event creates one case, and its clock starts at first notice.**
>
> **Owner:** Head of platform engineering for intake; head of payments operations for case linking.
>
> **Deliver:**
>
> 1. Within 7 days: duplicate open cases merged and a hold on second refunds.
> 2. Within one release cycle: identifier deduplication, sequencing and the first-notice clock.
> 3. Within one quarter: cross-channel linking and replay tests in the release gate.
>
> **Escalate immediately if:** a loss is found with two refunds; a case clock is found to start after first notice; or an out-of-order event is found dropped.


---

[Previous: Chapter 29](029-approval-arrived-after-case-changed.md) | [Contents](README.md) | [Next: Chapter 31](031-refund-posted-filing-failed.md)
