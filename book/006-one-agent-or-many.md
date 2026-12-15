# Chapter 6. One Agent or Many?

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C1 Agent Registry lists every agent, E2 Workflow Orchestrator carries case state between steps, and E3 and E4 run each agent. This chapter changes the topology: it adds a rule for when one agent may be split into several, and a handoff envelope, a typed profile of K1 Case, that every handoff must carry. It applies from Stage 1 onward.

## 6.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A team splits the payment claim workflow into six agents: intake, classification, evidence, decision, communication and execution. Each hands the case to the next as a summary in plain text. Median handling time triples, and about 5% of cases arrive at a later agent without the deadline. Two of them miss their refund clocks. The team had split the workflow because each stage looked like a separate job.

| Item | Detail |
| --- | --- |
| Symptom | Cases lose required fields between agents, and handling time and cost rise with no gain in quality |
| Expected behavior | Agents are split only where a boundary of authority, data permission, risk tier or ownership requires it, and every handoff carries a validated envelope |
| Observed behavior | Six agents for one workflow, with free-text handoffs |
| Business exposure | Missed deadlines from lost K8 values; unclear accountability for a decision; higher cost; a harder audit trail |
| Urgency | Medium, rising with volume |
| Accountable executive | The head of platform architecture, with the owners of the affected workflows |
| Components | C1, E2, E3, E4, C7; contract K1 |

## 6.2 Diagnosis

Ask four questions about each pair of agents.

1. **Boundary.** What separates them: authority, data permission, risk tier, owner, or only convenience?
2. **Handoff.** What crosses the boundary, in what form, and is it validated?
3. **Loss.** Which fields are dropped or altered at each handoff?
4. **Value.** Does the split improve a measured outcome or cost?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Split for convenience | No boundary type recorded for the agent | C1 registry entries |
| Free-text handoff | The handoff is prose, not a schema | E3 messages; C6 traces |
| Dropped required field | K8, principal or claim class missing at the receiver | C7 inputs by agent |
| Repeated context | The same retrieval runs in several agents | C6 spans |
| Overloaded single agent | One agent with many tools picks the wrong one | C6 tool-selection traces; C5 tool-choice results |

The last row is the opposite failure, and it is real. A single agent with too many tools chooses the wrong one, and too many agents lose the case between them. The answer is a rule, not a preference.

## 6.3 Prescriptive Solution

**Containment.** Stop new splits. On every existing multi-agent flow, add a schema check at each handoff that holds the case and routes it to a person when a required field is missing.

**Durable fix.** Split an agent only across one of four boundaries. Otherwise use one agent with tools.

1. **Authority.** The agents have different side-effect classes ([Chapter 1](001-banking-agent-operations-platform.md), section 1.3). A read-only agent is kept separate from one that commits.
2. **Data permission.** The agents sit on different sides of an information barrier. A payment servicing agent and a financial crime agent are the standing example, because the second sees data the first must not.
3. **Risk tier.** The agents carry different materiality tiers ([Chapter 3](003-model-risk-agents-out-of-scope.md)), so the high-tier agent takes the full challenge path and the low-tier agent takes the light one.
4. **Ownership.** Different teams own and release them on different cadences.

Every handoff carries one envelope: the case identifier, the K8 deadline with its unit and rule version ([Chapter 4](004-which-clock-applies.md)), the delegated principal, the claim class and who confirmed it, the evidence references, and the list of actions already taken. E2 validates the envelope at each handoff and fails closed.

Worked example. Assume a required field is dropped at 1% of handoffs. With five handoffs, 1 - 0.99^5 = 4.9% of cases carry a damaged envelope, which is 588 of 12,000 cases a day (A1). With two handoffs on real boundaries, 1 - 0.99^2 = 2.0%, or about 239 cases a day. Schema validation does not remove the loss. It turns silent loss into held cases that a person can fix inside the clock.

**Trade-offs.** One agent with many tools needs strong tool-choice evaluation and per-tool permissions enforced at E8. More agents add latency, cost and handoffs. Validation adds a failure mode, held cases, and that queue needs staff.

**Residual risk.** Boundary types drift as teams reorganize, and a boundary that once justified a split can disappear. Review the registered boundary for each agent when ownership or data access changes.

**The leadership decision.** Approve the four boundary types as the only reasons to split an agent, and make the handoff envelope a mandatory contract.

## 6.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Record a boundary type for every agent in C1 | Platform | No agent without a boundary type |
| 2 | Define the handoff envelope and validate it in E2 | Platform | A missing field halts the case and routes it to a person |
| 3 | Add tool-choice evaluation in C5 for each agent | Workflow team | Threshold set per agent |
| 4 | Merge agents that have no boundary | Workflow team | Merged flow passes regression on the labeled set |
| 5 | Trace handoffs in C6 and report damaged envelopes | Platform | Rate visible per handoff |
| 6 | Staff the held-case queue and order it by K8 | Operations | Queue age inside the shortest clock |

## 6.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Handoff validation | Handoffs checked against the envelope schema | 100% |
| Boundary registration | Agents with a recorded boundary type | 100% |
| Damaged envelope rate | Handoffs failing validation, tracked by handoff | Falling, with every failure held and owned |
| Tool-choice accuracy | Correct tool chosen on the labeled set, per agent | At or above the agreed threshold |
| Outcome parity | Merged flow against the split flow on the same labeled set | No worse |

Sign-off evidence: the boundary register, the envelope schema with its tests, the tool-choice results, and the parity comparison for any merged flow. After release, alert on any handoff without a validated envelope.

## 6.6 Regulatory Lens

- **No rule prescribes topology.** What regulators fix are duties the topology must still meet. A lost deadline field turns into a missed refund clock where the clock is the end of the next business day (Payment Services Regulations 2017, regulation 76; European Union, 2015, Article 73). Checked 11 December 2026.
- **Every agent is in scope of the AI guidance (Cited).** The Monetary Authority of Singapore's guidelines on AI risk management apply to all financial institutions and all AI, including agents (Monetary Authority of Singapore, 2026). More agents means more inventory entries and more challenge. Checked 11 December 2026.
- **What this means for design.** Each additional agent adds an inventory entry, a challenge path and a handoff to defend, so the four boundaries are also a cost control.
- **What an examiner or auditor will ask for.** Why the work is split where it is, what crosses each boundary, and how the bank knows nothing is lost on the way.

Where an information barrier applies, confirm its legal basis with counsel. This section is orientation, not legal advice.

## 6.7 Leadership Directive

> **Directive: no agent is added or split without a recorded boundary and a validated handoff.**
>
> **Owner:** Head of platform architecture.
>
> **Deliver:**
>
> 1. Within 7 days: a schema check at every existing handoff that fails closed.
> 2. Within one release cycle: the envelope enforced in E2 and a boundary type recorded for every agent in C1.
> 3. Before any new agent: evidence of the boundary and a tool-choice evaluation.
>
> **Escalate immediately if:** a case is found that lost its deadline or principal at a handoff; an agent can see data its boundary forbids; or a split exists with no recorded boundary.


---

[Previous: Chapter 5](005-demo-agent-beat-the-rules.md) | [Contents](README.md) | [Next: Chapter 7](007-claim-and-alert-claimed-same-customer.md)
