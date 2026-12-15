# Chapter 15. Two Customers Were Merged Into One Record, and One Customer Was Split in Two

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), S5 Customer Profile and KYC is the identity source, E1 deduplicates incoming claims, E7 keeps customer memory, and C2 applies cumulative limits per customer ([Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md)). This chapter changes who may decide that two records are the same person, and how links are stored. It applies from Stage 1, and it matters most to the financial crime workflow.

## 15.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

An agent looks up a caller by name and date of birth, and two customers share both. It merges the records in its working context and refunds a claim into the wrong person's account. Elsewhere, one customer appears under two spellings with two identifiers. Cumulative refund limits and beneficiary clustering treat them as strangers, and a ring of linked accounts looks like unrelated customers.

| Item | Detail |
| --- | --- |
| Symptom | The platform treats two people as one, or one person as two |
| Expected behavior | Identity comes from verified identifiers, and links between records are scored candidates that a person confirms before any money or restriction depends on them |
| Observed behavior | The agent inferred identity from name and date of birth |
| Business exposure | Money to the wrong person; a disclosure about one customer to another; cumulative limits and ring detection defeated by a split; incorrect restrictions |
| Urgency | High |
| Accountable executive | The head of customer data, with the heads of payments operations and financial crime compliance |
| Components | S5, E1, E7, C2, C7 |

## 15.2 Diagnosis

Ask four questions.

1. **Key.** What identifier did the platform use to say these records match?
2. **Method.** Was the match exact, rule-based, scored or inferred by the model?
3. **Authority.** Who or what was allowed to merge or split, and was it reversible?
4. **Effect.** Which limits, messages, memories and alerts depended on the link?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Match on name and date of birth | Two records with the same pair and different verified identifiers | S5 records; C7 inputs |
| Model inferred identity | The link appears in model output with no matching service call | C6 traces |
| Irreversible merge | No history of the merge and no way to undo it | S5 audit trail |
| Spelling and transliteration | The same person with variants of a name across scripts | S5 name fields |
| Link not used downstream | Cumulative limits keyed on one identifier only | C2 policy keys |

The model's confidence is the wrong signal. A fluent guess that two records are the same person is still a guess, and money or a restriction may follow.

## 15.3 Prescriptive Solution

**Containment.** Stop agent-initiated merges. For any committing action, accept only the verified customer identifier from S5. Review refunds and restrictions that followed a recent merge, and reverse any wrong link.

**Durable fix.** Four parts.

1. **A resolution service.** A deterministic key hierarchy comes first: a verified customer identifier, then verified account and document identifiers. Name and date of birth are never enough alone.
2. **Scored links, not merges.** Probabilistic matching produces candidate links with a score and the evidence behind it. Candidates are hints. A person confirms a link before money, a restriction or a limit depends on it.
3. **Reversible history.** Every merge, split and link is an event with its author, time and reason. Source records are never overwritten, so the original data stays reconstructible.
4. **Limits and detection use links.** C2 cumulative limits and the beneficiary clustering of [Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md) use confirmed links, and candidate links raise cases for review.

Worked example. Suppose the matching service proposes 10,000 links in a week. At a threshold where 95% of proposed links are right, 500 are wrong. At a stricter threshold with 99% precision, 100 are wrong, but real links are missed and some rings stay hidden. No threshold is free, so each wrong link must be cheap to undo, and no money should move on a candidate link alone.

**Trade-offs.** Human confirmation of links is slow and costs reviewer time. Stricter thresholds miss real links. Looser thresholds create wrong ones. Review capacity must be planned for the volume of candidates.

**Residual risk.** Verified identifiers can themselves be stolen or shared, and a synthetic identity can pass every check. Financial crime teams still need pattern detection beyond identifiers.

**The leadership decision.** Approve the key hierarchy. Set the confirmation rule for each action that depends on a link. Fund review capacity for candidate links.

## 15.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Block agent-initiated merges and accept only verified identifiers for commits | Platform | An agent merge attempt is refused |
| 2 | Build the resolution service with the key hierarchy | Customer data team | Exact keys resolve first, in tests |
| 3 | Store links as scored candidates with evidence, and confirmed links separately | Customer data team | Candidates cannot drive a commit |
| 4 | Make merges and splits events with history and undo | Customer data team | A seeded wrong merge is reversed cleanly |
| 5 | Key C2 limits and clustering on confirmed links, and raise cases on candidates | Risk with platform | Seeded split customer triggers a review |
| 6 | Build a labeled set of true and false pairs by region and script | Customer data team with the challenger | Precision and recall reported by segment |

## 15.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Verified key use | Committing actions using a verified identifier | 100% |
| Candidate boundary | Money or restriction actions that depended on an unconfirmed link | Zero |
| Reversibility | Seeded wrong merges and splits undone with history | 100% |
| Link precision | Proposed links that are correct, by region and script | At or above the threshold the challenger sets |
| Split detection | Seeded split customer flagged to review | Yes |

Sign-off evidence: the key hierarchy, the labeled pair set with its sizing ([Chapter 3](003-model-risk-agents-out-of-scope.md), section 3.5), the seeded merge and split tests, and the confirmation log. After release, review precision monthly.

## 15.6 Regulatory Lens

- **Records must stay reconstructible (Cited).** The FATF standard asks for transaction records detailed enough to reconstruct individual transactions, kept for at least five years (Financial Action Task Force, n.d., Recommendation 11). A merge that overwrites a source record breaks that. Checked 11 December 2026.
- **No rule prescribes the matching method.** The duty is the outcome: the right person, the right account, and records an authority can follow.
- **What this means for design.** Links are events on top of untouched source records, and the confirmation of a link is a recorded human decision.
- **What an examiner or auditor will ask for.** For any refund or restriction, the identifier it relied on, whether the link was confirmed, and by whom.

This section is orientation, not legal advice. Confirm identification requirements with counsel for each product and region.

## 15.7 Leadership Directive

> **Directive: no money or restriction depends on an unconfirmed link between records.**
>
> **Owner:** Head of customer data for resolution; heads of payments operations and financial crime compliance for confirmation.
>
> **Deliver:**
>
> 1. Within 7 days: agent merges blocked, committing actions limited to verified identifiers, and recent merges reviewed.
> 2. Within one quarter: the resolution service, reversible link history, and C2 limits keyed on confirmed links.
> 3. Before any new region or script: a labeled pair set and measured precision for it.
>
> **Escalate immediately if:** a refund or restriction reached the wrong person; a wrong merge cannot be undone; or a split customer is found to have evaded a cumulative limit.


---

[Previous: Chapter 14](014-sanctions-list-was-stale.md) | [Contents](README.md) | [Next: Chapter 16](016-long-case-history-dropped-deadline.md)
