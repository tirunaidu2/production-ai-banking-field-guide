# Chapter 63. The Audit Trail Could Be Altered

> **Context in brief.** [Chapter 59](059-cannot-reconstruct-what-agent-did.md) made sure that a decision record exists. This chapter makes sure that it can be trusted: that nobody, however senior, can change or remove a record without the change itself being visible. It applies from Stage 1 and changes C7 Decision Ledger, C6, C8 and the way corrections, retention and erasure are handled.

## 63.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

During an internal audit, a tester shows that an engineer with administrator rights on the trace store can edit or delete any record, and that nothing records that they did. A look at the history finds that, three times in the past year, a data fix script was run to tidy fields in the decision records. Together, the scripts overwrote about 6,000 records. Nobody meant harm, but a complaint about one of those cases now arrives, and the bank cannot show that the record it holds is the record that was made at the time.

| Item | Detail |
| --- | --- |
| Symptom | Decision records that can be changed or removed without a trace |
| Expected behavior | Records are append-only, corrections are new records that point to the old, and any tampering is detectable |
| Observed behavior | Editable records, powerful administrator rights, no integrity check and no record of changes to the audit store |
| Business exposure | Records that cannot be relied on in a dispute or by a regulator; suspicion of concealment; weakened defence |
| Urgency | High |
| Accountable executive | The chief technology officer, with the head of internal audit |
| Components | C7, C6, C8, E4; contracts K2, K3 |

## 63.2 Diagnosis

Ask four questions.

1. **Write.** Who and what can change or delete a decision record, and is each change recorded?
2. **Proof.** Can the bank show, cryptographically or by independent copy, that a record is unchanged since it was written?
3. **Correction.** How are errors corrected: by overwriting or by adding?
4. **Conflict.** How are retention duties and erasure requests reconciled?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Mutable storage | Update and delete work on records | C7 and storage settings |
| Broad administrator rights | A few accounts can change the store and its logs | C8 grants |
| No integrity chain | No hashes linking records | C7 schema |
| Overwrite corrections | History of a record is lost on fix | Fix scripts |
| Audit logs held by those they audit | The team that writes the records also controls the log of changes | Access matrix |

An audit trail is worth only what a sceptical reader can verify. A record that could have been altered, even if it was not, carries less weight than one that cannot have been.

## 63.3 Prescriptive Solution

**Containment.** Stop all fix scripts that write to decision records. Take a verified copy of the store and keep it apart. Find and list every change made to records in the last year and give the list to internal audit.

**Durable fix.** Five parts.

1. **Append-only by design.** C7 accepts new records and never updates or deletes. Storage is write-once for the retention period, enforced by the storage layer and not just by the application.
2. **A chain of hashes.** Each record includes the hash of the one before it. At fixed intervals, a signed checkpoint of the chain is stored in a second system under different control, so a change to history shows at the next check.
3. **Corrections are new records.** A correction is a new record that points to the old one and states the reason and author. The original stays, and a reader sees both.
4. **Separation of duties.** The people who run the platform cannot change the store's retention or the checkpoints. A change to the store's configuration needs two people and is itself logged in a place that the first group cannot edit ([Chapter 40](040-service-account-full-permissions.md)).
5. **Verified on a schedule.** A job checks the chain every day for new records and in full every week, and it reports to internal audit. Retention and erasure are reconciled by holding personal fields separately, so that erasing them leaves the proof of the record intact.

Worked example. Assume that fix scripts overwrote about 6,000 records a year. With append-only storage and corrections as new records, the number is zero, and every change appears as a visible correction. The store holds 12,000 records a day for 400 days, which is 4.8 million records, and at 20 kilobytes each that is 96 gigabytes. A full verification of the chain at 200 megabytes a second takes 96,000 megabytes divided by 200, which is 480 seconds, 8 minutes. A daily check of 12,000 new records takes seconds, so the control is cheap to run every day.

**Trade-offs.** Append-only storage cannot be tidied, so mistakes stay visible. That is the intent. Write-once storage also costs more and makes erasure harder, which is why personal data is held apart and erased there, while the record keeps a hash.

**Residual risk.** A person who controls both the store and the checkpoints could still rewrite history. The second system, held under different control and checked by internal audit, closes that gap, and it must be tested.

**The leadership decision.** Approve append-only storage for decision records and the separate custody of the checkpoints. Approve that internal audit receives the verification results directly.

## 63.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Stop writing fix scripts, copy the store and list past changes | Platform with internal audit | Change list delivered |
| 2 | Move C7 to write-once storage | Platform | Update and delete refused in a test |
| 3 | Add hash chaining and signed checkpoints held elsewhere | Platform with security | A seeded change is detected |
| 4 | Change corrections to new records with reasons | Platform | Fix tool writes new records only |
| 5 | Separate duties and log store changes outside the platform team | Security | No single person can alter and hide |
| 6 | Run daily and weekly verification and report to internal audit | Platform with internal audit | Reports arrive on schedule |

## 63.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Immutability | Updates or deletes accepted by the decision store | Zero |
| Detection | Seeded alterations detected by the chain check | 100% |
| Corrections | Corrections made by overwrite | Zero |
| Separation | Accounts that can alter both records and checkpoints | Zero |
| Verification | Scheduled verifications completed and reported | 100% |

Sign-off evidence: a tamper test by someone outside the platform team, the access matrix, the verification reports and a sample of corrections. After release, repeat the tamper test every year.

## 63.6 Regulatory Lens

- **Protection of audit information (Cited, secondary).** The widely used security control catalogue, NIST SP 800-53, includes a control called protection of audit information (AU-9), which asks that audit information and audit tools be protected from unauthorized access, modification and deletion. It is a standard and not a law, and I used a secondary summary. Checked 12 December 2026.
- **United States (Cited).** A person subject to Regulation E must retain evidence of compliance for at least two years, and must keep records of an investigation or proceeding until it is finally decided (12 CFR 1005.13(b)). A record that can be altered weakens that evidence. Checked 12 December 2026.
- **European Union and United Kingdom (Cited).** The controller must process personal data with integrity and confidentiality and be able to show compliance (General Data Protection Regulation, Article 5(1)(f) and 5(2)). The right to erasure in Article 17 has exceptions, and the way to reconcile it with retention is in the References and [Chapter 41](041-account-numbers-in-traces.md). Checked 11 December 2026.
- **What this means for design.** Integrity of the record is a precondition for every other chapter in this part. An auditor will test it by trying to change something.
- **What an examiner or auditor will ask for.** The storage design, the tamper test, the verification reports and the list of corrections with reasons.

This section is orientation, not legal advice.

## 63.7 Leadership Directive

> **Directive: decision records are append-only, corrections are new records, and any alteration can be detected by someone outside the platform team.**
>
> **Owner:** Chief technology officer for the storage and chain; head of internal audit for verification and tamper tests.
>
> **Deliver:**
>
> 1. Within 24 hours: all fix scripts stopped and a verified copy kept apart.
> 2. Within one release cycle: write-once storage, hash chaining, external checkpoints and corrections as new records.
> 3. Every year: a tamper test by someone outside the platform team.
>
> **Escalate immediately if:** a record is found changed or deleted; a verification fails; or an account is found able to alter both records and checkpoints.


---

[Previous: Chapter 62](062-four-regulators-four-clocks.md) | [Contents](README.md) | [Next: Chapter 64](064-canary-healthy-outcomes-days-later.md)
