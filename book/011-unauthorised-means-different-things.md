# Chapter 11. "Unauthorised" Means Different Things for Cards, Transfers and Regions

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), the agent proposes a claim class, K1 Case carries it, and [Chapter 4](004-which-clock-applies.md)'s resolver turns the class and region into a clock. This chapter fixes the vocabulary underneath: a claim taxonomy owned by compliance, with a mapping from each class to each regime. It changes what E1, C2 and the agent harness (E4) accept as a class. It applies from Stage 1.

## 11.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A customer writes that they "did not mean to send" a payment after a caller posing as the bank's fraud team persuaded them to move money to a new payee. The agent files the claim as an unauthorised payment and applies the refund rule for unauthorised payments. In this country, a payment the customer made themselves under a scammer's guidance belongs to a different class with a different rule and a different clock. The case is refunded under the wrong rule, and a similar claim the next day is denied under the right one.

| Item | Detail |
| --- | --- |
| Symptom | The same words from customers lead to different classes, and the class decides the rule and the clock |
| Expected behavior | Each claim has one canonical class from a compliance-owned taxonomy, mapped to the rule for its region, and a person confirms the class above the lowest tier |
| Observed behavior | The agent used the customer's wording as the class |
| Business exposure | Wrong refunds and wrong denials; missed clocks; inconsistent treatment of similar customers; a scam classified as unauthorised or the reverse |
| Urgency | High, because class drives money and deadlines |
| Accountable executive | The head of payments operations, with the head of compliance |
| Components | E1, E4, C2, C7; contracts K1, K4, K8 |

## 11.2 Diagnosis

Ask four questions of a misrouted case.

1. **Wording.** What did the customer say, and in which language?
2. **Class.** What class did the agent assign, and who confirmed it?
3. **Rule.** Which rule row did the class map to in this region?
4. **Definition.** Whose definition of the term applies: the card network, the scheme, the regulation or the bank's own policy?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| One label for several situations | A single "unauthorised" value covers scams, misuse and processing errors | K1 schema; C7 classes |
| Customer wording drives the class | Class matches the customer's phrase, not the evidence | C6 traces; C7 inputs |
| No regime mapping | The same class maps to one rule in every region | C2 policy rows |
| Class not confirmed | No person's confirmation on the case | E9 records |
| Translation drift | The same complaint gets different classes in different languages | C5 results by language |

The lesson is that the customer's description is evidence, not a classification. The class comes from the facts: who initiated the payment, whether the customer knew, and what was said to them.

## 11.3 Prescriptive Solution

**Containment.** For every claim that mentions a payment the customer did not intend, route the class decision to a person until the taxonomy below is in place. Work to the shortest clock in the meantime ([Chapter 4](004-which-clock-applies.md)).

**Durable fix.** Four parts.

1. **A canonical taxonomy.** Compliance owns a short list of classes, for example unauthorised payment, authorised push payment scam, first-party misuse, merchant dispute and processing error, each with a definition in plain words and the evidence that distinguishes it.
2. **A regime map.** For each class and each region, a row in C2 names the rule, the clock and the evidence required. The same class can map to different rows in the UK, the EU, the US and Australia.
3. **An evidence checklist per class.** The agent proposes a class from the checklist, not from the customer's phrase, and records which evidence supports it.
4. **Confirmation above the lowest tier.** A person confirms the class before any refund above the smallest tier ([Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md)). A claim the agent cannot place goes to a person as "needs determination" and takes the shortest clock.

Worked example. Suppose the agent misclassifies 3% of claims between two classes. At 12,000 cases a day (A1), that is 360 cases a day filed under the wrong rule. If those classes carry different clocks, as unauthorised payments and scam reimbursement do in the UK, some of those 360 are wrong on money and on time.

**Trade-offs.** A taxonomy that is too fine slows classification and raises the number of cases sent to a person. One that is too coarse hides real differences. Start with the classes the regimes in the atlas actually distinguish.

**Residual risk.** Real cases blend classes, and a scammer may exploit a payment that was partly authorised. The taxonomy needs a review cycle driven by what reviewers see, and a way to add a class without code changes.

**The leadership decision.** Approve the taxonomy and its owner. Decide which classes need a person to confirm before any refund. Decide how "needs determination" cases are staffed.

## 11.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Write the taxonomy with definitions and distinguishing evidence | Compliance | Signed by the head of compliance |
| 2 | Build the regime map in C2 for each region in the atlas | Compliance with platform | One row per class and region, with tests |
| 3 | Replace free-text class values in K1 with the canonical list | Platform | No class outside the list |
| 4 | Add the evidence checklist to the agent harness | Workflow team | The agent cites checklist items for every class |
| 5 | Add "needs determination" with shortest-clock routing | Platform with operations | Unplaced cases reach a person inside the clock |
| 6 | Evaluate class accuracy by language and region | Workflow team with the challenger | Results by segment reviewed |

## 11.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Taxonomy coverage | Cases with a canonical class | 100% |
| Regime mapping | Class and region pairs with a signed rule row | 100% |
| Class accuracy | Agreement with a person's confirmed class, by region and language | At or above the threshold the challenger sets |
| Confirmation | Refunds above the smallest tier with a confirmed class | 100% |
| Needs-determination timing | Cases decided inside the shortest applicable clock | 100% |

Sign-off evidence: the signed taxonomy, the regime map, the accuracy report by segment (sized as in [Chapter 3](003-model-risk-agents-out-of-scope.md), section 3.5) and the confirmation log. After release, review the confusion pairs monthly.

## 11.6 Regulatory Lens

- **The UK separates the classes (Cited).** An unauthorised payment is refunded by the end of the next business day unless there are reasonable grounds to suspect customer fraud (Payment Services Regulations 2017, regulation 76). Faster Payments scam reimbursement is a separate requirement with a five-business-day clock and a stop-the-clock allowance (Payment Systems Regulator, 2024). Checked 11 December 2026.
- **The EU names the unauthorised payment (Cited).** The refund duty applies to unauthorised payments, immediately or by the end of the next business day (European Union, 2015, Article 73). Checked 11 December 2026.
- **The US splits by product (Cited).** Regulation E covers consumer electronic transfers, including debit card payments, and Regulation Z covers credit card billing errors on billing cycles (12 CFR § 1005.11; 12 CFR § 1026.13). Checked 11 December 2026.
- **Australia defines scams by framework (Cited, secondary).** The Scams Prevention Framework Act has been in force since 21 February 2025 and sets six principles (Norton Rose Fulbright, 2025). Checked 11 December 2026.
- **What this means for design.** Compliance, not the model, owns the meaning of each class in each region.
- **What an examiner or auditor will ask for.** The taxonomy, the mapping for the case's region, who confirmed the class and on what evidence.

This section is orientation, not legal advice. Confirm the definitions that apply to each product and rail with counsel.

## 11.7 Leadership Directive

> **Directive: a claim's class comes from evidence and a compliance-owned taxonomy, never from the customer's wording.**
>
> **Owner:** Head of compliance for the taxonomy and regime map; head of payments operations for confirmation.
>
> **Deliver:**
>
> 1. Within 7 days: every claim that mentions an unintended payment routed to a person for classification, working to the shortest clock.
> 2. Within one release cycle: the taxonomy, the regime map in C2 and the evidence checklist in the harness.
> 3. Before adding a language or region: class accuracy measured for that segment.
>
> **Escalate immediately if:** a scam is found classified as unauthorised or the reverse and money moved; a class has no rule row in a region; or classification accuracy falls in any language or region.


---

[Previous: Chapter 10](010-policy-retired-last-quarter.md) | [Contents](README.md) | [Next: Chapter 12](012-retrieval-ignored-information-barriers.md)
