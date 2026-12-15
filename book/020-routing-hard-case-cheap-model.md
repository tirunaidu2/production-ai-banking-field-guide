# Chapter 20. Routing Sent a Hard Case to the Cheap Model

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C3 Model Gateway chooses which model handles a call, C2 Policy Decision Service sets authority, and C7 Decision Ledger records outcomes. [Chapter 19](019-vendor-updated-model-overnight.md) pinned model versions. This chapter decides how a case reaches a model tier, and it changes C3 routing and the evidence the router needs. It applies from Stage 1, and Part XII returns to the cost side.

## 20.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

To cut cost, the platform adds a router that sends simple cases to a small, cheap model and complex ones to a stronger model. The router asks the cheap model itself to rate how hard each case is. A multi-party scam claim with three linked payments reads as short and tidy, is rated easy, and goes to the small model, which closes it with a wrong classification. Weeks later, a review finds that a share of hard cases had been rated easy.

| Item | Detail |
| --- | --- |
| Symptom | Cases that needed the stronger model were handled by the cheaper one, with worse outcomes |
| Expected behavior | Case class, value and risk decide the minimum model tier, and the router cannot lower that floor |
| Observed behavior | A weak model graded its own difficulty and the router trusted the grade |
| Business exposure | Wrong decisions on complex and high-value cases; savings that are smaller than the cost of the errors |
| Urgency | Medium to high |
| Accountable executive | The head of platform engineering, with the head of payments operations |
| Components | C3, C2, C5, C7, E3 |

## 20.2 Diagnosis

Ask four questions.

1. **Signal.** What does the router use to decide: features of the case, a rule, or a model's opinion?
2. **Floor.** Is there a minimum tier by case class, value, region or regulatory clock?
3. **Outcome.** How do outcomes differ by tier within the same case class?
4. **Escape.** If the cheap tier is unsure or fails a check, does the case move up?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Self-graded difficulty | The router's score comes from the cheaper model | C3 router configuration |
| No tier floor by class | High-value or multi-party cases appear on the small tier | C7 outcomes by tier |
| Surface features misread | Short, tidy cases are rated easy regardless of linked items | Router features |
| No upgrade path | A failed validation closes the case on the same tier | E3 retry logic |
| Savings measured, errors not | Dashboards show cost per case and not cost per correct outcome | Reporting |

The last row explains why this recurs. Cost falls visibly, and errors arrive later and elsewhere.

## 20.3 Prescriptive Solution

**Containment.** Set a floor so that any case above a value limit, with linked parties or in a regulated class, uses the stronger tier. Review recent cases closed on the small tier in those classes.

**Durable fix.** Four parts.

1. **Floors from facts, not opinions.** C2 assigns a minimum tier from structured facts: case class, value, number of linked records, region, clock remaining, and customer vulnerability flags. The router can raise the tier. It can never lower it.
2. **Cascade on checks.** The small tier handles a case only when its output passes deterministic checks ([Chapter 22](022-schema-valid-wrong-value.md)). A failed check or a low-agreement result moves the case up a tier.
3. **Outcome by tier.** C7 records outcomes by tier and class. Sampling and evaluation compare tiers on the same classes.
4. **Cost per correct outcome.** The router is judged on the cost of correctly resolved cases, which includes rework and remediation, and not on cost per call.

Worked example. Suppose 15% of 12,000 daily cases are hard, which is 1,800. The router sends 20% of them, 360, to the small tier. If the small tier errs on 8% of hard cases and the stronger tier on 2%, that is 360 x 0.06, about 22 extra errors a day. Take illustrative units: a strong-tier case costs 5 units and a small-tier case 1 unit, so misrouting saves 360 x 4 = 1,440 units. If each error costs 150 units to find and fix, 22 errors cost about 3,240. The routing saved 1,440 and cost 3,240.

**Trade-offs.** Tier floors reduce the share of traffic on the cheap tier, so projected savings fall. Cascades add latency when a case moves up.

**Residual risk.** Structured facts can themselves be wrong or missing. A case with no reliable class defaults to the stronger tier, and sampling checks the defaults.

**The leadership decision.** Approve the floors by class and value. Approve the rule that routers can only raise a tier. Change the success measure for routing to cost per correct outcome.

## 20.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Set tier floors in C2 from case class, value, links and region | Platform with operations | Floors enforced in a test run |
| 2 | Remove model-graded difficulty as an input that can lower a tier | Platform | Router cannot lower a floor |
| 3 | Add a cascade based on deterministic checks | Platform | A seeded failed check moves a case up |
| 4 | Record tier and class on every decision | Platform | C7 reports outcomes by tier and class |
| 5 | Run a monthly tier comparison on matched samples | Operations with model risk | Report reviewed by the owner |
| 6 | Report cost per correct outcome | Finance with platform | Metric published |

## 20.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Floor compliance | Cases above floor criteria handled on a lower tier | Zero |
| Cascade | Seeded failed checks that moved up a tier | 100% |
| Tier comparison | Error rate difference by class, on samples sized by the rule of three | Within the limit the challenger sets |
| Default safety | Cases with no reliable class sent to the stronger tier | 100% |
| Metric | Cost per correct outcome reported by class | Monthly |

Sign-off evidence: the floor table, the router configuration, the tier comparison report and a seeded misroute test. After release, revisit floors every quarter.

## 20.6 Regulatory Lens

- **Classify by risk (Cited).** The UK model risk principles of May 2023 start with identifying models and classifying their risk (PRA SS1/23, Principle 1). The classification of an agent's task is a risk classification, so a router that assigns work by difficulty belongs inside that scheme. Checked 11 December 2026.
- **Materiality (Cited, secondary).** The MAS guidelines of 7 October 2026 are reported to set materiality by impact, complexity and reliance (see the Atlas). Value, linked parties and clock remaining are all measures of impact.
- **What this means for design.** The floors are a documented risk decision, and a router that overrides them is a control failure.
- **What an examiner or auditor will ask for.** The floor table, why each floor was chosen, and outcome data by tier.

This section is orientation, not legal advice.

## 20.7 Leadership Directive

> **Directive: a router may send a case up a tier and never down below its floor.**
>
> **Owner:** Head of platform engineering for the router; head of payments operations for the floors.
>
> **Deliver:**
>
> 1. Within 7 days: floors for high-value, linked-party and regulated cases, and a review of recent small-tier closures in those classes.
> 2. Within one release cycle: a check-based cascade and outcome reporting by tier.
> 3. Within one quarter: cost per correct outcome as the routing success measure.
>
> **Escalate immediately if:** a case above its floor is found closed on a lower tier; a router change lowered a floor; or cost per call is being reported as the only routing result.


---

[Previous: Chapter 19](019-vendor-updated-model-overnight.md) | [Contents](README.md) | [Next: Chapter 21](021-model-refuses-legitimate-sar-narrative.md)
