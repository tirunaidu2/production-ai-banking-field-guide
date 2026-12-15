# Chapter 46. Fraud Rings Probed the Agent to Learn Its Limits

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C2 Policy Decision Service sets limits such as the value below which a claim is approved without review. Those limits are consistent by design, which makes them learnable. This chapter treats the platform as something adversaries test. It applies from Stage 1 and changes C2, S4 Fraud detection engine feedback and the sampling of [Chapter 34](034-reviewers-approve-without-reading.md).

## 46.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

An organised group files many small dispute claims across linked accounts. They vary the amount and the wording and note which claims are refunded without review. After a few dozen attempts they know that claims under a particular value and with certain phrases pass automatically. They then file 200 claims just under the limit. Each is within policy. Together they are a loss, and each looked ordinary on its own.

| Item | Detail |
| --- | --- |
| Symptom | Claims clustered just below an automatic approval limit, from linked parties, after a period of trial and error |
| Expected behavior | Limits cannot be learned cheaply, and probing is detected and answered at the level of the group, not the single claim |
| Observed behavior | Consistent limits and no cross-claim view let a ring map the boundary |
| Business exposure | Systematic loss below the review threshold; a method that spreads; costs that scale with the ring's effort |
| Urgency | High |
| Accountable executive | The head of fraud, with the head of payments operations |
| Components | C2, S4, S5, E9, E1, C7; contracts K1, K3 |

## 46.2 Diagnosis

Ask four questions.

1. **Pattern.** Do claim values bunch just below a limit, and do the same linked parties appear?
2. **Learning.** Did a period of varied claims come before the bunching, as if the limit was being tested?
3. **Visibility.** Can the platform see linked accounts, devices and beneficiaries across claims ([Chapter 15](015-customers-merged-and-split.md))?
4. **Feedback.** Do confirmed fraud outcomes reach the rules and the agent's review thresholds?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Fixed, learnable thresholds | Approval rate jumps at exactly one value | C7 outcomes by amount |
| Per-claim view only | No cumulative limits across linked entities | C2 policy keys |
| Explanations reveal rules | Messages say why a claim was or was not approved | E10 text |
| No random review | Auto-approved claims are never sampled | E9 sampling |
| Slow fraud feedback | Confirmed fraud takes weeks to reach C2 | S4 feedback loop |

The limit is a policy choice and not a secret. The aim is to make it costly to discover and cheap to defend, not to hide it.

## 46.3 Prescriptive Solution

**Containment.** Add cumulative limits across linked parties and devices. Send recent clusters just below the limit to review. Stop explaining automatic approvals in detail.

**Durable fix.** Five parts.

1. **Cumulative and linked limits.** C2 applies limits per customer, per linked group, per beneficiary and per device over time. A claim under the single limit can still be over the group limit.
2. **Random review.** A fixed share of auto-approved claims is reviewed by a person at random, independent of value and score, so no claim is safe from review.
3. **Probe detection.** Features such as many small claims from linked parties, near-duplicate claims with small edits, and runs just under a limit raise a group alert (S4).
4. **Plain, short explanations.** Customer messages say the outcome and the next step, and they do not describe thresholds or rules.
5. **Fast feedback.** Confirmed fraud and review findings update rules and thresholds within days, and thresholds can change without notice.

Worked example. With 5% random review of auto-approved claims, a ring that files 20 claims has a 0.95 to the power 20 chance, about 36%, of no claim being reviewed, and with 60 claims that chance falls to about 5%. A ring that must succeed over many claims is therefore likely to be caught, provided that a review of one claim leads to a look at its linked claims. For 200 claims just under a 100 limit, the loss is up to about 19,800 before detection. Cumulative limits cap it earlier.

**Trade-offs.** Random review and group limits add review work and can delay a genuine customer. A fair process to challenge a review decision matters (Chapters 36 and 43).

**Residual risk.** A patient ring can stay within every limit. Fraud analytics, intelligence sharing and tight feedback are the continuing defenses.

**The leadership decision.** Approve random review of auto-approved claims and its rate. Approve cumulative limits and the right to change thresholds without notice.

## 46.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Add cumulative and linked limits and review recent clusters | Fraud with platform | Clusters reviewed, limits live |
| 2 | Shorten outcome explanations | Operations with compliance | Templates updated |
| 3 | Add random review of auto-approvals | Operations | Sampling live and measured |
| 4 | Build probe detection features and group alerts | Fraud with platform | Seeded probe pattern raises an alert |
| 5 | Link confirmed outcomes back to C2 and S4 | Platform with fraud | Feedback inside the agreed time |
| 6 | Allow threshold changes without code release | Platform with risk | Change in a day, with approval |

## 46.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Cumulative limits | Linked claims above the group limit that auto-approved | Zero |
| Random review | Auto-approved claims sampled at the agreed rate | At or above the rate |
| Probe detection | Seeded probe patterns alerted | At or above the limit fraud sets |
| Explanations | Messages describing thresholds or rules | Zero |
| Feedback | Confirmed fraud reaching C2 within the agreed time | 100% |

Sign-off evidence: the limit design, the sampling plan, seeded probe test results and a feedback timeline. After release, red-team the limits every quarter.

## 46.6 Regulatory Lens

- **Attempts matter (Cited).** The FATF standard asks for suspicions to be reported promptly, including attempted transactions, whatever the amount (Financial Action Task Force, n.d., Recommendation 20). Probing claims can be attempts. Checked 11 December 2026.
- **Clocks start at suspicion (Cited).** The Australian regulator sets three business days after the suspicion is formed for a suspicious matter report (AUSTRAC, n.d.). A ring detected at the group level starts that clock. Checked 11 December 2026.
- **No rule fixes the thresholds.** The bank decides its own limits and the rules require that the system works. The evidence of effectiveness is what an examiner will test.
- **What this means for design.** The platform's limits are part of a fraud defense that an adversary studies. Review them as one.
- **What an examiner or auditor will ask for.** The limit design, the sampling results, detected rings and the feedback timeline.

This section is orientation, not legal advice.

## 46.7 Leadership Directive

> **Directive: no limit is a fixed, learnable boundary, and no claim is safe from review because of its value.**
>
> **Owner:** Head of fraud for the defense; head of payments operations for review capacity.
>
> **Deliver:**
>
> 1. Within 7 days: cumulative limits across linked parties, review of recent clusters and shorter explanations.
> 2. Within one quarter: random review, probe detection and fast feedback.
> 3. Every quarter: a red-team exercise against the limits.
>
> **Escalate immediately if:** a cluster of claims is found just under a limit from linked parties; a limit is found disclosed in a customer message; or confirmed fraud takes longer than the agreed time to reach the rules.


---

[Previous: Chapter 45](045-one-line-read-another-lines-cases.md) | [Contents](README.md) | [Next: Chapter 47](047-fraud-spike-threatens-deadline.md)
