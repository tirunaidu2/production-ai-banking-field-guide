# Chapter 42. Data Left Its Permitted Jurisdiction

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C3 Model Gateway sends prompts, which hold case data, to a model endpoint, and [Chapter 23](023-fallback-model-different-notice.md) added a fallback model. K7 Line-of-Business Profile carries the rules for each line. In the global edition (assumption A7), the case mix is 50% US, 25% UK and 25% EU. This chapter makes the location of processing a controlled property. It applies from Stage 1 and changes C3, C8 and the vendor list.

## 42.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

During a regional model outage, the gateway fails over to a model endpoint in another region. For three hours, prompts containing EU customers' names, account details and case history are processed outside the region the bank had committed to. Nobody decided that. The fallback endpoint had been configured as the nearest available one, and the region field was not part of the routing rule.

| Item | Detail |
| --- | --- |
| Symptom | Personal data was processed in a place the bank had not approved |
| Expected behavior | A request can only reach an endpoint that is allowed for that data and that line, and if none is available the case waits or goes to a person |
| Observed behavior | Failover chose by availability and ignored region |
| Business exposure | An unlawful transfer; breach of contractual commitments to customers and regulators; notification duties |
| Urgency | High |
| Accountable executive | The data protection officer, with the head of platform engineering |
| Components | C3, C8, C1, E3, K7; vendor and sub-processor list |

## 42.2 Diagnosis

Ask four questions.

1. **Flow.** Where was each request processed, including fallbacks, evaluation runs and vendor sub-processors?
2. **Rule.** What does each line's profile (K7) say about where its data may go?
3. **Enforcement.** Where is the rule enforced: in a document, in a configuration or in code that refuses?
4. **Scope.** Which cases, and which data, were affected?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Routing ignores region | Failover chose an endpoint outside the allowed set | C3 routing rules |
| Fallback not in the vendor register | An endpoint with no approval record | Vendor register |
| Evaluation or testing uses real data elsewhere | Production data in a test environment abroad | C5 and environment map |
| Sub-processor change | Vendor moved processing | Vendor notices |
| No egress record | Cannot say where requests went | C6 spans, network logs |

A statement that data stays in a region is a claim about every path, including the rare ones. The rare ones are where it breaks.

## 42.3 Prescriptive Solution

**Containment.** Remove any endpoint from routing that is not approved for the data it can receive. Identify the cases processed outside the allowed region, and take the legal and notification steps that the data protection officer decides.

**Durable fix.** Five parts.

1. **Residency as an attribute.** K7 holds, for each line and data class, the regions where processing is allowed. Each request carries it.
2. **Region-aware routing.** C3 only considers endpoints approved for that region and class. If none is available, the case queues or goes to a person, and never to another region.
3. **An approved endpoint register.** Every endpoint, fallback and sub-processor is registered with its location, owner, contract and approval. An unregistered endpoint cannot be called.
4. **Record where each call went.** C6 records the endpoint and region on every call, and a report compares it with K7.
5. **Test the rare paths.** Failover drills and canary data check that residency holds when things break ([Chapter 23](023-fallback-model-different-notice.md)).

Worked example. With a 25% EU share, 3,000 cases a day are EU cases. If 2% of calls take a fallback path that ignores region, 60 EU cases a day are processed outside the region. A fallback that is idle most days still creates exposure on the days that matter. With region-aware routing, the 60 cases wait or go to a person, with a measured delay and no transfer.

**Trade-offs.** Region-locked fallbacks need capacity in every region and cost more. Queuing during an outage adds delay that Part IX must plan for.

**Residual risk.** A vendor can change its processing locations. Contracts must require notice, and the call record is the check.

**The leadership decision.** Approve the rule that routing never crosses a region boundary the profile forbids. Fund region-locked capacity. Decide when a case waits and when it goes to a person.

## 42.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Remove unapproved endpoints from routing and assess affected cases | Platform with data protection | Assessment signed |
| 2 | Add allowed regions by line and data class to K7 | Data protection with platform | K7 values approved |
| 3 | Make C3 routing region-aware with a refusal path | Platform | Cross-region call is refused in tests |
| 4 | Build the endpoint and sub-processor register | Vendor management | Register complete and enforced |
| 5 | Record endpoint and region on every call and report against K7 | Platform | Report shows zero mismatches |
| 6 | Run residency drills during failover tests | Platform | Drill report reviewed |

## 42.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Residency | Calls processed outside the allowed regions | Zero |
| Register | Endpoints in use that are not registered | Zero |
| Refusal | Seeded cross-region requests refused | 100% |
| Record | Calls with endpoint and region recorded | 100% |
| Drills | Failover drills with residency checks | Every quarter |

Sign-off evidence: the K7 residency table, the register, the call report against K7 and the drill results. After release, reconcile the register with vendor notices every month.

## 42.6 Regulatory Lens

- **Transfers have conditions (Cited).** Under the GDPR, a transfer of personal data to a third country is allowed only if the conditions in the chapter on transfers are complied with by the controller and processor, including for onward transfers (Regulation (EU) 2016/679, Article 44). Checked 11 December 2026.
- **Other regions (not checked).** Several jurisdictions in this guide have their own rules on where data may be stored or processed. This guide has not reviewed them. Confirm with counsel for each region in scope.
- **What this means for design.** The permitted location is a property of the data and the line, and the platform must enforce it on every path, including failover.
- **What an examiner or auditor will ask for.** The flow map, the register, the call records and the drill results.

This section is orientation, not legal advice. [Chapter 23](023-fallback-model-different-notice.md) covers fallback parity.

## 42.7 Leadership Directive

> **Directive: a request goes only where its data is allowed to go, and if nowhere is allowed, it waits.**
>
> **Owner:** Data protection officer for the rules; head of platform engineering for routing.
>
> **Deliver:**
>
> 1. Within 24 hours: unapproved endpoints removed and affected cases assessed.
> 2. Within one quarter: K7 residency, region-aware routing, the register and call records.
> 3. Every quarter: a failover drill that checks residency.
>
> **Escalate immediately if:** a call is found outside its allowed region; an unregistered endpoint or sub-processor is found; or a vendor changes processing location without notice.


---

[Previous: Chapter 41](041-account-numbers-in-traces.md) | [Contents](README.md) | [Next: Chapter 43](043-customer-talked-agent-into-full-refund.md)
