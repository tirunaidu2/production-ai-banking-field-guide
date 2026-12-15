# Chapter 60. Nobody Could Declare an AI Incident

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), agents act at scale, so a flaw can reach thousands of customers in hours. [Chapter 54](054-slow-dependency-took-down-everything.md) covered stopping a failing dependency. This chapter covers the human side: who decides that an AI problem is an incident, who may stop an agent and what happens next. It applies from Stage 1 and changes C1, C2, C6 and the operating procedures.

## 60.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A change to a prompt makes the agent refuse refunds for one group of cases that it should approve. Customer support sees complaints rise in the afternoon and passes them to the fraud team, who think the platform is at fault. The platform team sees nothing wrong with the systems, because every service is healthy, and passes the matter to the business. For six hours, nobody has the authority or the criteria to call this an incident, and nobody can stop the agent. The first person to use the word "incident" does so the next morning. By then, the regulatory clocks of [Chapter 62](062-four-regulators-four-clocks.md) may have been running unnoticed.

| Item | Detail |
| --- | --- |
| Symptom | A harmful pattern of agent decisions that nobody owns, classifies or stops |
| Expected behavior | Anyone can raise it, criteria classify it, a named person declares it and may stop the agent, and the response starts at once |
| Observed behavior | No definition of an AI incident, no on-call owner, no authority to pause an agent and alerts that only watched system health |
| Business exposure | Hours of wrong decisions at scale; late regulatory notice; harm that grows each hour; blame without ownership |
| Urgency | Critical |
| Accountable executive | The chief operating officer, with the chief risk officer |
| Components | C1, C2, C6, C7, E2, E9, E10 |

## 60.2 Diagnosis

Ask four questions.

1. **Definition.** What counts as an AI incident, and how does it differ from a defect or a service outage?
2. **Owner.** Who is on call to receive reports and to declare, around the clock?
3. **Stop.** Who may pause an agent or reduce its authority, and how fast can they?
4. **Signal.** Which measures would have shown the pattern early, and who watched them?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| No AI-specific definition | Reports bounce between teams | Incident policy |
| No named declarer | Nobody records an incident until later | Incident log |
| No pause authority | Stopping needs several approvals | C1 and C2 controls |
| Monitoring watches systems, not outcomes | Refusal and override rates are not alerted | C6 alerts |
| Reports not collected | Complaints are in a different tool | Support and operations tools |

With conventional systems, an outage announces itself. A harmful agent that works exactly as it is configured looks healthy to every system measure.

## 60.3 Prescriptive Solution

**Containment.** Name an on-call incident commander now. Give them the authority to pause any agent or reduce its authority without further approval. Route complaints and alerts to them.

**Durable fix.** Five parts.

1. **A definition and classes.** An AI incident is any event in which the platform's decisions, messages or actions cause or risk harm, a breach of rule or a loss of control, whether or not any system failed. Classes include wrong decisions at scale, disclosure, unsafe action, drift and a provider or model change. Each class has severity levels.
2. **Raise by anyone, declare by one.** Any staff member can raise a concern in one step. A named on-call commander declares, with criteria that make the call repeatable, and the declaration time is recorded.
3. **Outcome alerts.** C6 watches refusal rates, approval overrides, complaint rates, reversal rates and cross-line canaries ([Chapter 45](045-one-line-read-another-lines-cases.md)), by segment, and pages the commander when a measure moves beyond a set limit.
4. **A pause switch by level.** C1 and C2 allow a pause of one agent, a segment, a case type or all agents, and a drop in authority tier (T3 to T0). The commander may use them at once, and the use is reviewed afterwards.
5. **A defined response.** On declaration, roles are assigned: commander, technical lead, compliance lead for notifications, communications and a scribe. The clock register of [Chapter 62](062-four-regulators-four-clocks.md) opens.

Worked example. Take the cases arriving at about 1,200 an hour during an eight-hour day (9,600 cases). If 15% of the cases fall in the affected group, 180 an hour are wrongly refused. Over six hours, that is 1,080 customers. If an outcome alert pages the commander within 30 minutes and the pause is used at once, the number is 90 customers, a twelve-fold reduction, and each of them can be put right. The same early declaration starts the regulatory clocks on time, which is the lawful and the safe course.

**Trade-offs.** A low threshold for declaring creates false alarms and fatigue. Severity levels, and a quick stand-down for non-incidents, keep the cost in line. The right to pause also brings the cost of a pause that was not needed, which is a trade the bank accepts for speed.

**Residual risk.** Some harm is slow, such as drift over weeks. Regular outcome reviews and the sampling of [Chapter 34](034-reviewers-approve-without-reading.md) catch what alerts cannot.

**The leadership decision.** Appoint the on-call commanders and give them the pause authority in writing. Approve the definition and the severity levels.

## 60.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Name the on-call commander, publish the number and the pause authority | Chief operating officer | Rota live, authority signed |
| 2 | Write the AI incident definition, classes and severity levels | Risk with compliance | Policy approved |
| 3 | Add the pause switches by level in C1 and C2 | Platform | Pause tested at every level |
| 4 | Build outcome alerts by segment | Platform with operations | Alerts fire on a seeded fault |
| 5 | Collect complaints and reports into one intake | Operations | One queue for all reports |
| 6 | Run a declaration drill with a seeded incident | Risk | Time to declare recorded |

## 60.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Time to declare | Minutes from first sign to declaration in a drill | At or under the target |
| Time to stop | Minutes from declaration to pause | At or under the target |
| Coverage | Hours with a named commander | 24 of 24 |
| Alerts | Seeded faults that page the commander | 100% |
| Authority | Pauses that needed more than one approval | Zero |

Sign-off evidence: the rota, the written authority, the drill record, the alert test and the policy. After release, run a drill every quarter.

## 60.6 Regulatory Lens

- **Clocks start at awareness or classification.** In the European Union, the initial notification of a major incident is due within four hours of classifying it as major and no later than 24 hours after becoming aware of it (Regulation (EU) 2022/2554 and its reporting standard). Checked 12 December 2026.
- **United States (Cited).** A banking organization must notify its primary federal regulator of a notification incident as soon as possible and no later than 36 hours after it determines that one has occurred (12 CFR Part 53, 225 subpart N and 304 subpart C). Checked 12 December 2026.
- **What this means for design.** A bank that cannot decide who declares cannot start a clock. Criteria and a named declarer make the start time defensible and prevent delay by default.
- **What an examiner or auditor will ask for.** The definition, the rota, the criteria, the incident log with declaration times and the drill results.

This section is orientation, not legal advice. [Chapter 62](062-four-regulators-four-clocks.md) holds the clocks.

## 60.7 Leadership Directive

> **Directive: a named person is on call at every hour to declare an AI incident and to stop an agent, and the criteria for declaring are written down.**
>
> **Owner:** Chief operating officer for the rota and authority; chief risk officer for the definition and drills.
>
> **Deliver:**
>
> 1. Within 24 hours: an on-call commander with written pause authority.
> 2. Within one release cycle: the definition, severity levels, pause switches and outcome alerts.
> 3. Every quarter: a declaration drill with a seeded incident.
>
> **Escalate immediately if:** a harmful pattern is found that was not declared within the target; a pause is found to need more than one approval; or an hour is found with no named commander.


---

[Previous: Chapter 59](059-cannot-reconstruct-what-agent-did.md) | [Contents](README.md) | [Next: Chapter 61](061-postmortem-blamed-the-model.md)
