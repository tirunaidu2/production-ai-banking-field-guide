# Chapter 59. We Cannot Reconstruct What the Agent Did

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C6 Trace and Observability Store records what the platform does and C7 Decision Ledger records what it decided. [Chapter 41](041-account-numbers-in-traces.md) limited what traces may hold. This chapter makes sure that, for any decision, the bank can show what was known, what was done and why. It applies from Stage 1 and changes C6, C7, C4, E4 and the evidence contract K2.

## 59.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A customer complains that a refund was refused, and the complaint reaches the regulator. The complaint handler asks for the reasoning behind the decision. The traces show that an agent ran and that a refusal was sent. They do not show which version of the prompt was in use, which model answered, which policy passages were retrieved, what the fraud engine returned or whether a person approved. Traces are sampled at one in ten to save storage, and this case was not among them. The bank cannot say why it refused, and it cannot show that the refusal was right.

| Item | Detail |
| --- | --- |
| Symptom | A decision that cannot be explained or defended after the fact |
| Expected behavior | For every decision, the bank can show the inputs, the rules and versions, the steps, the approvals and the outcome |
| Observed behavior | Sampled traces, no version records, truncated tool results and no decision record |
| Business exposure | Inability to answer complaints and regulators; inability to correct a wrong decision; weak defence in disputes and enforcement |
| Urgency | High |
| Accountable executive | The head of platform engineering, with the head of compliance |
| Components | C6, C7, C4, C2, E4, E6, E8, E9; contracts K2, K3, K4, K5, K6 |

## 59.2 Diagnosis

Ask four questions.

1. **Inputs.** Can the bank show the evidence the decision used, as it was at the time?
2. **Versions.** Can it show the policy, prompt, configuration, tool and model versions in force?
3. **Steps.** Can it show each step, each tool call with its result and each approval?
4. **Findability.** How long does it take to produce this record for one case?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Sampling of all traces | Some cases have no trace | C6 retention settings |
| No version stamp on decisions | Records name no prompt, policy or model version | C7 and C4 |
| Tool results not kept | Calls are logged without what came back | E8 logs |
| Retrieval not recorded | Passages used are not listed | E6 |
| Records not linked to the case | Searching by case needs several systems | C6 and C7 keys |

A trace is a tool for engineers, and a decision record is evidence for a regulator. The two have different needs, and the second must not depend on the first being sampled.

## 59.3 Prescriptive Solution

**Containment.** Switch off sampling for decision-critical events. Begin recording version stamps on every decision from today. For cases already complained about, gather what exists from every system and note what is missing.

**Durable fix.** Five parts.

1. **A decision record for every decision.** C7 stores, for each decision (K3), the case, the evidence by reference and fingerprint (K2), the policy version (K4), the prompt and configuration versions (C4), the model identifier and settings, the passages retrieved, the tool calls with request and response fingerprints (K5), the approvals (K6), the outcome and the time.
2. **Two tiers of tracing.** Decision-critical events are always kept in full. Other detail, such as intermediate reasoning, can be sampled or kept for a shorter time.
3. **References, not copies.** Records point to evidence and hold fingerprints, and personal data is tokenised ([Chapter 41](041-account-numbers-in-traces.md)). The record proves what was used without becoming a second copy of everything.
4. **Reproduce by record.** A decision is explained from its record. Re-running the model is not the proof, because it may give a different answer. A sandbox (E5) can replay with pinned versions as an aid.
5. **One key, one view.** A case number leads to a single timeline that compliance and complaint handlers can read, with a target time to produce it.

Worked example. Take 60 complaints a day that need a reconstruction, which is 0.5% of 12,000 cases (A1). With one in ten traces kept, 54 of the 60 cannot be reconstructed, which is about 19,700 a year. With decision-critical records always kept, the number is zero. If a full decision record is 20 kilobytes, 12,000 a day is 240 megabytes, and 400 days of records ([Chapter 41](041-account-numbers-in-traces.md)) is 96 gigabytes, a small cost against 19,700 unanswerable complaints.

**Trade-offs.** Complete records cost storage and add a write to each decision. Records that hold references depend on the evidence store keeping what they point to, so retention periods must match.

**Residual risk.** Model internals are not recorded, so the "why" is the reasoning the model reported, the rules applied and the evidence used, not a proof of its mechanism. Reviews ([Chapter 34](034-reviewers-approve-without-reading.md)) test whether recorded reasons match outcomes.

**The leadership decision.** Approve a rule that no decision is made without a decision record. Approve the storage and retention cost.

## 59.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Stop sampling for decision-critical events and gather what exists for open complaints | Platform with compliance | Gaps listed |
| 2 | Define the decision record schema and version stamps | Platform with compliance | Schema approved |
| 3 | Write records from E4 and E8 for every decision | Platform | Coverage 100% in a test |
| 4 | Store evidence by reference and fingerprint | Platform with security | Records resolve to evidence |
| 5 | Build the single case timeline view | Platform | Timeline produced in the agreed time |
| 6 | Test reconstruction on a sample of closed cases | Compliance | Sample reconstructed with no gaps |

## 59.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Coverage | Decisions with a complete record | 100% |
| Versions | Records with policy, prompt and model versions | 100% |
| Reconstruction | Sampled cases reconstructed without gaps | 100% |
| Time | Time to produce a case timeline | Within the agreed minutes |
| Linkage | Records with evidence references that resolve | 100% |

Sign-off evidence: the schema, a coverage report, a reconstruction test on a random sample of past cases and a timing record. After release, repeat the reconstruction test every quarter.

## 59.6 Regulatory Lens

- **United States (Cited).** A person subject to Regulation E must keep evidence of compliance for at least two years from the date a disclosure is due or an action is required, and longer when it is under investigation (12 CFR 1005.13(b)). Checked 12 December 2026.
- **European Union and United Kingdom (Cited).** The controller must be able to demonstrate compliance with the data protection principles (General Data Protection Regulation, Article 5(2)). Checked 11 December 2026.
- **Record-keeping for financial crime (Cited).** The Financial Action Task Force standard on record-keeping (Recommendation 11) expects records that permit transactions to be reconstructed. Confirm the period for each country.
- **What this means for design.** The decision record is the bank's evidence. The period, the content and the ability to find it matter more than the volume of logs.
- **What an examiner or auditor will ask for.** A record for a random case, the schema and versions, the retention policy and the time taken to produce a timeline.

This section is orientation, not legal advice.

## 59.7 Leadership Directive

> **Directive: every decision has a record that shows the evidence, the versions, the steps and the approvals, and it is never sampled away.**
>
> **Owner:** Head of platform engineering for the records; head of compliance for the content and retention.
>
> **Deliver:**
>
> 1. Within 24 hours: sampling off for decision-critical events and version stamps on every decision.
> 2. Within one release cycle: the full decision record, evidence references and the case timeline.
> 3. Every quarter: a reconstruction test on a random sample.
>
> **Escalate immediately if:** a decision is found with no record; a complaint cannot be reconstructed; or a record is found with no policy, prompt or model version.


---

[Previous: Chapter 58](058-recovery-drill-passed-on-paper.md) | [Contents](README.md) | [Next: Chapter 60](060-nobody-could-declare-ai-incident.md)
