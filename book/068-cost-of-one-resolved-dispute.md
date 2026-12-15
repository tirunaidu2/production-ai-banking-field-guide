# Chapter 68. The Cost of One Correctly Resolved Dispute

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C3 Model Gateway sees every model call and C6 Trace and Observability Store sees every step. That makes token spend easy to count and the true cost of a case easy to miss. This chapter builds the unit cost that finance and the business can both rely on: the fully loaded cost of one case that is resolved correctly. It applies from Stage 1 and changes C3, C6, C7 and the cost model. All prices and rates in this part are labelled assumptions chosen to show the method, not quotes from any provider.

## 68.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The finance director asks what a resolved dispute costs. The platform team answers from the provider invoice: about USD 0.41 per case, nine steps at USD 0.045 each. The business case is approved on that number. Six months later the cost centre for dispute operations shows the platform costing far more than the invoice suggests. Approvers still handle about one case in five. A sample of cases is reviewed by people. A team maintains the platform, the evaluation sets and the monitoring. Some resolved cases are reopened and done again. Nobody can say what the number should have been, because the provider bill lacks any notion of case, line of business or outcome.

| Item | Detail |
| --- | --- |
| Symptom | A unit cost based on token spend that is a fraction of the real cost, with no way to attribute spend to cases or lines |
| Expected behavior | Every cost layer is attributed to a case, a line of business and a release, and the unit cost is stated per correctly resolved case |
| Observed behavior | Provider invoice as the only source; no case-level attribution; human, platform and rework costs outside the figure |
| Business exposure | Wrong investment decisions; business cases that fail on delivery; inability to price, charge back or optimise |
| Urgency | Medium |
| Accountable executive | The chief financial officer, with the head of platform engineering |
| Components | C3, C6, C7, E2, E9; contracts K1, K3, K7 |

## 68.2 Diagnosis

Ask four questions.

1. **Layers.** Which costs does the figure include: model and tools, human approval, review, platform, evaluation, security, rework?
2. **Denominator.** Is the unit an attempted case, a closed case or a case that stayed resolved after the reversal window?
3. **Attribution.** Can each cost be traced to a case, a line of business and a release?
4. **Currency of the numbers.** Are the rates the current ones, and who owns them?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Token cost used alone | Figure matches the provider invoice | Business case |
| Human work left out | Approval and review time not costed | E9 and review logs |
| Fixed costs not allocated | Platform team and tools outside the figure | Cost centres |
| Wrong denominator | Reopened cases counted as resolved | C7 outcomes |
| No case tags on spend | Provider bill cannot be split by line | C3 request metadata |

A provider bill is a record of what the bank bought. It says very little about what a case cost, because the provider does not know what a case is. One FinOps practice paper says as much, noting that the data needed to share AI costs back to teams does not exist unless the organisation builds the instrumentation.

## 68.3 Prescriptive Solution

**Containment.** Stop quoting the invoice figure as the unit cost. Publish a first fully loaded figure with its assumptions marked, and say which layers are estimates.

**Durable fix.** Five parts.

1. **Tag every request.** C3 attaches the case, line of business, agent, release bundle ([Chapter 65](065-rollback-prompt-not-behavior.md)) and step type to each model and tool call, so spend can be summed by any of them.
2. **Cost in layers.** The unit cost has named layers: model and tools, human approval, review sampling, fixed platform, and rework. Each layer has an owner and a source.
3. **A correct denominator.** The unit is a case that is resolved correctly and stays resolved after its reversal window ([Chapter 64](064-canary-healthy-outcomes-days-later.md)). Cost is divided by those cases, so errors raise the unit cost instead of hiding.
4. **Showback first.** Lines of business see their own figures each month. Chargeback follows only when the attribution is trusted and finance agrees the rules.
5. **Assumptions in one place.** Rates, volumes and shares are kept in a table with an owner and a date, and the cost model is rerun when any of them changes.

Worked example. Take these assumptions: A9, model and tool cost of USD 0.045 per agent step; A10, approvers at USD 45 an hour taking four minutes per approval, which is USD 3; A11, a review sample of 5% of cases at six minutes each, which is USD 4.50 per review; A12, platform and support costs of USD 90,000 a month, shared over 12,000 cases a day (A1) for 30 days, which is 360,000 cases; A13, 3% of cases reopened at USD 12 each. The layers per attempted case are as follows.

| Layer | Working | USD per case |
| --- | --- | --- |
| Model and tools | 9 steps (A5) at 0.045 | 0.405 |
| Approval | 18% (A3) at 3.00 | 0.540 |
| Review sample | 5% at 4.50 | 0.225 |
| Platform | 90,000 divided by 360,000 | 0.250 |
| Rework | 3% at 12.00 | 0.360 |
| Total per attempted case |  | 1.780 |

Dividing by the 97% of cases that are resolved correctly gives USD 1.835 per correctly resolved case. The invoice view of USD 0.405 understates it by a factor of about 4.5 (1.835 divided by 0.405).

**Trade-offs.** A full cost model takes effort and some layers stay estimates, such as the share of platform cost that belongs to each line. A figure that is roughly right and honest about its estimates is better than a precise figure that leaves out most of the cost.

**Residual risk.** Attribution of shared costs involves judgment, and lines of business may dispute it. The rules are written down and approved by finance, and they change only on a stated date.

**The leadership decision.** Approve the layered cost model and the correct denominator. Direct that business cases use the fully loaded figure.

## 68.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Publish a first fully loaded figure with assumptions marked | Finance with platform | Figure issued |
| 2 | Add case, line, agent, bundle and step tags to every call in C3 | Platform | Tags on all new calls |
| 3 | Join cost data to case outcomes in C7 | Platform with finance | Cost per case reportable |
| 4 | Define layers, owners and sources | Finance | Layer table approved |
| 5 | Set the denominator and the reversal window by case type | Operations with finance | Rules recorded in K7 |
| 6 | Issue monthly showback to each line | Finance | First showback sent |

## 68.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Tags | Calls carrying case, line and bundle tags | 100% |
| Coverage | Cost layers with an owner and a source | 100% |
| Reconciliation | Attributed spend against the provider invoice | Within the agreed tolerance |
| Denominator | Unit costs using correctly resolved cases | 100% |
| Freshness | Assumption table reviewed in the last quarter | Yes |

Sign-off evidence: the layer table, a reconciliation to the invoice, a sample of cases traced from tag to cost and the showback report. After release, reconcile every month.

## 68.6 Regulatory Lens

- **Practice standard (Cited).** The FinOps Foundation framework describes unit economics as linking cost to business measures, and lists cost per case resolved as an example of a business unit metric next to resource measures such as cost per token. It is a practice framework, not a rule. Checked 13 December 2026.
- **All regions (not checked).** No rule was found that fixes how a bank must compute the cost of an automated decision. Confirm with finance and audit whether internal policy or financial reporting rules apply.
- **What this means for design.** Cost data that a regulator may ask for later, for example in a fair value review ([Chapter 70](070-is-the-agent-fleet-worth-it.md)), needs the same attribution and the same denominator as the business case.
- **What an examiner or auditor will ask for.** The cost model, the assumption table with dates, the reconciliation and the way costs are attributed to lines.

This section is orientation, not legal advice.

## 68.7 Leadership Directive

> **Directive: every business case and every report states the cost of a correctly resolved case, fully loaded, with its assumptions.**
>
> **Owner:** Chief financial officer for the model and the rules; head of platform engineering for tags and data.
>
> **Deliver:**
>
> 1. Within 30 days: a first fully loaded figure with assumptions marked.
> 2. Within one release cycle: case, line and bundle tags on every call and a monthly showback.
> 3. Every quarter: a review of the assumption table and a reconciliation to invoices.
>
> **Escalate immediately if:** a business case is found that uses the invoice figure alone; attributed spend differs from the invoice beyond tolerance; or an assumption is found out of date by more than a quarter.


---

[Previous: Chapter 67](067-vendor-concentration-exit-plans.md) | [Contents](README.md) | [Next: Chapter 69](069-cheaper-model-raised-total-cost.md)
