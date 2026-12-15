# Chapter 56. Every Model Provider Degraded at Once

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), every agent step goes through C3 Model Gateway, and [Chapter 23](023-fallback-model-different-notice.md) built a fallback from the primary model to others. [Chapter 49](049-token-limits-cap-throughput.md) set the limits each provider imposes. Fallback assumes the providers fail one at a time. This chapter covers the day they do not, and what the platform does when no model is available at the quality it needs. It applies from Stage 1 and changes C3, E2, C2 and the operating procedures.

## 56.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A fault in a shared cloud network path makes the primary and the secondary model providers slow and then unreachable within the same twenty minutes. The gateway fails over, finds the third option has a small limit, and exhausts it in minutes. All agent steps fail. Cases keep arriving at 9,600 over an eight-hour working day, and no one has decided what the bank does when the agents cannot work. Teams improvise: some staff start deciding cases by hand with no checklist, one team proposes letting a rules engine approve everything below a value, and nobody tells customers anything.

| Item | Detail |
| --- | --- |
| Symptom | No usable model for hours, with no defined way to keep deadline work moving |
| Expected behavior | The platform moves through defined modes, keeps routine work running without a model where it safely can, hands deadline work to trained people with checklists and does not loosen any control |
| Observed behavior | Fallback built for one provider failing, no non-model mode and improvised manual work |
| Business exposure | Missed deadlines; inconsistent decisions made in a hurry; weakened controls; customers left uninformed |
| Urgency | Critical |
| Accountable executive | The head of payments operations, with the chief technology officer |
| Components | C3, E2, C2, C5, E9, E10, C7; contracts K2, K3, K8 |

## 56.2 Diagnosis

Ask four questions.

1. **Common cause.** What do all the providers share: a network path, an identity service, a region, a gateway or a certificate?
2. **Capacity.** Does the fallback have the limit to take all traffic, or only a share?
3. **Work.** Which steps and decisions truly need a model, and which can run on rules, templates or checklists?
4. **Authority.** Who decides to change mode, and what may and may not change in each mode?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Shared network or identity path | All providers fail together | C3 and network traces |
| Fallback with small limits | Fallback saturates at once | Provider limits and C6 |
| No non-model path | Routine steps still call a model | E2 workflow definitions |
| No decision rights | Nobody can declare a degraded mode | Incident procedures |
| Manual procedures untested | Staff improvise | Runbooks and exercise records |

The same dependency risk appears wherever one thing sits under many things. Having several providers is not independence if they share a path.

## 56.3 Prescriptive Solution

**Containment.** Declare a degraded mode, stop sending traffic to failed providers, turn on the non-model procedures for deadline cases and tell customers that service is slower. Do not approve decisions by rule outside the signed-off list.

**Durable fix.** Five parts.

1. **Defined modes.** Mode 0 is normal. Mode 1 uses an alternate model that has passed the evaluation of [Chapter 32](032-cannot-tell-whether-agent-is-better.md) for routine steps and has the limit to carry them. Mode 2 runs without a model: rules, approved templates and checklists handle acknowledgements, evidence requests, status updates, routing and closure of cases that meet clear rules. Mode 3 is manual: trained people work deadline cases from a case view with a checklist.
2. **Triggers and decision rights.** Each mode has an entry rule, such as an error rate above 20% for 10 minutes across all providers, and a named person who may declare it and a rule for leaving it.
3. **No loosening.** Degraded modes never raise the authority of rules or people. Approval limits, screening ([Chapter 51](051-sanctions-queue-backed-up-in-surge.md)) and review stay as they are. If a step cannot be done safely, it waits.
4. **Independence tested.** Providers are chosen and tested for what they share. The common path is found and removed or monitored.
5. **Practised.** The modes, the checklists and the staff are exercised, including a full day in Mode 3 ([Chapter 58](058-recovery-drill-passed-on-paper.md)).

Worked example. Eight hours of full outage with 9,600 cases arriving. Suppose Mode 2 handles 55% completely, which is 5,280 cases. The other 4,320 need judgement. If 20% of them have deadlines within three business days, that is 864 cases. At 30 minutes each, they need 432 handler-hours, which is 54 people for eight hours. The remaining 3,456 wait, ordered by slack ([Chapter 47](047-fraud-spike-threatens-deadline.md)), and clear after recovery at the spare capacity of 3,000 a day in about 1.2 days. Provisional credits ([Chapter 47](047-fraud-spike-threatens-deadline.md)) cover the deadline cases that cannot be reached in time.

**Trade-offs.** Keeping a trained manual team and a rules mode has a standing cost, and it is rarely used. A rules mode is less capable than the models, so it handles the clear cases only.

**Residual risk.** The outage may last longer than the plan assumes, or it may reach the rules mode if both share a service. The plan lists the shared services of every mode.

**The leadership decision.** Approve the modes, their triggers and the person who declares them. Fund the trained manual team. Approve that a degraded mode never loosens a control.

## 56.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Write the mode definitions, triggers and decision rights | Operations with platform | Approved by the accountable executive |
| 2 | Map what each provider path shares | Platform with network | Common paths listed and monitored |
| 3 | Evaluate an alternate model for routine steps and confirm its limits | Evaluation | Passes quality and capacity tests |
| 4 | Build Mode 2 rules, templates and checklists with compliance sign-off | Compliance with platform | Approved list of Mode 2 actions |
| 5 | Build Mode 3 case view and checklists and train the team | Operations | Team passes a timed exercise |
| 6 | Write customer notices for each mode | Communications with compliance | Notices approved in advance |

## 56.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Mode switch | Time to move from Mode 0 to Mode 2 in a drill | At or under the plan |
| Mode 2 scope | Actions taken in Mode 2 outside the approved list | Zero |
| Deadline cases | Deadline-critical cases handled in Mode 3 within slack | 100% in the drill |
| Controls | Controls loosened in any mode | Zero |
| Independence | Shared paths without monitoring | Zero |

Sign-off evidence: the mode document, the shared path map, a full-day drill in Mode 3, the Mode 2 action list and the approved customer notices. After release, run the drill every year and after any change in providers.

## 56.6 Regulatory Lens

- **Australia (Cited).** An entity's business continuity testing must include scenarios tailored to material risks, including disruptions to material service providers and cases in which contingency arrangements are needed, and it must test the ability to meet tolerance levels in severe but plausible scenarios (Prudential Standard CPS 230). Checked 12 December 2026.
- **European Union (Cited, secondary).** The financial entity stays fully responsible for its obligations when it uses an information and communication technology provider, and it must assess concentration risk (Regulation (EU) 2022/2554, Articles 28 and 29). Checked 12 December 2026.
- **Singapore (Cited, secondary).** The Monetary Authority's guidelines on artificial intelligence risk are reported to say that using third-party models does not transfer accountability (see the Atlas). Checked 11 December 2026.
- **What this means for design.** A provider outage is a regulated scenario. The bank must show that it can keep important services inside tolerance without the provider.
- **What an examiner or auditor will ask for.** The mode document, the independence analysis, the drill results and the record of the last provider incident.

This section is orientation, not legal advice.

## 56.7 Leadership Directive

> **Directive: the bank knows in advance how it works without any model, and no degraded mode loosens a control.**
>
> **Owner:** Head of payments operations for the modes and the manual team; chief technology officer for independence.
>
> **Deliver:**
>
> 1. Within 7 days: mode definitions, triggers and the person who declares them.
> 2. Within one quarter: the shared path map, Mode 2 rules and Mode 3 checklists and team.
> 3. Every year: a full-day drill in Mode 3 and after any provider change.
>
> **Escalate immediately if:** all providers are degraded and no mode has been declared within the trigger time; Mode 2 is found acting outside its list; or a control is found loosened in a degraded mode.


---

[Previous: Chapter 55](055-region-failed-cases-in-flight.md) | [Contents](README.md) | [Next: Chapter 57](057-backlog-recovery-overwhelmed-processor.md)
