# Chapter 21. The Model Refuses a Legitimate Suspicious-Activity Narrative

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), the financial crime alert agent drafts a case summary and, where a person decides to file, a suspicious-activity narrative for review. E3 runs the model, C3 routes it, E9 collects the person's approval, S9 holds the archive, and K8 carries the filing clock. This chapter covers a model that declines to draft the narrative. It applies to the financial crime workflow from Stage 1.

## 21.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

An analyst asks the agent to draft a narrative describing a pattern of structured cash deposits that looks like money laundering. The model's built-in safety behavior reads the content as assistance with a crime and replies with a polite refusal. The harness treats any reply as a finished draft and stores the refusal text in the case file. A day passes before the analyst notices. The filing clock is still running.

| Item | Detail |
| --- | --- |
| Symptom | The model declined a legitimate compliance task and the platform treated the refusal as an answer |
| Expected behavior | Refusal on a regulated task is detected, routed to a person and measured, and the deadline is never at risk |
| Observed behavior | The refusal was stored as the draft |
| Business exposure | A late or missing report; analyst time lost; an unreliable tool in a regulated process |
| Urgency | High, because the clock keeps running |
| Accountable executive | The head of financial crime compliance, with the head of platform engineering |
| Components | E3, E4, C3, C5, E9, S9; contract K8 |

## 21.2 Diagnosis

Ask four questions.

1. **Detection.** Does the harness recognize a refusal, or does any text count as a draft?
2. **Frequency.** How often does the model decline this class of task, and for which content?
3. **Cause.** Is the refusal triggered by the content, the wording of the instructions or the way the task was framed?
4. **Consequence.** What happened to the case and its clock after the refusal?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| No refusal detection | Refusal text appears in case drafts | C6 outputs; case records |
| Instructions lack the professional context | The prompt does not state the task, the role and the regulatory purpose | C4 prompt text |
| Content triggers safety behavior | Refusals cluster on certain typologies or words | Refusal analysis by content |
| Model version change | Refusal rate shifted on a date ([Chapter 19](019-vendor-updated-model-overnight.md)) | Golden set results |
| No fallback path | A refusal ends the workflow | E2 workflow definition |

The fix is not to disable safety behavior or to look for ways around a model's limits. It is to treat refusal as a known outcome and to choose a model and a design that suit the task.

## 21.3 Prescriptive Solution

**Containment.** Route every narrative drafting task to a person who works from the structured case summary and a template. Check open cases for stored refusals, and confirm the filing deadline on each.

**Durable fix.** Five parts.

1. **Refusal as a typed outcome.** The harness classifies each model reply as a draft, a refusal or an error. A refusal never counts as a draft. It routes the case to a person with a message that names the task and the deadline.
2. **Structured first.** The facts of a narrative, such as dates, amounts, accounts and typologies observed, come from structured records. The model's job is limited to organizing them into text for review.
3. **Task framing in the approved prompt.** The prompt states the task, the role, the regulatory purpose and the review step, and it goes through the change process of [Chapter 18](018-prompt-edit-fixed-one-broke-forty.md).
4. **Evaluate refusal.** C5 holds a set of narrative tasks across typologies. Refusal rate is a gate for every model and prompt change, with a threshold agreed by the compliance owner.
5. **Template path.** A template that a person fills in is always available, so the filing never depends on a model.

Worked example. Assume 150 narrative drafts a day, and a refusal rate of 4%, so 6 refusals a day. If the harness stores them silently and nobody notices for two business days, 12 narratives have spent two thirds of a three-business-day clock before work starts, as in the Australian rule in [Chapter 4](004-which-clock-applies.md). With typed refusals, each of the 6 appears in the analyst's queue within minutes.

**Trade-offs.** A template path and typed refusals add build effort. Choosing a model for regulated drafting may mean a narrower set of vendors and a higher unit cost.

**Residual risk.** A model can also produce a confident, wrong narrative. Review by a person, as described in Part VI, is required for every filing.

**The leadership decision.** Approve the template path as a permanent control. Set the refusal rate that blocks a release. Confirm that a person approves every narrative before filing.

## 21.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Route drafting to people with the structured summary and template | Financial crime operations | Rule live |
| 2 | Classify replies as draft, refusal or error | Platform | A seeded refusal is not stored as a draft |
| 3 | Alert on refusal with the deadline shown | Platform | Analyst sees it in the queue |
| 4 | Build narrative evaluation across typologies and add refusal rate as a gate | Financial crime with platform | Suite runs on every change |
| 5 | Move facts into structured fields feeding the narrative | Platform | Narrative facts match the record in tests |
| 6 | Maintain the template path | Financial crime operations | Template used in a drill |

## 21.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Refusal handling | Refusals stored as drafts | Zero |
| Time to person | Refusals reaching a queue with the deadline shown | 100%, within minutes |
| Evaluation | Refusal rate on the narrative suite | Under the threshold the compliance owner sets |
| Deadline | Narratives where the filing clock was lost to a refusal | Zero |
| Template drill | Narratives completed from a template in a drill | Yes |

Sign-off evidence: the narrative suite results with refusal rate, the seeded refusal test, the template drill record and the queue alert. After release, review the refusal log every week.

## 21.6 Regulatory Lens

- **Reports must be prompt (Cited).** The FATF standard asks for suspicions to be reported promptly to the financial intelligence unit, including attempted transactions (Financial Action Task Force, n.d., Recommendation 20). Checked 11 December 2026.
- **Tight clocks (Cited).** The Australian regulator sets three business days after the suspicion is formed, and 24 hours where it relates to terrorism financing (AUSTRAC, n.d.). Checked 11 December 2026.
- **Handling the content (Cited).** In the UK regulated sector, disclosing that a report has been made, or that an investigation is contemplated or under way, can be an offence if likely to prejudice it (Proceeds of Crime Act 2002, section 333A). Narrative drafts and refusal messages must stay inside the financial crime workflow.
- **What this means for design.** A model that declines is a normal event, and the platform must be able to meet the clock without it.
- **What an examiner or auditor will ask for.** The filing timeline for a sample, how model failures were handled, and who approved each narrative.

This section is orientation, not legal advice. Confirm local reporting duties with counsel.

## 21.7 Leadership Directive

> **Directive: no regulatory filing depends on a model's willingness to draft it.**
>
> **Owner:** Head of financial crime compliance for the filing process; head of platform engineering for refusal handling.
>
> **Deliver:**
>
> 1. Within 24 hours: narrative drafting routed to people with a template, and open cases checked for stored refusals.
> 2. Within one release cycle: typed refusals, queue alerts and a refusal gate in evaluation.
> 3. Within one quarter: structured fact feeds and a quarterly template drill.
>
> **Escalate immediately if:** a refusal is found stored as a draft; a filing clock is at risk because of a model failure; or refusal content reaches a customer-facing channel.


---

[Previous: Chapter 20](020-routing-hard-case-cheap-model.md) | [Contents](README.md) | [Next: Chapter 22](022-schema-valid-wrong-value.md)
