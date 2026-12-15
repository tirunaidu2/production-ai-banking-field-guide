# Chapter 66. Which of Two Hundred Agents Run Which Version

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C1 Agent Registry holds what each agent is, and C4 holds what it is configured with. As the bank adds agents across lines of business, the question "what is running, and where?" gets harder to answer than the question "what should be running?" This chapter makes the answer a query. It applies from Stage 2 onwards and changes C1, C3, C4, C5 and the deployment tooling.

## 66.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The model provider announces that one model version will be retired in 90 days, and a security team learns of a weakness in a retrieval library. Both ask the same thing: which of the bank's roughly 200 agents use it? The registry lists agents and owners but not the versions of their prompts, models, tools or indexes. Teams answer from memory and spreadsheets. After two days, 31 agents are named, and a week later a further 9 turn up in a line of business that had deployed its own configuration. The answer is still not trusted.

| Item | Detail |
| --- | --- |
| Symptom | No reliable answer to which agents run which version of which component |
| Expected behavior | A query returns every agent that uses a given model, prompt, tool, index or provider, with the version actually running |
| Observed behavior | A registry without versions, agents deployed outside it, spreadsheets that disagree with production |
| Business exposure | Missed retirements and patches; slow response to incidents; agents running unapproved versions; weak evidence for supervisors |
| Urgency | Medium to high |
| Accountable executive | The head of platform engineering, with the chief information security officer |
| Components | C1, C3, C4, C5, C6, E3, E4, E8 |

## 66.2 Diagnosis

Ask four questions.

1. **Declared.** For each agent, does the registry name every component and version it is meant to use?
2. **Observed.** Does each running agent report what it is actually using?
3. **Drift.** How many agents differ between declared and observed, and for how long?
4. **Reach.** Can an agent run at all without being in the registry?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Registry holds names, not versions | Queries by component return nothing | C1 schema |
| Versions set outside the store | Production differs from C4 | Deployment tooling |
| Agents running unregistered | Traffic from unknown identities | C8 and gateway logs |
| Dependencies not recorded | Tools and indexes missing from entries | C1 dependency fields |
| Retired agents still live | Owners left; traffic continues | C6 usage by agent |

A register that is not tied to what runs becomes a document, and a document goes out of date the day after it is written.

## 66.3 Prescriptive Solution

**Containment.** For the open retirement and the open weakness, find every user by traffic: the model gateway (C3) logs the model version of every call, and the tool gateway (E8) logs every tool and library call. Use these logs as the first source of truth.

**Durable fix.** Five parts.

1. **A full manifest per agent.** C1 holds, for each agent, the release bundle ([Chapter 65](065-rollback-prompt-not-behavior.md)) and within it the prompt, policy, model, tool, index and library versions, the owner, the line of business, the tier of authority and the status.
2. **Observed state reported by the runtime.** Each running agent reports its bundle and component versions at start and at an interval. C1 compares the declared and observed states, and any difference is raised as drift.
3. **No identity, no traffic.** C8 and the gateways accept calls only from registered agents with a current bundle. An agent outside the registry cannot reach models, tools or data.
4. **A dependency graph.** The registry can answer "which agents use X" for any component or provider, and "which components does agent Y use", in seconds. Queries are part of the incident and change procedures.
5. **A lifecycle.** Each agent and each component has a state (proposed, live, deprecated, retired), and a calendar of announced retirements. Owners confirm each agent every quarter, and an agent without an active owner is paused.

Worked example. Take 200 agents with 5 components each, which is 1,000 version facts. If 3% differ between the declared and observed state, 30 facts are wrong at any time. A manual answer to "who uses model version M" took two days and found 31 of 40 agents, 78% (31 divided by 40). With the manifest and observed reports, the same query returns all 40 in seconds. With a 90-day retirement notice, which is about 13 weeks, requalifying 40 agents ([Chapter 67](067-vendor-concentration-exit-plans.md)) needs about three agents a week, a pace that can be planned and resourced. Found on day 60 instead of day 2, the same work would need about nine agents a week over the 30 days left, three times the pace.

**Trade-offs.** Strict registration slows a team that wants to test an idea. A sandbox tier with no access to production data and a low cap keeps experimentation cheap. Reporting adds a small load to each agent's start-up.

**Residual risk.** A registry cannot see an agent that bypasses the gateways by using credentials it should not hold. The identity and network controls of Part VII address that.

**The leadership decision.** Approve the rule that no agent runs without a registry entry and a current bundle. Name the owner of the registry and its drift reports.

## 66.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Answer the open questions from gateway logs | Platform with security | Both lists delivered |
| 2 | Extend the registry schema to a full manifest | Platform | All agents have manifests |
| 3 | Add runtime reporting and the drift comparison | Platform | Drift raised in a test |
| 4 | Enforce registration at C8 and the gateways | Security with platform | Unregistered agent refused |
| 5 | Build the dependency queries and the retirement calendar | Platform | Query returns in seconds |
| 6 | Hold the quarterly owner confirmation | Risk | All agents confirmed or paused |

## 66.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Manifests | Agents with a full manifest | 100% |
| Drift | Agents whose observed state differs from declared | Zero beyond the agreed window |
| Registration | Calls from unregistered agents accepted | Zero |
| Query | Time to list agents using a component | Seconds |
| Ownership | Agents with a confirmed owner this quarter | 100% |

Sign-off evidence: a manifest completeness report, a seeded drift test, a seeded unregistered agent, a dependency query result and the owner confirmations. After release, test the query against the gateway logs each quarter.

## 66.6 Regulatory Lens

- **European Union (Cited, secondary).** Financial entities under the Digital Operational Resilience Act must keep a register of their arrangements with providers of ICT services (Articles 28 to 30; confirm the content of the register in the standard). Checked 12 December 2026.
- **Australia (Cited).** Entities under CPS 230 submit a register of material service providers to APRA, first due on 1 October 2025, and notify APRA of new or materially changed arrangements. APRA finalised amendments to CPS 230 on 30 April 2026 and consulted in December 2026 on a draft reporting standard, CRS 230.0, for these registers, which would apply from 1 December 2027 if adopted. Checked 12 December 2026.
- **United States (Cited).** The 2023 interagency guidance on third-party relationships covers the whole life cycle of the relationship, including ongoing monitoring. Checked 12 December 2026.
- **What this means for design.** The registers that regulators ask for are drawn from the same facts as this chapter's manifest. A bank that builds the manifest once can produce each register.
- **What an examiner or auditor will ask for.** The register extract, evidence that it matches production, the drift reports and the retirement calendar.

This section is orientation, not legal advice.

## 66.7 Leadership Directive

> **Directive: no agent runs without a registry entry and a current bundle, and the registry can name every user of any model, tool, index or provider within minutes.**
>
> **Owner:** Head of platform engineering for the registry and drift; chief information security officer for enforcement at the gateways.
>
> **Deliver:**
>
> 1. Within 24 hours: a list of agents using any component under an open retirement or weakness, from gateway logs.
> 2. Within one release cycle: full manifests, runtime reporting, drift checks and enforcement.
> 3. Every quarter: owner confirmations and a test of the dependency query against logs.
>
> **Escalate immediately if:** an unregistered agent is found calling a model or tool; drift is found beyond the window; or an agent is found live with no owner.


---

[Previous: Chapter 65](065-rollback-prompt-not-behavior.md) | [Contents](README.md) | [Next: Chapter 67](067-vendor-concentration-exit-plans.md)
