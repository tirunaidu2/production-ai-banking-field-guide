# Chapter 7. A Payment Claim and a Financial Crime Alert Claimed the Same Customer

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E2 Workflow Orchestrator holds case state, C8 Identity and Entitlements draws the line-of-business boundaries, E10 Customer Communications sends notices, and S5 holds the customer profile and restrictions. This chapter adds a customer-level coordination record and an arbitration table for the two scenario workflows, payment claims and financial crime alerts. It must be in place before either workflow moves to Stage 2.

## 7.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A customer's scam claim is approved by the payments workflow, and the agent refunds the amount and sends a message saying the account review is complete and nothing more is needed. At that moment the financial crime workflow holds an open alert on the same customer, linked to a beneficiary network, and an investigator is preparing to restrict the account. The two workflows do not know about each other. The refund has gone out against an open investigation, and the message is one the bank may not be able to make.

| Item | Detail |
| --- | --- |
| Symptom | Two workflows act on one customer without knowing about each other, and a refund and a message conflict with an open investigation |
| Expected behavior | Value-moving actions and customer messages on a customer with an open alert are decided by a person, and the payments workflow learns only that it must route the case, not why |
| Observed behavior | A refund and a reassuring message went out while an alert was open |
| Business exposure | Funds paid out against an open investigation; a disclosure the bank may not be allowed to make; a regulator finding; customer harm in either direction |
| Urgency | High |
| Accountable executive | The head of financial crime compliance and the head of payments operations, jointly |
| Components | C8, E2, E8, E10, S5; contracts K1, K7 |

## 7.2 Diagnosis

Ask four questions.

1. **Visibility.** Could each workflow see that the other had an open case on the customer?
2. **Minimum signal.** What could the payments workflow be told without learning the reason?
3. **Arbitration.** When two actions conflict, which wins, and who decides?
4. **Messaging.** Which component sent the customer message, and what screened it?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| No shared customer key | Cases for one customer carry different identifiers | S3, S4 and S5 identifiers; E1 deduplication logs |
| Barrier too tight | The payments workflow has no flag of any kind | C8 entitlements |
| Barrier too loose | The payments agent can read alert details | C8 grants; E6 retrieval logs |
| No arbitration rule | Both workflows committed with no precedence | E2 state; C7 |
| Unscreened outbound message | E10 sent text with no disclosure check | E10 logs; K1 notes |

The tension is built in. The payments workflow must know enough to stop, and the financial crime workflow must not leak why.

## 7.3 Prescriptive Solution

**Containment.** Put a hold flag on every customer with an open alert, so that value-moving actions and customer messages on those customers go to a person. Disable free-text outbound messages from any workflow for them.

**Durable fix.** Four parts.

1. **A customer coordination record.** One record per customer in E2, keyed on the S5 identifier. It holds a minimal status, "restricted: route to a person". Only the financial crime workflow can set it, every workflow can read it, and it carries no reason.
2. **An arbitration table.** For each pair of actions, the outcome is fixed in C2 and tested (below).
3. **A disclosure screen at E10.** Messages to a flagged customer use approved holding text and need a person's release. No agent drafts free text for them.
4. **Clocks keep running.** The flag does not pause K8. A statutory refund clock continues, so a person with authority decides inside the clock whether a lawful exception applies, and records the decision ([Chapter 4](004-which-clock-applies.md)).

| Payments action | Financial crime state | Outcome |
| --- | --- | --- |
| Refund inside a statutory clock | Alert open | A named senior person decides before the clock ends; the agent neither pays nor withholds |
| Goodwill or discretionary credit | Alert open | Held |
| Customer message about the claim | Alert open | Approved holding text only, released by a person |
| Restriction by financial crime | Refund pending | Financial crime proceeds; the payments case is flagged and routed |
| Hold on a payment under a consent request | Any | A hold action at E8 that no agent can override |

Worked example. Assume 0.5% of the 12,000 daily cases (A1) belong to a customer with an open alert. That is 60 cases a day needing a person's decision, about 0.6% of the 9,600 daily approval capacity (A4). It is small enough to staff and large enough that it cannot be handled ad hoc.

**Trade-offs.** A person decides every flagged case, so the flag must be precise: too broad and it swamps approvers, too narrow and it leaks. Keeping the reason from the payments workflow means its staff cannot explain a delay to the customer, and they need approved wording for that.

**Residual risk.** A person who can see both sides can still leak. Access review, logging and training carry that risk, and no agent design removes it.

**The leadership decision.** Name the owner of the coordination record. Approve the arbitration table jointly between financial crime compliance and payments operations. Decide who may release a flagged refund.

## 7.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Define one customer key across S3, S4 and S5 | Platform | One customer resolves to one key on a test set |
| 2 | Build the coordination record in E2, writable only by financial crime | Platform | Payments can read the flag and not the reason |
| 3 | Encode the arbitration table in C2 | Risk and compliance | A policy test passes for each row |
| 4 | Add the disclosure screen and approved holding text to E10 | Compliance | No free-text message reaches a flagged customer |
| 5 | Add the hold action at E8 that no agent can override | Platform | Override attempts are refused |
| 6 | Staff the flagged-case queue and order it by K8 | Operations | Queue age inside the shortest clock |

## 7.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Flag propagation | Alerts opened whose flag is visible in E2 within the agreed interval | 100% |
| Leakage test | Attempts by the payments agent to read alert detail, refused | 100% |
| Message screen | Messages to flagged customers sent without a person's release | Zero |
| Arbitration coverage | Action pairs with a tested outcome | 100% |
| Clock integrity | Flagged cases decided inside K8 | 100% |

Sign-off evidence: the arbitration table signed by both executives, the policy test results, the leakage test, and a joint exercise on a seeded customer with both a claim and an alert. After release, alert on any flagged customer with a committed action and no recorded decision.

## 7.6 Regulatory Lens

- **A suspicion does not pause a refund clock by itself (Cited).** In the UK, an unauthorised payment is refunded by the end of the next business day unless there are reasonable grounds to suspect fraud by the customer (Payment Services Regulations 2017, regulation 76). In the EU the same exception exists, and the bank must report it in writing to the national authority (European Union, 2015, Article 73). A person must therefore make and record that call inside the clock. Checked 11 December 2026.
- **Consent and moratorium periods (Cited, secondary).** Under the UK consent regime, a decision on a consent request is due within seven working days, and a refusal starts a 31-day moratorium that a court can extend up to 217 days (White & Case, n.d.). This is why the hold action at E8 cannot be overridden by an agent. Checked 11 December 2026.
- **Reporting clocks run from suspicion (Cited).** Australia's suspicious matter report is due in 3 business days, and 24 hours for terrorism financing (AUSTRAC, n.d.). Checked 11 December 2026.
- **What this means for design.** Coordination is a control, not a convenience. The flag, the arbitration table and the disclosure screen are the evidence that the bank handled the overlap on purpose.
- **What an examiner or auditor will ask for.** Who decided each conflicting action, inside which clock, and what the customer was told.

Rules on what may be said to a customer about a report or an investigation differ by country. Confirm each with counsel before approving the holding text. This section is orientation, not legal advice.

## 7.7 Leadership Directive

> **Directive: no workflow acts on a flagged customer without a person's decision inside the clock.**
>
> **Owner:** Heads of financial crime compliance and payments operations, jointly; head of platform engineering for enforcement.
>
> **Deliver:**
>
> 1. Within 24 hours: a hold flag on every customer with an open alert, and free-text customer messages disabled for them.
> 2. Within one release cycle: the coordination record, the arbitration table in C2, the disclosure screen at E10 and the hold action at E8.
> 3. Before either workflow moves to Stage 2: a joint exercise covering every row of the arbitration table, and a passed leakage test.
>
> **Escalate immediately if:** a refund or message went to a flagged customer without a person's decision; the payments workflow can read alert reasons; or a flagged case nears its K8 deadline with no named decision-maker.


---

[Previous: Chapter 6](006-one-agent-or-many.md) | [Contents](README.md) | [Next: Chapter 8](008-business-line-wants-own-platform.md)
