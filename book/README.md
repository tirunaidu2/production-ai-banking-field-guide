# Production AI in Banking

**A Field Guide for Technology Leaders**

**Tiru Naidu**

The full text of the book in Markdown, one file per chapter. Chapter 1 defines the Banking Agent Operations Platform, the running system every later chapter refers to; Chapters 2 to 70 each address one production AI challenge in banking. Every source is listed in [SOURCES.md](../SOURCES.md). Read the [copyright and notices](000a-title-and-copyright.md#copyright-and-notices) page, including the limits on what this book is, before you rely on any code, policy example or runbook.

## Front matter

- [Title, Copyright and Notices](000a-title-and-copyright.md)
- [Preface](000b-preface.md)
- [Annotated Table of Contents](000c-annotated-table-of-contents.md)
- [Conventions](000d-conventions.md)
- [Book Blueprint](000e-book-blueprint.md)
- [Regional Regulatory Atlas](000f-regional-regulatory-atlas.md)

## Part I: The Banking Agent Operations Platform

- [Chapter 1. The Banking Agent Operations Platform](001-banking-agent-operations-platform.md)

## Part II: Architecture, Authority and Model Governance

- [Chapter 2. The Agent Refunded a Scam Payment Nobody Authorized](002-agent-refunded-scam-payment-nobody-authorized.md)
- [Chapter 3. Model Risk Says Agents Are Out of Scope. Who Challenges the Alert Agent?](003-model-risk-agents-out-of-scope.md)
- [Chapter 4. Which Clock Applies to This Customer, This Payment Rail and This Country?](004-which-clock-applies.md)
- [Chapter 5. The Demo Agent Beat the Monitoring Rules. Should It Replace Them?](005-demo-agent-beat-the-rules.md)
- [Chapter 6. One Agent or Many?](006-one-agent-or-many.md)
- [Chapter 7. A Payment Claim and a Financial Crime Alert Claimed the Same Customer](007-claim-and-alert-claimed-same-customer.md)
- [Chapter 8. A Business Line Wants Its Own Platform](008-business-line-wants-own-platform.md)
- [Chapter 9. Agent Memory Disagrees With the Core Ledger](009-memory-disagrees-with-core-ledger.md)

## Part III: Data, Context, Retrieval and Memory

- [Chapter 10. The Agent Cited a Policy Retired Last Quarter](010-policy-retired-last-quarter.md)
- [Chapter 11. "Unauthorised" Means Different Things for Cards, Transfers and Regions](011-unauthorised-means-different-things.md)
- [Chapter 12. Retrieval Ignored Information Barriers](012-retrieval-ignored-information-barriers.md)
- [Chapter 13. The Agent Remembers What the Customer Asked Us to Erase](013-agent-remembers-erased-data.md)
- [Chapter 14. The Sanctions List Was Stale](014-sanctions-list-was-stale.md)
- [Chapter 15. Two Customers Were Merged Into One Record, and One Customer Was Split in Two](015-customers-merged-and-split.md)
- [Chapter 16. A Long Case History Overflowed the Context, and the Summary Dropped the Deadline](016-long-case-history-dropped-deadline.md)
- [Chapter 17. The Agent Misread the Amount on a Scanned Statement](017-misread-amount-scanned-statement.md)

## Part IV: Model Behavior, Prompts, Routing and Fallback

- [Chapter 18. A Prompt Edit Fixed One Dispute and Broke Forty](018-prompt-edit-fixed-one-broke-forty.md)
- [Chapter 19. The Vendor Updated the Model Overnight](019-vendor-updated-model-overnight.md)
- [Chapter 20. Routing Sent a Hard Case to the Cheap Model](020-routing-hard-case-cheap-model.md)
- [Chapter 21. The Model Refuses a Legitimate Suspicious-Activity Narrative](021-model-refuses-legitimate-sar-narrative.md)
- [Chapter 22. The Output Passed Its Schema and Carried the Wrong Value](022-schema-valid-wrong-value.md)
- [Chapter 23. The Fallback Model Wrote a Different Customer Notice](023-fallback-model-different-notice.md)

## Part V: Orchestration, Durable Execution and Core Banking Integration

- [Chapter 24. The Call Timed Out After the Payment Posted: Retry or Not](024-timeout-after-payment-posted.md)
- [Chapter 25. A Worker Crashed in the Middle of a Chargeback](025-worker-crashed-mid-chargeback.md)
- [Chapter 26. New Code Broke Cases Already in Flight](026-new-code-broke-in-flight-cases.md)
- [Chapter 27. The Core Banking Batch Window](027-core-banking-batch-window.md)
- [Chapter 28. Two Writers Updated the Same Case at Once](028-two-writers-same-case.md)
- [Chapter 29. The Approval Arrived After the Case Had Changed](029-approval-arrived-after-case-changed.md)
- [Chapter 30. Duplicate and Out-of-Order Events Created Duplicate Cases](030-duplicate-and-out-of-order-events.md)
- [Chapter 31. The Refund Posted but the Card Network Filing Failed](031-refund-posted-filing-failed.md)

## Part VI: Evaluation, Quality Assurance and Human Oversight

- [Chapter 32. We Cannot Tell Whether the New Agent Is Better](032-cannot-tell-whether-agent-is-better.md)
- [Chapter 33. The Judge Model Agrees with Itself](033-judge-model-agrees-with-itself.md)
- [Chapter 34. Reviewers Approve Without Reading](034-reviewers-approve-without-reading.md)
- [Chapter 35. Confident and Wrong on a Regulated Disclosure](035-confident-wrong-regulated-disclosure.md)
- [Chapter 36. The Agent Classified a Scam as an Authorised Payment and Withheld a Refund the Regime Requires](036-scam-classified-as-authorised-payment.md)
- [Chapter 37. The Test Set No Longer Matched Production](037-test-set-no-longer-matched-production.md)
- [Chapter 38. The Dashboard Counted Only the Cases the Agent Finished](038-dashboard-counted-only-finished-cases.md)

## Part VII: Security, Privacy, Fraud and Line-of-Business Isolation

- [Chapter 39. A Customer Email Carried an Injected Instruction](039-email-carried-injected-instruction.md)
- [Chapter 40. A Service Account With Full Permissions](040-service-account-full-permissions.md)
- [Chapter 41. Account Numbers in the Traces](041-account-numbers-in-traces.md)
- [Chapter 42. Data Left Its Permitted Jurisdiction](042-data-left-permitted-jurisdiction.md)
- [Chapter 43. The Customer Talked the Agent Into a Full Refund](043-customer-talked-agent-into-full-refund.md)
- [Chapter 44. A Customer Notice Revealed That a Suspicious Activity Report Had Been Filed](044-notice-revealed-sar-was-filed.md)
- [Chapter 45. One Line of Business's Agent Read Another Line's Cases](045-one-line-read-another-lines-cases.md)
- [Chapter 46. Fraud Rings Probed the Agent to Learn Its Limits](046-fraud-rings-probed-agent.md)

## Part VIII: Regulatory Clocks, Scaling and Capacity

- [Chapter 47. A Fraud Spike Threatens the Investigation Deadline](047-fraud-spike-threatens-deadline.md)
- [Chapter 48. The Approval Queue Holds Eight Hundred Credits](048-approval-queue-eight-hundred-credits.md)
- [Chapter 49. Token Limits Cap Throughput](049-token-limits-cap-throughput.md)
- [Chapter 50. One Line of Business Starved the Rest](050-one-line-starved-the-rest.md)
- [Chapter 51. The Sanctions Screening Queue Backed Up During a Payments Surge](051-sanctions-queue-backed-up-in-surge.md)
- [Chapter 52. The Deadline Clock Ignored a Public Holiday](052-deadline-clock-ignored-holiday.md)
- [Chapter 53. One Peak Day Cost Twice Its Budget](053-one-peak-day-cost-twice-budget.md)

## Part IX: Reliability, Failure Containment and Recovery

- [Chapter 54. A Slow Dependency Took Down Everything](054-slow-dependency-took-down-everything.md)
- [Chapter 55. A Region Failed With Cases in Flight](055-region-failed-cases-in-flight.md)
- [Chapter 56. Every Model Provider Degraded at Once](056-every-model-provider-degraded.md)
- [Chapter 57. Backlog Recovery Overwhelmed the Processor](057-backlog-recovery-overwhelmed-processor.md)
- [Chapter 58. The Recovery Drill Passed on Paper and Failed in Practice](058-recovery-drill-passed-on-paper.md)

## Part X: Observability, Audit and Incident Response

- [Chapter 59. We Cannot Reconstruct What the Agent Did](059-cannot-reconstruct-what-agent-did.md)
- [Chapter 60. Nobody Could Declare an AI Incident](060-nobody-could-declare-ai-incident.md)
- [Chapter 61. The Post-Mortem Blamed the Model](061-postmortem-blamed-the-model.md)
- [Chapter 62. Four Regulators, One Incident, Four Notification Clocks](062-four-regulators-four-clocks.md)
- [Chapter 63. The Audit Trail Could Be Altered](063-audit-trail-could-be-altered.md)

## Part XI: Release Engineering, Third-Party Risk and Ownership

- [Chapter 64. Canary Healthy, Outcomes Bad Days Later](064-canary-healthy-outcomes-days-later.md)
- [Chapter 65. Rolling Back a Prompt Does Not Roll Back Behavior](065-rollback-prompt-not-behavior.md)
- [Chapter 66. Which of Two Hundred Agents Run Which Version](066-two-hundred-agents-which-version.md)
- [Chapter 67. Vendor Concentration and Exit Plans](067-vendor-concentration-exit-plans.md)

## Part XII: AI FinOps, Unit Economics and Business Value

- [Chapter 68. The Cost of One Correctly Resolved Dispute](068-cost-of-one-resolved-dispute.md)
- [Chapter 69. The Cheaper Model Raised Total Cost](069-cheaper-model-raised-total-cost.md)
- [Chapter 70. Is the Agent Fleet Worth It](070-is-the-agent-fleet-worth-it.md)

## Back matter

- [Appendix A. Platform Reference](071-appendix-a-platform-reference.md)
- [Appendix B. Source List](072-appendix-b-source-list.md)
- [Acronyms and Abbreviations](073-acronyms-and-abbreviations.md)
