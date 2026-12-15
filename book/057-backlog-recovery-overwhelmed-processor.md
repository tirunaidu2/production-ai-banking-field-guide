# Chapter 57. Backlog Recovery Overwhelmed the Processor

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), the platform posts credits and files network claims through the card processor interface (S2) and regulatory reports through S9. [Chapter 31](031-refund-posted-filing-failed.md) covered a refund that posted while its network filing failed. After an outage, the platform holds a backlog of such actions. This chapter covers the second failure, which comes from the recovery itself. It applies from Stage 1 and changes E8, E2 and the recovery runbook.

## 57.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

After a long outage, 9,000 postings and filings are waiting. The platform comes back, and every worker starts to send at once. The platform can send 300 a minute. The processor's agreed limit for the bank is 30 a minute, and live customer traffic is already using 10. The processor starts rejecting, the platform retries, rejections rise and live traffic is rejected along with the backlog. The processor's operations team calls the bank to ask what is happening. A number of filings are accepted twice and some are accepted by the processor but recorded as failed on the platform's side.

| Item | Detail |
| --- | --- |
| Symptom | A recovery drain at full speed rejected by an external system, hurting live traffic and creating mismatched records |
| Expected behavior | The backlog drains at a controlled rate that leaves room for live traffic, in order of urgency, and every action is reconciled |
| Observed behavior | No rate control per external system, immediate retries and no coordination with the processor |
| Business exposure | Live customers rejected; duplicate or unrecorded filings; strained relationship with the processor; a longer disruption |
| Urgency | High |
| Accountable executive | The head of payments operations, with the head of platform engineering |
| Components | E8, E2, E3, C7, S2, S9; contracts K3, K5, K8 |

## 57.2 Diagnosis

Ask four questions.

1. **Limit.** What rate does each external system allow, and what is the live rate?
2. **Drain.** What rate did the platform use to drain, and who or what set it?
3. **Retry.** What happened to rejected calls?
4. **Match.** How many actions were accepted by the other side and recorded as failed, or the reverse?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| No per-system rate control | Send rate far above the agreed limit | E8 metrics |
| Backlog released all at once | A spike at the moment of restart | E2 queue logs |
| Retries without backoff | Rejections multiply | E8 logs |
| Live traffic not protected | Live calls rejected during the drain | S2 responses |
| No reconciliation | Differences between platform and processor records | C7 and S2 records |

The drain is a load test on someone else's system, at the worst moment. It needs a rate that the bank has agreed in advance.

## 57.3 Prescriptive Solution

**Containment.** Stop the drain. Restart at a low rate, reserve room for live traffic and ramp up while watching the rejection rate. Call the processor.

**Durable fix.** Five parts.

1. **A rate per external system.** E8 knows the agreed limit of each system and enforces it with a bucket. Live traffic has a reserved share, and the backlog uses only what is left.
2. **Slow start and automatic backoff.** The drain starts low and increases while rejections stay near zero. On rejections, the rate halves, and then it increases again slowly.
3. **Order by slack.** The backlog drains in order of deadline slack ([Chapter 47](047-fraud-spike-threatens-deadline.md)), so the most urgent items go first. Items that cannot be reached in time use the remedy rules.
4. **Reconcile as you drain.** Every action is matched to the other side by its key (Chapters 24 and 31), and differences are listed and fixed before the next batch.
5. **Coordinate.** The processor agrees in advance on a recovery rate and a contact. A recovery plan names who calls whom, and when.

Worked example. The processor's limit is 30 filings a minute and live traffic uses 10, which can peak to 15. With 9,000 items waiting and all workers sending at 300 a minute, the platform tries to send ten times the limit. Rejections of about 90% mean most calls fail and are retried, so live traffic is harmed. With 15 a minute reserved for live traffic, the backlog gets 15 a minute, so 9,000 items take 600 minutes, which is 10 hours. Ordered by slack, the items with less than 10 hours of slack are first and the processor and the case owner are told about any item that cannot be reached.

**Trade-offs.** A slower drain keeps customers waiting longer, but a fast one that fails takes longer overall. A negotiated higher limit for recovery is the way to go faster.

**Residual risk.** The processor may have an outage of its own, or change its limits without notice. Monitoring of rejection rates and a standing contact reduce the surprise.

**The leadership decision.** Approve the rule that live traffic has priority over the backlog. Approve negotiating a recovery rate with the processor and the cost of any higher tier.

## 57.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Stop the drain, restart at a low rate and call the processor | Operations with platform | Rejection rate near zero |
| 2 | Record each external system's limit in E8 and enforce it | Platform | Calls above the limit are queued, not sent |
| 3 | Reserve a live share and give the backlog the rest | Platform | Live rejections stay at zero in a drain test |
| 4 | Add slow start and automatic backoff | Platform | Rate adjusts in a test with injected rejections |
| 5 | Reconcile each batch against the processor | Operations with platform | Differences listed and fixed |
| 6 | Agree a recovery rate and contacts with each external party | Payments operations | Agreement on file |

## 57.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Rate | Calls sent above an external limit | Zero |
| Live traffic | Live calls rejected during a drain test | Zero |
| Backoff | Rate reduction after injected rejections | Within the agreed time |
| Order | Items drained out of slack order | Zero outside stated exceptions |
| Match | Unmatched actions after a drain | Zero unresolved |

Sign-off evidence: a drain test against a test interface at the agreed limit, the reconciliation report and the signed recovery agreement. After release, repeat the drain test every six months.

## 57.6 Regulatory Lens

- **Return to normal (Cited).** In Australia, an entity must, to the extent practicable, prevent disruption to critical operations, operate within tolerance levels during a disruption and return to normal operations promptly once a disruption is over (APRA, 2024, practice guide on CPS 230). Checked 12 December 2026.
- **Clocks keep running.** The clocks in Chapters 47 and 52 run from receipt of notice. I found nothing in the rules checked that pauses them for a bank's own outage, so confirm any pause with counsel.
- **Network and scheme rules (not checked).** Time limits for filings under card network rules are not checked here, and they are a dependency on the processor and the network agreement.
- **What this means for design.** Recovery is part of the disruption. A backlog that takes days to clear keeps customers in the disruption, so the drain is designed and tested like any other control.
- **What an examiner or auditor will ask for.** The recovery rate agreement, the drain test results and the reconciliation records of past recoveries.

This section is orientation, not legal advice.

## 57.7 Leadership Directive

> **Directive: recovery drains at an agreed rate that protects live traffic, in order of urgency, with every action reconciled.**
>
> **Owner:** Head of payments operations for the agreements and reconciliation; head of platform engineering for rate control.
>
> **Deliver:**
>
> 1. Within 24 hours: the drain procedure with a low start and a reserved live share.
> 2. Within one release cycle: per-system rates, slow start, backoff and reconciliation.
> 3. Within one quarter: signed recovery rates with each external party and a tested drain.
>
> **Escalate immediately if:** calls are found above an external limit; live traffic is rejected during a drain; or unmatched actions remain after a recovery.


---

[Previous: Chapter 56](056-every-model-provider-degraded.md) | [Contents](README.md) | [Next: Chapter 58](058-recovery-drill-passed-on-paper.md)
