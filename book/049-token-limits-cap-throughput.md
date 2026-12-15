# Chapter 49. Token Limits Cap Throughput

> **Context in brief.** In the BAOP ([Chapter 1](001-banking-agent-operations-platform.md)), every agent step goes through C3 Model Gateway to a model provider, and providers limit how much any customer may send per minute. Each case takes nine agent steps (A5), so 12,000 cases a day is 108,000 steps and a surge to 36,000 cases is 324,000. [Chapter 23](023-fallback-model-different-notice.md) covered fallback between models and [Chapter 47](047-fraud-spike-threatens-deadline.md) covered the surge. This chapter covers the ceiling the surge hits. It applies from Stage 1 and changes C3, E2 and E6.

## 49.1 Decision Brief

> **Illustrative incident.** Constructed for teaching. It describes no specific bank or event.

On the second day of a surge, requests to the model provider begin to fail with rate-limit errors. The gateway retries at once. The retries add load, more requests fail and the workers that wait for responses fill every slot. Throughput falls below what the limit would allow. Cases pile up, the oldest wait for hours, and the breach projection ([Chapter 47](047-fraud-spike-threatens-deadline.md)) turns red across the board.

| Item | Detail |
| --- | --- |
| Symptom | Rate-limit errors, retry storms and throughput below the provider's own limit |
| Expected behavior | Demand is shaped to the available token budget, urgent work goes first, and the platform degrades by design |
| Observed behavior | Fixed prompt sizes, immediate retries, no priority and no view of token use by step |
| Business exposure | Missed deadlines during the surge; slow customer service; wasted spend on failed calls |
| Urgency | High |
| Accountable executive | The head of platform engineering, with the head of payments operations |
| Components | C3, E2, E3, E6, C6; contracts K1, K8 |

## 49.2 Diagnosis

Ask four questions.

1. **Limit.** Which limit was reached: requests, input tokens or output tokens per minute?
2. **Demand.** How many tokens does each step use, and which part is the prompt, the retrieved context and the response?
3. **Behavior.** What did the gateway do on a rate-limit error?
4. **Priority.** Did urgent steps and low-urgency steps share one line?

| Candidate cause | Distinguishing evidence | Where to look |
| --- | --- | --- |
| Prompts too large | Input tokens per step far above what the step needs | C6 token metrics |
| Verbose outputs | Output tokens per step high for structured answers | C6 token metrics |
| Immediate retries | Retries rise together with errors | C3 logs |
| No priority | Low-urgency steps delay deadline work | E2 queues |
| One provider and one model class | No other limit to draw on | C3 routing table |

Providers publish limits per model class as requests, input tokens and output tokens per minute, and the error says which was exceeded and, usually, how long to wait. Any one of them can be the binding limit, so the first job is to know which.

## 49.3 Prescriptive Solution

**Containment.** Replace immediate retries with a wait that honours the provider's retry instruction and adds random delay. Send deadline work first. Pause low-urgency work.

**Durable fix.** Five parts.

1. **A token budget per step.** Each step type has a budget for prompt, context and output, set in C4 and enforced in C3. Retrieval (E6) fills the context up to the budget and no further.
2. **Shaped demand.** C3 holds a token bucket per limit, admits work as capacity allows and queues the rest in order of slack ([Chapter 47](047-fraud-spike-threatens-deadline.md)). It does not rely on the provider to refuse.
3. **Backoff that helps.** On a rate-limit error, the gateway waits as told, with random delay, and reduces concurrency. It never retries immediately.
4. **Lanes.** Urgent steps run on a reserved share. Low-urgency steps use a deferred lane that waits for spare capacity or runs off-peak.
5. **More headroom.** Routine steps can use a smaller model class with its own limit, where the evaluation of [Chapter 20](020-routing-hard-case-cheap-model.md) shows no loss. A second provider is tested for fallback ([Chapter 23](023-fallback-model-different-notice.md)). Limit increases are requested before the surge, not during it.

Worked example. Assume 5,000 input tokens and 1,000 output tokens per step, and that 80% of steps fall in an eight-hour window of 480 minutes. Normal load is 108,000 steps a day, so 86,400 steps in the window, which is 180 a minute: 900,000 input tokens and 180,000 output tokens per minute. Assume the platform's limits are 1,500,000 and 300,000 per minute, so normal use is 60% of both. In the surge, load triples to 540 steps a minute, which is 2,700,000 and 540,000 tokens per minute, 1.8 times each limit. Only 300 steps a minute can pass, which is 56% of demand. Trim input to 3,000 tokens: the surge needs 1,620,000, still 8% over. Defer 20% of steps to the low-urgency lane: 432 steps a minute needs 1,296,000 input tokens, which is 86% of the limit, and 432,000 output tokens, which is over the output limit. Cut output to 600 tokens with structured responses: 259,200 per minute, which is 86%. The platform now passes the surge.

**Trade-offs.** Smaller prompts and outputs can reduce quality, and a smaller model class can fail on hard steps. Every change goes through the evaluation of [Chapter 32](032-cannot-tell-whether-agent-is-better.md). Deferring work moves it, so the deferred lane must still meet its deadlines.

**Residual risk.** A surge larger than the shaped budget still needs people and the remedy valve ([Chapter 47](047-fraud-spike-threatens-deadline.md)). A provider outage is a different failure, covered in Part IX.

**The leadership decision.** Approve per-step token budgets and their quality tests, the reserved urgent share and the cost of standby capacity at a second provider.

## 49.4 Engineering Execution

| Step | Work | Owner | Done when |
| --- | --- | --- | --- |
| 1 | Replace immediate retries with timed backoff and lower concurrency | Platform | Replay shows no retry storm |
| 2 | Measure tokens per step by part | Platform | Dashboard shows prompt, context and output by step |
| 3 | Set token budgets and enforce them in C3 | Platform with risk | Budgets enforced, quality tests pass |
| 4 | Build the token buckets, priority lanes and deferred lane | Platform | Urgent work passes in a three-times replay |
| 5 | Test the smaller model class and the second provider for routine steps | Evaluation | Quality inside the agreed gap |
| 6 | Request limit increases and rehearse the surge | Platform with procurement | Limits in place before the next peak |

## 49.5 Verification

| Criterion | Measure | Threshold |
| --- | --- | --- |
| Utilisation | Peak share of each limit in a three-times replay | At or under the target, such as 90% |
| Errors | Rate-limit errors per thousand calls | Under the agreed ceiling |
| Urgent lane | Urgent steps delayed beyond their slack | Zero |
| Quality | Outcome quality after token budgets and routing | Within the agreed gap of the baseline |
| Retries | Immediate retries | Zero |

Sign-off evidence: a replay at three times normal load, the token metrics by step, the quality comparison and the limit increase confirmations. After release, review limits and budgets every quarter and before each expected peak.

## 49.6 Regulatory Lens

- **Limits are published (Cited).** A major provider documents limits in requests, input tokens and output tokens per minute for each model class, and returns an error with a retry instruction when they are exceeded (Anthropic, n.d.). Checked 11 December 2026.
- **Reliance on a provider (Cited, secondary).** In the European Union, the Digital Operational Resilience Act leaves the financial entity fully responsible for its obligations when it uses an information and communication technology provider, and it requires an assessment of concentration risk (Regulation (EU) 2022/2554, Articles 28 and 29). Checked 11 December 2026.
- **Australia (Cited).** Under the APRA standard on operational risk, an entity must continue to operate critical operations within tolerance levels during a disruption, and it may not rely on a service provider unless it can meet its obligations in full (Prudential Standard CPS 230). Checked 11 December 2026.
- **What this means for design.** A provider's limit is a capacity constraint on a critical operation. It belongs in the capacity plan and the resilience tests.
- **What an examiner or auditor will ask for.** The capacity plan, the load test results, the provider limit evidence and the fallback test records.

This section is orientation, not legal advice.

## 49.7 Leadership Directive

> **Directive: demand is shaped to the token budget by design, urgent work has reserved capacity, and no step retries immediately.**
>
> **Owner:** Head of platform engineering for the gateway and budgets; head of payments operations for lane priorities.
>
> **Deliver:**
>
> 1. Within 24 hours: timed backoff in place of immediate retries and deadline work first.
> 2. Within one release cycle: token metrics, step budgets, buckets and lanes.
> 3. Before each expected peak: limits confirmed and a three-times replay passed.
>
> **Escalate immediately if:** peak use exceeds 90% of any limit in a replay or in production; an urgent step is delayed past its slack because of a limit; or retries are found rising with errors.


---

[Previous: Chapter 48](048-approval-queue-eight-hundred-credits.md) | [Contents](README.md) | [Next: Chapter 50](050-one-line-starved-the-rest.md)
