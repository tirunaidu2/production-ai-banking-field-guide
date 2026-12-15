# Chapter 23. The Fallback Model Wrote a Different Customer Notice

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C3 Model Gateway can fall back to a second model when the first is slow or unavailable, and E10 Customer Communications sends notices through S7. [Chapter 19](019-vendor-updated-model-overnight.md) pinned versions, and Part IX covers the case where every provider fails. This chapter covers the ordinary case: one path fails over to another and the customer sees the difference. It applies from Stage 1 and changes C3, E10 and C5.

## 23.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

During a brief outage of the primary model, 2% of cases are handled by a fallback model that was configured months ago and never retested. It drafts the outcome notice in its own words. The notice leaves out the customer's right to ask for a review, and in one case it states a refund timing that the bank does not promise. Nobody was watching the fallback path because it is rarely used.

| Item | Detail |
| --- | --- |
| Symptom | Behavior and wording changed when the platform switched to a backup model |
| Expected behavior | The fallback path meets the same standards as the primary, or it does less and sends more to people |
| Observed behavior | An untested model drafted regulated customer wording |
| Business exposure | Non-compliant notices; promises the bank cannot keep; inconsistent treatment between customers |
| Urgency | High during any failover |
| Accountable executive | The head of platform engineering, with the head of compliance |
| Components | C3, E10, C5, C6, S7; contracts K3, K1 |

## 23.2 Diagnosis

Ask four questions.

1. **Path.** Which model handled each case during the incident, and how many cases?
2. **Parity.** When was the fallback last tested on the regulated tasks it can receive?
3. **Wording.** Who or what writes the text of a customer notice, and is it approved?
4. **Visibility.** Do traces and the decision record show that a fallback was used?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Fallback never retested | The last evaluation of the fallback is old or missing | C5 history |
| Free-text notices | The model composes regulated wording | E10 templates |
| Same authority on both paths | The fallback holds the same powers as the primary | C2 policy by model |
| Path not recorded | Traces lack the model used | C6 spans |
| No degraded mode | The platform has no reduced-authority state for a backup | C3 configuration |

A fallback is a different model with a different behavior. Treating it as the same thing is the root of the problem.

## 23.3 Prescriptive Solution

**Containment.** Disable the fallback for customer-facing wording. Identify cases handled on the fallback during the incident and send corrected notices where the review finds a defect.

**Durable fix.** Five parts.

1. **Approved wording, not generated wording.** Regulated notices are built from approved templates with named variables such as amounts, dates and deadlines filled from records. The model selects a template and does not write the legal text.
2. **Parity gate.** The fallback runs the same regression suite and golden set as the primary (Chapters 18 and 19). A model that does not pass is not allowed on that task.
3. **Reduced authority in degraded mode.** On the fallback, C2 narrows what the agent may do: lower value limits, more cases to people, and no committing action in classes where the fallback has not passed.
4. **Visible path.** Every decision records the model and the path. Dashboards show the share handled by fallback and its outcomes.
5. **Failover drills.** The platform switches to the fallback on a schedule in a test environment, and the results are reviewed.

Worked example. If 2% of 12,000 daily cases use the fallback, that is 240 cases. If the free-text notice has a defect rate of 3% on that path, about 7 customers a day receive a defective notice. With approved templates, the wording defect rate falls to the template's own rate, which is reviewed once and then applies equally on both paths. With reduced authority, the fallback also commits fewer money actions, so a failover cannot multiply the cost of a defect.

**Trade-offs.** Templates are less flexible and need legal review each time wording changes. A degraded mode sends more work to people during an outage, which can strain capacity (Part VIII).

**Residual risk.** A fallback can still misclassify a case. Reduced authority and sampling limit the effect.

**The leadership decision.** Approve the rule that regulated wording comes from templates. Decide what the agent may and may not do on the fallback. Fund the parity tests and the drills.

## 23.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Disable fallback wording and find affected cases | Platform with compliance | List reviewed, corrections sent |
| 2 | Build the approved template library with variables from records | Compliance with platform | Each notice type has an approved template |
| 3 | Run the regression suite and golden set on the fallback | Platform | Pass or restricted by task |
| 4 | Define degraded authority in C2 | Platform with risk | Policy tested for the fallback path |
| 5 | Record the model and path on every decision | Platform | Traces and C7 show the path |
| 6 | Schedule failover drills | Platform | Drill report reviewed each quarter |

## 23.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Template use | Regulated notices built from approved templates | 100% |
| Parity | Fallback results on the suite compared with the primary | Within the limit the challenger sets, or the task is excluded |
| Authority | Committing actions on the fallback outside its allowed set | Zero |
| Visibility | Decisions with a recorded model and path | 100% |
| Drills | Failover drills completed on schedule | Every quarter |

Sign-off evidence: the template library with legal approval, the fallback test results, the degraded authority policy and the latest drill report. After release, review the share of traffic on the fallback every month.

## 23.6 Regulatory Lens

- **The notice has content and timing duties (Cited).** Under US Regulation E, the institution must report the results of its investigation to the consumer within three business days after completing it, and must correct a confirmed error within one business day after determining it (12 CFR 1005.11). Checked 11 December 2026.
- **Vendor models are in scope (Cited).** The UK model risk principles apply to externally developed and vendor models (PRA SS1/23). A fallback model is a model in scope. Checked 11 December 2026.
- **What this means for design.** A notice is a regulated output, so its wording and timing cannot depend on which model happened to be available.
- **What an examiner or auditor will ask for.** The templates, who approved them, and proof that a failover did not change what customers were told.

This section is orientation, not legal advice. Confirm notice content with counsel for each region.

## 23.7 Leadership Directive

> **Directive: a fallback model meets the same standard as the primary, or it does less.**
>
> **Owner:** Head of platform engineering for failover; head of compliance for notice wording.
>
> **Deliver:**
>
> 1. Within 24 hours: fallback wording disabled and affected cases reviewed.
> 2. Within one release cycle: approved templates, parity tests and degraded authority.
> 3. Within one quarter: recorded paths and the first failover drill.
>
> **Escalate immediately if:** a customer notice is found with unapproved wording; a fallback committed an action outside its allowed set; or a failover is found with no record of the path.


---

[Previous: Chapter 22](022-schema-valid-wrong-value.md) | [Contents](README.md) | [Next: Chapter 24](024-timeout-after-payment-posted.md)
