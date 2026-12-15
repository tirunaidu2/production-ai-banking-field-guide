# Chapter 2. The Agent Refunded a Scam Payment Nobody Authorized

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), agents *propose* actions, **C2 Policy Decision** decides whether each is allowed, denied or needs approval, **E9 Approval Service** runs maker-checker review, and **E8 Tool Gateway** commits to the core ledger (S1). This chapter changes C2, the K4 Policy contract, the K6 Approval contract and E8's enforcement behavior. It is the step from Stage 0 to Stage 1 (bounded autonomy).

## 2.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A fraud operations analyst reconciling the core ledger finds a refund of a customer's scam payment that is larger than the automatic limit for an operations representative. There is no approval record. The case history shows that the agent classified the claim as a scam, proposed full reimbursement, moved the case to "executing", and the refund posted two minutes later. The customer had already been told it was coming. A later review shows that three refunds on different customers' claims trace to the same beneficiary account.

| Item | Detail |
| --- | --- |
| Symptom | A posted refund in S1 exceeds the automatic limit and has no matching approval in E9 or decision record in C7 |
| Expected behavior | Any refund above the limit for the acting principal waits for an eligible second person, and nothing commits without that approval |
| Observed behavior | The refund committed without approval |
| Business exposure | Direct loss; a segregation-of-duties failure that audit will treat as a control gap; repetition at machine speed; refunds paid into a fraud ring; customer harm if a refund is later reversed |
| Urgency | High. Until the cause is known, treat every committing action as exposed |
| Accountable executive | The executive who owns payments fraud and financial controls over customer remedies, with the head of platform engineering |
| Components | C2, E8, E9, C7; contracts K4, K6 |

The obvious first move is to stop all refunds. In payments that move has a cost the logistics version of this problem does not: **the refund may be a legal obligation, on a clock that differs by country**. Section 2.3 sets out the clocks.

## 2.2 Diagnosis

Start from the ledger, not from the agent. The refund carries a reference and an idempotency key, which lead to the case and the action. Then rebuild four checkpoints.

1. **Proposal.** What did the agent propose, and what did C2 answer?
2. **Routing.** If C2 said *require approval*, did the case reach E9? If C2 said *allow*, why?
3. **Commit.** When E8 posted to S1, did it ask C2 again with the actual amount and which principal?
4. **Path.** Did any route reach S1 without passing E8?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Limit enforced only in the prompt | No C2 call exists for this action; the limit appears as instruction text | C6 traces; C4 prompt history |
| Check at proposal only | C2 decided on one amount, S1 posted another | C2 log versus S1 record |
| Wrong principal | C2 request names the platform workload identity, which holds broad rights | C2 request log; E8 credential issuance |
| Policy misconfiguration | C2 returned *allow* under a policy version with a higher limit than the published one | Policy repository history; K4 effective dates |
| Split refunds | Several refunds under the limit on one case, one customer or one beneficiary account whose total exceeds it | S1 ledger grouped by case, customer and beneficiary account |
| Bypass path | S1 record has no E8 audit entry | S1 access logs; credential inventory |
| Approval not bound to the action | Approval exists for a different amount, case or expired offer | E9 records; K6 expiry |

The first two causes are the most common in early deployments, because the quickest way to make an agent respect a limit is to tell it to. A model that complies 99.9% of the time will, at 12,000 disputes a day, still miss about 12 times a day if the limit lives only in its instructions. That figure is a **worked example** from assumption A1.

```sql
-- Credits in S1 with no matching gateway commit (bypass or missing record)
SELECT s1.credit_ref, s1.idempotency_key, s1.amount, s1.posted_at
FROM s1_credits s1
LEFT JOIN e8_commit_audit a ON a.idempotency_key = s1.idempotency_key
WHERE s1.posted_at >= :since AND a.idempotency_key IS NULL;

-- Commits where the commit-time decision was missing or not 'allow'
SELECT a.case_id, a.amount, a.committed_at, d.decision, d.principal
FROM e8_commit_audit a
LEFT JOIN c2_decisions d ON d.request_id = a.policy_request_id
WHERE a.committed_at >= :since AND (d.request_id IS NULL OR d.decision <> 'allow');
```

Run them for the whole period since the agent was enabled, not only for the reported case. A control failure found once is rarely unique. Group refunds by beneficiary account and device as well as by customer, because a ring that learns an automatic limit will stay under it. Pass any cluster to the financial crime team.

## 2.3 Prescriptive Solution

**Containment.** Set the automatic refund limit in C2 to zero for each region whose clock allows it, so every refund there needs a checker. This is a policy change that takes effect in seconds. Verify at the commit point by submitting a test refund through E8 with a principal that previously had automatic authority. If E8 posts it anyway, C2 is not on the commit path: disable the refund tool. Where the clock does not allow zero, narrow the limit instead and add approvers first.

**The banking constraint.** The clock differs by region. In the United States, Regulation E gives a bank 10 business days to finish an error investigation, and requires a provisional credit within that period if it cannot (12 CFR § 1005.11(c)). In the United Kingdom, an unauthorised payment must be refunded by the end of the next business day unless the firm has reasonable grounds to suspect fraud by the customer (Payment Services Regulations 2017, regulation 76), and Faster Payments scam reimbursement is due within five business days, with a stop-the-clock allowance for further information (Payment Systems Regulator, 2024). In the EU, the refund is due immediately or by the end of the next business day (European Union, 2015, Article 73). Stopping all refunds therefore breaches the clock within one business day in the UK and EU, and within ten in the US. Containment must be paired with approval capacity, and a zero limit is realistic only where the clock is measured in days.

Worked example, using A1 to A4 from [Chapter 1](001-banking-agent-operations-platform.md) and two added assumptions. A7: cases split 50% United States, 25% United Kingdom and 25% European Union, and UK and EU refunds are due the next business day while the US clock is ten business days. **A8: 40% of cases need a refund or provisional credit decision**.

| Scenario | Refunds needing approval per day | Due next business day (UK, EU) | Due in 10 business days (US) | Capacity per day | Utilization |
| --- | --- | --- | --- | --- | --- |
| Steady, containment on | 12,000 x 40% = 4,800 | 2,400 | 2,400 | 9,600 | 50% |
| Surge, containment on | 36,000 x 40% = 14,400 | 7,200 | 7,200 | 9,600 | 150% |

At 150% the queue grows by 4,800 a day, and the split matters more than the total. The 7,200 next-day refunds go first and take 75% of capacity, leaving 2,400 a day for 7,200 US refunds. The US backlog then grows by 4,800 a day: after five surge days it holds 24,000 refunds, which takes ten days to clear at 2,400 a day, so cases arriving on that fifth day reach the US clock. Containment that is safe in a quiet week becomes a clock risk in a surge, so the decision to hold must come with a plan to staff the approval queue and to **order it by time remaining on the K8 deadline**, not by arrival time.

**Durable fix.** Five parts, each closing one cause above.

1. **Authority as policy, not instruction.** Per action, business line and region, encode who may do what up to which limit, and who must approve above it, as effective-dated policy in C2. The model may be told the limits, but nothing depends on it obeying.
2. **Enforcement at commit.** E8 intercepts every committing call and asks C2 for a binding decision with the actual parameters. The proposal-time decision only routes work.
3. **Delegated principal.** E8 presents the person or role the agent acts for, never the platform's workload identity, which proves which component is calling and carries no business authority.
4. **Approvals bound to what was approved.** A token from E9 binds the case, action, a digest of the parameters, the approver and an expiry. Any change voids it.
5. **Cumulative limits.** C2 also evaluates totals per case, per customer per period, per beneficiary account and per business line per day, which closes splitting by individuals and by rings.

| Tier | Amount band | Automatic for | Approval from | Extra conditions |
| --- | --- | --- | --- | --- |
| T0 | Band A (smallest) | Agent acting for an operations representative | None | Cumulative cap per customer and per beneficiary account per 30 days |
| T1 | Band B | None | Operations approver | Token bound to case, amount and expiry |
| T2 | Band C | None | Operations manager | Evidence summary cites the policy clause |
| T3 | Above C | None | Manager and finance delegate | Not proposable by an agent |

Bands are per business line and region in C2, so the book implies no currency or threshold.

**Classification is a decision too.** Whether a claim is an unauthorised payment, an authorised push payment scam or first-party misuse decides which clock and which reimbursement rule apply. C2 treats the agent's class as a proposal. A person confirms it before any refund above T0, and a beneficiary account linked to more than one claim routes the case to the financial crime queue from [Chapter 1](001-banking-agent-operations-platform.md) instead of refunding it automatically.

**Trade-offs.** A second policy call adds latency on the commit path, and C2 becomes a dependency for every commit, so the design **fails closed**: commits queue durably in E2 and an alert fires. Approval volume rises, which the queue ordering above addresses. A wrong limit in C2 is enforced perfectly, so policy needs tests and review.

**Residual risk.** The fix proves an eligible approver approved. It does not prove the approver read the evidence, which is a Part VI problem. Tools that move money but are classified as *read* bypass the whole design, so every tool must carry a side-effect class ([Chapter 1](001-banking-agent-operations-platform.md), section 1.3).

**The leadership decision.** Approve the tier table and cumulative limits for each committing action. Assign policy content to risk and compliance and the enforcement mechanism to platform engineering. Decide the honor-or-reverse rule for refunds already posted, region by region. Mandate fail-closed behavior and accept the availability cost.

## 2.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Set the automatic limit by region (zero where the clock allows) and verify at E8; add approver capacity and deadline-ordered queueing | Platform with operations | A test refund is refused without a token; queue ordered by K8 |
| 2 | Reconcile every refund since enablement, grouped by beneficiary account | Workflow team with finance | Each S1 refund matches an authorization or is on the remediation list |
| 3 | Tool inventory: classify every tool by side-effect class | Workflow teams | No committing tool lacks a policy action |
| 4 | Binding commit-time authorization with actual parameters | Platform | Gateway contract tests pass |
| 5 | Parameter-bound approval tokens | Platform | Mismatched or expired tokens refused |
| 6 | Tier table and cumulative limits in C2 with policy tests | Risk and compliance | Test suite passes; version effective-dated |
| 7 | Remove limits from prompts as an enforcement mechanism | Workflow team | Prompt diff reviewed; evaluation unchanged |
| 8 | Restore tiered limits one business line at a time | Accountable owner | Section 2.5 criteria met |

Roll out E8 enforcement in **observe mode** first: it computes the binding decision and logs what it would have refused while containment still protects production. Switch to enforce mode once logs show no unexpected refusals. If enforcement refuses a legitimate commit, the case is held durably in E2, not lost.

```yaml
# C2 policy tests: provisional credits, business line A, version 2026-12-01
- name: band A automatic within cumulative cap
  request: { principal_role: ops_representative, action: ledger.provisional_credit, amount_band: A, customer_30d_total_band: A }
  expect: allow
- name: band B requires operations approver
  request: { principal_role: ops_representative, action: ledger.provisional_credit, amount_band: B }
  expect: { result: require_approval, approver_roles: [operations_approver] }
- name: above band C is not proposable by an agent
  request: { principal_role: agent_for_ops_representative, action: ledger.provisional_credit, amount_band: above_C }
  expect: deny
- name: workload identity holds no business authority
  request: { principal_role: platform_workload, action: ledger.provisional_credit, amount_band: A }
  expect: deny
```

| Gateway contract test | Expected result |
| --- | --- |
| Band B refund, no token | Refused: approval required |
| Token issued for band A, call for band B | Refused: parameters changed |
| Expired token | Refused |
| Token from an ineligible approver | Refused |
| Policy service unavailable | Refused and held (fail closed) |
| Two band A refunds exceeding the cumulative cap | Second one refused or routed to approval |
| Direct call to S1 from inside the sandbox | Network refused; no credential available |

## 2.5 Verification

1. Run the policy tests in continuous integration for every policy change.
2. Run the gateway contract tests against every E8 release.
3. Replay the last 90 days of posted refunds through C2 using the policy versions in force at the time, and report any commit that would have been denied or needed a token it did not have.

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Unauthorized commits in replay | 90-day replay | Zero after remediation |
| Commit-time enforcement coverage | Share of committing calls with a binding C2 decision | 100% |
| Parameter binding | Share of approval-required commits whose token digest matches the call | 100% |
| Bypass paths | S1 refunds with no E8 commit record | Zero |
| Fail-closed behavior | Contract test with C2 unavailable | No commit |
| Refunds within the clock | Share posted within the K8 deadline for the claim's regime and region | At or above the service objective |

Sign-off evidence: reviewed policy version signed by risk and compliance, gateway test results signed by platform engineering, the replay report, the remediation list with each honor-or-reverse decision, and proof that the daily S1-to-C7 reconciliation alerts on a seeded mismatch. After release, alert on any S1 refund without an E8 record, any commit whose decision was not *allow* or covered by a valid token, and approval queue age against K8.

## 2.6 Regulatory Lens

- **Regulation E error resolution (Cited).** A bank must investigate promptly and determine whether an error occurred within 10 business days of a notice. If it cannot finish in that time, it may take up to 45 days, provided it provisionally credits the amount within the 10 business days and tells the customer within two business days after crediting. Certain transfers extend the 45 days to 90 (12 CFR § 1005.11(c)). Checked 11 December 2026.
- **What this means for design.** The credit tool cannot simply be switched off. Authority limits and the clock must be engineered together.
- **What an examiner or auditor will ask for.** Who authorized each credit and under what limit; evidence that the control operated on every credit, not on a sample; and how the bank knows no path bypasses the gateway.

Scope note: Regulation E covers consumer electronic fund transfers, which includes debit card transactions. Credit card disputes fall under the billing error rules of Regulation Z (12 CFR § 1026.13), which run on billing cycles instead: resolution takes two complete billing cycles, counted as actual cycles after the notice arrives. The BAOP runs both paths, and K8 carries the clock that applies to each case. This chapter uses the Regulation E path. Checked 11 December 2026.

Regional clocks (Cited). The same claim runs on a different clock in each region. The table lists the rules this chapter relies on; the Regional Regulatory Atlas holds the full set and the status of each source. Checked 11 December 2026.

| Region | Rule and status | What it changes here |
| --- | --- | --- |
| United States | Regulation E: 10 business days to determine, then a provisional credit if it takes longer. Credit cards fall under Regulation Z, which runs on billing cycles | Zero-limit containment is possible if approver capacity is added first |
| United Kingdom | Unauthorised payments are refunded by the end of the next business day unless there are reasonable grounds to suspect fraud (Payment Services Regulations 2017, regulation 76). Faster Payments scam reimbursement, in force since 7 October 2024: five business days with a stop-the-clock allowance, outcome within 35 business days, cap of 85,000 pounds (Payment Systems Regulator, 2024) | No zero limit. Using the fraud-suspicion path is a recorded human decision |
| European Union | Refund immediately or by the end of the next business day. The sole exception is reasonable grounds to suspect customer fraud, notified in writing to the authority (European Union, 2015, Article 73). A 2026 Court of Justice ruling, Tukowiecka (C-70/25), says gross negligence does not justify delay (secondary: Chambers and Partners, 2026) | The agent never invokes the fraud exception on its own |
| Australia | Scams Prevention Framework Act in force since 21 February 2025 with six principles; draft codes published 28 May 2026; full effect scheduled for 31 March 2027 (secondary: Norton Rose Fulbright, 2025; Clayton Utz, 2026) | Design to the principles now and confirm clocks when the codes are final |
| Singapore | Shared Responsibility Framework effective 16 December 2024, with a real-time fraud surveillance duty from 16 June 2025 (Monetary Authority of Singapore, 2024) | Treat the hold step as seriously as the refund step |
| India | RBI circular of 6 July 2017: zero customer liability where the bank is at fault; limited liability depends on how late the customer reports; the credit is value-dated to the transaction date (Reserve Bank of India, 2017) | The customer's reporting delay is an input to K8 |

This section is orientation, not legal advice. Confirm the rule that applies to the specific product and rail with counsel.

## 2.7 Leadership Directive

> **Directive: no committing action without a binding policy decision at the point of commit.**
>
> **Owner:** Head of platform engineering for enforcement; the executive accountable for financial controls for policy content.
>
> **Deliver:**
>
> 1. Within 24 hours: automatic refund limits set by region (zero where the clock allows) and verified at E8, with approver capacity and deadline-ordered queueing in place before the next surge; reconciliation of every refund since enablement, grouped by beneficiary account.
> 2. Within one release cycle: binding commit-time authorization using actual parameters and the delegated principal, parameter-bound approval tokens, fail-closed behavior.
> 3. Before restoring automatic limits: an approved tier table with cumulative limits, encoded in C2 with passing tests.
>
> **Escalate immediately if:** any committing tool can reach S1 without passing E8; any authority limit is found enforced only in a prompt; the replay finds unauthorized commits beyond the reported case; approval queue age threatens the K8 deadline for any case; or refunds cluster on one beneficiary account.


---

[Previous: Chapter 1](001-banking-agent-operations-platform.md) | [Contents](README.md) | [Next: Chapter 3](003-model-risk-agents-out-of-scope.md)
