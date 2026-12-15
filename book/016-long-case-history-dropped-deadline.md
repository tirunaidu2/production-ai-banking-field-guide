# Chapter 16. A Long Case History Overflowed the Context, and the Summary Dropped the Deadline

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E3 Agent Runtime and E4 Agent Harness assemble the context for each model call, E6 retrieves history, E7 holds memory, and contract K8 carries the deadline ([Chapter 4](004-which-clock-applies.md)). This chapter changes how context is built for long cases. It applies from Stage 1 and matters most in the financial crime workflow, where a case can run for months.

## 16.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A long-running case collects 140 messages and 30 attachments. When the history no longer fits the model's window, the harness compresses the oldest material into a summary. The summary is fluent and reads well, and it leaves out the date on which a regulatory clock started and the fact that the customer was already given a provisional credit. The agent then treats the case as new, proposes a second credit and plans a response after the deadline has passed.

| Item | Detail |
| --- | --- |
| Symptom | A long case loses a deadline, a prior decision or a restriction when context is compressed |
| Expected behavior | Facts that drive decisions come from structured records and are always present, and compressible narrative never replaces them |
| Observed behavior | A generated summary replaced the case history and dropped the clock and the earlier credit |
| Business exposure | A missed deadline; a duplicate payment; a wrong customer message; a decision that cannot be defended |
| Urgency | High |
| Accountable executive | The head of platform engineering, with the head of payments operations |
| Components | E3, E4, E6, E7, C6; contracts K1, K3, K8 |

## 16.2 Diagnosis

Ask four questions.

1. **Budget.** How many tokens did the context need, and how many did the window allow?
2. **Choice.** What did the harness drop or compress, and by what rule?
3. **Facts.** Which decision-critical fields were only in the narrative?
4. **Detection.** Did anything notice the truncation or the loss?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Oldest-first truncation | The dropped items are always the earliest | Harness context assembly logs |
| Free-text summary of facts | The summary omits fields present in the case record | C6 prompts and outputs |
| Critical fields not pinned | Deadline and prior credit appear only in messages | K1, K3, K8 contents |
| Attachments loaded whole | A few documents consume most of the window | Token accounting per item |
| No truncation alert | Nothing recorded that context was cut | E4 telemetry |

A summary can read perfectly and still be wrong. Its fluency is no evidence that it kept what matters.

## 16.3 Prescriptive Solution

**Containment.** For cases above a size limit, route to a person with the structured record. Stop automatic summarization of case history until the changes below are in place.

**Durable fix.** Five parts.

1. **A pinned block.** Every call carries a fixed block built from structured records: the clock (K8), the case class, the principal, restrictions, prior decisions (K3) and money already moved. It sits outside the compressible budget and is never summarized.
2. **Reserved budget.** The window is divided into a pinned block, instructions, working space for the steps and a variable history budget.
3. **Retrieval over history.** Old messages and documents are kept in the store and fetched on demand with a query, not carried in the window.
4. **Validated summaries.** Any summary is checked against the structured record. If a decision-critical field in the summary differs from the record, or is missing, the summary is rejected and the record wins.
5. **Truncation signals.** Whenever context is cut or compressed, the harness records what was cut, and large cuts alert an operator.

Worked example. Assume a window of 200,000 tokens, 140 messages averaging 400 tokens, and 30 attachments averaging 5,000 tokens. The history alone is 56,000 plus 150,000, or 206,000 tokens, which already exceeds the window. Add nine agent steps (assumption A5) with about 3,000 tokens each of tool results and reasoning, 27,000 tokens, and the need is about 233,000. With a pinned block of 2,000 tokens and retrieval of the few relevant items, the same case needs a fraction of that, and the deadline is never at risk.

**Trade-offs.** Retrieval can miss a relevant old message, so the pinned block must carry what is critical and retrieval must be tested. Structured pinning needs clean records, and cases with poor records need cleanup first.

**Residual risk.** A fact that exists only in an attachment, and that nobody extracted into the record, can still be lost. Intake should extract decision-critical fields into the record when a document arrives.

**The leadership decision.** Approve the list of fields that must always be pinned. Approve a size limit above which a case goes to a person. Require truncation alerts.

## 16.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Route oversize cases to people with the structured record | Operations | Rule live and measured |
| 2 | Define the pinned field list and build the pinned block from records | Platform with operations | Every call carries the block |
| 3 | Allocate the window budget by section | Platform | Budget visible in telemetry |
| 4 | Move history and documents to retrieval on demand | Platform | Window use per case falls and tests pass |
| 5 | Validate summaries against the record | Platform | A seeded wrong summary is rejected |
| 6 | Add truncation alerts and record what was cut | Platform | A seeded overflow alerts an operator |

## 16.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Pinned coverage | Calls carrying the full pinned block | 100% |
| Summary fidelity | Seeded summaries that dropped a pinned field and were accepted | Zero |
| Deadline survival | Seeded long cases where the deadline stayed correct | 100% |
| Retrieval recall | Seeded relevant old items retrieved when needed | At or above the threshold the challenger sets |
| Visibility | Truncations with a record of what was cut | 100% |

Sign-off evidence: the pinned field list, a set of long seeded cases with expected deadlines and prior decisions, the summary rejection test, and the truncation telemetry. After release, replay the long cases on every model or prompt change.

## 16.6 Regulatory Lens

- **Clocks run regardless of context (Cited, secondary).** Several clocks in [Chapter 4](004-which-clock-applies.md) are short: for example, UK rules ask for refunds by the end of the next business day in the standard case, and the Australian financial intelligence regulator sets three business days for suspicious matter reports (Payment Services Regulations 2017, regulation 76; AUSTRAC, 2026). The platform has no relief because a model lost track of a date. Checked 11 December 2026.
- **What this means for design.** A deadline must come from a record, and the date calculation must be deterministic. The model may read the deadline, and it must not be the only place the deadline lives.
- **What an examiner or auditor will ask for.** Where the platform reads the clock from, how long cases are allowed to grow, and what happens when context is cut.

This section is orientation, not legal advice. [Chapter 4](004-which-clock-applies.md) holds the clock rules and the sources.

## 16.7 Leadership Directive

> **Directive: no decision-critical fact lives only in compressible context.**
>
> **Owner:** Head of platform engineering for context construction; head of payments operations for the pinned field list.
>
> **Deliver:**
>
> 1. Within 7 days: oversize cases routed to people and automatic summarization of case history stopped.
> 2. Within one release cycle: the pinned block, budget allocation, validated summaries and truncation alerts.
> 3. Before any new case type: its pinned fields defined and long-case tests passing.
>
> **Escalate immediately if:** a deadline or a prior decision is found missing from a call; a second payment follows a duplicate summary; or truncation occurs without a record.


---

[Previous: Chapter 15](015-customers-merged-and-split.md) | [Contents](README.md) | [Next: Chapter 17](017-misread-amount-scanned-statement.md)
