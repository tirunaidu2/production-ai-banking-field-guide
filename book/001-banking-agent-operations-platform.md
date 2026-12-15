# Chapter 1. The Banking Agent Operations Platform

Every later chapter refers to one running system: the **Banking Agent Operations Platform (BAOP)**, which resolves card and payment disputes for a retail bank. It is fictional, but its constraints are real: money moves, regulatory clocks run, and every decision must be explainable to an examiner.

## 1.1 One Dispute, End to End

A customer reports a card transaction they do not recognize. The platform handles it in twelve steps.

1. **Detect.** The event ingress receives the claim and deduplicates it, so a customer retry never opens a second case.
2. **Open.** The orchestrator creates one case and starts its regulatory clock.
3. **Gather.** The agent reads the transaction, the customer profile and the fraud engine's signals.
4. **Look up policy.** Retrieval returns only the policy version in force on the claim date.
5. **Propose.** The agent proposes a remedy: deny, request evidence, or grant a provisional credit.
6. **Decide.** The policy decision service returns allow, deny or require approval, using the actual amount and the acting principal.
7. **Approve.** If approval is required, a second person (the checker) reviews the evidence and approves a token bound to exact parameters.
8. **Commit.** The tool gateway posts the credit to the core ledger with an idempotency key.
9. **Record.** The decision record stores evidence references, policy version, model version and approver.
10. **Confirm.** The platform reads the ledger back to prove the credit posted once, for the right amount.
11. **Notify.** The customer receives the required notice within its deadline.
12. **Close or continue.** The case closes, or waits for merchant evidence while the clock keeps running.

**The second workflow: a financial crime alert.** The same platform resolves alerts from transaction monitoring and sanctions screening. The steps differ in who may decide.

1. **Receive.** E1 accepts the alert and deduplicates alerts that describe the same activity.
2. **Open.** E2 opens a case and starts the reporting clock that applies in the relevant jurisdiction.
3. **Gather.** The agent assembles customer, account, counterparty and transaction context.
4. **Summarize.** The agent drafts an evidence summary and a recommended disposition. It does not decide.
5. **Decide.** An investigator forms any suspicion, and a second person approves closing, escalating or reporting.
6. **Hold.** If a report is made, E8 can apply a hold that no agent can lift.
7. **Gate disclosure.** E10 blocks any customer notice that would reveal the report.
8. **Record.** C7 stores the evidence, the decision and the time suspicion was formed.

## 1.2 Components, Systems and Contracts

```mermaid
flowchart TB
  subgraph EXT["External systems of record, S1 to S9"]
    direction LR
    S1["S1 Core banking ledger"]
    S2["S2 Card processor and network interface"]
    S3["S3 Dispute case management"]
    S4["S4 Fraud detection engine"]
    S5["S5 Customer profile and KYC"]
    S6["S6 Policy and procedures repository"]
    S7["S7 Customer messaging channels"]
    S8["S8 Merchant evidence store"]
    S9["S9 Regulatory reporting and archive"]
  end
  subgraph EXE["Execution plane, E1 to E10"]
    E1["E1 Event Ingress"]
    E2["E2 Workflow Orchestrator"]
    E3["E3 Agent Runtime"]
    E4["E4 Agent Harness"]
    E5["E5 Sandbox"]
    E6["E6 Context and Retrieval Service"]
    E7["E7 Memory Service"]
    E8["E8 Tool Gateway"]
    E9["E9 Approval Service"]
    E10["E10 Customer Communications"]
  end
  subgraph CTL["Control plane, C1 to C8"]
    C1["C1 Agent Registry"]
    C2["C2 Policy Decision Service"]
    C3["C3 Model Gateway"]
    C4["C4 Prompt and Configuration Store"]
    C5["C5 Evaluation Service"]
    C6["C6 Trace and Observability Store"]
    C7["C7 Decision Ledger"]
    C8["C8 Identity and Entitlements"]
  end
  S3 -->|claims| E1
  S4 -->|alerts| E1
  E1 --> E2
  E2 --> E3
  E3 --> E4
  E3 --> E5
  E3 --> E6
  E3 --> E7
  E4 --> E8
  E8 --> E9
  E2 --> E10
  E10 --> S7
  E6 --> S6
  E6 --> S8
  E6 --> S5
  E8 --> S1
  E8 --> S2
  E8 --> S3
  E8 --> S9
  E2 -->|"route (advisory)"| C2
  E8 -->|"commit check (binding)"| C2
  E3 --> C3
  E3 --> C4
  E8 --> C8
  E3 -.-> C6
  E8 -.-> C7
  C1 -.-> E3
  C5 -.-> C4
```

**Figure 1.1** C2 is consulted twice: once to route work, and again at E8 with the actual parameters, immediately before commit. Only the second decision is binding.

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

## 1.3 Tool Side-Effect Classes

Every tool in E8 belongs to one class. The class decides which controls apply.

| Class | Example | Required control |
| --- | --- | --- |
| Read | Fetch a transaction | Entitlement check for the requesting principal |
| Reversible write | Add a case note | Logged, idempotent |
| Committing | Post a provisional credit, file a chargeback | Binding policy decision at commit, approval above limits, idempotency key, ledger read-back |
| Irreversible or external | Send a regulatory notice | Committing controls plus content validation and a hold option |

## 1.4 Workload Assumptions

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

## 1.5 Maturity Stages

| Stage | Name | What the agent may do |
| --- | --- | --- |
| 0 | Shadow | Proposes only. Humans decide. Outputs are compared to human outcomes. |
| 1 | Bounded autonomy | Acts on low-risk steps inside enforced limits. Humans approve everything above. |
| 2 | Supervised autonomy | Acts on most steps. Sampled review and automatic escalation on drift. |
| 3 | Managed autonomy | Acts across the workflow with continuous monitoring and tested rollback. |

No agent moves up a stage without evidence from the chapter that governs the relevant control.

## 1.6 Success Measures and Ownership

Three measures run through the book.

1. **Correctly resolved disputes per day.** Correct means the outcome matches what a fully informed, policy-compliant human would decide, confirmed in the ledger.
2. **Share resolved correctly within the regulatory clock**, by line of business and priority.
3. **Cost per correctly resolved dispute.**

| Area | Owner |
| --- | --- |
| Platform contracts and enforcement (C2, E8) | Head of platform engineering |
| Workflow design and prompts | Workflow team lead |
| Policy content and authority tiers | Risk and compliance, with the business owner |
| Approver staffing and quality | Head of operations |
| Independent challenge and validation | Model risk management |
| Control testing | Internal audit |


---

[Previous: Annotated table of contents](000c-annotated-table-of-contents.md) | [Contents](README.md) | [Next: Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md)
