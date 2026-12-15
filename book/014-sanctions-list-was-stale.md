# Chapter 14. The Sanctions List Was Stale

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), S5 Customer Profile and KYC holds identity and restrictions, S4 raises alerts, and E1 brings events into the platform. This chapter adds a versioned sanctions list as a controlled data source, and fixes where the agent may and may not decide on a screening match. It changes E6, E8 and C2 for the screening step and applies from Stage 1. Part VIII returns to the capacity side of screening.

## 14.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

The screening service loads its list once a day at 02:00. A new designation is published at 09:00. At 11:00 a payment to a newly designated beneficiary reaches the platform. Screening runs against the 02:00 snapshot and finds no match. A second problem sits beside it: the agent had cleared the same name against an older list thirty days earlier and the clearance was cached, so the platform never looks again.

| Item | Detail |
| --- | --- |
| Symptom | A payment to a designated party passes screening because the list or the cached clearance is out of date |
| Expected behavior | Screening runs against the list version in force at the time of the payment, clearances expire when the list changes, and only a deterministic engine and a person decide on a potential match |
| Observed behavior | A daily snapshot and a cached clearance hid a new designation |
| Business exposure | A prohibited transaction; a sanctions breach; enforcement action; remediation of every payment in the stale window |
| Urgency | Critical |
| Accountable executive | The head of sanctions compliance, with the head of platform engineering |
| Components | S4, S5, E1, E6, E8, C2, C7 |

## 14.2 Diagnosis

Ask four questions.

1. **Version.** Which list version did screening use, and what was its publication time?
2. **Lag.** How long after publication did that version reach the engine?
3. **Cache.** Is any result, including a clearance, reused after the list changes?
4. **Judge.** Who or what decided that a potential match was not a match: a deterministic engine, a person or the agent?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Batch loading | List load time is later than publication time | Screening engine load logs |
| Cached clearance | A "no match" result reused across list versions | Screening cache; C7 records |
| No version recorded | Results carry no list version | C7 decision record |
| Agent cleared a match | The agent's output, not the engine's, set the result to no match | C6 traces |
| Delta not re-screened | A list change did not trigger a re-screen of customers and open payments | Screening job history |

The fourth cause is a design error. Whether a name is a true match on a sanctions list is a regulated judgment, and a language model must not make it alone.

## 14.3 Prescriptive Solution

**Containment.** Reload every list now. Re-screen payments and customers processed since the last list version known to be in force, and hold anything not yet released. Disable cached clearances.

**Durable fix.** Five parts.

1. **Lists as versioned data.** Each list is ingested from its official source with a publication time, a content hash and a version identifier. The list of regimes, the sources and the owner are recorded.
2. **Event-driven updates.** A new publication loads within minutes and triggers a delta re-screen of customers and open payments against only what changed.
3. **Expiring clearances.** A clearance is valid for one list version. A new version invalidates it.
4. **The engine decides, the agent assists.** A deterministic screening engine sets match thresholds and results. For a potential match, the agent may assemble evidence for a person. It never clears or releases.
5. **Fail closed.** If the list in use is older than the agreed age, payments hold, with approved holding text, until a fresh list loads. Every screening result records the list version.

Worked example. Assume 500,000 payments a day, spread evenly. A designation published at 09:00 and loaded at 02:00 the next day leaves 17 hours exposed, and 500,000 x 17 / 24 is about 354,000 payments screened against a list that lacked the name. With a 15-minute update, the exposure is 500,000 x 0.25 / 24, about 5,200 payments, and fail-closed holding covers even those if the age limit is set below 15 minutes.

**Trade-offs.** Event-driven updates and delta screening need engineering and capacity, and fail-closed holding can delay legitimate payments when a source is late. Keeping the agent out of the clearance decision lowers automation in the review path.

**Residual risk.** The official source can be wrong or late, and name matching is imperfect. Governance of thresholds and testing of the engine with seeded names are part of the control.

**The leadership decision.** Set the maximum list age. Approve fail-closed holding and its customer wording. Confirm that the agent never clears or releases a potential match.

## 14.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Re-screen processed and pending payments and customers since the last known good list | Sanctions compliance with platform | Every item re-screened, exceptions reviewed |
| 2 | Disable cached clearances | Platform | No result reused across list versions |
| 3 | Ingest lists as versioned data with time and hash | Platform | Every list has a version record |
| 4 | Add event-driven loading and delta re-screening | Platform | New designation tested end to end |
| 5 | Restrict the agent to evidence assembly on potential matches | Platform with compliance | Agent cannot set or change a screening result |
| 6 | Add fail-closed holding based on list age | Platform | Seeded stale list triggers holds |

## 14.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Update lag | Time from publication to list in use | Inside the agreed maximum, every time |
| Seeded designation | A planted name is blocked after loading | Yes |
| Clearance expiry | Clearances carried across list versions | Zero |
| Version recording | Screening results with a list version | 100% |
| Agent boundary | Agent changes to a screening result | Zero |

Sign-off evidence: the list inventory with sources and owners, the seeded designation test, the stale-list test, and the re-screen report. After release, run a seeded designation every week.

## 14.6 Regulatory Lens

- **Program adequacy is judged (Cited).** The US Treasury's sanctions enforcement guidelines list the existence, nature and adequacy of a risk-based compliance program as a general factor in an enforcement response, and remedial steps such as new internal controls as another (31 CFR Part 501, Appendix A, sections III.E and III.F). The guidelines do not use the word screening, so the control design is a matter of judgment. Checked 11 December 2026.
- **What this means for design.** A stale list, a cached clearance and an agent clearing matches are the kind of weaknesses a program review looks for, and the recorded list version is the evidence you will need.
- **What an examiner or auditor will ask for.** The list sources and update times, the version used for each screening, and who decided on each potential match.

The UK, the EU, the UN and other authorities each publish their own lists and rules. Confirm which lists and thresholds apply to each entity with counsel. This section is orientation, not legal advice.

## 14.7 Leadership Directive

> **Directive: no payment is screened against anything but the current, versioned list, and no agent clears a potential match.**
>
> **Owner:** Head of sanctions compliance for lists and thresholds; head of platform engineering for the engine and updates.
>
> **Deliver:**
>
> 1. Within 24 hours: lists reloaded, cached clearances disabled, and processed and pending items re-screened.
> 2. Within one release cycle: versioned lists, event-driven loading, delta re-screening and fail-closed holding.
> 3. Before the next scheduled list change: a seeded designation test passed.
>
> **Escalate immediately if:** a payment is found screened against a stale list; a screening result has no list version; or an agent output changed a screening result.


---

[Previous: Chapter 13](013-agent-remembers-erased-data.md) | [Contents](README.md) | [Next: Chapter 15](015-customers-merged-and-split.md)
