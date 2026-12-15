# Chapter 52. The Deadline Clock Ignored a Public Holiday

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), every case carries a Deadline (K8) computed from the date the bank received the customer's notice. Most dispute clocks count business days, and a business day is defined differently by each regime. [Chapter 47](047-fraud-spike-threatens-deadline.md) ordered work by the clock. This chapter makes sure the clock is right. It applies from Stage 1 and changes the clock service behind K8, E2 and C6.

## 52.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The clock service calculates deadlines from a table of public holidays that a team keeps in a spreadsheet. It treats every Saturday and Sunday as a non-business day. A year ago, the bank opened its United States operations centre on Saturdays for substantially all business functions, which under the bank's own calendar makes Saturday a business day for the United States rule. Nobody updated the table. Deadlines for the affected cases are stated one business day later than the rule counts. Teams work to the date on the screen, and some cases are decided a day late.

| Item | Detail |
| --- | --- |
| Symptom | Deadlines that differ from what the regime counts, in either direction, because the calendar behind them is wrong |
| Expected behavior | Each clock uses the business calendar that the regime defines, for the entity and region involved, under change control |
| Observed behavior | One generic calendar, maintained by hand and out of date |
| Business exposure | Decisions made late without anyone knowing; credits owed and not given; findings; a wrong date on customer letters |
| Urgency | High |
| Accountable executive | The head of compliance operations, with the head of platform engineering |
| Components | K8, E2, C6, C7, C2; contracts K1, K8 |

## 52.2 Diagnosis

Ask four questions.

1. **Definition.** For each regime, what makes a day count, and who decides?
2. **Calendar.** Where is the calendar kept, who changes it and how is a change tested?
3. **Start.** When does the clock start, and does the platform use the date of receipt or the date of entry?
4. **Replay.** If the calendar changed, were the deadlines of open cases recomputed?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| One calendar for all regimes | The same holiday list for United States and United Kingdom cases | Clock service configuration |
| Manual upkeep | Calendar last updated long ago | Change history |
| Weekends assumed closed | Operating hours differ from the assumption | Operations schedules |
| Start date wrong | Clock starts when the case was created, not when notice was received | K1 fields |
| No recomputation | Open cases keep a deadline from before a change | C7 and K8 history |

The definition lives in the rule and in the bank's own operating pattern. It is a compliance fact, held in a place that engineers can read.

## 52.3 Prescriptive Solution

**Containment.** Compute, for every open case, the deadline under the correct calendar and under the platform's calendar. Move any case where the correct date is earlier to the front of the queue. Tell compliance operations about any case already decided late.

**Durable fix.** Five parts.

1. **A calendar per regime, entity and region.** Each combination has its own business calendar with a version and an effective date, owned by compliance operations and kept in one service.
2. **Rules, not guesses.** For each regime, a written clock rule says when the clock starts, which days count, how the end is found and which events pause or extend it. Compliance signs off each rule.
3. **Change control.** A calendar change needs an owner, a reason and an effective date, and it triggers recomputation of every open case. The bank's operating changes, such as new Saturday hours, notify the owner.
4. **Conservative on doubt.** Where the rule is unclear, the platform uses the earlier date and flags the case for compliance to resolve.
5. **Clock tests.** A test set with known answers covers weekends, regional holidays, year ends and cases that span a calendar change. It runs on every release and on every calendar change.

Worked example. Take United States cases at 50% of arrivals (A7), which is 6,000 a day. Suppose the platform treats a bank-open Saturday as a non-business day once in a quarter. Every United States case whose clock spans that Saturday has its deadline stated one business day late. If the cases opened in the ten business days before it number 60,000 and 30% are still open, that is 18,000 cases with a wrong date. If teams work to the date shown and 2% of cases are decided on their last day, 360 cases are decided a day late. With the calendar under change control and recomputation on change, the number is zero, and a check of the clock tests would have caught the gap.

**Trade-offs.** Conservative dates bring work forward and add pressure. The cost of a clock service and of a compliance owner for calendars is small against a late decision.

**Residual risk.** A rule can change by law or by guidance. Compliance owns a watch for changes and the platform treats a rule version like any other release.

**The leadership decision.** Name the owner of each regime's clock rule and calendar. Approve the conservative rule for doubtful cases.

## 52.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Recompute open deadlines under the correct calendar and reorder | Platform with compliance operations | Report of differences reviewed |
| 2 | Write the clock rule for each regime and region | Compliance | Rules signed off |
| 3 | Build the calendar service with versions and effective dates | Platform | Calendars versioned and queryable |
| 4 | Add recomputation on calendar change | Platform | A change updates open cases within the agreed time |
| 5 | Add the clock test set and run it on every release | Platform with QA | Test set passes |
| 6 | Connect operating changes to the calendar owner | Operations | Change notices reach the owner |

## 52.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Accuracy | Test cases with the correct deadline | 100% |
| Calendars | Calendars with an owner, version and effective date | 100% |
| Recomputation | Open cases recomputed after a change | 100% within the agreed time |
| Late decisions | Cases decided after the correct deadline | Zero without a recorded reason |
| Start date | Cases using the date of receipt | 100% |

Sign-off evidence: the clock rules, the test results, a calendar change drill and a report of recomputed cases. After release, review each calendar every quarter and on any change in operating hours.

## 52.6 Regulatory Lens

- **United States (Cited).** For Regulation E, a business day is any day on which the offices of the institution are open to the public for carrying on substantially all business functions (12 CFR 1005.2(d)), and the clock for an error runs from receipt of the notice (12 CFR 1005.11). Checked 11 December 2026.
- **United Kingdom (Cited).** In the Payment Services Regulations 2017, a business day is any day on which the relevant payment service provider is open for business as required for the execution of a payment transaction (regulation 2). The Financial Conduct Authority glossary gives a different definition for some of its own rules. Checked 11 December 2026.
- **Other regions (not checked).** The European Union, Australia, Asia and Africa each define their days. Confirm each with counsel.
- **What this means for design.** The same word means different things in different rules, and part of the definition is the bank's own operating pattern. The clock belongs to compliance, and engineering implements it.
- **What an examiner or auditor will ask for.** The clock rules, the calendar change history and the test results.

This section is orientation, not legal advice.

## 52.7 Leadership Directive

> **Directive: every deadline is computed from a regime's own clock rule and a calendar that compliance owns and changes under control.**
>
> **Owner:** Head of compliance operations for the rules and calendars; head of platform engineering for the service.
>
> **Deliver:**
>
> 1. Within 7 days: open deadlines recomputed and differences reviewed.
> 2. Within one release cycle: clock rules, calendar service and recomputation on change.
> 3. On every release and calendar change: the clock tests passed.
>
> **Escalate immediately if:** a case is found decided after its correct deadline; a calendar is found with no owner or version; or an operating change is found that was not sent to the calendar owner.


---

[Previous: Chapter 51](051-sanctions-queue-backed-up-in-surge.md) | [Contents](README.md) | [Next: Chapter 53](053-one-peak-day-cost-twice-budget.md)
