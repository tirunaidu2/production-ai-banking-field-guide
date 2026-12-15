# Chapter 64. Canary Healthy, Outcomes Bad Days Later

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), every change to a prompt, policy, model, retrieval index or tool is released through C4 Prompt and Configuration Store and checked by C5 Evaluation Service ([Chapter 32](032-cannot-tell-whether-agent-is-better.md)). A canary releases a change to a small share of traffic first. This chapter covers a canary that looks healthy because it measures the wrong things at the wrong time. It applies from Stage 1 and changes C4, C5, C6 and the release procedure.

## 64.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A new prompt for the dispute agent goes to 5% of cases. For two hours, latency, error rate, approval rate and cost per case all sit inside their limits, so the release moves to 100%. Over the next week, reversals of the agent's decisions rise, complaints follow and a group of customers is found to have been refused refunds they were owed. The harm showed in signals that take days to mature: a customer disputes the outcome, a reviewer overturns it, a chargeback is decided. The canary ended before any of those signals could appear.

| Item | Detail |
| --- | --- |
| Symptom | A release judged healthy on early signals that proves harmful on late ones |
| Expected behavior | A release widens only when the signals that reveal harm have had time to appear, in proportion to the exposure |
| Observed behavior | A two-hour canary on technical measures, with no outcome measures and no hold period |
| Business exposure | Wrong decisions at full volume before the harm is visible; remediation of a week of cases; customer harm |
| Urgency | High |
| Accountable executive | The head of platform engineering, with the head of operations |
| Components | C4, C5, C6, C7, E2, E9; contracts K3, K7 |

## 64.2 Diagnosis

Ask four questions.

1. **Signals.** Which measures reveal a wrong decision, and how long after the decision does each become visible?
2. **Window.** Was the canary held at least as long as the signals it relied on?
3. **Sample.** Did the canary see enough cases, of the right kinds, to show a difference?
4. **Cohort.** Can every case decided by the new version be found afterwards?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Technical measures only | Gate lists latency, errors and cost, with no outcome measure | Release gate in C4 |
| Window shorter than signal delay | Reversals and complaints arrive after the canary ended | C6 timelines |
| Sample too small or unbalanced | Few cases of the affected type in the canary | Canary traffic mix |
| No version tag on decisions | Affected cases cannot be listed | C7 records ([Chapter 59](059-cannot-reconstruct-what-agent-did.md)) |
| Pressure to ship | Hold periods were shortened at the last release | Release history |

A healthy canary says that the change did not break the system. It says very little about whether the change makes good decisions.

## 64.3 Prescriptive Solution

**Containment.** Pause the release at its current share. Use the version tags in C7 to list every case decided by the new version, and begin a review of that group, starting with the types most at risk.

**Durable fix.** Five parts.

1. **Two kinds of signal.** Fast signals (latency, errors, cost, refusal rate, approval-override rate, evaluation score on live samples) decide whether to continue within hours. Slow signals (reversals, complaints, chargebacks, case reopenings) decide whether to widen.
2. **A hold period by case type.** Each case type has a maturity time for its slow signals, recorded in K7. A release cannot move to the next stage until the cases from the previous stage have matured, or until a documented substitute (a shadow run or a human review sample) has been completed.
3. **Staged exposure with caps.** Releases move through stages such as 1%, 5%, 25% and 100%, with caps on both case counts and money value at each stage, so the most harm a stage can do is known before it starts.
4. **A parallel run for high-impact changes.** The new version runs beside the old one on live cases without acting, and the two answers are compared on the cases where they differ. A reviewer decides which is right for a sample of the differences.
5. **Cohort tagging and automatic holds.** Every decision carries the release version ([Chapter 59](059-cannot-reconstruct-what-agent-did.md)), so any stage can be reviewed or reversed by cohort. A gate stays closed if a slow signal is incomplete or moves beyond its limit.

Worked example. Assume 12,000 cases a day (A1), a baseline reversal rate of 2% and a seven-day maturity for reversals. Assuming cases arrive evenly across an eight-hour day, a two-hour canary at 5% sees about 150 cases. At 2% it expects 3 reversals and at 4% it expects 6, a difference that cannot be told from chance. A seven-day hold at 5% sees 600 a day, or 4,200 cases, expecting 84 reversals at 2% and 168 at 4%. The standard deviation of the baseline count is about 9, so the difference is many times larger than chance. The exposure is also bounded: if the fault had gone to 100% unnoticed for the same week, 84,000 cases (12,000 times 7) would have been decided by it, 20 times the 4,200 of the held canary.

**Trade-offs.** A seven-day hold slows each release, so the bank sorts changes by risk: a typo fix in a template needs a short hold, and a change to refund logic needs the full period. Parallel runs double the model cost for the period. Shadow data is useful only when its reviewers are independent of the team that wrote the change.

**Residual risk.** Some harm shows only after months, such as a drift in a fairness measure. Quarterly outcome reviews and the sampling that follows every release catch some of it.

**The leadership decision.** Approve hold periods by case type and the staged caps. Accept that a high-risk change takes a week to reach full volume.

## 64.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Pause the live release and list its cohort from C7 | Platform | Cohort list delivered |
| 2 | Define fast and slow signals and maturity times per case type | Operations with risk | Table recorded in K7 |
| 3 | Add outcome measures and hold periods to the release gate | Platform | Gate refuses a release with open slow signals |
| 4 | Add stage caps by count and by value | Platform with finance | Caps enforced in a test |
| 5 | Build the parallel run and the difference review | Platform with operations | Differences sampled and reviewed |
| 6 | Rehearse a harmful release that looks healthy | Risk | Gate holds it at a stage |

## 64.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Signals | Release gates with at least one slow signal | 100% |
| Hold | Releases widened before maturity without a substitute | Zero |
| Caps | Stages with a count and a value cap | 100% |
| Cohort | Decisions carrying a release version | 100% |
| Rehearsal | Seeded harmful releases stopped before 25% | 100% |

Sign-off evidence: the signal table, the gate configuration, a rehearsal record and a cohort listing test. After release, review hold periods against the real delay of signals every quarter.

## 64.6 Regulatory Lens

- **United States (Cited, secondary).** Federal guidance on model risk management was replaced on 17 April 2026 by SR 26-2 (OCC 2026-13), which is reported to keep the principles of ongoing monitoring and validation across the lifecycle at a higher level of detail. Read the primary text before relying on it. Checked 12 December 2026.
- **United Kingdom, European Union, Australia and Asia (not checked).** Supervisory expectations on change control for models and automated decisions. Confirm each with counsel, with the model risk standard already in the References (Prudential Regulation Authority SS1/23).
- **What this means for design.** Supervisors ask whether monitoring after release can show harm, not only whether the release passed its tests. A gate that records which signals it waited for is evidence.
- **What an examiner or auditor will ask for.** The gate rules, the signal table, release records with the stage reached and the time held, and a cohort review of a past release.

This section is orientation, not legal advice.

## 64.7 Leadership Directive

> **Directive: a release does not widen until the signals that reveal harm have had time to appear, and every stage has a cap on cases and on money.**
>
> **Owner:** Head of platform engineering for the gate and caps; head of operations for the signals and review.
>
> **Deliver:**
>
> 1. Within 24 hours: version tags on all live decisions and a pause on any release already moving.
> 2. Within one release cycle: outcome signals, hold periods and stage caps in the gate.
> 3. Every quarter: a rehearsal with a harmful release that looks healthy.
>
> **Escalate immediately if:** a release is found to have widened before its slow signals matured; a decision is found with no release version; or a slow signal moves beyond its limit during a hold.


---

[Previous: Chapter 63](063-audit-trail-could-be-altered.md) | [Contents](README.md) | [Next: Chapter 65](065-rollback-prompt-not-behavior.md)
