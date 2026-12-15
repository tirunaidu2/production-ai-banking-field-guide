# Chapter 27. The Core Banking Batch Window

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), S1 Core banking ledger is the system of record. Many ledgers run end-of-day processing in a batch window in which postings queue, balances are not final, or the interface is unavailable. E8 Tool Gateway and K8 Deadline must work around that window. This chapter changes how the platform treats the ledger's calendar. It applies from Stage 1.

## 27.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

At 23:30 the agent decides to refund a customer. The ledger enters its nightly batch at midnight and takes two hours. The refund call returns an acknowledgement that means received, and the posting happens after the batch, on the next business date. The case file says the refund was made at 23:30. The agent also reads a balance during the window that reflects the afternoon's postings and not the day's, and bases a limit check on it.

| Item | Detail |
| --- | --- |
| Symptom | The platform acted on the ledger during a window when its answers and its effects were not final |
| Expected behavior | The platform knows the ledger's calendar, distinguishes accepted from posted, and takes the dates the rules care about from the record |
| Observed behavior | An acknowledgement was treated as a posting, and a mid-batch balance was treated as current |
| Business exposure | Wrong dates on remedies; limit checks on stale balances; a surge of queued actions after the window |
| Urgency | Medium, recurring daily |
| Accountable executive | The head of platform engineering, with the head of core banking |
| Components | E8, E2, S1, K8, C7 |

## 27.2 Diagnosis

Ask four questions.

1. **Calendar.** When does each ledger enter and leave its batch window, by region and by day, including holidays?
2. **Semantics.** Which responses mean accepted, which mean posted, and which mean rejected?
3. **Reads.** Which fields are final during the window and which are provisional?
4. **Dates.** Which date is recorded: the time of the call, the posting date or the value date?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Accepted taken as posted | Case shows paid while S1 shows pending | S1 postings against C7 |
| Reads in the window | Balances differ before and after the batch | S1 read logs |
| Wrong date recorded | The case date differs from the ledger's value date | K8 and S1 date fields |
| No window calendar | Calls scheduled with no knowledge of the batch | E2 schedule |
| Queue burst after window | A spike in calls as the interface reopens | E8 call rates |

The date matters because deadlines in [Chapter 4](004-which-clock-applies.md) run in business days. A refund that posts on the next business date is a different fact from one that posts today.

## 27.3 Prescriptive Solution

**Containment.** Stop deciding limit checks from reads taken during the window. Mark refunds accepted during the window as pending until the posting is confirmed. Check refunds of the last week for date errors.

**Durable fix.** Five parts.

1. **A ledger calendar.** The platform holds, per ledger and region, the windows, cut-off times and holidays, owned by the core banking team and consumed by E8 and E2.
2. **Two states, not one.** A money action is accepted when the ledger acknowledges it and posted when the ledger confirms the posting with a value date. K8 and C7 record both.
3. **Reads with a finality flag.** Balances and statuses carry whether they are final. A control that needs a final value waits or uses the last final read.
4. **Pacing at the window edges.** Work due during a window is queued by deadline, and released at a controlled rate when the interface reopens.
5. **Date discipline.** Remedy dates and clocks use the value date and the business calendar of the region, as [Chapter 4](004-which-clock-applies.md) describes.

Worked example. Take the 4,800 refund and credit actions a day (A1 and A8), spread evenly: 200 an hour. A two-hour window queues 400 actions. If the interface can then process 600 an hour while 200 an hour keep arriving, the queue drains at a net 400 an hour and clears in one hour. A refund queued at 23:30 on a day before a business day boundary posts on the next date, so the same-day claim in the case file would be wrong, and a next-business-day rule could be at risk if the window runs long.

**Trade-offs.** Separate accepted and posted states add reconciliation work and make customer messages more careful. Pacing queued work lengthens some waits slightly.

**Residual risk.** A ledger that changes its window without notice breaks the calendar. Contract for notice and detect unexpected pending postings.

**The leadership decision.** Approve the accepted versus posted rule. Name the owner of the ledger calendar. Decide what wording a customer sees when a refund is accepted and not yet posted.

## 27.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Stop window-time limit checks and mark window refunds pending | Platform | Rule live in E8 |
| 2 | Audit recent refund dates against value dates | Payments operations | Report closed |
| 3 | Build the ledger calendar with windows and holidays | Core banking with platform | Calendar feeds E8 and E2 |
| 4 | Record accepted and posted states and value dates | Platform | Both states present in C7 |
| 5 | Add finality flags to reads | Platform with core banking | Controls use final values only |
| 6 | Pace queued work at window edges | Platform | A simulated window clears in the planned time |

## 27.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| State accuracy | Cases marked paid before posting is confirmed | Zero |
| Date accuracy | Remedy dates matching the ledger value date | 100% |
| Read finality | Control decisions based on non-final reads | Zero |
| Window simulation | Queue clearing time in a test window against plan | Within plan |
| Calendar | Windows and holidays matching the ledger's own schedule | 100% |

Sign-off evidence: the ledger calendar with owner, a window simulation, the date audit and a sample of decision records. After release, review calendars every quarter and on any ledger change.

## 27.6 Regulatory Lens

- **Deadlines are in business days (Cited).** UK rules require refund of an unauthorised payment by the end of the next business day (Payment Services Regulations 2017, regulation 76), and EU PSD2 Article 73 sets the same outer limit. Checked 11 December 2026.
- **What this means for design.** A business-day deadline depends on which day an action posts. A platform that records the call time and not the value date cannot prove compliance.
- **What an examiner or auditor will ask for.** Posted and value dates for a sample of refunds, and how window effects were handled.

This section is orientation, not legal advice. Confirm business-day definitions for each region with counsel.

## 27.7 Leadership Directive

> **Directive: the platform records when money was posted, not when the call was made.**
>
> **Owner:** Head of platform engineering for state handling; head of core banking for the ledger calendar.
>
> **Deliver:**
>
> 1. Within 7 days: window reads no longer used for limit checks, and window refunds held as pending until posted.
> 2. Within one release cycle: the ledger calendar, accepted and posted states and value dates.
> 3. Before any ledger or region change: calendar updated and tested.
>
> **Escalate immediately if:** a case is found marked paid with no posting; a deadline is found at risk because of window handling; or a ledger window changed without notice.


---

[Previous: Chapter 26](026-new-code-broke-in-flight-cases.md) | [Contents](README.md) | [Next: Chapter 28](028-two-writers-same-case.md)
