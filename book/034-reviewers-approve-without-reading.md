# Chapter 34. Reviewers Approve Without Reading

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), E9 Approval Service puts a person between an agent's proposal and a committing action. At 18% of cases (A3) and a capacity of 9,600 approvals a day (A4), approval is the main human control. [Chapter 29](029-approval-arrived-after-case-changed.md) made each approval cover an exact proposal. This chapter measures whether the person actually reviewed it. It applies from Stage 1 and changes E9 and C5.

## 34.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

After two months of an agent that is usually right, the approval queue shows a 99.7% approval rate and a median review time of six seconds. A quality audit plants a handful of wrong proposals in the stream. Most are approved. The reviewers are not careless people. They are working through a queue of many correct proposals, with a screen that makes the right answer look the same as the wrong one.

| Item | Detail |
| --- | --- |
| Symptom | The human control approves nearly everything, quickly, and misses planted errors |
| Expected behavior | The control catches a known share of defects, and the platform measures that share continuously |
| Observed behavior | Approval became a click, and nothing measured whether it was working |
| Business exposure | A control that exists on paper and not in practice; defects committed with an approval on record |
| Urgency | High |
| Accountable executive | The head of payments operations, with the head of model risk |
| Components | E9, C5, C7; contract K6 |

## 34.2 Diagnosis

Ask four questions.

1. **Detection.** What share of known-bad proposals do reviewers reject?
2. **Effort.** How long does a review take, and how does it vary by reviewer, hour and queue length?
3. **Display.** Does the screen show the evidence that distinguishes a good proposal from a bad one?
4. **Load.** Is the queue sized so that careful review is possible?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Automation complacency | Approval rate and speed rise as the agent improves | E9 statistics over time |
| Evidence not on screen | Reviewer must open other tools to check | E9 interface |
| Queue too long | Review time falls as queue length rises | E9 queue and time data |
| No consequence for a miss | Missed defects are never traced back to the approval | Incident history |
| Reviewer role unclear | People do not know what they are accountable for | Procedures |

The more accurate the agent becomes, the harder the job gets, because errors are rarer and the reviewer's attention drifts.

## 34.3 Prescriptive Solution

**Containment.** For high-value and high-risk classes, require a second reviewer or a written reason. Reduce queue length per reviewer where review time has collapsed.

**Durable fix.** Five parts.

1. **Seeded checks.** A small share of proposals, around 1% to 2%, are known-bad cases inserted by the quality team, indistinguishable to the reviewer. Each reviewer's catch rate is measured and fed back.
2. **Evidence on the screen.** The review view shows the facts that decide the case and highlights what the agent relied on, what it did not use and what changed since the proposal.
3. **Effort signals.** Time on case, fields opened and reasons recorded are measured. Very fast reviews on complex cases are sampled.
4. **Reasoned approvals for key fields.** For defined fields, such as amount and class, the reviewer confirms the value, and does not click one approve button.
5. **Workload design.** Queue size, breaks and rotation are set so careful review is feasible, and capacity planning uses review time that includes real reading.

Worked example. With 2,160 approvals a day (12,000 x 18%), seeding 2% adds about 43 known-bad proposals a day across the reviewers. To estimate one group's catch rate to within plus or minus 10 points at 95% confidence when the true rate is near 50%, about 100 seeded cases are needed, which takes two or three days of seeding for the whole team, and longer per individual. If the measured catch rate is 40%, then 60% of defects in the stream pass the control, and the platform should not describe approval as a safeguard against them.

**Trade-offs.** Seeding needs care and honest communication with reviewers, and the work belongs to quality and not to discipline. Richer screens cost design effort, and slower reviews reduce throughput.

**Residual risk.** Perfect attention cannot be asked for. The platform should use human review where people add value and use deterministic checks where they do not.

**The leadership decision.** Set the catch rate the approval control must meet, by action type. Decide what happens when it does not.

## 34.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Add second review or reasons for high-risk classes | Payments operations | Rule live |
| 2 | Build the seeded case library and insertion process | Quality team with platform | Seeded cases appear without markers |
| 3 | Redesign the review view to show decisive evidence | Operations with design | Usability test passed |
| 4 | Capture effort signals and sample fast reviews | Platform | Dashboard live |
| 5 | Require confirmation of key fields | Platform | Single-click approval removed for those fields |
| 6 | Set workload limits and rotation | Operations | Limits in the rota |

## 34.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Catch rate | Seeded defects rejected, by action type, with a range | At or above the target the owner sets |
| Review effort | Reviews faster than the agreed floor on complex cases | Sampled and explained |
| Evidence display | Decisive facts visible without leaving the view | Yes |
| Key field confirmation | Approvals with confirmed key fields | 100% |
| Workload | Reviewers over the queue limit | Zero |

Sign-off evidence: the seeded library, the catch rate report with ranges, the usability result and the workload limits. After release, report catch rate every month.

## 34.6 Regulatory Lens

- **Oversight is judged by effect (Cited, secondary).** The MAS guidelines of 7 October 2026 are reported to apply oversight by materiality to all AI, including agents (see the Atlas). Read the primary text for what evidence of oversight is expected.
- **Human decision rights (Cited, secondary).** South Africa's POPIA section 71 is reported to bar decisions with legal or substantial effects that rest solely on automated processing, subject to exceptions, and to require a chance to make representations (see the Atlas). A person who approves without reading is a weak answer to that duty.
- **What this means for design.** A human control counts when it demonstrably catches defects. The platform should measure that and not assume it.
- **What an examiner or auditor will ask for.** The catch rate, review times and how the control was tested.

This section is orientation, not legal advice.

## 34.7 Leadership Directive

> **Directive: a human approval counts as a control only when its catch rate is measured and meets its target.**
>
> **Owner:** Head of payments operations for review practice; head of model risk for measurement.
>
> **Deliver:**
>
> 1. Within 7 days: second review or written reasons for high-risk classes.
> 2. Within one quarter: seeded checks, a redesigned review view and effort signals.
> 3. Every month: the catch rate reported to the control owner.
>
> **Escalate immediately if:** a seeded defect is approved in a high-risk class; the catch rate falls below target; or review times collapse on complex cases.


---

[Previous: Chapter 33](033-judge-model-agrees-with-itself.md) | [Contents](README.md) | [Next: Chapter 35](035-confident-wrong-regulated-disclosure.md)
