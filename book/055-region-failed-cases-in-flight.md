# Chapter 55. A Region Failed With Cases in Flight

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), the platform runs in one primary region with a second region for recovery. [Chapter 42](042-data-left-permitted-jurisdiction.md) tied each case to the jurisdiction in which its data may live, so the second region is not any region. Chapters 24 and 30 made every action safe to repeat. This chapter covers the moment a whole region is lost while thousands of cases and a few dozen actions are in flight. It applies from Stage 1 and changes E2, E7, E8, C7 and the recovery design.

## 55.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The primary region goes dark during the morning peak. The team fails over to the second region, where state was replicated with a delay of about ninety seconds. Workflows resume from their last copied state. For some cases, the platform had already posted a refund to the ledger in the last minute and a half, but the record of it was not copied. The workflow replays the step and posts again. The primary region's workers, which are not dead but cut off, also come back and continue the same cases. Two regions now work the same cases, and a few customers are refunded twice.

| Item | Detail |
| --- | --- |
| Symptom | Duplicate or lost actions after failover, two sets of workers acting on the same cases, and a recovery time nobody had measured |
| Expected behavior | Failover loses no decision, repeats no action and stays within the case's permitted jurisdiction, and it finishes within the stated tolerance |
| Observed behavior | Asynchronous replication of everything, no record written before an action, no fencing of the old region |
| Business exposure | Duplicate payments; lost approvals; two writers on a case; data in the wrong jurisdiction; a recovery longer than the bank has said it can tolerate |
| Urgency | Critical |
| Accountable executive | The chief technology officer, with the head of payments operations |
| Components | E2, E3, E7, E8, E9, C7; contracts K1, K3, K5, K7 |

## 55.2 Diagnosis

Ask four questions.

1. **Loss.** What is the longest span of data that failover can lose, for each kind of data?
2. **Intent.** Is an action's intent written and replicated before it is sent, so that a resumed workflow can see it?
3. **Fence.** What stops workers in the lost region from acting after failover?
4. **Place.** Is the second region permitted to hold each case's data?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Same replication for all data | Decisions and traces share one delay | Storage configuration |
| Intent written after the call | Action in the ledger with no matching record | C7 against S1 and S2 |
| No fencing | Two workers hold the same case | E2 leases and logs |
| Region choice ignores jurisdiction | EU cases appear in a non-EU region | K7 and routing |
| Untested time to recover | No measured recovery time | Exercise records |

The design question is not how to avoid losing any data in a disaster. It is which data may be lost, which may not, and how the platform finds out what really happened.

## 55.3 Prescriptive Solution

**Containment.** Stop all workers in the lost region, or fence them off the ledger and processor. Before resuming any case in the second region, compare the intents and actions of the last few minutes against S1 and S2. Hold cases whose state cannot be matched.

**Durable fix.** Five parts.

1. **Two classes of data.** Decision records, approvals, intents and action outcomes (C7, E9) replicate with no loss, which means the write is confirmed in both places. Traces and other rebuildable data replicate with a delay, and the tolerance is stated.
2. **Intent before action.** The platform writes and replicates the intent, with its idempotency key, before it calls S1 or S2. After failover, a step is resumed only after it is matched against the external system by that key (Chapters 24 and 30).
3. **Reconcile, then resume.** Failover begins with a reconciliation of every case that had an action in flight, and only then are cases released to workers.
4. **Fencing.** Each case is held under a lease with a number that increases. The ledger gateway rejects calls from a lower number, so cut-off workers cannot act ([Chapter 28](028-two-writers-same-case.md)).
5. **A region that is allowed.** Each case fails over only to a region that K7 permits ([Chapter 42](042-data-left-permitted-jurisdiction.md)). Where there is none, the case waits or is handled under a manual procedure.

Worked example. Assume a replication delay of 90 seconds, and a peak of 180 agent steps a minute ([Chapter 49](049-token-limits-cap-throughput.md)). The platform could lose up to 1.5 minutes of writes, which is 270 steps. If one step in nine is money-moving, that is 30 actions that may have happened without a surviving record. Replayed without matching, they could post twice: 30 duplicates, each needing detection and recovery. With intents and outcomes replicated with no loss, the number of unknown actions is the few that were mid-call, and matching them by key resolves them. Assume that recovery takes 15 minutes, against a tolerance of 30. Then the platform is within tolerance with 15 minutes to spare, to be shown by test and not by assumption.

**Trade-offs.** Replication with no loss adds delay to every decision write and costs capacity. It applies to the small set of records that cannot be lost. Fencing and reconciliation add complexity, which is paid for in drills.

**Residual risk.** If both regions fail, or no permitted region is available for some cases, those cases wait, and the manual procedure of [Chapter 56](056-every-model-provider-degraded.md) applies.

**The leadership decision.** Approve the two classes of data and the tolerances for each. Approve that failover waits for reconciliation. Approve the cost of a second region that meets residency rules.

## 55.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Fence the lost region and reconcile recent actions before resuming | Platform with operations | Reconciliation report shows no unmatched action |
| 2 | Classify all data by loss tolerance | Architecture with risk | Table approved by risk |
| 3 | Replicate decisions, approvals and outcomes with no loss | Platform | Region-kill test shows no lost record |
| 4 | Write intent with key before each external call | Platform | No call without a prior intent |
| 5 | Add leases with fencing numbers at the gateway | Platform | Stale worker calls refused in test |
| 6 | Tie failover targets to K7 and time the recovery | Platform with compliance | Recovery time recorded in an exercise |

## 55.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Data loss | Lost decisions, approvals or outcomes in a region-kill test | Zero |
| Duplicates | Duplicate actions after failover | Zero |
| Fencing | Calls accepted from a stale worker | Zero |
| Place | Cases resumed in a region K7 does not permit | Zero |
| Time | Recovery time against the tolerance | At or under the tolerance |

Sign-off evidence: a region-kill test under load, the reconciliation report, the fencing test and the recovery time record. After release, repeat a region-kill test every six months.

## 55.6 Regulatory Lens

- **Australia (Cited).** For each critical operation, an entity must set a maximum tolerable disruption period and a maximum acceptable data loss, and the board approves them (Prudential Standard CPS 230). Checked 12 December 2026.
- **United Kingdom (Cited).** The impact tolerance includes a time-based measure, and the firm must be able to stay within it in severe but plausible scenarios (Prudential Regulation Authority, Supervisory Statement 1/21). Checked 12 December 2026.
- **European Union (Cited).** Transfers of personal data to a third country may take place only if the conditions of the General Data Protection Regulation are met (Article 44), so a failover region outside the permitted area needs a lawful basis. Checked 11 December 2026.
- **What this means for design.** The two numbers a regulator asks for are how long the service may be down and how much data it may lose. They set the design.
- **What an examiner or auditor will ask for.** The tolerances, the replication design by data class, the region-kill test results and the record of any failover.

This section is orientation, not legal advice.

## 55.7 Leadership Directive

> **Directive: failover loses no decision, repeats no action and stays within a permitted region, and the recovery time is measured.**
>
> **Owner:** Chief technology officer for recovery; head of payments operations for reconciliation.
>
> **Deliver:**
>
> 1. Within 24 hours: the fencing and reconciliation steps written into the failover runbook.
> 2. Within one release cycle: data classes, no-loss replication, intent before action and fencing.
> 3. Every six months: a region-kill test under load with timing.
>
> **Escalate immediately if:** a duplicate or lost action is found after a failover or test; a stale worker is found acting; or recovery time exceeds the tolerance.


---

[Previous: Chapter 54](054-slow-dependency-took-down-everything.md) | [Contents](README.md) | [Next: Chapter 56](056-every-model-provider-degraded.md)
