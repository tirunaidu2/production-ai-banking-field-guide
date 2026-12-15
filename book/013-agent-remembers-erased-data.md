# Chapter 13. The Agent Remembers What the Customer Asked Us to Erase

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E7 Memory Service keeps case and customer memory with retention and erasure controls, E6 holds an index of evidence, C6 holds traces, C7 holds the decision record, and S9 holds the regulatory archive. This chapter changes how erasure works across those stores, and separates what the bank may erase from what it must keep. It applies at every stage.

## 13.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A customer asks the bank to erase their personal data after a closed scam claim. The platform deletes the customer's profile fields. Weeks later, the same customer contacts the bank again and the agent greets them by name and refers to the earlier claim, because the memory entries, the document embeddings and the traces were never touched. Meanwhile, a well-meaning engineer proposes deleting the decision ledger entries too, which would destroy records the bank must keep.

| Item | Detail |
| --- | --- |
| Symptom | The agent uses personal data the customer asked the bank to erase, and nobody can say which copies exist |
| Expected behavior | Erasure reaches every copy the bank may lawfully erase, and records the bank must keep are retained, restricted and not used for convenience |
| Observed behavior | Only the primary profile was erased |
| Business exposure | A data protection breach; a failure to honor a request; the opposite risk of destroying records that must be kept; no defensible account of either |
| Urgency | High once a request is outstanding |
| Accountable executive | The data protection officer, with the head of platform engineering and the head of financial crime compliance |
| Components | E7, E6, C6, C7, S5, S9 |

## 13.2 Diagnosis

Ask four questions.

1. **Map.** Which stores hold this customer's data, including copies made by agents?
2. **Purpose.** For each copy, why is it held, and is there a legal duty to keep it?
3. **Derivatives.** Which embeddings, summaries and cache entries came from the data, and are they linked to their source?
4. **Reach.** Can any agent still retrieve the data, and for what purpose?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Erasure ran on the primary store only | Profile fields gone, memory and index entries remain | Store-by-store search for the customer identifier |
| Embeddings not linked to a source | Vectors cannot be found by customer or document | E6 index metadata |
| Traces hold personal data | Names, accounts or free text appear in C6 spans | C6 content search |
| Memory written as free text | Entries carry personal details with no source reference | E7 entries |
| No separation of purpose | Records kept for law are readable for service | C8 grants; E6 collections |

The last row matters most. A record the bank must keep is kept for the regulator, not for the agent's convenience, and it should not be one retrieval call away from a chat.

## 13.3 Prescriptive Solution

**Containment.** For the customer with an open request, restrict retrieval of their data for service purposes across all stores. Stop writing new personal data to memory for them. Do not delete any record until the data map below says whether it must be kept.

**Durable fix.** Five parts.

1. **A data map.** For every store, list what personal data it holds, why, the legal basis and the retention period. Include agent memory, retrieval indexes and traces.
2. **Two purposes, two stores.** Service memory exists for convenience and is erasable on request. The regulatory record exists for law, is retained for its period, is restricted, and is not available to agents for service.
3. **Linked derivatives.** Every embedding, summary and cache entry carries the identifier of its source, so deleting the source deletes them.
4. **An erasure workflow.** For each store, the outcome is erase, redact or retain with a reason code. A tombstone prevents the data from being loaded again from a backup or a feed.
5. **Evidence.** The workflow writes a record of what was erased and what was retained, with the reason, and that record does not itself hold the erased data.

Worked example. A request reaches six stores.

| Store | Holds | Outcome | Basis |
| --- | --- | --- | --- |
| E7 service memory | Preferences, case notes | Erase | Convenience only |
| E6 evidence index | Embeddings of uploaded documents | Erase, delete vectors by source | Convenience only |
| C6 traces | Spans with personal fields | Redact personal fields | Keep structure for operations |
| C7 decision ledger | Decisions and analysis on transactions | Retain, restrict | Legal duty to keep records and analysis |
| S9 archive | Transaction and due diligence records | Retain, restrict | Legal duty to keep records |
| S5 customer profile | Identity, contact and marketing choices | Erase marketing and contact fields, retain what due diligence requires | Split by purpose |

Three stores are erased or redacted, and three are retained and restricted. Each outcome has a reason code in the evidence record.

**Trade-offs.** A clean split costs engineering effort to separate stores and to link derivatives. Over-erasure destroys records the bank must keep, and under-erasure breaches the request, so the data map needs legal sign-off for every retain decision.

**Residual risk.** Backups and downstream copies are hard to reach. The tombstone and a documented restore procedure address re-loading, and some deletion from backups waits for the backup cycle.

**The leadership decision.** Approve the two-purpose split, name the owner of the data map, and set the interval within which erasure must reach every erasable store.

## 13.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Build the data map across every store, including agent memory, indexes and traces | Data protection with platform | Each store has purpose, basis and retention |
| 2 | Restrict service use of retained regulatory records | Platform | An agent retrieval call cannot reach them |
| 3 | Link every embedding, summary and cache entry to a source identifier | Platform | Deleting a source removes its derivatives |
| 4 | Redact personal fields in traces at write time | Platform | Search for personal data in C6 returns none |
| 5 | Build the erasure workflow with reason codes and tombstones | Platform with data protection | A test request reaches every store |
| 6 | Write the erasure evidence record | Data protection | Record exists and holds no erased data |

## 13.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Reach | Erasable copies remaining after a test request | Zero |
| Retention | Records with a legal duty to keep that were deleted | Zero |
| Derivative linkage | Embeddings and summaries with a source identifier | 100% |
| Service isolation | Agent retrieval of retained regulatory records for service | Zero |
| Evidence | Requests with a record of outcomes and reasons | 100% |

Sign-off evidence: the data map with legal sign-off, a seeded customer erased end to end, a search of every store for the seeded identifier, and the evidence record. After release, test a seeded request every quarter.

## 13.6 Regulatory Lens

- **Erasure has limits (Cited).** Under Article 17 of the GDPR, a controller must erase personal data without undue delay when a listed ground applies. The duty does not apply to the extent processing is necessary for compliance with a legal obligation, or for the establishment, exercise or defence of legal claims (Regulation (EU) 2016/679, Article 17(1) and 17(3)). Checked 11 December 2026.
- **Retention has a floor (Cited).** The FATF standard asks financial institutions to keep transaction records for at least five years, and due diligence records, business correspondence and the results of any analysis for at least five years after the relationship ends (Financial Action Task Force, n.d., Recommendation 11). Checked 11 December 2026.
- **What this means for design.** Erasure and retention are both duties, so the platform must show which one applied to each copy and why. National law sets the actual retention period, and the FATF figure is a floor.
- **What an examiner or auditor will ask for.** The data map, the reason for each retained record, and proof that retained records are not used for service.

This section is orientation, not legal advice. Confirm retention periods and erasure grounds with counsel in each country.

## 13.7 Leadership Directive

> **Directive: every personal data copy has a purpose, a legal basis and a way to be erased or restricted.**
>
> **Owner:** Data protection officer for the data map and the workflow; head of platform engineering for the implementation.
>
> **Deliver:**
>
> 1. Within 7 days: service use of the customer's data restricted across all stores for every open request, and no deletion of regulatory records.
> 2. Within one quarter: the data map, linked derivatives, trace redaction and the erasure workflow with evidence.
> 3. Before any new store or agent memory type: an entry in the data map.
>
> **Escalate immediately if:** an agent uses data the customer asked to erase; a store is found that is not on the data map; or a record the bank must keep is deleted.


---

[Previous: Chapter 12](012-retrieval-ignored-information-barriers.md) | [Contents](README.md) | [Next: Chapter 14](014-sanctions-list-was-stale.md)
