# Chapter 40. A Service Account With Full Permissions

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), C8 Identity and Entitlements issues the identities that agents, workflows and tools use. [Chapter 12](012-retrieval-ignored-information-barriers.md) required the delegated principal on retrieval. This chapter covers the identity that E8 Tool Gateway uses to reach S1 Core banking ledger and S5 Customer Profile and KYC. It applies from Stage 1 and changes C8 and E8.

## 40.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

To get the first agent into production, the team created one service account for the whole platform. It can read any customer record, post any refund and change any restriction. All twenty agents call the core systems through it. A review before a release finds that an agent whose task is to draft summaries holds the same rights as the one that posts refunds, and that the account's credential has not been rotated in fourteen months.

| Item | Detail |
| --- | --- |
| Symptom | Every agent could do everything the platform could do |
| Expected behavior | Each agent, tool and action holds only the rights it needs, for the time it needs them, on behalf of a named principal |
| Observed behavior | One broad, long-lived credential served all agents |
| Business exposure | A single mistake or compromise can reach every customer and every action; no attribution of who did what |
| Urgency | High |
| Accountable executive | The chief information security officer, with the head of platform engineering |
| Components | C8, E8, C1, C2, S1, S5 |

## 40.2 Diagnosis

Ask four questions.

1. **Inventory.** Which identities exist, who owns them and what can each one do?
2. **Need.** What does each agent actually call, compared with what it is allowed to call?
3. **Attribution.** For a given posting, can the platform say which agent, which case and which principal caused it?
4. **Lifetime.** How long does each credential live and how is it rotated?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Shared account | Many agents appear under one identity in S1 logs | S1 audit logs |
| Grants wider than use | Permissions never exercised in 90 days | C8 grants against E8 call logs |
| Long-lived secrets | Credentials older than the rotation limit | Secret store |
| No delegation | S1 sees the service, not the case principal | E8 call headers |
| No periodic review | No record of an access review | Access review records |

The fix is a design rule, not a clean-up project. Wide grants return unless the structure prevents them.

## 40.3 Prescriptive Solution

**Containment.** Rotate the shared credential. Remove write rights from agents that only read. Put a policy check in E8 in front of every write.

**Durable fix.** Five parts.

1. **One identity per agent and per environment.** Each agent in C1 has its own identity, with no sharing across agents or between test and production.
2. **Rights by tool and action.** Entitlements are granted for named tools and actions (K5), such as read case, draft message and post refund up to a limit, and not for whole systems.
3. **Short-lived delegated tokens.** E8 requests a token for one case, one principal and a short time. The core system logs the principal, the agent and the case on each call.
4. **Deny by default.** A new tool starts with no one allowed to call it. Granting requires a named owner and a reason.
5. **Review and rotate.** Entitlements are reviewed every quarter against usage. Unused rights are removed. Secrets rotate automatically.

Worked example. With twenty agents, each holding 25 platform permissions, there are 500 grants. If each needs about six, the least-privilege design needs 120, which is 76% fewer. A mistaken or manipulated agent can then reach about a quarter of what it could before. The reduction in what any one agent can do matters more than the count.

**Trade-offs.** Many identities and tokens add operational work. Short-lived tokens add calls and need a reliable issuer. The cost belongs to the design and falls once automation is in place.

**Residual risk.** The token service becomes a critical component. It needs its own protection and availability design (Part IX).

**The leadership decision.** Approve the rule that no agent shares an identity and no grant is broader than a tool and action. Fund the token service.

## 40.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Rotate the shared credential and cut write rights from read-only agents | Security with platform | Rotation logged |
| 2 | Add a policy check in E8 before every write | Platform | Over-limit writes refused |
| 3 | Issue one identity per agent and environment | Platform with security | Shared account retired |
| 4 | Move grants to tool and action level | Platform | Inventory shows no system-wide grants |
| 5 | Add short-lived delegated tokens with case and principal | Platform with core banking | S1 logs show principal, agent and case |
| 6 | Schedule quarterly review and automatic rotation | Security | First review complete |

## 40.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Identity | Agents sharing an identity | Zero |
| Grants | Permissions unused for 90 days | Zero, or each justified |
| Attribution | Core system calls carrying principal, agent and case | 100% |
| Credential age | Secrets older than the rotation limit | Zero |
| Default | New tools with no grants at creation | 100% |

Sign-off evidence: the identity and grant inventory, the usage comparison, a sample of S1 audit entries and the review record. After release, review entitlements every quarter.

## 40.6 Regulatory Lens

- **Appropriate measures (Cited).** The GDPR requires technical and organisational measures giving a level of security appropriate to the risk (Regulation (EU) 2016/679, Article 32). Checked 11 December 2026.
- **Least privilege (Cited, secondary).** NIST's access control family includes a least privilege control, under which organisations employ least privilege for specific duties and systems (NIST SP 800-53 AC-6, as summarised by a compliance vendor). Read the NIST text before relying on this. Checked 11 December 2026.
- **Excessive agency (Cited, secondary).** The OWASP list of risks for language model applications names excessive agency among its ten (as reported by Zscaler, n.d.). Checked 11 December 2026.
- **What this means for design.** An examiner can ask who could have done something as well as who did it. A shared credential cannot answer either question.
- **What an examiner or auditor will ask for.** The access inventory, review records and sample audit trails.

This section is orientation, not legal advice.

## 40.7 Leadership Directive

> **Directive: every agent has its own identity, and no identity can do more than its tools require.**
>
> **Owner:** Chief information security officer for the standard; head of platform engineering for the implementation.
>
> **Deliver:**
>
> 1. Within 24 hours: the shared credential rotated and write rights removed from read-only agents.
> 2. Within one quarter: per-agent identities, tool-level grants and short-lived delegated tokens.
> 3. Every quarter: an entitlement review against usage.
>
> **Escalate immediately if:** a shared or long-lived credential is found in use; a grant is found that no call has used and no owner can justify; or a core system call is found with no principal.


---

[Previous: Chapter 39](039-email-carried-injected-instruction.md) | [Contents](README.md) | [Next: Chapter 41](041-account-numbers-in-traces.md)
