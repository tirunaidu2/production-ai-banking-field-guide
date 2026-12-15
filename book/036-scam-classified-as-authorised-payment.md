# Chapter 36. The Agent Classified a Scam as an Authorised Payment and Withheld a Refund the Regime Requires

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), the first decision on a payment claim is its class. [Chapter 11](011-unauthorised-means-different-things.md) mapped what "unauthorised" means across regions, and [Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md) set the rule that a wrong remedy is worse than a slow one. This chapter covers the opposite failure to [Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md): the agent reads a scam as an ordinary authorised payment and the customer is refused a remedy the rules give them. It applies from Stage 1 and changes C2, E9 and the evaluation of [Chapter 32](032-cannot-tell-whether-agent-is-better.md).

## 36.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A customer in the UK reports a Faster Payments transfer made after a caller posing as the bank told them to move money to a safe account. The customer entered their own passcode. The agent reasons that the customer authorised the payment, classifies it as an ordinary payment with no remedy and drafts a polite refusal. Under the reimbursement scheme for push payment scams, the case is eligible, and the clock is running. The refusal goes out after a reviewer clicks approve ([Chapter 34](034-reviewers-approve-without-reading.md)).

| Item | Detail |
| --- | --- |
| Symptom | A scam claim was classed as an ordinary authorised payment and the remedy was refused |
| Expected behavior | Doubtful cases follow the remedy path, and only a person can deny a remedy the regime may require |
| Observed behavior | The agent denied a remedy on a plausible but incomplete reading of the facts |
| Business exposure | Failure to reimburse in time; regulatory breach and redress; harm to a customer who was deceived |
| Urgency | Critical |
| Accountable executive | The head of payments operations, with the head of compliance |
| Components | E3, C2, E9, K7, K8, S3, S4; contracts K1, K3 |

## 36.2 Diagnosis

Ask four questions.

1. **Rule.** Which regime applies to this payment, rail and region, and what does it require?
2. **Facts.** What did the agent know and what did it infer, such as that a passcode was entered?
3. **Default.** When the agent was unsure, which way did it lean: toward the remedy or away from it?
4. **Check.** Who confirmed the refusal, and what did they see?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Authorisation inferred from credentials alone | Reasoning cites a passcode as proof | C6 trace |
| Scheme eligibility not checked | No lookup of rail, region or scheme rules | K7 and C2 |
| Refusal path allowed to the agent | The agent can draft a final denial | C2 policy |
| Negligence used as a reason to refuse | The text cites carelessness | Draft text |
| Evaluation lacked scam cases | No seeded scams in the suite | C5 sets |

The asymmetry is the heart of it. If the agent wrongly grants a remedy, the bank loses money and can recover some of it. If it wrongly denies one, the bank breaches a duty and a customer is harmed.

## 36.3 Prescriptive Solution

**Containment.** Review recent refusals of payment claims for scam features and reopen any that fit. Remove the agent's ability to issue a final denial of a remedy.

**Durable fix.** Five parts.

1. **Remedy by default.** When the class is uncertain, the case follows the remedy path pending a person's decision, with the clock running from first notice ([Chapter 30](030-duplicate-and-out-of-order-events.md)).
2. **A person decides every denial.** The agent may recommend and prepare evidence. A named person decides any refusal of a remedy, and the decision record shows which regime and which exception applied.
3. **Eligibility from rules, not reasoning.** C2 determines which schemes could apply from rail, region, product and date. The agent supplies facts. It does not decide eligibility.
4. **Scam features trigger review.** Facts such as a new payee, a recent call, urgency or a new device route the case to a specialist, whatever the agent's class.
5. **Negligence after the remedy.** Where the region requires, any assessment of customer care is done after the refund, and never as a reason to delay it.

Worked example. Suppose 10% of 12,000 daily claims, 1,200, are payment-scam claims. If the agent proposes a denial on 25% of them, that is 300 a day. If reviewers overturn 12% of the proposals, 36 customers a day would have been wrongly refused without a person in the loop. To show with 95% confidence that the agent's wrong-denial rate is under 1% on a segment, about 300 cases with no wrong denial are needed in that segment (3 / 0.01), and that sample is needed for each region and rail.

**Trade-offs.** Remedy by default costs money on cases that turn out not to qualify, and people deciding every denial costs time. Both are smaller than the cost of breach and redress.

**Residual risk.** Scammers change their methods, and a new pattern can look ordinary. The scam feature list needs regular refresh from fraud analysts ([Chapter 37](037-test-set-no-longer-matched-production.md)).

**The leadership decision.** Approve the rule that the agent never issues a final denial of a remedy. Approve remedy by default for uncertain classes and the cost it carries.

## 36.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Review recent refusals for scam features and reopen eligible cases | Payments operations | Review closed, redress decided |
| 2 | Remove the agent's ability to issue final denials | Platform | A denial attempt is refused |
| 3 | Encode scheme eligibility by rail, region and date in C2 | Compliance with platform | Eligibility tests pass by region |
| 4 | Add scam-feature triggers to the router | Fraud with platform | A seeded scam reaches a specialist |
| 5 | Add remedy by default for uncertain classes | Platform | Uncertain class follows the remedy path |
| 6 | Seed scam cases into evaluation by region and rail | Model risk | Segment sample sizes met |

## 36.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Denial authority | Final denials issued without a named person | Zero |
| Eligibility | Seeded eligible cases routed to the right regime | 100% |
| Wrong denial | Wrong denials in the evaluation set, per segment | Under 1% with at least 300 cases per segment |
| Clock | Cases with a clock start at first notice | 100% |
| Review | Denials with a recorded regime and exception | 100% |

Sign-off evidence: the eligibility table, the segment evaluation with sample sizes, the denial authority test and the decision record sample. After release, review overturned denials every month.

## 36.6 Regulatory Lens

- **UK push payment reimbursement (Cited).** The Payment Systems Regulator's requirement for Faster Payments scams has been in force since 7 October 2024. It sets reimbursement within five business days with a stop-the-clock provision, an outcome within 35 business days and a cap of 85,000 pounds per claim (PSR, 2024). Checked 11 December 2026.
- **Unauthorised payments (Cited).** UK providers must refund an unauthorised payment by the end of the next business day unless they have reasonable grounds to suspect customer fraud (Payment Services Regulations 2017, regulation 76). EU PSD2 Article 73 sets the same outer limit. Checked 11 December 2026.
- **Negligence after the refund (Cited, secondary).** A CJEU judgment, C-70/25, is reported to hold that alleged gross negligence by the customer does not justify delaying the refund (Chambers and Partners, 2026).
- **Other regions (Cited, secondary).** Singapore's shared responsibility framework and Australia's scams prevention framework turn on duty-compliance evidence per case (see the Atlas).
- **What this means for design.** Where a rule requires a remedy, the agent's job is to find the facts, and the decision to refuse belongs to a person with the rule in front of them.
- **What an examiner or auditor will ask for.** Denials by region with their basis, overturned denials and the time to reimburse.

This section is orientation, not legal advice. Chapters 2, 4 and 11 hold the regional rules.

## 36.7 Leadership Directive

> **Directive: an agent never refuses a remedy that a regime may require.**
>
> **Owner:** Head of payments operations for decisions; head of compliance for the eligibility rules.
>
> **Deliver:**
>
> 1. Within 24 hours: recent refusals reviewed for scam features and the agent's denial authority removed.
> 2. Within one release cycle: scheme eligibility in C2, scam-feature triggers and remedy by default.
> 3. Before each release: segment evaluation of scam cases by region and rail.
>
> **Escalate immediately if:** a refusal is found for an eligible scam claim; a reimbursement clock is found missed; or the agent is found to have issued a denial.


---

[Previous: Chapter 35](035-confident-wrong-regulated-disclosure.md) | [Contents](README.md) | [Next: Chapter 37](037-test-set-no-longer-matched-production.md)
