# Chapter 67. Vendor Concentration and Exit Plans

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C3 Model Gateway sits between the agents and the model providers, and [Chapter 56](056-every-model-provider-degraded.md) covered every model provider degrading at once. This chapter covers the slower and larger risk: relying on one provider so completely that the bank cannot leave it, whatever the reason. It applies from Stage 2 onwards and changes C3, C5, C4, the vendor register and the contracts.

## 67.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

All of the bank's roughly 200 agents call one model provider, which also hosts the bank's retrieval service and holds its embeddings. The provider announces a large price rise, a change to its data terms and a retirement date for the model the bank depends on, all in one notice. The board asks how long it would take to move. The vendor team answers "a few weeks". Nobody has tried. The prompts were tuned to one model's habits, the evaluation sets were never run against another, the embeddings cannot be exported in a form another service reads, and the contract has no transition period.

| Item | Detail |
| --- | --- |
| Symptom | Total dependence on one provider with no tested way out |
| Expected behavior | Concentration is measured and limited, a qualified alternative exists and an exit has been rehearsed |
| Observed behavior | Single provider for models, retrieval and embeddings; prompts and data in provider formats; no exit test; no transition rights |
| Business exposure | Loss of bargaining power; forced migration in a short window; regulatory findings on concentration and exit; service failure during a stressed exit |
| Urgency | Medium now, critical in a stressed exit |
| Accountable executive | The chief technology officer, with the chief risk officer |
| Components | C3, C4, C5, E6, E7; contracts K5, K7 |

## 67.2 Diagnosis

Ask four questions.

1. **Concentration.** What share of critical operations, steps and data depends on each provider, and on its sub-contractors?
2. **Portability.** Which parts can move: prompts, evaluation sets, embeddings, memory, logs?
3. **Alternative.** Is there a second provider already qualified for each critical operation, and at what quality?
4. **Rights.** Does the contract give audit, termination, transition and data return rights?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Calls bypass the gateway abstraction | Provider-specific features in agent code | Agent code and C3 |
| Prompts tuned to one model | Large score drop on another model | C5 comparison run |
| Data in provider formats | Embeddings and memory cannot be exported | E6 and E7 stores |
| No qualified second provider | No evaluation record for any alternative | C5 history |
| Weak contract | No transition period or return of data | Contract clauses |

A bank does not have an exit plan until it has run one. A document that says "move in a few weeks" is an estimate, and the way to test the estimate is to move something.

## 67.3 Prescriptive Solution

**Containment.** Ask the provider for the data export formats and transition terms in writing. Begin a qualification run of one alternative model on the most critical operation. Keep any new agent from using provider-specific features.

**Durable fix.** Five parts.

1. **Measure and limit concentration.** The vendor register records, for each provider and its sub-contractors, the share of critical operations, agent steps and stored data that depend on it. The board approves limits and reviews the figures.
2. **Keep the seam.** All model calls go through C3, in a common request format. Provider-specific features are allowed only with a recorded reason and a fallback.
3. **Keep what is yours.** Evaluation sets (C5), prompts (C4) and decision records (C7) are held by the bank in open formats. Embeddings are rebuilt from source text, and the cost of that rebuild is recorded. Memory (E7) can be exported.
4. **A qualified alternative.** For each critical operation, a second provider is evaluated against the same set. The result states the quality gap, the capacity it can carry and the changes to prompts needed. A share of live traffic may run on it to keep it ready.
5. **Two exit plans, tested.** A planned exit (months, orderly) and a stressed exit (days, last resort, reduced service) are written, with contract rights to support both, and one of them is exercised every year on a real operation.

Worked example. Assume all 108,000 agent steps a day (A5) run on one provider. A qualified second provider carrying 30% would take 32,400 steps a day. A full requalification of 200 agents with 400 evaluation cases each is 80,000 runs. At 2,000 runs an hour that is 40 hours of machine time. If 5% of the runs fail and need a person to look at them, that is 4,000 reviews. These figures are assumptions for the example. They show that the exit estimate is a calculation with a bottleneck (human review) and not a guess of "a few weeks", and that a bank which has already qualified an alternative for its top operations has done a large part of the work.

**Trade-offs.** A second provider costs money to qualify and keep ready, and it dilutes volume discounts. A common request format may leave out some strong features. The bank accepts these costs as the price of the option to leave.

**Residual risk.** Some dependence cannot be removed: a market with only a few capable providers, or one cloud platform under all of them. The register records these as accepted concentration with a named owner, and the stressed exit plan is the control.

**The leadership decision.** Approve concentration limits, the cost of keeping an alternative qualified and the annual exit exercise. Direct that contracts for material providers carry transition and data return rights.

## 67.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Request export formats and transition terms in writing | Vendor management | Reply on file |
| 2 | Build the concentration view by provider and sub-contractor | Vendor management with platform | Figures reported to the board |
| 3 | Remove provider-specific calls or record exceptions | Platform | Exceptions listed with fallbacks |
| 4 | Qualify an alternative on the most critical operations | Platform with risk | Quality gap and capacity recorded |
| 5 | Hold bank-owned copies of evaluation sets, prompts, records and embedding sources | Platform | Copies restore in a test |
| 6 | Write and exercise the planned and stressed exit plans | Chief technology officer | Exercise report signed |

## 67.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Concentration | Providers with a recorded share and an owner | 100% |
| Seam | Model calls through C3 without an exception | 100% |
| Alternative | Critical operations with a qualified second provider | 100% |
| Portability | Bank-owned assets restored in a test | 100% |
| Exit | Exit plans exercised in the last 12 months | 100% |

Sign-off evidence: the concentration report, the qualification results, a restore test, the contract clauses and an exercise report. After release, review the figures each quarter and exercise an exit every year.

## 67.6 Regulatory Lens

- **European Union (Cited, secondary).** Under the Digital Operational Resilience Act, financial entities must assess concentration risk and have exit strategies for ICT services that support critical or important functions, and contracts must follow Article 30. One commentary says the text expects exit strategies to be tested and reviewed periodically. Confirm the text of Articles 28 and 30. Checked 12 December 2026.
- **United Kingdom (Cited).** The Prudential Regulation Authority expects exit plans that cover stressed exits and are documented and tested as far as possible (SS2/21, paragraph 10.7). A revised version was published on 18 March 2026 and takes effect on 18 March 2027, so read the new text before relying on the old numbering. Checked 12 December 2026.
- **United States (Cited).** The 2023 interagency guidance on third-party relationships replaced each agency's earlier guidance and covers the life cycle of a relationship, including termination. Checked 12 December 2026.
- **Australia (Cited).** CPS 230 requires a register of material service providers, submitted to APRA. A draft reporting standard, CRS 230.0, was released for consultation in December 2026. Checked 12 December 2026.
- **Singapore (Cited, secondary).** The Monetary Authority has consulted on guidelines for third-party risk management that would replace its outsourcing guidelines and ask institutions to understand concentration risk at provider and geographic level. Confirm whether and when they apply to the bank. Checked 12 December 2026.
- **What this means for design.** Supervisors ask for the exit plan, the evidence that it has been tested and the concentration figures. A tested stressed exit is the strongest evidence.
- **What an examiner or auditor will ask for.** The register, the concentration limits, the exit plans, the last exercise report and the contract clauses.

This section is orientation, not legal advice.

## 67.7 Leadership Directive

> **Directive: the bank measures its dependence on each provider, keeps a qualified alternative for every critical operation and exercises an exit every year.**
>
> **Owner:** Chief technology officer for the alternative and the exit exercise; chief risk officer for concentration limits and the register.
>
> **Deliver:**
>
> 1. Within 30 days: export formats and transition terms in writing, and a concentration report.
> 2. Within two quarters: a qualified alternative for the most critical operations and bank-owned copies of its assets.
> 3. Every year: an exit exercise on a real operation, reported to the board.
>
> **Escalate immediately if:** a provider announces a change that threatens a critical operation; a restore test of bank-owned assets fails; or a critical operation is found with no qualified alternative.


---

[Previous: Chapter 66](066-two-hundred-agents-which-version.md) | [Contents](README.md) | [Next: Chapter 68](068-cost-of-one-resolved-dispute.md)
