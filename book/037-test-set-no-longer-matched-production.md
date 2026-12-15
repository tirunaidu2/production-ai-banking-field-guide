# Chapter 37. The Test Set No Longer Matched Production

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C5 Evaluation Service holds labeled cases, and every release gate (Chapters 18, 19 and 32) leans on them. A test set is a photograph of the past. This chapter keeps it useful as policies, scams, products and customers change. It applies from Stage 1 and changes how C5 builds and refreshes its sets.

## 37.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The regression set of 2,000 labeled cases was built a year ago. Since then, one policy changed ([Chapter 10](010-policy-retired-last-quarter.md)), a new product launched and a new scam pattern appeared that now makes up 3% of claims. The agent passes 97% of the old set. In production, the new pattern is handled badly, and in the test set, 300 cases carry labels that reflect a retired policy, so the correct agent is marked wrong on them and the team has been tuning the agent to match the old labels.

| Item | Detail |
| --- | --- |
| Symptom | Evaluation scores stayed high while production quality fell, and some correct behavior was scored as an error |
| Expected behavior | The test set represents current production, current policy and current threats, and its labels are audited |
| Observed behavior | A year-old set was used unchanged |
| Business exposure | False assurance; tuning toward obsolete answers; blind spots on new patterns |
| Urgency | Medium, and it grows with time |
| Accountable executive | The head of model risk |
| Components | C5, C4, C7, S6; contracts K3, K4 |

## 37.2 Diagnosis

Ask four questions.

1. **Coverage.** How does the mix of the test set compare with the mix of recent production by class, region, channel and product?
2. **Labels.** How many labels were set under a policy that has since changed?
3. **New patterns.** Which patterns appear in production and never in the set?
4. **Agreement.** Do two trained reviewers still give the same label on a sample?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Input drift | The class mix differs from production by more than the agreed limit | Mix comparison |
| Stale labels | Labels cite policy versions that were retired | K4 versions against labels |
| New typologies | Production cases with no similar case in the set | Cluster comparison |
| Set reused to tune the agent | The agent improved on the set and not on production | Score against outcome monitors |
| Label noise | Reviewers disagree on a sample | Label audit |

Tuning against a fixed set also wears it out. After many rounds, a set stops measuring the agent and starts measuring how well the agent fits the set.

## 37.3 Prescriptive Solution

**Containment.** Pause tuning against the set. Mark labels that depend on retired policy and exclude them from gates until they are relabeled.

**Durable fix.** Five parts.

1. **Two sets.** A frozen core set tracks change over time under a fixed yardstick. A rolling set is refreshed from recent production on a schedule.
2. **Labels carry policy versions.** Each label records the policy version in force (K4), and a policy change flags every label that depends on it for relabeling.
3. **A path for new patterns.** Fraud analysts and operations add cases of new patterns within days. Each confirmed pattern gets a segment in the set with a minimum size.
4. **Hold-out sets.** A separate set is never used for tuning. It is used for release confirmation ([Chapter 32](032-cannot-tell-whether-agent-is-better.md)) and is replaced on a schedule.
5. **Measure drift.** C5 compares the production mix with the set mix every week and reports the gap.

Worked example. If 15% of a 2,000-case set carries labels from a retired policy, 300 cases are wrong. A correct agent will fail some of them, and a team tuning toward them will make the agent worse in production. If a new pattern is 3% of 12,000 daily claims, 360 cases a day are being handled with no test coverage at all. To expect at least three test failures on that pattern at an error rate of 1%, the segment needs about 300 cases.

**Trade-offs.** Relabeling and refresh need reviewer time, and a rolling set makes trends harder to compare. The frozen core exists to preserve comparability.

**Residual risk.** A pattern nobody has noticed cannot be in the set. Outcome monitors and complaints remain the backstop.

**The leadership decision.** Approve the budget for labeling and refresh. Set the maximum age of a set and the maximum drift allowed before releases are paused.

## 37.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Pause tuning and flag labels tied to retired policy | Model risk | Flagged labels excluded |
| 2 | Split into a frozen core, a rolling set and a hold-out | Model risk with platform | Three sets in C5 |
| 3 | Record the policy version on every label | Platform | Policy change flags labels automatically |
| 4 | Create the new-pattern intake with minimum segment sizes | Fraud with operations | Intake process live |
| 5 | Report mix drift weekly | Platform | Report reviewed by the owner |
| 6 | Audit label agreement on a sample each quarter | Model risk | Agreement reported with a range |

## 37.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Label currency | Labels tied to a current policy version | 100% |
| Coverage | Production classes with at least the minimum cases in the set | 100% |
| Drift | Gap between production and set mix | Under the limit the owner sets |
| Hold-out discipline | Tuning runs that touched the hold-out | Zero |
| Label agreement | Reviewer agreement on audited samples | Above the limit the owner sets |

Sign-off evidence: the set inventory with ages, the drift report, the label audit and the new-pattern log. After release, review the sets every quarter and after every policy change.

## 37.6 Regulatory Lens

- **Ongoing monitoring (Cited).** The US guidance of April 2026 expects banks to check whether a model still performs as products, exposures, clients and data change, with a plan that reassesses limitations (SR 26-2, Section V). It excludes generative and agentic AI from scope, so it is a standard to borrow. Checked 11 December 2026.
- **What this means for design.** An evaluation set that no longer represents production is not monitoring. Its age and drift are facts a validator will ask about.
- **What an examiner or auditor will ask for.** The age of each set, how it is refreshed, and how labels follow policy changes.

This section is orientation, not legal advice.

## 37.7 Leadership Directive

> **Directive: an evaluation set is current, versioned against policy and kept out of tuning.**
>
> **Owner:** Head of model risk.
>
> **Deliver:**
>
> 1. Within 7 days: tuning paused and stale labels excluded.
> 2. Within one quarter: frozen, rolling and hold-out sets, policy-versioned labels and weekly drift reports.
> 3. On every policy change: affected labels flagged and relabeled before the next release.
>
> **Escalate immediately if:** a release is approved on a set past its maximum age; a hold-out set is found used for tuning; or a production pattern is found with no test coverage.


---

[Previous: Chapter 36](036-scam-classified-as-authorised-payment.md) | [Contents](README.md) | [Next: Chapter 38](038-dashboard-counted-only-finished-cases.md)
