# Annotated Table of Contents

Every chapter in one line: the symptom a leader sees, the executive accountable for the decision, and the directive the chapter ends with. Use it to find the chapter that matches what you are looking at.

## Part I: The Banking Agent Operations Platform

[Chapter 1. The Banking Agent Operations Platform](001-banking-agent-operations-platform.md) defines the platform that every later chapter refers to: its components, external systems, contracts, tool classes, workload assumptions and maturity stages. See also [Appendix A](071-appendix-a-platform-reference.md).

## Part II: Architecture, Authority and Model Governance

| Chapter | Symptom | Accountable executive | Directive |
| --- | --- | --- | --- |
| [2. The Agent Refunded a Scam Payment Nobody Authorized](002-agent-refunded-scam-payment-nobody-authorized.md) | A posted refund in S1 exceeds the automatic limit and has no matching approval in E9 or decision record in C7 | The executive who owns payments fraud and financial controls over customer remedies, with the head of platform engineering | No committing action without a binding policy decision at the point of commit. |
| [3. Model Risk Says Agents Are Out of Scope. Who Challenges the Alert Agent?](003-model-risk-agents-out-of-scope.md) | An agent closes or shapes financial crime alerts, and no function independent of its builders has challenged it | The Chief Risk Officer and the head of financial crime compliance, with the Chief Data and AI Officer | No agent changes stage, and no material change ships, without independent challenge on record. |
| [4. Which Clock Applies to This Customer, This Payment Rail and This Country?](004-which-clock-applies.md) | A case carries a clock that does not match the customer's regime, and the case record cannot say why | The head of payments operations, with the head of compliance | No deadline is set by anything except a versioned rule. |
| [5. The Demo Agent Beat the Monitoring Rules. Should It Replace Them?](005-demo-agent-beat-the-rules.md) | A control is retired on the strength of a demonstration, and coverage of one typology falls | The head of financial crime compliance, with the Chief Risk Officer | No control is retired without a coverage test. |
| [6. One Agent or Many?](006-one-agent-or-many.md) | Cases lose required fields between agents, and handling time and cost rise with no gain in quality | The head of platform architecture, with the owners of the affected workflows | No agent is added or split without a recorded boundary and a validated handoff. |
| [7. A Payment Claim and a Financial Crime Alert Claimed the Same Customer](007-claim-and-alert-claimed-same-customer.md) | Two workflows act on one customer without knowing about each other, and a refund and a message conflict with an open investigation | The head of financial crime compliance and the head of payments operations, jointly | No workflow acts on a flagged customer without a person's decision inside the clock. |
| [8. A Business Line Wants Its Own Platform](008-business-line-wants-own-platform.md) | A business line runs agents on a separate platform with its own registry, policy and logs | The Chief Data and AI Officer, with the business line head | No agent runs outside the minimum controls contract. |
| [9. Agent Memory Disagrees With the Core Ledger](009-memory-disagrees-with-core-ledger.md) | The agent states a fact about money that the core ledger contradicts | The head of payments operations, with the head of platform engineering | No statement about money leaves the platform without a ledger read. |

## Part III: Data, Context, Retrieval and Memory

| Chapter | Symptom | Accountable executive | Directive |
| --- | --- | --- | --- |
| [10. The Agent Cited a Policy Retired Last Quarter](010-policy-retired-last-quarter.md) | An answer cites a procedure that is no longer in force, with no version shown | The head of policy and procedures, with the head of platform engineering | An answer may cite only the version of a policy in force on the date of the event. |
| [11. "Unauthorised" Means Different Things for Cards, Transfers and Regions](011-unauthorised-means-different-things.md) | The same words from customers lead to different classes, and the class decides the rule and the clock | The head of payments operations, with the head of compliance | A claim's class comes from evidence and a compliance-owned taxonomy, never from the customer's wording. |
| [12. Retrieval Ignored Information Barriers](012-retrieval-ignored-information-barriers.md) | An agent retrieved and used content from the other side of an information barrier | The head of financial crime compliance, with the head of platform engineering | No agent retrieves, remembers or reuses content across an information barrier. |
| [13. The Agent Remembers What the Customer Asked Us to Erase](013-agent-remembers-erased-data.md) | The agent uses personal data the customer asked the bank to erase, and nobody can say which copies exist | The data protection officer, with the head of platform engineering and the head of financial crime compliance | Every personal data copy has a purpose, a legal basis and a way to be erased or restricted. |
| [14. The Sanctions List Was Stale](014-sanctions-list-was-stale.md) | A payment to a designated party passes screening because the list or the cached clearance is out of date | The head of sanctions compliance, with the head of platform engineering | No payment is screened against anything but the current, versioned list, and no agent clears a potential match. |
| [15. Two Customers Were Merged Into One Record, and One Customer Was Split in Two](015-customers-merged-and-split.md) | The platform treats two people as one, or one person as two | The head of customer data, with the heads of payments operations and financial crime compliance | No money or restriction depends on an unconfirmed link between records. |
| [16. A Long Case History Overflowed the Context, and the Summary Dropped the Deadline](016-long-case-history-dropped-deadline.md) | A long case loses a deadline, a prior decision or a restriction when context is compressed | The head of platform engineering, with the head of payments operations | No decision-critical fact lives only in compressible context. |
| [17. The Agent Misread the Amount on a Scanned Statement](017-misread-amount-scanned-statement.md) | An amount, date or payee extracted from a document is wrong, and the agent acts on it | The head of payments operations, with the head of platform engineering | No document value alone moves money. |

## Part IV: Model Behavior, Prompts, Routing and Fallback

| Chapter | Symptom | Accountable executive | Directive |
| --- | --- | --- | --- |
| [18. A Prompt Edit Fixed One Dispute and Broke Forty](018-prompt-edit-fixed-one-broke-forty.md) | A small wording change to instructions caused a hidden drop in quality on cases nobody checked | The head of platform engineering, with the head of payments operations | No prompt reaches production without a version, a class, a regression run and a named approver. |
| [19. The Vendor Updated the Model Overnight](019-vendor-updated-model-overnight.md) | Agent behavior shifted with no change on the bank's side | The head of platform engineering, with the head of model risk | No production agent runs on a model version that the bank has not tested and chosen. |
| [20. Routing Sent a Hard Case to the Cheap Model](020-routing-hard-case-cheap-model.md) | Cases that needed the stronger model were handled by the cheaper one, with worse outcomes | The head of platform engineering, with the head of payments operations | A router may send a case up a tier and never down below its floor. |
| [21. The Model Refuses a Legitimate Suspicious-Activity Narrative](021-model-refuses-legitimate-sar-narrative.md) | The model declined a legitimate compliance task and the platform treated the refusal as an answer | The head of financial crime compliance, with the head of platform engineering | No regulatory filing depends on a model's willingness to draft it. |
| [22. The Output Passed Its Schema and Carried the Wrong Value](022-schema-valid-wrong-value.md) | A structurally valid instruction contained a wrong value, and the platform acted on it | The head of platform engineering, with the head of payments operations | A model never supplies a value that moves money or starts a regulatory clock. |
| [23. The Fallback Model Wrote a Different Customer Notice](023-fallback-model-different-notice.md) | Behavior and wording changed when the platform switched to a backup model | The head of platform engineering, with the head of compliance | A fallback model meets the same standard as the primary, or it does less. |

## Part V: Orchestration, Durable Execution and Core Banking Integration

| Chapter | Symptom | Accountable executive | Directive |
| --- | --- | --- | --- |
| [24. The Call Timed Out After the Payment Posted: Retry or Not](024-timeout-after-payment-posted.md) | A call timed out, the platform could not tell whether it had taken effect, and it guessed | The head of platform engineering, with the head of payments operations | A call whose outcome is unknown is looked up, never guessed. |
| [25. A Worker Crashed in the Middle of a Chargeback](025-worker-crashed-mid-chargeback.md) | A process stopped mid-case and the case restarted in the wrong place or lost what it knew | The head of platform engineering | A case survives the loss of any worker without losing a fact or a deadline. |
| [26. New Code Broke Cases Already in Flight](026-new-code-broke-in-flight-cases.md) | A release worked for new cases and broke cases that were already open | The head of platform engineering | A release never changes the logic under a case that is already open without a tested migration. |
| [27. The Core Banking Batch Window](027-core-banking-batch-window.md) | The platform acted on the ledger during a window when its answers and its effects were not final | The head of platform engineering, with the head of core banking | The platform records when money was posted, not when the call was made. |
| [28. Two Writers Updated the Same Case at Once](028-two-writers-same-case.md) | Two actors changed one case, and one change silently erased the other | The head of platform engineering | No write silently replaces another actor's change, and no money action runs against a hold it did not check. |
| [29. The Approval Arrived After the Case Had Changed](029-approval-arrived-after-case-changed.md) | An approval was applied to a proposal that was different from the one the approver saw | The head of payments operations, with the head of platform engineering | An approval covers one exact proposal and nothing else. |
| [30. Duplicate and Out-of-Order Events Created Duplicate Cases](030-duplicate-and-out-of-order-events.md) | One real-world event produced several cases, or arrived in an order the platform could not process | The head of platform engineering, with the head of payments operations | One real-world event creates one case, and its clock starts at first notice. |
| [31. The Refund Posted but the Card Network Filing Failed](031-refund-posted-filing-failed.md) | A multi-system action completed in one system and failed in the other, leaving the platform in a half-finished state | The head of payments operations, with the head of platform engineering | No multi-system action may end in a state that nobody owns. |

## Part VI: Evaluation, Quality Assurance and Human Oversight

| Chapter | Symptom | Accountable executive | Directive |
| --- | --- | --- | --- |
| [32. We Cannot Tell Whether the New Agent Is Better](032-cannot-tell-whether-agent-is-better.md) | Evaluation results flip between runs, and no one can state whether a change is an improvement | The head of model risk, with the head of platform engineering | No release is called an improvement without a sized, paired comparison and a range. |
| [33. The Judge Model Agrees with Itself](033-judge-model-agrees-with-itself.md) | An automated grader reported high and rising quality that human review did not confirm | The head of model risk | No model grades another model's work without being validated against human judgment first. |
| [34. Reviewers Approve Without Reading](034-reviewers-approve-without-reading.md) | The human control approves nearly everything, quickly, and misses planted errors | The head of payments operations, with the head of model risk | A human approval counts as a control only when its catch rate is measured and meets its target. |
| [35. Confident and Wrong on a Regulated Disclosure](035-confident-wrong-regulated-disclosure.md) | A customer message stated a regulated right or deadline from the wrong regime | The head of compliance, with the head of platform engineering | No model writes a regulated statement from its own knowledge. |
| [36. The Agent Classified a Scam as an Authorised Payment and Withheld a Refund the Regime Requires](036-scam-classified-as-authorised-payment.md) | A scam claim was classed as an ordinary authorised payment and the remedy was refused | The head of payments operations, with the head of compliance | An agent never refuses a remedy that a regime may require. |
| [37. The Test Set No Longer Matched Production](037-test-set-no-longer-matched-production.md) | Evaluation scores stayed high while production quality fell, and some correct behavior was scored as an error | The head of model risk | An evaluation set is current, versioned against policy and kept out of tuning. |
| [38. The Dashboard Counted Only the Cases the Agent Finished](038-dashboard-counted-only-finished-cases.md) | A headline quality figure was calculated on a favorable subset of cases | The head of model risk, with the head of payments operations | Every quality figure states its denominator and covers every case that entered. |

## Part VII: Security, Privacy, Fraud and Line-of-Business Isolation

| Chapter | Symptom | Accountable executive | Directive |
| --- | --- | --- | --- |
| [39. A Customer Email Carried an Injected Instruction](039-email-carried-injected-instruction.md) | Text inside customer-supplied content was treated as an instruction to the agent | The chief information security officer, with the head of platform engineering | Nothing a customer sends can change what an agent is allowed to do. |
| [40. A Service Account With Full Permissions](040-service-account-full-permissions.md) | Every agent could do everything the platform could do | The chief information security officer, with the head of platform engineering | Every agent has its own identity, and no identity can do more than its tools require. |
| [41. Account Numbers in the Traces](041-account-numbers-in-traces.md) | Sensitive identifiers sat in plain text in a store that many people and systems can read | The chief information security officer, with the data protection officer | No sensitive identifier is stored in a trace in clear text, and no one reads unmasked data without a recorded reason. |
| [42. Data Left Its Permitted Jurisdiction](042-data-left-permitted-jurisdiction.md) | Personal data was processed in a place the bank had not approved | The data protection officer, with the head of platform engineering | A request goes only where its data is allowed to go, and if nowhere is allowed, it waits. |
| [43. The Customer Talked the Agent Into a Full Refund](043-customer-talked-agent-into-full-refund.md) | A decision changed because of persistence, pressure and unverified claims, with no new evidence | The head of payments operations, with the chief information security officer | Persuasion is not evidence, and no conversation changes a decision on its own. |
| [44. A Customer Notice Revealed That a Suspicious Activity Report Had Been Filed](044-notice-revealed-sar-was-filed.md) | A customer message disclosed or implied that a report was made or an investigation was under way | The head of financial crime compliance, with the head of platform engineering | No customer message states or implies that a report was made or an investigation exists. |
| [45. One Line of Business's Agent Read Another Line's Cases](045-one-line-read-another-lines-cases.md) | An agent in one line of business saw cases, data or decisions that belong to another line | The head of platform engineering, with the heads of each line | One line of business's agents, memory and traces never reach another line's data without a recorded grant. |
| [46. Fraud Rings Probed the Agent to Learn Its Limits](046-fraud-rings-probed-agent.md) | Claims clustered just below an automatic approval limit, from linked parties, after a period of trial and error | The head of fraud, with the head of payments operations | No limit is a fixed, learnable boundary, and no claim is safe from review because of its value. |

## Part VIII: Regulatory Clocks, Scaling and Capacity

| Chapter | Symptom | Accountable executive | Directive |
| --- | --- | --- | --- |
| [47. A Fraud Spike Threatens the Investigation Deadline](047-fraud-spike-threatens-deadline.md) | Arrivals far above capacity, with cases worked in arrival order and deadlines approaching unseen | The head of payments operations, with the head of fraud | In a surge, the nearest deadline decides what is worked next, and the bank knows days in advance which deadlines it will miss. |
| [48. The Approval Queue Holds Eight Hundred Credits](048-approval-queue-eight-hundred-credits.md) | A queue of credits waiting for a scarce level of authority, growing during a surge, with pressure to approve faster | The head of payments operations, with the head of risk | Queue length never justifies approval without review, and every approval level has coverage and a deputy in every hour that credits arrive. |
| [49. Token Limits Cap Throughput](049-token-limits-cap-throughput.md) | Rate-limit errors, retry storms and throughput below the provider's own limit | The head of platform engineering, with the head of payments operations | Demand is shaped to the token budget by design, urgent work has reserved capacity, and no step retries immediately. |
| [50. One Line of Business Starved the Rest](050-one-line-starved-the-rest.md) | One line's batch work slowed deadline work in other lines | The head of platform engineering, with the heads of the lines | Every line has a guaranteed share for its deadline work, and no line's batch can take it. |
| [51. The Sanctions Screening Queue Backed Up During a Payments Surge](051-sanctions-queue-backed-up-in-surge.md) | A screening queue that grows during a surge, timeouts, and pressure to proceed without a result | The head of sanctions compliance, with the head of platform engineering | No instruction posts without a valid screening result, and no timeout, deadline or queue length counts as one. |
| [52. The Deadline Clock Ignored a Public Holiday](052-deadline-clock-ignored-holiday.md) | Deadlines that differ from what the regime counts, in either direction, because the calendar behind them is wrong | The head of compliance operations, with the head of platform engineering | Every deadline is computed from a regime's own clock rule and a calendar that compliance owns and changes under control. |
| [53. One Peak Day Cost Twice Its Budget](053-one-peak-day-cost-twice-budget.md) | Spend far above plan on a peak day, driven by a few cases that used many steps, found late | The head of platform engineering, with the finance owner of the budget | Every case has a ceiling, spend is visible within the hour, and cost is never a reason to miss a deadline or skip a control. |

## Part IX: Reliability, Failure Containment and Recovery

| Chapter | Symptom | Accountable executive | Directive |
| --- | --- | --- | --- |
| [54. A Slow Dependency Took Down Everything](054-slow-dependency-took-down-everything.md) | One slow dependency exhausts shared capacity and stops unrelated work | The head of platform engineering, with the owner of the dependency | No dependency may use more than its share of the platform, and none is called without a timeout, a retry budget and a breaker. |
| [55. A Region Failed With Cases in Flight](055-region-failed-cases-in-flight.md) | Duplicate or lost actions after failover, two sets of workers acting on the same cases, and a recovery time nobody had measured | The chief technology officer, with the head of payments operations | Failover loses no decision, repeats no action and stays within a permitted region, and the recovery time is measured. |
| [56. Every Model Provider Degraded at Once](056-every-model-provider-degraded.md) | No usable model for hours, with no defined way to keep deadline work moving | The head of payments operations, with the chief technology officer | The bank knows in advance how it works without any model, and no degraded mode loosens a control. |
| [57. Backlog Recovery Overwhelmed the Processor](057-backlog-recovery-overwhelmed-processor.md) | A recovery drain at full speed rejected by an external system, hurting live traffic and creating mismatched records | The head of payments operations, with the head of platform engineering | Recovery drains at an agreed rate that protects live traffic, in order of urgency, with every action reconciled. |
| [58. The Recovery Drill Passed on Paper and Failed in Practice](058-recovery-drill-passed-on-paper.md) | A recovery plan that had never been run, failing in several places at once when needed | The chief technology officer, with the head of operational resilience | No recovery plan counts as tested until it has been run, measured against tolerance, and its failures fixed and re-tested. |

## Part X: Observability, Audit and Incident Response

| Chapter | Symptom | Accountable executive | Directive |
| --- | --- | --- | --- |
| [59. We Cannot Reconstruct What the Agent Did](059-cannot-reconstruct-what-agent-did.md) | A decision that cannot be explained or defended after the fact | The head of platform engineering, with the head of compliance | Every decision has a record that shows the evidence, the versions, the steps and the approvals, and it is never sampled away. |
| [60. Nobody Could Declare an AI Incident](060-nobody-could-declare-ai-incident.md) | A harmful pattern of agent decisions that nobody owns, classifies or stops | The chief operating officer, with the chief risk officer | A named person is on call at every hour to declare an AI incident and to stop an agent, and the criteria for declaring are written down. |
| [61. The Post-Mortem Blamed the Model](061-postmortem-blamed-the-model.md) | A post-mortem that stops at "the model was wrong" and produces an action that does not remove the cause | The chief risk officer, with the head of platform engineering | No post-mortem ends at the model, and every action names the incident step it would have stopped. |
| [62. Four Regulators, One Incident, Four Notification Clocks](062-four-regulators-four-clocks.md) | One incident, several regulators and clocks, with missed deadlines and inconsistent facts | The chief compliance officer, with the chief risk officer | At declaration, every notification obligation has a trigger, a deadline and an owner, and every notice draws from one set of facts. |
| [63. The Audit Trail Could Be Altered](063-audit-trail-could-be-altered.md) | Decision records that can be changed or removed without a trace | The chief technology officer, with the head of internal audit | Decision records are append-only, corrections are new records, and any alteration can be detected by someone outside the platform team. |

## Part XI: Release Engineering, Third-Party Risk and Ownership

| Chapter | Symptom | Accountable executive | Directive |
| --- | --- | --- | --- |
| [64. Canary Healthy, Outcomes Bad Days Later](064-canary-healthy-outcomes-days-later.md) | A release judged healthy on early signals that proves harmful on late ones | The head of platform engineering, with the head of operations | A release does not widen until the signals that reveal harm have had time to appear, and every stage has a cap on cases and on money. |
| [65. Rolling Back a Prompt Does Not Roll Back Behavior](065-rollback-prompt-not-behavior.md) | The configuration is back to the good version but the bad version's effects continue | The head of operations, with the head of platform engineering | A rollback reverts the whole release bundle and is not closed until every affected case is corrected and every store that kept the bad output is clean. |
| [66. Which of Two Hundred Agents Run Which Version](066-two-hundred-agents-which-version.md) | No reliable answer to which agents run which version of which component | The head of platform engineering, with the chief information security officer | No agent runs without a registry entry and a current bundle, and the registry can name every user of any model, tool, index or provider within minutes. |
| [67. Vendor Concentration and Exit Plans](067-vendor-concentration-exit-plans.md) | Total dependence on one provider with no tested way out | The chief technology officer, with the chief risk officer | The bank measures its dependence on each provider, keeps a qualified alternative for every critical operation and exercises an exit every year. |

## Part XII: AI FinOps, Unit Economics and Business Value

| Chapter | Symptom | Accountable executive | Directive |
| --- | --- | --- | --- |
| [68. The Cost of One Correctly Resolved Dispute](068-cost-of-one-resolved-dispute.md) | A unit cost based on token spend that is a fraction of the real cost, with no way to attribute spend to cases or lines | The chief financial officer, with the head of platform engineering | Every business case and every report states the cost of a correctly resolved case, fully loaded, with its assumptions. |
| [69. The Cheaper Model Raised Total Cost](069-cheaper-model-raised-total-cost.md) | A saving on the provider invoice and a rise in the total cost of resolution | The head of platform engineering, with the chief financial officer | A model change is judged by cost per correctly resolved case and released like any other change, and no saving is reported from the invoice alone. |
| [70. Is the Agent Fleet Worth It](070-is-the-agent-fleet-worth-it.md) | Claimed benefits in hours that cannot be found in the accounts, and a fleet that has never been judged as a whole | The chief executive's delegate for the programme, with the chief financial officer | Every agent has a recorded cost, a realised benefit that finance can find in the accounts and an owner, and the fleet is reviewed each quarter. |

---

[Previous: Preface](000b-preface.md) | [Contents](README.md) | [Next: Conventions](000d-conventions.md)
