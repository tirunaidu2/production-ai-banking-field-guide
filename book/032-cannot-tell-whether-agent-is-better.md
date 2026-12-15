# Chapter 32. We Cannot Tell Whether the New Agent Is Better

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C5 Evaluation Service compares agent versions before release ([Chapter 18](018-prompt-edit-fixed-one-broke-forty.md)) and after ([Chapter 19](019-vendor-updated-model-overnight.md)). [Chapter 3](003-model-risk-agents-out-of-scope.md) sized samples for validation. This chapter covers the comparison itself: how many cases it takes to say that one version is better than another, and how to avoid claiming a win that is noise. It applies from Stage 1 and changes how C5 reports results.

## 32.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The team builds a new version of the dispute agent and tests both versions on 200 cases. The old version is right on 185 and the new one on 188. The team reports an improvement from 92.5% to 94.0% and asks for approval to replace the old one. A second run on a different 200 cases shows the new version two cases worse. Leadership asks which result to believe, and nobody can say.

| Item | Detail |
| --- | --- |
| Symptom | Evaluation results flip between runs, and no one can state whether a change is an improvement |
| Expected behavior | A comparison states its sample size, its uncertainty and the smallest difference it could detect |
| Observed behavior | A small test produced a headline difference inside its own noise |
| Business exposure | Releases that make things worse, rejected releases that were better, and decisions made on luck |
| Urgency | Medium, and it affects every release |
| Accountable executive | The head of model risk, with the head of platform engineering |
| Components | C5, C7, C1; contracts K3, K7 |

## 32.2 Diagnosis

Ask four questions.

1. **Size.** How many cases, per class, did each version see?
2. **Pairing.** Were both versions run on the same cases, so the comparison is case by case?
3. **Uncertainty.** Does the report show a range and the smallest detectable difference?
4. **Multiplicity.** How many comparisons were tried before this one was reported?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Sample too small | Range around each result overlaps | C5 report |
| Different cases per version | Versions evaluated on separate samples | C5 run configuration |
| Single metric on one run | No repeat and no range | C5 history |
| Many variants tried | A best-of-ten result reported as a result | Experiment log |
| Noisy labels | Reviewers disagree on the same case | Label audit |

The central point is that a small difference needs a large sample. Differences that matter to a bank are often small, and the sample must be sized for them.

## 32.3 Prescriptive Solution

**Containment.** Withdraw the claim of improvement. Hold the current version in production until a properly sized comparison is complete.

**Durable fix.** Five parts.

1. **Decide the difference that matters first.** The business owner states the smallest change in error rate that would change a decision, such as one percentage point on high-value cases.
2. **Size the test for it.** C5 computes the sample needed before the run and refuses to report a verdict if the sample is smaller.
3. **Paired comparison.** Both versions run on the same cases. Only the cases on which they disagree carry information, so a paired design needs fewer cases.
4. **Report ranges and the minimum detectable difference.** No single number appears without its range.
5. **Control multiplicity.** All variants tried are logged. The reported win is checked on a fresh set that was not used to choose it.

Worked example. Suppose the old version is right on about 92.5% of cases, so its error variance is 0.925 x 0.075, about 0.069. With two independent samples of 200 cases, the standard error of the difference is the square root of 2 x 0.069 / 200, about 2.6 percentage points. A 1.5-point gap is well inside the noise. To detect a one-point difference with 80% power at the 5% level, an unpaired test needs about 2 x 7.84 x 0.069 / 0.0001, roughly 10,800 cases per version. If the versions disagree on only 4% of cases, a paired test needs about 0.04 x (2.8 / 0.01) squared, roughly 3,100 cases. The paired design cuts the work by about two thirds.

**Trade-offs.** Large labeled sets cost reviewer time, and the labels must be of good quality ([Chapter 37](037-test-set-no-longer-matched-production.md)). A pre-registered difference limits the freedom to find a win after the fact.

**Residual risk.** Even a well-sized test measures yesterday's distribution. Staged release and outcome monitors (Chapters 18 and 19) catch what the test cannot.

**The leadership decision.** Approve the rule that C5 does not report a verdict without a sized sample. Set the smallest difference that matters, by case class and value band.

## 32.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Withdraw the claim and hold the current version | Model risk | Decision recorded |
| 2 | Record the minimum difference of interest by class and value | Business owners | Table approved |
| 3 | Add sample size calculation and a refusal to report if undersized | Platform | C5 blocks an undersized verdict |
| 4 | Build paired evaluation on shared cases | Platform | Both versions run on one case set |
| 5 | Report ranges and the detectable difference | Platform | Every report carries both |
| 6 | Log all variants and hold a fresh confirmation set | Model risk | Confirmation set used for each release |

## 32.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Sizing | Verdicts issued with a sized sample | 100% |
| Pairing | Comparisons run on shared cases | 100% |
| Ranges | Reports showing a range and detectable difference | 100% |
| Confirmation | Releases confirmed on a fresh set | 100% |
| Stability | Repeat of a comparison on a new sample gives the same verdict | Most of the time, and failures investigated |

Sign-off evidence: the minimum difference table, a sizing calculation for the last release, the paired report and the confirmation result. After release, review sizing rules every year.

## 32.6 Regulatory Lens

- **Monitoring and challenge (Cited).** The US guidance of April 2026 expects banks to check whether a model still performs as expected as conditions change, and ties validation effort to the frequency and scope of changes (SR 26-2, Section V). It excludes generative and agentic AI from scope, so it is a standard to borrow. Checked 11 December 2026.
- **What this means for design.** A claim that a new version is better is the kind of claim a validator will challenge. A sized, paired, confirmed comparison is an answer that survives challenge.
- **What an examiner or auditor will ask for.** The evidence behind each release decision, with sample sizes and ranges.

This section is orientation, not legal advice. [Chapter 3](003-model-risk-agents-out-of-scope.md) holds the regional model governance table.

## 32.7 Leadership Directive

> **Directive: no release is called an improvement without a sized, paired comparison and a range.**
>
> **Owner:** Head of model risk for the standard; head of platform engineering for C5.
>
> **Deliver:**
>
> 1. Within 7 days: undersized claims withdrawn and the current version held.
> 2. Within one release cycle: minimum differences, sample sizing and range reporting in C5.
> 3. Before the next release: paired evaluation and a confirmation set.
>
> **Escalate immediately if:** a release is found approved on an undersized comparison; a reported win fails on a fresh set; or labels are found to disagree beyond the agreed limit.


---

[Previous: Chapter 31](031-refund-posted-filing-failed.md) | [Contents](README.md) | [Next: Chapter 33](033-judge-model-agrees-with-itself.md)
