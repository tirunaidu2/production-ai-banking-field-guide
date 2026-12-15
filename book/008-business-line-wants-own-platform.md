# Chapter 8. A Business Line Wants Its Own Platform

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), one control plane (C1 Agent Registry, C2 Policy Decision Service, C7 Decision Ledger, C8 Identity and Entitlements, with E8 Tool Gateway as the enforcement point) serves every business line, and K7 Line-of-Business Profile describes each line's data, tools and limits. This chapter decides when a line may run outside that platform, and what it must still share. It applies from Stage 1 onward.

## 8.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The cards business line waits weeks for platform changes and buys its own agent platform from a vendor. Six months later internal audit asks for one list of agents and receives two, with different fields. The two platforms apply different approval limits to the same customer. A pattern that spans a card account and a current account is visible to neither platform.

| Item | Detail |
| --- | --- |
| Symptom | A business line runs agents on a separate platform with its own registry, policy and logs |
| Expected behavior | Every agent runs under one control plane, and each line moves fast on its own data plane |
| Observed behavior | Two registries, two limit tables and two sets of logs |
| Business exposure | Control gaps at the seams; duplicated cost; cross-line fraud patterns invisible; no single inventory for audit |
| Urgency | Medium, rising with each new agent on the second platform |
| Accountable executive | The Chief Data and AI Officer, with the business line head |
| Components | C1, C2, C7, C8; contract K7 |

## 8.2 Diagnosis

Ask four questions.

1. **Reason.** What does the line want that the shared platform does not give: release speed, data control, a vendor feature, lower cost?
2. **Controls.** Which shared controls (registry, policy, gateway, ledger) does the separate platform lack or duplicate?
3. **Seams.** What crosses between the platforms, and who can see both sides?
4. **Cost.** What is the total cost of running both?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Slow shared release path | Queue time for line change requests above target | Platform ticket history |
| Missing capability | The line needs a function the platform lacks | Requirements log |
| Data control concern | The line's data must not be visible to other lines | C8 boundary design; K7 |
| Vendor-led purchase | The platform was bought outside architecture review | Procurement record |
| Legal entity or jurisdiction boundary | The line is a separate entity or sits in another country | Legal entity map |

Only the last can justify a separate deployment, and even then the controls contract in section 8.3 still applies.

## 8.3 Prescriptive Solution

**Containment.** Freeze expansion of the separate platform. Inventory its agents, register them in C1, and put its committing actions behind a policy enforcement point that writes to C7. Align its limits with C2 before it takes on new work.

**Durable fix.** A shared control plane and a per-line data plane. Five parts.

1. **One control plane.** C1, C2, C7, C8 and the enforcement semantics of E8 are shared and owned by the platform team.
2. **A data plane per line.** K7 defines each line's data, tools, prompts and release cadence. Lines own their agents and release in their own windows.
3. **A minimum controls contract for any agent anywhere.** Registered in C1; committing actions pass a policy enforcement point and write to C7; clocks come from the resolver in [Chapter 4](004-which-clock-applies.md); evidence goes to C5.
4. **Exceptions by legal need only.** A separate deployment is allowed where law, data residency or entity separation requires it. It runs the same contract and reports to the same registry.
5. **A service level for the shared path.** Line change requests complete within a stated time, so speed is not a reason to leave.

Worked example. Assume each platform needs six control components, each costing 5 engineer-months to build, and a thin line adapter costs 6 engineer-months. Four separate platforms cost 4 x 6 x 5 = 120 engineer-months. One shared control plane costs 6 x 5 = 30, and four adapters cost 4 x 6 = 24, a total of 54. That saves 66 engineer-months, 55%, before counting the audit and incident cost of running four of everything.

**Trade-offs.** The shared plane is a dependency for every line, so it needs a service level, on-call cover and its own failure containment (Part IX). Lines give up some freedom, and the service level on the shared path is the price the platform team pays for it.

**Residual risk.** Agents can appear outside the contract through a spreadsheet macro, a vendor feature or a developer's laptop. Credential and network egress inventory is how you find them.

**The leadership decision.** Approve the minimum controls contract, the exception criteria, and the service level the platform team commits to.

## 8.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Inventory every agent on every platform, including the separate one | Platform with the line | One list with owner, tier and tools |
| 2 | Define the minimum controls contract | Platform with risk | Signed by the Chief Risk Officer |
| 3 | Register the separate platform's agents in C1 and put its commits behind a policy enforcement point that writes to C7 | Line with platform | No commit without a C7 record |
| 4 | Align limit tables in C2 | Risk and compliance | One tier table per action and region |
| 5 | Publish the service level for the shared path and measure it | Platform | Reported monthly |
| 6 | Detect unregistered agents through credential and egress inventory | Security | Alert tested with a seeded agent |

## 8.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Inventory completeness | Agents running anywhere and not in C1 | Zero |
| Contract compliance | Agents on any platform meeting all four contract points | 100% |
| Limit consistency | Actions with different limits across platforms for the same customer | Zero |
| Cross-line visibility | A seeded pattern spanning two lines is detected | Yes |
| Shared path service level | Line change requests completed inside the target | At or above target |

Sign-off evidence: the single inventory, the signed contract, the aligned tier table, the seeded cross-line test, and the service level report.

## 8.6 Regulatory Lens

- **Obligations attach to the institution (Cited).** Australia's operational risk standard CPS 230 commenced on 1 July 2025, with amendments commencing on 1 July 2026 (Australian Prudential Regulation Authority, 2026). Singapore's AI risk guidelines apply to all financial institutions and all AI, including agents (Monetary Authority of Singapore, 2026). Both apply to the institution as a whole, so a line's platform inherits the duty and is not a separate control environment. Checked 11 December 2026.
- **Two platforms, two incident pipelines (Cited, secondary).** The EU's DORA has applied since 17 January 2025, and a major incident needs an initial notice within 4 hours of classification and no later than 24 hours from discovery (DLA Piper, 2025). Two platforms mean two pipelines racing one clock. Checked 11 December 2026.
- **What this means for design.** The regulator asks the institution for one answer. One inventory, one policy plane and one ledger are how you give it.
- **What an examiner or auditor will ask for.** The complete agent inventory across every platform, the limits applied to each action, and the incident procedure that covers all of them.

This section is orientation, not legal advice. Confirm applicability with counsel for each entity.

## 8.7 Leadership Directive

> **Directive: no agent runs outside the minimum controls contract.**
>
> **Owner:** Chief Data and AI Officer for the contract and the shared platform; the business line head for the line's agents.
>
> **Deliver:**
>
> 1. Within 14 days: one inventory covering every platform, with the separate platform's agents registered in C1.
> 2. Within one quarter: the contract enforced on every platform and one tier table in C2.
> 3. Before any new platform or vendor: an exception approved against the legal-need criteria.
>
> **Escalate immediately if:** an agent is found committing with no C7 record; two platforms apply different limits to one action for one customer; or a platform is bought outside architecture review.


---

[Previous: Chapter 7](007-claim-and-alert-claimed-same-customer.md) | [Contents](README.md) | [Next: Chapter 9](009-memory-disagrees-with-core-ledger.md)
