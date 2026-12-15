# Chapter 54. A Slow Dependency Took Down Everything

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), almost every useful action reaches outside the platform: to the core banking ledger (S1), the card processor (S2), the fraud engine (S4) and others, through E8 Tool Gateway. [Chapter 24](024-timeout-after-payment-posted.md) covered a call that timed out after the payment posted, and [Chapter 27](027-core-banking-batch-window.md) covered the core banking batch window. This chapter covers the failure that is not an outage but a slowdown, which spreads further and is harder to see. It applies from Stage 1 and changes E8, E3, E2 and C3.

## 54.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

On a Tuesday morning the core banking ledger starts to answer slowly, taking eight seconds instead of a fifth of a second. It does not fail. Calls from the platform wait, each holding a worker. Within minutes every worker is waiting for the ledger. Approvals cannot be recorded, customer messages are not sent, cases that never need the ledger are stuck, and the platform's own health checks time out. Impatient retries triple the load on the ledger, which makes it slower. An hour later, the operations lead asks why a messaging problem has stopped all dispute handling.

| Item | Detail |
| --- | --- |
| Symptom | One slow dependency exhausts shared capacity and stops unrelated work |
| Expected behavior | A slow dependency affects only the work that needs it, and the platform sheds load, stops calling and recovers on its own |
| Observed behavior | A shared worker pool, long timeouts, retries that add load and no circuit breaker |
| Business exposure | A full stop of case handling; missed deadlines; a worse outage at the dependency; customer harm |
| Urgency | Critical |
| Accountable executive | The head of platform engineering, with the owner of the dependency |
| Components | E8, E3, E2, E4, C3, C6; external systems S1, S2, S4 |

## 54.2 Diagnosis

Ask four questions.

1. **Capacity.** How many workers or connections does one dependency use at normal and at slow response times?
2. **Time.** What are the timeouts on each call, and do they fit inside the time a case step is allowed?
3. **Retries.** How many retries does each call make, and do they add load when the dependency is slow?
4. **Stop.** Is there a rule that stops calling a dependency that is failing?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Shared worker pool | Waiting calls fill one pool used by all work | E3 pool metrics |
| Long or missing timeouts | Calls waiting far beyond normal time | E8 configuration |
| Retry amplification | Call volume rises as latency rises | E8 and dependency logs |
| No circuit breaker | Calls continue at full rate to a failing system | E8 |
| Health checks that depend on the dependency | The platform reports itself unhealthy | Platform health endpoints |

A slow dependency is harder than a dead one. A dead dependency fails quickly, and a slow one holds resources while it fails.

## 54.3 Prescriptive Solution

**Containment.** Cut timeouts to a few seconds, stop retries, and hold money-moving steps for the slow system. Keep other work running by limiting the slots the slow system may use.

**Durable fix.** Five parts.

1. **Bulkheads.** Each dependency has its own limit on concurrent calls, so that no one dependency can use more than its share of workers.
2. **Timeouts that fit.** Every call has a timeout shorter than the step budget. The remaining time of the case step is passed down so that no call waits longer than the step can.
3. **A retry budget.** Retries are limited to a small share of calls, use waiting with random delay, and stop when the dependency is struggling. Only calls that are safe to repeat are retried ([Chapter 24](024-timeout-after-payment-posted.md)).
4. **Circuit breakers.** When failures or slow answers pass a limit over a short window, calls stop. A single probe checks the dependency at intervals and calls resume when it recovers.
5. **Hold, do not drop.** Steps that cannot run are held in order of slack ([Chapter 47](047-fraud-spike-threatens-deadline.md)), with their state kept, and resume when the circuit closes. Health checks do not depend on external systems.

Worked example. Assume a shared pool of 600 workers and 100 calls a second to the ledger. At 0.2 seconds each, 20 workers are in use. At 8 seconds, 800 would be needed, which is more than the whole pool, so everything stops. With retries tripling calls to 300 a second, it is worse. Set a bulkhead of 120 slots and a timeout of 2 seconds for the ledger. The ledger can then use at most 120 workers and pass at most 60 calls a second, and the rest are held. A breaker opens when over half of calls fail or time out in 20 seconds, and sends one probe every 10 seconds. The other 480 workers keep serving approvals, messages and cases that do not need the ledger.

**Trade-offs.** Bulkheads leave capacity idle when a dependency is quiet, and breakers can open too soon. Limits come from measured behavior and are tuned in drills. Holding steps delays the customer, which is better than a platform-wide stop.

**Residual risk.** A dependency that gives wrong answers quickly is not caught by timeouts or breakers. Checks on the answer ([Chapter 22](022-schema-valid-wrong-value.md)) and on reconciliation ([Chapter 31](031-refund-posted-filing-failed.md)) address that.

**The leadership decision.** Approve bulkheads and breakers as standard for every dependency, and approve the rule that money-moving steps are held and not guessed when a dependency is unhealthy.

## 54.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Shorten timeouts, stop retries and cap concurrent calls to the slow system | Platform | Other work resumes |
| 2 | Set timeout and slot limits for every dependency from measured latency | Platform with dependency owners | Limits in configuration and reviewed |
| 3 | Add a retry budget and safe-to-repeat markers on tools | Platform | Retry share under the limit in a slow-dependency test |
| 4 | Add circuit breakers with probes | Platform | Breaker opens and closes in a fault test |
| 5 | Hold and resume steps by slack | Platform | Held steps resume in order with no duplicate action |
| 6 | Remove external calls from health checks | Platform | Health stays green during a dependency fault |

## 54.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Isolation | Work not needing the slow system that stalls in a fault test | Zero |
| Timeouts | Calls waiting longer than their step budget | Zero |
| Retries | Retries as a share of calls during a slowdown | At or under the budget |
| Breaker | Time from fault to open breaker | Within the agreed seconds |
| Resume | Held steps that resume without duplicate action | 100% |

Sign-off evidence: fault tests with slow and failing versions of every dependency, the limits table and a resume test. After release, repeat the fault tests every quarter and after any change in a dependency.

## 54.6 Regulatory Lens

- **United Kingdom (Cited).** Firms must set an impact tolerance for each important business service, which is the maximum tolerable level of disruption and must include a time-based measure, and they must be able to remain within it in severe but plausible scenarios (Prudential Regulation Authority, Policy Statement 6/21 and Supervisory Statement 1/21). Check the current version of the statement. Checked 12 December 2026.
- **Australia (Cited).** An entity must set tolerance levels for each critical operation, including a maximum tolerable disruption period, and must test its continuity plan against severe but plausible scenarios (Prudential Standard CPS 230). Checked 12 December 2026.
- **European Union (Cited, secondary).** The Digital Operational Resilience Act requires a testing programme and lists performance testing, scenario-based tests and end-to-end testing among the tests to use (Regulation (EU) 2022/2554, Articles 24 and 25). Checked 12 December 2026.
- **What this means for design.** A slow dependency is a severe but plausible scenario. The tolerance sets how long the platform may be degraded, and the bulkheads and breakers are how it stays inside.
- **What an examiner or auditor will ask for.** The dependency map, the limits, fault test results and the time to contain recent slowdowns.

This section is orientation, not legal advice.

## 54.7 Leadership Directive

> **Directive: no dependency may use more than its share of the platform, and none is called without a timeout, a retry budget and a breaker.**
>
> **Owner:** Head of platform engineering for the controls; each dependency owner for its limits and fault tests.
>
> **Deliver:**
>
> 1. Within 24 hours: shorter timeouts, no retry storms and a cap on the slow system.
> 2. Within one release cycle: bulkheads, retry budgets and breakers for every dependency.
> 3. Every quarter: slow and failing versions of every dependency tested.
>
> **Escalate immediately if:** any work stalls because of a dependency it does not use; a call is found with no timeout; or the retry share rises with latency.


---

[Previous: Chapter 53](053-one-peak-day-cost-twice-budget.md) | [Contents](README.md) | [Next: Chapter 55](055-region-failed-cases-in-flight.md)
