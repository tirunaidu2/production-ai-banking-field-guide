# Chapter 5. The Demo Agent Beat the Monitoring Rules. Should It Replace Them?

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), S4 Fraud Detection Engine raises alerts, E1 ingests them, and C5 Evaluation produces the evidence that moves an agent between stages. This chapter adds a rule for where an agent sits relative to existing deterministic controls, and the evaluation design that supports it. It informs the move from Stage 1 to Stage 2 for the financial crime workflow.

## 5.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A demonstration shows the alert agent finding more suspicious cases than the transaction monitoring rules in S4 on a historical set. A steering committee asks to switch off a third of the rules to save analyst time. Six weeks later one typology, structuring through small cash deposits, stops producing alerts. A review finds that the demonstration set held few cases of that typology, and that the rules were the only control for it.

| Item | Detail |
| --- | --- |
| Symptom | A control is retired on the strength of a demonstration, and coverage of one typology falls |
| Expected behavior | A rule is retired only when evidence shows the remaining controls cover its typologies at least as well |
| Observed behavior | The comparison used a set that under-represented the typology |
| Business exposure | Missed suspicious activity; late or absent reports; an examiner finding that a control was removed without a coverage analysis |
| Urgency | Medium before any rule is switched off, high after |
| Accountable executive | The head of financial crime compliance, with the Chief Risk Officer |
| Components | S4, C5, C7, C2 |

## 5.2 Diagnosis

Ask four questions of the demonstration before anyone acts on it.

1. **Set.** How were the cases chosen, and could the agent or its prompts have seen them?
2. **Coverage.** Which typologies does each control address, and how many cases of each were in the set?
3. **Comparison.** Were the agent and the rules scored on the same cases with the same labels?
4. **Cost.** What else was measured besides detection: alert volume, analyst time and the cost per alert?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Leakage | Demonstration cases appear in prompts or examples | C4 prompt history; example library |
| Typology gap | Few or no cases of a typology in the set | C5 set composition by typology |
| Unpaired comparison | Agent and rules scored on different case sets | C5 run configuration |
| Label bias | Labels come from past analyst decisions made on the rules' own alerts | Label provenance |
| Survivor effect | Only alerts the rules had already raised were in the set | Set construction notes |

The last two are subtle. If the set holds only alerts the rules raised, the agent cannot be shown to catch what the rules miss, and the rules cannot be shown to miss anything.

## 5.3 Prescriptive Solution

**Containment.** Switch no rule off. If one is already off, switch it back on until a coverage analysis exists.

**Durable fix.** The agent joins as a second layer, and a rule is retired only after a coverage test. Four parts.

1. **A coverage map.** List every typology, the controls that address it (rules, scores, the agent) and its owner. A typology with a single control cannot lose that control.
2. **Paired evaluation.** Score the rules, the agent and their union on the same labeled set, with seeded known-suspicious cases for every typology. Report by typology, not only overall.
3. **A shadow run before any retirement.** Run the agent beside the rules for a defined period. Compare alerts raised, cases confirmed, and cases the rules raised that the agent did not.
4. **Retirement by exception.** A rule is retired only when the agent and the remaining controls match its coverage in every typology it serves, the compliance owner signs, and the rule can be switched back on within a day.

Worked example. A seeded set holds 1,000 known suspicious cases. The rules catch 820 and the agent catches 860. Of these, 750 are caught by both, so 70 are caught only by the rules and 110 only by the agent.

| Control set | Cases caught of 1,000 | Share |
| --- | --- | --- |
| Rules alone | 820 | 82% |
| Agent alone | 860 | 86% |
| Rules and agent together | 930 | 93% |

The agent is better than the rules, and replacing them still loses 70 cases, 7 points of coverage. Keeping both gains 70 cases over the agent alone and 110 over the rules alone.

**Trade-offs.** The union raises more alerts and costs analyst time. The agent's triage and de-duplication offset some of it, so measure the net and do not assume it. A shadow period delays savings.

**Residual risk.** Seeded cases cover the typologies you thought of. A new typology appears first in neither control, so the coverage map needs a review date and an owner who watches for new patterns.

**The leadership decision.** Approve the retirement test, name who signs it, and set the length of the shadow period. Fund the seeded set.

## 5.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Build the coverage map of typologies, controls and owners | Financial crime compliance | Each typology has an owner and two controls, or a documented exception |
| 2 | Build the seeded, labeled set by typology, with label provenance | Compliance with the workflow team | Reviewed by the challenger ([Chapter 3](003-model-risk-agents-out-of-scope.md)) |
| 3 | Run paired evaluation of rules, agent and union in C5 | Workflow team | Report by typology delivered |
| 4 | Shadow-run the agent beside the rules | Platform | Shadow period complete; discordant cases reviewed |
| 5 | Define the retirement test and the switch-back procedure | Compliance | Signed; switch-back drill passed |
| 6 | Monitor coverage after every change to rules or agent | Platform | Alert fires on a seeded case that no control catches |

## 5.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Coverage by typology | Seeded cases caught by the control set, per typology | At or above the compliance threshold in every typology |
| Discordant case review | Cases caught by only one control, reviewed by a person | 100% |
| Paired design | Comparisons run on identical cases and labels | Yes |
| Set sufficiency | Seeded cases per typology | At or above the sample size for the precision chosen ([Chapter 3](003-model-risk-agents-out-of-scope.md), section 3.5) |
| Switch-back | Time to restore a retired rule in a drill | Under one day |

Sign-off evidence: the coverage map signed by compliance, the paired evaluation by typology, the shadow run report, and the switch-back drill. After any retirement, review coverage monthly for a quarter.

## 5.6 Regulatory Lens

- **Two regimes meet here (Cited).** The US model risk guidance SR 26-2 excludes simple arithmetic and deterministic rule-based software from its definition of a model, and it excludes generative and agentic AI from scope (Board of Governors of the Federal Reserve System, 2026). Rules and agent therefore fall under different governance, and retiring a rule moves a control from one regime to the other. Checked 11 December 2026.
- **A coverage loss is a reporting risk (Cited).** The FATF standard expects suspicions, including attempted transactions, to be reported promptly (Financial Action Task Force, n.d.). Checked 11 December 2026.
- **What this means for design.** A rule is evidence of a control. Remove it only with evidence that something else does the same job.
- **What an examiner or auditor will ask for.** The coverage map, the paired evaluation by typology, and who signed each retirement.

This section is orientation, not legal advice. Confirm applicability with counsel.

## 5.7 Leadership Directive

> **Directive: no control is retired without a coverage test.**
>
> **Owner:** Head of financial crime compliance for retirement decisions; Chief Data and AI Officer for the evaluation.
>
> **Deliver:**
>
> 1. Within 7 days: any rule switched off on the strength of a demonstration is switched back on, pending analysis.
> 2. Within one quarter: a coverage map and a seeded set by typology, with the paired evaluation reported to the challenger.
> 3. Before any retirement: a completed shadow run, a signed test and a drilled switch-back.
>
> **Escalate immediately if:** a typology is found with a single control and no owner; a retired rule has no switch-back; or a demonstration result is cited for a retirement without a breakdown by typology.


---

[Previous: Chapter 4](004-which-clock-applies.md) | [Contents](README.md) | [Next: Chapter 6](006-one-agent-or-many.md)
