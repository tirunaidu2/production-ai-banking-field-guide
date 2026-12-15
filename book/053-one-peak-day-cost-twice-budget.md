# Chapter 53. One Peak Day Cost Twice Its Budget

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), every agent step costs tokens, and tokens cost money. A case takes nine steps (A5), so cost per case is predictable until something changes the number of steps. Chapters 49 and 50 limited tokens by minute and by line. This chapter limits them by case and by day, and it treats cost as a control that must never become a reason to miss a deadline. It applies from Stage 1 and changes C3, C6, E2 and E3.

## 53.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A fraud event brings a new kind of evidence, a bulk export from a merchant in an unusual layout. The agent cannot parse it. Instead of stopping, it reads the file again, rewrites its plan and calls the parsing tool with small variations, over and over, until a step limit that nobody set is reached by the model's own context. About one case in eight loops this way. On the day of the surge, the model bill is double the allowance the budget owner had set, and the finance team learns of it from the provider's invoice, weeks later.

| Item | Detail |
| --- | --- |
| Symptom | Spend far above plan on a peak day, driven by a few cases that used many steps, found late |
| Expected behavior | Each case has a step and cost ceiling, loops are detected and stopped, and spend is visible within the hour |
| Observed behavior | No per-case ceiling, no loop detection, spend seen only on the invoice |
| Business exposure | Budget overrun; pressure to cut controls to save money; waste that scales with the surge |
| Urgency | Medium to high |
| Accountable executive | The head of platform engineering, with the finance owner of the budget |
| Components | C3, C6, E2, E3, E4; contracts K1, K5 |

## 53.2 Diagnosis

Ask four questions.

1. **Spread.** Which cases account for most of the cost, and how many steps did they take?
2. **Pattern.** Did the extra steps repeat the same tool call or the same reading?
3. **Ceiling.** Does any rule stop a case at a number of steps, tokens or money?
4. **Sight.** How soon can anyone see spend by hour, by line and by case type?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| No step ceiling | A tail of cases with very many steps | C6 steps per case |
| Loop on a failing tool | Repeated calls with small changes | E4 traces |
| New input the agent cannot handle | Looping starts with one source or format | E1 and E6 logs |
| Cost not measured per case | Spend known only in total | C6 and provider invoice |
| Budget set without a surge case | The allowance is below the cost of the planned surge | Finance model |

A few cases that use many steps can cost more than all the others. The average hides them, so the tail has to be measured and limited.

## 53.3 Prescriptive Solution

**Containment.** Set an emergency ceiling of 12 steps a case. Route cases that reach it to a structured fallback and, if that fails, to a person, in order of slack ([Chapter 47](047-fraud-spike-threatens-deadline.md)). Fix or block the input format that caused the loop.

**Durable fix.** Five parts.

1. **Ceilings per case.** Each case type has limits on steps, tokens and money, set in C4 and enforced in E4. A case that reaches a limit stops and is handed over with its state.
2. **Loop detection.** E4 stops a case that repeats the same tool call, or the same plan, a set number of times, long before the ceiling.
3. **Spend in the hour.** C6 reports cost per case, per case type and per line, by hour, against an allowance that includes the planned surge.
4. **Throttle in a set order.** At 80% and 100% of the allowance, the platform first defers low-urgency lanes, then trims optional context and uses a smaller model class where evaluation allows ([Chapter 49](049-token-limits-cap-throughput.md)). It never stops work that has a regulatory deadline. Only a named executive can change that.
5. **Budget the surge.** The budget includes the surge case of [Chapter 47](047-fraud-spike-threatens-deadline.md), and finance and platform review forecast against actual every month.

Worked example. Use illustrative prices of 3 per million input tokens and 15 per million output tokens, not any provider's. A step with 5,000 input and 1,000 output tokens costs 0.015 plus 0.015, which is 0.03, so a nine-step case costs 0.27. Normal volume of 12,000 cases is 3,240 a day. The planned surge of 36,000 cases at nine steps is 324,000 steps, which is 9,720, and the allowance is set at 10,800. Now 12% of surge cases loop to 100 steps. Average steps are 0.12 times 100 plus 0.88 times 9, which is 19.92, so the day is 717,120 steps and costs about 21,500, twice the allowance. With a ceiling of 12 steps, the average is 9.36, the day is 336,960 steps and costs about 10,100, inside the allowance. The 4,320 cases that reach the ceiling go to the fallback and the review lane.

**Trade-offs.** A ceiling can stop a hard case that was close to an answer. Setting ceilings by case type from observed distributions, and sending stopped cases to a person with their state, limits that cost. Throttling saves money by delaying low-urgency work.

**Residual risk.** A cost spike can come from price or prompt changes as well as loops. Monthly review and the hourly view catch both.

**The leadership decision.** Approve per-case ceilings, the throttle order and the rule that deadline work is never throttled for cost without a named executive's decision. Set an allowance that includes the surge.

## 53.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Set an emergency step ceiling and block the failing input | Platform | Loop cases stop at the ceiling |
| 2 | Record steps, tokens and cost per case | Platform | C6 shows the tail of the distribution |
| 3 | Set ceilings by case type from observed data | Platform with operations | Ceilings approved and enforced |
| 4 | Build loop detection | Platform | Seeded loops stop in a test |
| 5 | Build the hourly spend view and alerts at 50, 80 and 100% | Platform with finance | Alerts reach the owner within the hour |
| 6 | Build the throttle order and test it | Platform with compliance | Deadline work unaffected in a throttle test |

## 53.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Ceilings | Cases that exceed their ceiling | Zero |
| Loops | Seeded loops stopped before the ceiling | 100% |
| Visibility | Time from spend to alert | Within the hour |
| Throttle | Deadline cases delayed by a cost throttle | Zero |
| Forecast | Gap between forecast and actual spend in a surge replay | Within the agreed margin |

Sign-off evidence: the ceiling design, loop test results, a surge replay with cost, the alert records and the throttle test. After release, review forecast and actual spend every month.

## 53.6 Regulatory Lens

- **No rule sets a model budget.** The bank decides what to spend. A regulator's concern is whether cost control weakens a control or a deadline.
- **Critical operations (Cited).** In Australia, an entity must keep critical operations within tolerance levels through disruptions (Prudential Standard CPS 230), and a throttle that delays a deadline-bound process would test that. Checked 11 December 2026.
- **Deadlines and sanctions controls still apply (Cited).** The rules in Chapters 47, 51 and 52 do not give way to a budget.
- **What this means for design.** Cost controls reduce waste and delay the work that can wait. They do not remove controls or deadline work.
- **What an examiner or auditor will ask for.** The throttle order, the record that no deadline work was throttled for cost and the ceiling settings.

This section is orientation, not legal advice.

## 53.7 Leadership Directive

> **Directive: every case has a ceiling, spend is visible within the hour, and cost is never a reason to miss a deadline or skip a control.**
>
> **Owner:** Head of platform engineering for ceilings and loop detection; the finance owner for the allowance and forecast.
>
> **Deliver:**
>
> 1. Within 24 hours: an emergency step ceiling and the failing input blocked.
> 2. Within one release cycle: per-case metrics, loop detection and the hourly spend view.
> 3. Within one quarter: ceilings by case type, the tested throttle order and a surge-inclusive budget.
>
> **Escalate immediately if:** a case is found past its ceiling; spend reaches 100% of the allowance before the day ends; or a deadline case is found delayed by a cost throttle.


---

[Previous: Chapter 52](052-deadline-clock-ignored-holiday.md) | [Contents](README.md) | [Next: Chapter 54](054-slow-dependency-took-down-everything.md)
