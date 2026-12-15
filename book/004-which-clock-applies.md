# Chapter 4. Which Clock Applies to This Customer, This Payment Rail and This Country?

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), K8 Deadline carries the clock for each case, and E1 sets it when the case arrives. [Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md) used the clock to size approver capacity, and the Regional Regulatory Atlas lists the rules. This chapter changes how E1 and C2 resolve the clock, from a value set in templates and prompts to a deterministic, effective-dated rule table with a recorded decision. It applies at Stage 1, before any agent works across more than one jurisdiction.

## 4.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A customer of the UK entity reports an unauthorised payment made with a card from a programme administered in the United States. The agent sets the clock to ten business days because the card product was configured from a US template. A reviewer notices on day three that the UK rule requires the refund by the end of the next business day. The deadline has already passed, and the same template sits behind several hundred other open cases.

| Item | Detail |
| --- | --- |
| Symptom | A case carries a clock that does not match the customer's regime, and the case record cannot say why |
| Expected behavior | The clock comes from a rule table keyed by booking entity, product, rail and claim class, and the shortest applicable clock wins |
| Observed behavior | The clock came from a product template and a default value |
| Business exposure | Missed statutory deadlines; customer harm; supervisory findings; repetition across every case that shares the template |
| Urgency | High for any region with a clock shorter than five business days |
| Accountable executive | The head of payments operations, with the head of compliance |
| Components | E1, C2, C7; contract K8 |

## 4.2 Diagnosis

Start from the case record. K8 holds a value, and the value should name its source. Ask four questions.

1. **Source.** Did the value come from a rule, a template, a default or the model?
2. **Keys.** Which attributes selected the rule, and did they include the booking entity, product, rail and claim class?
3. **Conflicts.** When more than one rule could apply, which one won and why?
4. **Calendar.** Which business-day calendar turned "next business day" into a timestamp?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Clock set by a product template | K8 source names a template, not a rule | E1 configuration; K8 history |
| Customer country used as the only key | Booking entity differs from the customer's residence | Customer record in S1; C7 case inputs |
| Claim class wrong | The class in C7 differs from the class a person later set | C7 decisions; reviewer notes |
| Wrong calendar | The deadline lands on a holiday in one country but not the other | Calendar table; K8 timestamps |
| Silent default | K8 equals the platform default on many cases | K8 value distribution |
| Model set the value | The clock appears in model output and no rule call exists | C6 traces |

The last cause is the most dangerous, because no owner is accountable for a value the model wrote. Group cases by booking entity, rail and claim class and compare K8 with the rule table. Any case whose clock is longer than the shortest matching rule is a breach candidate.

## 4.3 Prescriptive Solution

**Containment.** List every open case whose K8 source is not a rule. Order the list by the shortest plausible clock and have a person confirm the clock for each case. Where the doubt is between a short and a long clock, work to the short one.

**Durable fix.** Four parts.

1. **A clock rule table as data.** Each row holds the booking entity, product, rail, claim class and customer segment, then the unit (hours, business days, calendar days or billing cycles), the starting event, the duration, the calendar and the effective dates. Compliance owns it and versions it like policy.
2. **A deterministic resolver.** A service, not the model, takes the case attributes and returns the clock, the rule version and the matched rows. When several rows match, the shortest wins and the conflict is logged. When none match, the case goes to a person.
3. **Calendars as data.** Business days follow the calendar of the jurisdiction named in the rule, including public holidays. The resolver returns a timestamp, not a count of days.
4. **A recorded decision.** E1 writes the resolver output to C7 with the rule version, so any case replays to the same clock.

Worked example. A UK unauthorised payment is reported on a Friday afternoon, and the rule is the end of the next business day. On a normal calendar the deadline is the end of Monday. If Monday is a public holiday it is the end of Tuesday. A resolver that counts calendar days, or reads the wrong country's calendar, is wrong by a day in one direction or the other, and one day is the whole clock.

**Trade-offs.** The shortest-clock rule pushes some cases up the queue that did not need to be there. That error is cheaper than a missed deadline. A rule table needs an owner, and a stale row fails silently, so every row carries effective dates and a review date.

**Residual risk.** The resolver is only as good as the case attributes. A wrong booking entity or claim class gives a wrong clock, so classification stays a human-confirmed input above the lowest authority tier ([Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md)).

**The leadership decision.** Name the owner of the rule table. Approve the shortest-clock rule. Decide which claim classes need a person to confirm the class before the clock is set.

## 4.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Inventory every place a deadline is set: templates, defaults, prompts | Platform with compliance | Each is listed with its source |
| 2 | Build the clock rule table with effective dates, starting with the regions in the atlas | Compliance with platform | Table reviewed and signed by compliance |
| 3 | Build the business-day calendar for each jurisdiction | Platform | Holiday and weekend boundary tests pass |
| 4 | Implement the resolver and remove clock logic from prompts and templates | Platform | No clock value comes from outside the resolver |
| 5 | Write resolver output and rule version to C7 | Platform | Every case replays to the same clock |
| 6 | Route no-match and conflict cases to a person | Operations | No case without a clock owner |
| 7 | Alert on any K8 source other than a rule | Platform | Alert fires on a seeded case |

Run the resolver in observe mode first. It computes the clock and logs the difference from the template value while the template still governs, and you switch over once the differences are explained.

## 4.5 Verification

Build a golden set with at least ten cases for each rule row, including boundary cases: Friday evening, public holidays, month ends, cross-border cases. Run it on every rule change. Replay the last 90 days of cases and compare each K8 value with the resolver output.

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Golden set pass rate | Cases where the resolver matches the clock compliance signed off | 100% |
| Replay mismatch | Historical cases whose K8 was longer than the resolver output | Zero after remediation |
| Source coverage | Cases whose K8 source is a rule | 100% |
| Calendar correctness | Holiday and weekend boundary cases passed | 100% |
| No-match handling | Cases with no matching rule routed to a person | 100% |

Sign-off evidence: the signed rule table, the golden set results, the replay report, and a seeded case that triggers the source alert. After release, review rule rows monthly against their review dates.

## 4.6 Regulatory Lens

- **Units differ by regime (Cited).** The same kind of duty is counted in different units. Regulation E counts business days from notice (12 CFR § 1005.11) and Regulation Z counts billing cycles (12 CFR § 1026.13). The UK and the EU count to the end of the next business day (Payment Services Regulations 2017, regulation 76; European Union, 2015, Article 73). UK Faster Payments scam reimbursement counts five business days with a stop-the-clock allowance (Payment Systems Regulator, 2024). Australia counts 3 business days for a suspicious matter report and 24 hours for terrorism financing (AUSTRAC, n.d.). India ties customer liability to how many working days pass before the customer reports (Reserve Bank of India, 2017). Checked 11 December 2026.
- **Drafts change the table (Cited).** Nigeria's central bank published draft rules on authorised push payment fraud in November 2025: acknowledgement within 24 hours, investigation within 14 working days, refund within 48 hours of concluding, and a report within 72 hours. The status was pending when checked, so the rule row carries a draft flag and an owner who watches for the final text (Central Bank of Nigeria, 2025).
- **What this means for design.** A clock is data with a unit, a starting event and a calendar. A single integer of days cannot express any of the rows above.
- **What an examiner or auditor will ask for.** For any case, which rule set the clock, which version of it, and who owns that row.

This section is orientation, not legal advice. Confirm each rule with counsel for the product and the rail.

## 4.7 Leadership Directive

> **Directive: no deadline is set by anything except a versioned rule.**
>
> **Owner:** Head of compliance for the rule table; head of platform engineering for the resolver.
>
> **Deliver:**
>
> 1. Within 7 days: a review of every open case whose clock source is not a rule, worked to the shortest plausible clock.
> 2. Within one release cycle: the rule table, calendars and resolver in production, with decisions recorded in C7.
> 3. Before adding a region: a signed section of the rule table and a golden set for it.
>
> **Escalate immediately if:** a deadline was set by a model; a rule row has no owner or review date; or a regime changes and the table is not updated by the effective date.


---

[Previous: Chapter 3](003-model-risk-agents-out-of-scope.md) | [Contents](README.md) | [Next: Chapter 5](005-demo-agent-beat-the-rules.md)
