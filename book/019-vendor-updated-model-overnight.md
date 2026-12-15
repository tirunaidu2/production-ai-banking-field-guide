# Chapter 19. The Vendor Updated the Model Overnight

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C3 Model Gateway is the only path to a model, C5 Evaluation Service tests behavior, C6 Trace and Observability Store records calls, and C1 Agent Registry records which model each agent uses. [Chapter 3](003-model-risk-agents-out-of-scope.md) required a challenger for every agent. This chapter handles the case where the model changes under the agent without anyone on the bank's side changing anything. It applies from Stage 1 and changes C3, C5 and C6.

## 19.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The agent calls its model by a name that the vendor re-points to a newer version without notice. On Monday morning, the share of cases for which the agent proposes a refund rises from 40% to 44%. No bank change is scheduled. The agent's instructions are identical. The change shows up in a dashboard on Tuesday, and the first explanation offered is a rise in fraud.

| Item | Detail |
| --- | --- |
| Symptom | Agent behavior shifted with no change on the bank's side |
| Expected behavior | A model change is a planned event: tested, approved, dated and reversible |
| Observed behavior | A floating model alias moved to a new version, and nothing noticed for a day |
| Business exposure | About 480 extra refund proposals a day; unexplained outcome shifts; a model in production that was never validated |
| Urgency | High |
| Accountable executive | The head of platform engineering, with the head of model risk |
| Components | C3, C5, C6, C1, E3 |

## 19.2 Diagnosis

Ask four questions.

1. **Version.** Which exact model version handled each call, and did it change?
2. **Timing.** Does the change in outcomes begin at the same time as a change in the version string or in vendor behavior?
3. **Inputs.** Did the mix of cases, regions or channels change at the same time?
4. **Control.** Does the same input, replayed now, produce a different result than it did last week?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Floating alias | C3 calls name a family, not a dated version | C3 configuration |
| Version not recorded | Traces lack the resolved version | C6 spans |
| Real shift in cases | Input mix changed on the same date | Case intake statistics |
| Vendor-side change in safety or formatting behavior | Same input gives a different style or refusal rate | Replay of a fixed set |
| Tool or prompt change | A C4 or tool release on the same date | C4 history; release logs |

Replaying a fixed set of cases is the cleanest test. If the same cases produce different answers with no change on the bank's side, the model moved.

## 19.3 Prescriptive Solution

**Containment.** Pin to the last known version if the vendor still serves it. If it does not, route the affected agent to a person for the decisions that matter until the new version has been tested.

**Durable fix.** Five parts.

1. **Pin the model.** C3 calls only dated, specific versions. A floating alias is not allowed in production. The version used is written to every trace.
2. **A nightly golden set.** C5 runs a fixed set of labeled cases through every pinned model each night and compares results with a stored baseline. A difference above a threshold alerts an owner.
3. **Shadow before cutover.** A new version first runs on a copy of live traffic with no effect on customers, and the platform compares outcomes with the current version before any switch.
4. **Outcome monitors.** C6 tracks the rates that reflect behavior: refund proposals, escalations, refusals, approvals needed, and handling time. They are charted against control limits.
5. **Vendor change terms.** The contract and the vendor relationship require advance notice of model changes and retirement dates, and a named contact. Retirement dates go on a calendar owned by the platform team.

Worked example. With 12,000 cases a day and a baseline refund proposal rate of 40%, the standard error of a daily proportion is the square root of 0.4 x 0.6 / 12,000, about 0.45 percentage points. A move of 4 points is about nine standard errors, so a daily monitor flags it on the first day. A move of half a point is only about one standard error, and a daily monitor cannot see it for weeks. The nightly golden set exists for those quiet shifts.

**Trade-offs.** Pinning means the bank owns the migration work when a version is retired, and shadow runs cost compute. Vendors may retire versions on short timelines, so plan migrations as routine work, not emergencies.

**Residual risk.** A pinned version can be withdrawn by the vendor, and a golden set cannot capture every behavior. A tested fallback ([Chapter 23](023-fallback-model-different-notice.md)) and a migration calendar reduce the exposure.

**The leadership decision.** Approve the no-floating-alias rule. Set the thresholds that trigger a pause. Decide who may approve a model version change, and treat it as a model risk event.

## 19.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Pin every production agent to a dated version | Platform | No alias in C3 configuration |
| 2 | Write the resolved version to every trace | Platform | C6 spans carry the version |
| 3 | Build the nightly golden set and baseline | Operations with platform | Nightly run alerts on a seeded difference |
| 4 | Build shadow comparison for new versions | Platform | A candidate version runs on live traffic without effect |
| 5 | Add outcome monitors with control limits | Platform | A seeded shift raises an alert |
| 6 | Add vendor notice duties and a retirement calendar | Vendor management | Dates are recorded and owned |

## 19.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Pinning | Production calls using a dated version | 100% |
| Trace coverage | Spans carrying the resolved model version | 100% |
| Golden set | Nightly runs completed, with comparison against baseline | Every night |
| Detection | Seeded behavior shift detected within the agreed time | Yes |
| Cutover control | Version changes without shadow results and approval | Zero |

Sign-off evidence: the pinned version list, a seeded drift test, the shadow comparison for the last change, and the vendor notice terms. After release, review the retirement calendar every month.

## 19.6 Regulatory Lens

- **Vendor models are in scope (Cited).** The UK model risk principles of May 2023 apply to models whether developed in-house or externally, including vendor models (PRA SS1/23). The US guidance of April 2026 says banks should understand a vendor model's design and performance, validate it, monitor its outputs and justify customizations (SR 26-2, Section VII). The US guidance excludes generative and agentic AI from its scope. Checked 11 December 2026.
- **Accountability stays with the bank (Cited, secondary).** The MAS guidelines of 7 October 2026 are reported to say that using third-party AI does not transfer accountability (see the Atlas). Read the primary text before relying on that.
- **What this means for design.** A silent vendor change is a model change you did not validate. The platform's job is to make such a change visible and reversible.
- **What an examiner or auditor will ask for.** The model versions in use on a date, the evidence for each version's testing, and the monitoring that would detect a change.

This section is orientation, not legal advice. Confirm third-party and outsourcing duties with counsel for each region.

## 19.7 Leadership Directive

> **Directive: no production agent runs on a model version that the bank has not tested and chosen.**
>
> **Owner:** Head of platform engineering for pinning and monitoring; head of model risk for approval of version changes.
>
> **Deliver:**
>
> 1. Within 24 hours: every production agent pinned to a dated version, or routed to people for material decisions.
> 2. Within one release cycle: the nightly golden set, resolved versions in traces, and outcome monitors.
> 3. Before the next retirement date: shadow comparison and approval for the replacement.
>
> **Escalate immediately if:** an agent is found on an unpinned version; a model change is found with no approval record; or a monitor shows a behavior shift with no change on the bank's side.


---

[Previous: Chapter 18](018-prompt-edit-fixed-one-broke-forty.md) | [Contents](README.md) | [Next: Chapter 20](020-routing-hard-case-cheap-model.md)
