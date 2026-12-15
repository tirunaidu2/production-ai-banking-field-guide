# Chapter 70. Is the Agent Fleet Worth It

> **Context in brief.** [Chapter 68](068-cost-of-one-resolved-dispute.md) gave the cost of one correctly resolved case and [Chapter 69](069-cheaper-model-raised-total-cost.md) showed how to lower it without raising the total. This chapter answers the question a board eventually asks: across all the agents the bank runs, is the money well spent? It applies from Stage 3 and changes C1 Agent Registry, C6, C7 and the way benefits are recorded and reviewed. The rates are the assumptions of [Chapter 68](068-cost-of-one-resolved-dispute.md), with two added here: A14, a human cost of USD 8.50 for handling one case without an agent, and A15, a share of 40% of released capacity that is turned into cash.

## 70.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

Two years in, the bank runs about 200 agents. The board is told that the programme has saved 400,000 staff hours. The finance director asks where the money is. Headcount and overtime have not moved by anything like the hours claimed. Many agents were built because a team found a use for one, and no one has looked at the whole set. Some agents handle few cases and cost more to run than the work they replace. Some save time that nobody uses. The programme can name its spending but not its return.

| Item | Detail |
| --- | --- |
| Symptom | Claimed benefits in hours that cannot be found in the accounts, and a fleet that has never been judged as a whole |
| Expected behavior | Each agent has a recorded cost, benefit and risk allowance, benefits are counted as cash only when realised, and weak agents are fixed or retired |
| Observed behavior | Benefits claimed in hours saved; no baseline; no per-agent cost; no review of the portfolio |
| Business exposure | Spend with no demonstrated return; loss of board confidence; the wrong agents funded and the right ones starved |
| Urgency | Medium, rising with spend |
| Accountable executive | The chief executive's delegate for the programme, with the chief financial officer |
| Components | C1, C6, C7; contracts K1, K3, K7 |

## 70.2 Diagnosis

Ask four questions.

1. **Baseline.** What did the same work cost before the agent, and was it measured or estimated?
2. **Kind of benefit.** Is each benefit cash, released capacity, loss avoided, revenue or timeliness, and which have been realised?
3. **Cost.** Is each agent's full cost recorded, with the layers of [Chapter 68](068-cost-of-one-resolved-dispute.md)?
4. **Portfolio.** How many agents account for most of the value, and how many cost more than they return?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Hours counted as savings | Hours claimed far above change in staff cost | Finance accounts |
| No baseline | Cannot state the cost of the work before the agent | Business case |
| No per-agent cost | Spend reported only as a total | C6 and the cost model |
| Benefits owned by the builders | The team that built the agent reports its value | Benefit register |
| No retirement rule | Weak agents run on for years | C1 lifecycle states |

Saved time is not saved money until someone does something different with it. A benefit that finance cannot see in the accounts is a hope, however carefully the hours were counted.

## 70.3 Prescriptive Solution

**Containment.** Stop reporting hours as savings. Ask finance to separate, for the three largest agents, the benefit that has appeared in the accounts from the benefit that has not.

**Durable fix.** Five parts.

1. **One benefit register, owned by finance.** Each agent has an entry: baseline cost per unit, volume, the kind of benefit, the amount realised and the date it appeared in the accounts. The business sponsor signs it, and finance owns the figure.
2. **Count benefit in kinds.** Cash (avoided hires, overtime, vendor spend), released capacity (valued only when redeployed), loss avoided (fraud, errors, penalties), revenue and timeliness (meeting regulatory clocks). Each is reported on its own line, and only cash is added to the return.
3. **Cost and risk per agent.** Each agent carries its fully loaded cost ([Chapter 68](068-cost-of-one-resolved-dispute.md)) and an allowance for the expected cost of incidents and remediation, drawn from the incident record ([Chapter 61](061-postmortem-blamed-the-model.md)).
4. **A portfolio review each quarter.** Agents are ranked by net value. Those with a negative net value for two quarters in a row are fixed, merged or retired through the lifecycle in C1 ([Chapter 66](066-two-hundred-agents-which-version.md)). New agents need a business case with a baseline before they are funded.
5. **Value gates in the lifecycle.** An agent moves from pilot to full scale only when a measured benefit has appeared in the accounts, and it keeps its funding only while the benefit continues.

Worked example. Take the dispute agent. Handling a case without it costs USD 8.50 (A14), and with it the fully loaded cost per attempted case is USD 1.78 ([Chapter 68](068-cost-of-one-resolved-dispute.md)), so the difference is USD 6.72 a case. Over 360,000 cases a month that is USD 2,419,200 of gross capacity value. Only some of it becomes cash: if 40% (A15) shows up as avoided hires and overtime, the cash benefit is about USD 967,680 a month. Subtract a risk allowance of USD 25,000 a month (an assumption based on the incident record) and the net cash return is about USD 943,000 a month. The other 60% is real capacity, but it is reported on its own line until it is redeployed to work that is paid for.

Now the fleet. Suppose the quarterly review finds that 30 of the 200 agents produce most of the net value, 110 roughly break even, and 60 cost more to run than they return, at an assumed USD 4,000 a month each in platform, evaluation, review and vendor cost. Fixing or retiring those 60 saves up to USD 240,000 a month (60 times 4,000), which is USD 2.88 million a year, before counting the staff time freed from supporting them.

**Trade-offs.** Strict benefit counting makes the programme look smaller at first, and some teams will resist. Benefits that are hard to measure, such as better customer experience, are reported separately and not forced into a number. Retiring an agent may remove a capability that was valued but not measured, so each retirement has a review.

**Residual risk.** Baselines can be wrong, since the old process may have varied. The register records how each baseline was measured and flags estimates for review.

**The leadership decision.** Approve finance ownership of the benefit register and the rule that only realised cash is added to the return. Approve the retirement rule for agents with a negative net value.

## 70.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Separate realised from claimed benefit for the three largest agents | Finance | Split reported to the board |
| 2 | Build the benefit register and the benefit kinds | Finance with the programme office | Register live for all agents |
| 3 | Attach cost per agent from the model of [Chapter 68](068-cost-of-one-resolved-dispute.md) | Platform with finance | Cost shown per agent |
| 4 | Add the risk allowance from the incident record | Risk | Allowance recorded per agent |
| 5 | Run the quarterly portfolio review and apply the retirement rule | Programme office | First review minuted |
| 6 | Add value gates to the agent lifecycle in C1 | Platform | Gate blocks scale-up without realised benefit |

## 70.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Register | Agents with a baseline, a benefit kind and an owner | 100% |
| Cash | Reported cash benefit matched to the accounts | 100% |
| Cost | Agents with a fully loaded cost | 100% |
| Review | Quarters with a portfolio review minuted | 4 of 4 |
| Retirement | Agents past the rule that were fixed or retired | 100% |

Sign-off evidence: the register, a reconciliation of cash benefit to the accounts, the cost per agent, the review minutes and the lifecycle gate configuration. After release, finance audits a sample of benefit entries every year.

## 70.6 Regulatory Lens

- **Practice standard (Cited).** The FinOps Foundation notes that AI spend adds measures such as cost per token and cost per inference, which sit beside business measures such as cost per transaction, and that early AI unit economics tends to grow towards outcome measures such as cost per case deflected. It is a practice framework, not a rule. Checked 13 December 2026.
- **United Kingdom (Cited).** The Consumer Duty expects firms to deliver outcomes including fair value, which the Financial Conduct Authority describes as the price customers pay being reasonable relative to the benefits they receive. Firms must assess whether they provide fair value and act if they do not. Checked 13 December 2026.
- **United Kingdom (Cited, secondary).** A law-firm commentary says the regulator has asked firms to consider margins in fair value reviews. Read the regulator's own publications before relying on this. Checked 13 December 2026.
- **Other regions (not checked).** Whether efficiency gains from automation have to be reflected in customer pricing or in conduct rules elsewhere.
- **What this means for design.** An internal saving is not a customer benefit. A bank that books automation savings should be ready to show how its fair value assessment treats them, with cost data of the quality this part describes. This is design guidance and not a statement of the rules.
- **What an examiner or auditor will ask for.** The benefit register, the reconciliation to the accounts, the cost model and, in the United Kingdom, the link between cost data and the fair value assessment.

This section is orientation, not legal advice.

## 70.7 Leadership Directive

> **Directive: every agent has a recorded cost, a realised benefit that finance can find in the accounts and an owner, and the fleet is reviewed each quarter.**
>
> **Owner:** Chief financial officer for the register and the reconciliation; the programme owner for the portfolio review and retirements.
>
> **Deliver:**
>
> 1. Within 30 days: the split of realised and claimed benefit for the three largest agents.
> 2. Within one quarter: the benefit register, cost per agent and the risk allowance for the whole fleet.
> 3. Every quarter: a portfolio review with the retirement rule applied.
>
> **Escalate immediately if:** a benefit is reported that cannot be found in the accounts; an agent is found past the retirement rule; or a new agent is funded without a baseline.


---

[Previous: Chapter 69](069-cheaper-model-raised-total-cost.md) | [Contents](README.md) | [Next: Appendix A](071-appendix-a-platform-reference.md)
