# Chapter 38. The Dashboard Counted Only the Cases the Agent Finished

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C6 Trace and Observability Store and C7 Decision Ledger feed the quality dashboards that management and risk functions read. A rate is only as honest as its denominator. This chapter makes sure the dashboard counts every case that entered, including those the agent escalated, abandoned or timed out. It applies from Stage 1 and changes reporting from C5, C6 and C7.

## 38.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The quarterly report says the dispute agent is 97% accurate. Of 12,000 cases a day, the agent completes 8,400 and escalates or abandons 3,600, because they are hard, ambiguous or incomplete. The 97% is measured on the 8,400. The cases most likely to go wrong are the ones the report leaves out, and nobody reports how the 3,600 turned out.

| Item | Detail |
| --- | --- |
| Symptom | A headline quality figure was calculated on a favorable subset of cases |
| Expected behavior | Quality is reported over every case that entered, with outcomes for each path |
| Observed behavior | Only completed cases were counted |
| Business exposure | Overstated performance to management and regulators; hidden failures in the escalated and abandoned paths |
| Urgency | Medium to high |
| Accountable executive | The head of model risk, with the head of payments operations |
| Components | C5, C6, C7, E2, E9 |

## 38.2 Diagnosis

Ask four questions.

1. **Denominator.** What is the count behind the headline figure, and how does it relate to the number of cases that entered?
2. **Paths.** How many cases were completed, escalated, abandoned, timed out or reopened, and how did each end?
3. **Selection.** Are the excluded cases different in kind from the included ones?
4. **Later outcomes.** What happened to the cases after they closed: complaints, reversals, repeat contact?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Completed-only metric | The count equals completed cases | Dashboard definition |
| No outcome for escalated cases | Escalations have no recorded result | C7 records |
| Short observation window | Quality measured at close, not 30 days later | Outcome timing |
| Reopened cases not counted | Reopens are logged as new cases | E2 case model |
| Success defined by the agent | Completion is counted as success | Metric definition |

This is survivorship bias. A system that can decline hard cases will look excellent if the report counts only the cases it accepted.

## 38.3 Prescriptive Solution

**Containment.** Withdraw the headline accuracy figure and replace it with a table that shows all paths and their counts until the new definition is in place.

**Durable fix.** Five parts.

1. **Every case in the denominator.** Reports start from all cases that entered. Each case has exactly one final path: completed by the agent, handled by a person after escalation, abandoned, timed out or rejected.
2. **Outcome for every path.** Escalated and abandoned cases get quality measures too, from sampling.
3. **Delayed outcomes.** Quality includes reopen rate, complaint rate and reversal rate at 30 days, joined back to the case.
4. **End-to-end measures.** Headline measures are correct outcomes per case entered, and time to correct outcome, by class and region.
5. **Show the paths.** Dashboards display the share of cases by path next to the quality of each, so a shift from completion to escalation is visible.

Worked example. Of 12,000 cases, 8,400 are completed at 97% accuracy: 8,148 correct, which is 67.9% of all cases entering. The remaining 3,600 are handled by people or abandoned. If people handle 3,000 of them at 98% accuracy, that is 2,940 correct, and 600 are abandoned or timed out. End to end, correct outcomes are 8,148 + 2,940 = 11,088, which is 92.4% of cases entered, and 5% of cases, 600, have no good outcome. The figure of 97% is true of one slice and says nothing of the 600.

**Trade-offs.** End-to-end measures look worse than completed-only ones, and some leaders will resist them. Sampling the escalated and abandoned paths costs reviewer time.

**Residual risk.** Delayed outcomes arrive late and are incomplete. State the observation window, and report provisional figures as such.

**The leadership decision.** Approve the rule that every quality figure states its denominator. Approve the end-to-end measure as the headline.

## 38.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Withdraw the headline and publish the path table | Model risk | Table published |
| 2 | Assign every case one final path in the case model | Platform | No case without a path |
| 3 | Sample outcomes on escalated and abandoned paths | Model risk with operations | Sampling plan sized ([Chapter 32](032-cannot-tell-whether-agent-is-better.md)) |
| 4 | Join delayed outcomes back to cases | Platform | 30-day outcomes linked |
| 5 | Define end-to-end measures by class and region | Model risk with finance | Definitions approved |
| 6 | Rebuild dashboards to show paths with quality | Platform | Dashboard live |

## 38.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Denominator | Cases entering that appear in exactly one path | 100% |
| Path outcomes | Paths with a sampled quality figure and range | 100% |
| Delayed outcomes | Closed cases joined to 30-day outcomes | At or above the target the owner sets |
| Headline definition | Reports stating their denominator | 100% |
| Reconciliation | Dashboard counts against case intake counts | Equal |

Sign-off evidence: the path table, reconciliation with intake, the sampling plan and a sample of delayed outcome joins. After release, reconcile counts every month.

## 38.6 Regulatory Lens

- **Monitoring must reflect reality (Cited).** The US guidance of April 2026 expects banks to check whether a model still performs as expected as products, clients and data change, and to have response procedures when it does not (SR 26-2, Section V). It excludes generative and agentic AI from scope, so it is a standard to borrow. Checked 11 December 2026.
- **Records must be complete (Cited).** The FATF standard asks for records detailed enough to reconstruct transactions (Financial Action Task Force, n.d., Recommendation 11). A metric that omits cases cannot support such a reconstruction. Checked 11 December 2026.
- **What this means for design.** A figure given to a regulator or board must be one the platform can reconcile to the intake count.
- **What an examiner or auditor will ask for.** The definition and denominator of each reported figure and its reconciliation.

This section is orientation, not legal advice.

## 38.7 Leadership Directive

> **Directive: every quality figure states its denominator and covers every case that entered.**
>
> **Owner:** Head of model risk for definitions; head of platform engineering for the data.
>
> **Deliver:**
>
> 1. Within 7 days: the completed-only headline withdrawn and the path table published.
> 2. Within one quarter: one final path per case, sampled outcomes for every path and 30-day outcomes.
> 3. Every month: counts reconciled to intake.
>
> **Escalate immediately if:** a reported figure is found with an undefined denominator; a case is found with no final path; or dashboard counts fail to reconcile with intake.


---

[Previous: Chapter 37](037-test-set-no-longer-matched-production.md) | [Contents](README.md) | [Next: Chapter 39](039-email-carried-injected-instruction.md)
