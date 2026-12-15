# Chapter 61. The Post-Mortem Blamed the Model

> **Context in brief.** After an incident, the bank writes a post-mortem, and regulators in some countries ask for a root cause analysis ([Chapter 62](062-four-regulators-four-clocks.md)). With agents, there is a pull towards one explanation: the model made a mistake. This chapter covers how to find causes that the bank can fix. It applies from Stage 1 and changes the incident procedures, C5 Evaluation Service, C4 and the action tracking that follows every incident.

## 61.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

After the incident of [Chapter 60](060-nobody-could-declare-ai-incident.md), the post-mortem concludes: "The model hallucinated a policy that does not exist." The action is to switch to a newer model. Three months later, a similar incident happens with the new model. A closer reading of the first incident would have shown that the prompt change was never run through the evaluation set, that the output check did not compare the cited policy to the policy store, that the approval threshold allowed the refusal to go out with no review, and that the early alert on refusal rates was set to a limit that was never reached. The model was one link in a chain of four missed controls.

| Item | Detail |
| --- | --- |
| Symptom | A post-mortem that stops at "the model was wrong" and produces an action that does not remove the cause |
| Expected behavior | The analysis finds every control that failed or was missing, assigns owners and dates, and checks that the fix works |
| Observed behavior | A single cause, no counterfactual analysis and an action with no measure |
| Business exposure | Repeat incidents; regulators who see an unfixed cause; weak regulatory reports; blame that discourages reporting |
| Urgency | Medium to high |
| Accountable executive | The chief risk officer, with the head of platform engineering |
| Components | C4, C5, C6, C7, C2, E9 |

## 61.2 Diagnosis

Ask four questions.

1. **Chain.** Which controls should have prevented or caught this, and which did not work or did not exist?
2. **Counterfactual.** For each action in the report, would it have stopped this incident?
3. **Ownership.** Does each action have an owner, a date and a measure?
4. **Pattern.** Do other incidents share a cause that no single report could see?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Model blamed as the root | Report ends at model behavior | Post-mortem document |
| No counterfactual test | Actions not linked to a control that would have stopped it | Action list |
| Culture of blame | People avoid reporting near misses | Incident volume and survey |
| Actions without measures | No way to tell if a fix worked | Action tracker |
| Reports reviewed in isolation | Same cause across several incidents | Incident database |

A model that produces a wrong answer is a hazard that the bank accepted when it chose to use one. The cause of an incident is the set of controls that should have contained the hazard and did not.

## 61.3 Prescriptive Solution

**Containment.** For any open post-mortem, add a section that lists each control that should have acted, and what it did. Hold any action that only changes the model until the control chain has been analysed.

**Durable fix.** Five parts.

1. **A fixed method.** The analysis follows a template: timeline, impact, detection, the controls that applied, contributing factors by category (evidence, policy, prompt or configuration, model, tools, data, people, process, monitoring) and the controls that were missing.
2. **No terminal causes.** "Model error", "human error" and "bad luck" cannot be the end of the analysis. The question continues to what the bank controls, such as the check that should have caught it.
3. **The counterfactual rule.** Each action must name the incident step it would have stopped, and the check that shows it works. An action that fails the test is rewritten.
4. **Owners, dates and proof.** Each action has an owner, a date and a measure, and the measure is checked after the date, in a follow-up review.
5. **Blameless but accountable.** People are not blamed for reporting or for honest mistakes. Controls that failed have owners who explain what will change. A quarterly review across incidents looks for shared causes.

Worked example. Assume the bank has 12 incidents a year and that, when the action is only "change the model", 40% recur within a year, while 10% recur when the control chain is repaired. These rates are assumptions for the example. Expected repeats are then 4.8 against 1.2 a year. Each repeat costs hours of declaration, notification and remediation, and counts against the bank's record with regulators, so three and a half avoided repeats a year is the benefit of a better method.

**Trade-offs.** A thorough analysis takes days and the time of senior people. It is scaled to severity: a short template for minor events, and an independent review for severe ones.

**Residual risk.** Some causes cannot be known, because the model's internal behavior is not visible. The report then says so, and it focuses on the controls that would contain any similar behavior.

**The leadership decision.** Approve the method and its use for every declared incident. Require that the counterfactual rule is checked by someone who did not write the report for severe incidents.

## 61.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Add the control chain section to open post-mortems | Risk | Open reports updated |
| 2 | Write the template and the categories | Risk with platform | Template approved |
| 3 | Add the counterfactual check to action approval | Risk | Actions without a stopped step are returned |
| 4 | Build the action tracker with owners, dates and measures | Operations | Tracker live |
| 5 | Schedule follow-up reviews to check measures | Risk | Reviews on the calendar |
| 6 | Hold a quarterly review across incidents | Risk with platform | Shared causes reported |

## 61.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Method | Post-mortems that use the template | 100% |
| Counterfactual | Actions that name the step they would have stopped | 100% |
| Ownership | Actions with owner, date and measure | 100% |
| Follow-up | Actions with a measure checked after the date | 100% |
| Terminal causes | Reports ending at model or human error | Zero |

Sign-off evidence: the template, a review of the last ten post-mortems against it, the tracker and the quarterly cross-incident report. After release, sample post-mortems each quarter for quality.

## 61.6 Regulatory Lens

- **Singapore (Cited, secondary).** The Monetary Authority's technology risk notices ask for a root cause and impact analysis report within 14 days of discovering a relevant incident, covering the root cause, the impact and the remedial measures (see the notice that applies to the institution; the wording appears in the notices for several licensee types). Checked 12 December 2026.
- **European Union (Cited, secondary).** The reporting standard for major incidents under the Digital Operational Resilience Act asks for a final report after the incident, to be sent within a month (Regulation (EU) 2022/2554 and the reporting standard). Confirm the final text. Checked 12 December 2026.
- **What this means for design.** A regulator reading a root cause report will look for causes within the bank's control. "The model erred" will not satisfy a reader who asks what the bank did to contain it.
- **What an examiner or auditor will ask for.** The post-mortems, the action tracker with evidence of closure and the cross-incident review.

This section is orientation, not legal advice.

## 61.7 Leadership Directive

> **Directive: no post-mortem ends at the model, and every action names the incident step it would have stopped.**
>
> **Owner:** Chief risk officer for the method and the reviews; head of platform engineering for platform actions.
>
> **Deliver:**
>
> 1. Within 7 days: the control chain section added to every open post-mortem.
> 2. Within one release cycle: the template, the counterfactual check and the tracker.
> 3. Every quarter: a cross-incident review and a quality sample of reports.
>
> **Escalate immediately if:** a severe incident is closed with an action that only changes the model; an action is found past its date with no measure; or the same cause is found in two incidents.


---

[Previous: Chapter 60](060-nobody-could-declare-ai-incident.md) | [Contents](README.md) | [Next: Chapter 62](062-four-regulators-four-clocks.md)
