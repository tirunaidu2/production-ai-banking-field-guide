# Chapter 41. Account Numbers in the Traces

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C6 Trace and Observability Store records every prompt, tool call and output so that the platform can be debugged, audited and evaluated. [Chapter 13](013-agent-remembers-erased-data.md) required trace redaction for erasure. This chapter covers what must never reach C6 in the clear, and who may read what does. It applies from Stage 1 and changes E3, E4 and C6.

## 41.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

An engineer investigating a slow case opens the trace store and finds full card numbers, account numbers and customer names inside prompts and tool results. The traces are readable by the whole engineering group, copied nightly to an analytics environment and kept for 400 days. A search for a 16-digit pattern returns millions of hits.

| Item | Detail |
| --- | --- |
| Symptom | Sensitive identifiers sat in plain text in a store that many people and systems can read |
| Expected behavior | Sensitive fields are tokenised or masked before they are logged, and trace access is limited to need |
| Observed behavior | Raw prompts and tool results were logged in full |
| Business exposure | A large store of sensitive data outside its intended controls; breach impact; breach of data minimisation duties |
| Urgency | High |
| Accountable executive | The chief information security officer, with the data protection officer |
| Components | C6, E3, E4, E8, C8 |

## 41.2 Diagnosis

Ask four questions.

1. **Content.** Which fields and patterns appear in traces, and in how many records?
2. **Access.** Who and what can read the store, including copies?
3. **Copies.** Where else do traces flow: analytics, vendors, backups, evaluation sets?
4. **Retention.** How long is each kind of content kept, and why?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Full prompts logged | Prompts contain whole customer records | C6 samples |
| Tool results logged raw | Responses from S1 and S5 stored in full | E8 logging configuration |
| Broad read access | Group-level grants to the store | C8 grants |
| Copies to other systems | Nightly exports and test fixtures | Data flow map |
| Evaluation sets built from traces | Real identifiers in test data | C5 sets |

Traces are useful because they are complete, and that is also why they are dangerous. The design has to give engineers what they need to debug without giving them the customer.

## 41.3 Prescriptive Solution

**Containment.** Restrict read access to the trace store to a small, named group. Stop exports to other environments. Scan and mask existing traces, starting with the largest identifiers.

**Durable fix.** Five parts.

1. **Classify fields.** Each field in K1 to K8 and each tool result has a class: public, internal, personal or restricted. The class decides how it is logged.
2. **Tokenise at the edge.** E8 replaces account and card numbers with tokens before data enters a prompt, unless the step truly needs the real value. The mapping lives in a vault with its own access controls.
3. **Mask before logging.** The trace pipeline masks or hashes personal and restricted fields before writing. Debug views show token values and structure.
4. **Tiered access.** Engineers see masked traces. A small, logged, time-limited role can see more for a named investigation.
5. **Scan continuously.** A scanner looks for identifier patterns in C6, in exports and in evaluation sets, and raises an alert on a hit.

Worked example. At 12,000 cases and 9 steps (assumption A5), the platform writes 108,000 spans a day. If 20% of them contain an account or card number, that is 21,600 sensitive spans a day, and with 400-day retention, about 8.6 million sensitive spans at rest. With tokenisation at the edge, the number of clear-text identifiers in C6 should fall to zero, and the scanner is the proof.

**Trade-offs.** Masked traces are harder to debug, and the vault adds a dependency. Detailed investigations need a controlled path to the real values.

**Residual risk.** Free text can carry identifiers in forms no pattern catches. Scanners and sampling reduce this and cannot remove it.

**The leadership decision.** Approve the field classes and the default of masking. Set retention by class. Name who may unmask and under what approval.

## 41.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Restrict access and stop exports | Security | Access list reviewed |
| 2 | Scan and mask existing traces | Security with platform | Scanner finds none in clear |
| 3 | Classify fields in contracts and tool results | Data protection with platform | Classification published |
| 4 | Tokenise in E8 and add a vault | Platform with security | Prompts carry tokens |
| 5 | Mask in the logging pipeline | Platform | Tests prove no clear-text identifiers are written |
| 6 | Add tiered access with approval and logging | Security | Unmask events logged and reviewed |

## 41.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Clear-text identifiers | Matches in C6, exports and evaluation sets | Zero |
| Access | Readers of unmasked data against the named list | Equal |
| Unmask use | Unmask events with an approval and a reason | 100% |
| Retention | Records held past their class limit | Zero |
| Coverage | Fields with a class | 100% |

Sign-off evidence: the classification, the scanner reports, the access list, the tokenisation test and the unmask log. After release, scan weekly.

## 41.6 Regulatory Lens

- **Minimise and protect (Cited).** The GDPR requires personal data to be adequate, relevant and limited to what is necessary (data minimisation), and processed with appropriate security (integrity and confidentiality), and it makes the controller responsible for demonstrating compliance (Regulation (EU) 2016/679, Article 5(1)(c), (f) and 5(2)). Checked 11 December 2026.
- **Appropriate measures (Cited).** Article 32 lists pseudonymisation and encryption among the measures to consider (Regulation (EU) 2016/679, Article 32(1)(a)). Checked 11 December 2026.
- **Card data standards (not checked).** Payment card industry standards restrict the storage of card numbers. This guide has not reviewed them. Confirm the requirements with your security assessor.
- **What this means for design.** Logging everything is a decision to keep everything, and the law treats that as processing.
- **What an examiner or auditor will ask for.** The data map for traces, the masking evidence and the access log.

This section is orientation, not legal advice. [Chapter 13](013-agent-remembers-erased-data.md) holds the erasure and retention rules.

## 41.7 Leadership Directive

> **Directive: no sensitive identifier is stored in a trace in clear text, and no one reads unmasked data without a recorded reason.**
>
> **Owner:** Chief information security officer for the controls; data protection officer for classification and retention.
>
> **Deliver:**
>
> 1. Within 24 hours: trace access restricted and exports stopped.
> 2. Within one quarter: classification, tokenisation, masking and tiered access.
> 3. Every week: the scanner report reviewed by the owner.
>
> **Escalate immediately if:** clear-text identifiers are found in traces, exports or evaluation sets; unmasked access is found without approval; or a copy of traces is found outside the data map.


---

[Previous: Chapter 40](040-service-account-full-permissions.md) | [Contents](README.md) | [Next: Chapter 42](042-data-left-permitted-jurisdiction.md)
