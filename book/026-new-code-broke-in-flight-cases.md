# Chapter 26. New Code Broke Cases Already in Flight

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E2 Workflow Orchestrator keeps cases alive for days or months, while the platform is released weekly. C1 Agent Registry records versions of agents, and contracts K1 to K8 carry the data between steps. This chapter changes how a release treats cases that started under an earlier version. It applies from Stage 1.

## 26.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A release reorders two steps in the chargeback workflow and renames a field in the case record. New cases run correctly. About 120,000 cases are open, and a share of them were mid-way through the old order. When they next wake up, their history no longer matches the code. Some fail, some skip a step, and a few repeat a filing. The failures appear over several days as cases wake.

| Item | Detail |
| --- | --- |
| Symptom | A release worked for new cases and broke cases that were already open |
| Expected behavior | Open cases finish on the logic they started on, or are moved to the new logic by a tested migration |
| Observed behavior | Old histories were replayed against new code |
| Business exposure | Failed and duplicated steps; missed deadlines on long cases; manual repair |
| Urgency | High, and it grows with case duration |
| Accountable executive | The head of platform engineering |
| Components | E2, C1, E3; contracts K1 to K8 |

## 26.2 Diagnosis

Ask four questions.

1. **Population.** How many cases are open, and how old are they?
2. **Difference.** What changed in step order, step names, data fields or meaning?
3. **Replay.** Does an old history replay correctly under the new code?
4. **Timing.** When do the broken cases wake, and which clocks do they carry?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Step order or name changed | Replay stops at the reordered step | E2 replay logs |
| Field renamed or retyped | Reads of old records fail or return empty | K1 to K8 schemas |
| Meaning changed with the same name | Old values interpreted by new rules | Contract change history |
| Agent version switched mid-case | A case changed agent behavior between steps | C1 version records |
| No migration test | No replay of open histories before release | Release checklist |

By Little's law, open cases equal the arrival rate times the time a case stays open. At 12,000 new cases a day and an average of 10 days open, about 120,000 cases are in flight at any moment. Every release touches them.

## 26.3 Prescriptive Solution

**Containment.** Roll back the release for open cases, or route cases that fail on wake-up to a person with their history and deadline. Do not let a failed case drop silently.

**Durable fix.** Five parts.

1. **Version every workflow.** A case records the workflow version it started on. New code keeps the old version's logic until the last case on it finishes, or until a migration moves them.
2. **Compatible contracts.** Changes to K1 to K8 add fields and do not rename, retype or reuse them. Removal happens only after no open case uses a field.
3. **Replay before release.** A sample of real, anonymized open histories is replayed under the new code in a test environment. A release with failed replays does not ship.
4. **Explicit migrations.** When a case must move versions, a migration step transforms its state, and it is tested and reversible.
5. **Agent versions follow the case rule.** A case keeps its agent and prompt version for decisions that depend on earlier ones, unless a person approves a switch.

Worked example. If a release breaks 0.1% of in-flight cases, that is 120 cases from 120,000. Because the cases wake over days, the damage appears slowly. A replay test sample must be large enough to see it. To expect at least three broken histories at a 0.1% break rate, the sample needs about 3 / 0.001, or 3,000 histories, stratified by workflow and age.

**Trade-offs.** Running two versions at once increases maintenance. Compatibility rules slow schema cleanup. These costs are small next to repairing thousands of open cases.

**Residual risk.** A replay cannot cover histories that nobody sampled, such as rare case types. Stratify the sample and add every defect found to the set.

**The leadership decision.** Approve version pinning for open cases. Set the maximum age of a supported workflow version. Approve the compatibility rule for contracts.

## 26.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Roll back or route failed cases to people with deadlines | Platform with operations | No case dropped silently |
| 2 | Record the workflow version in every case | Platform | Version present on all open cases |
| 3 | Adopt additive-only contract changes | Platform | Schema check blocks breaking changes |
| 4 | Build the replay harness over anonymized open histories | Platform | A seeded breaking change is caught |
| 5 | Write migration steps with tests and rollback | Platform | A trial migration is reversible |
| 6 | Pin agent and prompt versions to the case | Platform | A mid-case switch needs approval |

## 26.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Version recording | Open cases with a workflow version | 100% |
| Replay | Sampled histories replaying correctly under new code | 100% |
| Contract safety | Breaking contract changes released | Zero |
| Migration | Trial migrations reversed cleanly | 100% |
| Failure handling | Failed wake-ups reaching a person with the deadline | 100% |

Sign-off evidence: the replay report with sample size by stratum, the contract check, the migration test, and the version inventory. After release, watch the failed wake-up rate for as long as the longest case stays open.

## 26.6 Regulatory Lens

- **Long clocks outlive releases (Cited).** Under US Regulation E, an investigation can run up to 45 days, or 90 for certain transfers, with a provisional credit given within the first ten business days (12 CFR 1005.11). In the UK, a refused consent request can carry a 31-day moratorium that a court can extend up to 217 days (secondary; see the Atlas). Checked 11 December 2026.
- **What this means for design.** At a weekly release cadence, a 90-day case meets more than a dozen releases. Each must treat that case as a first-class customer.
- **What an examiner or auditor will ask for.** How open cases were handled in the last release, and the replay evidence.

This section is orientation, not legal advice.

## 26.7 Leadership Directive

> **Directive: a release never changes the logic under a case that is already open without a tested migration.**
>
> **Owner:** Head of platform engineering.
>
> **Deliver:**
>
> 1. Within 7 days: failed wake-ups routed to people with their deadlines, and workflow versions recorded in each case.
> 2. Within one quarter: additive-only contracts, replay in the release gate and a migration pattern.
> 3. Before each release: a replay report signed by the owner.
>
> **Escalate immediately if:** an open case is found running changed logic; a failed wake-up is found dropped; or a breaking contract change reaches production.


---

[Previous: Chapter 25](025-worker-crashed-mid-chargeback.md) | [Contents](README.md) | [Next: Chapter 27](027-core-banking-batch-window.md)
