# Chapter 9. Agent Memory Disagrees With the Core Ledger

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E7 Memory Service keeps case and customer memory, S1 Core Banking Ledger is the system of record for balances and credits, E8 Tool Gateway reads and writes S1, and E10 Customer Communications sends notices. This chapter changes what memory may hold and adds a read-back rule for every statement about money. It closes Part II and applies at every stage.

## 9.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

An agent tells a customer that a refund was posted on Tuesday. The statement comes from a case note in memory. On Wednesday a back-office correction reversed the refund, and S1 now shows no credit. The customer, relying on the message, pays a bill from the expected funds. The next day the same agent reads its own memory, sees "refund posted", and closes the case.

| Item | Detail |
| --- | --- |
| Symptom | The agent states a fact about money that the core ledger contradicts |
| Expected behavior | Any statement about balances, credits, payments or status is read from S1 at the time it is made, and memory holds pointers and summaries, never the fact |
| Observed behavior | The agent repeated a memory entry written before a reversal |
| Business exposure | Wrong information to customers about their money; complaints; a false statement of outcome inside a regulated notice; wrong follow-on actions such as closing a case or paying twice |
| Urgency | High wherever messages state outcomes |
| Accountable executive | The head of payments operations, with the head of platform engineering |
| Components | E7, E8, E10, C7, S1 |

## 9.2 Diagnosis

Ask four questions about the statement.

1. **Source.** Did the fact come from an S1 read, a case note, memory or the model's inference?
2. **Age.** How old was it when it was used?
3. **Write path.** Who or what wrote the memory entry, and from which source?
4. **Check.** Did any step compare the fact with S1 before the message or action?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Memory stores the fact itself | An entry holds an amount or status with no source reference | E7 entries |
| No as-of time | The entry has no timestamp or S1 record version | E7 schema |
| Stale after a reversal | An S1 event is later than the entry's write time | S1 audit trail against E7 write times |
| Model-written summary | The entry text was produced by the model, not copied from S1 | C6 traces |
| Message path skips read-back | E10 sent text with no S1 read in the same session | E10 logs; C6 spans |

The root cause is usually design: memory was the convenient place to keep a fact. Treat memory as a cache of meaning, and S1 as the only source for money.

## 9.3 Prescriptive Solution

**Containment.** Stop using memory for amounts, statuses and dates, both in customer messages and in decisions. Require a fresh S1 read for each. Find affected customers by comparing sent messages with S1 at the time of sending, and send corrections through a reviewed template.

**Durable fix.** Five parts.

1. **Ledger first.** Money facts (amounts, balances, posting status, value dates) are read from S1 at the moment of use, through E8, as a read-class tool.
2. **Memory holds pointers and meaning.** E7 entries store references to S1 records with the version read, plus summaries of the conversation. They never store the money fact. Each entry carries its source, its author (agent or person) and its time.
3. **A freshness limit.** A money fact older than the set interval cannot be used. The agent must read again.
4. **Read-back on commit.** After every committing action, E8 reads S1 and records the confirmed state in C7. Memory points to that record.
5. **Reconciliation.** A daily job compares E7 pointers with S1 and flags differences. The divergence rate is a tracked measure.

Worked example. Assume 0.4% of memory entries that mention money are stale when used, and agents use one such entry per case at 12,000 cases a day (A1). That is 48 wrong statements a day, about 1,440 a month. With a fresh S1 read on every use, the stale rate for money facts is zero by design. The cost is one extra S1 read per statement.

**Trade-offs.** Each statement costs a read, which adds latency and load on S1, so reads go through E8 with a short cache on the read path only. If S1 is unavailable the message is held and the customer gets approved holding text, which fails closed.

**Residual risk.** S1 can itself lag during batch windows (Part V). Messages state the as-of time of the read, so the customer sees how fresh the fact is.

**The leadership decision.** Approve ledger-first as a rule, and set the freshness limit for money facts.

## 9.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Classify memory fields and remove money facts from the E7 schema | Platform | No amount, status or date stored as a fact |
| 2 | Add the S1 reference and version read to every entry | Platform | Every entry resolves to a source |
| 3 | Make an S1 read mandatory before any money statement in E10 and in decisions | Platform | A message without a read is refused |
| 4 | Add read-back on commit at E8 and write the confirmed state to C7 | Platform | Every commit has a confirmed state |
| 5 | Build the daily reconciliation job | Platform with finance | A seeded divergence is found |
| 6 | Correct affected customers | Operations | Corrections sent through the reviewed template |

## 9.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Ledger-first coverage | Money statements with an S1 read in the same session | 100% |
| Memory content | Entries holding a money fact | Zero |
| Reconciliation | Divergences between E7 pointers and S1, each owned | Below the threshold operations sets, none unowned |
| Seeded stale entry | A planted stale entry is detected and not used | Yes |
| Corrections | Affected customers corrected | 100% |

Sign-off evidence: the schema change, the message-path test with S1 unavailable, the reconciliation report and the correction log. After release, alert on any message that states a money fact without a read.

## 9.6 Regulatory Lens

- **Outcome notices must be right (Cited).** Under Regulation E, a bank reports the results of an error investigation to the consumer within three business days after completing it, and corrects a confirmed error within one business day after determining it (12 CFR § 1005.11). A stale fact inside that notice is a compliance error and not only a service error. Checked 11 December 2026.
- **Value dates matter (Cited).** India's 2017 customer protection circular requires the credit in qualifying cases to be value-dated to the transaction date (Reserve Bank of India, 2017). Memory that stores only an amount loses the date the rule depends on. Checked 11 December 2026.
- **What this means for design.** The ledger, not the agent, is the record of what happened. Every outcome statement should be traceable to an S1 read.
- **What an examiner or auditor will ask for.** For any customer message about money, the S1 read that supports it and its time.

This section is orientation, not legal advice. Confirm the notice content and timing for each product and region with counsel.

## 9.7 Leadership Directive

> **Directive: no statement about money leaves the platform without a ledger read.**
>
> **Owner:** Head of platform engineering for enforcement; head of payments operations for corrections.
>
> **Deliver:**
>
> 1. Within 24 hours: memory disabled for money facts in messages and decisions, and affected customers identified and corrected.
> 2. Within one release cycle: ledger-first reads, pointer-only memory and read-back on commit.
> 3. Within one quarter: daily reconciliation with each divergence owned and closed.
>
> **Escalate immediately if:** a sent message is found that contradicts S1; memory holds an amount or status as a fact; or a reconciliation divergence stays unowned beyond a day.


---

[Previous: Chapter 8](008-business-line-wants-own-platform.md) | [Contents](README.md) | [Next: Chapter 10](010-policy-retired-last-quarter.md)
