# Chapter 65. Rolling Back a Prompt Does Not Roll Back Behavior

> **Context in brief.** [Chapter 64](064-canary-healthy-outcomes-days-later.md) held a release until harm could show. When harm does show, the usual answer is to roll back. With agents, reverting the configuration restores the instructions and nothing else: messages already sent, decisions already made, memory already written and caches already filled keep the behavior of the bad version. This chapter covers rollback as a procedure that includes the cases and data the bad version touched. It applies from Stage 1 and changes C4, E7, E6, E2 and E10.

## 65.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A prompt change makes the agent word refund refusals in a way that quotes the wrong policy. After three hours the team reverts to the earlier prompt, the error rate falls and the incident is called resolved. A week later, complaints continue. Customers who received the wrong wording have not been corrected. Some cases were closed on that wording and never reopened. The memory store (E7) holds notes written during the three hours that repeat the wrong policy, and the agent reads them back on later cases. A cache of answers to common questions still serves some of the old text.

| Item | Detail |
| --- | --- |
| Symptom | The configuration is back to the good version but the bad version's effects continue |
| Expected behavior | Rollback also finds, corrects and cleans up everything the bad version produced |
| Observed behavior | A revert of the prompt only, with no cohort list, no memory clean-up and no customer correction |
| Business exposure | Customers left with wrong information or wrong outcomes; repeat errors from polluted memory; weak evidence of remediation |
| Urgency | High |
| Accountable executive | The head of operations, with the head of platform engineering |
| Components | C4, C7, E2, E6, E7, E9, E10; contracts K1, K3, K4 |

## 65.2 Diagnosis

Ask four questions.

1. **Cohort.** Which cases, messages and records were produced by the bad version?
2. **State.** Which stores kept something it wrote: memory, caches, indexes, case notes, queues?
3. **Customers.** Who received something wrong, and what do they need now?
4. **Bundle.** Was the bad change one item, or a prompt, policy, model and index changed together?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Decisions not tagged by version | Affected cases cannot be selected | C7 records |
| Memory written during the window | Old text appears in later answers | E7 entries by time |
| Caches and indexes not reset | Same wrong answers after the revert | E6 and cache settings |
| Closed cases not reopened | Outcomes stand with the wrong basis | E2 case states |
| Parts of the release rolled back separately | Prompt reverted, policy or index still new | C4 bundle record |

Rollback restores the instructions. Remediation restores the facts. They are separate jobs, and the second takes longer.

## 65.3 Prescriptive Solution

**Containment.** Revert the whole release bundle, not the prompt alone. Stop the agent from reading memory entries written during the window. Flush the caches that may hold its output.

**Durable fix.** Five parts.

1. **Release bundles.** A release is a bundle of prompt, policy, model, retrieval index and tool schema versions with one identifier in C4. Rollback moves the whole bundle.
2. **Cohort by tag.** Every decision, message and memory write carries the bundle identifier ([Chapter 59](059-cannot-reconstruct-what-agent-did.md)). The cohort of a bad bundle is a query, not a search.
3. **Quarantine and clean.** Entries written to memory (E7) by the bad bundle are quarantined, then reviewed or deleted. Caches and indexes are rebuilt from clean sources.
4. **Re-decide and correct.** Cases in the cohort are re-evaluated in a sandbox with the good bundle (E5). Where the outcome differs, the case is reopened through E2 with idempotent actions ([Chapter 24](024-timeout-after-payment-posted.md)), the customer is told what was wrong and what has changed (E10), and any money owed is paid.
5. **Rollback as a rehearsed procedure.** Each release names its rollback steps and what state it can leave behind. A rehearsal each quarter reverts a test release and cleans up its cohort.

Worked example. Take 1,200 cases an hour (80% of A1 over an eight-hour day, as in [Chapter 60](060-nobody-could-declare-ai-incident.md)) and a bad bundle live for three hours, so 3,600 cases. If 8% were wrongly handled, 288 need correction. With bundle tags, re-evaluating the cohort takes 3,600 times 9 agent steps (A5), which is 32,400 steps, and at the 180 steps a minute of [Chapter 49](049-token-limits-cap-throughput.md) that is 180 minutes. Without tags, the team must re-evaluate the whole day of 12,000 cases to be sure, which is 108,000 steps and 600 minutes, ten hours, and it still cannot say with certainty which customers received the wrong text.

**Trade-offs.** Quarantining memory may remove good entries written in the same window, and the review costs time. Re-deciding cases costs model capacity while the incident is also drawing on it. The bank accepts both, because a customer told the wrong thing is worse than a slow clean-up.

**Residual risk.** Customers may have acted on the wrong information in ways that cannot be undone, such as a missed deadline. The correction notice and the redress policy cover what can be covered.

**The leadership decision.** Approve the rule that a rollback is not closed until the cohort is corrected and the stores are clean. Name the owner who signs the closure.

## 65.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Revert the whole bundle, quarantine memory and flush caches | Platform | Bad bundle inactive everywhere |
| 2 | Define the release bundle and its identifier in C4 | Platform | All releases are bundles |
| 3 | Tag decisions, messages and memory writes with the bundle | Platform | Tags present on all new records |
| 4 | Build the cohort query and the sandbox re-evaluation | Platform with operations | Cohort re-evaluated in a test |
| 5 | Build the reopen, notify and redress path | Operations with compliance | Affected cases corrected in a drill |
| 6 | Rehearse a rollback with clean-up each quarter | Risk | Rehearsal record signed |

## 65.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Bundle | Releases recorded as a single bundle | 100% |
| Tags | Records carrying a bundle identifier | 100% |
| Memory | Quarantined entries reviewed before reuse | 100% |
| Correction | Cohort cases re-evaluated and outcomes fixed | 100% |
| Time | Cohort listed within the agreed minutes | Met in rehearsal |

Sign-off evidence: the bundle design, a tag coverage report, a rehearsal with a seeded bad release and a record of the notices sent. After release, repeat the rehearsal every quarter.

## 65.6 Regulatory Lens

- **United Kingdom (Cited).** A payment service provider that becomes aware of a major incident must inform its users without undue delay if it may affect their financial interests (Payment Services Regulations 2017, regulation 99(3)). Checked 12 December 2026.
- **United States (Cited, earlier chapters).** Error resolution duties for unauthorised and erroneous transfers under Regulation E (12 CFR 1005.11) are in the References. A wrongly refused refund can fall within them. Confirm with counsel.
- **Other regions (not checked).** Duties to correct wrong information given to customers, and to redress, differ by country and product.
- **What this means for design.** A regulator will ask whether affected customers were found, told and put right, and by what method. A cohort query and a notice record answer all three.
- **What an examiner or auditor will ask for.** The rollback procedure, a cohort list from a past incident, the corrections made and the memory clean-up record.

This section is orientation, not legal advice.

## 65.7 Leadership Directive

> **Directive: a rollback reverts the whole release bundle and is not closed until every affected case is corrected and every store that kept the bad output is clean.**
>
> **Owner:** Head of operations for correction and closure; head of platform engineering for bundles, tags and clean-up.
>
> **Deliver:**
>
> 1. Within 24 hours: quarantine of memory written by the bad bundle and a list of the cohort.
> 2. Within one release cycle: bundles, tags and the re-evaluate and correct path.
> 3. Every quarter: a rollback rehearsal with clean-up.
>
> **Escalate immediately if:** a rollback is closed with a cohort case uncorrected; a record is found with no bundle identifier; or wrong output is found still being served after a rollback.


---

[Previous: Chapter 64](064-canary-healthy-outcomes-days-later.md) | [Contents](README.md) | [Next: Chapter 66](066-two-hundred-agents-which-version.md)
