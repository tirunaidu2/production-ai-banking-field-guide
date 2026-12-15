# Chapter 25. A Worker Crashed in the Middle of a Chargeback

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E2 Workflow Orchestrator runs long cases, E3 Agent Runtime executes steps, and E4 Agent Harness holds working state for one step. A chargeback has many steps over days: gather evidence, file with the card network through S2, wait for a response, decide. This chapter changes where the state of a case lives. It applies from Stage 1.

## 25.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A worker is running step six of nine on a chargeback when its host is replaced during maintenance. The step had already sent the filing to the network, and the worker had held the filing reference in memory. The case restarts from the beginning, files again, and the network reports a duplicate. The deadline recorded in the worker's memory is gone, and the new run calculates a fresh one from the restart time.

| Item | Detail |
| --- | --- |
| Symptom | A process stopped mid-case and the case restarted in the wrong place or lost what it knew |
| Expected behavior | A case resumes from its last completed step with every fact, including its deadline, intact |
| Observed behavior | State lived in a worker's memory and the clock was rebuilt on restart |
| Business exposure | Duplicate filings, lost evidence references, wrong deadlines, and manual recovery |
| Urgency | High |
| Accountable executive | The head of platform engineering |
| Components | E2, E3, E4, S2, C7; contracts K1, K8 |

## 25.2 Diagnosis

Ask four questions.

1. **Position.** Which steps completed, and where is that recorded?
2. **State.** What did the worker hold in memory that no durable store has?
3. **Effects.** Which completed steps changed something outside the platform?
4. **Clock.** Where does the case's deadline come from, and did it change on restart?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| State in process memory | After a restart, values present before are missing | E3 and E4 design |
| Step not recorded as complete | The history lacks the step that actually ran | E2 event history |
| Step not safe to repeat | Repeat produced a second external effect | S2 filings by case |
| Deadline derived at runtime | The clock changed with the restart time | K8 source |
| No heartbeat or timeout | A stuck worker was never detected | E2 monitoring |

The failure is rarely the crash itself. Crashes are normal. The failure is a design that cannot survive one.

## 25.3 Prescriptive Solution

**Containment.** Pause automatic restarts for chargeback cases. Compare case state with filings at the network and the ledger, and repair cases where the state and the outside record differ.

**Durable fix.** Five parts.

1. **Durable execution.** E2 records every completed step and its result in an append-only history. A restarted case replays the history and continues from the first step without a result.
2. **No facts in memory.** Anything a later step needs, including references, amounts and the deadline, is written to the case record (K1) and K8 before the step is marked complete.
3. **Steps are safe to repeat.** Each step that changes the outside world uses the keys of [Chapter 24](024-timeout-after-payment-posted.md), so a repeat has no second effect.
4. **Deterministic orchestration.** The orchestration code makes no random choices and reads no clock directly, so replay produces the same path. Time and randomness come in as recorded events.
5. **Heartbeats and timeouts.** A step reports progress. A silent step is reclaimed by another worker after a timeout.

Worked example. At 9 agent steps per case (assumption A5) and 12,000 cases a day, the platform runs 108,000 steps a day. If 0.01% are interrupted by restarts, 108,000 x 0.0001 is about 11 interrupted steps a day. With state in memory, each one needs manual recovery. With durable execution, each resumes without human work, and the cost is the engineering needed to make steps repeatable.

**Trade-offs.** Durable execution adds storage and a stricter programming model. Long histories need compaction for cases that run for weeks.

**Residual risk.** A step that is not safe to repeat leaves a gap whatever the platform does. Review each step that touches S1 or S2.

**The leadership decision.** Approve the rule that no case fact lives only in a process. Name the owner of the step inventory.

## 25.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Pause automatic restarts and reconcile with the network and ledger | Platform with payments operations | Differences repaired |
| 2 | Move all case facts and K8 into the durable record | Platform | A kill test loses nothing |
| 3 | Adopt the event history and replay in E2 | Platform | Restart resumes from the last completed step |
| 4 | Make every external step repeatable with keys | Platform | Repeats produce no second effect |
| 5 | Remove clock and random reads from orchestration code | Platform | Replay test passes |
| 6 | Add heartbeats and reclaim timeouts | Platform | A killed worker's case continues elsewhere |

## 25.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Kill test | Workers killed at each step with the case resuming correctly | 100% |
| Deadline | Cases whose deadline changed after a restart | Zero |
| Repeat safety | Steps producing a second external effect on repeat | Zero |
| Replay | Histories that replay to the same state | 100% |
| Recovery | Cases needing manual repair after a restart | Zero in the test, rare in production |

Sign-off evidence: the step inventory with repeat safety, kill test results at every step, and a replay test across a sample of histories. After release, repeat the kill test on every release.

## 25.6 Regulatory Lens

- **Clocks keep running (Cited).** The US Regulation E clock gives ten business days to determine an error, and up to 45 days, or 90 for certain transfers, to complete the investigation where a provisional credit has been given (12 CFR 1005.11). A restart does not stop it. Checked 11 December 2026.
- **What this means for design.** The deadline belongs to the case, so it must outlive any worker. A restart that recalculates it hides a breach.
- **Network rules (not checked).** Card network chargeback time limits are set by the networks in rules this guide has not reviewed. Confirm them from the scheme documents your bank holds.
- **What an examiner or auditor will ask for.** How the platform keeps deadlines across failures, and evidence from a failure test.

This section is orientation, not legal advice. Part IX covers regional resilience duties.

## 25.7 Leadership Directive

> **Directive: a case survives the loss of any worker without losing a fact or a deadline.**
>
> **Owner:** Head of platform engineering.
>
> **Deliver:**
>
> 1. Within 7 days: automatic restarts paused for chargebacks and open cases reconciled.
> 2. Within one quarter: durable history, facts and deadlines in the case record, and repeat-safe steps.
> 3. Before each release: a kill test at every step that touches money or a network.
>
> **Escalate immediately if:** a case is found with a changed deadline after a restart; a duplicate filing is found; or a step with an external effect is found without a repeat guard.


---

[Previous: Chapter 24](024-timeout-after-payment-posted.md) | [Contents](README.md) | [Next: Chapter 26](026-new-code-broke-in-flight-cases.md)
