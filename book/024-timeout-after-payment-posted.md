# Chapter 24. The Call Timed Out After the Payment Posted: Retry or Not

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E2 Workflow Orchestrator runs each case as a sequence of steps, E8 Tool Gateway makes the calls, S1 Core banking ledger and S2 Card processor and network interface change money, and C7 Decision Ledger records what was decided. This chapter changes how E8 and E2 treat a call whose outcome is unknown. It applies from Stage 1 and it is the first rule of money-moving integration.

## 24.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The agent asks the ledger to post a refund of 1,250.00. The ledger posts it and the acknowledgement is lost on the network. The gateway's timeout fires and the orchestrator, seeing a failure, retries. The customer is refunded twice. The reverse also happens: when the gateway treats a timeout as a success, a refund that never posted is recorded as paid.

| Item | Detail |
| --- | --- |
| Symptom | A call timed out, the platform could not tell whether it had taken effect, and it guessed |
| Expected behavior | An unknown outcome is a distinct state, resolved by looking, and a repeat of the same request has the same effect as a single request |
| Observed behavior | A blind retry posted the refund twice |
| Business exposure | Duplicate payments, unpaid customers recorded as paid, and a ledger that disagrees with the case file |
| Urgency | High |
| Accountable executive | The head of platform engineering, with the head of payments operations |
| Components | E2, E8, S1, S2, C7; contract K5 |

## 24.2 Diagnosis

Ask four questions.

1. **State.** For the timed-out call, did the effect happen? Look at the ledger, not at the log of the call.
2. **Key.** Did the request carry a unique identifier that the ledger could use to recognize a repeat?
3. **Policy.** What did the orchestrator do on timeout: retry, fail, or mark unknown?
4. **Scope.** How many other calls ended in the same unknown state?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| No idempotency key | Two postings with the same case and amount and different references | S1 postings by case |
| Key generated per attempt | Each retry carried a new identifier | E8 request logs |
| Timeout treated as failure | Retry fired within seconds of the first call | E2 retry configuration |
| Timeout treated as success | Case shows paid and no posting exists | S1 against C7 |
| Ledger interface cannot deduplicate | The interface accepts every request as new | S1 interface specification |

The last cause changes the design. If the ledger cannot recognize a repeat, the gateway has to check before it sends.

## 24.3 Prescriptive Solution

**Containment.** Stop automatic retries on money-moving calls. Reconcile every refund and credit posted in the affected period against case records, and correct duplicates through the normal reversal route.

**Durable fix.** Five parts.

1. **One key per intended effect.** E8 derives an idempotency key from the case, the action, the amount and the decision record, and stores it before the call. Every retry reuses the same key.
2. **An unknown state.** A call that times out moves the step to unknown. The orchestrator then queries S1 by key to learn whether the effect happened, and only retries when the answer is no.
3. **Ledger support or a guard.** Where S1 supports keys, it uses them. Where it does not, E8 queries before every send and holds a lock on the key.
4. **Bounded retries.** Retries have limits and back-off, and exhausting them routes the case to a person.
5. **Reconciliation.** A scheduled comparison of postings in S1 and S2 against C7 finds any difference within an hour.

Worked example. Take the 12,000 daily cases (assumption A1) with 40% needing a refund or credit decision (A8), which is 4,800 postings a day. If 0.5% of calls time out, that is 24 unknown outcomes a day. If the effect happened in 60% of them, a blind retry creates about 14 duplicate refunds a day. With keys and a status check before retry, the expected duplicates are zero, and the 24 cases are resolved by lookup.

**Trade-offs.** The status check adds latency to the unknown path and needs a lookup interface from the ledger. Key storage must be durable, because a key lost in a crash becomes a duplicate.

**Residual risk.** A ledger that cannot be queried by key leaves a window between check and send. Locking on the gateway side and a short reconciliation interval narrow the window and do not close it.

**The leadership decision.** Approve the rule that a money call is never retried blind. Require ledger interface changes where deduplication is missing. Set the reconciliation interval.

## 24.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Disable automatic retry on money-moving calls | Platform | No blind retry in the configuration |
| 2 | Reconcile recent postings and correct duplicates | Payments operations | Report closed and corrections posted |
| 3 | Derive and persist the idempotency key before each call | Platform | Retries reuse the key in tests |
| 4 | Add the unknown state and a lookup by key | Platform with ledger team | A seeded timeout resolves by lookup |
| 5 | Add bounded retry with escalation | Platform | Exhausted retries reach a person |
| 6 | Schedule reconciliation | Platform with finance | Differences surface inside the agreed interval |

## 24.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Key coverage | Money-moving calls carrying a stable key | 100% |
| Fault injection | Seeded timeouts after success that produced a second posting | Zero |
| Unknown handling | Timeouts resolved by lookup before any retry | 100% |
| Reconciliation | Differences found and cleared within the agreed interval | 100% |
| Escalation | Exhausted retries reaching a person | 100% |

Sign-off evidence: the key derivation rule, fault injection results at every step that changes money, and a reconciliation report. After release, rerun fault injection on every release.

## 24.6 Regulatory Lens

- **The remedy is owed once (Cited).** Under US Regulation E, if an institution determines that an error occurred, it must correct it within one business day (12 CFR 1005.11). Under EU PSD2 Article 73, the payer's institution refunds the amount of the unauthorised payment (Directive (EU) 2015/2366, Article 73). Neither provision contemplates a second refund of the same amount. Checked 11 December 2026.
- **What this means for design.** A duplicate is a loss the bank bears, and a refund recorded but not paid is a breach of the duty. The platform needs to prove, per case, how many times money moved.
- **What an examiner or auditor will ask for.** Reconciliation results, the treatment of unknown outcomes, and the duplicate rate with its cause.

This section is orientation, not legal advice. Chapters 2 and 4 hold the regional rules.

## 24.7 Leadership Directive

> **Directive: a call whose outcome is unknown is looked up, never guessed.**
>
> **Owner:** Head of platform engineering for the gateway; head of payments operations for reconciliation.
>
> **Deliver:**
>
> 1. Within 24 hours: blind retries on money calls disabled and recent postings reconciled.
> 2. Within one release cycle: stable keys, an unknown state and bounded retries.
> 3. Within one quarter: scheduled reconciliation and fault injection in the release gate.
>
> **Escalate immediately if:** a duplicate posting is found; a case is recorded as paid with no posting; or reconciliation shows a difference older than the agreed interval.


---

[Previous: Chapter 23](023-fallback-model-different-notice.md) | [Contents](README.md) | [Next: Chapter 25](025-worker-crashed-mid-chargeback.md)
