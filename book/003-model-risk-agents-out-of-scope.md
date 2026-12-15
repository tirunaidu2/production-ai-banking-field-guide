# Chapter 3. Model Risk Says Agents Are Out of Scope. Who Challenges the Alert Agent?

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), **C5 Evaluation** produces evidence, **C1 Agent Registry** records every agent and version, **C3 Model Gateway** pins model versions, **C4 Prompts and Config** versions instructions, and **C7 Decision Ledger** records which versions made each decision. This chapter adds an independent challenge function around them and a change-classification rule that decides when a change needs fresh validation. It governs the move from Stage 1 to Stage 2.

## 3.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The financial crime alert agent has run in Stage 1 for five months. It drafts investigation summaries and closes the lowest-risk transaction monitoring alerts under a Tier 0 authority. The model risk office, reading the supervisory guidance issued in April 2026, tells the business that generative and agentic systems are outside the guidance's scope and declines to put the agent into its validation queue. The business hears "no validation needed". Two quarters later, internal audit asks a simple question: who independently challenged this agent before it started closing alerts and shaping decisions about suspicious activity? Nobody can say. In the meantime the vendor model behind the agent has changed twice, and the weekly closure rate has crept up.

| Item | Detail |
| --- | --- |
| Symptom | An agent closes or shapes financial crime alerts, and no function independent of its builders has challenged it |
| Expected behavior | A named function with standing to require changes reviews the agent before it moves up a stage, and again when it changes materially |
| Observed behavior | Exclusion from one framework was read as exemption from all challenge |
| Business exposure | An audit finding; a missed suspicion that surfaces later as a failure to report; unreviewed behavior change after vendor updates; no defensible answer for an examiner |
| Urgency | Medium now, high at the next stage promotion or audit cycle |
| Accountable executive | The Chief Risk Officer and the head of financial crime compliance, with the Chief Data and AI Officer |
| Components | C5, C1, C3, C4, C7; contract K3 |

## 3.2 Diagnosis

The first task is to read what the guidance actually says, because the incident turns on a misreading. The April 2026 interagency guidance on model risk management (SR 26-2) supersedes SR 11-7 and SR 21-8. It takes a risk-based approach in which exposure and purpose determine materiality. It defines a model as a complex quantitative method that turns input data into quantitative estimates, and it excludes simple arithmetic and deterministic rule-based software. A footnote places generative and agentic AI outside its scope, calling them novel and fast-moving, and says firms should still apply their own governance to such tools (Board of Governors of the Federal Reserve System, 2026).

So the exclusion is a statement about which framework applies. It is not a statement that no governance is needed. Four readings compete.

| Reading | What it implies | Evidence that tests it |
| --- | --- | --- |
| The exclusion means no governance | No challenge needed | Contradicted by the guidance text itself, which asks for firm-level governance of such tools |
| The exclusion means firm-defined governance | The bank must define its own challenge standard | The bank has a written standard for agents with an owner and an effective-challenge step |
| Some components are still models | A transaction monitoring score or classifier inside the agent is in scope even if the agent loop is not | A component inventory shows which parts meet the definition |
| A vendor model sits inside | Vendor products are covered by the guidance, and the bank must understand and monitor them | Vendor documentation, version pins and monitoring exist |

**Component inventory.** A reasonable first reading, to be confirmed with model risk and counsel:

| Component in the agent | Likely route |
| --- | --- |
| Transaction monitoring and fraud scores from S4 | Existing model risk process |
| Document or intent classifier | Existing model risk process if it produces quantitative estimates |
| Language model driving the agent loop | Firm-defined agent assurance standard |
| Retrieval ranking | Agent assurance standard, with retrieval metrics |
| Deterministic policy rules in C2 | Software controls and policy testing |

The evidence to pull is mostly inventory and history: the list of agents in C1 with owners and stages, the list of model and prompt versions each ran under (C7), the date of the last independent review of each, the weekly closure rate, and a re-review of a random sample of agent-closed alerts by someone outside the team.

## 3.3 Prescriptive Solution

**Containment.** Freeze stage promotions until the bank has a written position on who challenges agents. Keep Stage 1 limits in force. Pin every model version in C3 so that no behavior change arrives unannounced.

**Durable fix: an Agent Assurance Standard** that borrows the principles of model risk management and applies them to a system that changes often. It has five parts.

1. **Inventory and materiality.** Every agent is registered in C1 with a materiality tier based on exposure (how much its output drives decisions) and purpose (what is at stake if it is wrong).
2. **Independent challenge with standing.** A function outside the build team, with the expertise, independence and authority to require changes, reviews each agent before a stage promotion. The guidance describes effective challenge in just these terms (Board of Governors of the Federal Reserve System, 2026).
3. **Evidence before use.** C5 produces labeled-set results, shadow results and failure analysis before first use. If urgency forces earlier use, usage limits and closer monitoring apply.
4. **Ongoing monitoring.** Drift in outcomes, not only in uptime, with thresholds that trigger review.
5. **Change control that re-triggers validation.** Agents change faster than annual cycles. The rule below decides which changes need what.

| Change | Example | Required response |
| --- | --- | --- |
| Model version change (vendor or internal) | Vendor releases a new snapshot | Full regression on the labeled set; independent sign-off before promotion |
| New tool or higher side-effect class | Agent gains the alert-closure tool | Full review: authority tiers, contract tests, independent sign-off |
| Prompt change that alters decision logic | New rule for evidence sufficiency | Regression plus targeted cases; challenger reviews the diff |
| Prompt change that is wording only | Clearer phrasing, same intent | Regression only; logged |
| Policy content change | New closure threshold for one typology | C2 policy tests; no model re-validation |
| Retrieval corpus or embedding change | New embedding model | Retrieval evaluation plus full regression |
| New region or typology | UK alerts added to a queue evaluated on US cases | Segment-level evidence for the new region; independent sign-off |

**Where the agent stops.** Whatever the standard says, the agent never forms the suspicion that leads to a report, never decides whether to file, and never writes to a customer about an alert. It prepares evidence, and a named investigator decides. The clocks in the atlas, such as three business days for a suspicious matter report in Australia, run from the point of suspicion, so C7 records when a person formed it. In C2 those actions sit at T3 and cannot be proposed by an agent.

**Trade-offs.** More gates slow releases. The mitigation is tiering: a low-materiality agent follows a light path, a high-materiality one follows the full path. Independent challengers are scarce, so budget for them explicitly.

**Residual risk.** A standard on paper proves nothing. The challenger must be able to stop a release, and the stop must be recorded. And the guidance itself is not an enforceable standard, though it notes that supervisory action may follow unsafe practices tied to weak model risk management, so the exclusion offers no real safety.

**The leadership decision.** Name the function that challenges agents and give it authority to block stage promotions. Approve the materiality tiers and the change-classification table. Fund the evaluation sets.

## 3.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Register every agent, version, prompt and model in C1 and C3 with an owner and tier | Platform | No agent runs unregistered |
| 2 | Pin model versions; alert on any provider-side change | Platform | An unpinned call fails the release gate |
| 3 | Build labeled evaluation sets per segment | Workflow team with operations | Sets reviewed by the challenger |
| 4 | Encode the change table as a release gate | Platform with risk | A change is classified automatically and routed |
| 5 | Add outcome-drift monitors | Platform | Alert tested with a seeded drift |
| 6 | Record version, challenger sign-off and evidence links in C7 | Platform | Every decision traces to a signed version |

```yaml
# Release gate: change classification (excerpt)
rules:
  - match: { change: model_version }
    require: [full_regression, independent_signoff]
  - match: { change: tool_added }
    require: [authority_review, contract_tests, independent_signoff]
  - match: { change: prompt, alters_decision_logic: true }
    require: [regression, targeted_cases, challenger_diff_review]
  - match: { change: prompt, alters_decision_logic: false }
    require: [regression]
  - match: { change: policy_content }
    require: [policy_tests]
```

## 3.5 Verification

Evaluation evidence must be big enough to mean something. **Worked example 1:** to estimate an error rate expected near 5% to within plus or minus 1 percentage point at 95% confidence, the sample size is n = 1.96 squared x 0.05 x 0.95 / 0.01 squared, which is about 1,825 labeled cases. If you want that precision separately for four case segments, you need roughly 7,300 labeled cases. Worked example 2, for wrongly closed alerts: if a re-review of n random closed alerts finds none wrongly closed, the 95% upper bound on the true rate is about 3 / n, the rule of three. To show a rate below 0.5% you need about 600 clean cases per segment, or 2,400 across four. Because suspicious cases are rare in a random sample, also seed the set with known suspicious cases and measure how many the agent keeps open. A set of 200 cases cannot support a promotion decision.

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Inventory completeness | Agents in production not in C1 | Zero |
| Version traceability | Decisions in C7 with a signed model and prompt version | 100% |
| Independent sign-off | Promotions with a challenger sign-off on file | 100% |
| Evaluation sufficiency | Labeled cases per reported segment | At or above the sample size for the chosen precision |
| Change gate coverage | Production changes classified by the gate | 100% |
| Seeded drift | Alert fires on injected outcome drift | Yes |
| Seeded recall | Known suspicious alerts the agent keeps open | At or above the threshold set by the challenger |

Sign-off evidence: the standard approved by the Chief Risk Officer, the inventory, the change-gate configuration, the first challenger report, and the drift test. After release, review gate overrides monthly.

## 3.6 Regulatory Lens

- **Model risk guidance (Cited).** Issued 17 April 2026 by the Federal Reserve Board, the OCC and the FDIC; supersedes SR 11-7 and SR 21-8. Risk-based; materiality follows exposure and purpose; effective challenge requires objectivity, expertise, independence and standing. Validation generally precedes first use. Vendor models are covered. Generative and agentic AI are excluded from scope but the guidance expects firms to govern them. It is not an enforceable standard, and the guidance says it is most relevant to banking organizations above 30 billion dollars in total assets (Board of Governors of the Federal Reserve System, 2026). Checked 11 December 2026.
- **What this means for design.** Build the challenge function now, using the same principles, because the exclusion is about scope and not about whether anyone should challenge.
- **What an examiner or auditor will ask for.** The agent inventory, who challenged each agent and with what authority, the evidence behind each promotion, and how the bank knows when a vendor model changed.

**Regional model governance (Cited).** The US exclusion for agentic AI is not mirrored everywhere. The table lists the main regimes; confirm the scope for your institution with counsel. Checked 11 December 2026.

| Region | Rule and status | What it changes here |
| --- | --- | --- |
| United States | SR 26-2, issued 17 April 2026; generative and agentic AI are excluded from scope, and firms are still expected to govern them (Board of Governors of the Federal Reserve System, 2026) | Write your own Agent Assurance Standard |
| United Kingdom | PRA SS1/23, model risk management principles for banks: published 17 May 2023, effective 17 May 2024, five principles (Prudential Regulation Authority, 2023). Confirm which firms it applies to | Map the standard to the five principles so one structure serves both regimes |
| European Union | DORA applies since 17 January 2025; a major incident needs an initial notice within 4 hours of classification and no later than 24 hours from discovery (secondary: DLA Piper, 2025). AI Act: the Digital Omnibus entered into force on 27 July 2026, with Annex III high-risk obligations from 2 December 2027 and Annex I from 2 August 2028 (secondary: Orrick, 2026; Lewis Silkin, 2026) | An agent failure may be a reportable ICT incident. Classify the system under the AI Act with counsel |
| Australia | APRA CPS 230 commenced 1 July 2025, with amendments final on 30 April 2026 and commencing 1 July 2026 (Australian Prudential Regulation Authority, 2026). AUSTRAC suspicious matter reports: 3 business days, 24 hours for terrorism financing (AUSTRAC, n.d.) | Confirm whether the vendor model provider is a material service provider; record when a person formed the suspicion |
| Singapore | MAS Guidelines on AI Risk Management, 7 October 2026, apply to all financial institutions and all AI, including agents (Monetary Authority of Singapore, 2026) | Agents are in scope, so the exclusion argument does not exist here |
| South Africa | POPIA section 71: no decision with legal or substantial effect based solely on automated processing, subject to exceptions, and the person can make representations (secondary: CMS, 2024) | Account restrictions or exits that follow an alert need a human decision and a route for representations |

Read the primary text and confirm applicability for your institution's size and jurisdiction. This is orientation, not legal advice.

## 3.7 Leadership Directive

> **Directive: no agent changes stage, and no material change ships, without independent challenge on record.**
>
> **Owner:** Chief Risk Officer for the standard and the challenge function; Chief Data and AI Officer for evidence and release gates; head of financial crime compliance for the rule that only a person forms a suspicion.
>
> **Deliver:**
>
> 1. Within 30 days: a written Agent Assurance Standard, a named challenger with authority to block promotions, and a complete agent inventory.
> 2. Within one quarter: model versions pinned, the change table enforced as a release gate, and decision-to-version traceability in C7.
> 3. Before the next stage promotion: a labeled evaluation set sized for the precision you need, and a signed challenger report.
>
> **Escalate immediately if:** an agent is found running without registration; a provider-side model change is discovered after the fact; or a promotion was approved by the team that built the agent.


---

[Previous: Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md) | [Contents](README.md) | [Next: Chapter 4](004-which-clock-applies.md)
