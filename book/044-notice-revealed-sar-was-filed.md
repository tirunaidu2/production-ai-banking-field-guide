# Chapter 44. A Customer Notice Revealed That a Suspicious Activity Report Had Been Filed

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E10 Customer Communications sends notices about held, delayed or refused payments. [Chapter 12](012-retrieval-ignored-information-barriers.md) kept financial crime content from retrieval by servicing agents, and [Chapter 21](021-model-refuses-legitimate-sar-narrative.md) kept filing narratives inside the financial crime workflow. This chapter closes the last route: the customer-facing message itself. It applies from Stage 1 and changes E10, C2 and S7 channel templates.

## 44.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A payment is held while the financial crime team reviews an alert. The customer contacts the bank to ask why. The servicing agent, which has been told only that the payment is on hold with a status code, writes: "Your payment is on hold while we complete a review for suspicious activity. We have submitted a report and cannot release it until the authorities respond." The message goes out through the normal channel.

| Item | Detail |
| --- | --- |
| Symptom | A customer message disclosed or implied that a report was made or an investigation was under way |
| Expected behavior | Customers receive only approved neutral wording about a hold, written without reference to why |
| Observed behavior | The agent explained the hold in its own words, using the status code |
| Business exposure | A possible criminal offence; damage to an investigation; regulatory action; harm to the bank's reporting relationship |
| Urgency | Critical |
| Accountable executive | The head of financial crime compliance, with the head of platform engineering |
| Components | E10, E3, C2, S7, K7; contracts K3, K8 |

## 44.2 Diagnosis

Ask four questions.

1. **Source.** Which fact or code told the agent that the hold relates to a report or an investigation?
2. **Wording.** Did the text come from approved neutral wording or was it generated?
3. **Check.** Did any outbound check compare the message to a blocked list of phrases and concepts?
4. **Scope.** How many customers received similar wording?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Status code reveals the reason | The code name includes the investigation or report | Code list in K3 |
| Hold reason visible to servicing agent | Reason is in the case view the agent reads | E6 and case view |
| Free-text generation | The message was not built from a template | E10 trace |
| No outbound screen | Nothing scans for sensitive concepts | E10 pipeline |
| Staff guidance missing | People also use these words | Operating procedures |

The agent was doing what it was built to do, which is to explain things to a customer. The platform gave it facts it should never have had.

## 44.3 Prescriptive Solution

**Containment.** Stop free-text messages on cases with any financial crime flag. Send such cases to a trained team. Find messages sent in the last period on held payments, and give the findings to the financial crime compliance officer, who decides what to do.

**Durable fix.** Five parts.

1. **Neutral status for customer view.** The servicing agent sees a customer-safe status such as "on hold, standard checks". The true reason lives only in the financial crime workflow ([Chapter 12](012-retrieval-ignored-information-barriers.md)).
2. **Approved holding text.** Messages about holds come only from approved templates written with legal review, with the same wording for every kind of hold.
3. **Outbound screen.** Every outgoing message is screened for report, investigation and related concepts, and blocked if found. The screen is a backstop, not the design.
4. **Trained handling.** Customer contact on a flagged case goes to staff trained on what may and may not be said, and the agent can only hand over.
5. **Test the barrier.** Seeded flagged cases check that no route, including summaries, notices and conversation, can reveal the reason.

Worked example. Take the 60 cases a day with an open financial crime alert on the same customer ([Chapter 7](007-claim-and-alert-claimed-same-customer.md)). Suppose 2% of the messages about them contain a phrase that hints at the reason, which is 1.2 a day. A screen that catches 95% lets 0.06 a day through, about 22 a year. Neutral status and approved text remove the cause, so the screen's job is to catch a change that breaks the design.

**Trade-offs.** Neutral wording is less informative to customers, who may be frustrated. A trained team and prepared scripts help, within what the law allows.

**Residual risk.** A customer can infer a reason from the pattern of a hold, or from a person's slip. Training and call review reduce this.

**The leadership decision.** Approve the rule that servicing agents never hold the real reason. Approve the neutral wording. Name the team that handles flagged contacts.

## 44.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Block free-text messages on flagged cases and review recent ones | Financial crime compliance | Findings handed to the compliance officer |
| 2 | Add a customer-safe status and remove the true reason from servicing views | Platform | Servicing agent cannot see the reason |
| 3 | Write approved holding templates with legal review | Compliance and legal | Templates approved |
| 4 | Build the outbound screen | Platform | Seeded phrases are blocked |
| 5 | Route flagged contacts to trained staff | Operations | Routing live and measured |
| 6 | Run barrier tests with seeded flagged cases | Security with financial crime | Test passes on every route |

## 44.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Reason visibility | Servicing views showing the true hold reason | Zero |
| Template use | Hold messages built from approved text | 100% |
| Screen | Seeded sensitive phrases blocked | 100% |
| Routing | Flagged contacts handled by trained staff | 100% |
| Barrier test | Routes through which a seeded reason leaked | Zero |

Sign-off evidence: the status design, the template approvals, the screen test, the routing record and the barrier test report. After release, run the barrier test every month.

## 44.6 Regulatory Lens

- **Tipping off is an offence (Cited).** In the UK regulated sector, disclosing that a report has been made, or that a money laundering investigation is contemplated or under way, is an offence if likely to prejudice the investigation, with penalties of up to two years' imprisonment on indictment (Proceeds of Crime Act 2002, section 333A). Checked 11 December 2026.
- **Reporting duty (Cited).** The FATF standard asks for suspicions to be reported promptly, including attempted transactions (Financial Action Task Force, n.d., Recommendation 20). Checked 11 December 2026.
- **Other countries (not checked).** Rules on disclosure of reports differ by country. Confirm each with counsel.
- **What this means for design.** The bank cannot rely on a model to know what must not be said. The barrier removes the knowledge and the template removes the choice.
- **What an examiner or auditor will ask for.** The barrier design, the approved wording, the test results and staff training records.

This section is orientation, not legal advice.

## 44.7 Leadership Directive

> **Directive: no customer message states or implies that a report was made or an investigation exists.**
>
> **Owner:** Head of financial crime compliance for wording and training; head of platform engineering for the barrier.
>
> **Deliver:**
>
> 1. Within 24 hours: free-text messages blocked on flagged cases and recent messages reviewed.
> 2. Within one release cycle: customer-safe status, approved templates and the outbound screen.
> 3. Every month: the barrier test passed.
>
> **Escalate immediately if:** a message is found that states or implies a report or an investigation; a servicing agent is found to hold the real hold reason; or a barrier test finds a leaking route.


---

[Previous: Chapter 43](043-customer-talked-agent-into-full-refund.md) | [Contents](README.md) | [Next: Chapter 45](045-one-line-read-another-lines-cases.md)
