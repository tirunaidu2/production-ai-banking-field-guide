# Chapter 45. One Line of Business's Agent Read Another Line's Cases

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), several lines of business share one platform. [Chapter 8](008-business-line-wants-own-platform.md) resolved the question of whether each line needs its own, and chose a shared platform with a Line-of-Business Profile (K7) for each. This chapter makes the isolation between lines real. It applies from Stage 1 and changes C8, E6, E7 and C6.

## 45.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The commercial payments line and the consumer cards line both use the platform. An agent working a commercial dispute retrieves a similar past case to guide its decision. The search covers the shared index and returns a consumer cards case, with the customer's name, card ending and the outcome. The agent cites it in its reasoning, and the trace stores it for both lines to read.

| Item | Detail |
| --- | --- |
| Symptom | An agent in one line of business saw cases, data or decisions that belong to another line |
| Expected behavior | Each line's data, memory, prompts and traces are separated by default, and sharing between lines is explicit, recorded and limited by purpose |
| Observed behavior | A shared index and shared traces had no line label on retrieval |
| Business exposure | Disclosure across lines; breach of purpose and access limits; conflicts of interest; weakened trust of each line in the platform |
| Urgency | High |
| Accountable executive | The head of platform engineering, with the heads of each line |
| Components | C8, E6, E7, C6, C4, K7 |

## 45.2 Diagnosis

Ask four questions.

1. **Label.** Does every record carry the owning line, and is it set at creation?
2. **Filter.** Where does the line filter apply: before retrieval, after retrieval, or not at all?
3. **Shared stores.** Which indexes, memories, caches, prompts and traces are shared across lines?
4. **Purpose.** When data is shared on purpose, who approved it and for what?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| No line label on indexed content | Records with an empty owning line | E6 index metadata |
| Filter after ranking | Cross-line items appear in raw results | E6 query traces |
| Shared memory | One memory service with no line scope | E7 |
| Shared prompt examples | Examples drawn from another line's cases | C4 content |
| Traces readable across lines | Group-level grants spanning lines | C6 access |

This is the same structure as the information barrier in [Chapter 12](012-retrieval-ignored-information-barriers.md). A line of business is a boundary with its own rules, owners and legal bases.

## 45.3 Prescriptive Solution

**Containment.** Filter every retrieval by line before ranking. Remove cross-line examples from prompts. Restrict trace access by line.

**Durable fix.** Five parts.

1. **A line label on everything.** Every case, document, memory entry, prompt, example and trace carries its owning line from creation, and the label cannot be empty.
2. **Access by delegated line scope.** C8 issues the delegated principal with the line it may read. E6, E7 and C6 filter on it before ranking.
3. **Separate collections for the sensitive.** Where a line's data is more sensitive or regulated differently, it has its own index and memory, as in [Chapter 12](012-retrieval-ignored-information-barriers.md).
4. **Explicit sharing.** Cross-line use is a recorded grant with a purpose, an owner, a scope and an end date. It is not a default.
5. **Isolation tests.** Canary records in each line check that no other line's agent or user can retrieve them. Tests run on every release.

Worked example. Suppose 12,000 cases a day with four retrievals per case, which is 48,000 retrievals a day. If a filter gap lets 0.05% cross a line, that is 24 cross-line retrievals a day. Each is a disclosure between lines whose duties differ. With the label and the delegated scope applied before ranking, the expected number is zero, and the canary test is the evidence.

**Trade-offs.** Isolation costs the benefit of learning across lines, such as similar fraud patterns. Planned sharing, through approved, anonymised or aggregated signals, recovers most of that benefit.

**Residual risk.** People with roles in several lines can carry knowledge across. Role design and review handle that, not the platform.

**The leadership decision.** Approve default isolation and the process for cross-line grants. Name an owner for each line's data.

## 45.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Apply a line filter before ranking and strip cross-line examples | Platform | Test retrieval returns only the line's content |
| 2 | Restrict trace access by line | Security | Grants reviewed by line owners |
| 3 | Add a mandatory line label and backfill existing records | Platform with line owners | No record without a line |
| 4 | Carry line scope in the delegated principal | Platform with security | Cross-line call refused |
| 5 | Create separate collections for sensitive lines | Platform | Collections live |
| 6 | Build canary isolation tests and a grant register | Security | Tests pass and register reviewed |

## 45.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Labels | Records with an owning line | 100% |
| Retrieval | Canary records returned to another line | Zero |
| Scope | Calls carrying a delegated line scope | 100% |
| Grants | Cross-line grants with owner, purpose and end date | 100% |
| Traces | Trace access outside the line | Zero without a recorded grant |

Sign-off evidence: the label coverage report, the canary test results, the grant register and the trace access review. After release, run the canary tests on every release.

## 45.6 Regulatory Lens

- **Purpose and access limits (Cited).** The GDPR requires that personal data be collected for specified purposes and not further processed in an incompatible way, that it be limited to what is necessary and that it be processed securely, and it makes the controller responsible for demonstrating compliance (Regulation (EU) 2016/679, Article 5(1)(b), (c), (f) and 5(2)). Checked 11 December 2026.
- **What this means for design.** A line of business is a legitimate unit of purpose. Data collected for one line does not become available to another because both run on one platform.
- **What an examiner or auditor will ask for.** The isolation design, the cross-line grants and the test evidence.

This section is orientation, not legal advice. [Chapter 8](008-business-line-wants-own-platform.md) holds the platform and line decision.

## 45.7 Leadership Directive

> **Directive: one line of business's agents, memory and traces never reach another line's data without a recorded grant.**
>
> **Owner:** Head of platform engineering for isolation; each line head for its data.
>
> **Deliver:**
>
> 1. Within 24 hours: line filters before ranking and cross-line examples removed.
> 2. Within one quarter: mandatory labels, delegated line scope and separate collections for sensitive lines.
> 3. On every release: canary isolation tests passed.
>
> **Escalate immediately if:** a record is found in another line's results; a record is found with no line label; or a cross-line grant is found with no owner or end date.


---

[Previous: Chapter 44](044-notice-revealed-sar-was-filed.md) | [Contents](README.md) | [Next: Chapter 46](046-fraud-rings-probed-agent.md)
