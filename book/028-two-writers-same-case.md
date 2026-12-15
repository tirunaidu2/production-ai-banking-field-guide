# Chapter 28. Two Writers Updated the Same Case at Once

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), a case (K1) can be changed by an agent, a person, a scheduled job and an incoming event within seconds of each other. [Chapter 7](007-claim-and-alert-claimed-same-customer.md) gave the payments and financial crime workflows a coordination record. This chapter makes the case record safe against simultaneous writers. It applies from Stage 1 and changes E2, E8 and the case store.

## 28.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

An agent reads a case, spends a few seconds reasoning, and writes its decision: refund approved. During those seconds, an analyst places a restriction on the customer's account after a financial crime alert. The agent's write replaces the case state, and the restriction note disappears from the case view. The refund proceeds. Neither writer made a mistake by its own logic, and the platform let the second overwrite the first.

| Item | Detail |
| --- | --- |
| Symptom | Two actors changed one case, and one change silently erased the other |
| Expected behavior | A write based on an old read is rejected, and money actions are serialized per account |
| Observed behavior | The last write won |
| Business exposure | Lost restrictions and notes; actions taken on stale facts; an audit trail that does not show the conflict |
| Urgency | High for cases with restrictions or holds |
| Accountable executive | The head of platform engineering |
| Components | E2, E8, E9, C7; contracts K1, K3 |

## 28.2 Diagnosis

Ask four questions.

1. **Interleaving.** Which writes touched the case in the window, and in what order?
2. **Basis.** Which version of the case did each writer read before it wrote?
3. **Granularity.** Did a write replace the whole record or only the field it meant to change?
4. **Effect.** Did any action depend on the overwritten data?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| No version check | Writes accepted regardless of what was read | Case store |
| Whole-record writes | A change to one field replaced others | C7 and case history |
| Long reasoning between read and write | Gap of seconds between read time and write time | C6 spans |
| No per-account serialization | Two money actions for one account ran in parallel | E8 call log |
| Restriction held outside the case | The hold lived in another system with no link | S5 and case link |

The time between reading a case and writing a decision is long for an agent, because model calls take seconds. That window is where conflicts happen.

## 28.3 Prescriptive Solution

**Containment.** Reconcile recent cases against holds and restrictions in S5 and reapply any that were lost. Put a hold check immediately before any money action.

**Durable fix.** Five parts.

1. **Optimistic concurrency.** Every case has a version number. A write names the version it read and is rejected if the case has changed. The writer rereads and decides again.
2. **Field-level changes.** Writers submit changes to named fields, not whole records, and the case store merges changes that do not conflict.
3. **Append-only for decisions and notes.** Decisions, restrictions and notes are added as events and never overwritten.
4. **Serialized money actions.** E8 takes a lock per account for money-moving actions, so two actions on one account run one after the other, each checking holds first.
5. **Hold check at the point of action.** The final step before a commit reads holds and restrictions from S5 and the case, at that moment.

Worked example. Suppose 0.5% of the 12,000 daily cases, 60 cases, see a second writer within the agent's decision window. If half of those second writes conflict on the same field, 30 updates a day are lost under last-write-wins. With version checks, those 30 conflicts become rereads. A reread costs one more model step, 3,000 tokens in the working assumption of earlier chapters, and prevents a lost restriction.

**Trade-offs.** Rereads add steps and cost, and lock contention can slow hot accounts. The event model also makes the case view a projection that must be rebuilt from history.

**Residual risk.** A conflict across two systems, such as the case store and S5, is not covered by the case version. The point-of-action hold check handles the dangerous subset.

**The leadership decision.** Approve the rule that decisions and restrictions are append-only. Approve the per-account lock for money actions.

## 28.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Reconcile cases against holds in S5 and restore any lost | Operations | Lost holds restored |
| 2 | Add a version number and conditional writes | Platform | Stale write is rejected in tests |
| 3 | Convert whole-record updates to field-level changes | Platform | No whole-record writes remain |
| 4 | Store decisions, notes and restrictions as append-only events | Platform | History shows every change |
| 5 | Add the per-account lock to E8 | Platform | Two parallel refunds are serialized |
| 6 | Add the hold check immediately before commit | Platform with financial crime | A seeded hold blocks the action |

## 28.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Stale write | Writes accepted on an outdated version | Zero |
| Lost updates | Changes overwritten in a concurrency test | Zero |
| Serialization | Parallel money actions on one account | Zero |
| Hold check | Money actions taken against a seeded active hold | Zero |
| History | Changes with an author, time and basis version | 100% |

Sign-off evidence: a concurrency test with interleaved writers, the lock test, the hold test and a history sample. After release, run the concurrency test on every release.

## 28.6 Regulatory Lens

- **Holds must hold (Cited).** In the UK, the consent regime gives a seven working day period for a decision and a 31-day moratorium where consent is refused, during which the transaction must not proceed (secondary; see the Atlas). A restriction that disappears from a case can defeat this. Checked 11 December 2026.
- **Records must be complete (Cited).** The FATF standard asks for records detailed enough to reconstruct transactions, kept for at least five years (Financial Action Task Force, n.d., Recommendation 11). A case history that overwrites changes fails that test. Checked 11 December 2026.
- **What this means for design.** Overwritten data is destroyed evidence. The platform should make a lost update impossible rather than detectable.
- **What an examiner or auditor will ask for.** The change history of a case with a hold, and the proof that no action ran against it.

This section is orientation, not legal advice.

## 28.7 Leadership Directive

> **Directive: no write silently replaces another actor's change, and no money action runs against a hold it did not check.**
>
> **Owner:** Head of platform engineering; head of financial crime compliance for holds.
>
> **Deliver:**
>
> 1. Within 7 days: cases reconciled against holds and a hold check before each money action.
> 2. Within one release cycle: versioned writes, field-level changes and append-only events.
> 3. Before each release: the concurrency test passed.
>
> **Escalate immediately if:** a hold or restriction is found missing from a case; a money action is found to have ignored a hold; or a case history is found with an unexplained gap.


---

[Previous: Chapter 27](027-core-banking-batch-window.md) | [Contents](README.md) | [Next: Chapter 29](029-approval-arrived-after-case-changed.md)
