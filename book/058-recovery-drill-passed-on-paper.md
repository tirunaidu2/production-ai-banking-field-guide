# Chapter 58. The Recovery Drill Passed on Paper and Failed in Practice

> **Context in brief.** Chapters 54 to 57 describe what the platform does when a dependency is slow, a region is lost, every model provider fails and a backlog must drain. Each rests on plans that were written in calm. This chapter covers whether the plans work. It applies from Stage 1 and changes the exercise programme, the runbooks, the configuration controls and the way results reach the board.

## 58.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

For two years, the bank's recovery exercise for the platform was a meeting. People read the runbook aloud, agreed it made sense and signed it off. In the first real regional failure, the runbook names a service account that was retired a year ago, the second region has a different version of the policy store (C2) than the first, the model quota in the second region is a tenth of the primary's, the person named as incident lead has left, and a restore of the decision ledger from backup takes eleven hours, not the one hour the plan states. Recovery takes most of a working day against a tolerance of four hours.

| Item | Detail |
| --- | --- |
| Symptom | A recovery plan that had never been run, failing in several places at once when needed |
| Expected behavior | Every plan is exercised in ways that can fail, results are measured against the tolerance, and findings are fixed and re-tested |
| Observed behavior | A discussion-only exercise, drift between regions, untested restores and out-of-date contacts |
| Business exposure | Recovery far beyond tolerance; missed deadlines; findings from regulators; loss of confidence at the board |
| Urgency | High |
| Accountable executive | The chief technology officer, with the head of operational resilience |
| Components | C4, C2, C7, C8, E2, E3; every recovery plan in Chapters 54 to 57 |

## 58.2 Diagnosis

Ask four questions.

1. **Kind.** What kinds of exercise have been run: reading, component tests, full failover or live drills?
2. **Measure.** Did any exercise measure the recovery time and the data loss against the tolerance?
3. **Drift.** Do the primary and recovery environments match in code, configuration, access and capacity?
4. **Follow-up.** What happened to the findings of the last exercise?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Discussion-only exercises | No timings or failures recorded | Exercise records |
| Configuration drift | Different versions or settings by region | C4 and deployment records |
| Untested backups | No record of a timed restore | Backup logs |
| Stale people and access | Named people or accounts no longer exist | Roster and C8 |
| Findings not closed | Same finding in successive years | Findings register |

A plan that has never been run has unknown quality. If each of twelve steps has a 90% chance of working as written, the whole plan works about 28% of the time.

## 58.3 Prescriptive Solution

**Containment.** Run the restore of the decision ledger now and time it. Compare the recovery region with the primary for versions, settings, access and quotas, and correct the differences. Confirm named people and accounts in the runbooks.

**Durable fix.** Five parts.

1. **A ladder of exercises.** Discussion exercises test the logic. Component tests fail one part at a time. Full failover tests move real workloads to the recovery region. Drills in production, under control, test the people. Each plan is tested at the highest rung that the risk allows, at least once a year.
2. **Measured against tolerance.** Every exercise records the recovery time, the data lost and the work that was held, and compares them with the board's tolerances.
3. **Parity by design.** Code, configuration, policy, prompts, access and quotas are deployed to both regions by the same pipeline, and a daily check reports any difference.
4. **Restores, not backups.** A backup counts only when it has been restored and checked on a schedule. The restore time is a recorded measure.
5. **Findings closed.** Every failure becomes a finding with an owner and a date, and is re-tested. The board sees the results, the open findings and their age.

Worked example. Take a recovery plan with 12 steps that have never been run. If each has a 90% chance of working as written, the plan works as written with probability 0.9 to the power 12, which is about 28%. After an exercise has found and fixed the failures, assume each step works 99% of the time. The plan then works as written with probability 0.99 to the power 12, about 89%. The remaining 11% is what the next exercise is for. A discussion would have found none of the failures.

**Trade-offs.** Real failover tests cost money and carry some risk of causing an incident. They are staged from small to large, and run in agreed windows with rollback. A bank that never tests does not avoid the risk. It meets it on the worst day.

**Residual risk.** A test cannot cover every scenario. The scenario list is reviewed each year with the incidents of the year and with new dependencies, such as a new model provider.

**The leadership decision.** Approve the ladder, the budget for real tests and the rule that a plan is not counted as tested until it has been run at the agreed rung with a measured result.

## 58.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Time a restore of the decision ledger and compare regions | Platform with operations | Times and differences recorded |
| 2 | Set the exercise ladder and the scenario list | Operational resilience | Programme approved |
| 3 | Build the pipeline and daily parity check | Platform | Differences between regions reported daily |
| 4 | Schedule timed restores of every recovery asset | Platform | Restore times recorded and trended |
| 5 | Run a component test and then a full failover test | Platform with operations | Results measured against tolerance |
| 6 | Build the findings register and board report | Operational resilience | Findings tracked to closure |

## 58.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Tolerance | Recovery time and data loss in a full test | At or under the tolerance |
| Restore | Timed restores of the decision ledger | Inside the planned time |
| Parity | Differences between regions found by the daily check | Zero unresolved |
| Coverage | Plans exercised at the agreed rung in the year | 100% |
| Findings | Findings past their due date | Zero |

Sign-off evidence: the exercise programme, the results of each exercise against tolerance, the parity reports, the restore log and the findings register. After release, report to the board every quarter.

## 58.6 Regulatory Lens

- **Australia (Cited).** The business continuity programme must include an annual exercise, cover all critical operations, test the ability to meet tolerance levels in severe but plausible scenarios, and have results reviewed by the board (Prudential Standard CPS 230). Checked 12 December 2026.
- **European Union (Cited, secondary).** Financial entities other than microenterprises must keep a digital operational resilience testing programme, with tests at least yearly on systems that support critical or important functions, drawn from tests such as scenario-based, performance and end-to-end testing (Regulation (EU) 2022/2554, Articles 24 and 25). Checked 12 December 2026.
- **United Kingdom (Cited).** Firms must be able to remain within their impact tolerances in severe but plausible scenarios, and testing is how they show it (Prudential Regulation Authority, Statement of Policy on operational resilience and Supervisory Statement 1/21). Checked 12 December 2026.
- **Other regions (not checked).** Singapore, Hong Kong, India, Nigeria, South Africa and the United States have their own expectations for testing. Confirm each with counsel.
- **What this means for design.** Testing is not a separate project. It is the evidence that every earlier chapter works. A regulator will ask for the result, not for the plan.
- **What an examiner or auditor will ask for.** The programme, the test reports against tolerance, the restore logs, the findings register and the board minutes.

This section is orientation, not legal advice.

## 58.7 Leadership Directive

> **Directive: no recovery plan counts as tested until it has been run, measured against tolerance, and its failures fixed and re-tested.**
>
> **Owner:** Chief technology officer for the platform tests; head of operational resilience for the programme and board reporting.
>
> **Deliver:**
>
> 1. Within 7 days: a timed restore of the decision ledger and a comparison of the two regions.
> 2. Within one release cycle: the daily parity check, the restore schedule and the findings register.
> 3. Within one year: every plan exercised at its agreed rung, including a full failover, with results to the board.
>
> **Escalate immediately if:** a restore or failover exceeds its tolerance; a difference between regions is found unresolved for more than a day; or a finding is found past its due date.


---

[Previous: Chapter 57](057-backlog-recovery-overwhelmed-processor.md) | [Contents](README.md) | [Next: Chapter 59](059-cannot-reconstruct-what-agent-did.md)
