# Chapter 29. The Approval Arrived After the Case Had Changed

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E9 Approval Service collects a person's decision on cases that need one (contract K6). In the baseline, 18% of cases need approval (A3) and approvers can handle 9,600 a day (A4). This chapter binds an approval to exactly what the approver saw. It applies from Stage 1 and changes E9 and E8.

## 29.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

An approver opens a proposed refund of 1,250.00 at 09:00 and approves it at 16:40 after a long queue. At 14:00, new evidence changed the proposal: the amount is now 2,500.00 and a financial crime alert was linked to the customer. The approval record shows a case identifier and the word approved. The gateway sees an approval attached to the case and commits the new, larger refund.

| Item | Detail |
| --- | --- |
| Symptom | An approval was applied to a proposal that was different from the one the approver saw |
| Expected behavior | An approval covers one exact proposal, expires, and is void if anything material changes |
| Observed behavior | The approval was linked to the case and not to the proposal |
| Business exposure | Unapproved amounts and actions committed; approvals that do not support the decision; oversight that exists only on paper |
| Urgency | High |
| Accountable executive | The head of payments operations, with the head of platform engineering |
| Components | E9, E8, C2, C7; contracts K3, K6 |

## 29.2 Diagnosis

Ask four questions.

1. **Binding.** What exactly does an approval refer to: a case, a proposal or a version?
2. **Change.** What changed between presentation and approval, and when?
3. **Age.** How long do approvals stay valid?
4. **Display.** Did the approver see the facts that drove the decision, including the later changes?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Approval keyed to the case | Approval record has no proposal reference | K6 definition |
| No expiry | Approvals older than a day are accepted | E9 configuration |
| No change detection | Case changed with no effect on an open approval | E2 events |
| Approver sees a summary | Screen shows the agent's text and not the underlying facts | E9 interface |
| Queue delay | Long gaps between presentation and decision | E9 queue statistics |

The cause behind all of these is a mismatch of identity. People think they approved a decision, and the system recorded that they approved a case.

## 29.3 Prescriptive Solution

**Containment.** Require the gateway to compare the amount and action with the approval before every commit, and hold any mismatch. Review recent commits where the case changed after approval was requested.

**Durable fix.** Five parts.

1. **Approve a proposal, by hash.** A proposal is a fixed record of the action, amount, accounts and the facts it relied on. The approval carries a hash of it, and E8 refuses to commit anything that does not match.
2. **Material changes void approvals.** A change to amount, action, linked alerts, restrictions or evidence moves the proposal back to pending and notifies the approver.
3. **Expiry.** Approvals expire after a set period that depends on the action's risk.
4. **Show the facts.** The approver sees the structured facts and the current state, not only the agent's summary, with a visible marker of what changed since the proposal.
5. **Record what was shown.** The record keeps what the approver saw at the time.

Worked example. At 18% approval share, 12,000 cases give 2,160 approvals a day. If 3% of them change materially between presentation and decision, 2,160 x 0.03 is about 65 stale approvals a day. Without binding, 65 decisions a day rest on an approval for something else. With binding, they go back to the queue, which adds 65 reviews to a capacity of 9,600, under 1% extra load.

**Trade-offs.** Voiding approvals adds review work and annoys approvers when changes are trivial. A clear definition of material change reduces noise.

**Residual risk.** An approver can still approve without reading, a problem Part VI treats under oversight quality. Binding makes the record accurate and does not make the review thoughtful.

**The leadership decision.** Approve the material change list by action type. Set expiry periods by risk. Require that the commit match the approved hash.

## 29.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Add the commit-time comparison and review recent mismatches | Platform with operations | Mismatches held and reviewed |
| 2 | Define the proposal record and its hash | Platform | Approvals carry the hash |
| 3 | Define material changes and void approvals on change | Operations with platform | A seeded change returns the case to pending |
| 4 | Set expiry by action risk | Risk with platform | Expired approvals refused |
| 5 | Redesign the approver view to show facts and changes | Operations with design | Usability test passed |
| 6 | Store a snapshot of what the approver saw | Platform | Snapshot available per approval |

## 29.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Hash match | Commits whose action and amount match the approved hash | 100% |
| Change handling | Seeded material changes that voided the approval | 100% |
| Expiry | Approvals used after expiry | Zero |
| Visibility | Approvals with a stored snapshot of the view | 100% |
| Capacity | Extra reviews from voided approvals against capacity | Within plan |

Sign-off evidence: the proposal definition, the material change table, the seeded change test, the expiry settings and a sample of snapshots. After release, review voided approvals monthly.

## 29.6 Regulatory Lens

- **Oversight must be real (Cited, secondary).** The MAS guidelines of 7 October 2026 are reported to apply materiality-based oversight to all AI, including agents (see the Atlas). Confirm in the primary text what oversight evidence is expected.
- **Records must support the decision (Cited).** The FATF standard asks for records detailed enough to reconstruct transactions (Financial Action Task Force, n.d., Recommendation 11). An approval tied to the wrong proposal cannot reconstruct why money moved. Checked 11 December 2026.
- **What this means for design.** A human approval is only a control if it applies to the thing that was done.
- **What an examiner or auditor will ask for.** For a sample of commits, the approved proposal, what the approver saw and when.

This section is orientation, not legal advice.

## 29.7 Leadership Directive

> **Directive: an approval covers one exact proposal and nothing else.**
>
> **Owner:** Head of payments operations for the approval rules; head of platform engineering for enforcement.
>
> **Deliver:**
>
> 1. Within 7 days: commit-time comparison and a review of recent changed-after-approval cases.
> 2. Within one release cycle: proposal hashes, voiding on change and expiry.
> 3. Within one quarter: the redesigned approver view and stored snapshots.
>
> **Escalate immediately if:** a commit is found that differs from its approval; an expired approval is found used; or a material change is found that did not void its approval.


---

[Previous: Chapter 28](028-two-writers-same-case.md) | [Contents](README.md) | [Next: Chapter 30](030-duplicate-and-out-of-order-events.md)
