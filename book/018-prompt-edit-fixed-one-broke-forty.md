# Chapter 18. A Prompt Edit Fixed One Dispute and Broke Forty

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C4 Prompt and Configuration Store holds the instructions every agent runs on, C5 Evaluation Service tests changes, and C1 Agent Registry records which version each agent uses. This chapter makes a prompt edit a controlled change, the same as code. It applies from Stage 1 and changes C4, C5 and the release path into E3.

## 18.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

An operations lead sees one dispute handled badly: the agent asked a customer for a document the customer had already supplied. She adds one sentence to the agent's instructions telling it to confirm that evidence is missing before asking for it. That dispute now resolves correctly. Over the next day, 40 other cases are handled worse: the agent treats evidence it could not read as missing, and it closes cases it should have escalated. The edit took two minutes and went live at once.

| Item | Detail |
| --- | --- |
| Symptom | A small wording change to instructions caused a hidden drop in quality on cases nobody checked |
| Expected behavior | A change to instructions is reviewed, tested against a regression set and released in steps, like any other change to a regulated process |
| Observed behavior | A prompt was edited in place, tested on one case, and released to all traffic |
| Business exposure | Wrong outcomes on a share of daily cases; no clear owner; no way to say which change caused them |
| Urgency | Medium, and it recurs with every edit |
| Accountable executive | The head of platform engineering, with the head of payments operations |
| Components | C4, C5, C1, E3, E4 |

## 18.2 Diagnosis

Ask four questions.

1. **Change.** What exactly changed, when, and who approved it?
2. **Blast radius.** Which case classes, regions and channels use this prompt?
3. **Evidence.** What was tested before release, and on how many cases per class?
4. **Reversal.** Can the previous version be restored in one step, and does it restore behavior as well as text?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Edit in place with no version | The prompt has no history or the history has no author | C4 |
| Test set too small or too narrow | The suite had a handful of cases and none of the harmed class | C5 |
| Shared prompt across classes | One prompt serves several workflows or regions | C1 agent versions |
| Rule hidden in prose | A control that should be deterministic lives in a sentence | The prompt text against C2 policy |
| No staged release | The change reached all traffic at once | Release logs |

The fourth cause is the quiet one. A rule that must always hold, such as when to escalate, belongs in the Policy Decision Service (C2), where it is enforced by code. A sentence in a prompt can only ask the model to follow it.

## 18.3 Prescriptive Solution

**Containment.** Restore the last tested version of the prompt. Freeze edits to production prompts and route requests for change through the process below.

**Durable fix.** Five parts.

1. **Prompts are versioned configuration.** Each prompt in C4 has an identifier, an owner, a risk tier, an author, a reviewer, a reason for change and a link to its test results. There is no edit in place.
2. **Classify the change.** A wording change, a change to tools or examples, and a change to what the agent may do are different classes. The class sets the testing and approval required.
3. **A regression suite per class.** C5 holds labeled cases for every case class, region and channel, including cases that previously failed. Every change runs against all of it. A case that exposed a defect joins the suite.
4. **Staged release.** A change goes to a small share of traffic first, with a comparison against the current version on outcomes that matter, and a person confirms before it widens.
5. **Move hard rules out of prose.** Anything that must always hold moves to C2, where it is enforced and tested as code.

Worked example. The edit changed behavior on about 40 of 12,000 daily cases (assumption A1), a rate of 0.33%. A test set of 50 cases would be expected to contain 50 x 0.0033, about 0.17 affected cases, so it would almost certainly pass. To expect at least three affected cases, the set for the affected class must hold about 3 / 0.0033, around 900 cases, which gives roughly a 95% chance that the regression shows at least once (1 minus e to the power of minus 3). A single anecdote can start a change, and it must never be the test.

**Trade-offs.** Controlled change is slower than editing a text box, and the regression suite costs effort to build and keep current. A tiered process keeps low-risk wording changes quick and puts the heavier gates on changes to what an agent may do.

**Residual risk.** A suite cannot cover every case. Staged release and outcome monitoring catch what the suite misses, and neither is perfect.

**The leadership decision.** Approve the change classes and their gates. Name who may approve each class. Decide which rules must be moved from prompts into C2.

## 18.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Restore the last tested prompt and freeze in-place edits | Platform | Production prompts are read-only |
| 2 | Store every prompt as versioned configuration with owner, tier and reason | Platform | Each prompt has a full history |
| 3 | Define change classes and approvals | Platform with model risk | Classes and approvers published |
| 4 | Build the regression suite by case class, region and channel | Operations with platform | Suite runs on every change |
| 5 | Add staged release with comparison and a person's confirmation | Platform | A test change is held at its stage until confirmed |
| 6 | Move always-true rules into C2 | Platform with compliance | Each moved rule has a code test |

## 18.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Version coverage | Production prompts with history, owner and test link | 100% |
| Suite size | Cases per affected class, sized by the rule of three | Enough to expect at least three failures at the harm rate you care about |
| Regression gate | Releases that skipped the suite | Zero |
| Staged release | Changes widened without a recorded confirmation | Zero |
| Reversal | A seeded rollback restores the prior behavior in the suite | Yes |

Sign-off evidence: the version history, the change class table, a suite report for the last three changes, and the rollback drill. After release, review the suite against recent failures every month.

## 18.6 Regulatory Lens

- **Change drives validation effort (Cited).** The US model risk guidance of April 2026 says validation timing and frequency depend on the frequency and scope of model changes, and it expects banks to monitor whether a model still performs as conditions change (SR 26-2, Section V). The guidance excludes generative and agentic AI from its scope, so this is a standard to borrow, not a rule that binds. Checked 11 December 2026.
- **What this means for design.** A prompt is a change to model behavior. Treat each edit as a change event with a class, a test and an approver, and the same evidence works under whichever framework your regulator applies.
- **What an examiner or auditor will ask for.** The change history for a given date, who approved it, what was tested and what the staged results were.

This section is orientation, not legal advice. [Chapter 3](003-model-risk-agents-out-of-scope.md) holds the regional model governance table.

## 18.7 Leadership Directive

> **Directive: no prompt reaches production without a version, a class, a regression run and a named approver.**
>
> **Owner:** Head of platform engineering for the process; head of payments operations for the regression cases.
>
> **Deliver:**
>
> 1. Within 24 hours: the last tested prompt restored and in-place edits frozen.
> 2. Within one release cycle: versioned prompts, change classes, regression suite and staged release.
> 3. Within one quarter: always-true rules moved from prompts into C2 and tested as code.
>
> **Escalate immediately if:** a prompt is found edited outside the process; a release skipped the suite; or a change is found to have altered an escalation or refund behavior.


---

[Previous: Chapter 17](017-misread-amount-scanned-statement.md) | [Contents](README.md) | [Next: Chapter 19](019-vendor-updated-model-overnight.md)
