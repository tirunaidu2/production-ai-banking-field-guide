# Appendix A. Platform Reference

The Banking Agent Operations Platform (BAOP) as defined in [Chapter 1](001-banking-agent-operations-platform.md), collected in one place: components, external systems, contracts, tool classes, workload assumptions and maturity stages, plus the assumptions and authority tiers added in later chapters.

## A.1 Components, Systems and Contracts

The platform has two planes. The **control plane** (C1 to C8) decides what is allowed and records what happened. The **execution plane** (E1 to E10) does the work. Both stay separate from the bank's **external systems** (S1 to S9), which remain the systems of record.

| ID | Component | Role |
| --- | --- | --- |
| C1 | Agent Registry | Which agents exist, their versions, owners and permitted tools |
| C2 | Policy Decision Service | Allow, deny or require approval, evaluated against effective-dated policy |
| C3 | Model Gateway | Routes model calls, pins versions, enforces fallbacks and spend limits |
| C4 | Prompt and Configuration Store | Versioned prompts, thresholds and routing rules |
| C5 | Evaluation Service | Offline and shadow evaluation against labeled cases |
| C6 | Trace and Observability Store | Spans, metrics and logs for every step |
| C7 | Decision Ledger | Immutable record of each decision with its evidence |
| C8 | Identity and Entitlements | Delegated principals, roles and line-of-business boundaries |
| E1 | Event Ingress | Receives claims, deduplicates and acknowledges |
| E2 | Workflow Orchestrator | Durable case state, clocks, retries and holds |
| E3 | Agent Runtime | Executes agent loops inside a bounded sandbox |
| E4 | Agent Harness | Instructions, output validation and step limits |
| E5 | Sandbox | Isolated execution with no direct network path to systems of record |
| E6 | Context and Retrieval Service | Entitlement-aware retrieval of policy and evidence |
| E7 | Memory Service | Case and customer memory with retention and erasure controls |
| E8 | Tool Gateway | The policy enforcement point for every action |
| E9 | Approval Service | Maker-checker queues and approval tokens |
| E10 | Customer Communications | Notices, letters and secure messages |

| ID | External system | Role |
| --- | --- | --- |
| S1 | Core banking ledger | The system of record for balances and credits |
| S2 | Card processor and network interface | Chargebacks and network messages |
| S3 | Dispute case management | The case system used by human teams |
| S4 | Fraud detection engine | Risk signals and alerts |
| S5 | Customer profile and KYC | Identity, status, restrictions |
| S6 | Policy and procedures repository | The source of policy text and effective dates |
| S7 | Customer messaging channels | Mail, secure message, email, SMS |
| S8 | Merchant evidence store | Receipts, delivery proof, merchant responses |
| S9 | Regulatory reporting and archive | Retention and examiner access |

Eight **contracts** fix the interfaces between them: K1 Case, K2 Evidence, K3 Decision Record, K4 Policy, K5 Tool, K6 Approval, K7 Line-of-Business Profile and K8 Deadline. K8 matters most in banking: it expresses a regulatory clock as data, so the orchestrator can count down, escalate and prove compliance.

## A.2 Tool Side-Effect Classes

Every tool in E8 belongs to one class. The class decides which controls apply.

| Class | Example | Required control |
| --- | --- | --- |
| Read | Fetch a transaction | Entitlement check for the requesting principal |
| Reversible write | Add a case note | Logged, idempotent |
| Committing | Post a provisional credit, file a chargeback | Binding policy decision at commit, approval above limits, idempotency key, ledger read-back |
| Irreversible or external | Send a regulatory notice | Committing controls plus content validation and a hold option |

## A.3 Workload Assumptions

All numbers below are **worked examples**. Replace them with your own.

| ID | Assumption | Value |
| --- | --- | --- |
| A1 | New disputes, steady state | 12,000 per day |
| A2 | New disputes, fraud surge (3 times steady) | 36,000 per day |
| A3 | Share of cases needing human approval | 18% |
| A4 | Approver capacity | 60 approvers, 20 decisions per hour, 8 hours: 9,600 per day |
| A5 | Agent steps per case | 9 on average |
| A6 | Regulatory clock | Determination or provisional credit within 10 business days (see [Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md)) |

The first stress test is already visible. A surge brings 36,000 disputes a day, and 18% of them is 6,480 approvals against a capacity of 9,600. Approval utilization is 6,480 / 9,600 = 67.5% before any absence or sickness. Lose a quarter of the approvers and capacity falls to 7,200, which pushes utilization to 90%. A queue that looked comfortable in testing becomes the bottleneck in the first real surge.

## A.4 Maturity Stages

| Stage | Name | What the agent may do |
| --- | --- | --- |
| 0 | Shadow | Proposes only. Humans decide. Outputs are compared to human outcomes. |
| 1 | Bounded autonomy | Acts on low-risk steps inside enforced limits. Humans approve everything above. |
| 2 | Supervised autonomy | Acts on most steps. Sampled review and automatic escalation on drift. |
| 3 | Managed autonomy | Acts across the workflow with continuous monitoring and tested rollback. |

No agent moves up a stage without evidence from the chapter that governs the relevant control.
## A.5 Further workload assumptions

Chapters after the first add assumptions as they need them. All are worked examples: replace them with your own figures.

| ID | Assumption | Where defined |
| --- | --- | --- |
| A7 | Case mix of 50% United States, 25% United Kingdom and 25% European Union | [Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md) |
| A8 | 40% of cases need a refund or provisional credit decision (4,800 a day at A1) | [Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md) |
| A9 | Model and tool cost of USD 0.045 per agent step | [Chapter 68](068-cost-of-one-resolved-dispute.md) |
| A10 | Approvers at USD 45 an hour, four minutes per approval (USD 3) | [Chapter 68](068-cost-of-one-resolved-dispute.md) |
| A11 | Review sample of 5% of cases at six minutes each (USD 4.50) | [Chapter 68](068-cost-of-one-resolved-dispute.md) |
| A12 | Platform and support cost of USD 90,000 a month | [Chapter 68](068-cost-of-one-resolved-dispute.md) |
| A13 | 3% of cases reopened at USD 12 each | [Chapter 68](068-cost-of-one-resolved-dispute.md) |
| A14 | Human handling cost of USD 8.50 per case without an agent | [Chapter 70](070-is-the-agent-fleet-worth-it.md) |
| A15 | 40% of released capacity turned into cash | [Chapter 70](070-is-the-agent-fleet-worth-it.md) |

## A.6 Authority tiers

| Tier | Amount band | Automatic for | Approval from | Extra conditions |
| --- | --- | --- | --- | --- |
| T0 | Band A (smallest) | Agent acting for an operations representative | None | Cumulative cap per customer and per beneficiary account per 30 days |
| T1 | Band B | None | Operations approver | Token bound to case, amount and expiry |
| T2 | Band C | None | Operations manager | Evidence summary cites the policy clause |
| T3 | Above C | None | Manager and finance delegate | Not proposable by an agent |

Bands are per business line and region in C2, so the book implies no currency or threshold. See [Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md).


---

[Previous: Chapter 70](070-is-the-agent-fleet-worth-it.md) | [Contents](README.md) | [Next: Appendix B](072-appendix-b-source-list.md)
