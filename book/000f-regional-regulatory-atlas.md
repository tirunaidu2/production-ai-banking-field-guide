# Regional Regulatory Atlas: One Platform, Six Clocks

The book now covers the United States, United Kingdom, European Union, Australia, Asia (Singapore and India) and Africa (South Africa and Nigeria). The same dispute, scam claim or suspicious alert runs on a different clock in each. The platform's K8 Deadline contract must therefore express the clock as data (hours, business days, billing cycles) per jurisdiction, product and rail, never as a constant in code.

Every rule below was opened and checked on 11 December 2026. Rows that rest on a law-firm or press summary, and not on the primary text, are marked **(secondary)**. Confirm each against the primary text and with counsel before you rely on it.

| Region | Rule and status | Clock or duty | What the platform must do |
| --- | --- | --- | --- |
| United States | Regulation E, 12 CFR 1005.11; Regulation Z, 12 CFR 1026.13 | Determine within 10 business days, or provisionally credit and finish within 45 days (debit). Two complete billing cycles (credit card). | K8 holds both clocks; the provisional credit path stays available ([Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md)) |
| United States | Model risk guidance SR 26-2, issued 17 April 2026 | Excludes generative and agentic AI from scope but expects firm governance | Agent Assurance Standard ([Chapter 3](003-model-risk-agents-out-of-scope.md)) |
| United Kingdom | Payment Services Regulations 2017, regulation 76 | Refund an unauthorised payment by the end of the next business day, unless the provider has reasonable grounds to suspect customer fraud | The credit path must be near-automatic. A zero-limit containment is not available |
| United Kingdom | Faster Payments APP scam reimbursement, in force 7 October 2024 | Reimburse within five business days of a claim, with a stop-the-clock provision; outcome within 35 business days; cap of 85,000 pounds per claim | The agent classifies scam type, but a person confirms the reimbursement exceptions |
| United Kingdom | PRA SS1/23, effective 17 May 2024 | Five model risk principles, applied in full to AI and machine learning models that meet the definition | Same challenge function as [Chapter 3](003-model-risk-agents-out-of-scope.md), anchored to SS1/23 |
| United Kingdom | Proceeds of Crime Act 2002 consent regime **(secondary)** | Seven working days for a consent decision; if refused, a 31-day moratorium that a court can extend up to 217 days | A hold action in the tool gateway that no agent can override |
| European Union | PSD2 Article 73 | Refund an unauthorised payment immediately, and no later than the end of the next business day. The one exception is reasonable grounds to suspect customer fraud, reported in writing to the national authority | The agent may never invoke the fraud exception alone |
| European Union | CJEU judgment C-70/25 **(secondary)** | Alleged gross negligence by the customer does not justify delaying the refund | Negligence assessment runs after the refund, not before |
| European Union | DORA, applying since 17 January 2025 | Initial notice of a major ICT incident within 4 hours of classifying it, and no later than 24 hours from discovery **(secondary)** | Incident classification feeds the regulator clock (Part X) |
| European Union | AI Act, as amended by the Digital Omnibus (in force 27 July 2026) **(secondary)** | High-risk obligations for Annex III systems now apply from 2 December 2027, with credit assessment named in Annex III | Classify each agent use case; confirm with counsel whether fraud or AML uses fall inside Annex III |
| Australia | APRA CPS 230, commenced 1 July 2025; amendments commence 1 July 2026 | Identify critical operations, set tolerance levels, manage material service providers | The platform and its model provider are candidates for critical operation and material provider status (Part IX) |
| Australia | Scams Prevention Framework Act 2025 **(secondary)** | Principles to govern, prevent, detect, report, disrupt and respond; draft banking code released 28 May 2026 with full effect scheduled for 31 March 2027 | Scam detection and disruption evidence, not only refund handling |
| Australia | AUSTRAC suspicious matter reports, reforms effective 31 March 2026 | Three business days after forming the suspicion; 24 hours if it relates to terrorism financing | A suspicion timestamp in the case record and a hard deadline in K8 |
| Singapore | MAS Shared Responsibility Framework, effective 16 December 2024 | Banks and telcos share losses from covered phishing scams if they breach their duties; real-time fraud surveillance duty from 16 June 2025 **(secondary)** | Duty-compliance evidence per case |
| Singapore | MAS Guidelines on AI Risk Management, issued 7 October 2026 | Apply to all financial institutions and all forms of AI, including agents; materiality by impact, complexity and reliance; third-party AI does not transfer accountability **(secondary)** | Inventory, materiality tiers and oversight as in [Chapter 3](003-model-risk-agents-out-of-scope.md) |
| India | RBI circular on limiting customer liability, 6 July 2017 | Zero liability where the bank is at fault; limited liability for third-party breaches depending on how fast the customer reports | Timestamp the customer's report; liability is a function of reporting delay |
| South Africa | POPIA section 71 **(secondary)** | A decision with legal or substantial effects may not rest solely on automated processing, subject to exceptions, and the person must be able to make representations | A human decision point and a representation channel on adverse outcomes |
| Nigeria | CBN draft guidelines on APP fraud, published November 2025 **(secondary)** | Draft: acknowledge within 24 hours; investigate within 14 working days; refund within 48 hours of concluding; customer reports within 72 hours | Treat as pending. Confirm whether a final version has been issued |
| Global | FATF Recommendation 20 | Report suspicions promptly to the financial intelligence unit, including attempted transactions, whatever the amount | Attempted and blocked transactions enter the same alert queue |

## What the atlas changes in the design

1. **The clock becomes jurisdiction-aware.** K8 carries a unit (hours, business days, billing cycles), a start event, a pause rule and an owner of the calendar, so the same case can hold more than one clock.
2. **Containment by freezing credits fails in next-business-day regimes.** In the UK and EU, an unauthorised-payment refund is due by the end of the next business day. [Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md)'s zero-limit containment still works in the United States 10-day regime, but elsewhere the fix has to be tiered limits and approver capacity from day one.
3. **Suspicion is a human judgment with a legal exception attached.** The EU fraud exception, the UK consent regime and the AUSTRAC suspicion clock all start from a person forming a suspicion. The agent can surface evidence. It cannot form or communicate the suspicion.
4. **Disclosure is controlled.** Several regimes restrict telling a customer that a report exists (tipping off). The communications service (E10) needs a content gate that blocks any notice drawn from a financial-crime case.
5. **Model governance differs by region.** The United States guidance leaves agents outside its scope, the UK applies SS1/23 to AI models that meet its definition, and Singapore's new guidelines name agents explicitly. One Agent Assurance Standard has to satisfy the strictest regime the bank operates in.

---

[Previous: Book blueprint](000e-book-blueprint.md) | [Contents](README.md) | [Next: Chapter 1](001-banking-agent-operations-platform.md)
