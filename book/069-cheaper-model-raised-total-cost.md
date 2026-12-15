# Chapter 69. The Cheaper Model Raised Total Cost

> **Context in brief.** [Chapter 68](068-cost-of-one-resolved-dispute.md) gave the unit cost of a correctly resolved case. This chapter uses it to answer a common question: should the bank move to a cheaper model? The price per token is one number in a chain, and a model that is cheaper per token can cost more per correct case. It applies from Stage 2 onwards and changes C3, C5, C4 and the release procedure. The rates are the assumptions of [Chapter 68](068-cost-of-one-resolved-dispute.md).

## 69.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

To cut the bill, the team moves the dispute agent to a model whose price per step is 40% lower. The monthly invoice drops, and the change is reported as a saving. Over the next two months the dispute operations cost centre rises. The cheaper model needs more steps per case because it retries, it escalates more cases to approval, and it gets more cases wrong, so reopened cases increase. The invoice fell and the cost of a correctly resolved case went up by a third.

| Item | Detail |
| --- | --- |
| Symptom | A saving on the provider invoice and a rise in the total cost of resolution |
| Expected behavior | A model change is judged on cost per correctly resolved case, measured on the evaluation set and then in a staged release |
| Observed behavior | Token price used as the test; no evaluation of retries, escalation or accuracy before the move |
| Business exposure | Higher unit cost; more customers receiving wrong outcomes; savings reported that do not exist |
| Urgency | Medium to high |
| Accountable executive | The head of platform engineering, with the chief financial officer |
| Components | C3, C4, C5, C6, E9; contracts K3, K7 |

## 69.2 Diagnosis

Ask four questions.

1. **Steps.** Did the number of steps per case change, and why?
2. **Escalation.** Did the share of cases needing a person change?
3. **Accuracy.** Did the rate of wrong or reopened cases change?
4. **Fit.** Which kinds of step does the cheaper model handle as well, and which not?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| More retries and longer chains | Steps per case rise | C6 step counts |
| More escalations | Approval share rises | E9 queue |
| Lower accuracy on hard cases | Reopen rate rises, mainly on complex types | C7 outcomes |
| No evaluation before the move | No record of a comparison on the set | C5 history |
| Saving measured on the invoice | Report quotes the provider bill | Finance report |

The saving is real on the invoice and false in the account. Retries, handovers to people and rework move cost to layers that the invoice does not show.

## 69.3 Prescriptive Solution

**Containment.** Return the affected case types to the previous model through the release procedure of [Chapter 65](065-rollback-prompt-not-behavior.md), or hold the change at its current share while the comparison is run. Report the result as cost per correct case.

**Durable fix.** Five parts.

1. **Judge by the right measure.** A model change is compared on the evaluation set (C5) for cost per correctly resolved case, which combines price, steps, escalation and accuracy, and not for price per token.
2. **Route by difficulty.** C3 sends the easy and well-understood steps to a cheaper model and the hard or high-impact steps to a stronger one, with a confidence check that escalates when the cheaper model is unsure. Each route is evaluated separately.
3. **Use the discounts that do not change the answer.** Where work is not urgent, batch processing (such as evidence summarising overnight) is priced lower. Where the same long prefix is sent again and again, such as the policy text and system prompt, prompt caching reduces the repeat cost. Neither changes what the model decides.
4. **Release like any other change.** A move to a new model is a release bundle ([Chapter 65](065-rollback-prompt-not-behavior.md)) with a staged canary and slow signals ([Chapter 64](064-canary-healthy-outcomes-days-later.md)), approved by the owner of the line of business.
5. **Watch the cost layers after the move.** Dashboards show steps per case, approval share, review findings and rework, next to the invoice, so a shift of cost between layers is visible within days.

Worked example. Keep the assumptions of [Chapter 68](068-cost-of-one-resolved-dispute.md). Model A costs USD 0.045 a step, takes 9 steps, sends 18% of cases to approval and has 3% of cases reopened. Model B costs 40% less per step, USD 0.027, but takes 12 steps, sends 26% to approval and has 6% reopened.

| Layer, USD per case | Model A | Model B |
| --- | --- | --- |
| Model and tools | 9 times 0.045 = 0.405 | 12 times 0.027 = 0.324 |
| Approval at 3.00 | 0.18 times 3 = 0.540 | 0.26 times 3 = 0.780 |
| Review sample | 0.225 | 0.225 |
| Platform | 0.250 | 0.250 |
| Rework at 12.00 | 0.03 times 12 = 0.360 | 0.06 times 12 = 0.720 |
| Total per attempted case | 1.780 | 2.299 |
| Per correctly resolved case | 1.780 divided by 0.97 = 1.835 | 2.299 divided by 0.94 = 2.446 |

Model B is 40% cheaper per step and 20% cheaper on the model line per case (0.324 against 0.405), yet 33% more expensive per correctly resolved case (2.446 divided by 1.835 is 1.33). At 12,000 cases a day, the daily total is about USD 21,360 for A (12,000 times 1.78) and USD 27,590 for B, a difference of about USD 6,230 a day, or roughly USD 2.3 million a year.

Now route by difficulty. Suppose 60% of cases are easy and Model B handles them at the same accuracy in 9 steps. Their model cost falls from 0.405 to 0.243 (9 times 0.027), a saving of 0.162 per easy case, or 0.097 across all cases (0.6 times 0.162). Over 360,000 cases a month that is about USD 35,000 a month (360,000 times 0.0972), roughly USD 420,000 a year. The cheaper model helps when it is used where it works.

On caching, take a request with 10,000 input tokens, of which a stable prefix of 8,000 can be reused. If cache reads cost 0.1 of the base input price, the repeat input cost falls from 10,000 units to 2,800 (800 for the cached prefix plus 2,000 for the rest), a cut of 72%. The first write to the cache costs more than a normal read, so the saving depends on how often the prefix is reused. The multipliers differ by model and change, so confirm current pricing.

**Trade-offs.** Routing adds complexity and one more thing to evaluate. A confidence check may escalate too often or too rarely, so its threshold is tuned on the evaluation set and reviewed. Batch work cannot serve a customer who is waiting.

**Residual risk.** Providers change prices and models often, so the comparison has a short shelf life. The evaluation set and the cost model are rerun at each price change and each model release.

**The leadership decision.** Approve cost per correct case as the test for a model change and give the owner of the line of business a veto. Approve routing where the evaluation shows it holds quality.

## 69.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Hold the move and compare both models on the evaluation set | Platform with finance | Cost per correct case reported for both |
| 2 | Add steps per case, approval share and rework to the cost view | Platform | Dashboard live |
| 3 | Build routing by step type with a confidence check | Platform | Routes evaluated separately |
| 4 | Move eligible non-urgent work to batch | Platform | Batch share and saving reported |
| 5 | Structure prompts so the stable part is reusable and cached | Platform | Cache hit rate reported |
| 6 | Put model moves through the release gate | Risk | Gate requires the cost and quality comparison |

## 69.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Test | Model changes judged on cost per correct case | 100% |
| Quality | Accuracy on the evaluation set after the change | No worse than the limit |
| Layers | Cost layers shown beside the invoice | 100% |
| Release | Model changes through the bundle and canary process | 100% |
| Savings | Reported savings that match the full cost view | Within tolerance |

Sign-off evidence: the comparison report, the routing evaluation, the cost dashboard and a reconciliation of a reported saving to the full cost. After release, rerun the comparison at each price change.

## 69.6 Regulatory Lens

- **Provider pricing features (Cited).** The provider's published pricing says batch processing is discounted by 50% on input and output tokens, and that cache reads are priced at a fraction of base input tokens (0.1 times for the models listed in the version read, and lower multipliers for some newer models). Prices and multipliers change, so confirm them before using them in a business case. Checked 13 December 2026.
- **United States (Cited, secondary).** Federal model risk guidance, SR 26-2, which replaces SR 11-7, covers changes to models as part of ongoing monitoring and validation across the lifecycle, according to secondary summaries. A change of model to save cost is still a change to a model. Read the primary text. Checked 13 December 2026.
- **Other regions (not checked).** Model change control expectations in the United Kingdom, European Union, Australia and Asia.
- **What this means for design.** A cost-driven change goes through the same gate as any other change, and the file shows that quality was compared before the saving was claimed.
- **What an examiner or auditor will ask for.** The comparison on the evaluation set, the approval record for the change and evidence that quality was monitored afterwards.

This section is orientation, not legal advice.

## 69.7 Leadership Directive

> **Directive: a model change is judged by cost per correctly resolved case and released like any other change, and no saving is reported from the invoice alone.**
>
> **Owner:** Head of platform engineering for the comparison and the gate; chief financial officer for the reported saving.
>
> **Deliver:**
>
> 1. Within 7 days: a comparison of the current and the proposed model on cost per correct case.
> 2. Within one release cycle: the cost layers beside the invoice and the release gate requirement.
> 3. Every price change or model release: a rerun of the comparison.
>
> **Escalate immediately if:** a saving is reported that cannot be reconciled to the full cost view; quality is found below its limit after a cost-driven change; or a model is changed outside the release process.


---

[Previous: Chapter 68](068-cost-of-one-resolved-dispute.md) | [Contents](README.md) | [Next: Chapter 70](070-is-the-agent-fleet-worth-it.md)
