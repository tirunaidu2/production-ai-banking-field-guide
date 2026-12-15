# Chapter 12. Retrieval Ignored Information Barriers

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E6 Context and Retrieval Service returns policy and evidence to agents, C8 Identity and Entitlements carries the delegated principal, and E7 Memory Service stores what agents remember. [Chapter 7](007-claim-and-alert-claimed-same-customer.md) kept the payments workflow from learning why a customer is flagged. This chapter makes that rule hold inside retrieval and memory. It changes E6, E7 and C8 and applies from Stage 1.

## 12.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A payment servicing agent drafts a reply to a customer and quotes a sentence from an internal investigation note. The note belongs to the financial crime workflow. It sat in a shared evidence index, and the retrieval call that returned it carried the platform's service identity, not the identity of the person the agent acts for. A reviewer removes the sentence before the message is sent.

| Item | Detail |
| --- | --- |
| Symptom | An agent retrieved and used content from the other side of an information barrier |
| Expected behavior | Retrieval returns only what the delegated principal may see, and anything derived from restricted content stays restricted |
| Observed behavior | A shared index returned a restricted note to an agent acting for a servicing principal |
| Business exposure | Disclosure of an investigation to a customer; an offence in some jurisdictions; a regulatory finding; damage to the investigation |
| Urgency | High |
| Accountable executive | The head of financial crime compliance, with the head of platform engineering |
| Components | E6, E7, C8, E10; contract K7 |

## 12.2 Diagnosis

Ask four questions.

1. **Identity.** Whose identity did the retrieval call carry: the delegated principal's or the platform's?
2. **Filter.** Where was access checked: before ranking, after ranking, or not at all?
3. **Derivatives.** Did the agent store a summary of restricted content in memory, a cache or a trace?
4. **Reach.** Which other agents or sessions could read the same index, cache or memory?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Service identity on retrieval | The E6 request names the platform workload, not a person or role | E6 request logs; C8 |
| Shared index, filter after ranking | Restricted items appear in raw results and are removed late, or not removed | E6 query traces |
| Derived summary stored | A memory entry or cache holds text drawn from a restricted source | E7 entries; E6 cache |
| Trace content shared | Restricted text appears in traces that other teams read | C6 access logs |
| Over-broad collection | Restricted notes were loaded into the general collection | Index build logs |

The subtle cause is the derivative. A summary of a restricted note is restricted too, and an agent that stores one in shared memory has moved the barrier without anyone deciding to.

## 12.3 Prescriptive Solution

**Containment.** Remove restricted collections from any shared index. Stop shared writes to memory and caches for the workflows on either side. Review recent messages for restricted content.

**Durable fix.** Four parts.

1. **Separate collections by barrier.** Restricted material lives in its own index and store, and only identities with the right entitlement can query it. Where one index must hold both, an access filter is applied before ranking, so a restricted item never enters the candidate set.
2. **Delegated identity on every call.** E6 and E7 accept only the delegated principal from C8. A call with a workload identity is refused.
3. **Derivatives inherit labels.** Any summary, embedding, cache entry or trace built from restricted content carries the strictest label of its sources.
4. **Canary tests.** Seed restricted documents with unique marker strings and test that no marker appears in any output for an unentitled principal.

Worked example. Plant 50 restricted documents with unique markers and run 1,000 queries across 20 principals. If no marker appears, the leak rate is below about 0.3% per query at 95% confidence, using the rule of three: 3 / 1,000. Sampling cannot prove more than that. A true leak rate of 0.1% would still produce zero leaks in 1,000 queries about 37% of the time (0.999 raised to the power 1,000). A barrier must therefore be proved by construction, with structural tests on the filter and identity checks, and sampling is only a backstop.

**Trade-offs.** Separate collections cost duplicated indexing and can make a restricted agent less helpful when it needs both sides. Filtering before ranking is slower than filtering after. Those costs are the price of a barrier that holds.

**Residual risk.** A person with access to both sides can still carry content across. Entitlement review, logging and training address that, and no retrieval design does.

**The leadership decision.** Approve the barrier list and its owner. Decide which workflows may share a collection, if any. Set the policy that derivatives inherit the strictest label.

## 12.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | List every collection, cache, memory store and trace store with its barrier label | Platform with compliance | Each store has a label and an owner |
| 2 | Move restricted material to separate collections | Platform | No restricted item in a shared collection |
| 3 | Require the delegated principal on E6 and E7 calls | Platform | A workload-identity call is refused |
| 4 | Apply the access filter before ranking | Platform | Restricted items never appear in the candidate set |
| 5 | Propagate labels to summaries, embeddings, caches and traces | Platform | A derived item cannot be read below its label |
| 6 | Build the canary suite and the structural tests | Security with platform | Both run in CI for every release |

## 12.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Identity coverage | Retrieval and memory calls carrying a delegated principal | 100% |
| Structural filter test | Restricted items in the candidate set for an unentitled principal | Zero |
| Canary test | Markers in outputs for unentitled principals across the test run | Zero |
| Label inheritance | Derived items carrying the strictest source label | 100% |
| Collection hygiene | Restricted items in shared collections | Zero |

Sign-off evidence: the store inventory with labels, the structural test results, the canary report with its sample size and confidence statement, and the label inheritance test. After release, run canaries every night.

## 12.6 Regulatory Lens

- **Disclosure can be an offence (Cited).** In the UK regulated sector, section 333A of the Proceeds of Crime Act 2002 creates two offences. One is disclosing that a report has been made to a constable, an officer or a nominated officer. The other is disclosing that a money laundering investigation is contemplated or under way. Both require that the disclosure is likely to prejudice the investigation, and on indictment the penalty can be up to two years' imprisonment, a fine or both (Proceeds of Crime Act 2002, section 333A). Checked 11 December 2026.
- **What this means for design.** A barrier that leaks through retrieval, memory or a cache can turn a model error into an offence. The test is about what the customer could learn, not about which system leaked it.
- **What an examiner or auditor will ask for.** The barrier inventory, the identity on each retrieval call, and the evidence that derivatives carry the label.

The rules on disclosing reports and investigations differ by country. Confirm each with counsel for every region in scope. This section is orientation, not legal advice.

## 12.7 Leadership Directive

> **Directive: no agent retrieves, remembers or reuses content across an information barrier.**
>
> **Owner:** Head of financial crime compliance for the barrier list; head of platform engineering for enforcement.
>
> **Deliver:**
>
> 1. Within 24 hours: restricted collections out of shared indices, shared memory writes stopped across the barrier, and recent messages reviewed.
> 2. Within one release cycle: delegated identity on every call, filtering before ranking and label inheritance.
> 3. Before any new workflow joins either side: its stores labeled and its canary tests passing.
>
> **Escalate immediately if:** restricted content appears in an agent output or message; a retrieval or memory call carries a workload identity; or a derived item is found below the label of its source.


---

[Previous: Chapter 11](011-unauthorised-means-different-things.md) | [Contents](README.md) | [Next: Chapter 13](013-agent-remembers-erased-data.md)
