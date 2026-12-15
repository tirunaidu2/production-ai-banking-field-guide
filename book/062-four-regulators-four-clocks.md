# Chapter 62. Four Regulators, One Incident, Four Notification Clocks

> **Context in brief.** A bank that operates in several countries answers to several regulators for one event, and each has its own trigger, deadline, form and channel. [Chapter 60](060-nobody-could-declare-ai-incident.md) made sure that an incident is declared. This chapter makes sure that every notification is made, on time and consistently. It applies from Stage 1 and changes the incident procedures, the clock register and the contact register. The Regional Regulatory Atlas near the start of this guide holds the regional rules in more detail.

## 62.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

On a Monday morning, the bank finds that a notice template error has put another customer's account details into the messages sent to 1,800 customers in the United Kingdom, the European Union, Australia and Singapore. The incident team works the technical problem. The Singapore compliance officer, who has a one-hour rule, learns of it from a colleague three hours later. The United Kingdom team notifies its regulator, and the European team files a notification that gives a different customer count. The Australian team waits for the group's lead to decide, and nobody has written down when the clocks began.

| Item | Detail |
| --- | --- |
| Symptom | One incident, several regulators and clocks, with missed deadlines and inconsistent facts |
| Expected behavior | A register lists every obligation with its trigger and deadline from the moment of declaration, one set of facts feeds every notice, and every notice is on time |
| Observed behavior | Local teams acting separately, no clock register, different counts and no agreed start time |
| Business exposure | Late or inconsistent notifications; sanctions; loss of trust of several regulators at once; findings that cite the contradictions |
| Urgency | Critical |
| Accountable executive | The chief compliance officer, with the chief risk officer |
| Components | C6, C7, E10; incident procedures; contracts K1, K3, K8 |

## 62.2 Diagnosis

Ask four questions.

1. **Obligations.** Which regulators and laws apply to this incident, for each legal entity?
2. **Triggers.** For each, what starts the clock: awareness, classification, determination or discovery, and when did it happen?
3. **Facts.** Is there one agreed account of what happened, and who owns it?
4. **Channel.** Does each notifier have the right form, access and contact, and have they been tested?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| No clock register | Teams cannot say when a deadline falls | Incident log |
| Different triggers misread | Teams count from the wrong event | Notices against rules |
| Many fact sources | Counts and dates differ between notices | Notices and tickets |
| Time zones and weekends ignored | Deadlines expressed in one local time | Register |
| Untested channels | Portal access or phone numbers fail | Contact register |

The clocks are not rival obligations, and the rules are not designed to fit together. They overlap, and the shortest one decides the pace.

## 62.3 Prescriptive Solution

**Containment.** Open a clock register now. List every regulator that may need to hear, with the trigger and the deadline in the notifier's local time and in the bank's own. Appoint one person to own the fact log.

**Durable fix.** Five parts.

1. **A clock register.** At declaration, a register is opened with one row for each legal entity, regulator and obligation: the trigger, the time it occurred, the deadline in local time and in a common time, the form, the channel, the owner and the status. It is part of the incident record in C7.
2. **One fact log.** A single log, owned by the incident's compliance lead, holds the agreed facts, their source and the time they were confirmed. Every notice draws from it, so counts and dates match.
3. **A common first notice.** A short template holds the facts that almost every regulator asks for first: what happened, when it was found, what is affected, what has been done and who to contact. It can be completed within the first hour and tailored for each regulator.
4. **Decisions made in advance.** Counsel and compliance record, before any incident, how each regulator's threshold is read (for example, what makes an incident major). If it is unclear, the bank notifies and corrects later. Classification is never delayed to avoid a clock.
5. **Tested channels.** The contact register, forms and access for each regulator are tested twice a year, with a deputy named for each, and a drill covers a multi-regulator case.

Worked example. The incident is discovered at 09:00 in the United Kingdom on Monday, and in December that is also 17:00 in Singapore. Singapore's rule is as soon as possible and no later than one hour after discovery of a relevant incident, so the deadline is 10:00 in the United Kingdom, 18:00 in Singapore. The United Kingdom's form is due within four hours of detecting a major incident when the regulator is open, so 13:00. In the European Union, if the incident is classified as major at 11:00, the initial notification is due four hours later, at 15:00 in the United Kingdom, 16:00 in Paris, and in any case within 24 hours of awareness, which is Tuesday 09:00. Australia's information security rule is 72 hours from awareness, so Thursday 09:00 in the United Kingdom, 20:00 in Sydney, and the data protection authorities' 72 hours fall at the same moment. The first deadline falls one hour in, before classification, which is why the common first notice and the pre-agreed readings exist.

**Trade-offs.** Early, short notices may be less complete, and they will be corrected. Notifying where it is unclear invites more questions from regulators. The bank accepts that, because a late notice is worse than an early one.

**Residual risk.** Rules change and countries add obligations, so the register's source table needs an owner who watches for change and a review each quarter.

**The leadership decision.** Approve notify-when-in-doubt, the first-notice template and the rule that classification is never delayed for a clock. Name the compliance lead for incidents and a deputy in every region.

## 62.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Open the register for the live incident and name the fact log owner | Compliance | Register and owner in place |
| 2 | Build the obligation table by entity and regulator with triggers and deadlines | Compliance with counsel | Table approved |
| 3 | Write the common first notice and the tailoring notes | Compliance | Template approved |
| 4 | Record the agreed readings of thresholds in advance | Counsel | Decisions on file |
| 5 | Test channels, access and contacts | Compliance | Test record twice a year |
| 6 | Run a multi-regulator drill | Risk | First notices sent inside the shortest clock |

## 62.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Register | Obligations in the table with trigger, deadline and owner | 100% |
| Speed | First notice time in a drill against the shortest clock | Inside the clock |
| Consistency | Facts that differ between notices in a drill | Zero |
| Channels | Channels tested in the last six months | 100% |
| Deputies | Regulators with a named deputy | 100% |

Sign-off evidence: the obligation table, the first notice template, the drill record and the channel tests. After release, repeat the drill every year and after any change in the footprint.

## 62.6 Regulatory Lens

- **Singapore (Cited, secondary).** The Monetary Authority's technology risk notices set notification as soon as possible and no later than one hour after discovery of a relevant incident, and a root cause and impact report within 14 days. The wording is seen in notices for several licensee types. Confirm the notice that applies to the bank. Checked 12 December 2026.
- **United Kingdom (Cited).** A payment service provider must notify the Financial Conduct Authority without undue delay of a major operational or security incident (Payment Services Regulations 2017, regulation 99), and the regulator asks for its form within four hours of detection when it is open. Customers must be told without undue delay if their financial interests may be affected. Checked 12 December 2026.
- **European Union (Cited, secondary).** For a major incident under the Digital Operational Resilience Act, the initial notification is due within four hours of classification and no later than 24 hours after awareness, an intermediate report within 72 hours of the initial one and a final report later (regulatory standard; confirm the final text). A personal data breach must be notified to the supervisory authority without undue delay and, where feasible, within 72 hours of awareness, with reasons for any delay (General Data Protection Regulation, Article 33). Checked 12 December 2026.
- **Australia (Cited, secondary).** The information security standard asks for notification of a material incident no later than 72 hours after becoming aware, and of a material control weakness within 10 business days (Prudential Standard CPS 234). The operational risk standard separately asks for notification within 24 hours of a disruption to a critical operation outside tolerance (Prudential Standard CPS 230). Checked 12 December 2026.
- **United States (Cited).** A banking organization must notify its primary federal regulator of a notification incident as soon as possible and no later than 36 hours after determining that it occurred. Checked 12 December 2026.
- **Other regions (not checked).** Hong Kong, India, Nigeria and South Africa each have their own rules. Confirm each with counsel.
- **What this means for design.** The strictest clock sets the pace, and the triggers differ in kind. A table prepared in calm is the only way to read them in a crisis.
- **What an examiner or auditor will ask for.** The register, the time of each trigger, the notices sent and evidence that the facts matched.

This section is orientation, not legal advice.

## 62.7 Leadership Directive

> **Directive: at declaration, every notification obligation has a trigger, a deadline and an owner, and every notice draws from one set of facts.**
>
> **Owner:** Chief compliance officer for the register, notices and channels; chief risk officer for the drills.
>
> **Deliver:**
>
> 1. Within 24 hours: a clock register template, a fact log owner and a first notice template.
> 2. Within one quarter: the obligation table, agreed readings of thresholds and tested channels.
> 3. Every year: a multi-regulator drill and after any change in footprint.
>
> **Escalate immediately if:** a deadline is found missed; two notices are found with different facts; or an incident is found with no register.


---

[Previous: Chapter 61](061-postmortem-blamed-the-model.md) | [Contents](README.md) | [Next: Chapter 63](063-audit-trail-could-be-altered.md)
