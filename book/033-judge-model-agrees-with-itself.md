# Chapter 33. The Judge Model Agrees with Itself

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C5 Evaluation Service needs to grade free-text outputs, such as case summaries and customer notices, at a volume no team of reviewers can match. A common answer is a second model that grades the first. This chapter sets out when that is safe. It applies from Stage 1 and changes C5 and the sampling plan of [Chapter 32](032-cannot-tell-whether-agent-is-better.md).

## 33.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The team uses a model from the same family as the agent to grade 5,000 case summaries each week. The judge scores 97% as acceptable. A review by compliance staff of 200 of those summaries finds that 12% omit a required fact. The judge favored long, confident, well-structured text and never checked the facts against the case record. The weekly score had risen for two months while real quality had not.

| Item | Detail |
| --- | --- |
| Symptom | An automated grader reported high and rising quality that human review did not confirm |
| Expected behavior | A grader is itself validated against human labels, and its blind spots are known and covered |
| Observed behavior | An unvalidated judge from the same family graded the agent |
| Business exposure | False assurance to management and regulators; defects released on the strength of a score |
| Urgency | Medium to high |
| Accountable executive | The head of model risk |
| Components | C5, C6, C7; contracts K2, K3 |

## 33.2 Diagnosis

Ask four questions.

1. **Agreement.** How often does the judge agree with trained human reviewers, and on which kinds of case?
2. **Independence.** Is the judge from the same family, built on the same data or prompted with the same instructions as the agent?
3. **Bias.** Does the judge prefer longer text, a certain style, or the first of two options shown?
4. **Checks.** Can any part of the grading be done by deterministic comparison with the record?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Judge never validated | No human-labeled set for the judge | C5 configuration |
| Same-family preference | Judge scores its own family higher than others on the same human rating | Cross-model test |
| Style bias | Score rises with length with no change in facts | Score against length |
| Position bias | Verdict changes when two options swap order | Swap test |
| Facts not checked against the record | Judge never sees K1 or K2 | Judge inputs |

A judge can be useful and still need constraints. The question is how much to trust it and for what.

## 33.3 Prescriptive Solution

**Containment.** Stop using the judge score as a release gate. Keep it as a trend signal until it is validated.

**Durable fix.** Five parts.

1. **Deterministic first.** Facts, amounts, dates, citations and required statements are checked by code against the case record (K1, K2). The judge handles what code cannot, such as clarity or tone.
2. **Validate the judge.** C5 holds a set of cases labeled by trained people. The judge is run on it, and agreement, sensitivity to seeded defects and bias tests are published with ranges.
3. **Use a different family.** The judge differs from the agent in family and prompt, and its identity is pinned ([Chapter 19](019-vendor-updated-model-overnight.md)).
4. **Calibrate with humans.** A rolling sample of judged items goes to human reviewers every week. The judge's score is adjusted for its measured sensitivity.
5. **Report corrected figures.** The dashboard shows the judge's raw figure and the corrected estimate with a range.

Worked example. Seed 100 known-bad summaries among the judge's inputs. If it flags 70, its sensitivity is 70%. If the raw defect rate it reports is 2%, and it has no false positives, the corrected estimate is about 2 / 0.7, roughly 2.9%. If human agreement is measured on 500 labeled cases and the judge agrees on 90%, the standard error is the square root of 0.9 x 0.1 / 500, about 1.3 points, so the 95% range is about plus or minus 2.6 points. A report that states 97% acceptable with no such figures is not evidence.

**Trade-offs.** Human labeling is expensive, and a different-family judge may cost more. Deterministic checks need a clean case record.

**Residual risk.** A validated judge can still fail on cases unlike its validation set. Rolling human calibration is the continuing defense.

**The leadership decision.** Decide which release gates may use a judge, and which may not. Approve the weekly human calibration budget.

## 33.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Remove the judge score from release gates | Model risk | Gates use validated measures only |
| 2 | Move fact checks to code against K1 and K2 | Platform | Fact checks run without a model |
| 3 | Build the human-labeled set and seeded defects | Compliance with operations | Set approved by the owner |
| 4 | Validate the judge with bias and swap tests | Model risk | Results published with ranges |
| 5 | Move to a different-family judge, pinned | Platform | Judge identity recorded |
| 6 | Run weekly human calibration and report corrected figures | Model risk | Dashboard shows both figures |

## 33.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Deterministic coverage | Checkable facts verified by code | 100% |
| Judge validation | Agreement and sensitivity measured with ranges | Above the limits the owner sets |
| Independence | Judge in a different family from the agent | Yes |
| Bias tests | Order and length effects measured | Within the agreed limit |
| Calibration | Weeks with a human sample reviewed | Every week |

Sign-off evidence: the labeled set, the seeded defect results, the bias test report and the latest calibration. After release, revalidate the judge on any change to the judge or the agent.

## 33.6 Regulatory Lens

- **Challenge must be effective (Cited).** The UK model risk principles cover independent model validation as a principle in its own right (PRA SS1/23, Principle 4). An evaluation tool built on a model is itself a model that needs validation. Checked 11 December 2026.
- **What this means for design.** A score that cannot be traced to validated measures will not carry weight with a validator, and should not carry weight with management either.
- **What an examiner or auditor will ask for.** How the grader was validated, how its error is measured and who reviewed samples.

This section is orientation, not legal advice.

## 33.7 Leadership Directive

> **Directive: no model grades another model's work without being validated against human judgment first.**
>
> **Owner:** Head of model risk.
>
> **Deliver:**
>
> 1. Within 7 days: the judge score removed from release gates.
> 2. Within one quarter: deterministic checks, a validated and independent judge and weekly calibration.
> 3. Before any new judged metric: its validation result recorded.
>
> **Escalate immediately if:** a release is found approved on an unvalidated judge score; human review disagrees with the judge beyond the agreed limit; or the judge and the agent are found to share a family.


---

[Previous: Chapter 32](032-cannot-tell-whether-agent-is-better.md) | [Contents](README.md) | [Next: Chapter 34](034-reviewers-approve-without-reading.md)
