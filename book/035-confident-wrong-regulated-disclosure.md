# Chapter 35. Confident and Wrong on a Regulated Disclosure

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E10 Customer Communications sends messages through S7 Customer messaging channels. Many of those messages state a right, a deadline or an amount that a law or a rule defines. [Chapter 23](023-fallback-model-different-notice.md) required approved templates for notices. This chapter covers the wider case: any sentence in a customer message that makes a regulated statement. It applies from Stage 1.

## 35.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A customer in the UK asks when they will get their money back after reporting an unauthorised payment. The agent replies, in fluent and reassuring language, that the bank will complete its investigation within ten business days and credit the account then. The ten-day figure is the US debit card rule. The UK rule is a refund by the end of the next business day unless the bank has reasonable grounds to suspect customer fraud. The reply is confident, polite and wrong, and the customer plans around it.

| Item | Detail |
| --- | --- |
| Symptom | A customer message stated a regulated right or deadline from the wrong regime |
| Expected behavior | Regulated statements come from approved content selected by region, product and date, and the agent says it does not know when it does not |
| Observed behavior | The model generated the statement from general knowledge |
| Business exposure | Misleading statements to customers; breach of conduct and disclosure duties; complaints; redress |
| Urgency | High |
| Accountable executive | The head of compliance, with the head of platform engineering |
| Components | E10, E3, E6, C2, C5, S7, S6; contract K4 |

## 35.2 Diagnosis

Ask four questions.

1. **Source.** Where did the statement come from: an approved block, retrieved policy or the model's own knowledge?
2. **Context.** Did the agent know the customer's region and product?
3. **Check.** Did anything compare the statement with an approved source before sending?
4. **Humility.** What does the agent do when it lacks the facts?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Statement generated | No approved block cited in the trace | C6 trace |
| Region not resolved | The customer's region was missing or defaulted | K7 and S5 |
| Wrong regime retrieved | A policy from another region ranked first | E6 results ([Chapter 10](010-policy-retired-last-quarter.md)) |
| No outbound check | Message sent without a comparison to approved content | E10 pipeline |
| No abstain path | The agent always answers | Prompt and tool design |

Confidence is a property of the writing and tells nothing about whether the statement is true. A control cannot rest on how sure the model sounds.

## 35.3 Prescriptive Solution

**Containment.** Block free-text regulated statements. Identify messages sent in the last period that contain deadlines, rights or amounts, and review them for wrong-regime statements. Send corrections where needed.

**Durable fix.** Five parts.

1. **Approved statement library.** Each regulated statement exists as an approved block with its region, product, effective dates, source reference and owner (K4). The agent selects blocks and fills named variables from records.
2. **Region and product first.** The agent cannot draft a regulated statement until the region and product are known from S5. If they are unknown, it asks, or it routes to a person.
3. **Outbound claim check.** A deterministic check extracts every time period, amount and legal reference from the draft, and verifies each against the selected approved blocks. Anything unmatched blocks the message.
4. **Abstain by design.** The prompt and the tools give the agent an explicit way to say it will confirm and to hand over to a person. Evaluation rewards correct abstention.
5. **Evaluate disclosures.** C5 holds a set of regulated questions by region, with the approved answer, and measures correct statements and correct abstentions.

Worked example. Suppose 60% of 12,000 daily cases send a message with a regulated statement, which is 7,200 messages. If free-text generation gets 0.5% wrong, that is 36 customers a day told something incorrect. With an approved library and an outbound check that blocks any unmatched statement, the remaining errors are in selecting the wrong block, say 0.05%, about 4 messages a day, and the outbound check against the case's region catches most of those.

**Trade-offs.** A statement library needs legal ownership and maintenance, and it makes messages less personal. A strict outbound check blocks some good messages, and the false block rate must be tuned.

**Residual risk.** A correct block applied to a wrong region still reads as correct. Region resolution therefore has its own control ([Chapter 11](011-unauthorised-means-different-things.md)).

**The leadership decision.** Approve the rule that no regulated statement is generated. Name the owner of each block. Set the false block rate the business accepts.

## 35.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Block free-text regulated statements and review recent messages | Compliance with platform | Review closed, corrections sent |
| 2 | Build the approved statement library with owners and dates | Compliance | Blocks approved and versioned |
| 3 | Require region and product before drafting | Platform | Draft refused without them |
| 4 | Build the outbound claim check | Platform | A seeded wrong statement is blocked |
| 5 | Add the abstain path and evaluate it | Platform with model risk | Abstention rate and accuracy reported |
| 6 | Build the disclosure evaluation set by region | Compliance with model risk | Suite runs on each change |

## 35.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Source coverage | Regulated statements traced to an approved block | 100% |
| Outbound check | Seeded wrong statements blocked | 100% |
| Region resolution | Messages drafted with a resolved region and product | 100% |
| Disclosure accuracy | Correct statements on the evaluation set, by region | At or above the limit compliance sets |
| Abstention | Correct abstentions when facts are missing | At or above the limit compliance sets |

Sign-off evidence: the library with owners, the seeded statement test, the disclosure evaluation results by region and the sample of traced messages. After release, review the library on any rule change and every quarter.

## 35.6 Regulatory Lens

- **Regional rules differ (Cited).** In the UK, an unauthorised payment must be refunded by the end of the next business day unless there are reasonable grounds to suspect customer fraud (Payment Services Regulations 2017, regulation 76). In the US, the institution has ten business days to determine an error, or must provisionally credit the account and finish within 45 days, or 90 for certain transfers (12 CFR 1005.11). Checked 11 December 2026.
- **What this means for design.** The same question has different correct answers by region. A statement that is right in one place is a misstatement in another.
- **What an examiner or auditor will ask for.** The approved statements, the sample of messages with their sources and the process for rule changes.

This section is orientation, not legal advice. [Chapter 4](004-which-clock-applies.md) holds the clocks by region.

## 35.7 Leadership Directive

> **Directive: no model writes a regulated statement from its own knowledge.**
>
> **Owner:** Head of compliance for content; head of platform engineering for the outbound check.
>
> **Deliver:**
>
> 1. Within 7 days: free-text regulated statements blocked and recent messages reviewed.
> 2. Within one quarter: the approved library, region-first drafting and the outbound check.
> 3. On every rule change: the library updated and the disclosure suite rerun.
>
> **Escalate immediately if:** a message is found with a statement from the wrong region; a regulated statement is found with no source; or a customer is found to have acted on a wrong statement.


---

[Previous: Chapter 34](034-reviewers-approve-without-reading.md) | [Contents](README.md) | [Next: Chapter 36](036-scam-classified-as-authorised-payment.md)
