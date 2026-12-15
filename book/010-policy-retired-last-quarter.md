# Chapter 10. The Agent Cited a Policy Retired Last Quarter

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), S6 Policy and Procedures Repository is the source of policy text and effective dates, E6 Context and Retrieval Service gives agents entitlement-aware access to that text, and K4 Policy carries the rules C2 enforces. This chapter changes how E6 chooses a document version and how an answer cites it. It is the first chapter of Part III and applies from Stage 1.

## 10.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

An agent tells a customer that a scam claim must be reported within a window set by a procedure that the bank retired last quarter. The retired document is still in the retrieval index, and it ranks above its replacement because it contains more of the customer's words. The agent cites the old document by title. A reviewer spots the error only because the customer quotes the new rule back.

| Item | Detail |
| --- | --- |
| Symptom | An answer cites a procedure that is no longer in force, with no version shown |
| Expected behavior | Retrieval returns only the version in force on the date of the case event, and every citation names the version |
| Observed behavior | Retired and current versions sat side by side and ranked by similarity |
| Business exposure | Wrong advice to customers; decisions made under the wrong rule; no defensible answer on which rule applied |
| Urgency | Medium, high where a rule change shortens a customer or regulatory clock |
| Accountable executive | The head of policy and procedures, with the head of platform engineering |
| Components | S6, E6, C7; contracts K2, K4 |

## 10.2 Diagnosis

Ask four questions of the answer.

1. **Version.** Which version of the document was cited, and what were its effective dates?
2. **Date.** Which date did retrieval use to pick it: today, or the date of the event the case is about?
3. **Index.** Was the retired version removed from the index, and how long after retirement?
4. **Citation.** Does the answer carry a version identifier that C7 recorded?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Index not updated on retirement | The retired document is still present and searchable | E6 index contents; S6 retirement log |
| No effective-date filter | Both versions are returned, ranked by similarity | E6 query logs |
| Wrong date used | The filter used today's date for a past event | E6 query parameters; K1 event date |
| Cached passages | The old text appears in a cache or in memory | E6 cache; E7 entries |
| Citation without version | The answer names a title only | C7 decision record |

The third cause is easy to miss. A claim about a payment made in March is governed by the rule in force in March, so "current" is a property of the event and not of the day the agent reads.

## 10.3 Prescriptive Solution

**Containment.** Remove retired documents from the index now. Sweep the answers given since the retirement date for any that cite a retired version, and have a person review each one.

**Durable fix.** Four parts.

1. **One source.** S6 is the only place policy text comes from. Each document carries an identifier, a version, effective-from and effective-to dates, a jurisdiction and a product.
2. **As-of retrieval.** E6 filters by the date of the case event, taken from K1, not by today's date, and by jurisdiction and product. Future-dated versions are held but not returned until they take effect.
3. **Event-driven retirement.** A retirement or amendment in S6 triggers an index update and a cache purge within minutes, not at the next scheduled rebuild.
4. **Citations with versions.** Every cited passage carries the document identifier and version, and C7 records them, so any answer can be replayed against the text that was in force.

Worked example. Assume 150 policy documents, and a weekly index rebuild. A policy that applies to 2% of cases stays wrong for up to 7 days after retirement. At 12,000 cases a day (A1), that is 12,000 x 2% = 240 cases a day, or 1,680 cases over the week. An event-driven update inside 15 minutes cuts the window to a fraction of one hour.

**Trade-offs.** As-of retrieval needs a reliable event date, and a wrong K1 date retrieves the wrong version. Event-driven updates add a dependency between S6 and E6 that needs monitoring. Holding future-dated versions needs a clear rule for the day they take effect.

**Residual risk.** A policy can be wrong on its own terms, and the agent will cite it faithfully. Version control proves which text was used, not that the text was right.

**The leadership decision.** Name S6 as the only source of policy text, set the maximum interval between a retirement and its removal from retrieval, and decide who reviews answers affected by a late retirement.

## 10.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Remove retired documents and purge caches | Platform | A search for a retired title returns nothing |
| 2 | Add identifier, version, effective dates, jurisdiction and product to every S6 document | Policy team | No document without these fields |
| 3 | Make E6 filter by K1 event date, jurisdiction and product | Platform | Tests pass for past, current and future-dated cases |
| 4 | Trigger index update and cache purge from S6 events | Platform | Update lands inside the agreed interval |
| 5 | Require version identifiers in citations and record them in C7 | Platform | An answer without a version is refused |
| 6 | Review answers since the retirement date | Operations | Each affected case reviewed or corrected |

## 10.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Retirement lag | Time from S6 retirement to removal from E6 | Inside the agreed interval, every time |
| As-of correctness | Test cases returning the version in force on the event date | 100% |
| Citation completeness | Answers with a recorded document version | 100% |
| Retired text present | Retired documents found in the index or caches | Zero |
| Future-dated handling | Future versions returned before their effective date | Zero |

Sign-off evidence: the as-of test suite, a seeded retirement that clears within the interval, and the review log of affected answers. After release, alert on any citation to a version past its effective-to date.

## 10.6 Regulatory Lens

- **Rules change on known dates (Cited).** Australia's operational risk standard CPS 230 has amendments that commence on 1 July 2026 (Australian Prudential Regulation Authority, 2026). Australia's scams framework has draft codes published on 28 May 2026 and full effect scheduled for 31 March 2027 (secondary: Clayton Utz, 2026). The EU's AI Act high-risk obligations under Annex III apply from 2 December 2027 (secondary: Orrick, 2026). Checked 11 December 2026.
- **What this means for design.** The repository must hold future-dated versions and release them on the day they take effect. A rule that changes next quarter is a retrieval change, not just a document change.
- **What an examiner or auditor will ask for.** Which text the agent relied on for a given decision, which version it was, and that it was in force on the event date.

This section is orientation, not legal advice. Confirm effective dates against the primary text.

## 10.7 Leadership Directive

> **Directive: an answer may cite only the version of a policy in force on the date of the event.**
>
> **Owner:** Head of policy and procedures for content and dates; head of platform engineering for retrieval.
>
> **Deliver:**
>
> 1. Within 24 hours: retired documents removed from the index and caches, and a review of answers since the retirement date.
> 2. Within one release cycle: as-of retrieval, event-driven retirement and versioned citations.
> 3. Before the next scheduled rule change: a test that a future-dated version becomes visible on its effective date.
>
> **Escalate immediately if:** a retired document is found in retrieval; an answer cites no version; or a rule change shortens a customer or regulatory clock and the repository was not updated before it took effect.


---

[Previous: Chapter 9](009-memory-disagrees-with-core-ledger.md) | [Contents](README.md) | [Next: Chapter 11](011-unauthorised-means-different-things.md)
