# Chapter 17. The Agent Misread the Amount on a Scanned Statement

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), customers and merchants attach documents to claims (contract K2 Evidence), E3 Agent Runtime reads them with a vision or extraction step, and E8 Tool Gateway guards committing actions against S1. This chapter changes how document-derived values are allowed to drive money. It applies from Stage 1.

## 17.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

A customer uploads a photographed bank statement to support a claim. The statement shows 1.250,00, in the European format meaning one thousand two hundred fifty. The extraction step reads 1,250.00 correctly in one case, and in another reads 1.250,00 as 1.25. The agent proposes a refund of 1.25 where the claim was for 1,250. In a third case, a dark scan turns 8 into 3 and the agent approves a credit of 3,000 for a claim of 8,000. Nobody notices until the customer complains.

| Item | Detail |
| --- | --- |
| Symptom | An amount, date or payee extracted from a document is wrong, and the agent acts on it |
| Expected behavior | A value from a document is a claim to be checked against the ledger and a second extraction, and no committing action rests on it alone |
| Observed behavior | The model's reading of an image drove a refund amount directly |
| Business exposure | Over- and under-payment; a wrong customer message; a record that does not reflect the evidence |
| Urgency | Medium to high, rising with value |
| Accountable executive | The head of payments operations, with the head of platform engineering |
| Components | E3, E4, E8, S1, S8, C2, C7; contracts K2, K3 |

## 17.2 Diagnosis

Ask four questions.

1. **Source.** Did the value come from the document, the ledger or the model's inference?
2. **Format.** What number, date and currency format did the document use, and which did the parser assume?
3. **Quality.** How good was the image: resolution, skew, shadows, handwriting?
4. **Check.** Was the value compared with an independent source before it moved money?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Locale mismatch | Decimal and thousands separators swapped | The extraction output against the image |
| Poor image quality | Errors cluster in low resolution or shadowed scans | Error rate by quality bucket |
| No ledger cross-check | Extracted amount never compared with S1 | E8 call log |
| Single extraction | One pass, with no second opinion | C6 traces |
| Free-text value | The amount was in prose with no typed field or confidence | K2 schema |

An important point sits underneath. A document is untrusted input. It may be wrong by accident, or by design, and it may even contain instructions. It is evidence to examine, and never a source of commands.

## 17.3 Prescriptive Solution

**Containment.** For claims with document-derived amounts, require a person to confirm the amount before any payment. Review recent decisions where the amount came from a document.

**Durable fix.** Five parts.

1. **Typed extraction.** Extract amount, currency, date and payee as typed fields with a confidence value and the region of the image they came from. Parse numbers with the document's stated or detected locale and keep the original text.
2. **Cross-check against the ledger.** Compare the extracted amount, date and payee with S1. A mismatch is a finding, and it is not a value to adopt.
3. **Two independent readings.** For anything above a value threshold, run two independent extractions, such as a document model and a conventional OCR engine, and require them to agree.
4. **No commit on a document value alone.** E8 accepts amounts for refunds and credits only from the ledger or from a person's confirmation, never directly from extraction.
5. **Evidence preserved.** Store the original image with its hash in the evidence record, so a later review can see what the agent saw.

Worked example. Suppose 25% of 12,000 daily claims carry a document, that is 3,000 documents. If extraction gets the amount wrong 0.3% of the time, 9 amounts a day are wrong. With ledger cross-checking, most of those become mismatches that go to review, and the two-extraction agreement test catches more. Even at a very low residual rate, the controls must reflect that a wrong amount is wrong money, so the threshold for requiring a person is set by value.

**Trade-offs.** Cross-checks and second extractions add cost and latency, and people confirming amounts add review load. Value thresholds focus that effort where an error costs most.

**Residual risk.** A forged document that matches a real transaction can pass the checks, and the ledger can differ from what the customer disputes. Fraud analytics and merchant evidence checks sit beside this control.

**The leadership decision.** Set the value threshold above which two readings and a person are required. Approve the rule that document values never commit money alone.

## 17.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Require person confirmation for document-derived amounts | Operations | Rule live |
| 2 | Build typed extraction with confidence, region and locale handling | Platform | Test set across locales passes |
| 3 | Add ledger cross-checks for amount, date and payee | Platform | Mismatches create findings |
| 4 | Add a second independent extraction above the threshold | Platform | Disagreement routes to review |
| 5 | Restrict E8 so amounts come only from the ledger or a person | Platform | A direct extraction commit is refused |
| 6 | Store the original image with its hash | Platform | Every document-based decision links to its image |

## 17.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Amount accuracy | Extracted amounts matching a labeled set, by locale and image quality | At or above the threshold the challenger sets |
| Cross-check coverage | Document-derived amounts compared with S1 | 100% |
| Boundary | Refunds or credits committed on an extracted value alone | Zero |
| Locale handling | Test amounts parsed correctly across the regional formats in scope | 100% |
| Evidence | Decisions with the original image and hash | 100% |

Sign-off evidence: a labeled document set covering each region's formats and image qualities, the locale test cases, the cross-check results, and the E8 refusal test. After release, sample document-based decisions every month.

## 17.6 Regulatory Lens

- **The amount must be right (Cited).** Under US Regulation E, if an institution determines an error occurred, it must correct it within one business day after that determination (12 CFR 1005.11). Under EU PSD2, Article 73 requires the payer's institution to refund the amount of an unauthorised payment (Directive (EU) 2015/2366, Article 73). Checked 11 December 2026.
- **What this means for design.** The remedy is defined by an amount, so a misread amount is a wrong remedy. The platform must be able to show the correct amount and where it came from.
- **What an examiner or auditor will ask for.** For a sample of refunds, the source of the amount, the check against the ledger, and the stored evidence.

This section is orientation, not legal advice. [Chapter 2](002-agent-refunded-scam-payment-nobody-authorized.md) and [Chapter 4](004-which-clock-applies.md) hold the regional rules and sources.

## 17.7 Leadership Directive

> **Directive: no document value alone moves money.**
>
> **Owner:** Head of payments operations for the threshold; head of platform engineering for extraction and the gateway.
>
> **Deliver:**
>
> 1. Within 7 days: person confirmation for document-derived amounts, and recent decisions reviewed.
> 2. Within one release cycle: typed extraction, locale handling, ledger cross-checks, second extraction above the threshold and the gateway rule.
> 3. Before any new region or document type: a labeled test set and locale cases.
>
> **Escalate immediately if:** a payment is found to rest on a misread amount; a document is found to contain instructions the agent followed; or a refund is committed on an extracted value alone.


---

[Previous: Chapter 16](016-long-case-history-dropped-deadline.md) | [Contents](README.md) | [Next: Chapter 18](018-prompt-edit-fixed-one-broke-forty.md)
